# Omarchy source-machine inventory

- Snapshot date: **2026-12-02**
- Host: `omarchy`
- User home: `/home/osiris`
- Distribution: Omarchy 4.5.0 (Arch-based)
- Purpose: source inventory for the Voidarchy rebuild
- Scope: read-only inspection; no host configuration changed

## 1. Hardware

| Component | Observed / recorded value |
|---|---|
| Laptop | Dell Latitude 5480 |
| CPU | Intel Core i5-7300U, 2 cores / 4 threads |
| RAM | 32 GiB |
| GPU | Intel HD Graphics 620 (`i915`) |
| Wi-Fi | Intel Wireless-AC 8265 (from the reinstall guide) |
| Ethernet | Intel interface `enp0s31f6` |
| SSD | WD Green 2.5-inch, 1 TB SATA |
| Firmware | UEFI; BIOS 1.39.0 (recorded previously) |
| TPM | TPM 2.0 present |
| Battery | BAT0 detected; 74% at inventory time |

**Correction:** the live disk report identifies a WD Green 2.5-inch SATA drive, not an NVMe drive. The older guide's NVMe wording should not be carried forward.

## 2. OS, kernel and boot

| Area | Current source system |
|---|---|
| OS | Omarchy 4.5.0 / Arch Linux |
| Kernel | `7.2.15-4-omarchy` |
| Init/service manager | systemd 262 |
| Login manager | SDDM |
| Wayland compositor | Hyprland |
| Session integration | UWSM |
| Shell | zsh |
| Bootloader | Limine 12.9.4 |
| Kernel delivery | UKI via systemd-stub |
| Root encryption | LUKS2 |
| Root filesystem | Btrfs |
| ESP | `/boot`, VFAT, 2 GiB |
| TPM | Measured UKI / measured OS reported by bootctl |
| Plymouth | Enabled in the current boot flow |

Live root mount: `/dev/mapper/root[/@]`, Btrfs with `noatime,compress=zstd:3,ssd,space_cache=v2`.

Btrfs subvolumes observed:
- `/@` mounted at `/`
- `/@home` mounted at `/home`
- `/@pkg` mounted at `/var/cache/pacman/pkg`
- `/@log` mounted at `/var/log`

The current kernel command line includes LUKS mapping, Btrfs root subvolume, resume offset, Plymouth/silent boot options, `initramfs_async=0`, and systemd console configuration. Do not copy the command line verbatim to Void: boot/initramfs semantics must be redesigned.

## 3. Desktop and user interface

### Hyprland

User configuration is Lua-based and lives in `~/.config/hypr/`. The snapshot records these files:

- `hyprland.lua`
- `autostart.lua`
- `bindings.lua`
- `input.lua`
- `looknfeel.lua`
- `monitors.lua`
- `single-window-border.lua`
- `hyprsunset.conf`
- `xdph.conf`

Several timestamped backup files are also present. They are historical copies, not canonical configuration. Select the current versions during the later port; do not bulk-copy every backup.

### Quickshell

- Version: Quickshell 0.3.2, distributed by Omarchy.
- Omarchy's shell implementation is under `/usr/share/omarchy/shell`.
- User shell configuration is under `~/.config/omarchy/`, notably `shell.json` and `shell.toml`.
- User-installed plugin directories are under `~/.config/omarchy/plugins/`.
- There is no standalone `~/.config/quickshell/` tree in the observed layout.
- The source implementation and Omarchy APIs are coupled; port the shell and plugins as separate layers.

User plugin directories observed:
- `akshar.radio-atlas`
- `harshith.system-monitor`
- `hello-lock`
- `io.github.elevate08.qs-bitwarden-cli`
- `io.github.sahzudin.omawall`
- `io.github.shivamnarkar47.omarchy-hotspot`
- `jim.ollama-chat`
- `kb2uka.port-doctor`
- `omaplug`
- `osiris.dcmcp-toggle`
- `osiris.lan-observatory`
- `osiris.media`
- `vinicgobbi.clipboard`
- `wian47.removable-drives`

Two hidden `.osiris.media` backup directories were present and are excluded from the active plugin list.

### Other desktop components

Configuration directories observed include Alacritty, Foot, Ghostty, Kitty, MPD, MPV, Rmpc, Discord, Bitwarden, Brave, Chromium, Firefox/Mozilla, Zed, Neovim, mise, Yazi, LazyGit, Nautilus, Thunar, and multiple developer CLIs. This is a directory inventory, not an instruction to migrate every application.

