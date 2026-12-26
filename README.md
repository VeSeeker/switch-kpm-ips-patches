# switch-kpm-ips-patches
IPS patches for the Nintendo Switch version of Kotor 1 &amp; 2, adapted from LaneDibello's [Kotor-Patch-Manager](https://github.com/LaneDibello/Kotor-Patch-Manager) patches.

If you're interested in installing mods for Kotor on the Switch, check out my guides [here](https://github.com/VeSeeker/kotor-switch-modding-tool)

Many of the patches in KPM don't need to be ported to the Switch because the Switch version already fixes the problem, such as the 4GBPatch, or because the patch just isn't applicable to the Switch, such as ExpandedKeyboardControl. I'm also not porting things like Snake because, although it's funny, I don't think it's necessary to have.

I also include Switch-specific fixes, for problems unique to the Switch versions of the games, such as the AnimatedTextureFix for both games.

## Installation
**You must have custom firmware running on your Switch, or be using an emulator.**
**The patches are made for the latest versions of the games, 1.0.4 for both. They will not work on any other version of the game**

Some patches require additional files. For each patch that does, run the HoloPatcher in `Additional Files`. The table below will document which patches require this.

### Switch
Move the patches you want to install into /atmosphere/exefs_patches/ on your Switch. File structure should be:
```
atmosphere/exefs_patches/{PatchName}/{BID}.ips
```

### Emulator
May vary depending on emulator. For eden, the file structure should be:
```
eden/load/{TitleID}/{PatchName}/exefs/{BID}.ips
```
So you will have to add the ```exefs``` folder.

### Uninstall
Simply delete the folder.

#### Note
Many of these patches utilize a code caves. An instruction in a function is changed to redirect to a spot in the zero-filled gap between the end of the NSO text segment and `.rodata`.

This space is not infinite. In fact, it has turned out to be quite limited. In the interest of making as many patches as possible, if a patch fixes something that can also be fixed by editing game files, and it would take up a significant amount of the available space, I won't be making the patch.

I'm aware of ex launch, but I'm not sure how to implement that in a modular way like I want these patches to be. For the time being, I'm just making these `.ips` patches.

I'll do my best to make Switch patches, and document the reasons why certain mods don't work on the Switch, so that hopefully the experience on this platform is comparable to the PC while having the benefit of being handheld.

## Patch Status

### Status key
| Symbol | Meaning |
|:---:|:---|
| ✅ | Patched and working |
| ❌ | Planning to port |
| ⬜ | Not planning to port |

