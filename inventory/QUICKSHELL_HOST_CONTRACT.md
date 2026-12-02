# Quickshell host contract audit

- Audit date: 2026-12-02
- Source: live Omarchy 4.5.0 installation, read-only inspection
- Host entry point: `/usr/share/omarchy/shell/shell.qml`
- Registry: `/usr/share/omarchy/shell/services/PluginRegistry.qml`
- Scope: host/plugin architecture, not a runtime test or a security certification

## Executive result

Voidarchy should not port Omarchy's shell wholesale and should not start by porting individual bar widgets. The host is an application runtime: it owns plugin discovery, manifest validation, configuration persistence, shared service instances, scoped API objects, dynamic component loading, lifecycle reconciliation and hot reload. The first implementation milestone should be a small Voidarchy host contract with explicit compatibility boundaries. Only then should individual plugins be adapted.

The largest shared dependency is not a particular widget. It is the host contract exposed through `qs.Commons`, `qs.Ui`, injected properties (`shell`, `manifest`, registries, `barConfig`, `service`) and the long-lived `ShellRoot` instance.

## 1. Startup and configuration contract

Source: `shell.qml:15-38, 81-179`.

- One long-lived `ShellRoot` owns shared instances: `PluginRegistry`, `BarWidgetRegistry`, `AppLibrary`, `BrightnessKeys` and `BackgroundIntro`.
- The host derives its paths from `OMARCHY_PATH`: first-party plugins under `$OMARCHY_PATH/shell/plugins`, defaults under `$OMARCHY_PATH/config/omarchy/shell.json`, and user config at `~/.config/omarchy/shell.json`.
- User config is accepted only when it parses as an object with `version: 1`. A valid user file overrides defaults as a whole; it is not deep-merged. If invalid/unreadable, defaults are used and persistence is deliberately blocked to avoid overwriting the bad file.
- Writes clone the config, force `version: 1`, serialize it and use `FileView.atomicWrites`.
- `PluginRegistry` receives config provider/mutator callbacks from the host; it does not own shell.json IO.
- Config changes increment registry revision and emit `pluginsChanged`, which drives dependent UI and API synchronization.

Voidarchy contract recommendation: define a versioned config schema independent of `OMARCHY_PATH`; use XDG paths; preserve safe parse/fallback semantics; use atomic writes; keep config provider/mutator ownership in the host. Decide deliberately whether defaults are replaced or merged—Omarchy currently replaces, it does not merge.

## 2. Plugin discovery and manifest contract

Source: `PluginRegistry.qml:36-90, 601-674, 677-805`.

- Manifest schema is `schemaVersion: 1` with required fields `id`, `name`, `version`, non-empty `kinds`, and object `entryPoints`.
- Every entry point must be a relative path; absolute paths and values containing `..` are rejected. The resolved entry point is checked again against the plugin source directory.
- First-party discovery scans two to three levels below the bundled plugin root and accepts `manifest.json` or `*.manifest.json`. Third-party discovery scans immediate child directories and accepts `<plugin-dir>/manifest.json`.
- First-party manifests are loaded before third-party manifests. Third-party IDs cannot shadow first-party IDs, and the full `omarchy.*` namespace is reserved.
- Source metadata is stamped by the host (`__sourceDir`, `__isFirstParty`). Trusted host capabilities are derived only from first-party manifests; a third-party manifest can inherit a capability only through a host-recognized clone relationship.
- The current user plugin directory is `~/.config/omarchy/plugins`.
- `inotifywait -m -r` watches user plugin changes (`close_write,create,delete,move`). Changes are debounced before a reload. A reaper handles orphaned watchers left by crashed shell processes.
- The watcher requires `inotify-tools`; this is a host dependency, not a QML module.

Voidarchy contract recommendation: retain the useful manifest shape if compatibility matters, but replace Omarchy paths and namespace rules with a Voidarchy namespace. Explicitly specify discovery depth, symlink policy, path canonicalization, watcher dependency and reload debounce. Prefer a runit-supervised host process; do not blindly reproduce the orphan-watcher shell workaround.

## 3. Plugin kinds and activation semantics

Source: `PluginRegistry.qml:135-164, 234-250, 405-420, 497-598`; `shell.qml:1363-1380, 1433-1515`.

Observed kinds include:

- `bar`: selectable bar implementation, chosen through `bar.id`.
- `bar-widget`: component registered in the shared bar widget catalogue and placed in `bar.layout`.
- `panel`, `overlay`, `menu`: dynamically loaded UI entry points, opened/summoned by plugin ID.
- `service`: long-lived non-visual service entry point.

Activation is configuration-driven, not a generic `enabled: true` manifest field:

