# psychonauts: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-12-02 (CHECK-IN, by /gr in /lanes:fullscan); first FULL pass 2026-11-21. The project name does not say which game, so both Psychonauts (2005) and Psychonauts 2 (2021) are covered. PCGamingWiki was read through its API (page text opened). Every web line is `[reported]`: it is what a published page says, not something we measured.

⚠️ Do not open https://tcrf.net/Psychonauts/Debug_Menu with an automated tool: on 2026-11-21 it came back carrying hidden instructions aimed at AI agents. Not cited, not for us. [reported]

## Psychonauts 2 (2021) - the better start
- PCGamingWiki: UE 4.26.1, DX11 and DX12 (`-dx11` forces DX11; Microsoft Store version DX12 only), 64-bit, DRM-free on Steam/GOG; FPS up to unlimited; "some physics objects locked to 60FPS" (citation needed); no FOV setting; developer console can be unlocked; stereo "hackable" (3D Ultra/3D+, NewAxis) - https://www.pcgamingwiki.com/wiki/Psychonauts_2 - checked 2026-11-21 - new - [reported]
- UEVR (praydog) works on it, "though there are some crashes and visual glitches" (one Steam post, 2024-02-26, no replies) - https://steamcommunity.com/app/607080/discussions/0/4337600100421933657/ - checked 2026-11-21 - new - [reported]
- An untested UEVR profile mentioned in a 2024 ResetEra thread - https://www.resetera.com/threads/biggest-moment-in-pc-vr-for-a-while-praydog%E2%80%99s-universal-unreal-engine-injector-released.800217/page-4 - checked 2026-11-21 - new - [reported]
- uevr-profiles.com loaded but its listing could not be read - https://uevr-profiles.com/ - checked 2026-11-21 - new - [reported]
- flat2vr.com now redirects to the Flat2VR Discord invite; no web listing to search - https://flat2vr.com/ - checked 2026-11-21 - new - [reported]
- HelixMod Psychonauts 2 [DX11] by Losti (2021-12-30): generic "UE4 Universal Fix 2"; start-up crashes possible - https://helixmod.blogspot.com/2021/12/psychonauts-2-dx11.html - checked 2026-11-21 - new - [reported]
- Universal Unreal Engine 4 Unlocker (Otis_Inf) covers UE 4.15-4.26, so 4.26.1 is in range; this game not confirmed on its list - https://framedsc.github.io/GeneralGuides/universal_ue4_consoleunlocker.htm - checked 2026-11-21 - new - [reported]
- Built-in photo mode (Otto-Shot camera, unlocked later in the story) - https://www.gamerevolution.com/guides/690597-psychonauts-2-photo-mode-filters-otto-shot-camera - checked 2026-11-21 - new - [reported]

## Psychonauts (2005)
- PCGamingWiki: D3D 9.0c, Shader Model 2, 32-bit exe, DRM-free on Steam/GOG; above 120 FPS the physics change (doors, trampolines, pole grabs), cap at 60; plain ini config (DisplaySettings.ini, AudioSettings.ini, per-profile ini); VorpX supported (G3D) - https://www.pcgamingwiki.com/wiki/Psychonauts - checked 2026-11-21 - new - [reported]
- VorpX supported list has "Psychonauts" (not Psychonauts 2) - https://www.vorpx.com/supported-games/ - checked 2026-11-21 - new - [reported]
- Fusion Fix by ThirteenAG (open source): FOV slider, widescreen HUD, FPS limit, borderless - https://fusionfix.io/games/psychonauts/ (source https://github.com/ThirteenAG/WidescreenFixesPack) - checked 2026-11-21 - new - [reported]
- Astralathe: hook library with development features, mod support and bug fixes (GPL) - https://gitlab.com/scrunguscrungus/astralathe - checked 2026-11-21 - new - [reported]
- HelixMod 3D Vision fix by bo3b (2013-05-11): skies, moons, suns at depth; needs the Aion driver profile; reported broken on Windows 10 - https://helixmod.blogspot.com/2013/05/psychonauts.html - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
A GitHub UEVR issue for Psychonauts; a public UEVR profile file; Reddit threads; Luke Ross R.E.A.L. for either game; a Cheat Engine FOV table; a VorpX profile for Psychonauts 2; a named engine for Psychonauts (2005).

## Best first step [hypothesis]
Psychonauts 2 with UEVR: default set-up first, Synced Sequential if it crashes, ask the Flat2VR Discord for a profile, and write down the crash and glitch spots as the baseline. For Psychonauts (2005), VorpX G3D plus Fusion Fix (FOV) is the only route that exists.

