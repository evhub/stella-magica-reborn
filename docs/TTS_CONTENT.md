# To the Stars content plan

This is new content inspired by Hieronym's *To the Stars* (TtS), a long Madoka Magica fanfic
set centuries after the anime, in which humanity, governed with AI help and supported by an
organized magical girl society, fights an alien war.

This is **original game content written in the spirit of the fic**, not a reproduction of it.
Names and concepts come from the story; all text is new. Where the fic's details are uncertain,
the content makes its own choices. Every TtS object uses the `tts_` prefix (events use the
`stella_tts_*` namespaces) so it is easy to find and can't collide with the original mod.

## What's in the mod

| Wave | Content | In-game load test |
|---|---|---|
| 1. Institutions | civics Governance and Mahou Shoujo Youkai, techs Cortical Implants, TacComp, MSY Logistics and MagOps Doctrine, MSY Regional Office and MSY Liaison job, MagOps Squad army, leader traits TacComp, Teleporter, Clairvoyant, Healer and MSY Veteran, founding events | passed |
| 2. The Cephalopod War | enforcement campaigns against magic-using (Magical Legacy) empires: mothership and raiding swarms, reinforcement cycle, victory, wreck study, Cephalopod Analysis tech | passed |
| 3. Contracts and wishes | periodic contracts with four wishes (prosperity, healing, protection, knowledge); a demon outbreak risk when grief cubes run out | passed |
| 4. The Church of Hope | recognised by event (any Magical Legacy empire, any ethics), Theology of Hope tech, Church of Hope and Priest of Hope job, Priestess of Hope trait, visions of the Goddess; faith halves demon outbreak risk | passed |
| 5. Familiar faces | Shizuki Ryouko joins MagOps; her teleporter strike on the Cephalopod mothership; an MSY mentor | passed |
| 6. Policy and society | Magical Girl Disclosure policy; Grief Cube Rationing and MSY Recruitment Drive edicts | passed |
| 7. Ship components | TacComp Fire Control and Soul Gem Resonator; also a fix so the original magitech components work again | passed |
| 8. Origin | The Unified Earth (includes Governance, so all TtS content fits the starting 2 civic points). Governance was also a civic until it was made origin-only, so the two no longer overlap | passed |
| 9. The Thinkers | the Cephalopods as a real AI empire, always spawned: the /Thinker-preserving Tentacle (Fanatic Purifiers, aquatic molluscoids on the Great Sea), Thinker traits Mind Backups, Empathize-Opening and Emotionless, origin Consensus Vanguard (better shields, regenerating armor, range, early techs), hyphenated star-name name list; they launch the wave 2 campaigns from year 40 (20%/year; certain from year 60, then after each 20-year cooldown; console `event stella_tts_ceph.70` starts one now). Also the United Earth preset empire | passed (load); galaxy spawn not yet playtested |
| 10. The Consensus | Vol IV arc: Peace-cultivating of /Ahimsa-extending contacts Ryouko with Homura's claim that /Thinker-preserving is compromised; Ryouko travels to the Thinker galaxy and seeks the support of /Somatic-diversity (share soul gem research) and /Eukleia-chasing (ceremonial duel or Martial Debate); with enough support the Consensus withdraws its mandate (no more campaigns, /Thinker-preserving censured, Consensus Envoy trait, Contact with the Consensus). Ryouko now appears for any species | passed |
| 11. The MSY and the Mitakihara Four | MSY Divisions tech: Soul Guard army, Black Heart Operations and Consult the Far Seers edicts; legendary leaders Tomoe Mami (Field Marshal, flagship HSS Georgy Konstantinovich Zhukov), Chitose Yuma (Leadership Committee), Kuroi Kana (Director of the Black Heart) and Sakura Kyouko (the Church's first priestess); the Ribbon Chamber (unique; doubles visions of the Goddess); Version Two Tactical Computers tech; United Earth name list | passed |
| 12. The war grows | named magical girl leaders (Ryouko, Mami, Yuma, Kana, Kyouko) never age; when one falls, 70% chance her soul gem is recovered and she is restored in a new body, otherwise the Goddess takes her home; a Cephalopod campaign that lasts three reinforcement cycles escalates into the Incursion (heavy battle group), answered by convening the Emergency Defense Committee or holding the line | passed |
| 13. The Grief Cube Crisis | a 4.x situation started automatically by a grief cube deficit: four stages weaken armies, morale and order and let demons through; approaches Ration the Cubes, Emergency Hunts or Deal with the Incubators; a recognised Church of Hope slows it; at the end, Mass Despair | passed |
| 14. The Incubators | Kyubey calls every decade or so: a proposal to expand contracting (grief cubes and a Contract Boom, or refuse) or a request for spent cubes (traded for physics research); an Incubator turns up at the Ribbon Chamber to observe the visions; during a Cephalopod campaign the Incubators share intelligence on the Thinkers | passed |
| 15. Governance and society | the Directorate sets a 10-year priority (Military Affairs, Colonial Affairs, the Science Division or Public Order); the Mages First movement returns after public disclosure (answer with solidarity, a Soul Guard crackdown or privileges); Ryouko's Version Two TacComp becomes Clarisse (keep her: Clarisse trait, or report her for research) | passed |
| 16. Medicine and salvage | ascension perk Soul Gem Medicine (army health, cheaper MagOps upkeep, more grief cubes, and fallen magical girls' soul gems are recovered far more often); destroying a Cephalopod fleet can yield salvage: study the regenerating armor or the shield emitters | passed |
| 17. The hidden war | with Kuroi Kana on the council, the Black Heart notices Cephalopod raids are too accurate; the trail leads to Utopia Unbound, a hidden network dealing with the aliens; purge it at once, or keep watching and find the evidence left by Divine-seeking (Homura), which makes the Consensus arc come sooner and counts as support before the Consensus | passed |
| 18. Custom Cephalopods | the Consensus Vanguard origin and Thinker traits can be picked in the empire editor; at game start one Consensus Vanguard empire is chosen as the /Thinker-preserving Tentacle (a custom one first, the built-in preset as fallback), so players can design their own Cephalopods or turn the war off (see README). When the Consensus withdraws the mandate, the Tentacle also stops being a Fanatic Purifier (fanatic xenophobia softens, invalid civics removed), recalls its task force, ends its wars and signs a truce. The built-in presets now name a government and fit the trait limits | static checks |
| 19. The TCF Conspiracy | Governance empires (from year 45): a defense platform fires on a liner and starts the situation The TCF Conspiracy (someone has a backdoor into the Trusted Computing Framework). Approaches Watch and Wait, Patch the Framework (research slows, AI failures stop) or Task Force Monteagle (MSY empires; energy and grief cube upkeep); the Church, Kana's Black Heart and Divine-seeking's evidence speed it up. Sabotage along the way: overloaded grief cubes spawn demons, AI blackouts, puppet magical girls and soul-gem drones, a hijacked defense grid; a recording warns of Laplace's Demon. At the end the special project The Rogue Planet finds the precognition engine: shut it down (Framework Restored), keep it (Laplace's Insight) or let the Church guide us. While the conspiracy is loose, the Cephalopods anticipate our fleets. Also renamed the Emergency Defense Council to Committee, as in the fic | static checks |
| 20. Blink and Armstrong | each Cephalopod campaign builds a spacetime harvester at an unclaimed pulsar (nearest within 20 jumps of the target, else any): while it runs their ships are faster and harder to hit. 90 days in, the target learns where it is and can send a military fleet (special project Strike the Pulsar Harvester, 90 days); destroying it (The Dying Light) gives Blink Theory. Techs Blink Theory (rare: from a harvester or after Cephalopod Analysis), Blink Interdiction (every raiding swarm sent against you arrives one ship short) and Project Armstrong (needs Wormhole Stabilization), which unlocks the Armstrong Jumpstrike decision: a strike team through a long-range wormhole at the mothership, once every five years (destroy it, wipe out the raiding swarms and stun its gunners, or fail; Ryouko doubles the chance of a direct hit) | static checks |
| 21. Friends and allies | seven more legendary magical girls (Magical Legacy empires; ageless, soul gems recoverable): Nakihara Asami (Gravity Mage; Ryouko serving; her wells raise the Armstrong Jumpstrike's direct-hit chance), Shirou Asaka (Barrier Mage; during or after the Cephalopod War), Nadya Antipova (Telekinetic; during a campaign), Patricia von Rohr (Drone Summoner scientist; Version Two TacComps), Clarisse van Rossum (MSY Historian councilor; Church recognised), Shizuki Sayaka (MSY Finance councilor; MSY Divisions) and Simona del Mago (Mind Reader; Homura's evidence and Ryouko serving). Medals: the Akemi Homura Medal (Ryouko's mothership strike, or a jumpstrike that destroys the mothership) and the Chitose Yuma Medal (a commander, when a campaign is defeated) | static checks |
| 22. Homura's hidden faction | an empire with Divine-seeking's evidence or the TCF recording finds the Valentin letter: Joanne Valentin, the vanished Prometheus director, was Akemi Homura. Look for her, and a year or two later Misa Virani (thought dead) brings her terms: stop looking, and gain Divine-seeking's Network (intel, evasion) and Misa as a commander with Many Bodies (soul split across bodies: soul gem recovery all but certain). Allied empires: during campaigns her cloaked ships can wipe out the raiding swarms (20%/year, 5-year cooldown); when an Incursion arrives, 50% chance she destroys it herself with her bow. Simona can also join through the network | static checks |
| 23. Bodies, minds and families | techs Project Eden (clinical immortality: leader lifespan +30, happiness; favoured by Governance) and Clone Bodies (Magical Legacy; soul gem recovery x1.5). The MHD offers a struggling magical girl commander Reformat (Reformatted trait) or minders and time (300 unity; Remembers Everything trait). Every decade or so the Kuroi, Shizuki and Zhou Matriarchies court the government: back one for 10 years (army and intel / energy and trade / building speed and minerals) or none (unity); the first time the Zhou are backed, Zhou Meiqing (Terrain Mage) joins | static checks |
| 24. The X-25 colony | Magical Legacy empires with MagOps (from year 30) find an unregistered cult colony run by Grigori DeWitt, where would-be magical girls have been disappearing. The special project Task Force Rhamnusia raids it: a bunker of cloned girls and implant-controlled guards (30% chance of a stealthed nuclear trap that costs grief cubes); rescuing the captive soul mage Sacnite Tafani gives a scientist leader (Soul Mage). Kyubey then mentions DeWitt believed he saw Homura alive, which opens the way to Homura's faction (wave 22). Also: The Unified Earth's description now mentions the Emergency Defense Committee and Projects Janus, Eden and Icarus | static checks |
| 25. Polish for a single playthrough | Governance is origin-only (the duplicate civic was removed). Cephalopod campaigns now declare war on their target (contact first if needed; purification war goal), so the task force can actually attack; destroying the mothership ends that war with a truce. A static audit confirmed every flag, event target, tech, trait and modifier the TtS chains check is set or defined somewhere | static checks |
| 26. Cephalopod reach | the forward position is now on the target's border (an unclaimed border system at least 3 jumps from its capital, else any unclaimed border system, else a colony-free edge system inside its space, then the old fallbacks), so the task force can no longer end up out of reach. A monthly order event (stella_tts_ceph.14) keeps the AI-run task force on task: a forward position that has drifted from the target's space moves to its border (this also fixes campaigns already under way), the mothership blinks back to it if it strays, swarms more than 3 jumps from the target's space blink back to it, and idle swarms are sent at the target's colonies (nearest within 6 jumps first). Destroying the pulsar harvester (The Dying Light) ends the blinking until the next campaign | static checks |

Every wave passed `tools/validate.py` and `tools/test_validator.py` before it was committed.

## Puella Magi leaders and Grief Studies

Every TtS magical girl leader is a Puella Magi, the way the original mod's girls are
(`tts_become_puella_magi` in `common/scripted_effects/stella_tts_effects.txt`). Girls the
original drew (Mami, Yuma, Kyouko, Sayaka) get a PuellaMagi species with its portrait, one per
portrait group (species flag `tts_pm_group_<group>`). The rest join a "Puella Magi" subspecies of
their own species (flag `tts_puella_magi`, found again with `is_subspecies`). All of them also get the class magi trait.
`stella_tts_puella.1` (monthly) converts girls from games in progress, and
`stella_tts_puella.2` (console) rebuilds them on demand. Portrait groups are named `stella_*` so
they cannot collide with other mods' groups; `compat/madoka_portraits` is an optional submod that
replaces `stella_portraits.txt` and `stella_tts_portrait_hooks.txt` (`tts_puella_magi_generic`) to use
圆环的庇护's portraits, and adds a PuellaMagi portrait set for them: a leader can only take a portrait
her species' class allows, so generic girls join a PuellaMagi species with those portraits.

**Balance.** Consensus Vanguard ships: +30 evasion, +20% damage, +25% hull (origin). Task forces:
mothership + 4 Leviathans; swarms of 5 (+1) Skirmishers and 3 Harriers; incursion of 4 Leviathans
and 6 Harriers. `leader_trait_admiral_magi` (every magical girl commander): +30 tracking, +15% fire
rate, +10% damage. Blink Interdiction: +10 tracking. Magical Legacy and
Entropic Wardens empires start with Grief Studies (`stella_tts_inst.6`), so the grief cube
resource is visible from the start.

## Ideas for later waves

- A MagOps tradition tree or ascension perk. Needs icon art.
- A Blink Cannon weapon component (needs a reusable weapon entity).
- More Cephalopod War events: refugees.
- The Aurora massacre as the opening of the first campaign.

## Testing

- `python -I tools/validate.py`: static checks for parsing, encoding, duplicate keys, event,
  tech and static modifier references, modifier names, localisation coverage and assets.
- `python -I tools/test_validator.py`: proves the validator still catches seeded mistakes.
- `python -I tools/ingame_test.py`: loads the mod on vanilla 4.6 and fails on any new error or crash.
