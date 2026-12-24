# Running Claude Code under nono

Three profiles + one launcher script. macOS. Validated 2026-07.

## Profiles

`claude-code-base.jsonc` — extends the built-in `claude-code` (so the **keychain**,
git config, runtimes, and workdir-rw are inherited). Everything except egress:

- `filesystem.read`: `~/.local/share/mise` (mise tools), `~/.config/gh`,
  `~/.config/glab-cli`
- `filesystem.write`: `~/workspace`
- `filesystem.allow`: `~/.npm` (npx), `~/.nono-share`
- `network.open_port`: `9222` (browser CDP), `5037` (adb), `8787` (headroom)
- `command_policies`: `{}` (NOT `null` — see gotchas)

`claude-code-hardened.jsonc` — base + the egress filter. **The default.**

- `network.network_profile`: `claude-code` (LLM APIs, registries, github/gitlab, docs)
- `network.allow_domain`: supabase + nono registry hosts

`claude-code-open.jsonc` — base, nothing added: no proxy runs, so **any host is
reachable**. Filesystem confinement and policy groups are unchanged.

Why base + two siblings, rather than `open` extending `hardened` and switching the
filter off? nono's merge rules make that impossible: array fields like `allow_domain`
are *appended* down the chain and a child can never remove an inherited entry, and
**any** non-empty `allow_domain` turns the default-deny proxy on. `network_profile`
is the one null-clearable field, but clearing it alone would leave the 4 inherited
`allow_domain` entries as the *entire* allowlist — stricter, not open. So the
unfiltered profile must never inherit the filter in the first place.

There is **no nono CLI flag** for "unrestricted network". The network flags are
`--block-net`, `--network-profile <name>`, `--allow-domain`, and the port flags —
all of which only ever *narrow* egress. Unfiltered means: pick a profile with no
`network_profile` and no `allow_domain`.

## Launcher (`~/.local/bin/nono-claude`, chezmoi'd)

`nono-claude` (hardened, default) and `nono-claude-open` (a symlink to it,
unrestricted egress) differ only by profile, picked from the name they are run
as. Both run `nono run [grants] --profile <profile> -- claude
--dangerously-skip-permissions "$@"` in the current pane; on exit you are back at
your shell. It is a script, not a shell function, so Rex can restore it (see
**Rex session restore** below).

- `--trust-proxy-ca`: lets Go tools (`gh`) trust nono's TLS-intercepting proxy.
  Hardened only — under `claude-code-open` no proxy runs, so there is no CA to trust
  and TLS goes direct.
