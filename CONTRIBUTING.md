# Contributing to noidea

Thanks for your interest in improving noidea.

## Ways to Contribute

- **New domain templates** — Add specialized knowledge for domains like healthcare, education, fintech
- **Scoring improvements** — Improve the evaluation matrix dimensions and scoring logic
- **Case studies** — Share real projects built from noidea suggestions (what worked, what didn't)
- **Translations** — Translate the skill to additional languages
- **Bug reports** — If the skill produces poor suggestions or gets stuck, open an issue

## How to Submit Changes

1. Fork the repo
2. Edit `SKILL.md` (flow and format) or `references/*.md` (detail). Put long material in `references/` and keep `SKILL.md` short
3. If you add a reference file, add it to `REF_FILES` in `install.sh`
4. Update `README.md` and `README_CN.md` together, and add a `CHANGELOG.md` entry
5. Test locally (below)
6. Open a pull request with a clear description of what changed and why

## Testing Your Changes

Run `bash -n install.sh`, then install into a temporary git repo. Never install inside this repo.

```bash
d=$(mktemp -d) && cd "$d" && git init -q
/path/to/noidea/install.sh -t claude -l -f
find .claude -type f          # SKILL.md plus references/*.md
/path/to/noidea/install.sh -t cursor -l -f   # single file with references inlined
/path/to/noidea/install.sh -u -t claude -l
printf '# mine\n' > AGENTS.md                    # shared file with your own content
/path/to/noidea/install.sh -t agents -f && /path/to/noidea/install.sh -u -t agents
cat AGENTS.md                                    # only '# mine' should remain
```

Then invoke the skill in your agent with a vague prompt ("给我灵感", "what should I build") and check that it shows ideas before asking anything. With search available, also check that every idea has a demand link, named rivals with a stated gap, and a dependency you could really get. Try a crowded domain too ("a to-do app"): it should cut ideas, not pad the list. Then describe a half-formed idea of your own: the reply should open with a verdict on it, stay on that goal, and give every idea an honest caveat. Don't put your test prompt's subject into the rules as an example, or the test proves nothing.

## Guidelines

- Keep the zero-input rule: no questions before ideas, at most one optional question after
- Keep the two stages (Round 1 tiers, then deep dive)
- Keep research before ideas: demand, rivals and feasibility are checked before an idea is shown
- Maintain the idea format: `[#] Name — Pain + Solution [Domain][Form][Time Window] [Sourced: <url> | Inferred]` plus "for whom + trigger", evidence + why now, rivals + gap, buildable, caveat, and first-10 lines
- Preserve both Chinese and English trigger phrases
- Keep English and Chinese docs in sync
- Never invent links, statistics or user counts
- Follow the existing tone: direct, opinionated, concrete

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be respectful and constructive.
