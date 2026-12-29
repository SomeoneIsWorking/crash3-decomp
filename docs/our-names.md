# Our names (`SCUS_942.44`)

Every name in this repository's symbol map (`config/symbols/scus_942.44.txt`) is ours. The psx-crash port reads its guest
addresses from that map at build time (`config/images.toml`), so a name corrected here reaches the port with its next
build.

Where a routine or word is the same one as in Crash 2 it has the name `crash2-decomp`'s map gives it; PsyQ routines have
Sony's names. What each name rests on:

| names | basis |
|---|---|
| `__SN_ENTRY_POINT`, `__main`, `CD_init`, `CD_sync`, `CdControl`, `CdControlF`, `CdRead`, `CdReadSync`, `VSync`, `_bu_init`, `OpenEvent`, `EnableEvent`, `EnterCriticalSection`, `ExitCriticalSection`, `SetRCnt`, `StartRCnt`, `StopRCnt`, `InitCARD`, `StartCARD` | PsyQ: the first 60 instructions (or all, when shorter) equal Crash 2's, addresses masked; `StartRCnt` and `StopRCnt` differ in a few and are named by their calls |
| `main`, `Sys_MainLoop`, `Sys_Init`, `Sys_TimerHandler`, `Sys_BeforeDrawObjects`, `Save_InitCard`, `Gfx_EndFrame`, `Gfx_ResetFrame`, `Gfx_ResetOt`, `Gfx_DrawFade`, `Gfx_UpdateView`, `Gfx_QueueObject`, `Obj_*`, `Cam_*`, `Sys_ResetGameInfo`, `Sys_LoadCheckpoint` | Crash 2's routine at the same place in the frame, `docs/notes/frame-loop.md` |
| `Gfx_DrawText` | `docs/notes/hud.md` |
| `Gfx_DrawString`, `Gfx_DrawGlyph` | `docs/notes/controls.md`: `Gfx_DrawText`'s two calls (measure, draw) and that routine's one call a character, Crash 2's 0x8001B83C and 0x800186D8 |
| `Gfx_DrawObjects`, `Gfx_LoadRotation` | Crash 2's 0x8003DB94 and 0x80043074, the same loop and the same five `ctc2`; `docs/notes/hud.md` |
| `Nsf_UpdatePaging`, `Nsf_WaitForPages` | reads the waiting page slot with the lowest reference, then updates every slot (Crash 2's 0x80012BC4); the level loader's loop around it |
| `Nsf_LookupEid`, `Nsf_OpenLevel`, `Save_RunCommand`, `Gool_*`, `g_SaveName`, `g_GoolGlobals`, `g_LevelProgress` | `docs/notes/front-end.md`, `docs/notes/scene-loads.md` |
| `Gool_ChangeState` | the routine GOOL's change of state calls (0x80037BEC, Crash 2's `Gool_OpGoToState`) with the object, the state, a count and the arguments: it stores the state at 0x1C and sets the object up from the entry's state record |
| `g_MonoSound`, `g_SfxVolume`, `g_MusicVolume` | GOOL globals 33 to 35, which the pause menu's sound page writes: 0x8003328C gives both sides one volume while the first is not 0, and 0x80034310 passes on the other two when they change, as Crash 2's `Snd_Update` |
| `Nsf_OpenEntry`, `Zone_QueueEntities`, `Zone_QueueDrawLists`, `Zone_RunEntityQueue`, `g_EntityQueue`, `g_EntityQueueCount` | instruction for instruction Crash 2's 0x80014260, 0x8001A054, 0x8001A13C and 0x8001A23C on the same 12-byte rows; the next word the code names after the queue is 0x80067E40, 86 rows on |
| `Gool_Run`, `Gool_OperandAddress`, `Gool_OpLine` | the script interpreter's loop, its operand's address (`$v0`) and the op that draws a line between two vectors: `docs/notes/frame-loop.md`, "Lines a script draws" |
| `Gfx_ObjectBoxTest` | the object box test `Gfx_QueueObject` puts in a packet: `docs/notes/screen-culls.md` |
| `Gfx_Morph*`, `g_ObjectDrawSteps` | `docs/notes/frame-loop.md`, "Animation"; the steps are the draw-step table's odd entries in order |
| `Gfx_DrawWorlds`, `Gfx_World*`, `g_WorldDepthShifts` | `docs/notes/world-renderer.md`: a mode's setup, projectors and drawers, the link tails; the shift table's 32 bytes equal Crash 2's |
| `Gfx_DrawWake`, `g_WakePoints`, `g_SceneFlags` | `docs/notes/water-grid.md`, "The wake" |
| `Gfx_DrawTerrain`, `Gfx_DrawStars`, `Gfx_DrawBuoys` | `docs/notes/terrain.md` |
| `Gfx_DrawWaterGrid`, `Gfx_Water*`, `g_WaterRowColumns` | `docs/notes/water-grid.md` |
| `g_SinTable` | its 1,025 halfwords equal Crash 2's |
| `g_CurrentZone`, `g_Player`, `g_Camera`, `g_ObjPool`, `g_BuildBuffer`, `g_DisplayBuffer`, `g_FrameFlags`, `g_ScreenShake`, `g_StreakScroll`, `g_Paused`, `g_CameraCutGo`, `g_UseCd`, `g_Quit`, `g_LevelId`, `g_LevelRequest`, `g_LevelFiles`, `g_VblankCount`, `g_LoadingFrames` | Crash 2's word of that name, or the notes above |
| `Libcd*`, `VsyncQueryCounter` | the words `CD_init` clears and `VSync(-1)` returns; Sony's names for them are not known |

A label (`type:label`) is a place inside a handwritten routine that another one jumps to: the world renderer's modes hand
such places to `Gfx_DrawWorlds` through the scene.