## 4. Networking and firewall

### Current services and devices

- NetworkManager enabled and running.
- iwd enabled and running.
- systemd-resolved enabled and running.
- UFW enabled (unit file present).
- Tailscale enabled and running.
- Ethernet interface: `enp0s31f6`.
- Wi-Fi interface: `wlan0` (radio was disabled at inventory time).
- Tailscale interface: `tailscale0`.

### Network configuration files observed

NetworkManager drop-ins:
- `/etc/NetworkManager/conf.d/10-wifi-backend.conf`
- `/etc/NetworkManager/conf.d/20-laptop-priority.conf`
- `/etc/NetworkManager/conf.d/30-wifi-powersave.conf`
- `/etc/NetworkManager/conf.d/40-dns-systemd.conf`
- `/etc/NetworkManager/conf.d/99-unmanaged-ap0.conf`
- Omarchy-provided connectivity and Wi-Fi power-save files.

systemd-resolved drop-ins:
- `/etc/systemd/resolved.conf.d/10-disable-multicast.conf`
- `/etc/systemd/resolved.conf.d/20-docker-dns.conf`
- `/etc/systemd/resolved.conf.d/99-omarchy-encrypted-dns.conf`

sysctl files include:
- `/etc/sysctl.d/90-omarchy-arp.conf`
- `/etc/sysctl.d/90-omarchy-file-watchers.conf`
- `/etc/sysctl.d/99-omarchy-network-tuning.conf`
- `/etc/sysctl.d/99-omarchy-sysctl.conf`
- `/etc/sysctl.d/99-sysrq.conf`

Live values observed:
- TCP congestion control: `bbr`
- Default qdisc: `fq`

The reinstall guide specifies UFW rules for LocalSend on TCP/UDP port 53317. Preserve that requirement when implementing the firewall on Void. Do not copy UFW's generated rules blindly.

## 5. Storage, memory and power

- Root and home use Btrfs on encrypted LUKS2.
- zram device: `/dev/zram0`, 31.2 GiB, zstd, swap priority shown as the active swap.
- `systemd-oomd` enabled.
- `fstrim.timer` enabled.
- Snapper cleanup timer enabled.
- No active sched_ext scheduler: `/sys/kernel/sched_ext/state` reported `disabled`.
- BORE/sched_ext support and optional sched_ext experiments are described in the reinstall guide; do not assume sched_ext is active.
- Power management uses `power-profiles-daemon`; `thermald` is enabled.
- The guide records a battery charge threshold target of 50–75%; verify the firmware state independently before treating it as active.

Btrfs scrub timers were not visible in the enabled-unit snapshot; verify their status before migration.

## 6. Package management

Snapshot counts:
- 347 explicitly installed pacman packages.
- 11 foreign/AUR packages.
- 68 current mise-managed tools (including lazy entries).

Package ownership is deliberately split:
- pacman: system/base packages and tools needed by root, system services, hooks, and AUR build dependencies.
- AUR: packages absent from official repositories.
- mise: user-level CLIs and runtimes that are self-updated.

The source guide explicitly warns that Node/npm/npx overlap between pacman and mise is intentional and should not be removed blindly.

Raw snapshots:
- [Explicit pacman packages](snapshots/pacman-explicit.txt)
- [Foreign/AUR packages](snapshots/pacman-foreign.txt)
- [mise current tools](snapshots/mise-current.txt)

These are source-machine manifests, not a Void package installation list. Each package must be mapped to Void's repositories, xbps-src, language package managers, or omitted with a reason.

## 7. Enabled services

System enabled units and currently running services are captured in `snapshots/`. Important active system services include:

- NetworkManager, iwd, systemd-resolved
- Tailscale
- UFW
- SDDM
- power-profiles-daemon, thermald
- systemd-oomd
- sshd
- Bluetooth
- Docker socket
- Limine/Snapper integration

Enabled user services include:
- MPD, MPD MPRIS, MPD Discord RPC
- PipeWire / PipeWire Pulse / WirePlumber
- Omarchy sleep-lock and crash-watch helpers
- Bitwarden/SSH agent-related sockets
- Superwhisper
- user timers and utility services

**runit migration rule:** preserve service purpose, not systemd unit names. User services and socket activation need explicit replacements or a documented decision.

