# The title's scene — Crash Bandicoot: Warped

Measured in RAM taken while the title (scene 0x3C) stood with its logo in place (2026-12-29): the drawn buffer's object queue,
each packet's matrices by running `Gfx_DrawObjects` over that RAM up to the draw step. Models and vertex frames:
crash2-decomp `docs/notes/models.md`, which names what differs here.

H 288 (0x80065D54); the axis at column 256, line 108 of the 216 shown. Every part of the logo has one place: view position
(0, -21, 3386), x scaled by 1, y by -5/8, z by -1 over the model's scale, tilted by a hundredth. The slot an object is
linked at is its depth's, nearer by the object's word +0x118:

| part | model | animation, frame | +0x118 |
|---|---|---|---|
| the clock's arms | `Ar3YG` | `Ar3YV`, 0 | -60 |
| the rings round them | `RinYG` | `RinYV`, 2 | -58 |
| the clock | `Cl3YG` | `Cl3YV`, 0 | -56 |
| the glow, two models | `FiHYG`, `ThrYG` | `FiHYV`, 100; `ThrYV`, 95 | 50, 52 |
| CRASH | `LC3YG` | `LC3YV`, 0 | 54 |
| BANDICOOT | `Co2YG` | `Co2YV`, 0 | 58 |
| WARPED | `Wa1YG` | `Wa2YV`, 0 | 60 |
| lightning | `Li1YG` | `Li1YV`, 2 | 60 |

The sky is `Sk1YG` in `Sk1YV` frame 0 around the camera, a twentieth of its size, at +0x118 -4000. The stars are lines.
