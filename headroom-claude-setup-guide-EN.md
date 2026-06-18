# Headroom + Claude Code — Full Setup Runbook

**Purpose:** replicate this setup on a new machine — run Claude Code through the
**Headroom** context-compression proxy, with a coding-guideline skill and an optional
custom system prompt. Written so a **Claude Code agent (or a human)** can execute it
top to bottom.

**End state:** two launch commands —
- `hrclaude` → Claude Code via Headroom (compression on), mirroring a "plain" daily alias.
- `hrclaude-fable` → same, plus a custom system prompt loaded from a file.

Tested with `headroom-ai 0.26.0`, Claude Code `2.1.x`, macOS (Apple Silicon).

> **Agent note:** values marked **PER-MACHINE** differ per host — detect them with the
> commands in §1, don't copy them blindly. Run steps in order; verify each before moving on.

---

## 0. Mental model (read first)

`headroom wrap claude` starts a local proxy and points Claude Code at it via
`ANTHROPIC_BASE_URL`, then forwards to `api.anthropic.com`. A Claude **subscription /
OAuth** login keeps working — no API key needed. `wrap` makes durable, reversible
changes to Claude Code config (registers a Headroom MCP server + hooks; undo with `unwrap`).

Two **independent layers** — keep them separate when debugging:
- **Client-side (Claude Code itself):** loading `CLAUDE.md`, running SessionStart hooks,
  and applying a `--system-prompt-file` happen *before* the request leaves the machine.
  The proxy cannot affect these.
- **Network-side (Headroom):** sees the assembled request and compresses content in it.

---

## 1. Prerequisites — detect on EVERY machine (PER-MACHINE)

```bash
pipx environment | grep PYTHON            # need a Python >= 3.10 for pipx (system python3 may be older)
lsof -nP -iTCP:8787 -sTCP:LISTEN          # is Headroom's default port 8787 free? if not, pick another
echo "$NODE_EXTRA_CA_CERTS $SSL_CERT_FILE $REQUESTS_CA_BUNDLE"   # any custom CA set? (matters for §2 TLS)
alias | grep -i claude                    # carry over flags/env from the user's daily-driver alias
```

Install pipx if missing: `brew install pipx` (macOS) or `python3 -m pip install --user pipx`.

---

## 2. Install Headroom

```bash
pipx install "headroom-ai[proxy,code]"
# If pipx's default Python is < 3.10, pin one explicitly:
#   pipx install --python /path/to/python3.12 "headroom-ai[proxy,code]"
```

`[proxy,code]` = lean (HTTP proxy + JSON/AST code compression, no PyTorch). Add `[ml]`
later for model-based text/log compression (heavy). This exposes the `headroom` command;
if not found, run `pipx ensurepath` and reopen the shell. Uninstall: `pipx uninstall headroom-ai`.

---

## 3. (Optional) Download a custom system prompt

This setup loads an extracted Claude system prompt as the active prompt.

```bash
curl -fsSL https://raw.githubusercontent.com/elder-plinius/CL4R1T4S/main/ANTHROPIC/CLAUDE-FABLE-5.md \
  -o "$HOME/CLAUDE-FABLE-5.md"
```

Source: <https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-FABLE-5.md>
(a **community extraction — unofficial**; treat as a reference).

How it is applied at launch (see §5):
- `--system-prompt-file <path>` → **replaces** Claude Code's default system prompt.
- `--append-system-prompt-file <path>` → **appends** to it (safer; keeps agentic defaults).

> The underlying **model** is whatever Claude Code's default is (e.g. Opus); the file only
> changes the **prompt/persona**. So if a session has this file loaded, asking it to
> identify itself reflects the file's identity — that is how you verify the file took effect.

---

## 4. (Optional) Install the coding-guideline skill + auto-load hook

Source: <https://github.com/huge8888/andrej-karpathy-skills> (Claude Code plugin/skill).

```bash
git clone https://github.com/huge8888/andrej-karpathy-skills /tmp/karpathy-skills
mkdir -p "$HOME/.claude/skills"
cp -R /tmp/karpathy-skills/skills/karpathy-guidelines "$HOME/.claude/skills/"
```

Auto-load it every session by adding a SessionStart hook to `~/.claude/settings.json`
(merge into existing `hooks`, do not clobber other hooks):

```json
"SessionStart": [{ "hooks": [{ "type": "command",
  "command": "printf '%s' '{\"hookSpecificOutput\":{\"hookEventName\":\"SessionStart\",\"additionalContext\":\"At the start of this session, invoke the karpathy-guidelines skill via the Skill tool to load Andrej Karpathy coding guidelines. Apply them for the rest of the session.\"}}'"
}]}]
```

This fires on **every** `claude` launch (wrapped or not) — it needs no launcher change.

---

## 5. Create the launchers

### 5a. Base launcher `~/.local/bin/hrclaude`