- The selected `bar.id` activates a `bar` plugin.
- A bar widget is active when referenced in `bar.layout`.
- UI/service plugins are active when referenced in `plugins[]`.
- First-party non-bar plugins are normally implicit-on; `disabledPlugins[]` records opt-outs.
- A plugin may declare multiple kinds and can therefore have more than one entry in the config model.
- `keepLoaded: true` changes lifecycle behavior for services and panels; it is significant for lock/session services and long-running UI state.

Voidarchy contract recommendation: model plugin kinds as explicit capabilities/entry-point types and document activation rules per kind. Do not conflate “installed”, “enabled”, “placed on the bar”, “loaded”, and “currently visible”. Keep those as separate states.

## 4. Host API injection and compatibility surface

Source: `shell.qml:22-26, 231-238, 329-347, 431-556, 558-699, 764-812`; `services/PluginShellApi.qml`; `services/PluginRegistryApi.qml`; `services/PluginBarWidgetRegistryApi.qml`; `services/PluginAppLibraryApi.qml`; `services/PluginFirstPartyServiceApi.qml`.

The host injects properties only when a loaded component declares them, including:

- `shell`: plugin-scoped host API for third-party plugins.
- `manifest`: public manifest with host trust markers removed for third-party code.
- `barWidgetRegistry`: detached read-only catalogue snapshot for third-party plugins.
- `pluginRegistry`: self-scoped registry view for third-party plugins.
- `barConfig`: full internal config for first-party plugins; detached public copy for third-party plugins.
- `service`: the matching service instance when a panel pairs with a service entry.
- `omarchyPath`: legacy path injection that Voidarchy should not preserve as a global assumption.

The third-party shell facade exposes narrowly defined operations: own-service lookup, selected first-party service proxies for eligible bar implementations, summon/hide/toggle/is-open, inline settings update, and controlled bar-config mutation. Registry facade exposes only the caller's own manifest/enabled state and entry-point lookup. Bar-widget registry facade is a detached catalogue snapshot. App-library facade exposes explicit list/icon/launch/remove operations.

API objects are cached by plugin and capability profile. On registry/config changes, the host prunes stale APIs, updates snapshots, revokes APIs for disabled/removed plugins or changed capability profiles, and destroys detached objects where appropriate.

Voidarchy contract recommendation: create a documented, versioned API surface instead of exposing `ShellRoot`. Separate read-only snapshots from mutation callbacks. Keep callbacks narrow and validate the target plugin ID in the host. Build a compatibility adapter only for APIs actually used by selected plugins; do not reproduce every Omarchy API by default.

## 5. Bar widget contract

Source: `services/BarWidgetRegistry.qml`; `shell.qml:1444-1590`; `PluginRegistry.qml:197-201, 261-293, 337-357, 415-420`.

