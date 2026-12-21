# Stella Magica Reborn

An unofficial port of **Stella Magica** to **Stellaris 4.6 (Corona Borealis)**.

Stella Magica was a magical-girl themed Stellaris mod (events, technologies,
leaders, a crisis, ship components and a special species) built for Stellaris
**2.2**. It has been abandoned and no source repository exists, so this port
starts from the files published on the Steam Workshop:

- Original: Steam Workshop item [1681924214](https://steamcommunity.com/sharedfiles/filedetails/?id=1681924214)
- All original content, art and writing belong to the original author.

The first content commit in this repository is the original mod exactly as
downloaded from the Workshop, so `git diff` against it shows every change made
during the port.

## Status

**Loads on vanilla Stellaris 4.6.0 with zero errors of its own.** Its error.log is identical
to a vanilla-only load. The original mod crashed 4.6 during loading, with 700+ errors.

This has **not been playtested** yet. Loading proves the scripts parse and reference
things that exist, but not that events fire in the right order or that the balance
still feels right. See "Playtesting checklist" below.

Every porting change is marked in the files with a `# PORT` comment explaining why.

### What changed from the 2.2 original

- **Jobs:** rewritten for the 4.x pop-group economy. Per-job outputs are unchanged.
  Defense armies now come from the job, as with vanilla soldiers.
- **Buildings:** building sets added. Job counts are in 4.x workforce units
  (100 = 1 job).
- **Leader traits:** classes mapped admiral/general -> commander and
  governor/ruler -> official. Bonuses use fleet/army/planet/council modifier blocks.
  The ruler trait applies only while ruling. Governor traits (Governor magi, Carefree
  Demeanor) apply to her planet and, when she governs the sector capital, the whole sector,
  as 2.2 governors did. The goddess traits' gray goo bonus, which the author left commented
  out because gray goo didn't exist yet, is enabled. The commander magi trait was buffed for
  the To the Stars balance (see "The Cephalopods hit hard").
- **A Goddess' Guidance:** +10 accuracy and tracking. 4.6 counts these in points, so the
  original's 0.10 did nothing.
- **Technologies:** `research_leader` expertise checks became council expertise checks.
- **Events:** fixed parse cascades that corrupted most crisis and dimension events.
  Updated leader creation, the bombardment handler (now a carrier event) and
  removed or renamed triggers and effects.
- **Species:** portraits moved to `portrait_sets`, plus a portrait category for
  playable Incubators.
- **Prescripted empires:** country flags come from `prescripted_flags`. The ruler class
  is now official. The Incubator empire no longer needs Utopia, because hive minds have
  no DLC requirement in 4.6.
- **Interface:** the top bar and sector resource groups were rebuilt from the 4.6 files,
  with grief cubes added.
- **Smaller syntax and renamed-key fixes** in name lists, armies, AI budget, deposits,
  components, country types, initializers and flags.

### Bugs in the original that were fixed

- The magitech ascension perk was visible to everyone (`NOT` -> `NOR`), and it can now
  only be taken once.
- Tech weight bonuses checked expertise traits that never existed (`field_materials`,
  and others).
- The Fervent crisis spawn check never excluded player or fallen empire space.
- The Fervent constructor cap stopped the whole reinforcement cycle.
- The leader-death "alive" flags were never cleared.
- Three event options pointed at misspelled localisation keys.
- An initializer was missing its `=`.

### Known leftovers

- `stella_leader.9` is unreachable in the original as well: the `ultra_madoka_spawned`
  flag is never set.
- `common/species_name/` was never loaded, even in 2.2, and the author's comment
  says it isn't needed. It is left as-is.

## Playing with all the content

**Quickest:** in the empire selection screen, pick the preset **United Earth (To the Stars)**.

**Or build your own** with these settings:

| Setting | Choose | Why |
|---|---|---|
| Origin | **The Unified Earth** | Gives you **Governance** and starts with Cortical Implants |
| Ethics | Anything **except Fanatic Xenophobe or Gestalt** | Those block Magical Legacy |
| Civic 1 | **Magical Legacy** | Unlocks the original Stella Magica story and most TtS content: contracts and wishes, MagOps, Ryouko and the Consensus arc, the disclosure policy, rationing, the Church of Hope |
| Civic 2 | **Mahou Shoujo Youkai** | Needs Magical Legacy. Unlocks the MSY office, recruitment drive and mentor event |

That build unlocks everything and still fits the 2 civic points you start with. A few years in, an
event asks whether to **recognise the Church of Hope**: say yes to unlock its tech, churches and
visions (any ethics can).

**Governance** comes only with The Unified Earth origin. With any other origin, everything except
the Directorate's priorities and the TCF Conspiracy still works.

**The Cephalopods need no setup.** Their empire, the /Thinker-preserving Tentacle, is a preset that
spawns at game start like the other presets. To be sure it appears, set it to **Spawning Forced** in
the empire list. From year 40 they may send enforcement fleets against empires with **Magical Legacy**
(20% a year), and by year 60 they certainly do, so the build above makes you a target. To start a
campaign right away, open the console and run `event stella_tts_ceph.70`. Each campaign is a war they declare on you. Their mothership holds a
forward base on your border and their swarms raid your colonies; until you destroy their pulsar harvester, ships
that stray far from your space blink straight back to the front. Destroying the mothership ends the war with a truce. They are Fanatic Purifiers: they never negotiate, until Ryouko wins over the Consensus. Then they
give up purification and become an ordinary xenophobic empire: their wars end and they sign a truce with you. They show up in your
galaxy even if you don't build for TtS.

**Designing your own Cephalopods.** In the empire editor, give any non-gestalt empire the
**Consensus Vanguard** origin. That unlocks the Thinker species traits (Mind Backups,
Empathize-Opening, Emotionless). Everything else is up to you: portrait, name, ethics, civics, flag.
Then, in the empire list:

1. Set your empire's spawn setting to **Spawning Forced**.
2. Optionally set the built-in **/Thinker-preserving Tentacle** to **Spawning Forbidden**, so it
   doesn't also appear as an extra empire.

At game start, one Consensus Vanguard empire becomes the Tentacle. It launches the campaigns and is the
empire the other arcs refer to. A custom empire is picked first, and the built-in one only if there is
none. If both spawn, the built-in one is just an ordinary Fanatic Purifier AI and never
launches campaigns. Forbidding the built-in
empire without making your own turns the Cephalopod War off. You can also play as your Cephalopods.

## New content: To the Stars

Beyond the port, the mod adds new content inspired by Hieronym's Madoka Magica fanfic
*To the Stars*: the MSY and Governance, the Cephalopod War, contracts and wishes, the Church of
Hope, Shizuki Ryouko and her mission to the Thinker Consensus, story questlines from the fic (Aurora and New Athens, Ryouko's first tour, the Orpheus raid, Terra Roja and many more), a disclosure policy, new ship components and an origin. All of it uses the
`tts_` prefix. See [docs/TTS_CONTENT.md](docs/TTS_CONTENT.md).

**Magical girls are Puella Magi.** Every To the Stars magical girl leader (Ryouko, the
Mitakihara Four, Asami and the other legendary girls, contract girls, the MagOps founder) is
made a Puella Magi the way the original mod's girls are. She gets a species of her own with the
Puella Magi trait (immortal, +2 skill) and the magi trait for her class. Mami, Yuma, Kyouko and
Sayaka use the original mod's portraits. The others have no art of their own, so they keep their
species' look in a "Puella Magi" subspecies. Girls who joined in a game already in progress are
converted within a month (`stella_tts_puella.1`). To rebuild them right away, for example after
adding the portrait submod mid-game, open the console and run `event stella_tts_puella.2`.

**Optional: Madoka portraits.** With [圆环的庇护](https://steamcommunity.com/sharedfiles/filedetails/?id=3250607992)
installed, add the submod in [compat/madoka_portraits](compat/madoka_portraits) and load it after
both mods. The original's Madoka, Homura, Sayaka, Kyoko and Mami then use that mod's portraits, and
every other To the Stars magical girl gets one of its magical girl portraits.

**The Cephalopods hit hard, and magical girls are the answer.** Cephalopod ships have blink
drives: +30 evasion, +20% weapon damage and +25% hull, on top of their shields, armor regeneration
and range. Their task forces are large: a mothership with 4 Leviathans, raiding swarms of 5-6
Skirmishers and 3 Harriers, and later an incursion of 4 Leviathans and 6 Harriers. A magical girl
in command of a fleet gives +30 tracking, which cancels the blink drives, plus +15% fire rate and
+10% damage. Without one, your ships miss far more often. Blink Interdiction gives every ship +10
tracking, a partial answer.

**Grief Studies at the start.** Magical Legacy and Entropic Wardens empires start with Grief
Studies. In the original it had to be researched. The grief cube resource stays hidden until the
tech is known, and To the Stars content hands out grief cubes from the start
(`stella_tts_inst.6`, which also catches games in progress).

## Tests

- `python -I tools/validate.py`: static checks (parsing, encoding, references, modifiers,
  localisation, ship designs, assets).
- `python -I tools/test_validator.py`: proves the validator still catches seeded mistakes.
- `python -I tools/ingame_test.py`: loads the mod on vanilla Stellaris and fails on any new
  error or crash. Close the game first.

## Compatibility

Tested (loaded and played) in a 79-mod playset that includes Gigastructures, NSC3, UI Overhaul Dynamic,
Stellar AI, Real Space, Planetary Diversity, 圆环的庇护, the Mass Effect mods and others.
It loads without crashing, and no errors point at Stella's own files.

- **No shared objects.** None of Stella's traits, techs, buildings, jobs, components,
  ship designs, special projects or localisation keys are defined by any of those mods.
  All of its event namespaces start with `stella_`.
- **Resource bars.** The resource key is `grief_cube`, the same key
  [Universal Resource Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=1595876588)
  (URP) already lists. Adding a resource to the top bar means overriding
  `interface/resource_groups/topbar_other_resource_groups.txt`, and only the
  **last-loaded** copy of that file is used. That was verified in-game. Gigastructures,
  Ethics and Civics Classic and Stella all override it.
  - **With URP:** load URP **after** all of those mods, at the bottom of the playset.
    Its list covers vanilla, Gigastructures, EaC and grief cubes, so everything shows.
  - **Without URP:** Stella's own copy (vanilla 4.6 plus grief cubes) is used if Stella
    loads after the other overriding mods. Otherwise grief cubes won't appear in the
    top bar. They still work, and are shown in costs and tooltips.
  - Because the key is shared, another mod that also defines `grief_cube` (the old
    Madoka Magica NEW did) would conflict with this one.
- **Universal Game Rules Patch.** It replaces the vanilla `has_upgraded_capital` triggers
  with versions that reference Ancient Cache of Technologies buildings. Without ACOT, this
  logs harmless errors wherever any building checks capital tier, Stella's Magi Center
  included. That is not a Stella bug.

## Playtesting checklist

Start a game as the "humans_stella" prescripted empire, which has the Magical Legacy
civic, or as the Incubators. Then check:

1. The opening story event (`stella_story.0`) appears, and the debug options event
   (`stella_debug.2`) offers its settings.
2. Grief Cube Studies is already researched, and grief cubes show in the top bar
   (with UI Overhaul Dynamic, in the strategic resources dropdown).
3. Magi Organization Center: it can be built, its jobs fill, it produces grief cubes,
   and the Grief Cube Distribution decision works.
4. The magi leaders the story creates get their traits, and those traits show icons.
5. Console shortcuts for testing: `event stella_story.0`, `event stella_crisis.8`
   (spawns the Fervent), and `research_technology stella_tech_grief_studies`.

**To the Stars content** (play the United Earth preset). Turn on `debugtooltip` to see event IDs:

6. The Cephalopod empire (/Thinker-preserving Tentacle) exists in the galaxy at game start.
7. Cephalopod War: `event stella_tts_ceph.2` (run as the Cephalopods: `play` their country ID
   first, then `play` back) launches a campaign against a Magical Legacy empire. Kill the
   mothership and the wreck special project should appear.
8. Characters: `event stella_tts_faces.2` (Ryouko), `event stella_tts_four.2` (Mami),
   `event stella_tts_four.4` (Yuma), `event stella_tts_four.6` (Kana).
9. The Consensus arc: `event stella_tts_cons.2` (needs Ryouko and the Cephalopod empire alive).
10. Church of Hope: `event stella_tts_hope.10`. Incubators: `event stella_tts_qb.2`.
    Governance: `event stella_tts_gov.2`. Hidden war: `event stella_tts_hidden.2`.
11. Soul gems: kill a magical girl leader (`kill_leader` on Ryouko); her soul gem should
    usually be recovered a month later.
12. Grief Cube Crisis: run a grief cube deficit; the situation should start on its own.
13. TCF Conspiracy (Governance empires): `event stella_tts_tcf.2` starts the situation; pick an
    approach and watch for the stage events and the Rogue Planet special project at the end.
14. Blink and Armstrong: during a Cephalopod campaign, a pulsar harvester event follows ~90 days
    after launch (needs an unclaimed pulsar). `research_technology tech_tts_project_armstrong`
    then shows the Armstrong Jumpstrike decision on the capital.
15. Friends: `event stella_tts_friends.2` (Asami), `.4` (Asaka), `.6` (Nadya), `.8` (Patricia),
    `.10` (Clarisse van Rossum), `.12` (Sayaka), `.14` (Simona).
16. Homura's faction: `event stella_tts_homura.2` (the letter), `event stella_tts_homura.3` (contact).
17. Bodies and families: `event stella_tts_eden.11` (the Matriarchies); Reformat fires on its own
    (needs MSY Divisions and a magical girl commander).
18. X-25: `event stella_tts_x25.2` (the colony; then finish the Task Force Rhamnusia project).

## Installing locally

1. Create `Documents/Paradox Interactive/Stellaris/mod/stella_magica_reborn.mod`
   with:

   ```
   name="Stella Magica Reborn"
   path="C:/Users/<you>/OneDrive/Documents/GitHub/stella-magica-reborn"
   supported_version="v4.6.*"
   ```

2. Enable "Stella Magica Reborn" in the Paradox launcher playset.

## Publishing

This is a port of someone else's work. Please get the original author's
permission (or at least credit them prominently) before re-uploading it to the
Workshop or anywhere else.
