# SyedTechdevelopers app pages: fixed rules

This repo is the GitHub Pages site https://syedhunainshah233.github.io/ (app-ads.txt, app pages, privacy policies, terms).
Follow these rules every time you create or edit an app page, privacy policy, terms or any other legal page, here or in another repo of this account.

## Always use
- Developer / company name: **SyedTechdevelopers** (exactly this spelling: capital S, capital T, ends with "s").
  Never write a personal name such as "Syed Hunain" or "Syed Hunain Shah" as the developer.
- Contact email: **syedhunainshah120@gmail.com**, as a clickable `mailto:` link on every privacy, terms, disclaimer, delete-data and contact page.
- Footer: `© <year> SyedTechdevelopers`
- Package names for new apps: `com.syedtechdevelopers.<appname>` (lowercase, no spaces).
  Known exception: Private Browser was already built as `com.syedtechdeveloper.privatebrowser` (no "s"); keep it unless the app's applicationId is changed.

## Each app needs
- `/<app>/index.html`, `/<app>/privacy.html`, `/<app>/terms.html` (plus `delete-data.html` if users can request deletion).
- The package name written in the privacy policy (inside `<code>`).
- An effective date on privacy and terms pages.
- Links to privacy and terms from the home page (`/index.html`) and from the app's own page.
- An entry for every page in `/sitemap.xml`, each with a `<lastmod>` (YYYY-MM-DD). Update `lastmod` whenever a page changes.

## Ads (all apps)
- Apps use **Google AdMob** with **Unity Ads** through AdMob mediation.
- Every privacy policy must name Google AdMob and Unity Ads, say they may collect the advertising ID, IP address and device/ad-interaction data, and link to
  https://policies.google.com/technologies/ads and https://unity.com/legal/game-player-and-app-user-privacy-policy
- Every terms page must have an "Ads" section saying the app is free and supported by AdMob and its mediation partners, including Unity Ads.
- Never write "no ads" on a page or policy for an app that shows ads.
- If another ad network is added, add it to the policies and add its lines to app-ads.txt.

## app-ads.txt
- Keep `google.com, pub-7604050653942088, DIRECT, f08c47fec0942fa0` as the first record. One file covers all apps.
- The old AdMob account `pub-8064134362670148` was closed in Dec 2026: never add it back.
- Do not add duplicate lines.

## Current apps
| App | Folder / repo | Package | Status |
|---|---|---|---|
| Hisaabi | repo `hisaabi` (docs/) | com.syedhunain.hisaabi | live |
| Karachi Mafia | karachi-mafia/ | com.syedtechdevelopers.karachimafia | |
| TubeRank SEO | tuberank-seo/ | com.syedtechdevelopers.tuberankseo | live |
| Image Enhancer Pro – AI 4K | image-enhancer-pro/ | com.syedtechdevelopers.imageenhancerpro | live |
| Battle Quiz – UC Game | uc-quiz/ | com.battlequiz.battle_quiz | |
| Private Browser | repo `private-browser-policy` | com.syedtechdeveloper.privatebrowser | live (real ads, v1.0.15) |
| ScreenLink - Mobile and Pc | repo `screenlink-website` (root) | com.syedtechdevelopers.screenlinkpc | live ads, website APK v1.7.0; Play closed testing |
| SMH Signal Pro | repo `smh-signal-pro-policy` (root) | com.smhsignalpro.app | closed testing (real ads since 1.5.1) |
| SEOtube Pro | repo `SEOtube-Pro` (docs/) | com.syedtechdevelopers.seotubepro | live ads (Play Store coming soon) |
| Karachi Jobs : Job Search | repo `Karachi-Jobs-Job-Search` (docs/) | com.syedtechdevelopers.karachijobs | coming soon (app not built yet) |
| Dress Up Rose: Fashion Show | repo `Lisa-and-Rose-Dressup` (root) | com.syedtechdevelopers.lisarosedressup | live ads, website APK v1.14; Play Store listing in progress |
| Dress Up Romi: Fashion Show Season 2 | Dress-Up-Romi/ (game repo is private) | com.syedtechdevelopers.dressupromi | live ads build ready (v1.0); Play Store listing not started |
| Tank Storm | tank-storm/ (game repo `tank-storm`; APK in branch `apk-tank-storm` of this repo) | com.syedtechdevelopers.tankstorm | live ads, website APK v1.1.1 (build 11) signed with the private release key; that APK needs internet to play. From v1.3.0: missions and Bluetooth 1 VS 1 play offline, online 1 VS 1 uses Firebase project `tank-storm` (Realtime Database, anonymous sign-in), bots fill in when no player is free (named in privacy and terms); Play Store listing in progress |
| Dead Rush: Zombie Game | dead-rush/ (game repo `DEAD-RUSH-ZOMBIE-GAME`; APK in branch `apk-dead-rush` of this repo) | com.syedtechdevelopers.deadrushzombiegame | live ads, signed with the private upload key; from v3.1.2 the full-screen ad comes when the player leaves the result page, none on START or DRIVE (owner decision, 27 Dec 2026); website APK is still v3.1.1 (64-bit phones; ad on every START and DRIVE), the owner asked for the AAB only; plays offline, no game server; Play Store listing not started |
| Skybound : Plane Evolution | repo `Skybound-Plane-Evolution` (root) | com.syedtechdevelopers.skyboundplaneevolution | pages live, app not on Play Store yet |
| Free Wallpaper | free-wallpaper/ | — | paused (owner plans to continue later; keep pages, do not delete) |
