# Omarchy → Voidarchy porting matrix

Status legend:
- **Port** — user functionality/configuration should be preserved.
- **Adapt** — same purpose, different implementation or service manager.
- **Inspect** — inventory exists, but canonical config or behavior still needs review.
- **Decision** — optional feature; decide before implementation.

| Area | Source of truth | Action | Voidarchy notes |
|---|---|---|---|
| Base OS | Omarchy 4.5.0 / Arch | Adapt | Void base + runit; no in-place conversion |
| Package set | pacman + AUR + mise snapshots | Inspect | Map packages to xbps, xbps-src, mise, pip/npm/bun as appropriate |
| Hyprland | `~/.config/hypr/*.lua` | Port | Preserve current Lua layout and bindings; review Omarchy-specific calls |
| Quickshell shell | `/usr/share/omarchy/shell` | Adapt | Omarchy shell APIs are not assumed portable; decide upstream shell vs independent shell |
| Quickshell settings | `~/.config/omarchy/shell.json`, `shell.toml` | Inspect | Extract user choices without copying backup files |
| Quickshell plugins | `~/.config/omarchy/plugins/` | Port/adapt | Audit each plugin dependency and Omarchy API usage |
| Themes/fonts | Omarchy theme data + user configs | Inspect | Preserve user themes; replace Omarchy theme hooks |
| NetworkManager | NM drop-ins | Port | Keep NetworkManager; use iwd backend if compatible |
| iwd | enabled service | Adapt | Void runit service |
| DNS | systemd-resolved DoT/cache | Decision | Choose a maintained resolver supporting desired encrypted DNS/cache behavior |
| Firewall | UFW | Adapt | Keep firewall policy; select supported Void integration and retain LocalSend TCP/UDP 53317 |
| TCP tuning | sysctl BBR + FQ | Port | Verify kernel support and persist via sysctl |
| Btrfs | root/home subvolumes | Port | Keep Btrfs layout if desired; plan snapshots, scrub and TRIM |
| LUKS2 | encrypted root | Adapt | Design initramfs unlock and key handling for Void |
| Bootloader | Limine + UKI + Plymouth | Decision | Rebuild boot flow for Void; verify TPM measurement and recovery path |
| TPM | TPM 2.0 | Decision | Preserve only after a recoverable unlock design is tested |
| zram | 31.2 GiB zstd | Adapt | Configure with Void-supported service/init integration |
| OOM | systemd-oomd | Adapt | Choose runit-compatible pressure/OOM policy |
| CPU scheduler | BORE support; sched_ext inactive | Decision | Do not assume sched_ext is active; test kernel support first |
| Dell power/thermal | thermald, PPD, SMBIOS | Adapt | Preserve only verified working controls |
| Tailscale | system service | Adapt | runit service; keep local SSH access as fallback |
| SSH / Bitwarden | Bitwarden CLI plugin + agent socket | Adapt | Rebuild agent startup and offline local-key fallback; never commit keys |
| MPD + Discord RPC | user services + socket-discovery wrapper | Adapt | Replace user-unit lifecycle with runit supervision/session integration |
| Audio | PipeWire + WirePlumber | Adapt | Use Void package/service conventions; avoid running competing PulseAudio stack |
| LocalSend | application + firewall rule | Port | Keep TCP/UDP 53317 rules |
| Developer tools | mise snapshot | Port | Preserve versions only where useful; keep credentials out |
| Boot measurement | custom user service/script | Inspect | Decide whether to keep the interactive startup probe after collecting its data |

## Migration order

1. Freeze source inventory and review canonical config files.
2. Build a disposable Void VM with runit.
3. Establish networking, DNS, firewall and audio.
4. Add Hyprland login and session startup.
5. Port Quickshell shell/settings/plugins in small groups.
6. Add storage, encryption, bootloader and Dell hardware support.
7. Add personal services and developer tools.
8. Measure boot-to-interactive-desktop and validate recovery.
9. Only then plan a separate-disk or backup-backed installation.

## Open questions for later phases

- Keep the Omarchy Quickshell shell and adapt its dependencies, or use a clean independent Quickshell shell?
- Which DNS resolver should replace systemd-resolved while retaining encrypted DNS and local caching?
- Which runit service scripts are needed for UFW, Tailscale, PipeWire, MPD and Bitwarden?
- Keep Limine + UKI + TPM measurement, or simplify boot first and reintroduce measured boot after stable recovery?

## Additional path findings from second inventory pass

