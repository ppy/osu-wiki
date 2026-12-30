---
tags:
  - mod
  - game modifier
  - lazer
  - overview
  - list of mods
  - customisation
  - customise
  - personal presets
---

# Game modifier (lazer)

::: alert-note
**Note:** For the osu!(stable) version of this article, see [Game modifier](/wiki/Gameplay/Game_modifier)
:::

::: alert-note
**Note:** [Mod (disambiguation)](/wiki/Disambiguation/Mod).
:::

**Game modifiers**, or **mods**, are modifications that can be applied to alter the way [beatmaps](/wiki/Beatmap) are played. They can have various effects, such as visual adjustments to a beatmap's [hit objects](/wiki/Gameplay/Hit_object) or the speed at which the map is played. Some modifiers may have a significant impact on a beatmap's difficulty, while others are just for fun.

Mods can also increase or decrease a player's [score](/wiki/Gameplay/Score), which allows them to achieve higher positions on global leaderboards. Furthermore, scores set with certain mods are ineligible to award [performance points](/wiki/Performance_points). The full list of all available game modifiers can be found [below](#list-of-mods).

## Mod selection

![](img/mod-select.jpg "Mod selection screen for the osu! game mode")

Mods can be selected in the `Mod Select` screen in song select which is accessible by clicking the `Mods` button near the lower left corner of the screen or by pressing `F1`. When a mod is applied, all incompatible[^incompatible] mods will be displayed in a dark grey tint. Selecting one of these will automatically deselect all mods incompatible with it.

Game modifiers are separated into six categories: `Difficulty Reduction`, `Difficulty Increase`, `Automation`, `Conversion`, `Fun` and `System`. These roughly indicate which type of effects the respective mods have, e.g. mods in the `Difficulty Reduction` category tend to make the gameplay easier. Mods from the `System` category are not visible on the `Mod Select` screen, and are applied automatically when necessary.

### Customisation

::: Infobox
![](img/customise/AC.png "Accuracy Challenge customisation options")
:::

While all game modifiers bring variety to the game, some of them additionally have one or more settings that can be used to further customise the gameplay experience. The are available in the upper right corner of the `Mod Select` screen, as long as at least one customisable mod is selected.

For example, the [Accuracy Challenge (AC)](/wiki/Gameplay/Game_modifier/Accuracy_Challenge) mod causes the player to fail automatically once an overall [accuracy](/wiki/Gameplay/Accuracy) of 90% (an A [grade](/wiki/Gameplay/Grade)) is no longer achievable. Using the customisation settings on the right, this can be adjusted to any value from 60% to 99.9%.

Next to gameplay, customisation settings can also affect the mod's [multiplier](#mod-multiplier) and its ranked status (i.e. whether a score with this mod awards performance points). This is pointed out in the articles of the affected mods.

### Personal Presets

::: Infobox
![](img/personal-presets.png "Personal Presets section in the mod selection screen")
:::

The **Personal Presets** allow players to save any combination of mods, including customisation settings. They are located in a separate category (left of `Difficulty Reduction`), with each [game mode](/wiki/Game_mode) having a separate list of presets.

Upon creation, each personal preset has to be assigned a name and optionally a description. These are displayed in the personal presets column similar to mods and their descriptions, and can still be edited later on. Hovering a preset shows a list of all saved mods and their customisation settings.

Currently, personal presets are only accessible in solo play. They cannot be used in [multiplayer](/wiki/Gameplay/Multiplayer), playlists or [daily challenge](/wiki/Gameplay/Daily_challenge).

## Mod multiplier

::: alert-note
**Main page:** [Mod multiplier (lazer)](/wiki/Gameplay/Game_modifier/Mod_multiplier_(lazer))
:::

All game modifiers have a **mod multiplier** which is a positive constant by which the value of a player's score on a beatmap is multiplied. For most mods this multiplier is `1.00x`, i.e. the score remains unchanged, but some mods can reduce or increase it.

When multiple mods are used simultaneously, their respective multipliers will usually be multiplied together (e.g. `1.04x * 1.09x = 1.1336x`). There are some exceptions to this, which are pointed out in the articles of the affected mods.

On the `Mod Select` screen, the mod multiplier is displayed in the lower right corner, next to the [star rating](/wiki/Beatmap/Star_rating), the BPM and the difficulty settings of the currently selected beatmap.

## List of mods

