# Building an app on this site

The methodology, distilled from building a real multi-app production site. It is a **living file**:
when you learn something while building, add it here (in the section it fits, or a new one), and say
*what happened and why it mattered*. A rule without the failure behind it gets ignored the next time
someone is in a hurry.

**When to add something.** Not "when you remember". Do a short post-mortem (what happened, why the way you
work let it happen, the rule that now prevents it) whenever: the owner corrects how something was done; a bug
reaches the live site; a review, a screenshot or a full test run finds something the feature's own tests missed;
you find a better way of working; or a stretch of work ends. Then put the rule where it will be read: here, and
in the skill that covers it. New lessons are listed by date in [lessons_log.md](lessons_log.md).

An "app" here means a Django app that is one feature area of the site: its own folder, models, URLs,
templates, docs. The example is [notes/](../notes/) with docs in [docs/notes/](notes/spec.md). Copy its shape.

---

## Core rules (strong defaults)

> Seven rules below. Rule 7 (personal data) was added when privacy became part of the blueprint.

A default means: this is what we do unless a specific case needs something else, and **that exception gets
written down when it happens**, not assumed silently.

**Rule 1 - Real data is database models. Never text or JSON files.**
Every piece of real data is a row in a proper model. A one-time JSON import to seed a model is fine; a
file the app keeps reading as its data is not. If a person can't see it, act on it or query it through the app,
it isn't data, it's documentation.

**Rule 2 - An app is fully encapsulated.**
It never touches another app's models, views or data. The one thing apps share is the user account, for login.
If an app needs something app-specific about a person (a preference, a role), it makes its **own model with a
one-to-one link to the user**; it never adds fields to `User`. Test: could this folder be lifted into a different
site and still work, with only the shared login? If building a feature meant editing outside the app's folder,
the boundary was crossed.

**Rule 3 - An app has its own base template and menu.**
It does not extend the site's `base.html`, and links back to the main site only if explicitly asked. A visitor
inside the app shouldn't need to know the rest of the site exists.

**Rule 4 - An app has its own docs directory.**
`docs/<app>/` holds `spec.md` (what and why), `backlog.md` (sprints and status), `data_model.md` (the models
and relationships, *separate* from the spec so the shape of the database can be read on its own), and, if you
want one, a dashboard.

**Rule 5 - Migrate and deploy scoped to the app.**
`python manage.py migrate <app_label>` locally while developing; don't bundle unrelated apps' half-finished
work into one commit or push. (One repo = one deploy pipeline, so a push still deploys everything: be deliberate.)

**Rule 6 - Every app gets a full, documented CRUD REST API (Django REST Framework).**
Create, read, update and delete for the things that make sense to expose, not just what today's screen needs.
The API is the infrastructure; pages are consumers of it. DRF's browsable API is the documentation. The default
permission is deny (`IsAuthenticated`) and each viewset scopes its queryset (`filter(owner=request.user)`), so
other people's objects don't exist for you.

**Rule 7 - Personal data is declared, exportable and erasable.**
Every app that stores something about a person says so, in three places: (1) a **Personal data** section in `docs/<app>/data_model.md` (for each field: personal? sensitive? why
collected? who sees it? how long kept? public or private file?); (2) an **exporter and an eraser** registered in `core.privacy` from the app's `AppConfig.ready()` (the eraser removes what
a cascade will not: uploaded **files**); (3) a **test** that erasing a person removes their rows and files and leaves everyone else's alone. Collect the least you can. This is advice, not
a lock: the owner can choose otherwise, and the choice goes in `docs/privacy_decisions.md`. See [privacy.md](privacy.md).

**Rule 8 - Files go to object storage, not the server's disk.**
Anything a person uploads or the app makes (pictures, PDFs, exports, models, videos) goes to one shared cloud bucket
for the site, under the app's own prefix (`<app>/...`). The server's persistent disk is small, shared, and belongs to
the database; files there crowd it and every app pays. Private by default, served by short-lived signed links checked
against the app's permissions. The local folder is a development fallback only; in production a missing bucket setting
logs a warning, never falls back silently. Nothing touches the bucket or the disk at import time.

---

## Starting a new app: the kickoff sequence

Each step waits for the owner before the next one starts. It is not a checklist to rush through in one pass.

1. **Interview first.** Ask until you understand: who it's for, what problem it solves, what it is *not*. Don't assume.
2. **A thin intro spec.** One short chapter, plain words: "this is the app we're talking about." Not the full spec.
3. **The data model, on its own.** `docs/<app>/data_model.md`: the main classes and how they relate. Not complete,
   but it must give real understanding of what the app will do from the data's point of view.
   **Teach before you ask for approval**: if the owner is new to data modelling, walk them through
   [the tutorial](../tutorial/data-models.html) (what a model is, why relationships matter, the four shapes, what happens on delete) using *their*
   entities. **Stop and wait for the owner's approval.** Getting the shape of the data right early is what everything is built on;
   getting it wrong is expensive to unwind.
4. **The full spec, in high-level chapters**, only after the data model is approved.
5. **The normal flow:** backlog, sprints, test-first, scaled to the app's size (below).

Scaffold with: `python manage.py startapp <name>`, add it to `INSTALLED_APPS`, mount it in `mysite/urls.py` **before**
the `core` catch-all, give it `app_name` + a namespace, its own `templates/<name>/base.html` and `static/<name>/`.

## Per-app checklist

- [ ] `docs/<app>/{spec,backlog,data_model}.md`, data model approved
- [ ] Personal data section in the data model; exporter + eraser registered; erase test (Rule 7)
- [ ] Every file field stored in the shared bucket under the app's prefix, private by default (Rule 8)
- [ ] Models + migrations (`makemigrations --check` clean)
- [ ] DRF serializers + viewsets + router, permission and queryset scoping tested (the refusals first)
- [ ] Own base template; classes prefixed with the app name
- [ ] Pages built on the API (fetch + DOM), not hand-rolled JSON views
- [ ] Admin registration
- [ ] Tests: refusals, happy paths, and a seed command run **twice** if there is one
- [ ] Looked at every screen as an image at least once, at phone width
- [ ] Error pages (403/404/500) routed to the app's own templates, with a test that reads what the page *says*
- [ ] If the app shares a URL prefix with an older app: a test that every older route still reaches its owner
- [ ] No page anyone but an admin sees ever shows an email address (test it with a user who has no name)
- [ ] If the app has roles or stages: every link on every role's home opens for that role, at every stage
- [ ] Anything with a time and a place shows times in that place's timezone, named by its city
- [ ] Deploy discipline below

---

## Practices that came from real mistakes

### Data: seeding is one-time only
A seed command that imports from a static file must **check whether the data exists and leave it alone if so**.
On the reference site, a seed command ran on every deploy and wholesale deleted and recreated rows from a JSON
snapshot; the moment a person could edit those rows, every deploy would have destroyed their edits.
The database, once populated, is the only source of truth. Write a test that calls the real seed command twice and
asserts nothing a user could have changed was touched the second time.

The opposite trap is just as real: a seed that stops at "already exists" never delivers anything added to it later.
A demo event was seeded before its challenges existed; when challenges were added to the seed, production would
never have received them, because the event was already there. *Rule:* a seed **adds what is absent, matched on a
natural key (a title, a slug), and never touches what is present**. Test it against the state production is actually
in (delete the new parts, run the seed, check they arrive; run it again, check nothing changes), not only on an
empty database.

### Every item is a real object: add, edit, delete, reorder
A list isn't finished when you can only append. The question before calling it done: *"can someone fix a mistake in this
without going to `/admin/`?"* (A singleton fact doesn't need delete, but still needs edit.)

### Access control: a real Group, closed by default
For a private app: a plain auth `Group` created **by a migration** (so it exists the moment the app deploys); one function
decides access (authenticated AND in the group), used everywhere; superuser bypass is a *deliberate, named* exception in
the spec; non-members get a plain access-denied page unless the app must hide that it exists (then 404).

### Auth: reuse `User`, a lighter front door is fine
A new app doesn't get its own user table. A five-person invite-only app doesn't need email-verification ceremony: access
is gated by the Group. Build the app's own login-looking pages inside its own chrome, against the one shared `User`.

### Error pages stay inside the app's walls
Django has one set of error handlers for the whole project. An app with its own look still rendered the *main
site's* "forbidden" page, with the main site's header and language, for months. Every permission test passed,
because they checked for a 403, and a 403 is a 403 whichever page it shows. *Rule:* on day one, add the app's URL
prefix to the project's error dispatch (`handler403/404/500` composed by path), and have at least one test read
what an error page *says*.

### Two apps under one URL prefix
When a new app is mounted before an older one that shares its prefix, Django takes the **first** match. Claiming a
path the older app already owns is not an error, it is a silent takeover: an old QR code link started returning
404 and only the older app's own test, in a full test run, noticed. It happened twice. *Rule:* one test walks every
route of the older app and requires each to still resolve to it, with any deliberate takeover listed by name.

### One door to an irreversible action
"Publish the results" had its own careful screen, and a generic "next stage" button could also do it, skipping two
of the three things publishing has to do. *Rule:* an action that cannot be undone has exactly one code path; any
other way in redirects to it.

### A refusal never costs the person what they already typed
A form saved inside one transaction and stopped at the first problem, so ticking one box too early threw away two
fields typed beside it. *Rule:* save what is valid, collect the problems, then say what is wrong. Refusing one
thing must not cost the others.

### Times belong to a place
The server works in UTC, which is right for storing and wrong for showing: a 10:00 start in Israel printed as 07:00,
and a time typed into a form was read as UTC. The abbreviation "IST" then meant Israel to the organiser and India to
half the readers. *Rule:* render every page of something that has a place in that place's timezone (one wrapper
around `render`, not a line per view), read typed times in that zone, and name the zone by its city
("Jerusalem time").

### Process weight scales to the app's size
A multi-sprint product with strangers as users earns REQ-IDs and a test plan. A small private app keeps a `spec.md` and a
`backlog.md` as the two sources of truth, updated together, tests for whatever can break silently, informal sprints.
Decide explicitly per app.

### Deploy discipline
Dev first, always. Before pushing: run the app's tests, run `manage.py check`, smoke-test real pages against real data.
After pushing: verify the live site actually picked up the change with something the old build could not have shown
(a new CSS class, a new page), not just "the homepage loads". A transient 502 right after a push is usually the instance starting.

---

## BKM: giving an agent a key, without giving it the house

**The problem.** Some jobs can't be done from the UI by design (granting access, approving a request) and end up as "open
the admin on your phone and tick a box". The tempting fix, a general admin API key, is a skeleton key to a database shared
with other apps, and it will end up pasted in a chat transcript because that's how it reaches the agent.

**Build a key that is boring to steal.** The scope is fenced by the *code*, so the worst case is bounded by what the endpoint
can express, not by who holds the secret:

1. **One job per key.**
2. **Name the privileged thing in code, never in the request** (a caller passing `{"group": "staff"}` still gets the hard-coded group).
3. **Never create the principal**: grant access to accounts that already exist; refuse anything else.
4. **Never escalate**: no `is_staff`, no `is_superuser`, no password, no deleting accounts.
5. **Fail shut**: an unset env var means closed. Classic bug: empty expected value equals empty header, door open in exactly
   the environment nobody configured. (`/internal/run/<task>/` in this repo is the worked example, with the test.)
6. **Constant-time compare** (`django.utils.crypto.constant_time_compare`).
7. **Log every use**: who, how, when.
8. **Allow a superuser session as well as the token**, so the browsable API works and the endpoint still works if the env var was never set.

Write the tests for the refusals first; refusals should outnumber happy paths about two to one. That ratio is what makes it safe
to hand the token over. And say the quiet part to whoever holds it: the token travels to the agent, so it will sit in a transcript;
treat it as burnable (rotate by changing one env var) and be able to state the blast radius in one boring sentence.

