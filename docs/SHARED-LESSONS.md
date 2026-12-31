# Shared lessons (all repos)

Lessons that apply beyond one app. Each repo keeps its own `LESSONS` too; add here only what
another repo would benefit from. Newest at the bottom. Say which repo it came from.

1. **GitHub runs scheduled workflows only from `main`,** and may delay or drop runs at the top
   of the hour. Use an off-the-hour minute (e.g. `17 5 * * 1`), and a back-up slot that skips
   itself if the day's run already happened. (ResearchGap)
2. **A run that ends in seconds is not necessarily switched off.** Look at which jobs ran or
   were skipped before concluding anything. (hub, 2026-11-15)
3. **Every automatic workflow starts with the kill-switch job.** `automation.json` in the repo,
   master in stuartokin.github.io. (hub, 2026-11-15)
4. **Anyone can open an issue on a public repo.** A workflow triggered by issues or comments
   that spends API credit or changes the repo must check the sender is the owner.
   (quantum-observatory, 2026-11-15)
5. **Real fingers wobble.** On touch screens a tap that moves 5–10 px can be read as a drag or
   cancel the click. Test taps with a wobble; act on `pointerup` for important buttons. (hub)
6. **Web uploads can't delete files and lose who-wrote-what.** Push from the session instead;
   the commit history then shows Stuart vs Claude vs agents. (hub, 2026-11-15)
7. **Write for the public.** Panels and help text are read by visitors: "Stuart", not "you";
   no employer or job title anywhere. (hub, 2026-11-15)
8. **Phones keep old copies.** Version every release, show the version somewhere visible, and
   put it on asset URLs (or bump the service-worker cache). Ask which version a bug report
   was on. (hub, ApolloMaths, Starlane)
9. **When a setting changes, redraw everything that depends on it,** from one place every route
   goes through, not in each control. ApolloMaths changed the exam but left the old exam's
   question and plan on screen. (ApolloMaths, 2026-11-15)
10. **Wide tables break on phones and tablets.** Turn edit tables into cards below ~1000 px and
    screenshot grown-up/admin screens at 375 and 820 px too, not just the main page.
    (ApolloMaths, 2026-11-15)
11. **Playwright in a Claude cloud sandbox:** Chromium is pre-installed; pin the Python package
    to the same version as the node one (`pip install playwright==1.63.0` in Nov 2026) instead of
    `playwright install`. (ApolloMaths, 2026-11-15)
12. **Passing tests aren't the same as feeling right.** In Starlane the mouse was tracked across
   the whole screen and the tests passed, but steering reached full turn inside a small area and
   the aiming ring was clipped. To Stuart it looked broken. Check what the player sees, scale
   controls to the area actually shown, and ask Stuart for a short screen recording when
   something feels off. (Starlane, 2026-11-15)
13. **Practice copies must hand back preferences.** Starlane's test mode plays a copy of the save,
    and the copy also held key and display settings, so "Reset all keys" seemed not to work. Keep a
    list of preferences that survive leaving a sandbox. (Starlane, 2026-11-15)
14. **Random events make flaky tests.** Turn the randomness off in the test (a debug setting),
    or loop until the condition holds, rather than retrying the whole suite.
    (Starlane, 2026-11-15)
