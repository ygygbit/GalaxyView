# Galaxy View

<p align="center">
  <strong>Visualize your multi agent system as a universe.</strong><br />
  An open-source, framework-agnostic interactive visualizer for any multi-agent system — powered by a clean JSON schema.
</p>

<p align="center">
  <a href="https://ygygbit.github.io/GalaxyView/">
    <img src="https://img.shields.io/badge/Live_Playground-Try_Galaxy_View_Now-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=050914" alt="Live Playground" />
  </a>
  <a href="schema/galaxy-view.schema.json">
    <img src="https://img.shields.io/badge/JSON_Schema-v1.0-34d399?style=for-the-badge" alt="JSON Schema v1.0" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge" alt="MIT License" />
  </a>
</p>

---

## Live Interactive Preview

> **Play with the JSON schema in real time** (prefilled with a live multi-agent demo universe):
>
> **[Launch Galaxy View Live Playground →](https://ygygbit.github.io/GalaxyView/)** *(also works locally by opening `docs/index.html` in any browser — zero build step required!)*

<p align="center">
  <a href="https://ygygbit.github.io/GalaxyView/">
    <img src="docs/assets/galaxy-view-preview.png" alt="Galaxy View Live Playground — Stars, Planets, Satellites & Real-Time JSON Schema Editor" width="100%" />
  </a>
</p>

---

## The Universe Model

Any multi-agent architecture — whether Copilot CLI, Claude Code, Codex, LangGraph, CrewAI, AutoGen, or your own custom orchestrator — maps cleanly onto four primitives:

| Celestial Body | Meaning | Examples |
| :--- | :--- | :--- |
| **★ Star** | Physical or cloud machine | cloud VM, GPU server, cloud VM, developer laptop |
| **● Planet** | Running agent session orbiting a Star | Coding agent, coordinator loop, reviewer, eval worker |
| **◆ Satellite** | Runtime environment orbiting a Planet | Docker container, git worktree, sandbox, Playwright browser, DB |
| **⇢ Connection** | Typed link between any two IDs | P2P mesh, task dispatch, SSE stream, live UI proxy |

---

## Quick Start

### Option 1 — Open the Interactive Playground Locally (Zero Dependencies)
```bash
git clone git@github.com:ygygbit/GalaxyView.git
cd GalaxyView
# Open docs/index.html directly in your browser, or serve locally:
python3 -m http.server 8080 --directory docs
```
Edit the JSON on the left pane and watch your agent galaxy update in real time.

### Option 2 — Feed Your Own Agent System's JSON
Export a JSON payload conforming to [`schema/galaxy-view.schema.json`](schema/galaxy-view.schema.json):

```json
{
  "version": "1.0",
  "universe": {
    "name": "My Agentic Universe",
    "subtitle": "Stars = Machines · Planets = Sessions · Satellites = Environments"
  },
  "stars": [
    {
      "id": "star-1",
      "name": "worker-node-01",
      "role": "coordinator",
      "status": "online",
      "specs": "32c · 64GB · Linux + Docker",
      "planets": [
        {
          "id": "planet-1",
          "name": "Coding Agent",
          "agent": "Copilot CLI",
          "status": "running",
          "task": "Implementing feature PR",
          "satellites": [
            {
              "id": "sat-1",
              "name": "wt/feature-x",
              "kind": "worktree",
              "status": "healthy",
              "endpoint": "/worktrees/feature-x"
            },
            {
              "id": "sat-2",
              "name": "runtime:8080",
              "kind": "container",
              "status": "running",
              "endpoint": "http://127.0.0.1:8080/",
              "url": "http://127.0.0.1:8080/"
            }
          ]
        }
      ]
    }
  ],
  "connections": [
    {
      "from": "star-1",
      "to": "sat-2",
      "label": "Live Preview",
      "kind": "proxy",
      "status": "active"
    }
  ]
}
```

---

## Repository Structure

```text
galaxy-view/
├── docs/
│   ├── index.html                    # Self-contained live playground (GitHub Pages root)
│   └── assets/
│       └── galaxy-view-preview.png   # Live playground preview screenshot
├── schema/
│   └── galaxy-view.schema.json       # Formal JSON Schema (Draft 2020-12)
├── examples/
│   └── demo-universe.json            # Default prefilled multi-agent universe
├── .github/workflows/pages.yml       # Auto-deploys docs/ to GitHub Pages on push to main
├── index.html                        # Root mirror of the live playground
├── LICENSE                           # MIT
└── README.md
```

---

## Enabling GitHub Pages (Live README Preview)

1. Push to `main` (the included `.github/workflows/pages.yml` automatically deploys `docs/`).
2. In your repository **Settings → Pages**, set **Source** to **GitHub Actions** (or **Deploy from a branch → `main` / `/docs`**).
3. Your live interactive playground will be available at **`https://ygygbit.github.io/GalaxyView/`** (note: GitHub Pages for a private repo requires GitHub Pro/Team/Enterprise, or simply flip the repo to **Public** when you're ready to open-source it).
