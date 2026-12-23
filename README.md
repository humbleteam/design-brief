<div align="center">

<h1>Design brief</h1>

**Turn a messy transcript, project doc, or pasted chat thread into a structured 5-bullet design brief - with a gap report for what's missing, for design teams and PMs kicking off new work.**

[![CI](https://img.shields.io/github/actions/workflow/status/humbleteam/design-brief/validate.yml?branch=main&style=for-the-badge&logo=github&label=CI)](https://github.com/humbleteam/design-brief/actions/workflows/validate.yml)
[![GitHub stars](https://img.shields.io/github/stars/humbleteam/design-brief?style=for-the-badge&logo=github&color=181717)](https://github.com/humbleteam/design-brief/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/humbleteam/design-brief?style=for-the-badge&color=339933)](https://github.com/humbleteam/design-brief/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/humbleteam/design-brief/blob/main/SKILL.md)

</div>

design-brief turns whatever a team has scattered around - a call transcript, project doc, pasted freetext, chat thread - into a structured design brief: Problem, Audience, Success metric, Must-haves, Constraints. Its gap report keeps it honest: when the input does not answer the problem or the audience, the skill lists what is missing and stops, rather than writing a plausible paragraph to fill the hole. When a brief already exists and the project pivots, the change folds into the right bullet and the full brief re-emits, so a two-word directive never wipes the rest of the document.

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Example output](#example-output)
- [How it works](#how-it-works)
- [How is this different from just asking the model?](#how-is-this-different-from-just-asking-the-model)
- [FAQ](#faq)
- [Related skills](#related-skills)
- [Who maintains this](#who-maintains-this)

## What it does

- Reads every source in the input - transcripts, docs, freetext, chat history - before asking a question, and never asks for a field already answered.
- Extracts a fixed 5-bullet brief: Problem, Audience, Success metric, Must-haves, Constraints.
- Refuses to build a brief on guesses: if Problem or Audience is absent from every source, it returns a gap report naming what is missing, then stops.
- Marks Success metric, Must-haves, or Constraints `(not stated - ...)` when the input does not cover them, instead of guessing - and `(none - removed on this edit)` when an edit empties a bullet the input had answered, which is a settled state rather than a question.
- Ships a bullet with what the input supports when that is short of its count range - two must-haves, one constraint - and marks the shortfall rather than padding it out with an invented one.
- Handles incremental edits ("now it's B2C", "add constraint: iOS only") by folding each change into the bullet it targets and re-emitting the brief, unchanged elsewhere - including a directive that changes two bullets at once.
- Surfaces conflicting sources ("the doc says B2B, the transcript says B2C") instead of silently picking one.

## Quick start

**Personal - available in every project:**

```bash
git clone https://github.com/humbleteam/design-brief ~/.claude/skills/design-brief
```

**Project-scoped - checked into one repo:**

```bash
git clone https://github.com/humbleteam/design-brief .claude/skills/design-brief
```

**Any other agent:** the skill is plain markdown in the Agent Skills format. Paste [`SKILL.md`](SKILL.md) into the system prompt of Cursor, Codex, or any LLM agent - no Claude-specific runtime required.

To verify: restart Claude Code and ask it to list its skills. Skills load from `~/.claude/skills/` (personal) and `.claude/skills/` (project) - `design-brief` should appear.

## Usage

- **"Turn this call transcript into a design brief."** (transcript pasted or attached) - reads it, extracts every bullet it can source, and gap-reports anything missing.
- **"Here's our project doc - what's missing from the brief?"** - runs the same extraction and returns the gap report if Problem or Audience is not covered.
- **"Update the brief - we're now targeting enterprise buyers, not solo users."** - an incremental edit: folds the pivot into Audience, leaves every other bullet untouched, and re-emits the brief.

## Example output

Example project and notes are invented for illustration.

Input pasted by the user:

```
Notes from kickoff call, July 8:
- Client is a mid-size trucking dispatch company, 40-80 trucks per client.
- Dispatchers currently juggle 3 different spreadsheets to assign loads -
  it's slow and error-prone, they miss delivery windows.
- Want something that cuts load-assignment time in half within the first
  month of use.
- Needs to work offline in the truck yard where wifi is spotty.
- Must integrate with their existing ELD (electronic logging device) system.
- No budget yet for a native mobile app - web only for v1.
- Should feel modern - the tool they use now looks like it was built in 2009.
```

Skill output:

```
## Design brief - Pathfinder (dispatch scheduling)

- **Problem:** Dispatchers assign loads across 3 disconnected spreadsheets,
  which is slow and causes missed delivery windows.
- **Audience:** Freight dispatchers at mid-size trucking companies running
  40-80 trucks.
- **Success metric:** Cut load-assignment time in half within the first
  month of use.
- **Must-haves:** Works offline in low-connectivity yard environments;
  integrates with the client's existing ELD system. (2 of 3-5 - what else is
  non-negotiable here?)
- **Constraints:** Web only for v1 - no budget for a native mobile app. (1 of
  2-4 - what else is enforceable here?)

_Source - Problem: kickoff call notes, July 8; Audience: kickoff call notes,
July 8; Success metric: kickoff call notes, July 8; Must-haves: kickoff call
notes, July 8; Constraints: kickoff call notes, July 8._

_Dropped as unenforceable - "should feel modern": what would make this
checkable? A product it should look current against, a design system to match,
or a specific visual quality someone other than the author can confirm._
```

Two must-haves and one constraint is what those notes support, so both bullets
ship short and say so. The counts are a target shape, not a gate: padding
Must-haves up to three means inventing a non-negotiable, and marking a bullet
that carries two real entries `(not stated - ...)` asks the client for something
they already gave.

The notes named a fourth thing the client wants, and "should feel modern" is not
enforceable: two people can disagree about whether it was delivered and neither
can point at anything. It gets dropped from the bullet, and it gets named under
the brief, because those are separate decisions. Dropping it silently would leave
the client with a Constraints bullet marked short and nothing saying their line
was read, so the natural thing for them to do is supply it again - and it would
be dropped again. The line hands the words back with the one question that can
turn them into a constraint.

A follow-up directive changing two bullets at once - the success metric and the
constraints:

```
Update the brief - the success metric is now 30% fewer missed delivery windows
in the first quarter, and add a constraint: WCAG 2.2 AA.
```

Both targets are clear, so both changes land. Problem, Audience, and Must-haves
come back byte-for-byte, and the footer moves only for the two bullets that
changed:

```
## Design brief - Pathfinder (dispatch scheduling)

- **Problem:** Dispatchers assign loads across 3 disconnected spreadsheets,
  which is slow and causes missed delivery windows.
- **Audience:** Freight dispatchers at mid-size trucking companies running
  40-80 trucks.
- **Success metric:** 30% fewer missed delivery windows in the first quarter.
- **Must-haves:** Works offline in low-connectivity yard environments;
  integrates with the client's existing ELD system. (2 of 3-5 - what else is
  non-negotiable here?)
- **Constraints:** Web only for v1 - no budget for a native mobile app;
  WCAG 2.2 AA.

_Source - Problem: kickoff call notes, July 8; Audience: kickoff call notes,
July 8; Success metric: update; Must-haves: kickoff call notes, July 8;
Constraints: kickoff call notes, July 8 + update._

_Dropped as unenforceable - "should feel modern": what would make this
checkable? A product it should look current against, a design system to match,
or a specific visual quality someone other than the author can confirm._
```

The new constraint takes that bullet to two, so its shortfall marker clears
itself. Must-haves still carries two, so its marker stays until the input
answers the question in it. The drop line stays too: the entry is still dropped
and still unanswered, and a line that disappears on the next edit would read as
the question having been resolved.

Answering it is the one thing that retires it. A later directive saying what
"should feel modern" meant - "match the information density of the Stripe
dashboard" - is not a new constraint but the reply that line asked for, so it
lands in Constraints and the line goes with it. Restated and still not checkable
("it should feel fresh"), it replaces the line rather than adding a second one
underneath: one line per dropped entry, not one per attempt at it.

A second update, this one removing rather than adding. Must-haves has carried two
entries and a shortfall marker since the first brief, and the directive takes both
out:

```
Second update - drop both must-haves. The ELD integration is out of scope for v1,
and we've decided offline can wait for v2.
```

```
## Design brief - Pathfinder (dispatch scheduling)

- **Problem:** Dispatchers assign loads across 3 disconnected spreadsheets,
  which is slow and causes missed delivery windows.
- **Audience:** Freight dispatchers at mid-size trucking companies running
  40-80 trucks.
- **Success metric:** 30% fewer missed delivery windows in the first quarter.
- **Must-haves:** (none - removed on this edit)
- **Constraints:** Web only for v1 - no budget for a native mobile app;
  WCAG 2.2 AA.

_Source - Problem: kickoff call notes, July 8; Audience: kickoff call notes,
July 8; Success metric: update; Must-haves: kickoff call notes, July 8 + second
update; Constraints: kickoff call notes, July 8 + update._

_Dropped as unenforceable - "should feel modern": what would make this
checkable? A product it should look current against, a design system to match,
or a specific visual quality someone other than the author can confirm._
```

Three things about that bullet, and each is a different reader's wrong guess.

It is not `(not stated - need 3-5 non-negotiable features or qualities)`. That
marker means no source ever answered the bullet, and the text after the dash says
what would satisfy it. Here a source did answer it, and this directive took the
answer out, so there is nothing to ask for: the question would be asking for the
two entries the client just removed. The marker on the line is the only thing a
later reader has to tell a bullet nobody has answered from one that was settled by
a removal.

It is not `(0 of 3-5 - ...)` either. The shortfall marker reports entries that fall
short of a range and sits after them, so it needs entries to follow; zero entries is
its own case with its own marker. The old `(2 of 3-5 - ...)` goes with the entries it
was counting rather than counting down to nothing.

And its source is not `not found`. A bullet that was never answered is sourced
`not found`; an emptied one keeps the source it had and appends the directive that
emptied it, because that is where its state came from. Problem, Audience, Success
metric, and Constraints come back byte-for-byte with their own sources untouched,
and the drop line rides along unanswered, as it did through the first update.

A different project shows the path that returns no brief at all. Input pasted by
the user, also invented for illustration:

```
Slack thread, Sept 3:
- Invoice approval takes about a week - approvals bounce around email and
  nobody can see where one is stuck.
- Goal: 90% of invoices approved within 2 days.
- Must plug into our existing SSO.
- Web only, and it has to ship before the Q1 close.
```

Skill output:

```
Missing to build a brief:
- Audience: not found in any source - who specifically will use this (role, rough size, key behavior)?
```

The thread names a process and never the people in it. The person who submits an
invoice, the approver it waits on, and the finance team chasing both would each
get a different product, so "approvers" is a guess the input does not support,
not an inference from it. Audience is one of the two bullets that block a brief,
so the skill stops here rather than shipping four bullets around a hole.

The report lists one line, not two. Problem is answered in the thread's first
line, and asking for it again is the mistake Step 2 exists to prevent. Nothing the
thread did answer is lost either: the reply that names the audience is read
together with the thread, and the brief that comes back carries the 2-day metric,
the SSO must-have and both constraints from the original, sourced to it.

## How it works

- **Read everything before asking anything.** Freetext, docs, transcripts, chat history - all read before a field is marked missing.
- **Two required bullets, three optional ones.** Problem and Audience block the brief if absent; the rest get a `(not stated - ...)` marker instead. An empty bullet says which kind of empty it is: `(not stated - ...)` when no source answered it and the text after the dash says what would, `(none - removed on this edit)` when a directive took the last entry out, where there is nothing left to ask for.
- **The gap report is one compact block, then a full stop.** No partial brief gets built on a guess - a missing Problem or Audience triggers one gap-report block, nothing else.
- **Audience and constraints need to be specific and checkable.** "Users" fails; "freelance expedition guides booking 5-20 trips a year" passes. An audience the input names only in part, such as a role with no size or behavior, still ships, with the missing parts marked inside the bullet rather than filled in. "Mobile-first, WCAG AA, no native app in v1" survives; "make it modern" gets dropped - and named under the brief, with the question that would turn it into a constraint, so the team can restate it instead of supplying it twice. That line rides every later edit until they answer it, and a checkable answer retires it into the bullet rather than sitting next to the constraint it just produced.
- **Every bullet carries a source, named one by one.** A footer names which input and section each bullet came from, and it keeps that shape even when a single document answered all five - the grouped form has no slot for a bullet that was never found, and the first edit re-sources one bullet and has to expand it again. A bullet whose origin the input never named - the usual case when a brief is pasted in without a footer and then edited - is marked `carried from the brief as given` rather than pinned on a guessed file name.
- **The counts are a target, not a gate.** 3-5 must-haves and 2-4 constraints describe the brief a full input produces. A bullet with fewer real entries than that ships anyway, marked `(2 of 3-5 - ...)`, because padding to the floor invents a non-negotiable and `(not stated - ...)` re-asks for what the input already gave. Above the ceiling nothing is cut either, and that holds on all three optional bullets rather than on Must-haves alone: nine stated must-haves all ship with a question about which are truly non-negotiable, six enforceable constraints all ship with a question about which are limits on the solution and which are features it has to have, and two stated success metrics both ship with a question about which single outcome the work is judged on.
- **An incremental edit touches the bullets the directive names, and no others.** Each change maps to its own bullet - one is the common case, two is ordinary - everything else stays byte-for-byte, and the full brief is re-emitted, never a reply that reads as if the rest got deleted. An edit that moves no bullet at all re-emits it too: the number of bullets that changed is not what decides whether the brief ships.
- **Conflicting sources get surfaced, not resolved silently.** A doc saying B2B against a transcript saying B2C gets named as a conflict, not silently picked.

## How is this different from just asking the model?

A bare "write a design brief from this" prompt tends to paraphrase the input into one paragraph and invent a success metric or constraint that sounds reasonable but was never stated. Asking for an update - "now it's B2C" - usually rebuilds the brief from that one sentence, erasing the Problem, Must-haves, and Constraints it never repeated. This skill pins the structure to 5 named bullets, refuses to fabricate the two required ones, and treats an edit as a patch to the bullets the directive names, not a rewrite of the document.

## FAQ

**What should a design brief include?**
5 bullets: Problem (the pain or business need), Audience (a role, size, and behavior - not just "users"), Success metric (one observable outcome), Must-haves (3-5 non-negotiable features), and Constraints (2-4 enforceable limits like platform, accessibility, or budget).

**How do I write a design brief from a meeting transcript?**
Paste or attach the transcript and ask for a brief. The skill reads it in full, extracts what it can source, and returns a gap report instead of a guess for anything the transcript never covers.

**How do I keep a design brief up to date?**
Give the skill a directive naming what changed ("now it's B2C", "add constraint: iOS only"). It folds the change into the correct bullet, leaves the rest untouched, and re-emits the full brief.

**Can I change two things in one update?**
Yes. "We're B2C now and drop the offline requirement" carries two clear changes, so both land - one in Audience, one in Must-haves - and the other three bullets come back untouched. A clarifying question is for a change whose target bullet is unclear, not for a directive that names two of them - and it arrives under the brief, never instead of it. An edit that applies nothing still re-emits all five bullets unchanged, because a question about which bullet to change is hard to answer once the bullets are off the screen.

**What if I only have two must-haves?**
The brief ships with two. The 3-5 range is the shape a complete input produces, not a quota the bullet has to fill: the bullet comes back as the two real entries plus `(2 of 3-5 - what else is non-negotiable here?)`. Padding it to three would mean inventing a non-negotiable feature, which is the one thing this skill will not do. The same holds the other way, except that the question moves out of the bullet. Nine stated must-haves all ship, and the question arrives as its own line under the source footer, next to any dropped entry and in the brief's bullet order:

```
_Above 3-5 must-haves - 9 stated: which of these are truly non-negotiable?_
```

That is a silent cut down to five avoided, not a list trimmed to fit. Each optional bullet has its own ceiling and its own form of that line, carrying that bullet's own question rather than the must-haves one - and the metric's ceiling is one, so a second metric is already over it:

```
_Above 2-4 constraints - 6 stated: which of these are limits on the solution, and which are features it has to have?_
_Above one success metric - 2 stated: which single outcome is the work judged on?_
```

A brief can carry up to three of these lines at once, one per optional bullet, in the brief's own bullet order. The count in each is read off the bullet as it ships, so a later edit that brings the bullet back inside its range retires the line.

**Why did my constraint disappear from the brief?**
Because someone other than its author could not check it. "Make it modern" has no test behind it, so it gets dropped from Constraints rather than rephrased into something that only sounds checkable. It does not disappear quietly: it ships on its own line under the brief, quoting your words as you wrote them and naming what would turn them into a constraint. That line is standing state, carried through every later edit until you answer it, and answering it is the only way the entry comes back - a checkable restatement ("match the information density of the Stripe dashboard") lands in Constraints and retires the line, while one that is still not checkable replaces the line instead of adding a second underneath it. Dropping is also the commonest reason the bullet ends up short of 2-4, and a bullet marked `(1 of 2-4 - ...)` is the correct outcome there, not a cue to put the wish back to reach the floor.

**What counts as a success metric?**
One observable, measurable outcome the work is judged on, such as "signup conversion" or "time to first dispatch". The skill sources it straight from your input and will not turn a vague ambition like "make onboarding better" into a number. If none is stated, the brief still ships with the bullet marked `(not stated - need one observable, measurable outcome)`.

**Can Claude write a design brief for me?**
Yes, from whatever unstructured input you already have - transcripts, docs, chat threads, freetext. It will not invent a problem or audience it cannot source; those two fields trigger a gap report.

**What if my brief is missing information?**
If Problem or Audience is missing, the skill stops and lists what is needed. If Success metric, Must-haves, or Constraints is missing, the brief still gets built with that bullet marked `(not stated - ...)`.

**What if I only know the user's role?**
The brief still ships. "For clinic receptionists" names a role and nothing else, so Audience comes back with that role and one marker inside the bullet for the missing parts: `(no size or segment stated - roughly how many, or which segment?; no defining behavior stated - what do they do or need that this product serves?)`. It is not a gap report, because the input did answer Audience in part, and asking for the role again would ask twice for something you already gave. The skill will not complete the bullet from what the product seems to imply either: a scheduling tool for receptionists does not turn into "receptionists who book 30 appointments a day". A bare "users" or "customers" is different. That is no audience at all, and it still stops the brief with a gap report. When a later update supplies the size or the behavior, it folds into the bullet and the marker goes.

**What if my input only says what to build?**
Then Problem is still missing, and the skill gap-reports it instead of writing one for you. "We need an admin dashboard" says what the team wants built, not what goes wrong without it. Working backwards from the solution to a pain ("managers can't see team status") would put a problem in the brief that nobody stated. The gap-report line quotes your words rather than saying `not found in any source`, so you can see they were read: `- Problem: the input names a solution ("an admin dashboard") but not the pain it solves - what goes wrong today without it?` Any other missing required field gets its own line in the same report. Once the input states the pain as well, Problem is answered: in "support can't see order status, so we need a dashboard", the missing order status is the Problem, and the dashboard becomes a must-have only if you say it has to be a dashboard.

## Related skills

Part of a 10-skill open-source kit for design teams by Humbleteam.

- [design-review](https://github.com/humbleteam/design-review) - structured UX critique with a 0-4 score, Before/After/Why fixes, and a citation for every claim.
- [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) - three distinct layout hypotheses as ASCII wireframes before any hi-fi work.
- [html-mockup](https://github.com/humbleteam/html-mockup) - census-first HTML mockups that match a reference screenshot: exact palette, item counts, component states.
- [extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) - pull palette, type, spacing, radii, and shadows from a URL or screenshot into CSS variables and JSON.
- [audit-design-tokens](https://github.com/humbleteam/audit-design-tokens) - find token drift in a codebase: raw hex values, off-scale spacing, near-duplicate colors.
- [design-qa](https://github.com/humbleteam/design-qa) - a pre-ship design QA gate: states, contrast, touch targets, breakpoints, keyboard paths.
- [design-handoff](https://github.com/humbleteam/design-handoff) - turn a finished mockup into a dev-ready spec: tokens, states, accessibility annotations, open questions.
- [accessibility-audit](https://github.com/humbleteam/accessibility-audit) - WCAG 2.2-grounded accessibility review with success-criterion citations and severity levels.
- [ux-writing](https://github.com/humbleteam/ux-writing) - interface copy that reads human: plain-verb microcopy rules and an AI-tell strip pass.

## Who maintains this

[Humbleteam](https://humbleteam.com/) is a digital product design and AI-engineering studio: founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products for startups and enterprises in fintech, healthtech, sports, and AI, and we build AI infrastructure for design teams - agents, workflows, and skills like this one.

This skill is distilled from the internal playbooks we run on client work: the same checklists behind the case studies at [humbleteam.com/work](https://humbleteam.com/work), for clients like Tinder and Acronis.

- The full 10-skill kit: [Related skills](#related-skills) above, or all repos at [github.com/humbleteam](https://github.com/humbleteam)
- What we do with AI for design teams: [humbleteam.com/ai](https://humbleteam.com/ai)
- Design and AI writing: [humbleteam.com/blog](https://humbleteam.com/blog)
- LinkedIn: [linkedin.com/company/humbleteam](https://www.linkedin.com/company/humbleteam/)
- Talk to us: [hi@humbleteam.com](mailto:hi@humbleteam.com)

Issues and PRs welcome.

MIT - see [LICENSE](LICENSE).
