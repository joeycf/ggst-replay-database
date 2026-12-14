## ⚠ HELD FOR REVIEW — fighter-named handles

- 1 record(s) held on unconfirmed fighter-named handle "Ramlethal" — confirm with a video id (scripts/roster.ts) or reject  [ramlethal → ramlethal-valentine; e.g. Uz0y0GBJdoE]
- 1 record(s) held on unconfirmed fighter-named handle "SOL むぎ" — confirm with a video id (scripts/roster.ts) or reject  [sol → sol-badguy; e.g. Xb2VEUpZByc]

A person named after a fighter: add the CONFIRMED_FIGHTER_NAMED_PLAYERS row WITH its video
id, push, then dispatch "Daily data refresh" — the record publishes and the item clears. A
fighter filed as a person: a `sides` override in data/overrides.json (resolvedBy: 'human').

# GGST pipeline report

- **26323** published records · **6750** players · **34** fighters
- **827** mirror match(es) (3.1%) — the stat unit is side appearances, so each adds 2 to one character (scripts/stats.ts)
- **300** pending review item(s) — absent from the site, never guessed
- **0** duplicate id(s) resolved by intake precedence
- **87** of 87 confirmed fighter-named players present in the registry; every other handle resolves to no fighter
- **2** record(s) held on 2 unconfirmed fighter-named handle(s) — absent from the site until confirmed (checklist 5n)

## Per intake

