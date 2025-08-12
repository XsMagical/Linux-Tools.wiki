# ===== FILE: .github/workflows/update-wiki-sidebar.yml
name: Update Wiki Sidebar

on:
  workflow_dispatch:
  schedule:
    - cron: "17 */6 * * *"   # every 6 hours
  push:
    branches: [ "main" ]
    paths:
      - ".github/sidebar_config.yml"
      - ".github/workflows/update-wiki-sidebar.yml"
      - "scripts/ci/update_sidebar.py"

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          pip install requests pyyaml

      - name: Generate sidebar markdown
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPO_SLUG: ${{ github.repository }}   # e.g. XsMagical/Linux-Tools
        run: |
          python scripts/ci/update_sidebar.py > /tmp/_Sidebar.md

      - name: Clone wiki
        env:
          REPO_SLUG: ${{ github.repository }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git config --global user.name "github-actions[bot]"
          git config --global user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git clone "https://x-access-token:${GH_TOKEN}@github.com/${REPO_SLUG}.wiki.git" wiki
          mkdir -p wiki
          cp /tmp/_Sidebar.md wiki/_Sidebar.md
          cd wiki
          if git diff --quiet -- _Sidebar.md; then
            echo "No changes to sidebar."
          else
            git add _Sidebar.md
            git commit -m "Auto-update wiki sidebar"
            git push
          fi

# ===== FILE: scripts/ci/update_sidebar.py
#!/usr/bin/env python3
import os, sys, datetime, textwrap
import requests, yaml

GITHUB_API = "https://api.github.com"
REPO = os.environ["REPO_SLUG"]  # "Owner/Repo"
TOKEN = os.environ.get("GH_TOKEN", "")

HEADERS = {"Authorization": f"Bearer {TOKEN}"} if TOKEN else {}

def gh_get(path, params=None):
    url = f"{GITHUB_API}{path}"
    r = requests.get(url, headers=HEADERS, params=params or {})
    r.raise_for_status()
    return r.json()

def load_cfg():
    # Optional config to drive checklists
    path = ".github/sidebar_config.yml"
    if os.path.exists(path):
        with open(path, "r") as f:
            return yaml.safe_load(f) or {}
    return {}

def shields(owner, repo):
    base = f"https://img.shields.io/github"
    return {
        "stars": f"{base}/stars/{owner}/{repo}?style=flat",
        "issues": f"{base}/issues/{owner}/{repo}",
        "prs": f"{base}/issues-pr/{owner}/{repo}",
        "last": f"{base}/last-commit/{owner}/{repo}",
    }

def pct(n, d):
    return 0 if d == 0 else round((n/d)*100)

def main():
    owner, repo = REPO.split("/", 1)
    repo_info = gh_get(f"/repos/{owner}/{repo}")
    open_issues_incl_prs = repo_info.get("open_issues_count", 0)
    pushed_at = repo_info.get("pushed_at", "")
    last_push = pushed_at.replace("T", " ").replace("Z", " UTC") if pushed_at else "n/a"

    # PRs and Issues (distinct)
    prs_open = len(gh_get(f"/repos/{owner}/{repo}/pulls", params={"state": "open", "per_page": 100}))
    # Issues without PRs
    issues_open = len(gh_get(f"/repos/{owner}/{repo}/issues", params={"state": "open", "per_page": 100, "filter": "all"}))
    # Note: the issues endpoint includes PRs; adjust:
    issues_open = max(0, issues_open - prs_open)

    # Milestones (progress)
    milestones = gh_get(f"/repos/{owner}/{repo}/milestones", params={"state": "all", "per_page": 100})

    # Config-driven lists (optional)
    cfg = load_cfg()
    docs = cfg.get("docs", [])
    scripts_list = cfg.get("scripts", [])
    sections = cfg.get("sections", [
        {"title": "Home", "link": "Home"},
        {"title": "Post‑Setup", "link": "Post-Setup-Scripts"},
        {"title": "Gaming", "link": "Gaming-Scripts"},
        {"title": "Update", "link": "Update-Scripts"},
        {"title": "Cleanup", "link": "Cleanup-Scripts"},
        {"title": "Common", "link": "Common-Includes"},
    ])

    s = shields(owner, repo)

    # Build sidebar markdown
    out = []
    out.append("# Linux Tools")
    out.append("_Universal scripts by Team Nocturnal_")
    out.append("")
    out.append("## Status")
    out.append(f"![Repo stars]({s['stars']}) ![Issues]({s['issues']}) ![PRs]({s['prs']}) ![Last commit]({s['last']})")
    out.append("")
    out.append("---")
    out.append("")
    out.append("## 📈 Progress")

    # Milestones block
    if milestones:
        out.append("**Milestones**")
        for m in sorted(milestones, key=lambda x: (x.get("state") != "open", x.get("title","").lower())):
            open_ = m.get("open_issues", 0)
            closed = m.get("closed_issues", 0)
            total = open_ + closed
            perc = pct(closed, total)
            box = "[x]" if m.get("state") == "closed" else "[ ]"
            title = m.get("title", "Untitled")
            out.append(f"- {box} {title} — {perc}% ({closed}/{total})")
    else:
        out.append("_No milestones yet_")

    # Docs checklist (manual unless you add rules later)
    if docs:
        out.append("")
        out.append("**Docs**")
        for d in docs:
            box = "[x]" if d.get("done") else "[ ]"
            title = d.get("title","Untitled")
            out.append(f"- {box} {title}")
    # Scripts checklist
    if scripts_list:
        out.append("")
        out.append("**Scripts**")
        for it in scripts_list:
            box = "[x]" if it.get("done") else "[ ]"
            title = it.get("title","Untitled")
            out.append(f"- {box} {title}")

    out.append("")
    out.append("---")
    out.append("")
    out.append("## 📂 Sections")
    for sec in sections:
        title = sec.get("title","Page")
        link = sec.get("link","Home")
        out.append(f"- **{title}:** [[{link}]]")

    out.append("")
    out.append("---")
    out.append("")
    out.append("## 🔗 Repo")
    out.append(f"https://github.com/{owner}/{repo}")
    out.append("")
    out.append(f"<sub>Last updated: {last_push} • Issues (open): {issues_open} • PRs (open): {prs_open}</sub>")
    print("\n".join(out))

if __name__ == "__main__":
    main()

# ===== FILE: .github/sidebar_config.yml  (optional, edit to drive checklists)
docs:
  - title: "Wiki Home"
    done: true
  - title: "Post‑Setup overview"
    done: true
  - title: "Gaming overview"
    done: true
  - title: "Update overview"
    done: false
  - title: "Cleanup overview"
    done: false

scripts:
  - title: "post-setup/tn_xs_post_install.sh"
    done: true
  - title: "gaming/universal_gaming_setup.sh"
    done: true
  - title: "cleanup/universal_cleanup.sh"
    done: false
  - title: "update/*"
    done: false