<div align="center">

# noidea

**Got no idea what to build? Say so. Get ideas checked for demand and rivals before you see them.**

A zero-input ideation skill for AI coding agents. It turns a vague prompt, or no prompt at all, into specific, evidence-backed project ideas that aren't already a red ocean, then turns the one you pick into a plan you can validate in 48 hours.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.0.0-333?style=flat-square)](CHANGELOG.md)
[![Agents](https://img.shields.io/badge/agents-13-6C4DFF?style=flat-square)](#supported-agents)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-skill-D97757?style=flat-square&logo=anthropic&logoColor=white)](https://code.claude.com/docs/en/overview)
[![GitHub stars](https://img.shields.io/github/stars/sunny-cloud01/noidea?style=flat-square)](https://github.com/sunny-cloud01/noidea/stargazers)

**English** · [中文](README_CN.md)

</div>

---

## Why noidea

Ask a chatbot for project ideas and you usually get one of two things: a questionnaire before anything useful happens, or a list of "AI-powered X for Y" that nobody would pay for.

noidea works the other way around:

- **Ideas first, questions later.** It reads the context it already has (your message, your repo, your language), states its assumptions in one line, and does the research itself. Nothing to fill in. It asks at most one optional question, and only after the ideas.
- **Specific or dropped.** Every idea must name a target user, the moment they feel the pain, a reason why now is the right time, and where the first 10 users come from. Ideas that fail this check are cut before you see them.
- **Research first, ideas second.** It looks for real complaints, manual workarounds and paid fixes, then builds ideas from those signals, each with its source: `[Sourced: <url>]`. Without a search tool it says so once and labels everything `[Inferred]`. No made-up links, quotes or numbers.
- **No red oceans.** Every idea gets a rival check that names the closest products, what they miss, and how it knows, then gets compared with every product found for the other ideas too. Ideas that are already well served are cut, and it tells you which ones and why.
- **Buildable.** Every idea names the API, data or permission it hinges on and says whether an individual developer can get it. If that couldn't be confirmed, the idea can't be Safe or a top pick.
- **Bad news included.** Every idea carries a caveat: the strongest fact found against it.
- **Built to be tested, not admired.** Each deep dive ends with a 48-hour experiment, a success metric and a kill criterion.

## Quick Start

```bash
# Claude Code: installs into the current project (or globally outside a git repo)
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash
```

Then, in your agent:

```
/noidea
```

Or just say *"I have no idea what to build"* or *"给我灵感"*. That's all the input it needs.

Installing for a different agent? See [Installation](#installation).

## How It Works

```
 ┌──────────────┐    ┌────────────────────┐    ┌────────────┐    ┌─────────────────┐
 │  Zero-input  │ →  │ Research → Round 1 │ →  │  You react │ →  │    Deep dive    │
 │    start     │    │ ≤9 ideas · 3 tiers │    │ (one word) │    │ 1-page card +   │
 │ infer & say  │    │ Safe/Stretch/Wild  │    │            │    │ 48h experiment  │
 └──────────────┘    └────────────────────┘    └────────────┘    └─────────────────┘
```

1. **Zero-input start.** noidea builds a quick profile from at most 2-3 cheap signals and tells you what it assumed, for example: *"Assuming (from your message + README.md: TypeScript, GitHub Actions): solo dev, weekend to 2 weeks, learning plus small income."* Correct it in one sentence, or ignore it.
2. **Research and Round 1.** It collects demand signals first, then generates 15+ candidates from them through several idea lenses (pain mining, why-now shifts, unbundling, manual-to-automated, boring vertical niches and more). Each shortlisted idea gets a rival check and a feasibility check. Red oceans, ideas with no demand evidence, and ideas you couldn't build are cut. Up to 9 survivors appear in three tiers. Expect 4-6 in most rounds; the list is never padded:

   | Tier | What you get |
   | --- | --- |
   | **Safe** | People already pay for something close or are forced to switch, a sourced gap, quick to ship |
   | **Stretch** | Clear need, some novelty or a harder build |
   | **Wild** | Contrarian or early bets, higher variance, still rival-checked |

   It then lists a few ideas it **cut after research** and why, and closes with its **Top 3 picks for you**.
3. **You react.** No forms. Reply with a number or a short command (see [Commands](#commands)).
4. **Deep dive.** The idea you pick becomes a one-page card, with a closer look at rivals' pricing and user complaints. If the gap turns out to be filled, it tells you to drop or reshape the idea. Compare two or more and you also get a scoring table and a pick for each goal (weekend, long-term, fastest revenue, learning).

**Two modes, chosen automatically:**

| Mode | When | Behavior |
| --- | --- | --- |
| **Focused** | You name a domain ("remote work tools", "独居饮食") or describe an idea | Opens with a verdict on your idea, then every idea serves the same goal. At most one neighbor, marked `[Adjacent]` |
| **Explore** | You give no direction ("给我灵感") | Ideas spread across 4+ domains |

## Example

Condensed from real runs in December 2026 and translated from Chinese. Rivals and prices change, so read these for the format.

**Round 1** (you say "不知道做什么，给我点灵感", excerpt):

```
Assuming (from your message only): solo, some coding, first version in a weekend to 2 weeks,
practice plus small income. Say the word to change.

STRETCH
[4] Thesis Evidence Pack — Students who wrote their own thesis get flagged as AI; save every
    revision automatically and export a timeline for the appeal
    [Education][Desktop app][1-2 weeks]
    [Sourced: https://m.gmw.cn/2026-05/27/content_38792453.htm]
    For the class of 2027, when a thesis is flagged and they have to appeal.
    Evidence: a May 2026 report on a student whose AI score was corrected to 32%, just enough
    to pass, after an appeal with outlines and revision notes.
    Why now: many Chinese universities tie AI scores to the defense, and a new thesis season
    is starting.
    Rivals: Grammarly Authorship, WPS version history. [Gap] no Chinese appeal tool found.
    Buildable: reads local files only, no platform approval needed.
    Caveat: schools have no common standard for accepting this kind of proof.
    First 10: students posting about false AI flags on social media.

CUT AFTER RESEARCH (from another run: "a to-do list or pomodoro app")
- Generic pomodoro timer: TickTick and Forest already do it, and small ones earn little.
  Krono has 13 subscriptions and $18 MRR (trustmrr.com)
```

**Deep dive** (you reply `4`, excerpt). It digs further, finds that half of the Round 1 gap is already filled, and says so:

```
## [4] Thesis Evidence Pack
Gap check:     Half left, so reshape it. WPS already keeps old versions, and students
               already use them as proof.
Positioning:   (reshaped) For students who are already flagged: turn the old versions, outlines
               and comments they have into an appeal file a teacher can read in minutes.
Demand:        Worked: one student printed her revision history and got into her pre-defense.
               Didn't: two others submitted WPS revision history; the school still put more
               weight on the detector score.
Rivals:        Grammarly Authorship (in the free plan): its docs say tracking may become
               unreliable past 20 pages in Word, and it must be on while you write.
Feasibility:   Reads local Word files. Hardest part: matching flagged passages to old versions.
48h validation: Make one sample by hand and ask 5 advisors, "Would this change your decision?"
               Success: at least 3 say yes. Kill: 4 or more say only the score counts.
Main risk:     Schools only look at the number, however good the evidence is.
```

The full card also covers the user scenario, core features, monetization, MVP scope, and a first-10-users plan.

## Commands

| Reply | Effect |
| --- | --- |
| a number, e.g. `3` | Deep dive that idea |
| `more like #n` / `less like #n` | Steer toward or away from an idea |
| `different direction` / `换个方向` | Fresh Round 1 in another direction, nothing re-asked |
| `surprise me` | Unexpected picks |
| `combine #a #b` | Merge two ideas into one |
| `more` | Another round, no repeats |
| `you pick` | Deep dive the Top 3 |

## Installation

### Supported agents

| Agent | Flag | Project path |
| --- | --- | --- |
| **Claude Code** | `claude` | `.claude/skills/noidea/SKILL.md` + `references/` |
| **Cursor** | `cursor` | `.cursor/rules/noidea.mdc` |
| **Windsurf** | `windsurf` | `.windsurf/rules/noidea.md` |
| **GitHub Copilot** | `copilot` | `.github/copilot-instructions.md` (marked section) |
| **Cline** | `cline` | `.clinerules/noidea.md` |
| **Hermes Agent** | `hermes` | `.hermes/skills/noidea/SKILL.md` + `references/` |
| **OpenCode** | `opencode` | `.opencode/skills/noidea/SKILL.md` + `references/` |
| **Reasonix** | `reasonix` | `.reasonix/skills/noidea.md` |
| **Aider** | `aider` | `.aider.conf.md` |
| **OpenAI Codex** | `codex` | `AGENTS.md` (`~/.codex/AGENTS.md` with `-g`) |
| **Gemini CLI** | `gemini` | `GEMINI.md` (`~/.gemini/GEMINI.md` with `-g`) |
| **Roo Code** | `roo` | `.roo/rules/noidea.md` |
| **AGENTS.md** | `agents` | `AGENTS.md` (marked section) |

Run `./install.sh --list` for global paths as well.

### Remote install

```bash
# Claude Code (default)
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash

# Any other agent, e.g. Cursor, globally
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash -s -- -t cursor -g

# Pin a version (tag or commit)
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | NOIDEA_REF=<commit-sha> bash
```

### From a clone

```bash
git clone https://github.com/sunny-cloud01/noidea.git && cd noidea
./install.sh                 # Claude Code
./install.sh -t cursor       # a specific agent
./install.sh -a              # every supported agent in the current project
```

### Options

| Option | Description |
| --- | --- |
| `-t, --target <name>` | Agent to install to (default: `claude`) |
| `-l, --local` / `-g, --global` | Current directory or home directory. Default: the Git project root if inside a repo, otherwise global |
| `-a, --all` | All 13 agents. Outside a git repo it needs `-l` or `-g` |
| `-f, --force` | Overwrite or update without asking |
| `-u, --uninstall` | Remove (combine with `-t` or `-a`) |
| `--list` | Show agents and paths |

### Upgrade and uninstall

```bash
# Upgrade: re-run with -f (without it, the installer asks before overwriting)
curl -fsSL https://raw.githubusercontent.com/sunny-cloud01/noidea/main/install.sh | bash -s -- -f

./install.sh -u              # remove from Claude Code
./install.sh -u -t cursor    # remove from Cursor
./install.sh -u -a           # remove from every agent in this project
```

<details>
<summary><b>What the installer touches</b></summary>

- **Skill-folder agents** (Claude Code, Hermes, OpenCode) get `SKILL.md` plus `references/`, which the agent reads only when needed.
- **Single-file agents** get one file with the references inlined under their own headings.
- **Shared files** (`copilot-instructions.md`, `AGENTS.md`, `GEMINI.md`) often hold your own instructions. noidea writes only between `<!-- noidea:start -->` and `<!-- noidea:end -->`. Reinstalling updates that section; uninstalling removes only that section and deletes the file only if nothing else is left.
- **Remote installs are all-or-nothing.** `SKILL.md` and every reference file are downloaded first. If any download fails, nothing is installed and the script exits non-zero.

</details>

<details>
<summary><b>Upgrading from Idea Forge</b></summary>

noidea was called **Idea Forge** (`idea-forge`) before v3.0.0. Re-run the installer and it migrates for you: the Copilot / AGENTS.md section moves to the new markers, and the old `idea-forge` skill files are removed (it asks first unless you pass `-f`). The command is now `/noidea`. `IDEA_FORGE_REF` still works as an alias of `NOIDEA_REF`.

</details>

## Design Principles

Inspired by open-source skills such as Anthropic's [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) and [obra/superpowers](https://github.com/obra/superpowers):

- **Progressive disclosure.** `SKILL.md` stays short. Lenses, research queries, scoring and domain seeds live in `references/` and load only when a step needs them.
- **The description is the trigger.** It lists many English and Chinese phrasings so the skill activates on vague requests.
- **Reacting beats describing.** Picking from a few concrete options is easier than explaining what you want from scratch.
- **Evidence before ideas.** An idea invented first and given a link afterwards is still a guess.
- **Ideas are hypotheses.** Research lowers the risk but doesn't remove it. Every plan ends with a cheap test and a point at which to stop.

## FAQ

**Does it need internet access?**
It's strongly recommended. The demand, rival and feasibility checks all rely on a search tool. Without one it still works, but noidea tells you that demand and rivals are from memory and unverified, and labels everything `[Inferred]`.

**Why does Round 1 take a while?**
It runs about 30 searches to check demand and rivals before showing anything, which usually takes 5-15 minutes.

**Does it read my code?**
Only lightly: your message and language, plus at most one repository file: a README, package manifest, or an instruction file you explicitly name. It does not scan the codebase, read commit history, or read global/session memory. The "Assuming" line names every file it used.

**Which language does it answer in?**
Yours. Chinese in, Chinese out; English in, English out.

**Will it start writing code?**
No. After a deep dive it offers to scaffold the MVP, draft landing page copy or refine the idea, and waits for you.

## Project Structure

```
noidea/
├── SKILL.md            # The skill: flow, output format, rules
├── references/         # Loaded on demand
│   ├── lenses.md       # Idea lenses and the specificity check
│   ├── research.md     # How to check demand, rivals and feasibility
│   ├── deep-dive.md    # Deep-dive card and 48-hour validation
│   ├── scoring.md      # Scoring matrix and recommendations
│   └── domains.md      # Domain seeds for explore mode
├── install.sh          # Installer for 13 agents
└── README.md · README_CN.md · CHANGELOG.md · CONTRIBUTING.md
```

## Contributing

Contributions are welcome, especially:

- new domain seeds in `references/domains.md`
- better lenses or scoring rules
- case studies of projects you built from a noidea idea (what worked, what didn't)
- support for more agents

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and how to test the installer. Release notes are in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
