<div align="center">

# dotclaude

**A small Claude Code setup: one rules file, settings defaults, two agents and nine skills.**

The main session plans and builds. Nothing here replaces or restricts what Claude Code already ships.

[![MIT License](https://img.shields.io/badge/license-MIT-black?style=flat-square)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-9-black?style=flat-square)](#skills)
[![Claude Code](https://img.shields.io/badge/for-Claude%20Code-d97757?style=flat-square)](https://claude.com/claude-code)

[Install](#install) · [Skills](#skills) · [Agents](#agents-and-models) · [Workflow](#workflow) · [Rules](#rules) · [Settings](#settings) · [Home repos](#home-repos) · [Credits](#credits)

</div>

<br>

This is my personal Claude Code configuration, symlinked into `~/.claude` by an installer that replaces what is already there without asking, so run `--dry-run` first.
It is four things:

- **Rules** in [`claude/CLAUDE.md`](claude/CLAUDE.md): how to write, what a finished change must have, and what to weigh when choosing how to execute a plan.
- **Settings** in [`claude/settings.json`](claude/settings.json), linked as `~/.claude/settings.json`.
- **Skills** in [`skills/`](skills): one method each, for work the built-in commands do not teach.
- **Two agents** in [`agents/`](agents): `worker` and `domain-advisor`, which fix a model and an effort level and nothing else.

There are no hooks, and no agent or skill shadows a built-in.
Review, verification, planning and memory are left to `/code-review`, `/run`, plan mode and auto memory.

<br>

## Install

```bash
git clone https://github.com/theishandubey/dotclaude.git ~/dotclaude
~/dotclaude/install.sh --dry-run
~/dotclaude/install.sh
```

The installer links everything from this checkout into place:

| Link | Points at |
|:--|:--|
| `~/.claude/CLAUDE.md` | [`claude/CLAUDE.md`](claude/CLAUDE.md) |
| `~/.claude/settings.json` | [`claude/settings.json`](claude/settings.json) |
| `~/.claude/agents/<name>.md` | each agent in [`agents/`](agents) |
| `~/.claude/skills/<name>` | each skill in [`skills/`](skills) |
| `~/.tmux.conf` | [`tmux/tmux.conf`](tmux/tmux.conf), only when you have no tmux config yet; otherwise it prints the `source-file` line to add to yours |

<details>
<summary>More setup details</summary>

<br>

- `--dry-run` prints what would change and changes nothing.
- Anything already where a link goes is removed, with a `warn:` line saying so. There are no backups, so run `--dry-run` first.
- `~/.claude/agents` and `~/.claude/skills` stay real directories, so your own agents and skills live next to the linked ones. Broken links in them are removed.
- Because `settings.json` is a link, changes Claude Code makes to it (`/config`, plugins, "always allow") land in `claude/settings.json` here, to commit or discard.
- `./install.sh --uninstall` removes every link into this checkout and nothing else.
- Re-run the installer after the repo adds or removes an agent or skill; edits to existing files arrive through the links.
- **Needs:** macOS or Linux and bash. `tmux` 3.3 or later is optional.

</details>

<details>
<summary>Cloud sessions</summary>

<br>

To get the same setup in Claude Code on the web, paste this into the cloud environment's setup script (environment menu in the session's title bar, then Edit):

```bash
dest="$HOME/.dotclaude"
url="${DOTCLAUDE_URL:-https://github.com/theishandubey/dotclaude.git}"
if [ -d "$dest/.git" ]; then
  git -C "$dest" pull --ff-only --quiet || echo "dotclaude: update failed, using the existing copy"
else
  git clone --quiet --depth 1 "$url" "$dest" || echo "dotclaude: clone failed, skipping install"
fi
if [ -f "$dest/install.sh" ]; then
  bash "$dest/install.sh" || echo "dotclaude: install failed"
fi
exit 0
```

- The script runs each time a fresh container starts, clones `main` into `~/.dotclaude` and runs the installer from there.
- It always exits 0, so a failed clone starts the session without this setup instead of blocking it.
- The setup script cannot use your GitHub login, so the repo must stay public. To use a fork, change the URL on the `url=` line.
- Each environment has its own setup script; add it to every environment that should have this setup.
- Code Mode does not run in cloud sessions; everything else in the settings applies.

</details>

<details>
<summary>Third-party skills</summary>

<br>

Third-party skills are never committed here, and the installer does not install them.
[`skills-lock.json`](skills-lock.json) records where each one comes from; install one with:

```bash
npx skills@1.8.1 add <source> -g -a claude-code -s <name>
```

</details>

<br>

## Skills

Claude Code loads a skill when your request matches its description.
You do not call them by name, except `setup-home-repo`, which runs only when typed.

### Understanding and fixing

| Skill | What it does |
|:--|:--|
| [**map-architecture**](skills/map-architecture/SKILL.md) | One architecture document with Mermaid diagrams where every node, edge and state points at `path:line` on a pinned commit. State machines are drawn from a table of every write to the state field, and a script checks the references. |
| [**diagnose**](skills/diagnose/SKILL.md) | A failing check before any theory, the fix at the first place things went wrong, and a measured failure rate for flaky tests instead of retries. |
| [**benchmark**](skills/benchmark/SKILL.md) | Seven questions a performance number has to survive before it is reported. |

### Deciding what to build

| Skill | What it does |
|:--|:--|
| [**spec**](skills/spec/SKILL.md) | Interviews you in rounds with a recommended answer per question, then writes acceptance cases, a test plan and thin slices with their blockers. |
| [**codebase-design**](skills/codebase-design/SKILL.md) | Caller usage first, two structurally different designs before choosing, and a list of shapes to reject. |
| [**prototype**](skills/prototype/SKILL.md) | The smallest throwaway that answers one design question, then a report and a delete. |

### Writing and workspace

| Skill | What it does |
|:--|:--|
| [**unslop**](skills/unslop/SKILL.md) | Cuts AI tells from anything a person will read. |
| [**setup-home-repo**](skills/setup-home-repo/SKILL.md) | Turns a folder of repos into a private repo that versions their shared plans, specs and architecture docs. Typed only: `/setup-home-repo`. |

### Tools

| Skill | What it does |
|:--|:--|
| [**apple-container**](skills/apple-container/SKILL.md) | Apple's `container` CLI on a Mac: where it differs from Docker, when to use a container, a machine or a cluster, and safe defaults for what an agent creates. Flags come from `--help`, and the details are in references loaded on demand. Its evals are in [`evals/`](skills/apple-container/evals). |

Recorded third-party skills, which you [install yourself](#install): [`agent-browser`](https://github.com/vercel-labs/agent-browser) for driving a browser, [`shadcn`](https://github.com/shadcn/ui) and [`improve`](https://github.com/shadcn/improve), [`portless`](https://github.com/vercel-labs/portless) for named local dev URLs, and the seven animation and interface design skills from [emilkowalski/skill](https://github.com/emilkowalski/skill).

<br>

## Agents and models

The main session plans, on Opus unless you start it with another model.
Two agents and the rules file decide where the rest runs:

| Need | Goes to | Model |
|:--|:--|:--|
| A self-contained slice with known files and a proving command | [`worker`](agents/worker.md) | Sonnet, medium effort |
| An independent review of a cross-cutting or hard-to-reverse plan | [`domain-advisor`](agents/domain-advisor.md), told which domain to review as | Opus, high effort |
| A second opinion when the session is stuck | A fresh `general-purpose` agent, dispatched with `model: fable` | Fable |
| Codebase search | The built-in Explore agent, dispatched with `model: sonnet` and `effort: medium` | Sonnet, medium effort |
| A side task that needs the session's context | A fork | The session's model |

The session can pass a stronger model on a single dispatch, for a slice that failed twice.
Neither agent restricts tools.

`opus` and `sonnet` are aliases, which mean Opus 5.6 and Sonnet 5.6 on the Anthropic API and need Claude Code 2.1.354 or later.
They move to newer versions when Claude Code does.

<br>

## Workflow

```mermaid
flowchart TD
  repo([Unfamiliar repo]) -.-> map["map-architecture<br>architecture doc, once per repo"]
  req([Request]) --> kind{What kind?}
  kind -- "bug, cause not obvious" --> diagnose["diagnose<br>failing command and cause"]
  kind -- "vague feature" --> spec["spec<br>acceptance cases and slices"]
  kind -- "clear but non-trivial" --> plan
  kind -- "bounded change" --> build
  diagnose -- "small fix" --> build
  diagnose -- "larger fix" --> plan
  spec --> plan["Plan mode<br>slices, blockers, files owned,<br>a proving command per slice"]
  map -.-> plan
  plan --> approve{You approve}
  plan -. "cross-cutting or hard to reverse" .-> review["domain-advisor<br>independent review"]
  review -.-> plan
  approve --> shape["Session states how it will execute<br>and names a workflow if one fits"]
  shape --> build["Build<br>main session, forks, worker"]
  aids["codebase-design, prototype, benchmark<br>loaded when the work calls for them"] -.-> plan
  aids -.-> build
  build --> done["Done means<br>outcomes reached"]
  done --> ship([Ship when asked])
```

This is the usual path, not a fixed route: skills load when a request matches them, and a bounded change skips planning.
Each stage hands the next a file or a command: the architecture doc informs the plan, the failing command from `diagnose` becomes a proving command, and the acceptance cases from `spec` become the final check.
Approving the plan starts the build; there is no separate build command.
The session decides how to execute (alone, forks, `worker` agents, worktrees, `/batch` or a team) and says so first.
A scripted workflow runs only if you answer "use a workflow".

<br>

## Rules

[`claude/CLAUDE.md`](claude/CLAUDE.md) is loaded in every session.
Each rule is a default with its reason, and none forbids a built-in agent, skill or command.

| Section | What it settles |
|:--|:--|
| Writing | No em dashes, no code comments that restate the code, one sentence per line in long Markdown. |
| Orchestration | The session holding the plan decides whether to work alone, fork, use `worker` agents, worktrees, `/batch` or a team, and says which before starting. The file gives it defaults for which model does what and facts to weigh, not a route. |
| Plans | What a plan must contain and where plans and notes live. |
| Working in a repo | Notes go in the repo's `.claude/`, kept out of git through `.git/info/exclude`. |
| Done means | Seven outcomes a finished change must have: a reproduced bug, unit tests, a green final run, one real run, an independent review, measured speed claims, no ignored failures. |
| Shipping, Learning, Safety, Environment | Atomic commits staged by name, corrections saved to memory, a confirmation before destructive commands, scratch files outside the repo. |
| Principles, Commits and branches | Subtraction first, one place per decision, commit messages that describe the change, branches named for the change in cloud sessions too, no generated-by footers or session links. |

<br>

## Settings

[`claude/settings.json`](claude/settings.json) sets these; `~/.claude/settings.json` links to it, so a change made either way lands in this repo.

- No `defaultMode`, so sessions start in the built-in auto mode. This repo registers no guard hooks, so do not pair it with bypass mode unless you accept that nothing stands between a mistaken command and the disk.
- `"skipDangerousModePermissionPrompt": true`, so switching a session into bypass mode does not ask for confirmation first.
- `"attribution": false`, so commits and PRs carry no co-author trailer.
- `"model": "opus"`, so new sessions start on Opus 5.6. Enterprise organizations have to allow that model first. `/model` saves its choice over this line.
- Code Mode on (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`), so Claude can batch tool calls in one JavaScript step. It is experimental, works only in a terminal `claude` session, and turns off Remote Control, Claude in Chrome and computer use; a Code Mode session resumes only while the variable stays `1`.
- Agent teams enabled, worktrees based on the current `HEAD`, and an allow list for build and git commands that are not already read-only.
- The owner's taste: the fullscreen TUI and notifications.
- Nothing that matches a built-in default: the model aliases, session effort, auto-compaction, theme, update channel and read-only commands are left to Claude Code.

Check what a session costs with the built-in commands: `/context` for what is loaded at start, `/usage` for spend, `/skill-doctor` for skills that never fire or load too much, and `/doctor prompt-audit` for the rules file.

<br>

## Home repos

A home repo is a small private git repo at the root of a folder that holds several repos.
It commits a `CLAUDE.md` with an "Other repos" table and a `.claude/` folder of plans, specs, architecture docs and decisions; the child repos stay ignored and keep their own history.

Start Claude Code in the workspace folder and type `/setup-home-repo`.
Run it again later to refresh the table; your notes in it are kept.

This repo is public, so it is not a home repo itself and holds no pointers to private work.

<br>

## Development

```bash
scripts/check.sh
```

It compiles every script, lints the shell files when `shellcheck` is installed, and runs the tests: the installer in a throwaway `HOME`, both skill scripts, checks that no agent or skill restricts a built-in capability, and that `settings.json` holds no machine-specific home path.

<br>

## Credits

The skills are written fresh, but their methods come from other people's work.

| Skill | Ideas from |
|:--|:--|
| diagnose | [mattpocock/skills](https://github.com/mattpocock/skills) `diagnosing-bugs`; [pstack](https://github.com/cursor/plugins/tree/main/pstack) bug-fix playbook, `principle-fix-root-causes`, `principle-attack-the-premise`; [simcraft](https://github.com/dotslashsimran/simcraft) `flaky-test-killer` |
| spec | mattpocock/skills `grilling`, `to-spec`, `to-tickets`; [gstack](https://github.com/garrytan/gstack) `office-hours`, `plan-eng-review`; pstack `poteto-mode` |
| codebase-design | pstack `architect`; mattpocock/skills `codebase-design`, `domain-modeling` |
| prototype | mattpocock/skills `prototype`; pstack prototype playbook |
| benchmark | pstack `benchmark-checklist`; simcraft `benchmark-honestly` |
| map-architecture | simcraft `codebase-map`; [archify](https://github.com/tt-a1i/archify) |
| unslop | Adapted from pstack `unslop`, with its license in the skill folder |
| setup-home-repo | The home repo pattern described on [aihero.dev](https://www.aihero.dev) |
| apple-container | Apple's [container docs](https://github.com/apple/container/tree/main/docs) at release 1.7.1; [jcordon5/apple-container-skill](https://github.com/jcordon5/apple-container-skill) |

mattpocock/skills, pstack, simcraft, gstack and jcordon5/apple-container-skill are MIT licensed; archify and apple/container are Apache-2.0.

## License

[MIT](LICENSE)
