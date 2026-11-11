# mise → Fedora Node migration plan

Draft. Nothing applied yet. `misc/dsh-web.service` intentionally still points at the mise Node.

## Tools installed with mise

| Tool | Version | Installed as | Replacement |
|---|---|---|---|
| Node | 24.11.1 (global) | mise core | `nodejs24-bin` + `nodejs24-npm-bin` |
| Node | 24.14.1 (`dev_tools` alias) | mise core | not needed; `obsidian-headless` runs on system Node |
| dotenvx | 2.38.2 | mise core | only if used: `npm i -g @dotenvx/dotenvx` |
| usage | 7.2.0 | mise core | drop (no references in config) |
| obsidian-headless (`ob`) | 0.0.14 | mise npm backend | `npm i -g obsidian-headless` |
| dsh | 0.2.2-rc.1 | npm (Node 24.11.1) | `npm i -g @deepseek-ai/dsh` |
| `@earendil-works/pi-coding-agent` (`pi`) | 1.5.0 | npm | `npm i -g @earendil-works/pi-coding-agent` |
| pi-acp | 0.0.34 | npm | `npm i -g pi-acp` |
| typescript (`tsc`) | 7.0.2 | npm | `npm i -g typescript` |
| typescript-language-server | 6.0.3 | npm | `npm i -g typescript-language-server` |
| wavedrom-cli | 3.2.0 | npm | `npm i -g wavedrom-cli` |
| `@anthropic-ai/sandbox-runtime` (`srt`) | 0.0.81 | npm | `npm i -g @anthropic-ai/sandbox-runtime` |
| pnpm / pnpx / yarn | corepack 0.34.7 | npm | `dnf install pnpm`; yarn only if used |
| npm | 11.21.2 | bundled with Node | bundled |

### Leftovers (installed, not in `mise/config.toml`)

| Node | Global packages | Action |
|---|---|---|
| 18.10.0 | `@angular/language-server` 16.1.8 (`ngserver`), `@angular/language-service` 16.2.12, `typescript-language-server` 4.4.1, `typescript` 6.0.3 | delete; reinstall under system Node only if the Angular LSP is still used |
| 20.20.1 | npm / corepack only | delete |
| 22.21.1 | npm / corepack only | delete |

## Install the replacement stack

```bash
sudo dnf install nodejs24-bin nodejs24-npm-bin
/usr/bin/node -v          # v24.18.0

/usr/bin/npm config set prefix ~/.local    # or omit and use sudo for /usr/local
/usr/bin/npm install -g \
  @deepseek-ai/dsh \
  @earendil-works/pi-coding-agent \
  pi-acp \
  typescript \
  typescript-language-server \
  wavedrom-cli \
  @anthropic-ai/sandbox-runtime \
  obsidian-headless

/home/hcoelho/.local/bin/dsh --version
```

Until mise is removed, an interactive `dsh` may still resolve to the mise copy; use the absolute path to check the new one.

## Update the services

- `misc/dsh-web.service` — replace the mise `PATH` and `ExecStart`:
  - `Environment=PATH=/home/hcoelho/.local/bin:/usr/local/bin:/usr/bin`
  - `ExecStart=/home/hcoelho/.local/bin/dsh web …`
- `misc/obsidian-sync.service` — replace `mise x -- ob …` with:
  - `ExecStart=/home/hcoelho/.local/bin/ob sync --continuous`

## Remove every mise mention from config

- [ ] `fish/config.fish:8` — delete `mise activate fish | source`
- [ ] `nushell/env.nu:22-23` — delete the `mise.nu` generation block
- [ ] `nushell/config.nu:15` — delete `alias pi = mise x node@24.11.1 -- pi`
- [ ] `nushell/config.nu:62-63` — delete `# mise` and `use … mise.nu`
- [ ] `nushell/mise.nu` — delete the file
- [ ] `starship/starship.toml:92` — delete `$mise\`
- [ ] `link.nu:24` — delete the `mise` row
- [ ] `misc/user-gitignore:1` — delete `mise.local.toml`
- [ ] `misc/dsh-web.service` — no mise paths left
- [ ] `misc/obsidian-sync.service` — no `mise x`
- [ ] delete `mise/` and the `~/.config/mise` symlink

Then remove the runtime and data:

```bash
mise implode -n     # dry run
mise implode
sudo dnf remove mise
rm -rf ~/.cache/mise
```

Do **not** use `mise implode --config`: `~/.config/mise` is a symlink into this repo.

## Order

1. Install Node 24 and dsh, verify `/home/hcoelho/.local/bin/dsh --version`.
2. Reinstall the tools above.
3. Update both services, restart, verify.
4. Only then remove the config, data, and package.

## Verify

```bash
/usr/bin/node -v
/home/hcoelho/.local/bin/dsh --version
/home/hcoelho/.local/bin/ob --version
systemctl --user restart dsh-web.service
journalctl --user -u dsh-web.service -n 20 --no-pager
```

`nushell/history.txt` also contains old `mise` commands; that is history, not config. Leave or delete.
