# codex_cli

Installs the latest stable [OpenAI Codex CLI](https://github.com/openai/codex)
on Linux x86_64 and aarch64 using the official standalone installer. The
installer verifies release asset digests automatically. Once an executable
exists in the install directory, subsequent runs leave version selection
to the existing installation and its update mechanism.

```yaml
---
- name: Set up Codex on workstations
  hosts: workstations
  roles:
    - role: nixargh.ansible.codex_cli
      codex_cli_agents_src: "{{ playbook_dir }}/files/codex/AGENTS.md"
      codex_cli_agents_force: true
      codex_cli_config: |
        approval_policy = "on-request"
        sandbox_mode = "workspace-write"
```

Connect as the account that will use Codex. The role runs without sudo.
Ensure that the install directory is on the user's shell `PATH`. Run
`codex login` as the workstation user to authenticate.

Keep one `files/codex/AGENTS.md` alongside the playbook to share the same
global instructions across hosts. The role copies it from the Ansible
controller. Set a variable to `null` to skip managing its corresponding
file. By default, the role creates missing files and preserves existing
ones. Enable the corresponding force flag to synchronize changes. When the
role replaces a file, it saves a backup next to the original.

| Variable | Default | Description |
| --- | --- | --- |
| `codex_cli_install_dir` | `~/.local/bin` | Directory for the standalone launcher and helper executables. |
| `codex_cli_home` | `~/.codex` | User directory on the managed host. Match the user's `CODEX_HOME` if customized. |
| `codex_cli_config` | `null` | Complete TOML content for `config.toml`. |
| `codex_cli_config_force` | `false` | Replace a differing existing `config.toml`. |
| `codex_cli_agents_src` | `null` | Local source path for the global `AGENTS.md`. |
| `codex_cli_agents_force` | `false` | Replace a differing existing `AGENTS.md`. |

Use `--tags codex_cli` for the whole role, `codex_cli_install` for
installation only, or `codex_cli_configure` for user configuration only.