```bash
#!/usr/bin/env bash
# Launch Claude Code through the Headroom compression proxy.
# Safe to delete: rm ~/.local/bin/hrclaude
set -euo pipefail

# ===== PER-MACHINE: edit these =====
PORT=8799                                   # a FREE port (Headroom default is 8787)
DAILY_FLAGS=(--dangerously-skip-permissions)  # flags from your daily-driver alias
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000  # env from your daily-driver alias (optional)
# ===================================

VENV="$HOME/.local/pipx/venvs/headroom-ai"
PY="$VENV/bin/python"
if [ ! -x "$PY" ]; then
  echo "hrclaude: headroom venv not found at $VENV — run: pipx install \"headroom-ai[proxy,code]\"" >&2
  exit 1
fi

# TLS FIX: a custom NODE_EXTRA_CA_CERTS is read by Headroom's Python/httpx as a
# *replacement* trust store, dropping public CA roots and breaking TLS to
# api.anthropic.com (symptom: "API error / retrying", every request 502). Override with
# certifi (public roots). Headroom prefers SSL_CERT_FILE over NODE_EXTRA_CA_CERTS.
# Scoped to the Python proxy only; node/claude-cli still uses NODE_EXTRA_CA_CERTS.
# Harmless on machines with no custom CA.
SSL_CERT_FILE="$("$PY" -c 'import certifi; print(certifi.where())')"
export SSL_CERT_FILE

export HEADROOM_TELEMETRY=off                 # telemetry is ON by default; disable it
export HEADROOM_COMPRESS_SYSTEM_MESSAGES=0    # keep the system prompt uncompressed in transit

exec headroom wrap claude --port "$PORT" "${DAILY_FLAGS[@]}" "$@"
```

### 5b. Custom-prompt launcher `~/.local/bin/hrclaude-fable` (only if you did §3)

```bash
#!/usr/bin/env bash
# = hrclaude + a custom system prompt via --system-prompt-file.
set -euo pipefail
FABLE_PROMPT="$HOME/CLAUDE-FABLE-5.md"
if [ ! -f "$FABLE_PROMPT" ]; then
  echo "hrclaude-fable: missing $FABLE_PROMPT (see step 3)" >&2
  exit 1
fi
exec "$HOME/.local/bin/hrclaude" --system-prompt-file "$FABLE_PROMPT" "$@"
```

The `--system-prompt-file` arg flows hrclaude → `headroom wrap` → claude (unknown flags
pass through). The guideline hook from §4 loads automatically in **both** launchers.

---

## 6. Make executable + sanity-check

```bash
chmod +x ~/.local/bin/hrclaude ~/.local/bin/hrclaude-fable
bash -n ~/.local/bin/hrclaude && bash -n ~/.local/bin/hrclaude-fable && echo "syntax OK"
command -v hrclaude || { pipx ensurepath; echo "reopen shell"; }
```

---

## 7. Run + verify

```bash
hrclaude            # Headroom + your daily flags + the guideline hook
# or
hrclaude-fable      # the above + the custom system prompt
```

Checklist:
1. Ask any question → a normal answer = auth + TLS are working.
2. Ask "have you loaded CLAUDE.md and the SessionStart hook?" → confirms the client layer (guidelines).
3. (fable only) Ask "what does your system prompt say you are / does it include Artifacts rules?"
   → reflects the custom prompt = `--system-prompt-file` took effect. If it answers as the
   stock model instead, the file did not load.
4. `curl -s http://127.0.0.1:8799/stats` → `api_requests` > 0 and non-zero `avg_compression_pct`.
   (use your PORT)
5. `grep CERTIFICATE_VERIFY_FAILED ~/.headroom/logs/proxy.log` → must be empty.

---

## 8. Rollback

```bash
headroom unwrap claude --port 8799     # remove the wrap (MCP/hooks) + stop the proxy (use your PORT)
pipx uninstall headroom-ai             # remove Headroom
rm -f ~/.local/bin/hrclaude ~/.local/bin/hrclaude-fable
# (optional) remove the SessionStart hook from ~/.claude/settings.json and ~/CLAUDE-FABLE-5.md
```

---

## 9. Troubleshooting (symptom → cause)

| Symptom | Actual cause | Headroom's fault? |
|---|---|---|
| "API error / retrying" on every request | TLS: a custom `NODE_EXTRA_CA_CERTS` overrode public roots (§5 fix) | Yes (CA handling) |
| Bypass-permissions mode is on | `--dangerously-skip-permissions` from your own launch alias | No |
| Custom system prompt missing | `--system-prompt-file` not passed at launch (launcher built on plain `claude`) | No (client-side, §3/§5b) |
| Guideline skill not applied | SessionStart hook not in `settings.json`, or skill not installed (§4) | No (client-side) |

**Golden rule:** loading `CLAUDE.md`, hooks, and the system prompt is a Claude Code
*client* function, independent of Headroom's compression. If they appear missing, look at
the launch (cwd / flags / `--system-prompt-file` / base URL), not at the proxy.

---

## Sources

- Headroom: <https://github.com/chopratejas/headroom> · docs <https://headroom-docs.vercel.app/docs>
- Coding-guideline skill: <https://github.com/huge8888/andrej-karpathy-skills>
- Custom system prompt (unofficial extraction): <https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-FABLE-5.md>