### Difficulty Reduction

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/EZ.png) | [Easy (EZ)](/wiki/Gameplay/Game_modifier/Easy_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/NF.png) | [No Fail (NF)](/wiki/Gameplay/Game_modifier/No_Fail_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/HT.png) | [Half Time (HT)](/wiki/Gameplay/Game_modifier/Half_Time_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/DC.png) | [Daycore (DC)](/wiki/Gameplay/Game_modifier/Daycore) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/SR.png) | [Simplified Rhythm (SR)](/wiki/Gameplay/Game_modifier/Simplified_Rhythm) | ![][osu!taiko] | ![No][false] |
| ![](img/mods/smaller/NR.png) | [No Release (NR)](/wiki/Gameplay/Game_modifier/No_Release) | ![][osu!mania] | ![No][false] |

### Difficulty Increase

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/HR.png) | [Hard Rock (HR)](/wiki/Gameplay/Game_modifier/Hard_Rock_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^mode] |
| ![](img/mods/smaller/SD.png) | [Sudden Death (SD)](/wiki/Gameplay/Game_modifier/Sudden_Death_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/PF.png) | [Perfect (PF)](/wiki/Gameplay/Game_modifier/Perfect_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/DT.png) | [Double Time (DT)](/wiki/Gameplay/Game_modifier/Double_Time_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/NC.png) | [Nightcore (NC)](/wiki/Gameplay/Game_modifier/Nightcore_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/FI.png) | [Fade In (FI)](/wiki/Gameplay/Game_modifier/Fade_In_(lazer)) | ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/HD.png) | [Hidden (HD)](/wiki/Gameplay/Game_modifier/Hidden_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/TC.png) | [Traceable (TC)](/wiki/Gameplay/Game_modifier/Traceable) | ![][osu!] | ![Yes][true] |
| ![](img/mods/smaller/CO.png) | [Cover (CO)](/wiki/Gameplay/Game_modifier/Cover) | ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/FL.png) | [Flashlight (FL)](/wiki/Gameplay/Game_modifier/Flashlight_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^settings] |
| ![](img/mods/smaller/BL.png) | [Blinds (BL)](/wiki/Gameplay/Game_modifier/Blinds) | ![][osu!] | ![Yes][true] |
| ![](img/mods/smaller/ST.png) | [Strict Tracking (ST)](/wiki/Gameplay/Game_modifier/Strict_Tracking) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/AC.png) | [Accuracy Challenge (AC)](/wiki/Gameplay/Game_modifier/Accuracy_Challenge) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Yes][true] |

### Automation

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/AT.png) | [Autoplay (AT)](/wiki/Gameplay/Game_modifier/Autoplay_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/CN.png) | [Cinema (CN)](/wiki/Gameplay/Game_modifier/Cinema_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/RX.png) | [Relax (RX)](/wiki/Gameplay/Game_modifier/Relax_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] | ![No][false] |
| ![](img/mods/smaller/AP.png) | [Autopilot (AP)](/wiki/Gameplay/Game_modifier/Autopilot_(lazer)) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/SO.png) | [Spun Out (SO)](/wiki/Gameplay/Game_modifier/Spun_Out_(lazer)) | ![][osu!] | ![Yes][true] |

### Conversion

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/TP.png) | [Target Practice (TP)](/wiki/Gameplay/Game_modifier/Target_Practice_(lazer)) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/DA.png) | [Difficulty Adjust (DA)](/wiki/Gameplay/Game_modifier/Difficulty_Adjust) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/CL.png) | [Classic (CL)](/wiki/Gameplay/Game_modifier/Classic) | ![][osu!] ![][osu!taiko] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/RD.png) | [Random (RD)](/wiki/Gameplay/Game_modifier/Random_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/DS.png) | [Dual Stages (DS)](/wiki/Gameplay/Game_modifier/Dual_Stages) | ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/MR.png) | [Mirror (MR)](/wiki/Gameplay/Game_modifier/Mirror_(lazer)) | ![][osu!] ![][osu!catch] ![][osu!mania] | ![Partial][partial][^mode] |
| ![](img/mods/smaller/AL.png) | [Alternate (AL)](/wiki/Gameplay/Game_modifier/Alternate) | ![][osu!] | ![Yes][true] |
| ![](img/mods/smaller/SW.png) | [Swap (SW)](/wiki/Gameplay/Game_modifier/Swap) | ![][osu!taiko] | ![Yes][true] |
| ![](img/mods/smaller/SG.png) | [Single Tap (SG)](/wiki/Gameplay/Game_modifier/Single_Tap) | ![][osu!] ![][osu!taiko] | ![Yes][true] |
| ![](img/mods/smaller/RF.png) | [Rotten Fruits (RF)](/wiki/Gameplay/Game_modifier/Rotten_Fruits) | ![][osu!catch] | ![No][false] |
| ![](img/mods/smaller/IN.png) | [Invert (IN)](/wiki/Gameplay/Game_modifier/Invert) | ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/CS.png) | [Constant Speed (CS)](/wiki/Gameplay/Game_modifier/Constant_Speed) | ![][osu!taiko] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/HO.png) | [Hold Off (HO)](/wiki/Gameplay/Game_modifier/Hold_Off) | ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/7K.png) | [Key mods (1K–10K)](/wiki/Gameplay/Game_modifier/Key_mods_(lazer)) | ![][osu!mania] | ![Partial][partial][^key-count] |