## Kotor 1 - 11/17 🌖
| Status | Patch Name | Notes |
|:---:|:---|:---|
| ⬜ | 4GBPatch | The Switch has 4GB of unified memory, and the game already uses all of it that it can |
| ⬜ | AdditionalConsoleCommands | You can access console commands on the Switch, however I don't see the need for implementing this patch as of now |
| ⬜ | Alt Tab Patch | |
| ✅ | AnimatedTextureFix | Switch-specific patch. Fixes a bug where the highest quality mipmap of animated textures wouldn't actually be animated. [Example](https://youtu.be/CmlEmN5rivw) |
| ⬜ | AntiCrashProphylactics | See [Note](#Note) for details |
| ❌ | AppearanceBodyVariations | |
| ⬜ | BorderlessFullscreen | |
| ⬜ | CubeMapFix |  |
| ❌ | DialogueRepliesPast9 | TODO: Confirm Switch logic matches PC for this patch |
| ⬜ | EnableScriptAurPostString | |
| ⬜ | ExpandedKeyboardControl | |
| ⬜ | ExpandedVanillaOptions | |
| ✅ | FairPazaakTurnOrder | Not compatible with K1AlternatePazaakTurnOrder |
| ⬜ | FrameLimiter | The Switch currently caps the framerate at 30fps. I'm planning on developing a 60fps patch, but I don't know if the Switch can actually achieve stable 60fps |
| ❌ | GrassMemorySafety | TODO: Confirm Switch logic matches PC for this patch |
| ⬜ | GrassRenderFix | As far as I can tell, this bug doesn't exist on the Switch |
| ⬜ | K1GUITests | |
| ✅ | K1AlternatePazaakTurnOrder | Not compatible with FairPazaakTurnOrder |
| ❌ | K1K2PartyTransitionRule | |
| ✅ | K1MarkedEmptyContainers | |
| ✅ | K1PazaakK2Speed |  |
| ⬜ | K1SecurityDemolitionsXP | |
| ⬜ | K1SecuritySpikes | There is a mod that fixes this |
| ⬜ | K1ShaderFixes | |
| ✅ | K1SkillPointsIntModFix | |
| ⬜ | K1StrayBugFixes | |
| ⬜ | K1WidescreenPatch | |
| ✅ | LevelUpLimit | Install K1_LevelUpLimit using HoloPatcher |
| ❌ | Map Texture Patch | |
| ⬜ | ModOptions | |
| ⬜ | MorePlaceablesIn2DA | |
| ⬜ | Movie Patch | |
| ⬜ | MP3PlaybackFix | See [Note](#Note) for details |
| ⬜ | PartyRosterLimit32K1 | |
| ⬜ | PlanetsLimit | |
| ⬜ | Post-Combat Movement Fix | |
| ⬜ | Referenced Model Stealth Fix | |
| ✅ | SaberThrowSFX | Install SaberThrowSFX using HoloPatcher |
| ⬜ | SaveGameMemoryLeak | |
| ⬜ | ScriptExtender | |
| ✅ | SemiTransparentLetterbox | |
| ⬜ | ShaderDebug | |
| ⬜ | ShipBuildFalse | |
| ⬜ | Snake | |
| ❌ | SoftShadowsFix | TODO: Check if Switch has this problem |
| ✅ | StoreConfirmThreshold2500 | Not compatible with StoreNoConfirmThreshold |
| ✅ | StoreNoConfirmThreshold | Not compatible with StoreConfirmThreshold2500 |
| ⬜ | TextureBucketSafety | |

## Kotor 2 - 13/19 🌖
| Status | Patch Name | Notes |
|:---:|:---|:---|
| ⬜ | 4GBPatch | The Switch has 4GB of unified memory, and the game already uses all of it that it can |
| ⬜ | AdditionalConsoleCommands | You can access console commands on the Switch, however I don't see the need for implementing this patch as of now |
| ❌ | AlwaysOpenCharacterMenu | Switch-specific patch. Makes it so you open the character menu everytime you press ➕, matching Kotor 1 |
| ✅ | AnimatedTextureFix | Switch-specific patch. Fixes a bug where the highest quality mipmap of animated textures wouldn't actually be animated. [Example](https://youtu.be/CmlEmN5rivw)|
| ⬜ | AntiCrashProphylactics | See [Note](#Note) for details |
| ❌ | AuroraAnimationBank | |
| ⬜ | BorderlessFullscreen | |
| ✅ | DialogInputDelayFix| Switch-specific patch. Removes the input delay during conversations |
| ⬜ | DeSteamify | |
| ⬜ | EnableCheats | |
| ⬜ | ExpandedKeyboardControl | |
| ✅ | FullPartySelect | Install K2_FullPartySelect using HoloPatcher TODO: Create Switch version of partyselect_p.gui with correct controller controls |
| ✅ | GoodAlignmentHeads | |
| ⬜ | K2AntiSkipPatch | |
| ✅ | K2AspyrColorCorrection | |
| ⬜ | K2AspyrControllerFixes | |
| ⬜ | K2AspyrFogReflectionFix | |
| ❌ | K2AspyrLoadingScreenLineFix | TODO: Confirm Switch logic matches PC for this patch |
| ❌ | K2AspyrMapAspectFix | TODO: Confirm Switch logic matches PC for this patch |
| ✅ | K2AspyrMusicFix | |
| ⬜ | K2AspyrNormalMapsFix | |
| ❌ | K2AspyrSaberTextureFix | TODO: Confirm Switch logic matches PC for this patch |
| ❌ | K2AspyrShaderFixes | |
| ⬜ | K2AspyrVisibleConsole | |
| ⬜ | K2AspyrWindowingFixes | |
| ⬜ | K2ClassMenuClothes | |
| ⬜ | K2EbonHawkAreaScriptFix | |
| ✅ | K2FinesseMeleeFix | |
| ✅ | K2GrassFogFix | |
| ⬜ | K2MP3PlaybackFix | |
| ✅ | Max Lights | |
| ⬜ | Movie Patch | |
| ⬜ | MP3PlaybackFix | See [Note](#Note) for details |
| ⬜ | PartyRosterLimit32K2 | |
| ⬜ | Post-Combat Movement Fix | |
| ⬜ | Referenced Model Stealth Fix | |
| ✅ | SaberThrowSFX | Install SaberThrowSFX using HoloPatcher |
| ✅ | SemiTransparentLetterbox | |
| ⬜ | ShaderDebug | |
| ✅ | StoreConfirmThreshold2500 | Not compatible with StoreNoConfirmThreshold |
| ✅ | StoreNoConfirmThreshold | Not compatible with StoreConfirmThreshold2500 |
