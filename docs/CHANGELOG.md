# Changelog

## 2026-12-13T14:12+01:00 — v0.8.103 build 637 — Keep publication and transfer files separate

- Documented publication boundaries, generalised checkout paths and excluded local transfer metadata from Git.

All notable changes to this project will be documented in this file.

Entries use `## <ISO date/time> — <version> build <number> — <summary>`, newest first.
Historical dates retain their recorded precision. Missing times and UTC offsets are unknown, not midnight or an assumed timezone.
Explicit historical version/build labels are retained. Recovered versions cite the first Git commit recording the note; this does not establish a deployment or release date.
Unknown builds and duplicate historical build labels are preserved for audit, not renumbered. New work stays Unreleased until its checkpoint assigns the authoritative version and build.

## 2026-12-12T16:03+01:00 — v0.8.103 build 636 — Changelog history review

- Normalised entry dates and headings, recovered version identifiers from Git where possible, and preserved historical change text.
- Historical version/build gaps and ambiguous timestamps remain explicitly identified.

## 2026-11-17T13:35 (offset unknown) — v0.8.103 build 635 — Historical changes

Version evidence: recording commit `dcf4ff1aabf6`; deployment date is not inferred.

- Publish Linux developer helpers (`scripts/session-start.sh`, `session-end.sh`, `start-dev-server.sh`, `stop-dev-server.sh`, `verify-dev-environment.sh`) plus `prepare-dev-environment-transfer.ps1`; DEVELOPMENT notes Linux vendor rebuild after Windows copy.

## 2026-11-17T11:40 (offset unknown) — v0.8.103 build 635 — Historical changes

Version evidence: recording commit `dcf4ff1aabf6`; deployment date is not inferred.

- Linux developer helpers: `scripts/session-start.sh`, `session-end.sh`, `start-dev-server.sh`, `stop-dev-server.sh`, `verify-dev-environment.sh`; Cursor shell rule is OS-aware (bash on Linux, PowerShell on Windows); env-transfer handoff updated for Linux (rebuild `scripts/vendor` after copy).

## 2026-11-16T21:05 (offset unknown) — v0.8.103 build 634 — Historical changes

Version evidence: recording commit `35fa7a04f2b2`; deployment date is not inferred.

- Session v0.8.103 closed with no product changes (session bookkeeping only; last published tester package remains build 633).

## 2026-11-08T13:30 (offset unknown) — v0.8.102 build 633 — Historical changes

Version evidence: recording commit `9ca1a7d3dacd`; deployment date is not inferred.

- Create → Start ready view: festive status dashboard; always show fal wallet card (API-preset keys get a clear billing-permission note instead of hiding); OpenAI copy explains no remaining-balance API exists.

## 2026-11-08T13:20 (offset unknown) — v0.8.102 build 633 — Historical changes

Version evidence: recording commit `9ca1a7d3dacd`; deployment date is not inferred.

- Create → Start ready actions: Reconfigure left, Open Preferences right.

## 2026-11-08T13:05 (offset unknown) — v0.8.102 build 633 — Historical changes

Version evidence: recording commit `9ca1a7d3dacd`; deployment date is not inferred.

- Create → Start: OpenAI and fal proofs run independently (own key only); key fields use an inline × clear instead of large Clear buttons.

## 2026-11-08T12:15 (offset unknown) — v0.8.102 build 632 — Historical changes

Version evidence: recording commit `b5563fdfcbb9`; deployment date is not inferred.

- Site update: short GitHub fetch timeouts + retries, Atom-first tag resolve, and GitHub API asset fallback when the releases CDN 504s (fixes update check hanging behind nginx).

## 2026-11-08T11:50 (offset unknown) — v0.8.102 build 631 — Historical changes

Version evidence: recording commit `38accced49aa`; deployment date is not inferred.

- Release package builder retries Demo PCF manifest download (GitHub CDN 504/timeouts from Actions); republish catalogue price work for testers.

## 2026-11-08T11:40 (offset unknown) — v0.8.102 build 630 — Historical changes

Version evidence: recording commit `97de6b8f65b0`; deployment date is not inferred.

- Republish Create catalogue price work after failed 629 release (demo-manifest 504); catalogue price helper scripts made CPython 3.6-compatible for the templates gate.

## 2026-11-07T18:15 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create model catalogue prices verified from live OpenRouter + fal pricing/llms.txt/historical estimate APIs; each row stores `price_verified` + `price_source`.

## 2026-11-07T18:00 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create model catalogue slimmed to operator fields (`estimate_usd` + `recommended_for` + endpoints); dropped audit/lifecycle dump; Preferences price hints prefer `estimate_usd`.

## 2026-11-07T17:40 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create → Preferences model notes always show Price + About; price hints no longer fall back to descriptions when the catalogue has no tariff.

## 2026-11-07T17:35 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create → Preferences: short model names in the selectors; price/about text sits in a note under each select.

## 2026-11-07T17:30 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create → Preferences: last-result status lines sit under each Result panel (not beside Test).

## 2026-11-07T17:25 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create Start/Preferences: Result blocks use panel headers; waiting spinner under Result; model output sits under that header.

## 2026-11-07T17:10 (offset unknown) — v0.8.102 build 629 — Historical changes

Version evidence: recording commit `303b86989545`; deployment date is not inferred.

- Create video test prompt: keep the reference subject centred and fully visible for a later 1:1 crop.

## 2026-11-07T16:55 (offset unknown) — v0.8.102 build 628 — Historical changes

Version evidence: recording commit `218ef3435840`; deployment date is not inferred.

- Publish Create → Preferences looping (muted) video Result preview.

## 2026-11-07T16:50 (offset unknown) — v0.8.102 build 628 — Historical changes

Version evidence: recording commit `218ef3435840`; deployment date is not inferred.

- Create → Preferences video Result preview loops (and is muted) so operators can judge seamless looping.

## 2026-11-07T16:45 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Publish Create → Start dual workhorse proofs (OpenAI + fal text+image), durable last results, fal reasoning fix, and video loop/no-audio prompt; Preferences catalogue from JSON.

## 2026-11-07T16:30 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create video test prompt also asks for no audio.

## 2026-11-07T14:35 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create stores last Start proofs and Preferences test results (local media copies) and shows them again when the page opens.

## 2026-11-07T14:25 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create video test prompt asks for a perfect loop with constant motion (no ease-in/out).

## 2026-11-07T14:15 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create fal LLM calls set `reasoning: true` on openrouter/router (fal’s default false breaks mandatory-reasoning models such as Claude Sonnet 5.5).

## 2026-11-07T14:00 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create → Start: same text+image proof on OpenAI and fal (workhorse models, no Start model pickers); Preferences keeps everyday model choice; `step=proof` + `openai_tested`/`fal_tested`.

## 2026-11-07T13:45 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create → Start: Preferences-style proof panels; Connect requires both keys before tests; every connected key always has a proof (key change/clear invalidates that proof); policy locked for later multi-provider Connect.

## 2026-11-07T13:35 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create → Start keeps proving **both** OpenAI (text) and fal.ai (image); ready summary + inspirational copy, Preferences primary / Reconfigure secondary; live fal balance (no cache) + OpenAI billing link; prompt proof no longer clears a completed image proof; Start fal picker limited to Cheap models.

## 2026-11-07T13:25 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create → Start ready state polish (superseded clarification: both APIs remain required for the PoC proof).

## 2026-11-07T13:10 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- ROADMAP/TODO: Create Preferences model catalogue stays data-driven (JSON, no hardcoded page lists); add later **catalogue update function** so fal/OpenRouter list refreshes are an explicit product task, not a one-off edit.

## 2026-11-07T13:05 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Create → Preferences loads nine curated fal model lists (LLM/Image/Video × Cheap/Good/Premium) from `biblioteca/create-model-catalog.json`; curation instructions stored in `create-model-catalog-instructions.md`; LLM tests use fal OpenRouter router; video tests send first+last frame params.

## 2026-11-07T12:50 (offset unknown) — v0.8.102 build 627 — Historical changes

Version evidence: recording commit `1f91dc780e7f`; deployment date is not inferred.

- Session start with `-BumpSession` prints a Cursor chat title (`Session v<major>.<minor>.<session>`) and the slash prompt / handoff rule tell the agent to rename the chat tab via `rename_chat`.

## 2026-11-07T12:40 (offset unknown) — v0.8.101 build 626 — Historical changes

Version evidence: recording commit `c561051b9c7b`; deployment date is not inferred.

- Publish Create → Start as connection proof only + Preferences subtab (per-panel Cheap|Good|Premium, test/Result, Save); localhost SSL CA bundle; Preferences UI polish.

## 2026-11-06T14:45 (offset unknown) — v0.8.101 build 625 — Historical changes

Version evidence: recording commit `ca7a6dbd80d5`; deployment date is not inferred.

- Create → Preferences polish: Content-style panel headers, fixed Test button row, drop duplicate muted price/meta lines, and show outputs under a Result heading.

## 2026-11-06T14:40 (offset unknown) — v0.8.101 build 625 — Historical changes

Version evidence: recording commit `ca7a6dbd80d5`; deployment date is not inferred.

- Localhost Create HTTPS: honour optional CA bundle at `%USERPROFILE%\.bandpromo\php-ca-bundle.pem` (or `BANDPROMO_SSL_CAFILE`) so antivirus HTTPS scanning roots (e.g. AVG) work with PHP OpenSSL without turning verification off.

## 2026-11-06T14:35 (offset unknown) — v0.8.101 build 625 — Historical changes

Version evidence: recording commit `ca7a6dbd80d5`; deployment date is not inferred.

- Create → Start restored as connection proof only (quiet ready + Reconfigure after pass, like Dashboard). Model prefs move to Create → Preferences: separate LLM / Image / Video panels with per-panel Cheap|Good|Premium, test + results, and Save for the signed-in account.

## 2026-11-06T14:05 (offset unknown) — v0.8.101 build 624 — Historical changes

Version evidence: recording commit `6b8ec84233cb`; deployment date is not inferred.

- Publish Create → Start preferences: Cheap|Good|Premium LLM/image/video catalogs (OpenAI + fal any-llm; media must take reference images); register passed text+image tests and show summary + Reconfigure; wizard placeholder only.

## 2026-11-06T14:04 (offset unknown) — v0.8.101 build 624 — Historical changes

Version evidence: recording commit `6b8ec84233cb`; deployment date is not inferred.

- Create → Start: after text + image tests pass, show saved preferences with Reconfigure; manual Cheap|Good|Premium pickers for LLM (OpenAI + fal any-llm), image, and video (reference-capable only); wizard mode is a placeholder for now.

## 2026-11-06T13:32 (offset unknown) — v0.8.101 build 623 — Historical changes

Version evidence: recording commit `a33df1cc5977`; deployment date is not inferred.

- Publish Create → Start image prompt: tell OpenAI to avoid filling the still with readable prompt/brief text (short title only, or no lettering).

## 2026-11-06T13:26 (offset unknown) — v0.8.101 build 622 — Historical changes

Version evidence: recording commit `b9e53a2c0cf9`; deployment date is not inferred.

- Handoff: Create 1000-character image prompts published as **v0.8.101 build 621**.

## 2026-11-06T13:25 (offset unknown) — v0.8.101 build 621 — Historical changes

Version evidence: recording commit `aed451246fff`; deployment date is not inferred.

- Publish Create → Start image prompt: raise OpenAI reply limit from ~80 words to 1000 characters (completion budget 400 tokens).

## 2026-11-05T20:32 (offset unknown) — v0.8.101 build 620 — Historical changes

Version evidence: recording commit `c054ae4931aa`; deployment date is not inferred.

- Handoff: Create OpenAI Luna/Sol/Astra published as **v0.8.101 build 619**.

## 2026-11-05T20:30 (offset unknown) — v0.8.101 build 619 — Historical changes

Version evidence: recording commit `5abbc3eaaf2d`; deployment date is not inferred.

- Publish Create → Start OpenAI models: GPT-6 Luna (default), Sol, Astra (drop nano / 4o-mini / 5-mini).

## 2026-11-05T19:30 (offset unknown) — v0.8.101 build 619 — Historical changes

Version evidence: recording commit `5abbc3eaaf2d`; deployment date is not inferred.

- Create → Start OpenAI models: keep GPT-6 Luna (default); replace other chat picks with GPT-6 Sol and GPT-6 Astra.

## 2026-11-05T19:25 (offset unknown) — v0.8.101 build 618 — Historical changes

Version evidence: recording commit `6ba99e52ebab`; deployment date is not inferred.

- Publish **v0.8.101 build 617** — Create Start model pickers (cheapest OpenAI + fal vendor edit models with logo refs).

## 2026-11-05T19:22 (offset unknown) — v0.8.101 build 617 — Historical changes

Version evidence: recording commit `cfbd5882398e`; deployment date is not inferred.

- Create → Start image models: add Alibaba Qwen (`fal-ai/qwen-image-edit`, ~$0.03/MP) to the reference-capable vendor list.

## 2026-11-05T19:20 (offset unknown) — v0.8.101 build 617 — Historical changes

Version evidence: recording commit `cfbd5882398e`; deployment date is not inferred.

- Create → Start image models: only reference-capable fal edit endpoints — cheapest per vendor (OpenAI, Meta, Flux, Grok, ByteDance, Google); default `fal-ai/gpt-image-1.5/edit`; brand logo required; dropdown picker (6 options).

## 2026-11-05T19:05 (offset unknown) — v0.8.101 build 617 — Historical changes

Version evidence: recording commit `cfbd5882398e`; deployment date is not inferred.

- Create → Start: curated OpenAI + fal model pickers (cheapest defaults `gpt-5-nano` / `fal-ai/flux/schnell`); price hints and estimated run cost on each test; Nano Banana 2 remains the logo-reference option.

## 2026-11-05T18:55 (offset unknown) — v0.8.101 build 617 — Historical changes

Version evidence: recording commit `cfbd5882398e`; deployment date is not inferred.

- Create → Start: panel 2 is “Test of openAI for text” with **Create image prompt** (result in-panel); panel 3 is “Test of fal.ai for images” with **Create image from prompt** (result in-panel); helper blurbs removed from those panels.

## 2026-11-05T18:50 (offset unknown) — v0.8.101 build 617 — Historical changes

Version evidence: recording commit `cfbd5882398e`; deployment date is not inferred.

- Create → Start: drop the outer Connect|Test|Confirm rail (numbered titles live in each panel); show configured key status inside the input fields.

## 2026-11-05T18:35 (offset unknown) — v0.8.101 build 616 — Historical changes

Version evidence: recording commit `d17bbe37a0d5`; deployment date is not inferred.

- Create tab (and its connection APIs) are developer-only for now — proof of concept until real helper tools ship; admins no longer see the nav entry.

## 2026-11-05T16:30 (offset unknown) — v0.8.101 build 616 — Historical changes

Version evidence: recording commit `d17bbe37a0d5`; deployment date is not inferred.

- Create → Start: reshape into Connect | Test | Confirm panels with a step rail; enable Connect when keys are missing, Test when both keys are present, and Confirm when the connection proof succeeds (admin density + btn-good / btn-available ladder).

## 2026-11-05T15:55 (offset unknown) — v0.8.101 build 615 — Historical changes

Version evidence: recording commit `cfc9db972323`; deployment date is not inferred.

- Create → Test connections: attach the base brand logo as a fal Nano Banana 2 `context` reference image (data URI from delivery when possible) so the still can use the real mark.

## 2026-11-05T15:36 (offset unknown) — v0.8.101 build 614 — Historical changes

Version evidence: recording commit `fe23e1f62a36`; deployment date is not inferred.

- Admin primary nav: Notifications control is icon + count only (label removed; `aria-label` / title kept).

## 2026-11-05T15:35 (offset unknown) — v0.8.101 build 614 — Historical changes

Version evidence: recording commit `fe23e1f62a36`; deployment date is not inferred.

- Admin **Create** tab (between Content and Settings): Start page explains AI writing / artwork / living-art helpers; per-admin OpenAI + fal.ai keys; Test connections drafts a base-brand artwork prompt (`gpt-4o-mini`) then paints a Nano Banana 2 still (`fal-ai/nano-banana-2`). Optional `.env` `OPENAI_API_KEY` / `FAL_KEY` fallbacks.

## 2026-11-05T14:58 (offset unknown) — v0.8.100 build 613 — Historical changes

Version evidence: recording commit `406f5de4b859`; deployment date is not inferred.

- Publish Content Live preview remirror + navigator Idle items + preview scrollbar cleanup for Site update.

## 2026-11-04T21:40 (offset unknown) — v0.8.100 build 612 — Historical changes

Version evidence: recording commit `1f6750656047`; deployment date is not inferred.

- Branding Content Live preview: drop nested forced scrollbars on stacked playlist/panel samples (one iframe scroll only).

## 2026-11-04T21:20 (offset unknown) — v0.8.100 build 612 — Historical changes

Version evidence: recording commit `1f6750656047`; deployment date is not inferred.

- Branding Content navigator polish: preview chips use brand logo/poster (not letter placeholders); campaign hover lift matches coverflow; **Idle items:** Full|Soft|Grey (`player.navigator_idle`, default Full) mutes non-active campaign/playlist chips live; demo playlist track rows above Panels in Content preview.

## 2026-11-04T16:50 (offset unknown) — v0.8.100 build 612 — Historical changes

Version evidence: recording commit `1f6750656047`; deployment date is not inferred.

- Content Live preview: load `page-content.css` + live `.page-prose-row > .page-richtext` panel structure (glass fill works); demo campaigns/playlists are generic placeholders only (brand logo/poster — never install catalogue names). Brand duplicate busy-lock + delete/create toasts.

## 2026-11-04T16:30 (offset unknown) — v0.8.100 build 612 — Historical changes

Version evidence: recording commit `1f6750656047`; deployment date is not inferred.

- Branding Live preview **Content remirror**: shared `content-chrome.php` + `play-preview-content-frame.php` / `.js` (live `#content-container` classes, demo multi-campaign + playlist selector + panel). Shell | Player | Content preview parity complete. Stay signed in / Lyrics tab already on **611**.

## 2026-11-04T15:55 (offset unknown) — v0.8.100 build 611 — Historical changes

Version evidence: recording commit `a797f447ffea`; deployment date is not inferred.

- Settings → Basics: **Stay signed in** On|Off (default On) — long-lived login cookie (~1 year) so listeners are not idle-kicked; Off restores host ~24‑minute idle timeout. Config `install.security.stay_signed_in`. Docs: [PLAYER-SESSIONS.md](PLAYER-SESSIONS.md).

## 2026-11-04T15:45 (offset unknown) — v0.8.100 build 611 — Historical changes

Version evidence: recording commit `a797f447ffea`; deployment date is not inferred.

- Player: picking a playlist track no longer auto-switches to Lyrics (tab stays put; Lyrics still falls back when empty). Login ping now renews the PHP session so an open tab stays signed in past ~24 minutes idle. Tester note for login vs 15‑minute listening analytics: [PLAYER-SESSIONS.md](PLAYER-SESSIONS.md).

## 2026-11-04T15:40 (offset unknown) — v0.8.100 build 610 — Historical changes

Version evidence: recording commit `63e53f302734`; deployment date is not inferred.

- Publish **v0.8.100** for Site update: Player Artwork Preferred type + soft brand; Playlist/Campaign flat art; User area Login/Support; slug fold; chrome-only preview remirror; Peeks hover in preview; Content preview multi-campaign+playlist demo; Support banner as full-rail panel (not pill); tester map [PLAYER-ARTWORK-MAP.md](PLAYER-ARTWORK-MAP.md).

## 2026-11-04T14:55 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Checkpoint: Player Artwork Preferred type (Still|Living|Playlist|Campaign) soft-applies with playlist brand; Playlist/Campaign force reflection+peeks off and Campaign uses contain; cover lightbox mirrors living; Repeat off vs all clearer; Branding Player settings grouped; preview remirrors `#mediaplayer` only (shell stays); Login form None|Minimalistic|Full + Support banner Markdown; platform ASCII slug fold + remix deep-link disambiguation; tester map [PLAYER-ARTWORK-MAP.md](PLAYER-ARTWORK-MAP.md).

## 2026-11-04T13:30 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Settings → Support: **Button text** is multiline Markdown (300 chars); Support banner renders it with hard line breaks (nested links flattened — the banner is the link).

## 2026-11-04T12:30 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Guest invite text moves above the login form (out of the user bar); form border dropped; inputs use Panels (`--color-surface-mid`) + Muted text.

## 2026-11-04T12:25 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Player User area polish: tools back top-left; compact login form (placeholders only, row layout) above Support banner; rename operator **Beggars banquet** → **Support banner** (storage key / `#beggars-banquet` kept for PCF).

## 2026-11-04T12:15 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Branding → User area: restore user-bar status (signed-in username, or guest invite with site title); **Login form:** None|Minimalistic|Full (`player.login_form`, legacy `login_status` dual-write) — preview only, auth not wired. Minimalistic expands a Login button into the full form.

## 2026-11-04T11:30 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Branding Player Live preview: patch chrome CSS/DOM in-place (no shell redraw on Size/Peeks/Controls sliders); full frame only when shell or demo artwork changes. Peeks get a light edge + distinct peek art when logo differs — Grey + Fill still mute them by design.

## 2026-11-04T11:20 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Branding → Player: section **Artwork** (was Cover); **Preferred type:** Still|Living|Playlist|Campaign; **Artwork reflection:**; preview peeks keep live 3D (overflow no longer flattens rotateX). Roadmap note: later **Video** Preferred type for music videos.

## 2026-11-04T11:00 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Branding → Player: **Animation:** None|Bars (replaces Analyzer On|Off; `player.animation`, legacy `analyzer` dual-write); preview paints Bars. **Peeks:** None|Visible|Jump (Navigate folded in; Jump = click skips track).

## 2026-11-04T10:45 (offset unknown) — v0.8.100 build 609 — Historical changes

Version evidence: recording commit `c9d9102268dd`; deployment date is not inferred.

- Branding → Player polish: Cover labels **Size:** / **Cover reflection:** / **Peeks:** (Cover Flow neighbours); Login strip always on (status username + On|Off toggle removed; Login not wired yet); Beggars unchanged. Fix peeks rail gutters so Fill/Spread/Colour show; Controls Density/Fill/Blur honour brand pad/gap (drop hardcoded crush).

## 2026-11-03T17:55 (offset unknown) — v0.8.100 build 608 — Historical changes

Version evidence: recording commit `2bdb3f859263`; deployment date is not inferred.

- Publish **v0.8.100 build 608** for Site update: Branding Live preview Player remirror — shared `#mediaplayer` chrome with `/play`, Shell behind, stacked rail sizing (demo track/cover).

## 2026-11-03T17:50 (offset unknown) — v0.8.100 build 608 — Historical changes

Version evidence: recording commit `2bdb3f859263`; deployment date is not inferred.

- Branding Player preview: keep Shell atmosphere behind chrome; use live stacked `--card-size` / `--player-rail` (drop preview-only 20rem cap) so scene/transport/beggars stay one rail and Player size only changes the stacked scale.

## 2026-11-03T17:25 (offset unknown) — v0.8.100 build 608 — Historical changes

Version evidence: recording commit `2bdb3f859263`; deployment date is not inferred.

- Branding Live preview **Player remirror (redo)**: shared `player-chrome.php` feeds live `/play` and a stacked Player-only preview frame (`play-preview-player-frame.php` + `style.css`) with demo track/cover — no faux split Content column. Shell/Content remirrors unchanged for now.

## 2026-11-03T12:50 (offset unknown) — v0.8.100 build 608 — Historical changes

Version evidence: recording commit `2bdb3f859263`; deployment date is not inferred.

- Branding Live preview Player attempt (mini split + content stub) **scrapped** — wrong architecture; three independent remirrors (Shell → Player → Content), preview=live render code with demo content, stacked not wide.

## 2026-11-03T12:40 (offset unknown) — v0.8.100 build 607 — Historical changes

Version evidence: recording commit `45546c3fd906`; deployment date is not inferred.

- Publish **v0.8.100 build 607** for Site update: Site health duplicate masters show filenames and where each copy is used, with Keep-which-copy before Apply folds the other links into the chosen file.

## 2026-10-23T11:20 (offset unknown) — v0.8.100 build 607 — Historical changes

Version evidence: recording commit `45546c3fd906`; deployment date is not inferred.

- Site health: duplicate masters “both linked” is no longer a dead end — Proposed treatment shows filenames + where each copy is used, Keep-which-copy chips, and Apply folds the other links into the chosen file.

## 2026-10-23T10:55 (offset unknown) — v0.8.99 build 606 — Historical changes

Version evidence: recording commit `0716d8ab40a5`; deployment date is not inferred.

- Docs checkpoint: fleet **605** + HITZ campaign soft-switch confirmed; Campaign navigator / Player size track closed; PCF HITZ→local round-trip verified OK; resume = Branding Live preview remirror (lyrics parked later).

## 2026-10-23T10:05 (offset unknown) — v0.8.99 build 605 — Historical changes

Version evidence: recording commit `4e55e97a6f80`; deployment date is not inferred.

- Publish **Player size r11** for Site update: chrome-min transport/beggars; compact selectors + overflow fades; coverflow grey idle border; short cover 140; iPad portrait stacked; Twisted PLP audit `docs/audits/player-size-2026-10-22-r11/REPORT.md`.

## 2026-10-22T20:00 (offset unknown) — v0.8.99 build 604 — Historical changes

Version evidence: recording commit `987fd82bdca8`; deployment date is not inferred.

- Player size **r11** (Twisted PLP): reject r10 Pass — locked criteria = first-track peek, transport/beggars ≥ `--player-chrome-min` (not cover-tied), compact selectors + overflow edge fades, coverflow grey idle border, short cover **140**, iPad portrait = stacked wide. Audit `docs/audits/player-size-2026-10-22-r11/REPORT.md`.

## 2026-10-19T12:35 (offset unknown) — v0.8.99 build 603 — Historical changes

Version evidence: recording commit `6a4ae44860a2`; deployment date is not inferred.

- Publish **Player size** for Site update: mode-aware Large|Normal|Small; short landscape one platform size; version under title; rail cover ≥120; playlist selector stays compact (short 48/56); coverflow unselected opacity 1; audits in `docs/audits/player-size-2026-10-18*` ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T19:05 (offset unknown) — v0.8.99 build 603 — Historical changes

Version evidence: recording commit `6a4ae44860a2`; deployment date is not inferred.

- Player size short polish: `#songVersion` under `#songTitle`; restore playlist-selector thumbs after accidental 120px coverflow bump (short 48/56, base 70/80); rail cover floor stays 120 ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T17:45 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Player size round 2: stacked covers capped (0.62/0.52/0.42) so Playlists peek above the fold; Log out → icon; desktop rail centres the tight chrome stack vertically ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T17:25 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Player mobile pass: transport **natural height** (drop 4:1 crush so title no longer overlaps controls); stacked Large fills width; short-landscape scale tier + wider rail + compact user-area + cover max-height ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T17:10 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Player size **Normal/Small desktop floor**: split scales 0.9 / 0.75 (Large 1.0 remains the template) so track info does not disappear on full-width desktop; stacked 0.7 / 0.6 ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T17:05 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Player size **mode-aware Large**: stacked stays 0.75 (phone cap); split/short landscape uses full card (1.0) so desktop cover+transport are not stuck at Medium; dual CSS vars `--player-size-scale-stacked` / `--player-size-scale-split` ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T17:00 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- **Player size** Large|Normal|Small shipped: `player.size` (migrate legacy `cover_size`); scales 0.75|0.6|0.5; rail = cover + optional side gutters; short landscape keeps split; Large forces side covers Off; Branding Cover control + preview updated; no rail-fill Full ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T16:50 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Player chrome policy settled for implement: operator **Player size** Large|Normal|Small (`player.size`; migrate `cover_size`); Large ≈ today’s Medium max; short landscape keeps split; Large disables side covers; analyzer is transport fill only; no legacy rail-fill Full; preview remirror later ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T16:23 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Cover Size policy: stacked **Full** is a capped useful chrome share, not rail-fill — lightbox already shows large art; in-player cover must not eat the first screen ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-18T16:20 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Transport **aspect ratio unlocked** for Cover Size / control experiments (provisional 4:1 in CSS is not a product lock). Revisit locking a ratio only if skins later need a fixed box.

## 2026-10-18T16:17 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `f2b1c3875f53`; deployment date is not inferred.

- Policy lock: player **Cover Size** = chrome vs content footprint (not shrink-artwork-only); listener-first transport core; sellable skins only after foundation matches on stacked / short-landscape / desktop. Current CSS called out as defect until rewrite ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-14T20:51 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `c77912e9a91e`; deployment date is not inferred.

- Publish **v0.8.99 build 602** for Site update: campaign soft-switch playlist selector shell (multi-playlist campaigns after one-playlist boot).

## 2026-10-14T20:39 (offset unknown) — v0.8.99 build 602 — Historical changes

Version evidence: recording commit `c77912e9a91e`; deployment date is not inferred.

- Player campaign soft-switch: always keep a playlist-selector shell when the campaign strip is present, so switching from a one-playlist campaign to a multi-playlist one (e.g. Twisted Chronicles) reveals all playlists. JS rebuild creates the shell if missing.

## 2026-10-14T20:30 (offset unknown) — v0.8.99 build 601 — Historical changes

Version evidence: recording commit `6a65219c18b9`; deployment date is not inferred.

- Publish **v0.8.99 build 601** for Site update: audio upload finalize verify (`ast_*`) + APE→ID3 normalize; player Notes honour Branding Typography like Pages.

## 2026-10-14T20:11 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Player **Notes** Markdown now follows Branding Typography like Pages (density + role colours/fonts); cue-sheet layout only (left, measure, h2 hairlines). **Lyrics** keep platform lyric scale + role colours; `typography.density` does not silently apply. Admin Markdown help updated.

## 2026-10-14T20:09 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Policy: player **Notes** must honour Branding Typography (density + role colours) like **Pages** — no hardcoded cue-sheet colours fighting brand. **Lyrics** keep distinct layout; optional separate Lyrics density|size control later ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-10-14T17:50 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- MP3 upload/Save: **migrate APEv2 into empty ID3 frames** (text + front cover) then strip APE — APE-only imports keep metadata; dual tags still fix inflated duration. Docs: MEDIA-HANDLING / PLATFORM-MODEL.

## 2026-10-14T17:45 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Docs: lock **MP3 masters = ID3 only** (APEv2 stripped on upload/Save, no APE↔ID3 compare) in MEDIA-HANDLING + PLATFORM-MODEL — APE-preferring workflows should use ID3 or FLAC.

## 2026-10-14T17:40 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Audio upload now strips leftover APEv2 on MP3 masters before registry display inspect (same as editor save). Dual ID3+APE covers were inflating mutagen duration (e.g. 60:32 instead of 60:00) until a manual Save; `audioMasterMetadata.py` action `normalize` + `bandpromo_audio_master_normalize_and_inspect` on upload finalize.

## 2026-10-14T17:35 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Large audio upload finalize no longer false-fails after successful prep: hard-verify looked for `optimal/{human original}.mp3` while delivery writes `optimal/{ast_*}.mp3` (local + HITZ “Retroscopy hour #13”). Verify/index resolve via prepared masters / registry; Notifications reconcile heals sticky false-failed audio-delivery rows when delivery is already ready.

## 2026-10-14T17:30 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `ab037d3de61b`; deployment date is not inferred.

- Large audio upload finalize no longer false-fails after successful prep: background-task hard-verify looked for `optimal/{human original}.mp3` while delivery writes `optimal/{ast_*}.mp3` (HITZ “Retroscopy hour #13 … preparation failed”). Verify/index now resolve via prepared masters / registry.

## 2026-10-13T22:45 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `0fc602933e6d`; deployment date is not inferred.

- Files → Visual save (HITZ): video master tag write no longer dies with Errno 18 cross-device link — work dir is beside the master (not `/tmp`), and replace falls back to copy+unlink on EXDEV. Bundled with the UTF-8 / Bjørn embed fix.

## 2026-10-13T22:40 (offset unknown) — v0.8.99 build 600 — Historical changes

Version evidence: recording commit `0fc602933e6d`; deployment date is not inferred.

- Files → Visual save: master embed no longer fails on non-ASCII titles (e.g. Bjørn / ø) on ASCII-locale hosts. ffmpeg tag writes use a UTF-8 ffmetadata sidecar instead of `-metadata title=…` argv; PNG XMP uses iTXt; still extensions win over a mistagged `media_type=video`.

## 2026-10-13T21:37 (offset unknown) — v0.8.98 build 599 — Historical changes

Version evidence: recording commit `4b35ab18db6a`; deployment date is not inferred.

- Session end: HITZ Site health CRITICAL was an empty Files registry (0/0/0) with masters still on disk; Apply re-registered 121 audio / 180 visual / 8 sfx and rebuilt streams. Player “Operator:” rebuild hint confirmed admin/developer only. Handoff updated; published app remains **v0.8.98 build 597**.

## 2026-10-13T14:55 (offset unknown) — v0.8.98 build 597 — Historical changes

Version evidence: recording commit `edced28874f7`; deployment date is not inferred.

- HITZ large audio 504 still on build 595: defer **all** post-assemble work off the final chunk (master move, tags, playlist-scan, delivery). Final request only appends the last 2 MB and spawns `run-audio-upload-finalize.php`. Background delivery alone was not enough — ~140 MB rewrite from `data/upload_tmp` still exceeded the proxy.

## 2026-10-13T14:52 (offset unknown) — v0.8.98 build 598 — Historical changes

Version evidence: recording commit `ce92fc9b241d`; deployment date is not inferred.

- Session end: published **v0.8.98 build 597** (`v0.8.98-build-597`) — deferred audio finalize off final chunk. Handoff cleaned for HITZ re-test.

## 2026-10-13T14:45 (offset unknown) — v0.8.98 build 596 — Historical changes

Version evidence: recording commit `371ff6f7bad8`; deployment date is not inferred.

- Session end: published **v0.8.98 build 595** (`v0.8.98-build-595`) — large audio upload background delivery. Handoff cleaned for HITZ validate after Site update.

## 2026-10-13T14:40 (offset unknown) — v0.8.98 build 595 — Historical changes

Version evidence: recording commit `4ea0bac1abab`; deployment date is not inferred.

- Large audio uploads no longer 504 on finishing: player-ready prep runs in a background job (same pattern as video); same-format masters prefer rename/move over a full copy. HITZ long-form (~140 MB / 60 min) was timing out the final chunk while ffmpeg still ran — the file often landed anyway. Cover extract after delivery. Toast: “We’ll let you know when the track is ready.”

## 2026-10-03T13:25 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `fdf831ee0fbb`; deployment date is not inferred.

- Session end: handoff cleaned for resume at **v0.8.97 build 594** (tree clean). Next: remaining Content surface → Branding preview parity.

## 2026-09-28T16:05 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `51aa44722d69`; deployment date is not inferred.

- Checkpoint **v0.8.97 build 594** published (`v0.8.97-build-594`): Content navigator polish, date-sorted campaigns/playlists, Pages prose row + picture-body panel.

## 2026-09-28T14:20 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `a424355f3452`; deployment date is not inferred.

- Pages: `.page-picture-body` uses Content panel fill for readability; Text/List/Quote/etc. wrap in `.page-prose-row` (full flex row) so measured prose cannot leave a gap for picture tiles to sit beside it on wide desktops.

## 2026-09-28T13:55 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `a424355f3452`; deployment date is not inferred.

- Campaign and playlist lists sort by date newest-first (campaign `release_date`, playlist `publish_date`; title tie-break) — player strip/selector, Catalogue/Playlist pools, Files campaign filters. Was A–Z by title.

## 2026-09-28T11:40 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `a424355f3452`; deployment date is not inferred.

- Campaign strip: tighter chip gap; selected size without CSS scale (playlist coverflow bottoms aligned). Catalogue **Chip artwork:** control for `navigator_logo_asset_id` (≈2:1; empty uses brand logo).

## 2026-09-28T11:30 (offset unknown) — v0.8.97 build 594 — Historical changes

Version evidence: recording commit `a424355f3452`; deployment date is not inferred.

- Campaign navigator Content pass: hide Content header logo when ≥2 campaigns; opaque chips with larger selected (no dimming); scroll current chip into view; campaign `navigator_logo_asset_id` stored + catalog resolve (brand logo fallback); Catalogue chip picker still open. Policy re-locked in PLATFORM-MODEL.

## 2026-09-27T23:00 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `76af60e2172d`; deployment date is not inferred.

- Checkpoint **v0.8.97 build 593** published (`v0.8.97-build-593`): player chrome (4:1 transport, analyzer On|Off, featured `ft.`, Key decode) + cast forward-compat notes.

## 2026-09-27T22:55 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Cast forward-compat notes locked in [DELIVERY-ARCHITECTURE.md](DELIVERY-ARCHITECTURE.md): `#mediaplayer` = sender; separate display receiver later; **speakers-only** is first-class (no custom CAF required); now-playing contract + delivery URLs only.

## 2026-09-27T22:50 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player faux analyzer fills the whole transport box; Branding → Player → Controls gains **Analyzer:** On|Off (`player.analyzer`, default on). Live preview shows static bars when on.

## 2026-09-27T22:40 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player/playlist show **Featured artist** as `Artist ft. Featured` (Show artist On). Live overlay from registry on playlist fetch; remix artist still storage-only.

## 2026-09-27T22:30 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player transport lock restored to **4:1** (10:2 was unnecessary once `min-height: fit-content` was removed). Files Key field: decode Mixed In Key base64 JSON in Vorbis `KEY` (e.g. `{"key":"3A","source":"mixedinkey",…}`) so the editor shows `3A` instead of `eyJrZ…`.

## 2026-09-27T22:25 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player transport lock **10:2** (was 4:1; `min-height: fit-content` had ignored the ratio). Compact chrome + title/version on one headline row so narrow screens actually get the shorter box.

## 2026-09-27T22:15 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player chrome polish: user-status bar no vertical padding; transport lock **4:1** (was 2:1); larger Repeat-one “1”; Title > Version > Artist hierarchy (version no longer matches title size).

## 2026-09-27T22:00 (offset unknown) — v0.8.97 build 593 — Historical changes

Version evidence: recording commit `a4edd06d0226`; deployment date is not inferred.

- Player chrome: user area at top of `#mediaplayer` (solid bar, no border) with admin/debug + dummy account link; Full cover fills stacked rail; full-width 2:1 transport with brand-coloured SVG controls (repeat none|all|one; Chromecast stub); Beggars banquet ad-space constraints documented (no layout change).

## 2026-09-27T21:25 (offset unknown) — v0.8.97 build 592 — Historical changes

Version evidence: recording commit `0d16b0dea58b`; deployment date is not inferred.

- Handoff: Branding Live preview remirror waits until public Player (`#mediaplayer`) and Content are fixed; Shell user atmosphere + login logo bleed already checkpointed.

## 2026-09-27T20:30 (offset unknown) — v0.8.97 build 592 — Historical changes

Version evidence: recording commit `0d16b0dea58b`; deployment date is not inferred.

- Branding preview parity (Shell first): rename Common → Shell; Live preview Shell mode uses real `/play` classes via `play-preview-shell.js` (stage + `#bg-video` + `.content-logo` + scrim). Player/Content still on legacy theme-preview chrome.

## 2026-09-27T20:20 (offset unknown) — v0.8.97 build 592 — Historical changes

Version evidence: recording commit `0d16b0dea58b`; deployment date is not inferred.

- Dashboard Site update: localhost no longer shows the false “hosting setup” warning — UI checks skipped_on_localhost first, and copy says local development skips GitHub checks.

## 2026-09-26T22:44 (offset unknown) — v0.8.97 build 592 — Historical changes

Version evidence: recording commit `0d16b0dea58b`; deployment date is not inferred.

- Fleet: Spandexual Tension validated on v0.8.97 build 591 — Site update → Quick check OK (vendor stamp/repair no longer exit 139).

## 2026-09-26T15:10 (offset unknown) — v0.8.97 build 591 — Historical changes

Version evidence: recording commit `7f8c85a6d1c3`; deployment date is not inferred.

- Site health vendor repair must not SIGSEGV the job (exit 139): probe/repair Pillow in a child process; if packages already import, only stamp `.bandpromo-python-tag` — never reinstall. Fixes Spandexual cp36 crash right after “Repairing scripts/vendor…”.

## 2026-09-26T15:00 (offset unknown) — v0.8.97 build 590 — Historical changes

Version evidence: recording commit `e7040e5284d0`; deployment date is not inferred.

- Catch Python upgrades vs stale `scripts/vendor`: stamp `.bandpromo-python-tag`, probe real `Image`/xxhash imports, auto-repair on Site health start, and surface ABI mismatch in Environment + triage. Environment resolves Python/ffmpeg the same way Site health does (Windows `where`, not Unix-only `command -v`). Strict offline wheel extract so old Pillow stubs cannot overwrite a matching ABI install.

## 2026-09-26T14:55 (offset unknown) — v0.8.97 build 590 — Historical changes

Version evidence: recording commit `e7040e5284d0`; deployment date is not inferred.

- Local Site health artwork: fail-fast when Pillow cannot load `Image` (stop 137 silent visual skips). Vendor bootstrap now probes `from PIL import Image` + xxhash native hasher — bare `import PIL` was masking broken cp314 stubs without `_imaging`.

## 2026-09-26T14:40 (offset unknown) — v0.8.97 build 589 — Historical changes

Version evidence: recording commit `3b16d36669db`; deployment date is not inferred.

- Audio delivery no longer dies when Pillow is missing: soft-import Pillow in `optimizeMedia.py` (MP3 prep only needs ffmpeg/mutagen). Light tasks prepend `scripts/vendor` to `PYTHONPATH`. Operator copy points at Site health / Site update bootstrap — never `pip install`. Fixes playlist-save toast on hosts with incomplete vendor (e.g. Spandexual Tension).

## 2026-09-26T13:55 (offset unknown) — v0.8.97 build 589 — Historical changes

Version evidence: recording commit `3b16d36669db`; deployment date is not inferred.

- Fix post-upload audio delivery crash: `audioSourceDelivery.py` / `playlistAudioDelivery.py` still called removed `optimizeMedia.IMG_OPT_DIR` (legacy `media/img/optimal`). Drop that mkdir and the dual-write cover path — covers stay on Visual registry via `extract_upload_covers.py`.

## 2026-09-23T17:50 (offset unknown) — v0.8.97 build 589 — Historical changes

Version evidence: recording commit `3b16d36669db`; deployment date is not inferred.

- PCF round-trip smoke validated on bandpromo.site (v0.8.96 build 588): Twisted Chronicles import — toasts, Open Status, Site health Treat delivery build OK.

## 2026-09-23T13:25 (offset unknown) — v0.8.96 build 588 — Historical changes

Version evidence: recording commit `4ceae28e4dd0`; deployment date is not inferred.

- PCF/PBF import UX: clearer “Upload complete. Import started…” copy; lifecycle toasts (upload/import/delivery); CLI import worker so Backup tab is not required; Site health Treat logs each stream/artwork/video encode so Activity does not look stuck.

## 2026-09-23T13:05 (offset unknown) — v0.8.96 build 587 — Historical changes

Version evidence: recording commit `cc45f6d18591`; deployment date is not inferred.

- Published v0.8.96 build 586 (PCF/PBF import → Site health Treat + Jobs Open Status). Handoff: re-smoke Twisted Chronicles import on bandpromo.site after Site update.

## 2026-09-23T11:35 (offset unknown) — v0.8.96 build 586 — Historical changes

Version evidence: recording commit `7bdfbfcca072`; deployment date is not inferred.

- PCF/PBF import auto-starts Site health Treat (delivery-focused; skips Review-only destructive work). Jobs show an Open Status link. Replaces mislabelled legacy build.py “Check started” copy.

## 2026-09-23T11:10 (offset unknown) — v0.8.96 build 586 — Historical changes

Version evidence: recording commit `7bdfbfcca072`; deployment date is not inferred.

- Disposable intake fleet validation passed (Site update → Quick check → Review/Apply janitor → Storage discard; HITZ leftovers reclaimed). Handoff closed; awaiting next v0.8 focus.

## 2026-09-22T23:05 (offset unknown) — v0.8.95 build 585 — Historical changes

Version evidence: recording commit `e6c59fc875e8`; deployment date is not inferred.

- Disposable intake docs + stale temp cleanup: MEDIA-HANDLING / PLATFORM-MODEL describe master + delivery with ephemeral `temp/media-intake/` (not a durable original tier). Site health janitor probes `temp/media-intake` files older than 24h (`stale_intake_temp`).

## 2026-09-22T22:55 (offset unknown) — v0.8.95 build 585 — Historical changes

Version evidence: recording commit `e6c59fc875e8`; deployment date is not inferred.

- Phase 3 disposable intake (HITZ leftovers): Status → Storage reclaim includes unregistered orphan files under `media/*/original/` and legacy intake dirs (not only linked originals with a master). Discard API accepts orphan paths. Site health janitor no longer ignores `original/` forever — leftover intake + stray `.zip` under `media/` are Review → Apply candidates (`leftover_original` / `stray_zip`); icons and masters stay safe. Publish/autofix stop minting masters from durable leftover originals (link-only when a unique empty master exists; unmatched leftovers stay for Storage/janitor). Operator copy: leftover intake and junk, not an archive you might want.

## 2026-09-22T22:50 (offset unknown) — v0.8.95 build 585 — Historical changes

Version evidence: recording commit `e6c59fc875e8`; deployment date is not inferred.

- Disposable intake Phase 1–2: new uploads stage under `temp/media-intake/{audio|visual|sfx}/` with unique basenames; registry keeps the human filename; materialize discards temp + durable leftovers once a master exists (`biblioteca/media-intake-helpers.php`).

## 2026-09-22T21:50 (offset unknown) — v0.8.95 build 584 — Historical changes

Version evidence: recording commit `de16351a396a`; deployment date is not inferred.

- Wave 1 + stale audit: visual working path is master-only (PHP + Python); stop inventing `original_filename` from masters on register/normalize/Treat; download refuses non-master variants; visual registry backfill and Publish intake check scan unified `visual/original` only; drop unused legacy dir constants in `optimizeMedia.py`; delete unreferenced `backfillWavAudioToFlac.py`; admin picker path infer drops legacy img/photo/video arms.

## 2026-09-22T21:40 (offset unknown) — v0.8.95 build 584 — Historical changes

Version evidence: recording commit `de16351a396a`; deployment date is not inferred.

- Wave 3 legacy-fallback cut: Files index is master-only (no original/legacy orphan pool rows). `bandpromo_media_files_index_resolve_source` / rebuild list registry masters only; uncatalogued intake stays Apply/Publish. `bandpromo_media_target_dir` stays intake for upload/materialize; list/download report master listing dirs. Legacy orphan dir helper kept for Storage/Site health janitor, not Files rows.

## 2026-09-22T21:35 (offset unknown) — v0.8.95 build 584 — Historical changes

Version evidence: recording commit `de16351a396a`; deployment date is not inferred.

- Wave 2 legacy-fallback cut: product cover/share/path resolve uses master + delivery + registry only; drop invent of visual/original and legacy img/photo/video/special probes. Embedded-cover intake writes and Storage discard unchanged.

## 2026-09-22T21:20 (offset unknown) — v0.8.95 build 583 — Historical changes

Version evidence: recording commit `7c8cccbfeb4b`; deployment date is not inferred.

- Files drops the Original|Master list toggle and any operator path to archival uploads: pools, pickers, and previews resolve masters only; dead toggle JS/CSS removed. Originals stay disposable intake reclaimable from Status → Storage.

## 2026-09-22T21:15 (offset unknown) — v0.8.95 build 583 — Historical changes

Version evidence: recording commit `7c8cccbfeb4b`; deployment date is not inferred.

- Files downloads are masters-only: drop Download original everywhere (Audio / Visual / SFX pool, editors, bulk). `download-media.php` streams enriched masters for all families; archival uploads stay intake-only for master creation/heal.

## 2026-09-22T20:35 (offset unknown) — v0.8.95 build 582 — Historical changes

Version evidence: recording commit `b24719f04fe8`; deployment date is not inferred.

- Status → Storage: stop Chart.js auto-skipping media-tier bar labels (Visual/SFX were vanishing in short charts); size the bar area by row count and keep a minimum bar length.

## 2026-09-22T20:15 (offset unknown) — v0.8.95 build 581 — Historical changes

Version evidence: recording commit `dc2d218a91e4`; deployment date is not inferred.

- Status → Storage: load Chart.js on the Status tab (was Analytics-only), so host/install/reclaim gauges actually render; legend rows keep a swatch column so Total aligns.

## 2026-09-22T20:10 (offset unknown) — v0.8.95 build 581 — Historical changes

Version evidence: recording commit `dc2d218a91e4`; deployment date is not inferred.

- Status → Storage: Chart.js gauges and charts for host free space, install mix, media tiers, and reclaimable archival uploads (legends keep the exact sizes).

## 2026-09-22T20:05 (offset unknown) — v0.8.95 build 581 — Historical changes

Version evidence: recording commit `dc2d218a91e4`; deployment date is not inferred.

- Session VERSION bump is opt-in: `session-start.ps1` no longer increments the session number by default (agents resume without bumping). Pass `-BumpSession` only when the operator explicitly starts a session (`/bandpromo-session-start`).

## 2026-09-22T19:55 (offset unknown) — v0.8.95 build 580 — Historical changes

Version evidence: recording commit `a1d2f6ca7b65`; deployment date is not inferred.

- Status → Storage: disk use + reclaimable archival originals live under System → Status (peer tool card to Site health). Discard eligible uploads only from that panel; Files toolbars and Visual/SFX editors no longer offer Discard upload.

## 2026-09-22T16:50 (offset unknown) — v0.8.94 build 579 — Historical changes

Version evidence: recording commit `0e7c3c7797bb`; deployment date is not inferred.

- Storage reclaim + discard archival originals: Site health Check/Treat clears stuck `.bandpromo-*` package folders and older Ready Jobs archives (keeps newest Backup/PCF/PBF each); Files gains Discard archival upload (editor + bulk) when a master exists — originals never auto-deleted.

## 2026-09-22T16:30 (offset unknown) — v0.8.94 build 579 — Historical changes

Version evidence: recording commit `0e7c3c7797bb`; deployment date is not inferred.

- Findings 11–13 + recurring Unused image orphan: makeSocial / Brand seed fallbacks prefer Files → Visual (retire Brand assets copy); page-image picker drops “legacy brand intake” group; track-cover assign accepts `visual/original` and maps legacy `/media/special` to illustrations. Unregistered `bandPromo_*` disk leftovers are demo-owned when demo is hidden (skip Files index orphan re-ingest; stamp demo home on heavy visual backfill).

## 2026-09-22T15:20 (offset unknown) — v0.8.94 build 579 — Historical changes

Version evidence: recording commit `0e7c3c7797bb`; deployment date is not inferred.

- Legacy special intake cleanup (findings 2–9): stop heavy backfill re-stamping unified originals as `special`; brand-library eligibility and upload stamps require shell roles; `special` Files index is shell-role only; Python Site health heals misfiled special before rebuild; campaign poster bases prefer `visual/`; inventory theme_assets counts shell roles; operator-upload probe includes video.

## 2026-09-22T15:05 (offset unknown) — v0.8.94 build 579 — Historical changes

Version evidence: recording commit `0e7c3c7797bb`; deployment date is not inferred.

- Demo hide is ownership-only: Files omit media owned by the demo campaign (catalogue home) or the demo brand (stamp / library / slots). Removed Base-reference shell keep-visible, special/SFX shell heuristics, and related warnings.

## 2026-09-22T13:20 (offset unknown) — v0.8.94 build 579 — Historical changes

Version evidence: recording commit `0e7c3c7797bb`; deployment date is not inferred.

- Demo hide no longer treats every `intake_bucket=special` visual as unused brand shell (that hid Retroscopy/Spandexual covers from Files → Visual). Heal misfiled special stamps to `img`/`video` (brand-shell roles stay special) on Files index rebuild and catalogue Repair.

## 2026-09-21T23:50 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `65bd73e523e7`; deployment date is not inferred.

- Published **v0.8.93 build 578** (`v0.8.93-build-578`): From brand slot clear + membership-only From brand + In brand chip; video remux/UTF-8 prep; sticky playlist-scan Notifications heal.

## 2026-09-21T23:45 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Notifications: sticky “Saved changes are not live yet / Check the playlist order” after import no longer survives forever — opening the bell (full refresh) or starting Site health Check/Treat/Force heals playlist-scan and clears idle auto-delivery leftovers.

## 2026-09-21T23:25 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Publish video stage: ffmpeg capture on Windows no longer dies on UTF-8 stderr (`charmap` / emoji titles). “MP4 remux” in the log means delivery conversion of a catalogue video master, not a mystery file outside Files.

## 2026-09-21T23:10 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Video upload prep: MKV master remux no longer maps data/timecode tracks (`-map 0` → video + optional audio). Camera MP4/MOV uploads were registering, then failing forever with `source_video_master_not_found`. Delivery spawn also heals masters before encoding.

## 2026-09-21T22:45 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Files → From brand: dropdown lists only brands the selection is actually in (plus “Every brand in this selection” when more than one); disabled when nothing is in a brand. Pool Status gains an In brand chip for library members.

## 2026-09-21T22:35 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Files → From brand: removing a file from a brand library also clears shell slots on that brand (logo / poster / backgrounds / welcome audio). Amber confirm when the pool already shows slotted files; toast lists cleared slots. Same clear on Delete-with-detach via the shared library helper.

## 2026-09-21T22:25 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Files → Visual upload: Campaign selector is now sent with the upload (was audio-only), so chosen catalogue home sticks instead of leaving new visuals as orphans.

## 2026-09-21T22:20 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Video/audio background prep: toast when ready or failed instead of stuffing running/done cards into Notifications. Auto delivery tasks no longer inflate the “Saved changes are not live yet” nag; failed prep still offers Stop retrying there.

## 2026-09-21T22:15 (offset unknown) — v0.8.93 build 578 — Historical changes

Version evidence: recording commit `8070f0d375ec`; deployment date is not inferred.

- Files upload toast: after a successful video upload, show a short success note (prep continues in Notifications) instead of a sticky warning that lists every pending Site health task.

## 2026-09-21T22:00 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Catalogue Live preview: campaign artwork no longer bleeds onto other campaigns when switching rows. Pending cover matched every `card.jpg` basename; now resets per campaign and matches by asset id / full path only (same fix for playlist covers).

## 2026-09-21T19:50 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Files → Visual Assign: uncatalogued orphans (no `asset_id`, e.g. leftover originals with no dimensions) can be assigned — Assign registers them first, then sets catalogue home. Toast no longer says “Select one or more visuals first” when a row is already selected.

## 2026-09-21T19:30 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Admin accent deepened again: `#5b8fbf` → `#3a6a94` (hover `#2f5780`); help wash opacity nudged up so the quieter bar still reads.

## 2026-09-21T19:00 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Admin accent softened for dark mode: `#60a5fa` → muted steel `#5b8fbf` (hover `#4a7aaa`); help washes retuned via `--accent-rgb`.

## 2026-09-21T18:55 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Admin palette: `--accent` / `--primary` coral → info blue `#60a5fa` (hover `#3b82f6`); help panel and washes use `:root` tokens (`--accent-rgb`, `--admin-help-*`) instead of hardcoded rgba.

## 2026-09-21T18:40 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Admin help chrome unified to Files → Audio → Pool canon: every tab uses coral sub-tabs + ⓘ + blue-tint `.admin-help-box` with a tip `<ul>`; removed Dashboard amber and System Status slate exceptions. ADMIN-UI documents the locked pattern.

## 2026-09-21T18:25 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Dashboard help: match Files/Content — ⓘ alone on the sub-tab bar (no “Click here…” hint wrap); help body uses the shared `.admin-help-box` list pattern.

## 2026-09-21T18:20 (offset unknown) — v0.8.88 build 577 — Historical changes

Version evidence: recording commit `de516a526727`; deployment date is not inferred.

- Dashboard: Site update strip above demo campaign card; compactness onto 0/4/8; Hide demo / Install update / Site health CTAs use solid green (not coral); quick-action hover uses Available green.

## 2026-09-21T16:20 (offset unknown) — v0.8.86 build 576 — Historical changes

Version evidence: recording commit `4a70481876fc`; deployment date is not inferred.

- Docs: lock session admin UI lessons in ADMIN-UI / AGENTS / FEATURES — opaque sticky + page-builder stack; flat field grids; modal single-scroller autosize; Markdown hints trail labels; confirm z-index above Files editors; media picker `campaign` param; Audio quiet head + Featured/Remix / Show artist notes.

## 2026-09-21T16:10 (offset unknown) — v0.8.86 build 575 — Historical changes

Version evidence: recording commit `c5e12bf68964`; deployment date is not inferred.

- Audio track editor: Lyrics|Notes textarea autosizes to content (same as blurb) so the modal is the only scroller.

## 2026-09-21T16:00 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor Details: Artist|Featured|Remix → Title|Version → Genre|BPM|Key → Release date; blurb autosizes; Markdown hints trail the blurb label and Lyrics|Notes toggler. Key allows up to 4 characters.

## 2026-09-21T15:55 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor: **Featured artist** and **Remix artist** under Artist; Release date moves under BPM. Registry + master tags (Vorbis `FEATUREDARTIST` / `REMIXER`, ID3 `TXXX:FEATURED ARTIST` / `TPE4`).

## 2026-09-21T15:45 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Player playlist list: one-line headline `Title [Version] Artist` (artist only when Show artist is on); version no longer wraps to its own line.

## 2026-09-21T15:40 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Playlists: **Show artist:** Show|Hide on Base info (default Show). Player now-playing and playlist list honour `show_artist` so single-artist packages need not repeat the name on every track.

## 2026-09-21T15:25 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Pages editor: sticky add-block head sits under Content sub-tabs + breadcrumb (was `top: 0`, overlapping coral); rich-text bars stay with their block. Media picker campaign filter actually applies (`campaign` param was sent as ignored `release`).

## 2026-09-21T15:10 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Admin sticky chrome: lock opaque `--admin-sticky-chrome-bg` (`#0f172a`) on every sticky toolbar/header over scrolling content (Files pool, Content/Status breadcrumb heads, page-builder sticky heads, richtext toolbar); keep translucent `--admin-slate-wash` for in-flow column headers only.

## 2026-09-21T15:00 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Files pool sticky toolbar: opaque `#0f172a` background (was translucent slate wash) so list rows no longer show through filters/actions.

## 2026-09-21T14:50 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor: keep footer Save solid green (not amber); quiet head — no “Saving…” / “Saved” / “Unsaved changes” in the crumb (errors only).

## 2026-09-21T14:45 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor: dirty state via amber Save (no “Unsaved changes” crumb text); `#adminConfirmModal` z-index above Files editors so Abort discard confirms are not buried.

## 2026-09-21T14:40 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor: File facts as chips (hover titles) instead of labelled rows; Still cover stacked above Living cover at a larger size.

## 2026-09-21T14:30 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Audio track editor: Visual-style File \| Details grouping (static facts vs editable tags); identity then music field order; colon labels; footer Download → Delete → Abort → Save. Compound Artist · Title crumb stays read-only (accepted exception).

## 2026-09-21T14:10 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Content compactness pass: shared chrome onto 0/4/8 — `.split-editor` gap 18→8; section body pad 12/16→8; field stacks / inline rows →8; chip/view heads →8; campaign preview blocks →8; Branding form/grids/shell slots →8; gallery picker toolbar margin 10→8. ISO date icon clearance unchanged.

## 2026-09-21T14:00 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Catalogue section chips: stop wrapping inside the locked 48px column header (was overlapping Base info). Split headers use 8px padding (was 10/14); chip padding 4×8; subnav nowrap with thin horizontal scroll if the column is still too narrow.

## 2026-09-21T13:55 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Content chrome tidy: Branding/Playlists drop the duplicate ✓ Base brand / ✓ Default playlist action when the status chip already says Base/Default (★ Set as… only when actionable); Catalogue/Playlists pool right column renamed Live preview; Galleries edit left column gets the standard 48px slate header.

## 2026-09-21T13:40 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Content pools: undeletable / locked / required / protected rows show a disabled 🔒 in the Delete slot (Catalogue, Playlists, Galleries, Pages, Branding) via shared `protectedButton()`.

## 2026-09-21T13:35 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Branding pool: locked/base rows show a disabled 🔒 in the Delete slot so action columns stay aligned.

## 2026-09-21T13:30 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Content split editors follow Pages canon: title on crumb tail; Catalogue/Branding chips in left column header; pool title Available content; Available muted green for pool tools + Create/Browse/Change-media; Branding + Add brand duplicates the base brand; nested content-pool headers stay 48px.

## 2026-09-21T13:15 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Page builder block actions (↑ ↓ 🗑️) use Available muted green (`.media-action-good`); disabled stays grey.

## 2026-09-21T13:10 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Page builder block actions (↑ ↓ 🗑️) are equal 28×28 icon buttons.

## 2026-09-21T12:30 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- `.content-editor-card-head` locked to 33px everywhere (Pool no longer collapses when ← Back / Save are hidden). ADMIN-UI + cursor rule registered.

## 2026-09-21T12:20 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Pages (and split Live preview): column headers share the slate panel wash (drop sticky Live preview override that read grey over preview HTML); Content crumbs are `📄 Content > {Section} > Pool|Editor`; Pages title sits on the crumb tail with Base info|Page builder in the left column header; page-builder add-block buttons use Available muted green.

## 2026-09-21T09:05 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Breadcrumb helper is path-based with presets (`page`, `files_pool`, `content_section`, `system`). All admin page crumbs, Status, and Files modals render through it; legacy emoji/label options still normalise.

## 2026-09-21T08:55 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- System crumbs include the main tab (`🛠️ System > Environment|Audit|Backup|Status…`). Breadcrumb heads share 16px / 600 / line-height 1.35 / min-height 30px.

## 2026-09-21T08:45 (offset unknown) — v0.8.86 build 574 — Historical changes

Version evidence: recording commit `85fa3cb274f8`; deployment date is not inferred.

- Breadcrumbs on remaining admin page views (Dashboard, Analytics, Users, Settings, System Audit/Backup/Environment, Documentation). Helper accepts `current => false` for single-level roots; ADMIN-UI table updated.

## 2026-09-20T23:50 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Registered canonical admin date look (Captured exemplar): left calendar, padding clearance, compact ISO width. Shared `.date-input-shell` styles, ADMIN-UI, and `.cursor/rules/iso-date-fields.mdc`.

## 2026-09-20T22:00 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Files → Visual / SFX: title moves to the breadcrumb tail; Captured uses the shared ISO date picker; Done is green beside Delete. ADMIN-UI: leave vocabulary (Done vs Close vs Save vs Back), date-field contract, and modal colour rules clarified.

## 2026-09-20T21:50 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Files → Visual / SFX drilldown: save only when dirty (drop “Close to save”); aspect-aware preview for portrait/square/landscape; File chips vs Details form vs Links.

## 2026-09-20T21:35 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Files → Visual / SFX drilldown: breadcrumb + inline title; chips replace Type/Usage/Alpha/Delivery duals; Keywords/Captured inline; Done grey beside Delete.

## 2026-09-20T21:25 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Content split-editor: drop nested sticky on Available/Active titles (list rows were sliding under headers); reuse `rgba(15, 23, 42, 0.55)` on Content breadcrumb, Files pool sticky chrome, and Files modal headers.

## 2026-09-20T21:00 (offset unknown) — v0.8.83 build 573 — Historical changes

Version evidence: recording commit `c3f2d5c75f51`; deployment date is not inferred.

- Files → Visual / SFX drilldown: align with Audio track editor (header title + status, save-on-close Done/✕, Abort, grey Download, ≤8px chrome).

## 2026-09-20T20:55 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files pool headers: overlay the two-line summary on the actions track so List sort columns stay aligned with row cells.

## 2026-09-20T20:50 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files pool summary: stack count and size on two lines (`122 files` / `702.2 MB total`) so sort labels keep their width.

## 2026-09-20T20:45 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files pool summary: keep right-flush on the sort row, but outside the column grid (`.media-pool-headers-bar`) so Title/Catalogue/Dimensions no longer truncate.

## 2026-09-20T20:40 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files pools: move “(n files, x MB total)” onto the sort/header row, right-flush (sticky with column headers); drop the footer summary strip.

## 2026-09-20T20:35 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files → Visual / Sound effects toolbars: stack as two left-aligned rows (View/Filter then Actions) — drop right-flush actions when the chrome always wraps.

## 2026-09-20T20:30 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files toolbars: add **Actions:** label before the action button clusters (Audio / Visual / Sound effects), matching View:/Filter: chrome.

## 2026-09-20T20:25 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files → Visual toolbar: add inline **View:** / **Filter:** cluster labels (house `Label:` chrome).

## 2026-09-20T20:20 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files → Visual toolbar: view mode (Grid/List · S/M/L) before filters (type · campaign · brand · search).

## 2026-09-20T20:15 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files icons: Assign/Remove use Catalogue 💿; brand actions use Branding 🎨; gallery uses 🖼️; playlist uses 🎵. Visual tab 🎞️ (frees 🎨 for Branding). Drop IMAGE/VIDEO thumb pills — videos show a ▶ overlay that hides on hover.

## 2026-09-20T20:05 (offset unknown) — v0.8.81 build 572 — Historical changes

Version evidence: recording commit `cbbe7d077390`; deployment date is not inferred.

- Files toolbars: group actions (Upload · catalogue · brand · gallery · Download/Delete) with hairline separators; drop the permanent “no undo” banner — Delete / Remove home already confirm; membership flows use a picker. Download is neutral (not green) beside Delete.

## 2026-09-20T19:50 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- ADMIN-UI preference: Content editors use **breadcrumb + inline entity title** (`.content-editor-name-input` in the left edit header). Canonical name is not a static `h3` or only a Title field in Base info; Files modals should prefer an editable header title when aligned. Cursor rule + AGENTS updated.

## 2026-09-20T19:45 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- ADMIN-UI compactness: layout padding locked to **0 / 4 / 8px max** (prefer none when a border already separates); gaps same cap; 12–24px insets are debt to clear opportunistically. Control hit-target padding may exceed 8px horizontally only.

## 2026-09-20T19:40 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- ADMIN-UI policy lock: same-factory editor chrome (save/status top-right); Close/Done = save-on-close preferred; **Abort** (modals) / **Discard** (leave modal) required on every mutating editor; coral caution vs danger red (prefer amber Save / green Saved / grey secondary). Visual/SFX drilldown listed as out of compliance pending align with track editor.

## 2026-09-20T19:25 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Files Delete: confirming Delete now clears Brand library memberships automatically (same as playlist/gallery detach). Shell slots still need Content → Branding first. Unused + library-only files no longer send operators through From brand first.

## 2026-09-20T19:20 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Brand library management: **From brand** is always on the Visual / Sound effects toolbar (no brand filter required) and opens a brand picker like **Use in brand**. Delete blocker copy points operators there; Brand library reference lines no longer repeat “Brand library” twice.

## 2026-09-20T19:15 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Theme-era wording cleanup: backup / preflight **Install config** (was “Site settings”); cover/background config refs say Base brand sync (not “theme”); page-image picker drops “Brand assets” group label.

## 2026-09-20T19:10 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Delete / In use labels: rename leftover “Site settings” for web-config shell media to **Site chrome (Base brand sync)** — backgrounds are edited under Content → Branding, not Settings (Theme was retired).

## 2026-09-20T19:05 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Files delete confirm: stop double-counting brand slots scanned via master + original names; list lines show the slot (e.g. Living background — Site settings) instead of repeating the filename and looking like duplicates.

## 2026-09-20T18:50 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Video rebuild failures: Activity now includes the real ffmpeg detail (remux / re-encode stderr snippet), not only a generic “could not remux” line. Modal and The bad use the same reason text.

## 2026-09-20T16:25 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Site health Diagnosis: when Force/Treat fails to rebuild a video but an older stream still looks Ready, keep a sticky finding in The bad (Review → Apply) instead of claiming all clear. Activity failures also merge into Diagnosis for the current log.

## 2026-09-20T13:55 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Site health Force checklist: split “Rebuild streams and artwork” into **Rebuild streams** then **Rebuild artwork** (new HEALTH_PHASE tokens treat:streams / treat:artwork).

## 2026-09-20T13:50 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Site health In progress checklist: ignore the previous run’s Activity until the log is truncated for the new job (was flashing all-green, then empty, then real ticks).

## 2026-09-20T13:45 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Site health: show Activity while a check or rebuild is running (checklist stays the progress UI; Activity carries the live detail). Still hidden on Status landing and the Action hub.

## 2026-09-20T13:40 (offset unknown) — v0.8.81 build 571 — Historical changes

Version evidence: recording commit `bafbb9fa824a`; deployment date is not inferred.

- Site health Action vs Diagnosis: Status/Action hub stay quiet (no Good/Bad/Ugly). While Quick/Full/Force/Treat runs, Action shows a HEALTH_PHASE checklist + Stop. Finished checks open Diagnosis for Good/Bad/Ugly and Review; Activity is visible on running / Diagnosis / Proposed treatment / Treatment result.

## 2026-09-20T12:40 (offset unknown) — v0.8.80 build 569 — Historical changes

Version evidence: recording commit `0ac6a835ab2c`; deployment date is not inferred.

- Site health problem dialog: green **Open Activity** (lists failed filenames + next step); announce once per job so it does not follow you to Files; dismiss on tab navigation. Visual references: stop “Living background: … — Living background” / “(theme)” spam. Heart in titles is not the delivery failure cause.

## 2026-09-20T12:15 (offset unknown) — v0.8.80 build 568 — Historical changes

Version evidence: recording commit `609ec579c01b`; deployment date is not inferred.

- Site health video delivery: Activity now names each failed video, why the player stream failed, and the follow-up (Files → Visual, then Check → Review → Apply or Force again).

## 2026-09-20T12:10 (offset unknown) — v0.8.80 build 567 — Historical changes

Version evidence: recording commit `82a0a4112967`; deployment date is not inferred.

- Site health: replace “exited with code N” acknowledge with plain language when a rebuild step fails (e.g. Force video); developer sees exit code as an extra line. Partial delivery failure no longer leaves a Healthy badge while the dialog complains.

## 2026-09-20T12:00 (offset unknown) — v0.8.80 build 566 — Historical changes

Version evidence: recording commit `148ec54c31b8`; deployment date is not inferred.

- Site health: hide Good/Bad/Ugly while a check is running; show a short working notice until the job finishes (results were looking finished mid-Full check).

## 2026-09-20T11:55 (offset unknown) — v0.8.80 build 565 — Historical changes

Version evidence: recording commit `4b68f0d0490f`; deployment date is not inferred.

- Fix `.btn-sm`: was 16px (larger than base `.btn` 13px); now 12px compact for dense toolbars / hub resume.

## 2026-09-20T11:50 (offset unknown) — v0.8.80 build 564 — Historical changes

Version evidence: recording commit `d484fb7ab71b`; deployment date is not inferred.

- Status layout audit: Proposed treatment Include checkboxes → Include: Yes|Skip toggles; System sub-tabs sticky with Status breadcrumb stack; review detail labels use trailing colons.

## 2026-09-20T11:40 (offset unknown) — v0.8.80 build 563 — Historical changes

Version evidence: recording commit `7ce18d6ed8b9`; deployment date is not inferred.

- Status / Site health operator copy audit: plain language across hub, Force confirm, treatment labels, and finding titles/bodies (no fingerprint / deliverables / site chrome in primary UI). Developer role gets short additive notes on hub + Force. Activity log stays detailed.

## 2026-09-20T11:35 (offset unknown) — v0.8.80 build 562 — Historical changes

Version evidence: recording commit `6ac45de816f4`; deployment date is not inferred.

- Operator messaging voice: default copy assumes a non-tech-savvy operator (plain “what will this do?”); developer role may get additive detail when useful. Preference + OPERATOR-MESSAGING / AGENTS updated.

## 2026-09-20T11:32 (offset unknown) — v0.8.80 build 561 — Historical changes

Version evidence: recording commit `f3488140d724`; deployment date is not inferred.

- SESSION-HANDOFF: resume after operator-friendly Force copy (build 560).

## 2026-09-20T11:30 (offset unknown) — v0.8.80 build 560 — Historical changes

Version evidence: recording commit `5d3da297fbd9`; deployment date is not inferred.

- Operator-friendly Force copy: drop “listener rebuild”; confirm and hub text explain a full player-ready rebuild that turns every stone, may take time on large catalogues, and stays blocked on critical findings. Preference registered (local Cursor rule + OPERATOR-MESSAGING voice note).

## 2026-09-20T11:25 (offset unknown) — v0.8.80 build 559 — Historical changes

Version evidence: recording commit `17df5024beea`; deployment date is not inferred.

- Confirmation modals: more space above the button row; shared confirm uses `.modal-actions`. Site health Apply confirm is green (`tone: good`); Force confirm is grey (`tone: quiet`) per the Status ladder — not coral primary.

## 2026-09-20T11:20 (offset unknown) — v0.8.80 build 558 — Historical changes

Version evidence: recording commit `ac921344a048`; deployment date is not inferred.

- Visual delivery: start building the **grid** variant (320px) for image roles; admin Files/picker prefer grid → card → thumb. Run Site health Treat (or image delivery) once so existing assets gain `grid.jpg`.

## 2026-09-20T11:15 (offset unknown) — v0.8.80 build 557 — Historical changes

Version evidence: recording commit `7be5991d7668`; deployment date is not inferred.

- Files Visual/SFX pool + media picker thumbs prefer delivery **card** (720px) over **thumb** (150px) so Grid/List and retina tiles look sharp; no rebuild required when cards already exist.

## 2026-09-20T11:10 (offset unknown) — v0.8.80 build 556 — Historical changes

Version evidence: recording commit `8bda64877294`; deployment date is not inferred.

- Files → Visual: **S / M / L** thumbnail size works in Grid as well as List (denser / default / roomier tile columns).

## 2026-09-20T11:05 (offset unknown) — v0.8.80 build 555 — Historical changes

Version evidence: recording commit `22e4d42cf54f`; deployment date is not inferred.

- Sticky chrome preference clarified: pin only when scroll would push the bar off the viewport; while still on-screen it stays in normal flow. Drop always-on sticky shadows that made bars look permanently floating. Branding Live preview keeps nested-sticky exemption.

## 2026-09-20T11:00 (offset unknown) — v0.8.80 build 554 — Historical changes

Version evidence: recording commit `1bc9b2e7cf32`; deployment date is not inferred.

- Branding Live preview: global sticky split-header rule no longer sticks the preview title inside the already-sticky preview column (cover was painting over “Live preview”). Preview column top/height clear the sticky Content sub-tabs + breadcrumb. FEATURES / MEDIA-HANDLING note Brand assets tab retired (Use in brand on Visual+SFX).

## 2026-09-20T10:35 (offset unknown) — v0.8.79 build 552 — Historical changes

Version evidence: recording commit `cea13680eadb`; deployment date is not inferred.

- Files: Visual **Use in gallery** and Audio **Use in playlist** — select pool rows, pick a gallery/playlist, append (delivery-ready visuals; audio masters via playlist order save). Leftover Brand-assets picker defaults map to Visual.

## 2026-09-20T10:30 (offset unknown) — v0.8.77 build 551 — Historical changes

Version evidence: recording commit `bcb42df7d346`; deployment date is not inferred.

- Files: retire Brand assets tab. Three pools only (Audio | Visual | Sound effects). Visual gains brand-library filter plus **Use in brand** / **From brand**; SFX gets the same actions. Branding shell pickers browse Visual/SFX (not Brand assets). `fpanel=special` redirects to Visual.

## 2026-09-19T14:50 (offset unknown) — v0.8.76 build 550 — Historical changes

Version evidence: recording commit `cea24a7c9166`; deployment date is not inferred.

- PBF download filenames use the brand title (e.g. `bandPromo-brand-HITZ-by-7rym-….pbf`), not the opaque `brd_*` storage id. Jobs already showed the title; the saved file now matches.

## 2026-09-19T14:15 (offset unknown) — v0.8.76 build 549 — Historical changes

Version evidence: recording commit `82929bf1c219`; deployment date is not inferred.

- Branding: after Set as base, refresh the pool so a demoted demo-owned brand disappears (stale row looked like a deletable duplicate and toasted “demo brand”). Clarify that error; show brand id when titles collide; PBF export dropdown does the same.

## 2026-09-19T13:58 (offset unknown) — v0.8.76 build 548 — Historical changes

Version evidence: recording commit `08871e817864`; deployment date is not inferred.

- Backup Jobs toasts: queued copy explains why the Backup tab must stay open (browser poll advances each build slice on shared hosts). Toast when an export becomes Ready to download (or fails) — previously only the queued toast existed.

## 2026-09-19T13:35 (offset unknown) — v0.8.75 build 547 — Historical changes

Version evidence: recording commit `28a7714c0051`; deployment date is not inferred.

- PBF export FAILED with “Invalid or uninitialized Zip object”: packer double-closed ZipArchive after the final flush (PHP 8 Error). Close only while open. Soften download/import copy — one verified save, not “retry until”.

## 2026-09-19T13:30 (offset unknown) — v0.8.75 build 546 — Historical changes

Version evidence: recording commit `46206f26ee8c`; deployment date is not inferred.

- PBF/PCF Jobs download: local HITZ brand export was a valid zip; truncated browser downloads (~55 KB short) caused import zip status 19. Stream archives with an explicit fread loop; modest Jobs downloads now fetch→verify SHA→save; Ready refuses unreadable zips; clearer import hint for truncated files.

## 2026-09-18T23:58 (offset unknown) — v0.8.75 build 545 — Historical changes

Version evidence: recording commit `f2ac638d7ae4`; deployment date is not inferred.

- Site health Manual Apply: CSRF was sent empty because `refreshAdminCsrfToken` lived inside admin.js and was invisible to site-health-admin.js — expose it on `window` and resolve tokens via a shared helper.

## 2026-09-18T23:50 (offset unknown) — v0.8.75 build 544 — Historical changes

Version evidence: recording commit `8790a8b598b5`; deployment date is not inferred.

- Docs: pending Cursor plans audit (Keep Shell preview parity, admin editor remainder, PCF smoke; Drop 18 stale); runtime path contract (`log/`=Activity, `data/jobs/`=JSON, `temp/`=scratch); CODE-LAYOUT Phase 0 outline. No path moves yet.

## 2026-09-18T23:25 (offset unknown) — v0.8.75 build 543 — Historical changes

Version evidence: recording commit `663ed865b39a`; deployment date is not inferred.

- Site health Proposed treatment: amber guidance + grey backup-only note (no duplicate how-to); drop Suggested treatment on Manual choice findings; Apply summary names container kind; harden selected-chip borders.

## 2026-09-18T23:15 (offset unknown) — v0.8.75 build 542 — Historical changes

Version evidence: recording commit `4291c4b87155`; deployment date is not inferred.

- Site health Manual rows: Delete moves into the choice strip as “or Delete”; selected chip keeps a green border (peers muted); Adopt/Set row buttons removed — choose, Include, then Apply like autofix.

## 2026-09-18T22:58 (offset unknown) — v0.8.75 build 541 — Historical changes

Version evidence: recording commit `5250ce1cda09`; deployment date is not inferred.

- Session handoff notes fleet-testing preference: Status / Site health work in this stretch defaults to check-and-publish checkpoints.

## 2026-09-18T22:55 (offset unknown) — v0.8.75 build 540 — Historical changes

Version evidence: recording commit `6f97a3e3f5b3`; deployment date is not inferred.

- Site health Proposed treatment Manual rows: drop amber-in-amber nesting; hide Adopt/Set until a campaign is chosen (green label on the choice only); quieter Delete; status as a muted chip.

## 2026-09-18T22:50 (offset unknown) — v0.8.75 build 539 — Historical changes

Version evidence: recording commit `92d6aa53c656`; deployment date is not inferred.

- Site health post-update auto-start: do not show an error modal when a second Quick check hits “already running”; keep local busy during start so status refresh cannot clear it and race a duplicate start.

## 2026-09-18T19:05 (offset unknown) — v0.8.75 build 538 — Historical changes

Version evidence: recording commit `ab6d187b49ef`; deployment date is not inferred.

- Site health data janitor: Check finds ephemeral leftovers under `data/` (Apply prune), unambiguous container registry fixes (Apply relink), and Manual Adopt/Delete rows for orphan/unowned playlists, galleries, and pages — never auto-guesses a campaign.

## 2026-09-18T18:45 (offset unknown) — v0.8.75 build 538 — Historical changes

Version evidence: recording commit `ab6d187b49ef`; deployment date is not inferred.

- Status multi-campaign orphan clash rows: show visual thumb / audio preview; green **Select catalogue home** until a campaign is chosen; Set stays disabled until then; confirm names the chosen campaign.

## 2026-09-18T18:30 (offset unknown) — v0.8.74 build 537 — Historical changes

Version evidence: recording commit `5fc36c9cdfb6`; deployment date is not inferred.

- Status multi-campaign orphan homes: Proposed treatment shows filename + campaign clash and lets the operator Set catalogue home in place (no Files detour); Site health still never auto-guesses.

## 2026-09-18T18:15 (offset unknown) — v0.8.73 build 536 — Historical changes

Version evidence: recording commit `6a1cbd9ca85f`; deployment date is not inferred.

- Status Site health: Apply treatment and Force full rebuild use `bandpromoConfirm` (in-app modal); error acknowledges no longer call `window.alert`.

## 2026-09-18T17:15 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status badge honesty: on Status / Site health hub, a prior healthy plan shows “Last check healthy” (neutral), not a live green Healthy — strong Healthy only on exam / treatment steps.

## 2026-09-18T17:10 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Site health hub: restore green recommended Quick button after panel placement; drop duplicate titles/meta/long panel copy (help box shortened).

## 2026-09-18T17:05 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Site health hub: Quick / Full / Force buttons sit as each panel’s heading (no duplicate toolbar row on the hub).

## 2026-09-18T17:00 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status stale-plan UI: do not claim “Starting a fresh Quick health check” while Full/Force/Treat is already running; only auto-start Quick from the Status landing (not the Site health hub).

## 2026-09-18T14:40 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status stepped views: default **Status** landing (Site health tool card); **Site health** hub explains Quick / Full / Force before the actions; checks still open the exam. Post–Site update and stale auto-start still jump straight into Quick check.

## 2026-09-18T14:30 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status breadcrumb: clicking Status / Site health no longer re-opens Treatment result after a finished treat (only stay on result while already on that step, or while treat is still running).

## 2026-09-18T14:25 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Treatment result: no premature “finished” while Working; drop grey breadcrumb meta on review/result; summary + remaining findings at the end; green Continue CTA when the job completes.

## 2026-09-18T14:20 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Proposed treatment / Treatment result: hide exam action buttons (Quick / Full / Force); fix flex toolbar ignoring `[hidden]`.

## 2026-09-18T14:15 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Site health: drop forced scrollIntoView on Proposed treatment / Treatment result (panels already replace the exam view in place).

## 2026-09-18T14:10 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Site health views: Proposed treatment hides Good/Bad/Ugly; Treatment result hides the proposal and shows an applied report (Activity stays on every step).

## 2026-09-18T14:00 (offset unknown) — v0.8.73 build 535 — Historical changes

Version evidence: recording commit `92ec6e368442`; deployment date is not inferred.

- Status Site health breadcrumb is stepped: `Status > Site health > Quick check` (mode in the crumb, not grey meta); Review → `… > Proposed treatment`; Apply → `… > Treatment result`. Activity uses a plain heading.

## 2026-09-18T13:45 (offset unknown) — v0.8.72 build 534 — Historical changes

Version evidence: recording commit `d1fb0dc156e1`; deployment date is not inferred.

- Site health orphan_home_stamp: Apply was a no-op because treat called `load_registry()` as a dict (it returns `(registry, status)`). Fixed unpack; new Site update migration `orphan-homes-in-containers-b534` re-heals installs that got the empty b533 marker.

## 2026-09-18T13:35 (offset unknown) — v0.8.72 build 533 — Historical changes

Version evidence: recording commit `6f3e20ddd869`; deployment date is not inferred.

- Demo/PCF catalogue homes: import merge always receives the package campaign id and stamps empty audio/visual `release_id` homes; post-import + Site update migration heal unambiguous orphans used in playlists/galleries/pages (fixes vanilla “11 orphan media” after Site update).

## 2026-09-18T11:30 (offset unknown) — v0.8.72 build 532 — Historical changes

Version evidence: recording commit `9d5e608dba23`; deployment date is not inferred.

- Shared brands + honest Files Brand column: Sound effects Brand follows library membership (not upload stamp); library add/remove syncs stamp; campaigns may reuse one brand without stealing `brand.campaign_id`; Branding picker shows “used by N campaigns”.

## 2026-09-17T23:45 (offset unknown) — v0.8.72 build 532 — Historical changes

Version evidence: recording commit `9d5e608dba23`; deployment date is not inferred.

- Status: never show Healthy / Good·Bad·Ugly from a check older than 1 hour — badge becomes Out of date, summary is replaced, and a fresh Quick health check starts automatically.

## 2026-09-17T23:25 (offset unknown) — v0.8.72 build 532 — Historical changes

Version evidence: recording commit `9d5e608dba23`; deployment date is not inferred.

- Files → Visual Assign: dedicated dialog with current-home summary + named campaign select (no opaque “this campaign”); grid captions show catalogue home; Remove confirm lists homes being cleared.

## 2026-09-17T23:15 (offset unknown) — v0.8.72 build 532 — Historical changes

Version evidence: recording commit `9d5e608dba23`; deployment date is not inferred.

- Campaign membership as source of truth: audio/visual catalogue home (`release_id`) drives Files Catalogue, PCF packing (visuals by home), demo hide, and Site health orphan-in-container heal. Files → Visual gains Assign/Remove + upload Campaign; playlist/gallery/page saves refuse foreign-home picks; Base brand shell remains the demo-hide exception.

## 2026-09-17T21:00 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status breadcrumbs: section root is an underlined nav link (even self-link to Status); preference locked in ADMIN-UI + admin-breadcrumb rule. Helper supports `root_href`.

## 2026-09-17T20:55 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status: remove the Site health job-status line under the buttons (badge + summary + Activity are enough; hard errors still alert).

## 2026-09-17T20:55 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Media janitor: clear Windows read-only attributes before removing empty leftover folders (fixes Access is denied loops on empty legacy dirs like video/poster).

## 2026-09-17T20:50 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status summary: empty The bad / The ugly panels stay neutral (no amber); attention colour only when those panels have findings.

## 2026-09-17T20:45 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status: health checks older than 1 hour are stale — hide Review, prefer a fresh Quick check, and refuse Apply until re-checked.

## 2026-09-17T18:50 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Proposed treatment: findings are selectable (on by default); Apply only runs ticked treatments. Operator copy stays plain-language; item names remain optional detail for tech-savvy operators.

## 2026-09-17T18:40 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Proposed treatment finding panels: **Found this:** (description + paths) then **Suggested treatment:**; janitor copy speaks of leftover files/folders, not only “media”.

## 2026-09-17T18:35 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status Proposed treatment: panel sits under the action row and scrolls into view; assuring copy when Apply can fix everything; expandable finding details; Apply / Not now / Back up first… live under the panel.

## 2026-09-17T18:30 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status toolbar: Review / Apply / Not now sit leftmost (recommended path first); Quick / Full / Force follow.

## 2026-09-17T18:25 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status: drop the amber “Findings ready / Review treatment…” job-status nudge — The bad / The ugly already carry that.

## 2026-09-17T18:20 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status breadcrumb meta: show check mode (Quick / Full / Treatment / …) instead of host fingerprint.

## 2026-09-17T18:15 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Site health Status summary: **The good** (registry masters on disk as ok/total + Campaigns/Playlists/Galleries/Pages/Brands docs present), **The bad** (treatment findings), **The ugly** (janitor junk). Activity logs the same split. Registry log no longer prints a mysterious `other` count (unknown kind only if non-zero). Fingerprint path fixed to `data/campaigns/registry.json`.

## 2026-09-17T18:05 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Status breadcrumb: move last-check / version / host meta onto the crumb row after Site health (muted 12px, same voice as docs path chrome).

## 2026-09-17T18:00 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- System → Status polish: Content-style breadcrumbs (`Status > Site health` / `Status > Activity`); colour ladder matches ADMIN-UI — one green `.btn-good` recommended step (Quick → Review → Apply), amber attention findings, red critical, grey optional paths; fix Needs attention badge class.

## 2026-09-17T17:45 (offset unknown) — v0.8.71 build 531 — Historical changes

Version evidence: recording commit `4d392bf9cf9a`; deployment date is not inferred.

- Site health media janitor: Check finds `media_janitor_orphans` (orphan delivery, unreferenced legacy leftovers, empty dirs, non-media junk); Treat `media_janitor_prune` after listener delivery on Review → Apply. Ignores `original/` and `icons/`; never deletes masters (register-in-place remains separate).

## 2026-09-17T17:15 (offset unknown) — v0.8.71 build 530 — Historical changes

Version evidence: recording commit `41875fbb0fe5`; deployment date is not inferred.

- Files → Audio upload: embedded cover extract is a Files-owned step for the uploaded masters (`scripts/extract_upload_covers.py`), not playlist-scan / whole-site `image-delivery`. Successful cover ingest no longer marks sticky artwork Notifications or pushes Site health. Toast can note linked covers; cover failures stay separate from audio-delivery warnings.

## 2026-09-17T15:05 (offset unknown) — v0.8.71 build 529 — Historical changes

Version evidence: recording commit `6afff6bfad1d`; deployment date is not inferred.

- SESSION-HANDOFF: build 528 published with cover extract; fleet Site update next.

## 2026-09-17T14:55 (offset unknown) — v0.8.71 build 528 — Historical changes

Version evidence: recording commit `40c4b44c22d3`; deployment date is not inferred.

- Site health cover extract: Check flags tracks with embedded art but empty `display.cover` (`audio_embedded_cover_unextracted`); Treat `audio_extract_covers` reuses makePlaylists hash-match extract → Visual track-cover + link. Local smoke: 12 covers linked, follow-up healthy. Fleet re-smoke of build 527 complete (HITZ/Vanilla/Spandexual); HITZ tag-fill proved (Files `Untitled` = 0).

## 2026-09-17T13:40 (offset unknown) — v0.8.71 build 527 — Historical changes

Version evidence: recording commit `413d1684da69`; deployment date is not inferred.

- Files → Audio Add Audio: optional Campaign selector (default from the Files campaign filter when a real campaign is selected; otherwise Orphan). Upload still registers + auto-delivers; choosing a campaign stamps registry membership and appends the campaign track pool. Locked / missing campaigns keep the upload as orphan with a warning.

## 2026-09-17T13:25 (offset unknown) — v0.8.71 build 527 — Historical changes

Version evidence: recording commit `413d1684da69`; deployment date is not inferred.

- Catalogue campaign editor: re-opening a campaign while already on Tracks (or Playlists/Galleries/Pages) no longer keeps the previous campaign’s membership list. Clear stale rows on open, reload the active membership tab, and ignore late preview responses after a campaign switch.

## 2026-09-16T23:10 (offset unknown) — v0.8.70 build 526 — Historical changes

Version evidence: recording commit `0818690634d1`; deployment date is not inferred.

- Docs audit: align INSTALL-UPDATE, ROADMAP, TODO, FEATURES, AGENTS, ADMIN-UI, OPERATOR-MESSAGING, PLATFORM-MODEL, MEDIA-HANDLING, BUILD-PIPELINE-PLAN/AUDIT with Site health Status + Site update → auto Quick check (no Notifications tune-up nag), Full audio demux-hash dedupe, SFX register-in-place, and deliverable **built / kept / failed** counts.

## 2026-09-16T23:00 (offset unknown) — v0.8.69 build 525 — Historical changes

Version evidence: recording commit `b387bac7976c`; deployment date is not inferred.

- Site update: stop marking `package_update` as build-required (redundant Notifications “tune-up / Quick health check” while auto Quick check runs). Clear leftover `package_update` when Site health starts; close the notifications modal on auto-start.

## 2026-09-16T22:50 (offset unknown) — v0.8.69 build 524 — Historical changes

Version evidence: recording commit `80546fd930d8`; deployment date is not inferred.

- Site update auto Quick check: start from sessionStorage flash too (pre-update admin.js often redirected without `run_recommended=1`). Retry start until Site health UI is ready; site-health-admin.js also auto-starts after Status load.

## 2026-09-16T22:40 (offset unknown) — v0.8.69 build 521 — Historical changes

Version evidence: recording commit `ec22d22cc081`; deployment date is not inferred.

- Operator deliverable counts: Activity / build summaries use **built / kept / failed** (kept = fingerprint matched, existing file left alone). Internal BUILD_STATS key remains `fresh` for parsers.

## 2026-09-16T22:20 (offset unknown) — v0.8.69 build 521 — Historical changes

Version evidence: recording commit `ec22d22cc081`; deployment date is not inferred.

- Site update follow-up: restore auto Quick health check after install (`run_recommended=1` + start `siteHealthCheckBtn`). Notifications “Quick health check” navigates with the same flag. Fixes regression that only opened Status / showed a toast.

## 2026-09-16T22:05 (offset unknown) — v0.8.69 build 521 — Historical changes

Version evidence: recording commit `ec22d22cc081`; deployment date is not inferred.

- Stale Repair leftovers: Welcome catalogue card no longer nags on missing visual `content_xxh3` (Site health dedupe does not use registry hashes; CTA could not clear it). Remove dead Repair catalogue Status JS (`initContentAutofix`). Retarget build/publish operator copy and ROADMAP/OPERATOR-MESSAGING/MEDIA-HANDLING to Site health.

## 2026-09-16T20:00 (offset unknown) — v0.8.69 build 520 — Historical changes

Version evidence: recording commit `215d3ed051bd`; deployment date is not inferred.

- Site health SFX register-in-place: Check flags uncatalogued `media/sfx/master/ast_*` (HITZ had 0 registry SFX with masters on disk); Treat registers them, rebuilds Files → Sound effects index, then delivery. Force blocked while SFX catalogue findings remain.

## 2026-09-16T19:45 (offset unknown) — v0.8.69 build 519 — Historical changes

Version evidence: recording commit `6236aa76ae10`; deployment date is not inferred.

- Site health Activity: first line includes app VERSION (`running bandPromo vX.Y.Z build N`).

## 2026-09-16T19:35 (offset unknown) — v0.8.69 build 518 — Historical changes

Version evidence: recording commit `21d2f1baf510`; deployment date is not inferred.

- Site health Full audio dedupe: hash the full demux-copied audio stream (no duration pre-bucket) so dual ID3/APE artwork clones with different file sizes/tag durations still match; video keeps duration buckets.

## 2026-09-16T19:25 (offset unknown) — v0.8.69 build 517 — Historical changes

Version evidence: recording commit `eb5e67ec6922`; deployment date is not inferred.

- Site health dedupe Apply: collapse loser→keeper chains before delete (file-hash keeper must not be deleted while still referenced as an intermediate); retarget all then delete; Files visual index rebuild strips stale rows (fixes broken Unused thumbs after mass dedupe).

## 2026-09-16T19:15 (offset unknown) — v0.8.69 build 516 — Historical changes

Version evidence: recording commit `fd276230cbfc`; deployment date is not inferred.

- Site health dedupe Apply: only remove the probe class on the Review plan (file-hash after Quick; content demux only if Full put it on the plan). No silent Full fingerprint during Treat after a Quick Review; Activity suggests optional Full check afterward.

## 2026-09-16T19:00 (offset unknown) — v0.8.69 build 515 — Historical changes

Version evidence: recording commit `86b1b7e86b2e`; deployment date is not inferred.

- Site health Quick/Full dedupe: live Activity progress while hashing/fingerprinting (every 25 files + heartbeat), plus a “buckets ready” line before the long compare loop.

## 2026-09-16T18:55 (offset unknown) — v0.8.69 build 514 — Historical changes

Version evidence: recording commit `51332dc48e15`; deployment date is not inferred.

- Site health dedupe: bootstrap `scripts/vendor` before importing xxhash (HITZ Full/Quick were false-clean in ~1s with no hashes). Log file-hash / content-scan work counts; raise `dedupe_unavailable` when xxhash is missing.

## 2026-09-16T18:45 (offset unknown) — v0.8.69 build 513 — Historical changes

Version evidence: recording commit `1b4c1d4b27d7`; deployment date is not inferred.

- Site health Full dedupe: demux-copy audio (`0:a:0`) / video (`0:v:0`) into `temp/site-health-dedupe/`, truncate to the shortest demux dump in the duration bucket, then XXH3 — no `-t 7` time cut. Wire `temp/` (gitignore contents, deny-all stub). Stills still RGB by dimensions.

## 2026-09-16T18:30 (offset unknown) — v0.8.69 build 513 — Historical changes

Version evidence: recording commit `1b4c1d4b27d7`; deployment date is not inferred.

- Site health Full dedupe: audio content fingerprint is ffmpeg stream-copy demux (first 7s, any codec) within same duration-second buckets — not PCM decode; stills still RGB within matching pixel dimensions.

## 2026-09-16T18:15 (offset unknown) — v0.8.69 build 513 — Historical changes

Version evidence: recording commit `1b4c1d4b27d7`; deployment date is not inferred.

- Site health duplicate masters: Quick check clusters same-size masters by whole-file XXH3; Full check fingerprints tag-independent content (audio PCM via ffmpeg, still RGB via Pillow). Review → Apply (`dedupe_retarget_and_remove`) keeps campaign/playlist-linked assets, retargets refs, deletes safe clones; conflict clusters warn only.

## 2026-09-16T17:35 (offset unknown) — v0.8.69 build 513 — Historical changes

Version evidence: recording commit `1b4c1d4b27d7`; deployment date is not inferred.

- Site health Status UX: after Force/Treat, live status says Force/Treatment complete (not Quick check); delivery progress logs every 5th audio and visual asset. Check also requires real visual variants (not orphan folders) and always probes delivery on Quick.

## 2026-09-16T17:10 (offset unknown) — v0.8.69 build 513 — Historical changes

Version evidence: recording commit `1b4c1d4b27d7`; deployment date is not inferred.

- Site health Check: treat orphan visual delivery folders as incomplete — require thumb+card (or video stream), not merely a non-empty `media/visual/delivery/{id}/` folder; always probe delivery on Quick (not only Full / when register is clear).

## 2026-09-16T17:00 (offset unknown) — v0.8.69 build 512 — Historical changes

Version evidence: recording commit `62ddef5235f3`; deployment date is not inferred.

- Site health HITZ Treat crash fix: stop double-wrapping stdout (audioMasterMetadata / visualMasterMetadata / optimizeVideo / makeSocial / makePWA use stdio_utf8); silence per-variant optimizeMedia prints unless verbose; repair closed stdio; first Activity line is "Site health running on {site}".

## 2026-09-16T16:45 (offset unknown) — v0.8.69 build 511 — Historical changes

Version evidence: recording commit `db2593704d07`; deployment date is not inferred.

- Site health rule 6: port legacy stages into `site_health` — in-process `delivery_audio` / `delivery_visual` / `delivery_video`, `chrome_social` + `chrome_pwa`, SFX/playlists via `php_stage`; delete `stage_exec` from Treat/Force. `BANDPROMO_FORCE_VIDEO_DELIVERY` honoured. Local smoke: delivery + chrome + SFX + playlists OK.

## 2026-09-16T16:15 (offset unknown) — v0.8.68 build 510 — Historical changes

Version evidence: recording commit `4d405d7f935a`; deployment date is not inferred.

- Site health Treat liveness on HITZ-scale visual rebuilds: optimizeMedia heartbeats `site-health.meta.json` when Treat owns the lock (Status was stuck on stale "Working..."); stage_exec refreshes that heartbeat from streamed progress; summary-mode delivery logs milestones only; Status Activity poll returns the live log tail (~200KB) so a multi-thousand-line rebuild cannot freeze the pane.

## 2026-09-16T16:05 (offset unknown) — v0.8.68 build 510 — Historical changes

Version evidence: recording commit `4d405d7f935a`; deployment date is not inferred.

- Site health plan reopened as **partially built**: TODO + BUILD-PIPELINE-PLAN + Cursor plan restore open items for legacy stage port (`stage_exec` bridge) and fleet acceptance. Bad-import fix: audio register-in-place fills registry display from master tags (`audio_display.py`, registry ← master only); triage flags bare Untitled rows; Treat heals them without writing empty display onto masters.

## 2026-09-16T15:25 (offset unknown) — v0.8.68 build 510 — Historical changes

Version evidence: recording commit `4d405d7f935a`; deployment date is not inferred.

- Site health HITZ Treat wipe + busy Status UI: register-in-place visuals now set `original_filename` from the master filename (and PHP normalize heals the same) so playlist publish cannot strip newly registered visuals; Status hides Check/Full/Review/Force/Apply while a job runs and keeps Stop + live status only.

## 2026-09-16T14:45 (offset unknown) — v0.8.68 build 510 — Historical changes

Version evidence: recording commit `4d405d7f935a`; deployment date is not inferred.

- Spandexual Tension Site health Force (build 509): healthy Check → Force rebuilt 16 audio + 38 visuals → follow-up **healthy** on Python 3.6.9. Local + Vanilla already passed. HITZ Treat remains tester-manual.

## 2026-09-16T14:40 (offset unknown) — v0.8.68 build 510 — Historical changes

Version evidence: recording commit `4d405d7f935a`; deployment date is not inferred.

- Local + Vanilla Site health acceptance (build 509): Quick check, Full check, Force full rebuild, and open player passed on the operator checkout and on **bandpromo.site**. HITZ Treat and Spandexual targeted Treat remain tester-manual.

## 2026-09-16T14:15 (offset unknown) — v0.8.64 build 509 — Historical changes

Version evidence: recording commit `de61da1bb8a3`; deployment date is not inferred.

- Site health plan completion: add `treat_sfx.py` + `treat_links.py`; Treat order audio → visual → sfx → links → playlists → chrome; drop PHP Files-index CLI fallbacks from Treat; UTF-8 stage_exec so Windows locales do not crash delivery; follow-up suppresses Treat-caused JSON fingerprint drift. Local Treat + follow-up proven healthy. Fleet acceptance next after publish.

## 2026-09-16T14:00 (offset unknown) — v0.8.64 build 509 — Historical changes

Version evidence: recording commit `de61da1bb8a3`; deployment date is not inferred.

- Site health cutover (plan items 6–7): Status remains Check/Treat/Force only; Welcome, Dashboard notifications, Site update follow-up, PCF/PBF toasts, and player operator notices retarget Site health (`#siteHealthCard`). Folded Refresh / Repair / Deliverables operator labels into Quick/Full check → Review → Apply. Site update refuses while `site-health.lock` is active. HITZ Treat still held for fleet acceptance.

## 2026-09-16T13:40 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Site health **Quick** vs **Full** check: Quick is the routine cache-aware exam; Full is read-only but busts fingerprint cache, always probes delivery/Files-index undercount/non-ast_* masters, and always runs investigate. Force remains the mutating rebuild. UI: Quick health check + Full health check buttons.

## 2026-09-16T13:32 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Site health Treat preview: after findings, **Review treatment** shows a brief proposed-treatment list (read-only); **Apply treatment** is the only mutating step. UI stays brief; file details remain in Activity.

## 2026-09-16T13:27 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Agreed preference: site health **logs may be verbose**, Status findings UI stays **brief** (title/count/body; filenames only in Activity). Rule + AGENTS updated; Status cards no longer list sample filenames.

## 2026-09-16T13:25 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Site health Activity logs concrete finding items (filenames/ids) during investigate and diagnose, not only summary counts — via shared `log.items()`.

## 2026-09-16T13:22 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Preference registered: centralized logging (`.cursor/rules/centralized-logging.mdc` + AGENTS.md) — one logger per subsystem; site health Activity owned by `scripts/site_health/log.py` only.

## 2026-09-16T13:20 (offset unknown) — v0.8.63 build 508 — Historical changes

Version evidence: recording commit `39c8882260f0`; deployment date is not inferred.

- Site health logging ownership: `scripts/site_health/log.py` is the sole writer of the Status Activity log (`log/site-health.log`), with UTC timestamps on every line. PHP only launches the job and reads the log; process EXITCODE stays on a private `site-health.runner.log` sidecar.

## 2026-09-16T13:10 (offset unknown) — v0.8.63 build 507 — Historical changes

Version evidence: recording commit `39e06211043e`; deployment date is not inferred.

- Site health Status trust: Activity log now resets with every Check/Treat/Force (CLI tees into `site-health.log`) so plan findings cannot sit next to a stale `HEALTH_RESULT:healthy` from an older run. Treat recommended stays enabled and primary when findings exist.

## 2026-09-16T13:05 (offset unknown) — v0.8.63 build 506 — Historical changes

Version evidence: recording commit `c58e36108daa`; deployment date is not inferred.

- Hotfix site health false-healthy on HITZ: asset-id matcher used `{26}` instead of bandPromo's `{20}` Crockford body, so every real `ast_*` master was ignored (`ast_* 0` with hundreds on disk) and Check reported healthy with an empty audio registry. Also add a critical safety finding when registry audio is 0 but disk masters exist.

## 2026-09-16T13:00 (offset unknown) — v0.8.63 build 505 — Historical changes

Version evidence: recording commit `d2086603efeb`; deployment date is not inferred.

- Site health Treat rebuilds Files indexes in Python (`scripts/site_health/files_index.py`): audio strip+registry rebuild and visual upsert under `media-library-state.lock`; PHP `site-health-rebuild-index-cli.php` kept as fallback only.

## 2026-09-16T12:50 (offset unknown) — v0.8.63 build 504 — Historical changes

Version evidence: recording commit `4869ea6bef9d`; deployment date is not inferred.

- Site health delivery Treat + real Force: `treat_delivery` / `treat_playlists` / `treat_chrome` via stage subprocesses (`optimizeMedia`, `optimizeVideo`, `buildSfxDelivery`, `makePlaylists`, `makeSocial`, `makePWA`); triage flags missing optimal/delivery; Treat chains delivery after register-in-place; Force rebuilds all listener deliverables when catalogue is clear (blocked on critical catalogue findings); cooperative Stop between stages.

## 2026-09-16T12:45 (offset unknown) — v0.8.63 build 504 — Historical changes

Version evidence: recording commit `4869ea6bef9d`; deployment date is not inferred.

- Site health Status continue: visual register-in-place Treat; Stop wiring (`site-health.stop`); Dashboard/Site update nudges point to Check site health; shared index rebuild CLI for audio/visual targets.

## 2026-09-16T12:15 (offset unknown) — v0.8.62 build 503 — Historical changes

Version evidence: recording commit `cb559f3f846b`; deployment date is not inferred.

- Site health Status **implementation started**: new Python `scripts/site_health/` engine (Check triage/diagnose, Treat audio register-in-place, Force gated); System → Status page replaced with Check / Treat / Force + Activity; unified `HEALTH_*` logging. Delivery/playlist treat modules and full Force rebuild still follow-on.

## 2026-09-16T11:40 (offset unknown) — v0.8.62 build 503 — Historical changes

Version evidence: recording commit `cb559f3f846b`; deployment date is not inferred.

- Site health reframed as doctor-office flow on a **new System → Status page** (triage → investigate → diagnose → treat → follow-up). Not a Refresh rename; operator trust is the product goal. Plan updated in `docs/BUILD-PIPELINE-PLAN.md`.

## 2026-09-16T11:30 (offset unknown) — v0.8.62 build 503 — Historical changes

Version evidence: recording commit `cb559f3f846b`; deployment date is not inferred.

- Locked **v0.8 critical** plan-driven build pipeline (not deferred to v0.9): diagnose → worklist → early exit → gated audio/visual/playlist/site apply. See `docs/BUILD-PIPELINE-PLAN.md`. Refresh must not silently heal; Repair Apply owns catalogue mutations.

## 2026-09-16T10:35 (offset unknown) — v0.8.62 build 502 — Historical changes

Version evidence: recording commit `1770fa18b1de`; deployment date is not inferred.

- Hotfix Refresh crash after inventory-only catalogue (`ValueError` unpack in `build.py`); Status now steers uncatalogued audio to Repair Apply (not Refresh); Refresh stops early when inventory finds masters needing Repair.

## 2026-09-16T09:15 (offset unknown) — v0.8.62 build 501 — Historical changes

Version evidence: recording commit `29be0fed3ace`; deployment date is not inferred.

- HITZ optimisation plan (stop burning disk on empty catalogue): dry-run now reports disk vs registry mismatch and refuses to claim “site ready”; Refresh prep/catalog are inventory-only (heal/register only via Repair Apply); audio upload reuses/replaces the existing master for the same original instead of minting another `ast_*`; Repair Apply / catalogue register never mint new masters from originals (link/register in place only). On HITZ: Site update → Repair Apply first to re-register disk masters into Files → Audio, then Refresh.

## 2026-09-16T08:50 (offset unknown) — v0.8.61 build 500 — Historical changes

Version evidence: recording commit `4693c00cdea2`; deployment date is not inferred.

- Refresh UX safety pass for HITZ: build log auto-refresh now respects manual scrolling (no forced jump while reading older lines); Refresh defaults the next run to a one-time **dry-run** profile that skips publish prep and mutating stages, then runs read-only duplicate diagnostics (`buildDryRunDiagnostics.py`) so operators can inspect asset duplication without heavy disk churn. Dry-run preflight stays non-mutating (no mkdir/seed/pip/ffmpeg install).

## 2026-09-15T23:55 (offset unknown) — v0.8.60 build 499 — Historical changes

Version evidence: recording commit `4ba198fed03c`; deployment date is not inferred.

- HITZ trust emergency after 42m Refresh: false “stuck/Stop” used meta heartbeat only while the log kept moving — now prefer log mtime, warn only after 10 min silence, label **Stop refresh**; never claim “Up to date” when the log has warnings; stop omitting prep catalogue lines; remove double publish_prep from `optimizeMedia` (prep once in `build.py`); heartbeats during audio/visual/playlist loops; cover fallback no longer writes PNG bytes as `.jpg` (in-process recover + asset ids); catalogue/playlist supervisors keep `build.meta.json` alive. Full Status page redesign remains follow-on.

## 2026-09-15T22:45 (offset unknown) — v0.8.59 build 498 — Historical changes

Version evidence: recording commit `46f280341cd0`; deployment date is not inferred.

- HITZ hotfix: stop double-wrapping stdout in `build.py` (ValueError: I/O operation on closed file on Python 3.6); harden `stdio_utf8` against detach/double-wrap; stop notifications from writing “steps waiting” into Peek under the hood.

## 2026-09-15T22:40 (offset unknown) — v0.8.59 build 497 — Historical changes

Version evidence: recording commit `bd783e55e4a8`; deployment date is not inferred.

- Encoding policy: always-apply Cursor rule for UTF-8 + LF line endings; `stdio_utf8` reports/reconfigures non-UTF-8 hosts in Publish preflight; `.gitattributes` enforces LF for tracked text (CRLF accepted on read).

## 2026-09-15T22:25 (offset unknown) — v0.8.59 build 496 — Historical changes

Version evidence: recording commit `2e62cc34b9b4`; deployment date is not inferred.

- HITZ trust hotfix: Refresh prep reads PHP output as UTF-8 (ASCII locale no longer crashes on ellipsis); help boxes default closed (Status no longer opens a scare banner); Site update no longer auto-starts Refresh or claims “Rebuilding…”; under-the-hood “steps waiting” nudge removed.

## 2026-09-15T22:15 (offset unknown) — v0.8.59 build 495 — Historical changes

Version evidence: recording commit `b57e82bba807`; deployment date is not inferred.

- Published Status health redesign for fleet testing: thin Refresh start (prep in background), Site health + one next step, Refresh consent, under-the-hood Repair, job heartbeats, admin Welcome health cards.

## 2026-09-15T22:05 (offset unknown) — v0.8.59 build 494 — Historical changes

Version evidence: recording commit `030e755e8053`; deployment date is not inferred.

- Admins see Welcome catalogue-health cards (delivery → Refresh; repair → ask developer). Softer notification copy for tune-ups. Publish prep registers waiting uploads; Repair heartbeats + Apply confirm. Native Python Repair Apply body remains follow-on.

## 2026-09-15T22:00 (offset unknown) — v0.8.59 build 494 — Historical changes

Version evidence: recording commit `030e755e8053`; deployment date is not inferred.

- Publish prep reconciles waiting audio uploads (clears stuck “still preparing”); Repair supervisor heartbeats + Apply confirm after Preview; repair poller exposes `job` progress. Full native-Python Repair Apply remains a follow-on (CLI pipeline still under Python ownership).

## 2026-09-15T21:40 (offset unknown) — v0.8.59 build 493 — Historical changes

Version evidence: recording commit `0b4661860dc3`; deployment date is not inferred.

- System → Status health redesign: Site health chip + one next_step (no scare-box stack); friendly copy; Refresh consent (Not now / Yes, go ahead); Repair moved under Peek under the hood (developer); run_recommended no longer auto-opens the raw log.

## 2026-09-15T21:20 (offset unknown) — v0.8.59 build 492 — Historical changes

Version evidence: recording commit `ac5bf0269beb`; deployment date is not inferred.

- Refresh progress UX: status chip + live job line from meta heartbeats (stuck warning after ~2 min quiet); neutral Refresh button; log renamed “Peek under the hood” and no longer forced open; Recommended CTA hidden; help box stays calm (no urgency rewrite); orphan/incomplete runs map to Did not finish.

## 2026-09-15T21:05 (offset unknown) — v0.8.59 build 491 — Historical changes

Version evidence: recording commit `d6bc6b80fc56`; deployment date is not inferred.

- Refresh site files thin start: `build.php` only locks, writes meta, and launches Python (no web prep). Publish prep (Demo ensure, brand heal, audio/visual master reconcile) runs in background via `publish-prep-cli.php` from `build.py` / `optimizeMedia.py`. Job meta heartbeats (`stage` / `message` / `heartbeat_at`); poller returns `job` liveness fields. Orphan lock clear copy states the run did **not** finish successfully.

## 2026-09-15T20:15 (offset unknown) — v0.8.59 build 491 — Historical changes

Version evidence: recording commit `d6bc6b80fc56`; deployment date is not inferred.

- Refresh UI: keep Recommended hidden for the whole run (including before the lock appears); show Running / Still working status when the log is quiet; phase markers after audio/visual prep and before Python launch; cap per-file master spam in the log.

## 2026-09-15T20:05 (offset unknown) — v0.8.59 build 491 — Historical changes

Version evidence: recording commit `d6bc6b80fc56`; deployment date is not inferred.

- Refresh site files UI: blank the build log immediately on start and ignore the previous finished log until the new run locks; hide “steps waiting” / Recommended while a build is already running (spinner alone means in progress).

## 2026-09-15T17:45 (offset unknown) — v0.8.58 build 490 — Historical changes

Version evidence: recording commit `21eed42847ef`; deployment date is not inferred.

- Catalogue Repair Apply is a background job (Python `catalogRepair.py` supervisor → PHP CLI pipeline): does not depend on an open browser; cooperative Stop finishes the current step. Refresh site files gains the same Stop pattern between publish stages. Preview stays a quick sync check.

## 2026-09-15T16:55 (offset unknown) — v0.8.58 build 489 — Historical changes

Version evidence: recording commit `4bdc753be57b`; deployment date is not inferred.

- HITZ Repair: stop Apply aborting in `sync_audio_display` on 30s CPU hosts — CPU-aware step budgets (hash backfill no longer spends ~20s), incomplete-only audio display refresh with batch registry write + inspect cap, defer remaining pipeline steps cleanly, always release repair lock on fatal timeout. Welcome: missing delivery thumbnails point to Refresh site files (Repair cannot build card/thumb variants).

## 2026-09-15T16:30 (offset unknown) — v0.8.58 build 489 — Historical changes

Version evidence: recording commit `4bdc753be57b`; deployment date is not inferred.

- System → Environment: host egress latency/throughput probe (Cloudflare + GitHub; bounded ≤2 MB / ≤3 s; soft-fail when outbound blocked) labelled as distinct from the login visitor speed test; show Publish/Optimize/Repair lock status. Manual Repair Preview/Apply acquires `catalog-repair.lock` (409 when busy). Site update refuses while build, optimize, or catalogue-repair locks are active.

## 2026-09-15T12:40 (offset unknown) — v0.8.58 build 489 — Historical changes

Version evidence: recording commit `4bdc753be57b`; deployment date is not inferred.

- System → Environment: best-effort host resource probes (disk free/total on install root, PHP memory usage, load average, `/proc` or shell CPU/RAM when allowed). Shared hosts that hide hardware show explicit unavailable notes.

## 2026-09-15T11:45 (offset unknown) — v0.8.58 build 488 — Historical changes

Version evidence: recording commit `04a5c434bf12`; deployment date is not inferred.

- Published **v0.8.58 build 487** (`v0.8.58-build-487`): Repair Apply skips heavy SHA-256 migrate that aborted HITZ seed_containers under 30s CPU.

## 2026-09-15T11:40 (offset unknown) — v0.8.58 build 487 — Historical changes

Version evidence: recording commit `33044a87bb63`; deployment date is not inferred.

- Repair catalogue Apply: do not run heavy registry migrate (full SHA-256 of every visual) on shared hosts — HITZ aborted seed_containers at `hash_file` under php.ini 30s CPU. Prefer xxh3; bound SHA-256 to ≤12 MB; budget hash backfill; re-arm set_time_limit between steps.

## 2026-09-14T22:10 (offset unknown) — v0.8.57 build 486 — Historical changes

Version evidence: recording commit `02d0de7841bc`; deployment date is not inferred.

- Published **v0.8.57 build 485** (`v0.8.57-build-485`): HITZ Files index undercount + Brand assets library heal + player cover retention after Refresh.

## 2026-09-14T15:20 (offset unknown) — v0.8.57 build 485 — Historical changes

Version evidence: recording commit `1e868e9217f5`; deployment date is not inferred.

- HITZ Files/player hotfix: atomic Files index rebuild under lock (no clear-then-empty race); ensure-target rebuilds when index undercounts resolvable registry masters (HITZ stuck at 53 while playlist masters existed on disk). Brand libraries: reseed when membership is empty or only dead ids (Brand assets All brands blank). Playlist materialize invalidates registry cache and re-persists Python-extracted covers. Repair Apply gains brand-library heal step. Keep Visual cover refs when delivery is briefly missing.

## 2026-09-14T14:00 (offset unknown) — v0.8.55 build 484 — Historical changes

Version evidence: recording commit `b0a77ac54c8a`; deployment date is not inferred.

- Hotfix: Repair catalogue **Preview is read-only** (no heavy migrate / master reconcile writes). Files → Audio lists registry masters only (stop indexing unlinked `original/` as pool rows — HITZ 159 = ~106 masters + 53 Registering originals). Apply materialize will not mint duplicate masters when a same-size registered master already exists.

## 2026-09-14T13:20 (offset unknown) — v0.8.55 build 483 — Historical changes

Version evidence: recording commit `124a67726ce2`; deployment date is not inferred.

- Published **v0.8.55 build 482** (`v0.8.55-build-482`): audio master-first reconcile + playlist missing-master honesty for HITZ salvage.

## 2026-09-14T13:00 (offset unknown) — v0.8.55 build 482 — Historical changes

Version evidence: recording commit `e0e824749687`; deployment date is not inferred.

- Audio master-first reconcile: Publish / Refresh / Repair catalogue / catalogue build re-register uncatalogued `media/audio/master/ast_*` into the registry and Files → Audio (never delete leftovers; never invent originals). Size-based prune of unregistered masters disabled. HITZ-style masters-only drift now surfaces as Orphans instead of invisible disk-only files.

## 2026-09-14T11:00 (offset unknown) — v0.8.55 build 482 — Historical changes

Version evidence: recording commit `e0e824749687`; deployment date is not inferred.

- Playlist editor: do not hide playlist entries whose masters are missing from the Files delivery pool (show as unresolved rows). Pool preview track count uses document entry count, not a leftover editor session list. Explains HITZ “Pool 12 tracks / Editor empty” when Retroscopy audio is unregistered or gone.

## 2026-09-14T10:35 (offset unknown) — v0.8.54 build 481 — Historical changes

Version evidence: recording commit `e29a0a969f68`; deployment date is not inferred.

- Publish end report: do not treat quiet optimize progress lines containing “0 failed” as errors (HITZ false “PUBLISH FINISHED WITH WARNINGS” after a clean build 480 run).

## 2026-09-14T10:00 (offset unknown) — v0.8.54 build 480 — Historical changes

Version evidence: recording commit `20ef64af322f`; deployment date is not inferred.

- Publish observability and Environment: stage timestamps/timings, quieter media optimize (BANDPROMO_OPTIMIZE_VERBOSE=1 for old chatter), live playlist progress + heartbeats, skip media-index rebuild and visual catchup when idle, reuse launch diagnostics when PHP CLI still healthy, compressed end report repeats errors. System → Security renamed to Environment with host report + restyled Host protection (HITZ large-catalogue feedback).

## 2026-09-14T00:50 (offset unknown) — v0.8.54 build 479 — Historical changes

Version evidence: recording commit `17d7fec01557`; deployment date is not inferred.

- Hotfix: Publish no longer false-fails during a silent catalogue stage. Build lock respects a live PID (and a 15‑minute silence fallback); catalogue prints progress + heartbeats; PHP CLI smoke has a timeout; build-log poller re-reads after clearing orphans. (HITZ build 478 report.)

## 2026-09-14T00:20 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Playlists pool rows: drop publish/campaign/tracks meta line (shown in Pool Preview instead).

## 2026-09-14T00:10 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Content editors: remove leftover name-row “Saved.” status (Catalogue / Playlists / Galleries / Branding); breadcrumb Save chip is the sole save feedback. Errors use toasts.

## 2026-09-14T00:00 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Playlists Pool preview: force-hide `#playlistActiveList` (display:flex was overriding `[hidden]`); track list only while editing.

## 2026-09-13T23:55 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Playlists Pool preview: Campaign-style cover + blurb + Playlist details summary (tracks / package / campaign / play order); track list only while editing.

## 2026-09-13T23:45 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Catalogue Pool preview: replace long description with owned-content summary (Tracks / Playlists / Galleries / Pages). Long description stays on Base|Extended edit preview.

## 2026-09-13T23:35 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Preference polish: Branding Description trailing colon; Pages List style Bullet|Numbered toggle; Width/Flow/Source and chip labels use `Label:`.

## 2026-09-13T23:20 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Pages rich-text blocks: autofit editor height to content (drop 12rem/8rem min-height floors).

## 2026-09-13T23:15 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Pages editor: breadcrumb section chips Base info | Page builder; each is a tab panel (builder only on Page builder).

## 2026-09-13T23:05 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Pages Base info: switch to shared `content-editor-field` chrome with `Label:` (inline Player tab; stacked descriptions / share image).

## 2026-09-13T23:00 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Branding: Common|Player|Content chips sit on the breadcrumb row (same pattern as Catalogue section chips), not under the brand name.

## 2026-09-13T22:55 (offset unknown) — v0.8.53 build 478 — Historical changes

Version evidence: recording commit `adf3e3a40a44`; deployment date is not inferred.

- Content editors: breadcrumb line is the preferred chrome — ← Back + Save|Saved (and ★ Set as default/base) on the right for Playlists, Galleries, Pages, and Branding; prefs updated in ADMIN-UI / AGENTS.

## 2026-09-13T22:45 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue: drop unused `.playlist-settings-panel` wrapper around Base/Extended section panels (keep `#campaignSettingsPanel` for save wiring).

## 2026-09-13T22:35 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Content editor breadcrumb row: fixed min-height so Pool matches Editor (no jump when chips/actions hide).

## 2026-09-13T22:30 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Admin help box: collapsed state uses `display: none` so it no longer leaves empty margin/border space.

## 2026-09-13T22:25 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Admin Content editors: tighten `.editor-card` and `.split-editor__body` padding to 4px.

## 2026-09-13T22:20 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue: stop tab-hiding Media assets Artwork — chip switches left it stuck `[hidden]` when returning to Base info.

## 2026-09-13T22:15 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue: new Extended info tab (between Base info and Tracks) holds the Press kit / long description panel.

## 2026-09-13T22:10 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue Base info: add Slug (with `/play/{slug}/…` hint); relabel Campaign date → Campaign start.

## 2026-09-13T22:00 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue Base tab: Artwork moves into a Media assets panel; Long description into a Press kit panel (preview column stays read-only cover + brand + long description).

## 2026-09-13T21:55 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue breadcrumb row: ← Back and Save|Saved hug the right edge; campaign name stays in the left edit header.

## 2026-09-13T21:50 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue breadcrumb: section chips follow “Editor” on the same row instead of aligning to the far right.

## 2026-09-13T21:45 (offset unknown) — v0.8.53 build 477 — Historical changes

Version evidence: recording commit `a12977f29245`; deployment date is not inferred.

- Catalogue editor: Base info|Tracks|Playlists|Galleries|Pages chips sit on the breadcrumb row (right of Catalogue > Editor) while editing, reclaiming the old subnav strip.

## 2026-09-13T21:40 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Content editor breadcrumb section links stay underlined so they read as links (not only on hover).

## 2026-09-13T21:35 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Content editors share the Catalogue breadcrumb heading (Section > Pool|Editor) via `bandpromo_admin_render_content_breadcrumb` + `bandpromoContentEditorBreadcrumb`; registered as the preferred under-nav page heading in ADMIN-UI / AGENTS.

## 2026-09-13T21:25 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Catalogue breadcrumb: “Catalogue” links back to the Pool view (same leave/unsaved path as ← Back).

## 2026-09-13T21:20 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Catalogue card title is a breadcrumb: Catalogue > Pool in the list view, Catalogue > Editor when editing a campaign.

## 2026-09-13T21:15 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Playlist editor: rename cover to Artwork and place it at the top of Base info (left column), leaving the right column for tracks.

## 2026-09-13T21:10 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Playlist editor Base info: same chrome as Campaign/Brand — inline `Label:` rows, stacked descriptions, and a segmented As listed|Newest first toggle for player track order (package type stays a select; >5 options).

## 2026-09-13T21:00 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Catalogue Campaign editor: align with Brand/Playlist chrome — name in the edit header, segmented `content-editor-subnav`, Base info in a `content-editor-section` with inline `Label:` rows (date / press / branding) and stacked Blurb / Long description.

## 2026-09-13T20:25 (offset unknown) — v0.8.53 build 476 — Historical changes

Version evidence: recording commit `896ced2083b3`; deployment date is not inferred.

- Files → Brand assets: slot status badges show the role only (e.g. Logo) without the “Assigned:” prefix.

## 2026-09-13T14:55 (offset unknown) — v0.8.51 build 475 — Historical changes

Version evidence: recording commit `fa12e2c4d6c6`; deployment date is not inferred.

- Admin confirms: shared in-app `bandpromoConfirm` / `#adminConfirmModal` replaces native `window.confirm` for Site update, Security repair, Backup import, Jobs, Catalogue/Branding follow-ups, user delete, and editor leave/delete fallbacks. Toast→inbox OMP remains v0.9.

## 2026-09-13T14:40 (offset unknown) — v0.8.51 build 474 — Historical changes

Version evidence: recording commit `182881454cc1`; deployment date is not inferred.

- Brand SFX: Welcome / Logged-in that only had `media/sfx/optimal/` (no master / missing Files index) now register, list under Files → Sound effects, and pack into PCF/PBF. Export promotes optimal→master instead of silently dropping the asset.

## 2026-09-13T14:10 (offset unknown) — v0.8.50 build 473 — Historical changes

Version evidence: recording commit `76d85a19da87`; deployment date is not inferred.

- Catalogue health: “missing content hashes” treated xxh3 or sha256 as present; hash backfill uses master when original is absent (PCF masters-only). Repair catalogue Apply now runs that backfill so the Welcome nag can clear.

## 2026-09-13T13:55 (offset unknown) — v0.8.50 build 472 — Historical changes

Version evidence: recording commit `46dea8a63435`; deployment date is not inferred.

- PCF export: always pack `data/brands/{id}.json`. Export used `load_document()` which clears `brand_id` when the brand is absent from the registry, then skipped the brand file while still copying the raw campaign JSON (Spandexual PCFs had brand_id but no brands folder). Resolve brand from on-disk id / campaign-owned brand and require the file.

## 2026-09-13T13:45 (offset unknown) — v0.8.50 build 471 — Historical changes

Version evidence: recording commit `e5c25648a975`; deployment date is not inferred.

- Backup Jobs: stop wiping the list to a single optimistic row when queueing PCF/PBF export/import. Merge the new job into the existing table and ignore stale list refreshes so a running job cannot disappear until a full page reload.

## 2026-09-13T13:05 (offset unknown) — v0.8.50 build 470 — Historical changes

Version evidence: recording commit `65f2cfb6cf52`; deployment date is not inferred.

- PCF: refuse export when the campaign `brand_id` has no brand file on disk; refuse import before merge when the package omits that brand JSON. Stops silent “Imported” with Base / No brand linked (Spandexual-style dangling `brand_id`).

## 2026-09-13T13:00 (offset unknown) — v0.8.50 build 470 — Historical changes

Version evidence: recording commit `65f2cfb6cf52`; deployment date is not inferred.

- Jobs: stop showing “SHA pending…” on Import PCF/PBF rows. That label is for export archives only; imports already verify in-package digests before merge. UI had treated any ready job over 64 MB as pending.

## 2026-09-13T12:45 (offset unknown) — v0.8.50 build 469 — Historical changes

Version evidence: recording commit `988f75332e46`; deployment date is not inferred.

- Hotfix: campaign Entire-campaign delete fatals on `bandpromo_campaign_campaign_page_is_portable` (typo). Call the real `bandpromo_campaign_page_is_portable` so purge can remove owned pages.

## 2026-09-13T12:15 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Checkpoint/publish Branding + player batch: Cover size and side covers, panel Fill labels, Login / status, soft-nav brand/URL/track/position fixes, Content Active paint, operator toggle/slider prefs. Live preview parity (Shell|Player|Content shared DOM) deferred until after Site update hotfixes.

## 2026-09-13T11:24 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding → User area: **Login / status** On|Off (`player.login_status`, default Off). When On, `/play` shows a signed-in strip with Log out under the transport (compact login form deferred to anonymous entry).

## 2026-09-13T11:18 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Cover → Side covers: rename operator label `Dim:` → `Fill:` (opacity of the ghost covers).

## 2026-09-13T11:14 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding → Cover → Size: Full|Medium|Half (100%|75%|50% of platform `--card-size`) via `--cover-size-scale`. Scales scene, transport width, split rail, and side-cover offsets across breakpoints; live preview matches.

## 2026-09-13T11:08 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Controls/Panels: rename operator label `Dim:` → `Fill:` (it sets panel fill opacity via `--*-panel-fill`, not a darken scrim). Common → Backdrop stays `Dim:`. Token keys `*_panel_dim` unchanged.

## 2026-09-13T11:00 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding → Player → Cover: optional Side covers (prev/next ghost covers) with Dim, Spread (Close|Normal|Wide), Colour (Full|Soft|Grey), and Navigate On|Off. Defaults keep today’s look; Off hides the flanks. CSS vars drive /play; preview mirrors the controls.

## 2026-09-13T10:48 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Player nav memory also stores mid-track position per playlist; campaign/playlist switch resumes scrubber/seek (paused). Deep links still start at 0; near-end positions restart at 0.

## 2026-09-13T10:42 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Player nav memory restores last track per playlist on campaign/playlist soft switch; stop reusing the boot deep-link track after soft-nav (Spandex appeared to “remember” only because the initial URL track kept winning). Persist leaving track before switch; hard restore URLs include remembered track.

## 2026-09-13T10:35 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Fix player soft-nav URLs mixing campaigns: soft switch updated `BANDPROMO_CAMPAIGN_ID` but left stale `BANDPROMO_CAMPAIGN_SLUG`, so history became `/play/the-retroscopy-hour/spandexual-…`. Derive slug from the active campaign id (and sync slug from playlist payload).

## 2026-09-13T10:26 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Fix Content button Active paint: `#content-container button` outranked `.content-toggle button.active`, so selected tabs kept idle chrome. Scope idle rules to toggle/playlist-selector buttons; raise Active specificity; responsive padding uses brand density vars.

## 2026-09-13T10:20 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Fix player soft-nav brand apply: CSS variable keys already include `--`; stop double-prefixing to `----*`, sync `#bandpromo-theme-vars`, and clear legacy double-prefixed properties so campaign/playlist switches paint the live brand.

## 2026-09-13T10:13 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Operator control preference: labels end with `:`; label and control on the same line when the panel allows (AGENTS.md + Cursor rule).

## 2026-09-13T10:10 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Operator control preference also covers sliders: inline `Label:` + live value + unit; use a slider for continuous scales, toggles when ≤5 named presets fit (AGENTS.md + Cursor rule).

## 2026-09-13T10:09 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Project preference: operator UI uses segmented toggles instead of checkboxes, and instead of dropdowns when there are 5 or fewer alternatives (AGENTS.md + Cursor rule).

## 2026-09-13T10:07 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Player Cover / User area: Reflection and Beggars banquet use On|Off segmented toggles instead of checkboxes.

## 2026-09-13T10:02 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Player → Controls gains full Panels parity: Corners, Border + Colour (`roles.player_panel_border`), Density — wired to `.player-transport` CSS vars.

## 2026-09-13T09:59 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Player tab: **Cover** (reflection), **Controls** (transport Dim/Blur), **User area** (Beggars banquet) — split from Player chrome / Panels; hints removed.

## 2026-09-13T09:56 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Player → Readability renamed to **Panels**; Dim:/Blur: inline rows matching Content → Panels (hints removed).

## 2026-09-13T09:54 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Common: Backdrop above Colours; Colours helper hint removed.

## 2026-09-13T09:52 (offset unknown) — v0.8.50 build 468 — Historical changes

Version evidence: recording commit `f851383fcc79`; deployment date is not inferred.

- Branding Common → Backdrop matches Content → Panels control pattern: `Dim:` + slider on one line; helper hints removed.

## 2026-09-13T00:36 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Typography Main/Heading font labels stay on the same line as their dropdowns (inline token field CSS specificity fix).

## 2026-09-13T00:32 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content Branding panels: restore Buttons rows (Corners/Borders/Density each keep label + control inline; Pill visible again); Playlist Style: label; Panels/Typography labels end with `:`; drop Playlist hints.

## 2026-09-13T00:28 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Typography: drop helper hints; role pickers are colour chips only (role name stays in title/aria).

## 2026-09-13T00:22 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Panels: drop Pill corners (legacy Pill → Shaved); Border colour role chip (`roles.panel_border`); remove Panels helper hints.

## 2026-09-13T00:15 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Buttons Active role paints the selected content-tab state (preview Active chip + `/play` `.content-toggle button.active`), not only hover.

## 2026-09-13T00:12 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Buttons: Outline/Fill/Active colour chips on row 2; Active role drives hover fill (`roles.button_active` → `--role-button-active`).

## 2026-09-13T00:09 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Buttons Outline/Fill pickers are colour chips only (role name stays in title/aria).

## 2026-09-13T00:08 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Buttons panel: Style + Outline + Fill on one row; Corners + Borders on the next; Density stays below.

## 2026-09-13T00:04 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Buttons role labels shortened to Outline: / Fill:.

## 2026-09-13T00:02 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Buttons panel: drop helper hints; labels use trailing colons; Outline/Fill colour pickers sit on the same line as their labels.

## 2026-09-12T23:58 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Buttons density padding is uniform Dense→Spacious: 2px → 8px (2 / 4 / 5 / 7 / 8); gap matches pad; min-height = 20 + 2×pad.

## 2026-09-12T23:55 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Buttons density uses the same Dense→Spacious scale as Typography (1 / 1.1 / 1.2 / 1.3 / 1.4) to scale pad/min-height/gap.

## 2026-09-12T23:50 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Colour roles: operators assign Primary/Secondary/Main text/Muted/Panels to headings, body, blockquote, and button outline/fill via compact swatches. Soft fill = 50% of Fill colour. Panel Live preview shows H4, emphasis, lists, blockquote, inline code, hr, and links. Colours hint no longer claims Secondary always drives headings.

## 2026-09-12T23:30 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Content Live preview: section caption says **Panels**; link samples use higher-specificity styles so Default / Hover / Visited show distinct brand link colours inside the Panel.

## 2026-09-12T23:20 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- One Panel model: Content → Panels controls dim/blur/corners/border/density on the frosted boxes behind playlists, lyrics, pages, gallery, and login. Live preview shows one Panel with typography and links inside (no nested “Panel glass” / second type box). Shaved panel corners = 10px; border default None.

## 2026-09-12T22:55 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Typography density line-heights set to 1 / 1.1 / 1.2 / 1.3 / 1.4 (Dense→Spacious).

## 2026-09-12T22:50 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content Live preview: Playlist selector sample sits under Buttons (matches editor panel order).

## 2026-09-12T22:45 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Typography density scale tightened (Dense line-height 1 → Spacious 1.55). Content Live preview: no shell-header padding; link samples sit inside the richtext panel.

## 2026-09-12T22:40 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Content tab: order is Buttons, Playlist selector, Panels, Typography. Panels and Typography gain the same Dense→Spacious density control (panel padding/gap; typography line-height/block gap).

## 2026-09-12T22:30 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Content tab: rename Content chrome → **Buttons**; Playlist selector is its own panel. Order: Playlist selector, Buttons, Panels, Typography.

## 2026-09-12T22:25 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Content tab: rename Readability → **Panels**; order is Content chrome, Panels, Typography.

## 2026-09-12T18:00 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Playlist selector moves from Player chrome to Content chrome (controls + Live preview sample). Player chrome keeps cover reflection and Beggars banquet.

## 2026-09-12T17:55 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Live preview backdrop is flush (no inset padding, margin, border, or rounded corners on the shell chrome / preview frame).

## 2026-09-12T17:50 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Live preview drops the Media player|Content toolbar; Common|Player|Content editor tabs drive the preview surface.

## 2026-09-12T17:45 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Split brand glass: Common → Backdrop dim; Player / Content each have Panel dim + blur (`player_panel_*` / `content_panel_*`). Legacy `panel_dim` / `panel_blur` migrate into both. Transport uses player vars; playlists/lyrics/pages/gallery/login use content vars.

## 2026-09-12T17:35 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding editor groups panels under Common | Player | Content subnav (Common: Base info, Colours, Media; Player: Player chrome; Content: Typography, Readability, Content chrome). Tab choice persists; Player/Content tabs sync the matching Live preview.

## 2026-09-12T17:20 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Hide Storage id from Branding and Playlists Base info. Operators edit names and playlist slugs; storage ids stay unique, stable, and travel with PCF/PBF (migrate APIs remain for support, not the editor).

## 2026-09-12T17:15 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding control toggles (Content chrome, playlist selector) use the same segmented control style as Live preview Media player | Content.

## 2026-09-12T17:12 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Live preview shell chrome fills the sticky column height so background image/video covers the full panel, not just content height.

## 2026-09-12T17:10 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Live preview sticky column fills the viewport height (`100vh − 24px`) so Media player / Content use the full vertical estate while scrolling the form.

## 2026-09-12T17:05 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content chrome Idle|Hover|Active sample sits on the shell (outside Panel glass), matching `.content-toggle` on /play.

## 2026-09-12T17:00 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content chrome live sample labels are Idle | Hover | Active (helper line removed).

## 2026-09-12T16:55 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content chrome button corners use fixed px again (`0` / `6` shaved / `999` pill) instead of `%`, so Shaved stays a small soft corner at every density.

## 2026-09-12T16:45 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Content chrome uses named toggle presets only (Outline/Soft fill/Solid, Square/Shaved/Pill, Thin/Normal/Fat, Dense→Spacious). Live preview: desktop side-by-side note; Media player|Content under the header; Content sample shows Playlists/Lyrics/Pages (idle/hover/active); Typography section holds text + links. Density pads the nav buttons only.

## 2026-09-12T16:20 (offset unknown) — v0.8.48 build 467 — Historical changes

Version evidence: recording commit `fdaea2f29bf9`; deployment date is not inferred.

- Branding Live preview splits into two surfaces toggled beside the header: **Media player** (cover, transport, playlist selector) and **Content** (content chrome, panel glass, typography, links). Mode persists in localStorage; focusing Content chrome or Player chrome auto-switches the matching preview.

## 2026-09-12T16:05 (offset unknown) — v0.8.47 build 466 — Historical changes

Version evidence: recording commit `2eb83d53ec08`; deployment date is not inferred.

- SESSION-HANDOFF points at Branding preview focus (**build 465**).

## 2026-09-12T16:00 (offset unknown) — v0.8.47 build 465 — Historical changes

Version evidence: recording commit `68450de957a4`; deployment date is not inferred.

- Branding live preview: scrollable sticky frame; Content chrome sample moved up under the player chrome; focusing/adjusting Content chrome fields scrolls and briefly highlights that sample so operators can see style/radius/density changes.

## 2026-09-12T15:45 (offset unknown) — v0.8.47 build 464 — Historical changes

Version evidence: recording commit `12dfe4f6126a`; deployment date is not inferred.

- Content chrome controls: Branding section for `#content-container` (Outline/Filled/Soft, 0–50% corner roundness, border width, Minimal/Compact/Normal density). Media player transport stays platform-styled. Docs updated; mediaplayer skins remain a future sellable add-on.

## 2026-09-12T15:25 (offset unknown) — v0.8.47 build 464 — Historical changes

Version evidence: recording commit `12dfe4f6126a`; deployment date is not inferred.

- Record future **mediaplayer skins** as a sellable add-on once `#mediaplayer` vs `#content-container` styling is fully separable; next branding work is **content chrome controls** (not skins). Docs: PLATFORM-MODEL, ROADMAP, TODO, SESSION-HANDOFF.

## 2026-09-11T22:00 (offset unknown) — v0.8.46 build 463 — Historical changes

Version evidence: recording commit `060343e58e44`; deployment date is not inferred.

- Brand colour honesty Phase 1: glass panels use Panels colour × Panel dim (`--panel-fill`) instead of black scrim; idle tabs/artist/secondary copy use muted text; page-content link hover wired; `#mediaplayer` layout stays platform-owned while both containers share the colour scheme. Phase 2 (later): separate Player vs Content button stylers.

## 2026-09-11T21:20 (offset unknown) — v0.8.46 build 462 — Historical changes

Version evidence: recording commit `46479e9cb548`; deployment date is not inferred.

- Policy correction: do **not** fake Visual originals by copying masters into `original/`. Original stays as-uploaded provenance only; recover catalogue from masters into the registry/pool, leave missing originals missing (PCF is masters-only).

## 2026-09-11T21:05 (offset unknown) — v0.8.46 build 461 — Historical changes

Version evidence: recording commit `9a534539c7bf`; deployment date is not inferred.

- Restore missing Visual originals from durable masters (copy master → `media/visual/original/` when original is gone). Publish / Refresh / Repair catalogue re-registers orphan masters and re-seeds originals. Likely gap: PCF/PBF are masters-only and heal previously refused to invent originals from remuxed masters.

## 2026-09-11T20:40 (offset unknown) — v0.8.46 build 460 — Historical changes

Version evidence: recording commit `d3bf4b8e416a`; deployment date is not inferred.

- Recover uncatalogued Visual masters: scan `media/visual/master/` for `ast_*` files missing from the registry, re-register them, and rebuild the Files → Visual index (Publish / Refresh site files / Repair catalogue). Originals may stay at 15 while masters return to the pool — bytes were never deleted.

## 2026-09-11T20:15 (offset unknown) — v0.8.46 build 459 — Historical changes

Version evidence: recording commit `34445fad0af5`; deployment date is not inferred.

- Files → Brand assets: **Orphans** no longer dumps every track cover (only brand-eligible rows). Empty Brand libraries heal from shell slots + brand-eligible registry ownership on seed/build. Branding save keeps slot `asset_ids` when a delivery path is temporarily empty (stops wiping library membership).

## 2026-09-11T18:25 (offset unknown) — v0.8.45 build 458 — Historical changes

Version evidence: recording commit `5507e62d72fe`; deployment date is not inferred.

- Settings → Sharing preview only shows a share image that exists on disk (no stale `card.png` label from missing delivery URLs).

## 2026-09-11T18:20 (offset unknown) — v0.8.45 build 457 — Historical changes

Version evidence: recording commit `fe60e667c6fc`; deployment date is not inferred.

- Deeper Spandexual heal: Visual delivery can read Brand shell bytes from `media/special/`; shell resolve/sync no longer re-inject missing delivery URLs; brand heal materializes special→master then rebuilds delivery; Hide demo accepts operator playlists with entries (not only campaign.tracks[]); playlist publish marks changed when covers were healed.

## 2026-09-11T18:10 (offset unknown) — v0.8.44 build 456 — Historical changes

Version evidence: recording commit `e92986582018`; deployment date is not inferred.

- Player/publish cover URLs must exist on disk (no stale registry 404s). Publish clears unplayable sticky covers and rebuilds Visual delivery when possible; brand shell heal rebuilds missing delivery for shell asset ids before falling back.

## 2026-09-11T18:00 (offset unknown) — v0.8.43 build 455 — Historical changes

Version evidence: recording commit `8f8ebe69dc12`; deployment date is not inferred.

- Catalogue stage no longer fails publish on orphan Visuals with no master/original bytes (warn + skip). `bandpromo_visual_working_path` falls back to unified/legacy original so missing masters can rematerialize when provenance still exists.

## 2026-09-11T17:55 (offset unknown) — v0.8.42 build 454 — Historical changes

Version evidence: recording commit `68a4aa84abb1`; deployment date is not inferred.

- Publish preflight calls `bandpromo_content_autofix_sync_campaigns` (fixes undefined `…_sync_releases` warning). Track covers: heal sticky assigned Visuals with missing delivery/master (fall back to original, re-extract from FLAC when orphaned). Build log gains **Copy log** like Repair log.

## 2026-09-11T17:25 (offset unknown) — v0.8.41 build 453 — Historical changes

Version evidence: recording commit `33383609d640`; deployment date is not inferred.

- Player: campaign/playlist switches use soft navigation (no full reload) and skip re-applying the same brand chrome; first load no longer re-paints SSR brand/tabs. Page tabs prefer document **Player tab** `label` over operator **Page name**; PCF import persists `label` on page documents.

## 2026-09-11T15:50 (offset unknown) — v0.8.40 build 452 — Historical changes

Version evidence: recording commit `fa49b5344367`; deployment date is not inferred.

- Session handoff notes published hotfix **v0.8.40 build 451**.

## 2026-09-11T15:48 (offset unknown) — v0.8.40 build 451 — Historical changes

Version evidence: recording commit `0053ea5073fa`; deployment date is not inferred.

- Fix campaign purge/delete: call `bandpromo_campaign_collect_asset_ids` (typo had doubled `campaign_campaign_…` and fatally undefined).

## 2026-09-11T15:42 (offset unknown) — v0.8.40 build 450 — Historical changes

Version evidence: recording commit `709db3046fe0`; deployment date is not inferred.

- Published **v0.8.40 build 449** (`v0.8.40-build-449`): PCF/PBF import-as-job, `campaign_id` ownership hard cut, Ready SHA pending for large exports.

## 2026-09-09T17:40 (offset unknown) — v0.8.40 build 449 — Historical changes

Version evidence: recording commit `8da082fc439d`; deployment date is not inferred.

- Container ownership hard cut: match/write via `campaign_id` helpers (PCF remap, duplicate, demo hide, admin playlist filter, visual membership, retarget, delete exclusivity). Central reader still accepts legacy container `release_id` until the v0.9 fleet cut; no scattered dual-read shims. Asset catalogue-home field stays `release_id`.

## 2026-09-09T17:25 (offset unknown) — v0.8.40 build 449 — Historical changes

Version evidence: recording commit `8da082fc439d`; deployment date is not inferred.

- PCF export/import ownership matching uses `campaign_id` (with legacy `release_id` fallback). Playlists/galleries/pages that only had `campaign_id` were previously omitted from exports — re-export affected campaigns after this fix.

## 2026-09-09T16:55 (offset unknown) — v0.8.40 build 449 — Historical changes

Version evidence: recording commit `8da082fc439d`; deployment date is not inferred.

- Large PCF/PBF imports no longer run in the final upload request: chunks append while uploading, then the last chunk queues a Backup **Jobs** import (same pattern as site-backup import) so the browser is not left with “Upload interrupted…”. Leave System → Backup open until status is Imported.

## 2026-09-09T15:45 (offset unknown) — v0.8.40 build 449 — Historical changes

Version evidence: recording commit `8da082fc439d`; deployment date is not inferred.

- Large Ready PCF/PBF jobs show **SHA pending…** and finish the archive checksum in a background CLI worker (so multi-GB SHA no longer blocks Ready or restarts the export). Remixes-sized jobs from older builds may already show SHA.

## 2026-09-09T15:15 (offset unknown) — v0.8.39 build 448 — Historical changes

Version evidence: recording commit `1146799cc301`; deployment date is not inferred.

- Fix PCF/PBF “restart after finish”: marking Ready no longer SHA-256s multi-GB archives (or Jobs list), and Ready is committed before plan cleanup — a host kill mid-hash no longer wipes the plan and restarts checksum+pack.

## 2026-09-09T15:10 (offset unknown) — v0.8.39 build 448 — Historical changes

Version evidence: recording commit `1146799cc301`; deployment date is not inferred.

- PCF/PBF packing orders entries **smallest-first** and batches small-file flushes so tiny JSON/JPG are not appended one-by-one onto a multi-GB archive (that made each add slower). Mid-flight plans re-order remaining files once.

## 2026-09-09T14:35 (offset unknown) — v0.8.39 build 447 — Historical changes

Version evidence: recording commit `f6d3b5453939`; deployment date is not inferred.

- Fix Backup Jobs empty after queue: list jobs before any export slice (nested continue/status was killing list responses on limited hosts); show queued job immediately; continue packing after the JSON response.

## 2026-09-09T14:25 (offset unknown) — v0.8.39 build 446 — Historical changes

Version evidence: recording commit `f478607df61f`; deployment date is not inferred.

- PCF/PBF exports are sliced (~15s) and resumed on each Backup Jobs poll so limited shared hosts can finish multi-hundred-MB campaigns without raising PHP/FPM timeouts. Leave System → Backup open while large exports run.

## 2026-09-09T14:10 (offset unknown) — v0.8.39 build 445 — Historical changes

Version evidence: recording commit `a5fed8d4f08b`; deployment date is not inferred.

- PCF/PBF export: flush ZipArchive in chunks while packing (store already-compressed media) so Jobs no longer hang at Closing… with 0 B; size and progress update as the archive grows on disk.

## 2026-09-09T14:00 (offset unknown) — v0.8.39 build 444 — Historical changes

Version evidence: recording commit `cca35f7cc885`; deployment date is not inferred.

- Backup Jobs: streaming checksums with byte progress (no silent hang on one large file); Cancel for building/queued jobs; stale `building` TTL shortened to 10 minutes now that heartbeats continue mid-file.

## 2026-09-09T13:40 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Backup Jobs: heartbeat + progress during PCF/PBF/site builds; auto-fail stale `building` jobs after 30 minutes without heartbeat (HITZ Remixes orphan); Jobs UI shows progress; delete reaps stale building first.

## 2026-09-09T12:55 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Brand preview: treat dim/blur `0` as valid (stop `0 || 72` fallback that kept panels dark at 0%).

## 2026-09-09T12:50 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Branding live preview: show Backdrop dim as shell overlay (`::before`); Panel dim drives preview glass fills separately (match player split).

## 2026-09-09T12:45 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Brand readability: split Backdrop dim (shell overlay only) from Panel dim (content panel fill) so raising backdrop no longer double-darkens panels; legacy brands seed panel_dim from backdrop_dim until saved separately.

## 2026-09-09T12:25 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Fix campaign page tabs: read page `campaign_id` (not emptied legacy `release_id`) when building player tabs; syncCampaignPageTabs respects ownership. Campaign logo strip: larger 2:1 chips, clearer active vs selectable states.

## 2026-09-09T12:05 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Campaign navigator chrome re-lock: campaign logo strip moves into Playlists panel (share row with playlist selector on wide; stack on narrow); remove tab-row Campaigns opener; header logo stays static identity; quiet player copy (a11y labels only); wide ~2:1 campaign chips vs ~1:1 playlist covers.

## 2026-09-08T18:30 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Campaign navigator chrome re-lock: static logo (identity only); **Campaigns** opener first in content-toggle opens picker; remove logo cover-flow.

## 2026-09-08T13:30 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Implement Player Campaign navigator: logo cover-flow, campaign-scoped playlist selector (hide when one playlist), localStorage memory, hard-cut `/play/{campaign}/{playlist}/{track}` routes (delete playlist-first paths), admin URL hint update.

## 2026-09-08T13:25 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Campaign navigator: remove padding on `.campaign-coverflow`.

## 2026-09-08T13:15 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Campaign navigator: active logo uses full height with natural aspect ratio (stands out from small side chips); drop forced square 120×120 sizing.

## 2026-09-08T12:55 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Lock Player Campaign navigator policy (logo cover-flow; campaign → playlists; single-campaign / single-playlist collapse; localStorage; `/play/{campaign}/{playlist}/{track}` hard cut). Project policy: no speculative fallbacks — ask before dual-read/compat shims ([AGENTS.md](AGENTS.md), [PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-09-07T15:20 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- Defer continuous-album / start-precision handoff to later presentation work (after management is solid): TODO + FEATURES + ROADMAP; document causes and non-goals in DELIVERY-ARCHITECTURE.

## 2026-09-07T01:00 (offset unknown) — v0.8.39 build 443 — Historical changes

Version evidence: recording commit `297c84f9b5b2`; deployment date is not inferred.

- MARKETING-STRATEGY: add research note on how Instagram, Facebook, X, and TikTok drive traffic back to bandPromo (router model, platform cheat sheet, social-helper sequencing — Meta first).

## 2026-09-05T10:30 (offset unknown) — v0.8.37 build 442 — Historical changes

Version evidence: recording commit `00fa60302549`; deployment date is not inferred.

- Lock timed Lyrics/Notes policy: registry Markdown cue list; still ignores times / living uses times; `.srt` interchange; USLT from still projection. Implementation deferred — evaluate later ([PLATFORM-MODEL.md](PLATFORM-MODEL.md)).

## 2026-09-05T10:20 (offset unknown) — v0.8.37 build 442 — Historical changes

Version evidence: recording commit `00fa60302549`; deployment date is not inferred.

- Timed Lyrics/Notes exploration: prefer one registry Markdown cue list (still ignores times; living uses times); USLT export from still projection; `.srt` as interchange — not a second operator-edited body.

## 2026-09-05T10:10 (offset unknown) — v0.8.37 build 442 — Historical changes

Version evidence: recording commit `00fa60302549`; deployment date is not inferred.

- Timed Lyrics/Notes: tester suggestion only — explore SubRip `.srt` (vs LRC / WebVTT); move out of v0.8 “in progress” into open explorations; capture comparison in PLATFORM-MODEL.

## 2026-09-03T12:05 (offset unknown) — v0.8.37 build 442 — Historical changes

Version evidence: recording commit `00fa60302549`; deployment date is not inferred.

- Docs: FEATURES lists Lyrics ↔ Notes (shipped) and timed/synced cues under Planned; retire present-tense “Google Drive working copy” — document a standard checkout with in-tree `.git`.

## 2026-08-31T21:10 (offset unknown) — v0.8.37 build 441 — Historical changes

Version evidence: recording commit `972735fae4c1`; deployment date is not inferred.

- Identity + Base fallthrough: playlist/campaign brand fallthrough uses install Base (not `bandpromo-default`); player shell inherit keys off `BANDPROMO_ACTIVE_BRAND_ID`; Catalogue suggests/stamps playlist ownership from unanimous tracks; campaign duplicate keeps slug-based playlist ids; editable brand/playlist storage-id migrate + unique titles.

## 2026-08-31T20:25 (offset unknown) — v0.8.37 build 440 — Historical changes

Version evidence: recording commit `5fba2a654ba9`; deployment date is not inferred.

- Hotfix **v0.8.37 build 440**: remove stray duplicate return after `bandpromo_brand_admin_registry_entries` that caused a PHP parse error (HTTP 500 blank site after Site update to 439).

## 2026-08-31T20:20 (offset unknown) — v0.8.36 build 439 — Historical changes

Version evidence: recording commit `2bd8472a3393`; deployment date is not inferred.

- Hotfix **v0.8.36 build 439**: hide bandPromo demo campaign also omits demo Pages and non-Base demo Brands (Branding + PBF export); shell media only stays for Base / non-demo brand refs.

## 2026-08-31T20:15 (offset unknown) — v0.8.36 build 439 — Historical changes

Version evidence: recording commit `2bd8472a3393`; deployment date is not inferred.

- Hide bandPromo demo campaign: also omit demo-owned Pages and non-Base demo Brands (Branding + PBF export); shell media only stays when Base / non-demo brands still reference it. Aligns PORTABILITY with unused-only hide.

## 2026-08-31T19:55 (offset unknown) — v0.8.36 build 439 — Historical changes

Version evidence: recording commit `2bd8472a3393`; deployment date is not inferred.

- Fleet: build 438 live on bandpromo.site, hitz.no, spandexualtension.com. Twisted Chronicles paused (reinstall at v0.9). Spandexual Tension takes the traditional band / release-sequence persona; USE-CASES/TODO/ROADMAP/AGENTS updated.

## 2026-08-31T15:00 (offset unknown) — v0.8.36 build 439 — Historical changes

Version evidence: recording commit `2bd8472a3393`; deployment date is not inferred.

- Checkpoint **v0.8.36 build 438**: transfer integrity library, PBF export/import, Backup Jobs UX (delete confirm, clearer queue toasts, native download fix), developer-only Audit/Security, v0.8 exit gate + OPERATOR-MESSAGING docs.

## 2026-08-31T14:25 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Jobs download: start native browser save on click (async blob save was silently blocked); clearer queued toasts name export type and Jobs location.

## 2026-08-31T14:15 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Lock v0.8 exit gate and v0.9 deferrals in TODO/ROADMAP/USE-CASES/SESSION-HANDOFF: Campaign navigator mandatory before new testers; OMP + Content AI → v0.9; new OPERATOR-MESSAGING.md. Developer-only System → Audit/Security (UI redirect + security-sanity API guard).

## 2026-08-31T13:00 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- System → Backup Jobs: job feedback (queue/build/import/download/delete) uses admin toasts instead of a persistent status line under the table.

## 2026-08-31T12:50 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- System → Backup Jobs: confirm before deleting a job (modal matching gallery/playlist delete pattern; shows job type label).

## 2026-08-30T21:45 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Transfer integrity library: shared `http-stream.php` + `chunked-upload.php`; Jobs/PCF/PBF/Files/site-backup use one upload/download contract; Ready jobs store SHA-256; verified JS downloads refuse truncated files; PCF/PBF/backup manifests carry `file_digests` and import verifies them.

## 2026-08-30T12:50 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Fix Jobs download truncation for `.pbf`/`.pcf`: stream via `readfile`, disable Accept-Ranges (PHP built-in + Range retries were cutting archives; ZipArchive status 35 = truncated). Import error now says to re-download and match the Jobs size.

## 2026-08-30T12:45 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Ship **Portable Brand File (`.pbf`)**: brand-only export/import (masters + registry subset), Backup tab Export/Import cards with Refuse/Overwrite/Skip/AsNew, Jobs **Download .pbf**. Lock policy in PORTABILITY/TODO/PLATFORM. Polish Backup copy (spell out Portable Campaign File; outcome-first backup labels).

## 2026-08-30T12:15 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- Portability discussion: recommend **Portable Brand File (`.pbf`)** as a sibling of Portable Campaign File (`.pcf`) for brand-only handoff; capture Backup-tab operator copy debt (always spell out PCF; backup labels by outcome, not paths).

## 2026-08-26T14:30 (offset unknown) — v0.8.36 build 438 — Historical changes

Version evidence: recording commit `d59d3fd2348f`; deployment date is not inferred.

- TODO/ROADMAP/USE-CASES: gallery multi-select confirmed shipped; add Brand export/import, Admin panel consistency pass, and HITZ player Campaign navigator (campaign → playlists) as policy-to-lock items.

## 2026-08-24T20:15 (offset unknown) — v0.8.35 build 437 — Historical changes

Version evidence: recording commit `a20ba0f88ad1`; deployment date is not inferred.

- Repair catalogue: Copy log button for the Repair log panel; validation refresh uses playlist-scan validation-only mode so Apply no longer fails with “Could not resolve PHP CLI for player playlist publish” on shared hosts.

## 2026-08-24T16:10 (offset unknown) — v0.8.35 build 436 — Historical changes

Version evidence: recording commit `771c5249383b`; deployment date is not inferred.

- Repair catalogue writes a live log to `log/catalog-repair.log` (step start/finish, errors, PHP timeout/abort). Developer Repair log panel polls it during Preview/Apply so host timeouts show the last step instead of a blank failure.

## 2026-08-24T16:00 (offset unknown) — v0.8.35 build 436 — Historical changes

Version evidence: recording commit `771c5249383b`; deployment date is not inferred.

- Repair catalogue Apply no longer remuxes every visual master to write tags (that killed shared-host requests after Preview listed dozens of heals). Apply invents missing title/date in the registry in PHP; video tag write stays on single-asset save. Timeout errors keep the last Preview list instead of a blank “Catalogue repair failed”.

## 2026-08-24T12:15 (offset unknown) — v0.8.35 build 435 — Historical changes

Version evidence: recording commit `3a5db9c8fb64`; deployment date is not inferred.

- Repair catalogue Preview is honest: playlist links compare campaign_id (not stripped release_id), visual prepare no longer nags about missing originals when masters exist, ghost campaign tracks are dropped on Apply, orphan delivery deletes only count when the folder is actually gone, and every zero-change step shows “already up to date”. Status copy no longer warns that a healthy install can stay dirty.

## 2026-08-24T11:50 (offset unknown) — v0.8.35 build 435 — Historical changes

Version evidence: recording commit `3a5db9c8fb64`; deployment date is not inferred.

- Content autofix visual heal invents missing title (from original filename) and captured_at (from master mtime) when embeds are empty, writes them into registry display and master tags, and Preview no longer treats empty description alone as a change. Dual-write config Preview only counts a change when web-config actually drifts.

## 2026-08-24T11:30 (offset unknown) — v0.8.35 build 434 — Historical changes

Version evidence: recording commit `2c038c0d1e84`; deployment date is not inferred.

- Hide bandPromo demo campaign (unused-only): Settings checkbox flipped from Show catalogue to Hide campaign; hide no longer refuses when operator containers still use demo media — those assets stay visible with a soft warning; unused demo Audio/Visual leave Files/pickers; unused demo Brand shell hides when no Brand references it. Files → Brand assets pool respects the same filter.

## 2026-08-24T11:05 (offset unknown) — v0.8.35 build 434 — Historical changes

Version evidence: recording commit `2c038c0d1e84`; deployment date is not inferred.

- Remove redundant Files → Audio **R** (Release/Campaign) health chip; campaign membership stays in the Campaign column. Badges are C/A/T/D/L only.

## 2026-08-20T14:00 (offset unknown) — v0.8.35 build 434 — Historical changes

Version evidence: recording commit `2c038c0d1e84`; deployment date is not inferred.

- Track editor tags: Files → Audio health badges (C/A/T/D/L) read registry display again (stale playlist-validation no longer paints false red Artist/Title). Save writes master tags when on-disk tags lag behind registry so Artist/Title/Version round-trip correctly; save response prefers the submitted artist/title/version.

## 2026-08-20T12:20 (offset unknown) — v0.8.35 build 433 — Historical changes

Version evidence: recording commit `a81bdfecf97e`; deployment date is not inferred.

- Close remaining gaps: playlist ownership treats `primary` as unowned and infers from tracks; player brand falls back to Base not Active; canonical `campaign_id` (migrate-and-drop `release_id`) with `data/campaigns/` storage; orphan Visual delivery GC in Content autofix; `cntab=themes` → branding.

## 2026-08-20T10:55 (offset unknown) — v0.8.33 build 432 — Historical changes

Version evidence: recording commit `70ceef48d48b`; deployment date is not inferred.

- Fix track cover replacement reverting to the old image: request-scoped master inspect cache no longer rewrites `display.cover` during post-save playlist republish; sparse display refresh keeps an existing registry cover; player enrich prefers registry cover over a stale playlist payload cover.

## 2026-08-20T10:15 (offset unknown) — v0.8.32 build 431 — Historical changes

Version evidence: recording commit `b7832071e391`; deployment date is not inferred.

- Player shell brand binding: campaign effective brand now matches ownership inference; saving a campaign brand republishes owned playlists and syncs brand.release_id; playlist association republishes player payloads; player no longer falls back to install/Base logo/living when the playlist brand differs from Active.

## 2026-08-20T09:55 (offset unknown) — v0.8.32 build 430 — Historical changes

Version evidence: recording commit `0bbf2060c614`; deployment date is not inferred.

- Living background brand fix: do not keep install/Base living video when the playlist brand has an empty living slot; clear stale brand `assets[]` URLs when `asset_ids` are empty/unresolvable; player no longer keeps the previous playlist’s living background when brand styles are missing.

## 2026-08-20T09:45 (offset unknown) — v0.8.32 build 430 — Historical changes

Version evidence: recording commit `0bbf2060c614`; deployment date is not inferred.

- Shrink Stage 5 / `makePlaylists.py` full build to publish-only (all player playlist payloads). Drop the expensive one-playlist audio validation walk from publish; `validation-only` / playlist-scan still refreshes `data/validation/playlist-validation.json` after metadata saves.

## 2026-08-20T09:30 (offset unknown) — v0.8.32 build 429 — Historical changes

Version evidence: recording commit `4aa71a6c431d`; deployment date is not inferred.

- Clearer Stage 5 playlist build log: explain part 1 validates one selected playlist (with selection reason) and part 2 publishes player payloads for every playlist; stage label updated to match.

## 2026-08-20T09:25 (offset unknown) — v0.8.32 build 429 — Historical changes

Version evidence: recording commit `4aa71a6c431d`; deployment date is not inferred.

- Playlist association hotfix: campaign save associations called removed `bandpromo_playlist_set_release_id()`; use `bandpromo_playlist_set_campaign_id()` so Catalogue → Playlists drag-and-drop works again.

## 2026-08-20T09:22 (offset unknown) — v0.8.32 build 428 — Historical changes

Version evidence: recording commit `35773711318a`; deployment date is not inferred.

- Session handoff: HITZ brand-delete fix shipped as build 427; residual legacy strip still queued.

## 2026-08-20T09:20 (offset unknown) — v0.8.32 build 427 — Historical changes

Version evidence: recording commit `22e1d1103647`; deployment date is not inferred.

- Brand delete/rename hotfix: `manage-brand.php` accepts `?brand=` (editor was sending brand; PHP only read theme → “Theme id is required”); responses include `brands` / `active_brand_id` with theme aliases kept. `list-media.php` accepts `?campaign=` for Files pool filter.

## 2026-08-20T09:15 (offset unknown) — v0.8.32 build 426 — Historical changes

Version evidence: recording commit `4b5c897a9946`; deployment date is not inferred.

- HITZ hotfix: campaign association pools no longer stick on Loading (ID compare / script order); Available playlists/galleries/pages include containers stuck on invisible `primary` / Default release so Cleaning House can claim them; `editor-sort.js` loads before Content editors.

## 2026-08-19T23:00 (offset unknown) — v0.8.32 build 425 — Historical changes

Version evidence: recording commit `e13cb3633dd9`; deployment date is not inferred.

- Admin editor refactor complete (build 425): Phase 3 `page-editor.css` leftover (`release-*` → `campaign-*`, `#campaignEditorLayout`); remove dead `bandpromoReleasesCatalog` fallback; Phases 3–4 + campaign autosave fix shipped.

## 2026-08-19T22:50 (offset unknown) — v0.8.32 build 425 — Historical changes

Version evidence: recording commit `e13cb3633dd9`; deployment date is not inferred.

- Campaign settings autosave revert fix: `manage-campaign.php` PATCH returned `releases` but the editor only refreshed `data.campaigns`, so blur-save re-synced stale titles; editor now accepts both keys and PHP emits `campaigns` alias.

## 2026-08-19T22:45 (offset unknown) — v0.8.32 build 425 — Historical changes

Version evidence: recording commit `e13cb3633dd9`; deployment date is not inferred.

- Admin editor Phase 4: shared `editor-unsaved-modal.js` + `#contentUnsavedModal` for Catalogue/Playlist/Gallery/Branding leave/switch prompts; Catalogue gets `bandpromoContentSaveUi` (`#campaignSaveBtn`) with settings dirty state + inline auto-save status; Gallery/Branding settings auto-save gains `settingsSaveQueued`; manual gallery/brand saves show success toasts.

## 2026-08-19T22:15 (offset unknown) — v0.8.32 build 425 — Historical changes

Version evidence: recording commit `e13cb3633dd9`; deployment date is not inferred.

- Admin editor Phase 3 finish: rename remaining `player-layout-*` panel chrome to `split-editor__*`, `playlist-editor` list container to `split-editor__track-list`, `page-pool-panel-body`/`page-pool-status` to `registry-panel-*`, list empty/remove/lock helpers to `editor-empty`/`editor-remove-btn`/`editor-row--active`; drop dead `.container-pool-layout` CSS.

## 2026-08-19T22:00 (offset unknown) — v0.8.32 build 424 — Historical changes

Version evidence: recording commit `d2eeb14eadde`; deployment date is not inferred.

- Editor/picker sort: shared `editor-sort.js`; available track pools sort A–Z by artist/title (not master filename or release grouping); campaign/playlist/association container pools sort by title; associated campaign tracks keep manual document order.

## 2026-08-19T21:50 (offset unknown) — v0.8.32 build 423 — Historical changes

Version evidence: recording commit `2f204f4eb665`; deployment date is not inferred.

- Campaign track save hotfix: `save-campaign-tracks.php` accepts `?campaign=` (was defaulting to invisible `primary` so drops never stuck); reject primary bucket saves; `manage-campaign.php` and `get-campaign-preview-section.php` accept `campaign` query param to match the editor.

## 2026-08-19T21:40 (offset unknown) — v0.8.32 build 422 — Historical changes

Version evidence: recording commit `68764565d6df`; deployment date is not inferred.

- Build 422 one-shot migration: orphan audio uploads stuck on invisible `primary` / Default release (clears primary track list + stale registry tags); runs automatically after Site update, via Content autofix preview/apply, and on bootstrap; marker `data/install/migrations/orphan-primary-uploads-b422.json` prevents re-run. Files → Audio listing ignores primary membership so operators see Orphan.

## 2026-08-19T20:50 (offset unknown) — v0.8.32 build 421 — Historical changes

Version evidence: recording commit `91bdbacbc42d`; deployment date is not inferred.

- Login/player hotfix: restored brand shell/CSS helpers lost in Phase 1 merge (`bandpromo_brand_render_css_for_id`, `bandpromo_brand_render_css_for_document`, `bandpromo_brand_resolve_active_shell_slot`, `bandpromo_brand_player_shell_assets`); player playlist brand_styles again includes shell asset URLs.

 restored missing `bandpromo_brand_css_variables()` / `bandpromo_brand_player_styles_for_ids()` in brand-storage (lost during theme→brand merge), fixed asset-registry repair call (`bandpromo_campaign_repair_catalog_release_ids`), and updated Python build scripts (`makePlaylists.py`, `playlistPreview.py`, `initialSiteSeed.py`) to use campaign naming with `release_id` registry fallback; `get-playlist-preview.php` accepts `campaign` query param.
 removed dual-alias emitters/selectors for content editors (`playlist-editor-row`→`editor-row`, `page-pool-*`→`registry-*`, `content-editor-card`→`editor-card`, `player-layout-editor`→`split-editor`, drag/placeholder/focus state classes). JS, admin.php, admin.css, and page-editor.css now use canonical names only; `page-pool-panel-body`/`page-pool-status` layout helpers retained pending a later registry-panel rename.

## 2026-08-19T20:45 (offset unknown) — v0.8.32 build 417 — Historical changes

Version evidence: recording commit `a16cb2c23d2e`; deployment date is not inferred.

- Inline-style cleanup pass (Content editor scope): replaced hardcoded inline error/status/display spacing styles in `campaign-editor.js`, `brand-editor.js`, `admin.js`, and Content-tab `admin.php` blocks with semantic classes in `admin.css` (`admin-centred-note*`, `upload-status-*`, `gallery-error-*`, campaign delete mode/layout helpers). Remaining inline styles in these files are now data-driven dynamic values (CSS vars/backgrounds/progress) rather than fixed presentation constants.

## 2026-08-19T20:38 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `5821435fd098`; deployment date is not inferred.

- Registry alias hardening: shared `editor-registry-list` action-button class expansion now maps legacy↔new in both directions (`page-pool-*-btn` and `registry-btn--*`), and editor call-sites now prefer `registry-btn--*` while auto-including legacy class names for backwards-compatible selectors.

## 2026-08-19T20:31 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Completed additive registry-button alias rollout: shared action-button renderer now auto-adds `registry-btn--*` aliases from legacy `page-pool-*-btn` classes; hardcoded delete/lock buttons now include registry aliases; click handlers across Campaign/Pages/Branding/Gallery/Playlist accept both old and new button classes; CSS now styles `registry-btn--edit|delete|duplicate|lock` and active-lock states in parallel with legacy selectors.

## 2026-08-19T20:21 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Added page editor CSS aliases for registry naming (`.registry-row`, `.registry-row-actions`) alongside existing `.page-pool-row*` rules, keeping styling stable during the additive class migration.

## 2026-08-19T20:18 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Phase 3 compatibility sweep continued: remaining Campaign and Playlist interaction selectors now accept both legacy and new row classes (`.playlist-editor-row` + `.editor-row`) for click/drag/order paths; selection/focus toggles now apply/remove both class families to keep UI state in sync during additive rename rollout.

## 2026-08-19T20:12 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Phase 3 compatibility pass expanded: `admin.php` editor cards/layout wrappers now include additive `editor-card`/`split-editor` classes; `content-admin.js` and `admin.js` now emit dual row/selection/placeholder/drag-handle classes (`playlist-editor-*` + `editor-*`) and accept both selectors during drag/select handling.

## 2026-08-19T20:04 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Phase 3 low-risk compatibility pass started: shared registry rows now emit both legacy and new class names (`playlist-editor-row` + `editor-row`, `page-pool-row` + `registry-row`, selected state aliases), admin CSS now styles both naming schemes in parallel (`editor-row`, `editor-row--selected`, `editor-placeholder`, `editor-drag-handle`, `split-editor`, `editor-card` aliases), and Campaign track/association rows emit dual classes for forward-safe CSS migration.

## 2026-08-19T19:55 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Phase 2 migration continued: `page-editor.js` and `brand-editor.js` now use shared `editor-lifecycle.js` and `editor-registry-list.js`; both editors also gained init guards to prevent duplicate event binding on repeated script loads.

## 2026-08-19T19:48 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign associations regression fix: `get-campaign-associations.php` and `save-campaign-associations.php` now accept `campaign` (with legacy `release` fallback) and return `campaign_id` plus legacy `release_id`, restoring Playlists/Galleries/Pages association tabs in Campaign editor.

## 2026-08-19T19:42 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign editor Tracks regression fixes: `get-campaign-preview.php` now accepts `campaign` query param (with `release` fallback), and campaign editor startup now resolves selected campaign from URL (`campaign`/`release`) with a safe registry fallback to `get-campaigns.php` when inline release catalogues are empty.

## 2026-08-19T19:33 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign editor stability fix: guard against duplicate Campaign editor initialisation by marking `#campaignEditorCard` after first bind pass, preventing double event handlers that can cause repeated tab actions and inconsistent Tracks state.

## 2026-08-19T19:28 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign editor associations: added shared range-selection state per association kind (playlists/galleries/pages) to support multi-select available rows and multi-item drag/drop/import into campaign ownership lists.

## 2026-08-19T19:22 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign editor Phase 3 (tracks): replaced local available/active multi-select state with shared `editor-range-selection.js` (`rangeSelection`) for click/Ctrl/Shift selection and drag selection persistence.

## 2026-08-19T19:15 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign Base info fixes: campaign brand selector now loads from `get-brands.php`/`get-brand.php` (previous legacy theme endpoints were 404), and campaign metadata form layout now enforces full-width Blurb/Long description rows instead of side-by-side wrapping.

## 2026-08-19T18:45 (offset unknown) — v0.8.32 build 416 — Historical changes

Version evidence: recording commit `605cba2b62b4`; deployment date is not inferred.

- Campaign editor migration continued: Phase 1 wired shared `editor-lifecycle.js` for pool/edit transitions and close handling, and Phase 2 switched Campaign pool list rendering to shared `editor-registry-list.js` while preserving lock/export/duplicate/edit/delete controls.

## 2026-08-19T18:35 (offset unknown) — v0.8.32 build 415 — Historical changes

Version evidence: recording commit `e67941d0f27a`; deployment date is not inferred.

- Session end checkpoint: branding API payload migration compatibility shipped (`brands`/`brand_id`/`active_brand_id` with legacy theme aliases), bump build for tester release package.

## 2026-08-19T18:30 (offset unknown) — v0.8.32 build 415 — Historical changes

Version evidence: recording commit `e67941d0f27a`; deployment date is not inferred.

- Branding API compatibility fix: `get-brands.php`, `get-brand.php`, and `set-active-brand.php` now expose `brands` / `active_brand_id` / `brand_id` for migrated editors while still returning legacy `themes` / `active_theme_id` / `theme_id` keys for backwards compatibility.

## 2026-08-19T18:25 (offset unknown) — v0.8.32 build 414 — Historical changes

Version evidence: recording commit `da9fb6251b2a`; deployment date is not inferred.

- Checkpoint fixes for Content editors after terminology migration: restored Playlist preview endpoint filter call (`bandpromo_playlist_normalize_campaign_filter`), aligned Catalogue API payload key with Campaign editor expectations (`campaigns`), and corrected Campaign pool metadata copy typo (`released`).

## 2026-08-19T12:47 (offset unknown) — v0.8.31 build 413 — Historical changes

Version evidence: recording commit `35ee43ac4f43`; deployment date is not inferred.

- Session end checkpoint (Phase 2 modules loaded): bump build, checkpoint local package, prepare Phase 2 migrations.

## 2026-08-19T12:42 (offset unknown) — v0.8.31 build 412 — Historical changes

Version evidence: recording commit `7d8d6d3d9243`; deployment date is not inferred.

- Phase 2 shared JS modules created: `editor-lifecycle.js`, `editor-drag-reorder.js`, `editor-range-selection.js`, `editor-registry-list.js`. Script tags added to `admin.php`. Migration of individual editors to use shared modules is next.

## 2026-08-19T12:27 (offset unknown) — v0.8.31 build 411 — Historical changes

Version evidence: recording commit `fb2ad27568f4`; deployment date is not inferred.

- Phase 1 terminology rename complete: `release`→`campaign` (~14 PHP files renamed, ~96 function defs + ~350 call sites, all JS/CSS/HTML IDs), `theme`→`brand` (~8 PHP files renamed, ~65 function defs + call sites, all JS/CSS). UK English sweep (`customize`→`customise`). Backwards-compat URL param aliases added. Fixed pre-existing duplicate `bandpromo_brand_active_id` function definition.

## 2026-08-19T11:23 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Created admin editor refactor plan (`docs/ADMIN-EDITOR-REFACTOR.md`): four-phase approach covering terminology rename (release→campaign, theme→brand — filenames, PHP functions, action params, JS identifiers, URL params, CSS classes), UK English sweep, shared JS module extraction, CSS class rename, and save UX unification. Fixed `session-start.ps1` PowerShell stderr handling for git.

## 2026-08-19T10:27 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Gallery editor: removed the Available media list and drag-and-drop flow. Replaced with a helper panel explaining the new workflow. **Browse catalogue** is now the sole way to add media; Gallery order keeps reorder, inline edit, and remove.

## 2026-08-19T10:16 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Gallery editor: **Browse catalogue** button opens the shared media picker in multi-select mode. Selected visuals are inserted at the end of the gallery order. Items already in the gallery are hidden in the picker.

## 2026-08-19T10:12 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Fix: player brand colours flashing correct then reverting to stale cached values. Brand save now bumps `player_built_at` on affected playlists so the playlist API ETag changes and the browser fetches fresh data. The page also embeds a cache-buster token in the playlist API URL.

## 2026-08-19T10:08 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Fix: `session-start.ps1` falsely reported `git pull failed` because git's stderr info line triggered PowerShell's `$ErrorActionPreference = 'Stop'`. Now uses `$LASTEXITCODE` check instead. Added `.cursor/rules/windows-powershell-env.mdc` documenting the Windows + PowerShell environment and common git/stderr quirks.

## 2026-08-19T00:10 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Hide demo catalogue now removes demo campaign files from Files → Visual even when they also sit in the demo Brand library. Brand shell slots stay visible and list the Brand, not the hidden campaign. Brand assets / Sound effects stay the shell library.

## 2026-08-18T23:45 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Brand assets **Add existing** filters were cosmetic: they mirrored the Files toolbar and did not narrow the grid. The picker now has its own Campaign (Visual) and Brand (Sound effects) dropdowns, plus working title search.

## 2026-08-18T23:35 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Files → Visual untitled rows use the original filename stem as the listing title instead of the role label **Unassigned**. `ast_*` originals stay skipped; linked track covers still list as `Track cover: {track}`.

## 2026-08-18T22:40 (offset unknown) — v0.8.31 build 410 — Historical changes

Version evidence: recording commit `fad02e361a91`; deployment date is not inferred.

- Files → Visual **Orphans** was lying after visual re-register: track covers still stored the former `ast_*`, so live cover files listed as unfiled. Lookup now aliases `{former_id}.ext` originals and `/media/visual/delivery/{id}/…` URLs; page catalogue also follows block `src`/`poster`.

## 2026-08-18T19:10 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Checkpoint PCF campaign files, playlist Base info, UK English copy, and Demo PCF refresh on `main` as **v0.8.29 build 409**; trigger GitHub Release `v0.8.29-build-409` for Site update.

## 2026-08-18T19:05 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Published Demo PCF to durable GitHub tag **demo-content** (`bandPromo-demo.pcf`, SHA256 `3b24420a…`, 210432604 bytes). Setup prefers `.pcf` and still falls back to a published `.prp`.

## 2026-08-18T18:55 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Portable Campaign File (PCF / `.pcf`) replaces PRP in operator copy, export filenames, and current docs. Operators are never told the campaign file is a ZIP. Import still accepts legacy `.prp`. Setup prefers `bandPromo-demo.pcf` and falls back to the published `.prp`. Second UK English pass: colour / organise in current policy docs.

## 2026-08-18T18:50 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Docs pass: FEATURES/ROADMAP/TODO/handoff match shipped v0.8 (gallery Animated, campaign tabs, PRP/delete campaign not v0.9). Gallery picker is still the locked target. Branding section label **Colours**.

## 2026-08-18T18:40 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- House style is UK English for repository-authored copy (docs, UI, comments, logs). Existing code identifiers and CSS property names stay as they are.

## 2026-08-18T18:35 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Operator-facing copy uses British **catalogue** (Content tab already did). Code identifiers keep `catalog`.

## 2026-08-18T18:25 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Playlist editor Base info matches the Page editor (stacked fields, section card). Default playlist is **★ Set as default** in the Playlist header, same pattern as Branding **★ Set as base**.

## 2026-08-18T18:05 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Playlist editor Back/name and Playlist/Saved bars use the same `--border2` chrome as the Page editor.

## 2026-08-18T18:00 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Pages helper uses use-cases (biographies, tour info, merch) instead of parentheticals and drops the FAQ aside.

## 2026-08-18T17:56 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Galleries helper drops the “not their own player tab” line.

## 2026-08-18T17:55 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Galleries helper: galleries are page building blocks with Grid, List, Carousel, and Animated presentation.

## 2026-08-18T17:50 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Galleries and Pages tabs get the same helper bar as Tracks and Playlists (ownership vs player tab vs FAQ).

## 2026-08-18T17:45 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Available playlists, galleries, and pages empty states match tracks: no unassigned containers left; the rest are owned by another campaign.

## 2026-08-18T17:40 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Available tracks empty state: no orphans left to add; remaining catalog tracks are owned by another campaign.

## 2026-08-18T17:35 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Tracks helper: playlists pick tracks from the campaign pool and set their own play order; they do not own the masters.

## 2026-08-18T17:25 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Playlists tab explains that a campaign can ship several listening products (album, single package, tour set, show/podcast series).

## 2026-08-18T17:20 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Tracks tab explains that added tracks are campaign-owned masters; playlists pick from that pool and set play order.

## 2026-08-18T17:15 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Branding editor Back/name and Live preview bars use the same `--border2` chrome as the Page editor.

## 2026-08-18T17:05 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Page editor Live preview grows with the page instead of a viewport-capped inner scroller. The Live preview / Save header stays sticky.

## 2026-08-18T16:50 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Pages and Branding editors share section cards with `--border2` chrome headers. Page editor Base info holds tab/description/share fields; Page builder is the next card (hint + add-block buttons + blocks). Branding sections use the same header treatment.

## 2026-08-18T16:40 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Branding editor Base info (above Typography) edits the brand description; it is stored as `mood` and shown on Catalogue campaign preview. Keywords and tone notes stay hidden.

## 2026-08-18T16:30 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Campaign editor Pages lists the same page name as Content → Pages (registry title). Renames now write that name onto the page document so the two stores cannot drift.

## 2026-08-18T16:20 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Player Bio no longer shrinks Animated gallery photos after a wipe: page-box image max-height (320px) does not apply inside gallery frames.

## 2026-08-18T16:15 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Gallery Animated spiral wipes draw in the frame’s real pixel size so the next photo stays at the same scale during the transition.

## 2026-08-18T16:10 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Page gallery Animated keeps each photo’s ratio: the frame is sized to the image (width-capped by the column, height-capped at ~58vh) and uses `object-fit: contain`, so nothing is cropped.

## 2026-08-18T16:05 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Page gallery **Animated** replaces Parallax: one full-width 16:9 frame, then a timed wipe to the next photo. Editor settings are Speed (hold 5s/3.5s/2s), Motion (blend, blocks, spiral in/out, push left/right/up/down), and Wipe (1.1s/0.7s/0.4s). Legacy `preset: parallax` migrates to `animated`. Reduced-motion visitors get a short blend. Click still opens the lightbox.

## 2026-08-18T15:55 (offset unknown) — v0.8.29 build 409 — Historical changes

Version evidence: recording commit `026744967811`; deployment date is not inferred.

- Page gallery **Parallax** is stacked full-width scenes (~68vh) with a slow scroll drift and caption scrim. The dimmed gallery box is dropped so scenes span the content column. Reduced-motion visitors see still frames. Click still opens the lightbox.

## 2026-08-18T15:50 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Checkpoint page gallery Grid/List/Carousel, Video page blocks, and page editor chrome on `main` as **v0.8.29 build 408**; publish GitHub Release `v0.8.29-build-408` for Site update. Next: Gallery Parallax.

## 2026-08-18T15:45 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor adds a **Page builder** heading above the block-editing hint.

## 2026-08-18T15:40 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor add-block heading is **Page building blocks**.

## 2026-08-18T15:35 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor Back/name bar uses the same `--border2` fill as block headers; the page name field is bold.

## 2026-08-18T15:30 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor **Page blocks** and **Live preview** chrome use the same `--border2` fill as block card headers.

## 2026-08-18T15:25 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Picture and Video blocks no longer show a “Caption (plain text)” label; the field keeps the optional-caption placeholder.

## 2026-08-18T15:20 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Picture + text blocks no longer show a “Text with this picture” label above the rich-text toolbar.

## 2026-08-18T15:10 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor keeps **Page blocks** (add-block bar) and **Live preview** sticky at the top while the left column scrolls through blocks.

## 2026-08-18T15:00 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor block headers use the lighter `--border2` bar (`#333`) instead of a darker fill, so they lift off the card form.

## 2026-08-18T14:55 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page editor block headers are a distinct chrome bar (darker fill, bottom edge, brighter type) so they no longer blend into the form.

## 2026-08-18T14:50 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Gallery block source control is labeled **Source** inline with the selector. Layout helper text no longer repeats “Edit items in Content → Galleries.”

## 2026-08-18T14:45 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Carousel **Speed** chip pool: Slow (3s), Normal (2s), Fast (1s) for in-view autorotate.

## 2026-08-18T14:40 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Gallery layout helper text is per preset (Grid / List / Carousel / Parallax). Carousel gains **Autorotate** (On/Off); it advances while the block is on screen and stops when it leaves the viewport, the tab is hidden, or reduced-motion is on.

## 2026-08-18T14:30 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page gallery **Carousel** is a snap-scroll hero with neighbor peek, prev/next, and dots. Photos keep original ratios; click still opens the lightbox. Parallax remains compact tiles.

## 2026-08-18T14:25 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Gallery Grid **Max across** uses CSS grid (`minmax(0, 1fr)`) so 4–5 columns fit inside the player pane (borders and photo intrinsic width no longer overflow).

## 2026-08-18T14:10 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page gallery Grid keeps original photo ratios (no 4:5 crop). Operators set **Max across** (Auto or 2–6) as a column ceiling. Layout preset uses chip radios (Grid|List|Carousel|Parallax). Player path deep links (`/play/{playlist}/{track}`) are parsed in `play/index.php` so php -S no longer falls through to the default playlist and `replaceState` no longer overwrites the URL.

## 2026-08-18T13:50 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page gallery **Grid** is a centered mosaic (flex `1 1 220px`, max 280px, 4:5 crop, caption overlay). **List** is editorial rows (168px square thumb + name). Carousel and Parallax stay compact 180×160 tiles until those presets are built. Player `page-content.css` cache-busts on file mtime so layout CSS is not stuck on the VERSION query.

## 2026-08-18T13:35 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Picture / Picture + text / Video blocks gain Flow **Full row**: the block occupies the whole row and centers the media (width fraction still sizes the picture). Carousel and Parallax gallery presets are still visual stubs of Grid.

## 2026-08-18T13:10 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Page Video Audio/Loop controls use the same compact chip radio pool as Backup collision (On|Off), on the Width/Flow row instead of stacked native radios.

## 2026-08-18T12:40 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Admin main tabs remember the last used sub-tab (Files Audio/Visual/SFX/Brand assets, Content Catalogue/Playlists/Galleries/Pages/Branding, plus Analytics/Settings/System/Documentation). Switching primary tabs no longer always opens the first sub-level. Explicit deep links keep their sub-tab.

## 2026-08-18T12:28 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Video delivery keeps soundtrack by default (gallery, page, unassigned). Brand shell living backgrounds (`role=shell-background-video`) and living covers (role or track assignment) build silent `standard-stream`. Existing files rebuild on the next video-delivery pass when `audio_mode` no longer matches.

## 2026-08-18T11:52 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Video page blocks now include editor radio toggles for **Audio** (On/Off) and **Loop** (On/Off). Settings are stored in page JSON and applied in preview/player rendering (`muted`, `loop`).

## 2026-08-18T11:40 (offset unknown) — v0.8.29 build 408 — Historical changes

Version evidence: recording commit `9da3a734dfad`; deployment date is not inferred.

- Pages now support a **Video** content block end-to-end (editor + save + preview/player render). Video blocks edit with the same width/flow controls as Picture blocks and render an inline media player with optional caption.

## 2026-08-17T19:55 (offset unknown) — v0.8.29 build 407 — Historical changes

Version evidence: recording commit `59e69df8a635`; deployment date is not inferred.

- Published updated Demo PRP to durable GitHub tag **demo-content** (SHA256 `813689c4…`, 206167434 bytes). Retry application GitHub Release **v0.8.29-build-407**.

## 2026-08-17T19:30 (offset unknown) — v0.8.29 build 407 — Historical changes

Version evidence: recording commit `549f3b454f92`; deployment date is not inferred.

- Checkpoint Admin Open player and hide-demo false-positive fix on `main` as **v0.8.29 build 407**; publish GitHub Release `v0.8.29-build-407` for Site update.

## 2026-08-17T19:20 (offset unknown) — v0.8.29 build 407 — Historical changes

Version evidence: recording commit `549f3b454f92`; deployment date is not inferred.

- Hide demo catalog no longer treats demo track covers (and other demo-owned assignments) as external blockers. Real blockers now say which track, playlist, gallery, page, or campaign to fix.

## 2026-08-17T17:20 (offset unknown) — v0.8.29 build 407 — Historical changes

Version evidence: recording commit `549f3b454f92`; deployment date is not inferred.

- Admin header **Open player** opens `/play/` (was Open site to the configured site URL).

## 2026-08-17T16:30 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Checkpoint operator Campaign copy, Content/Files ⓘ help, Backup compact, and Visual/Brand toolbar polish on `main` as **v0.8.29 build 406**; publish GitHub Release `v0.8.29-build-406` for Site update.

## 2026-08-17T16:20 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Files → Visual campaign filter says All campaigns. Brand assets type chips match Visual (icons for Still, Living, Sound effects); brand filter says All brands; Add existing shows only when a Brand is selected.

## 2026-08-17T16:10 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Files ⓘ help for Audio, Visual, Sound effects, and Brand assets: uploads become internal masters (original content + tags); pools/pickers use masters; delivery is generated from masters.

## 2026-08-17T16:00 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Catalogue ⓘ help: campaign owns master media (audio, images, video); assign assets and containers; Base info vs other tabs. Dropped upload copy from this tab.

## 2026-08-17T15:55 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Content ⓘ help for Catalogue, Galleries, Pages, and Branding matches Playlists: three bullets, what the container is, how it shows in the player, and how to operate it.

## 2026-08-17T15:50 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Playlists ⓘ help is a three-item bullet list (listening products, reverse-order series, save/delivery).

## 2026-08-17T15:45 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Playlists ⓘ help: playlists replaced albums/singles/EPs and can be reverse-order series (podcasts, DJ mixsets, shows). Dropped the “create from Campaign hub” nudge.

## 2026-08-17T15:15 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- Operator UI calls the Catalogue umbrella a **Campaign** (editor, add/delete, Files column, Status tiles, help). Playlist stays the listening product. Track **Release date** and storage `release_id` / PRP are unchanged.

## 2026-08-17T14:30 (offset unknown) — v0.8.29 build 406 — Historical changes

Version evidence: recording commit `e71017efd772`; deployment date is not inferred.

- System → Backup: PRP export/import sit above site backup in a compact two-column row; import collision is a Refuse | Overwrite | Skip | AsNew radio pool.

## 2026-08-17T13:40 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Checkpoint compact Admin Status/Files chrome, local Python metadata bootstrap, and Visual list density on `main` as **v0.8.29 build 405**; publish GitHub Release `v0.8.29-build-405` for Site update. Next: operator-facing Campaign label (no storage rename). Python 3.6 checker skips `scripts/vendor`.

## 2026-08-17T13:25 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Files toolbars: tighter padding/gaps on type chips, filters, search, and Upload/Download/Delete so Visual All|Images|Video and the rest of the row stay on one line.

## 2026-08-17T13:15 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Files → Visual: one ⓘ help paragraph (Catalogue vs In use vs after-upload); panel keeps only the permanent-edit warning. Images/Video type filters are icon chips. List rows put title, status pill, and actions on one line.

## 2026-08-17T13:00 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Admin audio/visual metadata tasks inherit the PHP process environment (`$_ENV` is empty on Windows `php -S`) and bootstrap `scripts/vendor` before importing mutagen/Pillow. First rebuild now still writes `scripts/vendor` even when packages already import from user site-packages.

## 2026-08-17T12:50 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- System → Status (was Deliverables): catalog counts match Catalogue (hide invisible `primary`, skip login FAQ); stream-ready ring uses campaign tracks not warehouse files; drop Files-pool tiles that mixed photos/videos with campaigns. Repair catalog is developer-only. Rebuild copy is Refresh site files, not a scare-panel.

## 2026-08-17T12:28 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Place Admin Notifications on the primary tab row (right of Documentation) so it does not sit in a leftover header row.

## 2026-08-17T12:25 (offset unknown) — v0.8.29 build 405 — Historical changes

Version evidence: recording commit `716381115a28`; deployment date is not inferred.

- Compact Admin chrome: identity, role, version, Open site, and Logout sit on one line under the title; Notifications pill right-aligns at the content top.

## 2026-08-17T12:05 (offset unknown) — v0.8.29 build 404 — Historical changes

Version evidence: recording commit `5adcbf61b2ba`; deployment date is not inferred.

- Fix local tail hang before auto-next: advance when catalog duration is reached but browser MP3 metadata still claims more audio; stall watchdog near end; preload next track in the last 45s; skip coverflow animation on auto-next (regression from 2026-07-16); throttle living-video loop seeks to the last quarter-second.

## 2026-08-17T12:00 (offset unknown) — v0.8.29 build 404 — Historical changes

Version evidence: recording commit `5adcbf61b2ba`; deployment date is not inferred.

- Fix living shell/cover stopping after one play: loop watchdog seeks to start before `ended` on streamed MP4; only restart shell video when paused/ended (playlist load no longer interrupts mid-play); soften shell error fallback; clear still layer when living background is active.

## 2026-08-17T11:55 (offset unknown) — v0.8.29 build 404 — Historical changes

Version evidence: recording commit `5adcbf61b2ba`; deployment date is not inferred.

- Stabilize living shell/cover playback: cancel stale background attach on brand change instead of racing empty `video.load()` error handlers; restart on `ended` so loop survives flaky range requests; skip the <5 Mbps living-media gate on localhost; do not tear down an unchanged living background after playlist load.

## 2026-08-17T11:50 (offset unknown) — v0.8.29 build 404 — Historical changes

Version evidence: recording commit `5adcbf61b2ba`; deployment date is not inferred.

- Fix playlist switch landing on default: navigate with `/play/?playlist={id}` so demo selection works without `play/.htaccess` rewrites (PHP dev server and hosts missing the runtime stub).

## 2026-08-17T11:45 (offset unknown) — v0.8.29 build 404 — Historical changes

Version evidence: recording commit `5adcbf61b2ba`; deployment date is not inferred.

- Fix demo (and other) release page tabs missing after playlist switch: coverflow/selector now navigates to `/play/{slug}` so server-rendered Bio/Gallery tabs match the active playlist; playlist API exposes effective `release_id` and backfills empty track ownership; player falls back to playlist release when syncing tab visibility.

## 2026-08-17T09:35 (offset unknown) — v0.8.28 build 402 — Historical changes

Version evidence: recording commit `02bf9658b748`; deployment date is not inferred.

- Checkpoint fresh-install shell cleanup, player living-background playlist-switch fix, and v0.9 code-layout plan on `main` as **v0.8.28 build 402**; publish GitHub Release `v0.8.28-build-402` for Site update.

## 2026-08-17T09:30 (offset unknown) — v0.8.28 build 402 — Historical changes

Version evidence: recording commit `02bf9658b748`; deployment date is not inferred.

- Fix player shell background sticking after playlist switch: clear stale living-background video source when brand has no background_video; treat appConfig.media as authoritative in shell-background.js.

## 2026-08-17T09:15 (offset unknown) — v0.8.28 build 402 — Historical changes

Version evidence: recording commit `02bf9658b748`; deployment date is not inferred.

- Plan v0.9 candidate code layout refactor: consolidate under `/lib`, move operator UI to `/admin/` (mirror `/play/`), URL compatibility policy. Stored in docs/CODE-LAYOUT-REFACTOR.md; linked from ROADMAP and TODO. No implementation in v0.8.

## 2026-08-16T23:20 (offset unknown) — v0.8.28 build 402 — Historical changes

Version evidence: recording commit `02bf9658b748`; deployment date is not inferred.

- Fresh-install shell cleanup: hide invisible `primary` from Catalogue; stop auto-creating “Your own brand” (Base stays locked bandPromo Default until Duplicate); retire Content → Player layout in favor of release Pages associations for player tabs; remove Analytics → Quality (optimal-only delivery). Docs synced.

## 2026-08-16T22:35 (offset unknown) — v0.8.27 build 401 — Historical changes

Version evidence: recording commit `c81023307042`; deployment date is not inferred.

- Checkpoint Linux ffmpeg auto-install via ffbinaries GitHub on `main` as **v0.8.27 build 401**; trigger GitHub Release `v0.8.27-build-401` for Site update / setup rebuild on bandpromo.site.

## 2026-08-16T22:30 (offset unknown) — v0.8.27 build 401 — Historical changes

Version evidence: recording commit `c81023307042`; deployment date is not inferred.

- Linux ffmpeg auto-install downloads `ffmpeg` + `ffprobe` from GitHub `ffbinaries/ffbinaries-prebuilt` (pinned v6.1) instead of `johnvansickle.com`, so shared hosts that block or reset that origin can still finish Publish / setup builds.

## 2026-08-16T22:20 (offset unknown) — v0.8.27 build 400 — Historical changes

Version evidence: recording commit `d1d4986bf64d`; deployment date is not inferred.

- Checkpoint after Demo PRP republish (brand settings) and `.cursor/` hygiene on `main` as **v0.8.27 build 400**; trigger GitHub Release `v0.8.27-build-400` for Site update. Durable `demo-content` SHA256 `36582ba1…`.

## 2026-08-16T21:55 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `7959a9d31614`; deployment date is not inferred.

- Stop tracking `.cursor/` (local Cursor IDE rules); ignore it like `.vscode/` / `.editorconfig`. Policy stays in `docs/AGENTS.md`.

## 2026-08-16T21:40 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Checkpoint player chrome dim/blur + Cover reflection, shell huge backgrounds, gallery centering, and admin Visual delivery previews on `main` as **v0.8.27 build 399**; trigger GitHub Release `v0.8.27-build-399` for Site update.

## 2026-08-16T20:45 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Residual Visual still-preview paths hardened: shared `visualStillUrlFromRef` / asset-id delivery helpers; gallery pool no longer falls back to `/media/visual/original/${file.name}`; picker select + audio cover/living-cover previews prefer delivery `card`/stream over invented original/master URLs.

## 2026-08-16T20:15 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Admin Visual lightbox preview prefers delivery `huge`/`card` (and tile `data-public-url`) over stale `/media/visual/original/…` master paths; caller src wins when opening a matched preview item; lightbox falls back huge→card→thumb and original/master `ast_*` → card.

## 2026-08-16T19:50 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Branding Player chrome adds **Cover reflection** toggle (`player.cover_reflection`, default on) for the mirrored cover under the main artwork; Beggars banquet stays as its own support-CTA control; live preview shows the mirror when enabled.

## 2026-08-16T19:45 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Content dim/blur hugs readable measures (playlist tracks, lyrics markdown, page prose/gallery panels) instead of filling the whole content column; page gallery grids use centered flex wrap so incomplete rows sit horizontally centered.

## 2026-08-16T19:35 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Player transport panel wraps track info / controls / scrubber with brand dim+blur; Branding adds a Beggars banquet toggle (`player.beggars_banquet`) and live preview matches the updated chrome (transport panel + optional support CTA).

## 2026-08-16T19:25 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Login `.login-container` uses brand Backdrop dim fill + Panel blur (inputs keep a light accent wash so they do not double-scrim).

## 2026-08-16T19:15 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Shell still backgrounds prefer Visual `huge` delivery (1920×1080 contain) with card fallback — login/player no longer use the 720px `card` for full-bleed backdrops.

## 2026-08-16T19:05 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- Content panels (lyrics, playlists, pages, gallery, login inputs/lightbox) apply brand Backdrop dim fill together with Panel blur, matching Branding live preview; nested playlist rows stay lightly tinted so they do not double-scrim.

## 2026-08-16T18:35 (offset unknown) — v0.8.27 build 399 — Historical changes

Version evidence: recording commit `317b3c56d6e9`; deployment date is not inferred.

- SFX uploads auto-join the active brand library (so Files → Sound effects lists them under All files / that brand); untitled SFX show a cleaned original filename instead of only "Unused sound effect".

## 2026-08-16T18:20 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- Checkpoint PRP post-import deliverables + gallery heal, page-editor UX, gallery grid centering, and player huge lightbox on `main` as **v0.8.27 build 398**; trigger GitHub Release `v0.8.27-build-398` for Site update.

## 2026-08-16T18:05 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- Player lightbox uses more viewport (≈96vw / 94vh) and prefers Visual `huge` delivery (falls back to card) for gallery, page, and cover views.

## 2026-08-16T17:55 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- Page editor meta fields stack in a single column (no two-up wrap) and no longer stretch to fill blank vertical space.

## 2026-08-16T17:50 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- Page gallery grid preset centers items horizontally (incomplete rows no longer stretch edge-to-edge).

## 2026-08-16T17:40 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- Page editor: rich text and description fields grow with content (no nested height clamp); Picture blocks reuse the shared Files media picker (same modal as Share image / covers) instead of a separate content-image grid.

## 2026-08-16T17:05 (offset unknown) — v0.8.27 build 398 — Historical changes

Version evidence: recording commit `3528fe1fe37e`; deployment date is not inferred.

- After PRP import: sync image-only delivery, server-queue deliverables-only rebuild, expand that profile with playlist + visual catchup; gallery resolve uses delivery-path `asset_id` and master fallback so Bio/admin thumbs work before cards exist; admin treats build start as success only when `ok === true`.

## 2026-08-16T16:50 (offset unknown) — v0.8.26 build 397 — Historical changes

Version evidence: recording commit `854a2e5ad9f8`; deployment date is not inferred.

- Checkpoint release purge-delete and remote-safe PRP chunked import on `main` as **v0.8.26 build 397**; trigger GitHub Release `v0.8.26-build-397` for Site update.

## 2026-08-16T16:45 (offset unknown) — v0.8.26 build 397 — Historical changes

Version evidence: recording commit `854a2e5ad9f8`; deployment date is not inferred.

- PRP chunked import (remote-safe): prefer install `data/upload_tmp`, assemble only on the final chunk, require matching `file_size`, and reject non-ZIP headers before ZipArchive open — corrupt assembly was producing bare "Could not open release package ZIP" on hosted imports.

## 2026-08-16T16:40 (offset unknown) — v0.8.26 build 397 — Historical changes

Version evidence: recording commit `854a2e5ad9f8`; deployment date is not inferred.

- PRP chunked import: stage parts in system temp (not Google Drive `data/upload_tmp`), assemble only on the final chunk, verify `file_size`, and surface ZipArchive status/size when open fails.

## 2026-08-16T16:30 (offset unknown) — v0.8.26 build 397 — Historical changes

Version evidence: recording commit `854a2e5ad9f8`; deployment date is not inferred.

- Catalogue delete release: operators choose Entire campaign (owned brand/playlists/galleries/pages + unreferenced media) or Release only (container; Files media stays). Shared duplicate media is retained on purge.

## 2026-08-16T16:20 (offset unknown) — v0.8.26 build 396 — Historical changes

Version evidence: recording commit `9318addf14f1`; deployment date is not inferred.

- Checkpoint PRP gallery asset packing, page registry on import, and post-import deliverables rebuild on `main` as **v0.8.26 build 396**; trigger GitHub Release `v0.8.26-build-396` for Site update.

## 2026-08-16T15:30 (offset unknown) — v0.8.26 build 396 — Historical changes

Version evidence: recording commit `9318addf14f1`; deployment date is not inferred.

- PRP export/import: resolve gallery `asset_id` from delivery `src` so band-member masters pack; register campaign pages on import; mark + auto-queue deliverables-only rebuild after import (thumbs/streams were masters-only by design).

## 2026-08-16T15:15 (offset unknown) — v0.8.26 build 395 — Historical changes

Version evidence: recording commit `f240e140ed3b`; deployment date is not inferred.

- Checkpoint chunked PRP import (2 MB parts, same as Files) on `main` as **v0.8.26 build 395**; trigger GitHub Release `v0.8.26-build-395` for Site update.

## 2026-08-16T15:10 (offset unknown) — v0.8.26 build 395 — Historical changes

Version evidence: recording commit `f240e140ed3b`; deployment date is not inferred.

- Admin PRP import uses 2 MB chunked upload (same as Files): assemble in `data/upload_tmp`, then stream-extract — avoids nginx HTTP 413 on large Spandexual-sized packages.

## 2026-08-16T15:05 (offset unknown) — v0.8.26 build 394 — Historical changes

Version evidence: recording commit `eeabd8a3082e`; deployment date is not inferred.

- Checkpoint PRP import stream-extract + clearer Import errors on `main` as **v0.8.26 build 394**; trigger GitHub Release `v0.8.26-build-394` for Site update.

## 2026-08-16T14:50 (offset unknown) — v0.8.26 build 394 — Historical changes

Version evidence: recording commit `eeabd8a3082e`; deployment date is not inferred.

- PRP import no longer loads each ZIP entry into PHP memory (`extractTo` instead of `getFromIndex`); admin Import shows HTTP status / body snippet when the host returns a non-JSON failure; fatal OOM during import returns JSON instead of a bare "Import failed".

## 2026-08-16T14:15 (offset unknown) — v0.8.25 build 393 — Historical changes

Version evidence: recording commit `d5890a6684fd`; deployment date is not inferred.

- Checkpoint Site-update Demo PRP refresh, living-cover publish heal, and Visual intake retirement (unified `media/visual/original/` + gated Publish/Site-update relocate) on `main` as **v0.8.25 build 393**; trigger GitHub Release `v0.8.25-build-393` for Site update.

## 2026-08-16T14:10 (offset unknown) — v0.8.25 build 393 — Historical changes

Version evidence: recording commit `d5890a6684fd`; deployment date is not inferred.

- Publish and Site update run a gated one-shot Visual intake relocate when any legacy `media/img|photo|video|special` folder still exists: move registered originals into `media/visual/original/`, delete leftover copies, and remove empty legacy folders.

## 2026-08-16T13:55 (offset unknown) — v0.8.25 build 393 — Historical changes

Version evidence: recording commit `d5890a6684fd`; deployment date is not inferred.

- Retire legacy Visual intake writes: image/video uploads (including photos) go only to `media/visual/original/`; relocate moves leftover `img`/`photo`/`video`/`special` copies into that tree and deletes them; setup stops creating those folders; Files/admin paths and deletes use the unified tree (dual-read leftovers only).

## 2026-08-16T13:40 (offset unknown) — v0.8.25 build 393 — Historical changes

Version evidence: recording commit `d5890a6684fd`; deployment date is not inferred.

- Living cover player gap: Rock Out had a legacy filename in the master tag and an empty registry link, so the published playlist shipped no `animated_cover` URL even after the Visual stream existed; republish resolves filename→`ast_*`+stream and syncs registry when they diverge.

## 2026-08-16T13:05 (offset unknown) — v0.8.25 build 393 — Historical changes

Version evidence: recording commit `d5890a6684fd`; deployment date is not inferred.

- Site update post-tasks refresh the platform Demo PRP when the published `demo-content` SHA differs from `data/demo-release-package.json` (overwrite locked demo; skip unlocked localhost authoring; soft-fail so app apply still succeeds).

## 2026-08-16T12:55 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Checkpoint track-cover naming, safer Visual delete, visual-delivery catch-up, and Publish sfx-delivery on `main` as **v0.8.25 build 392**; trigger GitHub Release `v0.8.25-build-392` for Site update.

## 2026-08-16T12:50 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Publish Rebuild now includes an SFX delivery stage (`buildSfxDelivery.py` / `bandpromo_sfx_backfill_tiers`) after audio optimize: heals missing `media/sfx/optimal/{ast_*}.mp3`, skips fresh deliveries, and counts toward the media summary.

## 2026-08-16T12:40 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Fix blank track covers after delete+rebuild: playlist extract builds Visual delivery immediately, and full Publish adds a visual-delivery catch-up stage after playlists (optimizeMedia ran before extract, so new embedded covers had masters but no thumb/card).

## 2026-08-16T12:25 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Visual delete no longer strips embedded cover art from audio masters by default: site/registry cover links still detach, and a delete-modal checkbox opts into clearing embedded art from linked masters.

## 2026-08-16T12:05 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Embedded track-cover extract one-time seeds empty Visual keywords (`Track cover`, artist) and `captured_at` from the audio date, alongside `Track cover: {title}`. Hash-match reuse and later builds never overwrite those fields.

## 2026-08-16T11:55 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Track covers extracted/linked from audio no longer all list as bare "Track cover": build fills empty Visual `display.title` as `Track cover: {track title}` (catalog/tags); Files listing synthesizes the same form from the linked track when title is still empty. Operator-edited titles are never overwritten.

## 2026-08-16T11:45 (offset unknown) — v0.8.25 build 392 — Historical changes

Version evidence: recording commit `a1db3caa2c8e`; deployment date is not inferred.

- Purge `docs/SETUP-SMOKE-SUITE.md` from `main` history and republish `v0.8.25-build-391` without it. Operator-private Vanilla smoke stays outside the repo.

## 2026-08-15T22:05 (offset unknown) — v0.8.25 build 391 — Historical changes

Version evidence: recording commit `4eadea8581a5`; deployment date is not inferred.

- Setup/Publish social-assets: empty `social.share_image` no longer resolves to the site root (IsADirectoryError crash); missing poster/share source warns and continues so first-run setup can Finish, then operators fix Branding → Shell media and rebuild.

## 2026-08-15T09:55 (offset unknown) — v0.8.25 build 391 — Historical changes

Version evidence: recording commit `4eadea8581a5`; deployment date is not inferred.

- Fix Spandexual/PRP track covers: playlist build no longer treats audio `ast_*` (or missing) refs in `display.cover` as assigned Visual covers, so embedded FLAC art can extract and link; resolve `ast_*.ext` cover refs to real Visual ids; persist/re-resolve `cover_url` for the player. Admin Open site ignores `install.site.url` when it is still `example.com` and prefers `site.url` / localhost.

## 2026-08-15T09:45 (offset unknown) — v0.8.25 build 391 — Historical changes

Version evidence: recording commit `4eadea8581a5`; deployment date is not inferred.

- Track platform favicon seed at `biblioteca/templates/icons/bP-icons.zip` (not under `/media`). Build, setup, and release packaging expand it into gitignored `media/icons/`; CI no longer seeds icons from the previous app ZIP.

## 2026-08-14T21:20 (offset unknown) — v0.8.25 build 391 — Historical changes

Version evidence: recording commit `4eadea8581a5`; deployment date is not inferred.

- Local PRP import hang: PHP built-in server used 2M/8M upload caps (Spandexual `.prp` ~378MB → “Failed to fetch”); raise dev-server + runtime `user.ini` ceilings, always dispatch backup/PRP jobs without requiring `fastcgi_finish_request`, surface size-limit errors, and register imported playlist/brand/gallery files so Catalogue can see them.

## 2026-08-14T21:08 (offset unknown) — v0.8.25 build 391 — Historical changes

Version evidence: recording commit `4eadea8581a5`; deployment date is not inferred.

- Hard rule: never wipe this working copy’s `data/` / `media/` / `log/` (analytics/audit test data) / `backups/` unless the operator names those paths in the same message (same bar as entering a password). Fresh installs always run on **bandpromo.site**; the other remote tests are Twisted Chronicles and HITZ. Docs / “fresh install” are not permission to wipe localhost.

## 2026-08-14T20:52 (offset unknown) — v0.8.24 build 390 — Historical changes

Version evidence: recording commit `9a9450be6902`; deployment date is not inferred.

- Ship SFX masters-only delivery on `main` as **v0.8.24 build 390** so Demo PRP fresh installs get login `media/sfx/optimal/{ast_*}.mp3`.

## 2026-08-14T20:50 (offset unknown) — v0.8.24 build 390 — Historical changes

Version evidence: recording commit `9a9450be6902`; deployment date is not inferred.

- Fresh-install: SFX delivery encodes from the imported master when `media/sfx/original/` is absent (PRP is masters-only); PRP import backfills `media/sfx/optimal/{ast_*}.mp3`.

## 2026-08-14T20:45 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Checkpoint Files → Visual usage-by-`ast_*`, Brand library, Branding delivery picks, and Files download reliability on `main` as **v0.8.24 build 389**; trigger GitHub Release `v0.8.24-build-389` and refresh durable `demo-content` PRP.

## 2026-08-14T20:40 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Docs: Visual In use / Catalogue identity is the registry `ast_*` id (ADMIN-UI, FEATURES, MEDIA-HANDLING). Ready to checkpoint and refresh Demo PRP.

## 2026-08-14T18:50 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual usage (In use / Catalogue) matches by Visual `ast_*` id after resolving stored refs. Titles, operator titles, and filename stems are never identity; unregistered leftovers with no id do not match a registered asset.

## 2026-08-14T18:40 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual In use counts Bio/page picture blocks that store Visual `asset_id` and `/media/visual/delivery/…` URLs, not only legacy `/media/img/` paths.

## 2026-08-14T18:15 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual: Brand-library members are not Catalogue orphans (they list the Brand). Generated OG/1080 crops (`*_facebook.jpg`, `*_twitter.jpg`, `*_bg1080.*`) stay out of the Visual pool; makeSocial writes them to `media/share/` instead of beside originals.

## 2026-08-14T18:05 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual Catalogue lists each matching campaign on its own line instead of joining titles with a middle dot.

## 2026-08-14T17:55 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual Catalogue now includes Brand visual shell slots those campaigns play (logo, poster, still/living), including Base-brand fallback for empty slots. Site-wide demo backgrounds and logos list every inheriting release instead of Orphan. Brand library membership and Brand ownership on the asset still do not define Catalogue.

## 2026-08-14T17:45 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Pressing Play no longer kicks listeners back to login: activity logging (`log.php`) uses the same Windows session store as login/player, and the session watchdog ignores analytics 401s so a log miss cannot expire the player.

## 2026-08-14T17:30 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Branding live preview plays the living background as soon as it is picked: injected `<video>` elements are started explicitly, the still is used as the video poster instead of covering the stream, and living picks fall back to `/media/visual/delivery/{id}/standard-stream.mp4` when list payloads omit `stream_url`.

## 2026-08-14T17:20 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Branding living background picks store the Visual delivery stream, not a still poster, so the slot actually assigns. Live preview plays that stream (no reduced-motion hide in the editor) instead of staying on the still fallback.

## 2026-08-14T14:55 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual In use / Unused follows live assignments: track covers match Visual `ast_*` ids (not just filenames), and brand shell slots (poster, still/living backgrounds, logo, SFX) count as used. Catalogue stays campaign-only; Brand library membership alone is not used.

## 2026-08-14T14:45 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Branding poster/shell picker stores Visual delivery URLs (`card` / stream / SFX optimal), not `/media/special/` or original paths, so slot thumbs and live preview no longer break after a pick. Brand documents resolve those delivery URLs on load when `asset_ids` are set.

## 2026-08-14T14:40 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Visual replace-upload refreshes the working original/master when the same filename is uploaded again (newer intake overwrites a stale `visual/original`). Files → Visual image uploads land in `media/visual/original/` instead of legacy `media/img/original/`.

## 2026-08-14T14:25 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Brand assets Add existing hides files already in the selected library instead of dimming them. Picker tiles use Visual `media_type` plus delivery poster/thumb, so MKV video masters show a preview instead of a document icon.

## 2026-08-14T14:20 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files list thumbnail size control is S / M / L (70 / 100 / 125 px; default M).

## 2026-08-14T14:15 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual / Brand assets list view: thumbnail size toggle (70 or 100 px, default 100) next to Grid/List. Delivery `thumb` is already 100px max edge; list was previously ~44px.

## 2026-08-14T13:55 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual Catalogue names the campaign that uses the file (gallery, cover, poster, press photo, or page), not the Brand on the asset. Shared files can list more than one release; Brand logos with no campaign use show as Orphan.

## 2026-08-14T13:40 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Brand assets: Warehouse column shows Visual or Sound effects (library membership is the brand filter, so members are never Orphan). Audio listen control sits in the Dimensions cell instead of overlapping Size.

## 2026-08-14T13:25 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Brand assets Add existing is multi-select: click tiles to choose several Visual/SFX assets, then Add selected. Members already in the selected Brand library are dimmed and unselectable (delivery-not-ready tiles stay dimmed for that reason).

## 2026-08-14T13:20 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual and Brand assets Dimensions column (and the asset-details Dimensions row) now show the master file pixel size from registry `master_width`/`master_height`, not a delivery variant. Upload heal, image/video delivery builds, and visual metadata heal stamp those fields from the on-disk master.

## 2026-08-14T13:15 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files → Visual and Brand assets list mode add a sortable Dimensions column (largest delivery variant, typically `huge` / stream). Sound-effect rows show an em dash; the dedicated Sound effects panel stays Title / Brand / Size.

## 2026-08-14T13:10 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files asset details modal now previews Brand library stills, living video, and sound effects from Visual/SFX delivery URLs instead of missing `/media/special/` originals; Brand-asset modal Delete is membership Remove (hidden when the asset is assigned or no Brand is selected).

## 2026-08-14T11:25 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Visual delivery adds the `huge` class for future fullscreen views: every still Visual build now emits a ratio-preserving derivative contained within 1920×1080px, without cropping, stretching, or upscaling; registry manifests and freshness checks support non-square dimension policies.

## 2026-08-14T11:12 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Brand library bulk removal now continues past assigned shell assets: removable selections are removed, protected rows remain selected with an Assigned role badge, amber marker, and lock action, and one summary toast reports both outcomes.

## 2026-08-14T11:05 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Fix Brand library removal persistence: legacy `brand_id` migration now seeds `library_asset_ids` only when the field is absent, so subsequent requests no longer re-add explicitly removed assets.

## 2026-08-14T10:47 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Brand assets list actions now use membership semantics: row and bulk controls say Remove instead of Delete, permanent deletion stays in global Visual/Sound effects, and the narrower action column fixes cramped list rows.

## 2026-08-14T10:30 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Brand assets is now an explicit cross-media per-Brand library (`library_asset_ids`) spanning Visual and Sound effects: upload/add/remove management, strict Branding slot pickers, hard deletion guards, shared-ID duplication, and complete PRP portability.

## 2026-08-14T10:00 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: track one-time stream status server-side and show a persistent “Download completed” toast (including the saved filename) only after all bytes were sent.

## 2026-08-14T09:55 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Audio master downloads use the current saved metadata for filenames (`Artist - Title [Version].ext`) instead of the original upload filename; streamed bytes remain the master.

## 2026-08-14T09:50 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: stream large media in 1 MB chunks with the request timeout disabled; restart local PHP with the configured 300-second dev limit so hour-long masters do not fail before the browser starts saving.

## 2026-08-14T09:45 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: follow one-time `download_url` in a hidden iframe so the admin tab is not replaced by a blank download page.

## 2026-08-14T09:40 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: preflight issues a one-time GET token; the browser follows `download_url` via a hidden link so large masters (~140MB) actually save (iframe POST was silently ignored).

## 2026-08-14T09:35 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Admin toasts stay until manually dismissed (× on every toast; no auto-hide timer).

## 2026-08-14T09:30 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: large audio masters (e.g. hour-long Retroscopy episodes) no longer use fetch+blob; preflight then streams via a hidden iframe so ~140MB files save reliably. Local dev server allows longer PHP execution for big streams.

## 2026-08-14T09:25 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Files download: replace post-preflight form submit with fetch+blob save so browsers actually start the download after async auth check; master downloads use the original upload filename when known.

## 2026-08-14T09:20 (offset unknown) — v0.8.24 build 389 — Historical changes

Version evidence: recording commit `1686cb941f57`; deployment date is not inferred.

- Fix Files → Audio download: `download-media.php` now uses configured session storage (`bandpromo_ensure_session_started`) so bulk/row downloads authenticate like other admin APIs.

## 2026-08-13T23:30 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `ad0c60ed078b`; deployment date is not inferred.

- Session end: handoff points next work at Demo PRP refresh (`demo-content` publish) plus a full fresh-install smoke on build 388+. Master-tier and publish-summary slices stay closed.

## 2026-08-13T23:25 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Checkpoint publish-log + build-script cleanup on `main` as **v0.8.23 build 388** and trigger GitHub Release `v0.8.23-build-388` for Site update. Docs aligned for master-tier-complete + scoped publish summary.

## 2026-08-13T23:20 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Build scripts cleanup: remove dead legacy helpers from `optimizeMedia` (special-resize / stem cover dual-write / unused tag readers), `optimizeVideo` (video/optimal dual-write helpers), and `makePlaylists` (unused aliases); drop unused `cover_filename` arg from audio delivery.

## 2026-08-13T23:15 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Publish success summary splits counts by kind: media files, player playlists, share images, and site manifest (no longer lumped as “media”).

## 2026-08-13T23:10 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Publish stats: “New deliverables” no longer counts always-rewritten artifacts. Playlist payloads, social share images, and site.webmanifest only count as created when content actually changes.

## 2026-08-13T23:05 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Publish success banner: end every successful rebuild with a clear “your site is ready” payoff (time, stage result, scoped counts), matching the stage header weight.

## 2026-08-13T23:00 (offset unknown) — v0.8.23 build 388 — Historical changes

Version evidence: recording commit `d06b0b4d5565`; deployment date is not inferred.

- Publish log summary: show elapsed time plus handled / created / up-to-date counts (stages emit BUILD_STATS; path dump removed).

## 2026-08-13T22:50 (offset unknown) — v0.8.21 build 387 — Historical changes

Version evidence: recording commit `2e44f3bfc2da`; deployment date is not inferred.

- Checkpoint master-tier T7 (plan complete) on `main` as **v0.8.21 build 387** and trigger GitHub Release `v0.8.21-build-387` for Site update. Handoff: master-tier idle; resume from TODO/ROADMAP.

## 2026-08-13T22:45 (offset unknown) — v0.8.21 build 387 — Historical changes

Version evidence: recording commit `2e44f3bfc2da`; deployment date is not inferred.

- Master-tier T7 verify complete. Player enrich accepts Visual covers only (`/media/visual/delivery/…`); content autofix rewrites/clears invalid audio `display.cover` and optional playlist payload covers (does not strip playlist `entries`). Local verify: Files index masters, brand slots → delivery/SFX optimal, cover extract → `visual/original`, PRP masters-only paths confirmed. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md) — T0–T7 done.

## 2026-08-13T22:35 (offset unknown) — v0.8.19 build 386 — Historical changes

Version evidence: recording commit `def958d78c76`; deployment date is not inferred.

- Master-tier T6: fail loud and delete shims. Dropped stem `video/photo/optimal` dual-read helpers; pool-ready and video needs-delivery use Visual delivery only. Welcome/demo presence is Demo PRP marker / demo release only (no `bandPromo_*.flac` original probes). `initialSiteSeed` gallery seed uses Visual registry + delivery/`asset_id`. Removed dead original-path shims. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T22:30 (offset unknown) — v0.8.19 build 386 — Historical changes

Version evidence: recording commit `1e069d4b1f58`; deployment date is not inferred.

- Checkpoint master-tier T6 on `main` as **v0.8.19 build 386** and trigger GitHub Release `v0.8.19-build-386` for Site update. Handoff resume point is now T7.

## 2026-08-13T22:25 (offset unknown) — v0.8.18 build 385 — Historical changes

Version evidence: recording commit `7756f71cf2ec`; deployment date is not inferred.

- Checkpoint master-tier T5 on `main` as **v0.8.18 build 385** and trigger GitHub Release `v0.8.18-build-385` for Site update. Handoff resume point is now T6.

## 2026-08-13T22:25 (offset unknown) — v0.8.18 build 385 — Historical changes

Version evidence: recording commit `2ec2167869b3`; deployment date is not inferred.

- Master-tier T5: preferred master formats. SFX WAV originals materialize to FLAC masters (parity with catalog audio); visual ensure-tiers heals empty display from EXIF/XMP or Matroska tags; `visualMasterMetadata.py` is Python 3.6.9-safe. Video MKV remux + living-cover `standard-stream` ready path confirmed. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T22:15 (offset unknown) — v0.8.17 build 384 — Historical changes

Version evidence: recording commit `1f572da4a054`; deployment date is not inferred.

- Checkpoint master-tier T4 on `main` as **v0.8.17 build 384** and trigger GitHub Release `v0.8.17-build-384` for Site update. Handoff resume point is now T5.

## 2026-08-13T22:00 (offset unknown) — v0.8.17 build 384 — Historical changes

Version evidence: recording commit `6b71a46e9e00`; deployment date is not inferred.

- Master-tier T4: Brand assets fold into Visual/SFX. Brand uploads and clones write Visual original + `ast_*` masters (not `media/special/{brand}_{slot}`); shell slots resolve `asset_ids` → delivery; setup creates `media/visual/{original,master,delivery}` and `media/sfx/{original,master,optimal}` (no product img/photo optimal/thumb). PRP SFX packs masters only (refuse row if missing). Login/OG/player drop hardcoded `/media/special/bandPromo_*` fallbacks. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T21:50 (offset unknown) — v0.8.16 build 383 — Historical changes

Version evidence: recording commit `1ca60afbdcf6`; deployment date is not inferred.

- Checkpoint master-tier T3 on `main` as **v0.8.16 build 383** and trigger GitHub Release `v0.8.16-build-383` for Site update. Handoff resume point is now T4.

## 2026-08-13T21:45 (offset unknown) — v0.8.16 build 383 — Historical changes

Version evidence: recording commit `6002a8f30e67`; deployment date is not inferred.

- Master-tier T3: deliverables from masters only. Dropped `process_track_cover` stem `img/optimal|thumb` dual-write and in-place `/media/special` resize; video delivery writes `media/visual/delivery/{ast_*}/` only. `bandpromo_visual_resolve_url` is delivery-only (admin may use master preview, never original as `<img src>`). Gallery/page/player/playlist cover paths no longer invent stem `img|photo|video` URLs; `MEDIA_IMG_BASE` removed from `/play`. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T21:30 (offset unknown) — v0.8.16 build 382 — Historical changes

Version evidence: recording commit `e02e421d71b8`; deployment date is not inferred.

- Checkpoint master-tier T2 on `main` as **v0.8.16 build 382** and trigger GitHub Release `v0.8.16-build-382` for Site update. Handoff resume point is now T3.

## 2026-08-13T20:30 (offset unknown) — v0.8.16 build 382 — Historical changes

Version evidence: recording commit `19b0cbd2c477`; deployment date is not inferred.

- Master-tier T2: working copy is the master. Files index lists by `master_filename` (original is a label); notifications gate on master existence. Public audio play is delivery-only; admin listen uses `variant=master` (original is download-only). Demo original-FLAC playback fallback removed. Publish/Python resolvers and audio collection are master-or-fail; video delivery queue reads Visual video masters; SFX public URL is optimal MP3 only; Download original 404s when missing; delete removes original+master+delivery by asset. Plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T16:10 (offset unknown) — v0.8.15 build 381 — Historical changes

Version evidence: recording commit `cebbcf011190`; deployment date is not inferred.

- Session pause pointer: [SESSION-HANDOFF.md](SESSION-HANDOFF.md) so the next session resumes at master-tier T2 (build 381 on `main`, not shipped). Session start prints the file when present.

## 2026-08-13T16:05 (offset unknown) — v0.8.15 build 381 — Historical changes

Version evidence: recording commit `2da3deab53f6`; deployment date is not inferred.

- Checkpoint T1 identity on `main` without a GitHub Release / Site update package: track covers and living covers persist as visual `ast_*` ids (registry, master tags, playlist payload). Publish extract writes `media/visual/original/embedded-{hash}.*` and registers a Visual master instead of `img/original/{audioStem}.*`; configured-cover minting is gone. Admin living-cover picker stores the asset id; player `cover`/`living_cover` are ids with delivery URLs in `cover_url`/`animated_cover`. Policy and plan: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md).

## 2026-08-13T14:35 (offset unknown) — v0.8.15 build 381 — Historical changes

Version evidence: recording commit `2da3deab53f6`; deployment date is not inferred.

- Master-tier audit: [MASTER-TIER-AUDIT.md](MASTER-TIER-AUDIT.md) inventories original/stem/sidecar working copies after the Demo PRP smoke tests and locks a T1–T7 fix plan (identity `ast_*`, masters as working copies, delivery from masters, Brand/special fold, MKV/IPTC). Living-cover tag policy is now visual asset id.

## 2026-08-13T13:45 (offset unknown) — v0.8.15 build 380 — Historical changes

Version evidence: recording commit `baf5d3e61b5c`; deployment date is not inferred.

- Smoke-test fixes: Files → Audio lists masters-only PRP tracks (index rebuild from registry + `media/audio/master`); `/play` resolves `ast_*` track covers via visual delivery/master (`cover_url` + player fallback) instead of legacy `/media/img/optimal`. PRP collect resolves `ast_*.ext` cover refs; Publish cover lookup checks visual master/delivery and extracts when assigned art is missing.

## 2026-08-13T12:55 (offset unknown) — v0.8.15 build 380 — Historical changes

Version evidence: recording commit `baf5d3e61b5c`; deployment date is not inferred.

- Welcome/demo catalog: treat Demo PRP (not legacy `media/audio/original` FLACs) as the installed starter catalog; FAQ stays advice. Operator-content / Hide demo requires an operator-created release with a track plus a playlist that exposes it; if that catalog is later deleted, the demo is shown again.

## 2026-08-13T11:20 (offset unknown) — v0.8.15 build 380 — Historical changes

Version evidence: recording commit `baf5d3e61b5c`; deployment date is not inferred.

- Setup helper copy: PRP expands to Portable Release Package (not “portable demo campaign”).

## 2026-08-13T10:30 (offset unknown) — v0.8.15 build 379 — Historical changes

Version evidence: recording commit `2cc2e2ba0a18`; deployment date is not inferred.

- Setup layout seed: after Demo PRP import, do not fail when `media/audio/original` is empty — treat already-populated playlist/gallery containers as success, and fall back to playlist masters / `media/audio/master` when seeding from disk.

## 2026-08-13T00:20 (offset unknown) — v0.8.15 build 378 — Historical changes

Version evidence: recording commit `e2f83990c36b`; deployment date is not inferred.

- Publish CI: expand `bP-icons.zip` after seeding icons from the previous app package so required favicons exist before packaging.

## 2026-08-13T00:15 (offset unknown) — v0.8.15 build 377 — Historical changes

Version evidence: recording commit `e71a22251262`; deployment date is not inferred.

- Lean GitHub releases: app packages ship only `bandPromo.zip` + `release-manifest.json`; Demo PRP moves to durable `demo-content` tag (`prepare_demo_content_package.py --publish`); drop operator default-theme ZIP; setup falls back to demo-content manifest; icons seed from app package; release titles stay `bandPromo vX.Y.Z build N`.

## 2026-08-12T23:40 (offset unknown) — v0.8.15 build 377 — Historical changes

Version evidence: recording commit `e71a22251262`; deployment date is not inferred.

- Bootstrap GitHub downloads: restore proven classic cURL first (the HTTP/1.1+IPv4-only path could empty-reply on hosts that already downloaded Demo PRP); try alternate profiles + manual redirect hops; remove upload-ZIP workaround; keep multi-URL manifest candidates.

## 2026-08-12T22:05 (offset unknown) — v0.8.15 build 377 — Historical changes

Version evidence: recording commit `e71a22251262`; deployment date is not inferred.

- Bootstrap: when GitHub release CDN returns empty reply, allow Install from uploaded application ZIP; show outbound probe notes (Atom vs manifest) for hosting support.

## 2026-08-12T21:15 (offset unknown) — v0.8.15 build 377 — Historical changes

Version evidence: recording commit `e71a22251262`; deployment date is not inferred.

- Bootstrap/release downloads: force HTTP/1.1 + IPv4, retry empty GitHub/CDN replies, Atom fallback for newest tag resolve, clearer hosting hint for `release-assets.githubusercontent.com` blocks (“Empty reply from server”).

## 2026-08-12T18:15 (offset unknown) — v0.8.15 build 376 — Historical changes

Version evidence: recording commit `c7ff0986ce61`; deployment date is not inferred.

- Setup first build: show Demo PRP download progress while build.php runs; accept masters-only PRP audio in preflight/playlist/optimize (no media/audio/original required); seed install icons from bP-icons.zip or default-theme; ship icons inside the application package.

## 2026-08-12T17:55 (offset unknown) — v0.8.15 build 376 — Historical changes

Version evidence: recording commit `c7ff0986ce61`; deployment date is not inferred.

- Bootstrap/release manifest load: strip UTF-8 BOM before `json_decode` (Windows rewrites can poison published `release-manifest.json`). Re-published v0.8.15-build-375 manifest without BOM after PRP attach.

## 2026-08-12T17:40 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Checkpoint v0.8.15: Demo PRP on GitHub Releases (workflow uploads .prp); gallery In-use via visual delivery refs; playlist empty release_id -> brand inference; brand-owned player chrome; theme live preview polish.

## 2026-08-12T17:10 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files → Visual In use: gallery reference matching resolves `/media/visual/delivery/{asset_id}/…` to original filenames via the asset registry; stop lowercasing Crockford asset ids in path lookup (which made demo-gallery visuals look Unused); recover empty gallery `asset_id` from delivery paths when materializing.

## 2026-08-12T16:20 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Player brand: when a playlist document has empty `release_id` but all track entries share one release, infer that ownership for effective brand (and fill it on normalize) so release `brand_id` reaches `/play` instead of falling back to the install Base brand.

## 2026-08-12T16:05 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Theme live preview: no shell scrim over player chrome / logo — dim + panel blur apply only to content sections below (playlist selector stays clear).

## 2026-08-12T15:55 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Playlist selector buttons: center-align in Brand live preview and `/play` container.

## 2026-08-12T15:50 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Playlist selector: drop visible “Playlists” label in `/play` and Brand live preview (dropdown/buttons); keep aria-label for accessibility.

## 2026-08-12T15:45 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Theme live preview: show Playlist selector mock (dropdown / buttons / cover flow) above typography, driven by brand `player.playlist_selector`; remove padding on `.theme-preview-shell-header`.

## 2026-08-12T14:10 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Brand-owned player chrome: drop Content → Player Still|Living and playlist-selector toggles; shell prefers living video when assigned (reduced-motion/slow-connection stay still); playlist selector lives on brand `player.playlist_selector` (Base brand drives `/play`); Brand editor radios + theme preview living backdrop; migrate from legacy web-config keys on brand normalize.

## 2026-08-12T13:30 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Theme live preview: add mobile-style media player chrome (cover/poster, track info, prev/play/next, scrubber) above the logo to match `/play` stacked layout; drop the old side-by-side player sample; paint shell scrim from backdrop dim.

## 2026-08-12T12:00 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Theme preview housekeeping: remove unused `.theme-preview-section-title` and `.theme-preview-section-lead` CSS after the header/lead text removal in preview sections.

## 2026-08-12T11:55 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Theme preview architecture cleanup: centralize preview rendering in `theme-preview.js` only; remove duplicate preview markup/style fallback logic from `theme-editor.js`; remove stale preview hint node and canvas wrapper selectors so editor/release preview controllers only pass data/state to the shared renderer.

## 2026-08-12T10:35 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Visual listing fallback: `operator_title` is role label only (e.g. `Track cover`) when `display.title` is empty — no brand/release suffix.

## 2026-08-11T23:30 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Audio upload: after embedded cover extract, register Visual `ast_*` track-covers and run image-delivery so playlist/release cover pickers can use them (no Repair catalog required). Healed existing extracted covers on this install.

## 2026-08-11T23:10 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Demo policy hardening: stop per-file soft-hide on delete (release-level hide only); clear install soft-hidden Brand assets; media pickers match Files (no include_hidden via demo toggle); Settings/Welcome copy drops `bandPromo_*` filename hide wording; new Release create no longer falls back to demo listen URL / active brand preview, forces catalogue refresh, and keeps Catalogue tab URL on the new id.

## 2026-08-11T17:25 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Brand shell media pickers: still/poster/living use Brand assets only (no Visual tab); picker tiles sort A–Z by display title; slot accept filters stills vs living video; hint points at Brand assets + Sound effects.

## 2026-08-11T17:05 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Sound effects: pool ▶ listen preview (same dock as Audio) via `play_url` / optimal MP3; Files modal can save SFX display fields; Brand shell audio slots keep `asset_id` on pick/save, show Listen ▶, and toast when Save is blocked by lock.

## 2026-08-11T16:52 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files asset edit modal: show Alpha (Yes/No) after Dimensions for images.

## 2026-08-11T16:29 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files pools: Visual / Brand assets / Sound effects list headers are sortable (Title, Catalogue|Brand, Size) like Audio; asset edit modal shows Dimensions next to Size (from delivery metadata, refined from original/preview media when loaded).

## 2026-08-11T15:51 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Visual delivery freshness: also compare variant longest-edge to `delivery-contexts.json` max_edge so thumb 100→150 (and similar policy bumps) rebuild without requiring a master change; `BANDPROMO_FORCE_VISUAL_DELIVERY=1` still forces a full rebuild.

## 2026-08-11T14:17 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Demo policy is release-level: `demo_release_id` / `demo_release_hidden` in `data/install-preferences.json` (legacy `demo_catalog_visible` kept as inverse); hide campaign-owned media only (not Brand assets/SFX); refuse hide with `hide_blockers` when non-demo containers still reference demo assets; deny delete of locked demo campaign media; persist id after ensure-demo / Admin bootstrap. Docs: PLATFORM-MODEL, MEDIA-HANDLING, PORTABILITY, AGENTS.

## 2026-08-11T11:50 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Thumbnails: increase `thumb` delivery variant from 100px to 150px to remove blur in Files pool/picker thumbnails.

## 2026-08-11T09:55 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Brand assets upload: operator uploads of `bandPromo_*` names are no longer forever-bundled — clear hide-on-upload, stamp `user-upload` origin, include filename in pool search, and toast when a same-name file is replaced (not a second pool entry).

## 2026-08-10T23:20 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Brand shell media: stop auto-hiding `bandPromo_*` Files → Brand assets / Sound effects when operator uploads exist or Hide demo catalog is on — shell files stay visible while brands still use them (explicit per-file hide unchanged).

## 2026-08-10T23:15 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files pools: wire Brand assets / Sound effects checkbox selection into bulk Download/Delete (listener was Visual-only), and enable those toolbar actions for one or more selected files.

## 2026-08-10T23:05 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files → Brand assets: reuse the Visual display editor in the shared pool modal (title/description/keywords/date) instead of opening details read-only.

## 2026-08-10T22:55 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Brands: bandPromo Default matches demo release lock policy — locked after PRP / on remote hosts; localhost may open Edit and save for PRP source without unlocking; stop force-locking in normalize; API exposes `can_edit` / `platform_default`.

## 2026-08-10T22:50 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Gallery editor Available pool: sort ready and pending media rows by display name.

## 2026-08-10T22:40 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Collapse demo special-cases onto PRP + locked: remove demo track/playlist sync and template seed fallback; `system_managed` no longer freezes edits (normal `locked` + localhost-only unlock for platform demo); stop `bandPromo_*`→demo release inference; demo ensure/create is PRP-only with post-import lock.

## 2026-08-10T19:40 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Demo release lock stickiness: sync no longer force-locks `bandpromo-demo` on CLI/Publish (empty HTTP_HOST) or localhost; only remote HTTP requests re-lock. Localhost unlocks for PRP edits survive builds.

## 2026-08-08T09:40 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Files → Visual / Brand assets: match Audio toolbar density, All/None select chips, list column headers (Title / Catalogue|Brand / Size), grid captions, and ✎ open action; keep Grid/List toggle. Sound effects list headers aligned to the same pattern.

## 2026-08-08T09:15 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Lock IG/TikTok native-post dimensions as deferred (API publish, v2+): IG feed 1080×1350, Stories/Reels & TikTok 1080×1920; do not extend makeSocial beyond OG 1200×630. Docs + delivery-contexts.json.

## 2026-08-08T09:10 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- makeSocial: resolve brand poster from visual master/original first (delivery card only as last resort) so OG Facebook/Twitter crops are not upscaled from the 720px card.

## 2026-08-08T01:00 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Collapse demo special-cases onto release ownership: stop `bandPromo_*`→demo `release_id` inference (registry scan, listing meta, media id helpers); stop normalize/migrate force-ownership for playlist/brand/gallery/Bio; gut demo gallery heal parallel seed; sync demo tracks only from assets already owned by the demo release (no title overwrite). Keep setup PRP import, lock/localhost unlock, hide, duplicate, FAQ shell exclusion.

## 2026-08-08T00:55 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Policy: no special-case demo content handling after release ownership — demo is setup PRP import + lock / localhost unlock + export, hide, duplicate only. Docs (PLATFORM-MODEL, PORTABILITY, AGENTS, TODO); remove normalize/migrate force-`release_id` for Bio/demo gallery and demo title heal; associations follow normal locked-release rules (FAQ still excluded as install shell).

## 2026-08-08T00:40 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Release editor Pages: Available pool was wrong — FAQ (login shell) listed as assignable, Gallery registered as truncated `galle`, and Bio `release_id` cleared then forced back on save. Exclude FAQ/login/required pages from associations, heal `galle`→`gallery`, allow empty Bio ownership on localhost, and scope Bio/Gallery pages to the demo campaign like the protected gallery.

## 2026-08-08T00:35 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Release editor Galleries: keep the protected demo gallery out of Available for other releases (localhost may still reassign it only on the demo campaign); restore drifted demo gallery title to `bandPromo demo`.

## 2026-08-08T00:30 (offset unknown) — v0.8.15 build 375 — Historical changes

Version evidence: recording commit `3d0ea1f64d29`; deployment date is not inferred.

- Localhost demo PRP edits: clear gallery/page associations on bandPromo demo (runtime), unlock the demo release, and stop migrate/normalize/save from re-locking those associations on local hosts (remote installs stay frozen).

## 2026-08-08T00:25 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: fix filter toolbar clickability — row `.media-file-actions { width:100% }` no longer covers catalogue/search controls.

## 2026-08-08T00:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio quick-edit: Release date chip uses the shared ISO date picker (📅).

## 2026-08-08T00:15 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio quick-edit: drop Release/Track chips; empty optional chips show amber label only; Description/Lyrics/Cover open the full track editor.

## 2026-08-08T00:05 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: All/None select pill uses checked/unchecked box glyphs (☑ / ☐).

## 2026-08-08T00:00 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: replace filter-bar select-all checkbox with All/None pill in the list header (left of Track).

## 2026-08-07T23:55 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: right-align/compress Date+Release columns; fix filter bar so select-all is not full-width (single compact row).

## 2026-08-07T23:50 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: restyle filter toolbar (compact, separate from grid) and lock Date/Release/Size headers to the same column tracks as row cells.

## 2026-08-07T23:45 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: Date and Release as separate columns with clickable Track/Date/Release/Size sort headers (default Date ↓).

## 2026-08-07T23:35 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Fix local Windows session split: `bandpromo_configure_session_storage()` now runs from `bandpromo_enforce_https()` so login/player and `session-check.php` share `%LOCALAPPDATA%/bandPromo/php-sessions` (avoids immediate `session_expired=1` after player load).

## 2026-08-07T23:30 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio: Listen (▶) uses green constructive intent (`.media-action-good`), same as edit/download.

## 2026-08-07T23:25 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files → Audio pool: show each track’s publish date (`display_date` from master tags) instead of the catalogue release date; sort prefers the same.

## 2026-08-07T23:05 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: save on close (Done / ✕ / backdrop) instead of blur autosave; Abort discards without writing; status shows Close to save / Unsaved changes.

## 2026-08-07T22:45 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: move listen preview under Master audio asset (no labels; narrower player).

## 2026-08-07T22:40 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files/track editor: admin audio listen preview via authenticated `audio.php` (delivery when ready, else source/master) — compact player in the track editor + ▶ on Files → Audio rows.

## 2026-08-07T22:30 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: place Player tab label inline to the right of the Lyrics/Notes pill (no vertical jump when switching to Notes).

## 2026-08-07T22:25 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: label the comment field as Track description / blurb.

## 2026-08-07T22:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin Markdown help: shared `?` control + modal for restricted player Markdown (track description/lyrics, release & playlist long descriptions); short/meta textareas and page richtext unchanged.

## 2026-08-07T21:45 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: stop autosave loop (silent cover-path sync + dirty signature; no toast/refresh on no_change); taller Lyrics/Notes field (min-height 200px).

## 2026-08-07T21:40 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: restore the compact Lyrics/Notes pill toggle (clearer active state, less space than Catalogue grey tabs).

## 2026-08-07T21:35 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: align with shared editor chrome — cover+`release-cover-meta`, `playlist-settings-field` labels, header autosave status via `visual-asset-display-status`.

## 2026-08-07T21:25 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: denser layout (covers beside chips, smaller previews, sticky status footer) and Catalogue-style autosave on blur/cover change; remove the Save metadata button.

## 2026-08-07T21:18 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: after a real save, refresh the Files → Audio pool when the modal closes (avoids rebuilding the list under the open editor).

## 2026-08-07T21:16 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: style the In release summary chip like Duration/Format (dim label + bold value).

## 2026-08-07T21:15 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: replace the Release name input with a summary chip `In release: …` before Duration (Catalogue owns the name; detail now includes `release_title`).

## 2026-08-07T21:10 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor: Release name is truly read-only (Catalogue owns it; server ignores album edits); drop Track # from the compact summary; label the stats row as Master audio asset.

## 2026-08-07T21:05 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Track editor summary: persist bitrate / sample rate / bit depth on audio registry display; open path reads them (and one-shot inspect+cache when missing) so the compact summary is filled before the first save.

## 2026-08-07T20:55 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Files pools: when demo catalog is shown, keep bundled `bandPromo_*` campaign media visible even if the install already has operator uploads (Settings toggle is the gate; Brand assets still use kind-aware shell replacement hide).

## 2026-08-07T20:50 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Catalogue pool meta: drop the redundant `demo · localhost editable` label on bandPromo demo (localhost editors already know).

## 2026-08-07T20:45 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Migrate real campaigns off invisible `primary` orphan bucket: add `bandpromo_release_migrate_campaign_off_primary()` + `scripts/migrate_primary_campaign.php`; ran locally to move Winter Party → `winter-party` (playlist/brand/assets retargeted; empty primary restored).

## 2026-08-07T20:35 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Welcome-only catalog repair nudge (registry-JSON health snapshot; links to System → Deliverables → Repair catalog; no heavy migrate on nav). Catalogue/release cover previews prefer delivery card/thumb and no longer fall back to multi-MB `/media/*/original/` paints; restored Repair catalog Preview/Apply controls on Deliverables.

## 2026-08-07T20:30 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin nav speed (round 4): hot paths no longer run full asset-registry migrate (scandir/hash/SFX/visual tiers) on every Catalogue load — that alone was ~5s on Google Drive; heavy migrate is opt-in for autofix/bootstrap. Sessions remain under LOCALAPPDATA; get-config 403 fixed earlier this session.

## 2026-08-07T20:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin read-only nav: remove media chmod scans from admin.php entirely; config structure repair only on Settings; Site update/GitHub package checks only when Welcome requests include_package (not on Catalogue/Files notifications).

## 2026-08-07T20:10 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin nav speed (round 2): release PHP session lock in admin-api-guard + session-check + after admin.php auth (Google Drive session files were serializing every API behind ~5s waits); skip media chmod probes on Windows; dedupe get-releases/get-themes catalog fetches.

## 2026-08-07T20:00 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin localhost speed: skip Site update/GitHub checks on localhost (was blocking PHP's single-threaded server 10–20s per navigation); stop auto GitHub refresh + build-log reads on every tab; Files Visual trusts registry delivery variants (no is_file probes) and paints thumb_url/card_url instead of multi-MB originals.

## 2026-08-07T14:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Implement visual naming rebuildability: registry display title/description/keywords/captured_at; Files/picker title-first labels + drilldown edit; still masters write IPTC Core via XMP (EXIF date read-only via Pillow); video masters remux to MKV with Matroska tags (delivery stays MP4); gallery searchable multi-select add/remove; autofix remux+heal; MKV upload allowed.

## 2026-08-07T13:50 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Docs lock: visual naming + rebuildability — registry `display` title/description/keywords/date; still masters keep camera EXIF (read) and write IPTC Core via XMP; video masters remux to MKV with Matroska tags (delivery stays MP4); gallery multi-select picker IA; Twisted Chronicles tour gallery use case keeps fan comment/share (build v0.9+).

## 2026-08-07T12:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Video delivery: keep soundtrack only for `role=gallery`; living covers / shell backgrounds / other roles remux or transcode to silent `standard-stream` (MP4 copy path now strips audio when silent).

## 2026-08-07T12:10 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Sound effects three-tier: `media/sfx/{original,master,optimal}` with `ast_*` masters, tagless 192k delivery MP3s, playback prefers optimal; PRP packs SFX masters; upload/migrate/delete wired.

## 2026-08-07T12:00 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- PRP export is masters-only for real: audio/visual omit `original/` bytes (registry keeps `original_filename`); SFX still ships `media/sfx/original` (its only working tier).

## 2026-08-07T11:50 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- PRP visual export: pack unified `media/visual/original` + `media/visual/master` only (stop dual-packing legacy `img`/`photo`/`video`/`special` copies).

## 2026-08-07T11:40 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Admin CSRF: `get_csrf_token()` / get-admin-csrf now rotate expired tokens instead of re-issuing a token `validate_csrf_token()` would reject; max age raised to 12h (fixes Backup delete and other mutations after long admin sessions).

## 2026-08-07T11:25 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Publish build no longer requires Demo PRP / default-theme download: Admin Publish skips ensure; setup passes `ensure_demo` for first-run PRP import only; demo ensure no longer hard-depends on legacy default-theme media ZIP.

## 2026-08-07T11:20 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Tagless delivery audio (locked): delivery MP3s strip all ID3/APEv2 after build; freshness treats tagged files as stale; Media Session / Cast use registry+playlist metadata (docs: DELIVERY-ARCHITECTURE, PLATFORM-MODEL, MEDIA-HANDLING, FEATURES).

## 2026-08-07T10:55 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- PRP export resolves track `display.cover` / `living_cover` filenames to visual asset ids (so still sidecars + living videos are packed); MP3 master/delivery writes strip leftover APEv2 so ID3 is the sole tag source.

## 2026-08-07T10:15 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Large backup/PRP downloads: stream in 1 MiB chunks with Accept-Ranges (avoid PHP `readfile` OOM/`ERR_INVALID_RESPONSE` on multi-GB archives); do not emit JSON after headers are sent.

## 2026-08-06T22:50 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- PRP export is a background backup job (queue → build → Ready download in System → Backup list), matching full site backup behavior.

## 2026-08-06T22:45 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- Catalogue + System → Backup & export: export portable release package (`.prp`) with download; platform demo release is editable on localhost only (still protected/undeletable on all hosts).

## 2026-08-06T22:30 (offset unknown) — v0.8.14 build 374 — Historical changes

Version evidence: recording commit `ffb8ea49906d`; deployment date is not inferred.

- PRP implementation wave: export emits `.prp` with masters-only registry (strip delivery), FAQ excluded, VERSION/`platform_demo` flags; import keeps IDs with operator collision UI (refuse/overwrite/skip/allocate) and system demo overwrite; Cover flow default; player page tabs follow current track `release_id`; Gallery page in demo package + registry; release packaging builds `bandPromo-demo.prp`; campaign duplicate (shared media) + multi-ref delete guard.

## 2026-08-06T22:00 (offset unknown) — v0.8.13 build 372 — Historical changes

Version evidence: recording commit `dcea08afcf23`; deployment date is not inferred.

- Docs lock: portable release packages (PRP / `.prp`) as the campaign handoff contract — PORTABILITY, PLATFORM-MODEL, ACCESS-MODEL, TODO, AGENTS, FEATURES. Demo PRP = Bio+Gallery; FAQ system-owned; Primary = invisible orphan bucket; Cover flow + Living install chrome; contextual pages by current track release; duplicate shares media; follow-ups for log UID + backup rewrite.

## 2026-08-06T17:15 (offset unknown) — v0.8.13 build 372 — Historical changes

Version evidence: recording commit `4da36f7e10b3`; deployment date is not inferred.

- Vendor bootstrap: if host pip rejects manylinux2014 tags (common on Python 3.6 shared hosts), unpack matching `scripts/vendor-wheels/*.whl` directly into `scripts/vendor/` and log pip failure tails.

## 2026-08-06T17:00 (offset unknown) — v0.8.13 build 371 — Historical changes

Version evidence: recording commit `be9a4a988751`; deployment date is not inferred.

- Python **3.6.9 hard floor** for all `scripts/`: 3.6-safe syntax/APIs (`bandpromo_python_path`, `version_format`, `build_release_package`, `backfillWavAudioToFlac`); cp36 offline Pillow/xxhash wheels + requirements env markers; `check_python36_compat.py` gate in Template integrity CI; INSTALL/AGENTS document the floor.

## 2026-08-06T15:40 (offset unknown) — v0.8.13 build 370 — Historical changes

Version evidence: recording commit `83dd5d1b7272`; deployment date is not inferred.

- Vanilla build hygiene: install Python deps into site-local `scripts/vendor/` (offline `scripts/vendor-wheels/` matched to host Python); quiet xxhash spam; ffmpeg diag respects bundled `scripts/bin`; demo gallery seeds/heals Rollercoaster via visual `asset_id` contract; rollercoaster required in default-theme starter media; optimizeVideo accounts for registry original filenames.

## 2026-08-06T14:50 (offset unknown) — v0.8.13 build 369 — Historical changes

Version evidence: recording commit `ac177585feec`; deployment date is not inferred.

- Site update follow-up: always auto-start **Rebuild all deliverables** on `run_recommended=1` (no longer gated on build-required state, which could skip the rebuild after redirect); toast copy matches whether rebuild started; package update always returns Deliverables follow-up; notification CTA says **Open Dashboard → Site update**.

## 2026-08-06T11:45 (offset unknown) — v0.8.12 build 368 — Historical changes

Version evidence: recording commit `68cf05b3b760`; deployment date is not inferred.

- System → Security: install sanity check compares managed Apache/PHP stubs to `biblioteca/templates/runtime/`, with preview/repair (CSRF + audit) for missing/empty/drifted files; writes `log/security-sanity-latest.json`. Build preflight also seeds missing protection stubs.

## 2026-08-06T10:50 (offset unknown) — v0.8.12 build 368 — Historical changes

Version evidence: recording commit `68cf05b3b760`; deployment date is not inferred.

- Repo hygiene: drop IDE prefs (`.vscode/`, `.editorconfig`) from git; fully ignore `data/`, `log/`, and `backups/`; move Apache/PHP host stubs into `biblioteca/templates/runtime/` so setup regenerates them when missing.

## 2026-08-06T10:00 (offset unknown) — v0.8.12 build 368 — Historical changes

Version evidence: recording commit `68cf05b3b760`; deployment date is not inferred.

- Git policy: ignore the entire `/media` tree and untrack remaining demo/special assets; package theme/demo ZIPs from on-disk media (CI seeds from the previous default-theme ZIP); keep `media/.htaccess` as a tracked template under `biblioteca/templates/` (later moved to `runtime/`).

## 2026-08-05T21:15 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Checkpoint: responsive player contract, seek-only scrubber, mobile portrait density, track-info rename, support CTA hardening, and floating-widget cleanup for tester release.

## 2026-08-05T21:05 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Housekeeping: remove dead Ko-fi floating-widget loader left after support CTA standardization; update third-party notices to match the in-flow link-only support path.

## 2026-08-05T21:00 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Playlist coverflow: drop selector/coverflow margins and align thumbs tightly so the playlist strip no longer wastes vertical space.

## 2026-08-05T20:40 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Mobile portrait compression: rename `.info-container` to `.track-info`; replace native audio chrome with a slim seek/time scrubber; tighten stacked player chrome and fit content tabs on one row without overflow.

## 2026-08-05T20:05 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Playlist coverflow: remove vertical padding so the selector strip hugs the cover thumbs in every view.

## 2026-08-05T19:45 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Player sizing limits: cap release logos at 100px high on large screens and 80px in compact/phone layouts; cap the active playlist cover at 80px below the full landscape-desktop layout.

## 2026-08-05T15:20 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Responsive follow-up: keep measured prose blocks as full-width flex rows so quarter-width Bio media stays in one row; hide the player rail scrollbar while retaining short-viewport scrolling.

## 2026-08-05T14:15 (offset unknown) — v0.8.12 build 367 — Historical changes

Version evidence: recording commit `9cd0f9c219f5`; deployment date is not inferred.

- Responsive player contract: replace competing device/pointer grids with stacked + dimension-aware split modes; separate cover/rail/content measures; center readable Notes/prose while keeping galleries wide; scroll narrow tabs to the active view; wire validated body/heading brand fonts at runtime; standardize the support CTA as an in-flow, contrast-checked link with a reduced-motion-safe intermittent halo.

## 2026-08-05T13:40 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Checkpoint housekeeping: ignore local theme/demo release package work directories so generated extraction trees never enter Git.

## 2026-08-05T12:00 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Player layout: support link sits in-flow under the player (`#beggars-banquet`) instead of fixed overlay; player rail capped with vw so content keeps a fair share (`--player-rail` / responsive `--card-size`).

## 2026-08-04T23:20 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Notes cue-sheet polish: fix CSS specificity so base heading rules no longer force coral on h2+; softer hierarchy (accent intro, calm entries, hairline separators), body 1.35, readable padding.

## 2026-08-04T23:15 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Player Notes mode: denser cue-sheet Markdown (`player-markdown--notes`) — tighter rhythm, body line-height 1.2, only h1 keeps primary accent; entry headings step down in white/muted.

## 2026-08-04T23:00 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Player responsive grid: mediaplayer column tracks `--card-size` + side gutters (`calc(...) 1fr`) instead of a greedy `minmax(0, 800px)` track that left empty player chrome and crushed `#content-container`.

## 2026-08-04T22:50 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Player Markdown: restore a clear h1–h4 size spread for operator styling; paragraph line-height 1.1; keep tight heading→paragraph gaps.

## 2026-08-04T22:45 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Player Markdown spacing: tighter heading→paragraph gaps and compact heading sizes (system default; not a brand control).

## 2026-08-04T22:15 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Brand Panel blur also applies to playlist rows, page and gallery panels (same `--panel-blur` token as lyrics/login).

## 2026-08-04T22:00 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Tester feedback: lyrics/Notes Markdown now renders headings/lists (lyrics keeps hard line breaks; Notes uses default paragraphs); Branding adds Readability controls (backdrop dim + panel blur); accent alpha stays auto-derived from Primary/Secondary.

## 2026-08-04T21:45 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- TODO: capture Delivery smoothness leftovers (orphan visual delivery GC, Deliverables skip/reuse summary, Visual pool honesty polish); Cursor plans closed with remaining audit todos deferred here.

## 2026-08-04T21:25 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Track details form: Lyrics/Notes field uses only the role toggle (no duplicate field label); textarea `aria-label` follows the active role.

## 2026-08-04T21:10 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Publish fix: starter-pack install no longer fails on Google Drive `desktop.ini` (skip during copy_tree; workdir cleanup is best-effort with retries after a successful install).

## 2026-08-04T20:55 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Operator label rename: install **Active** brand → **Base** brand (Set as base / Base badge / help copy). Storage pointers (`active_theme_id` / `active_brand_id`) unchanged.

## 2026-08-04T20:50 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Branding editor: hide Brand narrative (mood/keywords/tone) from the operator UI for now; fields remain in brand documents for future premade themes / AI helpers.

## 2026-08-04T20:35 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Branding Shell media: cover-style overlay ✎/↺ on larger slot previews; tightened operator helper copy on the Branding editor.

## 2026-08-04T20:20 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Branding Shell media: replace the in-editor Brand assets drag/click pool with per-slot ✎ pickers (same shared media picker as covers); logo → Brand assets, poster/still → Visual+Brand assets, living → Visual video, SFX → Sound effects; picker tiles pass `asset_id` into brand `asset_ids`.

## 2026-08-04T19:30 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Playlist operator UX: friendly pool meta (`Published DATE from the release "TITLE" (N tracks)`); pin default playlist via `install.pointers.default_playlist_id` (player fallback remains latest public `publish_date`); `package_type` + `play_order` (`stored`/`reverse`, shows/podcasts default reverse) in storage, settings UI, and player payload track order. Playlist settings saves no longer wipe published player tracks (order applies at load time).

## 2026-08-04T18:35 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Per-track text panel role: Lyrics ↔ Notes toggle in Files → Audio (`display.text_role` + optional `notes_label`, default player nav Tracklist); same Lyrics tag/registry content; player `syncLyricsTab` renames the locked nav; live overlay on playlist payload without full Publish.

## 2026-08-04T17:45 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Brand shell override runtime: player applies release-brand logo + still/living backgrounds on playlist select (payload `brand_styles[].assets`); CSS tokens unchanged; install Active baseline kept for empty slots and login SFX; system scrim over busy shell media; living background re-attaches after playlist switch.

## 2026-08-04T17:40 (offset unknown) — v0.8.12 build 365 — Historical changes

Version evidence: recording commit `3b3126009fce`; deployment date is not inferred.

- Visual identity M4–M6: stop stem dual-write + register-or-fail; Files `operator_title`; shell `asset_ids` heal; release campaign export ZIP (`export-release-package.php` / `bandpromo_release_campaign_export_to_zip`) with registry subset; import merges `data/assets/registry.json`.

## 2026-08-04T17:10 (offset unknown) — v0.8.12 build 365 — Historical changes

Version evidence: recording commit `3b3126009fce`; deployment date is not inferred.

- M4/M5: stop visual stem optimal/thumb dual-write; register-or-fail skips unregistered image/video intake on Publish; resolver drops stem optimal dual-read (delivery → unified original/master → intake); shell heal backfills brand `asset_ids`; Files Visual exposes `operator_title` (role + context). Physical `media/special/` fold deferred; M6 export still open.

## 2026-08-04T16:20 (offset unknown) — v0.8.12 build 364 — Historical changes

Version evidence: recording commit `d89b2c5568b4`; deployment date is not inferred.

- M3 XXH3 skip-if-fresh: audio + visual image delivery compare master XXH3 to `delivery.source_xxh3` (mtime only as legacy one-build fallback); `xxhash` added to scripts/requirements.txt; PHP stores/looks up `content_xxh3` alongside legacy `content_sha256`; Publish logs “already up to date (master XXH3 match)”; force via `BANDPROMO_FORCE_AUDIO_DELIVERY` / `BANDPROMO_FORCE_VISUAL_DELIVERY`.

## 2026-08-04T15:05 (offset unknown) — v0.8.12 build 363 — Historical changes

Version evidence: recording commit `f7cd5a3d137a`; deployment date is not inferred.

- M2 visual masters: `media/visual/original/` + `media/visual/master/ast_*.{ext}` with relocate/materialize helpers; new visual registrations get ULID master filenames; registry migrate + Content autofix backfill existing assets; optimizeMedia/optimizeVideo/makeSocial read master-first (legacy intake fallback); delete removes tier files; gitignore unified original/master trees.

## 2026-08-04T14:10 (offset unknown) — v0.8.12 build 363 — Historical changes

Version evidence: recording commit `f7cd5a3d137a`; deployment date is not inferred.

- M1 complete: brand shell parallel `asset_ids` map (normalize/resolve/sync + theme-editor drag/click writes); `makeSocial.py` prefers active brand poster `asset_id` → visual delivery; page picture picker persists `block.asset_id`; Content autofix backfills brand/gallery/page asset_ids and rewrites audio `display.cover` / `living_cover` filenames to `ast_*` when registered.

## 2026-08-04T13:55 (offset unknown) — v0.8.12 build 366 — Historical changes

Version evidence: recording commit `ffac72b60052`; deployment date is not inferred.

- Publish fix: `optimizeMedia.py` summary referenced removed `photo_count`/`img_illus_count` after M4 register-or-fail, causing `NameError` and failing Rebuild all deliverables; summary now reports `orphan_count` and visual rebuilt/fresh/failed counts.

## 2026-08-04T13:20 (offset unknown) — v0.8.12 build 363 — Historical changes

Version evidence: recording commit `f7cd5a3d137a`; deployment date is not inferred.

- M1a visual `asset_id` read-path: page picture allowlist accepts `/media/visual/delivery/` (+ resolve by `asset_id`); gallery entries/materialize prefer registry delivery URLs; track-cover and living-cover resolvers accept `ast_*` with filename dual-read.

## 2026-08-04T12:55 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Policy lock: Visual identity completion track (M1–M6) — three-tier visuals like audio, `asset_id` addressing before on-disk masters, XXH3 for freshness/dedupe (not mtime; SHA-256 only for release ZIP crypto), operator role+context titles, shared-ref delete, replace-upload same `ast_*`, release packages require registry subset + import merge (no analytics). PLATFORM-MODEL / MEDIA-HANDLING / PORTABILITY / TODO / ROADMAP updated; Brand-assets fold absorbed into M1–M4.

## 2026-08-03T23:25 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Publish build log: fold stage label into the `====` script banner (`Stage N/M — …` + `Script: …`) instead of a separate `── Stage ──` line above `Running:`.

## 2026-08-03T23:05 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Audio delivery tag reader: MP3 masters use ID3 frames (`TIT2`/`TPE1`/…); optimizeMedia was probing EasyID3-style keys on raw `mutagen.mp3.MP3`, so the build falsely logged “no artist/title” and could rewrite delivery ID3 empty after copy. Reader now matches `audioMasterMetadata.py`, fills missing fields from registry display, and uses `TBPM` correctly.

## 2026-08-03T22:55 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Restore audio description/lyrics/cover from unregistered leftover masters onto matching live `ast_*` assets (identity match); writes tags onto the live master and re-links Visual pool sidecars. Wired into Content autofix audio-display sync and full Publish preflight. Local Retroscopy hour tracks restored (10/12 with pool covers; #06/#07 had no leftover sidecar — embedded art only).

## 2026-08-03T22:45 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Files → Audio empty titles/edit: registry `display{}` was blank after re-register even though masters had tags (C/A/T badges all red; editor looked empty). Full Publish preflight now rebinds stale release/playlist links and fills incomplete audio display from master tags (skips rows that already have title+artist+duration). Local install display cache refreshed; intentional orphans (e.g. Party with a banana) stay unassociated.

## 2026-08-03T22:30 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Content autofix: rebind stale release/playlist audio membership when registry IDs were replaced (re-upload). Matches live assets by artist/title identity (including `#06` ↔ `#06 FINAL` / `#11 NEWER WIP` suffixes), repairs playlist `entries` (not only legacy `tracks`), and clears player payloads so the next publish rebuilds from live masters. Files → Audio “orphan” means not on a release — true unassociated uploads stay orphaned.

## 2026-08-03T22:05 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Audio delivery skip-if-fresh: store master `source_mtime` on `assets[].delivery` after a successful build; later Publish/optimize skips unchanged masters (logs “already up to date”), records skipped counts, and only requires ffmpeg when a track actually needs a rebuild (`BANDPROMO_FORCE_AUDIO_DELIVERY=1` forces all).

## 2026-08-03T21:55 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Publish audio log: lead with track title/artist (tags + catalog display), put `ast_*` filename after source tier, clarify track-cover lines (Files assignment vs embedded art), and process the delivery queue in artist/title order instead of raw master-filename sort.

## 2026-08-03T21:35 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Shell media install harden: restore/heal missing demo poster paths (cover→share fallback), brand duplicate no longer keeps a broken missing-file path when cloning from locked bandPromo Default, Publish runs shell-media heal before build, starter-pack checks include `bandPromo_cover.png`, and social-assets diagnostics stop telling operators to edit the locked default brand.

## 2026-08-03T21:25 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Publish social-assets failure: when the share/poster source file is missing, `makeSocial.py` now names the config keys, active brand + poster slot, operator fix path (Content → Branding → Shell media), demo `bandPromo_*` note, and nearby `media/special/` images; `makePlaylists.py` cover warning points at the same Branding poster slot.

## 2026-08-03T21:15 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Content editors: put a left-aligned ← Back control on Playlist, Gallery, Pages, and Branding edit headers (same pattern as Catalogue release edit); drop named ← Playlists/Galleries/Pages/Branding buttons on the right.

## 2026-08-03T21:10 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Brands: allocate opaque `brd_{ulid}` storage ids on duplicate (including setup “Your own brand”); Content → Branding pool shows title + locked/active only — no copy-copy slugs. Legacy ids remain valid; PLATFORM-MODEL documents the contract.

## 2026-08-03T21:00 (offset unknown) — v0.8.12 build 362 — Historical changes

Version evidence: recording commit `90affadf8958`; deployment date is not inferred.

- Files Visual/Brand/SFX asset modal Delete: capture the selection key before closing the modal so confirm no longer opens with an empty file list (and silently no-ops).

## 2026-08-03T14:25 (offset unknown) — v0.8.11 build 361 — Historical changes

Version evidence: recording commit `9c22bbc85d71`; deployment date is not inferred.

- Player coverflow: resolve playlist catalog art via visual delivery thumbs (not only legacy img/photo thumb paths), then fall back to owning release poster and first track cover so coverflow no longer shows letter placeholders when a playlist poster was never set.

## 2026-08-03T13:50 (offset unknown) — v0.8.11 build 360 — Historical changes

Version evidence: recording commit `a1f7e5db1d72`; deployment date is not inferred.

- Delivery smoothness P0+P1a: tag/cover saves keep last-good `/play` payloads (no empty wipe), sync ID3 onto existing optimal MP3s, quiet-republish affected playlists, and clear false “Prepare your songs” pending; shared covers use exact SHA-256 of intake/embedded bytes to link existing Visual assets instead of extracting per-stem clones, with migrate hash backfill + content-hash dedupe.

## 2026-08-03T12:57 (offset unknown) — v0.8.11 build 359 — Historical changes

Version evidence: recording commit `383a099516cd`; deployment date is not inferred.

- Post-upload delivery false failure: parse the JSON result from light Python tasks even when cover-conversion progress printed on stdout; route delivery-script progress to stderr so PHP sees a clean JSON payload.

## 2026-08-03T12:46 (offset unknown) — v0.8.11 build 358 — Historical changes

Version evidence: recording commit `9215e17b868a`; deployment date is not inferred.

- Hotfix HITZ deliverables: `stdio_utf8.py` no longer uses `from __future__ import annotations` (SyntaxError on host Python &lt; 3.7).

## 2026-08-03T12:40 (offset unknown) — v0.8.11 build 357 — Historical changes

Version evidence: recording commit `b72436971e28`; deployment date is not inferred.

- Fix post-upload audio delivery prep: light Python tasks now receive a resolved `FFMPEG_PATH`, ffmpeg detection checks bundled `scripts/bin` and return codes, and UTF-8 stdout setup is idempotent so importing `makePlaylists` + `optimizeMedia` no longer closes stdout (`ValueError: I/O operation on closed file` on HITZ FLAC uploads).

## 2026-08-03T12:27 (offset unknown) — v0.8.11 build 356 — Historical changes

Version evidence: recording commit `ddebac610789`; deployment date is not inferred.

- Playlist cover picker: show a pending preview immediately on selection (same pattern as release covers), resolve `/media/...` paths when `poster_preview_url` is not yet available, keep overlapping autosaves queued, and sync the saved asset id after PATCH so edit mode does not leave “No cover selected” after a successful save.

## 2026-08-03T12:25 (offset unknown) — v0.8.11 build 356 — Historical changes

Version evidence: recording commit `ddebac610789`; deployment date is not inferred.

- Media picker modal: stop nested preview `<button>` inside tile `<button>` (HTML reparsing scattered labels across the grid); restyle picker tabs without Content sub-tab accent chrome.

## 2026-08-03T12:20 (offset unknown) — v0.8.11 build 355 — Historical changes

Version evidence: recording commit `f59079c69913`; deployment date is not inferred.

- Admin toasts: warning/error stay 10–20s with a dismiss control (success ~4.5s); track editor never fills Title with a ULID master filename — uses original stem / Untitled like the Files list.

## 2026-08-03T11:45 (offset unknown) — v0.8.11 build 354 — Historical changes

Version evidence: recording commit `93ff1796b0ef`; deployment date is not inferred.

- Upload → edit → playlist without full Rebuild: audio upload fills registry display from master tags (filename-stem fallback), prepares delivery MP3s under master stems (`ast_*.mp3`), and surfaces delivery/scan failures in Notifications; playlist save delivers any missing MP3s and republishes that playlist’s player payload so `/play` works without Rebuild all deliverables.

## 2026-08-03T11:10 (offset unknown) — v0.8.11 build 353 — Historical changes

Version evidence: recording commit `fd2f43180025`; deployment date is not inferred.

- Player branding follows the selected playlist’s owning release (`playlist.release_id` → release brand), not per-track `brand_id`. Playlist payload exposes `brand_id` + `brand_styles`; tracks no longer carry player brand. Docs and Branding help updated. Also: full Publish no longer resets install Active brand to bandPromo Default (Demo Release seed claims Active only when the pointer is empty).

## 2026-08-03T10:55 (offset unknown) — v0.8.11 build 353 — Historical changes

Version evidence: recording commit `fd2f43180025`; deployment date is not inferred.

- Stop full Publish from resetting the install Active brand to bandPromo Default: Demo Release ensure/seed no longer claims `active_brand_id` when an operator brand is already set (first-run empty pointer only). Clarify Branding help — Active = login/shell baseline; player tokens follow the playing track’s release brand, not the opened playlist.

## 2026-08-02T22:55 (offset unknown) — v0.8.11 build 352 — Historical changes

Version evidence: recording commit `3b071bd3ec29`; deployment date is not inferred.

- Release cover picker: queue overlapping autosaves so a new cover is not dropped while another save is in flight; keep a pending preview URL after selection; map registry intake aliases (`img`/`photo`) to real `/media/...` paths; fall back visual preview URLs to intake originals when delivery variants are missing.

## 2026-08-02T22:40 (offset unknown) — v0.8.11 build 351 — Historical changes

Version evidence: recording commit `8bb6de83d415`; deployment date is not inferred.

- Site update discovery: when `api.github.com` is blocked, resolve the newest package from the public Releases Atom feed (includes prereleases) before falling back to `/releases/latest`. Publish closed-beta packages as GitHub latest (`prerelease=false`) so stuck hosts still see updates. Includes track-editor Title/Version + optional Release name fix from build 350.

## 2026-08-02T22:30 (offset unknown) — v0.8.11 build 350 — Historical changes

Version evidence: recording commit `4ca15275e5b9`; deployment date is not inferred.

- Track editor: stop mashing Version into Title (registry detail now returns separate fields); Release name is optional there because Catalogue → Release owns the campaign name.

## 2026-08-02T22:05 (offset unknown) — v0.8.11 build 349 — Historical changes

Version evidence: recording commit `0835f1eaf900`; deployment date is not inferred.

- Site update: always show Check again (including quiet up-to-date), and force a live GitHub package check when Dashboard loads, so a 15-minute notifications cache cannot hide a freshly published tester build.

## 2026-08-02T21:55 (offset unknown) — v0.8.11 build 348 — Historical changes

Version evidence: recording commit `5ecd036cff79`; deployment date is not inferred.

- Fix visual asset registry duplicate storm: lookup/register/backfill now reuse one visual row per original filename (update intake bucket in place instead of minting a new `ast_` ID on bucket mismatch); migrate prunes orphan duplicate visuals; unregister removes all rows for a basename; optimizeMedia dedupes the visual queue by filename so Publish cannot reprocess hundreds of clones of the same file (e.g. Lipstick Logo on HITZ).

## 2026-08-02T20:55 (offset unknown) — v0.8.10 build 347 — Historical changes

Version evidence: recording commit `e82ee3ecd759`; deployment date is not inferred.

- Checkpoint v0.8.10 build 347 for closed-beta: Catalogue release associations + autosave, preview cleanup, ADMIN-UI intent ladder, and USE-CASES / PLATFORM-MODEL mental-model docs (Vanilla, Twisted Chronicles, HITZ).

## 2026-07-22T15:25 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Document closed-beta use cases (Vanilla, Twisted Chronicles, HITZ) in `docs/USE-CASES.md`; lock operator mental model (active vs release brand, global vs contextual player pages, Lyrics/Tracklist role) in `PLATFORM-MODEL.md`; reconcile FEATURES/MEDIA-HANDLING/ROADMAP/TODO/AGENTS and Catalogue help; mark Gallery player tab removed and playlist catalog rules as shipped.

## 2026-07-22T13:52 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Hide the Association empty list under Catalogue Preview / Base info: `#releaseAssociationActiveList { display: flex }` was overriding the `hidden` attribute (same class of bug already fixed for Associated tracks).

## 2026-07-22T13:50 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue Preview no longer shows the Tracks/Playlists/Galleries/Pages/Branding/Press kit tabbed surface under the cover; keep cover meta, brand preview, and long description preview only.

## 2026-07-22T13:45 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Align admin controls with `docs/ADMIN-UI.md`: pool tools use `.icon-btn--pool` (+ danger/active), delete confirms use `.btn-danger`, bare `button` coral only when unclassed, chips/media intents share tokens, gallery ✕ aliases layout remove, backlog cleared.

## 2026-07-22T13:30 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue association pools use the same bordered playlist-row chrome as Available tracks. Document admin button/intent colors in `docs/ADMIN-UI.md`; add shared `--intent-*` tokens, `.btn-secondary` / `.btn-danger`, and drop duplicate media-action panel color rules.

## 2026-07-22T13:15 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release track membership and playlist/gallery/page associations now autosave on change (drop/✕), matching Base info. Remove the Catalogue `Save release` button and staged-dirty confirm flow.

## 2026-07-22T13:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Show the ✕ remove control on Associated playlists/galleries/pages again: those rows were incorrectly marked readonly, which hid the button via page-editor CSS.

## 2026-07-21T23:58 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Fix Release association drag-and-drop: Available playlists/galleries/pages no longer use the track-editor `.dragging` collapse class (which zeroed the row mid-drag). Harden Associated drop targeting and allow double-click to associate as a fallback.

## 2026-07-21T23:10 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Autofit the Release Base info Long description textarea to its content (no inner scrollbar).

## 2026-07-21T23:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue Preview / Base info now includes a `Long description preview` under Brand preview, rendering the release description as Markdown via the shared player markdown helper. Cover summary stays blurb-only.

## 2026-07-21T22:57 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Label the Base info / Catalogue Preview brand card with a `Brand preview` heading.

## 2026-07-21T22:55 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue Preview and Base info now show the associated brand card (logo shell, mood, swatches) directly under the cover/title preview, so branding is visible without opening the Branding drill-down tab.

## 2026-07-21T22:20 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release editor Playlists/Galleries/Pages tabs now use Available ↔ Associated pools like Tracks: unassigned-only available items, ✕ to unassign, drag to associate, staged until Save release. Demo/protected containers stay immovable; another release's membership is never stolen from the available pool.

## 2026-07-21T20:16 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Promote the Release editor and contextual right-column headings from `h4` to `h3`.

## 2026-07-21T20:14 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Promote the Catalogue heading in the Release editor card from `h3` to `h2`.

## 2026-07-21T20:08 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Consolidate Release save feedback into one top-right card button; remove the inline Title status. Base info preview updates live while typing, fields persist on blur/change, and validation failures use operator toasts.

## 2026-07-21T19:58 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Clarify that Release Long description allows Markdown directly in its field label.

## 2026-07-21T19:56 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Expand Release Blurb and Long description to full-width multiline fields with labels above; increase their visible heights.

## 2026-07-21T19:54 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Move the Release editor section tabs directly beneath the `← Back / Release editor` header, outside the Base info form card.

## 2026-07-21T19:50 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Simplify Release Base info ordering to Title, Release date, Press contact, Branding, Blurb, Long description. Remove the Press kit/Enjoy here headings, Credits, streaming links, press-photo controls, and associated helper copy; deferred values remain preserved for a later schema redesign.

## 2026-07-21T19:35 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Consolidate Release editing around a first `Base info` tab: Title, Release date, Short description, Branding, and all EPK fields live there. Remove standalone Branding/Press kit tabs and their previews; Tracks now lazy-loads the full membership editor only when selected.

## 2026-07-21T19:25 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release track membership is now explicitly unordered: Associated tracks uses a simple artist/title/duration list with no numbering or drag handles; available tracks can still be dropped in and the associated list re-sorts by track date, artist, title. Release saves no longer rewrite master tags or persist per-release track numbers; playlists remain the only ordered listening products.

## 2026-07-21T19:07 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Give each Release editor tab a contextual right-column heading: Associated tracks/playlists/galleries/pages, Brand preview, and EPK preview.

## 2026-07-21T19:02 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Label the Release editor’s right column `Track editor` while the Tracks tab is active; Branding remains `Live preview`.

## 2026-07-21T18:55 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Restore the local Retroscopy release → `hitz-copy` brand link after detecting an editor-transition overwrite during lazy-template verification.

## 2026-07-21T18:50 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release editor tabs now lazy-inject their left-column editor templates. Branding and Press kit controls do not enter the DOM until selected; Press kit refreshes its saved data on activation, while the right column remains the corresponding live/read-only preview.

## 2026-07-21T18:40 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release editor templates: Branding shows its selector on the left and the shared Content → Branding live preview on the right; Press kit owns the existing EPK form and a read-only preview. Non-Track tabs suppress track/cover editor surfaces.

## 2026-07-21T18:25 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Wire the Release editor tab-row state and move the Branding selector into a Branding panel beneath it. Other editor tabs remain content-empty for incremental wiring.

## 2026-07-21T18:22 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Reuse the Preview tab-row styling under Release editor Short description for Tracks, Playlists, Galleries, Pages, Branding, and Press kit; buttons are intentionally not wired yet.

## 2026-07-21T18:15 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Remove unused Release EPK Tagline and Genre from the editor and Press kit preview. Existing values remain preserved during saves/imports for package compatibility; EPK audit presence now uses fields with actual operator/runtime surfaces.

## 2026-07-21T18:10 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Reorder the Release editor’s primary fields as Title, Release date, Branding, Short description; align them as consistent labelled rows and move Short description out of the Press kit section.

## 2026-07-21T18:05 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Remove Catalog ID and its helper from the Release operator UI and pool subtitle; retain the underlying optional schema field for package/backward compatibility.

## 2026-07-21T18:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release editor header now reads `← Back  Release editor`; the form begins below with horizontal Title and Release date rows. Remove the release-date and Branding helper paragraphs.

## 2026-07-21T17:52 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release editor: move the Catalogue return control to the left edge of the editor header and shorten its label to `← Back`.

## 2026-07-21T17:45 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release preview tabs now lazy-refresh only their selected section from a no-cache registry-backed endpoint on every activation. Catalogue selection still paints instantly from its initial lightweight payload; full assigned/available track state remains edit-only.

## 2026-07-21T17:32 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Local catalogue data: associate the `the-retroscopy-hour` page with the matching release.

## 2026-07-21T17:25 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Local catalogue data: associate the `the-retroscopy-hour` gallery with the matching release.

## 2026-07-21T17:18 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Restore the read-only Playlists preview list. Existing playlist ownership (`playlist.release_id`) now appears under the selected Catalogue release without exposing editor actions.

## 2026-07-21T17:10 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue release selection now renders entirely from lightweight registry preview data; the full assigned/available track endpoint loads only in Edit. Tracks preview is one unnumbered, read-only list (artist, title, duration), sorted descending by track release date, with the duplicate editor list force-hidden.

## 2026-07-21T16:58 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Add Tracks as the first Release preview tab and render the release-owned track pool inside it; the editor track list remains separate and appears only in edit mode.

## 2026-07-21T16:52 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Remove the forced minimum height from empty release preview tab panels so an empty Playlists preview does not leave a blank box.

## 2026-07-21T16:50 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Remove the redundant `release-preview-panels` wrapper; tab panels now sit directly under the release preview surface.

## 2026-07-21T16:47 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Hide the Release save-status row completely in read-only Catalogue preview; it remains available only in edit mode.

## 2026-07-21T16:45 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue preview is read-only: remove the redundant playlist row, Create playlist action, and editor hint; child lists render as static preview content; Branding preview drops its editor link; cover controls appear only in edit mode.

## 2026-07-21T16:40 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Catalogue release preview: pool label Registered releases; Preview column with title/date/summary beside cover; Campaign surfaces replaced by Playlists/Galleries/Pages/Branding/Press kit tabs; ownership children return titles + brand preview payload.

## 2026-07-21T16:10 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Files: Sound effects and Brand assets filter by brand (All / Orphans / each brand), not catalogue releases. list-media brand membership + brand_title; media picker swaps release vs brand filter by target.

## 2026-07-21T15:45 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Files filters: All files / Orphans / each catalogued release; drop Visual In use|Unused; search titles (audio) and references (visuals), never filenames; media picker gets the same catalogue + search; hide storage paths from operator surfaces; release hub uses Branding link id.

## 2026-07-21T15:20 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Files tabs polish: shared permanent delete warning; Visual In use/Unused only (no role/origin chips); pool cards show bold name + release trail; catalogue Orphans vs Unused wording split; Brand assets/SFX release labels; operator copy sticks to branding (not Theme/Identity).

## 2026-07-21T15:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Files tabs: masters-only Audio; shared All/Catalogue releases/Orphans + live name filter; Visual usage simplified to In use/Unused; SFX list-only and no brand/usage clutter; Brand assets hide shell audio; stick to branding/brands/brand assets wording.

## 2026-07-21T14:30 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Content tab label **Catalogue** (list of releases; each release remains the campaign entity). Move release-package import from the release editor to System → Backup, export & import.

## 2026-07-21T14:15 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Content UI: keep operator term **Playlist** (not “listening products”); Branding tab restored. Collapsible Content help holds the model copy; remove duplicate card-notes on Release/Playlists/Galleries/Pages/Branding/Player.

## 2026-07-21T14:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Release campaign umbrella implementation: ownership `release_id` on brand/playlist/gallery/page with migrate dual-read; Content → Release hub with campaign surfaces; shared Demo Release importer for setup (`bandpromo_ensure_demo_release_package`) and Admin import ZIP; build publishes `bandpromo-demo-release-*.zip` alongside default-theme dual-read. Export still deferred.

## 2026-07-21T13:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Product lock: Release is the campaign umbrella (owns tracks, identity/branding, EPK, galleries, pages); Playlist is the streaming listening product (album/single/tour packages reuse tracks). Brand identity is owned by the release (`release_id`). Demo/setup portability retargeted to a Demo Release package using the same importer; export follows after hub UX stabilizes. See PLATFORM-MODEL + PORTABILITY.

## 2026-07-21T12:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Sound effects pool: Files → Sound effects (`media/sfx/original/`, registry `kind=sfx`, single role `sfx`) separate from catalog Audio; Branding welcome/logged-in slots assign any SFX clip (usage on brand slots, not file roles); migrate special shell-audio refs into SFX. Extra UI SFX slots deferred. Brand-assets visual fold still open.

## 2026-07-21T11:30 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Visual pool Phase 3 operator wiring: track-cover assign stores pool ref + embed (no stem sidecar copy); build prefers assigned cover and prunes redundant sidecars; Files → Visual / media pickers get brand filter chips; Content gallery and pickers gate on `pool_ready` and name missing delivery variants. Brand-assets disk fold still open.

## 2026-07-21T11:00 (offset unknown) — v0.8.10 build 346 — Historical changes

Version evidence: recording commit `b3f7110a8203`; deployment date is not inferred.

- Visual pool Phases 0b–2: shared asset registry now registers visuals (`kind=visual`, role, brand_id, intake_bucket) with upload/backfill from img/photo/video/special; checked in `scripts/delivery-contexts.json`; format-aware optimize writes `media/visual/delivery/{asset_id}/` variants (alpha→PNG, opaque→JPEG) plus video poster/stream; PHP resolvers dual-read new paths then legacy optimal/thumb. Ignore `media/visual/delivery/`. Phase 3 remainders (brand filter chip, Content variant gating, Brand-assets fold) still open.

## 2026-07-17T12:30 (offset unknown) — v0.8.9 build 346 — Historical changes

Version evidence: recording commit `37436f56da2f`; deployment date is not inferred.

- Cheap first-paint wins: Living shell shows still first and attaches MP4 after load/idle (login + player; no early `<source>`); audio `preload=none` until Play; page tabs hydrate on open only (not all after load); service worker v7 skips get-player-page/playlist and versioned JS/CSS so SW network-first no longer double-fetches them.

## 2026-07-17T12:25 (offset unknown) — v0.8.9 build 346 — Historical changes

Version evidence: recording commit `37436f56da2f`; deployment date is not inferred.

- TODO: Favicon + PWA icons must be generated from Branding (not manual online generators) before the v0.8 exit gate. Cold HARs after rebuild show shell logos were optimized (~72–128KB); living shell MP4 backgrounds are still unoptimized and dominate transfer.

## 2026-07-17T12:05 (offset unknown) — v0.8.9 build 346 — Historical changes

Version evidence: recording commit `37436f56da2f`; deployment date is not inferred.

- Site update follow-up: after a successful install, admin redirects to System → Deliverables, opens the build log, and auto-starts Rebuild all deliverables (`run_recommended=1`). Post-update notification severity is **Fix first**; Deliverables help copy explains the normal rebuild step.

## 2026-07-17T11:40 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Operator IA: rename **Content → Brands** to **Content → Branding** (tab label, cross-links, docs). **Brand** stays the saved identity document; **Brand assets** in Files is unchanged. Internal `cntab=themes` URL param kept for compatibility.

## 2026-07-16T23:55 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Player desktop grid: mediaplayer column caps at 800px (`minmax(0, 800px) 1fr`) so `#content-container` takes leftover width. Branding editor: Shell media slots and Brand assets assignable pool are sibling sections; Live preview drops the asset gallery and shows shell chrome (logo + still backdrop) only. Docs: special-path resize remains interim; Visual pool + roles is the destination; Still is a filter, not a top-level folder name.

## 2026-07-16T21:55 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Optimize shell media for first paint: resize brand logo to 180px tall PNG (keep alpha) and brand background to 1080px tall (JPG switch when alpha-free), plus clamp `#mediaplayer` to max-width 800px.

## 2026-07-16T21:45 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Player page hydrate: mark shells `loading` synchronously so concurrent after-load callers cannot double-fetch Bio/Gallery HTML.

## 2026-07-16T21:40 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Player Bio/Gallery (and other page tabs): empty shells in first HTML; hydrate after `window.load` (idle) via `get-player-page.php`. Active default page tab hydrates on DOMContentLoaded; opening a page tab early still fetches immediately. Gallery videos stay poster-only until lightbox.

## 2026-07-16T21:30 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- HAR follow-up: page-gallery videos no longer set `src` until lightbox (poster + `data-src` only); shell background `<source>` is omitted in Still mode so hidden living bg video is not fetched on first paint.

## 2026-07-16T21:25 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Player load contention: thumbs were tiny but stalled ~10–13s behind eager audio/video downloads on the single-threaded PHP server. Audio now preloads metadata only until Play; living-cover video attaches on play; next-track audio preload waits until playing; service worker skips all `/media/` (cache bump v6).

## 2026-07-16T21:20 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Living cover returns to play-gated behavior: still cover when idle/paused; living loop only while audio is actively playing (keeps canplay/poster hardening).

## 2026-07-16T21:05 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Living cover materialize: fill empty master-tag `living_cover` from asset-registry display (fixes Retroscopy #09). Image delivery now writes 720px `optimal/` + 100px `thumb/`; player playlist rows and cover-flow use thumbs with lazy-load; main cover stays on optimal.

## 2026-07-16T20:40 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Living cover playback hardened: preload/auto + canplay retry, keep still underneath until video frames paint, strip stuck poster, force-hide still cover via CSS. Still independent of shell Still/Living background.

## 2026-07-16T20:25 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Living cover always shows when assigned and delivered (including idle/paused); independent of player shell Still/Living background. Video still pauses in background tabs; reduced-motion stays still.

## 2026-07-16T19:30 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Playlist cover flow / buttons: center when the row fits; left-align with a horizontal scrollbar when it overflows on smaller viewports.

## 2026-07-16T19:25 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Playlist selector cover flow / buttons: center-align the picker row.

## 2026-07-16T19:22 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Playlist selector hide: `[hidden]` now wins over `.playlist-selector { display: flex }`, so the picker no longer stays visible on Lyrics/Bio/other tabs.

## 2026-07-16T19:20 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Playlist cover flow: poster thumbnails only (no title labels). Playlist selector is shown only while the Playlists tab is active.

## 2026-07-16T19:15 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Content → Player: playlist selector style (`player.playlist_selector`) — Dropdown (default), Buttons with titles, or Cover flow (active 100px / others 70px posters). Catalog entries now include cover URLs for the cover-flow UI.

## 2026-07-16T19:05 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Player content tab label becomes **Playlists** (and the in-tab selector label matches) when more than one playlist is available to the listener.

## 2026-07-16T19:00 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Content → Player: Still / Living shell background switch (`player.shell_background`). Operators choose the player backdrop; login keeps adaptive auto behavior. Assign media under Brands as before.

## 2026-07-16T18:50 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brand duplicate (including setup “Your own brand”) now physically clones shell media into Brand assets owned by the new brand (`media/special/{brand-id}_logo` etc.), so operators can delete or replace them without touching the source/system brand.

## 2026-07-16T18:40 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Living shell media: Brands assignable pool now includes Visual videos (and Visual stills for poster/still background). Files → Brand assets Living empty-state explains demo hide + Visual alternative. Kind-aware bundled demo hide + broader Brand assets upload accept remain.

## 2026-07-16T18:35 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brand assets Living filter: bundled living demos (e.g. `bandPromo_background.mp4`) stay visible until the operator uploads their own living file — uploading a still/logo no longer hides all demo shell media. Brand assets upload accept now includes mov/webm/flac for living backgrounds and shell audio.

## 2026-07-16T18:25 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brands Shell media: assign by drag-and-drop (or click) from an in-editor Brand assets pool — no filename pickers. Background slots use Still / Living labels; Files → Brand assets type chips match.

## 2026-07-16T18:15 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Shell media moved into Content → Brands: logo, poster/share cover, backgrounds, and welcome/logged-in audio edit on the brand document; active-brand save syncs into config (poster also writes `release.theme.cover` / `media.cover`). Settings → Theme tab removed; `?tab=settings&ctab=theme` redirects to Brands. Sharing share-image picker points operators to Brands.

## 2026-07-16T18:00 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brand tokens on the player: always resolve live `brand_styles` from brand documents (no longer overwrite live CSS with stale Publish snapshots). Saving a brand also refreshes playlist brand_styles snippets.

## 2026-07-16T17:55 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brands Colors: hex is a full readable text field (not clipped on the swatch); color square sits beside it; wider chip grid.

## 2026-07-16T17:50 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brands editor: let the preview (last) column grow freely — remove the inner max-height scrollbar so the page scrolls instead.

## 2026-07-16T17:45 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Shell background image/video now apply on both login and player (shared `shell-background.js`); same speed/reduced-motion rules as login. Brand Colors keep hex as the primary input.

## 2026-07-16T17:35 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brand Colors editor: hex text is the primary color input (picker strip remains on the right); live contrast-aware swatch fill.

## 2026-07-16T17:25 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Brand Colors editor: show hex codes overlaid on each color swatch (contrast-aware text; updates live while picking).

## 2026-07-16T16:56 (offset unknown) — v0.8.9 build 345 — Historical changes

Version evidence: recording commit `aeed13a9dfe9`; deployment date is not inferred.

- Files → Brand assets: Visual-like thumbnail manager (type chips including audio, usage filters, grid/list, shared drilldown). `list-media.php?target=special` now attaches theme/config `reference_info` so In use / Orphans is meaningful; storage stays `media/special/`.

## 2026-07-16T14:55 (offset unknown) — v0.8.9 build 344 — Historical changes

Version evidence: recording commit `95946bdd0cc7`; deployment date is not inferred.

- Orphan detection: also scan page picture blocks, release posters/press photos, and playlist posters before labeling Visual pool files as orphans (stem-aware match for optimal vs original names).

## 2026-07-16T12:50 (offset unknown) — v0.8.9 build 343 — Historical changes

Version evidence: recording commit `5d17d20100b1`; deployment date is not inferred.

- Deliverables resilience: run cover JPEG conversion in a child process so a Pillow segfault on one corrupt image (exit -11) cannot abort the whole `deliverables-media` stage; fall back to copying the source cover when conversion crashes.

## 2026-07-16T12:40 (offset unknown) — v0.8.9 build 342 — Historical changes

Version evidence: recording commit `384e3520829c`; deployment date is not inferred.

- Player publish fix: `bandpromo_playlist_materialize_for_player()` again runs `materialize_entries` (Python tag/sidecar read) so covers, lyrics, and descriptions are written into published playlist payloads. Also refresh sparse registry display before publish fallback.

## 2026-07-16T12:30 (offset unknown) — v0.8.9 build 341 — Historical changes

Version evidence: recording commit `fc39795573a1`; deployment date is not inferred.

- Host build fix: `makePlaylists.py` now resolves PHP via `php_cli.resolve_php_cli()` (Plesk hosts have no bare `php` on PATH). Also restore Python 3.6-safe `subprocess` args in `optimizeVideo.py` poster extraction (`universal_newlines` instead of `text=`).

## 2026-07-16T12:25 (offset unknown) — v0.8.9 build 340 — Historical changes

Version evidence: recording commit `96bb779f2a51`; deployment date is not inferred.

- Site update: "Check again" now force-refreshes the GitHub package check instead of reusing the 15-minute notifications cache, so freshly published tester builds appear immediately.

## 2026-07-16T12:15 (offset unknown) — v0.8.9 build 339 — Historical changes

Version evidence: recording commit `f97a92d4ca6a`; deployment date is not inferred.

- Player load failure UI: replace developer-only "PHP dev server" copy with a public-facing "music isn't ready yet" message. Operators still see a short Deliverables/rebuild hint under the public text.

## 2026-07-16T12:00 (offset unknown) — v0.8.9 build 338 — Historical changes

Version evidence: recording commit `fe8b478eb85e`; deployment date is not inferred.

- Hotfix: restore Python 3.6 host compatibility in `makePlaylists.py` player-payload publish (`capture_output` → `stdout`/`stderr` pipes + `universal_newlines`); fail the build when playlist publish fails instead of reporting success.

## 2026-07-16T10:10 (offset unknown) — v0.8.9 build 337 — Historical changes

Version evidence: recording commit `72a56d803c68`; deployment date is not inferred.

- Player auto-next timing: stop cutting tails by removing the old expected-duration `-0.5s` cutoff path, rely on precise media duration + native `ended`, and skip transition animation for auto-next handoff. Also warm the next track with `<link rel="preload" as="audio">` for faster start.

## 2026-07-16T00:25 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Docs audit close-out: PLATFORM-MODEL / MEDIA-HANDLING / ROADMAP / TODO / FEATURES / LEGACY-AUDIT aligned with shipped Files → Visual operator UX and Files → Brand assets rename; Phases 0b–2 remain deferred; note this checkpoint is push-only (no Site-update release package).

## 2026-07-16T00:20 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Files tab: rename Theme → Brand assets (operator label for legacy `media/special/` intake; internal target unchanged).

## 2026-07-16T00:15 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Content Catalog + Playlists date fields: shared form ISO date control (text + calendar button) matching track-editor shell; Playlists no longer uses a decorative-only calendar icon.

## 2026-07-16T00:05 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Files → Visual: muted looping video preview on hover/focus in pool tiles and the asset drilldown (respects prefers-reduced-motion; preview MP4 loads lazily on first hover).

## 2026-07-15T23:55 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Files → Visual UI: thumbnail-first grid (list toggle), clickable Image/Video filter chips, no filenames in the pool; thumbnail opens a drilldown with preview + usage/details; preview eye icon removed from Visual rows.

## 2026-07-15T23:45 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Files → Visual operator pool: collapse Illustrations/Photos/Video into one Files tab with type/usage/role filters; `list-media.php?target=visual` merges legacy intake buckets; uploads/deletes still target `img`/`photo`/`video` on disk; Theme/`special` stays separate; old `fpanel=` URLs redirect. Docs mark Phase 3 operator UX shipped; Phases 0b–2 remain.

## 2026-07-15T23:30 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Pool orphan detection: treat asset-registry track covers and living covers as live references immediately after track-editor save (no longer dependent on stale published playlist payloads); PHP playlist track rebuild now carries cover/living_cover from registry display.

## 2026-07-15T23:20 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Media picker: drop tile hover scale (was distorting video thumbnails in the living-cover picker); hover is border/shadow only.

## 2026-07-15T23:15 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Track editor: living-cover picker updates preview/form state immediately (uses delivery preview URL when available); release date uses real calendar picker again and keeps YYYY year-only values.

## 2026-07-15T23:05 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Files index: Admin Files GET reads `media-library-state.json` → `files` only (size/mtime/format/audio_master/pool_ready/video_meta) — no DirectoryIterator or filesize probes; write-back on upload/delete/delivery/Publish; inventory counts use the same index.

## 2026-07-15T22:55 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Track editor: store date/living_cover/lyrics and related editor fields in `assets[].display` on save; load them from the registry on open (fixes empty date + living cover lost after save); accept YYYY or YYYY-MM-DD in the date field; preview .mov living covers from original.

## 2026-07-15T22:45 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Registry-first lookups: admin GET paths (playlist/release preview, Files audio list, track detail) read `assets[].display` / stored docs only — no `playlistTrackEntries.py` or `audioMasterMetadata.py` inspect on load; playlist reorder and tag save update registry + clear player payloads without sync `makePlaylists`/delivery; Publish + delivery jobs write `assets[].delivery` and `data/delivery/inventory-snapshot.json` for Deliverables/notifications.

## 2026-07-15T22:20 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Static player playlists: Publish now writes full player-ready `tracks`, `brand_styles`, and `delivery_summary` into `data/playlists/{id}.json`; player endpoints only read that payload (no Python/materialize on request); reorder/edit clears stale payload until next Publish; operators bypass embargo client-side via stored `embargoed` flag.

## 2026-07-15T21:15 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Deliverables inventory chips: Catalog tracks count unique release members from live release documents (not stale registry track_count); Brands chip shows custom brands only.

## 2026-07-15T21:05 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Admin load speed: Notifications remain read-only (no catalog repair/materialize); list-media GET never materializes audio or auto-queues video; publish inventory only when Deliverables asks; default notifications scope is lite; Settings config PHP loads only on Settings tab.

## 2026-07-15T20:55 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Welcome checklist is one-shot: after core setup latches, Dashboard never rebuilds the install checklist (empty archival state + light “what next” tips only); Notifications/other tabs read the latch file instead of rescanning.

## 2026-07-15T20:50 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Welcome setup no longer reopens when a later track awaits delivery: latch core setup after install + starter + successful full build; delivery readiness becomes nonblocking live ops afterward.

## 2026-07-15T20:45 (offset unknown) — v0.8.9 build 336 — Historical changes

Version evidence: recording commit `baeb0bf9e38f`; deployment date is not inferred.

- Notifications hygiene: keep Welcome setup checklist on Welcome only; stop poll-time video auto-queue; throttle catalog repair scans; preserve cached welcome on lite polls; slow background prep polling to 8s; clearer “your track/video is preparing” copy.

## 2026-07-15T20:05 (offset unknown) — v0.8.8 build 335 — Historical changes

Version evidence: recording commit `0119b92cdaac`; deployment date is not inferred.

- Force-stop stuck video delivery loops that block Site update: require posters for delivery success, pause incomplete auto-retries, operator Stop retrying in Notifications, auto-clear running video jobs before package install, and invalidate stale package-update cache when VERSION already moved on.

## 2026-07-15T19:45 (offset unknown) — v0.8.8 build 335 — Historical changes

Version evidence: recording commit `0119b92cdaac`; deployment date is not inferred.

- Portability strategy: lock release package export/import as third operator service (masters + tags + linked visuals); document ambassador/demo handoff and optional paid release-prep services in PORTABILITY.md, MARKETING-STRATEGY.md, ROADMAP.md, PLATFORM-MODEL.md, FEATURES.md, and TODO.md.

## 2026-07-15T19:28 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Player living cover: show still cover when idle or paused; loop living cover only while audio is actively playing.

## 2026-07-15T19:22 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Track editor polish: cleaner modal header (drop generic subtitle), center-aligned cover pair, shared living-cover status row, compact centered metadata chips, single-line description helpers.

## 2026-07-15T19:15 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Track editor UI: pair still + living cover previews at top with in-preview edit controls; compact metadata chips; hide living-cover filename row.

## 2026-07-15T19:05 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Living cover: operator assigns looping video in track editor; store `BANDPROMO_LIVING_COVER` in master ID3 TXXX / FLAC Vorbis (video original filename); read through playlist materialization; remove stem-guessing linker; add `living-cover-helpers.php` and track editor picker UI.

## 2026-07-15T18:45 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Animated track covers: resolve delivery MP4 by stem or manifest link, expose `animated_cover` in player playlist payload, loop muted video on main flip-card cover with static reflection, reduced-motion and visibility pause, Files → Video admin hint, and PLATFORM-MODEL/TODO policy.

## 2026-07-15T18:25 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Player Markdown: add shared PHP/JS renderers, render lyrics and playlist track descriptions in the player, admin Markdown hints, OG/share plain-text strip helper, and player-markdown styles.

## 2026-07-15T18:20 (offset unknown) — v0.8.8 build 334 — Historical changes

Version evidence: recording commit `2981341af436`; deployment date is not inferred.

- Lock player Markdown policy in PLATFORM-MODEL.md (storage, render-at-output, master-tag unchanged, field scope) and add Player Markdown implementation slice to TODO.md (closed-beta feedback).

## 2026-07-15T15:10 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Naming hygiene: move legacy `gallery.template.json` to `templates/legacy/gallery-flat-array.json`; rename `primary.release.template.json` to `default.release.template.json`; remove orphan demo gallery template; fix default release registry (`system` flag, display title); align delete-release copy with behavior; update template-integrity CI and docs.

## 2026-07-15T15:00 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Add **Mental model (read this first)** section to PLATFORM-MODEL.md: three actors (platform/operator/user), four layers, default slot vs demo vs operator catalog, provenance, ownership cheat sheet, and vocabulary traps.

## 2026-07-15T14:20 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Legacy/fallback purge (post build 332 fleet): remove silent gallery.json runtime fallback and template seeding; drop play/playlist-validation.json fallback reads; centralize validation report helpers; update build stage label; add docs/LEGACY-AUDIT.md snapshot.

## 2026-07-15T14:10 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Auto-queue background video delivery when originals are missing posters or optimal MP4s; Files → Video and notifications show in-progress status without operator action.

## 2026-07-15T14:00 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Files → Video admin previews: use delivery MP4 + poster thumbnails instead of inline original MOV sources; show delivery-pending placeholder when neither exists yet.

## 2026-07-15T13:50 (offset unknown) — v0.8.8 build 333 — Historical changes

Version evidence: recording commit `dd994e5553c6`; deployment date is not inferred.

- Admin performance + legacy cleanup (build 332 fleet): remove undefined playlist legacy sync from content autofix and dead legacy helper functions; slim operator notifications with lite/full scopes and cached package manifest checks; gate admin JS fetches and PHP work by active tab; fix list-media per-request catalog/reference rescans and stop reconcile side effects on file-list GET.

## 2026-07-13T23:30 (offset unknown) — v0.8.7 build 332 — Historical changes

Version evidence: recording commit `dc8673049d17`; deployment date is not inferred.

- Checkpoint v0.8.7 build 332: analytics SQLite rollups, retention, batch ingest, and Log export.

## 2026-07-13T22:45 (offset unknown) — v0.8.7 build 332 — Historical changes

Version evidence: recording commit `dc8673049d17`; deployment date is not inferred.

- Analytics SQLite tail: daily rollups (user/track/device/totals), 90-day raw retention maintainer, player warm-event batching + ingest rate limit, Analytics Log export (JSONL/CSV).

## 2026-07-13T22:35 (offset unknown) — v0.8.7 build 332 — Historical changes

Version evidence: recording commit `dc8673049d17`; deployment date is not inferred.

- Planning: add v0.8 exit gate after analytics tail + Visual pool — sync 3 remote beta sites to latest build, then full legacy/fallback/hack codebase audit (TODO + ROADMAP).

## 2026-07-13T22:25 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Docs sync before build 331 checkpoint: ROADMAP/TODO/FEATURES reflect shipped backup/export, Brand core, playlist.json removal; clarify remaining Visual pool vs analytics tail.

## 2026-07-13T22:10 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Roadmap: add v1.0 goal for garbage collection of derived helper artifacts (cached validation reports, etc.).

## 2026-07-13T22:01 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Move playlist validation report into data: `data/validation/playlist-validation.json` (cached operator diagnostics, regenerated by playlist-scan) with backward-compatible fallback reads.

## 2026-07-13T21:39 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Remove legacy play/playlist.json build artifact for good: player and admin now rely on playlist documents and runtime materialization; optimizeMedia cover linkage reads media library state.

## 2026-07-13T21:27 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix release editor date picker: use shared ISO date field wrapper (native calendar button) instead of inert icon-only shell.

## 2026-07-13T20:35 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix media picker close/preview bugs: pin header close above scrolling grid, disable invisible preview hit targets, include hidden bundled assets in picker lists, close preview when dismissing picker, Escape closes preview before picker.

## 2026-07-13T20:18 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix track cover image picker: ignore audio pool release filter, stack picker above track editor, refresh cover preview on selection.

## 2026-07-13T20:05 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix player track descriptions for MP3 masters: makePlaylists reads ID3 COMM frames (not only Vorbis COMMENT).

## 2026-07-13T20:00 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix audio pool listing showing bare episode numbers (#8): stop over-stripping serial release titles and refresh stale display cache on list.

## 2026-07-13T19:48 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Fix player descriptions: stop applying release short description to every track (per-track description lives in master COMMENT tags only).

## 2026-07-13T19:40 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Release save: refresh playlist scan after release settings save (album/title/date tag sync).

## 2026-07-13T19:18 (offset unknown) — v0.8.7 build 330 — Historical changes

Version evidence: recording commit `1139df369633`; deployment date is not inferred.

- Deliverables: remove redundant intro paragraph from delivery status card (inventory panel carries the message).

## 2026-07-13T19:15 (offset unknown) — v0.8.7 build 330 — Historical changes

Version evidence: recording commit `1139df369633`; deployment date is not inferred.

- Deliverables delivery status: rich site inventory tiles (releases, playlists, tracks, media, galleries, pages, brands) with encouraging headline and stream-ready ring.

## 2026-07-13T19:05 (offset unknown) — v0.8.7 build 330 — Historical changes

Version evidence: recording commit `1139df369633`; deployment date is not inferred.

- Rename System → Publish to Deliverables: status-first page, auto catalog repair in background, hide Repair catalog button, rebuild-all reassurance copy.

## 2026-07-13T18:45 (offset unknown) — v0.8.6 build 329 — Historical changes

Version evidence: recording commit `d3c080f38017`; deployment date is not inferred.

- Welcome flow: auto-duplicate default brand to "Your own brand"; reorder setup checklist by install importance; fix false-positive operator media detection; suggest upload, FAQ, Pages, and backup import after core setup.

## 2026-07-13T18:30 (offset unknown) — v0.8.6 build 328 — Historical changes

Version evidence: recording commit `12955698d58b`; deployment date is not inferred.

- Fix bootstrap install package discovery: resolve newest GitHub release tag (including beta prereleases) instead of GitHub `releases/latest` stable-only URL.

## 2026-07-13T18:20 (offset unknown) — v0.8.6 build 327 — Historical changes

Version evidence: recording commit `6b49afc2d2da`; deployment date is not inferred.

- Fix fresh-install setup build: ship bundled demo FLACs in the default theme package (track `media/audio/original/bandPromo_*.flac`).

## 2026-07-13T18:15 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Fix bootstrap.php HTTP 500 on fresh install: environment checks are self-contained (no biblioteca/ require before package download).

## 2026-07-13T18:05 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup & export: Create and Import panels side-by-side on desktop.

## 2026-07-13T18:00 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup import: upload ZIP, inspect manifest, restore or cross-site migrate with component picker, async import jobs, optional site URL repair.

## 2026-07-13T17:45 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Remove developer Activity log package card; listener/audit SQLite is covered by the Data backup component.

## 2026-07-13T17:40 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup builder UI: compact dark-theme checkbox rows (fix light-on-light contrast); 2-column sub-grid for components.

## 2026-07-13T17:30 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup & export: single Create backup panel with Full | platform | data | media | logs checkboxes (Full selects all); component-driven archive jobs replace separate full/data cards.

## 2026-07-13T17:10 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Fix track cover replacement: save sidecar and embedded artwork on the canonical master filename (not the original upload name); refresh release/playlist pool titles from live master tags when cached display data is stale.

## 2026-07-13T16:25 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Fix empty playlists: reject saving a playlist with no tracks; hide trackless playlists from the player catalog, default playlist resolution, and direct /play URLs.

## 2026-07-13T16:10 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Fix release editor available pool: stop auto-assigning uploaded audio to the primary release on publish/reconcile; restore document-membership filtering for Available content; repair stale catalog release_id values during catalog repair.

## 2026-07-13T15:00 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Fix Windows video upload: launch background delivery via cmd.exe instead of opening the .bat with Start-Process (avoids "choose app" dialog).

## 2026-07-13T14:05 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup & export UI: three action panels in one desktop row; compact copy and stacked controls per panel.

## 2026-07-13T11:15 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- Backup & export: split create vs download; archives build in `backups/` with queued/ready status, polling, and delete.

## 2026-07-12T19:50 (offset unknown) — v0.8.6 build 326 — Historical changes

Version evidence: recording commit `f96976aa7150`; deployment date is not inferred.

- System → Backup & export: operator full site backup ZIP, data export ZIP (config + data/), developer activity log package; aligns with PORTABILITY.md.

## 2026-07-12T19:40 (offset unknown) — v0.8.6 build 325 — Historical changes

Version evidence: recording commit `59d86b0d4074`; deployment date is not inferred.

- Checkpoint v0.8.6 build 325: developer activity log export/import, SQLite 3.8.0+ preflight, analytics filter bar UX.

## 2026-07-12T19:35 (offset unknown) — v0.8.6 build 325 — Historical changes

Version evidence: recording commit `59d86b0d4074`; deployment date is not inferred.

- Developer-only System → Activity logs: export/import listener activity and audit events as a JSON package (merge or replace) for copying data between installs.

## 2026-07-12T19:20 (offset unknown) — v0.8.6 build 325 — Historical changes

Version evidence: recording commit `59d86b0d4074`; deployment date is not inferred.

- Analytics filter bar: active period chip styling; ISO date inputs capped at 10 chars with in-field calendar icon.

## 2026-07-12T19:10 (offset unknown) — v0.8.6 build 325 — Historical changes

Version evidence: recording commit `59d86b0d4074`; deployment date is not inferred.

- Bootstrap/setup/Site update preflight: require bundled SQLite 3.8.0+ (via `SELECT sqlite_version()`), declared in `release-manifest.json` requirements.

## 2026-07-12T19:00 (offset unknown) — v0.8.6 build 324 — Historical changes

Version evidence: recording commit `17c2b98623aa`; deployment date is not inferred.

- Hotfix v0.8.6 build 324: replace SQLite UPSERT (`ON CONFLICT`) with portable UPDATE/INSERT for older bundled SQLite on shared hosts.

## 2026-07-12T18:45 (offset unknown) — v0.8.6 build 323 — Historical changes

Version evidence: recording commit `1e5376a862cb`; deployment date is not inferred.

- Hotfix v0.8.6 build 323: admin survives SQLite migration failures; Site update validates published `release-manifest.json` requirements before apply; install UI no longer resets during background refresh. Recovery for broken admin: `git pull` then reload.

## 2026-07-12T18:15 (offset unknown) — v0.8.6 build 323 — Historical changes

Version evidence: recording commit `1e5376a862cb`; deployment date is not inferred.

- Hotfix: admin no longer fatals when SQLite activity migration fails on first load after upgrade; legacy import records failure instead of throwing. Site update install UI ignores background refresh while installing (fixes first-click appears to do nothing).

## 2026-07-12T17:05 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Follow-up cleanup: removed unused `vendor/tinymce`; self-hosted Chart.js 4.4.1 under `vendor/chart.js`; refreshed SECURITY-AUDIT for SQLite activity store.

## 2026-07-12T16:55 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Legal/docs audit: refreshed THIRD-PARTY-NOTICES (SQLite, GitHub Releases, jsDelivr, HTML Purifier paths; TinyMCE marked vendored-not-loaded); wrote TRADEMARKS.md; linked license notice to third-party/trademark docs.

## 2026-07-12T16:45 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Setup/bootstrap preflight: require PHP `pdo_sqlite`; docs updated for SQLite activity store (`data/analytics/events.sqlite`).

## 2026-07-12T16:35 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Activity store migration hardening: strip UTF-8 BOM from legacy JSONL lines; fail import when a file has content but no parseable rows (prevents silent delete).

## 2026-07-12T16:30 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Activity log storage: SQLite at `data/analytics/events.sqlite`; one-shot import of legacy daily JSONL logs with delete; listener/audit ingest and analytics reads wired through `activity-store.php`.

## 2026-07-12T16:15 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Analytics migration policy: one-shot JSONL import into SQLite on upgrade, then delete legacy log files (no dual-write).

## 2026-07-12T16:00 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Lock analytics storage to v0.8: ANALYTICS-STORAGE.md (ActivityStore, SQLite events, rollups, legacy log migration); TODO priority 5; v0.9 limited to offline sync on top of the new store.

## 2026-07-12T15:45 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- UTC time foundation: listener/audit logs store ISO UTC; analytics buckets on UTC; Settings → Basics adds admin UTC/local display toggle with timezone; release/playlist date hints document UTC calendar-day gates.

## 2026-07-12T15:25 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Analytics filter bar: period presets left of date pickers, order reversed (All → Day).

## 2026-07-12T15:20 (offset unknown) — v0.8.6 build 322 — Historical changes

Version evidence: recording commit `827a53c50931`; deployment date is not inferred.

- Analytics and audit filter bars: compact single-row layout; ISO `YYYY-MM-DD` text display with calendar picker button; merged activity filter into analytics log bar.

## 2026-07-12T15:05 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Checkpoint v0.8.6 build 321: admin read-performance caches and PHP playlist preview; compact operator dashboard (site update strip + icon quick actions); brands editor narrative fields; system shell vs brand overlay docs.

## 2026-07-12T15:00 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Dashboard layout: Site update above Quick actions; compact icon tiles for quick actions with shorter labels.

## 2026-07-12T14:55 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Dashboard Site update: single status strip with inline actions; hide PHP/hosting preflight checks and release-note lists from operators.

## 2026-07-12T14:50 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Dashboard: compact Site update panel — quiet reassurance when up to date; full card + Install button only when an update is available; Quick actions moved above update strip.

## 2026-07-11T18:15 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Playlist editor: sync settings panel (including cover preview) when preview loads, matching release editor behavior.

## 2026-07-11T18:12 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Dev server: default bind to 127.0.0.1 (Windows IPv6 localhost-only bind broke 127.0.0.1:8000 in browser).

## 2026-07-11T18:10 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Hotfix admin performance caches: return runtime cache buckets by reference (fixes PHP notice output breaking pages); reentrant-safe ensure_seeded guards for release and playlist seeding.

## 2026-07-11T18:05 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Admin UI performance: request-level caches for asset/release registries and release documents; asset→release membership index replaces per-track release scans; playlist preview uses PHP asset registry (no Python cold-start); trim redundant player enrichment on release preview.

## 2026-07-11T17:45 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Planning docs: lock system shell vs brand overlay contract (platform-owned layout + dark baseline; brand replaces enumerated slots only; shell asset runtime deferred to v1). PLATFORM-MODEL.md, ROADMAP.md, TODO.md.

## 2026-07-11T17:30 (offset unknown) — v0.8.6 build 321 — Historical changes

Version evidence: recording commit `ca214bc53400`; deployment date is not inferred.

- Brands editor: mood/keywords/tone narrative fields in Content → Brands; welcome checklist nudge to duplicate default brand; fix save-theme registry write for `brands` key.

## 2026-07-11T15:40 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Checkpoint v0.8.6 build 320: v0.8 management slice — Brand storage (`data/brands/`), release `brand_id` + editor picker, per-release player branding, brand-aware CSS alpha tokens, login brand tokens, OG/Twitter removed from player+login until v0.9; page container metadata fields; planning docs aligned.

## 2026-07-11T15:30 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Login page: remove OG/Twitter meta until v0.9; wire active brand CSS tokens through login.css (primary/secondary/alpha vars, typography inherit); theme-color from brand background.

## 2026-07-11T15:25 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Player: remove Open Graph and Twitter Card meta tags until v0.9 anonymous share entry; keep browser/PWA head (title, favicons, manifest). `share-tools.php` kept for v0.9 public routes.

## 2026-07-11T15:15 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Player CSS: replace hardcoded cyan rgba accents with `--primary-a**` / `--secondary-a**` variables derived from brand tokens via `color-mix()`; inject derived alpha vars in brand CSS output.

## 2026-07-11T15:05 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Player applies per-release brand tokens: tracks carry resolved `brand_id`, playlist API returns `brand_styles`, player swaps CSS variables on playlist load and track change; initial page render uses the active track's brand.

## 2026-07-11T15:00 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- v0.8 management slice start: brand storage on `data/brands/` with themes migration and `bandpromo-default` seed; `brand-storage.php`; release `brand_id` + editor picker; page container metadata fields in document storage + editor (OG runtime deferred to v0.9); admin Brands labeling.

## 2026-07-11T14:30 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- FEATURES.md: note Brand-replaces-Theme direction and v0.8 management slice (Visual pool, role tags, content AI wizards).

## 2026-07-11T14:30 (offset unknown) — v0.8.6 build 320 — Historical changes

Version evidence: recording commit `27e50cbc167d`; deployment date is not inferred.

- Planning docs: v0.8 management machine (Brand replaces Theme, Visual pool + explicit role tags, release brand_id many-to-one, content AI wizards); v2+ marketing machine; upload tagging policy; special/Theme tab legacy migration. Updated PLATFORM-MODEL.md, MEDIA-HANDLING.md, ROADMAP.md, TODO.md.

## 2026-07-10T14:20 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Checkpoint v0.8.5 build 319: demo catalog visibility toggle, Site update dev-host reliability and ahead-of-published state, dashboard panel order; planning docs synced to v0.8.5 hotfix slice.

## 2026-07-10T14:05 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Site update shows a green ahead-of-published state when the local VERSION is newer than the latest GitHub release package, with the published version called out as a developer publish reminder.

## 2026-07-10T13:35 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Site update HTTPS readiness now requires curl or openssl (not allow_url_fopen alone); manifest fetch errors name missing PHP extensions.

## 2026-07-10T13:30 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Site update localhost checks: writable probe via log/data instead of is_writable on Google Drive paths; ZipArchive missing on local dev is advisory and no longer blocks readiness.

## 2026-07-10T13:24 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Remove redundant Dashboard title card; the tab label is enough once setup is complete.

## 2026-07-10T13:22 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Dashboard panel order: demo catalog nudge, Site update, then Quick actions (setup Welcome checklist layout unchanged).

## 2026-07-10T13:15 (offset unknown) — v0.8.5 build 319 — Historical changes

Version evidence: recording commit `2538e73fa9f0`; deployment date is not inferred.

- Add install-level demo catalog visibility: Settings toggle plus Welcome nudge hide the shipped bandPromo demo release, playlist, gallery, and bundled demo media from the player and content editors while publish builds continue to process demo files on disk.

## 2026-07-10T13:00 (offset unknown) — v0.8.5 build 318 — Historical changes

Version evidence: recording commit `2112cbed971c`; deployment date is not inferred.

- Hotfix v0.8.5 build 318: create-playlist-from-release copies release metadata; future playlists hidden from normal users in the player.

## 2026-07-10T12:50 (offset unknown) — v0.8.5 build 318 — Historical changes

Version evidence: recording commit `2112cbed971c`; deployment date is not inferred.

- Player playlist catalog and API now hide future-dated playlists from normal users; operators and developers still see and can preview them. Create-playlist-from-release copies the release publish date (including future dates) after flushing unsaved release settings.

## 2026-07-10T12:30 (offset unknown) — v0.8.5 build 317 — Historical changes

Version evidence: recording commit `f298a98a2b63`; deployment date is not inferred.

- Hotfix v0.8.5 build 317: admin date fields use ISO text inputs (YYYY-MM-DD); optimal streaming now requires publish-built MP3s (no silent FLAC/WAV fallback for catalog audio); operators see delivery-pending locks and a player publish notice; welcome checklist tracks missing streaming delivery; legacy player playlist.json fetch path removed.

## 2026-07-10T12:00 (offset unknown) — v0.8.5 build 316 — Historical changes

Version evidence: recording commit `3024cfdf4298`; deployment date is not inferred.

- Hotfix v0.8.5 build 316: player playlist picker uses a dark surface so options are readable on light themes; demo and unpublished tracks stream from original audio when delivery MP3s are missing; playlist materialization falls back to PHP when Python is unavailable on the host.

## 2026-07-09T19:00 (offset unknown) — v0.8.5 build 315 — Historical changes

Version evidence: recording commit `204c38a09c76`; deployment date is not inferred.

- Hotfix v0.8.5 build 315: player cover art falls back to original images before publish optimizes them; default playlist prefers operator playlists over the demo; empty Primary Release is hidden from the catalog when a real release exists; new playlists use today as publish date when the release date is still in the future.

## 2026-07-09T18:45 (offset unknown) — v0.8.5 build 314 — Historical changes

Version evidence: recording commit `ffb8d60e810a`; deployment date is not inferred.

- Hotfix v0.8.5 build 314: paginate GitHub Releases API when resolving Site update packages so prerelease builds are found even when `/releases/latest` points at an older tag.

## 2026-07-09T18:30 (offset unknown) — v0.8.5 build 313 — Historical changes

Version evidence: recording commit `db3706d649b4`; deployment date is not inferred.

- Hotfix v0.8.5 build 313: release editor now lists unassigned catalog tracks in Available content; release preview loads from the asset registry without a Python cold-start; auto-registered audio rows no longer show false yellow description/lyrics badges before the first publish build.

## 2026-07-09T18:15 (offset unknown) — v0.8.5 build 312 — Historical changes

Version evidence: recording commit `adc55fdc37cc`; deployment date is not inferred.

- Hotfix v0.8.5 build 312: make `scripts/php_cli.py` compatible with Python 3.6 hosts (remove `from __future__ import annotations` and 3.7+ type-hint syntax).

## 2026-07-09T18:00 (offset unknown) — v0.8.5 build 311 — Historical changes

Version evidence: recording commit `43c4f0a1b3c1`; deployment date is not inferred.

- Hotfix v0.8.5 build 311: PHP CLI resolution now uses exec smoke tests when open_basedir hides Plesk binaries; export `BANDPROMO_PHP_CLI` into Python publish subprocesses (catalog stage and video-delivery finish hook); deduplicate resolver in `auto-build-tasks.php`.

## 2026-07-09T17:30 (offset unknown) — v0.8.5 build 310 — Historical changes

Version evidence: recording commit `042c854d58ee`; deployment date is not inferred.

- Hotfix v0.8.5 build 310: publish build now runs launch diagnostics (`[diag]` lines in build log) including PHP/Python proc_open and nohup smoke tests, recommends the safest launcher path, and falls back to legacy nohup→python when detached PHP cannot run on the host.

## 2026-07-09T16:45 (offset unknown) — v0.8.5 build 309 — Historical changes

Version evidence: recording commit `55dc3a7e677a`; deployment date is not inferred.

- Hotfix v0.8.5 build 309: resolve Plesk/Linux PHP CLI paths for publish build launcher so background `build-runner.php` actually starts on shared hosting.

## 2026-07-09T16:30 (offset unknown) — v0.8.5 build 308 — Historical changes

Version evidence: recording commit `df929ce5a87a`; deployment date is not inferred.

- Hotfix v0.8.5 build 308: Site update now ranks published packages by monotonic build number so legacy tags like `v0.8-build-307` are offered over older `v0.8.4-build-304` releases.

## 2026-07-09T15:20 (offset unknown) — v0.8.5 build 307 — Historical changes

Version evidence: recording commit `5d93e37134d9`; deployment date is not inferred.

- Hotfix v0.8.5 build 307: Unix publish build launcher falls back to `nohup` when `proc_open` is blocked and resolves a real PHP CLI instead of php-fpm; build runner can start Python through `exec` on the same hosts.

## 2026-07-09T15:00 (offset unknown) — v0.8.5 build 306 — Historical changes

Version evidence: recording commit `1b7c6aad84be`; deployment date is not inferred.

- Hotfix v0.8.5 build 306: Site update now parses `major.minor.session build` versions and `v0.8.5-build-305` release tags; publish legacy-tag package `v0.8-build-306` so installs still on build 302 can receive the fix.

## 2026-07-09T14:40 (offset unknown) — v0.8.5 build 305 — Historical changes

Version evidence: recording commit `ea7e68d25c06`; deployment date is not inferred.

- Checkpoint v0.8.5 package refresh: publish a new tester update package after build 302 was still the latest offered package.

## 2026-07-02T10:00 (offset unknown) — v0.8.4 build 304 — Historical changes

Version evidence: recording commit `15ffe05cc8fe`; deployment date is not inferred.

- Session start/end shortcuts: `session-start.ps1` now pulls, bumps session number, starts dev server, and summarizes backlog; `session-end.ps1` validates docs/state, bumps build, commits, builds package, and can publish; tracked `.vscode/tasks.json` plus `/bandpromo-session-end`; docs updated for `v<major>.<minor>.<session> build <number>` versioning.

## 2026-07-01T51:00 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `8a7e84fde92e`; deployment date is not inferred.

- Checkpoint v0.8.4 build 303: VERSION format `major.minor.session build`; legacy cleanup Phase D, initial site seed rename, gallery `bandpromo-demo` migration.

## 2026-07-01T50:30 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `8a7e84fde92e`; deployment date is not inferred.

- Rename system gallery id `main` to `bandpromo-demo` with legacy migration; align demo naming across playlists, releases, and galleries.

## 2026-07-01T50:00 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `8a7e84fde92e`; deployment date is not inferred.

- Rename setup compose to initial site seed (`initialSiteSeed.py`, `data/initial-site-seed.json`).

## 2026-07-01T49:30 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `8a7e84fde92e`; deployment date is not inferred.

- Legacy cleanup Phase D: container-first initial site seed and gallery saves, remove delete-media gallery.json scrub, rename content pool CSS classes.

## 2026-07-01T49:00 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `43bc76c85878`; deployment date is not inferred.

- Checkpoint v0.8 build 302: legacy cleanup Phase C — delete-media container paths, track cover clear helper, docs on publish artifacts.

## 2026-07-01T48:30 (offset unknown) — v0.8 build 302 — Historical changes

Version evidence: recording commit `43bc76c85878`; deployment date is not inferred.

- Legacy cleanup Phase C: remove delete-media play/playlist.json scrubbing, clear track covers via master helpers, drop dead optimizeMedia load_orig_config, sync docs on container-first reads.

## 2026-07-01T48:00 (offset unknown) — v0.8 build 301 — Historical changes

Version evidence: recording commit `1ef00ff09642`; deployment date is not inferred.

- Checkpoint v0.8 build 301: legacy cleanup Phase B — container-first admin reads, no save-time play/playlist.json sync.

## 2026-07-01T47:30 (offset unknown) — v0.8 build 301 — Historical changes

Version evidence: recording commit `1ef00ff09642`; deployment date is not inferred.

- Legacy cleanup Phase B: stop syncing play/playlist.json on admin save; player OG tags and media helpers read playlist containers.

## 2026-07-01T47:00 (offset unknown) — v0.8 build 300 — Historical changes

Version evidence: recording commit `0514b8fb9c3b`; deployment date is not inferred.

- Checkpoint v0.8 build 300: legacy cleanup Phase A — registry-driven makePlaylists, container-aware delete-media, playlist preview by playlist id, release Enjoy-here slug URLs.

## 2026-07-01T46:30 (offset unknown) — v0.8 build 300 — Historical changes

Version evidence: recording commit `0514b8fb9c3b`; deployment date is not inferred.

- Legacy cleanup Phase A: registry-driven makePlaylists.py, playlist container delete-media updates, playlistPreview respects selected playlist id, release Enjoy-here URLs use playlist slug.

## 2026-07-01T46:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Checkpoint v0.8 build 299: multi-playlist/release editor slice — playlist metadata and slug URLs, release editor pool/create-from-release, registry-backed playlist pool, remove legacy `main` playlist, player slug track links.

## 2026-07-01T45:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Player URLs use playlist slug (not internal id) and shorten track links to `/play/{playlist-slug}/{track-slug}`; legacy 3-segment release paths still resolve. Create-from-release no longer copies release id as playlist id.

## 2026-07-01T45:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Playlist editor metadata: cover panel, slug (public `/play/{slug}` URL), date picker, description and short description; move available track pool under active playlist (release drill-down layout).

## 2026-07-01T44:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Release editor: remove redundant cover action buttons; add Create playlist from release (new playlist, release track order, opens playlist editor).

## 2026-07-01T44:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Playlist editor available pool: show track versions in titles and sort by release document track order when filtering by release.

## 2026-07-01T43:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Playlist editor pool: merge asset registry like release editor (canonical pool + release-document filter); registry-backed tracks draggable in admin; demo delivery prep uses demo release masters.

## 2026-07-01T43:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Remove legacy `main` playlist: seed `bandpromo-demo` as the system playlist, drop playlist migration from `play/playlist.json`/`playlist-order.json`, migrate existing `main` into demo when empty, default player/admin URLs use active playlist id.

## 2026-07-01T42:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Demo playlist content lives in `main` (remove separate `bandpromo-demo` playlist); migrate legacy demo playlist into empty main on seed.

## 2026-07-01T42:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Playlist editor: drop playlist id from pool meta; seed system-owned demo playlist on clean install; player default playlist = latest publish date not under embargo; release drill-down filter uses release document membership (not asset release_id).

## 2026-07-01T42:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Playlist editor pool: match release meta line (`7 tracks released 2026-07-01 as main`); ownership `system` (main) vs `operator`; track count from documents; track # left of drag handle.

## 2026-07-01T41:45 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Catalog release pool meta: `7 tracks released 2026-11-20 as WP-2026` (catalog id bold at end).

## 2026-07-01T41:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Catalog release pool row meta: bold catalog id, then "7 tracks released on 2026-11-20" (no dot separators).

## 2026-07-01T41:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Catalog release track list: track number left of drag handle for more title space.

## 2026-07-01T41:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Fix release cover preview after save: resolve `poster_asset_id` (ast_* or media path) to `poster_preview_url` on the server so autosave no longer clears the cover image.

## 2026-07-01T40:45 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Media picker grid: drop filename labels under tiles; 2% scale-up on hover (filename stays in title/aria-label).

## 2026-07-01T40:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Media picker (release cover etc.): thumbnail grid instead of tall file rows; click a tile to select, hover for preview.

## 2026-07-01T40:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Fix release cover media picker: remove stray `syncBundledToggleUi()` call that threw before tabs/files loaded.

## 2026-07-01T40:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Admin UI read path uses asset registry `display` cache (title, version, artist, album, duration) instead of per-row Python inspect; sync on audio save and Repair catalog backfill.

## 2026-07-01T39:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Fix track title polish when song title matches release name (e.g. Winter Party [Original Club Mix] on release Winter Party).

## 2026-07-01T39:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Fix Catalog release editor version display: preserve `version` in cloneTrack and always read title/version from master tags when enriching tracks.

## 2026-07-01T39:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Catalog release editor: split track title/version from master tags (same rules as Files → Audio); inspect messy titles and show `Title [Version]` with artist on the meta line.

## 2026-07-01T38:45 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Fix Files → Audio orphan detection: require release document track membership (ignore asset release_id defaulting to primary).

## 2026-07-01T38:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio: show `{release date} on {release name}` after metadata chips; mark unassigned or undated tracks as Orphan; add Orphaned files release filter.

## 2026-07-01T38:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio: move bold release date from row title to after the C/A/T/R/D/L metadata chips.

## 2026-07-01T38:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio row label includes version in brackets: `{date} {artist} - {title} [{version}] ({duration})`.

## 2026-07-01T37:45 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio row label: use base title only (strip `[version]` and DJ key/BPM suffixes); inspect master tags when pool title is messy so rows match quick-edit chips.

## 2026-07-01T37:30 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio row label: bold release date without colon (`2026-07-01 7rym - Title (3:42)`); fill missing artist/duration from master tag inspect when catalog pool is stale.

## 2026-07-01T37:15 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio row label: single line `{release date}: {artist} - {title} ({duration})` from catalog metadata (pool, asset registry, release date); no filename in the name cell.

## 2026-07-01T37:00 (offset unknown) — v0.8 build 299 — Historical changes

Version evidence: recording commit `7d7d1fe38c50`; deployment date is not inferred.

- Files → Audio list: sort tracks by release date (newest first), show title + artist per row, and drop filename subtitles from the list UI.

## 2026-07-01T36:30 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Catalog editor available pool: only tracks registered to the current release (excludes demo and other releases per one-track-one-release model).

## 2026-07-01T36:15 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Fix Catalog editor right column overlap: release active/available track lists use content height instead of flex-fill + overflow spill.

## 2026-07-01T36:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Catalog track lists: grow with content (no fixed scroll height), show title + artist + duration (drop album subtitle in release editor), normalize filename-style titles, enrich from master metadata when needed; saving release tracks or metadata syncs album/date/track-number tags on member audio files.

## 2026-07-01T35:15 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Catalog editor: align release date and catalog ID fields on a shared grid row; hint spans full width below.

## 2026-07-01T35:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Release `catalog_id` field: optional operator-defined catalog reference (CD001, EP002, label schemes) on release documents, Catalog editor, PATCH via `manage-release.php`; documented in `PLATFORM-MODEL.md`.

## 2026-07-01T34:30 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Remove confusing "default catalog" operator copy from Catalog editor (pool meta shows date and track count only; demo labeled "demo").

## 2026-07-01T34:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Catalog editor polish: fix misleading `system` pool label (only bandPromo demo is system-managed; primary shows as default catalog), sort releases by release date descending, stop auto-adding uploaded audio to release track lists (assign `release_id` only), improve ast_* master title resolution, enable release cover picker in preview mode.

## 2026-07-01T33:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `1ca93477b07a`; deployment date is not inferred.

- Content navigation labels: Release → Catalog, Playlist → Playlists, Gallery → Galleries (URLs unchanged); aligned editor card titles, catalog back button, Publish hint, and page-editor gallery hint.

## 2026-07-01T32:30 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `052cd15bb08b`; deployment date is not inferred.

- Build pipeline Phase E: reorder publish stages — deliverables before artifacts (`makePlaylists` after `optimizeMedia`/`optimizeVideo`); stage `group` metadata in manifest.

## 2026-07-01T32:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `828b9dce3f32`; deployment date is not inferred.

- Build pipeline Phase D: registry-scoped audio delivery in `optimizeMedia.py`; playlist used only for cover linkage; `playlistAudioDelivery.py` resolves registered assets.

## 2026-07-01T31:30 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `cc487e053adc`; deployment date is not inferred.

- Checkpoint v0.8 build 298: build pipeline Phase C (catalog stage, log timestamps).

## 2026-07-01T31:00 (offset unknown) — v0.8 build 298 — Historical changes

Version evidence: recording commit `cc487e053adc`; deployment date is not inferred.

- Build pipeline Phase C: catalog stage (`buildCatalog.py` / `build-catalog-helpers.php`) before deliverables; audio uploads finalize catalog masters. Build logs start with `LOG_STARTED` timestamp lines.

## 2026-07-01T30:30 (offset unknown) — v0.8 build 297 — Historical changes

Version evidence: recording commit `1631ecd91cd8`; deployment date is not inferred.

- Build pipeline Phase B: `scripts/build-stages.json` stage manifest, structured `STAGE_START`/`STAGE_END` logging in `build.py`, and `build.php` profile/`stages[]` support via `build.meta.json`.

## 2026-07-01T30:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Checkpoint v0.8 build 296: build pipeline Phase A/F (no autofix on publish, layout seed on setup, stage-ready publish UX) and System → Publish compact actions + site-wide Publish status.

## 2026-07-01T29:15 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish tab layout: **Publish status** card first; all publish action buttons on one row.

## 2026-07-01T29:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish tab: **Publish status** card replaces playlist-only validation with site-wide catalog/delivery/pending checks (`publish-status-helpers.php`); Repair catalog button uses 🛠️ icon.

## 2026-07-01T28:30 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish **Repair catalog** button label (preview-first flow); removed redundant row label.

## 2026-07-01T28:15 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish actions card: compact toolbar layout with consistent `btn` styling for build, image refresh, and catalog repair.

## 2026-07-01T28:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish tab UX: moved Run Publish Build, Refresh Image Files, and Repair catalog into a single **Publish actions** card; System sub-tabs are navigation-only (like Content editors).

## 2026-07-01T27:15 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Build pipeline Phase A + F: removed `content-autofix` from publish preflight (config repair only); added Publish tab **Repair catalog** card wired to `content-autofix.php`; renamed validation UI to **Playlist validation**; removed `setupCompose.py` from `build.py` (5-step publish); added `biblioteca/run-layout-seed.php` and setup wizard post-build layout seed call.

## 2026-07-01T26:30 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Locked build pipeline policy: deliverables for every registered asset; prune on asset delete only; initial layout seed (setupCompose) limited to setup + explicit disaster recovery, not publish.

## 2026-07-01T26:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Added build pipeline rework section to `docs/TODO.md` (policy + phases linked to `BUILD-PIPELINE-AUDIT.md`).

## 2026-07-01T26:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Added `docs/BUILD-PIPELINE-AUDIT.md`: target build order (preflight → site shell → catalog/masters → deliverables → artifacts; compose defined as first-run layout only), current-gap analysis, and refactor phases.

## 2026-07-01T25:35 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish build launcher: shell-free `proc_open` chain (`php.exe` → `build-runner.php` → `python.exe`); no cmd/PowerShell/.bat (AV-friendly).

## 2026-07-01T25:20 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish build launcher: removed Windows `.bat` runner (detached PowerShell only); build log only appends validation after a successful run; publish hints use the same labels as the action buttons.

## 2026-07-01T25:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Dev server start script spawns detached PHP (no long-lived terminal); output goes to `log/dev-server.log`.

## 2026-07-01T24:45 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Dropped `router.php` dev-server workaround. Publish-build fix is launcher-only: Windows runners live in temp (never under web root); production log access stays denied via `log/.htaccess` on Apache.

## 2026-07-01T24:15 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish build launcher: Windows runner `.bat` moved to temp dir (not web-served `log/`).

## 2026-07-01T24:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Publish build: detect/clear stale `build.lock`, attach log polling when a build is already running, and return log content on duplicate-start.

## 2026-07-01T23:45 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Clarify playback model: player exposes playlists only; release Enjoy here defaults to `/play/main`, not release-native URLs.

## 2026-07-01T23:30 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Contact examples use `7rym <7rym@7rym.net>`; release Enjoy here links default to `/play/main`; admin `url`/`email` inputs match theme.

## 2026-07-01T23:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Contact handling hardened for future mail: canonical RFC 5322 normalize on save, stricter addr-spec checks, empty derive on localhost; `bandpromo_site_contact_mailbox()` for future mailto/SMTP; policy noted in `PLATFORM-MODEL.md`.

## 2026-07-01T22:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Site contact (`site.email` + `site.email_auto`): RFC 5322 validation, install/setup step 2 field, auto-suggest from author + URL, hidden `site.language=en`; shared `site-contact.php` / `site-contact.js`.

## 2026-07-01T21:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Added `site.email` to web config (Settings → Basics); Release editor prefills empty press contact from `site.author` + `site.email` in RFC 5322 `Name <email>` form.

## 2026-07-01T20:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release cover moved to column two with audio-master-style preview/picker; explicit `window.openMediaPicker` wiring; RFC 5322 press contact example.

## 2026-07-01T19:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release EPK layout: short description under full description, tagline full-width (160 chars), compact Enjoy here links grid, press contact hint for named email formats.

## 2026-07-01T18:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release editor fixes: native date picker styling on release date, release cover picker (media modal moved before admin.js + delegated picker clicks), cover above description, new `short_description` field (300 chars).

## 2026-07-01T17:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release editor UX: ISO date picker, release cover file picker (`poster_asset_id`), bandPromo-first streaming links (Bandcamp removed), social profiles imported from Sharing settings, metadata column + available tracks under active list in column two.

## 2026-07-01T16:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release pool lock control uses 🔒/🔓 icon buttons (active/inactive) instead of labeled checkboxes.

## 2026-07-01T15:30 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release lock control moved to the release pool list (per-row Lock checkbox); removed from drill-down settings. Lock still blocks unsaved track edits when toggled while editing.

## 2026-07-01T15:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Release EPK metadata: `data/releases/{id}.json` now stores `description`, `poster_asset_id`, and nested `epk` (tagline, genre, credits, press contact, streaming links, press photo asset refs); Content → Release editor fields PATCH via `manage-release.php`; schema locked in `PLATFORM-MODEL.md`.

## 2026-07-01T14:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Fix Release editor: show edit/delete actions on operator releases (only `bandpromo-demo` is system-managed), resolve track titles via audio pool aliases for `ast_{ULID}` masters, and accept original filenames on save.

## 2026-07-01T13:30 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Session 4 / v0.8.4: ship Release editor — Content → Release tab with pool/result UX, `manage-release.php` / `get-release-preview.php` / `save-release-tracks.php`, release CRUD + track membership in `release-storage.php`, and `biblioteca/release-editor.js`.

## 2026-07-01T13:00 (offset unknown) — v0.8 build 296 — Historical changes

Version evidence: recording commit `39a8774f66e2`; deployment date is not inferred.

- Added standalone `biblioteca/release-editor.js` for Content → Release: release pool with add/delete actions, playlist-style multi-select drag/drop assignment between Available content and Release tracks, PATCH-saved release settings, locked/demo preview safeguards, and shared content-save button state handling.

## 2026-06-16T18:00 (offset unknown) — v0.8 build 295 — Historical changes

Version evidence: recording commit `0cbf12f009df`; deployment date is not inferred.

- Checkpoint v0.8 build 295: ships v0.8.3 trust/UX (config auto-repair, Publish preflight, playlist `kind: system`, Content editor header/toolbar/delete UX, post-update copy); hotfix media delete network error; documents v0.8.4 unified Visual pool and delivery scaling plan.

## 2026-06-16T17:00 (offset unknown) — v0.8 build 295 — Historical changes

Version evidence: recording commit `0cbf12f009df`; deployment date is not inferred.

- Expanded v0.8.4 visual media plan: unified Visual pool (collapse Illustrations/Photos/Video), extend `ast_{ULID}` registry to all visual assets, tags + picker filters instead of folder categories; audio stays separate. Updated `MEDIA-HANDLING.md`, `PLATFORM-MODEL.md`, `TODO.md`, `ROADMAP.md`, `FEATURES.md`.

## 2026-06-16T16:00 (offset unknown) — v0.8 build 295 — Historical changes

Version evidence: recording commit `0cbf12f009df`; deployment date is not inferred.

- Documented v0.8.4 image delivery plan from beta feedback: stop forced JPEG deliverables and alpha flattening; audit real UI display sizes; multi-variant delivery (`thumb`, `card`, `lightbox`, `share`) sized and encoded by content need. Updated `MEDIA-HANDLING.md`, `TODO.md`, `ROADMAP.md`, and `FEATURES.md`.

## 2026-06-16T15:30 (offset unknown) — v0.8 build 295 — Historical changes

Version evidence: recording commit `0cbf12f009df`; deployment date is not inferred.

- Hotfix v0.8 build 295: fixed Files tab delete failing with "Network error" for all media types — `delete-media.php` redeclared `bandpromo_video_delivery_path()` already loaded via `gallery-helpers.php`, causing a PHP fatal before JSON could be returned.

## 2026-06-16T14:00 (offset unknown) — v0.8 build 295 — Historical changes

Version evidence: recording commit `0cbf12f009df`; deployment date is not inferred.

- v0.8.3 implementation: silent `web-config.json` structure auto-repair on admin load; Publish preflight runs config repair + content preparation before full builds; removed Dashboard content-model upgrade card; improved post-update notification copy; fixed operator playlists to `kind: system` with migration on publish; Content editor header UX parity (inline name, back right) for Playlist/Gallery/Pages/Themes; sticky richtext toolbars; page delete on pool rows.

## 2026-06-16T12:00 (offset unknown) — v0.8 build 293 — Historical changes

Version evidence: recording commit `55e0c7fb63df`; deployment date is not inferred.

- Checkpoint v0.8.3 docs (build 293): captured closed-beta feedback after build 292 — v0.8.3 slice in `TODO.md` (operator trust, config auto-repair, Publish-integrated content preparation, playlist `kind: system` fix, Content editor UX, Release editor + EPK metadata, backup/export MVP); expanded beta-tester update/workflow guidance in `ROADMAP.md` and `INSTALL-UPDATE.md`; container presentation fields and playlist kind bug note in `PLATFORM-MODEL.md`; closed legacy HTML page import scope (all testers on JSON pages).

## 2026-06-16T08:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Uncatalogued audio uploads now self-heal: opening Files or refreshing notifications auto-registers originals into the asset catalog, syncs primary release membership, and queues Build; operators only see a notification when automatic registration fails.

## 2026-06-16T08:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- `optimizeMedia.py` now resolves audio delivery sources through the asset registry (same as `makePlaylists.py`), so `ast_{ULID}` masters are used for MP3 delivery instead of falling back to originals when master filenames no longer match upload stems.

## 2026-06-16T08:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed Windows full-build failure in `setupCompose.py` by decoding `makePlaylists.py` subprocess output as UTF-8, added `scripts/run-local-cleanup.php` for local asset/playlist reconciliation, and cleaned this install: removed duplicate salsa FLAC asset, linked salsa playlist entries, cleared stale background tasks, and completed a full build.

## 2026-06-16T07:50 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed inaccurate publish-date helper text from the playlist settings panel in edit mode.

## 2026-06-16T07:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed Content → Playlist not loading after the settings panel change: removed a duplicate `playlistDeleteCancelBtn` declaration that broke `admin.js` parsing.

## 2026-06-16T07:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Playlist edit mode now includes a compact settings panel above Available content for playlist name and publish date, with PATCH support in `manage-playlist.php` and registry/document sync in `playlist-storage.php`.

## 2026-06-16T07:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed playlist delete doing nothing on Content → Playlist: the confirmation modal was only rendered on the Pages sub-tab, so it is now shared across all Content views with a confirm() fallback.

## 2026-06-16T07:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Added Welcome → Content model upgrade tool (`content-autofix.php`) to batch-migrate legacy installs: seed containers, materialize/link audio masters, rename masters to `ast_{ULID}` filenames, sync playlist `asset_id` links and release membership, refresh validation, and queue Build. Playlist delete now uses a proper confirmation modal instead of an instant delete.

## 2026-06-16T06:35 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed playlist validation false positives when a saved title tag matches the filename stem (e.g. Salsa guacamole), taught makePlaylists to read ULID masters from the asset registry, and saved track 1 metadata on Salsa_guacamole.mp3.

## 2026-06-16T06:20 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Audio quick-edit chips now match real publish rules: only Artist and Title show red when missing, Release and Track use amber unless the catalog has multiple tracks (then empty Track is red), and Version/BPM/Key/Release date/Genre show amber "Optional" or "Recommended" instead of alarming red "Missing".

## 2026-06-16T06:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed broken audio operator workflow for ULID masters: asset IDs now validate at the generated 20-character length (registry was silently empty), orphan ast_* masters reconcile to their original upload, duplicate master copies are pruned, Files → Audio shows friendly track titles with disk names as subtitles, mp3/flac/wav rows stay editable even while a master is pending, delete removes registry-linked masters, failed video notifications can be dismissed, and stale validation items for missing originals are filtered out.

## 2026-06-16T05:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed Files → Audio edit lock for ULID-based masters: asset lookup now resolves original filenames like Salsa_guacamole.mp3 to ast_* master files, materializes missing masters for existing assets, and teaches audioMasterMetadata.py to use the asset registry.

## 2026-06-16T04:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Retuned operator notifications for current tooling: metadata issues use one Fix song info action with track-number wording that matches song tags (not playlist order), pending publish prep points to Build instead of Files, and failed video delivery explains retry via Build or re-upload.

## 2026-06-16T04:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Operator notifications now show when each item was last checked, and inbox action links (for example Fix song info) close the modal and navigate reliably to Files with the audio quick-edit panel opened when possible.

## 2026-06-16T03:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Declared bundled demo content as locked release `bandpromo-demo` ("bandPromo demo"): seeded registry/document templates, asset migration assigns demo masters to that release, replaced User files/Include demo filters with All releases + release-name pool filters in Files and Content editors, and removed auto-suppressed demo pool behaviour.

## 2026-06-16T03:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed playlist editor preview to be container-first: new playlists start with an empty active list and the full audio pool in Available content, instead of inheriting legacy global order or auto-filling every track.

## 2026-06-16T02:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Reworked Content → Playlist to match the Pages two-column pattern: playlist pool with add/edit/delete on the left, track pool only in edit mode, read-only track preview on the right, plus `manage-playlist.php` for create/delete.

## 2026-06-16T02:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Split page `picture` (plain caption only) and `picture_richtext` (image + rich body) blocks with migration on save/load, updated bio template, and separate + Picture / + Picture + text editor actions.

## 2026-06-16T01:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed the Gallery player tab now that galleries ship as page module blocks: gallery module defaults off, tab-order keys strip `module:gallery`, player layout editor no longer surfaces it, and play shell drops gallery.js/INITIAL_GALLERY_ITEMS.

## 2026-06-16T01:20 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Added Content → Playlist and Content → Gallery container pool sidebars (registry on the left, drag editor on the right) with `?playlist=` / `?gallery=` URL state and admin APIs `get-playlists.php`, `get-galleries.php`, `get-gallery.php`.

## 2026-06-16T01:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Implemented platform model slice 7 (themes): `biblioteca/theme-storage.php` with `data/themes/` registry, setup-default protected seed, duplicate + active pointer in `web-config.json`, CSS variable injection on login/player/admin shells, admin APIs (`get-themes`, `get-theme`, `save-theme`, `duplicate-theme`, `set-active-theme`), and Content → Themes pool editor with token form.

## 2026-06-16T00:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed deep-link player URLs (`/play/{playlist}/{release}/{track}`) loading CSS/JS from wrong paths by switching play shell assets to root-absolute `/biblioteca/...` URLs.

## 2026-06-16T00:05 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Clarified the player file:// error screen with bandPromo-specific PHP dev-server instructions and hide the broken player chrome when playlist load fails.

## 2026-06-15T23:55 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Page gallery blocks now open images and videos in the player lightbox (same behavior as the Gallery tab), with a play overlay on video thumbnails.

## 2026-06-15T23:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed page gallery blocks not showing demo photos: gallery image delivery resolution now maps `original/*.png` sources to existing `optimal/*.jpg` delivery files (matching the player gallery tab) instead of broken `.png` optimal URLs.

## 2026-06-15T23:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Implemented platform model slice 3 (galleries): `biblioteca/gallery-storage.php` with `data/galleries/` registry and migration from legacy `data/gallery.json`, dual-write save path, page `gallery` module block with grid preset rendering, admin/page-editor gallery block support, and template bootstrap seeding.

## 2026-06-15T23:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Implemented platform model slice 2: `biblioteca/playlist-storage.php` with `data/playlists/` registry and migration from legacy `play/playlist.json`, authenticated `get-player-playlist.php` endpoint, player path deep links via `play/.htaccess`, playlist selector UI, embargoed tracks shown as locked/non-playable, admin preview fallback from playlist containers, and template bootstrap seeding for playlists.

## 2026-06-15T22:00 (offset unknown) — v0.8 build 292 — Historical changes

Version evidence: recording commit `4da7eae9067e`; deployment date is not inferred.

- Added TODO follow-up: pre-publish guard to ensure shipped PHP entrypoints only require git-tracked files before release packages are published.

## 2026-06-15T22:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Implemented platform model slice 1: `biblioteca/asset-registry.php` with `ast_{ULID}` IDs and legacy master migration, `biblioteca/release-storage.php` with seeded `data/releases/primary.json` and lock guards, ULID-based audio master intake on upload, removed playlist-save master tag sync, and release-based track number suggestions in audio metadata saves.

## 2026-06-15T21:00 (offset unknown) — v0.8 build 292 — Historical changes

Version evidence: recording commit `507557074478`; deployment date is not inferred.

- Hotfix v0.8 build 292: ship platform storage/API files (`theme-storage.php`, `playlist-storage.php`, `gallery-storage.php`, `asset-registry.php`, `release-storage.php`, and related endpoints) that were required by `admin.php` since build 290 but had never been committed, which caused a blank admin panel after Site update on hosted installs.

## 2026-06-15T21:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Completed v0.8 policy definitions: added `docs/ACCESS-MODEL.md` (tiers, VIP per-track overrides, login/FAQ/shared links), `docs/DELIVERY-ARCHITECTURE.md` (protected delivery, PWA, full-media cast scope), and `docs/PORTABILITY.md` (full backup vs data export/import, moved-site repair); expanded `docs/PLATFORM-MODEL.md` with theme semantic tokens, module registry, and `web-config` target shape; updated `docs/TODO.md` to mark policy complete and leave implementation slices only.

## 2026-06-15T20:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Locked the v0.8 platform model in `docs/PLATFORM-MODEL.md`: releases as catalog anchor, `ast_{ULID}` asset registry, `data/` containers for playlists/galleries/themes, per-release track slugs with path URLs (`/play/{playlist}/{release-slug}/{track-slug}`), release locking, unified media pools, legacy playlist→master tag sync removal, and updated `docs/TODO.md`, `docs/ROADMAP.md`, and `docs/MEDIA-HANDLING.md` to match.

## 2026-06-15T18:30 (offset unknown) — v0.8 build 289 — Historical changes

Version evidence: recording commit `1d2efb49e4fd`; deployment date is not inferred.

- Checkpoint v0.8 build 289: fix Site update to detect prerelease packages via GitHub Releases API so v0.8 beta builds are offered over older stable v0.7 releases.

## 2026-06-15T18:00 (offset unknown) — v0.8 build 291 — Historical changes

Version evidence: recording commit `148dcd4bce58`; deployment date is not inferred.

- Audio delivery alignment: `makePlaylists.py` now writes `play/playlist.json` with `ast_{ULID}` master filenames from `data/playlists/main.json`, so publish regenerates `media/audio/optimal/ast_*.mp3` and prunes legacy human-name MP3s; added operator folder-tier summary to `MEDIA-HANDLING.md`. Demo git hygiene: stopped tracking `bandPromo_*` audio originals (demo ships via setup starter pack); updated `.gitignore`, `INSTALL-UPDATE.md`, and TODO/ROADMAP scheduling.

## 2026-06-15T18:00 (offset unknown) — v0.8 build 289 — Historical changes

Version evidence: recording commit `1d2efb49e4fd`; deployment date is not inferred.

- Fixed Site update not detecting v0.8 prereleases: GitHub `releases/latest` skips prerelease assets, so the updater now resolves the newest published release tag (including beta prereleases) via the GitHub Releases API before loading `release-manifest.json`.

## 2026-06-15T17:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Admin IA restructure: **Settings** (Basics, Theme, Support, Sharing) replaces Config; **System** combines Publish (former Build tab) and Audit; legacy `?tab=config|build|audit` URLs redirect; welcome dashboard drops the Build quick link; notifications are the primary publish nudge (bell pulses on urgent items; Build tab pulse removed).

## 2026-06-15T17:00 (offset unknown) — v0.8 build 288 — Historical changes

Version evidence: recording commit `d04e1356c23b`; deployment date is not inferred.

- Checkpoint v0.8 build 288: open the v0.8 beta version line with continuous build numbering, reorganize `docs/TODO.md` and `docs/ROADMAP.md` around the active v0.8 milestone, and update session-start plus planning doc version references.

## 2026-06-15T16:30 (offset unknown) — v0.8 build 288 — Historical changes

Version evidence: recording commit `d04e1356c23b`; deployment date is not inferred.

- Renamed the repository version line to `v0.8 build 287`, continuing build numbering from v0.7 build 286 without resetting; updated planning docs and session-start tooling for the active v0.8 milestone.

## 2026-06-15T16:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Theme duplicate now allocates short unique ids (`theme-copy-{hex}`) instead of appending to the source id, so copying a copy no longer collides at the 48-character id limit.

## 2026-06-15T16:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed theme pool list not refreshing after deleting the currently selected theme.

## 2026-06-15T16:00 (offset unknown) — v0.8 build 288 — Historical changes

Version evidence: recording commit `d04e1356c23b`; deployment date is not inferred.

- Reorganized `docs/TODO.md` and `docs/ROADMAP.md` to mark v0.7 exit gates complete and v0.8 beta as the active milestone; split v0.8 priority 3 into shipped Content editor/delivery automation (3a) and active platform model work (3b).

## 2026-06-15T15:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Theme pool polish: locked Setup Default has no edit button, and active themes no longer use a green title (dot/meta/badge remain).

## 2026-06-15T15:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed the media player hover dim (`opacity: 0.9` on `#mediaplayer:hover`) on the public player page.

## 2026-06-15T15:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed the theme editor preview status line; success is shown by UI chips/buttons and rare errors use admin toasts.

## 2026-06-15T15:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed Media player / cover art size from the theme editor; player layout stays responsive via `style.css` breakpoints and themes no longer inject `--card-size`.

## 2026-06-15T15:00 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Checkpoint v0.7 build 286: ship unified Content editor pool/result UX (Playlist, Gallery, Pages, Player layout), upload-time background delivery automation with delivery-ready pool gates, playlist save that materializes pool tracks without requiring a full build, setup compose for initial layout, and non-blocking video delivery with Windows MOV fix.

## 2026-06-15T14:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Fixed theme pool selection: clicking a theme now refreshes the pool highlight and uses the shared page-pool row selector.

## 2026-06-15T14:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Theme pool rows can delete non-active, unlocked themes via a confirmation modal; active themes now use green OK styling in the pool list, edit header badge, and Set active control.

## 2026-06-15T14:25 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed MOV/WEBM background video delivery on Windows: ffmpeg logs no longer corrupt the result JSON, subprocess output uses UTF-8, and failed jobs now surface the real delivery error instead of “failed without a result payload”.

## 2026-06-15T14:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Theme pool rows now carry edit and per-item duplicate actions (no header duplicate), and the save button no longer sticks on Saved after returning to the pool list.

## 2026-06-15T14:10 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Video uploads no longer block on the final chunk: delivery and poster generation always run in a background job (including MP4), and the upload UI shows “finishing upload…” instead of stalling near 88%.

## 2026-06-15T14:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Moved theme rename into the edit-view header: an inline editable name sits to the right of ← Themes, with compact active/locked badges and save status beside it; removed the separate theme name settings panel.

## 2026-06-15T13:50 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Compacted the theme name settings panel: status now sits top-right in the box and active/locked badges share the label row.

## 2026-06-15T13:50 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Locked Content editor pool headers to Gallery dimensions (48px, 118px control slot, “Available content” label) so Playlist, Gallery, Pages, and Player tabs keep the same box positions when switching.

## 2026-06-15T13:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Removed the redundant theme title intro block from the theme editor live preview to reclaim vertical space.

## 2026-06-15T13:35 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Content editor column headers now use a fixed height and compact pool actions so Pages “Add page” matches Playlist/Gallery/Player layout and tabs no longer jump when switching editors.

## 2026-06-15T13:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Theme editor UX pass: rename themes from edit mode, compact color swatches, operator-friendly font/size presets, typography above media player settings, and live preview showing all page-editor text styles (H1–H3, paragraph, small, code) plus a clearer Media player section.

## 2026-06-15T13:20 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Content editors (Playlist, Gallery, Pages, Player) now share column header sizing and a compact save control: hidden until edits exist, amber Save while dirty, green Saved after a successful save.

## 2026-06-15T13:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Content → Themes now matches the other editors: theme pool with edit button on the left, token editor in edit mode, and a live preview panel on the right that renders typography, player card, buttons, surfaces, links, palette, and brand assets with the selected theme tokens.

## 2026-06-15T13:00 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Removed the non-functional Include demo filter from Content → Player layout; demo filtering stays on Playlist and Gallery pools only.

## 2026-06-15T12:45 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Unified Content editor “Add playlist/gallery/page” buttons to the compact Gallery header style by removing a `font: inherit` override on Pages/Playlist and locking shared sizing in `admin.css`.

## 2026-06-15T12:45 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Include demo on the playlist editor now auto-prepares missing bundled demo delivery files and shows not-ready demo tracks in the pool until their MP3 is ready.

## 2026-06-15T12:35 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Clarified empty pool states in Content editors (items already placed vs delivery still preparing) and fixed gallery pool staying on “Loading media…” when no delivery-ready files exist.

## 2026-06-15T12:30 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Page editor live preview now re-renders through `preview-page-document.php`, so gallery block source and layout changes update the preview immediately without saving.

## 2026-06-15T12:25 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Removed redundant playlist pool filter hint under Available tracks; the Include demo control is self-explanatory.

## 2026-06-15T12:20 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Pages block editor keeps the add-block toolbar pinned while only the block list scrolls inside a viewport-sized left panel.

## 2026-06-15T12:15 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Page editor gallery block dropdown now lists all galleries from the registry (including user-created ones), not only system galleries.

## 2026-06-15T12:15 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Updated Pages block editor hint to mention reordering blocks and live preview while editing.

## 2026-06-15T12:10 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed Pages editor block editor leaking below the pool: `display: flex` on `.page-editor-view` no longer overrides the `hidden` attribute.

## 2026-06-15T12:00 (offset unknown) — v0.8 build 290 — Historical changes

Version evidence: recording commit `658405ab4102`; deployment date is not inferred.

- Gallery editor now matches the playlist editor UX: pool list with add/edit/delete on the left, read-only preview on the right, and edit mode with gallery name settings, available media pool, drag-and-drop ordering, and save. Added `manage-gallery.php` plus create/update/delete helpers in `gallery-storage.php`.

## 2026-06-15T12:00 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Redesigned Content → Pages to match other editors: available-pages pool on the left with Add page in the header, edit icon per row opens the block editor in place, live preview stays on the right, and new pages open straight into the editor.

## 2026-06-15T11:15 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- MOV/WEBM video uploads now spawn async background delivery jobs with progress and completion surfaced in Notifications; MP4 uploads still prepare synchronously.

## 2026-06-15T10:30 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Background delivery automation: uploads now auto-run validation scan plus audio/image/video delivery tasks, Content pools only list delivery-ready assets, the header inbox is renamed to Notifications, setup full build composes initial playlist/gallery/player layout via `scripts/setupCompose.py`, and post-setup installs no longer nudge operators toward the Build tab for routine uploads.

## 2026-06-15T08:00 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Playlist save now validates missing optimal delivery files and runs a partial audio-delivery pass for newly added tracks (including bundled demo audio) so playback works without a full publish build.

## 2026-06-15T07:50 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed playlist/gallery/player layout reordering bouncing back by finalizing within-list drags before removing the drop placeholder.

## 2026-06-15T07:45 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Pool demo filter no longer removes playlist or gallery items: preview keeps active entries regardless of filter, and filter changes reload only the available pool.

## 2026-06-15T07:40 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed playlist save dropping pool-only tracks (including bundled demo audio): save now materializes missing entries from source audio before writing `play/playlist.json`.

## 2026-06-15T07:35 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Moved the demo asset control into a right-aligned pool filter on Content editors (Playlist, Gallery, Player layout), matching the Files tab filter pattern and removing the standalone Demo button.

## 2026-06-15T07:25 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Redesigned Content → Playlist editor as a two-column pool/playlist layout with multi-select drag-and-drop, matching Gallery and Player layout. Saving now writes only the active playlist; excluded tracks stay in the pool across preview, save, and build.

## 2026-06-15T07:15 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Player layout editor supports multi-select drag-and-drop with visible selection highlights on both pool and layout lists.

## 2026-06-15T07:10 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed Gallery order row selection highlight so multi-select styling is visible on the active list (not overridden by gallery row styles).

## 2026-06-15T07:05 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Gallery editor supports multi-select drag-and-drop: Shift/Ctrl/Cmd-click to select multiple pool or gallery items and move them together.

## 2026-06-15T06:55 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Redesigned Gallery editor to match Player layout: Available content pool, Gallery order panel, header save row, and cross-list drag-and-drop.

## 2026-06-15T06:50 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Moved Player layout save button and status into the panel header, matching the Pages editor pattern.

## 2026-06-15T06:45 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Restyled Player layout pool and list panels with bordered boxes, clearer headers, and renamed the left column to Available content.

## 2026-06-15T06:40 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Player layout rows now show read-only page titles with icons; tab labels are edited in Pages only, and remove buttons sit inside each row like the gallery editor.

## 2026-06-15T06:35 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Clarified Player layout column headers with proper title styling and a divider so they read as section headings, not helper text.

## 2026-06-15T06:30 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Removed FAQ mention from Player layout help copy; FAQ is login-only and not part of this editor.

## 2026-06-15T06:25 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Player tab bar and content panels now follow the saved `player.tab_order` layout; page visibility no longer depends on the legacy pages module toggle.

## 2026-06-15T06:15 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Restyled Player layout editor as a two-column pool/result editor using playlist row styling, drag handles, and gallery-style layout.

## 2026-06-15T06:00 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Rebuilt Content → Player layout editor with drag-and-drop active/available page lists, locked Playlist/Lyrics rows, FAQ excluded, persisted `player.tab_order`, and reorderable gallery/page tabs.

## 2026-06-15T05:45 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Removed padding from page editor panels and preview panel so blocks and live preview fill the column width.

## 2026-06-15T05:40 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Removed `#pageEditorRoot` card padding so the page editor workzone uses the full content width.

## 2026-06-15T05:35 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Compacted page editor layout: removed `#pageEditorRoot` card bottom margin, tightened panel/block padding and gaps, and slightly increased preview viewport height.

## 2026-06-15T05:25 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Block style switches (¶, headers, small, code) now preserve paragraph alignment; only the Clear formatting (⌫) control resets alignment back to left.

## 2026-06-15T05:15 (offset unknown) — v0.7 build 286 — Historical changes

Version evidence: recording commit `aaa1a0a967f1`; deployment date is not inferred.

- Fixed page editor toolbar state tracking after rich-text changes: restored selection after block transforms, stopped consuming selection while reading toolbar state, and derive active icons from the selected blocks instead of stale `execCommand` values.

## 2026-06-15T05:00 (offset unknown) — v0.7 build 284 — Historical changes

Version evidence: recording commit `3121483d1e85`; deployment date is not inferred.

- Checkpoint v0.7 build 284: ship consistent page editor rich-text formatting (multi-paragraph styles, clear formatting, selection-safe toolbar, paste cleanup).

## 2026-06-15T04:45 (offset unknown) — v0.7 build 284 — Historical changes

Version evidence: recording commit `3121483d1e85`; deployment date is not inferred.

- Fixed page editor rich text consistency: toolbar clicks preserve selection, block styles apply to every paragraph in a multi-block selection, code/small/heading styles toggle back to normal paragraph, added Clear formatting (⌫), and paste now inserts clean paragraph blocks instead of foreign markup.

## 2026-06-15T04:15 (offset unknown) — v0.7 build 283 — Historical changes

Version evidence: recording commit `699160afafd1`; deployment date is not inferred.

- Checkpoint v0.7 build 283: operator inbox surfaces incomplete Welcome checklist steps and available site package updates from one shared notifications endpoint.

## 2026-06-15T04:00 (offset unknown) — v0.7 build 283 — Historical changes

Version evidence: recording commit `699160afafd1`; deployment date is not inferred.

- Operator inbox now includes incomplete Welcome checklist steps and available site package updates, using shared welcome-state logic in `admin-welcome-state.php` and an expanded `get-operator-notifications.php` payload.

## 2026-06-15T03:15 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Checkpoint v0.7 build 282: ship block-based page editor (richtext/picture/list blocks, Word-style toolbar, live preview, delete confirmations), JSON page templates, player page lightbox fix, login FAQ alignment, and v0.8 platform/marketing documentation.

## 2026-06-15T03:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Refreshed `faq.template.json` from the latest locally saved FAQ page (centered H1 title, bold question labels, updated copy).

## 2026-06-15T02:45 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page editor left alignment for headings and paragraphs: align-left now applies an explicit `page-align-left` class (instead of only stripping center/right), clears inherited wrapper `div` alignment, and editor/preview CSS uses heading-specific left-align rules so FAQ headers can be left-aligned in the input box and live preview.

## 2026-06-15T02:35 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page editor text toolbar on all pages (including FAQ): format/align/style buttons are handled before the `[data-action]` guard so toolbar clicks are not ignored. Login FAQ lightbox CSS now respects `page-align-*` classes instead of forcing every `h2` centered.

## 2026-06-15T02:25 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Refreshed `bio.template.json` and `faq.template.json` from the current local block-based page content (richtext/picture blocks, v2 schema) so new installs seed the updated demo pages.

## 2026-06-15T02:15 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Added operator-facing `docs/MARKETING-STRATEGY.md` (teaser → bridge → experience model, low-cost outbound tactics, feature timing, non-goals) and linked it from README, ROADMAP, FEATURES, AGENTS, and the admin documentation browser.

## 2026-06-15T02:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Documented the post-page-editor platform direction: pages as composition surface (core blocks + module blocks), multiple playlist/gallery libraries, player-centric playlists/lyrics with track deep links, gallery modules on pages (no Gallery tab end state), access tiers and Chromecast defined in v0.8 but implemented in v0.9+, fan credits and news in v1+, and beta-tester expectation notes in `ROADMAP.md`, `TODO.md`, and `FEATURES.md`.

## 2026-06-15T01:45 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Standardized page editor operator copy to say "block" instead of "section" in delete controls and confirmation modal text.

## 2026-06-15T01:40 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page block delete in the editor: block removal now uses the same in-app confirmation modal as page delete (instead of `window.confirm`, which was blocking deletes), and block action clicks resolve via `closest('[data-action]')` so the trash button is always detected.

## 2026-06-15T01:30 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Added a proper delete-page confirmation modal in the page editor (replacing the native browser prompt) and confirmation before deleting individual page blocks.

## 2026-06-15T01:20 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Renamed legacy page UI artifacts: player dynamic pages now use `.page-box` instead of `.bio-box`, the admin preview uses `.page-preview`, dead band-member/promo-photo and layout-chip CSS was removed, and the Picture add-block action now uses `picture` consistently.

## 2026-06-15T01:10 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page image lightbox in the player: `bindPageLightboxes()` now binds click-to-zoom on every `[data-page-id]` container instead of the removed `#bioBox` element.

## 2026-06-15T01:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed recurring admin navigation blocks in the page editor by comparing a saved content fingerprint on navigation instead of a sticky dirty flag, and by recapturing the baseline after the DOM settles on load.

## 2026-06-15T00:50 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed picture caption alignment in the player: toolbar align classes now apply inside `.page-picture-body`, row-flow captions default to centered, legacy `.bio-box` heading margins no longer break grid tiles, and picture cells keep a 2px gutter.

## 2026-06-15T00:45 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Restored a minimum 2px padding around page text blocks (richtext, picture captions, lists) while keeping picture image tiles edge-to-edge for fraction widths.

## 2026-06-15T00:40 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Compacted picture block controls: inline Width/Flow row, narrower dropdowns, smaller change button, and hint moved to a tooltip.

## 2026-06-15T00:35 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Small text now keeps normal body color (no muted tint) and the page editor toolbar uses tighter horizontal spacing with grouped style buttons.

## 2026-06-15T00:25 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Expanded the page editor text styles to H1–H3 headings plus Small and Code blocks, with matching delivery CSS and sanitizer support (legacy H4 content still renders).

## 2026-06-15T00:10 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed picture fraction widths in the player: removed flex gap and extra width subtraction so three 1/3 blocks fit per row, cleared picture block margins/padding, and overrode legacy `.bio-box img` max-height/width rules for structured page pictures.

## 2026-06-14T23:55 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page editor navigation getting stuck on false dirty state: suppress dirty tracking during load/render, reset unload bypass after saves, guard all admin links with the unsaved modal instead of only page tabs, and ignore non-user input events that were flipping dirty on hydration.

## 2026-06-14T23:45 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Moved the page editor Save button and status into the Live preview header row so they stay visible beside the sticky preview without scrolling past all blocks.

## 2026-06-14T23:30 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Replaced picture Size/Align/Text controls with fraction Width (numerator/denominator 1–6, e.g. 2/5) and a single Flow picker (in row, end of row, wrap, beside); legacy size/align/text/layout values migrate on load and save as `width_num`, `width_den`, and `flow`.

## 2026-06-14T22:45 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Reduced page editor input lag by tracking dirty state with a lightweight flag instead of re-serializing the whole document on every keystroke, and scoped toolbar selection updates to active editors only.

## 2026-06-14T19:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Reworked the page editor toward a Word-like operator flow: combined Picture+text sections (text lives in the picture block, not separate blocks), single rich-text sections with style/bold/italic/underline/link toolbar, six plain-language placements including left/right with text underneath, instant layout chips without full re-render lag, and a sticky live preview that stays visible while editing.

## 2026-06-14T18:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Simplified the page editor for non-technical operators: three add buttons (Text, Picture, List), plain-language text styles, bold/italic/link toolbar, friendly picture placement options with text-wrap flow groups, and left-aligned wrapped text in `page-flow` containers.

## 2026-06-14T17:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed page editor stuck on "Loading page blocks…": `page-editor.js` now waits for `DOMContentLoaded` and loads after `#pageEditorShell` exists instead of running from `<head>` before the markup is parsed.

## 2026-06-14T16:30 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Fixed blank page editor on installs that still had only legacy `data/bio.html` / `data/faq.html`: `bandpromo_page_load_document()` now auto-seeds missing `data/pages/*.json` files from tracked templates on first load instead of failing silently in admin.

## 2026-06-14T16:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Dropped legacy HTML page support for fresh-install beta rollout: removed `page-html-import.php`, `bio.template.html`, and `faq.template.html`; JSON-only load/save/seed in `page-storage.php` and `save-page.php`; simplified `scripts/build.py` seeding; and removed admin migration UI. Pages now live only in `data/pages/*.json` with server-rendered HTML at delivery time.

## 2026-06-14T15:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Aligned fresh-install page seeding with the block editor: added `bio.template.json` and `faq.template.json`, updated `template-bootstrap.php` and `scripts/build.py` to seed `data/pages/*.json`, and switched the welcome checklist starter-page detection to JSON block checksums.

## 2026-06-14T14:00 (offset unknown) — v0.7 build 282 — Historical changes

Version evidence: recording commit `71234e6cac09`; deployment date is not inferred.

- Shipped the block-based page editor (**v0.7 build 281**): JSON page documents in `data/pages/`, server-side block rendering with semantic image presets, thumbnail image picker, player-styled live preview in admin, and public delivery updates for Bio and FAQ.

## 2026-06-14T12:00 (offset unknown) — v0.7 build 280 — Historical changes

Version evidence: recording commit `2a6fd0b04427`; deployment date is not inferred.

- Shipped the admin-panel package updater (**v0.7 build 280**): Dashboard → Site update checks `release-manifest.json`, downloads and verifies immutable release ZIPs, applies tracked app files while preserving runtime state, runs post-update tasks, logs outcomes to `log/package-updates.jsonl`, and documents the operator flow in `docs/INSTALL-UPDATE.md`.

## 2026-06-14T10:00 (offset unknown) — v0.7 build 280 — Historical changes

Version evidence: recording commit `2a6fd0b04427`; deployment date is not inferred.

- Beta polish: added semantic player link tokens and `.bio-box` link styles for readable visited links on dark backgrounds, swapped admin gear/debug icon order with borderless utility buttons, and reordered `docs/TODO.md` / `docs/ROADMAP.md` so the package updater stays v0.8 priority 1 and the page editor/presentation overhaul is priority 2 before broader platform-model work.

## 2026-06-13T17:15 (offset unknown) — v0.7 build 279 — Historical changes

Version evidence: recording commit `5b4bc8cfd525`; deployment date is not inferred.

- Published operator package **v0.7 build 279** with the beta Files-tab polish batch, login splash/session redirect improvements, and synced operator documentation.

## 2026-06-13T17:00 (offset unknown) — v0.7 build 279 — Historical changes

Version evidence: recording commit `5b4bc8cfd525`; deployment date is not inferred.

- Synced operator docs for the Files list header UX, demo/source filtering, login splash, session-expiry redirect, and removal of verbose Used-by row text in `docs/FEATURES.md`, `docs/MEDIA-HANDLING.md`, `docs/ROADMAP.md`, `docs/TODO.md`, and `docs/SECURITY-AUDIT.md`.

## 2026-06-13T16:35 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `6208210cb733`; deployment date is not inferred.

- Removed the operator-facing "Used by" reference line from Files list rows while keeping the compact in-use/orphan badges.

## 2026-06-13T16:25 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `6208210cb733`; deployment date is not inferred.

- Added Download and Delete text labels to Files list header bulk actions so Upload, Download, and Delete share the same icon-plus-label pattern.

## 2026-06-13T16:15 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `6208210cb733`; deployment date is not inferred.

- Reordered Files list header actions to Upload, Download, Delete and labeled the upload control with icon plus text.

## 2026-06-13T16:00 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `6208210cb733`; deployment date is not inferred.

- Styled Files list header filters consistently and moved bundled demo visibility into the same dropdown pattern as other file filters (User files / Include demo).

## 2026-06-13T15:30 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `6208210cb733`; deployment date is not inferred.

- Moved Files list controls into a row-style list header aligned with file items, replacing Select all/Clear text buttons with a master checkbox that supports all/none/indeterminate selection.

## 2026-06-13T14:00 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `89a3e8ab6a19`; deployment date is not inferred.

- Replaced Files tab filter button rows with compact fixed-width dropdowns and a split toolbar so download/delete/add actions stay pinned on the right when switching media panels.

## 2026-06-13T12:00 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `89a3e8ab6a19`; deployment date is not inferred.

- Beta quick wins: login splash now shows the install logo with "Preparing your experience…", admin file lists gained Select all/Clear controls, expired sessions redirect to login on both admin and player via shared session-auth handling, and the completed-setup welcome dashboard no longer repeats setup-complete messaging or duplicate operator inbox content.

## 2026-06-12T22:30 (offset unknown) — v0.7 build 278 — Historical changes

Version evidence: recording commit `89a3e8ab6a19`; deployment date is not inferred.

- Completed the first full hosted bootstrap audit on `bandpromo.site`, published operator package `v0.7 build 277`, and locked the admin-panel package updater as the first v0.8 implementation priority in `docs/TODO.md` and `docs/ROADMAP.md`.

## 2026-06-12T16:00 (offset unknown) — v0.7 build 277 — Historical changes

Version evidence: recording commit `bc282e1dbe75`; deployment date is not inferred.

- v0.7 code cleanup before v0.8: removed dead endpoints (`save-bio.php`, `get-gallery-items.php`, `get-build-required.php`, `check-uploads.php`), extracted shared helpers (`array-helpers.php`, `json-file-helpers.php`, `quiz-input.php`), deduplicated `delete-media.php` reference/JSON logic, unified video poster paths in `gallery-helpers.php`, and hoisted shared `admin.js` date/HTML helpers.

## 2026-06-12T15:12 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Track `log/.htaccess` in git via `.gitignore` exception so log-folder HTTP deny rules ship with releases.

## 2026-06-12T15:10 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- v0.7 release checkpoint: enforced admin-role guards on `admin.php` and admin biblioteca APIs via `bandpromo_require_admin_session()`, added `log/.htaccess`, restored `docs/SECURITY-AUDIT.md`, and refreshed `docs/FEATURES.md`, `docs/MEDIA-HANDLING.md`, and `docs/ROADMAP.md` for shipped v0.7 behavior.

## 2026-06-12T14:45 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Closed the remaining `v0.7` beta-readiness scope in `docs/TODO.md`: admin help text is complete enough for closed beta with ticket-driven follow-up, and trial-use caching/update propagation moves to the `v0.8` gate.

## 2026-06-12T14:30 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Rewrote admin Operator inbox copy for non-technical operators. Task titles, severity badges, build steps, validation fixes, action buttons, and dashboard summary text now use plain language about what fans will see and what to do next instead of publish/build jargon.

## 2026-06-12T14:05 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Finished Operator inbox modal polish: removed obsolete drawer CSS, aligned modal layering and width, and updated dashboard help text to point operators at the inbox modal instead of an inline task list.

## 2026-06-12T13:45 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Moved the admin Operator inbox from an inline expanding drawer into a focused modal. The header bell and dashboard summary now open the same modal, while the Welcome dashboard keeps only a short status line plus an Open operator inbox button instead of rendering the full task list inline.

## 2026-06-12T13:25 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Reworked the admin Welcome page into a dashboard once all setup checklist items are complete. Completed installs now show a site-named dashboard view with quick actions, an always-visible operator inbox, and a collapsible setup archive, while incomplete installs keep the original checklist and next-step flow. The tab label, help text, and status callout now switch between setup and dashboard wording automatically.

## 2026-06-12T13:00 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Standardized Files tab panel intros so every sub-tab opens with the same bold permanent-action warning pattern. Audio keeps the metadata-edit plus delete warning, while Photos, Video, Illustrations, and Theme now lead with the shared delete warning before their panel-specific workflow guidance.

## 2026-06-12T12:35 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Added shared orphan detection for Files -> Photos and Files -> Video. `biblioteca/media-reference-helpers.php` now computes `reference_info` from gallery entries and theme settings, `list-media.php` exposes it for illustrations/photos/video, and the admin file lists now show in-use/orphan badges, reference lines, and `All` / `In use` / `Orphans` filters on the photo and video panels.

## 2026-06-12T12:05 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Finished cover art management Phases 2 and 3 plus the Gallery reorder UX follow-up. Files -> Illustrations now shows cover role/origin/reference badges, filter chips for track covers/orphans/build-generated files, and richer delete hints for theme references and regenerable build artifacts. Stale `configured_release_cover.*` variants are now cleaned up after playlist regeneration, and the Gallery editor reuses the Playlist-style dashed placeholder row while dragging active items.

## 2026-06-12T11:30 (offset unknown) — v0.7 build 276 — Historical changes

Version evidence: recording commit `5dec3439f80f`; deployment date is not inferred.

- Started cover art management Phase 1. Added `biblioteca/cover-art-helpers.php` and extended `data/media-library-state.json` with advisory `assets` metadata so Files -> Illustrations can expose per-file `cover_info` (role, origin, references, orphan/regenerable flags) from `biblioteca/list-media.php`. Build, upload, and audio-master cover saves now record cover origins, `scripts/makePlaylists.py` tags build-extracted and configured release covers, and illustration delete previews now include theme/config references through the shared cover reference index. `docs/TODO.md` also adds a Gallery editor follow-up to match the Playlist drag-placeholder reorder UX.

## 2026-06-12T10:15 (offset unknown) — v0.7 build 275 — Historical changes

Version evidence: recording commit `bb895f33c2a8`; deployment date is not inferred.

- Added selective inline quick-edit for short audio metadata in Files -> Audio. Expanding an editable track row now keeps the compact tag-bullet view; clicking a tag edits Artist, Title, Version, Release, Track, Release date, Genre, BPM, or Key inside that bullet, reusing the existing audio-master save path with no-op suppression and validation refresh. Release date quick-edit now preserves the existing `date` / `year` / `TDRC` value, including year-only tags such as `2026`, while Description, Lyrics, and Cover remain read-only status chips and broader packaging work stays behind the existing pencil-icon editor.

## 2026-06-12T09:44 (offset unknown) — v0.7 build 274 — Historical changes

Version evidence: recording commit `fc76408909fd`; deployment date is not inferred.

- Added the first warn-and-clean media deletion flow. `biblioteca/delete-media.php` now supports a preview step that reports playlist/gallery references for the selected file(s), and confirmed deletes now remove those references automatically before removing the file when the operator chooses to continue. `biblioteca/admin.js` now shows that warning text inside the existing delete modal and passes the confirmed delete through the new cleanup path.

## 2026-06-12T09:38 (offset unknown) — v0.7 build 273 — Historical changes

Version evidence: recording commit `7740bc691327`; deployment date is not inferred.

- Fixed local JPG photo uploads after the recent media-task refactor. `biblioteca/light-build-tasks.php` now avoids redeclaring the shared `bandpromo_first_command_path()` helper when loaded alongside `audio-master-helpers.php`, preventing `upload-media.php` from crashing before it could return JSON, and `scripts/optimizeMedia.py` now lets image-only refreshes continue without requiring audio/playlist prerequisites that are irrelevant to plain photo or illustration uploads.

## 2026-06-12T09:18 (offset unknown) — v0.7 build 273 — Historical changes

Version evidence: recording commit `7740bc691327`; deployment date is not inferred.

- Tightened the media-management direction after the latest review. `docs/TODO.md` now treats in-use media deletion as an operator-confirmed warn-and-clean flow that removes playlist/gallery references automatically if the operator still chooses delete, and `scripts/build.py` now describes source artwork/audio versus publish-ready delivery outputs without implying that originals must be specific codec/container formats such as PNG.

## 2026-06-12T09:10 (offset unknown) — v0.7 build 272 — Historical changes

Version evidence: recording commit `713557d2b14d`; deployment date is not inferred.

- Fixed Python 3.6 compatibility in `scripts/optimizeVideo.py` after a real remote full-build test on `bandpromo.site`. The video build step was reaching the optimized MP4 copy path but failing poster extraction because the host Python 3.6 runtime does not accept `subprocess.run(..., text=True)`, so the script now uses `universal_newlines=True` for both transcode and poster ffmpeg calls.

## 2026-06-12T09:02 (offset unknown) — v0.7 build 271 — Historical changes

Version evidence: recording commit `55258adf1804`; deployment date is not inferred.

- Fixed gallery lightbox video playback behavior in `biblioteca/lightbox.js`. Opening a gallery video now resets it, starts playback immediately, leaves sound enabled, and turns on looping so the lightbox behavior matches the expected poster-to-video experience.

## 2026-06-12T08:53 (offset unknown) — v0.7 build 270 — Historical changes

Version evidence: recording commit `cfbe52c9d121`; deployment date is not inferred.

- Fixed the stale Files -> Video operator guidance in `admin.php` after remote verification. The panel now says original videos are kept locally while publish-ready MP4 files are prepared during the full build, and it correctly tells operators to run `Run Publish Build` after video uploads instead of claiming that no build is needed.

## 2026-06-12T00:06 (offset unknown) — v0.7 build 269 — Historical changes

Version evidence: recording commit `03d42424996b`; deployment date is not inferred.

- Ignored generated video poster artifacts in `.gitignore` so `media/video/poster/` stays local like other derived media outputs and does not leak into checkpoints after validation builds.

## 2026-06-11T19:33 (offset unknown) — v0.7 build 269 — Historical changes

Version evidence: recording commit `03d42424996b`; deployment date is not inferred.

- Added a separate build-stage video delivery task instead of doing heavy transcoding during upload. Video uploads now mark a `video-delivery` follow-up task in `biblioteca/build-required.php` and `biblioteca/upload-media.php`, the full build pipeline in `scripts/build.py` now runs the new `scripts/optimizeVideo.py` step with visible progress, public gallery loading in `play/index.php`, `biblioteca/gallery.php`, and `biblioteca/get-gallery-items.php` now prefers built `media/video/optimal/*.mp4` assets when they exist, and `biblioteca/delete-media.php` cleans up the derived delivery file together with the source video.

## 2026-06-11T19:11 (offset unknown) — v0.7 build 269 — Historical changes

Version evidence: recording commit `03d42424996b`; deployment date is not inferred.

- Clarified the planned video-transcoding workflow. `docs/TODO.md` and `docs/MEDIA-HANDLING.md` now treat `.mov` / `.webm` to `.mp4` conversion as a separate build-stage task with visible operator progress instead of an upload-time action, so heavy video processing does not make uploads look stalled or ambiguous.

## 2026-06-11T19:02 (offset unknown) — v0.7 build 269 — Historical changes

Version evidence: recording commit `03d42424996b`; deployment date is not inferred.

- Added the first video-poster workflow for gallery media. `biblioteca/upload-media.php` now generates a JPG poster from uploaded videos when `ffmpeg` is available, stores it under `media/video/poster/`, and reports poster-generation warnings without blocking the upload. `biblioteca/save-gallery.php` now writes matching `poster` fields into saved video gallery items when a derived poster exists, `biblioteca/gallery.js`, `biblioteca/lightbox.js`, and the gallery editor in `biblioteca/admin.js` now use those posters for preview/lightbox cover rendering, and `biblioteca/delete-media.php` removes the derived poster when the source video is deleted.

## 2026-06-11T18:34 (offset unknown) — v0.7 build 269 — Historical changes

Version evidence: recording commit `03d42424996b`; deployment date is not inferred.

- Made the media optimizer source-aware for audio delivery generation. `scripts/optimizeMedia.py` now copies MP3 sources directly into the delivery tier instead of re-encoding them, only requires `ffmpeg` when at least one playlist track still needs transcoding, and logs the chosen per-track delivery route more clearly while `docs/TODO.md` and `docs/ROADMAP.md` move the completed optimizer split out of the remaining v0.7 work.

## 2026-06-11T18:12 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Verified the new task-driven image-refresh automation path on live local admin flow. Theme-cover saves now consistently return `auto_tasks` including `image-delivery` where applicable, clear pending build-required task state after the cheap image-only refresh completes, and keep operator inbox/build-required state aligned without requiring a manual build step for that path.

## 2026-06-10T16:55 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Automated safe image-only delivery refreshes. `biblioteca/save-config-raw.php` now auto-runs the image-only optimizer after theme-cover changes, `biblioteca/upload-media.php` now auto-runs the same image-delivery refresh after image-only uploads or cover-image uploads when that cheap work is enough, `biblioteca/build-required.php` now treats pending task units as authoritative so `image-delivery` can clear independently of unrelated audio follow-up, and `biblioteca/admin.js` now reports those automatic image refreshes in operator-facing save/upload messaging.

## 2026-06-10T16:42 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Clarified the image-refresh log scope in the optimizer output. `scripts/optimizeMedia.py` now states up front that image-only runs refresh track covers, photos, and illustrations, while `media/special` theme/share assets are used directly and social share variants are handled by `makeSocial.py`, reducing confusion about what `Refresh Image Files` is actually updating.

## 2026-06-10T16:36 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Split the current optimizer so image refreshes no longer re-encode audio. `scripts/optimizeMedia.py` now defaults to an `image-only` mode that regenerates track-cover, photo, and illustration derivatives without converting audio files, while `scripts/build.py` now invokes that optimizer explicitly in `full` mode during publish builds so audio delivery generation stays part of the full pipeline.

## 2026-06-10T16:29 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Allowed already-seeded local installs to build without a live starter-pack fetch. `biblioteca/release-package.php` now falls back to locally recorded starter-pack markers or the source-tree validation manifest when the required starter assets are already present on disk, so normal builds can continue on local/dev installs even if PHP lacks outbound HTTPS support for the published release manifest.

## 2026-06-10T16:21 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Routed operator-inbox build actions into the live Build view. `biblioteca/admin.js` now sends `Run Publish Build` / recommended build actions from the operator inbox through the Build tab with a one-shot query flag, auto-scrolls to the live log card, and starts the recommended build action there after the current build-required state loads, so operators see immediate visual feedback instead of triggering heavy work invisibly from another tab.

## 2026-06-10T16:18 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Made the operator inbox refresh consistently after state-changing admin actions. `biblioteca/admin.js` now refreshes the derived operator notification state after successful audio metadata saves, media uploads, and config/social saves instead of only updating the local build nudge, so resolved validation issues disappear immediately and new publish-follow-up items replace them without waiting for a manual page refresh.

## 2026-06-10T12:41 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Refined the Admin build wording around the new task-unit model. `admin.php` and `biblioteca/admin.js` now present the Build tab as `Run Publish Build` and `Refresh Image Files`, update the Build-tab help text and pending-work nudges to describe task-oriented follow-up instead of the older `Full Build` / `Optimize Media` phrasing, and use pending task units in the Build-tab status copy and recommended-action button.

## 2026-06-10T12:27 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Started the backend task-model refactor behind build-required state. `biblioteca/build-required.php` now records concrete task units such as `playlist-scan`, `audio-delivery`, `image-delivery`, `social-assets`, and `manifest` alongside the legacy `full` / `optimize` action so pending work can be described more precisely without changing the current manual build buttons yet. `biblioteca/admin.js` now uses those task units in operator-facing follow-up messaging and upload notifications instead of speaking only in coarse build-mode terms.

## 2026-06-10T12:02 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Replaced the temporary build-warning pattern with a persistent operator inbox in the Admin UI. `admin.php`, `biblioteca/admin.js`, and `biblioteca/admin.css` now expose an Unraid-style operator inbox bell, drawer, and Welcome-panel task surface driven by live build-required and playlist-validation state instead of a one-off top badge, while the new read-only `biblioteca/get-operator-notifications.php` endpoint provides the current build and validation data without mutating state. The inbox keeps heavy publish steps and operator-owned fixes visible until they are resolved, while leaving simple background work quiet.

## 2026-06-10T11:05 (offset unknown) — v0.7 build 268 — Historical changes

Version evidence: recording commit `f07b72a24995`; deployment date is not inferred.

- Added a fast startup routine and VS Code shortcuts for repository sessions. `scripts/session-start.ps1` now prints a concise environment/worktree/tasks/backlog/changelog summary so session startup does not require repeated manual doc reads, `.vscode/tasks.json` now exposes that routine as `bandPromo: Fast session startup`, `.github/prompts/bandpromo-session-start.prompt.md` adds a slash-command chat shortcut, and `docs/AGENTS.md` plus `docs/DEVELOPMENT.md` now treat that fast path as the default session bootstrap.

## 2026-05-25T16:32 (offset unknown) — v0.7 build 267 — Historical changes

Version evidence: recording commit `eb7c39e4ad6f`; deployment date is not inferred.

- Surfaced the new environment events in the Admin analytics views. `biblioteca/admin-helpers.php` now formats `login_environment`, `environment_snapshot`, and `environment_changed` rows into readable device/environment summaries, and both `admin.php` and `biblioteca/get-user-detail.php` now use that shared formatter so the analytics raw log and per-user activity modal show viewport, screen, display mode, orientation, fullscreen/standalone state, and related environment details instead of blank track-centric rows.

## 2026-05-25T16:20 (offset unknown) — v0.7 build 267 — Historical changes

Version evidence: recording commit `eb7c39e4ad6f`; deployment date is not inferred.

- Added environment logging around login and player runtime changes. `index.php` and `biblioteca/login.js` now capture a client environment snapshot at login time so successful sign-ins record viewport, screen, orientation, display mode, touch capability, and related device context alongside the login event, and `biblioteca/player.js` now writes an initial `environment_snapshot` plus low-noise `environment_changed` entries when the authenticated player detects meaningful environment shifts such as orientation, viewport, fullscreen, online, or display-mode changes.

## 2026-05-23T16:04 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Simplified the Files tab badges and added operator download actions. The shared audit badge style no longer forces a minimum width, audio file badges are more compact and now present the tiers as `Orig` and `Ready` with explanatory tooltips instead of longer raw labels, and Files tab panels now support selection-based downloads: normal media can be downloaded from the current file list selection, audio selections can download either uploaded files or prepared copies, and multiple selected files are streamed as a ZIP archive from the new authenticated `biblioteca/download-media.php` endpoint.

## 2026-05-23T15:36 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Fixed the new playlist reorder interaction after local testing showed tracks could no longer be dragged at all in normal browser use. The selected rows are now collapsed only on the next animation frame after `dragstart` begins, preserving native HTML5 drag initiation, and the insertion placeholder is explicitly rendered as a block so the open gap can appear consistently.

## 2026-05-23T15:24 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Fixed a regression in the new Files bulk-selection UI discovered during local browser validation: audio/file row checkbox clicks were being stopped before the delegated selection handler saw them, so `Delete selected` stayed disabled even when boxes were checked. The checkbox handler now listens in capture phase so row click suppression still protects the editor/open behavior without breaking bulk selection.

## 2026-05-23T15:05 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Improved the local admin file and playlist UX: Files tab rows now have bulk-delete selection checkboxes with range selection support and a shared delete flow that can remove multiple files in one action, while Content -> Playlist now supports Shift/Ctrl multi-selection and block dragging with a visible insertion gap instead of requiring operators to drop directly on another track.

## 2026-05-23T15:03 (offset unknown) — v0.7 build 267 — Historical changes

Version evidence: recording commit `eb7c39e4ad6f`; deployment date is not inferred.

- Added a theme-roadmap note for favicon package intake. `docs/ROADMAP.md` now calls out support for uploading RealFaviconGenerator ZIP packages and unpacking them into `media/icons/` as part of future operator-friendly brand asset handling.

## 2026-05-23T14:58 (offset unknown) — v0.7 build 266 — Historical changes

Version evidence: recording commit `3e0a1b2c24eb`; deployment date is not inferred.

- Fixed the player playlist panel defaults and hover stability. `play/index.php` now places `Playlist` first in the header and makes it the default active panel on load, `biblioteca/player.js` now resolves panel buttons by explicit `data-view` keys so the new order stays stable, and `biblioteca/style.css` no longer shifts playlist rows sideways on hover.

## 2026-05-23T14:51 (offset unknown) — v0.7 build 265 — Historical changes

Version evidence: recording commit `65f29739a79c`; deployment date is not inferred.

- Fixed the login-page background so it refreshes after the speed test completes. `biblioteca/login.js` now reapplies the background choice when the measured speed result, cached speed result, or speed-test failure state is written, so the login screen no longer stays stuck on the static-image fallback after a fast connection test.

## 2026-05-23T14:51 (offset unknown) — v0.7 build 265 — Historical changes

Version evidence: recording commit `65f29739a79c`; deployment date is not inferred.

- Restored login-page speed testing while keeping the quality choice hidden and fixed to Optimized. `index.php` again shows the speed-test result and re-test link on the login form, while `biblioteca/login.js` once more runs the speed test and uses its measured connection result to choose between the video background and static image without bringing back the old quality buttons.

## 2026-05-23T14:46 (offset unknown) — v0.7 build 265 — Historical changes

Version evidence: recording commit `65f29739a79c`; deployment date is not inferred.

- Simplified the login-page quality UX by removing the quality chooser and fixing login playback preference to Optimized. `index.php` now treats `low` as the fixed login quality instead of requiring a user-selected quality field, and `biblioteca/login.js` now persists that Optimized choice without running the old speed-test/button-selection flow on the login screen.

## 2026-05-23T14:21 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Closed the manual-setup documentation gap around ZipArchive. `setup.php` now warns repository/manual installs when the PHP ZipArchive extension is missing, explaining that setup/build can continue but bootstrap package flows, package updates, and multi-file downloads will stay unavailable until the host enables it. `README.md` and `docs/DEVELOPMENT.md` now also describe ZipArchive as an ongoing requirement for package flows and multi-file downloads, not only for the bootstrap installer.

## 2026-05-23T14:17 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Stopped failed file-download requests from exposing the raw download endpoint in the Admin UI. `biblioteca/download-media.php` now supports a JSON preflight mode for validating download requests without streaming a file, and `biblioteca/admin.js` now calls that preflight before submitting the real download form so operator-facing errors stay inside the admin panel as toasts instead of replacing the page.

## 2026-05-23T14:12 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Refined the expanded Files-audio Lyrics chip wording so missing lyrics are labeled more clearly. `biblioteca/admin.js` now shows `Missing` instead of `No` when the expanded audio metadata view has no lyrics saved.

## 2026-05-23T14:11 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Completed the expanded Files-audio metadata chip set with a dedicated Lyrics indicator. `biblioteca/admin.js` now includes a `Lyrics` inline chip in the expanded audio row view, showing a simple `Yes` or `No` value based on whether lyrics are present while still using the existing saved-tag health state for its traffic-light color.

## 2026-05-23T14:08 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Aligned the expanded Files-audio metadata view with the traffic-light system. `biblioteca/admin.js` now renders the expanded inline metadata chips with green/amber/red classes based on the same saved-tag health states used by the condensed audio badges, and it replaces the old badge summary with explicit `Missing` values where needed for the expanded fields. `biblioteca/admin.css` now hides the compact C/A/T/R/D/L badge strip while an audio row is expanded and styles the inline chips with matching traffic-light colors.

## 2026-05-23T14:02 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Replaced the old Files-audio row click-to-edit behavior with a one-at-a-time inline tag summary. `biblioteca/admin.js` now uses row clicks to expand a compact set of saved audio metadata fields from the existing detail endpoint, keeps the explicit edit action on the dedicated row edit button, and refreshes an expanded row after metadata saves. `biblioteca/admin.css` now supports the stacked row layout and the compact inline metadata chips shown under the active audio file.

## 2026-05-23T13:50 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Tightened the Admin Files traffic-light language so the preferred/safe path reads clearly and destructive actions stop overpowering the panel. `admin.php` now marks the audio view toggle as a dedicated display-mode control with `Master` as the default selected state and applies the same action-tone classes to header add/download/delete controls across the Files panels. `biblioteca/admin.js` now starts the audio list in `master` mode and syncs the toggle state so `Master` renders as the green preferred view while `Original` renders as the amber alternate view. `biblioteca/admin.css` now gives add/edit/download actions a visible green treatment, preview an amber treatment, and delete a restrained red outline treatment instead of a dominant filled-danger look.

## 2026-05-23T13:33 (offset unknown) — v0.7 build 264 — Historical changes

Version evidence: recording commit `5928fb11043f`; deployment date is not inferred.

- Reworked the Admin Files panels to match the documented original/master media model and reduce operator clutter. `admin.php` now starts each panel with drag-and-drop guidance plus a permanence warning, uses compact icon-based group actions, adds an audio-level `Original`/`Master` toggle, and moves each file-count summary below the list. `biblioteca/admin.js` now treats the header download/delete controls as true multi-select actions, renders per-row edit/download/delete actions, and switches audio row names/sizes plus bulk-download behavior based on the current original/master view. `biblioteca/list-media.php` now includes prepared master file size and modified-time metadata so the master view can show the correct file details, and `biblioteca/admin.css` adds the supporting footer, action-row, and disabled-state styling.

## 2026-05-22T14:02 (offset unknown) — v0.7 build 263 — Historical changes

Version evidence: recording commit `a29e8bafa345`; deployment date is not inferred.

- Replaced the Admin Welcome pages-published heuristic with a normalized checksum test after a false negative on a long-running personalized site. `admin.php` now treats `data/bio.html` and `data/faq.html` as starter-page reuse only when their normalized content hashes still exactly match the shipped starter templates, instead of guessing from overlapping phrases.

## 2026-05-22T13:50 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Finished the Welcome checklist severity styling and removed the redundant intro note. `admin.php` now tags each Welcome checklist item as `blocking` or `nonblocking`, uses those severities to color both the checklist links and the next-action links, and no longer renders the extra `card-note` sentence under the Welcome heading. `biblioteca/admin.css` now overrides both normal and visited Welcome links so browser blue/purple defaults cannot leak through, with green for completed items, amber for non-blocking work, and red for blocking work.

## 2026-05-22T13:46 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Polished the admin Welcome checklist again after another localhost pass. `admin.php` now auto-writes a local starter-pack marker when the shipped starter files are already present but `data/default-theme-package.json` is missing, so source-tree installs stop showing the unresolved marker warning and instead record the starter pack as installed. The `What to do next` list now uses action labels such as `Publish your own info` rather than repeating checklist labels verbatim, and `biblioteca/admin.css` brightens the Welcome help/callout/detail/link styling while keeping the traffic-light palette.

## 2026-05-22T13:35 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Reworked the admin Welcome page again after a localhost review so it now behaves like a system-owned checklist instead of a vague status summary. `admin.php` now marks six concrete states directly in the Welcome card: starter pack installed, installation personalized, own media present, own pages published, latest full build successful, and installation up and running. The page now derives the next action from the first incomplete check instead of asking the person running the site to judge whether things "look correct," and it treats source-tree installs with the shipped starter files as having the starter pack available even when no `data/default-theme-package.json` marker was written. `biblioteca/admin.css` adds the checklist-specific presentation styles.

## 2026-05-22T13:19 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Corrected the new Welcome-page state logic after a localhost UX pass. `admin.php` no longer treats every missing starter-pack marker as proof that a fresh-install build is still required; when an install already has real uploaded content and no pending build state, the Welcome callout now explains that the marker may simply be missing and suggests checking Build only if the public site still looks unfinished.

## 2026-05-22T13:17 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Reworked the admin Welcome page so it behaves like a practical control-room start page instead of a platform manifesto. `admin.php` now uses existing site signals such as pending build state, visible uploaded media, starter-pack presence, and site identity setup to generate a clearer `what now?` summary plus direct next-step links into Config, Files, Content, Build, and Documentation. The Welcome help text now speaks directly to the person running the site, the starter-pack note is folded into the status view instead of living as its own card, and the five low-value philosophy cards were removed in favor of one compact status-driven overview. `biblioteca/admin.css` adds the supporting layout styles and the helper hint pointing to the help toggle.

## 2026-05-22T12:57 (offset unknown) — v0.7 build 262 — Historical changes

Version evidence: recording commit `8711ec916c7b`; deployment date is not inferred.

- Documented the remaining mobile screen-off playback failure as a recognized architecture issue instead of continuing to stretch v0.7 around it. `docs/ROADMAP.md` now frames real-phone background continuation and next-track handoff failures as part of the future playback/delivery/cache/offline architecture track, and `docs/TODO.md` now records the current behavior explicitly as a known limitation that should be documented and carried into v0.8 rather than treated as a v0.7 gate blocker.

## 2026-05-22T12:33 (offset unknown) — v0.7 build 261 — Historical changes

Version evidence: recording commit `1b052309c0d6`; deployment date is not inferred.

- Hardened the audio streaming endpoint after a live mobile retest suggested the remaining failure might be in range handling rather than the player state machine. `biblioteca/audio.php` now only serves `206 Partial Content` for a single byte range and ignores unsupported multi-range requests instead of incorrectly replying with a truncated single-range response. That keeps the endpoint within the HTTP contract for the range patterns it actually implements and avoids malformed `206` responses during browser media probes.

## 2026-05-22T12:19 (offset unknown) — v0.7 build 260 — Historical changes

Version evidence: recording commit `85f5035d8fa2`; deployment date is not inferred.

- Tightened the hidden/background next-track path again after live phone retesting on `v0.7 build 259`. `biblioteca/player.js` now keeps the media element in autoplay mode across track source swaps and preserves the auto-next transition marker until playback has actually advanced into the new track, so browsers that treat background source changes more strictly have a better chance of continuing seamlessly and any remaining failure can still be labeled as part of the next-track handoff instead of a generic interruption.

## 2026-05-22T11:50 (offset unknown) — v0.7 build 259 — Historical changes

Version evidence: recording commit `3ab7e29724aa`; deployment date is not inferred.

- Refined mobile/background playback behavior around automatic track changes. `biblioteca/player.js` now switches to the next track immediately when auto-advance happens while the page is hidden instead of relying on delayed animation timers, which are more likely to be throttled or blocked after the screen turns off. The player also now tags auto-next transitions explicitly so interruption alerts can say the next-track switch failed, and `play/index.php` no longer uses the extra inline `onended` handler on the audio element now that the scripted ended path is the single source of truth.

## 2026-05-22T10:10 (offset unknown) — v0.7 build 259 — Historical changes

Version evidence: recording commit `3ab7e29724aa`; deployment date is not inferred.

- Clarified version labeling around the starter design pack and developer docs. `admin.php` now treats the starter design pack as its own package version for display purposes, showing `1.0` instead of mirroring repository build numbers when older install markers still carry app-style `v0.7 build ...` values, and `biblioteca/release-package.php` now preserves an explicit `display_version` in future starter-pack markers. `docs/MEDIA-HANDLING.md` and `docs/SECURITY-AUDIT.md` now use version-only `v0.7` headers instead of stale build-specific references, keeping build numbering confined to checkpoints and the changelog.

## 2026-05-22T09:47 (offset unknown) — v0.7 build 258 — Historical changes

Version evidence: recording commit `cc1b76c4330f`; deployment date is not inferred.

- Fixed two small playback/admin regressions. `biblioteca/light-build-tasks.php` now degrades cleanly on hosts that disable `shell_exec` or `proc_open`, and `biblioteca/get-playlist-preview.php` now falls back to the last built `play/playlist.json` so the Admin playlist/build view still loads instead of returning a 500 when the lightweight Python preview task is unavailable. `biblioteca/player.js` now checks support and reports errors against the actual streamed delivery file (so optimal-mode tracks no longer falsely report FLAC when MP3 is being served), and it now wires Media Session metadata/actions plus a targeted hidden-page resume path to improve phone lock-screen/background playback resilience.

## 2026-05-20T13:09 (offset unknown) — v0.7 build 257 — Historical changes

Version evidence: recording commit `f97d4e4b928b`; deployment date is not inferred.

- Reframed the root documentation around the real operator audience. `README.md` now keeps the top-level story focused on what bandPromo is, the preferred bootstrap install path, and the supported repository/manual fallback without developer-heavy release workflow detail. Added `docs/DEVELOPMENT.md` as the home for repository workflow, build/package commands, and release-publishing notes, tightened `docs/TODO.md` plus `docs/ROADMAP.md` so they reflect the current bootstrap-first install reality, and corrected the top-level requirement wording so the documented bootstrap requirements now match the actual installer checks (`PHP 8+`, `ZipArchive`, outbound HTTPS download support, and a writable target folder).

## 2026-05-20T12:46 (offset unknown) — v0.7 build 256 — Historical changes

Version evidence: recording commit `ff907c5f885c`; deployment date is not inferred.

- Refined the final thank-you line in `setup.php` so the closing message now lands on its own emphasized line in the setup-complete screen.

## 2026-05-20T12:37 (offset unknown) — v0.7 build 255 — Historical changes

Version evidence: recording commit `35e78b9181e8`; deployment date is not inferred.

- Hardened the install/setup entry points after reviewing post-setup security. `bootstrap.php` now immediately redirects completed installations to `admin.php` instead of exposing the installer again, `biblioteca/setup-init.php` now refuses to run once setup is complete and tags setup-authenticated sessions explicitly, and `biblioteca/complete-setup.php` now requires that active setup session and destroys it after writing the completion marker so operators see the normal login flow afterward.

## 2026-05-20T12:21 (offset unknown) — v0.7 build 254 — Historical changes

Version evidence: recording commit `a57e48bf7853`; deployment date is not inferred.

- Refined the setup-complete copy in `setup.php` so the final screen now reads like a warmer operator handoff. It now congratulates the operator, explains the two clear next choices (`Open site` or `Open Admin panel`), and accurately notes that signing into the player with an admin or developer account shows a gear shortcut back into the Admin panel.

## 2026-05-20T12:14 (offset unknown) — v0.7 build 254 — Historical changes

Version evidence: recording commit `a57e48bf7853`; deployment date is not inferred.

- Tightened the setup wizard's visual signals in `setup.php`. Active step dots and primary actions now use the green success color instead of the earlier warning-like red, red remains reserved for actual errors, and step 3 now hides `Start building` after a successful build while promoting `Finish` as the green primary next action.

## 2026-05-20T11:41 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Polished setup step 3 for first-run operators. `setup.php` now introduces the build phase as "Downloading demo content and building site" with friendlier first-run copy and a `Start building` action, while `biblioteca/build.php` and `biblioteca/release-package.php` now write explicit starter-pack progress lines into the build log for checking, downloading, verifying, extracting, and installing the demo package before the normal site build starts.

## 2026-05-20T11:10 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Refocused the `bootstrap.php` post-install flow after a real test-server pass. The numbered step cards now own the operator journey: install lives in step 1, successful install turns step 1 into a success state, step 2 becomes the promoted setup action, the duplicate setup panel is gone, and latest-package status now appears as one more prerequisite card instead of a visually separate panel.

## 2026-05-20T10:52 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Compressed the `bootstrap.php` installer layout into a shorter, friendlier operator flow. The primary install action is now a green success button, the redundant `Ready when you are` panel is gone, release-package status now lives inside the `Before you install` section, and the success-state `What happens next` steps now sit directly under the welcome confirmation instead of reading like a separate document.

## 2026-05-20T10:40 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Compacted the `bootstrap.php` environment-check wording again after another local UX read. Failed check cards now describe only the missing requirement instead of repeating "ask your hosting provider" on every item, while the provider-help box now includes the exact site/domain and install-folder path the operator can send along with the generated request list.

## 2026-05-20T10:35 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Tightened the blocked-state operator experience in `bootstrap.php` after a local UX pass. The welcome area no longer teases setup before installation has succeeded, the disabled hero action is replaced with a clearer waiting message, release-support detail is tucked behind a secondary disclosure, and failed environment checks now generate an exact ready-to-send request the operator can forward to their hosting provider.

## 2026-05-20T10:28 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Rewrote the operator-facing `bootstrap.php` welcome flow so the installer feels encouraging instead of technical. The page now leads with a top-level install button and motivational copy, turns environment checks into plain-language readiness/help messages for hosting providers, simplifies the "what happens next" explanation into three operator steps, and makes failed checks stop with calmer wording that explains nothing was changed and what kind of help is needed.

## 2026-05-20T10:18 (offset unknown) — v0.7 build 252 — Historical changes

Version evidence: recording commit `181a3144e08d`; deployment date is not inferred.

- Softened the new setup-theme-package language for nontechnical operators. `setup.php` now describes the required media bundle as a starter design pack instead of a package dependency, `biblioteca/build.php` now returns a friendlier setup error if that pack cannot be prepared, and `admin.php` now shows a plain-language Welcome card explaining whether the starter design pack is already installed on the site.

## 2026-05-20T10:03 (offset unknown) — v0.7 build 253 — Historical changes

Version evidence: recording commit `da1d9245c8f9`; deployment date is not inferred.

- Cleared the GitHub Actions Node 20 deprecation warning in the manual release-publish workflow. `.github/workflows/publish-release-package.yml` now uses `actions/checkout@v6`, `actions/setup-python@v6`, and `softprops/action-gh-release@v3`, moving the workflow onto the current Node 24 action runtime without changing the release-publish behavior.

## 2026-05-20T10:02 (offset unknown) — v0.7 build 251 — Historical changes

Version evidence: recording commit `8cf3df9a1893`; deployment date is not inferred.

- Moved the required demo/starter media contract out of `bootstrap.php` and into the setup/build path where it belongs. `scripts/build_release_package.py` now publishes a separate required default-theme asset ZIP alongside the core app ZIP and records it in `release-manifest.json`, while `biblioteca/build.php` now ensures that package is downloaded, checksum-verified, extracted, and recorded before the first build starts. `setup.php` and `docs/INSTALL-UPDATE.md` now reflect that bootstrap installs the app and setup is responsible for the required default-theme assets.

## 2026-05-20T09:34 (offset unknown) — v0.7 build 250 — Historical changes

Version evidence: recording commit `7e82d02bbee2`; deployment date is not inferred.

- Corrected the bootstrap seed-media fix after a second live retest on bandpromo.site: the packaged demo FLACs and `media/icons/bP-icons.zip` were still skipped because the installer preserved the `media/` directory before recursing into its children. `bootstrap.php` now still preserves operator-managed runtime media on updates while descending into preserved media folders that contain packaged seed assets, so fresh installs can actually copy the bundled demo inputs needed for the first successful build.

## 2026-05-20T09:20 (offset unknown) — v0.7 build 249 — Historical changes

Version evidence: recording commit `b987b53b0354`; deployment date is not inferred.

- Fixed the first real bootstrap-install blocker discovered during live testing: the release package already contained the tracked demo FLACs and `media/icons/bP-icons.zip`, but `bootstrap.php` was preserving the entire `media/` tree and therefore skipped those bundled seed assets on fresh installs. The bootstrap copy rules now still preserve operator-managed media on updates while allowing the packaged icon bundle and tracked `bandPromo_*` demo media to be copied into a brand-new install.

## 2026-05-20T00:56 (offset unknown) — v0.7 build 248 — Historical changes

Version evidence: recording commit `8bb2425c89c9`; deployment date is not inferred.

- Added `docs/FIRST-BOOTSTRAP-TEST-CHECKLIST.md` as a narrow real-host smoke-test checklist for the operator installer, linked it from `README.md`, and marked the first tester-checklist task complete in `docs/TODO.md`. The checklist also records the two current blockers to the first full hosted bootstrap trial: no reachable published release manifest yet and no deployed `bootstrap.php` URL yet.

## 2026-05-20T00:43 (offset unknown) — v0.7 build 248 — Historical changes

Version evidence: recording commit `8bb2425c89c9`; deployment date is not inferred.

- Narrowed the remaining v0.7 beta-readiness scope: `docs/TODO.md` now explicitly defers backup/restore flow design and moved-site recovery handling to v0.8 instead of treating them as v0.7 blockers.

## 2026-05-20T00:31 (offset unknown) — v0.7 build 248 — Historical changes

Version evidence: recording commit `8bb2425c89c9`; deployment date is not inferred.

- Added the first operator-facing install/update guidance document as `docs/INSTALL-UPDATE.md`, written for non-technical hosted operators rather than Git/SSH users. `README.md` and `docs/SUPPORT.md` now point to that guide, and `docs/TODO.md` marks the bootstrap-install and future package-updater guidance tasks complete.

## 2026-05-20T00:13 (offset unknown) — v0.7 build 248 — Historical changes

Version evidence: recording commit `8bb2425c89c9`; deployment date is not inferred.

- Finished the operator-first bootstrap install path for the v0.7 reusability gate: `bootstrap.php` now requires the published `release-manifest.json` as the authoritative release source, validates that the manifest exposes both version and package URL, installs the discovered immutable package without a user-editable ZIP field, and no longer falls back to the mutable `main.zip` branch snapshot in the normal operator flow. `README.md` and `docs/TODO.md` now reflect that the bootstrap path is manifest-driven rather than a manual URL entry flow.

## 2026-05-19T01:18 (offset unknown) — v0.7 build 248 — Historical changes

Version evidence: recording commit `8bb2425c89c9`; deployment date is not inferred.

- Reframed the mobile-data/offline playback work as a v0.8 scaling architecture track instead of a late v0.7 implementation bucket: `docs/ROADMAP.md` now treats playback delivery, caching, and installed-PWA reliability as one architecture effort, while `docs/TODO.md` keeps only the definition/audit tasks in the current milestone and explicitly pushes the actual delivery/cache/offline implementation work into v0.8.

## 2026-05-19T01:02 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Wired the next immutable-release slice for the operator installer path: `bootstrap.php` now tries the latest published `release-manifest.json` asset before falling back to a manual ZIP URL, verifies SHA256 when the manifest provides it, `scripts/build_release_package.py` can now emit release-aware manifest fields, and `.github/workflows/publish-release-package.yml` adds an explicit manual publish path for builds that should become immutable GitHub Release assets.

## 2026-05-19T00:48 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Added an explicit distributable-package builder path instead of packaging every build automatically: `scripts/build_release_package.py` now assembles a tracked-file install ZIP plus checksum manifest, and `.github/workflows/build-release-package.yml` exposes the same step as a manual `workflow_dispatch` action. `README.md` documents that install packages are created only on intentional action, and `docs/TODO.md` now marks that manual packaging-path decision complete.

## 2026-05-19T00:34 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Added the first real browser-driven package installer entry point as `bootstrap.php`: it performs host checks, downloads a ZIP package into a temporary work area, extracts and validates the application root, copies tracked files into place while preserving runtime state (`web-config.json`, `.env`, `data/`, `log/`, `media/`), and then hands off to `setup.php`. The README and TODO tracker now document this as an initial bootstrap implementation rather than a completed immutable-release workflow.

## 2026-05-19T00:20 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Aligned the top-level operator-facing docs with the intended install/setup workflow: `README.md` now presents the bootstrap/package flow as the primary operator path, keeps the repository upload path as a manual/developer fallback, and documents seeded demo content plus the admin-first success checklist; `docs/FEATURES.md` now reflects the same setup expectations. `docs/TODO.md` now marks that README/setup alignment task complete.

## 2026-05-19T00:10 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Defined the first-run verification model for the v0.7 reusability gate: reusable installs should ship with seeded demo content by default, treat that content as a practical verification surface, and confirm success primarily through an admin landing with a clear next-step checklist. `docs/TODO.md` now marks that planning task complete.

## 2026-05-19T00:02 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Defined the install-locked paid add-on entitlement model for the v0.7 reusability gate: the roadmap now distinguishes install-locked bandPromo add-ons from audience/member premium access, scopes the first entitlement model to themes and modules, preserves legitimate moved installs when runtime identity survives, and requires a generous local grace period during entitlement-service outages. `docs/TODO.md` now marks that planning task complete.

## 2026-05-18T23:52 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Clarified premium terminology in the roadmap and TODO tracker so two different future models are not conflated: operator-defined `premium access` for audience/member access inside an installation versus install-locked paid add-ons/services sold by bandPromo itself.

## 2026-05-18T23:44 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Closed the install-shell versus release-identity split as a v0.7 planning contract: the roadmap now states exactly which current `site` fields stay install-level, which mixed fields (`site.name`, `site.short_name`, `site.description`, `media.cover`) must split, and how install-shell assets differ from release-scoped presentation. `docs/TODO.md` now marks that schema-boundary task complete.

## 2026-05-18T23:34 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Defined the installation-identity model for the v0.7 reusability gate: the roadmap now distinguishes a stable local `install_id` from stronger runtime-only install secret/key material, preserves identity across normal moves/restores, and makes explicit that this identity is a product/runtime primitive rather than a complete paid-entitlement defense. `docs/TODO.md` now marks that identity-definition task complete.

## 2026-05-18T23:22 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Closed the install/update telemetry-definition cluster for the v0.7 reusability gate: the roadmap now defines the release-observability model, the maintenance-telemetry payload boundary, and the friendly setup/admin consent UX, and `docs/TODO.md` now marks those three planning items complete.

## 2026-05-18T23:11 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Defined the admin-panel updater contract for the v0.7 reusability gate: the roadmap now spells out how update checks, package download/apply, integrity validation, failure handling, preserved runtime state, post-update tasks, and operator-facing messaging should work without exposing Git-centric deployment jargon, and `docs/TODO.md` now marks that definition task complete.

## 2026-05-18T23:01 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Defined the missing package-install contracts for the v0.7 reusability gate: the roadmap now spells out the bootstrap installer contract, ZIP update/preservation contract, and package source/version-check contract, and the TODO now marks those definition tasks complete. The docs also now explicitly treat GitHub `main.zip` branch snapshots as a manual developer fallback rather than the intended operator package source.

## 2026-05-18T22:52 (offset unknown) — v0.7 build 247 — Historical changes

Version evidence: recording commit `88f5e98962a9`; deployment date is not inferred.

- Synced the v0.7 milestone tracker with the shipped setup work: `docs/TODO.md` now marks the license/operator-responsibility acknowledgment flow as implemented and live-verified on `bandpromo.site`, so the remaining reusability work is focused on package installs, update contracts, telemetry policy, and install identity rather than already-completed wizard UX.

## 2026-05-18T22:46 (offset unknown) — v0.7 build 246 — Historical changes

Version evidence: recording commit `8481ef21d351`; deployment date is not inferred.

- Extended the recorded setup acknowledgment with install-location context: `complete-setup.php` now stores the current host plus both the current and configured site URL in `data/operator-acknowledgment.json`, so the installation record is more useful for later recovery, identity, and support checks.

## 2026-05-18T22:28 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Upgraded the first-run acknowledgment flow from a plain note to a recorded setup contract: `setup.php` now uses friendly in-wizard modals instead of raw document links, `setup-init.php` enforces explicit confirmation before setup can proceed, and `complete-setup.php` now writes a local `data/operator-acknowledgment.json` record alongside the normal setup-complete marker.

## 2026-05-18T22:13 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Added the first setup-wizard acknowledgment for operator boundaries: `setup.php` now shows a friendly required confirmation covering the AGPL license and operator responsibilities, with direct links to the shipped license and responsibility documents before the admin account step can continue.

## 2026-05-18T22:01 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Extended the setup-policy planning docs so the future install flow includes a friendly acknowledgment step for the AGPL license and operator responsibilities, with links back to the shipped responsibility and license documents instead of a vague one-line disclaimer.

## 2026-05-18T21:53 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Refined the install/update observability plan with product-identity constraints: planning docs now require a friendly opt-in setup question for maintenance-success reporting, keep the core product independent of telemetry or activation, and reserve a stronger install-secret/entitlement model for any future paid modules or themes so a copied plain UID is not treated as sufficient licensing proof.

## 2026-05-18T21:42 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Extended the pre-implementation install/update policy with observability rules: GitHub release download counts are now documented as the preferred passive adoption signal, while any future install/update webhook is explicitly framed as opt-in maintenance telemetry with minimal payloads and clear privacy boundaries.

## 2026-05-18T21:33 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Refined the pre-implementation install/update policy: `.gitignore` now explicitly serves as the runtime-preservation checklist for future ZIP installs/updates, planning docs now lock GitHub-hosted ZIP releases plus `VERSION`-based update checks as the preferred operator path, and the roadmap/TODO now record backup/restore plus moved-site recovery as first-class future requirements.

## 2026-05-18T21:22 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Locked the installation/update strategy in planning docs before implementation: bandPromo should move toward a one-file bootstrap installer plus ZIP-based release packages for both first installs and future updates, with Git/Plesk/SSH explicitly treated as a developer path rather than the expected operator workflow.

## 2026-05-18T21:08 (offset unknown) — v0.7 build 245 — Historical changes

Version evidence: recording commit `88f29cb86d65`; deployment date is not inferred.

- Refined setup hostname naming for branded installs: the first-install wizard now preserves the intended `bandPromo` casing when deriving a site name from `bandpromo.site`, instead of falling back to generic title-casing as `Bandpromo`.

## 2026-05-18T20:58 (offset unknown) — v0.7 build 244 — Historical changes

Version evidence: recording commit `9b2708a6149f`; deployment date is not inferred.

- Fixed first-install setup prefills for non-technical operators: the setup wizard now treats the shipped demo/template site profile as an unconfigured state and falls back to domain-derived defaults instead of showing placeholder values like `Your Site Name`, `https://example.com`, or the local demo site details on a fresh install.

## 2026-05-16T17:12 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Checkpointed the audio-metadata workflow session as `v0.7 build 243`, syncing the media-handling doc's current-state reference with the required VERSION bump used for the push routine.

## 2026-05-16T17:05 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Refreshed the session-affected docs for a checkpoint: `TODO.md`, `ROADMAP.md`, `MEDIA-HANDLING.md`, and `FEATURES.md` now reflect the shipped Files -> Audio metadata editor, automatic playlist/validation refresh after metadata edits, embedded track-number alignment rules, no-op save suppression, and the remaining gap that real metadata edits still collapse into the coarse build-required model.

## 2026-05-16T16:48 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Fixed the no-op audio metadata save path: opening a track and saving it unchanged no longer triggers a fresh `Full Build` requirement, because the save endpoint now detects unchanged metadata/cover state and skips the master update plus build-required marking.

## 2026-05-16T16:39 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Fixed automatic track-number handling during audio metadata saves: the save path now preserves any existing embedded track tag and, when that tag is blank, automatically writes the current playlist position instead of silently clearing the tag and leaving `missing_track_number` warnings behind.

## 2026-05-16T16:32 (offset unknown) — v0.8.7 build 331 — Historical changes

Version evidence: recording commit `094a9b520270`; deployment date is not inferred.

- Audio metadata saves now trigger an automatic lightweight playlist scan immediately after the master update, so `data/validation/playlist-validation.json` refreshes without waiting for a manual Full Build; delivery publishing can still remain pending when those edits also require regenerated output files.

## 2026-05-16T16:20 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Documented the deferred nondestructive media-naming direction across planning docs: TODO now tracks an operator-facing alias/display-name layer that preserves immutable original filenames as source identity, and the roadmap/media-handling docs now describe that future separation between trustable source anchors and human-facing names.

## 2026-05-16T16:09 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Tightened the audio-file badges and tagging workflow: Files badges now distinguish between build-breaking missing data and softer improvements, the badge order now starts with Cover and includes Description, and the track editor now splits the stored title tag into separate operator-facing Title and Version fields while still saving a combined `Title [Version]` tag to the master file.

## 2026-05-16T15:52 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Playlist reordering now also updates the embedded track number in each audio master where possible, so the saved operator order and the master metadata stay aligned instead of drifting apart until a later manual metadata edit.

## 2026-05-16T15:40 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Polished the audio metadata editor and Files helper copy: the release-date picker icon is now styled for the dark admin theme and moved to the left side of the field, and the Files audio helper now explains the row colors more clearly as Good, Could be improved, or Missing required data that can block the build.

## 2026-05-16T15:28 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Refined the Files audio experience for operators: the helper copy is now shorter, warmer, and focused on safe uploads plus better listener experiences; the audio header now tells operators they can click a track or drop new files to upload; and editable audio rows now open the track editor directly, so the separate edit icon is no longer needed.

## 2026-05-16T13:31 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Updated the Files panel operator copy: the media-panel header now carries the direct upload instruction, and the Files helper text now explains the original-backup, master-packaging, and delivery-file flow in more operator-friendly language while clarifying what the panel shows and why accurate metadata tagging in the track editor matters before publishing.

## 2026-05-16T13:24 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Fixed the media-picker preview lightbox in the admin UI: preview clicks inside the cover picker now open the shared admin lightbox again because the lightbox is initialized lazily after its DOM exists, instead of being constructed too early during page startup.

## 2026-05-16T13:18 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Fixed the track-cover preview after save so the newly selected image stays visible immediately: the save response now carries the updated sidecar cover state and a cache-busted sidecar URL, preventing the modal from repainting with stale cover data or a browser-cached older image.

## 2026-05-16T13:12 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Fixed the track-cover picker path validator so cover selections from Illustrations, Photos, and Theme Assets no longer fail with `Invalid cover path`; the backend now accepts the real media paths emitted by the picker such as `/media/img/original/...`, `/media/photo/original/...`, and `/media/special/...`.

## 2026-05-16T13:05 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Simplified the track-cover chooser in the audio metadata editor: the verbose cover info panel was removed, the adjacent area now shows only compact static track info, and cover actions were moved onto the artwork itself as small corner icons for choose-cover and use-release-cover.

## 2026-05-16T12:55 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Tightened the audio metadata editor for operators: required fields are now ordered as Release name, Release date, Genre, BPM, Key, Artist, and Title; Track # is no longer editable and is shown only as compact playlist information; the modal header now shows human-facing track details instead of source filenames; helper/status copy was simplified to avoid internal system terms; BPM and Key are constrained to 3 characters; and the compact stats row was condensed further for better use of space.

## 2026-05-16T12:35 (offset unknown) — v0.7 build 243 — Historical changes

Version evidence: recording commit `ce502b519ef1`; deployment date is not inferred.

- Reworked the audio master metadata editor so operators see a denser, more actionable layout: Cover now shows the current build cover with a live preview plus a shared-image picker and release-cover fallback, static file info now includes duration/format/bitrate/sample rate/bit depth/filesize, the field order was compacted, `Release date` replaces the old year/date wording and uses an ISO date picker, Track # and BPM now enforce 3-digit input, track descriptions are capped at 300 characters, and the audio file-list badges now patch immediately from saved master metadata after a save instead of waiting for the last build-validation snapshot. The save endpoint also gained runtime-safe length checks for PHP installs without `mbstring`.

## 2026-05-16T11:35 (offset unknown) — v0.7 build 242 — Historical changes

Version evidence: recording commit `5f27dc2c61ca`; deployment date is not inferred.

- Fixed stale-CSRF failures when saving audio master metadata from long-lived admin tabs: the admin UI now refreshes its CSRF token and retries once on the specific `Invalid CSRF token` response, backed by a small authenticated token endpoint so the normal Save Metadata button works again without requiring a page reload.

## 2026-05-16T01:16 (offset unknown) — v0.7 build 242 — Historical changes

Version evidence: recording commit `5f27dc2c61ca`; deployment date is not inferred.

- The operator-facing validation flow now includes actions and file-level health badges: Build summary items link directly to metadata editing, playlist order, or Files as appropriate, Files -> Audio rows now show compact latest-build status badges for Artist, Title, Release, Lyrics, and Cover after the master badge, and admin deep links can focus the relevant playlist row or audio file/modal when opened from those actions.

## 2026-05-16T00:45 (offset unknown) — v0.7 build 242 — Historical changes

Version evidence: recording commit `5f27dc2c61ca`; deployment date is not inferred.

- Locked the next operator-repair direction in planning docs: `docs/TODO.md` now marks the first metadata-editing and master-building policy items as defined, adds follow-up tasks for actionable validation links, a persistent task/notification panel, and selective inline quick-edit, while `docs/ROADMAP.md` and `docs/MEDIA-HANDLING.md` now reflect the decision that validation issues should become auto-resolving operator tasks routed to the correct editor surfaces instead of acting like manual checklist items or full Build-tab forms.

## 2026-05-16T00:12 (offset unknown) — v0.7 build 241 — Historical changes

Version evidence: recording commit `6234bc873e96`; deployment date is not inferred.

- Build now shows an operator-facing validation summary outside the raw log: the admin Build tab renders a dedicated validation card using the locked `Cannot build` / `Fix before publish` / `Recommended fix` / `Can be repaired automatically` labels, grouping unsupported files and per-track metadata fixes into plain-language actions while keeping the raw build log available underneath.

## 2026-05-15T23:58 (offset unknown) — v0.7 build 241 — Historical changes

Version evidence: recording commit `6234bc873e96`; deployment date is not inferred.

- Updated planning docs after the automatic audio-master backfill checkpoint: `docs/TODO.md` now records the legacy master backfill work as complete, and `docs/ROADMAP.md` now reflects the current policy that supported originals should create or backfill masters automatically during normal admin inspection instead of waiting for a separate operator-driven repair step.

## 2026-05-15T23:43 (offset unknown) — v0.7 build 240 — Historical changes

Version evidence: recording commit `a20c50db1d47`; deployment date is not inferred.

- Older libraries now backfill missing audio masters automatically when Files -> Audio inspects them: shared audio-master helper logic was extracted so the media listing can silently seed missing FLAC/MP3 copies, convert legacy WAV originals into FLAC masters on first encounter, and clear most `Master pending` badges without asking operators to run a separate migration step.

## 2026-05-15T23:28 (offset unknown) — v0.7 build 238 — Historical changes

Version evidence: recording commit `380fdc54bf3b`; deployment date is not inferred.

- Theme/special audio now follows the same WAV-to-FLAC policy as track intake: special-target WAV uploads are auto-converted into `/media/special/*.flac` instead of remaining WAV files, special audio uploads no longer incorrectly seed `media/audio/master/`, `index.php` now serves WAV theme audio with the correct MIME type when legacy files still exist, and a new `scripts/backfillWavAudioToFlac.py` action can promote existing special WAV files and legacy WAV masters to FLAC while updating matching config references.

## 2026-05-15T23:12 (offset unknown) — v0.7 build 238 — Historical changes

Version evidence: recording commit `380fdc54bf3b`; deployment date is not inferred.

- Fixed player playback for WAV-backed playlist entries in optimized mode: `biblioteca/player.js` now maps supported source audio endings `.flac` and `.wav` to the generated `.mp3` delivery file when building `variant=optimal` playback URLs, so tracks like the Salsa upload no longer request a missing WAV file from `media/audio/optimal/`.

## 2026-05-15T23:07 (offset unknown) — v0.7 build 238 — Historical changes

Version evidence: recording commit `380fdc54bf3b`; deployment date is not inferred.

- WAV intake now promotes to a canonical FLAC master on upload instead of copying WAV into the master tier: the upload handler converts WAV originals into `media/audio/master/*.flac`, the build/optimizer/audio-detail tools resolve same-stem masters by preference so WAV originals transparently work against FLAC masters, Files -> Audio now shows original/master format badges per row, and deleting an audio original also removes its matching master artifact.

## 2026-05-15T22:47 (offset unknown) — v0.7 build 238 — Historical changes

Version evidence: recording commit `380fdc54bf3b`; deployment date is not inferred.

- WAV is now accepted as a first-class audio source original: the Files -> Audio uploader accepts WAV files, playlist/build validation now treats WAV as supported instead of known-but-skipped, audio optimization converts supported source audio to delivery MP3 from either originals or masters, and the audio details editor button stays limited to formats with editable masters (currently FLAC and MP3).

## 2026-05-15T22:33 (offset unknown) — v0.7 build 238 — Historical changes

Version evidence: recording commit `380fdc54bf3b`; deployment date is not inferred.

- Fixed WAV delivery cleanup in `scripts/optimizeMedia.py`: optimized audio cleanup now derives the kept `.mp3` filenames from any supported source-audio entry in `play/playlist.json`, so successful WAV-to-MP3 conversions are no longer deleted at the end of optimization.

## 2026-05-15T22:31 (offset unknown) — v0.7 build 237 — Historical changes

Version evidence: recording commit `a2bbcfd328d3`; deployment date is not inferred.

- Older installs no longer fail in Files -> Audio when opening track details before any master copies exist: `scripts/audioMasterMetadata.py` now auto-seeds a missing FLAC/MP3 master from the preserved original on first inspect/update, so existing libraries can use the metadata editor without a separate migration step.

## 2026-05-15T22:18 (offset unknown) — v0.7 build 236 — Historical changes

Version evidence: recording commit `094a1eb74e25`; deployment date is not inferred.

- Fixed the live Content -> Playlist preview endpoint on Linux hosts: `scripts/playlistPreview.py` no longer re-wraps `sys.stdout` before importing `makePlaylists.py`, avoiding the closed-stream failure that caused `get-playlist-preview.php` to return 500 after login on deployed servers.

## 2026-05-15T05:58 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Updated the repository agent instructions so an unqualified "checkpoint" request now means a publishable checkpoint by default: agents should summarize the milestone state, validate the touched work, bump `VERSION`, commit, push, and verify sync unless the user explicitly asks for a status-only checkpoint.

## 2026-05-15T05:43 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Fixed a small admin layout regression in the shared media-panel header so the new Content -> Playlist title stays left-aligned while its Demo action remains on the right.

## 2026-05-15T05:34 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Content -> Playlist now uses a live source-audio preview instead of relying only on the last built `play/playlist.json`: the admin playlist editor reloads current source tracks through a lightweight preview endpoint, includes a Demo toggle in the Content tab, and saves the full preview order into `data/playlist-order.json` so bundled demo tracks return to the editor immediately when user uploads are removed without forcing an immediate public playlist rewrite.

## 2026-05-15T05:11 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Bundled demo audio suppression is now consistent across Files browsing, playlist generation, and the admin playlist editor: once real user-uploaded audio exists, `bandPromo_*` placeholder tracks are treated as effectively hidden for the install even if they were not manually hidden one by one, so demo tracks stop leaking into playlist toggles and regenerated playlists.

## 2026-05-15T05:00 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Files panel media counts now show both item count and aggregate size, so headers read summaries like `(2 files, 129.9 MB total)` instead of only a bare count.

## 2026-05-15T04:53 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Audio master metadata editing now includes lyrics: the Python metadata helper exposes and writes lyrics for FLAC (`lyrics` / `unsyncedlyrics`) and MP3 (`USLT`) master files, the save endpoint accepts the field, and the admin track details modal now shows a dedicated lyrics textarea.

## 2026-05-15T04:43 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Fixed the new audio master details modal rendering bug in the admin UI: the overlay was moved out of the Files tab subtree into the shared modal area, so it no longer inherits `display:none` from inactive tab containers and now opens visibly after the metadata request succeeds.

## 2026-05-15T04:34 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Fixed admin route access for unauthenticated browser sessions: `admin.php` now delays loading the auth-enforcing helper until after the login form branch, so the admin panel once again shows its login page instead of returning a raw `Unauthorized` 403 before sign-in.

## 2026-05-15T04:27 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Fixed the audio master metadata endpoint regression that caused `get-audio-master-detail.php` to fail with a 500 error: the JSON task helper in `biblioteca/light-build-tasks.php` now opens child stdin with the correct pipe mode, so PHP can pass metadata payloads into the Python helper instead of failing with a bad file descriptor.

## 2026-05-15T04:18 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Files -> Audio now includes editable audio master metadata: a new track details modal loads metadata from `media/audio/master/`, lets operators update common text tags on FLAC/MP3 master files without touching originals, marks the install as needing a full rebuild after save, and records the change in admin audit logs.

## 2026-05-15T03:39 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- The bundled demo visibility control in Files was compacted into a header action button: the old full-width toggle card was removed, each Files panel now shows a shared `Demo` button to the left of `+ Add files`, and the button stays grey when inactive while still controlling the same cross-panel bundled-demo state.

## 2026-05-15T03:25 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- The build pipeline now begins treating audio masters as the canonical working surface when present: `scripts/makePlaylists.py` and `scripts/optimizeMedia.py` prefer files in `media/audio/master/` over `media/audio/original/` for playlist metadata scans and audio delivery generation, while still falling back to originals for tracks that have not been promoted yet.

## 2026-05-15T03:10 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Hidden bundled demo audio is now excluded from playlist generation and from the admin playlist editor view: `scripts/makePlaylists.py` skips bundled `bandPromo_*` source tracks hidden for the current install and records them in validation output, while `admin.php` filters already-generated playlist rows the same way so placeholder tracks stop resurfacing in Content -> Playlist before the next rebuild.

## 2026-05-15T02:55 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Moved the Files tab `+ Add files` actions out of the sub-tab row and into each media panel header, relocated the bundled-demo toggle into a shared admin-level control above the tab content, and switched the Gallery available-media loader to use the shared filtered media helper so the toggle now affects content-side media browsing as well as Files and pickers.

## 2026-05-15T02:45 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Supported audio uploads now seed a local `media/audio/master/` working copy immediately after landing in `media/audio/original/`, so the platform begins the eager-master intake path without changing current player/build reads yet, and the Files -> Audio help/upload feedback now mentions the prepared master copy.

## 2026-05-15T02:20 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Added an explicit "Show bundled demo assets" toggle to both the Files tab and the shared media picker so admins can reveal hidden `bandPromo_*` placeholder files for troubleshooting without making bundled demo media the default browsing experience again.

## 2026-05-15T02:05 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Media browsing now distinguishes bundled `bandPromo_*` demo assets from user uploads in runtime state, suppresses bundled placeholders by default once a media group contains real user files, and turns delete on bundled demo files into a local hide-for-this-install action so tracked placeholders do not feel like they "come back" after later pulls.

## 2026-05-15T01:35 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Expanded the media-handling docs to lock two operator-model rules: masters should be created or queued as early as possible after upload so admin work can happen against the canonical master instead of the preserved original, and bundled repo placeholder assets must be distinguishable from user uploads and hidden by default in normal media browsing through a runtime visibility/origin flag rather than by treating git-tracked demo files as ordinary user content.

## 2026-05-15T01:05 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Expanded the media-handling docs to distinguish the logical `original` / `master` / `delivery` model from the current on-disk `original` / `optimal` folders, locking that today's `optimal` paths are legacy delivery outputs rather than the future master tier and that broader intake-format support should follow, not precede, that storage/build contract.

## 2026-05-15T00:35 (offset unknown) — v0.7 build 235 — Historical changes

Version evidence: recording commit `ee1d277246f2`; deployment date is not inferred.

- Locked the media-handling docs to use operator-facing validation labels (`Cannot build`, `Fix before publish`, `Recommended fix`, `Can be repaired automatically`) and mapped the current playlist warning codes to those fix-first messages, with `docs/TODO.md` updated so the remaining work is the admin summary implementation rather than more terminology definition.

## 2026-05-14T00:20 (offset unknown) — v0.7 build 234 — Historical changes

Version evidence: recording commit `4d3d408d41d7`; deployment date is not inferred.

- Tightened the compact mobile landscape player spacing so standalone/PWA mode wastes less room at the top edge, using safe-area-aware top padding instead of the earlier extra inset.

## 2026-05-14T00:05 (offset unknown) — v0.7 build 233 — Historical changes

Version evidence: recording commit `0ed7f780c586`; deployment date is not inferred.

- The developer debug modal now fetches and reports the live manifest orientation/display/start_url so remote tests can distinguish installed PWA state from the server-served manifest.

## 2026-05-13T01:35 (offset unknown) — v0.7 build 232 — Historical changes

Version evidence: recording commit `d7cd71f23cc6`; deployment date is not inferred.

- The compact player landscape layout now activates for coarse-pointer/mobile landscape screens up to 1024px wide instead of requiring a max-height of 500px, so standalone PWAs can switch layouts in landscape.

## 2026-05-13T01:20 (offset unknown) — v0.7 build 231 — Historical changes

Version evidence: recording commit `55452b32fb4b`; deployment date is not inferred.

- The developer debug modal now reports viewport, visual viewport, screen size, orientation, and device pixel ratio so standalone/PWA landscape layout thresholds can be verified on remote devices, and the screen/display metrics are grouped together in the debug output.

## 2026-05-13T01:05 (offset unknown) — v0.7 build 229 — Historical changes

Version evidence: recording commit `9c1442ff12b9`; deployment date is not inferred.

- Tracks without lyrics now generate blank lyric fields instead of helper text, the build still flags missing lyrics in validation, and the player cleanly hides the Lyrics tab and falls back to Playlist for tracks that have no displayable lyrics.

## 2026-05-13T00:35 (offset unknown) — v0.7 build 228 — Historical changes

Version evidence: recording commit `1bc1fbdea271`; deployment date is not inferred.

- Added explicit developer/admin access helpers and a developer-only player debug modal with logout, app-cache clearing, safe-rendered live diagnostics, and cache-clear summaries for external mobile/PWA testing.

## 2026-05-12T23:55 (offset unknown) — v0.7 build 227 — Historical changes

Version evidence: recording commit `c83e8faa2e6f`; deployment date is not inferred.

- Player quality precedence now honors the explicit browser-side selection before the server session fallback, preventing stale session quality from forcing original/FLAC playback after choosing Optimized on the login screen.

## 2026-04-30 — v0.7 build 206 — Historical changes

Version evidence: recording commit `a902a6a8989b`; deployment date is not inferred.

### Fixed
- **2026-05-12 — Player now also honors the explicit login quality choice from session storage**
  - Updated `biblioteca/login.js` to persist the user’s chosen login quality in `sessionStorage`.
  - Updated `biblioteca/player.js` to prefer that explicit stored choice before falling back to server-injected preference or cached speed-test heuristics, so selecting optimized more reliably results in optimized playback.

- **2026-05-11 — Player page now attempts fullscreen in mobile wide mode and PWA orientation is no longer portrait-locked**
  - Updated `biblioteca/player.js` so the `/play/` screen, not just the login page, makes a best-effort fullscreen request when a mobile device enters wide landscape mode.
  - Updated `scripts/makePWA.py`, `index.php`, and `play/index.php` so generated manifests are no longer locked to `portrait-primary`, and the manifest URL now carries the tracked app version to help production clients pick up orientation changes.

- **2026-05-11 — Login speed-test label no longer appends a stray `HIGH` suffix**
  - Updated `biblioteca/login.js` so the informational login speed-test text now ends at `Max quality available` instead of rendering a leftover `: HIGH` artifact from the previous copy change.

- **2026-05-11 — Login defaults to optimized mode and can enter fullscreen in mobile wide mode**
  - Updated `index.php` and `biblioteca/login.js` so the login screen defaults to optimized quality, relabels the optimized option to `Optimized (Mobile Friendly)`, and changes the speed-test status text to `Max quality available: HIGH` instead of auto-recommending and auto-selecting high quality.
  - Added a best-effort mobile landscape fullscreen hook in `biblioteca/login.js` so the login page attempts to enter fullscreen when the device is in wide mobile mode and exits that fullscreen state again when leaving it.

- **2026-05-11 — Login assets now use VERSION-based cache busting**
  - Updated `index.php` to load `biblioteca/login.css` and `biblioteca/login.js` with the tracked app version in the query string so production browsers pick up responsive login changes immediately instead of serving stale cached assets.

- **2026-05-11 — Login page now fits small screens in landscape**
  - Updated `biblioteca/login.css` with a compact low-height landscape layout so the login form stays usable on phones in horizontal mode by reducing logo size and vertical spacing, top-aligning the page, and allowing scroll when needed.
  - Tightened the landscape behavior further with a true two-column flow: logo and the rotating “about” link on the left, form on the right, with equal-width columns and an extra-short viewport rule so the logo no longer consumes most of the vertical space on devices like iPhone 12 Pro landscape.
  - Expanded the left column to let the logo use the available vertical space more fully while centering the full form block vertically in the right column for short landscape phone layouts.
  - Fixed the remaining weak effect in landscape by giving the login grid real viewport height, so the larger logo and vertically centered form now have space to take effect instead of collapsing back to content height.
  - Restructured the login markup into explicit left and right columns so the rotating “about” box stays directly under the logo instead of drifting below the full layout when the landscape form column grows taller.
  - Scaled the working landscape layout up for Galaxy S8-class screens by widening the two-column container, enlarging the logo/about block, and increasing form control sizing so the page uses more of the available horizontal and vertical screen estate.
  - Removed the remaining `login-container` inner padding in the short landscape rules so the Galaxy S8-class layout can use the full available width and height without extra inset space.

- **2026-05-11 — Demo support control now uses the compact link button**
  - Updated `play/index.php` to force the player-facing support control onto the link-button path whenever support is enabled and a support URL is available, bypassing the larger Ko-fi floating widget for the current demo phase.

- **2026-05-11 — Player audio seeking now works again in local demo/testing**
  - Updated `biblioteca/player.js` so playback always uses `biblioteca/audio.php` instead of the local direct `/media/audio/...` path that broke seeking during localhost demos.
  - Kept the optimized-image delivery changes in place while routing audio back through the range-aware PHP endpoint until the larger audio-delivery rewrite is done.

- **2026-05-11 — Player now honors the selected audio quality and serves optimized images in the public player**
  - Updated `play/index.php` and `biblioteca/player.js` so the player uses the quality choice saved at login instead of ignoring it and re-deciding solely from the cached speed-test result.
  - Updated `biblioteca/player.js` and `biblioteca/gallery.js` so regular player-facing cover and gallery images are loaded from optimized delivery paths instead of original PNG-heavy sources.

- **2026-05-11 — VERSION workflow actions were updated for the Node 24 runner transition**
  - Updated `.github/workflows/version-bump.yml` from `actions/checkout@v4` to `actions/checkout@v6` and from `actions/setup-python@v5` to `actions/setup-python@v6`.
  - This removes the current deprecation warning about Node 20-based actions and keeps the VERSION validation workflow aligned with GitHub's upcoming Node 24 default.

- **2026-05-11 — VERSION validation workflow now fetches the commit range it compares**
  - Updated `.github/workflows/version-bump.yml` so `actions/checkout` fetches full history before comparing `${{ github.event.before }}` with `${{ github.sha }}`.
  - The workflow now also uses an explicit `if git diff --quiet ...; then ... fi` check so a valid `VERSION` change no longer leaks `git diff` exit code `1` into the job result.
  - This prevents false CI failures on pushes where `VERSION` was bumped correctly but the default shallow checkout did not contain the `before` commit object or the diff check returned the expected "files changed" status.

### Added
- **2026-05-09 — Admin panel now includes an operator-facing welcome page**
  - Added a new Welcome tab to `admin.php` with operator-focused overview copy about the platform's purpose, strategic value, and safety boundaries.
  - Made the Welcome tab the default admin landing page so operators arrive in the product vision before drilling into analytics or configuration tasks.

- **2026-05-09 — Support settings are now config-driven instead of Ko-fi-hardcoded**
  - Added a new `support` config branch plus a `Config -> Support` admin form for operator-owned support links and the optional Ko-fi floating widget.
  - Replaced the hardcoded Ko-fi widget in `play/index.php` with config-driven rendering so the player now uses saved support settings instead of embedded values.
  - Added support defaults to the config loader and template, while keeping new installs disabled by default and preserving the current demo behavior through `web-config.json`.

### Documentation
- **2026-05-09 — Future support-provider API work was recorded in planning docs**
  - Updated `docs/ROADMAP.md` to state that any later Ko-fi/Patreon/Stripe/PayPal/Vipps-style API use should sit behind an optional, operator-owned integration layer rather than turning bandPromo into the payment flow.
  - Updated `docs/TODO.md` so the anonymous/registered/premium access discussion explicitly includes deciding whether later provider APIs need a reusable integration layer.

- **2026-05-04 — Operator responsibility document was written instead of remaining a placeholder**
  - Replaced the stub content in `docs/OPERATOR-RESPONSIBILITY.md` with a real operator-boundary document.
  - Clarified responsibility split for content rights, hosting, security, privacy, integrations, media publication decisions, moderation, and support boundaries.

- **2026-05-03 — Roadmap no longer tracks transient build numbers**
  - Removed the `Current version: v0.7 build ...` header from `docs/ROADMAP.md` so the roadmap stays focused on product direction and milestones rather than repository build count.

- **2026-05-03 — Roadmap/TODO cache language and gate taxonomy were aligned**
  - Updated `docs/TODO.md` so the completion-rule guidance now matches the current practice of keeping completed policy items in place when they clarify ordering and dependencies.
  - Replaced the old `cache-busting` wording in TODO/ROADMAP with the actual product goal: aggressive safe caching, low needless re-downloads, reliable update propagation, and offline-capable mobile behavior.
  - Updated `docs/ROADMAP.md` so media repair/editing tools are framed under beta-operator/media-handling readiness rather than under the User Friendliness gate.

- **2026-05-03 — TODO planning order is now explicitly policy-first**
  - Updated `docs/TODO.md` to require definition work, real-world cases, and scope boundaries before implementation tasks.
  - Updated `docs/AGENTS.md` so future planning/doc cleanups keep sections grouped by meaning instead of turning into mixed bags of decision work and coding work.

- **2026-05-03 — Media handling TODO was reordered into policy-first work**
  - Updated `docs/TODO.md` so the Media handling section now separates policy already locked in docs, policy still to define, and implementation follow-up.
  - Marked the media-policy items already documented in `docs/MEDIA-HANDLING.md` as complete instead of leaving them as open thought work.
  - Moved the stray `web-config` branch audit item back to Admin UX, where it reflects config/editor structure rather than media policy.

- **2026-05-03 — Media handling section was broadened beyond the old gallery-deferred framing**
  - Updated `docs/TODO.md` to rename `Media handling (deferred from v0.7 gallery work)` to `Media handling`, since the section now covers the full source-media, packaging, validation, repair, and file-management model.
  - Moved the first file-manager metadata-tool and master-building-tool definition items out of `Beta operator readiness` and into `Media handling`, where they match the actual work.

- **2026-05-03 — TODO gate headers now include scope guidance**
  - Updated `docs/TODO.md` with short scope notes under each gate/section header so future tasks can be filed by meaning instead of implementation history.
  - Added explicit classification guidance for Stability, Trust, Reusability, User Friendliness, Admin UX, Media handling, and Beta operator readiness.

- **2026-05-03 — Checked TODO items were also reclassified to match gate intent**
  - Updated `docs/TODO.md` so completed items are grouped by meaning, not by the section they happened to be implemented under.
  - Moved metadata-warning visibility into Media handling, localhost setup verification into Reusability, and rewrote the quiz-removal item so it reflects Stability rather than module planning.
  - Narrowed the checked asset-scope item in Reusability to install/release/track personalization concerns instead of broader media-role wording.

- **2026-05-03 — Reusability gate was narrowed to deployment reuse and personalization**
  - Updated `docs/TODO.md` so Reusability now focuses on reusable deployment/setup, first-run verification, and install-level theming/personalization concerns.
  - Moved source-media policy, tier definitions, build regeneration rules, and metadata-validation behavior out of Reusability and into Media handling.
  - Updated `docs/ROADMAP.md` so the Reusability gate is defined around reusable installs and branded deployments rather than operator media-repair policy.

- **2026-05-03 — Admin UX dependency on media-handling policy is now explicit in TODO**
  - Updated `docs/TODO.md` so the remaining metatag-repair Admin UX task is clearly marked as dependent on the media-handling validation policy being locked first.

- **2026-05-03 — Media validation TODO items moved from Stability to Media handling**
  - Updated `docs/TODO.md` so metadata warning prominence, validation severity policy, and operator-facing validation language are tracked under Media handling instead of Stability.
  - This keeps Stability focused on delivery/runtime sturdiness while Media handling covers how administrators diagnose and repair weak source packages.

- **2026-05-03 — VERSION bumping is now local-first instead of a post-push bot commit**
  - Added `scripts/bump_version.py` so the tracked build number can be incremented locally before pushing to `main`.
  - Updated `.github/workflows/version-bump.yml` to validate the `VERSION` file on push instead of creating a second remote-only commit.
  - Updated `README.md` and `docs/AGENTS.md` to document the new local-first versioning workflow.

- **2026-05-03 — Agent guidance now requires session environment preflight**
  - Updated `docs/AGENTS.md` to require an environment check at the start of each session, covering OS, shell, workspace context, available tasks, and relevant runtimes.
  - Added explicit guidance to prefer PowerShell-native commands and repo tasks in Windows sessions instead of probing Bash/Linux commands first.

- **2026-05-03 — Trust policy now defines how playback and session events should be interpreted**
  - Added a canonical v0.7 playback/session analytics policy to `docs/ROADMAP.md`, covering `play_start`, `track_started`, `track_resumed`, `track_exited`, and `session_end` semantics.
  - Locked the current rule that only progress-bearing `track_exited` and active-track `session_end` entries contribute listening-time/completion metrics, while null `session_end` records remain session-boundary only.
  - Documented that `inactive_start` and `session_timeout` remain future events until explicit idle-detection rules are implemented.

- **2026-05-03 — Share-metadata fallback cleanup moved out of the v0.7 Trust gate**
  - Updated `docs/TODO.md` so hardcoded player/share fallback metadata is no longer tracked as a current Trust blocker.
  - Updated `docs/ROADMAP.md` to treat that cleanup as part of the later anonymous/public-access release track, where share metadata becomes externally user-facing.

### Fixed
- **2026-05-03 — Local uploads and scanner artifact folders are ignored correctly**
  - Updated `.gitignore` so arbitrary user-uploaded files under `media/special/` stay local by default, while bundled `bandPromo_*` placeholder assets remain tracked.
  - Added ignore rules for `_avg_` antivirus/scanner artifact folders so they cannot appear as accidental repo changes.

- **2026-05-03 — Analytics parser now understands current `session_end` and `track_exited` behavior**
  - Updated `biblioteca/analytics.php` so listening-time metrics use actual progress events instead of the old `track_started.duration` assumption, which no longer matches recent logs.
  - Session summaries now close on `session_end`, preventing long idle gaps from being merged into the previous play session.
  - Dashboard/trend/completion stats now count meaningful `session_end` track progress alongside normalized `track_exited` events.

- **2026-05-03 — Analytics sessions now split after 15 minutes without playback**
  - Updated `biblioteca/player.js` so analytics sessions follow actual playback starts, not just the play button, which also fixes missed session starts from playlist taps or resumed playback after interruptions.
  - Added a 15-minute no-playback timer that logs `session_end` for analytics only, without logging the user out.
  - A later resume now opens a fresh analytics session with a new `play_start`, matching the documented Trust policy.
  - Added a dev-only browser override for the inactivity threshold so the real timeout path can be exercised in seconds during local verification without changing the production default.

- **2026-05-03 — Short analytics windows no longer render as `0 hours` in admin**
  - Updated the Analytics dashboard and Quality stat cards so short listening totals render as `m:ss` instead of rounding down to `0 hours`.
  - This keeps quick trust-verification windows readable while still switching to hour-based display for longer totals.

### Added
- **2026-05-02 — Documentation tab now separates operator docs from developer docs**
  - Added a first-class `developer` user role so documentation visibility can follow an actual role instead of a hardcoded file list shown to everyone.
  - Documentation tab now defaults operators to operator-safe docs only, while developers get a developer-docs view with the ability to switch between developer, operator, and combined documentation scopes.
  - Moved developer-only docs such as `AGENTS.md`, `TODO.md`, `ROADMAP.md`, and `SECURITY-AUDIT.md` out of the default operator documentation surface.

- **2026-05-02 — Admin Documentation tab added for tracked project docs**
  - Added a new primary `Documentation` tab in the admin panel with a two-panel browser: available docs on the left and rendered content on the right.
  - `README.md` now opens by default, and tracked markdown files from `docs/` can be opened directly from the admin UI.
  - Added safe markdown rendering for the current documentation set, including headings, lists, checklists, code blocks, and internal links between docs.

- **2026-05-02 — Audit status badges added for quicker scanning**
  - Styled the Audit tab status column with semantic badges so successful, failed, denied, and neutral admin events can be scanned visually without reading the whole row.

- **2026-05-02 — Admin audit trail now captures failed login attempts and build outcomes**
  - Added explicit `admin_login_failed` audit records for missing credentials, invalid credentials, and rejected non-admin login attempts.
  - Added one-time build completion/failure audit records keyed to each build run so long-running jobs now leave a clear finished or failed trace, not just a start event.
  - Improved the Audit tab detail column so common admin actions render as readable summaries instead of raw JSON blobs.

- **2026-05-02 — Dedicated admin audit log added for multi-admin tracing**
  - Added `biblioteca/admin-audit.php` so management actions are logged separately from listener/playback activity under a dedicated admin-audit log path.
  - Added a new `Audit` admin tab in `admin.php` with date, action, and actor filters for browsing recent management events.
  - Wired the current admin mutation surface into the separate audit log, including login/logout, user management, page/gallery/playlist/config saves, media upload/delete actions, and build starts.

- **2026-05-02 — Admin Pages editor now exposes Bio and FAQ through one shared tool**
  - Replaced the Content -> `Bio` admin tab with a `Pages` editor that now exposes both `data/bio.html` and `data/faq.html` through one allowlisted editing surface.
  - Updated `admin.php` and `biblioteca/admin.js` so both pages use the same rich-text/source editor workflow, local optimized-image picker, and per-page save handling.
  - Added `biblioteca/save-page.php` so editable HTML documents now save through a shared sanitized endpoint instead of a Bio-only path.

### Fixed
- **2026-05-02 — Player logo now reads the runtime theme config instead of falling back to defaults**
  - Fixed `play/index.php` so playlist JSON no longer overwrites the global runtime config array loaded by `config-loader.php`.
  - This restores `get_config(...)` reads later in the player page, including the visible `content-logo`, so the player now follows the configured install logo instead of silently falling back to `bandPromo_logo.png`.
  - The login page was already reading the correct logo; the bug was isolated to the authenticated player page variable collision.

- **2026-05-02 — Public player and login now use the current install logo reliably**
  - Updated `play/index.php` and `index.php` so the visible shell/logo uses `install.brand.logo` instead of the release-brand alias.
  - This avoids migrated installs showing a stale release-level logo override after the operator updates the current theme/logo in admin.
  - Kept release-level brand fields available for future scoped planning, while the current single-site shell now follows the install-level logo consistently.

- **2026-05-02 — Admin JS parse error no longer breaks Users modals after Pages editor changes**
  - Repaired a corrupted handoff between the shared Pages editor logic and the Gallery editor block in `biblioteca/admin.js`.
  - This removes the frontend syntax error that prevented later admin helpers such as `openUserModal()` from being defined at runtime.
  - Verified on localhost that the Users tab loads and the `Add User` modal opens again.

- **2026-05-02 — Change-password modal now saves the edited password correctly**
  - Fixed `biblioteca/admin.js` so the user modal posts `edit_password` in password-change mode instead of always posting `new_password`.
  - Removed the hardcoded white readonly username field style in the change-password modal and replaced it with the normal admin dark-theme readonly styling.
  - This restores end-to-end password changes for existing users through the admin UI.

- **2026-05-01 — Dev server start/stop scripts and session workflow**
  - Added `scripts/start-dev-server.ps1` and `scripts/stop-dev-server.ps1` so the local PHP dev server uses a single repo-local start/stop path.
  - Added a workspace `Stop bandPromo webserver` task alongside the existing auto-start task.
  - Added a workspace `Restart bandPromo webserver` task for a clean stop/start cycle on port 8000.
  - Disabled terminal persistent sessions in the workspace so the dev-server terminal is not restored across VS Code restarts.

- **2026-04-30 — Google Drive Git protection script**
  - Added `scripts/protect-google-drive-git.ps1` to relocate `.git` outside the Google Drive-synced worktree.
  - The script also removes `desktop.ini` files from both the worktree and the relocated Git metadata directory.
  - This closes the gap that `.gitignore` cannot cover: Google Drive writing directly into `.git/refs`, `.git/logs`, and `.git/objects`.

### Documentation
- **2026-05-02 — README, features, and notices refreshed for current admin docs/pages state**
  - Updated `README.md` to include `faq.template.html` in the tracked first-time setup templates.
  - Updated `docs/FEATURES.md` so the feature list reflects the current Pages editor, audit trail, and documentation browser instead of the older Bio-only WYSIWYG wording.
  - Updated `docs/THIRD-PARTY-NOTICES.md` so TinyMCE and HTML Purifier descriptions match the current Pages editor and `save-page.php` sanitization path.

- **2026-05-02 — Example v0.8 page document added to roadmap planning**
  - Added an illustrative first JSON page document to `ROADMAP.md` so the static-page redesign is anchored to a concrete schema shape rather than only prose.
  - Included representative block types such as heading, paragraph, image, quote, list, divider, and callout, plus semantic image presets.
  - Documented the rule that the first real schema must be able to carry typical `bio` and `faq` content without falling back to raw HTML authoring.

- **2026-05-02 — v0.8 static page schema direction documented**
  - Expanded `ROADMAP.md` with a concrete `v0.8` static-page content model: JSON block documents as the source of truth, rendered HTML for delivery, semantic image presets, and a legacy HTML migration window.
  - Replaced the broad page-model placeholders in `TODO.md` with actionable planning tasks for schema shape, image presentation presets, renderer rules, migration, and editor replacement.
  - Kept this explicitly in post-`v0.7` planning so the platform can finish `v0.7` before taking on the page-model redesign.

- **2026-05-02 — Structured page-content redesign moved into v0.8 planning**
  - Updated `ROADMAP.md` so core/v0.7 language no longer locks static pages to a long-term WYSIWYG HTML model; the current requirement is usable operator-facing page editing.
  - Added explicit `v0.8` planning scope for structured static-page content: block JSON as the authoring source with rendered HTML delivery.
  - Updated `TODO.md` so the page-editor replacement and JSON page model are tracked as post-`v0.7` planning work instead of pressure on the `v0.7` finish line.

- **2026-05-02 — TODO post-v0.7 planning structure clarified**
  - Renamed the stale Admin UX heading in `TODO.md` from a planned proposal to a follow-up section, reflecting that most of that work has already shipped.
  - Replaced `Next after v0.7` with a clearer `Post-v0.7 planning` block and nested the PWA/offline items under it so they no longer read like hidden `v0.7` exit gates.
  - Used the cleanup pass to keep the TODO aligned with recent admin and documentation work rather than leaving completed wording behind.

- **2026-05-02 — TODO clarified around Admin UX forms vs media-handling metadata work**
  - Updated `TODO.md` so the Admin UX section now reflects the current shipped direction: operator-facing forms for supported config instead of a planned raw JSON return path.
  - Clarified that future scoped config structure remains internal and should not be surfaced to operators as raw JSON editing work.
  - Reworded the open metatag item so it is clearly the admin/editor surface for broader media-handling work, rather than a separate policy track.

- **2026-05-02 — Third-party notices inventory added**
  - Added `docs/THIRD-PARTY-NOTICES.md` to document the currently verified third-party libraries, build tools, hosted scripts, and external service endpoints used by bandPromo.
  - Updated `README.md` to link the new notices document from the main documentation and license sections.
  - Recorded current verified components including Pillow, Mutagen, Chart.js, FFmpeg, the Ko-fi widget, and the Cloudflare speed-test endpoint, while keeping future editor/sanitizer candidates out of the live inventory until actually adopted.

- **2026-05-02 — Current single-brand model vs future scoped model clarified**
  - Updated `MEDIA-HANDLING.md` to distinguish the current exposed operator model (`one branded site`) from the future internal scoped model (`brand`, `theme`, `social`, then install/release inheritance later).
  - Moved logo/poster planning language under clearer `brand` terminology so the docs no longer blur identity assets together with theme or social concerns.
  - Updated `TODO.md` to record that the future identity-asset rule is now locked while keeping multi-release concepts out of the current admin UI.

- **2026-05-02 — Future identity wording normalized to poster/share image**
  - Updated `MEDIA-HANDLING.md` so future release-identity planning now consistently refers to the social poster asset as `poster / share image` instead of only `share image`.
  - Kept this wording change internal to planning/docs so the current admin UI can stay simple and single-release for operators.

- **2026-05-02 — Future identity asset rules clarified for multi-release planning**
  - Updated `MEDIA-HANDLING.md` so the future model now treats the site-level logo and poster/share image as mandatory fallback identity assets.
  - Clarified that releases may override both logo and poster/share image in the future multi-release model, while current admins should still see only the simple single-release mental model.
  - Updated `ROADMAP.md` and `TODO.md` so the planning work now reflects mandatory install fallbacks plus optional release-specific identity overrides.

- **2026-05-01 — PWA/service-worker audit added to planning work**
  - Updated `TODO.md` so offline/PWA work now explicitly includes a service-worker audit, cache-busting review, and installed-phone success criteria.
  - Expanded `MEDIA-HANDLING.md` to state that the service worker is part of the playback architecture and must be audited for stale-cache risk, update behavior, and real user value.
  - Updated `ROADMAP.md` so the installed PWA experience is now treated as core product infrastructure rather than a one-time install feature.

- **2026-05-01 — Offline audio planning reframed as delivery architecture work**
  - Updated `TODO.md` so offline playback is no longer framed as a pure caching task; it now starts with replacing PHP-streamed audio delivery with a cacheable protected delivery model.
  - Expanded `MEDIA-HANDLING.md` with an explicit offline-playback architecture section covering the current PHP-streaming tension, the required sequencing, and the preferred long-term model.
  - Updated `ROADMAP.md` so scalable playback and offline-capable playback now point to the same architectural direction: PHP authorization with non-PHP byte delivery.

- **2026-05-01 — Scoped config migration contract added to planning docs**
  - Expanded `MEDIA-HANDLING.md` with a staged migration plan from the current `site` / `social` / `media` fields to the future scoped schema.
  - Documented compatibility-read priority, dual-write transition rules, and the first safe migration targets for runtime and admin work.
  - Updated `TODO.md` and `ROADMAP.md` so the next implementation steps now explicitly call for compatibility reads before any schema-first UI or legacy cleanup.

- **2026-05-01 — Future schema naming direction added to planning docs**
  - Expanded `MEDIA-HANDLING.md` with proposed scoped schema blocks for install shell defaults, release identity/presentation, and track presentation exceptions.
  - Added a compatibility bridge from today's `site`/`social`/`media` field names into the future scoped schema.
  - Updated `TODO.md` and `ROADMAP.md` so the next planning step now includes migration rules from the current single-release config into the future multi-release schema.

- **2026-05-01 — Current config field-scope map added to planning docs**
  - Expanded `MEDIA-HANDLING.md` with a concrete transition map from today's `site`, `social`, and `media` fields into install-level defaults, release-level overrides, and track-level exceptions.
  - Updated `TODO.md` to mark the role/inheritance/field-scope planning decisions as documented and to add follow-up tasks for splitting mixed install-vs-release identity fields in the future schema.
  - Updated `ROADMAP.md` to state explicitly that the single-release `web-config` shape must be split deliberately before multi-release support lands.

- **2026-05-01 — Theme inheritance model added to planning docs**
  - Expanded `MEDIA-HANDLING.md` with an explicit inheritance model: install defaults, release overrides, and track-specific exceptions.
  - Updated `ROADMAP.md` and `TODO.md` so multi-release planning now treats inheritance rules as part of the platform architecture, not an implementation detail.

- **2026-05-01 — Media role and scope model added to planning docs**
  - Expanded `MEDIA-HANDLING.md` with an explicit media-role model covering theme assets, release covers, track covers, gallery media, and page illustrations.
  - Added scope language for install-wide, release-scoped, track-scoped, and page/module-scoped assets to support the future multi-release model.
  - Updated `ROADMAP.md` and `TODO.md` so multi-release planning now treats media-role clarity as platform groundwork rather than incidental terminology cleanup.

- **2026-05-01 — Build action matrix added to media-handling docs**
  - Added a concrete task-level orchestration model to `MEDIA-HANDLING.md` covering playlist scan, audio delivery, image delivery, social assets, and manifest generation.
  - Added an admin action matrix describing which tasks should auto-run, which should queue as heavy work, and when the operator should not be bothered with a build message.
  - Added a planning note in `TODO.md` to rename Files -> `System` to Files -> `Theme` if that panel continues to represent install-specific branding assets.

- **2026-05-01 — Build-pipeline refactor work added to planning docs**
  - Updated `ROADMAP.md` to state that the current `full` vs `optimize` split is too coarse for the `original` / `master` / `delivery` media strategy.
  - Updated `TODO.md` with concrete planning tasks for task-level build requirements, source-aware optimization, and clearer admin build wording.

- **2026-04-30 — Media tier strategy added to planning docs**
  - Updated `ROADMAP.md` to define the `original` / `master` / `delivery` media model as part of the product direction.
  - Updated `TODO.md` so v0.7 exit work now explicitly covers weak-source scenarios, master-building rules, and real delivery-target definitions.
  - Clarified that FEATURES/README should only advertise this workflow once the admin/build implementation is genuinely ready.

- **2026-04-30 — `METADATA.md` renamed to `MEDIA-HANDLING.md`**
  - Reframed the document from a narrow metadata contract into a broader media-handling policy.
  - Added the `original` / `master` / `delivery` tier model, realistic intake scenarios, and clearer language around what bandPromo can improve.
  - Updated internal documentation links in `README.md`, `TODO.md`, and `.github/copilot-instructions.md`.

- **2026-04-30 — Media handling policy expanded with intake matrix**
  - Added a concrete intake policy matrix to `MEDIA-HANDLING.md` covering accepted scenarios, autofixes, publish blockers, master targets, and delivery targets.
  - Defined a four-level validation severity model: hard blockers, publish blockers, warnings, and autofixable issues.
  - Reframed `optimal` as explicit delivery targets tied to actual UI and listening contexts.

- **2026-04-30 — Updated AGENTS.md with desktop.ini guidance**
  - Expanded documentation on desktop.ini files (Windows + Google Drive artifacts).
  - Noted that they corrupt `.git/refs/` if accidentally committed and require cleanup if they appear in remote refs.
  - Added desktop.ini issues to Common Pitfalls section.

### Changed
- **2026-04-30 — `content` merged into `social`; dead `build` branch removed**
  - Moved `keywords` and `categories` into the `social` branch so sharing, SEO, and manifest-facing fields live together.
  - Updated the Sharing tab and save endpoint so these fields are editable in the same branch-scoped UI as the other social metadata.
  - Removed the unused `build` branch from the current config, template config, and config-loader defaults because `speedtest_threshold_mbps` was no longer read anywhere.

- **2026-04-30 — Admin: branch-scoped Config -> Basics editor**
  - Changed `Config -> Basics` to edit only the `site` branch in `web-config.json`, matching the branch-scoped `Theme` and `Sharing` pattern.
  - Kept the existing raw-config save path under the hood so basics changes still use the normal validation and build-required flow.

- **2026-04-30 — Admin: dedicated Config -> Theme tab**
  - Added a new `Config -> Theme` sub-tab that edits only the `media` branch in `web-config.json`.
  - Introduced a smaller presentation-focused editor for logo, cover, and background paths instead of exposing the whole config in that tab.
  - Reused the existing raw-config save endpoint so theme changes still trigger the normal build-required flow.

- **2026-04-30 — Admin: new Content primary tab**
  - Added a dedicated "📄 Content" primary tab between Files and Config in the admin panel.
  - Moved Playlist, Gallery, and Bio management out of Config into Content sub-tabs (`?tab=content&cntab=playlist|gallery|bio`).
  - Config tab now contains only Basics and Sharing sub-tabs, reducing clutter.
  - Content tab uses its own URL parameter `cntab` to avoid collision with Config's `ctab`.

### Fixed
- **2026-05-02 — Bio editor now uses local rich text editing with server-side sanitization**
  - Added a self-hosted TinyMCE Community 8.5.0 integration for `admin.php` and `biblioteca/admin.js` so the Bio editor now offers rich text tools with a source-mode fallback instead of only raw HTML editing.
  - Added `biblioteca/list-page-images.php` so page content images can be selected from optimized local illustrations and photos rather than from original uploads.
  - Updated `biblioteca/save-bio.php` to sanitize saved HTML with HTML Purifier 4.19.0 and additional local URL rules, so unsafe markup and disallowed external image sources are stripped before `data/bio.html` is written.
  - Updated `docs/THIRD-PARTY-NOTICES.md` so TinyMCE Community and HTML Purifier are now listed as active vendored dependencies with their versions, licenses, and integration roles.

- **2026-05-02 — Internal runtime reads now use clearer brand-asset aliases**
  - Added compatibility read aliases in `biblioteca/config-loader.php` for install/release logo and poster assets so future schema work can refer to brand identity assets more clearly without breaking current config files.
  - Updated shared runtime consumers such as `share-tools.php`, `index.php`, `play/index.php`, and the Sharing admin bootstrap in `admin.php` to read logo/poster assets through the new brand aliases while keeping current behavior unchanged.

- **2026-05-02 — Optional theme assets can now be cleared intentionally in admin**
  - Added explicit `Clear` actions for background image, background video, welcome audio, and logged-in audio in `admin.php`.
  - Updated `biblioteca/admin.js` so clearing those picker-backed fields blanks the stored value safely instead of requiring manual workarounds.

- **2026-05-02 — Optional login-page media can now be intentionally disabled**
  - Added a non-empty config getter in `biblioteca/config-loader.php` so optional media fields can treat blank strings as "disabled" instead of as real asset URLs.
  - Updated `index.php` so empty background video/image and welcome/logged-in audio settings no longer emit empty media sources, the public login page no longer tries to play a missing welcome sound, and authenticated redirects no longer wait on a missing logged-in sound.
  - Updated `biblioteca/login.js` so the public page now handles "no background selected" cleanly by clearing the background instead of trying to render `url('')`.

- **2026-05-02 — Theme and sharing asset selection now use media pickers instead of raw paths**
  - Replaced the Theme and Sharing asset path inputs in `admin.php` with operator-facing selectors that show the chosen file name while keeping the internal media path hidden.
  - Added a reusable media picker modal in `biblioteca/admin.js` that reuses the existing uploaded media library by type, supports previewing files, and can jump straight into the upload flow when the needed file is not there yet.
  - Added picker styling in `biblioteca/admin.css` so asset selection stays consistent with the rest of the admin UI.

- **2026-05-02 — Basics and Theme config are now operator-facing forms instead of raw JSON editors**
  - Replaced the raw JSON textareas in `admin.php` for Config -> Basics and Config -> Theme with labeled form fields for the supported site and media settings.
  - Updated `biblioteca/admin.js` so those forms merge only the supported fields back into the full runtime config before saving, preserving unknown config keys instead of dropping them.
  - Added matching form layout and textarea styling in `biblioteca/admin.css` so the new admin UI stays consistent with the existing Sharing form.

- **2026-05-02 — Raw runtime config loading centralized for admin config editors**
  - Added `bandpromo_load_runtime_config_raw()` to `biblioteca/config-loader.php` so pages that need the exact stored config payload can load it through one shared helper instead of open-coding JSON reads.
  - Updated the Config -> Basics and Config -> Theme editors in `admin.php` to use that helper, removing the last ad-hoc `web-config.json` decodes from the live admin page while preserving current editor/save behavior.

- **2026-05-02 — Remaining page-level legacy config reads moved onto scoped getters**
  - Updated `play/index.php` so default OG/share metadata now resolves through the shared scoped config getters instead of reading `site` and `social` fields directly from decoded JSON.
  - Updated `admin.php` so the page-level site title and configured site URL now use compatibility-aware scoped getters instead of direct legacy `web-config.json` reads.

- **2026-05-01 — Local dev gallery no longer waits on PHP audio streaming**
  - Updated `play/index.php` to preload gallery items into the authenticated player page and expose a local-dev flag for the frontend.
  - Updated `biblioteca/gallery.js` to render from the preloaded gallery data first, avoiding an extra PHP gallery request when the Gallery tab opens on localhost.
  - Updated `biblioteca/player.js` so localhost playback uses direct static audio URLs instead of the PHP streaming endpoint, reducing single-thread dev-server contention while music is playing.

- **2026-05-01 — Admin copy kept the scoped migration internal**
  - Updated Config help text and card notes in `admin.php` to describe Basics and Theme in operator language instead of exposing raw branch names.
  - Changed the repair warning so missing internal config sections no longer surface scoped-schema names like `install` or `release` to admins.
  - Updated the Sharing tab preview seed values in `admin.php` to read through compatibility-aware scoped getters while keeping the UI itself single-release and non-technical.

- **2026-05-01 — Fresh config seeding now includes scoped schema values**
  - Expanded `biblioteca/templates/web-config.template.json` so fresh installs seed both the legacy branches and the new scoped `install.*` / `release.*` blocks.
  - Updated `biblioteca/setup-init.php` and the Admin config repair path in `admin.php` to sync legacy values into the scoped fields after template merges, preventing template placeholder drift in migrated configs.
  - Updated the older setup save endpoint in `biblioteca/save-config.php` to keep scoped fields synchronized across the seeded config, not only the edited `site` branch.

- **2026-05-01 — Setup/bootstrap paths now honor scoped config migration**
  - Updated `setup.php` to prefill setup values through the shared scoped-config resolver instead of reading only the legacy `site` branch.
  - Updated `biblioteca/setup-state.php` so setup-complete detection accepts the scoped release-title field during the migration window.
  - Updated the older `biblioteca/save-config.php` endpoint to mirror legacy site writes into the future scoped schema using the shared sync helper.

- **2026-05-01 — Dual-write config saves and first scoped runtime reads**
  - Updated `biblioteca/save-config-raw.php` and `biblioteca/save-social.php` so branch-scoped admin saves now mirror the first safe transitional fields into the future scoped config structure while preserving the current legacy fields.
  - Added shared scoped-field sync helpers in `biblioteca/config-loader.php` so the save endpoints use one mapping for legacy-to-scoped normalization.
  - Switched selected runtime consumers in `index.php` and `play/index.php` to read the scoped keys directly for release identity, release theme assets, install theme assets, and the release share image.

- **2026-05-01 — Scoped config compatibility reads in runtime helpers**
  - Added alias-aware config resolution in `biblioteca/config-loader.php` so future scoped keys such as `release.theme.cover` and `install.theme.logo` can fall back to the current single-release `web-config.json` fields.
  - Updated `biblioteca/share-tools.php` to read title, description, share image, author, and social fields through compatibility-aware `get_config()` calls instead of raw legacy branch access.
  - Verified that scoped keys resolve correctly against the current legacy config without changing the on-disk schema yet.

- **2026-05-01 — Theme panel rename and light config follow-up tasks**
  - Renamed the Files -> `System` panel to Files -> `Theme` in the admin UI to better reflect install-specific branding/design assets.
  - Updated site basics saves to refresh `site.webmanifest` immediately instead of always escalating straight to a rebuild prompt.
  - Updated sharing saves to refresh social/share assets and the manifest immediately when the light tasks succeed.
  - Updated theme saves so ordinary media-path changes no longer trigger a build prompt by default; changing the configured release cover now refreshes playlist metadata first and only leaves image optimization pending.

- **2026-05-01 — Admin upload refresh and System target routing**
  - Fixed `biblioteca/upload-media.php` so uploads from the Files -> System panel stay in `media/special` even when the file extension is audio or video.
  - Prevented System uploads from incorrectly flagging audio-build work just because the uploaded file happened to be `.mp3` or `.flac`.
  - Fixed `biblioteca/admin.js` so the visible file list refreshes after partial-success upload batches instead of only after all-success batches.

- **2026-04-30 — CSS fixes for small screens (≤430px)**
  - Added `display: flex; flex-direction: column; align-items: center` to `#mediaplayer` in the `max-width: 430px` breakpoint so player content centers correctly on small phones.
  - Hidden `.reflection` at `max-width: 430px` to reduce visual clutter on small screens.
  - Added `align-self: center` to `.playlist-track-cover` so cover art aligns vertically center within playlist items.
  - Fixed `.vscode/tasks.json` dev server task: wrapped `${workspaceFolder}` path in single quotes in `Set-Location` to handle spaces in the path correctly on Windows PowerShell.

## 2026-04-20 — v0.7 build 206 — Historical changes

Version evidence: recording commit `a902a6a8989b`; deployment date is not inferred.

### Added
- **2026-04-30 — Admin playlist ordering**
  - New drag-and-drop playlist editor in Admin → Config → Playlist tab.
  - Tracks can be reordered by dragging; numbers update live.
  - Save button posts to new `biblioteca/save-playlist-order.php` which rewrites `play/playlist.json` immediately (no rebuild needed) and persists `data/playlist-order.json`.
  - `scripts/makePlaylists.py` now reads `data/playlist-order.json` on build: known tracks appear in saved order, newly added tracks are appended at the end. Build also writes/updates the order file to keep it consistent.

### Changed
- **2026-04-30 — Player UI terminology and layout refactoring**
  - Renamed `#main-content` → `#content-container` and `.lyrics-toggle` → `.content-toggle` across PHP, JS, and CSS.
  - Elevated Gallery to a top-level content tab alongside Lyrics, Playlist, and Bio.
  - Moved band logo out of the Bio section into a new `.content-logo` area displayed above the tab bar.
  - Simplified Bio to a static page: removed inner "The Band" / "The Visuals" sub-tabs and all `toggleBioTab()` logic.
  - Gallery tab now owns `#visualsGallery` and triggers `loadVisualsGallery()` on first activation.
  - Removed `.bio-header`, `.bio-logo`, `.bio-tabs`, `.bio-tab-btn`, `.bio-tab-content` CSS; added `.content-logo`, `.content-logo-img`, `.gallery-box` styles.

- **2026-04-30 12:56 local — Stability hardening and config cleanup**
  - Fixed login-page bootstrap failure caused by FAQ include hard-exiting when `data/faq.html` was missing.
  - Added same-origin speed-test fallback endpoint (`biblioteca/speed-test.php`) and improved login speed-test diagnostics.
  - Removed duplicate invalid service-worker registration path from `biblioteca/login.js`.
  - Added localhost canonicalization in `biblioteca/https.php`: loopback hosts now redirect to `http://localhost` (port/path/query preserved).
  - Hardened build preflight to seed required runtime files from templates.
  - Updated build JSON validation to accept both object and array roots (fixes `gallery.template.json` preflight failure).
  - Added repository `.editorconfig` UTF-8 defaults.
  - Removed deprecated `build.generate_lq` from template/default/current config and loader defaults.
  - Updated `docs/AGENTS.md` with UTF-8, English-only, and timestamped changelog-note conventions.
- **Documentation review for v0.7 build 185**
  - Updated roadmap build number to match `VERSION`.
  - Updated feature and metadata docs to reflect admin build-log metadata validation output.
  - Rewrote `SECURITY-AUDIT.md` from an old vulnerability list into a current-state audit with remaining findings.
  - Cleaned one non-English code comment in `scripts/makePlaylists.py`.
- **Refactor: naming cleanup** (Phases 1–5)
  - `scripts/makeLQ.py` → `scripts/optimizeMedia.py`
  - `LQ/` player directories → `optimal/` throughout; `media/audio/LQ/` → `media/audio/optimal/`; `media/img/LQ/` → `media/img/optimal/`
  - `scripts/makeConfig.py` → `scripts/makePlaylists.py`; output `play/config.json` → `play/playlist.json`
  - `pwa-debug.php` → `biblioteca/pwa-debug.php`
  - `web-config.example.json` → `biblioteca/web-config.example.json`
  - `generate_manifest()` inline function extracted to `scripts/makePWA.py`
  - All path references, exclusion lists, and docs updated to match

---

## 2026-04-19 — v0.7 build 60 — Historical changes

### Added
- **Setup wizard** — full 4-step first-run wizard (account → site config → upload → build)
  - Auto-creates required directory structure on load
  - Step 1: Creates admin account (seeds `data/terces`)
  - Step 2: Site info form, writes `web-config.json`
  - Step 3: Media upload with chunked upload (2 MB/chunk, bypasses PHP limits)
  - Step 3: Detects previously uploaded files and offers to reuse them
  - Step 4: Triggers build pipeline with live log streaming
  - Redirects to admin panel when `data/.setup_complete` exists
- **Build pipeline** (`scripts/build.py`)
  - Sub-scripts (`makePlaylists.py`, `optimizeMedia.py`) stream output line-by-line via `Popen`
  - Build runs fully in background via `nohup` — no more gateway timeouts
  - Exit code written to log as `EXITCODE:N`; polling endpoint returns `success` bool
  - pip uses `--only-binary` to skip source compilation; falls back to importability check
  - `PYTHONIOENCODING=utf-8:replace` propagated to sub-scripts
- **UTF-8 stdout redirect** in all three build scripts for Python 3.6 ASCII locale
- `biblioteca/check-uploads.php` — lists existing HQ media files (no auth required)
- `VERSION` file introduced; format: `MAJOR.MINOR+BUILD`

### Fixed
- `Pillow>=9.0.0` → `>=8.0.0`, `python-dotenv>=1.0.0` → `>=0.19.0` for Python 3.6
- `Image.Resampling.LANCZOS` fallback for Pillow < 9.1
- `build.php` and `get-build-log.php` accept setup session (`$_SESSION['user']`)
- `setup-init.php` handles page-refresh by re-authenticating existing user

## Date unknown — Version unknown; build unknown — Undated legacy notes

### Security
- **Phase 5: Rate limiting protection** [PHASE5]
  - Created biblioteca/rate-limit.php - Rate limiting system
    - Per-user: Max 5 quiz submissions per minute
    - Per-IP: Max 100 total requests per minute
    - Uses session-based request tracking with 60-second rolling windows
    - Functions: check_submission_rate_limit(), check_ip_rate_limit()
    - Automatic cleanup of expired request timestamps
    - Handles proxied requests (Cloudflare, X-Forwarded-For)
  - Integrated rate limiting into save-score.php
    - Rate checks happen after CSRF validation
    - Returns 429 Too Many Requests when limits exceeded
    - Response includes retry_after and reset_at timestamps
    - Per-user limit prevents submission spam
    - Per-IP limit prevents brute force attacks from single source
  - Prevents: Quiz submission spam, brute force score guessing, DDoS

- **Phase 4: Completion verification & server-side scoring** [PHASE4]
  - Created biblioteca/quiz-validator.php - Server-side answer validation
    - calculate_quiz_score($quizType, $userAnswers) - Calculates score from answers
    - verify_score_integrity($quizType, $userAnswers, $submittedScore) - Validates integrity
    - Loads quiz data server-side to verify all user answers
    - Prevents client-side score tampering
  - Updated quiz.js to collect and transmit user answers
    - quizState.userAnswers[] - Tracks all answered questions
    - selectAnswer() now stores answer details (question index, user answer, question ID)
    - saveScore() now includes full answers array in POST data
    - Example payload: { quizType, score, answers: [{questionIndex, answer, questionId}], csrf_token }
  - Integrated validation into save-score.php
    - If answers provided, server-side calculates expected score
    - Compares submitted score vs calculated score
    - Returns 400 Bad Request if mismatch detected (score tampering)
    - Prevents: Fake score submissions, modified answers, impossible high scores
  - Prevents: All forms of answer/score tampering

- **Phase 3: CSRF token protection** [542a75f]
  - Created biblioteca/csrf.php - CSRF token management helper
    - generate_csrf_token() - Creates and stores token in session (1 hour validity)
    - validate_csrf_token() - Validates token from request data
    - Tokens use cryptographically secure random_bytes (32 bytes)
    - Hash comparison with hash_equals() to prevent timing attacks
  - Added CSRF token validation to /biblioteca/save-score.php
    - Rejects requests without valid token → 403 Forbidden
    - Prevents cross-site request forgery attacks
  - Updated index.php to generate and expose CSRF token
    - Token made available as JavaScript variable
    - Stored in sessionStorage for use on other pages
  - Updated quiz.js to include CSRF token with score submissions
    - Automatically reads token from sessionStorage
    - Sends with every scoring request
  - Prevents: Cross-site request forgery

- **Phase 2.5: PHP API self-protection** [051e198]
  - Added HTTP Accept header validation to all API endpoints
  - `/biblioteca/quiz.php` now blocks direct browser requests → 403 Forbidden
  - `/biblioteca/save-score.php` now blocks direct browser requests → 403 Forbidden
  - `/biblioteca/get-highscores.php` already has header validation
  - `/biblioteca/get-gallery-items.php` already has header validation
  - Detection logic: If Accept header has text/html WITHOUT application/json → browser request → reject
  - Legitimate API calls (accept: application/json) still work → 200 OK
  - Prevents accidental data exposure if PHP files are accessed directly

- **Phase 2: Score validation & integrity checks** [57abe79]
  - Added score validation in /biblioteca/save-score.php
    - Loads quiz structure to calculate maximum possible score
    - Rejects scores > maximum quiz score (prevents impossible high scores)
    - Rejects negative scores (score >= 0)
    - Prevents leaderboard manipulation via fake score submissions
  - Scores now validated against actual quiz content
    - Each question = 1 point
    - Max score = number of questions in quiz
    - Example: 10 questions = max score 10
  - Fake score submissions now return 400 Bad Request with error details

- **Phase 1: Closed data exposure vulnerabilities** [472ec46]
  - Removed quiz answer exposure from /biblioteca/quiz.php API
    - Historical note: the current `quiz.php` implementation again includes `correct` for client-side feedback while keeping server-side scoring authoritative.
    - If quiz-answer secrecy matters, remove `correct` from the API response again and move feedback behind server validation.
  - Created /biblioteca/get-highscores.php - Secure leaderboard API
    - Requires session authentication
    - Blocks direct browser access (403 Forbidden)
    - Allows JavaScript API calls (200 OK)
    - Replaces deprecated get-top-scores.php (now redirects)
  - Created /biblioteca/get-gallery-items.php - Secure gallery API
    - Same security model as get-highscores.php
    - Protects gallery data from direct access
  - Updated .htaccess to route all data files through secure APIs
    - quizbase-*.json → /biblioteca/quiz.php
    - highscores.json → /biblioteca/get-highscores.php
    - gallery.json → /biblioteca/get-gallery-items.php
    - web-config.json → /biblioteca/get-config.php
  - SECURITY-AUDIT.md created with full vulnerability analysis

- **Protected web-config.json from direct browser access** [ec4d09e]
  - Created biblioteca/get-config.php - Secure configuration API controller
  - HTTP header validation: Blocks direct browser requests (Accept: text/html)
  - Allows legitimate JavaScript/API requests (XMLHttpRequest, application/json)
  - Returns appropriate HTTP status codes (403 for browser, 200 for API)
  - .htaccess redirects direct web-config.json access through security controller
  - Prevents accidental exposure of sensitive configuration data

### Added
- **Info lightbox extraction** - Moved login page info/about content to config-driven biblioteca/info-display.php
  - Replaces hardcoded HTML with configuration-based sections
  - Supports dynamic Q&A format with "heading" + "content" fields
  - Integrates with web-config.json for easy customization per project
- **--media-only flag** to deploy.py for uploading only media assets without code changes
- **Auto-play next song** when current track ends naturally
- **Null checks** in login.js functions to prevent errors on non-login pages
- **Dynamic gallery system** with JSON-based image management (biblioteca/gallery.js, gallery.php, gallery.json)
- **Error detection** on login to prevent audio playback on failed authentication
- **Comprehensive favicon setup** with all browser/device sizes (16x16, 32x32, 96x96, SVG, ICO) [7e520d6]
- **Apple mobile web app support** with home screen icon, app title, and status bar styling [7e520d6]
- **PWA manifest enhancements** with maskable icon support for Android 12+ adaptive icons [7e520d6]
- **web-config.json system** for flexible multi-project deployment [9dc25f6]
  - Site configuration (name, description, URL, author, language)
  - Branding settings (theme colors, backgrounds, accents)
  - Social media configuration (Twitter, Facebook, Instagram handles)
  - Content categories and keywords
  - Build options (LQ generation, speed test threshold)
- **biblioteca/config-loader.php** for centralized configuration management [9dc25f6]
  - Loads web-config.json with graceful defaults
  - Provides get_config() helper for dot notation access
- **biblioteca/share-tools.php** for centralized meta tag generation [9dc25f6]
  - generate_og_tags() - Creates Open Graph meta tags
  - generate_twitter_tags() - Creates Twitter Card tags
  - generate_standard_meta_tags() - Common meta tags
- **Automatic manifest generation** in build.py [9dc25f6]
  - Generates site.webmanifest from web-config.json
  - Populates PWA manifest with site configuration
  - Replaces hardcoded values

### Changed
- **Background media selection**: Changed from quality button choice to actual speedtest result [ef2a602]
  - Background image shown only for slow connections (< 5 Mbps 🐌)
  - Background video shown for faster connections (≥5 Mbps)
  - Makes background choice independent of manual quality selection
- **Unified lightbox system**: Consolidated three separate lightbox functions (openLightbox, openPromoLightbox, openGalleryImage) into single openLightbox() function for all image types
- **Speed test timing**: Changed from DOMContentLoaded to window.load event for accurate connection measurements
- **Pulse guide removal**: Now listens to audio player 'play' event instead of UI clicks for more reliable triggering
- **Playlist highlighting**: Now updates correctly when tracks change via triggerSongChange() animation
- **Meta tag generation**: Moved from hardcoded HTML to dynamic generation via share-tools.php [9dc25f6]
  - All index.php files now use generate_og_tags() and generate_twitter_tags()
  - Easier to customize per page/track
- **Icon organization**: Reorganized media/icons/ folder structure [9dc25f6]
  - Consolidated all icon files into media/icons/
  - Cleaner media folder structure

### Removed
- **Duplicate speed test** from player.js (testDownloadSpeed function removed)
- **Hardcoded gallery data** from player.js (now loaded from JSON)
- **All debug console.log statements** - kept only console.error for actual errors
- **Old band bio content** from index.php files (extracted to biblioteca/bio.php)
- **Hardcoded meta tags** from index.php files (replaced with config-driven generation) [9dc25f6]

### Fixed
- Speed test running before page fully loaded (media file not ready)
- **Keywords handling in share-tools.php** - Now supports both string and array formats [d64688b]
  - web-config.json uses strings for keywords, system now handles both transparently
  - Prevents PHP implode() error when keywords is a string
- Lightbox not working for gallery images (was using old CSS approach)
- Pulse animation not stopping when music started from hardware controls
- Playlist item not highlighting when song auto-advances
- Console errors on player page from login.js trying to access missing DOM elements
- Audio playback starting before authentication completed on login failure

### Technical Improvements
- Extracted static content to reusable includes (bio.php)
- Created modular gallery system matching quiz pattern
- Added proper authentication checks in gallery.php
- Improved code organization and reduced duplication
- Better separation of concerns (content vs logic)

---

## Maintaining this changelog

Add new notes at the top as `## <ISO timestamp with UTC offset> — Unreleased — <summary>`.
At the checkpoint, replace Unreleased with the exact version and build from VERSION in the same commit.
Keep original note timestamps. Do not assign the current version retrospectively to old changes.
Use Added, Changed, Removed or Fixed subsections only where they help group a single entry.