15. **Moving a panel leaves things behind.** When a layout changes, search for everything placed
    relative to the old one (Starlane's lasers and start-up shading hung off the console top).
    (Starlane, 2026-11-15)
16. **Cloud sessions may not be able to push tags.** Pushes to `main` worked, but `backup/…` tags
    were refused (HTTP 403). Note the last good commit id in the reply as the way to undo.
    (Starlane, 2026-11-15)
17. **Draw the right layout first.** If the starting view depends on the screen or a saved choice,
   decide it in a tiny script in the page head, before first paint; otherwise visitors see the
   default flash up and then swap. Test it by sampling every frame from navigation start. (hub)
18. **Links into a page need a stable name.** Use a slug in the address (`#the-shrinking-gap`),
    update it with `history.replaceState` as the view changes, and accept old forms (repo names) too.
    Handy for LinkedIn articles. (hub)
19. **When tags are refused, back up with a branch.** The GitHub tool (create_branch) can make
    `backup/YYYY-MM-DD-what` from `main` even when git refuses tag pushes (lesson 16). To undo, reset
    `main` to that branch. (energy-resilience, 2026-11-15)
20. **A silent fallback can hide a broken build for weeks.** NESO renamed a dataset; the build logged
    "skipped" and the site quietly used coarser data. Write what each build step did (fresh / kept /
    failed) somewhere the site shows, and keep the last good copy rather than publishing nothing.
    (energy-resilience, 2026-11-15)
21. **Don't cache a fallback as if it were a success.** A weekly cache saved last week's kept copy as
    "this week's build", so nothing retried. Cache only what a successful download wrote.
    (energy-resilience, 2026-11-16)
22. **Tailwind only generates the opacity steps it knows** (`/90`, `/95`). `bg-slate-950/92` made no
    background at all, so a panel was see-through. (energy-resilience, 2026-11-16)
23. **`flex-1` inside a box with no height shrinks to nothing.** Pop-out charts drew blank until the
    window was resized. Give the body a fixed starting height, and test the first open, not just after
    interacting. (energy-resilience, 2026-11-15)
24. **Never cite a link you haven't opened.** Research agents return search snippets; open each source
    before it goes in the app, and label any you couldn't open (some sites block automated checks).
    (energy-resilience, 2026-11-16)
25. **A new domain breaks allow-lists.** When the sites moved to horizonqltd.com, any Cloudflare Worker or
    API that only allows `https://stuartokin.github.io` (CORS `ALLOWED_ORIGINS`) silently fails for visitors.
    Add `https://horizonqltd.com` (and `www.`) to every allow-list, then re-paste the Worker.
    (energy-resilience, 2026-11-16)
26. **"Not open" often means "needs a free key".** Open-data portals (Opendatasoft, Azure API Management)
    can list an openly licensed dataset whose records are hidden until you sign in. Check the portal's
    catalogue API and the licence field before writing a source off. Keys go in Worker or GitHub secrets.
    (energy-resilience, 2026-11-16)
27. **`git add -A -- . ':!folder'` fails when that folder is git-ignored.** Git treats naming an ignored
    path as an error. RetroArcade's first AI run passed every check and was then lost at the commit
    step. Use plain `git add -A` and let `.gitignore` do the work. Have a workflow upload its work as a
    download if publishing fails, and test the publish step, not just the build. (RetroArcade, 2026-11-16)
28. **Adding a secret doesn't start any workflow.** After adding or changing a secret, run the workflow
    that uses it by hand (or push a change it watches). (hub, 2026-11-16)
29. **A private repo on GitHub Pro still publishes a public website.** Only the code goes private. To
    keep the site itself private, seal what it publishes:
    - the hub's hidden cards: `tools/seal.py` and `js/unlock.js`
    - Energy Resilience: a key screen plus a service worker that opens sealed files
      (`scripts/seal-site.mjs`)

    Go private only after Pro is active, or the site goes offline straight away. (energy-resilience,
    2026-11-16)
30. **Playwright: `goto()` with only a new `#…` doesn't reload the page.** Load `about:blank` in between,
    and handle `hashchange` in the page too, because people paste links into open tabs. (hub, 2026-11-16)
31. **Don't name commercial products on the sites, even in hidden search terms or test files.**
    Stuart's decision, after a search that matched classic arcade titles. Describe genres instead.
    (RetroArcade, 2026-11-16)
32. **Wide content in tall tiles: `object-fit: cover` blows up the middle.** For landscape pictures in
    portrait tiles, switch those to `contain` (e.g. a `.wide` class set from the image's own size), and
    check the CSS specificity actually wins. (RetroArcade, 2026-11-16)

33. **A `<dialog>` game can swallow Escape.** If the page calls `preventDefault()` on every keydown the game
    handles, the dialog's Escape `cancel` event never fires, so "Esc pauses" silently does nothing. Handle
    Escape in the game itself, and test it with a real key press. (Starlane, 2026-11-16)
34. **Test where you land after every screen change, not just that a screen opens.** Record the whole state
    (mode, page, overlay, sub-page, camera, style) before and after each step, on every screen size; with one
    overlay at a time, "close" easily goes somewhere surprising. (Starlane, 2026-11-16)
35. **Settings that depend on the device must be stored per device kind, and checked on every load.** A
    setting fixed when a profile was created follows the player to other devices (a laptop's 3D cockpit and
    mouse controls on a Fold). Keep phone / tablet / desktop copies and swap them on load. (Starlane, 2026-11-16)
36. **"Keep the last good copy" must cover the index, not just the file.** A data build kept a failed
    source's file on disk but rebuilt its manifest from that night's results only, so the layer vanished
    from the site. Carry the old manifest entry forward too, and add a shrink guard (hold back a result
    far smaller than last time). (cyber-attack-earth, 2026-11-17)
37. **A green status light must check the age of the inputs, not just the run.** Every source said "ok"
    while two hand-downloaded exports were four months old. Show export age, and say on screen where each
    source's coverage ends. (cyber-attack-earth, 2026-11-17)
38. **Actions jobs calling api.github.com anonymously share a 60-an-hour limit.** Send the workflow's
    `GITHUB_TOKEN`. Also: cap retries on "slow down" replies and set `timeout-minutes` (the default is six
    hours), and sort rows before committing data so an unchanged night is a no-op. (cyber-attack-earth,
    2026-11-17)
39. **Some data providers' APIs need a key: ask them, don't scrape their dashboards.** (cyber-attack-earth,
    2026-11-17)
36. **Local tests hide download time.** A rig that serves files from disk never sees a slow first load, so a
    feature that waits on a big file (a 3D engine, fonts, video) can look broken only on a real phone. Delay the
    file with Playwright's `page.route` and block the service worker (`service_workers='block'`), or the offline
    cache answers and the delay never applies. (Starlane, 2026-11-17)
37. **"Do it for me" features need to meet the real map.** An autopilot that flew in a straight line hit the
    station on the way to the planet and pushed against a rock until the ship was destroyed. Test helpers like
    this from several starting points, with obstacles, and make them stop and hand back control on any bump.
    (Starlane, 2026-11-17)
40. **When a data provider gives sample code, follow it over their API page.** CISSM's documented endpoint
    was broken; the route in their own R example worked. Page in a fixed sort order and drop repeats by id.
    (cyber-attack-earth, 2026-11-17)
41. **Test a new API key from the session first.** Save it as a network secret on the session environment
    (the proxy adds it; Claude never sees it), run the build with a placeholder variable, and only then rely
    on the scheduled job. (cyber-attack-earth, 2026-11-17)
42. **Check curated research on the publisher's own page before showing Stuart.** Search summaries carried
    counts, attributions and dates the cited sources did not state. (cyber-attack-earth, 2026-11-17)
43. **Test the repo's rules, not just its code.** A small test can assert every self-starting workflow has
    the kill-switch job and a timeout, and that no secret is written into a workflow — see
    cyber-attack-earth `tests/test_workflows.py`. (cyber-attack-earth, 2026-11-17)
44. **Test AI features with a fake reply.** Playwright can answer the model's request itself
    (`page.route`), so tests check labelling, HTML escaping and that the visitor's key goes in a header
    — no real key, no cost. Same "visitor's own key, facts computed in code" pattern as Energy Resilience.
    (cyber-attack-earth, 2026-11-17)
45. **Insights must say what they count.** Separate verified incidents from attacker claims, drop
    "Other/unknown" from top-N lists, and put coverage caveats first. (cyber-attack-earth, 2026-11-17)
46. **Lock sensitive parts by building them separately, not by hiding buttons.** Anything in the
    public bundle can be read. Put the locked code behind one dynamic import, give it its own output folder,
    seal that folder at publish, and test that no public file contains its names. With Vite/Rollup, also
    give shared code and libraries their own chunks, or they get pulled into the locked one.
    (energy-resilience, 2026-11-17)
47. **A new secret does nothing until the site is rebuilt.** After asking Stuart to add one, start the
    deploy yourself, and make the app say plainly when a feature is missing because of that.
    (energy-resilience, 2026-11-17)
48. **Service workers must not keep keys in memory.** Re-read stored keys on every page load, or a
    lock done elsewhere (another tab, the hub) won't take effect. Test it by deleting the key from
    storage and reloading. (energy-resilience, 2026-11-17)
49. **A new source folder needs adding to Tailwind's `content` list**, or its classes silently don't
    exist. Add a test that every component folder is listed. (energy-resilience, 2026-11-17)
50. **AI keys live on a Worker, never in the site.** Anything built into a page reaches the browser,
    sealed or not. Let the Worker accept only data (not prompts), add a daily limit set on the Worker,
    and a fallback model if the chosen one fails. Test the Worker in Node with a fake `env` and stubbed
    `fetch`. (energy-resilience, 2026-11-18/19)
51. **When one AI checks another, separate claims from background.** "Use only the facts" plus "explain
    jargon" made the checker reject plain explanations. Claims about now and numbers come from the data;
    well-established background is allowed. Gemini 2.5 Flash was a lenient checker. (energy-resilience, 2026-11-19)
52. **Browser MP4 recording can be silently broken** (grey blocks in Edge) when the size isn't a
    multiple of 16. Redraw to a canvas of that size, or use WebM; check a recording frame by frame with
    ffmpeg. (energy-resilience, 2026-11-19)
53. **Browser speech: split sentences only at ". " (full stop then space)**, or decimals like 35.6 are
    read as two numbers; say units in words for the voice ("mcm/d" reads badly). (energy-resilience, 2026-11-19)
12. **Pull every repo fresh before planning.** A plan for Starlane question banks was made from a
    day-old clone; another session had already built them. Read the latest CHANGELOG entry
    first. (ApolloMaths/Starlane, 2026-11-19)
54. **Anything in a public repo is public, including its history.** Encrypting content for the page is pointless if
    the source file sits beside it; keep it in a GitHub secret. (hub, 2026-11-20)
55. **`new URL(path, base)` lets a path starting `//` change the host.** It caused an open redirect and could send an
    API key to another site. Build `ORIGIN + path`, then check `.origin`; list allowed origins exactly, never by
    pattern on a shared host such as pages.dev. (energy-resilience, 2026-11-20)
56. **"Open licence" doesn't mean "no key".** A CC BY data portal (ENWL's) still answered 403, or an empty export,
    without an API key. When probing a source, check access as well as the licence, and fetch real sample rows
    before writing a build. (energy-resilience, 2026-11-20)
57. **Look beside a PDF for its data.** Ofgem's reports draw figures as charts only; the report page links a
    supplementary .xlsm with every number. Search the page's links before parsing a PDF. (energy-resilience, 2026-11-20)
58. **Playwright role names match substrings.** `name: 'Pause reading'` also matched "Pause reading Overview". Use
    `exact: true` when one control's name starts another's. (energy-resilience, 2026-11-20)
59. **Read the deploy before telling the owner to do something by hand.** An old instruction said to paste a
    Worker that the deploy already publishes. (energy-resilience, 2026-11-21)
60. **Cloudflare Access sign-in providers:** register the callback on every team name (the sign-in page kept the old
    name after a rename); Google won't publish without a privacy link (horizonqltd.com/privacy.html); Microsoft works
    only for one company directory, not Hotmail or other organisations. (energy-resilience, 2026-11-21)
61. **Tag pushes can be refused from a cloud session.** The proxy answered 403 to `git push origin <tag>`; pushing the
    same commit as a `backup/<date>-<what>` branch worked. Name the branch in the handover. (energy-resilience, 2026-11-21)
62. **Check pages at every screen on each publish, not just once.** A nine-screen rig (phone, Fold folded/open/sideways,
    iPad, laptop, 1908×950, QHD, 4K) in the deploy catches sideways scroll, missing bars and boxes over the map before
    anyone sees them. (energy-resilience, 2026-11-21)
63. **An offline cache must never hold access-controlled files.** A service worker that caches everything would keep
    serving a locked area after access is withdrawn; exclude locked paths, API calls, other origins and range requests.
    (energy-resilience, 2026-11-21)
64. **CSS `zoom` on an absolutely positioned window moves it.** To scale a floating window for 4K, scale its header and
    body (and width), never the positioned box, or saved positions drift. (energy-resilience, 2026-11-21)
65. **`viewport-fit=cover` needs safe-area padding.** Drawing under the phone's bars without
    `env(safe-area-inset-*)` padding lets Android's navigation bar cover whatever sits at the bottom (a timeline, a
    toolbar), especially full screen and on the Fold held sideways. Emulators don't show it. (energy-resilience, 2026-11-21)
