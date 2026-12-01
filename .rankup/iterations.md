# Iterations

## 2026-09-07 — Evidence label clarification

- Goal: prevent third-party post-launch coverage from being mistaken for this site's personal playthrough.
- Changed: the `third-party-tested` visitor-facing badge now reads `Cited playthrough`; its explanation states that the details come from named post-launch outlets and have not all been independently reproduced here. Updated the About, Disclaimer, Game Info, guide hub, and homepage wording to match.
- Validation: Beast guide checks and Astro build passed; 108 pages generated; `git diff --check` passed.
- Boundary: `Hands-on` remains reserved for original playtest notes; no new boss, weapon, or route claim was added.
- Next improvement: use GSC query data to select the next page-level evidence upgrade.

## 2026-09-07 — Post-launch homepage answer cluster

- Goal: connect the released game’s first-hours, Nushi, achievements, and weapons intents to existing pages without creating thin URLs.
- Changed: added a homepage “Post-launch answers” cluster linking only to existing guides and kept each evidence boundary visible.
- Validation: Astro build generated 108 pages; guide verification tests passed; `git diff --check` passed.
- Boundary: no additional boss data or weapon tier list was invented; pages that rely on community or dated evidence remain labelled accordingly.
- Next improvement: use GSC queries to choose the next page-level update rather than bulk publishing.


## 2026-11-01 — gameplay content batch A

Added two original English gameplay articles, each over 1,000 body words, with local game images, guide-hub discovery, accurate canonical and sitemap dates. Main navigation does not link individual new articles. Official Steam announcement raw evidence, article manifest and output checks are recorded in _hot-research/2026-11-01/a/. Production build and relevant test suite both pass; November Phantom schema dates are explicitly checked. No deployment executed. No measured search-volume or recent popularity claim is made.

## 2026-11-04 — gameplay content batch B

Added two English gameplay articles over 1,000 body words each: `/guides/entanglement-overdrive-input-rebind/` (combat) and `/guides/emma-outfit-pattern-locations/` (exploration). Topics come from active Steam discussion threads (Overdrive input, new outfit locations) checked against v1.1.01 and v1.1.02 patch notes; outfit locations are labelled as player reports. Reused local images, guide-hub and home recent-card discovery only, no nav change, no rendered source list. Build, test suite and dist internal-link crawl pass for the new pages (two pre-existing broken links remain in the v1.1.02 update guide).


## 2026-11-10 — gameplay content batch A

Added one original English article over 1,000 body words, with local game images, guide-hub discovery, accurate canonical and sitemap dates. Main navigation does not link individual new articles. Official Steam announcement raw evidence, article manifest and output checks are recorded in _hot-research/2026-11-10/a/. Production build and relevant test suite both pass; New article canonical, dates, image and body links checked. No deployment executed. No measured search-volume or recent popularity claim is made.


## 2026-11-12 — one new article

Added one 1000+ word English article with local game imagery, guide-directory entry, canonical, dated sitemap metadata and relevant internal links. Exact-title/intent comparison and official/community evidence retained in workspace _hot-research/2026-11-12/a. Build, existing tests and generated-page checks pass. No measured search-volume claim; Beast specific topic has no verified recent activity.

## 2026-11-24 — v1.1.02 guide refresh

- Existing guide `/guides/beast-reincarnation-v1-1-02-update-guide/` now gives a platform build check, a one-ingredient Grow Chamber test, a Rangifer retest and New Game Plus route decisions. The October 25 Pacific patch is the latest in Fictions’ patch index and ends the scheduled patch cadence. Its platform labels are PS5 v1.013.000 and Xbox Series and Steam v1.1.02. The publisher's August current-version support entry still lists an older build. Use the dated patch notes and title-screen label for this check. [Fictions patch notes](https://support.fictions.com/hc/en-us/articles/56607392824467--BOR-Patch-Notes-v1-1-02-v1-013-000)
- Game launch was August 4, 2026 on PS5, Xbox Series and PC. The article retains the existing credited game screenshot. Crop counts and timings, combat frame values and carryover categories beyond equipment, outfits and skins require build-specific confirmation. [Xbox release listing](https://www.xbox.com/en-US/games/beast-of-reincarnation) · [PS5 publisher page](https://beast-of-reincarnation.happinet-games.com/)
- The mobile check found the shared primary navigation forced a 393 px viewport to a 691 px document width. The existing links now wrap below the brand on small screens. The media check covered the existing Steam asset's provenance and loading.

## 2026-11-26 — Voice language and cutscene frame rate

- Published `/guides/beast-of-reincarnation-voice-language-and-cutscene-fps/` for the two player-facing menu paths and a scene playback retest. The cast page concerns performers, the skip guide covers skippable scenes, and PC performance pages address gameplay FPS. Registered no replacement redirects for this new intent.
- Fictions' voice-over and cutscene FPS FAQs confirm the settings labels, English and Japanese voice tracks, 24 FPS Cinematic and Performance following gameplay settings. The October 25 Pacific patch remains relevant because it fixes a persistent music mute after certain skip timings. It is outside the November 26 30-day window. The new topic is evergreen. [Fictions support](https://support.fictions.com/hc/en-us/categories/42992376012691-Beast-of-Reincarnation)
- Reused the Emma character artwork already tracked as a Steam store still. No new image rights were acquired. Player retest steps are editorial guidance informed by the publisher documentation.

## 2026-11-28 — Steam Deck compatibility and traversal

- Added `/guides/beast-of-reincarnation-steam-deck-compatibility/`, linked from the guide hub and the prior PC settings guide's Deck section. Dedicated local-Steam-Deck compatibility and terrain retest answer. The old route inventory contained no standalone guide for this intent.
- Valve's Steam store listed Unsupported on November 28. The latest notes listed by Fictions are the October 25 Pacific v1.1.02 patch with Deck loading changes for background pop-in and falls through scenery. No new Deck certification, benchmark or preset appears in those notes. Recheck current status at the store before using the article for a buying decision. [Steam listing](https://store.steampowered.com/app/2001760/Beast_of_Reincarnation/?l=english) · [Fictions v1.1.02](https://support.fictions.com/hc/en-us/articles/56607392824467--BOR-Patch-Notes-v1-1-02-v1-013-000)
- Reused the existing PlayStation Store river screenshot with attribution. No new image rights or platform gameplay measurements were acquired.

## 2026-11-30 — DualSense on Steam for Windows

- Added `/guides/beast-of-reincarnation-dualsense-pc-guide/`. The general controller article, first-patch input notes, Steam Deck traversal page and PC graphics remedies had no dedicated Steam DualSense workflow. Checked current guides, tracked removed or renamed content paths and redirects. The general controller page now links to the new guide and uses historical wording for the August version.
- The Fictions and Steam news indexes had no newer Beast patch within 30 days. This is an evergreen gap under October 25 Pacific v1.1.02, which added touchpad controls and PlayStation icons. Steam lists DualSense support and applies a USB-only note to the separate DualShock entry. Sony supports both wired and wireless Windows pairing in general. Valve documents controller emulation, and the A/B steps are guidance, with no prescribed setting, touchpad map, or validated PC trigger parity.
- Retained the established PlayStation Store combat screenshot with credit. Evidence concerns the publisher's documented release and controls; no input or game runtime tests and no new media rights were acquired.
