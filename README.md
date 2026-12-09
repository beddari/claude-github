# claude-github

A drawer of experiments, "wires of assorted lengths": small apps, tools and
labs, each in its own folder with its own tasks. The root `index.html` is a
landing page with one wire per experiment, published on GitHub Pages.

## What you get

| Wire | Kind | What it does |
|---|---|---|
| [spillelista](apps/spillelista) | app | A guessing game on your own Spotify playlist: listen, guess the year |
| [skill-audit](tools/skill-audit) | tool | Checks Claude skills against current guidance and writes the prompt to fix them |
| [acme-env](labs/acme-env) | lab | Split DNS and an internal ACME CA in podman: CoreDNS, etcd, step-ca and BIND for wildcards |
| [talos-cluster](labs/talos-cluster) | lab | Talos Kubernetes in Docker that gets DNS records, certificates, a wildcard and its own CA from acme-env |
| [roblox-gdd](labs/roblox-gdd) | lab | A Roblox game template for Claude Desktop: Rojo, an Obsidian design vault, the Studio and Obsidian MCP servers, skills and prompts |
| [pytagoras](apps/pytagoras) | app | A quiz on Pythagoras' theorem for 9th grade, in bokmål, nynorsk or English: three levels of three sets and a draggable proof, 50 questions |

On GitHub Pages, from every push to `main`:

- the landing page, drawn from `wires.json`;
- every wire's page, its "Plug it in" link: what it is, what it prints, how
  to run it;
- each app, as it is, and each Go tool's binaries for Linux, macOS and
  Windows.

## Run it

You need [Homebrew](https://brew.sh), on macOS or Linux, for the tools. Go and
Task are enough for everything except the labs, which also need podman and a
Docker Engine.

```sh
brew bundle        # the tools: go, task, podman, talosctl, kubectl, helm, step, dig, jq, shellcheck
task ci            # every check: about 50 seconds the first time, 5 seconds after
task site-serve    # the site as GitHub Pages will have it, at http://127.0.0.1:8000/
```

`task ci` ends with each project's result:

```
wires.json OK (6 wires)
docs OK (29 markdown files, all relative links resolve)
>>> infra/drawer/
>>> apps/pytagoras/
>>> apps/spillelista/
>>> tools/skill-audit/
>>> labs/acme-env/
>>> labs/roblox-gdd/
>>> labs/talos-cluster/
>>> All good: every project's ci passed.
```

| Task | What it does |
|---|---|
| `task` | List the tasks, the projects' included |
| `task tools` | Install the tools in the Brewfile |
| `task ci` | Check the drawer's index and the docs' links, then run every project's `ci` |
| `task lint` | Run shellcheck on every bash script |
| `task labs-changed -- [BASE]` | Say whether the changes since BASE, `origin/main` by default, need the labs run end to end |
| `task index-check` | Check that `wires.json` lists every project |
| `task docs-check` | Check that every relative link in the markdown files resolves |
| `task serve` | Serve the repository as it is at http://127.0.0.1:8000/ |
| `task site` | Build the GitHub Pages site into `_site/` |
| `task site-serve` | Build `_site/` and serve it |
| `task new-go -- NAME "BLURB"` | Make a Go tool at `tools/NAME` and register it everywhere |
| `task wire-add -- NAME PATH KIND "BLURB" [HREF]` | Add a project to the drawer; its page is `HREF`, by default `PATH/` |
| `task clean` | Remove `_site/` and every project's build output |

A project's tasks run from the root with its name in front:
`task acme-env:up`, `task skill-audit:audit`.

## Add a wire

A Go tool, in one step. It copies `templates/go-cli`, a starter page
included, adds the module to `go.work`, the project to `wires.json` and to
the root `Taskfile.yml`, and runs its `ci`:

```sh
task new-go -- hello "Says hello"
task hello:run
```

Anything else: make `apps/NAME/`, `tools/NAME/` or `labs/NAME/` with a
`Taskfile.yml` that has a `ci` task, then

```sh
task wire-add -- NAME labs/NAME lab "What it does"
task wire-add -- NAME apps/NAME app "What it does" apps/NAME/plug/
```

and add it to `includes:` at the end of the root `Taskfile.yml`. Every wire
has a page: `index.html` in the folder its `href` names, `PATH/` unless
given, in the shape of [the skill-audit page](tools/skill-audit/index.html)
and styled by `assets/wire.css`. An app's own `index.html` is the app, so
its page goes in a subfolder, as in the second line. `task ci` fails until
all three are done.

## How it is built

```
index.html, wires.json   the landing page and the index it draws
assets/                  the background photo, and wire.css for every wire's page
apps/ tools/ labs/       the wires, each with a Taskfile.yml and a README
infra/drawer/            Go: checks wires.json and the docs, builds the site, serves it
templates/go-cli/        what task new-go copies
bin/                     the root tasks' scripts: ci, lint, clean, new-go, labs-changed
Taskfile.yml             the root tasks, and every project's under includes:
go.work                  the Go workspace: every module
Brewfile                 the tools
renovate.json            lets Renovate propose newer versions
.github/workflows/       ci, labs and pages
.claude/                 the session hook for Claude Code in the cloud
CLAUDE.md                the conventions, for Claude Code
docs/                    the details
```

| Document | Content |
|---|---|
| [docs/architecture.md](docs/architecture.md) | The projects, the drawer, the tasks and the workflows |
| [docs/updates.md](docs/updates.md) | Which versions are pinned, how Renovate updates them, how a change is checked |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Where to look, known behaviour, why it is built this way, what is tested |
| [docs/writing-docs.md](docs/writing-docs.md) | How the docs are written |
| [labs/docs/](labs/docs/architecture.md) | The labs: architecture, access, troubleshooting |
