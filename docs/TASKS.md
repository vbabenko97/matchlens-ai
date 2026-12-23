# MatchLens AI — milestone checklist

Update this file after verified work. A task is done only when the acceptance checks pass; no invented completion claims.

- [x] M0 (Oct 20): Decide minimal Python stack, project layout, install/format/test commands. Initialize tests and CI. Record deployment plan and available Azure/Microsoft credentials without copying credentials to git.
- [x] M1 (Oct 20-21): New deterministic synthetic generator and schema validator; reproducibility and invariant tests; checked-in tiny demo fixture.
- [x] M2 (Oct 21-22): Metrics and 2-4 robust key-moment detectors; unit tests with hand-checked fixtures.
- [x] M3 (Oct 23-24; live Foundry Responses API v1 call verified by `azure-check` on 2026-10-24, evidence in `docs/evidence/azure-check-2026-10-24.json`): Evidence-grounded cards with claim checks, Microsoft Foundry/Azure path, clearly labeled offline fallback; two distinct audience modes.
- [x] M4 (Oct 20, local; public hosting is M5): Browser UI, match replay, overlays, downloadable overlay JSON, integration tests.
- [ ] M5 (Oct 26; **partial**: public demo live on GitHub Pages at https://vbabenko97.github.io/matchlens-ai/, smoke test green; accessibility code pass done (screen-reader check pending); video recorded and published on 2026-10-27, https://youtu.be/4q2mIk0xPjs): Public deployment, accessibility check, real demo rehearsal, README, short video recorded and published.
- [ ] M6 (Oct 27): Final originality/security/requirements audit, public repository, demo link and video link; complete actual Innovation Studio submission before deadline.

## Latest checkpoint (2026-12-23): Azure demo offline, GitHub Pages is the public demo
- **Found:** the Azure host answers 404 on every path. Its subscription is a free trial with the spending limit on, and Azure reports it as `Disabled`. The operator has no credit left and does not upgrade to pay-as-you-go. The date it went offline is not known: the last daily check passed on 2026-11-10, and later scheduled runs skipped the tests because the monitoring window had ended.
- **Changed:**
  - README and DEPLOYMENT name GitHub Pages as the public demo and describe the Azure deployment as past. SUBMISSION keeps the submitted text, with a note at the top.
  - `public-smoke.yml` has no daily schedule any more. It runs after each deploy and by hand, and fails instead of skipping when it has no URL to test.
- **Kept:** `deploy-swa.yml`, `api/` and the live-check code, so the site can be deployed again to an active subscription.
- **Verified:** unit tests 589 passed, 1 skipped; e2e against https://vbabenko97.github.io/matchlens-ai/ 65 passed, 5 skipped; `ruff check .`, `ruff format --check .` and `actionlint` on the smoke and both deploy workflows pass. The e2e suite was not run on the local targets, because no application code changed.
- **Next (operator approval needed):** merge, then set the repository homepage to the Pages URL and delete the unused `AZURE_DEMO_URL` variable.

## Checkpoint (2026-10-27): demo video recorded and published
- **Goal:** record the demo video from the deployed version by `docs/VIDEO_SCRIPT.md`, publish it and link it. The Azure host served `296eb06` (PR #40): its `app.js` matched that commit byte for byte on 2026-10-27.
- **Video:** <https://youtu.be/4q2mIk0xPjs>, 1 min 38 s, 1920×1080 at 30 fps, English captions burned in. The voice-over is synthetic (ElevenLabs). The operator uploaded it to YouTube.
- **Recording.** Claude Code recorded the browser shots from the Azure host with Playwright's Chromium (headless, 1920×1080, 125% zoom), drew a visible pointer, and cut the shots to the voice-over with ffmpeg. The recording scripts are not in the repository.
- **The live call.** The live-check button was pressed once, at 2026-10-27T17:26:20Z, on the 77' analyst card: 4 model calls, 11,089 tokens, 10.5 s, all 4 claims verified at the first attempt. The video shortens the wait and labels the cut "wait shortened".
- **Differences from the script.**
  - Telemetry shot: query 5, with its window widened to one day, ran with `az monitor app-insights query` and appears as terminal output instead of the portal's Logs page. It shows the row of the live call above.
  - Feed shot: the output of a real `feed --seed 1 --speed 120 | stream -` run was captured with each line's arrival time and replayed in a terminal-style page. The 77' goal arrived after 41.7 s, not the 38 s the script gives.
  - Voice-over: "work with these facts", as the README and SUBMISSION say. VIDEO_SCRIPT now says the same.
- **Ukrainian lines.** The operator read the four Ukrainian lines that the video shows (on the 77' and 81' cards) and found no error. The other Ukrainian lines have still not been reviewed by a person.
- **Docs.** README and SUBMISSION link the video. DEPLOYMENT records the live call's telemetry row.
- **Verified:** ffprobe gives 98.1 s, H.264 video and AAC audio; YouTube's oEmbed endpoint answers for the link with the video's title; the telemetry row was read with `az monitor app-insights query`. No code changed, so no tests were run and no redeploy is needed.
- **Next:**
  1. Paste the video link into the Innovation Studio form.
  2. Screen-reader pass (`docs/ACCESSIBILITY.md`), still open.
  3. Merge this change, then tag once and submit before 2026-10-27 23:59 PT (2026-10-28 07:59 Vienna): `git fetch origin main && git tag -a v1.3-submission FETCH_HEAD -m "Submission version" && git push origin v1.3-submission`.

## Checkpoint (2026-10-26): bug hunt before the demo
- **Goal:** read the whole repository again for hidden bugs before the demo is prepared. Python core read in full; the web UI, the live-check function, the SWA config and the workflows reviewed in a browser (Playwright on local Chromium). Only real defects are fixed; no feature added.
- **Fixed, visible in the public demo.**
  - Casual 56' card (seed 1) said "The move began with a throw-in, then 7 passes"; 6 passes followed. `build_up_passes` counts the restart pass that starts a chain, and `_move` counted it again as one of the passes after it. It affected 35 of 215 goals over seeds 1-60 (every chain started by a kick-off, goal kick or throw-in). The analyst line ("7 pass(es) before the shot, started by throw in") was right and is unchanged. The extra matches had the same error on one card each (seeds 103, 123, 124).
  - Consequence for the recorded personalizer run: the 8 rewrites of that line still say 7, so the checker now keeps the English fact for them (published replay: checker 4 -> 12; 52 of 232 lines in English). Where the run made no second attempt, the replay now stops (`NoRecordedRetry`) instead of reporting `recorded_foundry_personalizer unavailable (IndexError)`.
  - "See the AI get fact-checked" after the replay had passed the 77' card (for example after "Watch the comeback") scrolled to the card without its spotlight and with the claim list folded: `showAiCheck` set the spotlight after the redraw and the card cache key did not change.
  - Evidence shown on the pitch, and the event in the inspector, stayed after Restart or any seek back before it (the 77' move drawn at 0-0). `seek` now clears selected evidence that has not happened yet.
  - Timeline marker tooltips and `aria-label`s carried the card title ("Full time: Eastvale Athletic come from behind to win 2-3") from kick-off; they now say only kind and minute ("Full time FT", "Goal 81'").
  - The claim check's response-ID list and the analyst "Wording" closed on every card redraw; their open state is kept like the other folds.
- **Fixed, not in any demo match** (the six published bundles are byte-identical with and without this part):
  - `comeback` was used when the team had already led since it trailed (seeds 16, 43, 56, 59, 69, 110, 156, 175, 198 of 1-200), for example "were 1-0 down in minute 2. Goals in minutes 13, 16, 48 and 85 turned it around" for a team that led 1-3 at 48'. Such a goal is now `back_in_front`, citing the goals since it last trailed; `check_line` rejects a comeback whose team led on the way back.
  - `redemption` ("this time it went in") was added to every later goal of a player who had missed a big chance, not only the first goal after it (seeds 53, 63, 91).
  - `validate` did not catch the same player ID in both squads (it compared set sizes per squad); a match file could pass with one. The generator never produces one.
- **Found, not fixed (low impact, noted for after the deadline).**
  - A first-half event pinned to 45:00 is shown as minute 46 and counted in the 45'-60' window; one card in seeds 1-200 (seed 58, a 45:00 goal "in minute 46"). None in the demo matches. A fix changes `minute_of` or the generator, and so the recorded runs.
  - Space after clicking a shortcut or a marker presses that button again (focus stays on it). For recording: click the pitch first, or use the play button.
- **Verified:**
  - `python -m pytest -q` gives 727 passed, 3 skipped (e2e on local Chromium, both local targets); `ruff check .` and `ruff format --check .` pass.
  - Each new regression test fails on the old code: the move-line tests (cards), back-in-front and redemption (story), the shared player ID (validator), and the three browser tests (AI-check spotlight and response IDs, evidence cleared on seek back, marker labels).
  - The deploy export command (`deploy-pages.yml`) builds. Against the old build, the demo match differs only in the 56' move line (card, overlay cue, its 8 personalized variants), and the extra matches only in their move lines from a throw-in (seeds 103, 123, 124: one card each, one pass fewer).
- **Merged and deployed:** PR #40 squash-merged as `296eb06` after green CI on the PR head `7294cd0` (test 3.11, test 3.13, e2e). Both deploys of `296eb06` succeeded, each with its smoke job (e2e against the public URL): SWA [run 40367964384](https://github.com/vbabenko97/matchlens-ai/actions/runs/40367964384) with 64 passed, 6 skipped; Pages [run 40367968855](https://github.com/vbabenko97/matchlens-ai/actions/runs/40367968855) with 65 passed, 5 skipped. That is 3 more passed than the previous deploy on each host: the new browser tests, which fail on the old `app.js`. No live-check call was made.
- **Next:** record the video from this deployed version (the 56' casual card reads "then 6 passes"; pause with the play button, not Space, after a shortcut). The other open steps are in the "review fixes before the video" checkpoint: the screen-reader pass (1), the video link (3), the tag and the submission (4).

## Checkpoint (2026-10-26): docs reviewed for a first-time reader
- **Goal:** review the README and the docs for a reader who has not seen the project, and correct facts that changed since they were written. TASKS (this log) and SPEC (the agreed requirements) keep their wording. No code change, so no redeploy.
- **Facts corrected.**
  - AZURE_VERIFICATION 5b described the four-card recording of 2026-10-24. `agent-review` now reviews seven cards and puts its test claim on the 5' card (`away.goals:asof:ml1-00089 = 2`). The recording used 19 calls, with 39,839 input and 1,795 output tokens.
  - DEPLOYMENT records the deploys of `6629d39` (2026-10-26, both hosts) and the export command the workflows run.
  - DATA_MODEL points to the stream processor.
  - The README quotes the fallback label exactly. It now says that the second personalizer attempt also retries the checker's rejections (23 of its 40 verified lines had been rejected by the critic).
- **Reader fixes.** README: the opening runs from what it is, to the screenshot, to the links; the pipeline table is a list; "validator", "event validator" and "checker" each name one thing; a clone command is added. README and SUBMISSION say "work with" for "work around". The docs drop milestone codes and Latin abbreviations.
- **After review of the PR.** The README heading is "Try the demo", because the 60 seconds had no source. AZURE_VERIFICATION step 5 points to DEPLOYMENT, replacing a README section that does not exist. DATA_MODEL marks the press-win regression as history.
- **Left for the author:** 7 flags, listed in the PR. Among them are the editorial-review story told twice in the README and the voice-over's "work around these facts" (change it only if the video is not recorded yet).
- **Verified:**
  - `python -m pytest -q` gives 713 passed, 3 skipped; `ruff check .` and `ruff format --check .` pass.
  - A per-file token diff shows every number, URL, code span, link target and quoted string kept, except the logged corrections.
  - Relative links and anchors resolve, and the README renders through GitHub's markdown API.
  - A reader given only the README, and a reviewer checking each changed claim, read the result. Their findings are applied.
- **Next:** unchanged from the checkpoint "review fixes before the video" below.

## Checkpoint (2026-10-26): stream shot in the video, runner pinned
- **Goal:** act on a second review before the video, without changing the app. The review's main code suggestion, cards for press wins, is not taken: seed 1 has 6 press wins next to its 7 cards, `story.py` has no "why" lines for them, the recorded personalizer and agent runs do not cover them, and the 77' press win is the build-up of the 77' goal.
- **Video script.** The terminal shot (`matchlens feed --seed 1 --speed 120 | matchlens stream -`, 4 s) opens the 0:10–0:26 shot instead of being optional, so the video shows the match taken one event at a time, not only the replay. The voice-over for that shot is 33 words in 16 s. The quoted terminal lines (`76:44  event 1206 arrived: shot (goal), 2-2`, `▸ casual card published: Eastvale Athletic draw level`) were checked with `--speed 0`.
- **Submission text.** The testing instructions say that the page replays a match processed in advance and that the stream processor gives the same cards one event at a time.
- **CI runners.** `ubuntu-latest` is moving to Ubuntu 26 (run annotation since 2026-10-19), and the daily public smoke test runs through 2026-11-10. All jobs now name `ubuntu-24.04`, the image the last green runs used (CI run 40319566474).
- **Verified:** `python -m pytest -q` gives 713 passed, 3 skipped (e2e on local Chromium); `ruff check .` and `ruff format --check .` pass. The app code is unchanged, so no redeploy is needed for the video; the pinned runner is checked by the CI run of this PR.
- **Next:** unchanged from the checkpoint below.

## Checkpoint (2026-10-26): review fixes before the video
- **Goal:** fix what a review found before the video is recorded from the deployed version; no new feature.
- **Lower-third on the pitch.** With a language and club chosen, it showed the personalizer's rewrite with no AI label (at `?t=4862&lang=uk&follow=away`, a Ukrainian line), although the README says AI wording is labelled wherever it appears. It now always shows the card's template title and first "why" fact, as `broadcast.html` does; the cards keep their language. A new e2e test checks the English title and "why" line at that URL; it fails on the old `app.js` on both local targets.
- **`fan-uk.png` retaken** from the local static build (the Pages workflow's flags, written outside the repository), 1440×900, `?t=4862&lang=uk&follow=away`, Live play, **More (3)** open on the 81' card, Playwright's bundled Chromium (headless shell 1248).
  - Rendered in the same browser with the old `app.js`, only the lower-third's fact line differs (x 194–708, y 653–667).
  - The committed old image came from a browser with different font rendering, so a pixel diff against it changes text across the whole page; Google Chrome and Playwright's full Chromium differ from it even more. The content is otherwise the same.
- **Local run.** README "Run it locally" and SUBMISSION now give `serve --offline` with the three trace options of the Pages build. That command shows the Language and Follow choice and the recorded 77' claim check ("Pressures applied: 131" rejected); without the trace options neither appears (checked in a browser on both).
- **Nested JSON on the live endpoint.** On Python 3.11 a body of 1,000 `[` (under the 1,024-byte cap) raised `RecursionError`, which escaped the handler: HTTP 500 and no telemetry line. `RecursionError` now takes the bad-request path: 400 `bad_request` and the same telemetry record as other bad requests. The new test in `tests/test_live.py` forces the error on every Python version; before the fix it failed on 3.11.14 and 3.13.5, after it passes on both.
- **Model-call bound.** DEPLOYMENT and the `DAILY_LIMIT` comment said 12 model calls per check. The code allows up to 24 generation requests per check (6 per attempt, 2 attempts, each resent once when its answer is cut off), and HTTP 429 and network retries add HTTP requests on top. The "few dollars a day" worst case is removed, because the stated figures do not support it.
- **Lint.** ruff 0.12.0 reported UP038 at `io.py:71`; the check is now `isinstance(v, int | float)`. The ruff that `pip install -e ".[dev]"` installs (0.17.2) passed before and after.
- **Wording.** SUBMISSION: the replay runs in the browser and the live check calls Azure; the German and Ukrainian lines come from a recorded personalizer run, and the editorial reviews were done by AI, not checked by a human. README: the same about the reviews in the controls table; short definitions of lower-third, browser source, seed, xG and xPass; "challenge §4.1" and "§4.1 (vi)" link the official rules (numbering checked: 4.1 Hackathon Challenge, item (vi) Multi-language storytelling).
- **Verified:** `python -m pytest -q` (e2e on local Chromium) gives 713 passed, 3 skipped (the Azure Functions adapter test without `azure-functions`, and the no-personalizer test on both local targets); `ruff check .` and `ruff format --check .` pass with ruff 0.12.0 and 0.17.2. No Azure or Foundry call was made.
- **Merged and deployed:** PR #36 squash-merged as `6629d39` after green CI on the PR head `2beb93c` (test 3.11, test 3.13, e2e). Both deploys of `6629d39` succeeded, each with its smoke job (e2e against the public URL): SWA [run 40317570596](https://github.com/vbabenko97/matchlens-ai/actions/runs/40317570596) with 61 passed, 6 skipped; Pages [run 40317574235](https://github.com/vbabenko97/matchlens-ai/actions/runs/40317574235) with 62 passed, 5 skipped. Both hosts serve the new lower-third code (`app.js` checked on 2026-10-26). The smoke tests never press the paid live-check button, so no live call has been made on this version yet.
- **Next:**
  1. Screen-reader pass (`docs/ACCESSIBILITY.md`), still open.
  2. Record the video from this deployed version (`docs/VIDEO_SCRIPT.md`). Leave time in case the one live call fails (daily cap used up, Foundry error); the page then keeps the recorded run and says so.
  3. Add the video link to the README and the form, and record it here.
  4. Tag once and submit before 2026-10-27 23:59 PT (2026-10-28 07:59 Vienna): `git fetch origin main && git tag -a v1.3-submission FETCH_HEAD -m "Submission version" && git push origin v1.3-submission`.

## Checkpoint (2026-10-25): casual redesign — comparison bars, lineups, short cards
- **Why:** the operator found the casual view text-heavy (a reference: a broadcast match centre with bars and lineups). UX and the video are 20% of the score. Approved after a prototype with screenshots on real data.
- **Casual Fan** (Analyst keeps every line and the tiles):
  - **Comparison bars** instead of the four tiles: shots, on target, synthetic xG (drawn fainter, labelled), pass accuracy, pressures, ball wins.
    - The values are as of the replay time. Shots, xG and pass accuracy come from the same steps as the analyst tiles (equal at every tested time).
    - On target, pressures and ball wins are summed from the players' running stats, which the unit tests already tie to the team metrics.
    - No possession share (not modelled), no player ratings (they would be invented).
  - **Short cards:** title and the first "why" line (the lower-third's line); the other checked lines, and the personalizer's note, under a native **More (n)**. The "checked" and wording labels stay visible. The template narrative's "Wording" fold is analyst only.
- **Lineups** (both modes):
  - A **Live play / Lineups** toggle above the pitch (`?view=lineups`).
  - Both squads in their formation from the match metadata (4-4-2), with number, initial and surname (the generated squads share surnames), and a ball per goal scored so far.
  - Select a player, by click or Enter/Space, to follow them: the same state as the **Player** picker. The lower-third stays with the live view.
- **Bug found by the new tests:** before the first goal, the lineup's redraw key was "", which meant "not drawn", so the lineup stayed empty until a goal; fixed.
- **Verified:**
  - New e2e tests (both local targets):
    - the bars equal the analyst tiles at four times, and the summed stats at full time; analyst shows tiles;
    - the lineup has 22 players and the formations, a goal appears only once scored, and the goals at full time equal the final score;
    - follow and unfollow by click, Enter and Space (Space does not start playback), with focus kept;
    - the casual cards lead with the why line, fold the rest, and keep **More** open across re-renders; analyst has no **More**;
    - 320 px reflow with names hidden;
    - 24 px targets in the lineups;
    - the bars are not clipped on narrow screens.
  - axe-core 4.10.2: 0 violations in five new states ([ACCESSIBILITY](ACCESSIBILITY.md)).
  - Full suite: `python -m pytest -q` (e2e on local Chromium) gives 711 passed, 2 skipped; `ruff check .` and `ruff format --check .` are clean.
- **Docs:** README (what an editor gets, the tour, the pipeline table, UX with `lineups.png`), SUBMISSION (pitch, testing steps, image 8), VIDEO_SCRIPT (the fan shot opens **More** and follows Ugo Vale on the lineup; 223 words), ACCESSIBILITY. Screenshots `comeback`, `fan-uk`, `recap`, `ai-check` retaken and `lineups` added, from the local static build (1440×900).

## Checkpoint (2026-10-25): before the video — template label and a telemetry shot
- **Goal:** two presentation fixes before recording, no new feature.
- **Template label.** Every English card ended with "Offline template · not an Azure response". It sat in the video's first frame and in the README's main screenshot, and in an Azure hackathon it reads like a failure. On this page, template wording is the design, not a fallback: facts are rendered from structured data.
  - The chip now says what the wording is: **"Template wording · no AI"**.
  - Its tooltip: "Rendered from match events by deterministic templates; no model wrote this wording."
  - Footer: "English card wording comes from deterministic templates, not from a model (no AI)."
  - Unverified AI wording keeps "AI wording · NOT VERIFIED" and its full label. The bundle's narrative label (`OFFLINE_LABEL`, also used by the CLI's real fallback path) is unchanged.
- **Screenshot.** `docs/images/comeback.png` was retaken from the local static build (Pages export, 1440×900, `?t=4862`, the system Chromium). A pixel diff against the old image changes only the two chips (bounding box x 1133–1353, y 504–758). The other screenshots do not show the chip.
- **Video script** (`docs/VIDEO_SCRIPT.md`):
  - the 1:26–1:42 shot adds 3 s of Tab G, the live call's row in Application Insights, before 2 s of the Azure diagram;
  - voice-over: "Each request lands in Application Insights with its tokens and verdicts." The shot has 33 words (124 per minute), the video 217;
  - Tab G: how to open Logs, the 2–5 min delay (record it separately), and what to keep out of frame (account e-mail, subscription ID, connection string);
  - the end card names Application Insights.
- **Pitch** (`docs/SUBMISSION.md`): the list of enterprise controls now names telemetry in Application Insights.
- **`docs/telemetry.kql` query 5:** the live checks of the last 30 minutes, one row each, for the video. The existing test checks its fields against real records.
- **Verified:** `python -m pytest -q` (e2e on local Chromium) gives 699 passed, 2 skipped; `ruff check .` and `ruff format --check .` are clean. The e2e tests now check the chip text, its tooltip and the footer wording.

## Checkpoint (2026-10-25): live-check telemetry for Application Insights
- **Goal:** close the README gap "no telemetry" for **Best Enterprise Solution** without a new dependency: the live endpoint should show in production what it did, what it cost and why it refused.
- **What was built:**
  - `log_telemetry` / `telemetry_record` (`live.py`): one log line per `POST /api/live-check`, refused or not: `matchlens.live_check ` + JSON (`matchlens.live-telemetry/v1`). Outcome, reason, error type, known card ID only, handler time; once a run starts, model calls, tokens and HTTP 429 answers; for a live run also latency, claims proposed and rejected per attempt, facts published, response IDs, checks left today.
  - The deadline wrapper counts calls, tokens and 429s at the transport, so a run that fails half-way reports what it spent. Such fallbacks, and live replies, now carry `spent`; the page ignores it.
  - Warning for server-side failures (5xx and `counter_unavailable`), Information otherwise; `daily_limit` is the cap working, not a fault.
  - `api/host.json`: default stays Warning; `Host.Results` (requests table) and `Function.live_check.User` (our lines) at Information. Without this, Application Insights would have shown failures only.
  - `docs/telemetry.kql`: four queries (every request; live checks per day with p50/p95, tokens, retries, first-attempt rejections, 429s; fallback reasons with what failed runs spent; the host's request record joined by `operation_Id`).
- **Verified:**
  - New tests in `tests/test_live.py` (7): the live record matches the reply call by call (4 calls, 480/120 tokens, claims rejected `[1, 0]`, response IDs); key, endpoint, client address, its hash, an unknown card ID and extra request text never reach the log; a deadline after one answered call logs a Warning with 1 call and its tokens; a 429 wait past the deadline logs `rate_limited: 1`; refusals before any model call log no spending, with the right level; `host.json` levels; every field the KQL file reads exists in a record; a failing telemetry record never breaks the reply (the paid answer still arrives, with a Warning the queries skip).
  - Mutation check: dropping the `counter_unavailable` Warning or the token count fails the tests.
  - Full suite: `python -m pytest -q` (e2e on local Chromium, `azure-functions` installed) gives 699 passed, 2 skipped; `ruff check .` and `ruff format --check .` are clean.
- **Docs:** README (a row in "Controls already in place", "Before production" now says what is still missing: alerts, dashboard, tracing per Foundry call, no telemetry from static pages), DEPLOYMENT ("Telemetry of the live check": what is and is not recorded, operator steps, troubleshooting), SUBMISSION checklist.
- **Merged and deployed:** PR #31 squash-merged as `0413ede` after green CI (test 3.11, test 3.13, e2e). Both deploys of `0413ede` succeeded, each with its smoke job (e2e against the public URL): SWA [run 40205864784](https://github.com/vbabenko97/matchlens-ai/actions/runs/40205864784), Pages [run 40205867095](https://github.com/vbabenko97/matchlens-ai/actions/runs/40205867095).
- **Verified on Azure (2026-10-25):**
  - The portal toggle on the Static Web App did not stay saved: it fell back to **No**, and no resource was created; the cause was not investigated.
  - The operator created the Application Insights resource `matchlens-demo` by hand (`rg-matchlens-demo`, East US 2) and set `APPLICATIONINSIGHTS_CONNECTION_STRING` and `APPINSIGHTS_INSTRUMENTATIONKEY` in the Static Web App's environment variables.
  - The free `telemetry-probe` request answered `unknown_card`. Query 1 then showed it at 16:01:29 UTC: 404, `unknown_card`, severity 1, `elapsed_ms` 0, no `card_id` (`docs/images/telemetry.png`, cropped to leave out the account header).
  - So the logger, the `host.json` level for `Function.live_check.User` and the connection all work.
  - Not yet seen in Application Insights: a `live` row, and a Warning-level row.
- **Docs after verification:**
  - README: Application Insights in the Microsoft technology row, the controls table and "Microsoft platform".
  - The Azure diagram gains Application Insights; `architecture-azure.png` is re-rendered with mermaid-cli 11.4.2 (`-s 2 -b white`, same width as before).
  - SUBMISSION: listed under Microsoft technologies, image 7, checklist item ticked.
  - DEPLOYMENT: status, what worked instead of the toggle, the Agent/KQL-mode tip, the credentials inventory, the hosting labels (Static Web Apps is the primary host, Pages the mirror).
- **Next (operator):** record the video. Its live call should appear as a `live` row; optionally retake `telemetry.png` from it. Then tag `v1.3-submission` and submit the form.

## Checkpoint (2026-10-25): event-by-event processing (`matchlens stream`)
- **Goal (plan of 2026-10-25, timeboxed):** close the gap to challenge §4.1(a) "ingest … as they happen" without a new generator, an external provider, cloud infrastructure or a model call per event.
- **Readiness criterion:** a new event arrives, changes the state, and produces a result that did not exist before. Met: `feed | stream -` prints each card as the event that completes it arrives, with the running score.
- **What was built:**
  - `EventValidator` (`validate.py`): the validator's checks, one event at a time; `validate_match` now runs it over a whole match, with the same messages.
  - `iter_records` (`io.py`): reads JSONL one line at a time.
  - `StreamProcessor` (`stream.py`):
    - validation on arrival; the first invalid event stops publishing;
    - re-detection only when an event can complete a moment;
    - a missed big chance waits one event for its answer;
    - `close()` completes waiting moments.
  - `stream_check`: equality with the batch build, stored in the bundle as `stream`; a difference fails the build.
  - CLI: `feed` (paced JSONL, flushed per line) and `stream` (text or `--json`, exit 1 on issues).
  - The page footer states the check.
- **Finding:** on seeds 1 and 100–129, both modes, every batch card equals the card built from the events up to its last evidence event. Every missed big chance is followed by its answering event, so no card waits longer than its last evidence event (wait 0). The batch build was already causal; the stream processor now proves it event by event.
- **Verified:**
  - New tests in `tests/test_stream.py` (43):
    - stream equals batch on 31 seeds;
    - publication on arrival, without later change;
    - the big chance waits for its answer;
    - end of stream with a waiting moment;
    - a corrupted clock halts publishing;
    - running state;
    - `stream_check` fails on a missing or changed card;
    - bundle record;
    - prefix validation;
    - `iter_records`;
    - CLI (`feed`, `stream -` from stdin, `--json`, a broken feed).
  - e2e: the footer states the check.
  - Full suite: `python -m pytest -q` (e2e on local Chromium) gives 691 passed, 3 skipped; `ruff check .` and `ruff format --check .` are clean.
- **Docs:**
  - README: Ingest row, step 7 of the tour, "Event by event", controls table (broken feed), and honest limits (the web page still replays; no adapter for a real feed).
  - DATA_MODEL: a stream section.
  - SUBMISSION: a local command.
  - VIDEO_SCRIPT: an optional terminal shot.
  - The pipeline diagram PNG is re-rendered.
- **Not done (scope):** a live mode in the web page (it would need a server feed and a UI that grows with the events), and an adapter for a real provider.
- **Merged and deployed:** PR #27 squash-merged as `546dee0` after green CI; both deploys were started.
- **Release rule (from 2026-10-25):**
  - Tag once: `v1.3-submission` is created on `main` right before the form is submitted, after the last code change and the video.
  - The docs name that tag without a commit SHA, so no docs PR follows a tag, and a docs-only commit after the tag needs no new tag.
  - Deploy runs are not recorded in separate PRs; the Actions history keeps them.
- **Second review of the Ukrainian lines (2026-10-25):**
  - The operator had ChatGPT review the 68 Ukrainian rewrites (an AI review; the report itself says it must not be labelled as human-checked). It flagged 18.
  - Applied as option A, rejections only: `docs/evidence/personalize-review-v3-2026-10-25.json` keeps the 12 rejections by Claude Code and adds the 18, each entry naming its reviewer.
  - 44 of 232 lines now show English (4 checker, 10 critic, 30 editorial); 50 of 87 Ukrainian lines remain rewrites.
  - Corrected wording was not substituted: it would be text no Foundry agent wrote or the critic checked.
  - The video's Ukrainian shot moves to the 81' card for Eastvale fans (3 Ukrainian lines of 5). After the review, the full-time card for Eastvale fans is mostly English.
  - README, DEPLOYMENT and VIDEO_SCRIPT say who reviewed and that no human did.
- **Next (operator):** record the video; tag `v1.3-submission` and submit the form (category: Best Enterprise Solution). Optional: a Ukrainian speaker reads the 50 remaining lines; only then may the docs say a human checked them.

## Checkpoint (2026-10-25): match recap and a plain claim-check summary
Plan agreed on 2026-10-25 (after a second review of the plan): no new agents or frameworks before the deadline; make the existing value obvious to a judge.
- **Claim-check summary (`explain_review`, `src/matchlens/agent.py`):** each review gets `explanation`, a few sentences built from the verdicts and the as-of state, never by a model and never by parsing reason strings. For the 77' card: the checker rejected "Pressures applied: 131" because its evidence was a tackle, 2 passes and a goal; the retry cited 5 pressures and all 4 claims checked out. Offline, fallback, failed-retry and injected-claim cases have their own wording. The live endpoint returns it too (it uses `review_card`).
- **UI:** the summary leads the claim check; the claim list is folded (`details.claims`), open on the spotlighted card and kept open across re-renders.
- **Match recap (`src/matchlens/recap.py`, bundle key `recap`, `matchlens.recap/v1`):** the full-time card's title and why-lines plus each goal's scorer line, by `(card_id, index)`: no new wording, so the recorded language variants apply unchanged and the English source text of the cards (which the recorded personalizer trace does not pin) is not touched. Goal list empty unless complete. CLI: `matchlens recap match.jsonl [--json]`.
- **UI:** **▤ Match recap (full time)** shortcut and a button on the full-time card; Copy recap (plain text, same as `format_recap` for English), Recap JSON (`matchlens.recap-export/v1`, every line with language, status and IDs), Close (focus returns). Hidden before full time. Status messages go through the page's one live region.
- **Verified:** `python -m pytest -q` (with `MATCHLENS_CHROMIUM=/opt/pw-browsers/chromium` for e2e) -> 646 passed, 3 skipped; `ruff check .` and `ruff format --check .` clean. New tests: `tests/test_recap.py` (lines equal their card lines with IDs; goals complete on seeds 100–129; no recap without a full-time card; every personalized variant covers every recap line; CLI), summary tests in `tests/test_agent.py` (pinned 77' wording), e2e (shortcut, causality, copy to clipboard, JSON download, uk/away variant with `lang`, 320 px reflow, folded claims).
- **Known, for the human language review:** the Ukrainian recap shows the recorded rewrites as they are, so tenses differ between goal lines ("забив" / "забиває"), and the headline and one line stay in English because their rewrites were rejected.
- **Not deployed:** the public hosts still serve `v1.1-submission`. After merge: both deploy workflows, then a new submission tag if this version is submitted.
- **PR:** #24 (this checkpoint).
- **README for the judges (same branch, after #24):**
  - The top now says who MatchLens is for (a studio editor or stream producer) and what they get, with a screenshot.
  - New "How it works" Mermaid diagram (pipeline and the three agents).
  - New "From demo to production" section for **Best Enterprise Solution**, now the entered category (decided 2026-10-25): controls already in place, the Azure deployment diagram, a pilot plan with what to measure (stated as questions, nothing measured), and the gaps before production (live-feed adapter, Entra ID instead of an API key, telemetry, native-speaker review).
  - Wording tightened where it overclaimed: AI wording "labelled wherever it appears"; overlay cues fit a live feed, but no feed adapter exists; the smoke tests never press the paid button.
  - `docs/SUBMISSION.md`: new pitch, category decision, the images for the form, and an updated checklist (new tag needed; end of judging in Vienna time).
- **Images** (`docs/images/`, from the local static build): `comeback.png`, `ai-check.png`, `fan-uk.png`, `recap.png`, `on-air.png`, `architecture-pipeline.png`, `architecture-azure.png`. Diagrams rendered with mermaid-cli 11.4.2 from the README's Mermaid source. No tool is added to the project.
- **Accessibility re-run:** axe-core 4.10.2 on five new states (recap: en, uk/away, analyst, phone; AI check with all `<details>` open): 0 violations ([ACCESSIBILITY](ACCESSIBILITY.md)).
- **Merged and deployed:** PR #24 squash-merged as `6f8556b` after green CI (test 3.11, test 3.13, e2e). Both deploys of `6f8556b` succeeded, each including its smoke job (the full e2e suite against the public URL, new recap tests included):
  - SWA [run 40184910154](https://github.com/vbabenko97/matchlens-ai/actions/runs/40184910154);
  - Pages [run 40184911903](https://github.com/vbabenko97/matchlens-ai/actions/runs/40184911903).
- **Tag `v1.2-submission` -> `6f8556b`** (annotated, pushed by the operator; this session may push only its working branch, and a tag push was refused with HTTP 403). `git ls-remote` confirms it. `docs/SUBMISSION.md` and `docs/VIDEO_SCRIPT.md` name it.
- **Video script rewritten** (`docs/VIDEO_SCRIPT.md`): one producer's story in 1:50.
  - Shots: the explained moment, the 77' rejection in its plain summary, the pressures metric in the inspector, the fan view in Ukrainian, the recap and the lower-third, the live call and the Azure diagram.
  - 217 words, at most about 130 per minute in any shot.
  - Every spoken claim was checked against the page: recorded versus live, template facts only on air, no "proven" AI lines.
  - Player focus and passing are left to the README.
- **Next (operator):** human review of the Ukrainian lines in Tab B; record the video per the script; Innovation Studio form (category: Best Enterprise Solution).

## Checkpoint (2026-10-24): pass quality and tempo (improvement 3 of 3)
- **Player focus published:** PR #20 squash-merged as `8339d96`. SWA [run 40128356758](https://github.com/vbabenko97/matchlens-ai/actions/runs/40128356758) and Pages [run 40128358841](https://github.com/vbabenko97/matchlens-ai/actions/runs/40128358841) succeeded, including smoke.
- **New `matchlens.passing` (`matchlens.passing/v1`, bundle key `passing`):** open-play passes only.
  - Facts: length, band, progress toward the goal centre (progressive >= 10 m), pressed, tempo.
  - Heuristic: xPass from length, pressure and touchline distance, plus completed minus xPass.
  - Running team steps `[seq, *values]` (compact, about 85 KB per match) and per-pass rows for evidence.
  - `compute_metrics` is unchanged, so the claim agent's tools and the recorded runs are untouched.
- **Honest limits:**
  - xPass is built from the generator's rules: the sum is within 1 % of completions over seeds 100–129. It matches by construction, not by calibration.
  - The first version (length and pressure only) overestimated completions by 16 %, because passes near a touchline go out; the touchline term fixed that.
  - Players have no passing skill in the generator, so "completed minus xPass" is labelled luck.
  - Ball speed is deliberately not computed: event gaps are random and independent of distance.
- **UI:**
  - a Pass accuracy tile (both modes);
  - an Analyst "Passing" table with heuristics labelled and each value a button showing its passes;
  - the player panel gains average pass length, progressive passes completed, xPass and completed minus xPass.
- **Verified:**
  - `python -m pytest -q` -> 592 passed, 2 skipped (incl. e2e on local Chromium); `ruff` clean.
  - New unit tests: features cover open-play passes only; geometry (progress <= length); pressed passes follow an opponent's pressure; team steps causal and consistent; heuristics labelled; the xPass sum within 3 % on seeds 100–129, with pressed completion below unpressed; xPass monotone; deterministic bundle.
  - New e2e tests: the tile follows the match; the table labels heuristics and its button selects exactly the counted passes; 320 px reflow.
- **Merged and deployed:** PR #21 squash-merged as `c79b15e`. SWA [run 40129323269](https://github.com/vbabenko97/matchlens-ai/actions/runs/40129323269) and Pages [run 40129325494](https://github.com/vbabenko97/matchlens-ai/actions/runs/40129325494) succeeded, including smoke.
- **Tag `v1.1-submission` -> `c79b15e`** (annotated, pushed by the operator). `git ls-remote` confirms it.
- **Next (operator):** video per `docs/VIDEO_SCRIPT.md`, screen-reader pass, external test, `/submission-audit`, Innovation Studio form.

## Checkpoint (2026-10-24): player focus mode (improvement 2 of 3)
- **Critic published:** PR #19 squash-merged as `6731fb0`. SWA [run 40127310562](https://github.com/vbabenko97/matchlens-ai/actions/runs/40127310562) and Pages [run 40127312193](https://github.com/vbabenko97/matchlens-ai/actions/runs/40127312193) succeeded, including smoke.
- **New `matchlens.players` (`matchlens.players/v1`, bundle key `players`):** deterministic, no AI. For each of the 22 players it records:
  - running stats, one step `[seq, value, event_ids]` per contributing event: goals, shots, on target, passes, completed, ball wins, pressures, passes lost, completion rate, synthetic xG (`heuristic`), and goal moves involved in (evidence: the player's ball events in the scoring possession plus the goal);
  - `featured_cards` per mode: cards whose evidence includes one of the player's events.
- **UI:**
  - a **Player** picker (both squads, `?player=`);
  - a panel under the timeline: a casual summary line, or an analyst table with kind and an "N events" button that shows the events on the pitch;
  - a "Features <name>" badge on cards and a ring at the player's last touch.
  - Everything counts only up to the current replay time.
  - Narrow layout fix: the single-column grid is now `minmax(0, 1fr)`, so a long select can no longer widen the stage.
- **Verified:**
  - `python -m pytest -q` -> 573 passed, 2 skipped (incl. e2e on local Chromium);
  - new unit tests (seeds 1 and 106): players add up to the team metrics (goals, shots, on target, passes, completed, pressures, xG); steps causal and citing the player's own events; completion and `value_at`; goal involvements inside the goal moves; featured cards; deterministic bundle;
  - new e2e tests: nothing counted before it happens; the analyst evidence button selects the goal; picker groups and clearing; 320 px reflow in both modes;
  - `ruff` clean.
- **Next:** PR -> merge -> deploy; then pass quality and speed metrics (improvement 3).

## Checkpoint (2026-10-24): critic runs recorded and published (improvement 1 of 3)
- **Operator runs** (Cloud Shell, `gpt-4.1-mini`): `critic-eval-2026-10-24.json` and `personalize-trace-v2-2026-10-24.json`; both pass `trace_problems`/schema checks and contain no key-like strings. Files were renamed from "-10-25" to their recorded UTC date.
- **Critic vs. Claude Code's labels** (v1 run, 220 lines, 12 positives): 8 caught, 4 missed, 13 false alarms; recall 0.667, precision 0.381. A regression check on 12 lines, not proof of generalization; the prompt was not tuned on them.
  - Missed: "dominated" for 14-11 shots, "6 quick passes", an added "перехоплення", the calque "Повний час".
  - False alarms: mostly tone words; several plain misreadings.
- **v2 run (critic in the loop):** 90 + 89 calls, ~91K tokens; 34 of 56 cards retried; 40 lines verified on attempt 2. Kept in English: 4 by the checker, 10 by the critic (some of them false alarms, so correct rewrites were lost).
- **Editorial review of v2** (Claude Code, `personalize-review-v2-2026-10-24.json`): 12 of 218 rejected, the same count as v1 (12 of 220). English embellishments 5 -> 1; German/Ukrainian language errors remain ("Голі" x3, "Нічия", "Full time:" in German, "ein Heuristik"). Fallback share: 26 of 232 lines in English (v1: 24).
- **Published:** `PUBLISHED_PERSONALIZE_TRACE`/`_REVIEW` (v2) in both deploy workflows and the e2e production fixture; `PERSONALIZE_TRACE`/`_REVIEW` (v1) stay as the evaluation input.
- **Docs:** README (three agents, "The critic, measured", limits), DEPLOYMENT, VIDEO_SCRIPT, SUBMISSION.
- **Verified:** `python -m pytest -q` -> 537 passed, 2 skipped (incl. e2e on local Chromium, now on the v2 run); `ruff`, `actionlint` clean. New tests replay the published run (232 lines; kept 4/10/12 by checker/critic/review; no rejected phrases in rewritten lines) and re-score the recorded evaluation (8/4/13).
- **Next:** PR -> merge -> both deploys -> smoke; then player focus mode (improvement 2).

## Checkpoint (2026-10-24): critic agent (improvement 1 of 3; code, no live run yet)
- **Why:**
  - `check_line` cannot see meaning; the editorial review found 12 such lines by hand.
  - The multi-agent story lacked a handoff between agents (independent review).
- **New `matchlens.critic`**, a third Foundry agent with a distinct role.
  - Per card and attempt, one Responses API call with strict JSON output: for each line (English fact -> rewrite, no IDs) it returns faithful or not, an issue (`added_detail`, `changed_meaning`, `overstatement`, `language`, `other`) and a reason.
  - Conservative parsing: "faithful" with an issue, a missing verdict or a failed call all reject the line.
- **Handoff in `personalize_card`:**
  - personalizer -> `check_line` -> critic on the lines that passed -> rejections (checker or critic) go back to the personalizer with reasons -> second attempt -> both checks again -> still rejected keeps English.
  - Strict recording runs raise on a critic failure.
- **Evidence:**
  - trace v2 (`matchlens.personalize-trace/v2`) stores the critic's verdicts and call metadata per attempt;
  - `RecordedPersonalizer` replays v2 with a `RecordedCritic` and still replays v1;
  - `trace_problems` checks the critic calls too.
- **Evaluation:** `critic-eval` runs the critic over the 220 lines of the recorded v1 run that passed the checker, scores it against the editorial review (12 positives) and records the run (`matchlens.critic-eval/v1`). `--from` re-scores without a call.
- **UI:** with a v2 run, the card note says "meaning reviewed by a critic agent (also AI); tone not checked", and the chip adds "critic-reviewed". With v1 the old labels stay.
- **Verified:**
  - `python -m pytest -q` -> 535 passed, 2 skipped (incl. e2e);
  - new tests: conservative verdict parsing; critic rejection -> personalizer retry with the critic's reason; rejected twice -> English; only checker-passed lines reach the critic, without IDs; missing verdict or critic failure -> rejected (strict raises); v2 trace record/replay equality; v2 trace problems; v1 still replays; eval metrics against the committed review; `critic-eval --from`; CLI recording v2 vs `--no-critic`.
  - `ruff check .` and `ruff format --check .` clean.
  - Fake transports only: **not** evidence of the critic's quality; that is what `critic-eval` measures.
- **Process note:** recreating the branch from `main` dropped the unmerged docs commit (video script, submission texts) from the branch. It was restored from the reflog by cherry-pick, and nothing was lost.
- **Next:**
  - operator: `critic-eval` and a v2 `personalize-review` (docs/DEPLOYMENT.md, "Critic agent runs");
  - meanwhile: player focus mode (improvement 2).

## Checkpoint (2026-10-24): submission version tagged; video script and submission texts
- **Merged and deployed:** PR #18 squash-merged as `2b9da2a`. SWA [run 40121694703](https://github.com/vbabenko97/matchlens-ai/actions/runs/40121694703) and Pages [run 40121697289](https://github.com/vbabenko97/matchlens-ai/actions/runs/40121697289) succeeded, including their smoke jobs.
- **Tag `v1.0-submission` -> `2b9da2a`** (annotated). The operator pushed it, because this session can push only its own branch. `git ls-remote` confirms it on GitHub.
- **Independent re-check of the tag (reported):**
  - both hosts serve a build identical to the tag;
  - 438 passed, 1 skipped locally;
  - all 12 editorial rejections applied and the trace unchanged;
  - the quota reservation counts against the deadline;
  - a fresh live request: HTTP 200, 8,051 tokens, 4 claims verified, 7.5 s server / 13.1 s end to end; `remaining_today: 1` left for the video.
  - The forced `daily_limit` check was done by the operator on the previous deploy (refused; `Count` stayed 2).
- **New docs:**
  - `docs/VIDEO_SCRIPT.md`: 7 shots, ~1:50, about 220 words of English voice-over, exact UI labels, deep links, and a one-live-call warning.
  - `docs/SUBMISSION.md`: links, elevator pitch, Microsoft technologies, English testing instructions, the category note and a pre-submit checklist.
- **Next (operator):**
  1. Record and publish the video, then put the link in README and the form.
  2. Screen-reader pass and a short external test.
  3. `/submission-audit` with the final package.
  4. Submit in Innovation Studio and confirm it shows as submitted.
  5. Keep both hosts up through 2026-11-10.

## Checkpoint (2026-10-24): review fixes before the video (translations, one deadline, docs)
- **Source:** an independent review of `main` @ `ff20751`.
  - Reported: tests and CI green; both hosts HTTP 200; one live Foundry call on the Azure host (7.2 s, 3 model calls, 8,058 tokens, 4 claims verified); overlay and match picker checked in a browser.
  - Found: meaning errors in accepted personalizer lines; a deadline gap; stale docs.
- **Translations: editorial review**, `docs/evidence/personalize-review-2026-10-24.json` (`matchlens.personalize-review/v1`).
  - All 220 lines that passed `check_line` were read against their source.
  - 12 were rejected with reasons:
    - added details ("fierce tackle", "quick/sharp passes", "sharp interception");
    - changed meaning ("knapp vergeben" for a saved chance, "Нічия" for drawing level, "відійшли назад", "Впевненість у перемозі");
    - overstatement ("dominated" for 14–11);
    - wrong language ("Голі", the calque "Повний час").
  - The recorded trace is unchanged. `--editorial-review` applies each entry to the exact text it names, and the build fails on a mismatch or a stale entry.
  - On the page, 24 of 232 lines show the English fact. The card note says "the checker or the editorial review rejected the rewrite".
  - Both deploy workflows pass the review.
- **One deadline per live request.**
  - The 30 s budget now starts before the quota reservation.
  - Every Table Storage call gets at most the time left (`CounterTimeout` -> `deadline`, 504), and the model gets only what remains.
  - The reproduced gap (model part starting at 31 s behind a slow store) is a regression test that fails on the old code.
- **Monitoring.** The daily smoke test now runs on both hosts, Pages via `PUBLIC_DEMO_URL` and Azure via `AZURE_DEMO_URL` or the default SWA URL, through 2026-11-10. `actionlint` is clean.
- **Docs.**
  - DEPLOYMENT records the verified live call; a successful live reply also shows the quota store is configured.
  - Only the forced `daily_limit` check remains open.
  - "The public demo never calls Azure" is gone.
  - README: the extra matches use the offline proposer (they do not replay recorded runs), and the editorial review is described.
- **Verified:**
  - `python -m pytest -q` -> 524 passed, 2 skipped (incl. e2e on local Chromium);
  - `ruff check .` and `ruff format --check .` clean;
  - `actionlint` clean.
- **Next:** freeze the submission version after merge and deploy (tag), then video, screen-reader pass, external test, `/submission-audit`, Innovation Studio form.

## Checkpoint (2026-10-24): README rewritten for the judging criteria (plan item 6, part 1)
- **Merged and deployed:** PR #16 squash-merged as `14f1b88`. SWA [run 40118847924](https://github.com/vbabenko97/matchlens-ai/actions/runs/40118847924) and Pages [run 40118849873](https://github.com/vbabenko97/matchlens-ai/actions/runs/40118849873) succeeded, including their smoke jobs.
- **Source:** the official rules, §6.2. Five equally weighted criteria (20% each): Technological Implementation, Agentic Design & Innovation, Real-World Impact & Applicability, User Experience & Presentation, Adherence to Hackathon Category. Challenge §4.1: the five-stage pipeline and multi-language storytelling. Categories §4.2.
- **README now leads with what a judge needs:**
  - the pitch (§4.4: what, Microsoft tech, problem);
  - both demo URLs (SWA with live check, Pages mirror);
  - a 60-second tour with deep links;
  - the five-stage pipeline table with code paths;
  - one section per criterion with evidence links;
  - a category fit table and an "Honest limits" section.
  - Reference material (CLI, UI, on-air parameters, Foundry setup, repo map) follows.
- **Claims checked against the code and evidence before writing;** three were corrected:
  - the personalizer *rejected* (did not fix) a transliterated name;
  - "never the wording" applies to the claim agent only;
  - `azure-functions` is an Azure-only dependency.
  - All relative links resolve. `docs/DEPLOYMENT.md` now records SWA as deployed.
- **Open for the README:** the demo video link (added at submission).
- **Next:** video script and recording, screen-reader pass, external 30-second test, `/submission-audit`, Innovation Studio form.

## Checkpoint (2026-10-24): recorded personalizer run wired in; stricter checker
- **Merged and deployed:** PR #15 squash-merged as `33e14e3`. SWA [run 40115744751](https://github.com/vbabenko97/matchlens-ai/actions/runs/40115744751) and Pages [run 40115746503](https://github.com/vbabenko97/matchlens-ai/actions/runs/40115746503) succeeded, including their smoke jobs.
- **Live run (operator, 17:53 UTC, `gpt-4.1-mini`):** `personalize-review` exited 0. Committed as `docs/evidence/personalize-trace-2026-10-24.json`.
  - 56 card runs, 62 calls (6 retries), ≈ 22K input / 6.8K output tokens;
  - `trace_problems` passes; no key-like strings in the file.
  - The live checker caught added numbers ("mit 2 Treffern"), added names ("…for Northbridge Rovers fans"), a transliterated name ("Уго Вале") and untranslated titles, and the retries fixed them.
- **Reading every line found what the checker missed:**
  - **flipped scores:** uk|away "Eastvale Athletic перемагають 3-2" and "відігралися з 1-2"; German "mit 1-2 zurück" (2-1 in the source);
  - **Russian letters in Ukrainian:** "Голы";
  - **meaning drift that no deterministic check sees:** "після того, як відійшли назад", "Впевненість у перемозі переходила … двічі", saved chance → "knapp vergeben".
- **Fixes:**
  - `check_line` now requires every tight score or count pair (`2-3`, `2:3`, `14–11`; not "minute 81: 2") in the source's home-first order, and rejects ы/э/ъ/ё in Ukrainian.
  - The note and docs now say **meaning and tone not checked** (was "tone").
  - On replay, 12 of 232 lines fall back to English, including every flipped score and "Голы". One is overly strict: "14 shots to Eastvale Athletic's 11", where the pair is written in words.
- **Wired in:**
  - both deploy workflows add `--personalize-trace docs/evidence/personalize-trace-2026-10-24.json`;
  - the e2e production bundle uses the same trace;
  - a new e2e test checks on the deployed page that the uk|away full-time title is the English source with `lang="en"` and that no "3-2" appears.
- **Verified:**
  - `python -m pytest -q` -> 516 passed, 2 skipped (the "no picker without a run" test, now that the bundle has one), incl. e2e on local Chromium;
  - `ruff check .` and `ruff format --check .` clean.
- **Next:** plan item 6 (video, pitch, README for the five criteria, screen-reader pass, external test, audit). Operator: verify one live call and a forced `daily_limit` on SWA.

## Checkpoint (2026-10-24): personalizer agent (plan item 3, code; run not recorded)
- **Merged and deployed:** PR #14 (match picker) squash-merged as `c0b0263`. SWA [run 40113944392](https://github.com/vbabenko97/matchlens-ai/actions/runs/40113944392) and Pages [run 40113946363](https://github.com/vbabenko97/matchlens-ai/actions/runs/40113946363) succeeded, including their smoke jobs (GitHub Actions API).
- **New `matchlens.personalize`**, a second agent with a different role: it rewrites verified casual cards for a language (en, de, uk) and a point of view (neutral, home, away), 8 variants.
  - One Responses API v1 call per card and attempt: structured JSON (`title`, `lines[index,text]`), no tools, `store: false`. The brief holds only the title and fact texts, no IDs.
  - `check_line` per line: same multiset of numbers (decimal comma, `2:3` allowed); every source name verbatim and no other name (longest-first matching, so "Rafe Pembrook" is not "Sami Pembrook"); `xG` kept; script per language; no markup or links; bounded length; "not translated".
  - Rejected lines go back once with reasons; still rejected -> the English source, marked kept, with its reasons.
  - Lines keep the facts' kind, role and IDs.
  - `post_with_retries` was extracted from the claim agent and is shared by both agents.
- **Evidence path:**
  - `personalize-review` (strict live run, prints each line, refuses weak evidence) writes `matchlens.personalize-trace/v1`;
  - `RecordedPersonalizer` replays it and re-checks every line;
  - `export-site/serve --personalize-trace` adds `personalized` to the bundle;
  - the build never calls the personalizer live by itself.
- **UI (Casual only):**
  - Language/Follow pickers; options exist only for recorded variants; `?lang=&follow=`;
  - titles and lines get `lang` attributes, kept lines `lang="en"`;
  - a per-card note: AI wording by the Foundry personalizer (recorded run), numbers and names checked, tone not checked, N line(s) kept in English;
  - the label chip says "AI wording (Foundry personalizer) · numbers & names checked" instead of "Offline template";
  - rewritten lines read "AI rewrite, numbers and names checked" to screen readers, not "Verified";
  - the lower third follows the variant.
- **Verified:**
  - `python -m pytest -q` -> 513 passed (incl. e2e on local Chromium);
  - new: 30 unit tests (checker accept/reject cases, retry with reasons, kept lines, missing lines, broken replies strict/non-strict, request carries no IDs, trace replay equality, trace_problems, bundle, CLI record -> export round trip) and 6 e2e runs;
  - `ruff check .` and `ruff format --check .` clean.
  - Fake transports only; the fake translator keeps names and digits and swaps words. **Not** evidence of model quality.
- **Next:**
  1. Operator: `personalize-review --out docs/evidence/personalize-trace-<date>.json` (docs/DEPLOYMENT.md), then wire the trace into both deploy workflows.
  2. Video, pitch, screen-reader pass, external test, audit (plan item 6).

## Checkpoint (2026-10-24): match picker (plan item 4, UI part)
- **Merged and deployed:**
  - PR #13 (on-air graphic, live check endpoint, shared daily cap) squash-merged as `d881639`; CI was green on the PR head `8645d54`.
  - From `main` @ `d881639`, Azure Static Web Apps [run 40113074677](https://github.com/vbabenko97/matchlens-ai/actions/runs/40113074677) (`deploy`, `smoke / smoke`) and GitHub Pages [run 40113076559](https://github.com/vbabenko97/matchlens-ai/actions/runs/40113076559) (`build`, `deploy`, `smoke / smoke`) all succeeded. Verified via the GitHub Actions API.
  - The SWA deploy log shows the managed API built on Python 3.11 (Functions ~4). The SWA site is https://wonderful-hill-04967dd0f.5.azurestaticapps.net (not reachable from the sandbox).
  - **No live Foundry call has been verified on it yet.**
- **New:**
  - `export-site`/`serve` for the demo seed add five untuned matches (`DEMO_EXTRA_SEEDS` = 121, 106, 103, 123, 124), built fully offline: no Azure calls, offline proposer, never the recorded run.
  - `data/matches.json` (`matchlens.matches/v1`) lists every match with its bundle and overlay files.
  - `--single-match` turns the extra matches off; `--file` and other seeds never get them.
- **UI:**
  - a **Match** picker (labels "Seed N (demo/untuned)", no score, so no spoilers);
  - `?seed=N` loads that match as a fresh page and keeps the mode; an unknown seed falls back to the demo;
  - overlay download and the on-air link follow the match; `broadcast.html?seed=N` too (paths only from the index);
  - extra matches say they were not picked or tuned; no live button off the demo match.
- **Honesty fix:** without an AI run, the "See the AI get fact-checked" shortcut on offline matches now reads "See the validator reject a wrong claim": only the injected test claim is rejected there.
- **Verified:**
  - `python -m pytest -q` -> 477 passed (incl. e2e on local Chromium against both local targets with the production extras);
  - `ruff check .` and `ruff format --check .` clean.
  - Screenshots checked at 1400 px and 390 px; a first version overflowed at 320/390 px (caught by the reflow tests) and was fixed with shorter labels and `max-width`.
- **Not done:**
  - re-recording the Foundry trace for all 7 demo cards (needs operator credentials);
  - the live-call and `daily_limit` verification on SWA (docs/DEPLOYMENT.md step 7).

## Checkpoint (2026-10-24): shared daily cap for live checks (review fix)
- **Review finding (GPT, accepted):** the daily limit and lock were per process, so restarts and parallel instances each got a fresh limit. The docs also called the budget a hard ceiling, but Azure budgets only alert, with delayed data, and TPM caps the rate, not the total.
- **Fix (`matchlens.quota`):**
  - `TableCounter` keeps one Azure Table Storage entity per UTC day, reached by a table SAS URL (`MATCHLENS_LIVE_COUNTER_URL`), stdlib HTTP only.
  - The reservation is a read plus an ETag-conditional `PUT` (412 -> retry) or an insert (409 -> retry). It is taken **before** the model call and kept if the call fails.
  - Any storage error, or a missing URL on the deployed API, means no live call (`counter_unavailable` / `not_configured`). Only `serve --live-api` may use an in-memory count.
  - The per-client limit is now documented as a courtesy limit (forgeable headers), not a cost control.
- **Python 3.11:** the GPT review cites Microsoft Learn listing `python:3.11` for SWA managed functions, so the 3.10 fallback note was removed. That page could not be opened from this sandbox (DNS).
- **Verified:**
  - `python -m pytest -q` -> 464 passed (incl. e2e on local Chromium); `ruff check .` and `ruff format --check .` clean;
  - new: fake Table service with ETag/If-Match semantics, 12 concurrent instances never exceed the cap, lost races retried, endless conflicts give up, storage 403/500/network/malformed fail closed without the SAS token in messages, reservation before the model call and kept on failure, restart continues the count.
  - Fake transports only: **not** evidence of real Table Storage or Foundry behaviour.
- **Next:**
  1. Operator: steps 1–7 in docs/DEPLOYMENT.md "Live Foundry check" (Storage table + SAS is new).
  2. A real Foundry reply with IDs, tokens and latency, and a forced `daily_limit` fallback.
  3. Raise TPM only after that.
  4. Then the match selector.

## Checkpoint (2026-10-24): live Foundry check endpoint (plan item 1, code only)
- **New `matchlens.live`:** `POST /api/live-check` with `{"card_id"}` only.
  - The server builds the Foundry request for that demo card and runs the existing bounded agent (`FoundryAgentProposer`, strict) and the validator.
  - The reply carries the review, its metrics, response IDs, usage and latency. The proposer label says it is a live call, with a UTC timestamp.
- **Fuses:**
  - analyst card IDs of the demo match only (404), JSON POST only (415, no CORS preflight granted), body ≤ 1 KB, no other fields (400);
  - 3 checks per client per 10 min (client = first of `X-Forwarded-For`, `X-Azure-ClientIP`, `X-Client-IP`, hashed; which one SWA sends is unverified until deploy); `MATCHLENS_LIVE_DAILY_LIMIT` (default 100) per UTC day, in memory per instance;
  - one run at a time ("busy", costs no quota);
  - 30 s deadline over calls and 429 waits.
  - Fallback reasons are machine-readable, and the page keeps the recorded run, saying "not a live call".
- **Hosts:**
  - `api/live_check/` is the Azure Functions adapter (v1 `function.json` model), configured with `apiRuntime: python:3.11`;
  - the SWA workflow builds with `--live-api` and ships `api/` (the package is copied in at deploy time);
  - `matchlens serve --live-api` serves the same route locally;
  - Pages builds have no button.
- **UI:** "Check this card live with Microsoft Foundry" on analyst claim checks. A live reply replaces the recorded check and focus moves to the result line; a fallback says why. The disclosure adds a line when the API exists.
- **Python 3.10 check** (in case SWA rejects 3.11): only `datetime.UTC` blocks it; the package runs on 3.10.20 with that shim (not applied).
- **Verified:**
  - `python -m pytest -q` -> 444 passed (incl. e2e on local Chromium; 25 new endpoint/adapter tests, 8 live-button e2e runs);
  - `ruff check .` and `ruff format --check .` clean.
  - All Azure traffic in tests is faked and is **not** evidence of a live call.
- **Blocked on operator** (docs/DEPLOYMENT.md, "Live Foundry check"): create the SWA Free app and token, set the app settings, raise the deployment's TPM limit, set a budget alert, run the SWA workflow, then one `curl` to verify.
- **Next:** match selector in the UI (plan item 4, no credentials needed).

## Checkpoint (2026-10-24): on-air graphic page (plan item 5)
- **New:** `broadcast.html` + `broadcast.js` + `broadcast.css`, exported with the site (hash-versioned like `index.html`).
  - Reads `data/overlays.json` (`matchlens.overlays/v1`) and draws the active cue as a lower-third on a transparent page, for an OBS/vMix browser source.
  - Shows the verified "why" fact only (narrative wording never goes on air); analyst cues add up to 3 source event IDs; a heuristic fact is labelled "Synthetic xG heuristic". A permanent "Synthetic match" bug stays in the corner.
  - Modes: `cue=<id>` (hold one cue), `rundown=1&hold=<s>` (loop every cue), default follows the match clock (`from`, `speed`); a cue never shows before its `start_s`. Unknown cue or bad file -> visible error line, nothing drawn.
  - Score hyphens are non-breaking on the graphic ("2-3" no longer wraps as "2-" / "3", found in the 1280×720 screenshot).
  - Replay UI: **▣ On-air graphic** link opens the rundown preview in the current mode.
- **Verified:** `python -m pytest -q` -> 414 passed (incl. 66 e2e on local Chromium; 12 new broadcast e2e across app-server and static sub-path); `ruff check .` and `ruff format --check .` clean. Screenshots checked at 1920×1080 (casual, analyst) and 1280×720 (green).
- **Not done:** axe-core run on `broadcast.html`; no real OBS test yet (operator: add the URL above as a browser source, 1920×1080).
- **Next:** plan item 1 code (card-ID-only live Foundry endpoint with recorded fallback, fake-transport tests); match selector in the UI.

## Checkpoint (2026-10-24): match story, every goal, causal selection, visible Foundry check
- **Merged and deployed:**
  - PR #11 squash-merged as `c5b585e`; CI was green on the PR head `707d9f5` (3.11, 3.13, e2e).
  - Pages redeployed from `main` @ `c5b585e` by [run 40103756908](https://github.com/vbabenko97/matchlens-ai/actions/runs/40103756908): `build`, `deploy` (14:43 UTC) and `smoke / smoke` all succeeded. Verified via the GitHub Actions API.
  - The smoke job ran `pytest -q -m e2e` against https://vbabenko97.github.io/matchlens-ai/: 27 passed, including the new story, comeback-shortcut and AI-check tests. So the public demo serves this build.
Driven by a judge's-eye review of the public build (seed 1). Casual cards repeated the scoreboard ("That puts Eastvale Athletic ahead, 2-3"), the same "move started with a tackle" line sat on all three goal cards, and two of the five goals (5' and 56') had no card at all. The real story went untold: Eastvale were 2-1 down at 71', scored at 77' and 81', and the 81' scorer had a big chance saved at 38'.
- **Bug fixed: the stats panel lagged the scoreboard by up to 59 s.** At 76:46 the score read 2-2 and "Last event" was the goal, but shots/xG still showed 14–9 / 1.31; they updated per minute. The bundle now has `stat_steps` (one per shot), and the panel shows the last step at or before the current event. A new browser test fails on the old code (`'0 – 0' == '0 – 1'`).
- **Causal selection.** Every goal, every missed big chance and the final whistle get a card; press wins get none. This replaces "top 4 ranked over the whole match", which used later events. Seed 1 now has 7 cards per mode. `test_selection_never_depends_on_later_events` cuts each match (seeds 1-20) right after each moment and gets the same choices.
- **Why it matters (`matchlens.story`).** Each card leads with structured, event-cited story lines:
  - goals: opener, equaliser, comeback, back in front, extends lead, pulls one back; plus redemption and brace;
  - missed chances: what a goal would have meant;
  - full time: comeback or result, the winning goal, lead changes, and shots vs chance quality (labelled synthetic xG).
  - `check_line` re-renders each line from its cited events alone and checks the kind's condition. Lines that need the whole score history cite every goal, and each cited goal must add exactly one. A failing line is dropped and reported in `suppressed`.
  - Seed 1, 81': "Comeback! Eastvale Athletic take the lead" / "Eastvale Athletic were 2-1 down in minute 71. Goals in minutes 77 and 81 turned it around." / "Ugo Vale saw a big chance saved in minute 38; this time it went in."
  - Full time: "Full time: Eastvale Athletic come from behind to win 2-3", "The lead changed hands twice", "Northbridge Rovers had more shots (14–11), but Eastvale Athletic had the better chances (synthetic xG, a heuristic: 3.04 vs 2.05)."
- **Cards and UI:**
  - story headline; "why" lines first and emphasised;
  - analyst event chain folded in a `<details>`;
  - one label line per card ("✓ checked against match events" + "Offline template · not an Azure response");
  - the lower third shows the "why" line, and on phones it sits under the pitch instead of covering it;
  - an FT marker.
- **Shortcuts (`highlights`, hindsight chapter marks that never change a card):**
  - **Watch the comeback (77'–81')** plays from just before the 77' move; at 60× the 77', 81' and full-time cards arrive in about 15 s.
  - **See the AI get fact-checked (77')** opens Analyst at the 77' card and focuses its claim check. The check is grouped by attempt: "Attempt 1: 3 of 4 claims verified, 1 rejected and sent back · Attempt 2: 4 of 4 claims verified"; response IDs sit in a disclosure.
- **Recorded Foundry run:**
  - It still replays exactly on the 4 cards it covers (38', 71', 77', 81'), with the injected test claim on 71' as recorded.
  - The 5', 56' and full-time cards are reviewed by the offline proposer, and their notes say they are not part of the recorded run.
  - A fresh live recording would cover all 7 cards: `agent-review --seed 1 --out …` now defaults to every card. Operator credentials are needed; this is optional.
- **Fresh matches (seeds 100-129, not tuned for the demo):** every goal has a card in both modes, every card has a "why" line, nothing is suppressed, and no card cites an event after its publication. 2-11 cards per match; the offline bundle builds in a median 0.11 s (max 0.15 s) at no API cost. Cost of the recorded agent run: 19 Responses API calls, ≈ 40K input / 1.8K output tokens for 4 cards.
- **Verified:**
  - `python -m pytest -q` -> 402 passed (incl. 54 e2e on local Chromium);
  - `ruff check .` and `ruff format --check .` clean;
  - axe-core 4.10.2 -> 0 WCAG violations in 5 states (see `docs/ACCESSIBILITY.md`).
- **Next:**
  1. Three-person 30-second test on the public URL: "what happened in the match, and how did MatchLens help?"
  2. Video, 110-115 s: comeback shortcut → 81' card → Casual/Analyst switch → the real Foundry rejection and retry at 77' → Overlay JSON export.
  3. Optional, needs operator Azure credentials: re-record the agent trace for all 7 cards into a **new** file, and keep `agent-trace-2026-10-24.json` (it holds the real self-correction). Measure agent latency then: the trace has no call timestamps, and 0.1 s is offline build time only.

## Checkpoint (2026-10-24): live Foundry claim-agent run recorded and wired in
- **Live run (operator, 11:10 UTC):** `agent-review --seed 1` exited 0 on the fifth attempt. Committed as `docs/evidence/agent-trace-2026-10-24.json`.
  - 4 analyst cards; 19 Responses API calls, each with its own response ID and positive usage (≈ 40K input / 1.8K output tokens); 27 real tool calls; 13 HTTP 429 waits absorbed; no fallback; `trace_problems` passes.
  - **Model self-correction (77' card):** the validator rejected `away.pressures:asof:ml1-01206 = 131` because it cited the goal-move events, not pressure events. The retry cited real pressure events and was verified.
  - On the 81' card the model misspelled a metric ID, got "unknown metric" from the tool, and fixed it with another lookup.
  - **Injected test claim (71'):** `home.goals = 3` rejected ("claimed 3 but … = 2"), and "Goals: 2 (as of 71')" published.
  - Checks: no key-like strings or auth headers in the file; replaying the trace reproduces every verdict exactly (regression test).
- **Earlier recording attempts and the fixes they forced** (all in PR #10):
  1. HTTP 429 → wait per `Retry-After`, leaner requests.
  2. `URLError` → bounded network retries, progress output.
  3. Retry spent every call on lookups → the last call runs with `tool_choice: "none"`.
  4. Answer cut off at the output cap → resend once with a larger cap; print reasons.
- **Wired in:**
  - The Pages and SWA workflows build with `--agent-trace docs/evidence/agent-trace-2026-10-24.json`.
  - The page disclosure says claim checks replay a recorded run and were re-checked at build time.
  - The e2e tests use the same bundle as production.
  - The UI and CLI no longer call a superseded attempt-1 correction "published"; it reads "sent back to the agent". The raw CLI text of the run used the old wording, so only the JSON trace is committed as evidence.
- **Verified:** `python -m pytest -q` -> 323 passed (incl. 44 e2e on local Chromium); `ruff check .` and `ruff format --check .` clean.
- **Next (approval needed):**
  1. Merge PR #10 and redeploy Pages in one go; until then the daily public smoke test would fail on the new e2e checks.
  2. Confirm the public smoke job.
  3. Video: card → Casual/Analyst → evidence → claim check (77' self-correction, 71' injected rejection) → recorded response IDs.

## Checkpoint (2026-10-24): cards no longer look ahead
- **Merged and deployed:**
  - PR #8 squash-merged as `3dd2b45`; CI was green on the PR head (3.11, 3.13, e2e).
  - Pages redeployed from `main` @ `3dd2b45` by [run 40085133359](https://github.com/vbabenko97/matchlens-ai/actions/runs/40085133359): `build`, `deploy` (10:15 UTC) and `smoke / smoke` all succeeded. Verified via the GitHub Actions API.
  - The smoke job ran `pytest -q -m e2e` from `3dd2b45` against the public URL. Its new tests read `publish_clock_s` from the served `bundle.json`, so the public demo serves the causal bundle.
- **Bug (reproduced on `main` @ `c838aad`, seed 1):** 5 of the 8 public-demo cues cited events that had not happened yet.
  - The analyst 71' goal card (shown at 70:13) said "Shots: 4" for 60'–75'. Only 3 had been taken; the 4th, `ml1-01166`, is at 74:05.8 (minute 75). Window metrics were computed over the full window.
  - Press-win cards appeared at the tackle, but the shot they cite comes later. For `press_win:ml1-00126` the shot `ml1-00130` comes 14.0 s later.
  - Missed-chance cards cited the save that comes after the shot.
- **Fix:**
  - `KeyMoment.known_clock_s` is the time of the last evidence event. A card's new `publish_clock_s` is set to it, and the card is shown from then on (UI, overlay `start_s`; `end_s` = publish + 12 s). Overlay cues add `anchor_s`.
  - Analyst window metrics use `compute_metrics(..., as_of_event_id=last evidence)`. IDs look like `home.shots@3600-4500:asof:ml1-01112` and the text adds "as of 71'".
  - `future_sources()` re-checks every cited event, evidence event and metric source against publication. Any card that fails is suppressed with the offending IDs.
- **Tests:**
  - seed-1 regression (3 shots as of 70:13, not 4; press win published at its shot);
  - causality invariant over seeds 1–20 with all detected moments, checked against metrics recomputed on the match truncated at publication;
  - a guard test that reintroduces the old full-window metrics;
  - a bundle-level check, as the browser sees it;
  - an e2e check that a card is hidden between its anchor and its publication.
  - The bundle check and the new e2e test fail on the pre-fix code. The hand-checked expectation that encoded the leak ("Shots: 3" at 1') is corrected to 2.
- **Scope:** sources and timing are causal, but the replay is precomputed and the top-4 moments are chosen over the whole match. State this precisely in the submission.
- **Verified:** `python -m pytest -q` -> 287 passed (incl. 42 e2e on local Chromium); `ruff check .` and `ruff format --check .` clean.
- **Next:**
  1. Foundry scenario: the model proposes a structured claim, `verify_claim` rejects a wrong value, and the corrected card is published with its sources.
  2. Screen-reader pass, demo rehearsal and video (110–115 s).

## Checkpoint (2026-10-24): cache-busting deployed; zoom check done
- **Pages redeployed** from `main` @ `0aa672c` (PR #6 merge), [run 40082219742](https://github.com/vbabenko97/matchlens-ai/actions/runs/40082219742): build, deploy (09:30 UTC) and `smoke / smoke` all succeeded. Verified via the GitHub Actions API.
- **After the redeploy**, the operator's screenshots (normal window and incognito) showed the current styles: screen-reader text hidden, styled `h1`, 24px markers, and the keyboard hint on its own line. The stale-CSS issue is resolved.
- **Operator zoom check, 200%/400%:** reflow works, there is no horizontal scroll, and all regions are reachable. Two defects were found and fixed in this checkpoint:
  1. "Last event" was truncated with an ellipsis; it now wraps.
  2. A redundant goal dot overlapped a stacked "G" marker; it is no longer drawn.
  - New regression tests at 320, 390 and 500px fail on the old CSS and JS.
- **Verified:**
  - `python -m pytest -q` -> 258 passed (incl. e2e on local Chromium);
  - `ruff check .` and `ruff format --check .` clean.
- **Remaining for accessibility:** the operator screen-reader pass (VoiceOver script in `docs/ACCESSIBILITY.md`).
- **Next:**
  1. After merge, redeploy Pages and confirm the smoke job.
  2. Screen-reader pass.
  3. Demo rehearsal and video script.

## Checkpoint (2026-10-24): accessibility build deployed; cache-busting
- **Pages redeployed** from `main` @ `2731814` (PR #5 merge) by `Deploy demo (GitHub Pages, fallback)` [run 40081567480](https://github.com/vbabenko97/matchlens-ai/actions/runs/40081567480), verified via the GitHub Actions API:
  - jobs `build`, `deploy` (09:21 UTC) and `smoke / smoke` all succeeded;
  - the smoke job ran `pytest -q -m e2e` against https://vbabenko97.github.io/matchlens-ai/, including the new accessibility tests (one `h1`, ≥ 24px targets, …), so the served site is the accessibility build.
- **Stale-cache issue (operator screenshots):** right after the deploy, a browser showed the new `index.html` with the previous cached `style.css`. Symptoms: visible screen-reader text, an unstyled `h1`, small markers. GitHub Pages caches assets for 10 minutes.
- **Fix in this checkpoint:** `site_files()` references `style.css?v=<sha256[:12]>` and `app.js?v=<sha256[:12]>`, so any asset change gets a new URL. `bundle.json` is fetched with `cache: "no-cache"`. If `index.html` stops referencing either asset in the expected form, the export fails loudly.
- **Verified:**
  - `python -m pytest -q` -> 254 passed (incl. e2e on local Chromium against the versioned static export);
  - `ruff check .` and `ruff format --check .` clean.
- **Next:**
  1. After merge, redeploy Pages and confirm the smoke job.
  2. Operator screen-reader pass and 400% zoom check (scroll through the controls, timeline and cards) per `docs/ACCESSIBILITY.md`.
  3. Then demo rehearsal and video.

## Checkpoint (2026-10-24): accessibility pass (code)
- Audit and fixes are in `docs/ACCESSIBILITY.md` (WCAG 2.2 AA target, 12 fixes):
  - one polite status announcer instead of a live clock and live card list;
  - focus kept after chip activation;
  - radio-group keyboard support;
  - shortcuts scoped away from native controls;
  - `h1` and text alternatives;
  - slider `aria-valuetext`;
  - 24px targets with marker stacking;
  - 3:1 control borders;
  - focusable card panel;
  - 320px reflow.
- **Verified:**
  - `python -m pytest -q` -> 252 passed, including 34 e2e runs against local Chromium. The new accessibility tests failed on the pre-fix UI.
  - axe-core 4.10.2 -> 0 violations at 1400×900 (start; Analyst at full time) and 390×844.
  - `ruff check .`, `ruff format --check .` clean.
- **Remaining for M5 accessibility:** operator screen-reader pass (VoiceOver/NVDA script in `docs/ACCESSIBILITY.md`) and a 200%/400% zoom check. Then redeploy Pages and confirm the public smoke run.
- **Next:** demo rehearsal, video, then M6 audit and submission.
- **Next command:** after merge, *Actions → Deploy demo (GitHub Pages, fallback) → Run workflow*, then `MATCHLENS_BASE_URL=https://vbabenko97.github.io/matchlens-ai/ python -m pytest -q -m e2e`.

## Checkpoint (2026-10-24): public demo status recorded
- **Hosting done (GitHub Pages; no Azure Static Web App will be created):**
  - Deployed by the `Deploy demo (GitHub Pages, fallback)` workflow (run 39476401211, success, 2026-10-20, `main` @ `e7dc926`).
  - URL: https://vbabenko97.github.io/matchlens-ai/. `PUBLIC_DEMO_URL` is set.
- **Public smoke test, verified via the GitHub Actions API:** `Public demo smoke test` runs 1 (manual, 2026-10-20) to 4 (scheduled, 2026-10-23) all concluded `success`, and the `pytest -q -m e2e` step ran in each. The URL could not be fetched from the Claude Code sandbox (egress blocked), so the URL check rests on these CI runs.
- **Manual public replay test:** passed (operator-reported).
- **M5 remaining, in priority order:**
  1. Accessibility pass: keyboard-only use, focus order and visibility, contrast, screen-reader names for controls and cards, `prefers-reduced-motion`.
  2. Demo rehearsal on the public URL, plus a local `azure-check`/`demo` segment for the Microsoft integration.
  3. A public demo video under 2 minutes.
- **M6:** final originality/security/requirements audit, then the Innovation Studio submission (operator approval required) before 2026-10-27 23:59 PT.
- **Next command:** `MATCHLENS_BASE_URL=https://vbabenko97.github.io/matchlens-ai/ python -m pytest -q -m e2e` (after any redeploy).

## Checkpoint (2026-10-24): live MatchLens `azure-check` verified
- The operator ran `python -m matchlens azure-check` locally from the PR #4 branch (`4e5a291`), entering the key with `read -s`. Result: `ok: true`, HTTP 200, `api: responses-v1`, `response_status: completed`, response ID `resp_04cb…084b`, model `gpt-4.1-mini`, 137 input / 41 output tokens, `store: false`, latency 1079 ms, at 2026-10-24T08:51:37Z.
- `grep -cF "$AZURE_OPENAI_API_KEY"` on the output printed `0`. The redacted report is committed as `docs/evidence/azure-check-2026-10-24.json`.
- The completion stays `unverified_ai_wording`. It restates the three facts and adds an unsupported flourish ("the momentum just swung"). This is why AI wording is never shown as verified.
- Still open (optional): a Foundry portal metrics screenshot for the request at that timestamp.

## Checkpoint (2026-10-24): Responses API v1 migration
- **Operator-reported:** a live Microsoft Foundry Responses API call succeeded (`gpt-4.1-mini` deployment, `status: completed`, response ID, 17 input / 27 output tokens). It was made outside MatchLens and no live request ran in Claude Code.
- **Changed:**
  - `AzureOpenAIProvider` now calls `POST {endpoint}/openai/v1/responses` with `model` (= deployment), `input`, `max_output_tokens: 200` and `store: false`. The legacy chat-completions path, `temperature` and `api-version` are gone.
  - `AZURE_OPENAI_API_VERSION` is no longer required. The endpoint may be given as the base URL, `.../openai/v1` or the full `.../openai/v1/responses`.
  - `extract_output_text` joins the `output_text` parts of `message` items in `output`. Non-`completed` status, missing or ill-typed `output`/`content`/`text`, refusal-only replies and the legacy chat shape raise `ResponseFormatError`, and cards fall back to the labelled offline template.
  - `azure-check` requires `status == completed`, a response ID, a model and positive `input_tokens`/`output_tokens`. Otherwise it exits 1 with `error: InvalidResponse` and a `problems` list. The success report adds `api`, `request_path`, `response_status`, `usage` and `store: false`.
- **Verified:** `python -m pytest -q` -> 216 passed, 1 skipped (e2e module skipped here because Playwright is not installed; CI runs it). `ruff check .` and `ruff format --check .` clean. All Azure tests use mocked transports and are **not** integration evidence.

## Checkpoint (2026-10-20)
- **PR #2 merged** (`ad818eb`) after review. Two blocking fixes landed first (CI green at `d11dad6`):
  - `export-site` used to `rmtree` its `--out` directory (`--out .` would wipe the working tree); it now refuses non-empty non-export directories and never deletes;
  - an invalid Azure config gives exit code 2 with a message instead of a traceback.
- **M5 prepared (not deployed):**
  - Static export with a CSP meta tag, plus `deploy/azure-static-web-apps/staticwebapp.config.json` (security headers).
  - `.github/workflows/deploy-swa.yml` (Azure Static Web Apps Free, manual, needs `AZURE_STATIC_WEB_APPS_API_TOKEN`).
  - `.github/workflows/deploy-pages.yml` (GitHub Pages fallback, manual).
  - `.github/workflows/public-smoke.yml` (Playwright against the deployed URL after each deploy, on demand, and daily through 2026-11-10 via the `PUBLIC_DEMO_URL` variable).
  - `actionlint` clean.
  - `python -m matchlens azure-check`: exactly one live call, no fallback, redacted JSON evidence.
  - `docs/AZURE_VERIFICATION.md` (concrete Foundry checklist) and `docs/DEPLOYMENT.md` (operator steps).
- **Verified results:**
  - `python -m pytest -q` -> 175 passed (incl. 18 e2e: app server + static sub-path) on Python 3.13; 3.11 without Playwright passes with e2e skipped.
  - `MATCHLENS_BASE_URL=<static export on an independent host> python -m pytest -q -m e2e` -> 9 passed, so the suite can test a public URL.
  - `ruff check .`, `ruff format --check .` clean.
  - Azure tests use a fake transport and are **not** integration evidence.
- **Stopped at operator steps:**
  - (1) create the Free Static Web App and add its deployment token secret — or enable Pages (Source: GitHub Actions);
  - (2) run the deploy workflow and set `PUBLIC_DEMO_URL`;
  - (3) approve spend and create a Foundry model deployment, then run `azure-check` per `docs/AZURE_VERIFICATION.md`.
- **Next after operator steps:** confirm the public smoke run is green, record the Azure evidence, then the accessibility pass and demo rehearsal (video not started, per instruction).
- **Last verified command:** `python -m pytest -q && ruff check . && ruff format --check .`
