---
stub: true
tags:
  - hardrock
  - mod
  - game modifier
  - HR
---

# Hard Rock (mod)

::: Infobox

<!-- lint ignore heading-increment -->

#### Hard Rock

![Hard Rock mod icon](/wiki/shared/mods/HR.png)

*Everything just got a bit harder...*

|  |  |
| :-- | :-- |
| Acronym | HR |
| Type | Difficulty Increase |
| Default shortcut key | `A` |
| Game modes | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] |
| Score multiplier ![][osu!] ![][osu!taiko] | `1.06x` |
| Score multiplier ![][osu!catch] | `1.12x` |
| Score multiplier ![][osu!mania] | `1.00x` |
| Status ![][osu!] ![][osu!taiko] ![][osu!catch] | Ranked |
| Status ![][osu!mania] | Unranked |
| Incompatible mods | [Easy (EZ)](/wiki/Gameplay/Game_modifier/Easy) |

:::

::: alert-note
**Note:** For the [lazer](/wiki/Client/Release_stream/Lazer) version of this article, see [Hard Rock (lazer mod)](/wiki/Gameplay/Game_modifier/Hard_Rock_(lazer))
:::

::: alert-note
**Note:** For the full list of all mods, see [Game modifier](/wiki/Gameplay/Game_modifier)
:::

The **Hard Rock (HR)** mod is a difficulty-increasing game modifier that aims to increase the difficulty over most aspects of a [beatmap](/wiki/Beatmap). Generally, it achieves this goal by raising the [circle size (CS)](/wiki/Beatmap/Circle_size) by 30%, the [approach rate (AR)](/wiki/Beatmap/Approach_rate) by 40%, the [HP drain (HP)](/wiki/Beatmap/HP_drain_rate) by 40% and the [overall difficulty (OD)](/wiki/Beatmap/Overall_difficulty) by 40%, though the details vary for each game mode.

## osu!

In [osu!](/wiki/Game_mode/osu!), (along with the increase in difficulty settings) the Hard Rock mod flips the beatmap on it's X-axis (shown below). This can sometimes make certain [patterns](/wiki/Beatmap/Pattern) feel unnatural, which can increase difficulty.

Additionally, if a player has memorised or become familiar with the movements and patterns of the beatmap, switching to the Hard Rock mod can break that memorisation and cause a sort of artificial difficulty.

![HR gameplay](img/HR-comparison-osu.jpg "Comparison of a regular play (left) vs a play with the Hard Rock mod enabled (right) in osu!")

## osu!taiko

In [osu!taiko](/wiki/Game_mode/osu!taiko), the Hard Rock mod increases the [slider velocity](/wiki/Gameplay/Hit_object/Slider/Slider_velocity) as well as the [overall difficulty (OD)](/wiki/Beatmap/Overall_difficulty). This mod is widely regarded as the most commonly used mod in osu!taiko due to it being the only difficulty increasing mod that does not require some sort of memorisation or extremely fast hitting on harder difficulties.

The hits required to finish a denden is increased due to the increase in OD. Therefore, the maximum possible score for osu!taiko difficulties with the Hard Rock mod on is larger than that of the [Hidden](/wiki/Gameplay/Game_modifier/Hidden) mod.

However, this effect is insignificant in most cases because each hit in a denden gives a static score of 300. Which is even smaller than a typical score difference between a GREAT and GOOD hit (550 points at 100x combo or above).

## osu!catch

In [osu!catch](/wiki/Game_mode/osu!catch), the Hard Rock mod has several effects. In addition to making the catcher and fruits smaller and increasing how fast they fall, this mod can cause ordinary fruits to veer slightly to the left or right from their normal position. This change requires players to make more chaotic movements and to use hyperdashes more frequently, which can also increase difficulty.

Due to this much larger spike in difficulty compared to other [game modes](/wiki/Game_mode), the Hard Rock mod is worth 1.12x multiplier as opposed to 1.06x on all other game modes.

![HR gameplay catch](img/HR-comparison-catch.jpg "Comparison of a regular play (left) vs a play with the Hard Rock mod enabled (right) in osu!catch")

## osu!mania

::: alert-notice
**Notice**
Using this mod on osu!mania will result in an unranked play.
:::

In [osu!mania](/wiki/Game_mode/osu!mania), the HP drain is increased by 40% while the timing windows are about 29% stricter. Although the AR value is displayed as increased, it does not affect the gameplay.

To calculate the timing windows after HR is applied, the [original timing window](/wiki/Beatmap/Overall_difficulty) needs to be divided by 1.4. The timing window of PERFECT is fixed regardless of the OD, which means the timing window of a PERFECT with HR will always be ±11.43ms.

Note that the calculation method is different in [ScoreV2](/wiki/Gameplay/Game_modifier/ScoreV2).

## Trivia

- The Hard Rock mod is named after the hardest difficulty of the [Nintendo DS](https://en.wikipedia.org/wiki/Nintendo_DS) game "[Elite Beat Agents](/wiki/iNiS_games)".
- The Hard Rock mod will cancel out the [Easy](/wiki/Gameplay/Game_modifier/Easy) mod and vice-versa.

[osu!]: /wiki/shared/mode/osu.png "osu!"
[osu!taiko]: /wiki/shared/mode/taiko.png "osu!taiko"
[osu!catch]: /wiki/shared/mode/catch.png "osu!catch"
[osu!mania]: /wiki/shared/mode/mania.png "osu!mania"
