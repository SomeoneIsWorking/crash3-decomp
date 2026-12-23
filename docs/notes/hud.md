# The HUD's objects — Crash Bandicoot: Warped (`SCUS_942.44`)

Read from the disc's GOOL entries with crash-bandicoot-decomp's `tools/scripts/gool_lisp.py` (opcodes 47 to 70 mapped to
Crash 1's). A HUD object has 6, 13 or 14 in its projection byte (+0x120): its position (+0x60) is in screen pixels from the
centre of the picture (24.8, y up; the 4:3 picture is 512 across). The subtype is the halfword at +0xB4; the half above it is another field (0x0004 in a level).

| entry | subtype | what | x |
|---|---|---|---|
| `DispC` (0x4E938CCD) | 0 (and 32) | lives | 130 |
| | 1 | fruit | -200 |
| | 22 | broken crates | from -40 |
| | 13, 14, 15 | crystals, gems, the crate count in the bottom row; the bonus round's fruit, lives and crates | -200, 170, -36 |
| | 10 | the digits of its creator | from the creator's |
| | 11 | bonus tokens | -40, 0, 40 |
| | 25 | the time trial's clock: it grows in the level, turns its place into a screen one (`project-3d`) and flies to its corner | 172 (68 in levels 0x13, 0x17 and 0x1F), y -86 |
| | 4, 18 to 21, 29 | pause, menu and record texts | |
| `BosBC` (0x4AC392CD) | 0 | a boss's health bar | -220 |
| | 1 | its pieces, placed from the creator | |
| `BarOC` (0x4A53794D) | 8 | the plane levels' targets left | 170 |
| | 9 | the plane's health | -202 |
| | 10, 11, 12, 14 | their pieces, placed from the creator | |
| `BaROC` (0x4A56B94D) | 2, 3 | level 0x1F's place in the race | -192 |
| `HRdOC` (0x57A9B94D) | 3, 5 | the motorcycle races' place | -192 |
| `FruiC` (0x52DBC94D) | state 12 | a pickup flying to its counter, its `creator` | target at +0x90 |

`Gfx_DrawObjects` calls `Gfx_LoadRotation` first for each queued node (returning to +0xD8), with the node in `$sp` and the
primitive cursor in the scratchpad at 0x1F800014, so the cursor there bounds each object's packets. `Gfx_QueueObject`
puts a text (an animation of type 4) on the list at the build buffer + 0x209C instead; `Sys_MainLoop` hands each entry's
object to `Gfx_DrawText` 0x8001C824 (object, animation, text, ordering table, layer) after the queue, which draws from
the frame's cursor (+0x8).