---

## Mistakes we actually made, and the rules that came out of them

Several happened **more than once**, which is the strongest argument for writing them down: knowing the principle didn't stop us
repeating it.

1. **A substring is not an assertion.** `assert "/home/" not in body` failed on `/static/img/home/`; `"bj-state-shaky" in html` passed
   because the page *legend* carries the class name; a number matched inside "25 hands"; the `<title>` carried the text under test.
   *Rule:* assert on the thing, not text that happens to contain it. Check a link as `href="/home/"`; scope to the element
   (extract the `<tbody>` first). Ask where else the string could legitimately appear: legend, tooltip, attribute, asset path, another
   number, the page title.
2. **Test the surface a person touches.** A test clicked a *disabled* button three times to prove a double-tap counts once (clicking
   disabled dispatches nothing). A tap-target test flagged a 22 px checkbox inside a 48 px label (the label is what a thumb hits).
   `parseInt(getComputedStyle(el).animationDelay)` of `"0.16s"` is `0`. *Rule:* measure the effective thing; check units before parsing.
3. **A test that cannot fail is worse than none.** One "proved" a 40 % bias by counting calls to Python's RNG. *Rule:* ask what change to
   the product would make it fail; if none, delete it. Drive browser logic in a browser; don't reimplement it next to the test.
4. **Perturb the property, not the line.** Five times, breaking one guard changed nothing because a *second independent thing* also
   held the property (`read_only` field **plus** `perform_create` setting it; `answered` flag **plus** disabled buttons). *Rule:* find
   what else holds it; break both and confirm failure, or say plainly that two independent things hold it. (`notes` has exactly this.)
5. **When a perturbation proves nothing, suspect the perturbation.** Deleting `partial_update = update` changed nothing because DRF
   delegates anyway; a link added inside an empty `{% for %}` can't render. *Rule:* confirm the defect is reachable; if a guard is
   unreachable by any current input, write the test that constructs the input.
6. **Screenshot what you build, at least once.** A class defined twice made a front page render with 64 px tiles for four sprints,
   shipped to production twice, caught by no HTML-reading test. *Rule:* look at every screen as an image, at phone width, then write the
   *general* guard ("every tile is a real share of its container and its text fits") not the specific one.
7. **Namespace component classes.** Two meanings of `.card` collide silently by stylesheet order. Name after the component and prefix with the app.
8. **A page that POSTs needs a CSRF cookie.** A page that posts via `fetch` but renders no form never gets a `csrftoken` cookie, so every POST
   was refused and the retry queue dropped them as unfixable 4xx. *Rule:* `@ensure_csrf_cookie` (or render `{% csrf_token %}` / `data-csrf`
   as `notes` does), and pair "drop 4xx" retry logic with a test that something actually arrives.
9. **Don't run a formatter across a shared tree.** `ruff check --fix tests/` rewrote 55 files belonging to other sessions. *Rule:* scope
   every auto-fix to the files you are editing; `git status --short` before and after anything that writes many files; stage only your paths.
10. **Keep status honest, including about yourself.** Documents said OPEN about decided things; a turn ended "starting now" having built nothing.
    *Rule:* update status in the same commit that acts on a decision; never report intent as progress.
11. **Say "pre-existing" only after measuring.** A 242 px overflow was blamed on the nav drawer; the real cause was a hero rendering 1440 px in a
    1116 px column, found by comparing signed-in vs signed-out. *Rule:* prove it by removing your change; record numbers, not theories.
12. **Watch line endings when scripting edits.** A script rewrote `spec.md` with different endings and a one-line change became a 1,959-line diff.
    *Rule:* read with `newline=""`, write back the same ending, check `git diff --stat` (hundreds of lines for a one-line change = a flip).
13. **A class that styles nothing is silence, not an error.** `class="bj-btn-quiet"` didn't exist, three gold buttons shouted equally and one closed
    a shared link forever. *Rule:* test structurally that every class the markup uses is defined in the stylesheet, with deliberate exceptions named.
14. **Scope an assertion to the element, not the page** (see 1: the `<title>` is a hiding place too).
15. **Show the thing where the moment happens.** A note promised "every twenty hands" was stored and shown on a history page nobody opens
    mid-drill. *Rule:* for "after X the person gets Y", the test drives the screen where X happens and finds Y *there*.
16. **A rule applied to the case that prompted it is not yet a rule.** "Five columns is a thumb" was applied to one table and three others stayed
    ten columns wide for five sprints. *Rule:* when a principle lands, grep for every place it applies; write the test over the principle
    ("no cell outside a 390 px viewport"), not the instance.
17. **A guard that can't be tripped needs its own test.** (Added in this blueprint.) `tests/test_no_secrets_committed.py` includes a test that the
    scanner *would* catch a leak, otherwise a broken regex looks like a clean repo.

18. **Each feature's tests passing is not the same as the product working.** Six stretches of work on one app, each
    with its own passing tests; then one review that put every role side by side at every stage, on a phone, found
    seven real bugs and home screens that routed people correctly while telling them nothing about themselves.
    *Rule:* for any app with roles or stages, one test opens every link on every role's home, at every stage, as that
    role; and at each checkpoint, look at one image per stage with every role side by side.
19. **`|default:email` is a privacy leak.** Sign-up asked for no name, so public pages fell back to the email address
    and would have printed every participant's on a page that is public forever. The developer's own account had a
    name, so it looked fine. *Rule:* ask for a display name at sign-up; outside admin screens the fallback is a
    description ("A participant"), never contact details; test with a nameless user.
20. **Anything that changes data is POST, and redirects stay home.** Applying to an event happened on a page load,
    so a link preview or prefetch could apply someone; sign-up followed any `?next=` link to any site. *Rule:* POST
    only for changes; every redirect from a request parameter goes through `url_has_allowed_host_and_scheme`.
21. **When a fix does not show, suspect the server before the code.** Screenshots came back unchanged after a fix
    because the dev server was started with `--noreload`; browser tests failed in a full run because dev servers held
    their ports. *Rule:* screenshot against an auto-reloading server on its own port; stop your dev servers before a
    full test run.
22. **On Windows, don't push code through the shell.** Heredocs carrying Python or HTML with quotes failed again and
    again in Git Bash. A screenshot script that touched the database inside Playwright's sync API failed with
    `SynchronousOnlyOperation`. *Rule:* write the code to a file and run the file; in a screenshot script, do every
    database write before Playwright starts (or set `DJANGO_ALLOW_ASYNC_UNSAFE` for that script only).

23. **In a shared working copy, a commit is a release.** Several AI sessions worked in one folder, and "push" meant push
    everything. One session committed a finished feature and started the full test run it had promised before
    pushing; another session pushed first, and the feature reached the live site before that run had finished. Four
    failures from other sessions shipped the same way. *Rule:* when sessions share a working copy, commit only what
    you would ship right now, after its own tests pass; whoever pushes runs the full test run first and owns whatever
    it finds, including other sessions' work.

24. **A pipe hides a failure.** `pytest tests/x*.py | tail -1 && git commit ...` committed even though tests had
    failed: a pipe's exit status is its *last* command's, and `tail` succeeded. The same line threw away the names of
    the failures, and the file pattern matched nothing, so "run these tests" quietly became "run every test" (three
    hours). *Rule:* never chain an action after a piped test run; write the output to a file and act on the test
    command's own exit code; check that a file pattern actually matched something before passing it on.

25. **Nothing that runs at import may touch the persistent disk.** A storage module created its media folder when it
    was imported. The build step imports the code too, and the build has no persistent disk mounted, so the deploy
    failed. *Rule:* importing code never writes files or folders; create them the first time they are used, and treat
    a missing secret or a bad key as "fall back and log", never as a crash at import.

26. **Something added to the shared page frame needs the whole app's tests, not the sprint's.** A notification bell in
    the base template counted unread items for the signed-in person. On the one request that deletes the person's
    profile, the page then rendered with a profile that no longer existed, and crashed. The sprint's own tests never
    deleted anyone; an older test did. *Rule:* anything in the shared layout must survive every state of the person
    (signed out, not set up yet, just deleted on this request), and adding to it means running every test of the app
    before calling the sprint done.

27. **Colours made in code escape the colour checks.** The design tokens were checked for contrast, but a palette of
    book-spine colours lived in Python as data. It looked fine as large spines; a new screen used the same pairs for
    small text and two of them were unreadable (3.6:1). The browser check caught it only because that screen happened
    to show those pairs. *Rule:* every colour pair the code generates gets a unit test over the whole list, not only
    the pairs some screen happens to render.

28. **A count after a filter on the same relation counts the filtered rows.** In Django,
    `filter(members__profile=me).annotate(n=Count("members"))` shares one join between the filter and the count, so
    a group of three showed "1 members". The test group had one member, so the wrong number equalled the right one.
    *Rule:* annotate before filtering on the same relation, or filter with a subquery (`pk__in=...`), and test with
    at least two rows on that relation so the wrong number can show.

29. **Read the numbers on a screenshot against the data you seeded.** The browser check knows tap sizes, contrast
    and labels; it does not know the group you seeded has two members and three books. Two wrong numbers (the count
    above, and "nothing offered" on a page whose owner had offered two) were visible only to a person comparing the
    picture with the seed. *Rule:* when you look at a screenshot at the end of a sprint, read every number and every
    empty state on it against what the seeded world contains.