66. **Animate by elapsed time, never per frame.** "Pixels per frame" runs twice as fast on 120 Hz screens and slower on
    busy devices; multiply by the frame's seconds, capped for a returning hidden tab. (energy-resilience, 2026-11-21)
67. **Weekly AI agents choose, they don't write the facts.** Let the AI keep, drop or tag items that exist (headlines
    and links stay the publisher's) and write words only; numbers come from sourced data, and a checker plus the tests
    decide whether anything publishes. (energy-resilience, 2026-11-21)
68. **Model sites by their type, never claim a site's own resilience.** Give each type a sourced (or labelled) curve and
    place each site on it with a stable hash of its position: the map can show sites failing in a scenario without
    pretending to know any real site's back-up, and without random numbers. (energy-resilience, 2026-11-21)
69. **Find buttons by name in device checks.** A check that clicked "the second rail button" broke when a new window was
    added to the rail. (energy-resilience, 2026-11-21)
70. **Batch pushes when the deploy is slow.** A push to `main` cancels the deploy still running; with a 30-minute deploy,
    several small pushes in a row can keep anything from reaching the live site. Push once a release is ready.
    (energy-resilience, 2026-11-22)
71. **Official CSVs quote names with commas.** "Bristol, City Of" shifted every column of that row with a plain split.
    Use a quote-aware reader and test totals (shares add to 100%), not just row counts. (energy-resilience, 2026-11-22)
72. **If a backup tag push is refused, push a backup branch.** Same rollback, same name pattern. (energy-resilience,
    2026-11-22)
73. **Find official files through the GOV.UK content API.** `https://www.gov.uk/api/content/<page path>` lists each
    publication's attachments with their current addresses, so a quarterly file is picked up without editing code.
    (energy-resilience, 2026-11-22)
74. **Check new overlays against every layer above them.** A required notice at z-index 300 sat under a z 600 intro and
    could not be ticked; keep a short list of overlay layers in the docs. (energy-resilience, 2026-11-22)
75. **Never let an AI's own words report an action.** An assistant that says "Done." while its instruction was missing
    or slightly misformatted misleads the user, and later insists it already did it. Parse instructions leniently, count
    what can't be read, let the app alone report what happened, check the AI's claims against that, and put the app's
    record back into the AI's memory. (energy-resilience, 2026-11-22)
76. **Guided modes put people back where they were.** A tour, teaser or presentation should snapshot the layout (and any
    running work) before it starts and restore it at the end; tests that chain such modes should start each from a
    clean state, or one can hide another's bug. (energy-resilience, 2026-11-22)
77. **Flicker and static effects stay under three flashes a second** and fall back to a plain fade with "reduce
    motion" (photosensitive epilepsy). (energy-resilience, 2026-11-22)
78. **Keep slow weekly work out of the deploy.** A deploy that also rebuilt weekly map data took up to two hours,
    each push cancelled the one before, and a failed download made every later push try again. Build weekly data in
    its own scheduled workflow (with retries and later tries), save it, and have the deploy only restore the newest
    copy with a fallback to last week's. (energy-resilience, 2026-11-23)
79. **Watch GitHub Actions minutes on private repos.** Long deploys used the month's free minutes in a day and GitHub
    stopped every workflow ("recent account payments have failed or your spending limit needs to be increased"). Set
    an Actions budget with "stop at limit", batch changes into fewer pushes, and keep deploys short.
    (energy-resilience, 2026-11-23)
80. **Big screens run out of graphics memory before JavaScript memory.** A map with `preserveDrawingBuffer`, film clips
    and dense layers went white, then the tab restarted. Drop `preserveDrawingBuffer`, free `<video>` elements
    explicitly, thin dense layers when presenting, and handle `webglcontextlost` by redrawing. (energy-resilience,
    2026-11-23)
81. **Measure a toolbar with the real fonts.** A bar that just fitted in a sandbox without web fonts overflowed in CI and
    on a laptop. Test at 1,280, 1,366 and 1,400 px, and add a check that the bar never scrolls. (energy-resilience,
    2026-11-23)
82. **When an AI writes about your numbers, check its numbers.** Give it the facts, then drop any sentence that carries a
    number you didn't give it, and say how many were dropped. Cheap, and it stops invented figures reaching the page.
    (energy-resilience, 2026-11-25)
