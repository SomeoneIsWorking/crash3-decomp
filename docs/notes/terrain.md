# Terrain, stars and buoys — Crash Bandicoot: Warped (`SCUS_942.44`)

Read from the retail executable's disassembly and from the packets of `warp scene 0x05` and `0x13`.

## `Gfx_DrawTerrain` 0x800435DC

`(frame, scene)`, called at 0x80011D68 after the worlds while the scene flags hold 0x10000000. It draws the ground of the
plane levels and N. Gin's moon as a grid of cells around the camera.

- The view's heading picks one of four walks: the near rows from 0x80043734 (`0x80043BE4` or `0x80043C24` place a vertex)
  or the far rows from 0x80043988. Each row's first and last column is a byte pair near 0x8005D2E8.
- The packed bound 0x00D90200 is stored at scratchpad 0x380. A cell with every corner left of column 0 or at or past column
  512 is dropped, as every site in `screen-culls.md` does; a row ends at the first dropped cell after a drawn one.
- A cell is a GT4 (0x3C). Where the distance fade has begun it is a translucent GT4 (0x3E) over a G4 (0x3A) of the fade's
  colour, with a draw mode (0xE1000A40) linked before them; a cell faded out whole is not drawn.
- The slot is 0x770 − (MAC0 >> 15), clamped to 0..0x7FF, in the frame's ordering table at frame + 0x20.

## `Gfx_DrawStars` 0x80043310

`(count, frame, scene)`, called at 0x80011CC0 while the scene flags hold 0x400000 and scene + 0x98 is set. A generator with a
fixed seed gives `count` + 1 directions; each one inside the 512 × 217 picture is a grey dot (0x68) in slot scene + 0x94. A
draw mode follows in the same slot.

## `Gfx_DrawBuoys` 0x800452A0

`(count, frame, scene)`, called at 0x80011D18 in the jet-ski levels. Walks a table of occupied cells (scene + 0x130) on the
water grid, floats each marker on the wave height and draws it as an upright sprite (0x2E, yellow or red) sized by its
distance. A sprite wholly left of column 0 or from column 512 on is dropped. The slot is 0x794 − depth / 8.
