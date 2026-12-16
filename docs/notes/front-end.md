# Title scene and save — Crash Bandicoot: Warped (`SCUS_942.44`)

Read from the GOOL executables of scene 0x3C (TitOC, GamOC, DispC) and the time twister's CardC, decoded with Crash
2's opcode table (Crash 3's table 0x8005D120 is Crash 2's 0x8005C514 in order for ops 0 to 78, plus 79 to 81), and
from the card code in the hub's code module, disassembled from a RAM dump in the psx-crash port. Word indices are
code-item words as `gool_lisp.py` prints them.

## Objects

- `Gool_OpSpawn` 0x800376F8 calls `Obj_Spawn` 0x8001A42C (parent, type, subtype, argc, argv at sp+16, forced at
  sp+20), Crash 2's arguments; it stores the spawner at object + 0x50. A pointer is a valid object when
  `(int)v0 < -0xFE`.
- `Nsf_LookupEid` 0x80014B04 returns the NSD record; its first word is the resident entry when bit 0 is clear.
- EIDs as Crash 2's: TitOC 0x6E93B94D (type 27), GamOC 0x5452D94D (type 28), DispC 0x4E938CCD (type 4).

## Boot screens

TitOC's root (subtype 0, state 0) spawns subtype 8 (states 2 and 3, the SCEA text, a load hold with no pad test),
then 2 (state 6, Universal), 3 (state 10, the Naughty Dog crate), 37 and 5 (state 12, the clock) and 6 (state 35,
the title). Each trans waits `(lte data[N] (sub state-stamp stamp))` before it reads Start (pad 0x083840):

| word | screen | hold |
|---|---|---|
| 0x102 | Universal | data[147] 120 |
| 0x181 | Naughty Dog | data[147] 120 |
| 0x1CD | clock | data[83] 165 |
| 0x43C | title | data[101] 60 |

## Title menu

State 35 ends in state 37, which spawns the menu, subtype 7 (state 56). Its code `loc_0642` spawns the rows, DispC
subtype 19 with arguments row, text, frame, x, y, mode: NEW GAME (row 0) and, unless global 109 is set, LOAD GAME
(row 256, y -4096), from TitOC's text animation `data[165]` (font word 0x12D, "NEW GAME", "LOAD GAME", "SPYRO THE
DRAGON DEMO"); with global 189's cheat bit a third row at `path-radius`. The cursor is anim-counter. Start sets a0
on rows 0 and 256 and spawns the cheat object on 512; the code then spawns GamOC subtype 1 with 512 (row 0, NEW GAME,
scene 0x28), 768 (row 256, LOAD GAME: the time twister with its card screen) or 0 (the demo, after the idle timeout
stores 25600). GamOC subtype 1 with 256 opens the time twister (scene 2) without the card screen and without
`Sys_ResetGameInfo`.

GamOC's animation at 0x1E8 (load-anim 31232) is the game-over prompt: ">" "CONTINUE?" "YES" "NO", font word 0x28.

## Save

- `Sys_ResetGameInfo` 0x8002FCA0(arg): sets globals 20 and 89 to 0x63; clears the progress table 0x8006C2D8 (0x200
  bytes) unless arg is 2 and always 0x8006AEE8 (0x200 bytes). `Gool_OpMisc` 0x80035D08 case 12/11 with sub 0 calls
  it with 1, sub 1 with 0.
- GOOL globals from `g_GoolGlobals` 0x80068EF8 (global n at + 4n). Global 23 points at the save name `g_SaveName`
  0x8005C014 (0x14 bytes).
- `Save_RunCommand` 0x80017CA8(object, command, value), Crash 2's dispatcher, jump table 0x80010318, commands 0 to
  20. The save state is at gp + 0x90 (0x80060908 holds it while the card screen is up); slots are 0x58C bytes apart
  from + 0x6F4. Commands 13 and 14 live in the hub's code module: 13 (0x80071C8C) stores slot a0, clearing its word
  1 and copying the progress table to + 0x78, then merges the time-trial records; 14 (0x80072094) loads it back
  unless the slot's word 10 equals global 159 (the same game), then copies the name from + 0xC to `g_SaveName`,
  points global 23 at it and merges the time-trial records. 0x80071D38 and 0x80071DA8 copy the name between the
  slot and `g_SaveName`. Commands 19 and 20 read and write the 9-byte time-trial records at 0x8006B0E8 (40 levels,
  three each).
- CardC's save `loc_0334` stores globals into slot words, the fixed-point ones shifted right by 8 (data[252] -8):
  word 8 global 20, 11 24 (shifted), 12 26 (shifted), 13 25 (shifted), 14 160, 15 189, 16 150, 17 27, 18 28, 19 141,
  20 142, 21 46, 22 47, 23 to 26 globals 175 to 178, 159 63, 160 64, 162 70, 163 71, 27 33, 28 34, 29 35, 165 to 171
  globals 151 to 157, 172 32, 173 91, 174 92. Word 10 is global 159, word 2 the slot argument.
- Its load `loc_03EE` resets (`level-op self 11`, or `sibling` with arg 0 when global 159 matches word 10), loads
  the same words back (data[242] 8), clearing globals 56 and 57 after word 20, 48 and 49 after word 22 and 179 to
  182 after word 26; after command 14, global 159 is word 10.
