# What we learned, by date

The short version of every lesson added to this blueprint, newest first, so you can see what changed since you
last looked. Each line points to where the full rule lives. They come from building a real production site with
an AI engineer, and most of them came from something going wrong.

## 2027-01-02

- **A decision written elsewhere still freezes the row it was about.** A request answered on the asker's own record is decided too: its author's update is refused on every door, and the field naming who decides is server-set and never moved. [mistake 169](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2027-01-01

- **A decision freezes the row it was about.** Once someone approved, returned or signed a row, its author's update is refused on every door, the API included; a change is a new row that waits again, with a test per content field. [mistake 168](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-31

- **A check made on create is made again on update, for every kind of field.** Read each create handler beside its update handler; every field the create checks is checked again when an update changes it, through one shared helper, with a test that the update is refused. [mistake 167](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-30

- **Fixing one field of a serializer means reading all its writable fields.** List every writable foreign key, let the server set the ones that route a row, check the ones that point at another row in the writer's scope on create and update, and test each. [mistake 166](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-28

- **A jump to a section lands below the sticky menu, on a phone too.** Give the target `scroll-margin-top` as tall as the menu on the narrowest phone, test the landing on a fresh page, and never judge it from a shot taken after a full-page capture. [mistake 165](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A new item on a shared list is checked for every kind of person who sees it.** Search the tests for counts of the list, check each link on the new item for the person who cannot use it yet, and let headings with typed names wrap. [mistake 164](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A migration that renames list rows renames the test world too.** Search the tests for the old name and every name the new one would match, run the whole app's tests, and give test worlds invented names near no real entry. [mistake 163](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-27

- **A thing named in two places is named from one list.** The typed form offers the list, the save matches a typed name to the list's name, and a report grouped by a name is tested with two spellings of one item. [mistake 162](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **One label, one destination.** On one screen the same words always lead to the same place, and a filter's reset says "clear the filter", never the name of another page. [mistake 161](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **An editable value shown on many screens has one reader.** One function reads it, its fallback reaches the next real value before an email or an id, the test of the edit opens every list that shows it, and those pages are never stored. [mistake 160](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A finish button leaves a finished state on the item's own page.** A plain form, back to the same item, which then says it is done (or what is missing) every time it is opened, and lists tick by the same rule as the reports. [mistake 159](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-25

- **Every throttle the visitor can key gets the site-wide lock.** A cap on mails, paid calls or public writes whose every key the visitor chooses (the forwarded address, the address mailed) also keeps one count for the whole site; when you fix one counter, check them all. [mistake 158](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-24

- **A cap on guesses is keyed on something the guesser cannot rewrite.** The first `X-Forwarded-For` entry is the visitor's to write, so a cap on a typed secret also keeps one count for the whole site, with a test that changes the header on every guess. [mistake 157](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-23

- **A secret is hidden from the change log too.** A secret field goes into every log and snapshot as a fingerprint, never its value, with a test that reads the log; a flex basis inside a column flex box sets height, so a field and its button get a row of their own. [mistake 156](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-22

- **"Blocked" is not "nothing to do".** A tool stopped by a conflict says so instead of "nothing to ship", and history is trimmed by time, never by list position, so a just-finished record can still be read. [mistake 155](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-21

- **A job that keeps things alive is kept alive itself.** Scheduled jobs keep saved definitions and a watchdog restores a missing one; an alert repeated for a day unanswered is a failed channel, so change the channel. [mistake 154](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A new count of something already counted uses the same definition.** Call the function of the screen that already shows that number, count "finished" as the person's own page does, and test that both give the same number. [mistake 153](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Closing a model closes every door that looks it up.** When a model is hidden from a role, every lookup by slug or id and every row that links to it asks the same check as the model's own page, with a test per door. [mistake 152](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-20

- **An app records its own dated activity from the first sprint.** A small event table (who, what kind, which object, when; never content) and one staff screen over a period against the period before; logs expire and are not the record. [mistake 151](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A long job runs under a limit longer than the job.** A background command's time limit is set above the job's longest wait; a job started too short is stopped only before its point of no return, then run again. [mistake 150](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Check the commit before you ship the branch.** A multi-line commit message goes through a file, a push runs only after its commit succeeded, and a branch's tip is checked to be the new commit before it is published. [mistake 149](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A green test run says how many tests ran.** A gate passes on "N passed" with N above zero and nothing failed, never on the exit code alone; run commands with file patterns from a shell that expands them. [mistake 148](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Owning a row is not owning every field.** A flag someone else decides (hidden, approved, a status) is guarded by role on create and update, even on a row the person owns; closing the read side of a flag means checking its write side too. [mistake 147](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-19

- **A row filter is not a field filter.** A credential field (an invitation token, a reset code) is write-only in every API for every role; hidden rows leave the public API too; every upload has a size cap. [mistake 146](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-18

- **A bot that ships runs every gate a person would.** Screenshots, a review of its own diff and a post-mortem when something was learned, plus a daily security sweep by a separate run; check the prompts whenever the methodology gains a gate. [mistake 145](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-14

- **A bot that writes in a right-to-left language sends HTML.** Every mail gets an HTML body with dir="rtl" plus the plain text as fallback; the prompt shows the shape and the owner gets one test mail. [mistake 144](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Model the recurrence, not the occasion.** When an app runs things that happen more than once, the data model groups them into a series and says how the next one starts as a copy of the last. [mistake 143](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-13

- **When a field gains a new kind of value, check every reader.** Search every place that reads it and test each with the new kind. [mistake 142](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Test an agent's tools on its main source; every part you need is tracked.** Read one source file with the agent's own tools first, give it a narrow tool for a format it cannot read, and keep "could not read" apart from "not published". [mistake 141](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Ask a source at the breakdown it publishes.** Open the main source before designing an agent's harvest; ask at its level, finer parts as children of a total it gives. [mistake 140](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Prove a data pipeline on one domain before running it wide.** One domain end to end on real data, 80% at each level plus "other", parts checked against the whole, a stop after every step. [mistake 139](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-11

- **A pipeline is done when its output reaches the user's page.** After the first real run, follow one item from source to screen; check the end result daily, not only each stage's counters. [mistake 138](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A field that has always been empty is a contract.** Before filling it, list every reader and what it assumes; prefer extra rows over changing what existing rows mean. [mistake 137](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Before adding a model, read what the approved data model says about it.** Search the data model document for its name, and name the section in the backlog item. [mistake 136](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Size an AI agent's research task by its source, not by its cells.** One task reads a whole table for every subject it covers, saves as it goes, and the limits come from the first real night. [mistake 135](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-10

- **A pipeline whose producer is an AI agent is ready only after one real run.** Run one real task end to end, and keep what the agent wrote as a test fixture. [mistake 134](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A table with a year column is summed one year at a time.** Pick one year per subject before adding up, and test with two years for one subject. [mistake 133](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **New data is not done until the code that reads it uses it.** Read the consumer, and test that the import's own output moves its result. [mistake 132](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Do a setup step the way the project already did it, before asking.** Find the earlier app that set up the same token, variable or job and repeat its method; ask only for real decisions. [mistake 131](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Before code depends on another program's output, see that output once, for real.** One tiny real call per outcome, then make the test fakes match it; the prompt goes on standard input. [mistake 130](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-09

- **The action an admin comes for sits on the page they land on.** A working feature one click deep reads as a missing feature. [mistake 129](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-06

- **Test a learning activity from the printed output, and check every hint against the real data.** Solve it as a learner would from the final pages, not from the generator; give the English term next to each technical term. [mistake 128](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Every piece present is not the whole right.** The check that closes a run compares a property of the whole with the input's (running time, a sum, a count); pieces joined without re-encoding are first put on one shared clock. [mistake 125](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A killed job leaves leftovers; each worker clears its own before it starts.** Cleanup only at the end is cleanup a kill skips. [mistake 126](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **The first full-size run finds what the sample cannot.** Plan it, then replace every estimate it measured in the docs, the checks and the thresholds. [mistake 127](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-05

- **Content written to teach carries a source for every fact.** Nothing from memory: check each fact against an authoritative page, cite it next to the fact with a numbered list, drop what cannot be found, and open the key sources yourself. [mistake 124](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A long job's disk use is bounded per unit, not per job.** Compute the peak per unit of work, fold each unit to its final form before the next starts, measure it on the first unit. [mistake 120](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A running job reads its scripts from disk; do not edit what it will read next.** Every choice a run depends on is spelled out in its configuration, never left to a code default that may move. [mistake 121](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Never invent pixels at an edge; crop to what is covered.** Remove the region, bounded, then pad back; measure the border from the transform, not from the content. [mistake 122](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A key that only chooses a code path stays out of the cache fingerprint.** A mode is carried by an implementation tag, so writing a default out loud never recomputes identical work. [mistake 123](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-12-04

- **An AI that changes things sees its output the way the user does.** The rendered result goes back into every turn as pictures, with deterministic facts about it in the model's language; the same checks run before a draft is saved; a real session is reviewed from what the user got, not only the words. [mistake 118](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A vague complaint audits the product and ends with a proposal.** "Check this" and "something is wrong" are answered by looking with the checks in hand and ending the turn with the fix; no changes while problems are known is sent back once; a question back before looking is wrong. [mistake 119](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-30

- **A commit runs the whole-app checks, not only the nearby tests.** A class with no style rule passed the feature's tests and failed the next release; run the app-wide checks before committing. [mistake 117](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-29

- **Search for a CSS class name before you use it.** A reused class name is styled by whichever rule comes last; grep the stylesheet first, and look at the screenshot at both widths. [mistake 116](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Insert above the decorator, not above the def.** An insert anchored on a `def` line moves its decorator onto the new function; anchor on the decorator and read the diff. [mistake 115](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A new kind of content is shown everywhere its parent is shown.** List every screen that shows the parent and put the new content on each, as a picture when it is a picture; "it is in the PDF" is not shown. [mistake 114](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-28

- **A change to what every page shares runs the test of every screen.** Base template, menu, sign-in or shared CSS: run the whole-screen browser test before committing, even the slow one. [mistake 113](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **An AI that changes things is told its limits and its last action.** Its prompt names what it can change and that nothing else exists; a request outside that gets a plain sentence, never a substitute; every turn carries the state of its last proposal; a question is asked once. [mistake 110](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Code that touches a process-wide registry is tested with the other tenants already there.** Register each item on its own, never behind "if the first one is missing", and test with the registry pre-filled the way a neighbour would. [mistake 112](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Text that lands in another renderer is checked for what it can show.** A font-coverage check, a symbols fallback, a named warning for the rest, and a test that renders the awkward characters. [mistake 111](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A guard for a rare case is tested where the case happens.** Test it with inputs where the rare case occurs (many seeds, or a forced input), then remove the guard once and watch the test fail. [mistake 109](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Look for the harvesting interface before scraping, and let a partial list confirm only.** Use a site's published machine interface first; a partial official list proves presence, never absence; match people by a registry id. [mistake 108](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Something that only attaches to a record never creates the record.** Match by a stable id before a name; an entry that only attaches data to someone not found is reported as unmatched; after a load, look for empty rows and same-id pairs. [mistake 107](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A step that saves through its own copy leaves the caller's copy stale.** Refresh the caller's object before returning, or take an id and return the fresh object; test by holding one object across two calls. [mistake 106](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Imported knowledge is unverified until each fact is checked.** A document that is not a primary source is not a source: check each fact before the public sees it, recheck by row id with the quoted current value, and log every change. [mistake 105](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A markdown field renders as markdown everywhere, and third parties are checked live.** Render markdown fields through one sanitized renderer with a test for raw markup, read screenshots for stray markup, and open pages that load third parties live after a deploy. [mistake 104](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-27

- **One Count per to-many relation per query.** Stacked counts over several relations multiply rows and time out on real data; count each in its own grouped query, test the query count, and time summary screens after a bulk load. [mistake 103](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Research by agents lands through a review, and a page address is unique where the page looks.** Read every number, year and prize against its source before landing, fill only empty fields, keep the URL's lookup field unique over the URL's scope, render every new page, and plan shared API quotas. [mistake 102](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A gate hands out rights, so ask the approver what they hand out.** When one person approves others, decide at design time which rights and levels come with the approval and read the next epic's audience against the gate's; the level is chosen on the approval screen in the same click and changed there later. [mistake 101](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Walk the job as the role, with the printer in the room.** Before a screen for a role ships, walk that role's job with the physical world in it; one question is asked once; a printed document is split the way the printer needs it; "who may see this" is asked per page, never inherited from the site's sign-in. [mistake 100](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Generated pages are read by meaning, with a tag walk, and a parser ships with its count.** Never by class names, never a regex that stops at the first closing tag; a count test against the real corpus and a pinned sample; land only what is empty. Idempotence proves nothing about coverage. [mistake 99](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **"Newest first" is a tiebreak away from a coin toss.** Every ordering by a timestamp carries the primary key as its tiebreak, and a test that asserts an order must pass when every row shares one timestamp. [mistake 98](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Generated pages are read as pictures; bidi is decided per string; the pen records what it draws.** A string without a right-to-left letter skips the bidi pass, a symbol outside the font is a shape, the generator's pen records its words for the content tests, and every generated page is read as a picture before done; seeded production content is rewritten only by an explicit, named flag. [mistake 97](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A cleanup on a shared database names its rows.** An explicit list and a printed count before the write; a pattern that can match more than you made is a bug. [mistake 96](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A reader of other people's files runs in a child process with a cap; a batch job's first production run is one item.** A crash or a timeout is a note on the row, the web worker lives, the queue moves on; XML parsers stream. [mistake 95](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **The environment that runs the tests installs the candidate's requirements first.** A new requirement is a change to the environment, not only to the code; a train, a nightly or a CI job hashes the requirement files and runs pip when they changed, before any test imports them. [mistake 94](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-26

- **A shared helper reads what both requests carry; a hidden legend is not hidden; a screenshot proves itself.** [mistake 93](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A secret set on the host is proven in the running service before anything leans on it; a platform note is a hint to verify, not a step to skip.** [mistake 92](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Declare a control by the shape of the answer, not the column; scope the generic input rule away from boxes; give a file its parent before it is named; the test's stranger is a plain account.** [mistake 91](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Compose a document before you draw it, and test every promise on the composition, not the file.** A secret kept off a page is at least a word; line breaks come from one place; a class sweep reads the calls. [mistake 90](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A template fallback is resolved whether or not it is needed; pick between relations with an explicit if.** [mistake 89](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Escape through the framework, open the third-party URL first, no backslash through a heredoc.**
  [mistake 88](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Look at the phone page before calling a screen done.** A contract measures; it cannot see ugly. Read a full
  phone page and a desktop page, then make each flaw a measurable line.
  [mistake 87](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A test run owns the tree it reads.** While a suite runs, change nothing it imports or renders.
  [mistake 86](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-11

- **Something every app must show comes from one list, guarded by one test.** No copies to drift.
  [mistake 85](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-10

- **An approval with open questions left unanswered is not an answer to them.** Ask them once more before building.
  [mistake 84](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-11-09

- **Text people type gets `dir="auto"`, aligned with the page.** Mixed-language titles read backwards otherwise.
  [mistake 38](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Blank the paid keys from an app's first test, before any AI feature exists.** Old tests walk new model calls.
  [mistake 34](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Run each security and screen check in the sprint that creates its subject.** A paid call gets its daily caps
  the day it lands; a copied look gets its contrast checked the day it is copied.
  [mistake 60](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-31

- **The device first, and a sibling app's decision stands.**
  [mistake 83](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **An automatic check is a speaker too: mark it, give it the history, let it see.**
  [mistake 82](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-30

- **Model the object first; send "cannot be right" findings back; say the limits.**
  [mistake 81](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Stand-ins take `**kwargs`; typed values skip range inputs.**
  [mistake 80](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A phone photo is turned upright before anything else.**
  [mistake 79](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Test a control in the state people use it in.**
  [mistake 78](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-29

- **A commit is gated on the test result, not on its output.**
  [mistake 77](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A multi-file edit checks every anchor before it changes anything.**
  [mistake 76](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A hand-off is tested through its reader's channel.**
  [mistake 75](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-28

- **A checker runs over real outputs before people see it.**
  [mistake 74](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A new program for the server is proven on the server.**
  [mistake 73](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A test that needs the real function keeps it before the fixtures stub it.**
  [mistake 72](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A live update moves everything that depends on it.**
  [mistake 71](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A heavy outside program gets a whole-group kill, a memory ceiling and a recipe.**
  [mistake 70](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Poll from the oldest unfinished item, and say what the work is doing.**
  [mistake 69](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-27

- **A change of content is a screen, not a deploy.**
  [mistake 68](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-26

- **A page in another language than the site prints its dates in the site's language.**
  [mistake 66](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A grid item needs both a row and a column, and a track needs `minmax(0, ...)`.**
  [mistake 67](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A middleware is placed by what it reads; a sweep knows its own alphabet; a row of tap targets is sized by the thumb.**
  [mistake 65](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A one-time link lets its own holder back in, and every door that grants access sends the mail.**
  [mistake 64](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **"Sent" is what the mail backend said, not what the code hoped.** [mistake 62](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Mark each item handled by its id; never infer "handled" from time.** [mistake 63](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A clean copy is not the developers' copy.** The first real train failed five tests that were not code: a newer
  linter, no built static files, no local config. Derive the train's environment from the shared tree by code (pinned
  tool versions, the production build step, local config filtered of every secret-shaped name), and list the failures
  already on main before the first train, or it blames the requester for everyone's debt.
  [procedure](procedures/release_train.md#the-first-train) · [illustrated](release_train.html#first)
- **Optional: when several AI sessions build several apps at once, let one release train publish for all of them.**
  Only that case; with one app, ignore it. [release-train skill](../.claude/skills/release-train/SKILL.md) · [illustrated](release_train.html) ·
  [procedure](procedures/release_train.md)

## 2026-10-24

- **A new form control runs the narrowest-phone test the day it ships.** [mistake 61](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **JSON inside a script tag is HTML too.** [mistake 58](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Members' markdown is cleaned after rendering, not trusted.** [mistake 59](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Run the security sweep before saying "secure".** [mistake 60](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-23

- **The control follows the shape of the decision, not the word the person used.**
  [mistake 57](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A screen test stubs every outside source, keyless ones too.**
  [mistake 56](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Build an image feature against made-up photos with known answers, from a real camera**, judged on a set it was
  not tuned on. [mistake 55](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **When a fact starts being written earlier, find everyone who read its absence as an event.**
  [mistake 54](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Test a browser API with the events the real device sends.** Android speech results repeat and grow; rebuild,
  never append. [mistake 53](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Count what a person did as they do it, not when they close it.** Heartbeat and pause save it; count from what
  is saved. [mistake 52](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-22

- **Walk the newcomer's road as the newcomer**, from the link to the first screen that pays off, data loaded.
  [mistake 49](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Image work inside the web process: decode small, a few at a time, let go.**
  [mistake 50](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Many small private images go to the browser from storage**, by day-signed links, not through the one worker.
  [mistake 51](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **One app's whole test suite is a full regression too.** Twice a day or on request; otherwise test what you changed.
  [mistake 48](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A safety net can blind the check it backs up.** Move the check where the net cannot reach, and prove it against
  the bug. [mistake 47](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Whoever sees a mistake in shared data needs a way to fix it.** Gate by a trail of old values, not a permission.
  [mistake 46](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Every way of pointing: a finger, a mouse, a wheel.** Test drag and scroll widgets with each.
  [mistake 44](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Never measure an image while drawing a page.** Store its size when it is made.
  [mistake 45](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-21

- **When asked to ask, always ask, prefilled.** A question hidden when data exists never shows once automation fills
  it. [mistake 43](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Test at the narrowest phones, not one convenient width.** 320, 360, 375 and 412, and the header alone.
  [mistake 42](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Watch a deploy on the site, not by hammering an API.** Poll the live site for a marker of the new code; an API
  error is not a state. [mistake 41](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A timer counts only while its screen is in front; a sheet opens without the keyboard.** Pause on `pagehide`,
  focus the likely first action. [mistake 40](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A ring drawn with a radial mask needs `closest-side`.** Otherwise the stops fall outside the box and nothing is
  drawn. [mistake 39](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **In a right-to-left language, check direction and signs by eye.** What is ahead comes from the left; signed
  numbers get `dir="ltr"`. [mistake 38](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **On a phone, a too-wide page hides from an overflow check.** Pass the device width and check the document's own
  width too. [mistake 37](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-20

- **Detail pages: one main action on top, the rest folds with its value showing.** No raw file inputs, no bare zero.
  [mistake 36](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Test the task on a phone, not only the pages.** One browser test per flow does the whole job, with real-sized
  data. [mistake 35](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A real key on the developer's machine reaches the tests.** Blank paid keys and background work in one shared
  test fixture. [mistake 34](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **On a phone, the content comes first and options fold.** Test that the first list row starts in the top half of
  the screen. [mistake 33](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A setting that limits cost is not a limit until measured.** One real call, read the bill, budget on that, and
  keep your own daily cap. [mistake 32](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A picker must offer every value the stored data can hold**, and show a saved answer as chosen.
  [mistake 31](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-19

- **Background work a person waits on must heal itself, end in a visible state, and keep reminding.** Every deploy
  is a restart. [mistake 30](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Importing code never touches the persistent disk.** The build has no disk mounted. Create folders on first use.
  [mistake 25](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Adding to the shared page frame means running every test of the app**, and it must survive every state of the
  person, including "just deleted". [mistake 26](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Colour pairs made in code need their own contrast test**, over the whole list.
  [mistake 27](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **A count after a filter on the same relation is a count of the filtered rows.** Annotate first, test with two.
  [mistake 28](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Read every number on a screenshot against the seeded data.** The browser check sees shape, not meaning.
  [mistake 29](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-17

- **A pipe hides a failure.** Don't chain an action after `tests | tail`; act on the test command's own result.
  [mistake 24](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)

## 2026-10-16

- **Every session starts by checking GitHub for blueprint updates, and pulls them in when it is safe.** Unsaved work
  blocks the pull, a conflict is undone rather than left half-done, and it never pushes; then the AI says what arrived
  and re-reads any playbooks that changed. [CLAUDE.md, rule 0](../CLAUDE.md) · [scripts/check_updates.py](../scripts/check_updates.py)
- **When several AI sessions share one folder, a commit is a release.** Another session's push can ship it.
  [mistake 23](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **Lessons get a post-mortem every time, not when someone remembers.** The triggers are written down.
  [building_an_app.md](building_an_app.md#building-an-app-on-this-site)
- **Each feature's tests passing is not the same as the product working.** Check every role at every stage, together.
  [building_an_app.md, mistake 18](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them) · [design-review skill](../.claude/skills/design-review/SKILL.md)
- **Never show an email address on a page the public can see**; ask for a display name instead.
  [mistake 19](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them) · [privacy-advisor skill](../.claude/skills/privacy-advisor/SKILL.md)
- **An app's error pages must be its own.** [building_an_app.md](building_an_app.md#error-pages-stay-inside-the-apps-walls)
- **A new app under a shared URL prefix can silently take an older app's routes.**
  [building_an_app.md](building_an_app.md#two-apps-under-one-url-prefix)
- **One door to anything irreversible.** [building_an_app.md](building_an_app.md#one-door-to-an-irreversible-action)
- **Refusing one thing must not throw away what the person typed.**
  [building_an_app.md](building_an_app.md#a-refusal-never-costs-the-person-what-they-already-typed)
- **Show times in the place's own timezone, named by its city.** [building_an_app.md](building_an_app.md#times-belong-to-a-place)
- **Seeds add what is missing, and never touch what exists.** [building_an_app.md](building_an_app.md#data-seeding-is-one-time-only)
- **POST for changes, and never redirect off the site.** [mistake 20](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them) · [site-security skill](../.claude/skills/site-security/SKILL.md)
- **When a fix doesn't show, suspect the server.** [mistake 21](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
- **On Windows, write code to a file instead of pushing it through the shell.** [mistake 22](building_an_app.md#mistakes-we-actually-made-and-the-rules-that-came-out-of-them)
