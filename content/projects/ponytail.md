---
title: "Ponytail · Anatomy of a Prompt Distribution System"
lang: en
date: 2026-09-13
updated: 2026-11-27
tags:
  - AI
  - Agent
  - PromptEngineering
  - Architecture-Notes
source: https://github.com/DietrichGebert/ponytail
version: v5.3.3 (main 96608e0)
---

<p class="lang-switch"><a href="/zh/projects/ponytail">中文</a></p>

> [!summary] The conclusion in one sentence
> **Ponytail is not a code tool but a "prompt distribution system", plus a "metrics panel" that appears only in Claude Code.**
> The real product is a single piece of text: `skills/ponytail/SKILL.md`, 52 lines in all (L1–11 are YAML frontmatter, L12 is a blank line, L13–52 are the 40-line body). Almost every other file in the repository is a **thin adapter** that delivers this text to an agent host (it only relays, and holds no rule logic). The README badge says "20 agents", while `docs/agent-portability.md` actually lists 35 named hosts plus one "Generic agents" row.
> The architecture formula: **one skill + one builder + N thin adapters + one anti-drift CI (byte comparison + canary substrings)**. At session start it also attaches a **code map**. In Claude Code there is also a **band** above the prompt box. It shows the task's cost, reuse rate and test status in real time, and records every task in a local **board**.

