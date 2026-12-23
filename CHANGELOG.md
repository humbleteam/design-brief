# Changelog

## [1.21.0] - 2026-12-23

- README FAQ answers "What if my input only says what to build?": a solution with no pain ("we need an admin dashboard") leaves Problem gap-reported, never inferred from the solution; the gap-report line quotes the solution instead of `not found in any source`; other missing required fields get their own lines; with the pain stated too, the pain is Problem and the solution is a must-have only if the input says it has to be that one. README form of the 1.20.0 Step 4 rule. No rule or output changed.

## [1.20.0] - 2026-12-18

- Step 4 rule and edge case for an input that names a solution but no problem ("we need an admin dashboard"): Problem is still gap-reported, never inferred from the solution, and the gap-report bullet quotes the solution instead of saying `not found in any source`, so the user can see their line was read. An input that states both keeps the pain as Problem; the solution reaches Must-haves only if the input says it has to be that solution.

## [1.19.0] - 2026-12-13

- README FAQ answers "What if I only know the user's role?": a role with no size or behavior ships the brief with one missing-part marker inside the Audience bullet, not a gap report and not a size or behavior filled in from the product; a bare "users" or "customers" still gap-reports; a later update that supplies the missing part folds it in and retires the marker. README form of the 1.18.0 Step 3 rule. No rule or output changed.

## [1.18.0] - 2026-12-08

- New Step 3 rule for a partly stated Audience. Audience has three parts - role, rough size or segment, defining behavior - and no count range, so the shortfall marker never reached it. An input like "for clinic receptionists" gives a role and nothing else, which left a gap report (asking again for a role the input gave, against Step 2) or a full bullet (inventing a size and a behavior). It now ships with what the input gave and one marker inside the bullet naming the missing parts, `(no size or segment stated - roughly how many, or which segment?)` and its behavior twin. A bare "users" or "customers" is still no audience and still gap-reports. Matching lines in Step 5, the edge-case table, the rules list and the README How it works bullet.

## [1.17.0] - 2026-12-03

- README worked example for the gap report: a Slack thread that states a problem, a metric, a must-have and two constraints but no audience returns one `Missing to build a brief:` line for Audience and no brief, and the reply is read together with the thread so nothing it answered is asked for again. No rule or output changed.

## [1.16.0] - 2026-11-28

- SKILL.md edge case for non-English or mixed-language input: brief in the request's language, source quotes kept in the original, no loosened translation of metrics, names or limits.

## [1.15.0] - 2026-11-23

- README FAQ answers "What counts as a success metric?": one observable, measurable outcome, sourced from the input, never inferred from a vague ambition, and gap-marked when absent. No rule or output changed.

## [1.14.0] - 2026-11-10

- The README FAQ quoted one of the three ceiling lines verbatim and left the other two in prose. "What if I only have two must-haves?" shows `_Above 3-5 must-haves - 9 stated: ..._` in a block, and then said only that constraints above 4 and a second success metric each get their own form of that line. A reader who went over on one of those two bullets had the fact that a line exists and not the line, so the only place to read its wording was the Step 5 format block in `SKILL.md`.
- Both forms are now quoted in the FAQ as `SKILL.md` states them, with a count filled in: `_Above 2-4 constraints - 6 stated: ..._` and `_Above one success metric - 2 stated: ..._`. The metric's ceiling is one, so the answer names a second metric as already over it rather than leaving the reader to infer the threshold from a range it does not have.
- The answer also says what the three lines do together, which the must-haves-only version could not: a brief carries up to three of them at once, one per optional bullet, in the brief's own bullet order, and the count in each is read off the bullet as it ships, so an edit that brings a bullet back inside its range retires its line. That is 6.10 stated from the reader's side, not a new rule.
- No rule changed and no output changed. `SKILL.md` already carried all three forms, so nothing this skill produced was ever wrong - the gap was that the README made one of the three cheap to find and the other two expensive. Carried over from 10-27 and 11-05, where it was logged as seen and not taken twice.

## [1.13.0] - 2026-11-05