## 8. Personal tooling and services

Observed user-level tools/configuration include:
- mise
- GitHub CLI and developer CLIs (Codex, Claude, OpenCode, Kiro and others)
- Zed, Neovim
- Yazi, LazyGit
- MPD + Discord RPC
- Tailscale
- Bitwarden CLI and Quickshell Bitwarden integration
- LocalSend
- Cloudflare / Wrangler and Google Cloud CLI configuration
- local network observability plugin

Do not copy credential stores, browser profiles, SSH directories, Bitwarden vault data, cloud credentials, or application session databases into this repository.

## 9. Explicit exclusions

The inventory does **not** include:
- `~/.ssh`, private keys, `authorized_keys`
- Bitwarden data, session tokens, API keys, cloud credentials
- NetworkManager connection profiles or Wi-Fi passwords
- Browser profiles, cookies, session stores
- Discord IPC/runtime data
- Personal documents or media
- Full `/etc` configuration contents
- Full user configuration directories

Only filenames, package manifests, service names, and non-secret system facts are tracked at this stage.

## 10. Source material

1. Live read-only inspection of the Omarchy host on 2026-12-02.
2. User's `OMARCHY_REINSTALL_GUIDE.md`, last reviewed 2026-11-14.
3. Prior project notes about the Dell Latitude 5480, boot chain, SSH/Bitwarden, Quickshell customizations, and MPD Discord RPC.

Where live output and older guide wording conflict, the live host snapshot takes precedence. Historical or not-yet-reverified details are marked as such.

## 11. Additional customization paths (second pass)

A second read-only pass expanded the path inventory beyond package and service state. The exact names, file types, permissions, and symlink targets are recorded in `snapshots/customization-paths.txt`; file contents were not collected.

Additional areas confirmed on the live host:
- Initramfs hooks and presets: `/etc/mkinitcpio.conf.d/`, `/etc/mkinitcpio.d/`.
- Package-triggered boot integration: `/etc/pacman.d/hooks/` (including the Limine/mkinitcpio hook).
- Hardware and kernel tuning: `/etc/modprobe.d/`, `/etc/udev/rules.d/`, `/etc/sysctl.d/`.
- NetworkManager behavior: `/etc/NetworkManager/conf.d/`.
- System-level service overrides: `/etc/systemd/system/*.service.d/` and related drop-ins.
- User/session integration: `/etc/systemd/user/`, `~/.config/systemd/user/`, `~/.config/autostart/`, and `~/.config/environment.d/`.
- Local executable overrides/helpers: `/usr/local/bin/`, `~/.local/bin/`, `~/.local/libexec/`, and selected scripts in `~/bin/`.
- Omarchy command integration: `/usr/share/omarchy/bin/` and `/usr/share/omarchy/shell/` (package-owned implementation; not a user config directory).

Migration implication: the port must account for more than enabled services. Pacman hooks, initramfs configuration, systemd drop-ins, autostart entries, environment.d variables, and local helper executables may each encode behavior that must be translated or intentionally discarded for Void/runit.

The second pass also confirmed user-managed Omarchy hook directories under `~/.config/omarchy/hooks/` (`battery-low.d`, `font-set.d`, `post-boot.d`, `post-update.d`, `pre-refresh-pacman.d`, and `theme-set.d`). One non-sample hook file, `font-set.d/omazed`, is present; its behavior was not inspected in this path-only pass. Historical shell/plugin backups are excluded from the canonical plugin/config inventory.

## 12. Third-pass paths: boot integration, security policy and desktop session

A third read-only pass recorded additional path metadata in `snapshots/third-pass-paths.txt`. It found:
- Kernel-install integration: `/etc/kernel/cmdline` and package-owned hooks in `/usr/lib/kernel/install.d/` (`mkinitcpio`, depmod, loader-entry and UKI-copy hooks).
- SSH daemon drop-in: `/etc/ssh/sshd_config.d/99-archlinux.conf`.
- Global XDG autostart entries under `/etc/xdg/autostart/`, including Fcitx5, accessibility, print applet, and Limine/Snapper notifications.
- tmpfiles rules: `/etc/tmpfiles.d/omarchy-nopasswd-sudo.conf` and `/etc/tmpfiles.d/omarchy-zswap.conf`. These need a security and behavior review before any port; do not reproduce sudo policy blindly.
- Additional integration paths: `/etc/docker/daemon.json`, Bluetooth, thermald, D-Bus system policy, Polkit vendor rules, Snapper templates/configs, cron and logrotate.
- User session integration: local `.desktop` launchers, a user D-Bus service for Fcitx5, and systemd timer state under `~/.local/share/systemd/timers/`.
- Selected shell/session config paths: `.zshrc`, `.zshenv`, `.profile`, `.bashrc`, `.bash_profile`, `.XCompose`, GTK, XDG portal, MPD, WirePlumber and terminal configuration directories.