83. **Money from different sources is in different years' prices.** Show each figure with its price base and date, and
    never add them as like-for-like; label anything the app estimated as an estimate, next to the number.
    (energy-resilience, 2026-11-25)
84. **Don't make a common request depend on the AI writing a perfect instruction.** If the app can recognise the request
    itself (a known name in its own data), let the app act first and the AI explain afterwards; keep a log of anything
    the AI wrote that couldn't be read. (energy-resilience, 2026-11-25)
85. **An offline cache that serves "saved copy first" hides every update.** After a deploy, people saw last week's data
    until their next visit. Publish a small version file (with a content fingerprint per data file, ignoring build
    times) and have the service worker drop changed files before the page loads them; then a "new version / new data"
    notice can work. (energy-resilience, 2026-11-25)
86. **To spot new pages on a site whose search is built by script, compare its sitemap week to week.** Record the first
    run as a baseline so nothing floods in as "new". (energy-resilience, 2026-11-25)
87. **A "what changed" log needs to know the difference between real change and plumbing.** A newly added source, a
    failed download and a renumbered record otherwise appear as hundreds of "new" or "gone" items. Never restart a
    long-term history silently when its saved copy fails to load. (energy-resilience, 2026-11-25)
88. **In a Claude cloud session, pushing a git tag can be refused** (the remote hangs up while `main` pushes fine). Make
    the pre-change backup as a branch `backup/YYYY-MM-DD-<what>` through the GitHub tools instead, and say so in the reply.
    (ApolloMaths, 2026-11-27)
89. **Saved-data cleaners can silently cap values.** A limit written for the old maximum (40 questions) quietly cut
    newer data (50-question mocks) on reload. When adding a bigger size, check every cleaner's limits.
    (ApolloMaths, 2026-11-27)
90. **Every push to `main` restarts the deploy.** Where the deploy workflow cancels a running deploy on a new push,
    small doc pushes during a long deploy keep cancelling the real release. Batch doc edits, or push them to the
    working branch until the deploy has finished. (energy-resilience, 2026-11-27)
91. **In Claude's cloud sandbox, Node's `fetch` ignores the proxy.** Hosts only the proxy can reach fail with
    `ENOTFOUND`; run scripts with `NODE_USE_ENV_PROXY=1`. GitHub's runners need nothing. (energy-resilience, 2026-11-27)
92. **A test rig that is flaky on GitHub's slower runners can hold back an automated AI run.** Wait for a state
    change (e.g. the game has left its intro) rather than a fixed pause, and ignore only the exact harmless error
    (Chrome's `net::ERR_ABORTED` on video), not whole classes. (RetroArcade, 2026-11-27)
93. **"Run workflow" inputs must accept what a person types.** A box expecting an id (`guardian`) got the name
    ("Planet Guardian") and the run died with a developer error. Match names case-insensitively and fail with a
    plain list of choices. (RetroArcade, 2026-11-27)
94. **Number keypads on phones and tablets often have no minus key.** `inputmode="decimal"` / `"numeric"` on Samsung
    and iPad keyboards gives digits and a point only, so negative answers can't be typed. Add an on-screen − key for
    touch screens, or use `inputmode="text"` where negatives are likely. (ApolloMaths 2.90, 2026-11-27)
95. **Wrapping a module's public function misses its internal calls.** A wrapper on `Locker.open` didn't stop the
    module's own private `open()` on first run. Test the real first-run path, or watch the outcome (e.g. a
    MutationObserver on the dialog). (ApolloMaths 2.90, 2026-11-27)
96. **Don't push to `main` while an automated run that publishes to `main` is going.** An AI run passed every check,
    then couldn't merge because two human pushes meanwhile had changed the same log and version files. Check the
    Actions tab first; better still, make the publish step rebuild onto the latest `main` (RetroArcade's
    `tools/evolve/onto-main.mjs`). (RetroArcade, 2026-11-27)
97. **Release checks that measure the page can fail only on the real deploy.** A check run on real data on a slower
    machine saw squeezed charts the local copy never drew. Make each check's failure message say why (sizes, what was
    applied), make measurements not depend on animation frames, and let layout checks wait for the page to settle.
    (energy-resilience, 2026-11-29)
98. **A new scheduled workflow can simply not fire.** No run and no error: check the next morning that the scheduled
    run exists, and start it by hand if not. (energy-resilience, 2026-11-29)
99. **Measure performance before and after on the same machine** before claiming a speed-up, and say plainly what did
    not improve (3D off: 34 s to 2 s without terrain; still about 30 s with it). (energy-resilience, 2026-11-29)
100. **Combine builds where it makes sense** (Stuart, 30 Nov 2026). When several planned releases are ready close
    together, build them on the branch, run the full checks once and push once; each keeps its own version and changelog
    entry. A push per release repeats the checks and the deploy each time. Push on its own only an urgent fix.
101. **LinkedIn picture posts.** "Repost with your thoughts" can't carry pictures or video, and the post box hides
    its picture button once a link preview is attached (the box opened from the profile page may have none). Start
    from Home → Media, add the pictures, then paste the text; put other links in the first comment. Square
    1600 × 1600 pictures with a caption band read well on phones. (ApolloMaths, 2026-11-30)
102. **Build test fixtures from a real file.** A test written against an invented data shape passes while the code
    reads the real file the wrong way round (a year → area file read as area → year said "10 of 10 areas … in wmid"
    for three days). Copy a slice of the real file into the fixture, or assert on the real file. (energy-resilience, 2026-12-01)
103. **Sticky headers inside a padded scroll box.** In Chrome, `position: sticky; top: 0` sticks below the box's
    padding, so content shows through the gap above. Cover it with shadows in the window's colour, or offset `top`
    by the padding. (energy-resilience, 2026-12-01)
104. **Backups as branches.** In Claude's cloud sessions a git tag cannot be pushed at all (the proxy answers 403);
    push `backup/YYYY-MM-DD-<what>` as a branch instead. (energy-resilience, 2026-12-01)
105. **Browser checks must test this build.** `server.kill()` on an `npx vite preview` child stops npx but leaves
    vite running, so the next run's server can't take the port and the checks quietly test the old build. Start the
    server in its own process group (`detached: true`, then `process.kill(-pid)`) and refuse a busy port before
    starting. (energy-resilience, 2026-12-01)
106. **On-demand code needs a retry and a local fallback.** A lazily loaded part (`React.lazy`) that fails to fetch once
    (a dropped connection, or a sign-in gateway answering instead of the file) throws to the top-level error screen
    and stops the whole app. Retry the import, then show a "couldn't load, try again" notice in that part only.
    (energy-resilience, 2026-12-01)
107. **A sign-in gateway can look like a failing feed.** Behind Cloudflare Access, a lapsed session turns any fetch into
    the login page. When one file fails far more than its neighbours, compare where each is served from; name a
    sign-in page as such. (energy-resilience, 2026-12-01)
