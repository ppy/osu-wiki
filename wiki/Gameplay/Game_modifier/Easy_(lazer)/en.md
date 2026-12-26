---
stub: true
tags:
  - EZ
---

# Easy (lazer mod)

::: Infobox

<!-- lint ignore heading-increment -->

#### Easy

![Easy mod icon](/wiki/Gameplay/Game_modifier_(lazer)/img/mods/EZ.png?1)

*![][osu!] Larger circles, more forgiving HP drain, less accuracy required, and extra lives!*\
*![][osu!taiko] Beats move slower, and less accuracy required!*\
*![][osu!catch] Larger fruits, more forgiving HP drain, less accuracy required, and extra lives!*\
*![][osu!mania] More forgiving HP drain, less accuracy required, and extra lives!*

|  |  |
| :-- | :-- |
| Acronym | EZ |
| Type | Difficulty Reduction |
| Default shortcut key | `Q` |
| Game modes | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] |
| Score multiplier | See [Scoring](#scoring) |
| Status | Ranked |
| Incompatible mods ![][osu!] ![][osu!catch] ![][osu!mania] | [Hard Rock (HR)](/wiki/Gameplay/Game_modifier/Hard_Rock_(lazer)), [Accuracy Challenge (AC)](/wiki/Gameplay/Game_modifier/Accuracy_Challenge), [Difficulty Adjust (DA)](/wiki/Gameplay/Game_modifier/Difficulty_Adjust) |
| Incompatible mods ![][osu!taiko] | [Hard Rock (HR)](/wiki/Gameplay/Game_modifier/Hard_Rock_(lazer)), [Difficulty Adjust (DA)](/wiki/Gameplay/Game_modifier/Difficulty_Adjust) |

:::

::: alert-note
**Note:** For the osu!(stable) version of this article, see [Easy (mod)](/wiki/Gameplay/Game_modifier/Easy)
:::

::: alert-note
**Note:** For the full list of all [lazer](/wiki/Client/Release_stream/Lazer) mods, see [Game modifier (lazer)](/wiki/Gameplay/Game_modifier_(lazer))
:::

The **Easy** mod attempts to make gameplay easier by decreasing the difficulty settings of a [beatmap](/wiki/Beatmap).

In all [game modes](/wiki/Game_mode) except osu!taiko, the mod grants the player two extra lives in case the [health bar](/wiki/Client/Interface/Health_bar) drops to zero, which will then be refilled instantly.

### ![][osu!] osu!

In osu!, [circle size](/wiki/Beatmap/Circle_size), [HP drain](/wiki/Beatmap/HP_drain_rate), [overall difficulty](/wiki/Beatmap/Overall_difficulty) and [approach rate](/wiki/Beatmap/Approach_rate) are cut in half.

### ![][osu!taiko] osu!taiko

In osu!taiko, [HP drain](/wiki/Beatmap/HP_drain_rate) and [overall difficulty](/wiki/Beatmap/Overall_difficulty) are cut in half, while the scroll speed is reduced by 20%.

### ![][osu!catch] osu!catch

In osu!catch, [circle size](/wiki/Beatmap/Circle_size), [HP drain](/wiki/Beatmap/HP_drain_rate) and [approach rate](/wiki/Beatmap/Approach_rate) are cut in half.

### ![][osu!mania] osu!mania

In osu!mania, the [HP drain](/wiki/Beatmap/HP_drain_rate) is cut in half, while the timing windows become approximately 40% less strict.

## Customisation

![Easy customisation options in the game client](/wiki/Gameplay/Game_modifier_(lazer)/img/customise/EZ.png?20261226)

This mod can be customised in all game modes except osu!taiko.

- `Extra Lives` (0–10, default: 2): The number of extra lives when starting a beatmap.

Changing the number of extra lives will cause your scores to be **unranked**.

## Scoring

### ![][osu!] osu!

In osu!, Easy has a score multiplier of `0.80x` by default. For each extra live above the default value, this multiplier is reduced by `0.10x` to a minimum of `0.40x` (reached at 6 extra lives). Using less than 2 extra lives does not affect the multiplier.

Thus, the score multiplier is given by `max(0.4, 0.8 - max(0, 0.1 * (extra_lives - 2)))`.[^multiplier]

### ![][osu!taiko] ![][osu!catch] ![][osu!mania] Other game modes

In osu!taiko, osu!catch and osu!mania, Easy has a score multiplier of `0.50x`.

## References

[^multiplier]: [`OsuScoreMultiplierCalculatorV2` in osu!(lazer)'s source code](https://github.com/ppy/osu/blob/d9c73e12adff2feaae4a3e158d36fe5883faf6ca/osu.Game.Rulesets.Osu/Scoring/OsuScoreMultiplierCalculatorV2.cs#L112-L119)

[osu!]: /wiki/shared/mode/osu.png "osu!"
[osu!taiko]: /wiki/shared/mode/taiko.png "osu!taiko"
[osu!catch]: /wiki/shared/mode/catch.png "osu!catch"
[osu!mania]: /wiki/shared/mode/mania.png "osu!mania"