- Step 5 says both lines under the footer are "carried forward with the bullets, under the rules in Step 6", and Step 6 had a rule for one of them. Every standing-state rule in the skill - 6.9, the four edge-case rows on restatements, the closing rule - is written for the drop line. Nothing anywhere said what an edit does to a ceiling line.
- The ceiling line is the one that goes stale rather than merely persisting, because its text carries a count. A brief with nine must-haves carries `_Above 3-5 must-haves - 9 stated: which of these are truly non-negotiable?_`. The directive "keep these five, drop the rest" is the answer to that question: 6.7 handles the removal and five is inside 3-5, so no shortfall marker, 6.9 does not reach it, and Step 5's "carried forward" was the only instruction that did. The brief re-emitted the question under a bullet holding five, with a count of nine. That is the asking-twice failure Step 2 exists to prevent, reached from the carrying side.
- New rule 6.10. `<n>` is read off the bullet as the edit re-emits it and never carried from the line the brief arrived with, so nine cut to seven re-emits as `7 stated` and nine cut to five retires the line. An edit that pushes a bullet over its ceiling grows the line, which 6.8 already covers by running Step 3's rules on an added entry. The metric's ceiling is one, so two metrics reduced to one retires its line and leaves the bullet defined again. The old item 10, re-emit the full brief, is now 11; nothing referenced it by number.
- The two lines are no longer described as behaving alike. A drop line quotes something the brief no longer holds, which is why 9 forbids reconstructing one from a bullet that looks short. A ceiling line only counts what the bullet still shows, so a pasted brief with a bullet over its ceiling and no line gets one generated - the asymmetry is the reason, not an exception to it.
- Three edge-case rows and a closing rule carry the same rule, so Step 5, Step 6 and the edge-case table state it in one form.
- Seen and not taken, carried over from 10-27 and now deferred twice: the README FAQ quotes the must-haves ceiling line verbatim and names the constraints and success-metric forms in prose only, so a reader who went over on one of those two has to build the line from the Step 5 format block. SKILL.md carries all three forms, so no output is wrong today.

## [1.12.0] - 2026-10-27

- 1.7.0 gave the over-the-ceiling question a slot in the Step 5 format and 1.11.0 split it into one form per optional bullet, so the line has been specified for three releases and rendered in no example. The README's three worked briefs all run on one input that states two must-haves and one constraint, so every marker visible there is a shortfall marker.
- That is the 1.8.0 finding one line along: a form that exists in the format block and in no example. The reader who needs this one is the reader whose input went over the range, and the brief in front of them has nothing to compare against.
- The FAQ answer on short bullets already described the ceiling case in prose and quoted the shortfall marker verbatim, which is what made the omission easy to miss. It now quotes the ceiling line too, with the count filled in, and says where the line goes: under the source footer, beside any dropped entry, in the brief's bullet order, rather than inside the bullet like the marker directly above it in the same answer.
- The answer also names that constraints above 4 and a second success metric carry their own forms, so a reader who went over on one of those does not copy the must-haves wording into a bullet whose question is a different one. No count, marker, rule or output format changed.

## [1.11.0] - 2026-10-22