108. **Time your CI from its logs before speeding it up.** List each step's minutes from the last few runs (the API's
    job steps give start and end times). On energy-resilience half of every deploy was steps that hit their time limit
    every time, so their results were never saved and they ran again next time. (energy-resilience, 2026-12-02)
109. **Workflow chains need a stop flag and the kill switch.** When one workflow starts another (deploy → nightly data →
    deploy), pass an input that stops the second from starting the first again, and check `automation.json` yourself:
    the switch job lets `workflow_dispatch` through as "started by hand", which an automatic dispatch is not.
    (energy-resilience, 2026-12-02)
110. **A status light must treat every failure word as a failure.** A feed that reported "Not connected" while the light
    only counted "Unavailable" left a data source missing for hours with the light green. Test the light with each
    status word the app uses. (energy-resilience, 2026-12-02)
111. **A squash release from a branch can undo the bots' commits.** If you publish by committing the branch's whole tree
   on top of `main` (`git commit-tree <tree> -p origin/main`), any file a scheduled workflow changed on `main` since the
   branch was cut goes back to the old copy, with no conflict to warn you. Merge `origin/main` into the branch first, and
   check before pushing that every file automatic commits changed is the same in the release (energy-resilience keeps a
   `scripts/release-guard.mjs` for this). (energy-resilience, 2026-12-02)
112. **A cached build must record what it was built with.** A weekly file reused "if under 6 days old" ignored a rule
   change, so a new setting would have waited a week. Reuse only when the stored method and settings match today's.
   Also: a free API's daily download limit counts every attempt, including test runs; plan releases that need fresh
   data around it. (energy-resilience, 2026-12-03)
113. **GitHub Pages addresses are case-sensitive; the GitHub API isn't.** The hub linked to `/qday-research/` for the
   repo `Qday-Research`: Open gave a 404 while the API-driven "Updated" date kept working and hid it. Link to a board
   with its repo name spelt exactly. (stuartokin.github.io, 2026-12-03)
114. **arXiv's query API refuses GitHub Actions runners (HTTP 429); its RSS listing works.** Use
   `rss.arxiv.org/rss/<categories>` with a strict keyword filter of your own. Also: when several feeds share a cap on
   items, take from each in turn, or one busy feed crowds out the rest. (Qday-Research, 2026-12-03)
115. **A test that compares old and new pages must hold changing data still.** Once an automated run writes new data,
   "the new page reads like the old" fails for the right reason. Feed the new page the original data for the
   comparison, and test the live data in a separate pass. (Qday-Research, 2026-12-03)
113. **A bulk tidy of wording needs a list of what must stay visible.** Folding method notes behind an ⓘ by script hid
   lines the project's rules require on screen ("operator is not always owner", the AI label). Give the script a list
   of protected phrases (ranking, AI, ownership, registers, security) and add a test that none of them is ever inside a
   fold. Move text, never delete it. (energy-resilience, 2026-12-03)

116. **Store an AI's judgement, not just its effect.** If an AI says a quote supports "only part" of a claim and you
   only write the resulting status, the next automatic re-check recomputes the status and quietly upgrades it.
   Keep the judgement as its own field and make every re-check honour it. (Qday-Research, 2026-12-03)
117. **"No answer" is not "nothing found".** When an AI is asked about several items at once and leaves one out,
   don't act on that item (e.g. remove it); leave it for next time. (Qday-Research, 2026-12-03)
118. **Paid results and failing tests.** If a run's tests fail after spending on AI, still record the cost and keep
   the data as a workflow artifact, so a test bug doesn't silently throw paid work away. And pull before the bot
   pushes, in case code was pushed during the run. (Qday-Research, 2026-12-03)
119. **Test the page with the data removed.** When content can be withdrawn automatically, run the page with every
   removable item gone: charts that assume "at least two points" or point into lists by position break.
   (Qday-Research, 2026-12-03)
120. **Trial a paid AI job on a few items first.** Measure the cost per item on a small budget before a full pass:
   web search made Readiness cost about twice the estimate, which changed a monthly refresh into a quarterly one.
   (Qday-Research, 2026-12-03)
121. **Web-search quotes are often paraphrases.** When an AI with web search gives "a quote", have the script read
   the page itself; if the words are not there, a cheap second call that looks for the exact words on the page the
   script already read recovers most of them. (Qday-Research, 2026-12-03)
122. **Run free modes against real feeds before publishing.** A no-cost "collect" run showed the official
   vulnerability feed gives ~50 serious crypto records a week, too many for a curated chart, before anything went
   live. (Qday-Research, 2026-12-03)
123. **GitHub's runners have no Excel library for Python.** `import openpyxl` failed in a probe; read .xlsx with the
   standard library instead (it is a zip of XML: `xl/sharedStrings.xml`, `xl/worksheets/*.xml`). energy-resilience has
   a small reader in `scripts/xlsx_rows.py`. Excel times arrive as fractions of a day: multiply by 86,400 for seconds.
   (energy-resilience, 2026-12-04)
124. **Tag pushes are refused from Claude's cloud sessions.** `git push origin <tag>` got HTTP 403 while branch pushes
   worked. Record the backup commit (the SHA of main before the change) in the changelog and handover instead.
   (energy-resilience, 2026-12-04)
125. **Check a scenario's premise, not just its arithmetic.** A "whole gas network loses pressure" scenario had sourced
   numbers (meters ÷ networks) but no credible cause. Base scenarios on real events at their real scale, and say why the
   bigger case is not used. (energy-resilience, 2026-12-04)
126. **Draw SVG charts at the width they are shown, and test that every label fits.** A timeline sized from its card's
   `clientWidth` (which includes padding) was drawn slightly too wide and squeezed; width guesses (characters × font
   size) let labels run off the edge on the folded Fold. Measure text with `getBBox()`, size from the element's inner
   width, and have the page test check every `<text>` box sits inside the SVG on each device. (Qday-Research, 2026-12-04)
127. **Grep for a class name before using it.** A new footer class (`.vfoot`) was already used by another panel and
   would have overwritten it. (Qday-Research, 2026-12-04)
128. **No chart may type in "now".** Axes ending at a fixed year and a "now" line at a typed year go stale without
   anyone noticing. Work out today from the date and any forecast band from its data, and have the page test check
   every dated chart reaches the current year. (Qday-Research, 2026-12-04)
129. **When a test compares the new page with the old, mark what is new on purpose.** A weekly run that found real new
   records failed its own "reads the same as live" test and published nothing. Give new-evidence blocks a class the
   comparison skips. (Qday-Research, 2026-12-04)
130. **Fixed-size SVG charts need a cap on big screens.** A chart drawn at 540 wide and set to `width:100%` is shown
   at nearly three times size on a 1908px window. Cap `max-width`/`max-height`, or draw at the shown width.
   (Qday-Research, 2026-12-04)
131. **Side-by-side without moving elements:** `display:grid` with `grid-auto-flow: dense` and a column for each of the
   two blocks keeps the DOM (and any read-in-order test) unchanged. (Qday-Research, 2026-12-04)