The ESP is mounted at `/boot` as VFAT, but its contents are not readable to the unprivileged inventory process because of mount permissions. Its file-level inventory remains outstanding and would require a narrowly scoped privileged read-only listing. No privileged command was run.

Metadata for `/etc/fstab`, `/etc/crypttab`, locale, hostname, resolver and related top-level files was recorded; their contents were deliberately not read. NetworkManager connection profiles, cryptsetup key stores, package-manager GPG private state, browser profiles and application credential stores were excluded.

## 13. Registered personalized configuration paths

The paths listed in `snapshots/personal-config-paths.txt` are now registered for the next content/dependency audit. This is a path registry only: no configuration contents were copied or inspected in this step. The registry records existence and filesystem type/permissions for:
- `~/.config/hypr/`
- `~/.config/omarchy/shell.json` and `shell.toml`
- `~/.config/omarchy/themes/` and `plugins/`
- `~/.zshrc`, `~/.zshenv`, and `~/.profile`

## 14. Registered shell and session integration paths

`snapshots/shell-session-paths.txt` records existence, type, permissions, and selected immediate child names for shell startup files, XCompose, environment overrides, XDG autostart, portal/GTK configuration, and user script directories. This is metadata-only; file contents have not been collected. Review before porting to distinguish shell initialization, session environment, desktop autostart, and executable helpers.

## 15. Registered services and automation paths

`snapshots/services-automation-paths.txt` records metadata for the user and system systemd directories and the user's helper-script directories (`~/.local/bin/`, `~/.local/libexec/`, `~/bin/`). It includes immediate entries and systemd entries through depth two, with type, permissions, and symlink targets. No unit or script contents were collected or executed in this pass.

## 16. Desktop integration registry

The desktop-integration snapshot records the theme library, system/user icon
availability, GTK/XDG portal configuration, 39 user desktop launchers, and 15
Quickshell plugin manifests. The active theme was not conclusively resolved.
GTK4 has a custom AMOLED Nautilus stylesheet; the portal preference is
Hyprland/GTK with GNOME Keyring as the Secret implementation.

The plugin manifests establish entry points and plugin kinds, but not a complete
runtime dependency set. A follow-up source audit must identify QML imports,
external executables, D-Bus interfaces, Omarchy shell APIs, services and package
dependencies before adapting plugins to Void. Do not copy the vendor Omarchy
shell wholesale.


## 17. Deep Quickshell and desktop dependency audit

The detailed dependency map is in snapshots/quickshell-dependency-audit.txt. It covers 15 active user plugins, 296 plugin source files, the 227-file vendor shell, QML imports, helper binaries, D-Bus interfaces, environment dependencies and the main migration blockers.

The largest blocker is the Omarchy-specific qs.Commons and qs.Ui QML API, which is injected by the long-running shell host. Plugins are not standalone widgets: the host owns plugin discovery, shared service instances, config persistence, bar/panel APIs, lifecycle and reload. A Voidarchy-compatible shell API/adapter is required before plugin migration.

The active theme is tokyo-night. GTK4 uses a custom opaque AMOLED-black Nautilus stylesheet. XDG portal preference is Hyprland/GTK with GNOME Keyring for Secret. There are 39 user launchers; several call Omarchy helper commands or local helper scripts. omarchy-nautilus-helper and start-freellmapi are now included in the dependency review.

## 18. Quickshell host contract

The host-side architecture audit is documented in [QUICKSHELL_HOST_CONTRACT.md](QUICKSHELL_HOST_CONTRACT.md). It details startup/config semantics, manifest discovery and validation, plugin kinds and activation, injected/scoped APIs, bar widget registration, service lifecycle, reload behavior and the trust boundary. The key finding is that scoped QML facades are not a sandbox: third-party QML shares the Quickshell process/object environment and must be treated as trusted local code.
