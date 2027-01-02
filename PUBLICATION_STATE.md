## 2027-01-02 — Seasonal Relay 1.0.1.1 inn login fix

- [Source](https://github.com/Roxyz0501/SeasonalRelay/commit/93ff1608ed5b388506da7cb55de8756215cc5b5e), [Release](https://github.com/Roxyz0501/SeasonalRelay/releases/tag/v1.0.1.1) and [ZIP](https://github.com/Roxyz0501/SeasonalRelay/releases/download/v1.0.1.1/SeasonalRelay-1.0.1.1.zip) published at 13:34:15 JST. Local main, GitHub main and the tag agree. Anonymous repository, icon and ZIP returned HTTP 200. ZIP 159,685 bytes, SHA-256 `EE8DACAE1F6F0EEF4083670076F9F54D4132D02C722E8B714EEA895CDD03A142` matches the local package and the release asset digest.
- Empty festival slots no longer indicate expiry during a character switch. Recent festival data is scoped to the current run, with a five-minute limit and fresh eligibility checks on each character. Live phase changes take priority. API 15, MIT, no new dependencies. Clean Release build, 4,353 offline checks, all three shared UI sources matched and four game languages checked for festival phase boundaries. No live gameplay test.
- [Distribution update](https://github.com/Roxyz0501/DalamudPluginRepo/commit/6173bd23ef5f6c3ce1b04d8736a70bdfe1c86747) changed only SeasonalRelay and preserved 25 other entries. The tagged source, downloaded ZIP and public index agree on 1.0.1.1 and the bilingual listing. Verified all three ZIP links and dependency lists against the pinned revision, main and refs/heads/main.

## 2027-01-01 — Gil Ledger 1.2.0.4 published

- Public preview [v1.2.0.4](https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.2.0.4) at `de6d3cbaa657eb396eaa41206387ea4fedb7afd7`. [ZIP](https://github.com/Roxyz0501/MarketLedger/releases/download/v1.2.0.4/MarketLedger-1.2.0.4.zip) 158,914 bytes, SHA-256 `51847185809258BE4EE722EFD46402EF53F91DB0D46BEEA94CD50766B51DD594`.
- Added the shared Commands tab after Settings with seven-language descriptions for `/gilledger` and `/marketledger`. Both open the same window without subcommands. The three shared files exactly match the templates. No external dependencies are defined, so Information stays hidden.
- [Validation](https://github.com/Roxyz0501/MarketLedger/blob/v1.2.0.4/VALIDATION.md) covered 4,754 offline checks including selector changes, tab order, glyphs and 14 exact copy results using an isolated clipboard callback. The Release rebuild had zero warnings and errors. The UI test host still emits MSB3246. Live-game operation and OS clipboard integration remain unverified.
- Verified public repository, PNG, downloaded ZIP and SHA256SUMS. The Japanese and English Punchline and Description matched the tagged source, ZIP and distribution entry. [Index commit](https://github.com/Roxyz0501/DalamudPluginRepo/commit/25b3467520686c3c4cc54d16d37daccf1a95970d) changed only MarketLedger and preserved 24 other entries. Verified the pinned and normal main URLs and all three download links after CDN refresh.

## 2027-01-01 — BGMPlayer 1.2.3.0 command reference and bilingual listing

- [Release](https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.2.3.0) and [ZIP](https://github.com/Roxyz0501/AetherRadio/releases/download/v1.2.3.0/AetherRadio-1.2.3.0.zip). [Source](https://github.com/Roxyz0501/AetherRadio/commit/21768ca43ac7d1d67a4f266d0dac3bbdb00f59d1) and [shared index](https://github.com/Roxyz0501/DalamudPluginRepo/commit/e8ecbf8c85e9d99e53b3ee8f00a7c268ee3a5e53). Public prerelease, Dalamud API 15. Only AetherRadio changed in the shared index. All 24 other entries were preserved.
- The Commands tab follows Settings and precedes Language settings and Support. It lists `/bgmplayer` and `/bgmplayer stop`, plus their `/aetherradio` equivalents when registered. Information remains hidden because there are no external plugin dependencies. All three shared sources match the templates byte for byte.
- [Validation](https://github.com/Roxyz0501/AetherRadio/blob/v1.2.3.0/VALIDATION.md). Clean Release build with zero warnings or errors. Passed 267 managed checks, 307 including installed game data, and 182 isolated UI checks with 30 exact copy results across seven languages and an alias conflict. No live game or operating system clipboard test.
- The public repository, icon (image/png), ZIP and checksum returned HTTP 200. The ZIP contains 15 files and 1,563,959 bytes. SHA-256 B11427BB8BD49B82393AFD9B60032763852C154B3DA7BA5D85BE9DF05C0B0DA6 matches GitHub and the anonymous download. The version, bilingual Punchline and Description match in the source, public ZIP and shared index. Install, update and testing links point to the same ZIP.

## 2027-01-01 — Seasonal Relay 1.0.1.0 command reference and bilingual listing

- [Release](https://github.com/Roxyz0501/SeasonalRelay/releases/tag/v1.0.1.0) and [ZIP](https://github.com/Roxyz0501/SeasonalRelay/releases/download/v1.0.1.0/SeasonalRelay-1.0.1.0.zip). Local main, public main and version tag [28941a0e0a8f0e201d04c096445dea35a9f096ed](https://github.com/Roxyz0501/SeasonalRelay/commit/28941a0e0a8f0e201d04c096445dea35a9f096ed). Published at 04:52:32 JST. Anonymous repository, PNG icon and ZIP returned HTTP 200. All four archive members verified. ZIP 157,949 bytes, SHA-256 `5759AC36F19091CEB5168A738736431C8021A3F78FE774234E12AB81AA89A7AF` matches the local package and the release digest.
- The Commands tab follows Settings and precedes Information, Language settings and Support. It lists `/seasonalrelay` and `/seasonalrelay stop`, with one subcommand column. All three shared sources matched the canonical files byte for byte.
- [Validation](https://github.com/Roxyz0501/SeasonalRelay/blob/v1.0.1.0/VALIDATION.md) passed 4,268 offline assertions. Clean locked Release build, zero warnings or errors. Rendered seven languages and verified all 14 copy clicks through an isolated ImGui callback with no command dispatch. No system clipboard or live game interaction.
- [Shared index](https://github.com/Roxyz0501/DalamudPluginRepo/commit/d95d4bf35524957ecfc1176a456791a37ca1cd1f) changed eight fields of SeasonalRelay only, preserving all 24 other entries from parent `cc00cf108f2fc80ccf24b5572cb4d7437633ae97`. Confirmed matching API 15, version, bilingual Punchline and Description, dependencies and all three download links in the applicable source, public ZIP and index fields. Verified GitHub main and the pinned public index.

## 2027-01-01 — Keybound Pilot 1.0.17.11 command reference and bilingual listing

- [Release](https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.11) and [ZIP](https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.17.11/KeyboundPilot-1.0.17.11.zip). [Source](https://github.com/Roxyz0501/KeyboundPilot/commit/cdadfa88ccc480f18c8028d08c78eada0724aa0b) and [index](https://github.com/Roxyz0501/DalamudPluginRepo/commit/071e4dcd805f39550d34bc7c8e716637296645f2). Only the KeyboundPilot entry changed. Existing prerelease channel retained.
- The Commands tab follows Settings and precedes Information, Language settings and Support. It lists `/keyboundpilot` and `/keyboundpilot stop`. All three shared sources match the templates byte for byte. The vnavmesh feature dependency and existing settings remain intact.
- Clean Release build and 748 offline checks passed. Native ImGui verified seven languages, a stable command tab ID, one subcommand column, two localized rows and 14 isolated clipboard clicks. All 1,198 glyphs were present on four faces. No live gameplay or installer-window test.
- Verified the public repository, icon, ZIP, DLL and download links. The source, packaged manifest and published index agree on the version, Punchline and Description. ZIP 263737 bytes, SHA-256 `cb0821b725aa867682df6056ef68a07dc7f4f3c7f3972fd17cef6e24d21034e1`.

## 2027-01-01 — Character Archive 1.10.0.0 command reference and bilingual listing

- [Release](https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.10.0.0) and [ZIP](https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.10.0.0/CharacterArchive-1.10.0.0.zip). Public tag and source `841832e5af3f1a203a6885d3188676e7a99376f6`. ZIP 127,029 bytes, SHA-256 `78B260C3A3523EC943F5F5A96CDB20CE84FC3A65EE4C50B027B487BD34966F91`. Public repository, PNG and anonymous ZIP HTTP 200. Four archive entries; downloaded hash matched.
- Settings → Commands → Information → Language settings → Support. The plugin's only registered input, `/chararchive`, opens or closes the window. One row, no subcommand column. The three shared sources match their templates byte for byte. No new game commands, network requests or configuration changes.
- Locked Release rebuild: 0 warnings/errors. Core tests and 112 offline catalogue checks passed. Isolated ImGui 1.88 with the Release DLL verified tab order and selection, language round trips, glyphs, displayed labels, three columns and exact click-only clipboard output in all seven languages using Windows fonts and a private clipboard callback. No live FFXIV or OS clipboard interaction.
- [Shared index](https://github.com/Roxyz0501/DalamudPluginRepo/commit/d3379930237fc78c92304125cb93bf35627eaeae) updated only CharacterArchive, preserving the other 24 entries. Japanese/English Punchline and Description matched on tagged source, metadata, downloaded manifest, GitHub main and pinned public index. Install and update URLs point to the same ZIP. The ordinary raw main URL initially served cached 1.9.0.1.

## 2027-01-01 — Bait Beacon 1.0.0.6

- [Release](https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.6) and [ZIP](https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.6/BaitBeacon-1.0.0.6.zip). Source and tag 514464126e2164c8440dba95254158da8beed158. GitHub release timestamp 2026-12-31T19:52:27Z. Anonymous HTTP 200 for the repository, PNG icon and ZIP. The downloaded ZIP matched all 88,233 bytes and SHA-256 5596A4F75B94926AA3056C5104D7BAA7D38AAA81879F2FF2CD8A223505663A84. DLL and manifest version 1.0.0.6, API 15. License and NOTICE included.
- [Shared index](https://github.com/Roxyz0501/DalamudPluginRepo/commit/bb42d2e29719f2322bf58f98501938926d700f65) updated only BaitBeacon from blob ad90fb9a6e2b66f41e7c90308f63f191add4aba0 after concurrent edits. Preserved the other 24 entries. Confirmed identical bilingual Punchline and Description in published source, release metadata, downloaded ZIP and pinned and main indexes. All three download links point to this ZIP.
- The shared Commands tab follows Settings and precedes Information, Language settings and Support. The three shared C# files match the canonical sources byte for byte. The GatherBuddy Reborn feature dependency remains in place.
- [Validation](https://github.com/Roxyz0501/BaitBeacon/blob/514464126e2164c8440dba95254158da8beed158/VALIDATION.md) passed 106 checks. Release build had no warnings or errors. Headless ImGui exercised all seven languages in 233 frames. Seven copy clicks yielded exactly `/baitbeacon` with zero dispatches. Live FFXIV and OS clipboard integration remain unverified.

## 2027-01-01 — Command Atlas 1.2.0.0

- [Release](https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.2.0.0) and [ZIP](https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.2.0.0/CommandAtlas-1.2.0.0.zip) published from [133d6d6d450c43c4e74fc456b83a260bd4b5fb7a](https://github.com/Roxyz0501/CommandAtlas/commit/133d6d6d450c43c4e74fc456b83a260bd4b5fb7a). The public repository, PNG and ZIP returned HTTP 200. The downloaded ZIP matched the local build, 225,365 bytes, eight approved files, SHA-256 `4C021433E52CCA4ECCB213A739EE338405857F1B6D15085ECFFBE297E01CD5E3`. DLL and manifest version 1.2.0.0, Dalamud API 15.
- [Shared index update](https://github.com/Roxyz0501/DalamudPluginRepo/commit/3570737cc07a7dd3dd3f1357deb1a456a027441c) changed only the CommandAtlas entry and preserved 24 other entries. The tagged source, release metadata, published ZIP and repo.json agree on InternalName, version, bilingual Punchline and Description. Verified all three download links. Connector main and the public commit-pinned URL were verified. The normal raw main URL initially returned the previous cached version and then served 1.2.0.0 at 04:53 JST.
- The Plugins tab retains the command browser. The Commands tab immediately after Settings lists only `/commandatlas`. No external plugin dependencies, so Information stays hidden. All three common sources in the tag match the canonical files byte for byte.
- Clean Release passed with zero warnings and errors. 559 offline checks and 5,748 isolated UI checks passed, including seven languages, actual language selection, tab order, copy without execution and retained search. UI test project only had the existing MSB3246 warning. No live game, OS clipboard or live Google checks. No changes to installed plugins or production settings.

## 2027-01-01 — Gil Beacon 1.0.0.7 command reference and bilingual listing

- Public preview [v1.0.0.7](https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.7) and [ZIP](https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.7/GilBeacon-1.0.0.7.zip). Source/tag `2f461a77d3fe91bb9eb83c162e4656a5d8bd5424`. ZIP 331,182 bytes with eight files. SHA-256 `2d04393e1379674c2eb65359cec1012beb9cf20ec1b6afd0e22d6a43d97444b6`.
- Settings → Commands → Language settings → Support. No external plugin dependencies. The single registered input `/gilbeacon` opens the settings window. No arguments or subcommand columns. The three shared UI sources match the canonical files byte for byte.
- Release rebuild with zero warnings/errors, 50,191 regression checks (73 persistence) and 77 offline UI checks passed. Seven languages, help, exact click-only copy text, tab ordering and language restoration verified with simulated host and clipboard. Font character maps covered all command text. Live game layout and the system clipboard were not exercised. See VALIDATION.md.
- Repository, PNG and downloaded ZIP returned HTTP 200. ZIP matched the local hash. The shared index commit `29c069c748c09460d1794d3ade7c467a8b88c42a` changed only GilBeacon after refetching on conflict. All 24 other entries were preserved. Parsed Punchline and Description matched in both languages across the tagged source, downloaded ZIP, GitHub main and the pinned public index for 1.0.0.7. The default raw main URL initially served cached 1.0.0.6.

## 2027-01-01 — Market Voyager 1.0.1.12

- [Release](https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.12) and [distribution ZIP](https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.12/MarketVoyager-1.0.1.12.zip). Source and tag `d010119956255aaafbdee1c6a1af4514d0c05a36`. ZIP 545,878 bytes, nine files, SHA-256 `19f166d9a6c4478443109875648e471c28377732c0ae206be996ef518c0fa252`.
- Added the canonical Commands tab between Settings and Information and exposed /marketvoyager and /marketvoyager stop. The Japanese and English listing covers the available actions and both inputs. The shared command, information and tab sources match the originals.
- Clean .NET 10 Release build without warnings or errors. Passed 10,970 core, 555 native fixture, 1,303 UI and 38 persistence checks. The isolated ImGui test verified both clipboard actions in all seven languages and rendered 67 screens. No game input or OS clipboard access. Live game integration remains untested.
- Anonymous HTTP 200 for the repository, PNG, release and ZIP. Downloaded ZIP hash, API 15, source version and tag verified. Index commit `0356367538d9a9ec9079bcce76640b10589ab4d5` changed only MarketVoyager after re-reading on conflict and kept all 24 other entries. The source, ZIP and public main and pinned indexes agree on version, Punchline, Description and URLs.

## 2026-12-12 — Character Archive 1.9.0.1

- [Release](https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.9.0.1) and [ZIP](https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.9.0.1/CharacterArchive-1.9.0.1.zip). Source/tag `cda6ede2b155d60c19ddd551644061c85c81eda2`. Four files, 122,919 bytes, SHA-256 `48EFC1DC1BC5650D9C06AEFC0DC7B8EA0BDA73443889F7D930AF3D9D689F9F6C`.
- Public repository, icon (PNG) and ZIP returned HTTP 200; the anonymous download matched the packaged ZIP. Shared repo.json commit `39c94989bb6da39dea5578900992d62c6487c547` updated only CharacterArchive, preserving 18 other entries. Verified both URLs and version on GitHub main, pinned raw and normal raw main after a cache delay.
- [Measurements](https://github.com/Roxyz0501/CharacterArchive/blob/v1.9.0.1/PERFORMANCE_1.9.0.1.md): .NET 10 Release, 64 synthetic characters × 42 jobs, median of five warmed batches. Refreshing a list snapshot after one change: 36.884 → 4.505 µs, 155,344 → 5,024 allocated bytes. Unchanged overview label formatting: 28,672 → 0 allocated bytes. CSV: 187,832 → 18,064 allocated bytes; output bytes identical.
- Locked restore, Release rebuild (0 warnings/errors), core tests including 24 optimization checks and 112 offline catalogue checks passed. No shared source changes (six template/copy hashes and embedded UI blocks verified). Save format and durability unchanged. No installed plugin replacement, live game/FPS or physical disk measurements.

## 2026-12-12 — Keybound Pilot 1.0.17.10 performance update

- [Public prerelease](https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.10) and [ZIP](https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.17.10/KeyboundPilot-1.0.17.10.zip). Source and tag `5d6ed5648c0ddece84ec2998e7254bd0db6c6142`. Distribution index `f1fe07b6defef25b546d9fadbaa63723476ac867`. Confirmed only the KeyboundPilot entry changed after refreshing the conflicting blob.
- Reduced idle polling, target decoding and per-frame allocations. Preserved pause and submission deadlines, live pre-send checks, storage and shared UI. Unchanged template and shared file hashes. No new runtime network or storage activity.
- .NET 10.0.12 Release, seven-run medians. Same-character polling 32 → 0 B per call, cast checks 192 → 0 B per call. Eight synthetic slots, 6,000 frames at 60 Hz, 100 ms keys and 200 ms between submissions. Direct typing replay 21,431.86 → 592.20 B per frame for the measured components with the same trace. Offline measurements only.
- Clean Release build, 748 regression checks, 14,400 target comparisons and native seven-language fixtures passed. Live gameplay not tested. Verified repository, PNG, tag, README, ZIP, DLL, manifest and all three URLs in main via GitHub API and pinned index. ZIP 260332 bytes, SHA-256 `ad8b555dcb76a50afb35ea8e91b0f27420b0ed742492b816b7f0977bb8eba0ac`.

## 2026-12-12 — Command Atlas 1.1.0.3

- [Release](https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.1.0.3) and [ZIP](https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.1.0.3/CommandAtlas-1.1.0.3.zip) published from [88ce22e390fcead6b7e8f77014fb51443fa9a3e0](https://github.com/Roxyz0501/CommandAtlas/commit/88ce22e390fcead6b7e8f77014fb51443fa9a3e0). Tag verified. Public repository, PNG and ZIP returned HTTP 200. Downloaded ZIP matches the build, 221,449 bytes, 8 approved entries, SHA-256 `145CC1FAA7BE924EA1E133DEA67ACE89A3A827384171FA5DB517A3821D9E1069`. DLL and manifest agree on 1.1.0.3. Dalamud API 15, RepoUrl and IconUrl verified.
- Shared [repo.json update](https://github.com/Roxyz0501/DalamudPluginRepo/commit/d666deaefd7ec03972c161eaae3adb6d89865d63) preserved all 18 other entries after refetching a concurrent edit. Pinned and refs/heads/main public URLs and connector main confirmed the version and download links. The short raw main URL initially served cached 1.1.0.2, then returned 1.1.0.3 with all three ZIP links, LastUpdate and API 15 verified at 11:53 JST.
- Reused sorted plugin and command views, indexed registered roots and avoided repeated work during search and row drawing. On 384 synthetic expanded rows with an empty translation cache, reload took 1,496.45 → 337.04 μs and managed allocation per frame fell from 201,688 to 13,248 bytes. Searches with 128 saved translations enabled took 130.34 → 30.64 μs. No measurable gain with those translations switched off.
- Clean Release passed with no warnings or errors. 552 offline checks and 5,588 UI checks passed. Nine previous UI images matched byte for byte. Existing UI harness warning MSB3246. Shared templates, local shared files and embedded common blocks matched starting hashes. No installed DLL or production settings changed. No live game or live Google test in this update.

## 2026-12-12 — Market Voyager 1.0.1.11

- [Release](https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.11) and [distribution ZIP](https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.11/MarketVoyager-1.0.1.11.zip). Source and tag `88b753dd5525b1a272402862b3419d7960b2145c`. ZIP 542,233 bytes, nine files, SHA-256 `d90b13cb8b3c56039fb8bf3bea38a251b6c4cf2566029f3f8cce8cb65afef430`.
- Reduced idle work and cached the displayed dependency state and one registered search. Active runs continue checking the live dependencies. Reused a bounded offer buffer with a fresh read before selection. A single pass counts candidates and chooses the first minimum by unit price, total with tax and ID. The purchase schedule, durable checkpoints and recovery policy remain unchanged.
- Release .NET 10 x64, median of nine batches. Idle update 61.6 → 46.3 ns. Filtered 1,000-rule display 143.45 → 75.20 µs/frame, 33,882 → 5,424 managed bytes. Selection for 100 eligible offers 6.48 → 0.24 µs, 9,768 → 0 managed bytes. Details and limits in VALIDATION.md.
- Clean build with no warnings or errors. Passed 10,970 core, 555 native fixture, 1,193 UI and 38 storage checks. Standard templates, embedded UI calls and bundled shared sources unchanged. No game input, real purchases, installed DLL replacement or live network measurement.
- Anonymous repository, icon (PNG), release, archive, manifest and hash verified. Shared repo.json commit `c082872dc5386a299d28b33d89feeafd7f92a806` preserved all 18 other entries. Verified the pinned and main index and all three download links.

## 2026-12-12 — Gil Ledger 1.2.0.3 published

- Public preview [v1.2.0.3](https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.2.0.3), source and tag `c9eb2095994f5f9911df1ab9541a5f35a181a568`. [ZIP](https://github.com/Roxyz0501/MarketLedger/releases/download/v1.2.0.3/MarketLedger-1.2.0.3.zip) 154,122 bytes, SHA-256 `2A2DEFC1BB6D7F8C76DE50D6607EDEC646749624DF5BDE357BE1A561CA2E9A5B`.
- Verified public repo, PNG, downloaded ZIP, manifest, checksum and all three links on the pinned index, refs/heads/main and normal main after CDN refresh. Shared index commit `5e96dcedc8009bda9210ad2ccedce3cae0921f2d` changed only MarketLedger and preserved 18 other entries.
- [Benchmarks and verification](https://github.com/Roxyz0501/MarketLedger/blob/v1.2.0.3/VALIDATION.md) on 60,000 synthetic purchases showed 600-day query time falling from 69.3487 to 53.2794 ms and recent sort from 2.2641 to 0.6596 ms. Next page went from 0.2592 to 0.3200 ms. Native history/graph CPU time per frame fell from 0.4875/0.2601 to 0.1388/0.0407 ms.
- All 4,267 offline checks passed. Release rebuild had zero warnings and errors. UI test host still emits MSB3246. Live game hooks, actual in-game frame times and physical SSD writes remain unverified.
- Shared templates, local Standard files and embedded common code matched starting hashes. Purchase confirmation, deduplication, database schema and durable writes unchanged. No live data or installed DLL was changed.

## 2026-12-12 — BGMPlayer 1.2.2.0

- Release https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.2.2.0 (public prerelease, draft=false).
- ZIP https://github.com/Roxyz0501/AetherRadio/releases/download/v1.2.2.0/AetherRadio-1.2.2.0.zip (1,559,325 bytes, 15 files). Source and tag 996781baf01420ff58c4e22b3898c746601952df. SHA-256 8425FCE4689811A12A6C308940579DEBFD6D7AD25EAE9E1F4F53006BEA8AB232. GitHub digest and anonymous download matched. Repository, icon (image/png) and ZIP HTTP 200. Manifest version, metadata, licenses and archive checked.
- Search reuses catalogue text and results. Playlist rendering skips unchanged counts and redundant position scans. The player reuses labels and delays scratch allocation until a fallback seek. Stale audio disposal failure no longer strands a pending song. Audio format, volume, loop and buffer settings unchanged.
- 2,179 tracks, Release x64, isolated Japanese ImGui, 3 processes per version. Warm search 1348.73 → 514.02 µs and 855,320 → 94 B/op. First search retained approximately 625 KB. Playing library 1,720 → 58 B/frame, mini 616 → 2. Main frame timing varied and median increased by 7.13 µs. Three offline PCM comparisons matched. Full conditions and limitations in VALIDATION.md. No live game, device output or FPS verification.
- Clean build, 267 managed / 307 with installed data and 120 UI checks passed. Protected file/section hashes unchanged, including common tab implementations, lifecycle and persistence. No production settings or installed DLL changes.
- Shared index fb270c598f3ab5e8dbc4aa0d6dfff96e15a8d277 verified with all 18 other entries unchanged. GitHub main, anonymous commit-pinned and refs/heads/main indexes all point to the verified 1.2.2.0 ZIP. The shorter raw main URL initially served a cached 1.2.1.0 entry.

## 2026-12-12 — Bait Beacon 1.0.0.5 performance update

- [Release](https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.5) and [ZIP](https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.5/BaitBeacon-1.0.0.5.zip). Source d0cb2a89fabb34ffc6bb461b2533f5b349f63e01. ZIP 84,359 bytes. SHA-256 D0FB7DD99D4C4A2DC353C245554838560E2BD267802189C7B2A605FD38905016.
- In 3,600 simulated frames at 60 Hz, closed-window lookups fell from 18,000 to 3,000 and expanded inventory container lookups from 504,000 to 14,400 with identical marker counts. Selection results and localized rows are reused when unchanged. The 100 ms fallback covers missed setup/show events.
- 94 offline checks passed. Release build zero warnings/errors. Fifteen shared and protected file/region hashes unchanged. See [measurements](https://github.com/Roxyz0501/BaitBeacon/blob/d0cb2a89fabb34ffc6bb461b2533f5b349f63e01/VALIDATION.md). Live game UI, lifecycle timing and FPS unverified.
- Public repository and icon HTTP 200, PNG type, package, manifest and anonymous download hash verified. Shared index 847fe1e5b2769b54cfc112d8fff924a9e2552b7a updated only BaitBeacon, preserving the other 18 entries. Pinned and normal main URLs matched the new entry.

## 2026-12-12 — Gil Beacon 1.0.0.6 visible listing optimization

- Public preview [v1.0.0.6](https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.6) and [ZIP](https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.6/GilBeacon-1.0.0.6.zip). Source/tag `a6aa224a2aabe41deb8d9aa24944fbdb9383feb5`. ZIP 327,342 bytes, eight allowlisted files, SHA-256 `81ad1aada3ad73fcaba29768fd9c363f19b6ce678b21a5b9af165f5864ebb96d`.
- Skips offscreen sorting, reuses stable visible price order and per-listing profit labels, checks live UTF-8 row values and layout each draw. No changes to NPC price rules, persistence, templates, local standard sources or embedded common code (start/end SHA-256 comparison).
- Release rebuild clean. 50,191 checks including 73 persistence checks passed. Synthetic .NET 10.0.12 Release comparison, 100 offers and 10 profitable visible rows, median of 7 × 10,000 frames after warmup. 845.2 → 111.7 ns/frame and 1,272 → 0 managed bytes/frame. 20,000 replay frames with 96,918 labels matched. See VALIDATION.md for workloads and limits. Live game rendering, timing and lifecycle unverified.
- Public repo, PNG and ZIP returned HTTP 200. Anonymous download matched the packaged DLL/manifest 1.0.0.6 archive hash. Shared index commit `87ebac3911697f0460c607ab72afeb94244b84e1` changed only GilBeacon, preserving all 18 other entries. Connector main, pinned raw and refreshed public main confirmed 1.0.0.6 and all three URLs. Prior CDN cache initially served 1.0.0.5.

## 2026-11-23 — Gil Beacon 1.0.0.5 shared dependency information

- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.5
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.5/GilBeacon-1.0.0.5.zip
- Source/tag: `3598823d0c27aa5735dc77aa84932ac9c9736b50`; ZIP 325,169 bytes, eight allowlisted files; SHA-256 `8EC3AC804A680A6653912BA1563D3FFE140A3BB6691595D19B499307F2451DA8`.
- Canonical StandardPluginInfo.cs and StandardPluginTabs.cs copied byte-identically. One info instance and explicit trailing-tab call installed; zero actual external plugin dependencies means null info callback and no Information tab, installed-plugin enumeration or extra requests. Existing Settings/Language/Support UI retained.
- 33,165 regression checks passed, including 73 persistence checks; clean Release zero warnings/errors. Empty definition/null callback/call-site/manifest assertions and canonical byte identity verified. NPC highlight/readiness/persistence unchanged. Public README/NOTICE cleaned of reference-only history while retaining required reused-code notices. See VALIDATION.md; live-game rendering/lifecycle remain unverified.
- Public repository/icon HTTP200 (image/png), anonymous ZIP hash matched. Index commit `fbc75cad902d79d95111fae5699e52a080547ccf`: pinned raw and connector verified1.0.0.5; all17 other entries preserved after refetching concurrent-update conflicts. Normal raw main initially cached1.0.0.4.
- Published under standing authorization and explicit follow-up. Connector used for source/index/records; CLI only for unsupported Release/assets. Release text contains user-facing changes only. No production data or installed DLL modified; shared templates untouched.


## 2026-11-17 — Character Archive 1.2.0.1 housing crash mitigation


## 2026-11-23 — BGMPlayer 1.2.1.0

- Canonical StandardPluginInfo.cs and StandardPluginTabs.cs copied unchanged. External plugin dependency definitions: zero; explicit drawInfo:null completely hides Information. NAudio/NVorbis libraries are not external plugins. Existing tabs/settings retained.
- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.2.1.0
- Source: e3bfea36f60536e41ccf228a264342f83eb17f98. ZIP 1,557,659 bytes; SHA256 63859B15889D241B2904AD351DE04C0A161355F55B422B39EEDB1A3A29C732E4.
- Clean Release, 267 managed checks and 97 isolated UI checks passed. Public repository/icon/ZIP HTTP 200; packaged version/hash verified.
- Shared index commit f381cd4fc0a0e1b1a35b43a983818bd2d5434d64 changes only BGMPlayer from latest CAS. Pinned index verified; raw main CDN initially retained 1.2.0.0 and may need propagation.

## 2026-11-23 — Command Atlas 1.1.0.2

- Release: https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.1.0.2
- ZIP: https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.1.0.2/CommandAtlas-1.1.0.2.zip
- Source/tag: `c30496e9b5cf034e62ab787be4569cdae664387b`; ZIP SHA-256: `FB4AC62804240A88E79FB9E3DC17F6DCE205F5F707A67086CD5A4D4ACBC6AB75`.
- Adopted canonical StandardPluginInfo.cs and StandardPluginTabs.cs byte-for-byte. External plugin dependency definitions are empty; drawInfo is null so no Information tab is rendered. GTranslate is a bundled library, not a plugin dependency.
- Release build zero warnings/errors; 5,583 isolated UI checks passed. UI harness emitted one MSB3246 reference warning. Native game acceptance remains unverified.
- Anonymous repository and icon returned HTTP 200 (image/png); public ZIP hash and packaged version/RepoUrl/IconUrl verified.
- Shared registration: `a1a596c7a0dbdda6568e315dba0e5f70908f1fa5`. Commit-pinned index verified 1.1.0.2 and other entries unchanged by this commit; concurrent unrelated index updates are preserved. Normal main URL initially served CDN-cached 1.1.0.1.
- Source/index/records use GitHub connector; CLI used for unsupported Release/asset publishing. Installed DLL and production settings untouched.

## 2026-11-23 — Gil Ledger 1.2.0.2 published

- Release: https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.2.0.2
- Source: `2c72d462896c3b3d19491dca8fbc54387fbdc815`; ZIP 150,922 bytes; SHA256 `7F91F0FB0DD93F015DC9F8E77E0E9B245DCC41B1FCF77FDC4B744560462F1988`.
- Canonical StandardPluginInfo/StandardPluginTabs copied unchanged. External dependency definitions: zero. Null information callback hides the tab completely; no installed-plugin reads. Allagan Local is a consumer, not a dependency.
- Release build zero warnings/errors; 3,314 native UI/glyph/lifecycle checks passed. UI test host wildcard references emit MSB3246; live game remains unverified.
- Public repository, PNG icon, ZIP hash/manifest and pinned/normal main index verified. Shared index commit `608d4ee0d2ddc1ae1413ebb5fb029dd8b1a029e3`; only MarketLedger updated.


## 2026-11-23 Bait Beacon 1.0.0.4

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.4
- Shared information tab with one feature dependency (GatherBuddy Reborn). Canonical helpers unchanged; existing settings retained. 81 checks passed, Release zero warnings/errors. Live-game UI unverified.
- Source: 7dbb0b5b6c3dff869291c6318195fac2982174f5. Public ZIP SHA256: 77733C5A2D67DB70DD47C4BCFAD4D743217702BBB62CFDF4807028A6E8A13D14; anonymous download hash verified. Repository HTTP200.


- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.2.0.1
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.2.0.1/CharacterArchive-1.2.0.1.zip
- Source/tag: `4e8959942637257e0ac7b4886c5a175b1620aa9c`; ZIP 107,026 bytes; SHA-256 `A58453326D64CE9919E9F3D17864F056CC6576F3BD9E214674290E02FCCF2C5C`; four allowlisted files.
- Removed the plugin-owned native UI packet hook, original-handler forwarding and raw packet reads implicated by the crash stack. Standard playtime log 859 is observed through IChatGui.LogMessage; bounded/exception-contained scalar copies are queued for normal persistence. Requires Dalamud 15.0.4.0. Exact original target exception/other-plugin contribution remains undetermined from the text crash record.
- Actual 15.0.4.0 Release build zero warnings/errors; 28 new log-receiver checks plus 9 optional, 18 expansion, 43 persistence, 57 review/core/seven-language checks passed; 112 offline checks passed. Both local and anonymously downloaded runtime DLL metadata contain no old packet callback/hook API references. No live housing reproduction or game command during verification. See CRASH_FIX_2026-11-17.md.
- Anonymous public ZIP hash/manifest/minimum-runtime/allowlist and repository/icon HTTP200 (image/png) verified. Shared index `3f65f01a1ecef5fb399881668aa2ddd9ce7e1341`, connector, pinned and normal raw URLs verified at 1.2.0.1; all 16 other entries preserved.
- User additionally explicitly requested replacing the installed copy. Deployed the verified 1.2.0.1 payload while FFXIV was stopped, preserving profile identity/enabled/testing/source flags; installed DLL matches public payload. Previous runtime backed up in ignored artifacts; player configuration untouched. User must launch/retest the same housing entry; no process was launched or closed by the agent.
- Connector used for source/index/records; CLI only for unsupported Release/assets and local Git synchronization. Internal raw crash/player logs and private local installation artifacts were not published.

## 2026-11-17 — Character Archive 1.2.0.0 expansion percentages

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.2.0.0
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.2.0.0/CharacterArchive-1.2.0.0.zip
- Source/tag: `3b11ac3c6966723b16d259b1ad88cd0190eb47b1`; ZIP 105,338 bytes, four allowlisted files; SHA-256 `68EEB86F6EDE3A23095C94DC7634D990CDDF30AB8BA231FE78AC5E198C520D2D`.
- Added expansion names plus separate expansion-total and .0 launch-story quest-count percentages in Overview and character details. Required-route OR/AND handling, installed patch chapters, confirmed endpoint completion and unavailable routes are distinguished. Previous optional playtime-hook fix retained.
- Reused the verified local package after explicit user publication approval on 2026-11-17 resolved the earlier auto-review block. Last clean locked-dependency Release build zero warnings/errors; 18 completion, 9 optional-resource, 43 persistence, 57 review and core/UI-language checks passed; 108 offline checks cover six expansions/four data languages. ZIP DLL matches the tested binary. Unchanged flags: zero extra completion reads; unchanged observations: zero dirty marks. See EXPANSION_PROGRESS_VALIDATION.md.
- Anonymous repository/icon HTTP200 (image/png), public ZIP hash and packaged version/API15/Author/RepoUrl/IconUrl verified. Shared index `3eac912d88189c11cc28787f8f2ba8ae05e88b9c`, connector, pinned and normal main raw verified at 1.2.0.0; all 16 other entries preserved.
- Connector used for supported source/index/records; CLI for unsupported Release/assets and local Git synchronization. No installed DLL or player configuration replaced. Native acquisition/layout and physical SSD IO remain unverified.

## 2026-11-16 — Character Archive 1.1.0.1 installation fix

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.1.0.1
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.1.0.1/CharacterArchive-1.1.0.1.zip
- Source/tag: `8dff7f414263aae5b162da4d066d48b76f921877`; ZIP 99,119 bytes, four allowlisted files; SHA-256 `61D1A2FF7E80314CD36785F5872E4D2D2D12E2004684E8A3AF86AD1586703527`.
- User log confirmed successful extraction followed by Reloaded inline hook allocation failure during constructor startup. Replaced the playtime hook with the supported function-pointer-variable API and isolated optional-resource initialization failure. All other features remain available if playtime observation is unavailable; no command is issued then. Original delegate captured before activation for callbacks overlapping disposal.
- Clean locked-dependency Release rebuild zero warnings/errors. Nine optional-resource fault/lifecycle checks, 43 persistence, 57 review, existing core and seven-language checks passed. Native installation and hook behavior in the live game remain unverified. No installed DLL or production configuration replaced; no game command or packet sent during testing.
- Anonymous repository/icon HTTP200 (image/png), public ZIP hash/manifest/allowlist verified. Shared index `df0bf840f2b125e0c430e9d85b624110f0b67560`: connector, pinned and normal raw URLs verified at 1.1.0.1; all 16 other entries preserved. Connector used for source/index/records; CLI for unsupported Release/assets and local Git sync.

## 2026-11-01 - Keybound Pilot 1.0.17.8 equipment ownership scope

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.8
- Source/tag dd889f801cc55ae33a6e437f7adec956ded039ce; distribution index 27942a107c558b4cb4934fea292f7cefe83b94ea.
- Equipment display counts only bags and armoury; excludes equipped gear, dresser and armoire, independent of storage readiness. Eligibility and acknowledgment observation use matching equipped=false/armoury=true flags for weapon/armour/accessory categories. Existing inventory invalidation remains, including equip/unequip changes.
- Seven localized help texts and English/Japanese README updated. README review candidates retained where they describe requested behavior, quoted UI labels and ordinary instructions. yomiyasu-check: executed via=verify run=20261101T093700Z-e6b21650 attempt=1 final=sha256:5df231478c04 mode=rewrite checks=lint,diff meaning_risk=1 replay=skipped
- Clean Release, 720 checks and native UI/font checks pass (1173 characters/four faces). Live inventory interaction not exercised. No additional scans, IO, external calls or persistence writes.
- Public repository/icon/ZIP/source README/main and pinned index verified at 1.0.17.8. ZIP 251603 bytes; SHA-256 004932f8826ba4ba0cb57001fed0dee7725280ed4be4dac5aa10147561515ca6. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.7 equipment counts

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.7
- Source/tag 0e6f4144170c96b2f081d51578e53aa0314cae51; distribution index 023b99ba484ec779e8be42249dbd9bec04b2226e.
- Fix unknown dresser/armoire suppressing known equipped, bag and armoury counts. Always show confirmed counts plus known storage, mark incomplete totals with +, preserve unavailable carried counts as unknown. Exactness is separate from count; exchange eligibility and receipt logic unchanged. Update seven localized help texts and event refresh description.
- Clean Release and 720 checks pass, including seven partial-count regressions; native UI and four-font 1171-character checks pass. Live inventory behavior not exercised. No additional scans, IO, network or persistence writes.
- Public repository/icon/ZIP/source README verified; pinned index and main Contents API report 1.0.17.7 (raw main CDN briefly returned 1.0.17.6). ZIP 251665 bytes; SHA-256 12df9a22ea394b7b306dbf8fc4fb07c42143717d180f2f26946bb3b90e07a419. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.6 ownership column

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.6
- Source/tag 76f7e92f14d894005d8edea938c07e31c5c8df2b; distribution index c33694373137481c79807c2d8c91149d23ec3763.
- Rename the exchange column to 習得・所持状況 in Japanese and equivalent labels in all seven languages. Fit column width to the label. Native rendered Japanese table inspected; native fixtures and four-font 1176-glyph checks pass. 713 checks and clean Release build pass. No exchange logic, IO or persistence changes.
- Anonymous public repository/icon/ZIP/source README/main and pinned indices verified at 1.0.17.6. ZIP 250582 bytes; SHA-256 59487439a8e8bba304be4533888c39ba8b7beb7834bfed6ea10abd00912b195a. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.5 inventory-driven owned counts

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.5
- Source/tag e1c650c477cbf4c715e08a6fe6f797591a76d26b; distribution index a83a179fc55258667b97d841422535fa33ff7f84.
- Subscribe to raw inventory changes for catalog items in player bags, equipped items and armoury; check replacement old/new IDs, ignore repair/spiritbond-only changes, coalesce bursts within 250ms. Refresh works with automatic exchange disabled and UI hidden. Pending changes survive loading and reset per character. Unsubscribe on disposal.
- Refresh totals on confirmed purchase acknowledgment. Initial and loop boundary snapshots remain; notification-driven refresh reuses current-login storage caches and preserves unknown storage. Storage close refreshes cached storage and invalidates totals.
- 713 offline checks pass; clean Release zero warnings/errors. No UI/localization/README changes. Live inventory-event behavior remains unverified. No new runtime network or persistent writes; unchanged frames perform no extra inventory scan, event refresh bounded to catalog size with no storage rescan.
- Anonymous public repository/icon/ZIP/source README/main and pinned indices verified at 1.0.17.5. ZIP 250326 bytes; SHA-256 6cffbcaf9ddb433f3df1a4c98dd3949946fc6eaa4e22884cb2aacfa296328ec8. Release notes describe update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.4 exchange Yes/No confirmation

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.4
- Source/tag 281f3123d0df84d8e5f41624a137c168eab92a61; distribution index 63c71459277a289fca3fb1dac03bdf4f5a9f1c38.
- Read-only live capture identified item-bearing SelectYesno with 22 values. Add exact item ID/icon/name, currency and total-price validation before the Yes button event; reserved quantity is validated through positive unit cost and total price. Wait for dialog readiness within the existing deadline; never repeat a dispatched confirmation. Unknown prior purchases remain available for manual reconciliation.
- 688 offline checks and native confirmation/category/input/HP/score/activity/capacity/UI fixtures pass; clean Release zero warnings/errors. 191 keys/seven languages and four-font 1175-glyph coverage pass. Live updated purchase has not been executed; capture was read-only.
- No additional runtime network calls or persistence writes. Dialog reads are bounded and occur only during confirmation. README unchanged.
- Anonymous public repository/icon/ZIP/source README/main and pinned indices verified at 1.0.17.4. ZIP 248547 bytes; SHA-256 7664ff79d82b348d07ae3ce18b10fe1df450c2372dd58e48b36d9aabe3f685b1. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.3 category selection and automatic unsent recovery

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.3
- Source/tag a6a4def9297ae74fcedc5619745b077c923caa0b; distribution index 86248130a44b70f2109d334203bb3a67a86b0a37.
- Read-only live shop capture disproved prior mapping assumption: item/cost arrays are visible-row indexed, callback IDs independent. Current armour category has 9 rows; add category radio selection derived from equip-slot data and wait for target row before reservation. Native fixture replays captured IDs/costs/callbacks. No live game operations were sent during inspection; updated purchase not yet live-verified.
- Persist explicit unsubmitted marker, then durable dispatch-start marker before selection. Automatically clear only known-unsubmitted records on reload/stop. Pre-callback rejection/category timeout defers the visit and resumes loop without same-round retry. Unknown legacy/sent records remain for reconciliation. One additional durable marker write per purchase; unchanged polling has zero writes/network calls.
- Add loop Pause/Stop icons and Resume on paused loop Play; native click/drag/rendering checks pass. 685 checks, native category/input/HP/score/activity/capacity fixtures, 191 localization keys/seven languages and four-font 1175-glyph coverage pass. Clean Release zero warnings/errors.
- README English/Japanese verified. yomiyasu-check: executed via=verify run=20261101T055016Z-1393e892 attempt=2 final=sha256:62e89df91d07 mode=rewrite checks=lint,diff meaning_risk=1 replay=skipped
- Anonymous public repository/icon/ZIP/source README/main and pinned indices verified at 1.0.17.3. ZIP 247069 bytes; SHA-256 a2b69d5fb990121721015ed9b5893fc68e23ad6972561e5ec73b65ef79c31f7a. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.2 startup holdings and mapped exchange selection

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.2
- Source/tag 9c422d9dc96f75ab6209cb02674046c488b31163; distribution index 95a4ee0c7f7cbc4dcf440f16f106ecc8461aa4ba.
- Initial owned snapshot runs once after plugin load/login when player and bags are ready, even if exchange is disabled. Removed owned-above-target checkbox and exclusion policy; legacy field ignored. Existing display and loop/exchange snapshots remain.
- Live warning captured Select failure with 9 visible rows, original first index 9 and 3325 addon values. Resolve displayed row mapping before reading original item/cost and selecting original index. Native regression covers this offset, hidden first product and invalid mappings. Pre-callback rejection releases unsubmitted reservations; existing uncertain records remain for explicit reconciliation. Updated live exchange not yet verified.
- Clean Release zero warnings/errors; 675 checks pass. Native shop/input/HP/score/activity/capacity/drag fixtures pass. 190 keys/seven locales and four-font coverage of 1174 glyphs pass. No new persistent writes or runtime external calls.
- README English/Japanese checked. yomiyasu-check: executed via=verify run=20261101T053024Z-f994b3eb attempt=2 final=sha256:ca1afe067c9e mode=rewrite checks=lint,diff meaning_risk=1 replay=skipped
- Anonymous repository/icon/source README/ZIP and both main and pinned distribution indices verified at 1.0.17.2. ZIP 244006 bytes; SHA-256 a0cd6a5d8e1a8d8abe2fe20fd76002dfbd5780a8201d926df94e637c377dbe45. Release notes contain update contents only.

## 2026-11-01 - Keybound Pilot 1.0.17.1 exchange list and holdings

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.1
- Source/tag 539e5658b6039732076ce3d699e9c7eaec4b3fb2; distribution index 738a80b17280155504fdc2101fcc5c77f8b23705.
- Taller exchange list with shared item icons, native drag/drop priority, checkbox filters and owned snapshot column. Totals refresh at loop start, exchange start and loop end, including available dresser/armoire contents cached only for the current login. Unknown required storage remains unknown and is skipped with owned filtering enabled. Purchase acknowledgment continues to use live carried counts separately.
- Shop validation now allows empty rows and filtered subsets while retaining item, currency, cost and index checks. Failure warnings include the stopped stage and bounded numeric shop data. The reported live stop has not been reproduced; root cause remains unconfirmed without a captured stage. No blind retry was added.
- Clean Release zero warnings/errors; 681 checks, native drag/drop/shop/capacity/HP/score/input/activity fixtures pass; 191 localization keys, seven languages, four font faces cover 1177 characters. Live exchange/storage capture remain unverified.
- README English then Japanese verified with yomiyasu; update-only Release notes. yomiyasu-check: executed via=verify run=20261101T052059Z-1c11f48b attempt=1 final=sha256:4ea44f255506 mode=rewrite checks=lint,diff meaning_risk=1 replay=skipped
- Anonymous repository/icon/ZIP/pinned index and source README verified. ZIP 244080 bytes, SHA-256 4306f00fa9f096a916fb670ef51854aa67464b8c5e3f2e7c236ea8cab2b1c738. Anonymous refs/heads/main and pinned index both confirm 1.0.17.1; the canonical /main URL still returns 1.0.17.0 from its CDN cache as of verification. Source branch and assets are updated; updater propagation may lag.

## 2026-11-01 - Keybound Pilot 1.0.17.0 automatic item exchange

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.17.0
- Source/tag 366c4b2f73950e679684787a28631224bffcf4b6; distribution index 3474d1e003a49ff57e2b8cbbeae408bb94d63855.
- Added opt-in MGC exchange below Loop controls on Auto typing: threshold, shared quantities, custom priority arrows, search and persistent zero-quantity hiding. Default priority is unlockable items, equipment, coffer. Learned quantities remain editable (0/1) but are excluded per character; unused owned copies are also skipped. Progress is stored separately for each character.
- Same-item exchanges batch the remaining target within currency, inventory and stack limits. Exact batch quantity is checked at confirmation and counted after matching currency and inventory updates. Durable reservation/receipt/checkpoint prevents automatic retries after uncertain outcomes; explicit reconciliation is available.
- Exchange visits integrate with registration and final-round return, optional navigation, pause/stop and scheduled stop. No new runtime network calls; cached catalog/UI filtering and bounded memory reads. Changed-only config saves, backups and lifecycle cleanup remain intact.
- Clean Release: zero warnings/errors; 664 offline checks, native shop/capacity/HP/score/callback/activity/fixed-row/numeric fixtures pass. 188 localization keys in seven languages and four-font coverage of 1150 characters pass. Native panel reviewed. Live NPC, exchange quantity/confirmation, travel and server acknowledgment remain unverified.
- README English then Japanese checked with yomiyasu. yomiyasu-check: executed via=verify run=20261101T045645Z-9468b235 attempt=2 final=sha256:f9c294742506 mode=rewrite checks=lint,diff meaning_risk=5 replay=skipped
- Anonymous public repository/icon/ZIP/source README/main and pinned index verified; both indices 1.0.17.0. ZIP 236249 bytes; SHA-256 4c8464094b4dcec04a44dfba2b782e2c063255cc22de1890b13c7487b1082dae. Release notes contain update features only.

## 2026-10-30 — Keybound Pilot 1.0.16.16 score history controls

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.16
- Source/tag 7bddca438dbbf06fbfd52ead0e80a0acb01d768b; distribution index b2436f8d2263368421c7747759d778d32bbf3f4d.
- Flatten score history into time/character/score rows without expandable details or a self suffix. Preserve date/page caching and old files.
- Add Record scores in Settings, default on including legacy settings. Off skips new score reads/session creation and score-recording exit waits while retaining configured exit delay and saved history. Discard uncommitted observations but preserve game identity/recorded flag through toggles to prevent duplicate results; lifecycle final capture respects the setting. Existing durable pending records still flush. Changed-only persistence and backups remain intact.
- Clean Release zero warnings/errors; 572 offline checks including 17 new recording-toggle cases, native fixtures, 152 localization keys/seven languages and four-font 1083-character coverage pass. Flat history and settings UI reviewed. README lint/diff/hash verification recorded in VALIDATION.md. Live game toggle behavior not newly verified.
- Anonymous repository/icon/ZIP/source README/main and pinned index verified; both indices 1.0.16.16. ZIP 205098 bytes; SHA-256 4d4b4ec3536b9fe70cc9e21df1ef2a8a1e2085e971ab2fe544a965133de298ce.

## 2026-10-30 — Keybound Pilot 1.0.16.15 compact settings help

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.15
- Source/tag 603885a939aaab501eb0a3c2b9d45819f2b346c7; distribution index 26671055998d827398ac6a8081591a354cedddaf.
- Unify both condition-profile switches as Use custom settings / 固有の設定を使用する in seven languages. Scale help icon radius to font size and use standard frame height in settings, reducing vertical gaps. Preserve explicit 30 px alignment beside playback buttons, tooltip behavior and fixed auto-typing rows.
- Clean Release zero warnings/errors; 555 offline checks, native HP/callback/activity/fixed-row/numeric fixtures, 147 localization keys and four-font 1073-character coverage pass. Native Japanese/English normal and condition tabs reviewed. No runtime input changes or new live gameplay verification.
- Anonymous repository/icon/ZIP/source README/main and pinned index verified; both indices 1.0.16.15. ZIP 203175 bytes; SHA-256 42f0d62e1a33ddab1067f4cdb884ddca0d44a7a2e3692d1129afee98b384ddd3.

## 2026-10-30 — Keybound Pilot 1.0.16.14 conditional input modes

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.14
- Source/tag b7dcb18813d93ec90a82888cfc3c062f18ef7658; distribution index 5cc28db995718d0873275645ee2f177f9c9435bd.
- New configurations default to background input; preserve saved choices. Input adjustment has Normal/Visual obstruction/Low HP tabs, full interval/wait/typo profiles and persisted priority. Automatically select enabled profiles; low HP uses allied content gauge below the chosen threshold (1–100%, default 50%), releases on recovery, and falls back on missing data. Tab selection only edits settings. Default priority favors obstruction.
- Show current mode below Status and keep state/target/loop/debug rows at fixed heights, with clipped full-text hover, so controls remain stationary. Preserve changed-only autosave/backups; old enabled obstruction profiles retain old intervals and freeze normal extras at migration. No new external calls/tasks; optional HP read reuses the existing content scan at at most 20 Hz.
- Clean Release zero warnings/errors; 555 offline checks, native HP/row-position/callback/activity fixtures, 147 localization keys/seven languages, four-font 1071-character coverage and native numeric edits pass. Japanese/English normal and enabled/disabled condition tabs reviewed. README lint/diff/hash verification recorded in VALIDATION.md. Actual live HP detection and automatic mode transitions remain unverified.
- Anonymous repository/icon/ZIP/source README/main and pinned index verified; both indices 1.0.16.14. ZIP 202789 bytes; SHA-256 c945fc467cd5818760462ecc3b6d97a77ef2d72d54de0fa47fcfb5574c5e756d.

## 2026-10-30 — Keybound Pilot 1.0.16.13 documentation cleanup

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.13
- Source/tag 091aad55f1e128c44e6233b69abe06d268274b89; distribution index 641d67b1f252444412300b4cede5fa7276cf1883.
- Simplify README and NOTICE; preserve usage and optional-navigation requirements. No runtime or settings changes.
- Clean Release zero warnings/errors; 493 regression checks and package metadata, canonical tabs, icon and 136 localization keys/seven languages pass. Live gameplay not newly verified.
- Public repository/icon/ZIP/source README and pinned index verified. GitHub main index is 1.0.16.13; anonymous raw main still returned cached 1.0.16.12 at verification. ZIP 193805 bytes; SHA-256 af67a3a8d229fabeb600d10b5848842889c98f76a71980270c7c23e82b21b0e3.

## 2026-10-30 — Keybound Pilot 1.0.16.12 rematching acceptance

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.12
- Source/tag 1413a79e6ef628f6ca48e5d43c64bdbb230e12c5; distribution index b62b2a6589f5775248389c103f7d5fea8f7a8514.
- Reset acceptance after the owned queue returns to Pending/Queued without a ready confirmation in the lobby, including observation during pause/input blocking. Preserve duplicate-response, loading, unrelated-duty, manual-stop and total-timeout guards. Repeated withdrawals do not advance round counters.
- Clean Release zero warnings/errors; 493 offline checks including 22 rematch regressions pass. Package metadata, canonical tabs, icon and 136 localization keys in seven languages pass. No added polling, network or persistence. Actual live withdrawal/rematch remains unverified.
- Public repository/icon/ZIP and main/pinned index verified; both indices 1.0.16.12. ZIP 196043 bytes; SHA-256 0bb53d2422b5a29cf5c98a37125b6810b2cd719100f4fed48d163b3c99557a0d.

## 2026-10-29 — Keybound Pilot 1.0.16.11 exit countdown and personal score history

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.11
- Source/tag 821a0a523b654651f6005ab560a9083f15678b25; distribution index f003df4b04eb61372a52f518db8e8525ed066c60.
- Show remaining rounded-up seconds in loop status using the selected exit delay. Rendering never redraws or changes the wait. At expiry distinguish score-recording wait from other exit blocking; hide countdown after dispatch, readiness loss or stop. Pause behavior remains unchanged.
- Remove all score display from Auto typing and stop live HUD reads. Read a numeric result only after its name matches the local character, filter self again at final capture, and display only personal history. Older mixed files are retained unchanged but their other-player rows/names are excluded from history UI and font discovery.
- Clean Release zero warnings/errors; 471 offline checks, including 12 countdown cases and revised self-only capture assertions. Native result identity/visibility/bounds, callback/activity fixtures, 136 localization keys/seven languages, four-font 1030-character coverage and UI/numeric checks pass. README lint/diff/hash verification completed. Live gameplay countdown and score extraction remain unverified.
- Public repository/icon/ZIP/source README/main and pinned index verified, both indices 1.0.16.11. ZIP 195515 bytes; SHA-256 3520f4578463c8b25dd7b74f693cce909371c2a3e538235f72ac9f0a0c2148d1.

## 2026-10-29 — Keybound Pilot 1.0.16.10 randomized exit wait

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.10
- Source/tag f585b26d3d123a3f28f11936ffb6f08f0b16df93; distribution index 96b4feb3d1e0a790a42344b30582f4aeaf9201f5.
- Exit wait uses independent minimum/maximum fields, 0–60000 ms. Existing fixed value remains both endpoints through nullable fallback. Draw inclusive delay once on readiness, retain it across polling/score wait/pause, redraw on range edit or readiness reacquisition; equal endpoints are fixed. Preserve score-wait overlap, stop and single-exit guards.
- Both fields participate in changed-only autosave, validation, retry restoration and lifecycle flush. No additional network, polling, tasks or history writes.
- Clean Release zero warnings/errors; 459 offline checks including 19 added range/RNG/migration/persistence cases. Native fixtures, 133 localization keys/seven languages, four-font 1030-character coverage, numeric interactions and Japanese/English settings render pass. README lint/diff/hash verification completed. Actual live game timing remains unverified.
- Public repository/icon/ZIP/source README/main and pinned index verified, both indices 1.0.16.10. ZIP 194647 bytes; SHA-256 c2365dcebb3d0964cf63e219fc36a6cccf8055fd4523319f1083b01fa61affca.

## 2026-10-29 — Keybound Pilot 1.0.16.9 configurable exit wait

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.9
- Source/tag e6e126a012303f64b2d3a5daeb9959ca96d63dfb; distribution index 478d354faf5faa7d351e0dad197f086aa3d9378a.
- Add Settings → Loop → Wait before exit, 0–60000 ms, default 0, drag/double-click control and information tooltip. Measure from the actual enabled exit button after results, alongside the bounded score-recording wait rather than after it. Pause prevents exit, Stop clears pending exit, loss of readiness/loading restarts the timestamp, runtime edits use the original readiness time. Existing single exit/confirmation and finish-current-run behavior retained.
- Configuration includes the field in snapshots, validation, retry restoration and old-config default; existing changed-only autosave and lifecycle flush preserved. No extra network, timers, tasks or history I/O.
- Clean Release zero warnings/errors; 440 offline checks including 25 new state/configuration cases. Native score/callback/timer fixtures, seven languages (133 keys), four-font 1028-character coverage, numeric editing and Japanese/English settings rendering pass. README lint/diff/hash verification completed. Live gameplay exit timing remains unverified.
- Public repository/icon/ZIP/source README/pinned index verified. GitHub main index also confirmed at 1.0.16.9 through connector; anonymous raw main initially cached 1.0.16.8. ZIP 193067 bytes; SHA-256 4db8959cb6157ad18be11f8e6770380d5c6147ef357754ef123d99541250cd39.

## 2026-10-29 — Keybound Pilot 1.0.16.8 cancellable stop and score history

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.8
- Source/tag 4ddb88140283459c6ae17f088d39ccef913a93d0; distribution index 503e63c135230fb4506a995b08de97f6f4301ceb.
- The finish-current-run button toggles to Cancel scheduled stop and can resume the planned loop without interrupting the current game or changing pause/count state.
- Add personal live score display and date-selectable local result history. Read installed KTG HUD/result nodes at 4 Hz, retain only visible name/score pairs, preserve unavailable values as null, wait briefly for result rows before loop exit. Game text 17865 limits displayed scores to first-place and self; live ally scores have no verified data source and are not implemented. Abbreviated names are not guessed as self.
- Date-partitioned immutable result files, bounded background writer, durable session/result journal for reload recovery, three attempts then explicit retry, logout/normal shutdown flush. One cached 50-result history page, no unchanged redraw I/O and no network. No diagnostic logging was re-enabled.
- Clean Release zero warnings/errors; 415 offline checks. Native score-node fixture, callback/timer fixtures, seven-language completeness (130 keys), four-font 1020-character coverage, native UI rendering and numeric interactions pass. README English/Japanese lint/diff/final-hash verification completed. Live game score extraction and animation timing remain unverified.
- Anonymous public repository/icon/ZIP/source README/main and pinned index verified, both indices 1.0.16.8. ZIP 191089 bytes; SHA-256 cdeac0337fd92799d8b435effbcdf95eb2dab2df8c31d017adf752a9f88191a8.

## 2026-10-29 — Keybound Pilot 1.0.16.7 finish-current-run control

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.7
- Source/tag b09ac4d558589aa5cf2fae090a88ee6c86babd83; distribution index 29c95ef80f4261461ef0796f85eda183ab3eb313.
- Add “この周回で停止” / “Stop after this run” to the right of Loop, with pending indication and disabled repeat request. Keep current typing/results/exit flow, then complete on lobby return without another queue. Pre-dispatch requests suppress new queue; already requested entry finishes one run. Preserve configured count; pause/resume retains request, new loop/manual stop clears it. Transient state, no additional persistence/network/polling.
- Clean Release zero warnings/errors, 365 offline checks including 16 new loop-state cases. Native callback/timer fixtures, seven-language/four-font 975-character coverage, numeric interactions and Japanese normal/pending button layout pass. README lint/diff/verify completed. Live gameplay transitions remain unverified.
- Public repository/icon/ZIP/source README/main and pinned index verified; both indices 1.0.16.7. ZIP 173094 bytes; SHA-256 156809016e8983e196d9f96f0ddb81ccaf32b8a8f728cd0350027a3add13c633.

## 2026-10-29 — Keybound Pilot 1.0.16.6 dedicated inactivity fix

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.6
- Source/tag 5d851d1c3608d01f710dce6cffd0784b2ff9b558; distribution index d909bf197f2681bfc1bffdb858f748741d2fb66c.
- User confirmed forced inactivity exit after about 1–2 minutes with 1.0.16.5 loaded. Saucy comparison (PunishXIV/Saucy ec18e30459c1ad3b1a42fec53fc2e1e99471043d, BSD-3-Clause) exposed dedicated input-agent counters separate from InputTimerModule. Independently inspected installed client: agent 398, HUD owner at +0x28, two floats at +0x50/+0x54, 60-second withdrawal branch and repeated-key restoration between counters.
- Reset both dedicated counters on existing 3-second schedule and successful answer submission in both modes. Validate agent/HUD identity, shared UI owner and finite nonnegative values. Retain general/device timers; remove redundant OS/window mouse pulses and their success dependency. Debug shows dedicated idle/key-history counters and reset status. Preserve territory/loading/pause/stop/result guards. README/NOTICE credit Saucy and contain its full BSD notice.
- Clean Release zero warnings/errors; 349 offline checks; native callback, generic timers and dedicated-counter fixtures pass. Dedicated fixture reproduces the old 60-second failure and survives a three-minute periodic/submission/repeated-key replay after the change; invalid owners/values/nulls and stopped lifecycle do not write. Seven languages, four font faces, 964 characters; numeric interactions pass. Removed eight obsolete pulse scheduling checks. README lint/diff/final hash verify completed.
- Anonymous public repo/icon/ZIP/source README/main and pinned index verified. Both indices 1.0.16.6. ZIP 171521 bytes; SHA-256 770c4b3b47ffeccd3dc26fed410e798ab457b1a3cce304c0584d2de54e589a28.
- Live play after this fix remains unverified. Static/native inspection establishes the missing dedicated timer and threshold; offline replay is not a live gameplay result.

## 2026-10-29 — Keybound Pilot 1.0.16.5 visual obstruction and background activity

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.5
- Source/tag 0637d487c5e95d8ce4eb7b9864f79bc71e47aea0; distribution index 15d862083d492bcc33f0839ca4392f316bf1aa8a.
- Add Visual obstruction section under Input adjustment: default-on unseen-prompt exclusion preserves prior observations; separate interval defaults off, 150–250 ms, adjustable 20–5000 ms, applied for Status 5348/5472 including visible portions. Shared by normal and background input. Persist through changed-only 60-second saves and lifecycle flush.
- Compare AutoKeyboundBrawler 429937e6d8ced7d26a9df57a98aa5590618fc4fe. Add independently implemented process-validated game mouse notifications, zero-distance OS input and controller/mouse timer resets. Periodic attempts every 3 s; window/OS routes rate-limited 3/5 s. Answer submission retains immediate timer reset. Debug separates timer values from notification acceptance. Attribution updated; no code copied.
- Clean Release zero warnings/errors, 357 offline checks, native callback/device-timer fixtures, seven-language/four-font 962-character coverage and numeric interaction checks pass. Reviewed Japanese/English settings render. README lint/diff/verify completed; detected new values match implemented bounds and submission behavior.
- Anonymous public repository/icon/ZIP/source README/main and pinned index verified: both indices 1.0.16.5. ZIP 168385 bytes; SHA-256 d23d8973af03c4e9dab56ea472f062cb540f2f5c1b71d65bcec6d3f4691ad798.
- Live visual-effect duration, background game notification consumption, zero-motion OS behavior and server inactivity removal remain unverified. The user-reported forced exit is not claimed resolved solely from timer reset or API acceptance.

## 2026-10-29 — Keybound Pilot 1.0.16.4 follow-up audit

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.4
- Source/tag ea2e4fae95b30db9ad9a80dfee1e09e39824b67a; index 09eb43946d5ffe6ff3dc539f552590d9c87a827f.
- Typo submissions require input focus before cleanup; normal submissions retain acknowledgment observation without forced focus. Block auto-start/readiness/final dispatch for both zone-loading conditions. Reviewed settings changes, resume and target identity; no speculative behavior changes elsewhere.
- Clean Release zero warnings/errors and 328 offline checks pass. Three added regression checks distinguish normal vs typo post-submit focus needs. Live wrong-answer focus/zone transitions remain unverified. Previous background inactivity-removal report is still not confirmed resolved.
- Public repo/icon/ZIP/source README/pinned index verified. ZIP 161339 bytes; SHA-256 c3243c5450cb0ab8c44e033dd7d28cef9cf5f343b50d0ca49f5e9d896d60b96f. Main raw index initially cached 1.0.16.3.

## 2026-10-29 — Keybound Pilot 1.0.16.3 activity reset and diagnostics

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.3
- Source/tag a8ed2deea42de5373fabbb3dc297cf9a1355a8b6; index 2e94711bd720596f897e07db0e1ef7a1db9733f7.
- Reset activity on each successful answer dispatch in both modes, excluding IME confirmation. Read back fields to verify reset; successful submission restores failed periodic protection and coalesces next periodic write. Cached debug timers/limit/reset result/count/age/territory/status at most 4 Hz only while open with debug enabled. No new disk/network activity.
- Clean Release, 325 offline checks, native callback ABI and seven-language/four-font 919-character coverage pass. Continued background inactivity removal reported; root cause and live effectiveness remain unconfirmed. Client timer resets are not proof of server activity.
- Public repo/icon/ZIP/source README and pinned index verified. ZIP 160888 bytes, SHA-256 4ec08ed0b7d88e131489b8f58c2e44f211eb58f89c9aae4c252b82befd2ec1e3. Main raw index initially cached 1.0.16.1.

## 2026-10-29 — Keybound Pilot 1.0.16.2 audit

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.2
- Source/tag 985dd325b1da39604ae684c531c3dbf76ac31eed; index 52152034f7d0113effa13795b862e2f5ef04b20c.
- Fixed premature NoProgress stop after a consumed answer when target survives: observe empty input, preserve post-submit delay and continue. Unconfirmed answers are not automatically retried. Reviewed typing/loop/activity/persistence flows. 315 offline checks and native checks passed, clean Release; live game not verified.
- Public ZIP 157787 bytes, SHA-256 a42999a1ed28b72fc8e8d2fbb1ed2cd78e4afa3dd7cf1882a2d1107ec8ff0082 verified with public source/icon and pinned index. Superseded by 1.0.16.3 in the same task.

## 2026-10-29 — Keybound Pilot 1.0.16.1 background submit and activity

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.1
- Source/tag: f5411ba93864f97f931c71cc50d041787e51277a. Shared index: 82904d4740eacda178e680dcfbf8f6dce6035434.
- Replace background keyboard Enter with validated dedicated input Enter callback, preserving raw/evaluated text, event kind and ClearText result. No OS fallback. Retain activity session on input errors; manual pause/stop/Escape, results, exit and lifecycle end it. Stop stays enabled and retained activity is displayed. Keep ten-second updates and three-failure bound.
- Clean Release zero warnings/errors; 310 offline checks plus fabricated native callback ABI/ownership/argument/cleanup tests pass. Seven-language/four-font coverage (906 characters) and numeric UI checks pass. Live inactive/minimized submission and prevention of inactivity removal remain unverified; suspected previous NoProgress-to-activity-stop chain is not a confirmed live trace.
- Public repository/icon/ZIP/source README and pinned index verified. ZIP 157352 bytes; SHA-256 a997caaf8d87cc48dd0927ef50380a890842eaffd8a2adaa2a2c8fcad4abad69. Main raw index initially cached 1.0.16.0.

## 2026-10-29 — Keybound Pilot 1.0.16.0 settings and ranges

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.16.0
- Source/tag: aea933e7f9f3bc1163f4c9ababe2bc8ef9139ead. Shared index: 2dceff2126523f30994771d57105f297fe719d9c.
- Background/auto-start/debug controls above Input adjustment, scoped information-icon tooltips, separate min/max rows. Post-submit waits and typo counts sampled inclusively; endpoint edits do not change the other endpoint. Legacy fixed delay and N±5 typo ranges retained via fallback, including persistence/retry.
- Clean Release with zero warnings/errors, 306 offline checks, four-font 897-character coverage, seven-language native rendering and numeric interactions pass. Settings preview uses the production SettingsPanel. Live game behavior not tested in this update.
- Public repository/icon/ZIP/source README and both main/pinned index verified at 1.0.16.0. ZIP 155687 bytes; SHA-256: 7b27b91897352d43f9d5f806ffd24f4a564a2214fca6c74076c1de66bbe84853.

## 2026-10-29 — Keybound Pilot 1.0.15.0 background mode

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.15.0
- Source/tag: 72d3b5d3d6f47cdce967f2e32f0b476842429dd8. Shared index: 557369811924eebebe31b9b3154cf3217657a5bc.
- Optional Background mode (default off): internal converted Unicode text delivery, exact Red XIII, simulated romaji intervals/confirmation waits, final game-local Enter without OS fallback. Preserve target/visibility/prohibition/pause/clear/typo/delay guards. Mode changes stop playback; foreground-only Escape. Loop can progress in background.
- Clean Release, 284 offline checks and seven-language/four-font (887 glyphs) native rendering/numeric interactions pass. Live non-active/minimized gameplay, game acceptance and loop behavior remain unverified. No actual game input performed.
- Public repository/icon/ZIP, source README and commit-pinned index retrieved and verified. Main raw index initially cached 1.0.14.0. ZIP 151667 bytes; SHA-256: 37ea2f4f6e73aaea5d1a1ddd0aa7ffc615f4939843c44a6fd49950d358ac5c9a.

## 2026-10-29 — Keybound Pilot 1.0.14.0 input adjustment

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.14.0
- Source/tag: 5fdc756e354214d0951350471f8317bff35a1163. Shared index: cdc8df09d4783edc092f0669101aaabf8be4f438.
- Input adjustment groups key intervals, post-submit delay and optional typo submission (default off, interval 20). Intervals draw N±5, minimum 1; count answer submissions only. Preserve target identity, IME verification, pause/focus/prohibition gates, settings persistence and cleanup after wrong answers.
- Red XIII uses katakana prefix confirmation followed by IME-off exact uppercase XIII. Verify prefix and final spelling; never send prefix Enter without active composition. Preserve seen-prompt gating.
- Clean Release (zero warnings/errors), 252 offline checks, seven-language/four-font glyph coverage and native numeric interactions pass. Live game typo penalties, IME behavior and new settings UI remain unverified; no real keyboard events sent.
- Public repository/icon/ZIP, main and pinned index retrieved; hash/CRC/manifest and bilingual README verified. ZIP 147555 bytes; SHA-256: b6761fb27a7d9bd8112d57e3aa84bbffcf9609d277f13c625904e29e9ca092c3.

## 2026-10-29 — Keybound Pilot 1.0.13.2 interval endpoint fix

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.13.2
- Source/tag: d1f6d7c03921aceba5dea273631c20c66143e643. Shared index: 884797250c90c23b9dced97ef341a56cc4452b30.
- Editing maximum no longer lowers minimum; editing minimum no longer raises maximum. Clamp only the edited endpoint against the existing other endpoint. Preserve changed-only delayed persistence.
- Clean Release (zero warnings/errors), 214 offline checks pass including six endpoint regressions. No live game keyboard events sent. Public repository/icon/ZIP and pinned index retrieved; hash/CRC/manifest/README verified. Main raw index temporarily cached 1.0.13.1 during initial verification.
- ZIP 142886 bytes; SHA-256: 3d413f509833735fd1e6b678b8dcece55decf6ce8f4c0e48c9c976af91056cd3.

## 2026-10-29 — Keybound Pilot 1.0.13.1 UI and bilingual README

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.13.1
- Source/tag: 7b57095bd9169edcf16e7780b97679c6637ccd42. Shared index: bb44862a47cb4bfe2a196992b389307f33176987.
- Separate normal transport and loop controls; hide run-count label, place labeled Loop below numeric field, hover help next to Stop, optional persisted debug display, native drag/double-click numeric editing. Diagnostic UI/commands and runtime capture disabled; backend retained.
- English-first/Japanese-second user README; remove obsolete history and developer-only explanations, retain required attribution in README/NOTICE.
- Clean Release, 208 offline checks, seven-language/four-face offscreen font coverage and numeric input interaction pass. No live game input performed. Public repository/icon/ZIP and commit-pinned index retrieved; ZIP hash/CRC/manifest and source README text verified. Main raw index briefly cached 1.0.13.0 during CDN propagation.
- ZIP 142763 bytes; SHA-256: 1d92b71ff8421a4864786945779a8020b9e1dcde2dc82f0e814954a51eca7120.
- Supersedes 1.0.13.0 published earlier this session (source 9077d2589ddadecaeaf7bd119bc532793d302d15, index a59d872eefeb840c4806d07e5dcd4468b5afcc37), with reader-focused bilingual documentation. Runtime unchanged from 1.0.13.0.

## 2026-10-29 — Keybound Pilot 1.0.12.0 keyboard entry confirmation

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.12.0
- Source/tag: 95bfead55a4272047589581d43da84649e7e94f8. Shared index: fef607e07dbc91af4d46abe415fee43603a9192a.
- Match localized Addon 17826 keyboard warning in SelectYesno and click ready Yes once per round, only during active loop entry wait in the Square. Respect pause/loading/foreground/unrelated queue gates; no arbitrary dialog confirmation.
- Clean Release, 205 offline checks pass; native live confirmation unverified. Public repository/icon/ZIP and pinned index retrieved; ZIP hash/CRC/manifest verified. SHA-256: b2d79375c70b46dd9a09a027602886d4c2d3bd85311167893f470da7fe27b537.

## 2026-10-29 — Keybound Pilot 1.0.11.0 reception NPC loop

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.11.0
- Source/tag: bcc289b77cc7d57ff3365be1b035f86d16058753. Shared index: e029515b071d7b038ae2dd4462c100c8bc6d4729.
- Identify reception NPC 1058751 in the Square, approach and interact once, then use dedicated KTGEnterDialogue entry button. Remove regular Duty Finder selection. No direct queue fallback.
- vnavmesh is OPTIONAL: within three-unit range, interact without IPC; farther away, loaded vnavmesh supplies walking, otherwise stop with loop error. No required dependency in packaged manifest or index. Cancellable pathfinding, owned movement, pause/stop/logout/unload cleanup and bounded preparation retained.
- Clean Release, 198 offline checks and four-font/821-glyph coverage pass. 79 keys in seven languages. Live walking, interaction and registration remain unverified; public prerelease.
- Public repository/icon/ZIP and pinned index retrieved; ZIP hash/CRC/manifest verified. SHA-256: 2ffe74890eda01fc840585f3854fabade1f71643bc3b0f80b9f7f86d5cb4bc11.

## 2026-10-28 — Keybound Pilot 1.0.10.0 UI queue preparation

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.10.0
- Source/tag: f4c0b592742c763b8c9ebf6da21e59163bc25739. Shared index: a4ee37c1d1009a41d91e2d4ee10ed3df8a6ae60a.
- Remove direct QueueDuties request after reported immediate 90002. Use an independently implemented UI preparation/selection/join sequence conceptually referenced from ffxivcode/AutoDuty; attribution and no-code-copy scope in README. No root license found in inspected reference repository.
- Verify target ID, single selected duty and displayed name before joining. Latch selection/join attempts; pause/loading/foreground/stop gates and timeout remain. No direct-request fallback. Special-duty UI support and successful elimination of 90002 remain unverified.
- Clean Release, 194 offline checks pass. Public repository/icon/ZIP and pinned index retrieved; ZIP hash/CRC/manifest verified. SHA-256: 0d7722c3c842635ab127a59b870eb42d4ec6c113e26dc49a93481fdcda6ecdfb.

## 2026-10-28 — Keybound Pilot 1.0.9.0 cursed gaze

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.9.0
- Source/tag: aa545eb2f5584935eeac58c928ca3f1a7532a7e3. Shared index: 2a260898fce0501eb7ed538b1f9004bd5cd25835.
- Add four-second pause after inferred late completion of cursed gaze. Track cast identity as well as progress; early interruptions/despawn do not trigger, overlapping casts extend the deadline. Disabled input continues to block typing after four seconds.
- Clean Release; 191 offline checks pass. Four seconds is provisional, not a measured effect duration. Live avoidance remains unverified; public prerelease.
- Public repository/icon/ZIP and pinned index retrieved; ZIP hash/CRC/manifest verified. SHA-256: c7b55d9c5765da3d7332c67da52a35bcc2fdd2e0e369c618d8c2868b3850aefc.

## 2026-10-28 — Keybound Pilot 1.0.8.0 IME recovery

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.8.0
- Source/tag: dca7ab0be40e2be34b4da0b6da6b01a5e9da6ebd. Shared index: 8ec2ba1513af233b7f30e00f33643223d88807ad.
- IME failures clear input with physical Backspace, confirm empty composition/input, then prepare a fresh answer. Existing focus, prohibition, manual pause and bounded deletion remain.
- Clean Release, 184 offline checks pass. Live recovery unverified; public prerelease.
- Public repository/icon/ZIP and pinned index retrieved; ZIP hash/CRC/manifest verified. SHA-256: cc5c72b160593c08e0fe95e9c35ab2b21ad4f08f47580a24091f4c488f7ddc19.

## 2026-10-28 — Keybound Pilot 1.0.7.0 counted loops, optional logs and usage help

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.7.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.7.0/KeyboundPilot-1.0.7.0.zip
- Source/tag `abd6b6d67e045dc2362d37949ea8ea98b9b6e2e7`; ZIP 132308 bytes; SHA-256 `d52e7d88084d36af744568c2e0bec8b3146dbad54550be035c15b40d0b79af1c`.
- Add a separately started, counted queue/play/leave loop with progress, pause/resume and stop controls. Requests and confirmation clicks are bounded and are not replayed on uncertain outcomes. Unrelated queues are not taken over; stopping does not cancel an existing queue.
- Diagnostic logging is configurable and defaults off, including old-config migration. Disabled diagnostics skip capture and create no files. Active automatic typing refreshes target-content client activity timers at most once per ten seconds, without sending movement or extra keys. Manual pause/stop/departure disables this refresh.
- Installer description and README now explain purpose and simple normal/loop usage. Remove the gameplay-log development banner from UI; retain operational guidance and separate validation documentation.
- Clean Release: zero warnings/errors; 181 offline checks pass. Native background rendering verifies 810 glyphs on four CJK faces, all seven languages and production controls. 78 localization keys and byte-identical canonical tabs verified. Actual repeated games, native result/entry actions and idle-ejection prevention remain unverified; public prerelease, draft=false.
- Public repository and icon HTTP 200 (image/png); downloaded ZIP SHA/CRC/eight files/manifest/version/URLs verified. Shared index commit `292825760b326fc647a0fe1548a09c7e92831fdd`; anonymous main and pinned index both serve 1.0.7.0. All 14 unrelated entries preserved (15 total).
- Source/index/state via GitHub connector; unsupported Release/assets via authenticated standard Roxyz0501 CLI. Installed DLL/configuration and modified local shared repo.json preserved. No captured logs, input strings, game binaries, native inspection artifacts or personal paths published.

## 2026-10-28 — Keybound Pilot 1.0.6.0 nearest moving target and post-submit delay

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.6.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.6.0/KeyboundPilot-1.0.6.0.zip
- Source/tag `615dae42166dfe91c06bdde3dfaeee3e6016eee1`; ZIP 123,122 bytes; SHA-256 `a5c1a4145cc77a57d906b9da763a5c07b960fc4e66ec106cedec98fe0815e3c9`.
- Select observed support/barrier prompts first, casting enemies second, then the closest moving eligible target, then other slots. Motion uses accumulated two-pixel coordinate changes with a two-second window. Closest is the screen-front (larger projected Y) approximation, not world-space distance. In-flight typing is retained.
- Add BetweenWordsMs, default 0, range 0–60000 ms, to seven-language settings and changed-only persistence. Start its deadline at game answer submission; IME Enter, per-key interval and unchanged-answer timeout remain separate. Diagnostics add configured delay and current entity ID only.
- Clean Release zero warnings/errors; 139 offline checks pass, including priority, movement, timing boundaries, old-config migration and new-setting persistence. Native background rendering verifies 776 glyphs across four fonts and seven-language labels/controls. 64 localization keys and canonical shared tabs verified. Updated live game behavior remains unverified.
- Anonymous public repository/icon/ZIP HTTP 200; image/png icon; downloaded ZIP SHA/CRC/eight files/manifest/version/URLs verified. Release prerelease=true, draft=false.
- Shared index `2f1beaa8333506c5a248b66ec1c94f80464d4859`: pinned public index and connected main both 1.0.6.0, full contents verified; all 14 unrelated entries preserved (15 total). The unqualified raw main URL still served 1.0.5.0 from cache at the first verification.
- Source/index/records via GitHub connector; unsupported Release/assets via authenticated standard Roxyz0501 CLI. Installed DLL/configuration and modified local shared repo.json preserved. Captured logs, input strings, native inspection artifacts, host libraries and personal paths excluded from publication.

## 2026-10-28 — Keybound Pilot 1.0.5.0 observed-prompt filtering

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.5.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.5.0/KeyboundPilot-1.0.5.0.zip
- Source/tag `968b743b42a5fb604ff9f1eb1938c67ac87fb6c2`; ZIP 119,672 bytes; SHA-256 `96095ff094520380a6dbede52d291ef2e814423daea3d0ef757e7ade6070d359`.
- Require actual text-node display before admitting a candidate. Remember entity/reading pairs while temporarily concealed; invalidate on replacement/despawn/content reset. Distinguish temporary text hiding from target disappearance. Visibility history is bounded to current slots; diagnostic additions are entity/visibility booleans only.
- Historical recordings lacked child text visibility, so no retrospective first-visible time is asserted. Read-only native display mapping is locally inspected and fails closed on unmatched root/entity/reading; live mapping remains unverified.
- Clean Release zero warnings/errors; 126 offline checks pass. Existing 1.0.4.0 phase/control/priority/IME/font corrections retained. 61 UI keys x 7 languages and canonical tabs verified.
- Anonymous repository/icon/ZIP HTTP 200; image/png icon; ZIP hash/CRC/eight-file manifest verified. Release draft=false, prerelease=true. Public raw main and pinned index `cd628d15f5c2c3d820e7e7d77dff55bdb977950b` both 1.0.5.0; 15 entries and 14 unrelated entries preserved.
- Source/index/records via GitHub connector; Release/assets via standard Roxyz0501 CLI. Captured recordings, input strings, native inspection output, host libraries and personal paths excluded. Installed configuration/DLL and modified local repo.json preserved.

## 2026-10-28 — Keybound Pilot 1.0.4.0 phase continuity and input corrections

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.4.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.4.0/KeyboundPilot-1.0.4.0.zip
- Source/tag `8943197248e0cbaf6d7cac152ec88e9de7093b72`; ZIP 116,336 bytes; SHA-256 `89dc57713caaa0ff75250754d31829780c0a627c6c63069c19ea253672e64b12`.
- Preserve automation across phase/focus transitions; rate-limit focus reacquisition and stop at results/exit. Immediate Start/Resume, geometric Play/Pause/Stop controls and window retention. Support-kind prompts precede casting enemies. Disappearing targets trigger physical Backspace cleanup before the next answer.
- For hiragana vu, request physical F6 once before IME commit and compare vu script/Unicode variants without accepting unrelated readings. Record answer-check categories only. Dynamic glyph coverage, batched four-face font replacement and loading/error handling added.
- Clean Release zero warnings/errors; 114 offline checks plus 3 local replay checks pass. Native background ImGui rendering: 764 characters on four fonts, seven languages, production symbol controls. 61 localization keys x 7 languages; canonical trailing tabs retained. Updated live gameplay and exact reported glyph appearance remain unverified; the specific IME text difference was not captured.
- Anonymous public repository/icon/ZIP HTTP 200; image/png icon; downloaded ZIP SHA/CRC/eight files/manifest/version/URLs verified. Release prerelease=true, draft=false.
- Shared index `89cf20b8bf88f6d20c2c6a24917249d3e879cffa`: public raw main and pinned index version/URLs verified, 15 entries; all 14 unrelated entries preserved.
- Source/index/records via GitHub connector; Release/assets via authenticated standard Roxyz0501 CLI. Installed DLL/configuration and modified local shared repo.json preserved. Captured logs, input strings and detailed per-game records are excluded from publication.

## 2026-10-28 — Keybound Pilot 1.0.3.0 startup focus and resume

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.3.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.3.0/KeyboundPilot-1.0.3.0.zip
- Source/tag `8481e4cbe36f245e45a5eb1fa97c424aca17dc95`; ZIP 111,804 bytes; SHA-256 `a8b48bb665613863bc16d17ef5a75f70d1e8082c42ec38ae4553ed8734e5e16c`.
- Correct startup focus gating: honor arming before UI-capture checks, wait for disabled input, protect another active text editor, activate the dedicated addon and focus its edit node, and observe the last focus attempt before failure.
- User-requested AutoStart defaults true and is configurable/persisted. One automatic start per content entry when input and words are ready. Manual/error stops do not auto-restart; the Resume button re-arms and reacquires focus. Existing hiragana IME mode is preserved.
- Existing wave support, cast priority, user-selected four-second jammer wait and expanded diagnostics remain. Added control-gate/focus-request diagnostics without saving input text. Revised native input/IME/focus success remains unverified in live gameplay.
- Clean Release zero warnings/errors; 89 offline checks and 3 local replay checks passed. 55 UI keys x 7 languages; canonical trailing tabs retained.
- Public repo/icon/ZIP HTTP 200; icon image/png; downloaded ZIP SHA/CRC/manifest/version/URLs verified. Release prerelease=true, draft=false.
- Shared index `6c787c7680b4a2381b2707357305d6449df102ae`: public main/pinned both 1.0.3.0, 15 entries; all 14 unrelated entries preserved.
- Source/index/records via GitHub connector; Release/assets via authenticated standard Roxyz0501 CLI. Installed DLL/configuration and modified local shared repo.json not replaced. Captured logs and detailed per-game statistics are excluded from new publication records.

## 2026-10-28 — Keybound Pilot 1.0.2.0

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.2.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.2.0/KeyboundPilot-1.0.2.0.zip
- Source/tag `25deb02b2bbb69743b62d0b38af7a841b15a96b7`; ZIP 108,267 bytes; SHA-256 `0f53bc9bc10ea98d72c11248e755b3a97bea06f367974357e03ab05e8d6b75f3`.
- Japanese IME input, automatic dedicated-field focus, tilde support, next-word cast priority and user-requested four-second jammer wait implemented. Revised native keyboard/IME behavior remains unverified in live gameplay.
- Diagnostic limits expanded to 64 MiB/session, 256 MiB total and 120 minutes; UI delta encoding added. Captured logs are excluded from distribution.
- Release build: zero warnings/errors; 69 offline checks passed. 53 UI keys across seven languages; canonical trailing tabs retained.
- Public repository/icon/ZIP returned HTTP 200; icon image/png. Downloaded ZIP hash/CRC/manifest verified. Release is public, prerelease=true, draft=false.
- Shared index `ac3f2044be9580e59c3a0dd3b995f5ffae70f35b`: public main and pinned versions both 1.0.2.0; 15 entries with all 14 unrelated entries preserved.
- Source/index/state via GitHub connector; Release/assets via standard Roxyz0501 CLI. Installed plugin/configuration and modified local shared repo.json were not replaced.

## 2026-10-28 — Keybound Pilot 1.0.1.0 gameplay diagnostics

- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.1.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.1.0/KeyboundPilot-1.0.1.0.zip
- Source/tag `e564cc6a77a71512e372d814bdd6f6fa011dfbfb`; ZIP 96,968 bytes, SHA-256 `b2775a937d2e3aa0ed146c03ce79c86f92a9db693f3ac008d3d1e9a294cf1504`.
- User reports no actual typing. This remains open. Added automatic content-only diagnostics independent of auto typing for manual gameplay: dedicated KTG arrays/UI, 100ms sampling, changed-only JSONL deltas, JST daily files, up to 64KiB buffered / 2s flush, 30m / 8MiB per session / 32MiB total / 1000-file cap. Logout/unload flush. No uncertain append replay, no deletion or external upload. No chat, player names, input text or raw key records.
- Static native inspection found the duplicated UI structure and required Enter submission; changed the reader to dedicated KTG arrays and added one physical Enter after each completed word. No live success claimed. Cast priority and typing-prohibition rules await actual gameplay logs; unknown fields stay unnamed.
- Clean Release 0 warnings/errors; 41 offline checks, 49 keys x 7 languages, canonical trailing tabs byte-identical, original icon retained. Public repository/icon/ZIP HTTP200 (icon image/png); anonymous ZIP digest/CRC/manifest verified.
- Shared index `1542050bc9945469cba124f8f2658b694962cb16`: main/pinned 1.0.1.0, 15 entries, all 14 unrelated entries preserved. Release prerelease=true, draft=false.
- Published under explicit user request and standing authorization. Connector for supported source/index/state operations; standard Roxyz0501 CLI for unsupported Release/assets. No installed DLL/configuration overwritten. Real gameplay logs have not yet been collected by this agent; the user must update and play once.

## 2026-10-28 — Keybound Pilot 1.0.0.0 initial public preview

- Repository: https://github.com/Roxyz0501/KeyboundPilot
- Release: https://github.com/Roxyz0501/KeyboundPilot/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/KeyboundPilot/releases/download/v1.0.0.0/KeyboundPilot-1.0.0.0.zip
- Source/tag: `e954d15197b0560979bf16bd9188ae639ad7d380`. ZIP 81,820 bytes, 8 files; SHA-256 `6e0091da5250e36520c6b2f14771a12404245cf7d659e751041f39dae46e3e28`; public download and GitHub asset digest match. Release draft=false, prerelease=true.
- Sends Windows scan-code keyboard down/up events (no paste, WM_CHAR, text-field writes or direct game callbacks). Config bounds 20–5000 ms, default 80–150 ms, inclusive random delays; equal bounds fixed. Explicit start, three-second arming, Esc/focus/foreground stop. Current-word presence rechecked before send. No entry/requeue/reward automation.
- Clean nonincremental Release: 0 warnings/errors. 29 offline scheduler/persistence checks pass; tests send no real keys. 37 keys × 7 languages checked; canonical trailing-tab code byte-identical. Original 512×512 keyboard/clock icon visually checked; source JSON/project/packaged manifest retain RepoUrl and IconUrl; Apache-2.0 and notices packaged.
- Live KTG word capture, input focus, physical key recognition and seven-language in-game rendering are unverified. The README, manifest, Release notes and index explicitly identify this experimental limitation. Publication was explicitly requested by the user; no installed DLL or production config changed.
- Repo/icon/ZIP anonymous HTTP 200, icon image/png. Shared index commit `296146236770bf77dc09f9477b701f7421ba01eb`: main and pinned URLs show KeyboundPilot 1.0.0.0, 15 total entries; all 14 prior entries preserved.
- Connector used for supported source/index/state operations. CLI used only for unsupported repository creation and Release/assets; standard authenticated account Roxyz0501 verified. Existing modified local shared-index files were preserved; the published index snapshot is stored in this task's artifacts.

# Shared repository publication state


## 2026-10-28 — BGMPlayer 1.2.0.0 seek controls

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.2.0.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.2.0.0/AetherRadio-1.2.0.0.zip
- Source/tag: `88409dca83e0b24fb23f0fad14c2c0e49b445e23`; ZIP 1,550,871 bytes, 15 files; SHA-256 `8213E7D455EAE57590DBE90A17CA20168965A55269E932A4FE5F70D00C93B77E`.
- Main and mini seek bars display sample position/duration and commit on release. Restarting a track cancels stale drag state. Single-stream Ogg music decodes in memory with NVorbis 0.10.5 and NAudio 2.2.1 output; unsupported formats retain native playback with disabled seek. Both MIT notices and three dependency DLLs are packaged. No game audio is exported/distributed.
- Windows default output is independent of game BGM/master/mute/background settings; README, settings and release notes disclose this. SE/voice/environment and saved game settings are unchanged. Existing local BGM ownership/muting/restoration remains; no game-packet API added.
- Clean Release zero warnings/errors; 267 managed / 307 installed-data checks and 97 isolated ImGui checks pass. Installed rest-area BGM, 闘う者達 and 更に闘う者達 produce nonzero decoded PCM after seeking; final-page granule mismatch fallback, EOF looping, async cancellation/cleanup and zero seek-setting writes tested. Native audible output/restoration remains unverified; public preview.
- One loader plus one replaceable pending request; no preloading or disk audio cache. One local SCD read per started load, zero data reads for seeks/volume/rendering. Retained compressed stream cap 64 MiB, initial Lumina allocation precedes the size check. Unload joins the worker. Existing settings/playlist persistence retained.
- Anonymous repository/icon/ZIP HTTP 200; ZIP digest, manifest/version/URLs/dependencies/licenses verified. GitHub release draft=false, prerelease=true. Shared index `9bb11457feca66407de60a7a4fd9456e9f863d61`: anonymous main/pinned versions both 1.2.0.0, 14 entries; 13 other entries unchanged.
- Published under standing project authorization. Connector used for source/index/records; CLI only for unsupported Release/assets and local Git synchronization. No installed DLL or production settings replaced.

## 2026-10-28 — BGMPlayer 1.1.3.0 silent carrier correction

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.1.3.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.1.3.0/AetherRadio-1.1.3.0.zip
- Source/tag: `b38eb4693bcb146ee14142942945cb0f9381c069`; ZIP 1,391,739 bytes, 10 files; SHA-256 `7E0565DCF20B5F4C8C2ECCCEC01DE4BB7522BDC666476D7C92286DC1CD65CB6B`.
- User reports supplementary songs show Playing but are silent. Old router selected BGM 1 (BGM_Null.scd). Exclude silent/login-screen files and every current/playing/previous scene ID plus pending restore requests; candidate exhaustion fails closed. An eight-second monotonic watchdog stops and reports unmatched/null local audio-loader calls. This checks loader invocation, not audible output.
- Clean Release zero warnings/errors; 251 managed / 273 offline-data checks and 92 isolated ImGui checks pass. Installed first/subsequent routes now use ordinary IDs 5/6, not silent/title IDs 1/2. Live native audio remains unverified; correction is a public preview.
- Anonymous repository/icon/ZIP HTTP 200, image/png; ZIP hash, GitHub asset digest, manifest and license notices verified. Public prerelease, draft=false.
- Shared index `1a85389ed0685f4dca7e7c87f282fcd31febf249`: anonymous main/pinned URLs both show 1.1.3.0 with 14 entries; all 13 other entries preserved.
- Standing project publication authorization applies. Connector used for source/index/records, CLI for unsupported Release/assets and local Git objects. No production config or installed DLL replaced.

## 2026-10-28 — BGMPlayer 1.1.2.0 supplementary installed tracks

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.1.2.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.1.2.0/AetherRadio-1.1.2.0.zip
- Source/tag: `a397996e32487214964990866394ef7d8b6391e2`; ZIP 1,390,861 bytes, 10 files; SHA-256 `EB6FA5EAB30218A17A6AFAACF53A62F611385C9D125C97D20B8CB3405FD45913`.
- Catalogue now reads installed music from OrchestrionPath as well as BGM, including untitled or content-unassigned rows, with stable supplementary IDs and path deduplication. 闘う者達 (row 857) and 更に闘う者達 (row 858) are available under Other; hiragana search is supported. No game audio is distributed.
- Supplementary playback uses scoped local SoundManager.PlayBGMSound path substitution under the existing BGM scene lifecycle. Plugin-only IDs never go to SetBGM; OrchestrionManager.PlayTrack (which may send server packets) and PlaySample are not called. Music-only volume and cleanup ownership retained.
- Clean Release zero warnings/errors; 248 managed / 269 offline-data checks and 92 isolated ImGui checks pass. Installed catalogue has 2,179 tracks including 886 supplementary; initial requests: 11 sheets and 2,181 file checks, subsequent navigation reads zero. Synthetic UI persistence: three commits / 1,348 logical payload bytes including initial fixture.
- Anonymous repository/icon/ZIP HTTP 200, icon image/png, downloaded ZIP and GitHub asset digest match; packaged version/author/URLs and license notices verified. Public prerelease, not draft.
- Shared index commit `350643c21de5cbf6806a0db708ca969fd22016c7`; anonymous main and pinned indexes both show 1.1.2.0 with 14 entries. All 13 other entries preserved.
- Published under standing project authorization. Connector used for source/index/ledgers, CLI only for unsupported Release/assets and local Git objects. No production settings or installed DLL replaced. Actual supplementary audio, SCD looping/bus behavior, carrier transitions, stop/logout/dispose restoration and live font-atlas/IME/DPI remain unverified; limitations are explicit in Release notes and VALIDATION.md. Unreferenced hashed archive entries are outside discovery scope.

## 2026-10-25 — Character Archive 1.1.0.0 MSQ progress and review fixes

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.1.0.0
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.1.0.0/CharacterArchive-1.1.0.0.zip
- Source/tag: `05c7e16bc9ce5b2e6dfa4265cd4c9182debbd3eb`; ZIP 98,064 bytes, four allowlisted files; SHA-256 `E66F4C3E27B40F58D77F377B318F200847D1F74FE90D879A8C0E9F2103D4B1E9`.
- Added per-character read-only main-scenario progress in Overview and Details. Cached installed quest graph, selected guide path, accepted/last-completed state and verified endpoint completion; 10-second local reads, changed-only persistence, offline snapshots and no extra server requests.
- Reviewed all production code and fixed nine issue groups: exact Lodestone identity, face/HTTP failure handling and safe bounded requests, late manual-edit overwrite, login readiness/early playtime buffering, future/invalid configuration recovery, backup maintenance retry, UI caching/identity/scrolling, CSV durability and localization/privacy. See REVIEW_2026-10-25.md.
- Clean locked-dependency Release rebuild: zero warnings/errors. Existing core and all-UI seven-language keys plus 43 persistence, 57 MSQ/review and 12 offline catalogue checks passed. Installed catalogue: 1,050 MSQs in each of four game languages with matching endpoint. Synthetic 600 edits: one save / 238 logical bytes; unchanged periods and MSQ observations: zero extra writes/dirty marks. Physical SSD IO and native game behavior remain unverified.
- Anonymous repository/release/icon HTTP200 (image/png); public ZIP hash and manifest verified. Shared index `c5f82f938d7cb50af16fc976c1a7b163a9809a9c`: connector, pinned and normal main raw URLs verified at 1.1.0.0; all 13 other entries preserved.
- Published under the 2026-10-23 project-wide continuing authorization. Connector used for supported source/index/records; CLI for Release/assets and local Git synchronization. No installed DLL or production configuration replaced. Real game acquisition/lifecycle, live Lodestone markup and seven-language visual/font acceptance remain unverified.


## 2026-10-25 — Bait Beacon 1.0.0.3 review fixes

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.3
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.3/BaitBeacon-1.0.0.3.zip
- Source/tag: `fc979cfc700df1c0177bc892e8012ca99d0abee3`; ZIP 67,463 bytes, five allowlisted files; SHA-256 `EF62E7DFD454982BB5AD32F41F6C8F34A80EFB9A821F0C6E96ACBFA3601E6A89`.
- Fixed incomplete target/prerequisite bait detection, malformed list snapshot replacement, retainer page 6/7 exclusion and glyph coverage for new list names. Quantity display now scans inventory once for all relevant bait.
- 81 offline checks passed; previous resolver/reader reproduce new regression failures; 2,616 recipes checked for cycles. Release zero warnings/errors; shared tabs match canonical source. See REVIEW_2026-10-25.md for evidence and limitations.
- Anonymous repository/icon HTTP200 (image/png), ZIP hash and packaged manifest verified. Shared index commit `19d60195b6b0680a225d139dbc83bc4f9fb03a07`: pinned and normal main URLs verified at 1.0.0.3; all 13 other entries preserved.
- Published under the project-wide continuing authorization dated 2026-10-23. Connector used for supported source/index/records; CLI for unsupported Release/assets and local Git sync. Live-game overlay/font-atlas/lifecycle remain unverified. No installed DLL or production configuration modified.


## 2026-10-25 — Gil Ledger 1.2.0.1 review fixes published

- Release: https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.2.0.1
- ZIP: https://github.com/Roxyz0501/MarketLedger/releases/download/v1.2.0.1/MarketLedger-1.2.0.1.zip
- Source/tag: `ace6cc92a4c6f40f6a9e2e73d74eb87d401a3f3a`; ZIP 144,693 bytes, 11 allowlisted files; SHA-256 `0B70E3FC44D6054F82C51514A3482541A0DBF61F740224716864C1A07375EA06`.
- Fixed seven reproduced issue groups: shutdown CSV join after query faults; UI-context logout-flush deadlock; pending spending loss on automatic pause; CSV partial-file collision deletion; empty-export cancellation; invalid recovery IDs/timestamps/totals; Windows-calendar date filter mismatch.
- 4,252 checks passed: 872 core, 57 persistence, 3,312 native ImGui/glyph/lifecycle, 6 new core review and 5 new lifecycle/culture checks. Clean Release zero warnings/errors; canonical helpers match; source/DLL credential/local-path scans and package checks passed. See VALIDATION.md for reproductions and measured IO.
- Anonymous repository/icon HTTP200 (image/png), ZIP hash/manifest verified. Shared index `759bad7977f9899e0042b1e6f1e5dc1988e3db28`: commit-pinned and normal main URLs verified at 1.2.0.1; all 13 other entries preserved, including a concurrent new registration.
- Published under the project-wide continuing publication authorization dated 2026-10-23. Connector used for source/index/records, CLI for unsupported Release/assets and local Git sync. Public preview: live-game hooks, notifications, lifecycle and physical SSD IO remain unverified. No installed DLL or production data modified.


## 2026-10-25 — BGMPlayer 1.1.1.0 public preview

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.1.1.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.1.1.0/AetherRadio-1.1.1.0.zip
- Source/tag: `97e437493b395739afc2b59a165f6c4a78476341`; ZIP 1,387,473 bytes, 10 files; SHA-256 `FF56CF3B4B75D3674FC377CCBD1956A4033CF6A48F488129CDCB47126510DB98`.
- Main transport now toggles the mini-player beside Repeat, with blue indicating visible. Existing seven-language show/hide tooltips and saved preference are reused.
- Settings use changed-only 60-second saves, logout/normal-exit flush, validated atomic replacement, three valid backups and bounded retries. Oversized-primary recovery preserves the damaged original; disposed players reject late playback calls; direct native BGM scene changes retain reset/fade/volume restoration state.
- Clean Release: zero warnings/errors; 238 managed checks, 256 with offline game data, and 90 isolated ImGui checks passed. All 1,293 installed tracks remain selectable. Seven-language toggle interactions cause zero immediate writes; unchanged navigation causes zero catalogue reads. Synthetic UI: three commits / 1,348 logical payload bytes including fixture.
- Anonymous public repository/icon/ZIP verified (HTTP 200; image/png); downloaded ZIP hash and packaged manifest/license notices matched. Release is public, prerelease=true, draft=false.
- Shared index commit: `ce4fd5551f5f1c47a10bf9ca5d051e830e77b885`. Pinned anonymous index and connector verify 1.1.1.0 and all 14 entries; 13 other entries preserved. Normal raw main initially returned cached 1.1.0.0.
- Publication follows the project-wide standing authorization dated 2026-10-23. GitHub connector used for source/index/records; CLI only for unsupported Release/assets and local Git synchronization. No production configuration or installed DLL replaced. Live-game audio/lifecycle/font-atlas/IME/DPI and physical SSD writes remain unverified.

## 2026-10-25 — Gil Beacon 1.0.0.4 full review fixes

- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.4
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.4/GilBeacon-1.0.0.4.zip
- Source/tag: `90f571762e92d535bc8e84e22d2cf762cf42a166`; ZIP 328,520 bytes, nine allowlisted files; SHA-256 `5DE5C5E1FACA875CFA4082CB1A6E6D9C38BABC1074C97A01B9679C3C472F078D`.
- Fixed stale NPC price after item-sheet exception; displayed item identity and row quality must match; managed highlight failures back off five seconds and stop after three consecutive errors with manual retry; reject non-finite/reversed bounds. Unknown settings schemas block writes rather than restoring older data; backup generation overflow rejected before replacement.
- 33,165 checks passed, including repeated cache/idle/stopped frames and 73 persistence checks. Clean Release zero warnings/errors. Same item read 10,000 times invokes sheet reader once; unchanged configuration writes remain zero. Canonical tabs byte-identical; source/package scans passed. Review details: REVIEW_2026-10-25.md.
- Public repository/icon HTTP200 (image/png), anonymous ZIP hash matched. Index commit `be8393c5e21be7d599bc5eda3785d71c30bc921c`: connector/pinned raw verified1.0.0.4, all13 other entries unchanged. Normal raw main initially cached1.0.0.3.
- Published under standing project update authorization. Source/index/records use connector; CLI only for unsupported Release/assets. No production data or installed DLL modified. Live native row mapping, HQ image state, scrolling/DPI/lifecycle and physical SSD writes remain unverified.


## 2026-10-23 — Bait Beacon 1.0.0.2

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.2
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.2/BaitBeacon-1.0.0.2.zip
- Source/tag: `5144dcff6f7df3d022819c9ba9d8795d006ec964`; ZIP 65,970 bytes, five allowlisted files; SHA-256 `8116DF2EE3BB69A7641DB2F5C0C55383AD726AE4E11B1151080D929A8898BB8E`.
- Inventory drawing and saved-list reads stop after three consecutive failures, use spaced retries, retain valid data and expose manual retry. Settings use 60-second changed-only saves, logout/normal-exit flush, validated atomic replacement, three valid backups and corruption recovery.
- Clean Release: zero warnings/errors; 66 offline checks passed. Eight-hour unchanged simulation: zero writes; 600 edits: one save, 156 logical payload bytes. Lock/partial-write/rename/corruption/disposal checks passed. Canonical standard tabs remain byte-identical. No history store or empty history tab is added.
- Public repository and PNG icon returned HTTP 200 (image/png); anonymous downloaded ZIP hash matched, and package manifest author/version/RepoUrl/IconUrl/license/NOTICE verified. GitHub Release asset digest also matched.
- Shared index registration `f8143ac31e15a0f6768b0d11d890f1933f8ade4a` changes only BaitBeacon, preserving all 12 other entries. Connector reads of commit-pinned and normal main raw URLs both returned all 13 entries and BaitBeacon 1.0.0.2.
- Source/index/record writes use GitHub connector; CLI is used only for unsupported Release/ZIP upload and local Git synchronization. Native in-game rendering and actual logout/shutdown timing remain unverified. No installed DLL or production data modified.

## 2026-10-23 — Character Archive 1.0.0.2 published

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.0.0.2
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.0.0.2/CharacterArchive-1.0.0.2.zip
- Source/tag: `87269ff30a24618b259e74f624df8492c336f444`. ZIP: 83,152 bytes; SHA-256 `EF65B3527741F6EBAF02F7F63CF55626CD8F8829E5B66A792538F25836BE8724`; four allowlisted runtime/license files.
- Changed-only 60-second settings and character snapshots; logout/normal-shutdown/Dispose flush; atomic validated replacement, three valid backups and recovery. Incomplete capture preserves valid records and stops after three failures with manual retry. Same-character single-flight lookups and shutdown cancellation/drain; existing images survive download failures.
- Clean locked-dependency Release rebuild zero warnings/errors; all core tests and 43 persistence/lifecycle checks passed. Synthetic 600 edits: one save / 238 logical bytes; eight unchanged periods: zero writes. Profiles are snapshots, so daily history and empty HistoryFiles tabs do not apply. Shared templates unchanged.
- Public repository/release/icon HTTP200 (image/png); anonymous ZIP hash and manifest API15/version/author/RepoUrl/IconUrl verified. Shared index `9b0e7c05dfb526041866bd3062e48e315d993572`: connector and pinned raw verified 1.0.0.2; 12 other entries unchanged. Normal raw main initially served cached 1.0.0.1 (max-age=300). The normal main URL was subsequently verified at 1.0.0.2.
- Published on the user's explicit request. Connector used for source/index/state; CLI for unsupported Release/assets and local Git synchronization. Earlier approval-review usage failure was resolved on resume. No installed DLL or live settings replaced. Live-game behavior and physical SSD writes remain unverified; see PERSISTENCE_FIX_REPORT.md.


## 2026-10-23 — Gil Ledger 1.2.0.0 published

- Release: https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.2.0.0
- ZIP: https://github.com/Roxyz0501/MarketLedger/releases/download/v1.2.0.0/MarketLedger-1.2.0.0.zip
- Source/tag: `cc3793df009677db862e0134db7771742a66e3f3`; ZIP 143,099 bytes, 11 allowlisted files; SHA-256 `0A111290BB2269A05B361BE3A3B0DCEB1A6CF98A035DB5CF98D6AA4901ABA017`.
- Changed-only 60-second settings saves, three valid backups and recovery, logout/Dispose flush, incremental daily transaction archive, canonical HistoryFiles tab and bounded retries/manual recovery. Existing SQLite reader compatibility and all-date queries retained.
- 4,241 synthetic/core/native-ImGui lifecycle checks passed; Release build zero warnings/errors. Live-game purchase detection/lifecycle and physical SSD writes remain unverified. Published as a public preview. No installed DLL replacement or production migration performed.
- Anonymous repository/icon HTTP200 (image/png), downloaded ZIP hash and 11-file manifest verified. Shared index commit `edd0dcc20835a705bea9dae6853a93c5ccc97fef`: pinned and normal main URLs both verified at 1.2.0.0; all 12 other entries preserved.
- User explicitly requested publication. GitHub connector used for source/index/state; CLI only for unsupported Release/assets and local Git synchronization.


## 2026-10-23 — Command Atlas 1.1.0.1 public preview

- Published at the user's explicit request. Release: https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.1.0.1
- ZIP: https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.1.0.1/CommandAtlas-1.1.0.1.zip
- Source/tag commit: `7f14b9d1ff86361039691299facacba1436a1071`.
- ZIP SHA-256: `B6638FD8EAF8C9F6BCA45CF71883042D79357D0074BA736BFB39C928C56A6CF6`.
- Changed-only configuration autosave every 60 seconds, lifecycle flush, three valid backup generations and corrupt-primary recovery. Translation/icon tasks are cancelled and drained before disposal; three consecutive failures stop automatic work until explicit retry.
- Clean Release zero warnings/errors. 402 localization/catalog, 7 icon-cache, 19 feature, 30 persistence/fault/shutdown, and 5,583 isolated UI/glyph/lifecycle checks passed. Synthetic 600 edits coalesced to one 90-byte settings payload; 480 unchanged periods produced zero settings writes. Native game operation and OS/physical SSD I/O remain unverified.
- Public repository/icon/ZIP returned HTTP 200 during release publication; downloaded ZIP matched the hash and eight allowlisted package files retained the author, version, RepoUrl, IconUrl and third-party license.
- Shared index commit: `2f22928d100ccba0589336b56b1c61fb147275fd`. Connector verified 13 entries and Command Atlas 1.1.0.1; twelve other entries unchanged. Normal main URL initially returned stale 1.1.0.0 through CDN.
- Source was published via GitHub connector; Release via CLI. Shared-index connector write failed twice before execution due to changing tool catalog, so CLI performed the guarded update. Earlier automatic approval review was unavailable due to usage limits; no index write occurred then. No installed DLL or production settings were replaced.

## 2026-10-22 — Gil Beacon 1.0.0.3 persistence safeguards published

- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.3
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.3/GilBeacon-1.0.0.3.zip
- Source/tag: `6fb3085f7d2533f7d1fae44c7b7cfb1478ade3ac`; ZIP 323,868 bytes, eight allowlisted files; SHA-256 `7ED050C6A74F77A053AFF8ED25995EE49A1D585FFE81932917178262D5CCE838`.
- 60-second changed-only settings, logout/Dispose flush, atomic validated replacement, three valid backups, corruption recovery and bounded failure/manual retry. NPC calculations and highlight method unchanged. No transaction history or empty HistoryFiles tab.
- 20,133 checks passed (69 persistence); clean Release zero warnings/errors. Unchanged 8-hour simulation zero writes; 600 edits plus logout/Dispose: three commits, 133 logical payload bytes. Canonical tabs byte-identical and source/package scans passed.
- Public repository/icon HTTP200 (image/png); anonymous ZIP hash matched. Shared index commit `0d9b55163d7ae17ad85061f420346407b95f34bd`: pinned URL and connector verified1.0.0.3, all12 other entries preserved. Normal raw main URL initially cached1.0.0.2.
- Published at the user's explicit request. Connector used for source/index/records; CLI only for unsupported Release/asset operations. No production migration or installed-DLL replacement. Live-game lifecycle/rendering and physical SSD writes remain unverified; see PERSISTENCE_VERIFICATION.md.

- 2026-10-23 completion: normal public main index now returns 1.0.0.3 (HTTP 200). Publication records resumed after the prior approval-review usage-limit interruption.

## 2026-10-22 — Market Voyager 1.0.1.9 persistence safeguards

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.9
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.9/MarketVoyager-1.0.1.9.zip
- Source/tag: `b1b5006dd1c9d05082d4ed296c1de6298558ae98`.
- ZIP: 533,402 bytes; SHA-256 `1BF1D910B4E926A9CD0115832A3A4E4C58BA0CECE78FFB67175324542B5E9A30`; nine allowlisted files including PERSISTENCE_NOTES.md.
- Replaced per-frame failure retry and direct UI saves with one 60-second changed-only scheduler, logout/Dispose flush, atomic verified replacement and three valid settings backups. Ordinary edits remain deferred during purchase checkpoints; start/resume flush rule definitions once for referential integrity.
- Separated settings from durable current purchase/sale state, counts, membership and bounded latest-world timestamps. Safety failure blocks buying; corrupted settings backups cannot lower current counts or resurrect deleted rules. No automatic purchase replay after recovery.
- On failure, one alternate-name copy of captured data is attempted; both outcomes and the saved path are shown. Automatic retries stop, including at exit. Explicit retry uses current memory; next-start recovery candidates are validated and offered for explicit settings recovery while retaining current safety state.
- Existing world history is bounded latest-state data (512 worlds per list), not a growing event log. No daily event files or empty HistoryFiles tab added; policy applicability documented locally. Shared specifications/templates were not edited.
- Clean Release zero warnings/errors; 960 core assertions, 548 native checks, 38 persistence fault/lifecycle checks, 1170 UI/glyph/lifecycle checks and 53 renders. Normal synthetic scenario: 15 committed file payloads / 5,234 logical bytes; unchanged intervals and post-dispose writes zero. Actual locks, simulated write/rename/disk-full failures, 10,000 stopped retry frames, recovery, concurrent saves and edit-during-save verified. Canonical tabs and source/package scans passed.
- Public repository/icon HTTP 200 (image/png), anonymous ZIP hash/metadata verified. Shared index `65012db5f46e38ab842a195e951d59c87ada8957`, connector and main/pinned raw verified 1.0.1.9; 12 other entries preserved.
- Published under the chat's standing authorization; the audit handoff itself supplied implementation authorization only. Connector used for supported source/index/record actions, CLI for unsupported release/assets and local sync. No live configuration migration, installed DLL replacement or game input. Actual game logout/exit, dependency cancellation and transactions remain unverified; logical bytes are not physical SSD writes.

## 2026-10-21 — Market Voyager 1.0.1.8 price-check history and market approach

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.8
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.8/MarketVoyager-1.0.1.8.zip
- Source/tag: `7cbc5eb665447263449ba7a39372deee796a9e5f`.
- ZIP: 517,587 bytes; SHA-256 `70FD457DB2988DEAF05491DFE63CDCEA6D0D03652893549A7D170D638CBF3921`; eight allowlisted files.
- Per-list six-hour exclusion defaults on and is independently switchable. Successful price-list checks, including no purchase/no listings, update the cooldown; travel/opening/failed loads do not. Last confirmed purchase is separate. Histories persist in UTC with local-time display and a 512-world bound.
- Current DC first, worlds grouped by DC. Start away from Limsa main aetheryte requests one Lifestream teleport and waits up to 120 seconds. In-tour aetheryte return remains walking. Paused edits apply to remaining worlds while the active same-list visit can continue.
- Market approach temporarily enables vnavmesh camera alignment and restores it on cleanup. The ordinary near-board object handler uses no camera sight check, with targetability and 2m distance guards. No OS foreground/input injection or change to purchase UI routing.
- Clean Release zero warnings/errors; 960 core assertions, 548 native checks, 1074 UI/glyph/lifecycle checks and 46 renders. History/save batching, DC order, teleport IPC, camera error cleanup, ordinary native interaction and seven-language UI verified. Canonical tabs and source/package scans passed.
- Public repository/icon HTTP 200 (image/png); anonymous ZIP hash and metadata verified. Shared index `73742ba66ab0f7b30b076e3ea5835f75ae1ee814`, connector and both main/pinned raw verified 1.0.1.8; 12 other entries preserved.
- Published under standing authorization using connector for source/index/records and CLI only for unsupported release/assets and local history sync. No game input or installed DLL replacement. Actual in-game travel, camera and inactive-window access remain unverified.

## 2026-10-21 — Market Voyager 1.0.1.7 editing while paused

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.7
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.7/MarketVoyager-1.0.1.7.zip
- Source/tag: `31a9d22e36d457494d5a29c2e66783790f1507ba`.
- ZIP: 511,727 bytes; SHA-256 `F5F6C3F93CFBAF547245A2389EDD95A79CEECB1A8FC2B5F07270D181FEEE2E6C`; eight allowlisted files.
- Lists unlock only when fully paused. Resume validates/reloads the selected list, rebuilds additions/deletions/limits/quality, preserves purchased counts and restarts item search from the beginning with fresh listings. Start remains disabled during a paused tour.
- Remaining world itinerary is retained. Aetheryte pause continues toward the queued next world; vendor pause uses updated auto-sell settings/list. Active-list deletion follows the replacement selection. Empty/completed lists end; invalid overlaps stop before further purchase. No return to previously visited worlds.
- Clean Release zero warnings/errors; 943 core assertions, 542 native checks, 1022 UI/glyph/lifecycle checks and 39 renders. Production pause/edit/resume regressions and Japanese paused UI verified. Canonical tabs and source/package scans passed.
- Public repository/icon HTTP 200 (image/png), anonymous ZIP hash and metadata verified. Shared index `16e6a309655541f234ca9ee85e2046e13137b455`, connector and pinned raw verified 1.0.1.7; 12 other entries preserved. Main raw initially cached 1.0.1.6.
- Published under standing authorization using connector for source/index/records and CLI only for unsupported release/assets and local history sync. No game input or installed DLL replacement. Actual in-game resume behavior remains unverified.

## 2026-10-21 — Market Voyager 1.0.1.6 configurable wait and list deletion

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.6
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.6/MarketVoyager-1.0.1.6.zip
- Source/tag: `c665015bbf20f6364c6b64ce1c88481629a510b0`.
- ZIP: 510,515 bytes; SHA-256 `ED285F20C6484BD7CDE69645873D180B17C8D60911847BB71443ABE6C866FCA3`; eight allowlisted files.
- Purchase delay is persisted and editable in Settings, 50–2000ms, default/legacy fallback 100ms, with a reset button. Live changes apply to subsequent purchase scheduling. Checkbox minimum 250ms, inventory reconciliation, error backoffs and timeouts remain.
- List settings offers inline-confirmed whole-list deletion while stopped. Other lists are retained; deleting the final list creates an empty list. Both unresolved purchase/sale ledgers survive deletion and restart until reconciliation.
- Clean Release zero warnings/errors; 943 core assertions, 542 native checks, 1005 UI/glyph/lifecycle checks and 39 renders. Delay bounds/migration/persistence and all five phases at four delays tested; whole-list deletion, pending ledgers and last-list fallback tested. Japanese settings/confirmation images inspected; canonical tabs and source/package scans passed.
- Public repository/icon HTTP 200 (image/png); anonymous ZIP hash/metadata verified. Shared index `de96201b851e54c7abb221758e672bf50c0bc4a3`, connector and pinned raw URL verified 1.0.1.6; 12 other entries preserved. Main raw initially cached 1.0.1.5.
- Published under standing authorization using connector for source/index/records, CLI only for unsupported release/assets and local history sync. No game input or installed DLL replacement. Actual in-game timing remains unverified.

## 2026-10-21 — Market Voyager 1.0.1.5 closer market access and faster purchasing

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.5
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.5/MarketVoyager-1.0.1.5.zip
- Source/tag: `849d2393503c7123d7b09beae18db782f2dcf186`.
- ZIP: 507,988 bytes; SHA-256 `2713D96F7BA13DDE30E9FD6C53DCF15B31CE6D87F58AEC12633F0A1D99820339`; eight allowlisted files.
- Stop within 2m instead of 3m; settle one second and attempt ordinary market interaction up to three times at two-second intervals without renewing the Open timeout.
- Purchase-stage checks/transitions use 100ms; checkbox updates wait 250ms. Removed fixed two-second post-purchase delay. Receipts only wake reconciliation; the exact inventory increase must be observed before the reservation clears, and the next action waits for the purchase dialog to close. No change to normal UI routes, caps, persistence or bounded error retries.
- Clean Release zero warnings/errors; 943 core assertions, 542 native checks, 929 UI/glyph/lifecycle checks and 39 background renders. Scheduler timeout and early-receipt regressions passed. Canonical tabs and source/UTF-8/UTF-16 package scans passed.
- Public repository/icon HTTP 200 (image/png); anonymous ZIP hash and manifest matched. Shared index commit `d39ce50c70cd3319099706165237f8304edc5c9e`, connector, main raw and pinned raw verified 1.0.1.5; 12 other entries preserved.
- Published under standing authorization. Connector used for source/index/records; CLI only for unsupported Release/assets and local history sync. No installed DLL replacement or game input. Actual game position and throughput remain unverified; timing values describe scheduling, not measured purchases per second.

## 2026-10-20 — Market Voyager 1.0.1.4 listing eligibility and walking return

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.4
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.4/MarketVoyager-1.0.1.4.zip
- Source/tag: `9a8b0d93f584d78fe1f00f051122ed4641e16938`.
- ZIP: 507,094 bytes; SHA-256 `00472813E52F1C80C8FBA9C9BD6F96D30C400407DEBA24DEC56FBD79BFE37C08`; eight allowlisted files.
- Search focuses the ordinary input collision node before typing. Already-open matching results advance to eligibility. Pre-dispatch failures no longer exclude the listing or renew the deadline, and perform no reservation disk writes. Last offer/candidate counts are visible.
- Stopped single/bulk deletion retains only unresolved transaction ledgers until reconciliation. List settings keep a fixed anchor. World changes require walking back to Limsa main aetheryte and Lifestream recognition of aetheryte 8; return-to-gateway is false.
- Clean Release zero warnings/errors; 943 core assertions, 542 native checks, 917 UI/glyph/lifecycle checks, 39 renders. Sixty popup frames remained stationary; Japanese image inspected. Canonical tabs and source/UTF-8/UTF-16 package scans passed.
- Public repository/icon HTTP 200 (image/png); anonymous release download matched hash and manifest. Shared index `c9cebfabd3031bbe7761091b828d750e3a8d0d6b`, connector, main raw URL and pinned raw URL verified 1.0.1.4; 12 unrelated entries preserved.
- Published under standing authorization. Connector used for source/index/records; CLI only for unsupported release/assets and local Git synchronization. No installed DLL replacement or game input. Actual in-game purchase/search/walking behavior remains unverified.

## 2026-10-20 — Market Voyager 1.0.1.3 search/confirmation and stopped editing

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.3
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.3/MarketVoyager-1.0.1.3.zip
- Source/tag: `8d31c2778e61e258ce8fd102eeb333871ce3bc8d`.
- ZIP: 504,015 bytes; SHA-256 `21B3E5344B5D05791B61C8B9F4EFC488F7BD0E7BB69378BD81272A326888459D`; eight allowlisted files.
- Search sends the registered TextChanged callback with the normal widget buffers/owner. Pre-OK validation compares the selected listing, not the last-purchase record populated after acceptance. Submission state is persisted before the ordinary OK event; disabled buttons remain disabled.
- Stopping unlocks settings and bulk editing; only deletion/reset of the unresolved row is protected. Owned unsent dialogs are canceled when possible. Stopped inventory reconciliation credits successful purchases; confirmed cancellations and an explicit legacy not-purchased recovery path do not inflate purchased counts. Conservative manual counts do not create resale stock.
- Clean Release zero warnings/errors; 943 core assertions, 534 native ABI/search/selection checks, 847 UI/glyph/lifecycle checks and 38 renders. Inspected Japanese stopped-pending screen. Canonical tabs, source and UTF-8/UTF-16 binary scans passed.
- Read-only installed-client analysis confirmed the late last-purchase update. No game code/disassembly/data redistributed. No game input or installed DLL replacement performed; live-game confirmation remains outstanding.
- Public repo/icon HTTP 200 (image/png); anonymous ZIP hash matched. Shared index commit `16e35611c4e35740ba6e0f5ac371d7b2541b749a` and connector verified 1.0.1.3; 12 other entries preserved. Main raw URL initially cached 1.0.1.2; pinned URL served 1.0.1.3.
- Published under standing authorization. Connector used for source/index/records; CLI only for unsupported Release/assets and local history synchronization.


## 2026-10-20 — Market Voyager 1.0.1.2 search startup fix

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.2
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.2/MarketVoyager-1.0.1.2.zip
- Source/tag: `21840366bae4c505501551f9a0cd1779e87d9e68`.
- ZIP: 500,575 bytes; SHA-256 `11D0900CB8F5B682446EA96422DC6F60EC58AAC7B3EBD39B2C896A1FE8F978A2`; eight allowlisted files.
- Removed the Normal-only gate before name entry; input update precedes the ordinary registered search-button click. Button event lookup skips hover/press and other listeners. Complete matching listings no longer wait on a stale WaitingForListings flag; incomplete/loading UI remains blocked. Reopening the same item preserves the retry budget. Bounded, non-personal diagnostic logging added.
- Clean Release: zero warnings/errors; 931 core assertions, 520 native-layout search/event/readiness regressions, 812 UI/lifecycle/retry checks and 31 background renders. Canonical tabs and source/binary scans passed.
- Public repo/icon HTTP 200 (image/png); anonymously downloaded ZIP hash matched. Shared index commit `164683b44a9161e237d77718d212ded779693ff6` and connector verified 1.0.1.2 with all 12 other entries preserved. A concurrent index update was reread and retained. Main raw URL initially served cached 1.0.1.1; pinned URL served 1.0.1.2.
- Published under standing user authorization. Connector used for source/index/records; CLI only for unsupported Release/assets and local Git synchronization. No installed DLL replacement or game input. The reported live state could not be inspected because no game process was present; actual in-game fix confirmation remains outstanding.


## 2026-10-20 — Gil Beacon 1.0.0.2 materia pricing and incremental highlights

- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.2
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.2/GilBeacon-1.0.0.2.zip
- Source/tag: `9f551ad18feb10805ca0cd98d94cee6100a95232`; ZIP 311,197 bytes; SHA-256 `7CC94A3B230C1EA0459ABC4FF70B6408344448450294DDA60ABF583B5C4A2B85`.
- Materia item category applies the verified rounded-up 10% resale correction: base144 ->159, so price99 plus tax4 yields56. Ordinary qualityless items remain unchanged. Attached materia and special shop bonuses remain excluded.
- Available local rows sorted by price (maximum100); no whole-list count/update wait. Visible row price and quantity must match before immediate calculation/drawing. Cutoff uses greatest possible quality value to retain profitable later HQ rows. No network requests or database writes; one cached sheet row per item change. Limits are code-derived, not measured live.
- Clean Release zero warnings/errors; 20,064 offline checks passed. Canonical tabs byte-identical; source/package credential and local-path scans passed. Seven languages updated; ECommons layout reference documented.
- Public repository/icon HTTP200, image/png; anonymous ZIP hash matched. Index commit `60bd0d3646ab2677685a68fa4e23142fd00bfa8c`, connector and pinned URL verified1.0.0.2, all12 other entries unchanged. Normal main raw URL initially cached1.0.0.1.
- Updated live-game row mapping/speed remains unverified. No installed plugin binary replaced. Connector used for source/index/records; CLI only for unsupported Release/asset publication under standing user authorization.


## 2026-10-20 — Market Voyager 1.0.1.1 registered-list bulk editing

- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.1
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.1/MarketVoyager-1.0.1.1.zip
- Source/tag: `13ceec38afa148c1f724abdcc64a85af3edbb8ac`.
- ZIP: 499,075 bytes; SHA-256 `DA60D4EB357BE9DD117608DAE5FA801BD72250880514D9D9D45A0E6EB3447205`; eight allowlisted files.
- Visible Batch edit button above registered items; explicit selected/all-registered scope, including off-page/search-excluded rows. Fields start unchecked and only opted-in fields change. Dedicated NPC pricing also supports both scopes. Purchased and unsold counts preserved.
- Release zero warnings/errors; 931 core assertions, 810 offline UI/glyph/lifecycle/scope checks, 31 renders. Direct editor tested against 45 registered rows; opening it changes no saved values. Canonical shared tabs and source/binary scans passed.
- Public repo/icon HTTP 200, image/png; anonymous ZIP hash matched. Shared index commit `7c6a60057d0df844444ab8c3c37270dabae1c080`: connector/pinned URL verified 1.0.1.1 and all 12 other entries preserved. Normal main URL initially returned cached 1.0.1.0 (HTTP 200).
- Published under the user's standing instruction, connector used for source/index/records and CLI only for unsupported Release/asset operations. Actual game behavior remains unverified. No installed plugin DLL replaced.


## 2026-10-20 — Gil Beacon 1.0.0.1 highlight fix

- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.1/GilBeacon-1.0.0.1.zip
- Source/tag: `b2cdad035818555fe717df673f7f3facc069c875`; ZIP 309,367 bytes; SHA-256 `732848443AA479DFEFB30BDB08D7B6C1E7BDDBDEE1472CD4D127ED69358D128A`.
- Read-only live diagnostics found WaitingForListings=1 despite a ready addon, 35 listings, matching list count, 10 visible renderers and no pending UI/scroll update. Removed this incorrect gate. Matching counts, addon readiness, pending UI/scroll guards and per-listing item identity remain.
- Clean Release: 0 warnings/errors; 20,049 checks passed including reported 100-gil listing versus 217-gil vendor value (112 gil profit after 5 gil tax), readiness and partial-list rejection. Source/package scans passed. Canonical tabs, HQ pricing and right-side labels preserved.
- Public repository/icon HTTP 200; anonymous ZIP hash matches local. Shared index commit `6cd6cea7d683912886876902d7206e98152cf1bc`; pinned index returns 1.0.0.1. Main raw URL initially cached 1.0.0.0.
- Final in-game rendering after update still awaits user confirmation. No game-memory writes, game input, or installed-DLL replacement performed.
- Connector used for source/index/records; CLI only for unsupported Release/assets.


## 2026-10-20 — Market Voyager 1.0.1.0 public preview

- Published under the user's standing publication instruction. Repository: https://github.com/Roxyz0501/MarketVoyager
- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.1.0
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.1.0/MarketVoyager-1.0.1.0.zip
- Source/tag commit: `a1d983a9089dd1b0db268d56efd6d5e86b9e8a66`.
- ZIP: 498,021 bytes; SHA-256 `05C4D883CA6BC47067E2C080B4ADA57E5091C083347ED6DF6B186E318333D782`; eight allowlisted files.
- One-item-per-row editable grid, frozen header/name columns, separate simplified Add items tab, compact filters and list-settings popup. Referenced Gil Ledger's table/filter layout concepts (Roxyz0501, MIT); no UI source file copied.
- Persistent top Start / Pause or Resume / Stop controls. Pause waits for an in-flight transaction/movement to resolve; resume excludes paused duration from deadlines and retains the tour cursor.
- Single/selected/all-row price, quantity, quality, NPC-minus-margin price, reset and remove operations. Dedicated NPC batch action preserves quantity limits, quality, purchased counts and sale ledger.
- Release build zero warnings/errors; 931 core assertions, 800 offline ImGui/glyph/lifecycle/controller checks, 30 renders. Production runner safe-boundary pause/resume invoked in offline host. Unchanged rendering saves zero config files.
- Canonical tabs unchanged; source/binary credential and local-path scans passed. Public repo/icon HTTP 200, image/png; anonymous ZIP hash matched.
- Shared index commit `d893ac9d704571a9e53a76c5f0a8e3bcd32386d3`: connector and pinned anonymous URL verified 13 entries with 1.0.1.0; all 12 other entries preserved. Normal main URL initially served cached 1.0.0.0.
- Actual game purchase/sale, pause timing, navigation and DC transfer remain unverified. Preview disclosure and dependency requirements retained. No installed plugin binary replaced.


## 2026-10-20 — Gil Beacon 1.0.0.0 public preview

- Published at the user's explicit request; new standalone plugin, author Roxyz0501, Apache-2.0, Dalamud API 15.
- Repository: https://github.com/Roxyz0501/GilBeacon
- Release: https://github.com/Roxyz0501/GilBeacon/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/GilBeacon/releases/download/v1.0.0.0/GilBeacon-1.0.0.0.zip
- Source/tag commit: `5e3171baa963200b17b925c7d322464a6682aeb0`.
- ZIP: 308,973 bytes; SHA-256 `D3CA336A7FA3E49647B568C8F6B99BFF6595727DF6EDDD99BC7DB7C7B97F341C`.
- Green listing highlights and right-side total profit labels after purchase tax; HQ NPC value includes a 10% bonus rounded upward per unit. Materia/special vendor bonuses and mannequin/set sales excluded. No automated purchase/sale or added market requests.
- Seven UI languages, canonical trailing tabs and original 512x512 PNG icon. Localized font/language utilities adapted from Roxyz0501 Bait Beacon with Apache-2.0 notice.
- Clean Release: 0 warnings/errors after fresh NuGet restore; 20,039 offline arithmetic/localization checks passed. Source/package secret and local-path scans passed. Public anonymous repository and PNG returned HTTP 200 (image/png); public ZIP hash matched local.
- Live-game row mapping, sorting/scrolling, DPI, glyph rendering and NPC receipt totals remain unverified. Right-edge label clipping is disclosed.
- Final anonymous verification: both normal main and commit-pinned index URLs returned HTTP 200 with 13 entries and GilBeacon 1.0.0.0; all 12 prior entries were unchanged.
- Shared index commit: `12f98ee8b970f940831651dc87116e4f8d26fe8a`, adding GilBeacon while preserving all 12 prior entries. Normal raw URL initially cached the previous list.
- Source/index/record writes used the GitHub connector. CLI used for unsupported repository creation, binary icon upload and Release/asset operations. No installed plugin DLL replaced.


## 2026-10-20 — Market Voyager 1.0.0.0 public preview

- Published at the user's explicit request. New independent Dalamud API 15 plugin by Roxyz0501, MIT; separate from Market Sweep.
- Repository: https://github.com/Roxyz0501/MarketVoyager
- Release: https://github.com/Roxyz0501/MarketVoyager/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/MarketVoyager/releases/download/v1.0.0.0/MarketVoyager-1.0.0.0.zip
- Source/tag commit: `7273c1a0e0f09b0e32dbaeee0138659b15395280`.
- ZIP: 493,267 bytes; SHA-256 `260F07DA200C539DF9F2C4CFA0FE0A1C55302C4ECA0BB213F037A2097D18394E`; eight allowlisted files.
- Shopping lists with HQ/NQ/Any, tax-inclusive limits from NPC resale price minus a margin, category/name/price filters, multi-add, batch edits and purchased-count resets. Lifestream/vnavmesh dependency checks.
- Optional NPC resale at a free-slot threshold, including full inventory; returns to the same world's market and resumes. Purchased counts are never reduced by sales. Only fully accounted stacks of confirmed plugin-acquired items are eligible; sale journal is separate by character and quality.
- Normal purchase/sale UI events; no direct purchase packets. Inventory reconciliation, bounded same-listing purchase retries and listing-fetch reopening. Unknown sale outcomes are never automatically retried.
- Release build: zero warnings/errors. 922 core assertions, 772 native ImGui/glyph/lifecycle checks, 28 offline renders. Unchanged views save zero config files. Canonical tab source byte identity, manifest URLs, source/packaged-path and credential-pattern scans verified.
- Actual in-game purchase, sale, warnings, return/resume, navigation and DC transfer are unverified. Cross-logical-DC aetheryte travel needs a compatible Lifestream; explicit public-preview disclosure in manifest, README and Release notes.
- Anonymous public repository and PNG icon HTTP 200; downloaded release ZIP hash matched. Shared index commit `00fcd9575a8e613777d2029cacc2b6f1393d7376`: pinned and normal URLs HTTP 200, 12 entries, correct MarketVoyager version/links; all 11 prior entries preserved.
- Source, icon, index and publication-record writes used the connected GitHub integration. CLI used for unsupported repository creation and Release/asset operations. No installed plugin binaries were replaced.


## 2026-10-18 — Gil Ledger 1.1.0.0 public preview

- Updated at the user's request to support NPC spending and source filtering; renamed display name from Market Ledger to Gil Ledger. Existing InternalName, DLL, repository, config path and database retained for update compatibility. New command /gilledger; /marketledger remains an alias.
- Repository: https://github.com/Roxyz0501/MarketLedger
- Release: https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.1.0.0
- ZIP: https://github.com/Roxyz0501/MarketLedger/releases/download/v1.1.0.0/MarketLedger-1.1.0.0.zip
- Source/tag commit: `8bc13bfe9f471ddecf108cf67dd0899027698b9b`.
- ZIP: 112,141 bytes; SHA-256 `DF857EF33748BC6155512E2378E9032022260075AE367C31C5F06A0A36F4C39C`.
- Ordinary NPC gil-shop requests are reconciled with wallet decreases and matching item gains. Unclassified decreases and exact observed retainer/FC deposits are separate categories. Default totals include confirmed market/NPC purchases only. Source filters apply to history, totals, graphs and CSV; unknown tax is not represented as zero.
- Schema 2 migration creates a pre-migration backup and classifies existing records as market purchases. Seven languages and byte-identical canonical tabs preserved. Event-driven bounded reconciliation; no balance/database polling and no business writes on browsing.
- Clean Release: zero warnings/errors; 774 core and 2,905 native ImGui/glyph/lifecycle checks passed. NuGet restore/audit metadata succeeded with network permission. Public ZIP allowlist, manifest identity/URLs and binary local-path/credential-pattern scan passed.
- Actual in-game purchases, NPC native hook/shop layout, inventory event timing, deposits and live font behavior remain unverified. Special currencies, exchange shops and buyback do not have detailed NPC receipts. Public preview limitations are explicit in README, manifest and Release notes.
- Anonymous public repository and PNG icon HTTP 200 verified. Public ZIP hash matched the local package. Shared index commit `96e7aa75e4a4a2da09f0774c9c7b08daeec7c709`: pinned and normal main URLs both HTTP 200 with Gil Ledger 1.1.0.0 and correct download links; all ten other entries preserved.
- Source/index/publication-record writes used the GitHub connector; CLI used only for unsupported Release/asset operations, repository description and local Git synchronization. No installed plugin DLL was replaced.

## 2026-10-18 — Kuzushi Beacon 1.0.0.1 installation fix

- Release: https://github.com/Roxyz0501/KuzushiBeacon/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/KuzushiBeacon/releases/download/v1.0.0.1/KuzushiBeacon-1.0.0.1.zip
- Source/tag commit: `04c8f20a54ebbde45a98159d08e3ebc59adfe773`.
- ZIP: 56,332 bytes; SHA-256 `F91995785FA1B9F05489EF60784A53A74DF0688924F32955E526A6559C2FA43B`.
- User log confirmed 1.0.0.0 constructor failure: ObjectTable.LocalPlayer was accessed from the installer worker, producing Not on main thread. Now dispatches reconciliation through IFramework.RunOnFrameworkThread; inactive gates skip ObjectTable entirely. Queued work respects disposal and observes failures. No packet/game-action behavior was added.
- Clean Release: zero warnings/errors. 25 new host lifecycle checks invoke the actual Plugin constructor on a worker with thread-enforcing service doubles; 64 prior checks also pass.
- Anonymous repository, PNG icon and release ZIP HTTP 200; downloaded hash matches. Six allowlisted package entries and manifest version/URLs verified. Game installation/overlay acceptance is still unverified; restart clears failed 1.0.0.0 callbacks before update/reinstall.
- Shared index commit: `92319fdad0225f03098d10660decc3ec1470724d`. Connector and anonymous commit-pinned URL verified version 1.0.0.1, preserving all other entries. Normal main URL may lag due to CDN caching.


## 2026-10-18 — PvP Ledger 1.0.0.0 public preview

- Published at the user's explicit request. New standalone plugin, author Roxyz0501, MIT, Dalamud API 15.
- Repository: https://github.com/Roxyz0501/PvPLedger
- Release: https://github.com/Roxyz0501/PvPLedger/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/PvPLedger/releases/download/v1.0.0.0/PvPLedger-1.0.0.0.zip
- Source/tag commit: `9c42ab6f33892c6e4fc20b7c0f5e168aec5e25fa`.
- ZIP SHA-256: `0FC8FA5B00466141750F81600E351BCAAF3365B540158DCD03DCCC02997EFB26` (57,223 bytes, seven allowlisted entries).
- Compact click-through K/D overlay and personal event feed, official final K/D/A, optional Frontline Battle High assist ranges, per-character bounded history, page/event CSV export and opt-in Discord results. Webhook URL encrypted with Windows DPAPI; no real webhook invoked during development.
- Clean Release: zero warnings/errors. 5,829 offline checks passed, including production ImGui rendering, seven-language glyphs, inference, CSV, cache/read counts, notification deduplication and mock HTTP responses. All three native result signatures uniquely matched the installed executable.
- Actual match events, result/gauge offsets, game rendering/DPI and live Discord delivery remain unverified. Public preview limitation is explicit in manifest, README and release notes. Native readers are restricted to game build `2026.10.06.0000.0000`.
- Anonymous repository and PNG icon returned HTTP 200; public ZIP download matched the verified hash. Canonical tab source matched byte-for-byte. Attribution includes wrath16/PvpStats packet layouts, hook signatures and Battle High offset with original MIT license.
- Source/index publication uses the connected GitHub integration; CLI used for unsupported repository creation and Release/asset operations. Existing shared-index entries preserved.
- Final metadata commit: `08b5b7bd561b2c433aef96a7559f417644fbfb92`. Anonymous normal main URL and commit-pinned index now both return HTTP 200 with 11 entries and PvPLedger 1.0.0.0; all ten pre-existing entries preserved.

## 2026-10-18 — Kuzushi Beacon 1.0.0.0 public preview

- Published at the user's explicit request. Initial classification: new standalone plugin; author Roxyz0501; Apache-2.0; Dalamud API 15.
- Repository: https://github.com/Roxyz0501/KuzushiBeacon
- Release: https://github.com/Roxyz0501/KuzushiBeacon/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/KuzushiBeacon/releases/download/v1.0.0.0/KuzushiBeacon-1.0.0.0.zip
- Source/tag commit: `d2300e54bfaa06c5209ebcd669b7218000a3b5d5`.
- ZIP: 55,209 bytes; SHA-256 `13E8F6647A70CE23E3CA56FAD0DF8C795DC733866575C55B9EDD1D59A7914A7B`.
- Local line and overhead marker for the player's own Kuzushi. Independent visibility/colors/alpha, line width, marker size/height, distance and scan interval. No packet/network hooks, game writes or action/target/marker execution. Event-driven suspension outside PvP/on other jobs; default 100 ms scan interval.
- Clean Release zero warnings/errors; 64 managed checks; seven languages, 196 strings, 580 required font codepoints verified. Original 512x512 icon and byte-identical shared tabs. Six allowlisted release entries; author/version/RepoUrl/IconUrl retained.
- Anonymous repository, PNG icon and ZIP HTTP 200; public ZIP hash matched. Native game overlay placement, real status-source behavior and game performance remain unverified and are disclosed in the public preview.
- Shared index registration: `a553a904e21e0fb1475df8f0c2e0754d9cbd0bb8`. Connector and anonymous commit-pinned index verified 10 entries, preserving all 9 existing entries. Normal main URL initially returned a cached 9-entry index.
- Source/icon/index/ledger writes used the connected GitHub integration. CLI used for unsupported repository creation, Release/asset publishing and local Git-object synchronization.


## 2026-10-18 — Market Ledger 1.0.0.0 public preview

- Published at the user's explicit request; new standalone plugin, author Roxyz0501, MIT, Dalamud API 15.
- Repository: https://github.com/Roxyz0501/MarketLedger
- Release: https://github.com/Roxyz0501/MarketLedger/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/MarketLedger/releases/download/v1.0.0.0/MarketLedger-1.0.0.0.zip
- Source/tag commit: `c95ee85a2c2b3b3d43916f6e172e002e4d388045`.
- ZIP SHA-256: `D386B147058E281D1E1F0CBC8E2E012AD98979F99BA72B974A20A710D6B25C88`.
- Per-character confirmed market purchases, retainer names when observed, tax-exclusive/tax/inclusive amounts, search/filter, daily/monthly/cumulative spending graphs and filtered CSV export. Local-only SQLite storage; no companion plugin dependencies. Seven UI languages and exact canonical trailing tabs.
- Clean Release zero warnings/errors; 653 core and 2,468 native ImGui/glyph/lifecycle checks passed. Unchanged views perform zero DB reads/writes; uncached page navigation reads at most 100 rows. In-game purchase/tax/world-travel/live-font acceptance remains unverified and is disclosed in the public prerelease.
- Anonymous repository, PNG icon and ZIP HTTP 200 verified. Downloaded ZIP hash, eight allowlisted entries and manifest author/version/RepoUrl/IconUrl verified.
- Shared index commit: `9a6fad59087a74b6e1f98b36f135d8c832c89c3f`. Connector and anonymous commit-pinned URL verified nine entries and correct download links, preserving all eight existing entries. Ordinary main URL initially served a cached eight-entry index.
- Source/icon/index/record writes used the connected GitHub integration. CLI used only for unsupported repository creation and Release/asset publishing. No installed plugin DLL was replaced.


## 2026-10-18 — BGMPlayer 1.1.0.0 public preview

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.1.0.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.1.0.0/AetherRadio-1.1.0.0.zip
- Source/tag commit: `b53f098f33176029a9617678715bafd6c4b7c577`.
- ZIP SHA-256: `BB9A19E45C8493694A7CFB5E946E2C2D2B756435CFF3A50C9029C9F7A647AD92`.
- Added mini-player restore/favorite buttons; normal/Savage, alliance and special-content genres; optional suppression of reused audio in later expansion tabs; session-only recent history capped at 30 tracks. Seven-language UI and canonical shared tabs retained.
- Clean Release: zero warnings/errors; 200 managed checks, 218 with four offline game-data languages, and 71 isolated ImGui checks passed. Initial local sheet-service requests reduced from 4,810 to 11; subsequent navigation/filter/history reads and unchanged saves are zero. All 1,293 installed tracks remain available.
- Anonymous repository, PNG icon and ZIP returned HTTP 200. Downloaded ZIP matched the hash; packaged manifest version/author/RepoUrl/IconUrl and required license were verified.
- Shared index commit: `b242aec049c4247441e3c53e5e8954d541830adb`. Both anonymous main and commit-pinned URLs returned HTTP 200, eight entries, version 1.1.0.0 and the new ZIP URL. Seven other plugin entries were unchanged.
- Live-game audio/font-atlas/IME/DPI acceptance remains unverified; release is a public prerelease, not a draft. No installed DLL replacement; previous assets retained. Source/index/ledger writes used the GitHub connector, with CLI only for unsupported release/asset operations and local Git synchronization.

## 2026-10-14 — Command Atlas 1.1.0.0 public preview

- Release: https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.1.0.0
- ZIP: https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.1.0.0/CommandAtlas-1.1.0.0.zip
- Source/tag commit: `fc79ea7c0899425db8fa21a5b15e5a5d2dba32fb`.
- ZIP SHA-256: `7D2E4012EAA079CB886C7CD3AF42E1F45A23FC4D401BB0BA5890A592A523B1A6`.
- Added per-command execution/copy, editable arguments, help-derived and saved manual subcommands, disabled-plugin exclusion, and optional cached Japanese descriptions through GTranslate 2.4.0 / GoogleTranslator2. User explicitly approved sending descriptions only with translation enabled. Default is off.
- Clean Release: zero warnings/errors; 353 catalog/localization, 7 icon-cache, 19 offline feature/cache and 4,820 isolated ImGui/glyph/lifecycle/access checks passed. Live Google batch translation succeeded (20 feature checks including live); NuGet query reported no known vulnerable dependencies.
- Anonymous repository, PNG icon and ZIP returned HTTP 200. Downloaded ZIP matched the verified hash; eight allowlisted entries include GTranslate DLL and full MIT license. Packaged RepoUrl/IconUrl/version checked; canonical tabs unchanged.
- Shared index commit: `8d5111005795e587f8aee7433dcfc6d071d0ea23`. Eight entries verified at anonymous commit-pinned URL; seven other entries unchanged. Normal main URL initially served cached 1.0.0.0.
- Native game integration remains unverified and disclosed as a public preview. No installed plugin DLL was replaced. Source/index writes used the GitHub connector; CLI was used for unsupported Release publishing and Git synchronization.

## 2026-10-12 BGMPlayer 1.0.0.1

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.0.0.1/AetherRadio-1.0.0.1.zip
- Source commit: `1559df1a627c03ec2105d84a03c40e50e208bf90`; SHA-256: `BDC3970FDCA020CC10EA0B357D34A8023C9B16DBAD10C5263B31F9B1F0CA121E`.
- Copied the latest canonical StandardPluginTabs.cs exactly and call DrawStandardTrailingTabs once after Library. The unchanged visible order is Library, Settings, Language settings, Support. Saved language, lists, playback settings and direct installer Settings access are retained.
- Clean Release build: zero warnings/errors. 170 managed and 59 isolated ImGui checks passed, including actual tab IDs/positions and direct Settings access in all seven languages. Navigation causes zero extra catalogue reads; unchanged views cause zero saves.
- Anonymous repository, image icon and ZIP returned HTTP 200. The downloaded ZIP hash, manifest identity/version/URLs and license notices were verified. Game font-atlas, IME/DPI and native audio acceptance remain unverified; this is a public preview.
- Shared registration `7ac6802cf3fae1674b9e72f42ef829d8065eed04` updated only AetherRadio, preserving all six other entries after incorporating concurrent updates. The anonymous commit-pinned index returned HTTP 200 with seven entries and version 1.0.0.1. The normal main URL initially returned cached 1.0.0.0.
- Existing 1.0.0.0 release assets were retained unchanged. Source/index/ledger writes use the GitHub connector; CLI is used only for unsupported Release/asset operations and local Git-object synchronization.

## 2026-10-12 Glamour Saver 1.0.0.1

- Release: https://github.com/Roxyz0501/GlamourSaver/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/GlamourSaver/releases/download/v1.0.0.1/GlamourSaver-1.0.0.1.zip
- Source commit: `030dea3987406b9819366f627f5207709d822692`; SHA-256: `BBA007D82923D74D2D9AE85D645FAD000B8E2537B34E80A0397A321ED286C359`.
- Uses the exact canonical shared source and calls the trailing-tab helper once so Settings, Language settings, and Support remain the final tab group. Existing language choices, Config migration, Discord behavior, screenshot capture, and button positioning are preserved.
- Clean Release build completed with zero warnings/errors; localization, migration, canonical-source, tab-order, package-manifest, and secret checks passed. The public ZIP digest and packaged metadata were verified. Native in-game rendering, font coverage, and live Discord posting remain unverified.
- Shared index commit `55c5aca3d2bfbce68fa693f97d73b6801312a0de` updates only GlamourSaver to 1.0.0.1 and preserves all six other entries.

## 2026-10-12 Character Archive 1.0.0.1

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.0.0.1/CharacterArchive-1.0.0.1.zip
- Source commit: `67a1fabc87c9ea12d9676833f94413957acfb0d2`; SHA-256: `518C2810904FF248EF5FFF63E4E34EB2B28DA25EF6F9E4DCB806C59E0A0FC13C`.
- Adopted the canonical trailing-tab helper. Overview, Details, and File Mapping are followed by Settings, Language settings, then Support; existing character archive, Lodestone lookup, job, playtime, and CSV behavior are preserved.
- Clean Release build completed with zero warnings/errors and all core checks passed, including the new tab-order regression checks. Public repository, PNG icon, ZIP hash, packaged manifest URLs/version and package contents were verified. Native in-game rendering remains unverified.
- Shared index entry commit `f07786d240274869788706e60d3825b3f09991ee` updates only CharacterArchive to 1.0.0.1 and preserves all six other entries.

## 2026-10-12 Aether Current Navigator 1.0.0.1

- Release: https://github.com/Roxyz0501/AetherCurrentUnlocker/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/AetherCurrentUnlocker/releases/download/v1.0.0.1/AetherCurrentUnlocker-1.0.0.1.zip
- Source commit: `533ba2c`; SHA-256: `1D3BF0B531FA6121DA262332C1718C831443B34FAED87554A1687C145F4E39EB`.
- Uses the canonical trailing-tab helper so every plugin-specific tab is followed by Settings, Language settings, then Support. Clean Release build completed with zero warnings/errors; 134 static and 40 formatted localization keys passed. Native in-game rendering remains unverified.
- GitHub integration verified the uploaded Release asset digest and shared index commit `f283a308a240fbaa377720551245d12c57280867`; seven entries are preserved and AetherCurrentUnlocker is 1.0.0.1.

## 2026-10-12 Bait Beacon 1.0.0.1

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.1/BaitBeacon-1.0.0.1.zip
- Source commit: `438cf1c8db04e52a8ee4db8731302d6665d77940`; SHA-256: `53CA72AA5E0B1C60A9479C2275308C094B70BDC06A0E37B9F47087E4423F462D`.
- Adopted the latest byte-identical canonical StandardPluginTabs.cs and its single trailing-tab helper. Lists is followed by Settings, Language settings, then Support. Saved lists, mooch bait, seven languages, and persistent highlight controls are preserved.
- Clean Release build: zero warnings/errors; 25 checks passed, including tab order. Public repository, PNG icon and ZIP returned HTTP 200; downloaded ZIP hash and packaged manifest author/version/RepoUrl/IconUrl/license/NOTICE verified. Native in-game tab, font and overlay rendering remain unverified.
- Shared index registration `bfd8b508a869681739bd466f14a29553b30339c6` changed only BaitBeacon and preserved six other entries. The anonymous commit-pinned URL returned HTTP 200 with seven entries and BaitBeacon 1.0.0.1. Normal `main` URL cache refresh is pending.

## 2026-10-11 BGMPlayer 1.0.0.0

- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v1.0.0.0/AetherRadio-1.0.0.0.zip
- Source commit: `6148f21ce6d476dd3a2b2e90e9a3e64eb80b3b1c`; SHA-256: `DCF7C7C75C8418B0A8E7014F6458511444F1939E3BD45BEAA0CCE52287039A42`.
- Added the independent localized Language settings tab and exact canonical language/Support implementation while preserving BGMPlayer's surrounding UI, saved language, lists and playback settings. Seven complete language dictionaries are embedded.
- Clean Release build: zero warnings/errors. 188 managed/offline checks and 45 isolated ImGui checks passed. Tab navigation and language changes made zero additional catalogue reads; unchanged views caused zero saves.
- Anonymous repository/icon/download URLs returned HTTP 200. Public ZIP hash, manifest identity/version/URLs, original icon and license notices verified. Native game font-atlas, IME/DPI and audio acceptance remain unverified; the Release remains a public preview.
- Only the AetherRadio entry is updated from 0.1.7.0 to 1.0.0.0; all six other entries are preserved.
- Registration commit: `71d9d7e991fd84bce941aa042c3acce16c5d71a5`. The anonymous commit-pinned and normal `main` URLs returned HTTP 200 with all seven entries and BGMPlayer 1.0.0.0 after revalidating the initially cached normal URL.

## 2026-10-11 Bait Beacon 1.0.0.0

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v1.0.0.0/BaitBeacon-1.0.0.0.zip
- Source commit: `530322b0a40858d330473d664508ab41d0bb3df2`; SHA-256: `CD56C74BBAAB696C56909FA3D3301934BCE933874D9D00072E5FA15A8C293C79`.
- Copied the canonical StandardPluginTabs.cs exactly, moved the selector to an independent localized Language settings tab, standardized Support content and colors, and localized command help. Existing saved language, list and highlighting settings are retained.
- Clean Release build with zero warnings/errors and 23 checks. Public repository, PNG icon and ZIP returned HTTP 200; downloaded ZIP hash and packaged author/version/RepoUrl/IconUrl/license/NOTICE verified. Native tab rendering, font coverage and inventory overlay placement remain unverified.
- Shared index BaitBeacon entry updated to 1.0.0.0 in `0512713bb4aa8d34a778cfd1b6482f8a5d779133` while preserving all six other plugin entries. The anonymous commit-pinned and normal `main` URLs both returned HTTP 200 with seven entries and BaitBeacon 1.0.0.0 after the normal URL's cache refreshed.

## 2026-10-11 Character Archive 1.0.0.0

- Release: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v1.0.0.0/CharacterArchive-1.0.0.0.zip
- Source commit: `4e8fd12cf9aec514a4857ab6ed1409186bdb97db`; SHA-256: `C22A3EED447643711FC93EC50A4051398DF2E0E65588A8092A542047A6ACB029`.
- Dedicated localized `Language settings###LanguageSettings` tab and canonical `Support###Support` implementation; existing seven-language detection, migration, persistence, and plugin behavior are preserved.
- Clean Release build completed with zero warnings/errors and all core checks passed. Public ZIP and packaged manifest were verified; in-game rendering remains unverified.

## 2026-10-11 Aether Current Navigator 1.0.0.0

- Release: https://github.com/Roxyz0501/AetherCurrentUnlocker/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/AetherCurrentUnlocker/releases/download/v1.0.0.0/AetherCurrentUnlocker-1.0.0.0.zip
- Source commit: `e51af902099c00ba901f2bd4d6c7f6fc661ac17d`; SHA-256: `CB3D8C367807237E8089F46D853216ED87ABE7D5041452C0D66F4157D7A851E8`.
- Dedicated seven-language settings tab and standardized Roxyz0501 Support tab. Clean Release build completed with zero warnings/errors; localization checks covered 134 static strings and 40 formatted keys. Public ZIP and packaged manifest were verified; in-game rendering remains unverified.
- Shared entry update `10489d9` was verified anonymously at the commit-pinned and normal `main` URLs: HTTP 200, seven entries, AetherCurrentUnlocker 1.0.0.0.

## 2026-10-11 Bait Beacon 0.1.0.1

- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v0.1.0.1
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v0.1.0.1/BaitBeacon-0.1.0.1.zip
- Source commit: `b148885102ff72e64321efefbf86493305ae8986`; SHA-256: `2F9333D18DC3A60DCD4A97914771E6F2A228868828B35B7AE562072C1BF90B5B`.
- Rebuilt fish-bait snapshot from all 36 GatherBuddy Reborn patch files (2,616 fish recipes); fixed explicit and inherited mooch bait, skipped baitless spearfishing items, and reported only selected rod fish with no resolvable bait route.
- Added persistent overall highlighting toggle on list and Settings tabs. Expanded font glyph input for seven native language names and replaced the bait-list separator with ASCII.
- Clean Release build: zero warnings/errors; 19 checks passed. Public ZIP downloaded anonymously with matching SHA-256 and packaged manifest identity, RepoUrl, IconUrl, license and NOTICE verified. Updated native font rendering and overlay placement remain unverified.
- Shared repository entry updated from 0.1.0.0 to 0.1.0.1 in `65af7c89577f2e4d9d967cbb393cf004677e8bf3`; six other entries preserved. The anonymous commit-pinned and normal `main` URLs both returned HTTP 200 with seven entries and BaitBeacon 0.1.0.1 after the normal URL's cache refreshed.

## 2026-10-11 Bait Beacon 0.1.0.0

- New standalone public preview by Roxyz0501: https://github.com/Roxyz0501/BaitBeacon
- Release: https://github.com/Roxyz0501/BaitBeacon/releases/tag/v0.1.0.0
- ZIP: https://github.com/Roxyz0501/BaitBeacon/releases/download/v0.1.0.0/BaitBeacon-0.1.0.0.zip
- Source commit: `6cd37123432fdc4c1f6a62b0e4f28740e09a20fe`; SHA-256: `833E640A19DC31419DED660091D7AC74DB0DF724C69421894235BB1DF2F12599`.
- Dedicated public source and original PNG icon returned HTTP 200; downloaded Release ZIP matched the local hash and retained RepoUrl, IconUrl, author, version, license and NOTICE.
- Clean Release build with zero warnings/errors and 13 saved-list, bait, and localization checks passed. In-game overlay placement and font coverage remain unverified and are disclosed as preview limits.
- Shared repository index registration `95fd644cb9f2a6961cc96d0a059a23e9798a3455` adds BaitBeacon while preserving its six existing entries. The anonymous commit-pinned and normal `main` URLs both returned HTTP 200 with seven entries; the normal URL briefly returned its cached six-entry response (`max-age=300`) before refreshing.

## 2026-10-08 Allagan Local 0.2.0.0

- Registration `1e165529bccec42614860284ef74397f6ce9655f` verified anonymously at commit-pinned and normal main URLs: HTTP 200, six entries, Allagan Local 0.2.0.0.

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.2.0.0
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.2.0.0/AllaganLocalPlugin-0.2.0.0.zip
- Source: `450260521c130dc75730732a27057c39a49ab173`. SHA-256: `80EACB814A60EFFC8FDC33D3125E28EC9DFC10B2A2DCC32FB0E6553F5D810C1F`.
- Seven-language localization, persisted language policy, live website synchronization and licensed CJK subsets.
- Clean Release: zero warnings/errors; 410 localization checks, 42 web tests, nine lifecycle checks and isolated package checks passed. Native in-game acceptance remains unverified.
- Anonymous public repository/icon HTTP 200 (image/png), downloaded ZIP hash and manifest URLs/author/version verified. All five other plugin entries preserved, including Character Archive 0.6.0.0 and Retainer Listing Helper 0.3.0.0.


## 2026-10-08 seven-language releases

- Character Archive 0.6.0.0: https://github.com/Roxyz0501/CharacterArchive/releases/tag/v0.6.0.0
- ZIP: https://github.com/Roxyz0501/CharacterArchive/releases/download/v0.6.0.0/CharacterArchive-0.6.0.0.zip
- Source commit: `afa953c58cfdbb5ac33b21d3bbf0680fa13eb889`; SHA-256: `642FE0054C613AB38F62AF3B85F0356675FA4313C30934D7A331342105CA1FC0`.
- Retainer Listing Helper 0.3.0.0: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.3.0.0
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.3.0.0/RetainerRecall-0.3.0.0.zip
- Source commit: `fcb166c367148e53e55c69ddd7dac3842b1c9ee0`; SHA-256: `D515D0DAC1C3B4835DA699E43EA266620D43210B85C1359E7CE72F7F003A634B`.
- Both releases add ja/en/de/fr/ko/zh-Hans/zh-Hant selection, one-time game/Dalamud language detection and persisted manual choices. Character Archive CSV headers remain fixed for interoperability.
- Clean Release builds passed with zero warnings/errors. Character Archive core/localization/CSV tests passed; Retainer Listing Helper passed 149 managed, 12 native boundary and 20 font/UI checks.
- Dedicated source/icon URLs returned anonymous HTTP 200 (icons image/png); public ZIP hashes and packaged manifest metadata verified by each publishing task. In-game acceptance remains unverified; Retainer Listing Helper's full-armoury retrieval stop remains unresolved and disclosed.
- Shared index registration `f77e9c064eeb932758fc3682c32ebf4f59e64a0a` verified anonymously with HTTP 200 at both the commit-pinned and normal main URLs. Both contain all six entries, the two new versions, and four unchanged plugin entries.

## 2026-10-08 Allagan Local 0.1.0.1

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.1.0.1
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.1.0.1/AllaganLocalPlugin-0.1.0.1.zip
- SHA-256: `5ACEE10D54FFB8B202BA09A5C6504AF2BA03ED438A660E82708A0616ED220FE0`.
- Startup remains enabled by default. Restart replaces only the owned server and also starts a stopped server. External processes remain untouched.
- Optional local browser-settings migration seed restores missing preferences; no private seed/data is distributed.
- Clean build, nine lifecycle checks, packaged startup and migration-preservation/cross-origin checks passed. Public ZIP hash/manifest verified. Native restart button has not been exercised in game.

## 2026-10-08 Retainer Listing Helper 0.2.0.3

- Removed floating status/settings window. Settings remain available from the plugin installer and commands. No execution changes.
- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.2.0.3
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.2.0.3/RetainerRecall-0.2.0.3.zip
- Source commit `341c6ee`; SHA-256 `67D4CAFCDC133732BF42D2A997B7F96C779A672B5CFDA2DD282B75A7F00C1C8E`.
- Clean Release build and five existing UI harness checks passed. Public source/icon HTTP 200, image/png and ZIP hash/manifest verified. Five other entries preserved. Shared registration `d5d7d29a19961b54ddd578860fb14fcc076f6f21` verified at the anonymous commit-pinned URL with six entries. Normal main URL still returned cached 0.2.0.2 at verification, including after no-cache revalidation; installer visibility may be delayed by CDN caching.

## 2026-10-08 Retainer Listing Helper 0.2.0.2 crash fix

- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.2.0.2
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.2.0.2/RetainerRecall-0.2.0.2.zip
- Source release commit: `7706ea0`; SHA-256: `2888F4FE1E0F20EF2E8E9FF8C2AC95D428D90C4BA98384E98F34E1CC8229144B`.
- Fixes native listing confirmation crash caused by omitted AtkEventData. Registered click now receives initialized input; owner null check occurs before IsEnabled.
- Clean Release build, 90 managed checks, 12 native ABI checks passed. Previous omitted argument fails the regression test. Corrected in-game operation remains unverified.
- Anonymous repository/icon HTTP 200, image/png, downloaded ZIP metadata and hash verified. No raw crash data included. Shared index registration `38c2f77f30d0165dd36f56833ed17f5d57884b5b` verified anonymously at both pinned and normal main URLs; six entries with all five others preserved.

## 2026-10-08 Retainer Listing Helper 0.2.0.1

- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.2.0.1
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.2.0.1/RetainerRecall-0.2.0.1.zip
- SHA-256: `7A43B67D03354E02882B22EE527A62F5D397A5FB9CA695AFDB23058469C9273B`.
- Dedicated source release commit `8c70bb1`. Anonymous source/icon HTTP 200, image/png and downloaded public ZIP hash verified; packaged metadata and notices retained.
- 0.1-second minimum listing/recall delay; armoury equipment included in player listing scans and recall acknowledgement; inventory shortcut observed after the original menu-opening function; chat diagnostics added.
- Clean Release build, 90 managed checks and five isolated UI/command/persistence checks passed. In-game shortcut/armoury behavior and resolution of the reported full-armoury stop remain unverified.
- Anonymous commit-pinned and normal main shared index verified at registration commit `98d10e097dcd96852f744340d9d9afbef1172f9d`; six entries, with all five other plugins preserved.

## 2026-10-08 Allagan Local 0.1.0.0

- Initial public preview, new standalone plugin, author Roxyz0501.
- Source: https://github.com/Roxyz0501/AllaganLocal
- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.1.0.0
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.1.0.0/AllaganLocalPlugin-0.1.0.0.zip
- SHA-256: `CAC3985CD433F1A8DADCAC90DFCB8AD6046BF95862481438C58BB256C4D6EBCF`.
- Source/icon anonymous HTTP 200 and image/png verified. Downloaded ZIP identity, notices and absence of personal data checked.
- Requires Allagan Tools saved inventory/gil; AllaganMarket additionally required for sales history. Sources are not bundled. Node.js runtime and complete license bundled.
- Clean Release build, 39 site tests, six host lifecycle checks, packaged startup and seven locale dictionaries verified. In-game acceptance and complete translations remain pending and disclosed.
- Five existing index entries preserved.
- Registration commit: `18bcc1658395cfd19a544dff033bf1f338f7203c`. Anonymous commit-pinned index verified with six entries. Normal main URL initially retained its cached five-entry response (max-age 300).

## 2026-10-08 Retainer Listing Helper 0.2.0.0

- Updated existing RetainerRecall entry to display name Retainer Listing Helper. Source/internal identity retained.
- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.2.0.0
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.2.0.0/RetainerRecall-0.2.0.0.zip
- Added session-only NQ/HQ-shared price memory, configurable shortcut/delay and Marketbuddy quantity-setting reads; listing and recall both use ordinary UI menus. Direct market movement calls removed.
- Clean Release build, 81 managed checks and isolated configuration UI/command/persistence checks passed. In-game behavior and packet equivalence remain unverified and disclosed.
- Anonymous source/icon HTTP 200, PNG content type and public ZIP hash verified; packaged identity, notices and absence of direct market movement calls checked.
- SHA-256: `98E28252C72E2E43F6852C5B7FD5338E129CBB1FB41026D36431D14644D740FA`.
- Other four plugin entries preserved. Anonymous commit-pinned shared index verified at `df395dcf0697c2069e7788aa3cc35b01a0f40dc4` with new display name/version and ZIP URLs. Normal main raw URL initially returned cached 0.1.0.0; revalidation and a subsequent ordinary request both returned 0.2.0.0.

## 2026-10-08 Retainer Recall initial publication

- Added Retainer Recall 0.1.0.0, author Roxyz0501; new standalone plugin.
- Source: https://github.com/Roxyz0501/RetainerRecall
- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v0.1.0.0
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v0.1.0.0/RetainerRecall-0.1.0.0.zip
- Icon: https://raw.githubusercontent.com/Roxyz0501/RetainerRecall/main/images/icon.png
- Repository/icon returned anonymous HTTP 200; icon content type image/png. Public ZIP downloaded and matched local SHA-256 `9A1C65AF1FB8D6AE79A44C3AE24540E51F7AB455F8E0C958A9A218C32C702511`.
- Packaged author, RepoUrl, IconUrl and notices checked; original 512x512 icon included. No other plugin dependencies; Dalamud API 15/.NET 10/x64.
- Clean Release build: zero warnings/errors; 27 managed checks passed. In-game native retrieval/UI placement remain unverified and disclosed.
- Existing four plugin entries preserved. Anonymous main and commit-pinned index verified as 0.1.0.0 in registration commit `287dc436531e03fe5751d96091b5f78ef356d175`.

Updated: 2026-10-04 (JST).

- Shared index: https://raw.githubusercontent.com/Roxyz0501/DalamudPluginRepo/main/repo.json
- Updated BGMPlayer to 0.1.7.0: adds 0-200% volume, repeat buttons in both players and one-track repeat by default, including a one-time existing-config migration. Game audio settings and non-music buses are unchanged.
- Dedicated source: https://github.com/Roxyz0501/AetherRadio
- Release: https://github.com/Roxyz0501/AetherRadio/releases/tag/v0.1.7.0
- ZIP: https://github.com/Roxyz0501/AetherRadio/releases/download/v0.1.7.0/AetherRadio-0.1.7.0.zip
- Icon: https://raw.githubusercontent.com/Roxyz0501/AetherRadio/main/images/icon.png
- Verified unauthenticated HTTP 200 for repository, PNG icon and ZIP before registration.
- Downloaded ZIP SHA-256: `9FB0D2FCE535398FA1533D5011106CA7636F1F5FF969B93118B797CD33224AC5`.
- Packaged RepoUrl/IconUrl, author and MIT third-party notice verified.
- Required plugin dependencies: none. Dalamud API 15, x64, .NET 10.
- Clean Release build, 67 managed checks, 76 including offline game data, and the UI/command harness passed. Native in-game audio and loop acceptance remain unverified.
- Existing Glamour Saver, Character Archive and Aether Current Navigator entries were preserved.

- InternalName remains AetherRadio to retain the existing update/config identity. No duplicate BGMPlayer index entry.
- User declined seek support. No alternate playback engine was added.

- 0.1.6.0 remains a GitHub prerelease; the shared index skipped it when the user requested one-track repeat as default during publication.


## 2026-10-09 Allagan Local 0.2.0.1 crash fix

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.2.0.1
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.2.0.1/AllaganLocalPlugin-0.2.0.1.zip
- Source: 33a5983. SHA-256: `3537016F371A047E54DE79E3A42F90F5DA69C68F5BA2A2C21F607E0B9BAC81A3`.
- Font additions gated by actual PreBuild phase. 44 real-SDK regression checks, 410 localization checks and packaged verification passed; Release zero warnings/errors. Native in-game startup remains unverified.
- Public repository/icon HTTP 200 (image/png), ZIP hash verified. Five other index entries unchanged.


## 2026-10-09 Allagan Local 0.2.0.1 — published

- User explicitly authorized publication. Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.2.0.1
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.2.0.1/AllaganLocalPlugin-0.2.0.1.zip
- Source 33a5983; shared registration ee5098524dc99e270bb44b0ee17e0356f8c5d755.
- SHA-256: `3537016F371A047E54DE79E3A42F90F5DA69C68F5BA2A2C21F607E0B9BAC81A3`. Anonymous ZIP hash and repository/icon HTTP 200 verified. Shared commit-pinned URL verified: six entries, five other entries unchanged. Normal main URL still returned cached 0.2.0.0 at verification; installer visibility may be delayed by CDN caching.
- 44 font lifecycle checks, 410 localization checks, Release build zero warnings/errors and package checks passed. Native in-game startup remains unverified. Installed DLL was not replaced.


## 2026-10-11 Allagan Local 0.2.0.2

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v0.2.0.2
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v0.2.0.2/AllaganLocalPlugin-0.2.0.2.zip
- Source 3b54367; SHA-256 `771AF4E1C8CE6CF7DEEC50088190863D01B0C54777BD5D052B8270BA47C57C5C`.
- Keeps server alive across plugin/game exit, reuses existing instance, writes logs independently of parent pipes. Fixes exclusive sidebar selection and stale history responses.
- 13 host checks including actual parent process exit/reuse, 43 Web checks, clean Release zero warnings/errors and packaged runner validation passed. Native in-game acceptance unverified.
- Public repository/icon HTTP 200 (image/png) and downloaded ZIP hash verified. Five other entries unchanged.

- Shared registration `89bda8d2eb1a77433f3100e5f5c0abda1601224a` verified at both commit-pinned and normal main URLs: HTTP 200, six entries, Allagan Local 0.2.0.2.


## 2026-10-11 Allagan Local 1.0.0.0

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v1.0.0.0/AllaganLocalPlugin-1.0.0.0.zip
- Source `976f6d492286cdf882bc236c4a68a442479d0f1b`; SHA-256 `0C3D7A7975181825B085230AD22BF5119571F09296297BB3198A95E8EB6E5B34`.
- Canonical StandardPluginTabs.cs copied byte-for-byte; separate LanguageSettings and Support tabs. Saved language, migration, browser sync and persistent server preserved. No new data/API requests.
- 485 localization, 44 font, 43 Web and 13 host checks passed. 1,361 codepoints covered by four fonts. Release zero warnings/errors; package startup/manifest verified. Native in-game acceptance unverified.
- Public repository/icon HTTP 200 (image/png), downloaded ZIP hash verified. Only Allagan Local index entry changed; all other entries preserved.

- Registration `cd0374b415897d0137aa26f735208506e543a1f6` verified anonymously at the pinned URL: HTTP 200, seven entries. Normal main URL retained cached 0.2.0.2 at verification. Unrelated BaitBeacon Tags whitespace restored; values were unchanged.

## 2026-10-11 Retainer Listing Helper 1.0.0.0

- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v1.0.0.0/RetainerRecall-1.0.0.0.zip
- Source commit: `179a70665fb70ef5bb71aa030f054defe511ac4e`; SHA-256: `50F9BB88BC196E102E9B6523161881026C14FCB21CC1196A623E92C5CB29F0D2`.
- Exact canonical Language settings and Support tab code; seven languages, existing choices and operation settings preserved. SDK-compatible read-only AgentRetainer layout adapted from official MIT source; native UI dispatch and validation retained.
- Clean Release build (zero warnings/errors), 149 managed checks, 16 native checks and 23 font/UI checks passed. Anonymous source/icon HTTP 200 (image/png) and public ZIP hash, manifest and seven resources verified. In-game rendering/operation and full-armoury retrieval remain unverified.
- Only the RetainerRecall index entry changed; all six other entries retained from latest main.


## 2026-10-12 Retainer Listing Helper 1.0.0.1

- Release: https://github.com/Roxyz0501/RetainerRecall/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/RetainerRecall/releases/download/v1.0.0.1/RetainerRecall-1.0.0.1.zip
- Source: `5311e378b7fe332f0c10043921b349c85422b74c`; SHA-256: `A744D1D24D7353E906A542A4EECBE1573B415656F939D5C30B3A559FD0FA0E77`.
- Exact latest shared helper fixes the order: Listing, Recall, Settings, Language settings, Support. Editing controls moved to Settings; saved configuration and native behavior retained. Existing 1.0.0.0 assets untouched.
- Clean Release build (zero warnings/errors), 149 managed, 16 native and 25 order/font/UI checks passed. Anonymous repository/icon HTTP 200 (image/png); public ZIP hash, manifest and embedded languages verified. In-game rendering/operation and full-armoury retrieval remain unverified.
- Shared index commit `523a2dd00cfb292cd7e2f97ee165025b5ead86ec` was published through the GitHub connector after incorporating concurrent updates. Only RetainerRecall changed; six other entries preserved. Connector reads of pinned and main index URLs confirm seven entries, version 1.0.0.1 and correct ZIP.


## 2026-10-12 Allagan Local 1.0.0.1

- Release: https://github.com/Roxyz0501/AllaganLocal/releases/tag/v1.0.0.1
- ZIP: https://github.com/Roxyz0501/AllaganLocal/releases/download/v1.0.0.1/AllaganLocalPlugin-1.0.0.1.zip
- Source 85d9aee; shared registration `1b04fe414fd37cebfe0956ce4e95860917295fa6`.
- SHA-256: `23FB31B1EFBC1245A78F4B1FAF00FF2147E2BE25CB7ED46D086DAA3B1242C387`.
- Canonical trailing tab helper and order integration test passed; 485 localization checks and Release build zero warnings/errors. Package startup/manifest/resources verified. Native in-game rendering remains unverified. Existing 1.0.0.0 asset unchanged.
- Public repo/icon HTTP 200 (image/png), downloaded ZIP hash verified. Connector and pinned public index show 1.0.0.1; normal main raw URL retained cached 1.0.0.0. All other index entries preserved.

## 2026-10-14 Command Atlas 1.0.0.0

- Explicitly published at the user's request; author Roxyz0501.
- Repository: https://github.com/Roxyz0501/CommandAtlas
- Release: https://github.com/Roxyz0501/CommandAtlas/releases/tag/v1.0.0.0
- ZIP: https://github.com/Roxyz0501/CommandAtlas/releases/download/v1.0.0.0/CommandAtlas-1.0.0.0.zip
- Source/tag commit: `404b4dd0daa575f7b9b5fa1fe46d0d91244caa0f`.
- ZIP SHA-256: `85BA8AA6560BB7146A92EA5825083046721CEA2B3ABA5134169C68A372E919AC`.
- Anonymous repository, PNG icon and Release ZIP returned HTTP 200. Downloaded ZIP hash, six package entries, author, version, RepoUrl and IconUrl verified.
- Shared registration commit: `12ed63f569529ab2b6f5ffa964c7434fc410a73f`. Eight entries verified through the connector and anonymous commit-pinned index; the seven existing entries are unchanged. The anonymous normal main URL also returned HTTP 200 with all eight entries and Command Atlas 1.0.0.0 after the initial stale CDN response refreshed.
- Clean Release zero warnings/errors; 213 catalog/localization checks, 7 cache checks and 3,573 isolated ImGui/glyph/copy/lifecycle/access checks passed. UI-test NuGet vulnerability feed remained unreachable (NU1900); not represented as a successful vulnerability audit.
- Native game operation and actual installed-plugin icon/grouping integration remain unverified and are disclosed in README/Release notes. No installed plugin DLL was replaced.
- GitHub connector used for source/icon/index writes and verification. CLI used only for unsupported repository creation/Release asset publishing and local Git synchronization.

