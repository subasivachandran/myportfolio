# Suba Siva Chandran Kalimuthu

[Visit my portfolio](https://subasivachandran.github.io/myportfolio/) · [Explore the projects](https://subasivachandran.github.io/myportfolio/#projects)

I build Python tools for simulation engineers and backend services for engineering workflows. My portfolio covers the design choices behind each project, how the components fit together and how I checked the results.

## Where to start

| Area | Example | What to look for |
| --- | --- | --- |
| Python APIs | Crash simulation results | How a FastAPI service represents runs, load cases and solver data |
| AWS infrastructure | Multi-tier web application | How a load balancer routes requests to private EC2 instances backed by PostgreSQL |
| Simulation automation | [Abaqus post-processing](https://github.com/subasivachandran/Automation-using-Python-script) | How Python turns output database histories into curves and text files |

## Simulation software projects

- [EM simulation setup agent](https://github.com/subasivachandran/em-sim-agent) checks a patch antenna request and compares S11 at the target frequency with the minimum of a synthetic sweep.
- [Simulation run MCP server](https://github.com/subasivachandran/sim-run-mcp-server) exposes four tools for synthetic runs and curve comparisons through a JavaScript chat interface.
- [Simulation documentation assistant](https://github.com/subasivachandran/sim-docs-rag) retrieves cited notes and evaluates its answers on 20 development questions.

## Site structure

GitHub Pages serves the [current website](https://github.com/subasivachandran/myportfolio/tree/gh-pages) from the root of `gh-pages`. The `main` branch contains an earlier German-language portfolio.

To preview the published version from a fresh clone, run these commands from the repository root with Python 3 installed.

```sh
git switch gh-pages
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/) and check the project links before publishing changes to `gh-pages`.