132. **Switch a rebuild over by moving files and forwarding the old address.** `git mv` the preview to the root, make
   the old preview path a small redirect that keeps the query and hash, and keep the old page at `/vN/` with an
   "Archived" banner. Fix the archive's asset paths with `../`, not `<base>`, which breaks its `#` links.
   (Qday-Research, 2026-12-04)
133. **Top-level `let`/`const` in a classic script is shared but not on `window`.** Another script can use `name`, but
   `window.name` is undefined; guard with `typeof name`. (Qday-Research, 2026-12-04)
134. **A stylesheet loaded later beats an earlier media query.** Put responsive overrides in the later file inside the
   same media range, or the small-screen rule is lost. (Qday-Research, 2026-12-04)
135. **Test a shared helper in every container it serves.** A tooltip helper written for one kind of chart box threw
   on another, so a whole layer of charts had no tooltips and no test noticed (none hovered). Add a check that
   actually opens or hovers each kind. (Qday-Research, 2026-12-04)
136. **Once a page is redesigned, compare content as a set.** A word-for-word comparison with the old page breaks as
   soon as a block moves tab; check instead that every piece of the old text is still somewhere on the new page.
   (Qday-Research, 2026-12-04)
137. **Test the returning visitor, not just the first visit.** Making a welcome card first-visit-only removed the
   only call that started an opening animation, so returning visitors got an empty chart. When something is shown
   "once", check what still starts everything else the second time; reload with the "seen" flag set in the tests.
   (Qday-Research, 2026-12-04)
138. **A page's own guided tour beats a screen recording.** Built in (tabs, a highlight ring, captions, the
   browser's voice), it reads live numbers and never goes stale; record it silently with Playwright for a card
   preview. (Qday-Research, 2026-12-04)
139. **Tests on paid runs: "at least", not "exactly", for anything data can add.** A check that expected exactly
     two charts blocked a paid AI run from publishing once real data added two more (Q-Day Research, 4 Dec 2026).
     Keep a failed run's data as an artifact so it isn't paid for twice.
140. **Clean AI-written text once, where it enters the page.** When hand-written data is printed raw in many
     places, strip markup from AI-added rows on load rather than escaping each place, and test with a row full of tags.
141. **Put a chart's key and filters above it, not below.** On a short window a key under the chart is off screen
     and users think it has gone (Q-Day Research, 4 Dec 2026). Test that the key's bottom is above the chart's top.
142. **Hide a data layer that is mostly withdrawn.** A layer with two of seven points left looks broken; offer it only
     once enough points have checked sources, and let the weekly run look for the rest.
143. **A full-screen overlay needs every ancestor free of transforms.** `position: fixed` inside a parent with any
     transform (even an identity matrix left by an entrance animation) is fixed to that parent, not the window.
     Remove the transform while the overlay is open (Q-Day Research, 4 Dec 2026).
144. **Close overlays without `history.back()`.** It is asynchronous and can land after other navigation; replace the
     overlay's history entry instead, and let the back button close it via `popstate`.
145. **Don't show more precision than the evidence has.** A date to the month that moves several times a day reads as
     noise to an expert. Round to what the sources support (quarters for Q-Day), change on a fixed cadence, and weigh
     peer-reviewed work and demonstrations above preprints (Q-Day Research, 4 Dec 2026).
146. **AI scores of named companies go behind consent, with a right of reply.** Hide them until the reader accepts
     they are AI-managed and may be wrong, label every panel, and give the company a link to reply with a source.
147. **A failed source check is not evidence against a claim.** Rate limits (429), server errors (5xx) and timeouts
     should keep the last good result for a grace period, not withdraw the claim (Q-Day Research, 4 Dec 2026).
148. **A workflow that commits to `main` will race your own releases.** Run `git pull --rebase origin main` just
     before each push in the workflow, and give a job that starts another workflow `actions: write`, or it fails with
     a 403 (energy-resilience, 4 Dec 2026).
149. **A publisher may update an existing page rather than post a new one.** A watch that only looks for new links
     misses decisions; read each page's own "Last updated" date as well (energy-resilience, 4 Dec 2026).
150. **Publishing kept data must not undo newer hand edits.** Restoring a failed run's whole `data/` folder put back an
     older version number, so the live site showed the previous release. Keep main's copy of any file a person
     changed since that run, and check the live version after every publish (Qday-Research, 5 Dec 2026).
151. **Sweep window widths, not just named devices.** Layouts broke at 700–1199 px while the phone, tablet and laptop
     checks all passed. Check several widths between phone and laptop for overflow and squeezed cards
     (Qday-Research, 4 Dec 2026).
152. **Test the live site, not just the build.** A private site behind Cloudflare Access can be checked by a GitHub
     workflow with a Cloudflare service token (Service Auth policy; the token's Client ID and Secret as GitHub secrets):
     open every page or view, record "no data" messages and errors, keep screenshots. It found problems no local test
     could: a publisher's changed units, broken symbols in a source file, charts hidden behind tabs (energy-resilience,
     5 Dec 2026).
153. **A deploy renames the site's files even without a version change.** Pages left open then fail to load parts;
     reload once when the site answers but a file is gone, not only when the version number rises (energy-resilience,
     5 Dec 2026).
154. **Give a long-running check its own queue.** A short check started by each deploy cancelled a long sweep that shared
     its concurrency group; separate groups and separate results branches (energy-resilience, 5 Dec 2026).
155. **Browser speech: reuse what already works on Stuart's devices.** In Edge on Windows the first British "natural"
     voice is "Ada Multilingual", which would not speak for a page; guessed fixes (pauses, resume, retries) did not help.
     The energy app's method works: rank Sonia/Libby first and Multilingual voices last, cancel, then queue every
     sentence at once; show the voice in use on screen and offer a Voice list (Qday-Research 5.9.5, 5 Dec 2026).
156. **"Still loading" is not "did not load".** Start a loading value as `undefined`, not `null`, so the page says
     "loading" and anything waiting for it keeps waiting; a slow load had been shown as a failure (energy-resilience
     4.245.1, 5 Dec 2026).
157. **Ask what makes people stop and think, not what scores them.** A short self-check works best with concrete
     scenarios, an honest "Don't know" (scored lowest) and one "Why we ask" line with its source; if answers are saved by
     position, change the storage key when the questions change (Qday-Research 5.11.0, 5 Dec 2026).
158. **A shared copy that refetches "when stale" must also remember failed tries.** Otherwise, after one bad answer, every
     visitor's refresh asks the source again, and a free API soon answers "too many requests" (HTTP 429) to everything.
     Record when the next try is allowed, stop at the first 429, wait longer each time, and keep showing the last good copy
     with its time (energy-resilience 4.260.4, 6 Dec 2026).
159. **A temporary raise should end by itself.** When Stuart raises a cost cap (or any limit) "for this month",
     store it against the month (e.g. `capByMonth: {"2026-12": 60}`) beside the standing value, so it lapses without
     anyone remembering to lower it (Qday-Research, 6 Dec 2026).