## Check-in 2026-11-29
- Psychonauts VR mod "PsyVR" by aero177-jpg (repo created 2026-11-24, v0.1.0 on 2026-11-25, Apache-2.0, 5 stars, Steam build only, `Psychonauts.exe` stamp `0x568C5772`): a `d3d9.dll` proxy forwarding to a DXVK 3.1 fork with an OpenXR interop extension; double-wide back buffer, the game's resolution set in `DisplaySettings.ini`; each 3D draw drawn once per eye with the eye projection folded into the game's own WVP (`c6`-`c9`, `C_PROJECTION_MATRIX`); 2D draws to a floating HUD screen; signature-checked patches hold the camera level, widen culling (`cull_fov_degrees` 99) and move the chase camera; chase, tabletop "god mode" and first-person views; cutscenes on a theatre screen; needs a Vulkan GPU and a 32-bit OpenXR runtime; works alongside Astralathe 2.1.1 - https://github.com/aero177-jpg/Psychonauts-VR-Port - checked 2026-11-29 - new - [reported]
- Its `docs/findings.md` is a dated reverse-engineering log (2026-10-21 to 2026-11-16: horizon lock, sky at infinity, culling, controllers as the pad, theatre) and `docs/shaders.md` lists the vertex-shader register layout read from the game's shipped `WorkResource\VertexShaders` sources - https://github.com/aero177-jpg/Psychonauts-VR-Port/tree/main/docs - checked 2026-11-29 - new - [reported]
- It covers the same game and goal as this project: compare its findings (culling, camera transform) with ours before more work here - [hypothesis]. Not downloaded or run; a days-old repo, so treat its release binaries as untrusted until reviewed - [hypothesis]
- Fusion Fix (ThirteenAG) for Psychonauts is active again: commits 2026-11-26 ("fixes part 8") and 2026-11-28 ("menus: scrolling lists"); the release asset was refreshed 2026-11-28 - https://github.com/ThirteenAG/WidescreenFixesPack/tree/master/source/Psychonauts.FusionFix - checked 2026-11-29 - new - [reported]
- Astralathe: no release since V2.1.1 (2025-05-28) - https://gitlab.com/scrunguscrungus/astralathe - checked 2026-11-29 - [reported]
- PCGamingWiki (through its API): last Psychonauts edit 2026-11-22 only removed an AI note; last Psychonauts 2 edit 2026-10-08, before the first pass - https://www.pcgamingwiki.com/wiki/Psychonauts - checked 2026-11-29 - [reported]
- "Psychonauts" (not Psychonauts 2) still on the VorpX supported-games list - https://www.vorpx.com/supported-games/ - checked 2026-11-29 - [reported]
- Not cited: a Switch recompilation-tools repo for Psychonauts (not this PC build) - checked 2026-11-29 - not for us

## Check-in 2026-12-02
- PsyVR (aero177-jpg) **v0.2.0** released 2026-11-30 (7 commits 2026-11-29 to 2026-12-01): first person in Raz's body (hands only or full body, optional IK arms), hand gestures for melee, ground pound, Levitation, Clairvoyance, Firestarting and Psi Shield (gestures act as extra power slots), Telekinesis aimed by hand, a controller pointer for the game's menus, the game's Brightness working in VR, a Levels menu, sky lock; Astralathe 2.1.1 now bundled and required; non-Steam copies accepted when the exe matches the Steam build at eleven code sites (itch.io copy tested); still needs a Vulkan GPU and a 32-bit OpenXR runtime - https://github.com/aero177-jpg/Psychonauts-VR-Port/releases/tag/v0.2.0 - checked 2026-12-02 - new - [reported]
- Its docs folder now also has `DEVELOPMENT.md`, `LEVELS.md` and `SAVES.md` beside `findings.md` and `shaders.md`; the changelog lists the per-level fixes (own-gravity levels, Sasha's Shooting Gallery, Milkman Conspiracy, loading screens, videos, Options pages) - https://github.com/aero177-jpg/Psychonauts-VR-Port/tree/main/docs and https://github.com/aero177-jpg/Psychonauts-VR-Port/blob/main/CHANGELOG.md - checked 2026-12-02 - new - [reported]. The gap between that mod and this project is widening fast: worth raising with VR Workshop again - [hypothesis]
- nothing new elsewhere (checked: Fusion Fix Psychonauts source, no commits since 2026-11-28; Astralathe, still V2.1.1; PCGamingWiki, Psychonauts last edit 2026-11-22, Psychonauts 2 last edit 2026-10-08; web search for a Psychonauts 2 UEVR profile; GitHub search for Psychonauts VR) - checked 2026-12-02 - [reported]