- 1.7.0 gave the over-the-ceiling question a slot in the Step 5 format, and the slot had one form: `_Above 3-5 must-haves - <n> stated: which of these are truly non-negotiable?_`. The rule it implements covers three bullets. Step 3's count section names the ranges of all three optional bullets - one metric, 3-5 must-haves, 2-4 constraints - and its over-the-range case applies to any of them.
- So a brief carrying six enforceable constraints, or two stated success metrics, reached a rule the format could not write. Step 5 already said one line per bullet over its ceiling, and the only line on offer was the must-haves one, which made three wrong outcomes reachable: writing `Above 3-5 must-haves` about Constraints, asking whether a constraint is "non-negotiable" when every entry in that bullet passed the enforceability test instead, or cutting to four - the one move the rules forbid outright.
- The asymmetry was on one side of the range only, which is what hid it. The shortfall marker has carried a per-bullet question since it was written: `(2 of 3-5 - what else is non-negotiable here?)` on Must-haves and `(1 of 2-4 - what else is enforceable here?)` on Constraints, both in the README example. The skill had already decided these bullets raise different questions, and then offered one ceiling line for all of them.
- The ceiling line now has one form per optional bullet, and each question comes from that bullet's own test. Must-haves, above 5: which are truly non-negotiable. Constraints, above 4: which are limits on the solution and which are features it has to have - Step 6.2 already routes a non-negotiable feature to Must-haves, so the answer usually moves entries rather than deleting them. Success metric, above 1: which single outcome the work is judged on, this being the one bullet whose own definition sets its ceiling, so two metrics leave it undefined rather than long.
- Step 3's over-the-range case carries the three questions, Step 5 says the lines ship in the brief's own bullet order and that a brief can carry up to three of them, the both-modes rule says every optional bullet has a ceiling, and the README's counts bullet stops describing the over side as a must-haves case.
- Two new edge-case rows, for Constraints above its ceiling and for two or more stated success metrics; the existing row now names Must-haves rather than reading as the only bullet with a ceiling.
- No count, marker or footer rule changed. The ranges are the same, nothing is cut to fit a ceiling, and the shortfall and empty-bullet markers are untouched.

## [1.10.0] - 2026-10-17

- The drop line has been the skill's answer to an unenforceable constraint since 1.5.0, and 1.6.0 gave it a full lifecycle on the edit path: it is standing state, a checkable restatement retires it into the bullet, one that is still unenforceable replaces it rather than adding a second. The FAQ answered none of it. Its only occurrence of the word was "drop the offline requirement", an example directive in the two-changes answer, which is a removal the user asked for and not a drop the skill decided on.
- That left the behaviour documented in three places a reader arrives at after deciding to read the file - one How-it-works bullet, the worked example, and the skill's own rules - and absent from the one section written for the question a reader arrives with. "What it does" does not carry it either, so nothing above the fold names it at all. The question is not an abstract one: a line the team wrote is missing from the bullet they expect it in, and the FAQ is where they look first.
- New FAQ entry on why a constraint disappears. It names the test the entry failed, says the drop is not silent and where the line ships, and gives the one route back in: answering the line retires it into Constraints, and a restatement that is still not checkable replaces the line rather than stacking a second underneath.
- It also closes the loop with the entry above it, on two must-haves. Dropping is the commonest reason a bullet lands under its range, so the shortfall marker a reader meets there and the drop line now point at each other instead of reading as two unrelated states.
- No rule changed. Step 3's drop rules, Step 6.9's lifecycle, the edge-case rows and the Step 5 format are untouched, and every line of the answer is what they already require.

## [1.9.0] - 2026-10-10

- Step 6.3's unclear-target branch never said whether the brief comes back with the clarifying question, and it is the branch a single ambiguous directive lands on. Four other surfaces say an edit re-emits: the branch one line below it, which applies the clear parts and re-emits before asking about the unclear one; 6.10; the both-modes rule; and the edge case for a directive whose only change gets dropped, where the brief re-emits byte-for-byte and the line under it is the whole answer.
- Silence next to a sibling that says it reads as deliberate, which is the worst form of the gap: a reader lands on the third branch, sees the fourth spell out a re-emit, and concludes the difference is the rule.
- The branch now re-emits byte-for-byte and then asks. The reason is the one 8 already established - no bullet changed - and the brief is state the user holds, so a bare question replaces it with nothing while asking them to look at bullets they can no longer see.
- The matching edge-case row carries the same, so the two surfaces a reader can reach agree, and the both-modes rule now names the zero-change case outright: an edit whose every added entry was dropped, or whose target was too unclear to apply, still re-emits all five. The count of bullets that moved is never what decides whether the brief ships.
- No marker, format or count rule changed. Step 3's cases, Step 5's format and 6.7 are untouched.

## [1.8.0] - 2026-10-05