| Area | Newly confirmed source paths | Voidarchy action |
|---|---|---|
| Initramfs | `/etc/mkinitcpio.conf.d/`, `/etc/mkinitcpio.d/` | Adapt hooks/presets to Void's initramfs tooling; do not copy mkinitcpio config verbatim |
| Boot package hooks | `/etc/pacman.d/hooks/` | Replace package-triggered Limine/UKI rebuild behavior with xbps hooks or explicit update procedure |
| Kernel modules | `/etc/modprobe.d/` | Port only hardware-specific options after validating module names on Void kernel |
| udev | `/etc/udev/rules.d/` | Port device rules; verify rule ordering and target devices |
| sysctl | `/etc/sysctl.d/` | Port relevant kernel/network tuning and verify supported keys |
| NetworkManager | `/etc/NetworkManager/conf.d/` | Review each drop-in; preserve iwd backend and laptop-specific behavior where supported |
| System service overrides | `/etc/systemd/system/*/*.d/` | Translate behavior into runit service configuration or remove systemd-only tuning |
| User session services | `~/.config/systemd/user/`, `/etc/systemd/user/` | Replace with runit supervision, XDG autostart, or session scripts as appropriate |
| Session environment | `~/.config/environment.d/`, `/etc/profile.d/` | Move required variables to a shell/session environment mechanism |
| Autostart | `~/.config/autostart/`, `/etc/xdg/autostart/` | Preserve only user-required desktop entries; avoid duplicate launches |
| Local helpers | `~/.local/bin/`, `~/.local/libexec/`, `~/bin/`, `/usr/local/bin/` | Audit scripts for Omarchy/systemd/Arch assumptions before porting |
| Omarchy user hooks | `~/.config/omarchy/hooks/*` | Adapt | Review actual active hooks; replace pacman/theme/boot event assumptions with Void-compatible triggers |

## Third-pass findings

| Area | Newly confirmed paths | Voidarchy action |
|---|---|---|
| Kernel install | `/etc/kernel/cmdline`, `/usr/lib/kernel/install.d/` | Replace systemd/kernel-install + mkinitcpio integration with the chosen Void kernel/initramfs/boot update workflow |
| ESP | `/boot` (VFAT; contents inaccessible to unprivileged listing) | Inspect read-only with narrowly scoped privilege before boot migration |
| SSH daemon | `/etc/ssh/sshd_config.d/99-archlinux.conf` | Review effective sshd settings; translate only intentional policy |
| Global autostart | `/etc/xdg/autostart/` | Decide which desktop services to retain; prevent duplicate user/system launches |
| tmpfiles | `/etc/tmpfiles.d/omarchy-nopasswd-sudo.conf`, `omarchy-zswap.conf` | Review security impact and actual runtime effect; never port sudo policy blindly |
| Device services | `/etc/bluetooth/`, `/etc/thermald/`, `/etc/docker/daemon.json` | Adapt service configuration to Void packages/runit |
| Desktop policy | `/usr/share/polkit-1/rules.d/`, `/etc/dbus-1/system.d/` | Preserve only required authorization and D-Bus policy |
| Snapper maintenance | `/etc/snapper/configs/`, `/etc/snapper/config-templates/`, cron/logrotate | Adapt or replace snapshot lifecycle and maintenance jobs |
| User app integration | `~/.local/share/applications/`, `~/.local/share/dbus-1/services/`, `~/.local/share/systemd/timers/` | Port launchers, D-Bus activation and timer jobs selectively |
| Shell/session | `~/.zshrc`, `~/.zshenv`, `~/.profile`, `~/.XCompose`, GTK/XDG/audio config dirs | Inspect canonical files and remove Omarchy/systemd/Arch assumptions |

## Personalized configuration path registry

The exact existence/type/permission status of the following user-owned paths is recorded in `snapshots/personal-config-paths.txt`: Hyprland config, Omarchy shell JSON/TOML, Omarchy themes/plugins, and Zsh/profile startup files. These remain pending content review before porting.

## Shell and session integration registry

Metadata for shell startup files, XCompose, environment overrides, XDG autostart, portal/GTK settings, and user script directories is recorded in `snapshots/shell-session-paths.txt`. Contents and dependencies remain pending review; no scripts were executed.

## Services and automation registry

User/system systemd directories and user helper-script directories are registered in `snapshots/services-automation-paths.txt`. The next audit must inspect unit definitions, drop-ins, timers, and referenced scripts to classify each item for runit supervision, session autostart, or replacement. No service state was changed.

## Desktop integration findings

