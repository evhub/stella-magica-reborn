# Stella Magica Reborn - Madoka Portraits

Optional compatibility submod. It needs **Stella Magica Reborn** and **圆环的庇护**
(Workshop 3250607992), and must load **after both**.

- The original mod's Madoka, Homura, Sayaka, Kyoko and Mami use 圆环的庇护's portraits.
  Yuma and Kyubey keep Stella's own.
- To the Stars magical girls the original never drew (Ryouko, Asami, contract girls and the
  rest) get one of its generic magical girl portraits.

It works by replacing two Stella Magica Reborn files of the same path:
`gfx/portraits/portraits/stella_portraits.txt` (portrait groups) and
`common/scripted_effects/stella_tts_portrait_hooks.txt` (the `tts_puella_magi_generic` hook), and by
adding a Puella Magi portrait set for the generic portraits
(`common/portrait_sets/stella_madoka_portrait_sets.txt`). Keep them in sync when the main mod's
copies change.

To install as a local mod, point a descriptor in `Documents/Paradox Interactive/Stellaris/mod/`
at this folder.