- `(none - removed on this edit)` has been mandated since 1.3.0, step 6.7, and 1.7.0 gave it a slot in the Step 5 output format and spelled out how its footer differs from `(not stated - ...)`. The README rendered it nowhere. Its only two appearances there were prose, in a What-it-does bullet and a How-it-works bullet, so the marker a reader copies existed in the format and in no example.
- The footer half of the rule had never been shown at all, and it is the half a reader is most likely to get wrong: an emptied bullet keeps the source it had and appends the directive that emptied it, where the obvious move is `not found`.
- The worked example gains a second update on the same running brief, a directive that removes the last entries in Must-haves. Every other bullet comes back byte-for-byte with its own source untouched, and the drop line rides along unanswered, as it did through the first update.
- Must-haves is the bullet the example empties because it is the one carrying a shortfall marker, which makes a second question visible: what replaces `(2 of 3-5 - ...)` when the entries go. Not `(0 of 3-5 - ...)` - the shortfall marker reports entries falling short of a range and sits after them, so it needs entries to follow, and zero entries is its own case in Step 3 with its own marker.
- The three wrong guesses are named one at a time under the block: why the bullet is not `(not stated - ...)`, why it is not a shortfall counting down to zero, and why its source is not `not found`.
- No rule changed. Step 3's count cases, Step 5's format, and Step 6.7 are untouched, and every line of the new block is what they already require.

## [1.7.0] - 2026-09-26

- `(none - removed on this edit)` was a bullet state with no slot in the shape a reader copies. Step 6.7 has mandated it since 1.3.0 for a bullet an edit empties, and Step 5's output format offered one empty-bullet form: `(not stated - ...)`, the marker 6.7 names in the same sentence as the wrong answer for that case.
- So the template handed a reader following it two moves, and 6.7 forbids one of them. The other is to improvise a marker Step 5 never showed, which is how a format stops being one.
- Step 5 now carries both forms on all three optional bullets, and says which state picks which. `(not stated - ...)` means no source answered the bullet, and the text after the dash says what would. `(none - removed on this edit)` means a source did answer it and this edit's directive took the last entry out, so there is nothing to ask for.
- Said what the marker is for: it is the only thing that tells the next reader which of the two happened. An emptied bullet written `(not stated - ...)` reads as a bullet nobody has answered yet, which is the re-asking Step 2 exists to prevent.
- Named the footers, which differ for the same reason. A bullet that was never answered is sourced `not found`; an emptied one keeps the source it had plus the directive that emptied it, because that is where its state came from.
- Step 3's "zero entries" bullet now names 6.7 as the one rule the edit path overrides, rather than sending an emptied bullet to `(not stated - ...)` and leaving 6.7 to contradict it two steps later. The README's marker list carries the second form too, in "What it does" and in "How it works".

## [1.6.0] - 2026-09-21

- The drop line 1.5.0 shipped had no lifecycle on the incremental-edit path. The line exists to solicit a reply - it hands the user their own words back and asks what would make them checkable, and the skill calls it the one route by which a wish can legitimately return as a constraint - and Step 6 had no rule for receiving that reply.
- What the reply got instead. A directive saying what "make it modern" meant - "match the information density of the Stripe dashboard" - routes to Constraints by Step 6.2, passes Step 3's rules, and lands in the bullet. Nothing retired the line it answered, and the README said drop lines survive an edit, so the brief came back carrying the constraint and, underneath it, a question asking for that same constraint. That is the asking-twice failure Step 2 exists to prevent, reached from a third direction.
- A restatement that was still unenforceable was worse: Step 6.8 dropped it and shipped a second drop line, so one unresolved wish came back as two lines quoting two different wordings, reading as two separate things the team owed.
- Step 6 gained the rule. Drop lines on the existing brief are carried forward unchanged, the way an untouched bullet is, unless this directive answers one. A checkable restatement is not a new entry: it lands in the bullet it was dropped from, sourced to the directive, and retires its line. One that is still unenforceable replaces that entry's line rather than adding another - one line per entry, not one per attempt.
- Named how a restatement is told from a new entry, since both arrive as ordinary directives: either the directive names or quotes the dropped wording, or the entry it produces is the same requirement made checkable. Neither signal present, it is a new entry and the standing line stays.
- A brief pasted with no drop lines has none to carry, and none get reconstructed from a bullet that looks short. What an earlier round dropped is not recoverable from what survived, and an invented drop line names a wish the user never wrote - the same rule that stops Step 6.6 filling an empty footer with a guessed file name.
- Step 3 now says the line is standing state rather than a note on the run that produced it, and Step 5's format says the two lines under the footer are carried forward on an edit. Four new edge cases, the rule in "Rules that hold in every mode", and the README's worked follow-up edit now shows what retires the line as well as what leaves it standing.