160. **Retiring a board: remove the card, disable its workflows, keep the site.** Disable each workflow in GitHub
     (it stays reversible), check a push starts no run, and move any hub test or og:image that used the card
     (Quantum Observatory, 6 Dec 2026). GitHub's own pages-build-deployment cannot be disabled; it runs only for
     branch-published sites.
161. **Speech: split sentences only at "full stop + space"** and hand a failing voice over from the sentence that
     failed, not the start (Qday-Research 5.11.2: decimals were dropped, the opening line was said twice).

162. **Speech that repeats only on the first run after a refresh is the browser starting up.** Edge loads its online
     voices late and can replay the first utterance. Wait for `voiceschanged` (time-limited) and speak a silent
     warm-up (volume 0) once per page before the first real sentence (Qday-Research 5.11.4, confirmed in Edge).
     Ask early whether a fault happens every time or only the first time.


163. **Chain commit steps with `&&`, and read the test count before committing.** `npm test; git commit` commits even
     when a test failed; `npm test && git commit` does not. Check for `# fail 0` (energy-resilience 4.301, 8 Dec 2026).
164. **A background wait-then-release can hit its time limit after the push.** Check the log and `origin/main` before
     re-running it, or you release twice (energy-resilience 4.292 and 4.302, 8 Dec 2026).
165. **A colon followed by a space inside a plain one-line YAML value breaks the whole workflow file.** GitHub then
     reports the workflow as having no `workflow_dispatch` (HTTP 422) and nothing can start it. Quote such values, and
     keep a test that checks each workflow line (energy-resilience 4.323, 9 Dec 2026).
166. **A wait loop using `pgrep -f "<text>"` matches its own command line**, so it waits for ever. Wait on a line in
     the job's log instead (energy-resilience 4.319, 9 Dec 2026).
167. **`cmd | tee` in a GitHub workflow hides a crash.** The default shell has no pipefail, so the step goes green
     having done nothing. Put `defaults: run: shell: bash` on any job that pipes (it adds pipefail). Also: git keeps no
     empty folders, so create output folders in code (energy-resilience 4.328.1, 10 Dec 2026).
168. **Ask an AI for a JSON list with room to spare.** Answers cut off at the token limit come back as broken JSON, and
     thinking models spend part of the limit before writing. Log the stop reason and keep the whole entries of a cut-off
     list (energy-resilience 4.328.1, 10 Dec 2026).
169. **When a person often ends sessions without "wrap up", audit their messages against the repo.** Read every
     request and decision in order, search the docs and changelog for each, and list gaps (built but not written down,
     decided but not in the rules, plan status lines now wrong). Record the result in the repo (energy-resilience
     docs/PROMPT-AUDIT.md: 201 items, 11 gaps, 11 Dec 2026).
170. **Turn "did I wire everything up?" into a test.** One audit test that reads the real lists (layers, the AI's menu,
     full-only lists, sources, README, attribution) fails the next time something new misses a place. The first run
     found a full-version layer offered to everyone and 32 sources missing from the README (energy-resilience 4.348).
171. **A test port in use may be a release in progress.** Do not stop the server on it; wait, or the release fails
     (energy-resilience, 11 Dec 2026).
172. **A cloud session can't see a USB controller.** Check hardware through the browser it will be used in: the hub's
     `pad.html` (Controller check) shows every button and stick and gives a summary to paste back (11 Dec 2026).
173. **Test controllers with a simulated pad.** Replace `navigator.getGamepads` before the page loads (Playwright
     `add_init_script`) with an object whose `buttons[i].pressed` and `axes` the test sets; read once per frame in the
     page, so wait a frame or two after each change (Starlane `test_gamepad.py`, RetroArcade `checkPad`, 11 Dec 2026).
174. **Add controllers to pages you mustn't edit by framing them.** A same-origin wrapper page can send key presses into
     a frame (`new frameWin.KeyboardEvent('keydown',{key})` dispatched inside it), so every game that understands keys
     gets a controller for free (RetroArcade `play.html`, 11 Dec 2026).
175. **Two rigs, one port.** Starlane's and ApolloMaths' rigs both default to 8765 and serve each other's files; run
     one at a time or set `RIG_PORT` (11 Dec 2026).
176. **When a feature is added "to the games", check every door a child can open.** Controllers went into Starlane and
     the Retro Arcade, but ApolloMaths also has 11 built-in games that look the same; that's where Stuart tried it.
     Chromium reads gamepads in same-origin frames as well as the top page (no frame-focus rule), so framed sites were
     never the problem (ApolloMaths 2.92, 11 Dec 2026).
177. **Leave a pixel of slack in layout checks.** A header that measured exactly the iPad width locally failed in CI by
     1 px because CI's fonts render slightly wider; give width checks a small allowance or keep real space spare
     (energy-resilience 4.363, 12 Dec 2026).
178. **Check the extremes of every new data series before charting it.** Meter faults (0 Hz frequency, 0 MW wind) and
     "Total" or "Cumulative total" rows in published tables look like real points and make false records; filter them,
     count what was left out and say so (energy-resilience 4.364–4.365, 12 Dec 2026).
179. **An element screenshot of a scrolling window shows blank space below the fold.** It is the window's clipping, not
     a bug; scroll the window itself and take screen shots to see the rest (12 Dec 2026).
180. **A new modal changes what Esc does in every test.** A "working on it" screen whose Esc means Cancel made an old
     test's Esc reopen the previous view, which covered the next window and failed four unrelated checks. After adding
     a modal or overlay, search the tests for `Escape` (energy-resilience 4.405, 14 Dec 2026).
181. **One-off requests passed to a window can be lost if it mounts twice.** A window that reads and deletes a stored
     request, and also listens for an event, came up empty when it mounted twice (the event fell between mounts). Keep
     the request in memory for a few seconds; logging every app event in the live check found it in one run
     (energy-resilience 4.406, 14 Dec 2026).
182. **Check screenshots as each kind of user, not only the owner.** A merge copied evidence
   with its author's email, which the other person could then see. Look at what a non-owner sees
   whenever data moves between private records. (energy-resilience, 2026-12-14)
183. **Keep a demo apart with one marker table and one query clause,** not a flag in every
   screen: every list adds the same clause, reset deletes only marked rows, and nothing real
   can be touched. (energy-resilience, 2026-12-14)
184. **Check every screen at many device sizes, and change the size while it is open.** Folding phones (Galaxy Z
     Fold) change size mid-session; one-size checks missed a goal off the bottom of phones, a results screen a
     controller couldn't leave, and panels that never re-laid out. Long text that auto-shrinks to fit is unreadable on
     phones: use fixed sizes per device and let it scroll (StarlaneRoblox 0.20.0, 2026-12-15).
185. **On touch, a press should be a tap, not a touch.** A thumb landing to drag the view, or sliding over a button
     while steering, must not trigger anything: count only short, still taps, and need a hold for anything big
     (StarlaneRoblox 0.20.1, 2026-12-15).