- `--allow-unix-socket "$SSH_AUTH_SOCK"`: ssh-agent for commit signing (dynamic
  launchd path, so it can't live in the profile).
- `HERDR_AGENT=claude` (when inside herdr) + the `$HERDR_SOCKET_PATH` grant:
  screen-manifest detection through the nono wrapper, plus the stock claude
  integration for session resume -- see **herdr agent detection** below.
- **No `--allow-cwd`**: the profile grants `$WORKDIR` (the cwd) read+write
  itself, so the grant is declarative instead of depending on the invocation.
  `workdir.access` only sets the level that `--allow-cwd` would have used --
  and `"none"` there was a no-op, since nono treats it as unset and the
  built-in `claude-code` profile's `ReadWrite` wins (`nono profile show`).
- `--dangerously-skip-permissions`: safe because **nono is the boundary**;
  containment = the profile's grants + the egress filter.

**Always `cd` into a project first** — never launch from `$HOME` (cwd would
overlap nono's state root `~/.local/state/nono` and be refused). With the
`$WORKDIR` grant this matters more, not less: from a parent dir you grant that
whole tree read+write.

## herdr agent detection

nono keeps claude on an **inner pty**, so herdr's foreground-process detection
sees `nono`, not `claude` (`herdr pane process-info` confirms: `argv0: nono`).

**Solved upstream in herdr 0.7.5** — one env var, `HERDR_AGENT=claude`, set by
the launcher:

> Added macOS support for the `HERDR_AGENT=<agent>` foreground-process hint,
> allowing agents hidden behind host-visible wrappers such as `nono` to use the
> named agent's screen manifest. (#679)

Verified 0.7.5, 2026-07, on a nono pane with **no hook and without granting the
herdr socket**: `agent: claude`, `screen_detection_skipped: false`,
`matched_rule: live_prompt_box`, correct state. States now come from the claude
screen manifest (fetched into `~/.local/state/herdr/agent-detection/remote/`).
Under nono the OSC title reads `⠐ nono` rather than `✳ Claude Code`, but the
braille-spinner prefix is what `osc_title_working` matches.

The stock claude integration (`~/.claude/hooks/herdr-agent-state.sh`, v10 as of
herdr 0.9.3) reports the session id, so `herdr agent list` shows it. The 0.7.4
pushed-state workaround (`herdr-nono-lifecycle.sh`, `HERDR_CLAUDE_LIFECYCLE`)
was removed on 2026-09-30; it lives in git history.

### The herdr socket is a sandbox escape (accepted)

`--allow-unix-socket "$HERDR_SOCKET_PATH"` is not read-only. The herdr API can
`pane split` + `pane run`, and the new pane's shell is spawned by the herdr
server **outside nono**, so any sandboxed agent can run host commands through
herdr. Accepted deliberately (2026-09-30): the socket carries session identity
and the herdr skill (agents watching and prompting other sessions), and
`--dangerously-skip-permissions` + egress filtering already set the trust
model. To close it, drop `herdr_grant` from `nono-claude` / `_nono-codex`;
detection still works through `HERDR_AGENT`. Upstream tracks per-caller socket
authorization as an idea (herdrdev/herdr discussion #514); nothing has shipped.

### Herdr launches go through nono

Herdr's native restore (`claude --resume <id>`) and `herdr agent start --kind
claude` both type a bare `claude` into the pane's interactive zsh. The `claude`
function in `~/.zshrc` routes that to `$HERDR_CLAUDE_LAUNCHER` (per machine, in
`~/.zsh.d`; default `nono-claude-open`)
whenever `HERDR_ENV=1` and the shell is not already sandboxed (`NONO_CAP_FILE`
unset), so restored and started agents come back sandboxed. Verified
2026-09-30: `agent start` and a typed `claude --resume <id>` both ran
`nono run --profile <launcher's profile> -- claude --dangerously-skip-permissions`.
`command claude` bypasses it. `herdr-dispatch` (`~/.local/bin`) wraps the
same flow with naming, placement and a choice of launcher.

Debugging: `herdr agent explain <pane> --json`, `herdr pane get <pane>`,
`herdr pane process-info --pane <pane>`. Get a pane id from `herdr agent list`
(its output is already JSON) filtered by `cwd`. Beware: `pane.report_agent`
returns `{"type":"ok"}` even when a report is silently dropped (verify with
`herdr pane get`); `pane.clear_agent_authority` unsticks a pane whose
`agent_session` holds lifecycle authority.

## Writable launch files (accepted)

Sessions can write `~/.config/nono/profiles` (the `~/.config` grant overrides the
read-only one), `~/.local/bin/nono-claude`, `~/.zshrc` and the chezmoi source. An
agent could therefore change its own sandbox, or code later run outside it. Accepted
deliberately (2026-12-24): nono guards against accidents here, not against a hijacked
agent. To close it, deny writes to those paths and edit dotfiles outside nono.

## Per-workflow

| Workflow | What it needs |
| --- | --- |
| **Commit signing** | git `gpg.format=ssh`, `user.signingkey` = inlined `ssh-ed25519 …`. Key-safe: ssh-agent socket only, no `~/.ssh` read. Verify locally with `gpg.ssh.allowedSignersFile`. |
| **gh / glab** | Inherited keychain (gh token) + `~/.config/glab-cli` (glab file token). Works via the alias (`--trust-proxy-ca`). |
| **Browser visual checks** | Host Chrome on demand: `touch ~/.cache/nono-gui/start` makes the launchd job `local.host-chrome` open a visible Chrome outside nono with CDP on 9222 and its own profile in `/tmp`; `chezmoi apply` installs and loads the job. Project `.mcp.json`: `playwright` as **stdio** with `--cdp-endpoint=http://localhost:9222 --isolated` (not `type:http`: Claude's HTTP MCP client is broken, #45368). `--isolated` gives each session its own cookies; without it, sessions share them. `open_port 9222` (profile). |
| **Electron apps (e.g. Playwright `_electron` e2e)** | `unsafe_macos_seatbelt_rules` in `agent-common` (file-issue-extension, iokit RootDomainUserClient, mach-register for Chromium port rendezvous; nolabs-ai/nono#1442). Electron must also run with `--no-sandbox`: Chromium Seatbelt cannot nest inside nono. Symptom without the rules: `sandbox_extension_issue_file_to_process failed`, exit 139, while `nono why` says ALLOWED. |
| **Android** | The emulator boots inside nono. `.mcp.json`: `mobile` = mobile-mcp stdio. `MOBILECLI_HOME` (profile) moves its state folder to `~/.cache/mobilecli`, since the default `~/.mobilecli` is not granted. `open_port 5037` (profile). |
| **iOS** | `xcrun simctl boot` and `simctl` screenshots work inside nono. mobile-mcp finds simulators by reading CoreSimulator's `Devices/*/device.plist`, allowed by a narrow Seatbelt rule in `agent-common`. Xcode builds do not work under nono (SwiftPM's sandbox cannot nest): build outside. |
| **Remote MCP (e.g. Supabase)** | Add the MCP host AND its OAuth host to `network.allow_domain` (e.g. `mcp.supabase.com` + `api.supabase.com`). Mismatched subdomain = "credentials rejected on reconnect". |

## Gotchas

- **Launch from a project dir**, not `$HOME` (state-root overlap).
- `nono profile init --full` writes `command_policies: null`, which its own parser
  rejects — change to `{}`. (The minimal extend-only profile avoids this.)
- **`ps` (setuid) fails** under nono; ccstatusline degrades gracefully, so the
  statusline still renders. No fix needed.
- **Claude's own OAuth needs the keychain** — that's why this profile *inherits*
  the keychain grant rather than denying it. Fully keychain-free requires
  `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`).
- **`~/.claude.json.tmp.<pid>` write** is denied (atomic config save) but
  non-fatal; grant `write_file` if settings stop persisting.
- Egress filtering (`network_profile`) is the real containment under
  `--dangerously-skip-permissions`; keep it on (or tighten to `minimal`).

## nono cheatsheet

```bash
nono why --profile claude-code-hardened --path <p> --op read   # why allowed/denied
nono run ... -v -- <cmd>                                        # show all grants + denials
nono profile show claude-code-hardened                         # resolved policy
# unblock loop: read the denial -> add --read/--allow/--open-port -> persist to profile
```

## Rex session restore

Rex restores a pane's program only from a resume command it trusts, and it never
trusts claude running under a wrapper such as nono. Its own Claude hook also
cannot run inside the sandbox (executing the `rex` binary is denied). So in Rex
(`OSC7577_TOKEN` set, not inside herdr) the launcher:

- execs nono under its own name (`exec -a nono-claude-open`), keeping its pid;
- passes claude a SessionStart hook (`--settings`) that runs `nono-claude
  --rex-report` inside the sandbox and writes an OSC 7577 report of
  `nono-claude-open --resume <uuid>` to the pane's pty (hooks have no
  controlling tty, hence `NONO_REX_TTY`). It fires on startup, resume and
  `/clear`, so the record follows the current session.

`~/.config/rex/init.lua` trusts exactly `nono-claude[-<x>] --resume <uuid>`,
with no flags: one rule per `~/.local/bin/nono-claude-*` present at `chezmoi apply`
(a new machine-local symlink needs a re-apply). Extra launch arguments are not restored. Check a pane with
`rex block call -b "$REX_BLOCK" program_resume_records`: expect `trusted: true`,
`rule: nono-claude-open`. `untrusted_reason: program_differs` means Rex stopped
matching the owner by argv[0], and the `exec -a` trick needs replacing.

Rex restores through `zsh +m -ilc`, so the launcher inherits whatever process
group `~/.zshrc` leaves the shell in. A pane stuck at "Applying sandbox..." after
a restart, with `ps -o pid,pgid,tpgid,stat` showing state `T` and pgid != tpgid,
means something in zsh startup ran `setopt monitor` (see `draws-prompt` in
`~/.zshrc`, which keeps powerlevel10k out of that shell for this reason).

Anything else that should survive a restart needs the same two things: a
launcher that reports itself and a `resume.trust` rule. `~/.local/bin/headroom-proxy`
is the small case: it sets the proxy's env vars, writes the report, and execs
headroom under its own name. A command typed with an env prefix
(`VAR=1 headroom proxy`) is never restored.