30. **Background work a person waits on must heal itself and always say where it is.** A shelf photo was read on a
    background thread inside the web process. Two deploys that day restarted the process, the threads died, and the
    scans sat as "reading" for good: a recovery command existed, but nothing was scheduled to call it, and nothing on
    the page said the work was lost. The owner found it by using the app ("it disappeared and nothing is waiting for
    me"). *Rule:* any job a person waits for (1) is recovered from the person's own page visits, not only from a
    scheduler, with a time limit and a cap on retries; (2) always ends in a state the person can see, including
    "failed, try again"; (3) leaves its result somewhere that keeps reminding them until they deal with it. And every
    deploy is a restart: test what happens to work that was in flight.

31. **A picker must offer every value the rest of the system stores.** A "what do you like" survey listed genres
    from a tree but filtered to the top level, so it offered six broad headings while the books, the
    recommendations and the saved answers all used the forty specific genres underneath. A saved "fantasy" could
    neither be chosen nor seen. The tests built answers in code, never through the form. *Rule:* for every choice
    list, test that it offers every value the stored data can hold, and that a saved answer shows as chosen.

32. **A setting that limits cost is not a limit until you have measured it.** A web-search feature was priced per
    search, so the code passed the AI API's "at most two tool calls" setting and budgeted on two. One real call ran
    three searches anyway: the setting did not bound that tool. Asking in the prompt for one search was obeyed once in
    three and then lost the data that mattered. The tests used a fake client, which obeys whatever the code assumes.
    *Rule:* before a cost estimate goes to the owner, make one real call and read the actual count and bill from the
    response; budget on the measured number, keep a hard daily cap in your own code, and never rely on the vendor's
    knob alone.

33. **On a phone, the content comes first; options fold.** Every list screen opened with a title, an explaining
    sentence, a row of five buttons and a four-field filter form. On the library screen not one book was visible
    without scrolling. The browser checks passed: nothing overflowed and every button was big enough to tap. They
    measured fit, not priority. The owner found it on his phone. *Rule:* on a phone, the main content of a list screen
    starts in the top half of the first screen (make it a test that measures the first row's position); one main
    action as an icon, the rest in a menu; search and filters behind one slim line that opens on tap and stays open
    when a filter is active; list rows of two lines, not cards; explaining sentences hidden on small screens.

34. **A real key in the developer's environment reaches the tests.** The AI key was set on the developer's machine,
    and the app turns its paid features on whenever a key exists. Each test file was meant to clear it; the ones that
    forgot could make real, billed calls, and the background threads those features start outlived browser tests and
    locked the test database. *Rule:* one shared test fixture blanks every paid key and switches off background work
    for all of the app's tests; a test that needs a key sets a fake one and replaces the client. Never rely on each
    test file remembering. Put that fixture in place with the app's first test, before any AI feature exists: a later
    sprint puts a model behind a path that an older test already walks, and that older test then reaches the real key.

35. **Test the task on a phone, not only the pages.** A "start reading" feature passed every page check: the start
    page, the timer page and the summary each fitted, had labels and big enough buttons. The owner tried it on his
    phone and could not use it: his books were in a long drop-down with no search, and choosing one led to a second
    screen before any Start button appeared. No test had ever done the job itself. *Rule:* for every new flow, one
    browser test at phone size does what the person does, start to finish (type, tap, tap, see the result), and
    before shipping, walk it yourself with a realistic amount of data (forty books, not two).

36. **Detail pages: one main action on top; everything else folds, showing its value.** After the list screens were
    fixed, the detail pages still opened every form at once: one item's page was a single long form with every
    setting, another had its review and correction forms open, the home page stacked five big buttons under a large
    "0", and photo uploads showed the browser's raw "Choose File" box. It all worked; the owner called it "nice, not
    amazing." *Rule:* a detail page opens with what the thing is and its one main action. Every other form folds
    behind one line whose summary shows the current value, and opens by itself when it has an error or something
    active. Never show a raw file input: use a big labelled button that sends as soon as a photo is chosen. A zero is
    not a score: when there is nothing yet, say how to start.

37. **On a phone, a too-wide page hides from an overflow check.** A new page passed the browser check for "nothing
    wider than the screen" at phone size, and its screenshot came out 536px wide on a 390px phone. A mobile browser
    zooms out to fit a page that is too wide, and the page's measured width grows with it, so a check that compares
    elements to that width compares the page to itself and never fails. *Rule:* give the overflow check the device's
    real width and also fail when the whole document is wider than it (`document.documentElement.scrollWidth`). In
    CSS, a grid column that holds a sideways-scrolling strip needs `minmax(0, 1fr)` and children with `min-width: 0`.
    And keep reading the screenshots: that is what caught it.

38. **In a right-to-left language, check anything with a direction or a sign by eye.** A page-turning wheel passed
    its browser tests (dragging forward raised the page number, dragging back stopped at the first page), and its
    screenshot still showed two bugs: in Hebrew its ruler placed the pages ahead on the right, so a forward drag
    pulled the next page away from the middle, and the "−1" button read "1−". Tests read values; they do not see
    which way things move or where a minus sign lands in right-to-left text. *Rule:* lay out any widget with a
    direction (ruler, slider, carousel, page turn) from the reader's side, so in Hebrew or Arabic what is ahead comes
    from the left; give any label that is a signed number or a range `dir="ltr"`; and check both on a right-to-left
    screenshot before shipping. The same goes for text people type: a title like "BKM: GitHub Pages" followed by
    a Hebrew word reads backwards inside a Hebrew page. Give every element that shows typed text (titles, names,
    descriptions, comments) `dir="auto"` from the first template, and align it with the page in CSS so a card does
    not zigzag.

39. **A ring drawn with a radial mask needs `closest-side`.** A progress ring passed its tests (the element was in
    the page, its percentage and label were right) and was invisible on the screenshot. In CSS,
    `radial-gradient(circle, ...)` sizes the circle to the box's farthest corner, about 1.41 times the radius, so a
    mask stop at 90% falls outside the box and hides everything. Tests read the markup and the numbers, not what is
    painted. *Rule:* rings and donuts made with a radial mask use `radial-gradient(circle closest-side, ...)` so the
    percentages are of the real radius, and every new drawn shape is checked on a screenshot.

40. **A timer counts only while its screen is in front; a sheet opens without the keyboard.** A reading timer kept
    counting after the owner left the screen, and opening a "my thoughts" sheet popped the phone keyboard although he
    meant to speak. Both followed the request to the letter and missed how a phone is actually held: put down, picked
    up, switched away from, spoken to. *Rule:* a clock that measures a person's activity pauses when its screen is
    hidden or left (`visibilitychange` and `pagehide`, with `navigator.sendBeacon` to tell the server) and resumes on
    return, and the server subtracts the pauses. A sheet or dialog never focuses a text field when it opens (on a
    phone that opens the keyboard); focus the likely first action instead, and when voice input is offered, put the
    microphone first.

41. **Watch a deploy on the site, not by hammering an API.** A deploy check said "no deployment" for fifteen minutes.
    The loop polled the GitHub Deployments API every 20 seconds without a token, ran through GitHub's 60 anonymous
    requests an hour, and read the rate-limit error as an empty answer. Another session had also pushed on top, so
    the deployment to watch belonged to a different commit anyway. *Rule:* confirm a deploy by asking the live site
    for something only the new code has (a class in the CSS, a string in a script) every 20 to 30 seconds; use an
    API at most once to find the deployment, and check every API answer for an error before reading it as a state.

42. **Test at the narrowest phones, not one convenient width.** On the owner's phone every page was a little wider
    than the screen and slid left and right. All phone checks ran at 390px, where the header just fitted; it needed
    about 380px, so on 360px and 375px phones (most Android phones, many iPhones) the whole page grew wider. The
    header had gained one item at a time, and each passed at 390. *Rule:* run the phone checks at 320, 360, 375 and
    412 as well, and measure the header on its own; keep a phone header to three or four items and move the rest
    (language, sign out) to settings; and as a safety net set `html, body { overflow-x: clip }`, which, unlike
    `hidden`, does not break sticky headers.

43. **A question that hides when the data is known never shows once automation fills the data.** The owner asked to
    be asked how many pages a book has whenever he starts one. It was built to appear only when the catalogue did not
    know; an automatic lookup had already filled a count, so he was never asked and could not correct a wrong count.
    The tests passed because their books were blank. *Rule:* when the person asks to be asked, always ask, filled in
    with what is known, and keep a different answer as theirs alone instead of overwriting shared data. Test such a
    question with the data the automation would have filled, not only with blanks.

44. **Every way of pointing: a finger, a mouse, a wheel.** On a computer, dragging a shelf of books with the mouse
    moved the books instead of the shelf. On a phone a swipe is the browser's own scrolling and a long press picks
    an item up; a mouse has no swipe, so the drag fell through to "pick up". The tests used a phone, or a mouse only
    to pick items up. *Rule:* test a widget that scrolls or drags with each pointer it will meet: a finger on a
    phone, a mouse drag and the scroll wheel on a computer. With a mouse, let a drag pan and holding still pick up,
    the same gesture as a long press on a phone.

45. **Never measure an image while drawing a page.** A page read each image's width and height from the image
    file to lay out a shelf. With the files in cloud storage, every visit fetched every image just to measure it.
    *Rule:* store an image's width and height in the database when the image is made, and never read
    `ImageField.width` or `.height` (or open the file) while rendering; a test can make that access fail so it
    never comes back.

46. **Whoever sees a mistake in shared data needs a way to fix it.** The owner found a wrong title on a record
    and could not change it: direct edits were open to staff and to whoever had typed the record in by hand, but
    most records were created automatically, so almost nobody could fix them, only file a suggestion that waited for
    a curator. *Rule:* let the people closest to a shared record (here, anyone who holds a copy of the item) fix it
    directly, and keep every direct change with its old value as an accepted correction, so curators can see it and
    put it back. When the people are trusted and the change is reversible, gate by a trail, not by a permission.

47. **A safety net can blind the check it backs up.** Pages were set to clip sideways overflow as a safety net, and
    the phone-width test kept measuring the document's scroll width, which the clip keeps equal to the screen. A new
    page then grew wider than the phone and the test still passed; only a screenshot caught it. *Rule:* when you add a
    safety net that hides a failure, move the check to where the net cannot reach (here, every element's own position
    against the screen width, skipping the parts that scroll on purpose), give it content that would push (a long
    list), and prove the check by running it once against the bug before trusting it.

48. **One app's whole test suite is a full regression too.** The owner's rule was: run the tests for what you
    changed, and the full regression only when asked. The agent read "full regression" as the site-wide suite, so it
    ran one app's entire suite (about 20 minutes) before nearly every push for two days, slowing every change. *Rule:*
    any whole suite counts, whether site-wide or one app's. After a change run the tests you changed, the guards and the
    browser checks for the screens you touched, then ship; run a whole suite at most twice a day, or when asked.

49. **Walk the newcomer's road as the newcomer, from the link to the first screen that pays off.** An invite
    feature had a test for every page and none for the invited person's road through them: the welcome page barely
    named the inviter, sign-in and the first form said nothing, a survey stood between joining and the friend's
    shelf, the newcomer got a different theme than the inviter, and the payoff screen looked empty because its
    pictures were still loading. The owner found it by walking his own link. *Rule:* for every way a new person can
    arrive, one browser test walks the whole road as that person, with a fresh account and a newcomer's defaults, and
    checks the payoff screen with its data actually loaded; build the road so each step names the reason to go on.

50. **Image work inside the web process: decode small, a few at a time, let go.** A background job re-reading photos
    decoded each 4000px image two or three times at once, 25 photos in a row, inside the single web worker; the host
    restarted the service for exceeding its memory. *Rule:* decode at the size you need (JPEG draft mode), close what
    you open, collect garbage after each item, take a few items per pass, keep one API client per process, and watch
    the host's memory graph after shipping such a job.

51. **Many small private images go to the browser from storage, not through the one web worker.** Twenty small
    pictures per page each streamed from the bucket through the single sync worker, one after another, so the page
    looked empty for seconds. *Rule:* sign links for the rest of the day (the same link all day, so browsers cache
    them) and let the browser fetch from the bucket in parallel; keep the app's endpoint only as the disk fallback;
    and while a picture loads, show the text it will replace.

52. **Count what a person did as they do it, not when they close it.** A reading timer wrote a sitting's time only
    when "done" was pressed and counted the day's streak only then; the owner read ten minutes, left the screen, and
    got nothing. What people do is leave: lock the phone, switch apps, put the book down. *Rule:* save progress as it
    accrues (a heartbeat every minute or two, and the moment the screen is left) and count from what is saved, so a
    closed app or a forgotten button never loses it; and make the closing button say it is only a break, with the
    reassurance that the time is kept.

53. **Test a browser API with the events the real device sends, not the ones the spec describes.** Voice notes added
    each update's final speech results to a running text. Correct by the spec, but Android Chrome resends results it
    already finalized on every update, and they grow ("I think", "I think this", "I think this book"), so every
    thought was written three or four times. The test's fake recognizer sent one clean result and passed. *Rule:* a
    fake for a device API plays back what the worst supported device really sends; and code reading a stream of
    updates rebuilds the whole from each update instead of adding to a running total.

54. **When a fact starts being written earlier, find everyone who read its absence as an event.** A celebration screen
    appeared when a request found a day "not counted before, counted after". A fix that counted the day earlier (a
    heartbeat while the user was still active) meant the request almost always found it counted already, and the
    celebration silently stopped. No test failed, because the tests never sent a heartbeat first. *Rule:* when a
    change writes something sooner or more often, search for every place that inferred an event from its absence and
    give the event its own definition; test the event along the new path too.

55. **Build an image feature against made-up photos with known answers, from a real camera.** Judge it on photos
    it was not tuned on. A cover-straightening feature had no real samples. The first generated angles were a turn
    plus a shear rather than a real camera, and the proportion formula, correct for a real camera, looked wrong on
    them; with a true 3D projection it was right almost every time. *Rule:* generate test photos whose answer is
    known with the physics of the real thing (camera projection, real-looking surfaces, something in the way),
    measure every change on one set, keep a second set aside for the verdict, keep a small set in the test suite,
    and look at the failures as pictures with the true answer drawn over the guess before changing anything.

56. **A screen test stubs every outside source, keyless ones too.** A screen test of an "add a book" page searched a
    public books API for real (no key needed, so the "blank the paid key" guard did not apply). One day the API
    rate-limited, the lookup thread was still writing at teardown, and four unrelated screen tests failed with
    "database table is locked". *Rule:* a module that drives real pages stubs every outside source in its autouse
    fixture, keyed or not; a test of the source itself replaces the stub with its own fake.

57. **The control follows the shape of the decision, not the word the person used.** The owner asked for
    "checkboxes" on every row (show, give, lend, sell); four boxes went in side by side. He came back: one box for
    show, and under it one small menu of how the item is offered, because showing is a gate and the way of offering
    is one choice at a time. *Rule:* before drawing a row of controls, write the decision as the person makes it:
    a gate is a box, one choice among several is a menu, only "many at once" is a row of boxes; and remove a
    control that sat on the row for another reason once the row's job changes.

58. **JSON inside a script tag is HTML too.** A page embedded user data as `{{ data|safe }}` inside a
    `<script type="application/json">`. `json.dumps` escapes quotes but not `<`, so a record named
    `</script><img onerror=...>` closed the block and ran in every viewer's browser. *Rule:* JSON that lands in a
    `<script>` is written with `<`, `>` and `&` as JSON escapes (one `script_json` helper, or Django's `json_script`);
    `|safe` on anything a person wrote is a finding until proven otherwise; the test puts `</script>` in a title.

59. **Members' markdown is cleaned after rendering, not trusted.** Forum posts and comments were rendered with a
    markdown library and marked safe; markdown passes raw HTML through, so a `<script>` ran for every reader,
    staff included. *Rule:* HTML made from a person's text goes through an allowlist sanitizer (nh3, bleach) before
    it is marked safe; author-only content may keep its HTML, and that exception is written down.

60. **Run the security sweep before saying "secure".** A review found its issues with a short list of searches,
    not insight: `|safe` and `mark_safe` (who wrote the text?); `json.dumps` into a page (is `<` escaped?);
    `csrf_exempt` and `AllowAny` (what gate replaces the one removed?); `redirect(request.GET["next"])` (validated
    against the host?); `==` on a secret (constant-time, fail shut when unset); the public media folder (anything
    private under it gets its own folder and a checking view); every paid API call (who can reach it, from how many
    accounts, with what daily cap per person and site-wide: instant signup plus an uncapped paid call is a bill
    with no ceiling); every login form (failures counted and locked, django-axes covers them all); public write
    endpoints (per-address throttle, and a site-wide cap on guesses at a typed secret and on any abuse cap whose
    every key the visitor can choose, such as mails sent); every writable foreign key in the API (does it route
    the row, or point at someone else's row? mistake 166; is every create check repeated on update? mistake 167; what may an author still change once someone decided on the row, wherever that decision is written? mistakes 168, 169); headers (CSP, nosniff, frame options); and the tree for key shapes.
    *Rule:* keep the list, run it at every launch, and write a failing test for each finding before fixing it.
    Run each item in the sprint that creates its subject, not only at the end: the sprint that adds a paid call
    checks that call's daily caps, and the sprint that copies another app's look runs the screen checks (contrast,
    tap targets) on the copy. Found at the end, both are already built into everything around them.

61. **A new form control runs the narrowest-phone test the day it ships.** A select went out with 14px text; on an
    iPhone any field under 16px zooms the page in when touched, then the page slides sideways: a failure an earlier
    rule had already closed. The sprint ran its own tests, not the all-widths phone sweep that enforces the rule,
    which caught it a day later in another sprint. *Rule:* any change that adds a field, select or text box runs the
    narrow-phone sweep before it ships; a rule enforced by a sweep is only enforced when the sweep runs.

62. **"Sent" is what the mail backend said, not what the code hoped.** A screen told an admin "sent" for access
    mails that never left: the send used `fail_silently=True` inside a `try` that returned `True`, so a refused send
    read as success. A second screen that granted the same access sent no mail at all, and the client was pointed
    at it without anyone walking it first. *Rule:* show "sent" only from the backend's answer (`send_mail` returns how
    many went); test a refused send and check the screen says so; route every way of granting access through the one
    function that also sends the mail; and before pointing a person at a screen, walk it as them, to the mail in
    their inbox.

63. **Mark each item handled by its id; never infer "handled" from time.** An AI agent answering client mail on a
    timer counted a mail as new only if it was later than its own last reply in the thread. A mail that arrived while
    it was still working was older than the reply it then sent, so it was skipped for hours. Its heartbeat, written
    only when a run started, also went stale during a long job, and the watchdog reported a busy agent as dead.
    *Rule:* a worker on a queue writes down the ids it takes at the start and marks each one done (a mail label, a
    status column) only after the work is really done; "new" means "not marked". A heartbeat beats while busy too,
    or the watchdog cries wolf and the real alarm gets ignored.

64. **A one-time link lets its own holder back in, and every door that grants access sends the mail.** A
    patient's one-time sign-in link checked "used or expired" before "is this already theirs", so the person who
    opened their own link twice (a refresh, a back button) was refused. And the first path that granted a role
    created the invitation and sent no mail, because the mail function was written a sprint later. The refusal
    tests, written first, caught both. *Rule:* ownership first, validity second: the owner coming back is a quiet
    success, and the second visit is tested for the owner and for a stranger. Every path that grants access,
    including the first one built, goes through the one function that also sends the mail, and a test counts the
    mails per path. Two browser-test notes: a page's inner text carries the stylesheet's upper-casing, so compare
    lower-case; and a list of languages written in their own scripts is not the page's language, so leave option
    labels out of an "English only" check.

65. **A middleware is placed by what it reads; a sweep knows its own alphabet; a row of tap targets is sized by
    the thumb.** A middleware that read a session key was put first in the chain out of habit, before the session
    and the user existed, and silently did nothing until three tests said so. The same day, the "every class the
    markup uses is defined" sweep failed on a class with an underscore its regex did not allow, and a chart put
    eight 34px teeth in a row on a 320px phone. *Rule:* a middleware that reads the session or the user goes after
    the session and authentication middleware, with one test asserting through a real request that the state
    reached the view; a sweep over names matches the alphabet the stylesheet allows (letters, digits, `-`, `_`);
    and when a row of targets does not fit the width at 44px each, it scrolls in its own box rather than shrinking.

66. **A page in another language than the site prints its dates in the site's language.** An English app on a
    site whose default language is Hebrew showed comment dates with Hebrew month names. The "every screen is
    English" test passed, because the pages it read had no comments, so no date was on them. *Rule:* an app whose
    language differs from the site's default switches its own language on in its base template, for the whole
    page; and the language test puts every kind of localised value on the page first (a date, a number, a
    plural), because an empty page proves nothing about them.

67. **A grid item needs both a row and a column, and a track needs `minmax(0, ...)`.** Two grid bugs, each passed
    by every test and caught only by a screenshot. Two items given the same `grid-row` and no column made the grid
    open a second, implicit column, and a card fell apart into two. A one-column grid whose track was plain `1fr`
    grew to fit a long `git clone` line and an unbroken link, and the page slid sideways at every width. *Rule:*
    when you place a grid item explicitly, place it on both axes (`grid-area: 1 / 1`); size tracks with
    `minmax(0, 1fr)` and give children `min-width: 0`; let long commands scroll in their own box and long links
    break. Then look at the screenshot: markup tests cannot see layout.

68. **A change of content is a screen, not a deploy.** To swap one picture on a live card, the AI prepared a data
    migration so the next deploy would replace it, then proposed an API token so it could call the live API itself.
    The owner stopped both: content belongs to whoever owns it, and they need a screen for it. *Rule:* every piece
    of content a site shows has an edit screen in the site for its owner (for content only the owner edits, a form
    only they see), covering every field, pictures included. A deploy is for code; a migration seeds day one and
    never changes content after it. Asked to change content, point the owner to the screen, or build the screen.

69. **Poll from the oldest unfinished item, and say what the work is doing.** A chat page polled for "messages
    after the newest one on screen". When the person sent a second message while the first answer was still being
    built, the first answer finished later and was never asked for again: it said "Building" forever, and the person
    asked how to know it was not stuck. *Rule:* a page that polls a list asks from its oldest unfinished item, and a
    test finishes an older item after a newer one exists. Long work shows its current step in words, how long it has
    been running (counted from the server's clock, since a phone's clock can be off), and a line once it is slower
    than usual; whatever is ready shows as soon as it is ready.

70. **A heavy outside program gets a whole-group kill, a memory ceiling and a recipe.** *Rule:* when an app runs
    an outside program, start it in its own process group, kill the whole group at the time limit, and give it a
    memory ceiling well below the server's; a test proves a child of the program dies too. Time the heavy but common
    request, not only the simple one. When an AI is told "avoid X", also tell it the fast way to do what X does. A
    long job keeps a log the person can open: each step, when, and what failed.

71. **A live update moves everything that depends on it.** *Rule:* when a page updates something without a
    reload, list every control that depends on it and update them all. The browser test uses that control after the
    live update, not after a reload, and checks that no id is used twice on the page.

72. **A test that needs the real function keeps it before the fixtures stub it.** *Rule:* when a test file
    replaces a function for every test, a test that must reach the real one keeps a reference to it at import time.
    A cached lookup never keeps an empty answer.

73. **A new program for the server is proven on the server.** *Rule:* when you add or upgrade a program the
    server runs, the deploy runs a real job with it (not just `--version`) and falls back to the last version that
    worked. A test on your own computer proves nothing about the server's libraries.

74. **A checker runs over real outputs before people see it.** *Rule:* a heuristic that judges a person's work
    (and can be wrong) runs over a corpus of real outputs before it is shown, and every alarm there is looked at by
    hand. Hand-made test cases miss the false alarms. A finding that is not certain is a note, not a warning.

75. **A hand-off is tested through its reader's channel.** *Rule:* when you build a way to hand data to
    someone (an AI, a person, a script), test it through that reader's own channel, not only that the data was sent.
    An AI that reads mail through a connector may not open attachments. Write code that has escape sequences
    with the file editor, not through a shell heredoc.

76. **A multi-file edit checks every anchor before it changes anything.** *Rule:* a script that edits several
    files first checks that every piece of text it replaces is there, once, and writes nothing unless all of them
    match. Otherwise one stale anchor leaves the work half applied.

77. **A commit is gated on the test result, not on its output.** *Rule:* when a command runs the tests and
    then commits, the commit depends on the tests' exit code (or on "failed" in the summary), never on a pipe that
    prints the result: `pytest | grep && git commit` commits even when tests fail. A test that fails once and then
    passes is written down, not forgotten.

78. **Test a control in the state people use it in.** *Rule:* test a control right after the action people do
    before it (a reset button right after a drag, while things still move), not only once everything has settled.
    And when the owner is the one who sends something (an invitation), ask how they send it before building the
    sending: a form for an email address is no use to someone who shares links on WhatsApp.

79. **A phone photo is turned upright before anything else.** *Rule:* every script that reads a phone photo
    applies its rotation marker first (in Python, `ImageOps.exif_transpose`); otherwise it shows, and goes to an AI
    model, on its side. And look at screens as pictures at a phone, a tablet and a computer width, not only test that
    nothing scrolls sideways.

80. **Stand-ins take `**kwargs`; typed values skip range inputs.** *Rule:* a test stand-in that replaces a
    function accepts `**kwargs`, so adding an option to the real function does not break every test at once. And a
    value a person typed is sent as typed: a browser range input quietly clamps its value to its own minimum and
    maximum.

81. **Model the object first; send "cannot be right" findings back; say the limits.** *Rule:* an AI that
    builds something around a real object (a case, a holder) first models that object in one fixed frame and
    derives everything from it, never placing features by eye. A check that says "this cannot be right" (parts
    overlap) goes back to the model to fix before the answer, like a build error. A ray-casting geometry test
    starts a hair off the point, or a vertex on the other part's face reads as inside. And the product says
    early, in its own words, what it does not do well and where to finish the job instead.

82. **An automatic check is a speaker too: mark it, give it the history, let it see.** *Rule:* when your
    code adds its own instruction to an AI conversation, mark it as coming from the system and say which
    message sets the reply's language, or the AI answers your instruction instead of the person. Give a
    checker the earlier requests in short form, not only the last one, and show it a view in which the
    thing it checks is visible. Run every new kind of item through all the existing checks, and test a
    conversation feature with a follow-up turn in a language other than English.

83. **The device first, and a sibling app's decision stands.** *Rule:* before paying a service for a
    capability (speech to text, a camera, location, sharing), check what the person's device already does
    for free, and check what another app in the same repo already decided about the same question: that
    decision stands unless the owner says otherwise. If a paid path is kept at all, it is a fallback behind
    a switch that is off by default.

84. **An approval with open questions left unanswered is not an answer to them.** The owner approved a data model
    that ended with three open questions, without answering them; the defaults were built, and one of them (a kind
    of card the owner never wanted) came back as a correction once the app was live. *Rule:* when a document is
    approved with its questions unanswered, ask those questions once more, in one short message, before building
    on the defaults; and the screen's tools (search, filters) fold behind a button on a phone from the first build,
    so the content is what the person sees first.

85. **Something every app must show comes from one list, guarded by one test.** The owner wanted every official
    app on the site to carry the same "more apps" menu, and a newly official app to appear in all of them. Each app
    has its own hand-made frame, so a copy in each would drift the first time one was forgotten. *Rule:* keep the
    list in one place, hand it to every frame (a context processor), let each frame draw it in its own look, and
    write a test that fails while any listed app lacks it. An app's own "no link out" test removes that one block
    and checks the rest unchanged.

86. **A test run owns the tree it reads.** A long suite ran in the background while the next sprint went on
    in the same working tree. A route was added before the view it named existed; the framework loads routes
    on the first request, which came after the edit, and dozens of unrelated tests failed and had to be
    rerun. *Rule:* while a suite runs, change nothing it imports or renders (the app's code, templates, static
    files). Work meanwhile on docs, on new files nothing imports yet, or on another app; if a file it reads
    must change, stop the run and start it again. And a multi-line code patch goes through the file editor,
    never a shell heredoc (mistake 22 again: it mangled a regex into a control byte).

87. **Look at the phone page before calling a screen done; make what you find measurable.** A screen contract
    passed at five phone widths (overflow, field sizes, tap targets, contrast) and the owner's first word was that
    the site did not open nicely on the phone: the top bar wrapped into three ragged rows, links drifted away from
    their names, empty boxes left gaps. A contract measures what has no taste in it; it cannot measure ugly.
    *Rule:* before a screen is done, take a full-page screenshot on a real phone profile at a narrow width and a
    common one, and one on the desktop, and read each top to bottom for wrapped bars, controls that drifted from
    their text, empty boxes and lonely buttons. Turn every flaw found that way into a line in the contract (the bar
    is at most two rows on a phone; brand and sign-in share a line), so it cannot come back unseen.

88. **Escape through the framework; open the third-party URL first; no backslash through a heredoc.** A page
    received its data as `json.dumps(...)|safe`, where a `<` in a value would have closed the script tag; a map
    was built on a free tile service that had started demanding an API key, seen only in the first screenshot;
    and two patches sent through a shell heredoc turned a backslash-n into a line break and an octal escape into a
    control byte. *Rule:* data rendered into a page goes through the framework's escaping helper (Django's
    `json_script`), never a raw dump marked safe, and the sprint that adds it greps for `|safe` before its own
    tests; a third-party endpoint is opened in the browser or fetched before code depends on it; a patch that
    contains a backslash goes through the file editor, never a heredoc.

89. **A template fallback is resolved whether or not it is needed.** A page chose between two relations with
    `{{ a.x|default:b.y }}`; the template engine resolves a filter's argument before the filter runs, so a row
    whose `b` was empty raised inside the template and the whole page failed. The line had sat on another page
    for an epic, where no test rendered both shapes of row at once. *Rule:* choose between two relations with an
    explicit `if`, never with a fallback filter's argument. A page that lists rows of mixed shapes is tested with
    every shape on it at once. And text in another script going into a shell on Windows goes as a script file run
    in UTF-8 mode, never through the shell's standard input, which mangles it.

90. **Compose a document before you draw it, and promise things about the composition.** A generated file
    (a PDF, a printout) came with a promise: one part of it must never contain certain strings. Testing that on
    the drawn file means parsing it, and right-to-left text comes back reversed, so the promise was tested on a
    plain list of text blocks that the drawing step reads afterwards. The first run of that test failed for a
    good reason: one of the secrets was a single character, which is in any text, and the content was fixed to
    say a sentence, not the test loosened. Two small ones from the same week: a text field was double-spaced
    because the template made paragraphs out of blank lines and the stylesheet kept them again, which only the
    screenshot showed; and a sweep over a script matched every string with the class prefix and so failed on
    element ids. *Rule:* a document is built as content first and drawn second, and every promise about what it
    says is tested on the content. A secret that must stay out of a page is at least a word. A text field gets its
    line breaks from exactly one place. A class sweep over a script matches the calls that apply a class, never
    every string that starts with the prefix. And the sprint that adds a private-files setting adds the ignore line
    for that folder the same day, not when the first upload arrives.

91. **Declare a control by the shape of the answer, scope the generic input rule away from boxes, and give a file
    its parent before it is named.** An editor built from model forms drew a one-line field as a text box because
    the column was a long-text column; the stylesheet's rule for text inputs also sized the radios and boxes of the
    first choice field, which only the screenshot showed; an upload named after its parent record landed in a
    `None` folder because the form saved the file before the view set the parent; and two tests used the
    superuser as "a stranger", who by the app's own rule sees drafts. *Rule:* a model form names a widget for every
    field whose shape differs from its column. The day a choice field appears, the generic input rule is scoped
    away from radios and boxes and the page gets its phone screenshot. A file named after its parent is saved
    through a form whose instance already carries the parent. The test's stranger is a plain account, never the
    superuser.

92. **A secret set on the host is proven in the running service before anything leans on it.** After a first
    release, a token was written to the hosting platform's environment through its API, and an old note said that
    change redeploys the service. It did not: the process kept its old environment and refused the token. A
    one-request probe run before the data migration caught it; a deploy was started by hand and the probe passed
    before the rows travelled. *Rule:* after setting a secret or a variable on the host, send one request that needs
    it and read the answer before any step depends on it. A note about a platform's side effects is a hint to
    verify, not a step to skip, and a note that proves wrong is corrected the same hour.

93. **A helper shared by pages and the API reads only what both requests carry; a hidden legend is not hidden; a
    screenshot proves itself.** A change logger written for the REST layer read the framework's request wrapper and
    crashed every page that reused it, until the page tests ran. A visually hidden `legend` inside a fieldset sat
    outside the page and made the phone layout wider; after the fix a dev server started without auto-reload kept
    serving the old template, so the next screenshots still showed the bug. *Rule:* a helper used by pages and the
    API reads only the plain request's fields, and one page test drives it. A hidden label for a group of controls
    is an `aria-label` on the group, never a visually hidden legend. A screenshot proves itself: the server was
    started after the last edit and the picture shows something only the new code has. A number shown to people
    comes from a normalized decimal, and a "waiting for you" rule names the states in which the thing can still wait.

94. **The environment that runs the tests installs the candidate's requirements first.** A sprint added a library to
    the requirements file. The developer's tree had it and every test passed there; the release train, which tests
    in its own clone with its own virtualenv, failed ten tests with "No module named ...", and the next team's train,
    queued behind it, was about to fail the same way on a package it never touched. The train's setup had installed
    the requirements once, and nothing installed into that environment afterwards. *Rule:* a new requirement is a
    change to the environment, not only to the code, and the process that ships it owns both. Any environment that
    runs tests on a candidate (a train, a nightly, a CI job, a bot's clone) installs the candidate's requirement files
    before anything imports them: a hash of the files against the one last installed, pip only when they differ,
    and a refused install fails the run and says why before any test starts. "Requirements changed, run
    everything" is only half the rule.

95. **A reader of other people's files runs in a child process with a cap; a batch job's first production run is
    one item.** The first production run of a text extraction answered 502 on every call: one 3 MB spreadsheet,
    parsed as a whole XML tree inside the single web worker, took the small instance's memory, the worker was
    killed, and every retry began with the same file. In development the same batch had taken 200 seconds on a PC
    with memory to spare and never hinted at it. *Rule:* anything that parses uploaded files (PDF, spreadsheets,
    Word, images) runs in a child process with a time limit and, where the platform allows, a memory cap; a crash
    or a timeout becomes a note on the row, the web worker lives, and the queue moves past the bad file instead of
    retrying it forever. Parsers of uploaded XML stream and drop what they have read. The first production run of
    a batch job is one item, watched, before the batch. A measurement in development says how fast a reader is on
    the PC, not whether it fits the production instance.

96. **A cleanup on a shared database names its rows.** Turning off the screenshot accounts after a sprint, one
    blanket update on "every account ending in the test domain" caught dozens of demo accounts that other work
    keeps on the shared development database; the count gave it away and the rows were restored within the
    minute. *Rule:* on a database other work shares, a cleanup names its rows (an explicit list of accounts or
    ids) and prints the count before it writes. A pattern that can match more than the rows you made is a bug,
    not a shortcut, and a count that surprises you is read before anything else runs.

97. **Generated pages are read as pictures; bidi is decided per string; the pen records what it draws; seeded
    content is rewritten only by name.** A set of printable worksheets drawn as vector graphics by code printed a
    bit pattern backwards (the right-to-left pass laid its spaced digit runs in reverse), drew boxes for two
    symbols the shipped font does not have, and put a label on top of its own arrow; only rendering every page to
    a picture and reading it found them. A new kind of attachment then took one of two code paths and produced an
    empty cover page. And seeded content that already existed in production had to be rewritten for the first
    time. *Rule:* a string without a right-to-left letter skips the bidi pass. A symbol outside the shipped font is
    drawn as a shape or left out. A document generator records the words it draws through the same pen it draws
    with (a pen without a canvas records only), so the content tests read generated pages too; geometry that
    encodes an answer is tested right at the answer and wrong everywhere else; and every generated page is
    rendered to a picture and read before the work is called done, because a bounds check cannot see overlap. A
    new kind of attachment runs through every path that handles attachments before its first render. Seeded
    content that already exists in production is rewritten only by an explicit flag that names the record, on the
    owner's word, through a deploy line removed on the next ship; it keeps the row and bumps its version.

98. **"Newest first" is a tiebreak away from a coin toss.** A list ordered by its creation time alone passed its
    "the newer row comes first" test on the development machine in every run, then failed on the release machine:
    there the two rows were created in the same clock tick, tied on the timestamp, and the database returned the
    older one first. A timestamp is not unique; one operating system hands out the same value for several
    milliseconds, a test fixture inserts rows faster than the clock moves, and a bulk insert gives them all one
    instant. *Rule:* every ordering by a timestamp carries the primary key as its tiebreak, in the model's default
    ordering and in every explicit ordering a screen depends on. A test that asserts an order must pass when every
    row shares one timestamp; if it cannot, the order it tests is not the order the code promises.

99. **Generated pages are read by meaning, with a tag walk, and a parser ships with its count.** An import read a
    few dozen pages that had each been generated on their own, with their own class names, by one page's class
    names: it kept names and links, silently dropped the metrics, publications and prizes, and took section
    headings for people. Its test, "it runs twice and the second run changes nothing", was true of a parser that
    read almost nothing. The second attempt started with a regex that stopped at the first closing tag, so a
    wrapper swallowed its children and a label's value sat invisible beside it. *Rule:* pages generated separately
    are read by what they say (a person is a name with a title, a metric is a number beside its word, a prize is a
    badge-like line that starts with the word), with a real tag walk, never a regex that ends at the first closing
    tag. A parser over a corpus ships with a count test against the real corpus (at least what was measured by
    hand) and a sample test that pins a few known rows exactly, and the builder reads a handful of parsed rows next
    to their source before landing them. An import fills only what is empty and never overwrites, so a better
    reading can run over a worse one. Idempotence proves nothing about coverage.

100. **Walk the job as the role, with the printer in the room.** A printable kit shipped exact and tested, and
    the first look as its user found it hard to use: one file mixed two kinds of paper and multiplied itself by
    the number of copies, so the printer could not be loaded right nor told "4 copies"; the one question was asked
    twice; the page had seven sections and no order of work; and the answers were open to anyone signed in,
    including the people they were meant to be hidden from. Nothing was broken; the spec was written from the data
    outward, not from the user's day inward. *Rule:* before a screen for a role ships, walk that role's job start
    to finish with the physical world in it: what they hold, which machine they use and what it cannot do, who
    else is in the room. One question is asked once. A document people print is split the way the printer needs
    it (by paper, by copies), not the way the data is grouped. "Who may see this" is asked per page against the
    people it is for, never inherited from the site's sign-in. A flow test proves a flow completes; only the walk
    proves it is the right flow.

101. **A gate hands out rights, so ask the approver what they hand out.** An approval door went up as a yes/no
    question (may this person come in?) and the owner asked the next morning for two levels behind it, because the
    next epic was for one kind of approved person only. The backlog already said so; the gate and the epic were
    never read together. *Rule:* when one person approves others, ask at design time what the approver hands out
    with the approval: which rights, how many levels, whether a level changes later. Read the next epic's audience
    against the gate's audience before the gate ships. The level is chosen on the approval screen in the same
    click and changed on the same screen later; a yes/no door with rights on a second screen costs the approver a
    second visit per person.

102. **Research by agents lands through a review, and a page address is unique where the page looks.** Several
    agents researched one subject each into files, and a loader landed them. Every number, year and prize is read
    against its source before landing; anything counted, inferred or vague is dropped and stays a visible gap. The
    loader fills only empty fields. The field a URL resolves by is unique over the URL's whole scope, not per
    parent, and every new row's page is rendered after a bulk landing. Parallel agents share the network's quotas,
    so one agent does the rate-limited API work or a backfill runs after the reset.

103. **One Count per to-many relation per query.** A summary list annotated several related counts on one query.
    On thin test data it was instant; on real data the joins multiplied into millions of rows and the server timed
    out. *Rule:* count each to-many relation in its own grouped query and merge in code; never stack counts over
    different relations on one query. A summary screen gets a query-count test, and after a bulk data load every
    screen that aggregates the new rows is timed.

104. **A markdown field renders as markdown everywhere, and third parties are checked live.** Text stored as
    markdown was shown as plain text, so asterisks and dashes reached the page, and a map showed a provider's
    "access blocked" tiles because the site sent no referrer. *Rule:* a field declared as markdown goes through the
    app's one sanitized renderer wherever it is shown, with a test that finds no raw markup on the page; screenshots
    are read for stray markup too; a page that loads a third party is opened live after a deploy, and its requests
    carry what that party's usage policy asks for.

105. **Imported knowledge is unverified until each fact is checked.** Facts imported from a document that was not a
    primary source (one an AI helped write) reached the public site with a source line that made them look checked;
    a later recheck found invented people, prizes, papers and numbers. *Rule:* such a document is not a source: each
    fact is checked against a page that states it before the public sees it, or is shown as unchecked. A recheck
    returns corrections by row id quoting the current value; the applier changes a field only while it still holds
    that value, hides before it deletes, and logs every change. Numbers about people come from the one database that
    states them, fetched centrally.

106. **A step that saves through its own copy leaves the caller's copy stale.** A function loaded a record fresh,
    changed it and saved it, while the caller kept its older copy and acted on it next as if nothing had changed.
    Code that reloads on every request never sees this; a caller holding one object across two calls does.
    *Rule:* a function that saves through a copy it loaded itself refreshes the caller's object before it
    returns, or takes only an id and returns the fresh object. A test that holds the object across two calls is
    the test for it. Read a screenshot against what that state should show, not only for breakage.

107. **Something that only attaches to a record never creates the record.** A load added a prize for a person whose
    stored name was spelt differently, and a metrics pass matched people by name while its source spelt them
    another way. Each made a second copy of the same person on the public site. *Rule:* match by a stable id
    before a name. An entry that only attaches data (a prize, numbers, a link) to someone not found is reported as
    unmatched, never made into a new record. After a load that adds people, look for empty rows and same-id pairs
    before publishing.

108. **Look for the harvesting interface before scraping, and let a partial list confirm only.** Sites that block
    automated page reads often publish a machine interface for harvesting (OAI-PMH, a public API) that returns the
    same official data. *Rule:* use that interface first. A partial official list confirms that someone is on it and
    never proves that someone is not. Match records about a person by a registry id when one exists, and show on the
    page which source confirmed the fact and when.

109. **A guard for a rare case is tested where the case happens.** Cards printed in a shuffle had a guard against
    the shuffle landing in the right order. The test used one seed per count; none landed in order, so removing
    the guard left it green. *Rule:* test a guard for a rare case (a random result that must not happen, a
    collision, an empty pick) with inputs where the case does happen: many seeds, or an input built to force it.
    Then remove the guard once and watch the test fail.
110. **An AI that changes things is told its limits and its last action.** A writing assistant that could change
    only text was asked for pictures; it wrote "diagrams" out of arrows and brackets and said done, and when told
    "I don't see it" it invented a cause and proposed the same thing again. Nothing in its prompt said what it
    could change or what had happened to its last proposal. *Rule:* the prompt names exactly what the AI can
    change and says nothing else exists; a request outside that gets a plain sentence and the nearest thing it
    can do, never a substitute handed over as the thing asked for. Every turn carries the state of its last
    action (applied, waiting, declined, and what it was). A question the user does not answer is not asked
    again. Read the first real session of a new AI feature turn by turn, looking for the request it could not
    meet.
111. **Text that lands in another renderer is checked for what it can show.** Arrows and box lines written by a
    model went into a PDF whose font had no such glyphs: the change printed as blank lines, and every test
    stayed green because the tests read words, never glyphs. *Rule:* when text written in one place is rendered
    in another (a PDF font, a terminal, a label printer), check in code what that renderer can show: a coverage
    check against the font, a fallback for the common cases (a symbols font, run by run), a named warning for
    what remains, and a test that renders the awkward characters and reads the result back.
112. **Code that touches a process-wide registry is tested with the other tenants already there.** A PDF module
    registered its fonts only when its main font was missing from the registry. Alone, its tests were green;
    in the full run another app had registered that font first, the new symbols font never got in, and six
    tests failed on the release train. *Rule:* anything that writes to a registry shared by the whole process
    (fonts, signal handlers, codecs, global caches) registers each item on its own, never behind "if the first
    one is missing", and has a test that fills the registry the way a neighbour would before calling it.
113. **A change to what every page shares runs the test of every screen.** A sign-in page that tucked the password
    behind a link, and a menu wrapped in a sticky box, each broke the slow browser test that walks every screen; only
    the tests near the change had run, and the break was found a sprint later. *Rule:* when a change touches the base
    template, the menu, the sign-in or the shared CSS, run the app's whole-screen browser test before committing, even
    when it is the slow one.
114. **A new kind of content is shown everywhere its parent is shown.** Drawn figures were added under a page's text
    and rendered in the printed PDF only; the web page, the editor and the assistant's own proposal still showed
    the words without them, so the user applied four figures and said "I don't see it". *Rule:* when a sprint
    adds a new kind of content under an existing thing, list every screen that shows that thing and put the new
    content on each in the same sprint, as a picture when it is a picture; "it is in the PDF" is not shown.
    Design the content from the user's side (what the picture of the idea looks like in their world), not from
    the generator's (what the fields can hold).
115. **Insert above the decorator, not above the def.** A new view was inserted above a file download with the edit
    anchored on the download's `def` line; its sign-in decorator stayed put, now decorating the new function, and
    the download opened to anonymous visitors. Earlier door tests caught it in the full run. *Rule:* when inserting
    code above a decorated function, anchor the edit on the decorator (or the blank lines above it), never on the
    `def`, and read the diff for a decorator that moved; every route that serves a file or a private page keeps a
    test that an anonymous visitor is turned away.
116. **Search for a CSS class name before you use it.** A new admin row reused two class names that already meant
    something else in the same stylesheet. The later rule won, so the rows were drawn as cards and a form spilled off
    the phone screen; every test passed, and only the screenshot showed it. *Rule:* grep the stylesheet for a class
    name before giving it to a new element; if it exists, choose another name or scope the rule under the screen's
    own class, and look at every new screen in a screenshot at desktop and phone width before calling it done.
117. **A commit runs the whole-app checks, not only the nearby tests.** A page used a class that had no style rule.
    The app has a test that every class used is defined, but only the tests near the change were run, and since
    every commit is ready to ship, the next release failed on it. *Rule:* before committing a template or style
    change, run the app's whole-app checks (every class defined, every screen renders) as well as the feature's own
    tests.
118. **An AI that changes things sees its output the way the user does.** A writing assistant read database fields
    while the user read printed pages: it applied diagrams made of arrows that the right-to-left print turned
    around, wrote a grid the user had to fill in as sentences, doubled a heading the page already wrote, and put
    its pictures a page away from their words, saying "done" in good faith each time; a review of the transcript
    missed it too, until the pages were rendered. *Rule:* when a model edits something a person sees rendered,
    the rendered result goes back into every turn as pictures, next to deterministic facts about it written in
    the model's language (what is doubled, what is drawn with characters, what is prose that should be a figure);
    the same checks run before a generated draft is saved; and when a real session is reviewed, render what the
    user got, not only the words.
119. **A vague complaint audits the product and ends with a proposal.** Asked to go over the output because
    "there are errors", the assistant audited its own earlier sentences and listed observations with no changes;
    asked why a page was unclear, it asked which page before looking. *Rule:* "check this", "something is wrong"
    and "it is not clear" are answered by looking at the product with the checks in hand and ending the same turn
    with the change that fixes what was found; an answer with no changes while problems are known is sent back
    once with the facts; a question back before looking is wrong; and anything the user still has to approve is
    pinned where they look, not mentioned only when asked.
120. **A long job's disk use is bounded per unit, not per job.** A pipeline kept every stage's lossless
    intermediate for the whole job and would have filled the disk a few hours in; the short test clips never
    showed it. *Rule:* before a job that runs for hours, compute the peak disk use per unit of work (one shot,
    one batch) and fold each unit to its final form before the next starts, so the peak is one unit's worth and
    independent of the job's length; measure it on the first unit and log the number.
121. **A running job reads its scripts from disk; do not edit what it will read next.** A worker script's
    default was changed while a long run was in progress, and the run started processing later units with the
    untested method. *Rule:* while a long run is in progress, nothing it loads per unit is edited in that
    checkout (work on a copy, a branch, or wait); every choice a run depends on is spelled out explicitly in its
    configuration, never left to a code default that may move; and a run's record names the method it used.
122. **Never invent pixels at an edge; crop to what is covered.** To hide a wobbling border after stabilization
    the first fix filled the gap from neighbouring frames, and a frozen strip appeared whenever the correction
    held an offset for a while. *Rule:* where content is missing, remove the region (crop to what most frames
    cover, bounded, then pad back) rather than synthesize it; measure the border from the transform itself, not
    from guesses about the content; and compare the result frame by frame on a zoomed edge before adopting it.
123. **A key that only chooses a code path stays out of the cache fingerprint.** Spelling out a default
    explicitly in a configuration changed the fingerprint of every cached unit and forced hours of recomputation
    with identical results. *Rule:* a cache key hashes what changes the output; a mode switch is carried by an
    implementation tag chosen by the mode, so that writing the default out loud, or renaming it, never
    invalidates work that would come out the same.

124. **Content an AI writes for people to learn from carries a source for every fact.** A chapter for teachers
    was written from the model's memory; when the facts were checked, several were wrong or overstated (a famous
    anecdote told differently by its own source, a cause the official report never named, a standard that only
    an encyclopedia named, a unit with a different official meaning). *Rule:* nothing factual is written from
    memory. Each date, name, number, standard or historical claim is checked against an authoritative page that
    states it (the original paper, the standards body, the official report, a museum or university) and cited
    next to the fact, with a numbered source list at the end; a claim that cannot be found is removed or marked
    as unchecked. Facts computed from your own data need no source. When helpers gather the sources, open the
    most important ones yourself and confirm the quotes, and check that every link in the list opens.

125. **Every piece present is not the whole right: check the output's totals against the input.** A long
    output was assembled from hundreds of finished pieces by plain copying. Every piece was there and every frame
    counted, yet the result was six percent shorter than the input, because each piece carried its own slightly
    different clock and the joining tool did not reconcile them. The run's own check counted pieces and passed.
    *Rule:* the check that closes a run compares a property of the whole with the same property of the input
    (running time against running time, a sum against a sum, a count against a count), not only the presence of
    the parts. When pieces are joined without re-encoding, every piece is first written on one shared clock or
    unit, and older pieces are converted onto it before the join.
126. **A killed job leaves leftovers; each worker clears its own before it starts.** A helper wrote a cache file
    next to its output and deleted it when it finished. A run was stopped halfway, the cache stayed, the next run
    rebuilt the input, the cache no longer matched it, and the worker quietly passed the unit through unchanged.
    *Rule:* a worker deletes any leftover of its own earlier attempt before it begins (cache, index, partial
    output, lock), and says so in its log. Cleanup only at the end is cleanup that a kill skips.
127. **The first full-size run finds what the sample cannot; plan it, measure it, and replace the estimates.**
    Thirty-second samples passed for days; the first full run found two bugs that only appear with hundreds of
    pieces and an earlier interrupted run, and produced the real figures (time, peak disk, output size) that three
    estimates in the docs had stood in for. *Rule:* a full-size run is a scheduled step of the work, not a thing
    the user does first. After it, every estimate it measured is replaced in the docs, the checks and the
    thresholds, with the date and the conditions, and the "honest status" says what the run found.

128. **Test a learning activity from the printed output, and check every hint against the real data.** A paper
    puzzle was checked against the code that generated it, and a hint survived that referred to a value the
    puzzle can never produce. *Rule:* before publishing, solve the activity the way a learner would, reading the
    final printed pages (not the generator's data), and walk each hint and answer against what the learner will
    actually see. In explanations written in one language for a technical field, put the field's English term in
    parentheses where each term is defined, since that is the word practitioners use.

129. **The action an admin comes for sits on the page they land on.** A search to find a person and give them
    a role was built, tested and shipped, one click inside the admin's landing page; the admin opened the landing
    page, saw no search, and concluded the feature was missing. *Rule:* for each admin task, name the page the
    admin lands on and put the task's first control there (a search box, the main button), not behind a link to
    another screen; test that the control is on the landing page, above the summaries.

130. **Before code depends on another program's output, see that output once, for real.** A supervisor that runs
    an AI agent from the command line parses the agent's result (did it stop on its turn limit, did it hit a usage
    limit) and was tested only against fakes written from memory of that format. *Rule:* before the parsing code
    is trusted, make one tiny real call (the cheapest model, one turn) for each outcome the code branches on that
    can be produced cheaply, compare the real output with the fakes, and fix the fakes to match. Feed the prompt on
    standard input, not as an argument, so a program that waits for input can never hang the run.

131. **Do a setup step the way the project already did it, before asking.** The AI asked its person to create an
    access token and set it on the host for a new app, though two earlier apps had done exactly that from the same
    machine. *Rule:* before asking about a setup step (a token, an environment variable, a scheduled job, a
    deploy), look for an earlier app in the project that did it and repeat that method; ask only for a decision
    that is really the person's.

132. **New data is not done until the code that reads it uses it.** An import filled a mapping table in a shape
    the calculation skipped, so the import would have looked finished while changing no result. *Rule:* when
    you add data meant for an existing calculation, read the code that consumes it, and add one test where the
    new data, from the import's own output, moves the calculation's result.

133. **A table with a year column is summed one year at a time.** A dashboard added up a per-year table over
    every year up to the chosen one, so a subject researched for two years counted twice; its test had only one
    year per subject. *Rule:* when you aggregate rows that carry a year, pick one year per subject first (the
    one the page asks for), and give the test at least two years for one subject.

134. **A pipeline whose producer is an AI agent is ready only after one real run.** The agent's instructions
    and the server that accepts its output were tested apart, each against examples written by hand, and the
    first real answer was rejected over a format both sides understood differently. *Rule:* before calling an
    agent pipeline ready, run one real task end to end, and keep what the agent wrote as a test fixture for the
    server's checks.

135. **Size an AI agent's research task by its source, not by its cells.** Agents given a handful of cells each
    spent most of their budget finding the one table that answered all of them, and read only their few rows;
    budgets set by guess left the machine idle for hours; a run stopped by a usage limit lost everything it had
    found. *Rule:* one task reads a whole source for every subject it covers; the agent saves its answer as it
    goes, so a stopped run still delivers; read the reset time from the real limit message; and set the limits
    from the first real night, to the owner's split between what may run while they sleep and what runs beside them.

136. **Before adding a model, read what the approved data model says about it.** A feature shipped with a model
    of its own while the approved data model already defined one with that name and a richer shape; the work
    started from a one-line summary and the existing code. *Rule:* before adding a model, search the data model
    document for its name and build what it says; each backlog item names the data model section it builds.

137. **A field that has always been empty is a contract.** Results gained a field the code had never filled, and
    every existing page read "empty" as a meaning (the whole, the default). Filling it on the existing rows would
    have silently dropped data from all of them. *Rule:* before filling a field that has always been empty, list
    every reader of the model and what it assumes; prefer extra rows or a new value over changing what existing
    rows mean.

138. **A pipeline is done when its output reaches the user's page.** A data pipeline ran for days, every stage
    tested and tuned, while nothing turned its results into what the user's pages read; they stayed empty until
    the user asked where the numbers were. *Rule:* after the first real run, follow one item from its source to
    the page the user reads, and let the daily check judge the end result, not only each stage's counters. A
    subquery used with `NOT IN` must exclude NULLs, or one empty row matches nothing.

139. **Prove a data pipeline on one domain before running it wide.** A pipeline ran over every part of the
    data at once and covered most of it, but the first domain taken to the end showed demand and supply at
    different levels of the tree, no check that the parts add up to the whole, and an overlap check that
    compared equal ids only. *Rule:* take one domain end to end on real data first, read by someone who knows
    it; at each level cover the parts that hold about 80% plus an "other" row so the sums close; check parts
    against the whole; stop after every step to review and correct the agents' instructions; compare overlaps
    along the tree, since an ancestor and its descendant count the same things.

140. **Ask a source at the breakdown it publishes.** An AI agent was sent to find numbers by the categories of
    the app's own classification tree; the official source published only the total, and the agent spent its
    whole budget proving it. *Rule:* before designing what an agent should harvest, open the main source and
    see how it breaks its numbers down; ask at that level, and let finer parts come as children under a total
    the source gives.

141. **Test an agent's tools on its main source; make every part you need a cell.** An AI agent fetched the
    official file but had no way to read its format, so it reported the detail as "not found" and settled for
    totals from news items; the checklist showed the item done because the total was in. *Rule:* before a
    harvest, read one file of the main source with the agent's own tools and give it a narrow tool for any
    format it cannot read; keep "could not read" apart from "not published"; track each part you need, not
    only the whole, so a missing part shows as missing.

142. **When a field gains a new kind of value, check every reader.** A record's subject could only be one kind
    of thing; a new kind was added, and one piece of code that assumed the old kind quietly skipped the new
    records. Only a manual review caught it. *Rule:* when a field can hold a new kind of value, search every
    place that reads it and test each one with the new kind.
143. **Model the recurrence, not the occasion.** An app was being prepared for "the next event", and the data
    model was written for that one event. The owner pointed out the app exists to run the event again and again.
    *Rule:* when an app runs things that happen more than once (events, cohorts, seasons), the data model says
    how they group into a series and how the next one starts as a copy of the last, with what is copied and
    what never is.

144. **A bot that writes in a right-to-left language sends HTML.** Unattended agents answered people by mail
    in a right-to-left language as plain text, and the mail client showed every line left-aligned; the owner
    found them hard to read after weeks. *Rule:* an agent that mails people in a right-to-left language sends
    every mail with an HTML body wrapped in dir="rtl" and text-align:right, plus the same text as the plain
    body for fallback; its prompt shows the exact HTML shape, and one mail goes to the owner to check it
    before the next real one.

145. **A bot that ships runs every gate a person would.** Unattended agents built and published changes on
    request with a spec, tests and the release queue, but their prompts had no screenshot step, no review of
    their own diff, no security check and no post-mortem; nobody had compared the prompts with the methodology
    since they were written. *Rule:* an agent that builds and publishes on its own runs the same gates as a
    person: screenshots of every screen it touches at desktop and phone widths, read as pictures; a review of
    its whole diff against the request, the folders it may touch, the methodology and the security list,
    before it commits; a daily security sweep of what the agents changed, by a separate run with fresh eyes,
    that proves each finding with a failing test before fixing it; and a post-mortem only when something was
    learned, never for a clean run, so the record stays readable. When the methodology gains a gate, check the
    agents' prompts against it the same day.

146. **A row filter is not a field filter: a credential is write-only in every API.** An app's API served
    every field of every row a person's role could see. Invitation links sat in a role's view, and an
    invitation's token is the whole credential (whoever opens the link while signed in gets the role), so a
    lower role could read an owner invitation's link and promote itself. Rows the owner had hidden were served
    the same way, and two upload forms took files of any size. *Rule:* a field that is a credential (an
    invitation token, a reset code, a key) is write-only in every API, for every role, and a test signs in as
    the lowest role that sees the row and checks the token is absent. A flag that hides a row filters the
    public API as well as the page. Every upload has a size cap, with a test that a bigger file is refused and
    nothing is stored.

147. **Owning a row is not owning every field: moderation flags are the moderator's.** An API let a person
    edit their own comment and checked only that the row was theirs, so the author could clear the "hidden"
    flag a moderator had set, or post a comment already hidden from the moderation queue. The fix the day
    before had closed the read side of that flag and not the write side. *Rule:* on every model its owner
    may write, list the fields someone else decides (moderation, approval, status, verified, an outcome) and
    guard them by role on create and on update, not only by row; a test writes each guarded field as the
    owner and expects a refusal with the row unchanged. When a fix closes the read side of a flag, check the
    write side in the same change.

148. **A green test run says how many tests ran.** An unattended agent ran its test gate with a file pattern
    from a shell that does not expand patterns for other programs, so the test runner got the pattern as a file
    name, reported that no tests ran, and exited with success. *Rule:* a test gate passes only when the output
    says how many passed, above zero, and nothing failed; never on the exit code alone. Run a command that
    carries a file pattern from a shell that expands it, or expand it first, and say in any prompt or script
    which shell runs it.

149. **Check the commit before you ship the branch.** An unattended agent passed a multi-line commit message
    with quotes in it as an inline argument; the shell split it, the commit was refused, and the push chained
    after it still ran, so the branch went up with nothing new on it. *Rule:* pass a multi-line commit message
    through a file (`git commit -F msg.txt`); run a push only when the commit before it succeeded, never with a
    plain separator that ignores failures; and before handing a branch to whatever publishes it, check that
    its tip is your new commit and differs from the main branch.

150. **A long job runs under a limit longer than the job.** An unattended agent started the publishing job in the
    background under the tool's default time limit, which was shorter than the job's own wait; a limit that ends the
    parent command can end the job with it, part way through publishing. *Rule:* before starting a long job in the
    background (publishing, the full test suite, a deploy), set the command's own limit above the job's longest wait,
    with a margin. If one was started too short, stop it only while it is provably before its point of no return
    (nothing published yet), then run it again. Never let a limit cut a job that publishes.

151. **An app records its own dated activity from the first sprint.** Asked whether anybody used an app, nothing
    on the site could answer over time: screens showed standing, rows kept dates nobody asked, and the one
    moment with no row at all lived only in the host's request logs, which expire after days and were closed
    to the agent when they mattered. *Rule:* every app keeps a small activity-event table of its own from
    sprint one (who, what kind, which object, when; never content), written by the views that matter and
    never raising; and has one staff screen that reads the dated rows over a chosen period against the
    period before, a chart per question with its table under it, bucketed in the place's own timezone. Logs
    are not the record.

152. **Closing a model closes every door that looks it up, not only its own pages.** A model was hidden from all
    but one role through the shared read filter and its own pages, while a form elsewhere still found a row by
    its slug, and the person's own page then printed what it had read; the API also accepted a row linked to any
    hidden id. *Rule:* when a model's audience narrows, search for the model's name and every foreign key to it
    across views, forms and serializers. Every lookup by slug or id, and every row that links to it, passes the
    same check as the model's own page, with a test per door that the closed reader gets "not found" and
    nothing of the row.

153. **A new count of something already counted uses the same definition, and a test says so.** A summary
    report counted "people" as every profile the reader could reach and "finished" as a certificate of any course,
    while the page beside it counted enrolled learners and each learner's own path counted a course done by its
    lessons (the certificate waits on a further step). The owner saw at once that the numbers were wrong. *Rule:*
    before writing a new count, find the screen that already shows that number and call its function rather than
    the nearest similar one; "finished" is what the person sees on their own page. One test builds one fixture
    and asserts the new report and the existing screen give the same number. When a request is ambiguous, read
    the product's own plan before asking back.

154. **A job that keeps things alive is kept alive itself; an alarm nobody reads is not an alarm.** The
    scheduled job that published releases and ran the nightly tests disappeared, and stayed gone for weeks.
    The watchdogs noticed and sent the owner the same alert twice a day; none was read, and every agent that
    read the status board went on with its own task. *Rule:* every scheduled job the system depends on keeps
    a saved definition, and a watchdog that runs often registers a missing one again and logs it. An alert
    that has repeated for a day with no answer is a failed channel: change the channel (the first thing an
    agent says when it starts work) rather than repeating it louder. Keep the scheduler's own history on, so
    the cause can be found next time.

155. **"Blocked" and "nothing to do" are different answers, and a status record outlives the wait for it.** A
    release tool merged the waiting work onto main, hit a conflict, found no change left, and reported
    "nothing to ship". Its own history then trimmed the request the moment it finished, because a waiting
    request sat at the front of the list and the trim kept the last hundred by position; the command that
    waited for it printed null. *Rule:* when a tool does nothing because something stopped it, it names that
    reason as its result, never the quiet "nothing to do". Trim history by time (finished or created), never
    by list position, and test that a just-finished record can still be read with the history full.

156. **A secret is hidden from the change log too, not only from the API.** A secret field (a token, a
    password hash) was write-only in the API, but the change log was written from a snapshot of every field,
    so a change would have stored the secret there: the audit trail is a read path too. *Rule:* a field the
    model names as a secret goes into every log and snapshot as a short fingerprint, so a change still shows
    and the value never does, and a test reads the log after a change. On screens: a flex basis on a field
    inside a column flex box sets its height, not its width; a field and its button in one row get a row
    container of their own, and the screenshot is the check.

157. **A cap on guesses is keyed on something the guesser cannot rewrite.** A shared password capped
    wrong tries per visitor, the visitor being the first entry of `X-Forwarded-For`; the client writes that
    entry and the proxy only appends after it, so a made-up address per request reset the cap every time.
    *Rule:* a guess counter for a secret a person types also counts every wrong guess toward one cap for the
    whole site, which no header changes; the per-visitor cap is the friendly one, the site-wide cap is the
    lock. A test sends wrong guesses with a different `X-Forwarded-For` each and asserts the right one is
    then refused.

158. **Every throttle the visitor can key gets the site-wide lock, not only the guess counters.** A form that
    mails a link to the address typed capped mails per visitor and per address. The visitor writes the first
    `X-Forwarded-For` entry and also chooses the address, so a new pair per request mailed any number of
    strangers and used up the sender's quota. *Rule:* any cap meant to stop abuse (guesses, mails sent, paid
    calls, public writes) whose every key the visitor can choose also keeps one count for the whole site. A
    second key only holds if the visitor cannot choose it. When you fix one counter, check every counter in the
    repository the same day, and test with a different header and a different target on every request.

159. **A finish button leaves a finished state on the item's own page.** A "mark as done" button posted by
    script and then jumped to the next item without a word; opening the item again showed nothing, and the
    item list ticked any visit while the progress report used a stricter rule. People reported that finishing
    showed nothing, and asked for the button that already existed. *Rule:* a "finished" or "mark as done"
    control is a plain server form (it works without a script), returns to the same item, and the item shows
    its done state every time it is opened, or says what is still missing. Every list that ticks the item reads
    the same definition of done as the reports. The test presses it, opens the item again and checks the done
    state, and checks that the list and the report count the same.

160. **An editable value shown on many screens has one reader, and its test opens every list.** A person's
    name could be corrected on their own page, but the list beside it still showed their email: each screen
    had its own fallback from the display name straight to the email, which skipped the first and last name the
    sign-in provider had filled, and the test of the edit only opened the page that edits it. *Rule:* a value
    a person can edit and many screens show (a name, a title) is read through one function, whose fallback
    goes to the next real value before a technical one (an email, an id). The test of the edit changes it and
    then opens every screen that lists it. Pages that list such values are sent with no-store and reload on
    `pageshow` when `event.persisted`, so the browser's Back never shows the old value.

161. **One label, one destination.** A screen can end up with two buttons that carry the same words and lead
    to different places, typically when a filter's reset is named after "everything" and a link to the page
    that lists everything already exists. *Rule:* on one screen, the same words always lead to the same place.
    A control that undoes a filter says what it does ("clear the filter"), never the name of another page.
    While reading the screenshots, list every button and link text on the page and check each text appears
    with one destination only; the test of the screen asserts the reset's own words.

162. **A thing named in two places is named from one list.** When the same real thing (a school, a branch, a
    team) is picked from a list in one form and typed freely in another, every report that groups by its name
    shows some of them twice, and tests seeded with one tidy spelling never notice. *Rule:* the typed place
    offers the list, and the model's save matches a typed name to the list's name (ignoring spacing,
    punctuation and the words every item shares), with a one-time migration for the rows already there; a
    name that matches nothing, or more than one item, stays as typed. A report that groups by a name gets a
    test seeded with two spellings of one item.

163. **A migration that renames list rows renames the test world too.** Tests start from a database built by
    running the migrations, so a one-time migration that renames, merges or seeds rows changes what every test
    sees, and a new name can now match names the old tests invented. *Rule:* before such a migration, search the
    tests for the old name and for every name the new one would match, and run the whole app's tests, not only
    the new ones, before calling it done. Test worlds use invented names that sit near no real list entry.

164. **A new item on a shared list is checked for every kind of person who sees it.** Adding a step to a list
    that many screens show broke older tests that counted the list, and gave a person who could not use the step
    yet (no leader to read their work) a link to a page that went nowhere. *Rule:* before adding an item to such a
    list, search the tests for counts and lists of it, and check every link or button on the new item for each
    kind of person who sees it, including the one who cannot use it yet (not approved, no group, signed out). A
    heading that shows a name someone typed wraps anywhere, so a long name cannot push a phone screen sideways.

165. **A jump to a section lands below the sticky menu, on a phone too.** A link to a section of a page (`#id`)
    landed with the heading hidden under the sticky menu, which on a narrow phone is far taller than on a desktop.
    *Rule:* the target gets `scroll-margin-top` at least as tall as the sticky menu at the narrowest phone width,
    and a browser test opens the link on a fresh page and checks the heading's top is below the menu's bottom. A
    full-page screenshot moves the scroll, so a shot taken after one says nothing about where a jump lands.

166. **Fixing one field of a serializer means reading all its writable fields.** A fix closed one field an owner
    could rewrite through the API; the same serializer still let them rewrite who the row was sent to, and point
    it at another person's row whose title then showed on their page. Other models had the same kind of hole: a
    check made on create and never on update, and foreign keys that decide which adult sees a person. *Rule:* when
    a fix touches one field of a serializer, list all its writable fields in the same change and ask of each who
    decides it. A foreign key that routes a row (to whom it goes, who approves it, which group it is in) is set by
    the server or checked against the writer's own reach. One that points at another row is checked to be in the
    writer's scope, on create and on update alike. The security sweep lists writable foreign keys by introspection
    (serializer fields that are related and not read-only) and walks the list, with a test per field.

167. **A check made on create is made again on update, for every kind of field.** A create that checked a field
    (a foreign key in the writer's scope, a slug the person really finished) let an update rewrite the same field
    with no check at all. A list of foreign keys does not show a plain text or slug field, so the walk missed one.
    *Rule:* read each create handler beside its update handler. Every check the create makes on a field is made
    again whenever an update changes that field, through one helper both call. A test sends an update with a value
    the create would refuse, and one with an allowed value, which still works.

168. **A decision freezes the row it was about.** A piece of work that waits for someone's approval was still
    editable by its author after the approval, through the API, though no screen offered it; the approved text
    then went where only approved work goes, unread by the approver. *Rule:* once a row is approved, returned or
    signed, its author's update is refused on every door, the API included, and a change is a new row that waits
    for the decision again. The security sweep asks of every model with a decision what its author may still
    change afterwards, and a test sends an update to each content field of a decided row.
169. **A decision written elsewhere still freezes the row it was about.** A request that waits for someone's
    answer had no status of its own, because the answer was recorded on the person who asked; so the request did not
    look decided, and through the API its author could still rewrite it after the answer, or move it to a different
    decider, who could then read it. *Rule:* list every row a decider reads before deciding and find where the decision
    is recorded (the row itself, its parent, or the person it is about). Once it exists, the row is frozen on every
    door, and the field that names who decides is set by the server and never moved. A test records the answer, then
    sends an update to each field.
*Add new entries here as you make them, and a line in [lessons_log.md](lessons_log.md).*
