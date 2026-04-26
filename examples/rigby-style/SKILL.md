---
name: tiered-close-out-myteam
description: MyTeam's instantiation of tiered-close-out. Routes rules to ~/.claude/CLAUDE.md, knowledge to the myteam-knowledge vector collection, and runs a domain guard on ERP customization PRs. Trigger on "close out", "wrap up", or end-of-session.
---

# Tiered Close-Out — MyTeam instantiation

This is a worked example showing how a team might fill in the three TODOs from the upstream `tiered-close-out` scaffold. Names are synthetic; replace with your own.

## Process

### 0. Cross-Session Context

```python
# Implemented backend: myteam-sessions vector collection
import os, requests

def search_prior_sessions(query: str, limit: int = 5):
    embed = requests.post(
        "https://embeddings.example.com/v1/embeddings",
        headers={"Authorization": f"Bearer {os.environ['EMBED_API_KEY']}"},
        json={"input": [query], "model": "embed-v1"},
    ).json()["data"][0]["embedding"]
    resp = requests.post(
        f"{os.environ['VECTOR_DB_URL']}/collections/myteam-sessions/points/search",
        json={"vector": embed, "limit": limit, "with_payload": True},
    ).json()
    return [
        {"date": r["payload"].get("date"),
         "title": r["payload"].get("title"),
         "snippet": r["payload"].get("snippet")}
        for r in resp.get("result", [])
    ]
```

### 1. Rules — Tier 1

```python
RULES_STORE = "~/.claude/CLAUDE.md"
```

Section: `## Rules — Non-Negotiable`.

### 2. Operational Knowledge — Tier 2

```python
def search_existing(query: str):
    embed = _embed(query)
    return _vector_search("myteam-knowledge", embed, limit=10)

def ingest_entry(payload: dict):
    embed = _embed(payload["body"])
    _vector_upsert(
        collection="myteam-knowledge",
        id=payload.get("id"),
        vector=embed,
        payload={
            "title": payload["title"],
            "body": payload["body"],
            "domain": payload["tags"]["domain"],     # erp | infra | product | business
            "project": payload["tags"]["project"],
            "source": payload["tags"]["source"],     # incident | architecture | policy | runbook
            "date": payload["tags"].get("date"),
        },
    )
```

### 7. Domain Guards

```python
import subprocess, xml.etree.ElementTree as ET, os

REPO = os.path.expanduser("~/code/widget-erp-customizations")

def widget_customization_grant_check() -> dict:
    """
    Every new <CustomScreen ExposeViaApi="1"> block in a changed project.xml
    must have its ScreenID listed in REQUIRES_GRANT[] inside the package's
    InstallPlugin (e.g. WidgetCustomizationInstall.cs) in the SAME PR.

    Missing pairing means the screen lands in the catalog but role access
    is never granted; the ERP's "already applied" tracking permanently
    swallows the first attempt, and there is no in-product recovery path.
    """
    changed = subprocess.check_output(
        ["git", "-C", REPO, "diff", "--name-only", "origin/main"],
        text=True,
    ).splitlines()
    project_xmls = [p for p in changed if p.endswith("project.xml")]
    missing = []
    for path in project_xmls:
        full = os.path.join(REPO, path)
        root = ET.parse(full).getroot()
        for row in root.iter("row"):
            if row.attrib.get("ExposeViaApi") == "1":
                sid = row.attrib.get("ScreenID")
                # Search the package's InstallPlugin for membership.
                plugin_dir = os.path.join(REPO, "src", path.split("/")[1], "Graphs")
                grep = subprocess.run(
                    ["grep", "-rE", f'"{sid}"', plugin_dir],
                    capture_output=True, text=True,
                )
                if not grep.stdout.strip():
                    missing.append((path, sid))
    if missing:
        lines = "\n".join(f"  {p}: {sid}" for p, sid in missing)
        return {
            "status": "FAIL",
            "message": f"ScreenID(s) missing from REQUIRES_GRANT[]:\n{lines}",
            "override_allowed": True,  # require documented reason
        }
    return {
        "status": "PASS",
        "message": f"{sum(1 for _ in project_xmls)} project.xml file(s) checked",
        "override_allowed": True,
    }


GUARDS = [widget_customization_grant_check]
```

Everything else (Tier 3 unfinished work, §4 artifacts, §5 branch disposition via `superpowers:finishing-a-development-branch`, §6 cleanup, output format, approval flow Q1/Q2/Q3) follows the upstream `SKILL.md` verbatim.