## [1.5.0] - 2026-09-15

- A dropped constraint left no trace in the output. Step 3 requires dropping anything unenforceable, and 1.4.0 named that as the commonest way Constraints lands under its floor - so the brief comes back with `(1 of 2-4 - what else is enforceable here?)` and no sign anywhere that "make it modern" was read at all. The only fact the team gets is that the bullet is short. The rational answer to a short bullet is to supply what is missing, the thing they supply is the line they already gave, and it gets dropped again. Step 2 exists to stop this skill asking twice for what the input carried; an invisible drop does the same damage from the other end. The README made it worse by advertising the behavior - `"make it modern" gets dropped` - as something the user would see.
- A dropped entry now ships as its own line under the brief, after the source footer: the entry quoted as the input stated it, plus what would make it checkable. Paraphrasing the entry is not allowed - it hides which words were the problem, and handing those words back is the point. The line blocks nothing and is not a gap report: it is the one route by which a wish can legitimately return as a constraint.
- Step 5's output format gained that line and, next to it, the over-the-ceiling question. 1.4.0 told you to ask under the brief which of nine must-haves are truly non-negotiable and never gave the format anywhere to put it - the same hole as the silent drop, one bullet along. Both lines are present only when they apply, never shipped empty, and neither blocks the brief.
- Step 6 gained the add-directive rule: an added entry runs Step 3's rules before it lands, and an added constraint that fails them is dropped with the drop line under the re-emitted brief. Without it the brief returns byte-for-byte identical to the one the user pasted with nothing saying their directive was read, which is the failure Step 6's closing paragraph names, reached from the other side and harder to spot - here the skill did the right thing and said nothing about it. An added audience that is only "users", or a success metric that is an ambition rather than an observable outcome, goes to the clarifying question rather than into the bullet.
- Rewrote the README's worked example against notes that carry an unenforceable line, so the drop and its question are visible in both the fresh brief and the follow-up edit. The drop line survives the edit: the entry is still dropped and still unanswered, and a line that vanished on the next edit would read as the question having been settled.
- New edge cases for a directive that adds an unenforceable constraint and for a directive whose only change is one the rules drop, plus the drop requirement added to the constraint rule in "Rules that hold in every mode".

## [1.4.0] - 2026-09-10

- Fixed the count ranges on the three optional bullets, which were written as requirements and had no state for a bullet that is stated but short. Step 3 asks for 3-5 must-haves and 2-4 constraints, and a real input rarely lands inside either range: the README's own worked example ships two must-haves and one constraint, under both floors, with no rule permitting it. The three moves available were all illegal - pad the bullet to the floor, which invents a non-negotiable and breaks the skill's first rule; mark it `(not stated - ...)`, which is false when two entries are stated and re-asks for what the input already gave; or ship short and silent, which is what the example did.
- The counts are now defined as the shape to aim for, not a gate. A bullet is stated once the input supports one real entry, and it ships with what the input supports plus a shortfall marker inside the bullet: `(2 of 3-5 - what else is non-negotiable here?)`. `(not stated - ...)` is now the zero-entry marker only, and Problem and Audience are still the only two bullets that can block a brief.
- Above the ceiling nothing is cut. Nine stated must-haves all ship, with one question under the brief about which are truly non-negotiable, because trimming to five drops information the team gave and the input never says which four matter least.
- Named the case that manufactures the shortfall: Step 3 requires dropping unenforceable constraints, so a brief that starts with three and drops two ends at one. That is a correct outcome recorded as a shortfall, not a reason to put "make it modern" back.
- Step 6 covers removal directives with the same rule, and a bullet a directive empties completely is marked `(none - removed on this edit)` rather than `(not stated - ...)`, which would ask the user for what they just removed.
- Fixed the README example, which was the one place the unmarked short bullet appeared, and it now shows the marker clearing itself when the follow-up edit takes Constraints to two. New FAQ answer on a brief with only two must-haves, four new edge cases, and a rule in "Rules that hold in every mode".

