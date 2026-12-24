# Controls — Crash Bandicoot: Warped (`SCUS_942.44`)

Read from the pad tests (GOOL opcode 0x1A) of the player's executables and of the objects that wait for a button, and
from the text drawer. A test's word is Crash 1's (`Gool_TestControls`): bits 0 to 11 the buttons (L2, R2, L1, R1,
Triangle, Circle, Cross, Square, Select, L3, R3, Start), bits 12 and 13 when (1 pressed, 2 held, 3 pressed or a moment
ago), bits 14 to 19 a direction, bit 20 not. Tests beside `(load-global 17408)` are the developers' and never pass.

## What a button does

| entry | levels | who | Cross | Square | Circle, R1 | others |
|---|---|---|---|---|---|---|
| `WillC` | on foot | Crash, Coco | jump, held for height, again in the air for the double jump | spin, repeated for the death tornado | crouch, slide while running, body slam in the air | R2 held: speed shoes; L2 held without R2: the bazooka (state 6) |
| `WilaC`, `WiltC` | 0x0A, 0x11 | the tiger | jump | with Circle, R1 or R2 held: faster | the same | |
| `WilcC` | 0x0C, 0x10, 0x26 | the baby dinosaur | jump | | | |
| `WileC` | 0x0E, 0x1C | under water | swim; on the machine a torpedo | spin; a torpedo | a dash | |
| `WildC` | 0x0D, 0x19, 0x21, 0x27 | the jet ski | throttle | | | down without Cross brakes; a direction in the air is a trick |
| `WilkC` | 0x14, 0x15, 0x20, 0x25 | the motorcycle | throttle | brake | brake | left and right only: up and down do nothing |
| `WiljC` | 0x13, 0x17, 0x1F | the plane | slower while held | a roll | the guns, held | |

Triangle held shows the counters (`DispC`), and pressed passes over a talking head (`HeadC`, 65 tests) and leaves a
boss's reward page (`BosBC`). Select in the pause menu quits the level when the menu has its third row (`DispC`
`path-radius` 768).

On a machine the player's object keeps `WillC` as its class (+ 0x0C); its states' code is the machine's entry
(+ 0x14), which `Gool_ChangeState` takes for a state whose code offset has 0x4000.

## The bazooka's sight

`FruiC` state 18, a child of Crash while L2 is held. Its trans moves `field-12` (across) and `field-13` (up and down) by GOOL
globals 161 and 162, the pad's direction, and a speed that climbs from 3072 to 10240, inside plus or minus `field-8` and
`field-9`. More of `field-12` is left on the screen and more of `field-13` up, and the pad's up lowers `field-13`: up moves the
sight down. State 19 is the gun, whose fire is Circle pressed. A GOOL register n is at + 0x40 + 4n of the object, `field-n` register
0x40 + n.

## Text

`Gfx_DrawText` 0x8001C824(object, animation, string number, ordering table, align) formats the string into 200 bytes of
its stack and calls `Gfx_DrawString` 0x8001C3F8(object, string, x, font, texture, shift, ordering table) with a null
table to measure it unless it is left-aligned, then to draw it. That routine takes the `~` commands (`c` whether the object's shade
applies, `sx` and `sy` the scale, `n` a new line, `x` and `y` a step) and calls `Gfx_DrawGlyph` 0x800192F8(object, glyph, z, texture,
box, ordering table, shade, 0) for each character with a picture. A font (animation type 3) is a header, a texture page
and one 20-byte glyph a character from the space on: colour, two words of texture place, two of size.

The font with the buttons is `DispC`'s word 0x77: `(` Cross, `)` Triangle, `*` Circle, `;` Square, written `~c0~sx800~(~sx400~~c1`.
Only `BosBC`'s reward page uses them; `*` at a small scale is also half of the percent sign.
