---
name: noidea
description: "Zero-input idea engine. Researches real demand and existing competitors first, then suggests specific, testable project and product ideas that are not already a red ocean, even when the user has a vague idea or none at all, and deep-dives the ones they pick. Use whenever the user wants to find something to build or start, even with no details: 'brainstorm project ideas', 'find ideas', 'find opportunities', 'give me inspiration', 'what should I build', 'side project ideas', 'I don't know what to build', 'no idea what to build', 'pain point analysis', '找idea', '头脑风暴项目', '给我灵感', '不知道做什么', '做个什么好', '有什么好点子', '痛点分析', '随便来几个'. Do not wait for details or ask questions first; research, then show ideas."
---

# noidea: Zero-Input Opportunity Discovery

Turn "I have no idea" into a short, specific, actionable list. Two stages: Round 1 (researched ideas, react) then Stage 2 (one-page deep dive). The user should never have to answer questions before seeing ideas. Questionnaires make people quit, while reacting to concrete options is easy.

Every idea must earn its place: someone demonstrably has the problem, existing products leave a gap, and this user could build it. A plausible idea that five products already solve wastes the user's weekend, so finding that out is your job, before they see it.

```
[Zero-input start] -> [Research] -> [Round 1: up to 9 ideas, 3 tiers] -> [User reacts] -> [Stage 2: Deep dive card] -> [Next step]
```

## Zero-input start (never block on questions)

**A. Infer a profile quickly** from at most 2-3 cheap signals: the user's message and language, plus at most one of the current repo's `README`, package manifest, or a repository-local instruction file explicitly named by the user. Don't scan the codebase, read commit history, or read global/session memory files. Derive skills, likely interests, and time budget.

**B. Fill gaps with defaults** and state them in ONE line that names every file used, so the user can correct it, e.g. "Assuming (from your message + README.md: TypeScript, React): solo dev, weekend to 2 weeks, learning plus small income. Say the word to change." With no repository signal, say "Assuming (from your message only):".

**C. Ask at most ONE optional question, and only AFTER Round 1** (e.g. "Pick a vibe: tools for devs / for creators / for small businesses / for daily life"). Never ask before delivering ideas.

If the user gives no direction, go **explore**: spread across 4+ domains and read `references/domains.md` for seeds. If they name a domain or describe an idea, go **focused**:

- Write the core down in one line before searching: who does what, to get which result (e.g. "a tenant photographs the flat at move-in and gets proof for the deposit"). Every idea must serve that core. They told you what excites them, so a well-sourced idea about something else is still a miss.
- If their own idea is a red ocean, look for a narrower opening inside it first: a specific user, moment, format, style, price, or region.
- At most one idea may leave the core. Tag it **[Adjacent]** and say why it is worth the detour.

## Round 1: Research, then generate

Tell the user in one line that you are checking demand and rivals first, then:

1. **Collect demand signals.** Read `references/research.md` and run its Pass 1 searches before thinking up ideas.
2. **Generate from the signals.** Read `references/lenses.md` and turn the signals into 15+ candidates using at least 4 lenses. Apply its specificity gate and shortlist about 8.
3. **Check rivals and feasibility** for every shortlisted idea (Pass 2 and 3). Rate crowding Open, Gap, or Red ocean, and try to disprove every gap before relying on it. Keep searches in reserve for feasibility; it is the check that gets skipped when the budget runs out.
4. **Cut** anything with no demand evidence, anything rated Red ocean, and anything this user can't realistically build. Show at most 9; 4-6 survivors is normal. If fewer than 4 survive and the search budget allows, do one more pass on new signals, then show what you have. Never pad the list: 4 checked ideas beat 9 guesses.
5. **Cross-check the survivors** against everything you read, not just their own searches: every product you came across, for any idea, and every fact that hurts them. Cut or narrow what no longer holds.

**No search tool?** Say once, before the ideas: "No search available: demand and rivals below are from memory and unverified." Mark every idea [Inferred], still name the closest rivals you know of, and still cut the ones you know are crowded.

### Output format

If the user brought their own idea, open with a short verdict on it: what is already crowded, which legal or platform limit it hits, and which part is still open. That is the question they actually asked.

Then up to 9 ideas in 3 tiers, one or two short sentences per line. Skip a tier that has no survivors:

```
[#] Name — One-sentence pain + solution [Domain][Form][Time Window] [Sourced: <url> | Inferred]
    For whom + trigger moment.
    Evidence: what the source shows, with its date or number.
    Why now: concrete shift.
    Rivals: closest 1-3 by name, link the closest. [Open | Gap]: what they miss, and how you know.
    Buildable: the key dependency, and that you confirmed it is available. If you couldn't, write "not confirmed" and what to check.
    Caveat: the strongest fact you found against this idea.
    First 10: a reachable place or channel.
```

- **Safe (up to 3)**: people already pay for something close to this or are being forced to switch, a sourced gap (often a segment, price, or region), quick to ship
- **Stretch (up to 3)**: clear demand, some novelty or harder build
- **Wild (up to 3)**: contrarian or early bets. The evidence may be a sourced shift instead of existing complaints, but rivals and feasibility are still checked

An idea whose gap or key dependency is not confirmed can't be Safe or a top pick. Showing it in Stretch or Wild is fine, as long as it says so.

Tags: **Domain** (e.g. Dev Tools, Finance, Health), **Form** (App, CLI, Extension, SaaS, Bot, API, Service, Course, Hardware), **Time Window** (Weekend hack, 1-2 weeks, 1 month, 3 months+).

Then **Cut after research**: 2-3 tempting ideas you dropped, one line each, naming the rivals or blocker that killed them. This saves the user from chasing them later.

Then **Top 3 picks for you** (just the top 1 if you show 5 or fewer): numbers with one-line reasons tied to the evidence and the inferred profile. If nothing qualifies, say so and name the one check that would settle the strongest candidate.

Close with the reaction menu, plus the optional question if you have one:
- a number: deep dive that idea
- `more like #n` / `less like #n`
- `different direction`
- `surprise me`
- `combine #a #b`
- `more`: another round in the same mode, no repeats

Ideas that come from a reaction go through the same rival and feasibility checks. Reuse signals you already collected.

**STOP after Round 1 and wait for a reaction.** If the user replies "you pick" or similar, deep dive the top picks.

## Stage 2: Deep dive

Read `references/deep-dive.md` and produce one compact card per selected idea: positioning, demand evidence, who and scenario, 3 core features, comparison with 2-3 named rivals, monetization, MVP scope and build time, a 48-hour validation experiment with a success metric and kill criterion, first-10-users plan, main risk. If a search tool is available, research one level deeper than Round 1: open the rivals' own pages and user reviews. If that shows the gap is already filled, say so plainly and recommend dropping or reshaping the idea.

If 2+ ideas were deep-dived, read `references/scoring.md` and add the 1-5 scoring table plus scenario recommendations (weekend, long-term, fastest revenue, learning).

### Next step

End each deep dive by offering: scaffold the MVP (README + task list), draft landing page copy or a validation post, or refine the idea. Never start building unless asked.

## Pivoting

On "换个方向" / "different direction" / "something else", return to Round 1 with the new direction. Do not re-ask anything and reuse the inferred profile.

## Tone

- Direct and opinionated; don't hedge everything
- Concrete examples over abstract advice; explain the reason behind a pick
- Plain language; adapt jargon to the user's level
- Favor "boring with a real gap" over "exciting but impossible" and over "proven but already crowded"
- Match the user's language, including labels and tags (Chinese input gets Chinese output, English gets English)

## Constraints

- Flag ideas needing regulatory licenses (medical devices, financial services, etc.) explicitly
- Present ideas as hypotheses to validate, never as guaranteed. Research lowers the risk; it doesn't remove it
- State what you checked, not more: "none found in 2 searches", never "no competitors exist"
- In explore mode, cover at least 4 different domains
- Keep Round 1 easy to scan: the first line of each idea makes sense on its own, the lines under it stay short. Each deep-dive card fits about one page

## Self-check before sending

- [ ] No idea reads as a generic "AI-powered X"; each passes the specificity gate
- [ ] At most one question, and it comes after the ideas
- [ ] Assumptions stated in one line, naming the signals used
- [ ] Output language matches the user's
- [ ] With search: every idea has a demand source, at least one rival search, and a named dependency; none is a Red ocean
- [ ] Every "Gap" says what rivals miss and how I know, not just "simpler" or "with AI"
- [ ] Focused mode: every idea serves the user's core, with at most one marked [Adjacent]
- [ ] No product I read about anywhere in this session already does one of the ideas
- [ ] Every Caveat is the worst thing I know, including limits found while researching the user's own idea
- [ ] Every Safe idea and top pick has a confirmed gap and a confirmed dependency
- [ ] Every link was opened or seen in search results, and every number was read in its source
