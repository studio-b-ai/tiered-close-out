# tiered-close-out

A generic, three-tier session close-out skill for Claude Code. Routes what you learned in a session to three stores — behavioral rules, operational knowledge, unfinished work — each behind an independent approval gate, plus pluggable blocking domain guards for irreversible-cost checks.

Companion essay: ["The tiered session close-out"](https://github.com/studio-b-ai/b-studio-website/blob/main/drafts/tiered-session-close-out.md) (placeholder — link will resolve once b-studio-website#20 merges).

Inspired by Kevin Bibelhausen's `rigby` skill; this is the stack-agnostic scaffold extracted from it.

## Install

```bash
git clone https://github.com/studio-b-ai/tiered-close-out ~/.claude/skills/tiered-close-out
```

That's it. Claude Code auto-loads `SKILL.md` from any folder under `~/.claude/skills/`. Trigger by saying "close out", "wrap up", "session sweep", or similar at the end of a session.

Out of the box the skill runs the summary + approval flow with stub backends. To make it useful for your stack, fill in three TODOs in `SKILL.md`.

## Customize: the three TODOs

### TODO(0) — Cross-session context lookup

Find prior sessions on the same topic so the close-out can flag recurring patterns and dedupe ingestion. Pick a backend you already have running.

### TODO(1) — Rules-store path

Where rule edits land. Default `~/.claude/CLAUDE.md`. Override if you use `~/AGENTS.md`, `.cursor/rules`, or repo-local dotfiles.

### TODO(2) — Knowledge-store search + ingest

Two functions: `search_existing(query)` for dedup, `ingest_entry(payload)` to persist.

### Three example fills

#### CLAUDE.md + claude-mem

```python
# TODO(0)
def search_prior_sessions(query):
    return subprocess.run(
        ["claude-mem", "search", "--limit", "5", "--json", query],
        capture_output=True, text=True
    ).stdout  # parse JSON list

# TODO(1)
RULES_STORE = "~/.claude/CLAUDE.md"

# TODO(2)
def search_existing(query):
    return subprocess.run(
        ["claude-mem", "search", "--collection", "knowledge", "--json", query],
        capture_output=True, text=True
    ).stdout

def ingest_entry(payload):
    subprocess.run(
        ["claude-mem", "ingest", "--collection", "knowledge",
         "--title", payload["title"], "--tags", json.dumps(payload["tags"])],
        input=payload["body"], text=True, check=True
    )
```

#### CLAUDE.md + qmd-sessions (dated markdown + ripgrep)

```python
# TODO(0)
def search_prior_sessions(query):
    out = subprocess.run(
        ["rg", "-l", "-i", query, os.path.expanduser("~/qmd/sessions/")],
        capture_output=True, text=True
    ).stdout
    return [{"path": p, "title": p.split("/")[-1]} for p in out.splitlines()[:5]]

# TODO(1)
RULES_STORE = "~/.claude/CLAUDE.md"

# TODO(2)
NOTES_DIR = os.path.expanduser("~/qmd/sessions")

def search_existing(query):
    out = subprocess.run(["rg", "-l", "-i", query, NOTES_DIR],
                         capture_output=True, text=True).stdout
    return [{"path": p} for p in out.splitlines()[:10]]

def ingest_entry(payload):
    month = datetime.now().strftime("%Y-%m")
    slug = re.sub(r"[^a-z0-9]+", "-", payload["title"].lower()).strip("-")
    path = os.path.join(NOTES_DIR, month, f"{slug}.md")
    os.makedirs(os.path.dirname(path), exist_ok=True)
    fm = "---\n" + "\n".join(f"{k}: {v}" for k, v in payload["tags"].items()) + "\n---\n\n"
    with open(path, "w") as f:
        f.write(fm + payload["body"])
```

#### AGENTS.md + tagged markdown

```python
# TODO(0): same as qmd-sessions but rooted at ~/notes/

# TODO(1)
RULES_STORE = "~/AGENTS.md"

# TODO(2)
NOTES_DIR = os.path.expanduser("~/notes")

def search_existing(query):
    out = subprocess.run(
        ["rg", "--type", "md", "-l", "-i", query, NOTES_DIR],
        capture_output=True, text=True
    ).stdout
    return [{"path": p} for p in out.splitlines()[:10]]

def ingest_entry(payload):
    domain = payload["tags"].get("domain", "misc")
    slug = re.sub(r"[^a-z0-9]+", "-", payload["title"].lower()).strip("-")
    path = os.path.join(NOTES_DIR, domain, f"{slug}.md")
    os.makedirs(os.path.dirname(path), exist_ok=True)
    fm_lines = [f"{k}: {v}" for k, v in payload["tags"].items()]
    fm = "---\n" + "\n".join(fm_lines) + "\n---\n\n"
    with open(path, "w") as f:
        f.write(fm + f"# {payload['title']}\n\n" + payload["body"])
```

## When to add a domain guard

A guard belongs in §7 of `SKILL.md` if missing the check now means an outage, data loss, or a fix that cannot be applied retroactively. Lint, style, and "would be nice" don't qualify — those belong in CI. Examples that do qualify: a new SQL migration shipped without its rollback step, a public-API change shipped without a changelog entry, a billing-code change shipped without a feature flag, a secret rotation shipped without a paper-trail bump. See `examples/rigby-style/SKILL.md` for an instantiation.

## Reference instantiation

`examples/rigby-style/SKILL.md` is a filled-in version showing what one team's instantiation looks like — synthetic backend (`myteam-knowledge` collection, fictional `WidgetCustomization` package) but real shape.

## License

MIT — see [LICENSE](LICENSE).
