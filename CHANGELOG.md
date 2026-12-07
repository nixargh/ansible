# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [1.15.0] 2026-12-07
### Added
- `codex_cli` role to install Codex CLI and manage user configuration and global instructions.
- Provision separate Linux accounts with independent Codex profiles.
- Manage default command rules and custom agent definitions in the `codex_cli` role.

## [1.14.2] - 2026-11-23
### Added
- Generate Bash and Zsh completion in the `yc_cli` role.

### Fixed
- Enable privilege escalation for `yc_cli` installation tasks.

## [1.14.1] - 2026-11-23
### Fixed
- Add Ansible task tags to the `yc_cli` role.

## [1.14.0] - 2026-11-23
### Added
- `yc_cli` role to install the Yandex Cloud CLI.

## [1.13.0] - 2026-09-01
### Added
- `snxrs` role to use opensource client for Checkpoint VPN.

## [1.12.0] - 2026-09-01
### Fixed
- `warp` add XML config template closing tag for **dict**.

### Changed
- `warp` default for **warp_enable_pmtud** change to **false**.

## [1.11.0] - 2026-08-25
### Added
- `warp` add new option **warp_enable_pmtud**. Default: **true**.

## [1.10.0] - 2026-03-25
### Added
- `telemt` role.

## [1.9.0] - 2026-01-07
### Added
- `teamspeak` role (server version 3 only).

## [1.8.0] - 2025-09-21
### Added
- `xlibre` role.

## [1.7.0] - 2025-06-16
### Changed
- `warp` add more overide options to config.

### Fixed
- `whereamifrom` path to binary at systemd service.

## [1.6.2] - 2025-06-05
### Fixed
- `whereamifrom` set explicit path to binary at systemd service.

## [1.6.1] - 2025-03-11
### Added
- `k9s` update default **k9s_version** to **0.40.7**.

## [1.6.0] - 2025-03-10
### Added
- `k9s` role.

## [1.5.2] - 2025-02-26
### Fixed
- `whereamifrom` restart of service at binary update.

## [1.5.1] - 2025-02-23
### Fixed
- `whereamifrom` typo at **install** version.

## [1.5.0] - 2025-02-19
### Added
- `whereamifrom` role.

### Changed
- `warp` disable **warp-taskbar** user systemd service by default.

## [1.4.0] - 2025-02-06
### Added
- `README.md` how to use section.
- `warp` shell completions generation.

## [1.3.0] - 2025-02-05
### Added
- `warp` role.

## [1.2.0] - 2024-05-22
### Added
- `timers` role.

## [1.0.0] - 2024-03-14
### Fixed
- **ansible-lint** errors.

### Changed
- `geesefs` adjust defaults.

## [0.3.0] - 2024-03-10
### Added
- `duplicity` role.

## [0.2.0] - 2024-02-26
### Fixed
- A bunch of mistakes.

### Added
- Create own user and group.

## [0.1.0] - 2024-02-26
### Change
- The very first version.