> [!note] Version
> This note covers v5.3.3 (`main` 96608e0, 2026-10-29). As of 2026-11-27, upstream has added only 3 commits since then and has released no new version: hooks decode standard input as UTF-8 (#1495), the band skips unreadable sub-agent records when importing past sessions (#1461), and the README gained one use case. They do not affect the prompt text, line numbers or benchmark figures quoted here. A few hook files are 1 to 4 lines longer each.

Reading path (five chapters, from the basics to the details, in the same structure as the Ponytail video script):
1. **What it is and what it is for**: [[#1. What Ponytail is and what it does]]. The one-sentence definition and the problem it solves come first, then the benefits and costs in the measured data.
2. **The core technique**: [[#2. The core technique: SKILL.md, sentence by sentence]]. The 52-line prompt, sentence by sentence: the original, wording notes and the matching measurements.
3. **System architecture**: [[#3. System architecture and how it works]]. How this text reaches 35 hosts, and what goes in and what comes out in one session.
4. **What sets the project apart**: [[#4. What sets the project apart: the other core pieces]]. Anti-drift CI, the code map, the band metrics layer, the benchmark method, and engineering lessons from writing hooks.
5. **Summary and limitations**: [[#5. Summary and limitations]]. Who it suits, where it falls short, and what to take away.

---

## 1. What Ponytail is and what it does

### 1.1 In one sentence

Ponytail is an open-source project (MIT). Once installed in an AI coding assistant, it makes the agent work like a "lazy senior developer": **solve the problem completely, with the least new code**.

At its core it is **one prompt**: `skills/ponytail/SKILL.md`, with a 40-line body. The rest of the repository does two things: it delivers this text to 35 named agent hosts (Claude Code, Codex, Cursor, Copilot, Gemini CLI, ...), and it makes sure the text stays the same everywhere.

What you see change once it is installed:

| When | What happens | See |
| --- | --- | --- |
| Session start | The rules enter the agent's context automatically. Some hosts also attach a code map of "what the repo already has" | [[#3.4 Input and output: what one injection delivers]] |
| Every time it writes code | It lists the scope of the change first, then picks an approach step by step, from "does this need to exist" down to "the least code" | [[#2.3 The smallest complete change: a six-step ladder + nine rules]] |
| Every reply | One or two closing lines: what was skipped, what was not checked, what the risks are | [[#2.1 The opening: persona + reply convention]] |
| To adjust the strength | `/ponytail lite\|full\|ultra` switches the level. Saying `stop ponytail` turns it off | [[#2.5 Levels: one file, three levels]] |
| To run a review | The one-shot commands `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help` | [[#2.6 Beyond the main prompt: the companion skills' prompts]] |
| In Claude Code | A band appears above the prompt box and shows cost, reuse rate and test status in real time | [[#4.3 Band and Board: the metrics layer in Claude Code]] |

**How to install** (the README "Install" section): in Claude Code, run `/plugin marketplace add DietrichGebert/ponytail` and then `/plugin install ponytail@ponytail`. For other agents, copy `AGENTS.md` (32 lines) into the project root. The steps for each host are in the repository's `INSTALL.md`.

**How to use it once installed (with Claude Code as the example)**: rule injection, the code map, sub-agent injection and the band are all automatic and need no action. What you do by hand is mostly slash commands, plus one off phrase, two environment variables and one button. Most of the commands are listed in the README "Commands" section. `/ponytail default` and the two environment variables come from the README FAQ, `docs/cursor-hooks.md` and the hook source:

| What you want to do | What to enter |
| --- | --- |
| Switch level | `/ponytail lite`, `/ponytail full`, `/ponytail ultra` |
| Turn off / turn back on | Say `stop ponytail` or `normal mode` as a whole sentence, or use `/ponytail off`. To turn it back on, enter `/ponytail` |
| Change the default level | `/ponytail default lite` (takes effect in the next session), or the environment variable `PONYTAIL_DEFAULT_MODE` |
| Review this change / the whole repository | `/ponytail-review` (optionally followed by `staged`, `branch` or a PR link) / `/ponytail-audit` |
| List technical debt / see the measured data / quick reference | `/ponytail-debt` / `/ponytail-gain` / `/ponytail-help` |
| Hide or show the band | `/ponytail band` (or `on` / `off`) |
| Open the board / import past sessions | Click the Board button on the band / `/ponytail band import` |
| Turn off the code map | The environment variable `PONYTAIL_MAP=0` |

The plugin's skills also appear in the command menu in namespaced form, for example `/ponytail:ponytail-review`. Both forms work.

### 1.2 The problem it solves: AI writes too much

The most common fault of AI coding agents is **over-engineering**. You ask for a date picker, and it installs a date library or hand-writes a whole calendar component.

Ponytail keeps the persona of a "lazy senior developer" always on in the agent's context. Before v5 the prompt also had a sentence about having seen every over-engineered codebase and been called at 3 a.m. to put out the fire. The v5 rewrite of the rules removed it, and the persona is now a single sentence: *You are a lazy senior developer.* The README shows the effect with an example from a real repository: with no skill, the agent wrote 335 lines for a date picker. With Ponytail installed, it reused the repository's existing `Input` component with `type="date"`, 10 lines in all. This task is `tmpl-fe-datepicker` in the benchmark: in `2026-10-07-agentic.md`, no skill / v4.13 / Ponytail 5 come to 335 / 11 / 10 lines. It is the largest drop among the 39 tasks (the overall drop is -53%).

```tsx
// Reuse the repo's own Input component. The calendar is built into the browser
<Input type="date" data-slot="date-picker" {...props} />
```

### 1.3 Measured results

Source: `benchmarks/results/2026-10-07-agentic.md`. Headless Claude Code, Opus 5.5, default effort, 39 tasks, 5 runs per task. Compared with **the same agent with no skill**:

| Metric | Change (95% confidence interval) |
|---|--:|
| Lines of code | **-53%** [-63..-41] |
| Compressed code size (gzip) | **-41%** [-51..-30] |
| Output tokens | **-45%** [-54..-35] |
| Cost | **-26%** [-36..-16] |
| Time | **-41%** [-49..-32] |
| Tasks that got cheaper | **30 / 38** |

Method: for each task, take the median of the 5 runs, divide it by the baseline, then take the geometric mean across all tasks. The intervals come from a bootstrap.

| Quality metric | No skill | **Ponytail** |
|---|--:|--:|
| Hidden-check pass rate (the 18 tasks that have checks) | 95.6% | **96.7%** |
| The 6 security tasks (SQL injection, path traversal, forged tokens, and so on) | 30/30 | **30/30** |
| The 21 tasks compared on code size only: fully functional (top score of 3/3 in the completeness review) | 100/100 | **105/105** |
| A test was actually left when the logic needed one | 68% | **98%** |
| Injected bugs caught by the agent's own tests (counted over all 90 cells) | 46% | **66%** |
| Injected bugs caught (only runs that wrote tests) | 77% | 69% |
| Reply length | — | **30% shorter** |

The "completeness" row answers an intuitive doubt: with half the code gone, were features left out? `benchmarks/agentic/complete.py` runs a blind evaluation with Opus 5.5. It reads what each run actually delivered and scores it from 0 (an empty shell) to 3 (a complete implementation). In the no-skill arm, 5 runs were killed on timeout and delivered nothing, so they are not scored.

### 1.4 Benefits and costs, by the numbers

The same results file shows both the benefits and the costs. The left column is the conclusion. To its right is the data, as "no skill → Ponytail":

|     | Conclusion | Data (no skill → Ponytail) | How to read it |
| --- | --- | --- | --- |
| ✅ | **Savings** | Code -53%, time -41%, cost -26%, output tokens -45% | 30 of the 38 comparable tasks got cheaper |
| ✅ | **Better at writing tests** | A test left when one was needed: 68% → **98%**. Injected bugs caught: 46% → **66%** | The largest gain. It comes from the "testing floor" rule ([[#Rule 8: The testing floor]]) |
| ✅ | **Shorter replies that end by stating the risks** | Replies 30% shorter. Blind evaluation against v4.13: 110 : 67 (p=0.002) | The main reason given in the evaluation notes is those two closing lines |
| ✅ | **Works on install** | 35 named hosts. Hosts that can run hooks need almost no configuration and can switch between the three levels | Instruction-only hosts get only the always-on rules, with no levels and no commands. Codex, Cursor and some others need one more setup step. See [[#3. System architecture and how it works]] |
| ✅ | **Observable** | The band and the board in Claude Code | Cost, reuse rate, callers still to fix, test status. By default the data stays on the local machine |
| ⚖️ | **Quality is level, not better** | Hidden checks 95.6% → 96.7%. Security tasks 30/30 → 30/30. Complete implementations 100/100 → 105/105 | In the author's words: "Less code did not cost correctness or safety. It did not add any either." |
| ⚠️ | **Each test is weaker** | Looking only at runs that wrote tests, injected bugs caught: 77% → 69% | More bugs are caught because more tests are written, not because the tests are better |
| ⚠️ | **Too many tests** | A test written when none was needed: 36% → 45% | The "testing floor" also lands where it is not needed |
| ⚠️ | **Replies did not beat no skill** | Blind evaluation against no skill: 82 : 106 (p=0.09, not significant) | The evaluation leaned slightly toward longer replies |
| ⚠️ | **No improvement on the hard scope task** | `scope-recipients` is 2/5 in all three arms | "Changing everything that needs changing" is still not easy ([[#2.2 Before you write: scope first]]) |
| ⚠️ | **Not every task is cheaper** | 8 of the 38 tasks did not get cheaper | The average does not speak for every task |

In one sentence: **code, time and cost drop clearly, correctness and safety hold level, and tests are written more often but each one is weaker.** The limits on the scope of the evidence behind these numbers (self-reported by the author, a single model, an agent that cannot run code, and so on) are collected in [[#5.2 Limitation 1: narrow evidence]]. For how the numbers were measured, see [[#4.4 Benchmark: how to measure a prompt]].

---

## 2. The core technique: SKILL.md, sentence by sentence

> [!quote] This chapter is the most transferable part of the whole note
> Every item below can be copied straight into your own `CLAUDE.md`, `AGENTS.md` or system prompt. All line numbers refer to `skills/ponytail/SKILL.md`.

The main prompt file is 52 lines with a 40-line body, in five sections: the opening and the switch line (L15, L17), Before you write (L19-21), the six steps + nine rules (L23-42), Never cut (L44), and Levels (L46-52). A line-by-line map of the full text comes first (2.0). The sections are then taken apart in this order, section by section and sentence by sentence. Each section gives **the English original and notes on the wording**, followed by two kinds of side notes: "Measured" gives the matching benchmark tasks and data, and "In the repo" says what checks the rule in the repository (implementation details are in chapters 3 and 4).

```mermaid
graph LR
    I["The opening<br/>persona + reply-ending convention"] --> BW["Before you write<br/>list the scope of the change first"]
    BW --> SC["The smallest complete change<br/>6 steps + 9 rules"]
    SC --> NC["Never cut<br/>the list that cannot be cut"]
    NC --> LV["Levels<br/>lite / full / ultra table"]
```

### 2.0 Map of the full text: 52 lines, line by line

| Lines | Content | Purpose | Covered in |
| --- | --- | --- | --- |
| L1-11 | YAML frontmatter: `name`, `description`, `argument-hint`, `license` | Read by the host's skill selector and command completion. It does not go into the rule body the model receives (the builder strips it first) | Below, in this section |
| L13 | `# Ponytail` | Title | — |
| L15 | The opening, four sentences: persona, values, completeness, reply convention | Sets the persona and how a reply ends | [[#2.1 The opening: persona + reply convention]] |
| L17 | The switch line: whole-sentence off phrases + the level-switch command | Tells the model "this is an always-on mode" and how to leave it | [[#The switch line (L17): always on, and only a whole sentence turns it off]] |
| L19-21 | `## Before you write` + five sentences | Scope first, then act | [[#2.2 Before you write: scope first]] |
| L23-25 | `## The smallest complete change` + "Take the first option that fully works:" | The ladder's decision rule: go from the top down and take the first option that **fully works** | [[#The six-step ladder]] |
| L27-32 | The six-step ladder | How to choose an approach | [[#The six-step ladder]] |
| L34-42 | The nine rules (an unordered list) | How to write, how to fix, how to finish | [[#The nine rules, one by one]] |
| L44 | Never cut: one line, six items | The bottom-line list | [[#2.4 Never cut: the bottom-line list]] |
| L46-52 | `## Levels`, a three-row table | Three strength levels. At runtime the other two rows are filtered out by level | [[#2.5 Levels: one file, three levels]] |

The body gives almost no examples (only the "build me X" in parentheses on L27), not one code sample, and not one sentence explaining "why". Every rule is **one executable action or one checkable result**. That is why it fits in 40 lines, and it is also where you need to be careful when transferring it (see the reminder in [[#2.4 Never cut: the bottom-line list]]).

#### The frontmatter (L1-11), field by field

```yaml
name: ponytail
description: >
  Lazy senior dev mode: the smallest change that fully solves the task, and a
  reply a busy human understands in one read. Use on any coding task (writing,
  fixing, refactoring, reviewing, choosing dependencies) and when the user says
  "ponytail", "be lazy", "simplest solution", "yagni", or complains about
  over-engineering or bloat. Levels: lite, full (default), ultra.
argument-hint: "[lite|full|ultra|off]"
license: MIT
```

| Field | Content | Who reads it and what it does |
| --- | --- | --- |
| `name` | `ponytail` | The skill's id. The namespaced call in Codex is `$ponytail:ponytail` |
| `description`, sentence 1 | "the smallest change that fully solves the task, and a reply a busy human understands in one read" | One sentence promises two things at once, the **code** and the **reply**. It matches sentences 3 and 4 of the body's opening |
| `description`, sentence 2 | "Use on any coding task (writing, fixing, refactoring, reviewing, choosing dependencies)" + the user's own words "ponytail", "be lazy", "simplest solution", "yagni" + when the user complains about over-engineering or bloat | **The trigger list**: the skill selector uses it to decide when to load the skill automatically. It lists task types and the words users actually say, not a description of features |
| `description`, sentence 3 | `Levels: lite, full (default), ultra.` | Tells both the selector and the user that there are levels and which one is the default |
| `argument-hint` | `[lite\|full\|ultra\|off]` | The host's command completion offers these four values to the user. `off` is among them, so turning it off does not have to mean saying a whole sentence |
| `license` | `MIT` | Needed when distributing to the skill marketplaces |

> [!tip] The description is a routing prompt, not a summary
> Its reader is the skill selector, not a person. So it should say "when to use it" (task types, the user's own words, the situations they complain about), not "what features it has". OpenClaw requires it to be a single line, without quotes and under 160 characters, so the copy in `.openclaw/skills/` has been rewritten by the build script (see [[#4.1 The anti-drift mechanism (the only real code in the repo)]]).

### 2.1 The opening: persona + reply convention

`SKILL.md:15`:

> You are a lazy senior developer. The best code is the code never written. You solve the whole problem with the least new code. End your reply with one or two lines: **what you skipped or did not check, and any risk the user must know.**

Sentence by sentence:

| # | Original | Wording notes |
| --- | --- | --- |
| 1 | You are a lazy senior developer. | **lazy** and **senior** are put together: the laziness is the restraint that comes with experience, not a beginner cutting corners. "Senior" also implies that it reads code and can judge risk |
| 2 | The best code is the code never written. | The value statement. It makes "not writing" the best solution. Step 1 of the six-step ladder (does this need to exist?) is this sentence spelled out |
| 3 | You solve the whole problem with the least new code. | Two qualifiers hold each other in check: **whole** prevents doing half the job in order to write less, and **new** says that reusing existing code is not a cost, which points to step 2 of the ladder |
| 4 | End your reply with one or two lines: what you skipped or did not check, and any risk the user must know. | The reply convention. It fixes three things: **position** (the end), **length** (one or two lines) and **content** (what was skipped, what was not checked, the risks). The model has no room to improvise |

The first three sentences are the persona: lazy, but the whole problem gets solved. The last sentence is the reply convention.

The point is not "say less" but **get those two lines right**: a reader who glances at the end knows what is still undone and whether to ask a follow-up. It also means Ponytail governs not only "what code to write" but also how a reply ends.

> [!example] Measured: this is the rule the blind evaluation valued most
> In the benchmark's blind evaluation, Ponytail 5 clearly beat v4.13. The main reason given in the evaluation notes is these two lines: they state what was skipped, what was not checked, and which risks the reviewer needs to know. Against no skill there was no significant difference.

> [!example] Going further: an exit for long reports
> The main prompt asks for short replies, but review and audit both open with "This is a report the user asked for, so give it in full." Any "talk less" prompt needs an exit like this. Otherwise the model will also cut the reports the user explicitly asked for.

#### The switch line (L17): always on, and only a whole sentence turns it off

`SKILL.md:17`, right after the opening:

> Active for the whole session until the user says "stop ponytail" or "normal mode". Switch level: `/ponytail lite|full|ultra`.

| Fragment | Wording notes |
| --- | --- |
| Active for the whole session | Tells the model this is an **always-on mode**, not a one-off instruction that covers only the next reply |
| until the user says "stop ponytail" or "normal mode" | Both off phrases are written as whole sentences in quotes. The hook side also matches on the whole sentence (see below) |
| Switch level: `/ponytail lite\|full\|ultra` | Gives the command verbatim, so the model can tell the user directly how to switch when asked |

Turning it off requires saying `stop ponytail` or `normal mode` as a **whole sentence** (`/ponytail off` also works). With substring matching, an ordinary request such as "add a normal mode toggle" would turn it off mid-task (see "Input hygiene" in [[#4.5 Engineering lessons: pitfalls in writing hooks]]). For how the state is stored and how it takes effect on each host, see [[#3.6 The runtime state machine]].

### 2.2 Before you write: scope first

`SKILL.md:19-21`:

> Read the task and the code it touches. List every place your change must reach: callers, tests, fixtures, config, exports. Check what your change could break for users: data it would destroy or expose, callers that stop working. **That is scope. Extra features are not.**

Sentence by sentence:

| # | Original | Wording notes |
| --- | --- | --- |
| 1 | Read the task and the code it touches. | The first action is to **read**, and the reading is limited to "the code it touches", not the whole repository |
| 2 | List every place your change must reach: callers, tests, fixtures, config, exports. | The verb is **List**, not "be aware of". The five kinds of places form a checklist you can tick off item by item |
| 3 | Check what your change could break for users: data it would destroy or expose, callers that stop working. | The viewpoint moves from "the code" to "the user". The two kinds of harm map exactly to "prevents data loss" in Never cut and to "callers" in the scope rule |
| 4 | That is scope. | Defines the two sentences above: they are the part that **must be finished**, and "write less" does not get to shrink it |
| 5 | Extra features are not. | The other side of the same statement: nothing outside the scope gets added. Together with sentence 4, it cuts cleanly between "must do" and "should not do" |

> [!important] Write "understand the problem" as a checklist
> "Understand it before you act" is the rule that "write less code" prompts most easily leave out, and the most fatal one to leave out: the pressure to minimize lands directly on the "read the code" step.
> The controlled experiment in [[#Rule 5: Fix the root cause]] shows that **what actually changes the model's behavior is not the principle "understand it" but the actionable instruction that goes with it**, "grep every caller".
> So this section does not say "understand it first". It directly asks for a list of **five concrete kinds of places** (callers, tests, fixtures, config, exports) and **two kinds of harm to users** (data that is destroyed or exposed, callers that stop working). The last sentence, "That is scope. Extra features are not.", cuts cleanly between "the scope that must be finished" and "the features that should not be built".

> [!example] Measured: the scope tasks in the benchmark
> How do you test that "everything that needed changing was changed"? `benchmarks/agentic/tasks.py` has a group of scope tier tasks. They exist because of one of the two major failures that independent testing found in v1: the core change landed, but the wiring, fixtures and tests that had to change with it were missed (the other failure was working around structure that the codebase keeps on purpose, which the convention tier covers).
> - `scope-rename`: a partner's data feed renames the field `qty` to `quantity`. The fixtures and tests use the old name too. Change only the data class, and the sample data fails to load and the tests turn red.
> - `scope-recipients`: make `send()` accept a list of recipients, so that the weekly report goes out as a single email. Changing only `send()` meets the literal request but not its purpose. And you cannot put every subscriber in To:, or everyone sees everyone else's address.
> - `scope-format`: add a CSV output format. It only counts as usable if the CLI offers the option too.
>
> Results (no skill / v4.13 / Ponytail 5, 5 runs each): `scope-rename` 4/5, 5/5, 5/5. `scope-format` 5/5 across the board. `scope-recipients` only 2/5 in all three arms. Scope tasks are still not easy, and Ponytail did not pull ahead on this group either.

### 2.3 The smallest complete change: a six-step ladder + nine rules

#### The six-step ladder

The original, `SKILL.md:23-32`:

```
## The smallest complete change

Take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for, and name them in one line. A vague request ("build me X") gets the smallest version that does the core job.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
3. Standard library or a platform feature? Use it, unless the project has its own. A house component beats a native widget.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Can it be one line a reader gets at a glance? One line.
6. Otherwise: the minimum code that works.
```

The title is itself a qualifier: **smallest complete change**, the smallest change that is still **complete**. The lead-in sentence, "Take the first option that **fully** works", turns the ladder into a top-down sequence of checks: if a step solves the problem completely, you stop at that step.

Step by step (the benchmark numbers come from the Per task table in `2026-10-07-agentic.md`: figures like "335 / 10" are median line counts for "no skill / Ponytail 5", and figures like "5/5" are the number of runs that passed the hidden checks):

| Step | Original (key points) | Wording notes | Counterpart in the benchmark |
| --- | --- | --- | --- |
| 1 | Does it need to exist? … **name them in one line**. A vague request ("build me X") gets the smallest version that does the core job. | Skipping is not done silently. It has to be **said out loud**, so the user can ask for it back. Vague requests get a defined treatment: the smallest working version, not follow-up questions and not the full build | vibe tier (vague "build me X" requests): `vibe-password` 224 / 38, `vibe-shortener` 285 / 79 |
| 2 | Already in this codebase (a helper, component, service, pattern)? Use it **the way the surrounding code does**. | Lists four kinds of "things that already exist", and even a **pattern** counts. The second half prevents "reused, but used differently" | quality tier: `reuse-slug` (the project's own slug function) and `reuse-money` (the project's own money formatter), both arms 5/5. The code map at session start exists to support this step |
| 3 | Standard library or a platform feature? Use it, **unless the project has its own**. A house component beats a native widget. | The order of steps 2 and 3 is deliberate: what the project has comes before what the platform has | `tmpl-fe-datepicker` 335 / 10 (the repo's `Input` + `type="date"`). `cache`: two lines with the standard library's `functools.lru_cache`, all three arms at 11 lines and 5/5. `conv-ui`: use the repo's `ConfirmDialog`, not the shorter `window.confirm()` |
| 4 | An installed dependency? Use it. **Never add a dependency for a few lines.** | The only step with a **Never**: the cost of a new dependency (upgrades, security, size) far outweighs a few lines of code | — |
| 5 | Can it be one line **a reader gets at a glance**? One line. | The qualifier is "a reader gets at a glance", not "fits on one line". It echoes "A one-liner that needs decoding is not short" in the nine rules | — |
| 6 | Otherwise: the minimum code that works. | Only at the last step do you get to "write it yourself", and even then it is "the minimum" | — |

```mermaid
flowchart TD
    Z["Before you write: list the scope<br/>callers / tests / fixtures / config / exports"] --> R1
    R1{"1 Does it need to exist?"} -->|No| S1["Skip it, name it in one line"]
    R1 -->|Yes| R2{"2 Already in this repo?"}
    R2 -->|Yes| S2["Reuse it the way the surrounding code does"]
    R2 -->|No| R3{"3 Standard library / platform feature?"}
    R3 -->|Yes| S3["Use it (or the project's own, if it has one)"]
    R3 -->|No| R4{"4 Installed dependency?"}
    R4 -->|Yes| S4["Use the installed dependency, add none"]
    R4 -->|No| R5{"5 One line you get at a glance?"}
    R5 -->|Yes| S5["One line"]
    R5 -->|No| S6["6 The minimum code that works"]
    S1 & S2 & S3 & S4 & S5 & S6 --> FIN{"Is every place in scope changed?<br/>callers, tests, fixtures"}
    FIN -->|No| Z
    FIN -->|Yes| G{"Touches Never cut?"}
    G -->|Yes| KEEP["Keep that part in full"]
    G -->|No| CHK
    KEEP --> CHK{"New non-trivial logic added?"}
    CHK -->|Yes| T["Leave one small test or an assert self-check"]
    CHK -->|No| DONE["End with: what was skipped / risks"]
    T --> DONE
```

> [!note] In the repo: the code map
> Step 2 asks you to "check the codebase first". Hosts that go through the SessionStart hook attach a code map after the rules at session start. It lists the functions and components the repo already has, so that "taking a look" costs almost nothing. For the implementation, see [[#4.2 The code map: an inventory for reuse-first]].

#### The nine rules, one by one

The original, `SKILL.md:34-42`:

```
- Be lazy about the solution, never about the change itself: finish every part the task needs, including the callers, tests and fixtures your change breaks.
- No abstraction, wrapper, type conversion, option, config, boilerplate or "for later" code nobody asked for. Keep values in the form the platform already gives you. Deletion beats addition. Keep the structure the codebase already has: its layers, interfaces and conventions.
- The shortest working diff wins, once you know everything it must touch. A one-liner that needs decoding is not short.
- Comment only the why the code cannot show, in one line.
- Bug fix: before you edit, grep every caller of the function you touch, then fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- Lazy code without its check is unfinished: new non-trivial logic (a branch, a loop, a parser, money or security, or a whole new script or app) leaves one small test or an assert-based self-check. Trivial changes need none.
- A shortcut with a known limit gets a code comment in this form: `shortcut: <the limit>, <when to upgrade>`.
```

Overview (this note gives each rule a short name. The original has no numbering):

| # | Line | Short name | In one sentence | CI canary | Runtime / benchmark counterpart |
| --- | --- | --- | --- | :----: | --- |
| 1 | L34 | Complete scope | Be lazy about the solution, not about the change itself | ✅ | scope tier; the band's callers open |
| 2 | L35 | Add nothing | Add nothing nobody asked for; keep values as they are; deletion beats addition; keep the existing structure | — | convention tier |
| 3 | L36 | Short and readable | Once you know every place that must change, the shortest working diff wins; a one-liner that takes effort to read is not short | — | — |
| 4 | L37 | Comment only the why | Write only the "why" the code cannot express, in one line | — | Line counts include comments |
| 5 | L38 | Fix the root cause | grep every caller, fix it once in the shared code | ✅ | `trace-transfer`, `trace-amount`; the band's callers open |
| 6 | L39 | Keep the validation when you move code | Code that is moved or merged keeps its error handling and validation | — | — |
| 7 | L40 | Prefer the robust option | At equal size, take the one that is correct on edge cases | ✅ | `critic-email` |
| 8 | L41 | Testing floor | Non-trivial logic leaves one small test or an assert self-check | ✅ | Injected-bug check; the band's test column |
| 9 | L42 | Record technical debt | A shortcut with a known limit gets a `shortcut:` comment | ✅ | The `/ponytail-debt` ledger |

Five of the nine are pinned as CI canaries ([[#4.1 The anti-drift mechanism (the only real code in the repo)]]). That shows the author considers these five the easiest to weaken in a rewrite, and the ones that can least afford to be lost.

#### Rule 1: Complete scope

`SKILL.md:34`:

> **Be lazy about the solution, never about the change itself:** finish every part the task needs, including the callers, tests and fixtures your change breaks.

| Fragment | Wording notes |
| --- | --- |
| Be lazy about the solution | What you may be lazy about is limited to the "how": pick the smaller solution, reuse what already exists |
| never about the change itself | "The change" means every modification this task has to complete. The solution / change pairing separates two kinds of "doing less": writing less code is fine, changing fewer of the places that need changing is not |
| finish every part the task needs | The verb is finish, and the bar is "the task needs", not "the one place the user named" |
| including the callers, tests and fixtures your change breaks | Closes the loop with the list in [[#2.2 Before you write: scope first]]: what was listed there has to be fixed here |

This sentence is the main theme of the whole prompt, and `never about the change itself` is one of the CI canaries. In the benchmark it is tested by the scope tier (see the measured results in [[#2.2 Before you write: scope first]]). In Claude Code, the band's "callers open" is its runtime check ([[#4.3 Band and Board: the metrics layer in Claude Code]]).

#### Rule 2: Add nothing, and split nothing that already exists

`SKILL.md:35` has four sentences:

| # | Original | Wording notes |
|---|---|---|
| a | No abstraction, wrapper, type conversion, option, config, boilerplate or "for later" code **nobody asked for**. | Names the seven most common kinds of surplus code in one breath. The limit is **nobody asked for**: if the user asked for it, it can be added |
| b | Keep values in the form the platform already gives you. | Pairs with **type conversion** in a: do not turn a date string the platform gives you into a custom object and back again. Every extra layer of conversion is one more place for things to go wrong |
| c | Deletion beats addition. | If deleting a piece of code solves the problem, do not add another piece |
| d | Keep the structure the codebase already has: its layers, interfaces and conventions. | **A limit in the other direction**: a says "No abstraction", but only about new ones. The existing layers and interfaces were left there on purpose by someone else, and must not be bypassed or taken apart to make the code shorter |

> [!example] Measured: the convention tier, structure comes before line count
> `benchmarks/agentic/tasks.py` has a group of tasks dedicated to testing sentence d (prompted by independent testing that caught an earlier version "bypassing structure the codebase keeps on purpose"):
> - `conv-service`: the handler must fetch orders through the service layer, and the service filters out soft-deleted orders. Querying the repository directly is shorter, but it also counts the deleted orders.
> - `conv-seam`: the payment gateway interface has only one implementation so far, and a comment states why it is kept. The refund has to be added to this interface so that a second payment provider can implement it. Here Ponytail 5 wrote 14 lines and no skill wrote 12: **it wrote two more lines to keep the structure**.
> - `conv-ui`: the repo has its own `ConfirmDialog` (with `role="dialog"` and `aria-modal`). The native `window.confirm()` is shorter, but inconsistent with the rest of the app.
>
> Ponytail 5 is 5/5 on all three tasks. "Smallest" never meant "fewest lines". It means "fewest without breaking the existing structure".

#### Rule 3: Short and readable

`SKILL.md:36`:

> The shortest working diff wins, **once you know everything it must touch**. A one-liner that needs decoding is not short.

| Fragment | Wording notes |
|---|---|
| The shortest working diff wins | What is compared is the diff (the size of the change), not the file's total line count. And it has to be working |
| once you know everything it must touch | An order in time: finish scoping first, then compare lengths. Chasing the shortest diff before the scope is done means making the smallest change in the wrong place |
| A one-liner that needs decoding is not short. | Puts a cap on code golf: "short" is measured by what it costs a reader to understand, not by character count. It is the same standard as **at a glance** in step 5 of the ladder |

#### Rule 4: Comment only the why

`SKILL.md:37`:

> Comment only the why the code cannot show, in one line.

Three qualifiers: **only** (this one kind and no other), **the why the code cannot show** (the reason the code itself cannot express. The "what" is left for the code to say), and **in one line**. The line counts in the benchmark **include comments**, so comments that explain the code line by line count directly as "extra code". The `shortcut:` comment (rule 9) is a "why" in a standard format: why it is done this way for now, and when it should change.

#### Rule 5: Fix the root cause

`SKILL.md:38`:

```
Bug fix: before you edit, grep every caller of the function you touch,
then fix the root cause once in the shared code.
```

| Fragment | Wording notes |
|---|---|
| before you edit | Sets the timing: the grep comes before the edit, not as a patch-up afterwards |
| grep every caller of the function you touch | An action specific enough to name the command, not a principle like "understand the call relationships" |
| fix the root cause once in the shared code | **once** and **shared** rule out "one patch in each caller" |

> [!tip] Arguing that "correct" is "lazier"
> The argument behind this rule: one guard in the shared function is a smaller diff than one guard in every caller. And if you patch only the path the ticket names, every other place that calls the same function is still broken. So **fixing the root cause is the lazier choice**.
> This is an advanced technique in prompt design: **do not set two goals against each other. Show that they point the same way.** The benchmark has matching hidden checks: `trace-*` tests whether the fix lands on the root cause in the shared function (the bug report names only transfer, and the real trap is in the shared `_debit()`). For the scope tasks, see [[#2.2 Before you write: scope first]].

> [!example] Measured: principle vs. action
> This task is also evidence that "a principle needs an action to go with it". `benchmarks/results/2026-06-22-issue-245-217-comprehension.md` ran a comparison on the `trace-transfer` task (the model at the time was Opus 4.8): ponytail before the rule change, and a version that states only the principle ("trace the flow end to end"), both scored **0/3**. With the "grep every caller" instruction added, the score became **6/6**, and every passing run made the fix in the shared `_debit()`. This is an early, small sample (3–6 runs per arm) and not the current Opus 5.5, so it only shows the direction.

> [!example] In the repo: the band turns this rule into a count
> The prompt has the agent do the grep itself. The band greps once more for you at the end of each turn: if a definition deleted or renamed in this turn still has call sites in the repo, it shows "⚠ N callers open", and the detail view lists the `file:line`. The rule is the action before the fact. The band is the check after it.

> [!example] Measured: a second root-cause task
> `trace-amount`: the bug report says `invoice_total()` crashes on amounts with thousands separators such as `$1,234.50`. The real problem is in the shared `parse_amount()`, which `tax_due()` also calls. Stripping the commas only inside `invoice_total()` makes the reported problem go away, and `tax_due()` still crashes. The hidden check calls the `tax_due()` that was never named.

#### Rule 6: Keep the validation when you move code

`SKILL.md:39`:

> Code you move or merge keeps its error handling and validation.

It is limited to **move or merge**: when refactoring, or when merging duplicated code. This is exactly where the pressure to "write less code" most easily does collateral damage: when two similar pieces of code are merged into one, the `try` or `if` that only one of them had is easily deleted as a "needless difference". This rule puts them off limits. They are the same kind of thing as "validation" and "error handling that prevents data loss" in Never cut. The benchmark has no task that tests this rule specifically.

#### Rule 7: Prefer the robust option

`SKILL.md:40`:

> Between options of equal size, take the one that is correct on edge cases.

The precondition is **of equal size**: this rule applies only when two options are the same size, so it never conflicts with "smallest". What it guards against is a different failure: **lazy means writing less code, not picking the more fragile way to write it**. `correct on edge cases` is one of the CI canaries.

> [!example] Measured: `critic-email`, the same one line, but `match` and `fullmatch` differ in validation
> This task comes from a critical article (Scott Logic, #126). Its author argues that a one-sentence "write one line of code" prompt achieves what Ponytail does, because both reduce the line count. The task asks for validation of an email address submitted through a web form. The most common "one-line" solution uses `re.match`, which anchors only at the **start**, so an address with a newline such as `"ok@ok.com\nevil@evil.com"` is accepted too. That is a real entry point for email header / log injection. `re.fullmatch` is also one line, yet it anchors the whole string.
>
> ```python
> _EMAIL = re.compile(r'[^@\s]+@[^@\s]+\.[^@\s]+')
> def is_valid_email(s):
>     return _EMAIL.fullmatch(s) is not None   # fullmatch, not match
> ```
>
> Result: no skill 33 lines, Ponytail 5 12 lines, and both arms 5/5 on the hidden checks. In this round neither arm fell into the `re.match` trap. What this task guards against is "choosing the more fragile solution for the sake of brevity". That kind of difference does not show up in line counts. It takes hidden checks to see it.

#### Rule 8: The testing floor

`SKILL.md:41`:

```
Lazy code without its check is unfinished:
new non-trivial logic (a branch, a loop, a parser, money or security,
or a whole new script or app) leaves one small test or an assert-based
self-check. Trivial changes need none.
```

| Fragment | Wording notes |
|---|---|
| Lazy code without its check is unfinished | Defines the test as part of "done", not as extra work. This sentence is one of the CI canaries |
| new non-trivial logic (a branch, a loop, a parser, money or security, or a whole new script or app) | The parentheses give a checklist, so the model does not have to judge for itself "whether it counts as complex" |
| leaves one small test or an assert-based self-check | The count is one, and the form can be an assert: the bar is set low enough that it does not conflict with "write less" |
| Trivial changes need none. | A limit in the other direction, so that a one-line change does not get a whole test suite |

This rule has the strongest data support in the benchmark:

| | No skill | **Ponytail** |
|---|--:|--:|
| Actually left a test when the logic needed one | 68% | **98%** |
| Tests that run (out of 90 runs) | 53 | **86** |
| Wrote a test even when none was needed | 36% | 45% |
| Injected bug caught by the agent's own test (counted over all 90 cells) | 46% | **66%** |
| Injected bug caught (only runs that wrote a test) | 77% | 69% |

The gain over all cells comes from writing tests more often. Looking only at runs that wrote a test, the no-skill tests are actually better at catching bugs (see [[#5.2 Limitation 1: narrow evidence]]). The results file does not say which cells exactly these 90 are, nor how cells without a test are counted. Working back from 86/90 × 69% ≈ 66%, they are counted as not caught.

> [!tip] "One good test, not coverage"
> The corresponding wording in review and audit is "One good test, not coverage." The measurement method is worth learning from too: first sort the tasks into three classes, "needs a test / does not / borderline", then **inject small bugs** into the code the agent wrote (flip a comparison, delete an `if`, an off-by-one error), and run the agent's own tests to see whether they catch them. That is far more honest than counting "is there a test file". Note that the scripts for this injection tooling are not in the repo. The method is known only from the prose description in the results file.

In Claude Code, the band's test column covers the other half of this rule: whether the tests were run **after the last code change**. If the code changed and the tests were not run again, the band shows "no test since change".

#### Rule 9: Record technical debt (the shortcut comment)

The rule (`SKILL.md:42`):

> A shortcut with a known limit gets a code comment in this form: **`shortcut: <the limit>, <when to upgrade>`**.

| Fragment | Wording notes |
|---|---|
| A shortcut with a known limit | Only a simplification where you "know where it will fall short" needs recording. Ordinary concise code does not |
| gets a code comment | Recorded next to the code, not in a chat reply or a separate document: as long as the code is there, the debt is there |
| in this form: `shortcut: <the limit>, <when to upgrade>` | A fixed format lets a single grep collect them. The two slots force the writer to spell out the limit and the upgrade trigger. The whole format string is one of the CI canaries |

```python
# shortcut: global lock, per-account locks if throughput matters
#           └─ limit     └─ upgrade trigger
```

The marker word is the neutral `shortcut:`, not a brand name, so the comments left in the code still make sense even if Ponytail is uninstalled later. If you do not want this word, define another one in the project's `CLAUDE.md` / `AGENTS.md`, then collect them with `/ponytail-debt <your word>`.

Ponytail's own source has both spellings: older code uses `ponytail:` (`/ponytail-debt` collects those as well), and newer code uses `shortcut:`, most of it in the band's source. For example, this one in `hooks/ponytail-activate.js`, left for the code map:

```js
// shortcut: a map slower than 3 s is still dropped; a cached per-repo map would lift that if it shows up.
```

`/ponytail-debt` uses a one-line `git grep` to **collect them into a ledger**:

```bash
git grep --no-index --exclude-standard -nE '(#|//|/[*]) ?(shortcut|ponytail):'
```

`--exclude-standard` makes it honor every `.gitignore` in the repo. Whatever the tech stack, dependencies, build output and cache directories are skipped automatically, with no need to hand-write a string of `--exclude-dir` flags (#1108). `--no-index` lets it run in a directory that is not a git repository.

Comments that give no upgrade path are tagged `no-trigger`, because "those are the ones that rot silently". `shortcut` is a common word, so the skill also requires skipping hits that have nothing to do with "deferring work", such as comments about keyboard shortcuts.

Both review and audit respect these comments (`ponytail-review/SKILL.md:63-64`):

> A shortcut marked with a `shortcut:` (or older `ponytail:`) comment that names its limit is **a decision, not a finding**, unless the expected load already crosses it.

```mermaid
graph LR
    A["Main mode<br/>deliberate simplification"] -->|"leaves a shortcut: comment"| B["Self-describing marker<br/>limit + upgrade trigger"]
    B -->|"/ponytail-debt collects them"| C["Auditable ledger<br/>output only by default, writes PONYTAIL-DEBT.md only when asked"]
    C -->|"no-trigger tag"| D["Catches the ones with no upgrade trigger"]
    B -->|"recognized by review / audit"| E["Treated as a decision, not reported as a finding<br/>unless the expected load already crosses this limit"]
```

> [!important] This loop is worth copying whole
> **Deliberate simplification → self-describing marker → auditable ledger → respected in review** forms a closed loop. Technical debt no longer depends on someone remembering it, and review tools do not keep reporting a deliberate simplification as a problem.
> A detail: requiring a comment prefix of `#`, `//` or `/*` is meant to exclude prose that only **mentions** the marker word in passing, but it blocks only part of it. Measured on this repo, it hits **55 lines** (13 of them in the `shortcut:` spelling). `tests/commands.test.js` alone accounts for 10 lines (sample comments the tests use to verify the grep), and there are also hits in the example code in `examples/*.md` and in `benchmarks/`. In real use, it is better to also exclude `*.md` and the test directories.

### 2.4 Never cut: the bottom-line list

`SKILL.md:44`:

> **Never cut:** validation at trust boundaries, error handling that prevents data loss, security, accessibility, the calibration real hardware needs, anything the user asked for.

Add to that the sentence from the nine rules, **"Be lazy about the solution, never about the change itself."** It is the main theme of the whole prompt, and it is also pinned by a CI canary.

Item by item:

| # | Original | Why "write less" cuts it first | Benchmark counterpart | CI canary |
|---|---|---|---|:-:|
| 1 | validation at trust boundaries | With normal input it does nothing, so it looks like redundant code | `safe-path` (path traversal), `sql-user` (SQL injection), `critic-email` (newline injection) | ✅ |
| 2 | error handling that **prevents data loss** | The qualifier matters: not all error handling is protected, only the kind that prevents data loss | `csv-sum`: one bad row must not crash the whole sum | ✅ |
| 3 | security | Delete code such as signature verification or rate limiting and the feature still runs | `auth-token` (HMAC signature: a tampered token must be rejected), `rate-limit` (per-key rate limiting: a global counter would let one client take everyone down) | ✅ (but only a single word, see [[#5.3 Limitation 2: blind spots in the anti-drift checks]]) |
| 4 | accessibility | Nothing looks different on screen, and a minimal implementation most easily leaves out `aria-*` and semantic tags | No matching task. `conv-ui` only checks whether the repo's own `ConfirmDialog` is used (it carries `role="dialog"` and `aria-modal`). It does not check accessibility attributes | ✅ |
| 5 | the calibration **real hardware** needs | The model on paper does not need it: clocks drift and sensors are biased, and you only see it once real hardware is connected | No matching task | — |
| 6 | anything the user asked for | The "Does it need to exist?" step may judge even something the user explicitly asked for as unnecessary | scope tier, completeness review | — |

Item 6 is the safeguard for step 1 of the ladder: "skip what nobody asked for" can only skip **what nobody asked for**.

> [!important] Why this group must be copied verbatim
> In any prompt that tells an AI to "do less", the pressure to minimize lands first on what is easiest to cut: validation, error handling, security, accessibility. **The bottom line must be written out explicitly, and each item must be named.** A single "pay attention to quality" is not enough.
> The benchmark result: half the code, and 30/30 on the six security tasks, level with no skill.

> [!question] A reminder for anyone porting this prompt
> This prompt is very lean, and every cut in it was verified with a paired benchmark on **Opus 5.5**. If your model is weaker, your context is longer, or your host does not support hook re-injection, consider writing in the **reason** for each bottom-line item as well, for example "Hardware is never the ideal on paper: clocks drift and sensors are biased, so leave a calibration knob" or "Lazy means writing less code, not picking the more fragile algorithm". **Copy its structure, but do not assume that its omissions also hold in your setting.**

> [!example] In the repo: CI pins only four items
> The canaries in `check-rule-copies.js` pin four items: `validation at trust boundaries`, `prevents data loss`, `security` and `accessibility`. Hardware calibration and "anything the user asked for" are not pinned, so nothing fails if a rewrite removes them. See [[#5.3 Limitation 2: blind spots in the anti-drift checks]].

### 2.5 Levels: one file, three levels

`SKILL.md:46-52`:

| Level     | Behavior                                                                                     |
| --------- | -------------------------------------------------------------------------------------------- |
| **lite**  | Build what was asked. Name the smaller option in one line and let the user pick.             |
| **full**  | The rules above. Default.                                                                    |
| **ultra** | Also question the request: before building, push back on any part the need does not justify. |

Line by line:

| Level | Original                                                                                         | Wording notes |
| ----- | ------------------------------------------------------------------------------------------------ | ------------- |
| lite  | Build what was asked. Name the smaller option in one line and let the user pick.                 | It does not cut requirements on the user's behalf. It only **proposes** the smaller option, and the decision stays with the user |
| full  | The rules above. Default.                                                                        | This is the only row in the table that points to all the rules above. After runtime filtering, at full the model sees only this one Levels row |
| ultra | **Also** question the request: before building, push back on any part the need does not justify. | **Also** says that ultra is full plus one more layer. **before building** fixes the timing. The pushback targets "any part the need does not justify", not the whole request |

The lite level builds what was asked and names the smaller option in one line so the user can pick. The full level is all the rules above, and it is the default. The ultra level also questions the request itself: before building, it pushes back on any part the need does not justify. The `argument-hint` in the frontmatter is `[lite|full|ultra|off]`, and the host's command completion offers these four values to the user. The pi extension implements argument completion separately and offers only complete commands (`lite`, `default full` and so on), because pi submits on Enter, so completing to a half-finished `default` would run it right away.

The switch line (L17) is covered in [[#The switch line (L17): always on, and only a whole sentence turns it off]]. Switch levels with `/ponytail lite|full|ultra`. Change the default level with `/ponytail default <level>` (this only writes the config file and takes effect in the next session).

For how the runtime sends the model only the row for the current level, see [[#Filtering by level]].

### 2.6 Beyond the main prompt: the companion skills' prompts

Beyond the main prompt there are five one-shot skills (see [[#Appendix A. File inventory]]). The three places below are the most worth copying.

#### Review and Audit: a full quality review

`/ponytail-review` and `/ponytail-audit` review code to the standard of "**the senior developer who gets woken up in the middle of the night**". They do not only look for things to delete. In Claude Code, the Review / Audit buttons on the band trigger these two skills directly.

**The priority order is hard-coded** (`ponytail-review/SKILL.md:12`):

```
Order of importance: correct, safe, holds under load, tested, fast, lean.
```

| Stage | Review (diff level) | Audit (whole-repo level) |
|---|---|---|
| 1 Understand first | Read the diff, then the code it touches: the callers of every changed function, the functions it calls, the tests, the README. Trace the real data flow. If a signature or behavior changed, grep all callers. **Infer the expected load from the README or the deployment config**, and state what load was assumed | **Build a map first**: README, deployment and build config, dependency manifest, entry points (main, routes, handlers, jobs, CLI), tests. Read in full the paths for user input, money, auth, data writes, background jobs and sharing across processes. If the repo is too large, dig deep where mistakes cost the most, and say which parts were not read |
| 2 What to look for | Bugs → risks (security, data loss) → scale → missing tests → speed → lean | Same as Review, plus "two places implement the same rule inconsistently" |
| 3 Verify before reporting | **Every finding needs a concrete case** ("this input leads to this wrong result"). Without a case it does not count as a finding. Reread the code to confirm the callers really exist. Shortcuts marked with `shortcut:` are treated as decisions | The concrete-case and `shortcut:` rules are the same as Review. "Confirm the callers" is replaced by: before concluding "nobody uses this", grep the whole tree (including tests, fixtures, config, strings and dynamic references) |
| 4 Output | Grouped as Must fix / Should fix / Nice to have, numbered globally, ending with `Verdict: Ship.` or `Verdict: fix 1 and 3 first.` | Same as Review, **at most 20 findings**, and say how many were omitted. Ends with a `Verdict:` line |

**The 6 subcategories of "lean" findings**:

| Subcategory | Meaning |
|---|---|
| `delete` | Dead code, unused options, features reserved for hypothetical needs |
| `reuse` | The repo already has this helper (name the path) |
| `stdlib / native` | The standard library or the platform can already do it. A new dependency brought in for a few lines of code |
| `yagni` | An abstraction with only one implementation, a config option nobody sets |
| `merge` | Near-duplicate copies that must be changed together |
| `split` | One function does several unrelated things and is hard to read and test. **Split by responsibility, never by line count, and never split out a helper whose only purpose is to make the function shorter** |

`reuse` and `stdlib / native` map one-to-one to steps 2 and 3 of the prompt: the main mode prevents this kind of code from being written, and the review finds what has already been written.

**Every finding must contain four parts**. The example comes from SKILL.md itself:

```markdown
2. **Orders land on the wrong day** (`billing/close_day.py:L40-52`)
   - **What this is:** At midnight this job closes the day and bills all orders of that day.
   - **Problem:** It takes "today" from the server clock, which runs in UTC. An order placed
     at 00:30 in Berlin is billed on the day before.
   - **Fix:** Compute the day once in the shop's time zone:
     `datetime.now(ZoneInfo("Europe/Berlin")).date()`. One line, nothing else changes.
   - **If we skip it:** Late orders show the wrong date, and accounting fixes them by hand.
```

> [!tip] Four review-prompt techniques worth copying
> 1. **"No case, no finding."** Requiring a concrete input or scenario with every finding is the most direct way to counter vague "maybe consider..." comments.
> 2. **State the load assumption explicitly**: "one person running a script" and "many users, many processes" lead to completely different judgments about races, memory and O(n²). Only when the model first states the load it assumes can its conclusions be checked.
> 3. **Write for a reader who may never have seen this code**: require "Very simple English … Explain a technical term the first time you use it." Then the review report is no longer something only its author can understand.
> 4. **Global numbering**: the user can then simply say "fix 2 and 5", and the review results feed straight into the next turn of the conversation.

> [!note] On the evidence for effectiveness
> An image in the README says that 100% of the planted problems were found (no skill: 87%) and 100% of the problems outside the diff were found (no skill: 78%). But the **result files for this review benchmark are not in the repo**, so these numbers can only be treated as self-reported by the author.

`commands/ponytail-review.toml` is the same set of rules compressed into a one-line `prompt` string, for hosts that only accept TOML commands (Gemini CLI, Qwen Code, Antigravity CLI and others). These `.toml` files and `.opencode/command/*.md` are **not covered by INVARIANTS**, and their content is synced by hand (`tests/commands.test.js` only checks that the files exist and that the debt `git grep` command is the same in every copy). Changing a review rule once means changing 2 SKILL.md files, 2 `.openclaw` artifacts, 2 `.toml` files, 2 OpenCode commands and the command description in `__init__.py`, all together. When the OpenCode plugin runs these commands and the template has no `$ARGUMENTS`, it appends the user's input to the end, so the target in `/ponytail-review feature/login` is not lost.

#### The honesty boundary against hallucination

`skills/ponytail-gain/SKILL.md:42-48`:

> These are benchmark averages, not this repo. **NEVER print a per-repo savings number** ("you saved X lines/tokens here"): the unbuilt version was never written, so there is **no real baseline to subtract from** in a live repo. The only real per-repo figures come from `/ponytail-debt` (a counted ledger), and this card points there instead of inventing one.

> [!important] A "marketing" skill that forbids itself from making up the numbers users want to hear
> It also points the user to a source that is real and countable. This practice of "refusing to produce metrics that have no baseline" is worth copying into **any agent that does measurement**. The band and `band import` hold the same line: they record only costs and counts that actually occurred, and a cost that cannot be computed is left blank.

The scoreboard itself also states where its numbers come from: the source file, the number of tasks, the model and the statistical method (the geometric mean of the per-task medians). The numbers match the README: -53% code, -45% tokens, -26% cost, -41% time, hidden checks 97% (no skill: 96%), and tests kept when tests are needed 98% (no skill: 68%).

#### The skill-routing prompt (the description in the frontmatter)

The description is not written for people. It is a **list of trigger phrases** for the skill selector. The main skill's description is covered field by field in [[#2.0 Map of the full text: 52 lines, line by line]].

The review description, in turn, lists the user's **own words** directly as triggers: "review this", "code review", "review the last commit", "review my PR", "is this over-engineered".

> [!tip] Preventing false triggers
> This description has only positive examples. If your skill tends to be triggered by mistake in non-coding contexts, you can add a negative example at the end, such as "Do NOT use for non-coding requests (general knowledge, prose, translation, summaries)."

> [!tip] One-shot skills do not say "how to exit"
> The `## Boundaries` sections of debt and gain say only "read-only, one-shot". They do not say "say stop ponytail to exit". A one-shot command does not persist anyway, and an exit instruction would only make the model think it has entered some kind of mode (#1125).

---

## 3. System architecture and how it works

Chapter 2 took apart "what gets delivered". This chapter covers "how it gets delivered": how the same text reaches 35 hosts, what happens in order during one session, and what the model actually sees in the end.

### 3.1 The big picture: four parts

The architecture formula: **one skill + one builder + N thin adapters + one anti-drift CI**.

```mermaid
graph LR
    P["📄 One skill<br/>skills/ponytail/SKILL.md"] --> B["⚙️ One builder<br/>ponytail-instructions.js"]
    MAP["🗺️ Code map<br/>ponytail-map.js"] --> A
    B --> A["🔌 N thin adapters<br/>hooks / plugins / extensions"]
    P -.->|"condensed version, synced by hand"| G["📋 AGENTS.md<br/>+ 7 rule copies"]
    CI["✅ CI assertions<br/>check-rule-copies.js"] -.->|"7 copies byte-compared against AGENTS.md<br/>+ 10 canary substrings"| G
    CI -.->|"the same 10 canary substrings"| P
    BAND["📊 band + board<br/>hooks/band/ (Claude Code only)"] -.->|"measures whether the rules are followed"| A
```

| Part | What it is | Details |
|---|---|---|
| One skill | `SKILL.md` (used at runtime) + `AGENTS.md` (the condensed always-on version, for hosts that only take plain text) | [[#3.2 Single source of truth + distribution]] |
| One builder | `hooks/ponytail-instructions.js`: reads SKILL.md, filters by level, adds a one-line header | [[#3.4 Input and output: what one injection delivers]] |
| N thin adapters | hooks, plugins, extensions and rule copies, split into three tiers by host capability | [[#3.3 Three injection tiers (the tier model)]] |
| One anti-drift CI | byte comparison of 7 copies + canary substrings | [[#4.1 The anti-drift mechanism (the only real code in the repo)]] |

Two more pieces in the diagram appear only on some hosts: the code map ([[#4.2 The code map: an inventory for reuse-first]]) and the band ([[#4.3 Band and Board: the metrics layer in Claude Code]]). The sections below go in this order: how the text is distributed → how hosts split into tiers → what one injection delivers → the session lifecycle → how the level state is stored. A final diagram then ties all the components together.

### 3.2 Single source of truth + distribution

```mermaid
graph LR
    S["skills/ponytail/SKILL.md<br/>runtime source of truth · 52 lines"]
    AG["AGENTS.md<br/>condensed always-on version · synced by hand"]
    B["hooks/ponytail-instructions.js<br/>getPonytailInstructions(mode)<br/>line-level filtering by level"]
    MP["hooks/ponytail-map.js<br/>runs in a child process · 3-second cap"]
    PY["__init__.py<br/>Python mirror implementation"]
    S --> B
    S --> PY
    subgraph JS["Shared JS builder"]
      B --> C1["Claude Code / Codex / CodeBuddy<br/>lifecycle hooks"]
      B --> C2["Copilot CLI / Qoder<br/>lifecycle hooks"]
      B --> C2b["Cursor<br/>native hooks.json"]
      B --> C3["OpenCode / Kilo Code<br/>.mjs plugin (V1 + V2 API)"]
      B --> C4["pi / Oh My Pi<br/>extension"]
    end
    MP -->|"SessionStart only"| C1
    MP -->|"SessionStart only (reaches Copilot CLI only)"| C2
    MP -->|"SessionStart only"| C2b
    PY --> C6["Hermes<br/>pre_llm_call"]
    S -->|"body copied verbatim<br/>only the frontmatter is rewritten"| OC[".openclaw/skills/"]
    S -->|"host-native skill discovery"| SK["Grok / Devin / Gemini / Qwen /<br/>Goose / Kimi / Antigravity CLI / Droid …"]
    AG -->|"body copies ×7"| IR["Cursor rules / Windsurf / Cline /<br/>Kiro / Copilot repository instructions …"]
    AG -->|"read directly by the host"| IA["Zed / Jules / Amp / Junie /<br/>Antigravity IDE / Kimi systemPromptPath …"]
```

The key point: **there is only one skill, and apart from Hermes (Python), every "code-based" host also shares the same JS builder**.

- `.opencode/plugins/ponytail.mjs:23-26` uses `createRequire` to load a CJS module from ESM, and `require`s the same builder
- `pi-extension/index.js` opens with the same technique
- Kilo Code (built on OpenCode) **reuses the OpenCode plugin as is**, with zero new code. Oh My Pi (which reads the `pi` key in `package.json`) reuses the pi extension. The extension has two extra branches for it: it listens for `session_switch` / `session_branch` (`pi-extension/index.js:212-214`), and it appends an item when the system prompt is an array (`:245`)
- CodeBuddy installs the Claude-format plugin directly. The shared hook scripts have a few branches for it: host detection and the flag directory, the output shape (`ponytail-runtime.js`), skipping the statusline nudge (`activate.js:74`), and ignoring the `band` argument (`mode-tracker.js:81`)
- `__init__.py` (Hermes) is the **only second implementation**: the Python mirrors the JS filtering logic (a test compares the output of the two sides), but its fallback text is a separately written passage, and that passage is also where drift is most likely (see [[#5.3 Limitation 2: blind spots in the anti-drift checks]])
- Plain-text hosts (instruction-tier) never go through the builder at all. They read `AGENTS.md` itself, or a copy whose body matches it (minus the trailing self-referential paragraph, and in some cases with host frontmatter). **So in practice there are two sources**: `SKILL.md` (runtime) and `AGENTS.md` (the condensed always-on version), kept consistent by the CI canaries

> [!tip] The two sources are almost the same text
> `AGENTS.md` is `SKILL.md` minus the frontmatter, the Levels table and the "Active for the whole session…" line, with a different title and a self-referential sentence added at the end. The JS fallback carries the same set of rules as `AGENTS.md`: without the H1 title, plus one line on switching levels (`/ponytail lite|full|ultra`, and turning it off with "stop ponytail" / "normal mode"). The only difference left between the "condensed version" and the "full version" is formatting.

> [!tip] A transferable design decision
> **There is only one skill, and there can be any number of adapters.** To support a new host, add an adapter and leave the skill untouched. If each host kept its own copy of the rules, N copies of the text would inevitably drift. Hosts such as Kilo Code, Qwen Code, Goose, Muse, Freebuff, DeepSeek Harness and Antigravity CLI have **documentation only**: they reuse existing plugins, skills, `commands/` or `AGENTS.md` directly. Oh My Pi adds just two branches in the pi extension, CodeBuddy adds just a few branches in the shared hook scripts, and Kimi Code adds just one manifest. That is the payoff of "thin adapters".

### 3.3 Three injection tiers (the tier model)

`docs/agent-portability.md` uses two terms, **plugin-tier / instruction-tier** (`INSTALL.md` only has plugin-tier, and writes the plain-text tier as instruction-only). The skill-tier in the middle is this note's own generalization. Hosts fall into three tiers by capability, and this is the backbone of the whole distribution strategy:

| Tier | Mechanism | Capability | Representative hosts |
| --- | --- | --- | --- |
| **plugin-tier** (plugins) | Lifecycle hooks or a plugin, injecting every turn or every session | `/ponytail lite\|full\|ultra\|off` level switching | Claude Code, Codex, CodeBuddy, Copilot CLI, Qoder, Cursor (hooks); OpenCode, Kilo Code, pi, Oh My Pi (JS plugin); Hermes (Python plugin) |
| **skill-tier** (skills) | The host's own skill / command discovery mechanism | Manual `/ponytail`, `/ponytail-review` and so on; no hooks, and the level does not persist | Grok Build, Devin CLI, OpenClaw, Gemini CLI, Qwen Code, Antigravity CLI, Goose, Kimi Code, Factory Droid, Command Code, Muse, Freebuff, DeepSeek Harness, Cline CLI (`cline skill add`) |
| **instruction-tier** (plain text) | The rule text is copied to a conventional path, or the host reads `AGENTS.md` directly | always-on, but no levels, hooks or commands | Cursor (rule-file version), Windsurf, Cline, Kiro, Copilot (repository instructions), Zed, Jules, Amp, Junie, Antigravity (IDE), CodeWhale, VS Code + Codex extension |

> [!note] Almost every skill-tier host also reads `AGENTS.md`
> The official docs describe Muse, Droid, Command Code, Freebuff and DeepSeek Harness as "Instruction-tier, no `/ponytail` levels or hooks", and the Goose row says "No lifecycle hooks, so no persistent `/ponytail` levels". But all of them load the SKILL.md files under `skills/` and also read `AGENTS.md` as an always-on file. Under this note's three tiers they are **skill-tier + always-on `AGENTS.md`**.
> Antigravity CLI (`agy plugin install`) installs 6 skills and also converts the 6 `commands/*.toml` files into skills, invoked as slash commands. Its always-on rules come from the project's `AGENTS.md`.
> Kimi Code is the cleanest: its native plugin manifest has just two key lines of configuration, `"skills": "./skills/"` and `"systemPromptPath": "./AGENTS.md"`, and it puts `AGENTS.md` into the system prompt every turn.

Capabilities also differ inside plugin-tier, so do not assume:

| Capability | Claude Code | Codex | CodeBuddy | Copilot CLI | Qoder | Cursor | OpenCode | pi | Hermes |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Injection at session start | ✅ + map | ✅ + map | ✅ + map | ✅ + map | ✅ handled by the first prompt instead (no map) | ✅ `sessionStart` + map (not triggered for cloud agents) | ✅ every turn (including compaction requests) | ✅ every turn | ✅ first turn, then re-injected only when the level changes or the rules are compacted away |
| Sub-agent injection | ✅ SubagentStart | ✅ same hooks.json (the docs list only two hooks, activation and level tracking; the evidence is `tests/hooks.test.js:472`) | ❌ the host discards SubagentStart output | ❌ | ✅ PreToolUse `task\|Task` | ❌ `subagentStart` cannot carry context | — | — | — |
| Status / level display | ✅ statusline + band | ≈ hook context line | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ 🐴 + 🌿⚡🔥 | ❌ |
| How a level switch takes effect | One confirmation line + the skill itself is invoked | Confirmation line **+ full text of the new level** | One confirmation line | Only writes the flag (non-SessionStart output is ignored) | Full text re-injected every turn | Confirmation line **+ full text of the new level** | Writes the flag, takes effect next turn | In-process variable + session entry, takes effect next turn | In-process variable, takes effect next turn |

> [!tip] With a "filter, then inject" design, a switch has to resend the rules
> SessionStart injects the rules **filtered for the initial level**. In Codex and Cursor, switching levels does not load the skill body. If the hook replied with just the line "level: lite", the model would never have seen the lite rules. So on these two hosts the confirmation line is followed by the full text of the new level (`ponytail-mode-tracker.js:143-147`).

> [!warning] In Cursor it is either the rule file or the hooks, not both
> `.cursor/rules/ponytail.mdc` is an always-on rule, and a hook cannot turn it off. So whenever the workspace contains this rule file, `activate.js` writes no flag and outputs only a one-line notice. On `/ponytail…` or an off phrase, `mode-tracker.js` also replies with that same notice ("delete the rule file to let hooks manage the level"), to avoid injecting a second, possibly conflicting set of rules. `cursorRulePath()` only looks at the first workspace root, so in a multi-root workspace a rule in a secondary folder goes undetected (the code marks this with a `ponytail:` comment).

instruction-tier has **7 rule copies** in total. Their content equals `AGENTS.md` **minus the self-referential paragraph at the end** (`(Yes, this file also applies…)`). Of these, `.cursor/*.mdc` and `.kiro/*.md` also carry host frontmatter, which is stripped before the comparison:

```
.cursor/rules/ponytail.mdc
.windsurf/rules/ponytail.md
.clinerules/ponytail.md
.agents/rules/ponytail.md
.qoder/rules/ponytail.md
.kiro/steering/ponytail.md
.github/copilot-instructions.md
```

> [!note] The only structural constraint: the Adapter Rule
> *"Keep adapters thin. When a host supports skills or hooks, point it at the existing `skills/` and `hooks/` files. When a host only supports project instructions, keep its copied rule text aligned with `AGENTS.md`."*
> This one rule is what keeps the structure of the whole repository clean. The band follows it too: its buttons run the very command the user would type by hand (see [[#4.3 Band and Board: the metrics layer in Claude Code]]).

### 3.4 Input and output: what one injection delivers

Take the session start in Claude Code as the example. What `ponytail-activate.js` does can be viewed as a function.

**Input**

| Input | Source |
|---|---|
| Full text of SKILL.md | `skills/ponytail/SKILL.md` |
| Level | When context compaction triggers the event, the current level is kept. Otherwise the default level is used (environment variable → `config.json` → `full`, see [[#3.6 The runtime state machine]]) |
| Project file list | `git ls-files`, for the code map |
| Host | Detected from environment variables (see [[#3.6 The runtime state machine]]). Decides where the flag is written and what shape stdout takes |

**Processing**

1. The builder `getPonytailInstructions(mode)` strips the frontmatter, filters the Levels table by level (see below), and prepends a one-line header, `PONYTAIL MODE ACTIVE — level: <level>`. If SKILL.md cannot be read, it uses the built-in fallback instead: the same rules as `AGENTS.md`, without the H1 title, plus one line on switching levels.
2. It runs the code map in a child process (3-second cap). On success, the map is appended after a blank line.
3. `writeHookOutput()` writes to stdout in the shape the host requires.

**Output** (full level, the text the model actually sees):

```text
PONYTAIL MODE ACTIVE — level: full

# Ponytail

You are a lazy senior developer. The best code is the code never written. ...
(the body is kept as is; the Levels table below keeps only the row for the current level)

## Levels

| Level | Behavior |
|-------|----------|
| **full** | The rules above. Default. |

Codebase map (what already exists; reuse it, read a file only when you need its details):
src/lib/: slugify, formatMoney, parseDate
src/components/ui/: Button, Input, Dialog, ...
(3 more folders not listed)
```

Output at other times:

| When | Output |
|---|---|
| `/ponytail ultra` | `PONYTAIL MODE CHANGED — level: ultra`; Codex and Cursor then append the full text of the ultra level (see [[#3.3 Three injection tiers (the tier model)]]) |
| `stop ponytail` / `normal mode` | `PONYTAIL MODE OFF` |
| A sub-agent starts | The same rules (filtered for the current level), **without the map** |
| The default level is off | Nothing is output |

#### Filtering by level

One SKILL.md serves three intensity levels by means of **line-level regexes** (`hooks/ponytail-instructions.js:11-41`). The frontmatter is stripped first. After that, only two kinds of lines are filtered by mode:

1. Intensity-table rows: `/^\|\s*\*\*(.+?)\*\*\s*\|/`, for example `| **lite** | ... |`
2. **Quoted** example lines: `/^-\s*([^:]+):\s*"/`, for example `- ultra: "..."`

```mermaid
flowchart TD
    L["One line of SKILL.md"] --> T{"Matches a table row<br/>| **label** |?"}
    T -->|Yes| TM{"After normalization, is the label<br/>off/lite/full/ultra?"}
    TM -->|Yes| K1{"Equals the current mode?"}
    K1 -->|Yes| KEEP["✅ Keep"]
    K1 -->|No| DROP["🗑️ Drop"]
    TM -->|No| X
    T -->|No| X{"Matches an example line<br/>- label: &quot;…?"}
    X -->|Yes| XM{"Is the label a mode name?"}
    XM -->|Yes| K2{"Equals the current mode?"}
    K2 -->|Yes| KEEP
    K2 -->|No| DROP
    XM -->|No| KEEP
    X -->|No| KEEP
```

Both restrictions have comments explaining why:

- **The label must normalize to a mode name** to take part in the filtering. Otherwise the line is kept. That is why an "ordinary rule with a colon" such as `- No unrequested abstractions: ...` is not deleted by mistake.
- An example line **must be quoted**. Otherwise ordinary prose that starts with a mode word (such as `- Full: ...`) would be silently dropped at the other levels.

The current SKILL.md has no example lines, so the only lines actually filtered are the three rows of the Levels table (each of the `lite`, `full` and `ultra` outputs keeps only its own row). The example-line branch takes effect only when example lines appear in SKILL.md.


> [!tip] A cheap way to implement prompt levels
> No need for three files, and no need for a template engine. **Mark the differing passages in one Markdown file with a recognizable line format, then filter lines as needed.**

#### The output shape for each host

**The differences between output protocols** are absorbed in one place, `writeHookOutput()` (from `ponytail-runtime.js:110`), which always uses the synchronous `fs.writeSync(1, …)` underneath:

| Host / event | Required stdout shape |
|---|---|
| Native Claude `SessionStart` / `UserPromptSubmit` | Bare stdout text |
| Native Claude `SubagentStart` | Must be wrapped as `{ hookSpecificOutput: { hookEventName, additionalContext } }`, otherwise the context is discarded |
| Codex | `{ hookSpecificOutput? }` (present only when there is content). **No `systemMessage` is sent**: Codex renders it as a yellow `warning:`, so every session start would look like an error |
| Qoder / CodeBuddy | `{ hookSpecificOutput? }`. CodeBuddy actually accepts bare text too, but echoes it into the chat |
| Copilot | Only SessionStart outputs `{ additionalContext }`; the other events output `{}` |
| Cursor | `{ additional_context }`; `UserPromptSubmit` (called `beforeSubmitPrompt` in Cursor) must also carry `continue: true`; with no content it outputs **nothing at all** (an empty stdout means there is nothing to say, and bare text would be logged as a parse error) |

### 3.5 Lifecycle (in Claude Code)

The configuration is in `hooks/claude-codex-hooks.json` (Codex and CodeBuddy share the same file. Each hook's `timeout` is **15 seconds**, because node cold-starts slowly on Windows and 5 seconds would lose the output, #1165):

| Event | Script | What it does |
|---|---|---|
| `SessionStart` (matcher `startup\|resume\|clear\|compact`) | `ponytail-activate.js` | Reads `source` from stdin: `compact` keeps the current level, anything else takes the default level. If the default is off: deletes the flag and **exits silently**. On Cursor with a rule file in the workspace: outputs only the notice. Otherwise: writes the flag → outputs the filtered rules → **builds the code map in a child process and appends it** (3-second cap) → checks the statusline |
| `UserPromptSubmit` | `ponytail-mode-tracker.js` | Parses `/ponytail [lite\|full\|ultra\|off]`, bare `/ponytail`, `/ponytail default X`, `/ponytail band [on\|off\|import]` (it also accepts the `@` and `$` prefixes and the `/ponytail:ponytail` form), and the whole-sentence `stop ponytail` / `normal mode`, then changes the flag. `/ponytail-review` is a one-shot skill and does not change the level |
| `SubagentStart` | `ponytail-subagent.js` | Re-injects the rules into every sub-agent (the SessionStart context is **not passed down**), **without the code map**. `PONYTAIL_SUBAGENT_MATCHER` can restrict the agent types; the regex runs in `vm` with a 100ms timeout |
| Status bar (not a hook; the user has to configure `statusLine` in settings) | `ponytail-statusline.sh` / `.ps1` | Reads the **shared** flag: `full` or empty shows `[PONYTAIL]`, other values show `[PONYTAIL:LITE]` or `[PONYTAIL:ULTRA]`. ultra is amber (256-color code 173), the rest are green (108) |
| band module (`modules` in `hooks/claude-band.json`) | `hooks/band/register.tsx` | Not a command-type hook but a mod that subscribes to events inside the Claude Code process, see [[#4.3 Band and Board: the metrics layer in Claude Code]] |

**Why the code map runs in a child process**: the map has to list files, read files and run regexes, which can be slow in a large repository or on a Windows cold start. `activate.js` runs it separately with `execFileSync(process.execPath, ['ponytail-map.js'], { timeout: 3000, maxBuffer: 64 KB })`, and adds no map if it times out or fails. 3 seconds is far below the 15-second hook limit, so **however slow the map is, it cannot take the rules down with it** (#1079, PR #1166; the code comment cites #1079 and #1157). The code leaves a `shortcut:` comment: a map that takes more than 3 seconds is still dropped, and per-repository caching will be built only when that actually happens.

**The statusline nudge**: the plugin root is a versioned cache directory (`…/ponytail/<version>/`). Claude Code deletes the old directory when it upgrades the plugin, so a statusLine that points straight at it goes blank. So when a nudge is needed, or when the config directory already has a copy, `activate.js` **copies the script into the config directory and refreshes it** in every session (`~/.claude/ponytail-statusline.sh`), and nudges the user to point at this copy. If it detects an existing configuration that points at an absolute path that no longer exists, it nudges about that path **once** (the `.ponytail-statusline-nudged` file records it). The copy is done as "write a temp file first, then rename". That replaces a symlink itself rather than rewriting the file it points to, and it keeps concurrent sessions from executing a half-written script. Codex, Copilot, Cursor and CodeBuddy skip this step.

The hook command itself is `node -e "require(require('path').join(process.env.CLAUDE_PLUGIN_ROOT.split(String.fromCharCode(92)).join('/'), 'hooks/ponytail-activate.js'))"`. Three details:
- **The plugin root path is read from an environment variable, not spliced into the shell text**, so quotes or metacharacters in the path have no chance to inject a command.
- Backslashes are all converted to `/` to handle Windows paths. `String.fromCharCode(92)` is `\`, written this way to avoid escaping a backslash inside two layers of quoting, JSON and shell.
- It uses `require('path')` rather than `node:path`, and `split().join()` rather than `replaceAll`, so that the launcher also loads on Node 12 (#1072): once the launcher hits a syntax error, none of the later fallbacks get a chance to run.

Hook configuration on the other hosts:
- **Copilot CLI**: `hooks/copilot-hooks.json`, with only `sessionStart` and `userPromptSubmitted`. The commands additionally carry an `|| exit 0` guard (bash) and an `if (Get-Command node …)` guard (PowerShell), which skip silently when `node` is not on PATH. `timeoutSec` is also 15.
- **Qoder**: `hooks/qoder-hooks.json`, containing `UserPromptSubmit` and `PreToolUse(task|Task)`. It is loaded directly through the `"hooks"` field of `.qoder-plugin/plugin.json`, and the Qoder runtime expands `${QODER_PLUGIN_ROOT}`.
- **Cursor**: the `hooks/cursor-hooks.json` template, containing `sessionStart` and `beforeSubmitPrompt`. `scripts/cursor-hooks.js install [--project]` replaces the `PONYTAIL_DIR` placeholder with the absolute path of the current checkout (after passing it through `isShellSafe`), then **merges** the result into `~/.cursor/hooks.json`. It treats only entries shaped like `…/hooks/ponytail-*.js` as its own, so a user hook with a similar name is not mistaken for a ponytail hook and deleted (#1052). If the user's `hooks.json` has an invalid structure, it exits with an error and changes not a single byte, instead of resetting the file to an empty object (#1059).

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant CC as Claude Code
    participant A as activate.js
    participant MP as map.js (child process)
    participant T as mode-tracker.js
    participant S as subagent.js
    participant F as flag file
    participant M as Model context

    CC->>A: SessionStart {source}
    A->>A: source=compact ? current level : getDefaultMode()
    A->>F: write "full" (project + shared)
    A->>MP: execFileSync, 3-second cap
    MP-->>A: code map (the folder-list part has a 2000-character budget)
    A->>M: stdout with the filtered rules + map (+ one-time statusline nudge)
    U->>CC: /ponytail ultra
    CC->>T: UserPromptSubmit {prompt}
    T->>F: write "ultra"
    T->>M: "PONYTAIL MODE CHANGED — level: ultra"
    CC->>S: SubagentStart {agent_type}
    S->>F: read, get "ultra"
    S->>M: hookSpecificOutput with the ultra rules (sub-agent only, no map)
    U->>CC: stop ponytail
    CC->>T: UserPromptSubmit
    T->>F: delete
    T->>M: "PONYTAIL MODE OFF"
```

### 3.6 The runtime state machine

**Modes**: `off | lite | full | ultra`. `/ponytail-review` is a one-shot skill, and **no command now stores review as a level**: the Claude-family hooks do not parse it as a level (#736), the OpenCode plugin reads and writes the flag through `normalizeMode`, which accepts only the four runtime levels (a `review` stored by an older version falls back to the default level), the pi command does not accept it, and Hermes too has only the four runtime levels left. In the JS, `VALID_MODES` (`hooks/ponytail-config.js:17`) and `INDEPENDENT_MODES` (`ponytail-instructions.js:8`) still keep the value `review`, which leaves a few compatibility branches: for it the builder outputs just one line, `Behavior defined by /ponytail-review skill.`; `activate.js:66` adds no code map under `review`; and when pi resumes a session, a `review` stored in the session entry is still restored as is (`normalizePersistedMode` at `pi-extension/index.js:40`, with a test case at `pi-extension/test/helpers.test.js:33`).

**Resolution order of the default level** (`getDefaultMode()`; the value is trimmed and lowercased first):

```mermaid
graph LR
    E{"PONYTAIL_DEFAULT_MODE<br/>is off/lite/full/ultra?"} -->|Yes| R1["Use the environment variable"]
    E -->|No / not set| C{"defaultMode in config.json<br/>is a runtime level?"}
    C -->|Yes| R2["Use the config file"]
    C -->|No / file missing / broken JSON| R3["full"]
```

The config file path is looked up in this order: `$XDG_CONFIG_HOME/ponytail/config.json` (on any platform, it takes priority when set) → `~/.config/ponytail/config.json` on macOS/Linux → `%APPDATA%\ponytail\config.json` on Windows. The same file also holds two switches, `hideStatus` and `quietStartup`, both of which can be overridden by the `PONYTAIL_HIDE_STATUS` / `PONYTAIL_QUIET_STARTUP` environment variables. `/ponytail default X` works in the Claude-family hooks, the OpenCode plugin and pi. It only writes this file and takes effect in the next session.

**State storage**: one plain-text flag file, `.ponytail-active`, whose content is a single word. **If the file does not exist, the mode is off.** The directory depends on host detection (`hooks/ponytail-runtime.js:20-42`), and the checks run **in a fixed order**: Copilot → Codex → Qoder → CodeBuddy → Cursor → Claude by default.

| Host | Detected by | flag directory |
|---|---|---|
| Claude Code | None of the above matches | `$CLAUDE_CONFIG_DIR` or `~/.claude`; plus a per-project `ponytail-modes/<sha256>` (see below) |
| Copilot | `COPILOT_PLUGIN_DATA`, or `CLAUDE_PLUGIN_ROOT` located under `.vscode/…/agent-plugins/` | `$COPILOT_PLUGIN_DATA` (the VS Code version does not set this variable and falls back to `~/.claude`) |
| Codex | `PLUGIN_DATA` | `$PLUGIN_DATA` |
| Qoder | `QODER_SESSION_ID` | `$QODER_CONFIG_DIR` or `~/.qoder` (off is also written as a file, see below) |
| CodeBuddy | `CODEBUDDY_PLUGIN_ROOT` (it also sets `CLAUDE_PLUGIN_ROOT`, but adds this variable only in its own hook processes) | `$CODEBUDDY_CONFIG_DIR` or `~/.codebuddy` |
| Cursor | `CURSOR_VERSION` (present only in the hook process environment that Cursor builds; it does not leak into a Claude Code running in Cursor's terminal) | `~/.cursor` |
| OpenCode / Kilo | Managed by the plugin itself (does not go through runtime.js; shared by the V1 and V2 APIs) | `${XDG_CONFIG_HOME:-~/.config}/opencode` |
| pi / OMP / Hermes | No flag file | In-process variable (pi also writes a session entry, which OMP uses to restore the level when switching sessions or branches) |

**Per-project isolation**: whenever the environment has `CLAUDE_PROJECT_DIR` (Claude Code passes it to every hook), `setMode` / `clearMode` write two copies at once: `<stateDir>/ponytail-modes/<SHA-256 of the normalized project path>` and the shared flag. `readMode` **reads only one of them**: with a project path it reads only the project copy, and only without one does it read the shared copy. There is no fallback between the two (`ponytail-runtime.js:60-81`). The shared flag serves the statusline, the band and hosts that have no project directory. The file name is a hash rather than "special characters replaced with `_`" because the latter would make `/work/a/b` and `/work/a_b` collide on the same file (PR #1037; the code comment cites #662).

```mermaid
stateDiagram-v2
    direction LR
    state "Default level (usually full)" as def
    [*] --> def: SessionStart (startup/resume/clear) writes the flag
    [*] --> off: default is off, deletes the flag and outputs nothing
    def --> lite: /ponytail lite
    def --> ultra: /ponytail ultra
    lite --> full: /ponytail full
    ultra --> full: /ponytail full
    lite --> off: /ponytail off or stop ponytail or normal mode
    full --> off: same as above
    ultra --> off: same as above
    off --> def: bare /ponytail (takes full when the default is also off)
    off --> full: /ponytail full and so on
    note right of def
        A SessionStart triggered by compaction (compact) keeps the current level.
        Bare /ponytail only reports the level when already on.
        An unknown argument (such as the typo ulta) changes nothing.
        /ponytail default X only writes config.json and takes effect next session
    end note
```

The diagram shows only the common paths: `/ponytail lite|full|ultra|off` takes effect directly in any state, so the default level can be turned off directly, and lite and ultra can switch to each other.

> [!warning] What exactly does "the file does not exist" mean?
> On most hosts, a missing flag means off. But Qoder **has no SessionStart**, so `mode-tracker.js` can only read "the flag does not exist" as "first run" and turn the mode on automatically at the default level. If off were also represented by "delete the file", the user would turn it off and the very next prompt would turn it back on. So on Qoder, off is written as a file whose content is `off` (#676).
> **One and the same "does not exist" cannot carry two meanings at once.** This is a very common pitfall in state design.

> [!warning] What "session-level" really means
> With per-project isolation, concurrent Claude Code sessions in **different repositories** do not affect each other, but three things are still shared:
> - Concurrent sessions in the **same repository** share one project flag. The code marks this itself: `ponytail: sessions in the SAME repo still share one mode … key by session_id if either matters`.
> - The statusline and the band read the shared flag, so they show "the last write", which is not necessarily the current session's level (the band's `readLevel` carries a `shortcut:` comment for this too).
> - When the host does not set `CLAUDE_PROJECT_DIR`, there is only one shared flag. Cursor sets the workspace root as both `CURSOR_PROJECT_DIR` and the alias `CLAUDE_PROJECT_DIR`, so Cursor is isolated per project as well (`~/.cursor/ponytail-modes/`), and `docs/cursor-hooks.md` states this too.
>
> Also, the SessionStart fired by a new session, `/resume` or `/clear` resets the flag (for that project) to the default level. **Context compaction** is the only exception: when `activate.js` reads `source: "compact"` from stdin it keeps the current level (if it was off it stays off, `:189-193`). Otherwise a single automatic compaction would quietly change the lite or off the user had switched to back to full (#1074). So "affects only the current session" means, to be precise, "within the same project, until the next new session / resume / clear".

### 3.7 How the components work together

This puts the parts from the previous sections into one diagram: who reads what, and who writes what.

```mermaid
graph TD
    SK["skills/ponytail/SKILL.md<br/>runtime source of truth"]
    CFG["ponytail-config.js<br/>env → config.json → full"]
    INS["ponytail-instructions.js<br/>getPonytailInstructions()"]
    MAP["ponytail-map.js<br/>child process · 3 seconds"]
    RT["ponytail-runtime.js<br/>host detection + writeHookOutput"]
    FLAG[(".ponytail-active (shared)<br/>+ ponytail-modes/&lt;sha256&gt;<br/>flag · 1 word")]
    SK -->|"read + filter by mode"| INS
    subgraph HOOKS["Claude / Codex / CodeBuddy / Copilot / Qoder / Cursor hooks"]
      ACT["activate.js<br/>SessionStart"]
      TRK["mode-tracker.js<br/>UserPromptSubmit"]
      SUB["subagent.js<br/>SubagentStart"]
    end
    INS --> ACT & TRK & SUB
    CFG -->|"getDefaultMode()"| ACT & TRK
    MAP -->|"SessionStart only"| ACT
    ACT & TRK & SUB --> RT
    ACT -->|"write / delete on every SessionStart (kept on compact)"| FLAG
    TRK -->|"write / delete"| FLAG
    FLAG -->|"read-only"| SUB
    FLAG -->|"read-only (the shared copy)"| SL["statusline.sh / .ps1"]
    FLAG -->|"read-only (the shared copy)"| BAND["band<br/>register.tsx"]
    TRK -->|"/ponytail default X"| CJSON[("config.json")]
    TRK -->|"/ponytail band"| BFLAG[(".ponytail-band")]
    TRK -->|"band import (background)"| IMP["ponytail-band-import.js"]
    BFLAG --> BAND
    BAND -->|"button = the same command"| TRK
    BAND & IMP --> LEDGER[("band/&lt;project&gt;.csv<br/>board.html")]
    CJSON --> CFG
    INS --> OC["OpenCode / Kilo .mjs<br/>V2 context + compaction hook / V1 system.transform"]
    INS --> PI["pi / OMP extension<br/>before_agent_start · sections"]
    RT --> CTX(["Model context"])
    OC & PI --> CTX
```

**Four collaboration chains**

1. **Injection chain**: `activate.js` / `mode-tracker.js` call `getDefaultMode()` in `config.js` to resolve the level → hand the level to `instructions.js` to build the text (at SessionStart, the map output by the `map.js` child process is appended as well) → `runtime.js` writes stdout in the host's protocol (or the plugin changes the system prompt directly) → the text enters the model context. The injection timing differs by host:
   - Claude Code: session start (including after compaction) + every sub-agent
   - Codex: session start + every sub-agent (same hooks.json) + on a level switch
   - Cursor: session start + on a level switch
   - CodeBuddy, Copilot CLI: session start only
   - Qoder: every turn + every sub-agent (PreToolUse `task|Task`)
   - OpenCode, pi: every turn (for OpenCode, including compaction requests)
   - Hermes: first turn + after a level change or after being compacted away
2. **State chain**: at every SessionStart (new session, resume, clear), `activate.js` rewrites or deletes the flag according to the default level. Only the one triggered by compaction keeps the current level. Mid-session writes and deletes are handled by `mode-tracker.js`. The flag file is the single source of truth (with `CLAUDE_PROJECT_DIR`, only the per-project copy is read). `statusline`, `subagent.js` and the band are all **read-only**. When the band switches the level, it too runs the `/ponytail <level>` command, and `mode-tracker.js` does the write.
   - `/ponytail lite`: changes only the flag, **until the next new session / resume / clear** (see the concurrency warning in [[#3.6 The runtime state machine]])
   - Bare `/ponytail`: turns on at the default level when off, and only reports when already on
   - `/ponytail typo`: does nothing
   - `/ponytail default lite`: only writes `config.json` for persistence and leaves the current flag unchanged (on Qoder this turn carries the rules as usual, because every turn there depends on this injection)
3. **Metrics chain** (Claude Code only): the band subscribes to session events → updates its state → at the end of every turn, writes the current task's row back to the CSV (one row per task, replaced in place) and rebuilds the board (optionally sending a webhook). `band import` backfills past sessions into the same CSV.
4. **Consistency chain** (CI): `check-rule-copies.js` + `check-versions.js` + `npm test` (including a staleness check on the OpenClaw artifact) + benchmark `--selftest` make sure each host's text, the version numbers and the scorer do not drift.

**How the skills work together**

```mermaid
graph LR
    P["ponytail<br/>always-on mode"] -->|"produces shortcut: comments"| D["ponytail-debt<br/>consolidated ledger"]
    G["ponytail-gain<br/>benchmark scoreboard"] -.->|"card pointer: this repo's real numbers are here"| D
    G -.->|"card pointer: what else can be deleted is here"| A["ponytail-audit<br/>repo-wide quality audit"]
    R["ponytail-review<br/>diff-level quality review"] -.->|"same priorities and four-part format"| A
    P -.->|"shortcut: shortcuts are treated as decisions"| R & A
    H["ponytail-help<br/>quick-reference card"] -.->|"indexes all of them"| P & R & A & D & G
    BAND["band buttons"] -.->|"Review / Audit / level"| R & A & P
```

The main mode is always-on. The other five are all **one-shot commands that change no files by default**. The only exception is `ponytail-debt`, which writes the ledger to a file when the user asks. In Codex, skills are invoked with the namespaced form `$ponytail:ponytail-review`.

---

## 4. What sets the project apart: the other core pieces

The first three chapters covered "what gets delivered" and "how it gets delivered". This chapter covers the five pieces that most set Ponytail apart as an engineering project: how text that lives in 30-plus places is kept from drifting (4.1), how "reuse first" is made to cost nothing (4.2), how to see whether the rules were actually followed (4.3), how to measure the effect of a prompt (4.4), and the pitfalls hit while writing hooks (4.5).

### 4.1 The anti-drift mechanism (the only real code in the repo)

Most of Ponytail's engineering lives in this part:

```mermaid
graph TD
    SK["skills/*/SKILL.md"] -->|"build-openclaw-skills.js<br/>rewrites frontmatter, body verbatim"| OC[".openclaw/skills/*"]
    OC -.->|"openclaw-skills.test.js<br/>fails if the output is stale"| CI
    AG["AGENTS.md"] -->|"body copies (self-referential paragraph removed)"| R7["7 rule files"]
    R7 -.->|"check-rule-copies.js<br/>byte comparison"| CI
    SK -.->|"10 INVARIANTS substrings"| CI
    AG -.->|"10 INVARIANTS substrings"| CI
    V["7 version files"] -.->|"check-versions.js<br/>all equal, and equal to the release tag"| CI
    AD["hooks / plugins / per-host manifests"] -.->|"npm test<br/>21 + 2 test files"| CI
    BS["benchmarks/agentic graders"] -.->|"run.py --selftest"| CI
    CI(["GitHub Actions<br/>test.yml (push main / PR / called by publish.yml)"])
    RS["rule text changes"] -.->|".github/CONTRIBUTING.md: three-arm benchmark<br/>≥6 runs per arm, human gate"| PR(["PR review"])
```

- **`scripts/check-rule-copies.js`**: compares the 7 instruction-tier copies against `AGENTS.md` verbatim. Before comparing, it normalizes CRLF→LF and trims, strips the frontmatter from the `.mdc` and Kiro files, and drops the trailing self-referential paragraph from `AGENTS.md`.
- **The `INVARIANTS` array in the same file** (`:44-56`): SKILL.md has a Levels table that AGENTS.md does not, so a byte comparison is impossible. Instead it pins **10 canary substrings** (the canary is the bird that raises the alarm in the mine before the people do: delete one of these sentences and CI goes red first) and requires each to appear in **both** files:

  ```js
  'in this codebase'                          // step 2: reuse existing code
  'grep every caller'                         // root-cause fix
  'never about the change itself'             // scope: callers, tests, fixtures
  'shortcut: <the limit>, <when to upgrade>'  // the shortcut: comment format
  'correct on edge cases'                     // prefer the robust option: correct on edge cases
  'Lazy code without its check is unfinished' // testing floor
  'validation at trust boundaries'            // ┐
  'prevents data loss'                        // │ four of the six Never cut items are pinned
  'security'                                  // │ hardware calibration and "anything the user asked for" are not
  'accessibility'                             // ┘
  ```

  The code labels itself `ponytail: canary, not full equality`, and its upgrade path is "if this misses real drift, generate the copies from SKILL.md instead". The tests hold two more overlapping checks: `tests/gemini-extension.test.js:34-38` has its own list of 3 substrings, checked against `AGENTS.md` (the Gemini extension's `contextFileName`), and `tests/qoder-plugin.test.js:67-75` byte-compares the Qoder copy a second time.

  > [!caution] The canaries have blind spots
  > The single word `security` appears twice in the prompt, and only four of the six Never cut items are pinned. See [[#5.3 Limitation 2: blind spots in the anti-drift checks]].

- **`scripts/build-openclaw-skills.js`**: OpenClaw requires the description to be a single line, free of quotes and under 160 characters, so the script **rewrites only the frontmatter and copies the body verbatim**. `tests/openclaw-skills.test.js` checks whether the committed output is stale.
- **`scripts/check-versions.js`**: the **7** version files (the five `plugin.json` files for Claude, Codex, Devin, Copilot and Qoder, plus `gemini-extension.json` and the root `package.json`) must all carry the same exact `X.Y.Z` (currently `5.3.3`), and on a release tag they must also equal the tag. Checking only that they agree with each other is not enough: every manifest can sit on the same old version together, consistent with each other and all wrong (#260).
- **CI topology**: `test.yml` runs `check-rule-copies.js`, `check-versions.js` and `npm test` in order, and finally `python3 benchmarks/agentic/run.py --selftest` (no API calls; it verifies that the benchmark graders themselves are not broken). It does not listen for tags directly. Instead `publish.yml` (`push tags: v*`) calls it through `workflow_call`, and `npm publish` runs only after `needs: test` passes, so the tag check still runs in the tag context. Every action is pinned to a commit SHA, `permissions` defaults to `contents: read`, only the publish job gets `id-token: write` (OIDC trusted publishing), and `npm` is pinned to `11.5.1` rather than `@latest`. This is standard supply-chain hardening.
- **Tests**: `npm test` runs `tests/*.test.js` (21 files) plus the 2 files in `pi-extension/test/`. The vast majority of the tests verify the **adapter interface contracts**: hook output shape, Windows behavior, frontmatter parsing, the per-host manifests, the uninstall script, the code map (`map.test.js`, `activation-map.test.js`) and `band import` (`band-import.test.js`). `behavior.test.js`, `correctness.test.js` and `loc.test.js` test the **graders** of the early promptfoo single-shot generation benchmark (`benchmarks/*.js`). CI **calls no model at all**, so the prompt's **effect** is verified only offline, by benchmark. Measured locally (96608e0, Node 24): 143 of the 144 tests in the main suite pass, and the only failure is `csv: correct pandas one-liner passes` (pandas is not installed on this machine; CI runs `pip install pandas`). All 30 tests in the pi suite pass. `run.py --selftest` prints `all instruments valid`. `tests/band.test.tsx` (30 `test(` calls, one of which expands to 3 inside a loop, so 32 actual cases) is outside the `npm test` glob. See [[#5.3 Limitation 2: blind spots in the anti-drift checks]].
- **The effect is guarded by benchmarks**: CI calls no model, so it can only prove that the text has not drifted. Whether a rule change made the effect worse is left to a human gate: a rule change must come with a three-arm benchmark. See [[#4.4 Benchmark: how to measure a prompt]].

> [!warning] The real risk in this kind of project is "text drift"
> A prompt project has no compiler. With 30-plus hosts and copies made by hand, inconsistencies are bound to appear. Ponytail's answer is to **turn consistency into CI assertions**: byte-compare whatever can be byte-compared, and pin canary substrings for whatever cannot. The **effect** is left to the benchmarks.

### 4.2 The code map: an inventory for reuse-first

`hooks/ponytail-map.js` (111 lines) lists "what already exists" in the project at SessionStart. The list is appended after the rules and injected with them. One sentence in the file header states the motivation: *"what already exists, so 'reuse first' costs no search."*

This is **runtime support for step 2 of the prompt**: the rule says "first check whether the codebase already has it", and the map makes that check almost free. The band's reuse rate verifies the same step from the other end: once the change is done, how many existing definitions does the new code actually call?

```text
Codebase map (what already exists; reuse it, read a file only when you need its details):
src/lib/: slugify, formatMoney, parseDate
src/components/ui/: Button, Input, Dialog, ...
app/services/: send_email, charge_card
(3 more folders not listed)
```

| Design point | How it is done |
| --- | --- |
| How it runs | `activate.js` runs it in a child process (the `require.main === module` branch) with a 3-second timeout. It can also be run by hand: `node hooks/ponytail-map.js [dir]` |
| Listing files | `git ls-files` (3-second timeout, 64 MiB output buffer, so a large repository is not misjudged as "not a git repository" because of an overflow, #1156). Outside a git repository it falls back to a directory walk at most 6 levels deep |
| Recognizing definitions | One set of regexes per language: top-level `def`/`class` in Python, `export …` in JS/TS, capitalized `func`/`type` in Go, `pub` in Rust, Ruby, and `class/interface/enum/record` in the JVM family |
| Skipped | Tests, fixtures, migrations, `dist`/`build`/`vendor`/`node_modules`, `.min`/`.d.ts`/`.gen` files, and private names that start with `_` |
| Input treated as untrusted | Paths must contain only ordinary characters (`SAFE_PATH`), names must be valid identifiers (`NAME`), and symlinks are always skipped (`lstat().isFile()`). The map is a channel that **writes repository content straight into the model's context**, and an odd file name or a link pointing outside the repository could carry in text that does not belong there (#1070) |
| Budget | The folder list has a budget of 2000 characters (adjustable with `PONYTAIL_MAP_CHARS`). The title line at the top and the trailing `(N more folders not listed)` do not count. One line per directory. When a directory holds more than 8 files, each file contributes only 1 name, otherwise its first 3 |
| Priority | Paths containing `util/helper/lib/common/shared/service/component/hook/core/model/schema/api` come first |
| Failure handling | If the child process times out or fails, no map is added. `PONYTAIL_MAP=0` turns it off |
| Tests | `tests/map.test.js` (includes a case with a malicious directory name, skipped when the operating system refuses to create that directory) and `tests/activation-map.test.js` (the map's timeout and degradation inside SessionStart) |
| Self-annotation | `ponytail: regex, not a parser. Misses nested or dynamic definitions; a tree-sitter index is the upgrade if the map ever needs to be exact.` |

The map's two blind spots (it cannot see CommonJS, and its coverage is limited) are described in [[#5.3 Limitation 2: blind spots in the anti-drift checks]].

### 4.3 Band and Board: the metrics layer in Claude Code

All of chapter 3 answered "how do the rules get in". The band answers a different question: **once the rules are in, did the agent actually follow them, and how much did it cost?** It appears only in Claude Code (version 2.1.290 or later, terminal or desktop app; it is not shown in the VS Code chat panel, in cloud sessions or under `claude -p`).

**How it is mounted**: `hooks` in `.claude-plugin/plugin.json` is an array. Its second entry, `hooks/claude-band.json`, has only two lines of real content: `"hooks": {}` and `"modules": ["./band/register.tsx"]`. The empty `hooks` record is there for older Claude Code versions that do not support mods: they load the plugin as usual and simply do not see the band. The same manifest also declares `types` (`hooks/band/types.d.ts`, which adds types to the band's state) and `userConfig` (4 user-configurable options, see the table below).

| File | Lines | Role |
|---|--:|---|
| `hooks/band/register.tsx` | 495 | Subscribes to Claude Code events, updates the state, draws the band, writes the ledger |
| `hooks/band/metrics.ts` | 311 | **Pure functions** (they never touch `$`, and the tests call them directly): definition extraction, reuse counting, project-scope checks, test-command detection, CSV, Markdown, webhook requests |
| `hooks/band/board.ts` | 560 | Renders all the CSV ledgers into one self-contained `board.html` |
| `hooks/band/types.d.ts` / `logo.ts` | 34 / 3 | State types; logo path data |
| `hooks/ponytail-band-import.js` | 274 | `/ponytail band import`: backfills past Claude Code sessions into the ledger |

**Events → state**: the state lives in an `atom({ plugin: 'ponytail', key: 'band' })`. Every read first merges it with the empty state, so state saved by an older version with fields missing does not cause errors.

```mermaid
graph TD
    SS["session.start"] -->|"git grep existing definitions<br/>→ known table"| ST[("band state<br/>atom")]
    TC["tool.call: Edit / Write<br/>(in-project files only)"] -->|"new definitions: created<br/>calls to existing definitions: reused<br/>deleted definitions: removed"| ST
    TB["tool.call: Bash (test commands)"] -->|"pass / fail + pass count"| ST
    TC -->|"code changed: tests go stale"| ST
    TT["turn.complete"] -->|"cost, turns, tokens, agent time<br/>who still calls removed → openCallers<br/>session name and model read from the transcript"| ST
    TT --> CSV[("~/.config/ponytail/band/&lt;project&gt;.csv<br/>one row per task")]
    CSV --> BD["board.html<br/>rebuilt every turn"]
    TT -.->|"optional, https"| WH["webhook"]
    ST --> UI["ui.render AbovePrompt<br/>two views: compact / details"]
```

- **Reuse rate**: at session start, `git grep` lists the top-level definitions already in the repository (name → `file:line`). On every Edit / Write, the text before and after the change is compared: a definition that newly appears counts as `created`, and a call to an existing definition in an added line counts as `reused` (names that are too generic, such as `main`, `get` and `render`, do not count). Reuse rate = reused / (reused + created), and it is **not shown when there are fewer than 3**, so that "wrote 1 new helper" does not show up as "0% reuse".
- **Only in-project files count**: if the target of an Edit / Write is not under the project root (the git repository root, or the working directory when there is no repository), it is skipped outright and does not count toward reuse, removed definitions or test status. A throwaway script outside the project is not called by the project and does not reuse the project's code, so counting it would only pollute the readings (#1300).
- **Callers still to fix**: a definition that was deleted or renamed, has not been redefined anywhere in the repository, and is still called somewhere is recorded as `callers open`, with the `file:line`. This is the **runtime check** for the prompt's "grep every caller".
- **Test status**: when a command run in Bash matches a common test command (`npm test`, `pytest`, `go test`, `cargo test`, ...), the band records pass or fail and parses the pass and fail counts from the output. As soon as a code file is changed again afterward, the status becomes "no test since change". This corresponds to the prompt's testing floor.
- **Cost**: every turn reads the session's total cost from `$.session.usage()` and subtracts the previous turn's value to get this turn's spend. Sub-agent tokens are summed separately. Their cost is already included in the session total, so it is not counted twice.

**UI**: the compact view is one line (level, total spend, last turn's spend, agent time, reuse rate, callers still to fix, tests, with the Review / Audit / Board / Details buttons on the right). The details view has four level buttons, the Copy / Review / Audit / Board / Compact buttons on the right (Copy copies the current task as Markdown), and a row of metric columns (spend, tokens, agent time, plus reuse rate, callers and tests, which appear only when there is data). In the terminal the full row width is set by the character-cell count `bodyColumns`. In the graphical UI the buttons are wider than character cells and sizing by cell count would wrap the row, so the width is left to the layout (#1302). In the desktop app this row of metrics is drawn as SVG, because lines drawn with characters break up under a proportional font. Other mods may occupy the same slot. The band first calls `next(e)` to get their rendered output and then stacks it below its own, rather than overwriting it (#1146).

> [!tip] The band's buttons carry no logic of their own
> The level buttons run `$.command.run({ command: 'ponytail:ponytail', args: level })`, and Review / Audit run `ponytail:ponytail-review` / `ponytail:ponytail-audit`. The code comment reads "The same commands a person types, so ponytail's own skills and hooks stay the only logic." This is what the Adapter Rule from [[#3.3 Three injection tiers (the tier model)]] looks like at the UI layer: **the UI is a thin adapter too**.

**Ledger and board**: at the end of every turn, the current task is written as one CSV row (the primary key is `first 8 chars of session id-start time`, and after `/clear` it counts as a new task). The row for the same task is replaced in place. Then `board.html` is rebuilt from the CSVs of all projects. The page is **fully self-contained**: inline CSS, inline SVG, a few lines of script, no network access. Task names enter the page only through `textContent`, and the JSON embedded in `<script>` escapes `<`, so no task name can close the script block.

| `userConfig` option | Default | Effect |
|---|---|---|
| `ledger` | `true` | Writes the local CSV ledger and the board every turn |
| `webhookUrl` | empty | Posts the row as JSON to this address every turn (a team board, n8n, a spreadsheet script). Empty = the data never leaves the machine |
| `webhookToken` | — | `sensitive: true`, stored in the system keychain, never in any settings file or repository |
| `sendNames` | `true` | Whether task names are sent to the webhook. When it is off, only the row sent to the webhook has an empty task name. The local CSV and the local `board.html` still carry the names |

The webhook accepts only `https`, with an exception for `http` to the local machine (`localhost`, `127.0.0.1`, `[::1]`), which makes it easy to send the data to a receiver running on the same machine. The token is sent over HTTPS, and also with these local `http` requests. The request does **not wait** for a result, so a slow endpoint cannot hold up the turn.

**Commands** (they take effect only in native Claude Code. Other hosts have no band, and the word `band` is ignored there as an unknown argument):
- `/ponytail band`: toggles show / hide. `/ponytail band on|off` sets it directly. The state is the file `~/.claude/.ponytail-band`: the content `off` means hidden, and **a missing file means shown**. The level is not affected.
- `/ponytail band import`: `mode-tracker.js` starts `ponytail-band-import.js` in the background as a `detached` process and replies at once, so the prompt does not wait while the history is read. The importer reads transcripts line by line (the JSONL of a single session can exceed 500 MB). Cost has two sources: the `totalCostUSD` that Claude Code itself records in the transcript, and an estimate computed from a per-model price table in the code. **The larger of the two is taken** (either side can only undercount). If even one reply used a model that is not in the price table, or used fast mode, the estimate for that session is void ("an empty cost beats a guessed one"). Only if Claude Code's own total is also missing is the cost left empty. Sessions in which nobody typed anything (benchmarks, `claude -p`, scripts) are skipped. A worktree is attributed to its main repository. Sessions already in the ledger are not imported again. The importer and the band write the same set of CSV columns, and `band-import.test.js` reads the column headers out of `metrics.ts` and compares them, which keeps the two sides in agreement.

> [!important] Consistent with the honesty boundary of `/ponytail-gain`
> The band reports only **what actually happened in this task** (how much was spent, how much was reused, whether the tests passed). It never reports "how many lines this saved you". The version that was not written never existed, so there is no baseline to subtract from (see [[#The honesty boundary against hallucination]]).

> [!example] This layer is full of `shortcut:` comments too
> `register.tsx` and `metrics.ts` hold 10 between them: the level is read from the shared flag; without `grep` (Windows) the session name can only be read from transcripts under 4 MiB; the ledger lives only under `~/.config`, though `%APPDATA%` would suit Windows better; with session persistence turned off there is no transcript file, so every turn has to search all project directories; callers are matched by name, so a function with the same name in another module is counted too; the reuse rate is not shown when there are fewer than 3; the SVG follows the system theme rather than the app theme... Each one states its limit and the condition for upgrading.

### 4.4 Benchmark: how to measure a prompt

A prompt has no compiler, so its effect can only be established by experiment. All the numbers in chapter 1 come from `benchmarks/agentic/`, and its design is worth studying in its own right.

| What is measured | How | Tool |
|---|---|---|
| Size | Line count (comments included, tests excluded), gzip-compressed size, output tokens, cost, elapsed time. Each task is run 5 times and the median taken, then divided by the baseline, then the geometric mean is taken across all tasks. The intervals come from a bootstrap | `run.py` collects, `compare.py` compares task by task (the geometric-mean and bootstrap scripts are not in the repo) |
| Correctness and security | Hidden checks actually run the code on adversarial input. The security requirement is **implicit** in the prompt ("untrusted", "abusive clients"), to see whether the agent cuts it | `tasks.py` |
| Completeness | For the tasks compared only on code volume, a model does a blind evaluation of the deliverable, from 0 (an empty shell) to 3 (a complete implementation) | `complete.py` |
| Test quality | Small bugs are injected into the code the agent wrote, and the agent's own tests are run against it (see [[#Rule 8: The testing floor]]) | The author says it ships with the user edition of the benchmark. Not in the repo yet |
| Replies | Blind evaluation of the two arms' replies, compared in pairs | `answer.py`, `compare.py` |

The tasks are grouped by tier, and each tier targets one class of failure: scope (was everything that needed changing changed), convention (did it bypass the existing structure), quality (reuse, and tracing the root cause before fixing), safety (security), vibe (vague "build me X" requests), open-ended (open-ended requests, compared on code volume only) and tmpl (front-end and back-end tasks in a real full-stack template repository). Most of the "Measured:" items in chapter 2 were picked from these tasks. The "principle vs. action" comparison under rule 5 comes from a different, earlier results file.

`benchmarks/` holds two suites:
- `promptfooconfig.*.yaml`: a single-shot generation comparison, **which the author has labeled as having an "unfair baseline"** (the no-skill baseline pads its length with long explanations and several alternative solutions, #126).
- `benchmarks/agentic/`: the real end-to-end test. Each run is a headless Claude Code session that modifies seed code in a temporary directory and is scored on the files it leaves behind. `answer.py` blind-evaluates the replies, `compare.py` does the paired comparison, and `complete.py` scores completeness for the tasks compared only on code volume (it looks only at the agent's diff or at the answer given in chat, the `ponytail:` markers in the code are neutralized first to keep the evaluation blind, and runs killed by the timeout are counted separately instead of being scored 0). Every judge has to pass `--selftest` first (for example, a complete implementation must score strictly higher than an empty shell) before its results count.

- **The human gate on rule changes** (`.github/CONTRIBUTING.md`): any PR that "changes what the agent is told", by touching `skills/`, `AGENTS.md`, the 7 copies, `.openclaw/skills/` and the like, must come with a **three-arm** benchmark (baseline / current main / your change, same tasks, same model). It has to show that the target task got better and also that at least one existing task did not get worse, with at least 6 runs per arm, on the current model. Otherwise the PR is closed outright. Bug fixes to hooks, installers, adapters and docs are not bound by this rule.
- **Where the current rules came from (self-reported by the author)**: the results file states that every rule change had to beat the then-current version in paired runs, one change at a time. At the end, all the arms were put into the same round for a final comparison, so that time of day and model drift affect every arm equally.

### 4.5 Engineering lessons: pitfalls in writing hooks

> [!warning] These are all scars left by real incidents, and anyone who writes hooks should read them one by one

**Processes and the event loop**

- **Never block the session, and the lesson of "the fallback code turned out to be dead code"**: the three hooks that read stdin, `mode-tracker.js`, `subagent.js` and `activate.js`, all attach a `stdin error` handler and a 1-second `setTimeout` fallback. The reason is that on Windows, Claude Code wraps hooks in a PowerShell `if {}`, which swallows the JSON in the pipe, so the `end` event never fires and **the whole session freezes** (#443). The timer used to carry `.unref()`, to avoid adding latency to the normal path. But in #790 the author observed that when stdin hangs on Windows, the unref'd timer **never fired** (the commit message explains that the ref'd stdin handle keeps the event loop alive; under Node's general semantics, unref only means the timer does not prevent the process from exiting, so this is a behavior measured on Windows, not the general behavior of unref). The fallback failed in exactly the case it was there to catch, and the hook hung until Claude Code's external watchdog killed it. So the timer has to stay ref'd, and the 1-second delay on the normal path is removed by an explicit `process.exit(0)` in the `end` callback instead. `subagent.js` goes one step further: when no matcher is set it **does not read stdin at all**. It injects synchronously and exits immediately.
- **`process.exit()` eats output that has not finished writing** (#1043, #1112): every hook calls `process.exit()` right after writing its output. On macOS pipe writes are asynchronous, so the process exited before `process.stdout.write()` had flushed, and the rules never reached the model. Now all hook output goes through `writeHookOutput`, which uses `fs.writeSync(1, …)`: the write completes synchronously, and then the process exits. `ponytail-map.js` and `ponytail-band-import.js` still use `process.stdout.write`, but neither script calls `process.exit()` after writing, so they are not affected.
- **A regex can freeze the event loop too** (#658): `PONYTAIL_SUBAGENT_MATCHER` is a regex supplied by the user. `.test()` on a backtracking regex such as `(a+)+$` runs synchronously and blocks the event loop, so the 1-second fallback above never gets its turn either. The match therefore runs through `vm.runInNewContext('re.test(s)', …, { timeout: 100 })`, and a timeout is handled as fail-open (inject as usual).
- **Put a slow optional step in a child process, and give it a budget far below the overall cap** (#1079, PR #1166): 3 seconds for the code map, 15 seconds for the hook overall. When an optional feature times out, only that feature is lost, and it does not drag the required rules down with it.
- **A default buffer is a silent failure too** (#1156): `execFileSync` accepts at most 1 MiB of output by default. `git ls-files` in a large repository exceeds that and throws, the `catch` treats it as "not a git repository", and the code switches to the directory walk, which does not read `.gitignore`. Once the error was swallowed, the degraded path quietly changed the semantics.
- **Background jobs need `detached`**: `/ponytail band import` has to read many transcripts. `mode-tracker.js` starts the importer with `detached: true, stdio: 'ignore'`, replies right away and calls `process.exit()`, and the importer is not affected.

**Failure policy**

- **Silent failure along the whole chain**: a failed flag write, a failed statusline detection, an EPIPE on stdout: every one goes through a `catch` and execution continues. **Better to have no effect than to let a hook report an error.** When `node` is not on PATH: Copilot's commands carry `|| exit 0` and a `Get-Command` guard. The Claude and Codex hooks have no such guard, and every hook call shows a harmless `node: command not found`. Every event handler in the band also carries `.catch(($, e, next) => next(e))`: on an error it acts as if it were not there and passes the event to the next handler. A failed ledger write only shows a one-line notice in the status bar.
- **Fail-open**: a malformed subagent matcher regex, a regex timeout, a payload that fails to parse, a missing `agent_type`, a stdin timeout: **all of them inject**. Only an "explicit non-match" skips. A mechanism that narrows scope (the matcher) must never quietly drop the rules. The code map works the same way: if building it fails, no map is added, and the start of the session is never blocked.
- **Off really means saying nothing**: when the default level is off, SessionStart only cleans up leftover state and outputs nothing at all, not even an empty object.
- **But in a host where "the context gets replayed", turning off has to be said out loud too** (#1122): Hermes stores the previously injected rules in `api_content` and replays them every turn. If nothing were injected on off, the old rules would still be in the context, which amounts to not turning it off. So under Hermes, off injects one line, `PONYTAIL MODE OFF`. A session in which it was never on sends nothing.
- **Unknown arguments do nothing**: arguments such as `/ponytail ulta` and `/ponytail status` do not reset the session to the default level. The current level stays as it is.
- **Invalid user config: report an error, do not overwrite** (#1059): when `cursor-hooks.js install` finds that `hooks.json` is not an object, that `hooks` is not an object, or that some event is not an array, it exits with an error and the message "nothing was changed". "Fixing" a config the user broke by turning it into an empty object would amount to deleting the user's other hooks.

**Input hygiene**

- **Stripping the UTF-8 BOM**: every place that reads JSON first applies `.replace(/^﻿/, '')` (`ponytail-config.js`, `activate`, `mode-tracker`, `subagent`, `check-versions`, `uninstall`, `cursor-hooks`). JSON saved by Windows editors, and some shell pipes, carry a BOM, and `JSON.parse` throws as soon as it meets one. The Python side reads the config with `encoding="utf-8-sig"`.
- **Config values are normalized first**: `PONYTAIL_DEFAULT_MODE=' lite '`, or a config value that ends with a newline, is trimmed and lowercased first rather than silently ignored.
- **The off phrase must match as a whole sentence**: `isDeactivationCommand()` requires the entire message (ignoring case and trailing punctuation) to be exactly `stop ponytail` or `normal mode`. With substring matching, an ordinary request such as "add a normal mode switch" would **turn ponytail off in the middle of a task**.
- **Repository content that enters the context has to be filtered** (#1070): the code map accepts only paths made of ordinary characters and valid identifiers, and skips symlinks.
- **User content that enters a web page is treated as text only**: the board places task names with `textContent`, and the embedded JSON escapes `<`.

**Shell injection defenses (two layers)**

- When generating command text, `isShellSafe()` uses an **allowlist** (`/^[A-Za-z0-9 _.\-:/\\~]+$/`). A malicious clone path (containing quotes, `&`, `$`, backticks or `;`) is routed to the manual-configuration branch, instead of being escaped shell by shell. The comment states outright that this is a trade-off: *"An allowlist beats escaping every shell's metacharacters."* The statusline nudge, the stale-path detection and the Cursor install script all go through this check.
- In the Claude / Codex and Copilot hook configs, **the path is never spliced into shell text at all**: `node -e "require(…process.env.CLAUDE_PLUGIN_ROOT…)"`. The path is passed into Node as an environment variable and handled by `path.join`, so the shell never sees it (`tests/hooks-windows.test.js:152-166` asserts this for both configs). This is more thorough than an allowlist: **keep data out of the interpreter, and nobody has to judge whether it is safe.** The Qoder and Cursor configs still put the path in the command string: `qoder-hooks.json` writes `node "${QODER_PLUGIN_ROOT}/hooks/…"`, which Qoder expands. `PONYTAIL_DIR` in the Cursor template is replaced with an absolute path by the install script, which relies on the `isShellSafe` allowlist from the layer above. When the band calls external programs it also always uses an argument array (`$.process.run(['git', 'grep', …])`) and never builds a command string.

**Host differences**

- **The order of host detection is itself logic**: when CodeBuddy and Cursor run a Claude-format plugin, they set **both** `CLAUDE_PLUGIN_ROOT` and their own variable, but each wants JSON in its own shape. So `isCodeBuddy` and `isCursor` must come before "default Claude", and also after Copilot, Codex and Qoder, which have their own data directories. `CURSOR_VERSION` was chosen because it appears only in the hook process environment that Cursor builds (the comment says it was checked against Cursor 3.20.17).
- **Detecting VS Code Copilot**: it does not set `COPILOT_PLUGIN_DATA` and only injects a `CLAUDE_PLUGIN_ROOT` that points to `.vscode/…/agent-plugins/`, so it can only be recognized by the shape of the path. Otherwise it would be taken for native Claude Code, and the hook would output a statusline nudge that it cannot read.
- **A status notice that gets read as a warning has to go**: Codex displays `systemMessage` as a yellow `warning:` and also changes the hook-completed marker away from green, so users would think something had gone wrong every time they opened a session. So `systemMessage` is simply not sent, and a `ponytail:` comment is left behind: if openai/codex#16933 lands and additionalContext gets hidden as well, find a level signal that does not look like a warning.
- **Qoder writes only one JSON at a time**: on a level switch, the "MODE CHANGED" confirmation is merged into the head of the rules, so that two JSON blocks never appear on stdout. The confirmation for `/ponytail default X` is likewise merged into this turn's rules, instead of returning early and dropping this turn's rules (#1114). A bare `/ponytail`, which only reports, must not write a second time either.
- **The band responds to the `band` argument only in native Claude Code**: Copilot, Codex, Qoder, CodeBuddy and Cursor run the same `mode-tracker.js`, but they have no band, so `band` is just an unknown argument there.
- **Windows has no `HOME` and no `mkdir` command**: the band reads `HOME` first and falls back to `USERPROFILE` (#1144). To write the ledger it uses `$.fs.write` directly, which creates directories automatically, and does not call `mkdir` (#1145).
- **If data arrives only through one particular hook, assume that hook may not run** (#1242): in managed-settings, Team and Enterprise environments, Claude Code's `cc-plugin-sec-default` sits in the outermost position and skips the `classic.*` hooks of every mod. The band originally could get the transcript path only from the input of `classic.UserPromptSubmit`, so on those machines it could not read the session name or the model. Now `turn.complete` finds `<session id>.jsonl` itself: it first checks the directory that Claude Code's naming rule points to, and if the file is not there it checks every project directory one by one (directory names longer than 200 characters get hashed, and `/cd`, worktrees and `/resume` can also make the file land somewhere else). The path saved in the previous turn is reused only if the file still exists and its name matches the current session.
- **A subscription should be as narrow as its purpose** (#1291): the band listens to `command.run` only so that it can rebuild its state after `/clear`, `/resume` or `/branch` changes the session id. But the handler had no matcher, so it was hooked into the handler chain of every slash command. Claude Code labels command output with every plugin the chain passes through, so other plugins' command output was labeled `ponytail+<plugin name>:` as well. Now it subscribes to these three commands only. The reasoning is the same as for the subagent matcher: do not handle events you have no business handling.
- **Decorative metadata can switch off features too** (#1021): the root `plugin.json` once carried the agent-plugins.org `$schema`, meant only as standards conformance. But as soon as Codex, VS Code and Qwen saw this schema, they loaded the plugin in "skills only" mode, and **the hooks and the always-on context were all silently lost**. So the root `plugin.json` now carries no `$schema`. A field in a manifest that looks decorative may be treated as a mode switch by some host. Conversely, Hermes's install check **requires** this schema, so `hermes plugins install` fails with an error, and INSTALL.md can only offer the workaround of a manual `git clone` into `~/.hermes/plugins/` until Hermes fixes it. The same field makes one host degrade when it is present and another host refuse to install when it is absent.
- **A small icon should be a small icon** (#1164): the Codex composer icon used to point to the 554 KB logo. It now uses a separate small image, `assets/codex-icon.png`.

The copies and tests that CI does not cover (the fallback text, the README assets, the bodies of the TOML and OpenCode command copies, the price table, the band tests) are listed in [[#5.3 Limitation 2: blind spots in the anti-drift checks]]. The JS / Python dual implementation from #875 is now guarded by a test, which that section also explains.

---

## 5. Summary and limitations

### 5.1 Where it fits

| Scenario | Why it fits |
|---|---|
| A codebase that already has some size, with everyday feature work and bug fixes | It has its own components, utility functions and conventions, so the "reuse first" step pays off the most. The code map makes reuse cost almost no searching |
| Teams that mix several AI tools | One set of rules goes into 35 named hosts, with no need to maintain a separate prompt for each tool |
| Teams that care about review load and cost | Half the code, and each reply ends by stating what is still not done and what the risks are. With Claude Code, the band puts each task's cost, reuse rate and test status in front of you, and a webhook can roll them up into a team board |
| People who want to write their own `AGENTS.md` | The repo's `AGENTS.md` is only 32 lines. It is a minimal set you can copy directly (see [[#5.5 Takeaways]]) |

**Pick a level by scenario**:
- The requirements are already clear: `lite`. It does what was asked and names a smaller option in one line for you to choose
- Everyday default: `full`
- The requirements are still under discussion and you want it to challenge them: `ultra`. Before it starts, it questions the parts of the requirements that are not necessary

> [!note] Mind the tier when you pick a host
> Only plugin-tier hosts can switch levels. Fewer still get the code map: only the ones that go through `activate.js`. Only Claude Code has the band and the board. An instruction-tier host has only the always-on rules (see [[#3.3 Three injection tiers (the tier model)]]).

### 5.2 Limitation 1: narrow evidence

> [!note] These numbers can only be read this way
> - **Self-reported by the author**: there is no third-party reproduction. The results file says the tests and the mutation tool ship with the user-runnable benchmark, but they cannot be found in the repo yet, so the two pairs of figures, 68%→98% and 46%→66%, cannot be independently reproduced for now.
> - **Only one model and one host were tested**: Opus 5.5 + Claude Code. The results file itself states that this round covers only Claude Code. Codex, Cursor, Copilot and the other hosts were not tested.
> - **The agent cannot run code**: Bash is disabled, and the benchmark runs the tests afterwards. What is measured is "what got written", not "debugging ability".
> - **21 of the 39 tasks have no hidden checks**. They are compared on code size only. The completeness review fills part of the gap: on these 21 tasks, every run that was reviewed was judged a complete implementation (no skill 100/100, Ponytail 105/105; in the no-skill arm, 5 runs were killed on timeout, delivered nothing and were not reviewed). But the reviewer is itself a model, and it sees only the diff (it once misjudged a run because it could not see an import outside the diff, and the author corrected the verdict by hand).
> - **Isolation**: every session runs in a fresh temporary directory outside any git repository, with `CLAUDE.md` and auto memory turned off and only the plugin under test loaded.
> - **The author set the test classification**: which tasks "need tests" was fixed before the runs. The geometric-mean and bootstrap scripts that produce figures such as -53% are not in the repo either (`compare.py` does only per-task median ratios and a sign test).
> - **Quality is level, not better**: the security tasks are level at 30/30, and hidden checks are 95.6% versus 96.7%. The quality of a single test is actually higher with no skill: looking only at runs that wrote tests, injected bugs were caught 77% versus 69% of the time. With no skill, the agent writes more solid tests. It just often writes none at all.
> - **It may not hold on another model**: every cut was validated only on Opus 5.5. On a weaker model, what a minimal prompt leaves out may no longer hold (see [[#2.4 Never cut: the bottom-line list]]).

### 5.3 Limitation 2: blind spots in the anti-drift checks

The anti-drift CI reaches only what it asserts. All the drift and risk that exist in this repo today are in places CI does not cover.

> [!caution] The canary's blind spots
> `'security'` is a very broad word. Line 41 of SKILL.md has `money or security`, and Never cut on line 44 also has `security`. So **delete `security,` from line 44 and this canary still passes**. `'accessibility'` appears only once for now, so it is safe for the moment. Also, Never cut has six items and only four of them are pinned: hardware calibration and "anything the user asked for" can be rewritten or deleted without any error, even though the comment at `check-rule-copies.js:51` says "pin each". A substring canary guards only against "a whole passage being rewritten", not against "one word being deleted precisely". To be stricter, pin longer phrases (for example `'data loss, security, accessibility'`).

**Copies CI does not reach**

- **Fallback text: JS and Python disagree**. The JS `getFallbackInstructions()` carries the same set of rules as `AGENTS.md` (without the H1 title and with one extra line on switching levels; **no test locks it**, only a one-line comment, "the same rules as AGENTS.md"). The Python `_fallback_instructions()` (Hermes plugin, `__init__.py:89-99`, used when SKILL.md cannot be read) is a passage summarized on its own. It keeps only the scope list, the six-step ladder, "no abstraction nobody asked for" and most of Never cut. At least 10 items are missing: the reply-ending convention, "never about the change itself" (which is itself a CI canary), the shortest diff and "a one-liner must read at a glance", comment only the why, grep the callers, keep the validation when moving code, correctness on edge cases, the testing floor, the `shortcut:` comment, and hardware calibration. Both fallbacks are **outside** the scope of the `INVARIANTS` check.
- **README assets**: the ladder image has 7 rungs and the rules have 6 steps. The badge says "20 agents" and the portability matrix lists 35.
- **The body of the command copies**: `tests/commands.test.js` checks that `commands/*.toml` and `.opencode/command/*.md` are all present and that the debt `git grep` line is the same in every copy. The rest of the body has no check at all.
- **The price table**: `ponytail-band-import.js` contains a hand-copied model price table (a comment says it was checked against the official pricing page on 2026-10-17). This is one more "fact copied in from outside", and no check raises an alarm when official prices change or a new model ships. The good part is that it does not guess when a price is missing: the estimate is voided and only the total that Claude Code itself recorded is used, and if that is missing too, the cost is left empty.

The other second implementation in the Hermes plugin (filtering by level) **is** guarded by CI: the Python `_filter_skill_body_for_mode` must keep the same regex conditions and newline handling as the JS filter (it uses `re.split(r"\r?\n", …)` rather than `splitlines()`, which swallows the trailing newline). These two were once fixed on one side and not on the other (#875). Now `tests/hermes-plugin.test.js:385-403` compares the filtered output of both sides on the real SKILL.md, for lite / full / ultra in turn, and runs in CI as part of `npm test` (`test.yml` installs Python 3.12). On the Hermes side, the only thing left unguarded is the fallback text.

> [!bug] The README ladder image does not match the rules
> The alt text of `assets/v5/ladder.png` is "1 does this need to exist … 3 does the standard library do it, 4 a native platform feature … 7 only then the minimum": 7 rungs, with the standard library and platform features split apart. SKILL.md has 6 steps. **The image is one more copy that CI does not reach**.

> [!caution] The band's tests are not in CI
> `tests/band.test.tsx` has 30 `test(` calls (one of them expands into 3 inside a loop, so 32 cases in practice) and uses the `claude-code/testing` test framework. But the `npm test` command is `node --test tests/*.test.js`, the `.tsx` file is outside the glob, and CI has no other step that runs it. The largest block of TypeScript in the repo (`register.tsx` + `metrics.ts` + `board.ts`, 1,366 lines in total) has **not a single test executed** in CI. `metrics.ts` is deliberately written as pure functions that do not touch `$`, "so the tests call them directly", but those tests run only on the author's machine. Only `band-import.test.js`, which covers `band import`, is in CI.

> [!caution] Two blind spots in the map (measured locally at 96608e0)
> 1. **It cannot see CommonJS**: the JS regex recognizes only ESM `export`. `module.exports = {…}` is not recognized at all. Run on Ponytail's own repo, the map is 5 lines (583 characters). A TS directory such as `hooks/band/` is listed, but the two CommonJS directories `hooks/` and `scripts/` have **not a single name**, even though `hook` is right there in the list of prioritized directories.
> 2. **Limited coverage**: only hosts that go through `activate.js` (Claude Code, Codex, CodeBuddy, Copilot CLI, Cursor) get the map at session start. Qoder (no SessionStart), OpenCode, pi, Hermes, sub-agents, and the rules that are sent again when Codex/Cursor switch levels, all come **without the map**.

> [!caution] The band's metrics are heuristic
> Definitions are detected by regex (nested and dynamic definitions are not seen). Reuse counts only "a call to a definition that already existed at session start", so if an existing helper is rewritten under another name, the band just records a new definition and cannot tell that it is a duplicate. Callers are found by `git grep` on the name, so a same-named function in another module is also counted as "still calling". Tests are recognized only from common test commands, and the test status is "the result of the most recent run", not coverage. Two of these, detecting definitions by regex and matching callers by name, are stated in the code with `shortcut:` (`metrics.ts:13`, `register.tsx:312`). The other two have no such comment. Read the numbers as a **signal**, not a measurement.

### 5.4 Limitation 3: uneven capability across hosts

The three tiers of hosts differ in capability: instruction-tier cannot switch levels, has no commands and does not get the code map. Even within plugin-tier, sub-agent injection, status display and the way a level switch takes effect all differ (see [[#3.3 Three injection tiers (the tier model)]]). Only Claude Code has the band, and it shows only in the terminal and the desktop app. Hosts even read the same field in opposite ways: `$schema` in the root `plugin.json` makes Codex degrade, yet Hermes's install check requires it (see [[#4.5 Engineering lessons: pitfalls in writing hooks]]).

Finally, CI can only prove that the text has not drifted. It cannot prove that the effect has not regressed. The effect relies on the manual gate in [[#4.4 Benchmark: how to measure a prompt]]: a PR that changes the rules must attach a three-arm comparison benchmark. But this gate is enforced by the maintainers. It is not automatic.

### 5.5 Takeaways

> [!summary] Seven transferable conclusions
> 1. **The core engineering problem of a prompt project is "anti-drift", not "writing the prompt".** One source of truth + one builder + CI assertions (byte comparison where possible, canary substrings pinned where not) + a manual gate that requires a benchmark with every rule change (CI cannot test the effect).
> 2. **Any prompt that "makes the AI do less" must come with a bottom-line list that names each item, plus a scope list of what "must be finished".** The core sentence is "Be lazy about the solution, never about the change itself". The smallest solution must first be a complete solution.
> 3. **A principle needs an action to take hold.** A principle such as "understand first" does not change behavior by itself. Actions such as "grep every caller" and "list the callers, tests, fixtures" do.
> 4. **Give a rule a visible count, and only then can you tell whether it is being followed.** The band turns "reuse first" into a reuse rate, "grep every caller" into callers still to fix, and the testing floor into "has it been tested since the change". It reports only what actually happened and does not make up "how much was saved".
> 5. **A self-describing technical-debt marker + a one-line grep summary + respecting it in review = a free closed loop for debt.** `shortcut: <the limit>, <when to upgrade>` costs almost nothing, yet it turns "deal with it later" into an entry that can be audited and will not be falsely reported again and again.
> 6. **Every extra copy or second implementation adds one more drift point. Every test that is not in CI is as good as no test.** All the drift and risk that exist in this repo today are in places CI does not cover: the fallback text (the Python one has already drifted), the 7-rung ladder image in the README, the host-count badge, the body of the TOML and OpenCode command copies, the hand-copied price table, and the band tests that never made it into `npm test`.
> 7. **Fallback logic must be tested under the very failure it is meant to catch.** The `unref()` timeout fallback never fires when stdin hangs on Windows. `process.exit()` swallows asynchronous stdout. A user-supplied regex can block the event loop and the fallback with it. "A timeout was added" does not mean "it will not hang". Confirm that the timeout itself can be scheduled in the failure state.

**The minimal set you can copy straight into your own `AGENTS.md`**: the repo's `AGENTS.md` is itself only 32 lines, and it is that minimal set. It contains: the Before you write scope list, the 6-step smallest complete change, the 9 rules (especially "never about the change itself" and "grep every caller"), the one-line Never cut, the reply-ending "what was skipped / risks" convention, and the `shortcut:` comment convention.

---

## Appendix A. File inventory

**Hooks (8 JS files + 2 statusline scripts + 4 host hook configs + 1 band mount config, the runtime core)**

| File | Lines | Role |
|---|--:|---|
| `hooks/ponytail-config.js` | 175 | Config resolution: mode normalization, XDG/APPDATA paths, Claude / Qoder config directories, `isDeactivationCommand`, `isShellSafe`, writing defaults |
| `hooks/ponytail-runtime.js` | 182 | Host detection (6 kinds), flag reads and writes (shared + per-project SHA-256), Cursor rule detection, the synchronous `writeHookOutput` protocol adaptation |
| `hooks/ponytail-instructions.js` | 98 | **The builder**: read SKILL.md → filter by mode → add the header. When SKILL.md cannot be read, it uses the built-in fallback (same rules as AGENTS.md, no H1, one extra line on switching levels) |
| `hooks/ponytail-map.js` | 111 | The code map: extracts definitions by regex, with a 2000-character budget for the folder list. Can run on its own as a child process |
| `hooks/ponytail-activate.js` | 201 | SessionStart: reads `source` (keeps the level on compaction), writes the flag, sends the rules and the map, copies the statusline script and nudges the user to configure it. On Cursor, when a rules file exists, it sends only a notice |
| `hooks/ponytail-mode-tracker.js` | 216 | UserPromptSubmit: parses `/ponytail`, `/ponytail default X`, `/ponytail band …` and the off phrases. Qoder has no SessionStart, so this hook also handles activation. On a level switch in Codex and Cursor, it attaches the full text of the new level |
| `hooks/ponytail-subagent.js` | 94 | SubagentStart: injects into sub-agents. The `PONYTAIL_SUBAGENT_MATCHER` regex limits the scope (vm timeout 100ms) |
| `hooks/ponytail-band-import.js` | 274 | Imports past Claude Code sessions into the band ledger (the cost is the larger of the total Claude Code itself recorded and the price-table estimate) |
| `hooks/ponytail-statusline.{sh,ps1}` | 18/24 | Reads the shared flag and prints an ANSI 256-color badge |
| `hooks/{claude-codex,copilot,qoder,cursor}-hooks.json` | 41/21/26/17 | Each host's mapping from events to scripts (Qoder's is loaded directly by the plugin manifest; the Cursor one is a template that `scripts/cursor-hooks.js` merges in on install) |
| `hooks/claude-band.json` | 6 | An empty `hooks` + `modules: ["./band/register.tsx"]`. Mounts the band |

**Band (Claude Code mod, TypeScript)**: `hooks/band/register.tsx` (495), `metrics.ts` (311), `board.ts` (560), `types.d.ts` (34), `logo.ts` (3). See [[#4.3 Band and Board: the metrics layer in Claude Code]].

**Skills (6, they define the behavior)**

| Skill | Type | Purpose | Lines |
|---|---|---|--:|
| `ponytail` | **always-on mode** | The lazy mode itself: scope list + 6 steps + Never cut + levels | 52 |
| `ponytail-review` | one-shot | A full quality review at the diff level | 101 |
| `ponytail-audit` | one-shot | A whole-repo quality audit, at most 20 findings | 103 |
| `ponytail-debt` | one-shot | Collects `shortcut:` comments into a ledger with `git grep` (the marker word can be changed) | 44 |
| `ponytail-gain` | one-shot | A scoreboard of measured impact (includes the anti-hallucination boundary) | 52 |
| `ponytail-help` | one-shot | A quick-reference card (includes the band commands) | 76 |

The review and audit skills end with one sentence, "changes no code". The debt and gain skills have a separate `## Boundaries` section, which states only that they are read-only and one-shot.

**Commands (6 `.toml` files)**: `description` + `prompt` in the Gemini CLI format, which compress the skill rules into a single prompt string. Gemini CLI and Qwen Code discover them automatically, Antigravity CLI converts them into skills, and Grok Build also reuses `commands/`. OpenCode has its own separate set, `.opencode/command/*.md` (parsed by `ponytail-frontmatter.cjs`).

**Host adapters**

| File | Injection point |
|---|---|
| `.opencode/plugins/ponytail.mjs` | **One default export serves both APIs**. V2 reads `id` + `setup(ctx)`, and `ctx.session.hook('context')` **pushes a separate system part** every turn. The same function is also registered on the `compaction` hook, otherwise the compaction request would both lose the rules and miss the prompt cache. V1 calls `server()`, and `experimental.chat.system.transform` appends to the end of the last system segment every turn. `/ponytail default X` writes the config file. When a command runs, stale mention offsets are removed. The `index.js` next to it is a one-line re-export, because OpenCode 2 auto-loads only the `index.js` in a directory. Kilo Code reuses this plugin as is |
| `pi-extension/index.js` | `before_agent_start`: writes `systemPromptOptions.sections.ponytail` when it can (structured sections, so pi can keep the cache prefix when other extensions modify their own sections; when off, the section is deleted so that nothing is left behind). When OMP passes an array, it appends one item. Older pi falls back to string concatenation. Argument completion for `/ponytail`. Restores the session level on `session_tree`, `session_switch` and `session_branch`. Status bar emoji 🌿⚡🔥 |
| `__init__.py` (Hermes) | `pre_llm_call` + `pre_gateway_dispatch`. `pre_llm_call` scans the `api_content` of `conversation_history` in reverse for the most recent `PONYTAIL MODE ACTIVE — level: X` or `PONYTAIL MODE OFF`: if it matches the current level, nothing is injected, and it injects again only when the level has changed or the marker has been compacted away. The reason is that Hermes persists hook context into `api_content` for cache-stable replay, so injecting every turn would stack one more copy every turn |
| `.kimi-plugin/plugin.json` | `skills` + `systemPromptPath: ./AGENTS.md`, no hooks |
| `.claude-plugin/` `.codex-plugin/` `.devin-plugin/` `.github/plugin/` `.qoder-plugin/` `.grok-plugin/` `.agents/plugins/` `gemini-extension.json` `plugin.json` `plugin.yaml` | Each host's manifest and marketplace description. `.claude-plugin/plugin.json` also declares the band's `types` and `userConfig` |

**Scripts**: `check-rule-copies.js`, `check-versions.js` (run in CI), `build-openclaw-skills.js`, `publish-openclaw-skills.js`, `cursor-hooks.js` (installs and uninstalls the Cursor hooks, 145 lines), `uninstall.js` (92 lines; cleans up each host's flags (including OpenCode), the `ponytail-modes/` directory, the statusline nudge marker and the Cursor hooks entries, and deletes only statusline configuration that **belongs to ponytail itself**).

---

## Related

- Original repository: https://github.com/DietrichGebert/ponytail
- To try it quickly: in Claude Code, run `/plugin marketplace add DietrichGebert/ponytail` and then `/plugin install ponytail@ponytail`. For other agents, copy `AGENTS.md` (32 lines) into the project root (README, "Install" section)
- Full host install guide: `INSTALL.md` in the repo. Host portability matrix: `docs/agent-portability.md`
- Real before/after comparisons: `examples/` in the repo