## [1.3.0] - 2026-09-05

- Fixed the source footer, which shipped in two different shapes without a rule saying which one applies when. Step 5's template names all five bullets one by one (`Problem: <x>; Audience: <x>; ...`) and the edge cases say provenance is per bullet, not per brief, but the README's fresh-brief example collapsed all five onto one shared source (`Problem, Audience, Success metric, Must-haves, Constraints: kickoff call notes, July 8`) while the incremental-edit example two blocks below used the per-bullet form. A reader had to work out which shape they were looking at before they could tell where a bullet came from, and nothing said whether the short form was a permitted compression or a mistake.
- One shape, always: the footer names all five bullets separately, including when a single input answered every one of them. Grouping is defensible only on the day it is written - it has nowhere to put `not found` for a bullet that gap-marked, and the first incremental edit re-sources one bullet and has to expand the line anyway.
- New edge case for a brief whose five bullets all trace back to the same single input, and the rule in "Rules that hold in every mode" now says the footer names every bullet separately rather than only that it is not optional.
- Fixed the README's fresh-brief example, which was the one place the grouped form appeared.

## [1.2.0] - 2026-08-15

- Fixed the incremental-edit path for a directive that changes more than one bullet. Step 6 said to identify "which single bullet the directive changes" and to keep every other bullet byte-for-byte, and the only escape hatch in the edge cases covered an ambiguous directive - one change with an unclear target. A compound directive like "we're B2C now and drop the offline requirement" is the opposite case: two clear targets, nothing ambiguous. It had no legal move. Applying one change and dropping the other silently destroys a fact the user had just given, which is the failure mode Step 6 exists to prevent, and routing it to the clarifying question is worse, because the user can only answer with one bullet and the other change disappears anyway.
- Step 6 now splits a directive into its separate changes and routes on how many bullets they target, first match wins: one clear target, two or more clear targets, one unclear target, or a mix of clear and unclear.
- A mixed directive applies its clear changes and asks about the unclear part alone, naming what was already applied, so a clarifying question never sends understood changes back to the user.
- "Every other bullet stays byte-for-byte" is now measured against the whole directive rather than against the first change found in it, and the source footer updates for each changed bullet.
- New edge cases for a compound directive and for a compound directive with one unclear part, plus a worked two-bullet edit in the README, which showed a fresh brief only while naming incremental edits in its third usage line.

## [1.1.0] - 2026-08-10

- Resolved a deadlock on the most common incremental-edit path. A brief pasted in without a source footer, plus a directive like "now it's B2C", left the skill with two illegal moves and no legal one: the output format and the rules both demand a footer naming an input per bullet, and four of the five bullets had no stated origin anywhere in the input - so it either dropped the footer or invented a document name.
- Untouched bullets in that case are now sourced `carried from the brief as given`, and the changed bullet is sourced to the directive. A brief this skill produced earlier in the conversation carries its existing source names forward unchanged.
- The footer rule now states the honest marker as a legal value, and states plainly that an invented document name is the worse answer - it sends the next reader looking for a file that does not exist.
- New edge cases: a pasted brief with no footer, and a pasted brief whose footer covers only some bullets. Provenance is tracked per bullet, not per brief.

## [1.0.0] - 2026-07-12

- Initial release: fresh-brief extraction (freetext, transcripts, attached docs in - a 5-bullet Problem/Audience/Success metric/Must-haves/Constraints brief out) and a gap report for the two required fields when they are genuinely absent.
- Added the incremental-edit path: a directive folds into the one bullet it changes, every other bullet re-emits byte-for-byte, and the full brief always comes back complete.
- Documented edge cases: conflicting sources, multiple projects in one input, long documents needing section-level citation, and ambiguous directives.