### Fun

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/TR.png) | [Transform (TR)](/wiki/Gameplay/Game_modifier/Transform) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/WG.png) | [Wiggle (WG)](/wiki/Gameplay/Game_modifier/Wiggle) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/SI.png) | [Spin In (SI)](/wiki/Gameplay/Game_modifier/Spin_In) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/GR.png) | [Grow (GR)](/wiki/Gameplay/Game_modifier/Grow) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/DF.png) | [Deflate (DF)](/wiki/Gameplay/Game_modifier/Deflate) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/WU.png) | [Wind Up (WU)](/wiki/Gameplay/Game_modifier/Wind_Up) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/WD.png) | [Wind Down (WD)](/wiki/Gameplay/Game_modifier/Wind_Down) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/BR.png) | [Barrel Roll (BR)](/wiki/Gameplay/Game_modifier/Barrel_Roll) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/AD.png) | [Approach Different (AD)](/wiki/Gameplay/Game_modifier/Approach_Different) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/FF.png) | [Floating Fruits (FF)](/wiki/Gameplay/Game_modifier/Floating_Fruits) | ![][osu!catch] | ![No][false] |
| ![](img/mods/smaller/MU.png) | [Muted (MU)](/wiki/Gameplay/Game_modifier/Muted) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![Yes][true] |
| ![](img/mods/smaller/NS.png) | [No Scope (NS)](/wiki/Gameplay/Game_modifier/No_Scope) | ![][osu!] ![][osu!catch] | ![Yes][true] |
| ![](img/mods/smaller/MG.png) | [Magnetised (MG)](/wiki/Gameplay/Game_modifier/Magnetised) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/RP.png) | [Repel (RP)](/wiki/Gameplay/Game_modifier/Repel) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/AS.png) | [Adaptive Speed (AS)](/wiki/Gameplay/Game_modifier/Adaptive_Speed) | ![][osu!] ![][osu!taiko] ![][osu!mania] | ![No][false] |
| ![](img/mods/smaller/FR.png) | [Freeze Frame (FR)](/wiki/Gameplay/Game_modifier/Freeze_Frame) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/BU.png) | [Bubbles (BU)](/wiki/Gameplay/Game_modifier/Bubbles) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/MF.png) | [Moving Fast (MF)](/wiki/Gameplay/Game_modifier/Moving_Fast) | ![][osu!catch] | ![No][false] |
| ![](img/mods/smaller/SY.png) | [Synesthesia (SY)](/wiki/Gameplay/Game_modifier/Synesthesia) | ![][osu!] ![][osu!catch] | ![No][false] |
| ![](img/mods/smaller/DP.png) | [Depth (DP)](/wiki/Gameplay/Game_modifier/Depth) | ![][osu!] | ![No][false] |
| ![](img/mods/smaller/BM.png) | [Bloom (BM)](/wiki/Gameplay/Game_modifier/Bloom) | ![][osu!] | ![No][false] |

### System

|  | Name | Game modes | Ranked status |
| --: | :-- | :-- | :-- |
| ![](img/mods/smaller/TD.png) | [Touch Device (TD)](/wiki/Gameplay/Game_modifier/Touch_Device_(lazer)) | ![][osu!] | ![Yes][true] |
| ![](img/mods/smaller/SV2.png) | [Score V2 (SV2)](/wiki/Gameplay/Game_modifier/Score_V2_(lazer)) | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] | ![No][false] |

## Notes

[^incompatible]: Not all modifiers can be applied at the same time. Each mod's article contains a list of all the mods it is incompatible with.
[^settings]: Ranked status depends on the selected customisation settings.
[^mode]: Ranked status depends on the selected game mode.
[^key-count]: Ranked status depends on the selected key count.

[osu!]: /wiki/shared/mode/osu.png "osu!"
[osu!taiko]: /wiki/shared/mode/taiko.png "osu!taiko"
[osu!catch]: /wiki/shared/mode/catch.png "osu!catch"
[osu!mania]: /wiki/shared/mode/mania.png "osu!mania"
[true]: /wiki/shared/true.png
[false]: /wiki/shared/false.png
[partial]: /wiki/shared/partial.png