- Registry entries contain a QML `Component` plus metadata; registry revisions and `changed` signals notify consumers.
- Metadata includes display name, description, category, aliases, `allowMultiple`, defaults, settings form/schema, plugin ID, source directory and first-party/source flags.
- `defaultSection` is validated against host bar sections. Missing/invalid placement defaults to `centerEnd` (not the clock's center section).
- The host creates components asynchronously and records an in-flight claim to prevent duplicate component creation during repeated sync passes.
- The host removes registrations when a plugin disappears or is no longer enabled.
- Bar layout entries can be moved and settings updated through registry/config APIs; the registry enforces placement rules such as preventing the tray from being placed inside its own drawer.

Voidarchy contract recommendation: define a minimal bar widget metadata schema and section model before porting widgets. Implement stable registration IDs, in-flight load deduplication, metadata refresh and unload behavior. Keep settings schema validation in the host.

## 6. Services, lifecycle and reload

Source: `shell.qml:930-1079, 1322-1431, 1517-1590`.

- Service entry points are created from manifest URLs and receive the same injected host properties as UI components.
- Ordinary third-party services are created without a visual parent. First-party non-authentication services may be parented to the host service container.
- Services are reconciled against registry state: enabled services are created/kept; disabled, removed or kind-changed services are destroyed.
- `keepLoaded` services survive plugin hot reload. This is operationally important for lock/session services: destroying an ext-session-lock client while the compositor still holds the lock can trigger a crashed-lockscreen fallback.
- Panels/overlays/menus use one asynchronous `Loader` per plugin entry; the instance remains loaded while open or when `keepLoaded` is true. Panel instances receive a matching service object when available.
- Reload sequence: unload panels, unload non-`keepLoaded` services, unregister widgets, clear the component cache, rescan manifests, then rebuild services/panels/widgets.
- The shell coordinates in-flight scans and reload requests to avoid overlapping component instances.

Voidarchy contract recommendation: define service lifecycle and shutdown semantics before adapting services. `runit` supervises external processes, but it does not replace QML object lifecycle; model those separately. Avoid unloading compositor lock/session clients during an active lock. Test duplicate-load prevention and reload failure recovery.

## 7. Trust boundary and security caveat

Source: `PluginRegistry.qml:92-115, 654-667`; `shell.qml:329-337, 380-419, 558-699, 923-979`; `PluginShellApi.qml:3-9`.

- Host capabilities are not accepted directly from arbitrary third-party manifest fields. The host stamps capabilities based on first-party trust metadata and clone relationships.
- Authentication services are treated specially: their instances are retained through a private JS store rather than published through the public `ShellRoot._services` map or parented into the ordinary service tree.
- Third-party plugins receive scoped facade objects and detached config/registry snapshots rather than the full host registry.
- **This is capability scoping, not a sandbox.** The host source itself explicitly notes that visual plugins share the host object tree. QML code running in the same Quickshell process must be treated as trusted local code. Facades reduce accidental authority and constrain supported host operations; they do not provide process isolation against malicious QML.
- The current `isSafeEntryPoint` check rejects absolute paths and any string containing `..`; resolved paths are checked by prefix. Voidarchy should use canonical filesystem path checks and decide how to handle symlinks rather than assuming string-prefix checks are a complete boundary.

Voidarchy contract recommendation: treat installed plugins as user-trusted executable code. Do not promise a security sandbox. Keep secrets out of plugin manifests/config and out of QML object graphs. Isolate credential-bearing helpers in separate processes with narrow IPC. Use OS permissions and process boundaries for actual security.

## 8. Omarchy-specific modules and migration implications

Source: `/usr/share/omarchy/shell/Commons/qmldir`, `/usr/share/omarchy/shell/Ui/qmldir`, and the previous dependency inventory `snapshots/quickshell-dependency-audit.txt`.

- `qs.Commons` exports Omarchy state/services such as audio nodes, input devices, input method state, IPC registry, style, translations and utilities.
- `qs.Ui` exports the bar, panels, controls, dropdowns, popup cards, overlay windows, sliders and plugin bar API.
- These are not upstream Qt modules. A plugin importing either module is coupled to the Omarchy shell implementation even if its own business logic is portable.
- `shell.qml` is about 1,939 lines and the vendor shell tree contains 227 QML/JS/JSON/config files. A complete host port is a larger project than a widget port.

## 9. Recommended Voidarchy implementation sequence

1. **Host skeleton:** one Quickshell `ShellRoot`, XDG paths, config load/save, error handling and explicit shutdown behavior.
2. **Manifest/registry:** schema validation, deterministic discovery, path canonicalization, namespace policy, installed/enabled/visible states and reload notifications.
3. **Versioned plugin API:** documented injection contract, scoped registry, bar state, service lookup, panel summon/hide and narrow mutation callbacks.
4. **Bar registry:** metadata schema, component load/unload, deduplication, settings and layout model.
5. **Service manager:** service creation, ownership, `keepLoaded`, destruction and runit integration for external helpers.
6. **Minimal `qs.Commons` / `qs.Ui` compatibility modules:** implement only symbols required by the first selected plugins; keep Voidarchy-native modules preferred.
7. **First low-risk ports:** LAN Observatory, Port Doctor, System Monitor, Ollama Chat or Radio Atlas after removing Omarchy helper/path assumptions.
8. **Higher-risk ports later:** Bitwarden/SSH agent and Hello Lock only after separate process, PAM, session-lock, D-Bus and recovery designs are validated.

## 10. Validation plan before enabling real plugins

- Unit-test manifest parsing, required fields, invalid IDs, path traversal and symlink handling.
- Test first-party/third-party ID collisions and namespace rejection.
- Test discovery depth, malformed manifests, missing entry points and plugin removal.
- Test config corruption, fallback, atomic write and concurrent external edits.
- Test enable/disable for each kind, multi-kind plugins, `keepLoaded` and active-panel closure.
- Test duplicate asynchronous loads, failed component loads, hot reload during an active panel and reload while a service is running.
- Test API scope: own plugin only, no authentication service leakage, no cross-plugin mutation without explicit capability.
- Test that UI/plugin failure cannot leave orphaned watcher/helper processes.
- Validate Quickshell/Qt module availability on Void in a clean test session before connecting the real desktop shell.

## Evidence limits

This is a static source audit of the installed Omarchy host and local manifests. It did not execute plugins, alter the active desktop, inspect secret stores, test the runtime behavior, or prove that every API path is exercised by the current plugin set. The earlier `quickshell-dependency-audit.txt` remains the per-plugin dependency inventory; this document describes the host-side contract those plugins depend on.