A whole-video record on the YouTube channels is a SET (ggst-notes/hydration.md: every set
channel's median duration is 5–10 min against a ~3 min game); the catalogue's offset
segments are MATCHES. `too-short` is judged against the floor in brackets — ggstHq keeps
its Shorts (types/index.ts minDurationSec). There is no `gone` column: an uploads-playlist
walk cannot return a deleted video (0 of 18,509 on the hydration pass), so a vanished upload
is only ever visible as a smaller `raw` count — which is what the collapse guard reads.

| intake | source | raw | Strive-marked | parsed | published | too-short (floor) | live | rejects naming a fighter |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ggHighLevel | ggHighLevel | 6251 | 6193 | 6086 | 6086 | 3 (120s) | 0 | 104 |
| guiltyGearReplays | guiltyGearReplays | 3889 | 3653 | 3423 | 3423 | 35 (120s) | 0 | 194 |
| ggstBattleCollection | ggstBattleCollection | 3673 | 2793 | 2464 | 2462 | 122 (120s) | 0 | 85 |
| ggstHq | ggstHq | 3223 | 3217 | 2863 | 2863 | 4 (30s) | 1 | 224 |
| ggstHighRank | ggstHighRank | 2051 | 2047 | 1974 | 1974 | 0 (120s) | 0 | 64 |
| yumegiwa | yumegiwa | 3796 | 1464 | 1038 | 1038 | 30 (120s) | 0 | 14 |
| guiltyGearVods | guiltyGearVods | 186 | 186 | 177 | 177 | 0 (120s) | 0 | 8 |
| ggstLowLevel _(frozen)_ | ggstLowLevel | — | — | — | 19 | — | — | — |
| replayTheater _(index, cursor)_ | replayTheater | — | — | — | 8281 | — | — | — |

### Index intake — Replay Theater

Fetched by the daily cron and ADD-ONLY: a committed record is carried whether or not the
catalogue still lists it, so this count can only rise. The cron does not depend on the
pull succeeding — on any failure there is no dump, the committed records are carried
against the pin, and the run stays green.

Rebuilt from a **cursor delta**: 0 built this run, 8281 carried (add-only), **8281** total; pin 8281. "Not in this pull" is withheld: on a cursor morning it is every record older than the pages read and means nothing.

Rows the build refused, counted never guessed: 0 placeholder handle(s) (`Unknown Player`, `GG Player`, …), 0 before the 2020-04-18 floor, 0 live, 0 whole-video row(s) under 120s, 0 excluded by hand, 0 duplicate record id(s) inside the dump.

## Misses, per intake

Four fifths of the recon miss rate was the gate working (recon/channels-live.md §5): lab
shorts, tournament index pages and character-only clips are correct rejections. The columns
that name a parser problem are `no-char`, `no-handle` and `slot-ambiguous`.

| intake | no-marker | before-floor | live | too-short | no-vs | vs-count | no-char | no-handle | slot-ambiguous | excluded |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ggHighLevel | 58 | 0 | 0 | 3 | 3 | 0 | 32 | 69 | 0 | 0 |
| guiltyGearReplays | 236 | 0 | 0 | 35 | 1 | 0 | 64 | 130 | 0 | 0 |
| ggstBattleCollection | 880 | 0 | 0 | 122 | 136 | 0 | 9 | 62 | 0 | 0 |
| ggstHq | 6 | 0 | 1 | 4 | 133 | 0 | 114 | 100 | 2 | 0 |
| ggstHighRank | 4 | 0 | 0 | 0 | 0 | 1 | 33 | 39 | 0 | 0 |
| yumegiwa | 2332 | 0 | 0 | 30 | 356 | 0 | 37 | 3 | 0 | 0 |
| guiltyGearVods | 0 | 0 | 0 | 0 | 2 | 0 | 7 | 0 | 0 | 0 |

## Slot order, per intake — both sides tallied

The parser resolves by roster membership and only RECORDS which slot held the fighter
(types/index.ts SlotOrder). `tie-broken` is the one branch where the declared order decided:
both spans resolved to a fighter. A channel whose resolved majority disagrees with its
declared order, or whose tie-broken rate climbs, is drifting. CotW collected this and never
printed it.

| intake | declared | handle-outside | chars-outside | handle-first-bare | chars-only | tie-broken | sides |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ggHighLevel | handle-outside | 12172 | 0 | 0 | 0 | 98 (0.8%) | 12172 |
| guiltyGearReplays | handle-outside | 6846 | 0 | 0 | 0 | 183 (2.7%) | 6846 |
| ggstBattleCollection | chars-outside | 0 | 4928 | 0 | 0 | 141 (2.9%) | 4928 |
| ggstHq | handle-first-bare | 146 | 5 | 5575 | 0 | 0 (0.0%) | 5726 |
| ggstHighRank | chars-outside | 0 | 3948 | 0 | 0 | 127 (3.2%) | 3948 |
| yumegiwa | handle-outside | 2076 | 0 | 0 | 0 | 25 (1.2%) | 2076 |
| guiltyGearVods | handle-outside | 354 | 0 | 0 | 0 | 9 (2.5%) | 354 |

_On a `handle-first-bare` channel a `chars-outside` share is the "Zato Brian" shape —_
_side 2 written character-first — and is expected; it is the channel's own inconsistency,_
_read rather than guessed._

## Duration histogram, per intake

The floor (120s default, per-channel where declared) is re-derived from this table, not from
a comment: `match-shaped misses` are too-short uploads whose TITLE parsed as a matchup — the
population a lower floor would admit. Measured 2026-09-08 (ggst-notes/hydration.md): clips
and lab shorts everywhere below 120s except ggstHq, whose Shorts are titled matchups.

| intake · population | 0 (live/unknown) | 1–29s | 30–59s | 60–119s | 120–179s | 180–299s | 300–599s | 600–1799s | 1800s+ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ggHighLevel · records | 0 | 0 | 0 | 0 | 1 | 255 | 3426 | 2402 | 2 |
| ggHighLevel · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ggHighLevel · other misses | 0 | 2 | 1 | 0 | 2 | 6 | 54 | 33 | 9 |
| guiltyGearReplays · records | 0 | 0 | 0 | 0 | 0 | 36 | 2872 | 515 | 0 |
| guiltyGearReplays · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| guiltyGearReplays · other misses | 0 | 13 | 16 | 6 | 0 | 25 | 154 | 16 | 0 |
| ggstBattleCollection · records | 0 | 0 | 0 | 0 | 0 | 74 | 1112 | 1278 | 0 |
| ggstBattleCollection · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ggstBattleCollection · other misses | 0 | 101 | 21 | 0 | 2 | 5 | 40 | 41 | 119 |
| ggstHq · records | 0 | 0 | 144 | 293 | 14 | 221 | 2017 | 174 | 0 |
| ggstHq · match-shaped misses | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ggstHq · other misses | 1 | 0 | 12 | 124 | 3 | 9 | 119 | 56 | 26 |
| ggstHighRank · records | 0 | 0 | 0 | 0 | 48 | 781 | 1103 | 42 | 0 |
| ggstHighRank · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| ggstHighRank · other misses | 0 | 0 | 0 | 0 | 1 | 29 | 43 | 0 | 0 |
| yumegiwa · records | 0 | 0 | 0 | 0 | 0 | 25 | 641 | 371 | 1 |
| yumegiwa · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| yumegiwa · other misses | 0 | 21 | 9 | 0 | 0 | 0 | 24 | 26 | 346 |
| guiltyGearVods · records | 0 | 0 | 0 | 0 | 0 | 3 | 174 | 0 | 0 |
| guiltyGearVods · match-shaped misses | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| guiltyGearVods · other misses | 0 | 0 | 0 | 0 | 0 | 2 | 7 | 0 | 0 |

## Handles

- word count per side: 1 → 33072 · 2 → 2461 · 3 → 438 · 4 → 71 · 5 → 8 — the cap is 5 words (parse.ts MAX_HANDLE_WORDS: measured 2026-09-09, the 4-word band is real and the 5-word band is where decoration leaks show first; CotW measured 4)
- 661 player(s) seen under more than one spelling; the display casing is the majority spelling, tie-broken toward mixed case, and the rest are kept as aliases
- placeholder handles refused: 142 on the channels, 0 in the catalogue

## Version tokens — counted, never a patch

ggstHq opens 644 of its 3,006 uploads with a bare version ("5.2", "5.1"); ggstBattleCollection
glues one to the marker ("GGST2.0"). They are NOT parsed into Replay.patch: ArcSys publishes two
version spaces (game X.YY, Battle Version), "5.2" exists in neither as a patch-note title, and a
token that appears in no source may not be minted (scripts/seasons.ts). The HYPOTHESIS is that
they are Battle Versions; the columns test it against the date-derived patch, per record.

| intake | tokens | = battle version | = game version | = both | neither | no window |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| ggHighLevel | 2.00×181, 2.01×7 | 0 | 178 | 0 | 10 | 0 |
| ggstBattleCollection | 2.0×504 | 0 | 69 | 0 | 416 | 0 |
| ggstHq | 5.2×329, 2.0×250, 5.3×122, 2.1×111, 5.1×21, 5.4×12 | 395 | 288 | 0 | 123 | 0 |

## Registry invariant — no player is a fighter

Every handle in players.json was resolved through the roster matcher at parse time. 87 resolve to a fighter and are on the confirmed list (scripts/roster.ts): `lasagna-slayer`, `daru-i-no`, `leo`, `zato-van`, `futa-elphelt`, `f-elphelt`, `sol-mugi`, `plugging-on-ram`, `lucy-the-lamia`, `johnny-red`, `johnny-black`, `dara-i-no`, `lasanga-slayer`, `futa-elphelt-67`, `dizzy`, `chris-chaos`, `sorede-i-no-ne-wwwwww`, `pot-noodle`, `johnny`, `aba-bottom-1`, `jam-s-thighs`, `薄い-紗夢`, `par-daru-ino`, `axl-the-grappler`, `par-daru-i-no`, `sol-hc`, `venom-snake`, `sabamiso-bedman`, `leo-whatsapp`, `ユニカ`, `pot`, `oscar-d-leo`, `jam-session`, `unika-8-deluxe`, `sol-low-tier`, `a-b-a`, `sdytko`, `zato-2`, `pedrito-ky`, `goldlewis`, `lucy`, `bald-pot`, `millia-hater`, `lasangna-slayer`, `may`, `rip-potemkin`, `bbl-dizzy`, `baiken`, `ttv-pedrito-ky`, `baiken-hain`, `slayer`, `usui-slayer`, `asuka`, `光景-ヘットマン`, `shaking-chaos-eighth-region`, `nagoriyuki`, `usui-a-b-a`, `ky`, `the-jack-o-player`, `his-bridget`, `axl-low`, `bridget-hater`, `zato-bro`, `johnny-peperon`, `ibushigin-leo`, `gp-daru-i-no`, `mark-i-no`, `bridget-bussy`, `high-may`, `millia-hopium`, `myterious-i-no`, `i-no-s-tier`, `sandbag-ky`, `giovanna`, `life-jam`, `papa-leo`, `i-no`, `zoner-testament`, `johnny-volcano`, `millia-rage`, `may-gang`, `millia-thighs`, `leo-heart`, `sonic-sol`, `lotus-leo`, `こん-メイ`, `huawen-sol`.
Held for review — NEW records whose handle resolves to a fighter with no row, kept out of videos.json and the registry: `ramlethal` (1), `sol` (1).

## Tournament placements — Liquipedia Tier 1–2, CC BY-SA 3.0

171 events with placements read; 109 of 6750 registry players carry a title (160 wins). 12 placed names are not in the registry yet — they are featured the day a replay of theirs is ingested, unless listed below as needing a human.

**Titled:** `tempestnyc` 11W/4R · `jonathan-tene` 4W/7R · `gobou` 7W/3R · `hotashi` 4W/6R · `leffen` 4W/6R · `razzo` 6W/4R · `umisho` 6W/4R · `zando` 7W/3R · `redditto` 6W/3R · `tiger-pop` 5W/4R · `tyurara` 5W/3R · `daru` 5W/2R · `patachu` 3W/4R · `slash` 3W/4R · `andross-11` 5W/1R · `jack` 3W/3R · `latif` 2W/4R · `mfcr` 2W/4R · `nitro` 5W/1R · `dany` 1W/4R · `daseinologist` 2W/3R · `leo` 1W/4R · `rang13` 4W/1R · `rediamnot` 0W/5R · `skyll` 3W/2R · `verix` 4W/1R · `bean` 2W/2R · `jiro` 2W/2R · `metalliccake` 2W/2R · `nbnhmr` 2W/2R · `tatuma` 3W/1R · `aarondamac` 3W/0R · `k7-showoff` 3W/0R · `kshuewhatdamoo` 3W/0R · `pepperysplash` 3W/0R · `setchi` 0W/3R · `summit` 2W/1R · `abbysairaf` 1W/1R · `beedozer` 0W/2R · `bushin` 1W/1R · `classified` 1W/1R · `darknecro` 0W/2R · `diaphone` 1W/1R · `diegubis` 0W/2R · `flash` 1W/1R · `kazam` 1W/1R · `poka` 1W/1R · `precho` 0W/2R · `remi-celeste` 0W/2R · `resil` 0W/2R · `sanakan` 0W/2R · `walter` 0W/2R · `zippy` 1W/1R · `aboii` 1W/0R · `akaraien` 0W/1R · `apologyman` 0W/1R · `blitzkrieg` 0W/1R · `bodoque` 1W/0R · `booshy` 0W/1R · `chetoo` 1W/0R · `crillou` 0W/1R · `d-o-n` 1W/0R · `daze` 1W/0R · `dejojo` 0W/1R · `doberman-nishijima` 0W/1R · `eddventure` 1W/0R · `excelancer` 0W/1R · `idom` 0W/1R · `infiltration` 0W/1R · `kendeep` 0W/1R · `kizzie-kay` 0W/1R · `lord-knight` 1W/0R · `lox` 0W/1R · `meaty` 1W/0R · `mikesaftig` 0W/1R · `nage` 0W/1R · `odriman` 0W/1R · `onetruesnorlax` 0W/1R · `orochi` 0W/1R · `peluna` 1W/0R · `punk` 0W/1R · `queenkoa` 0W/1R · `ragkyo` 0W/1R · `rat` 0W/1R · `revill` 0W/1R · `riley` 0W/1R · `rocky` 0W/1R · `scarfed` 0W/1R · `shady` 1W/0R · `shine` 0W/1R · `smitty` 0W/1R · `smoib` 0W/1R · `snake-eyez` 1W/0R · `soap-eater` 1W/0R · `sonicfox` 0W/1R · `sosicknashfan` 0W/1R · `stealthy` 0W/1R · `supernoon` 1W/0R · `symbolist` 1W/0R · `thextreme` 0W/1R · `ticklememour` 1W/0R · `tim119` 1W/0R · `truedevin` 1W/0R · `uriel-legion` 0W/1R · `whitebl4ck` 1W/0R · `xyzzy` 1W/0R · `zato-van` 0W/1R · `zeno` 0W/1R · `zin` 0W/1R

**Need a human** (data/tournament-aliases.json — an id, or `null` to ignore):

- `TY` (page T_Y) — too-short: under three alphanumerics — add an alias row to confirm; 5 title(s), latest Fighter's Spirit 2023

**Weak matches** (short display-name key — confirm or `null` them):

- `Akaraien` → `akaraien` via name
- `Bodoque` → `bodoque` via name
- `Booshy` → `booshy` via name
- `Chetoo` → `chetoo` via name
- `Doberman Nishijima` → `doberman-nishijima` via name
- `Meaty` → `meaty` via name
- `Odriman` → `odriman` via name
- `Orochi` → `orochi` via name
- `QueenKoa` → `queenkoa` via name
- `ragkyo` → `ragkyo` via name
- `Revill` → `revill` via name
- `Riley` → `riley` via name
- `Rocky` → `rocky` via name
- `Shady` → `shady` via name
- `Smitty` → `smitty` via name
- `Smoib` → `smoib` via name
- `TheXtreme` → `thextreme` via name
- `Zin` → `zin` via name

**Waiting for footage** (11): ceraph ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, dyb ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, Maruko ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, Mocchii, Orochi Haohmaru ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, PLSX, ShadyImpostor, Strelitzia ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, Tito_Ed ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, Trema, YMST

## Rejects — titles that name a fighter but did not parse, per intake

Grammar variants are found by reading REJECTS, not successes (checklist 5e). Ten samples per
intake; the count is the whole population. Tōkon and 2XKO print this at fetch time from an
approximate shape; this is the precise version, straight from the parser.

**ggHighLevel** — 104

- `tqRrcwZU9OQ` no-char: GGST ▰ Gobou (#3 Ranked Ragna) vs FAB (TOP Ranked Potemkin). High Level Gameplay
- `2yWlld3X_Qw` no-char: GGST ▰ Tatuma (#1 Ranked Sol) vs Seisei (#2 Ranked Ragna). High Level Gameplay
- `rNl8bWuRyRA` no-char: GGST ▰ UMISHO (#1 Ranked Ragna) vs Mixyous (#2 Ranked Robo-Ky). High Level Gameplay
- `fWO6yjQdRvQ` no-char: GGST ▰ Seisei (#2 Ranked Ragna) vs Dabohaze (#2 Ranked Axl). High Level Gameplay
- `FYi4CQRICp4` no-char: GGST ▰ Kayos (Ragna) vs Wrathgazer (#2 Ranked Potemkin). High Level Gameplay
- `HkVT3WM9UU4` no-char: GGST ▰ Jonathan Tene (Ragna) vs GcYoshi13 (#5 Ranked Bedman). High Level Gameplay
- `5jncabKrKRA` no-char: GGST ▰ UMISHO (Ragna) vs Hazen (#2 Ranked Chaos). High Level Gameplay
- `zUwFkZjT2JE` no-char: GGST ▰ Seisei (Ragna) vs Tatuma (#3 Ranked Sol). High Level Gameplay
- `I8UDPB7NnFo` no-char: GGST ▰ Gobou (Ragna) vs Kaenbyou Rin (TOP Ranked Dizzy). High Level Gameplay
- `ayihoiuupOw` no-char: GGST ▰ Jonathan Tene (Ragna) vs Doren2k (#1 Ranked Jam). High Level Gameplay

**guiltyGearReplays** — 194

- `WLE3AViRZHk` no-char: GGST | Marron (I-No) VS Gobou (Ragna) | Guilty Gear Strive High level gameplay
- `zCHRtGU_euI` no-char: GGST | mugi (Nagoriyuki) VS seisei (Ragna) | Guilty Gear Strive High level gameplay
- `tApeKgUqcdc` no-char: GGST | seisei (Ragna) VS Pizza chef (Sol Badguy) | Guilty Gear Strive High level gameplay
- `RL5MRGSjhjo` no-char: GGST | seisei (Ragna) VS Sh0ve1 (Nagoriyuki) | Guilty Gear Strive High level gameplay
- `0qt6UclpjeI` no-char: GGST | Gobou (Ragna) VS Asura (Anji Mito) | Guilty Gear Strive High level gameplay
- `BQBWt0ejJ9Q` no-char: GGST | FAB (Potemkin) VS seisei (Ragna) | Guilty Gear Strive High level gameplay
- `vvBMvIhR_YU` no-handle: GGST | Gobou (Robo Ky) VS GG Player (Bedman) | Guilty Gear Strive High level gameplay
- `WgZmznCs-GI` no-char: GGST | Beshh00 (Beshh00) VS tatuma (Sol Badguy) | Guilty Gear Strive High level gameplay
- `SKhOU4mipog` no-char: GGST | Beshh00 (Beshh00) VS STEVEN (Sol Badguy) | Guilty Gear Strive High level gameplay
- `Vz5yCscmEE0` no-handle: GGST | FAB (Potemkin) VS GG Player (Bedman) | Guilty Gear Strive High level gameplay

**ggstBattleCollection** — 85

- `Y7kohK6tR5U` no-char: GGST2.0➤Rank 1st JAM / ジャム [ Doren2k ] vs DAY 3 RAGNA / ラグナ [ Jonathan Tene ] GuiltyGear Strive
- `29D9mRYwCXs` no-char: GGST2.0➤Rank 2nd HappyChaos / ケイオス [ Hazen ] vs DAY 3 RAGNA / ラグナ [ UMISHO ] GuiltyGear Strive
- `mY_-7boiJ98` no-char: GGST2.0➤Rank 3rd I-No / イノ [ Fishy ] vs DAY 3 RAGNA / ラグナ [ UMISHO ] GuiltyGear Strive
- `4nPAvPWgES0` no-char: GGST2.0➤Rank TOP NAGORIYUKI / 名残雪 [ SOL MUGI ] vs DAY 2 RAGNA / ラグナ [ seisei ] GuiltyGear Strive
- `CFGQ-7xD6gU` no-char: GGST2.0➤Rank 4th POTEMKIN / ポチョムキン [ Wrathgazer ] vs DAY 2 RAGNA / ラグナ [ Dodo ] GuiltyGear Strive
- `n61nhMc-0So` no-char: GGST2.0➤Rank 2nd JOHNNY / ジョニー [ H2O ] vs DAY 2 RAGNA / ラグナ [ seisei ] GuiltyGear Strive
- `YdG0PzKLbKQ` no-char: GGST2.0➤DAY 2 RAGNA / ラグナ [ seisei ] vs Rank TOP JAM / ジャム [ HAYASHI/林 ] GuiltyGear Strive
- `apLm2F6p9_Y` no-char: GGST2.0➤Rank 6th Millia / ミリア [ ONEMORE/ワンモア ] vs DAY 1 RAGNA / ラグナ [ seisei ] GuiltyGear Strive
- `WkuSeXFqKkA` no-char: GGST2.0➤Rank TOP Ramlethal / ラムレザル [ saryu ] vs DAY 1 RAGNA / ラグナ [ seisei ] GuiltyGear Strive
- `SWkXhwuPzjc` no-handle: GGST2.0➤Rank 2nd JOHNNY / ジョニー [ H2O ] vs Rank 2nd A.B.A / アバ [ GG Player ] Guilty Gear

**ggstHq** — 224

- `6qVguuiFQEo` no-char: Guilty Gear Strive 5.4 Gobou Ragna VS FAB Potemkin First To 3 HIgh Level Gameplay
- `y96OM8N2GlM` no-char: Guilty Gear Strive 5.4 Baaru Ragna VS Hime Axl High Level Gameplay
- `iaEFbm5i12U` no-char: Guilty Gear Strive 5.4 Diaphone Ragna VS Sofa Soldier Bedman High Level Gameplay
- `EzuyUYEcgn8` no-char: Guilty Gear Strive 5.4 Gobou Ragna VS Asura Anji High Level Gameplay
- `u_4NrsIWNiE` no-char: Guilty Gear Strive 5.4 Nage Ragna VS Altwaltz Unika High Level Gameplay
- `a_dZzbJP8Yo` no-char: Guilty Gear Strive 5.4 Kazunoko Ragna VS Denjuro Unika High Level Gameplay
- `RyJlZ-yugas` no-char: Guilty Gear Strive 5.4 Gobou Ragna VS Roysol Sol First To 3 High Level Gameplay
- `rgLKGxVd0IQ` no-char: Guilty Gear Strive 5.4 Punk Ragna VS MajorMose Bridget High Level Gameplay
- `f3OxnzaD3K0` no-char: Guilty Gear Strive 5.4 Seisei Ragna VS Tights Zato High Level Gameplay
- `lSFFlGMvDJU` no-handle: GGST 5.3 Leo Faust VS Doram Unika #ggst #guiltygear #guiltygearstrive #ggsthq #ggstfaust #ggstunika

**ggstHighRank** — 64

- `mL3USynwDfE` no-char: GGST 🔥 #2 ASUKA (chocoservant) vs #5 RAGNA (Gobou) | High Level Gameplay
- `zdRbvNQDuyg` no-char: GGST 🔥 #3 JACK-O (Nitro's No.1 fan) vs DAY 3 RAGNA (Scripter322) | High Level Gameplay
- `DEFLYNrL3v8` no-char: GGST 🔥 DAY 3 RAGNA (Daiji) vs UNIKA (kijuu jirou ( taka 3)) | High Level Gameplay
- `Dd5A4uit37Y` no-char: GGST 🔥 #6 HAPPY CHAOS (sanakan) vs DAY 3 RAGNA (PON) | High Level Gameplay
- `-urVyv61EcY` no-char: GGST 🔥 JAM (Tiger_Pop) vs DAY 3 RAGNA (ZIN) | High Level Gameplay
- `Bqcg87QdR_Y` no-char: GGST 🔥 DAY 2 RAGNA (Gobou) vs SOL (Toko) | High Level Gameplay
- `Eh7_-yk9zAM` no-char: GGST 🔥 #2 MAY (AZESUKE) vs DAY 2 RAGNA (seisei) | High Level Gameplay
- `Tf933i7L4do` no-char: GGST 🔥 DAY 2 RAGNA (Baaru) vs DIZZY (kaen neko rin) | High Level Gameplay
- `uPhueLdSSzA` no-char: GGST 🔥 DAY 2 RAGNA (ragkyo) vs SOL (Revo roi) | High Level Gameplay
- `evLWH5VwbGg` no-char: GGST 🔥 #1 NAGORIYUKI (Hotashi) vs DAY 2 RAGNA (Vin) | High Level Gameplay

**yumegiwa** — 14

- `RIkzBJvNjfQ` no-vs: 【磁界王-BARELL-（梅喧 Baiken）VSぜろみく（Bedman? ベッドマン？）】#ggst  No.475 日曜から夜更し 🔥Ver2.1🔥Season5🔥
- `nBcyv4eItqY` no-char: 【H2O（ジョニーJohnny）VS 薄いソル（Sol ソル）】#ggst  No.473 日曜から夜更し 🔥Ver2.1🔥Season5🔥
- `rO4gWv7qSns` no-vs: 【愛乃はぁと様（Ramlethal ラムレザル）VSチンパンジーのあーちゃん（Bedman？Elphelt ベッドマン？ エルフェルト）】#GGST No.398日曜から夜更かしLosersFinal
- `P2QYhy4QwR0` no-handle: 【薄ィー（Johnny ジョニー）VS BB Player（A.B.A アバ）】#GGST No.393日曜から夜更かし Losers Pool🔥Season4
- `6ZBQ7svIWWI` no-vs: 【 アトラ（Ino イノ）VSぷろとちゃん（Anji アンジ）】#GGST No.386日曜から夜更かし Winners Top4🔥Season4
- `fohn_xFZohw` no-handle: 【 アトラ（Ino イノ）VS BB Player（A.B.A アバ）】#GGST No.386日曜から夜更かし Winners Top8🔥Season4
- `gZPaxUXezk0` no-vs: #GGST コメコメ（Asuka 飛鳥）Season3 Winning Matches🔥High Level Gameplay
- `cZzEnQrJhEw` no-vs: #GGST PAR｜Daru_I-No（Ino イノ）Season3 Winning Matches🔥High Level Gameplay
- `anS_kxvclOE` no-char: 【ぷろとちゃん@youtube（Anji アンジ）VS GGSTメンヘラじじい】No.341 日曜から夜更かし Losers Pool
- `0UkzEnpspFU` no-char: 【Jonathan（Zatoザトー）VS JIG｜ナゲ（Faust ファウスト）】No.1 GGST Battle Party Winners Top4

**guiltyGearVods** — 8

- `WG8YmGoRJIw` no-char: GGST ✪ HAZEN (#1 Ranked Chaos) VS CLAIRE (Day 2 Ranked Ragna) | GGST High Level Match Replay
- `XZzM8M9a7WI` no-char: GGST ✪ SEISEI (Day 1 Ranked Ragna) VS LIN (#4 Ranked Jam) | GGST High Level Match Replay
- `izatA3Xojak` no-char: GGST ✪ SUZUKI (#3 Ranked Ephelt) VS IDOM (#1 Ranked Testament) | GGST High Level Match Replay
- `01YMW3oFMEU` no-char: GGST ✪ DARU_I_NO (#1 Ranked I-NO) VS FAB (#5 Ranked Potemkim) | GGST High Level Match Replay
- `xM4jHRxrQHs` no-char: GGST ✪ SnowFight Bard (#3 Ranked Dizzy) VS FAB (#4 Ranked Potemkim) | GGST High Level Match Replay
- `JDmsHP7Oj8Q` no-char: GGST ✪ LEE JEONG (#3 Ranked Slayer) VS FAB (#4 Ranked Potemkim) | GGST High Level Match Replay
- `8FrJu3LR5LI` no-char: GGST ✪ FUBUKI (#1 Ranked Testament) VS JIKISHIRONE (#5 Ranked Ramlet) | GGST High Level Match Replay
- `VI8BzvUHRtE` no-vs: GGST ✪ TOP 1 ANJI IS UNSTOPPABLE 🔥 | GGST Strive High Level Match Replay

## Residue — text no roster span covered

A new nickname, a DLC fighter or an uploader typo surfaces here as a counted
line with its literal text, instead of vanishing into a silently shorter side.

RANK_PREFIX leak (parse.ts): **0** residue line(s) over 0 miss(es) still carry a rank-shaped token ("#1 Ranked", "Rank 1st", "Rank TOP", "HIGH RANK", a bare "#2"). Zero means every measured spelling was stripped on the rows the parser rejected; a non-zero line names the spelling to add.

- 71× `No 日曜から夜更かし`
- 53× `on line 日曜から夜更かし No`
- 53× `バトコレ シンキスクです`
- 44× `日曜から夜更かし No`
- 30× `バトコレ`
- 22× `JPN on line 日曜から夜更かし No`
- 21× `バトコレの`
- 10× `JPN on line No 日曜から夜更かし`
- 10× `OnlineTournament No 日曜から夜更かし`
- 7× `Azuka`
- 7× `JPN 日曜から夜更かし No`
- 7× `バトコレ スレイヤーとシンキスクです`
- 6× `on line ON 日曜から夜更かし No Cグループ`
- 6× `on line ON 日曜から夜更かし No Dグループ`
- 5× `Gobou Tries`
- 5× `Season on line 日曜から夜更かし No`
- 5× `テスト`
- 4× `Doram`
- 4× `Gobou No`
- 4× `on line ON 日曜から夜更かし No グループ`
- 4× `TOP No 日曜から夜更かし`
- 3× `ALL Taunts Respects in English in Japanese`
- 3× `Arc World Tour Restream LET S WATCH`
- 3× `BB FAB`
- 3× `Character Reveal Trailer`
- 3× `GG FAB`
- 3× `Gobou GG`
- 3× `HappyGRJ`
- 3× `hoochoo mocchi part`
- 3× `Jhonny`
- 3× `No 日曜から夜更かし Bグループ`
- 3× `No 日曜から夜更かし グループ`
- 3× `Noedda`
- 3× `on line ON 日曜から夜更かし No Bグループ`
- 3× `ROAD TO SUB SUB TO CHANNEL`
- 3× `TY GG`
- 3× `Tyurara Tries`
- 3× `UMISHO GG`
- 2× `Ain GG`
- 2× `Baaru GG`
- … 733 more

## Replay Theater cross-check

A second reading of **11467** of our own records, from the catalogue's
UNTAGGED entries — online replays it indexes that we also parse from a tracked
channel. It changes nothing: a disagreement is recorded in
data/theater-disagreements.json with both claims, never written into a record.
The catalogue does not outrank a confident parse and never outranks a human
override.

_On this game the witness is NEAR-DEPENDENT: measured 2026-09-07, the catalogue's_
_upload_date equals the VOD's publish date on 97.27% of overlapping rows, so the_
_submitter most likely read the same title our parser did. Agreement is a_
_consistency check on two readers of one title; disagreement is a title at least_
_one of them misread._

_Measured on the last full sweep, at catalogue entry 495703. 3600 catalogue video(s) are ones_
_we do not hold from a tracked channel; 6 are VODs the catalogue segments, which the intake owns._

| field | population | agree | partial | disagree | cannot witness |
| --- | ---: | ---: | ---: | ---: | ---: |
| players (both handles) | 11466 | 11358 (99.06%) | 105 | 3 | 1 |
| characters (per side) | 22934 | 22909 (99.89%) | 6 | 19 (0.08%) | 0 |

Side order differed on **1** record(s); the comparison realigns on the
handles before reading characters, so a swapped pair is not counted twice as a
character disagreement. Handles are compared sponsor-stripped on both sides.

**1** record(s) carry a placeholder handle on the catalogue's side
(`Unknown Player`, `GG Player`, …) — a witness that declined to name the player, held
out of the players row rather than scored as a miss. Their characters are still compared.

Of the 111 side(s) whose handles did not match, **8** are ours carrying extra text
the catalogue does not, **11** are theirs carrying a team tag THEATER_SPONSOR does not
strip yet, and **92** are genuinely different names — the only bucket worth reading one
row at a time. Reported, never scored: substring matching on handles is the kind of
guessing this module refuses.

**22 disagreement(s)** — both claims, ours first:

- `UzGiYOr8vKk` side 0 characters: **millia-rage** vs catalogue **leo-whitefang** — GGST | Heko-Chan (Millia) VS Leo (Faust) | Guilty Gear Strive High lev
- `NMSksktmplE` players: **御覧, butigire-beyblade** vs catalogue **goran, kal** — 【御覧(Testament テスタメント)VS BUTIGIRE BEYBLADE(Nagoriyuki 名残雪)】#GGST No.376
- `PUzomT08YG8` side 0 characters: **asuka-r** vs catalogue **may** — GGST | Gobou (Asuka) VS Hemhemee (May) | Guilty Gear Strive High level
- `lSyBfeZBbh0` side 0 characters: **johnny** vs catalogue **i-no** — GGST➤ Rank 4th IJOHNNY/ ジョニー [ Dr_Spiderman97 ] vs Rank 2nd BEDMAN? / 
- `lSyBfeZBbh0` side 1 characters: **bedman** vs catalogue **sin-kiske** — GGST➤ Rank 4th IJOHNNY/ ジョニー [ Dr_Spiderman97 ] vs Rank 2nd BEDMAN? / 
- `ZuU0u_JylSc` side 0 characters: **sol-badguy** vs catalogue **ky-kiske** — GGST➤ Rank 1st SOL / ソル [ UMISHO ] vs Rank 7th SLAYER / スレイヤー [ $1.50 
- `ELWpsSY-0nQ` side 0 characters: **happy-chaos** vs catalogue **queen-dizzy** — GGST | Hazen (Happy Chaos) VS KingAfrica4 (Dizzy) | Guilty Gear Strive
- `XKAMEdee2ko` side 1 characters: **ramlethal-valentine** vs catalogue **johnny** — GGST➤Rank TOP JOHNNY / ジョニー [ NBNHMR ] vs Rank 3rd RAMLETHAL / ラムレザル [
- `0mFhJNy1QKk` side 1 characters: **goldlewis-dickinson** vs catalogue **asuka-r** — GGST➤Rank 7th SLAYER / スレイヤー [ Orphen ] vs Rank 1st Goldlewis / ゴールドルイ
- `mZYs2n2Zxts` players: **ナケ, フシン** vs catalogue **nage, bushin** — 【JIG|ナゲ(Faust ファウスト)VS ブシン(Slayer Leo スレイヤー レオ)】#ggst No.442 日曜から夜更し �
- `eMCZp4mVSro` side 0 characters: **nagoriyuki** vs catalogue **goldlewis-dickinson** — GGST | Gobou (Nagoriyuki) VS Garmiria (Millia) | Guilty Gear Strive Hi
- `XT9YPacG0Pw` side 0 characters: **unika** vs catalogue **asuka-r** — GGST➤Rank 7th UNIKA / ユニカ [ Zato-Van ] vs Rank TOP Elphelt / エルフェルト [ 
- `RvaMM_V6Uts` players: **red-ditto, sloth** vs catalogue **redditto, sl0th** — GGST High Level Gameplay | #1 RANKED RAMLETHAL (Red Ditto) vs HIGH RAN
- `BEQ6hvSn42c` side 0 characters: **jam-kuradoberi** vs catalogue **bedman** — GGST2.0➤Rank 2nd JAM / ジャム [ 13 Year Hustle ] vs Rank 1st JAM / 紗夢 [ S
- `hUqQDD0CLqA` side 0 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Black Cat (Day 1 Robo-Ky) vs Namorisu (Dizzy). High Level Gamep
- `1Ssvp08QHnI` side 0 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Seisei (Day 1 Robo-Ky) vs Apollo (#5 Ranked Sol). High Level Ga
- `4PNqzwKZt5g` side 0 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Gobou (Day 1 Robo-Ky) vs Goldjin0 (Day 1 Robo-Ky). High Level G
- `4PNqzwKZt5g` side 1 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Gobou (Day 1 Robo-Ky) vs Goldjin0 (Day 1 Robo-Ky). High Level G
- `1PsurFV_sME` side 0 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Tyurara (Day 1 Robo-Ky) vs Seongmin (Day 1 Robo-Ky). High Level
- `1PsurFV_sME` side 1 characters: **robo-ky** vs catalogue **ky-kiske** — GGST ▰ Tyurara (Day 1 Robo-Ky) vs Seongmin (Day 1 Robo-Ky). High Level
- `_QWVcBVzYzw` side 0 characters: **robo-ky** vs catalogue **ky-kiske** — GGST2.0➤DAY 1 Robo-Ky / ロボカイ [ seisei ] vs Rank TOP LEO / レオ [ Jonaru 
- `KVp07tIERwY` side 1 characters: **robo-ky** vs catalogue **ky-kiske** — GGST2.0➤Rank TOP Giovanna / ジオヴァーナ [ Octova ] vs DAY 1 ROBO-KY / ロボカイ 

> ggstLowLevel: frozen since 2026-07-16, 19 record(s) carried.

_Generated 2026-12-14T00:13:19.899Z_