| Area | Source inventory | Voidarchy action |
|---|---|---|
| Omarchy themes | /usr/share/omarchy/themes/ contains 24 theme directories and cross-app templates | Preserve selected color/theme assets; adapt generators/templates to standalone Hyprland, GTK and app configs |
| GTK themes/icons | System Adwaita/HighContrast and Yaru icon variants; user icon tree contains only hicolor | Install equivalent theme/icon packages from Void repos; preserve custom icon assets only when actually referenced |
| GTK styling | ~/.config/gtk-4.0/gtk.css custom AMOLED Nautilus stylesheet | Port stylesheet selectively; validate GTK4 compatibility |
| XDG portals | Hyprland + GTK preferred; Secret portal points to GNOME Keyring | Configure compatible xdg-desktop-portal-hyprland, GTK fallback and keyring/Secret service |
| App launchers | 39 top-level user .desktop files | Audit Exec/TryExec/Icon references; port only valid launchers and replace Arch/Omarchy paths |
| Quickshell plugins | 15 plugin manifests under ~/.config/omarchy/plugins/ | Audit QML imports, shell APIs, D-Bus, commands and service dependencies; adapt plugin-by-plugin |
| Omarchy shell runtime | /usr/share/omarchy/shell/, long-lived Quickshell host | Rebuild the required shell contracts independently; avoid copying the vendor shell wholesale |

The detailed read-only record is inventory/snapshots/desktop-integration.txt.
Plugin runtime dependencies and the currently selected theme remain unverified.


## Deep desktop / Quickshell migration priorities

| Priority | Component | Finding | Voidarchy strategy |
|---|---|---|---|
| P0 | Quickshell host contract | 15 plugins rely on qs.Commons, qs.Ui, injected APIs and shell lifecycle | Design a minimal Voidarchy host/API before porting individual plugins |
| P0 | Quickshell packaging | Host uses Omarchy-distributed Quickshell 0.3.2 with Qt6/QML/Wayland/PAM/Polkit/PipeWire dependencies | Build/package upstream Quickshell on Void and validate exact module availability |
| P0 | Bitwarden + SSH agent | Depends on bw, jq, curl, SSH agent, D-Bus login1, PAM/Hyprland and Omarchy setup commands | Isolate security design; replace system integration carefully; never migrate secrets through repo |
| P0 | Hello Lock | 91 source files; PAM, Hyprland lock/session, screenshot, recovery and Omarchy helper dependencies | Treat as separate lock-screen project; port only after session-lock design |
| P1 | Omarchy helper CLI | Many plugins call omarchy, omarchy-* and hello-* helpers | Provide explicit Voidarchy adapter commands or remove calls |
| P1 | Omaplug | Calls Omarchy plugin list/add/remove/bar/restart APIs | Replace with Voidarchy plugin manager only if required |
| P1 | Media / Clipboard / Removable Drives | Depend on Omarchy helpers despite otherwise portable MPRIS/PipeWire, wl-clipboard and UDisks2 APIs | Keep portable backend; replace notification, paste, audio and launcher adapters |
| P1 | Superwhisper | Calls systemctl user service | Replace with runit service or app-owned/session lifecycle |
| P1 | LAN Observatory | Python collector path is hard-coded under current Omarchy plugin path | Make collector path plugin-relative |
| P1 | Themes / GTK / Portals | Active theme tokyo-night; custom GTK4 CSS; Hyprland+GTK portals; Secret=gnome-keyring | Preserve selected theme assets and GTK styling; package/configure compatible portal backends |
| P2 | Launchers | 39 .desktop files; multiple Omarchy wrappers and local script paths | Validate every Exec/TryExec/Icon and remove Omarchy path assumptions |
| P2 | Nautilus helper | Dispatch script depends on Foot, mise shims and many CLI utilities | Port helper and validate optional command availability individually |
| P2 | Theme hooks | OmaZed hook and OWE Unix-socket refresh hook | Recreate event hooks in a Voidarchy theme workflow or omit |

Detailed source and findings: snapshots/quickshell-dependency-audit.txt.

## Host contract implementation gates

1. Host skeleton and XDG config persistence (versioned schema, safe fallback, atomic writes).
2. Manifest/registry discovery and validation (canonical paths, explicit plugin kinds, namespace and activation policy).
3. Versioned plugin API with scoped facades and explicit mutation callbacks.
4. Bar widget registry and settings metadata schema.
5. Service lifecycle, `keepLoaded`, shutdown/reload behavior and external helper supervision under runit.
6. Minimal compatibility modules for selected plugin imports only.
7. Low-risk plugin ports and clean-session validation.
8. Bitwarden/SSH-agent and Hello Lock only after separate security/session designs.

See [QUICKSHELL_HOST_CONTRACT.md](QUICKSHELL_HOST_CONTRACT.md) for source-level findings and the test plan. Scoped APIs are not a QML security sandbox.