186. **Helpers share one web-search allowance, and may not be able to open pages at all.** Several research helpers
     used the whole turn's searches, so the planned independent second check could not run; and they could read only
     search summaries, not the pages. Set each helper a search budget, keep some back for the check, and record against
     each fact how it was confirmed (page read, or summary only) (StarlaneRoblox 0.21.0, 2026-12-14).
187. **A screen with a timer must fit without scrolling.** The size check passed a timed question because scrolling
     lists count as fitting, yet a phone showed one and a half of four answers. For anything on a clock, check that
     every choice is on screen at the smallest size, and look at the picture (StarlaneRoblox 0.21.0, 2026-12-14).
188. **A guard test must not spell the word it hides.** Six tests that checked a name never appears in the site or
     docs each contained that name, in the pattern or in the failure message. Compare a fingerprint (a hash) of each
     word instead, and keep the message neutral (energy-resilience 4.418, 2026-12-14).
189. **Changing the words on a window is not the change.** A window said "it does not search the internet" for three
     days while the request behind it still had search switched on. When a rule changes what the software does, change
     the call and put the test on the call, not only on the sentence (energy-resilience 4.417, 2026-12-14).
190. **"Small" is judged by what a person sees, not by the size of the change.** A one-line fix for a blank title would
     have put new words in large type on the opening screen of 18 talks, two days before a presentation. Before calling
     a change small, look at every place the value is drawn; when in doubt before an event, leave it and say so
     (energy-resilience 4.418, 2026-12-14).
191. **Averages of timings hide the truth when old records are mixed in.** A speed table kept averaging records made
     before a measuring fix, so "first map" read 5 to 80 minutes while real opening times were 2 to 3 seconds. After
     fixing how something is measured, count only records made since the fix, show the middle value and how many
     records it rests on, and say what was left out (energy-resilience 4.420, 2026-12-14).
192. **Libraries have limits a local test cannot reach.** Drawing about 67,000 map points as icons instead of dots
     passed the map library's per-tile limit and stopped the map drawing for one user; the local build had no such data,
     so no test saw it. Keep dense layers simple when zoomed out, and read the error records' traces: they named the
     cause (energy-resilience 4.420, 2026-12-14).
193. **A screen must not promise what the next screen refuses.** A chart drew an eight-jump route and the drive
     then said only "Not enough fuel", with nothing to set the first step; the owner went round in a loop. When
     one part shows a plan, follow it through to the part that carries it out, and make every refusal say what to
     do next (StarlaneRoblox 0.29.0, 2026-12-15).
194. **Count what was really placed, not what was asked for.** A layout asked for stools on top of the table
     they belonged to; the placing function quietly refused each one, so no café had a seat for seventeen
     releases. Where a function may refuse without an error, test the result exists (StarlaneRoblox 0.29.0,
     2026-12-14).
195. **A check that is "still running" has not failed.** A publish worked, but the hosted check after it sat
     waiting for five minutes and the job went red; run again, it passed unchanged. Read the log before
     believing a red cross, and let the script start a slow check a second time before failing
     (StarlaneRoblox 0.29.0, 2026-12-14).
196. **Check a clip is whole before reading it.** A 14-second clip arrived with 6 seconds of picture. Compare
     the number of frames with the length, say what was and was not seen, and label any guess about the rest
     as a guess (StarlaneRoblox, 2026-12-15).
197. **Tests must count what is there, never hard-code how many there are.** A "lots of games" check expected
     "1 / 51" (11 real games + 40 pretend). Every AI run that added a game got "1 / 52" and was held back four
     weeks running, though the AI's work was fine. Read the failing check's name before blaming what it tested
     (RetroArcade, 2026-12-14).
198. **A held-back attempt's pull request blocks the next one on the same branch.** GitHub allows one open pull
     request per branch; a retry that reuses the branch name can't open its own and falls back or fails. Close
     the leftover first (RetroArcade, 2026-12-15).
199. **Read the error log before guessing at a cause.** "This game needed two players" looked like a co-op rule;
     the code always let one person do both halves. The log showed the puzzles had failed for everyone in an
     older version, and the task's wording ("one does this, one does that") did the rest (StarlaneRoblox 0.43.0,
     2026-12-15).
200. **A new state that "counts as" an old one inherits all its rules.** Landing counted as docked, so the
     airlock of a ship parked on a planet would have opened onto the space station. When you add a special case
     of an existing state, list every rule that reads that state and decide each one (StarlaneRoblox 0.43.0,
     2026-12-15).
201. **A way out belongs to the state, not to a button.** A seat was let go only by the buttons on its last card, so
     closing the card any other way left the player stuck. Release people whenever the thing holding them ends,
     however it ended (StarlaneRoblox 0.371.0, 2026-12-26).
202. **Don't run two batches of tests in one folder if the runner writes files there.** They pull files from under
     each other and it looks like a missing module. Name everything in one run, or use a second git worktree
     (StarlaneRoblox 0.375.0, 2026-12-26).
203. **A check that isn't in the usual run stops being a check.** A walk-through test had been failing for dozens of
     releases and nobody saw, because it was never added to the list the test command runs. Add every new check to
     that list the day it's written, and fix its clock: this one also passed or failed by the time of day
     (StarlaneRoblox 0.390.1, 2026-12-27).
204. **A largest text size in pixels is a small size on a big screen.** Subtitles capped at 34 pixels were fine on a
     phone and half the usual size on a 2560-wide window. Size important words as a share of the screen's height, with
     a smallest size, and look at the biggest screen as well as the smallest (StarlaneRoblox 0.391.0, 2026-12-28).
205. **A workflow that fails in two seconds with no steps and no log never started.** Read the reason from the check
     run's annotations (`gh api repos/OWNER/REPO/check-runs/JOB_ID/annotations`). If it says an Actions budget is
     preventing further use, the code is fine: only Stuart can raise the budget, then re-run the failed job
     (StarlaneRoblox 0.445.0, 2026-12-31).
206. **A test that stops early can still say OK.** A new check hit an error half way and printed it, but nothing had
     failed by then, so the run said OK. End every test by checking that it reached its end, and look for errors in
     its output, not only for the word OK (StarlaneRoblox 0.447.0, 2026-12-31).
207. **A stand-in that says yes to everything hides mistakes.** Our pretend Roblox accepted any request to load a file, so
     every test passed while the real one refused the same request on every computer. When you fake an outside service
     for tests, make it refuse what the real one refuses, and when a call "fails", search the maker's forum for that
     exact call before blaming one person's connection (StarlaneRoblox 0.447.1, 2026-12-31).
208. **A preview must not flatter.** Our picture tool had a special rule that made clouds see-through, so every check looked
     right while the real game drew a solid grey ball. Copy the real platform's rule, even when it
     makes the picture look wrong: that is the bug showing itself (StarlaneRoblox 0.447.2, 2026-12-31).
209. **Read the rules back before opening a switch.** One switch held two features. The rules the owner had approved fitted
     one of them and broke the other, so opening it as it stood would have gone past his yes. List what a switch
     really lets in, compare it with the words he agreed to, and split it if they differ (StarlaneRoblox 0.449.0, 2026-12-31).
