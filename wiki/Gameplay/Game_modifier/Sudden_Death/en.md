---
tags:
  - sudden death
  - mod
  - game modifier
  - SD
---

# Sudden Death (mod)

::: Infobox

<!-- lint ignore heading-increment -->

#### Sudden Death

![Sudden Death mod icon](/wiki/shared/mods/SD.png)

*Miss a note and fail.*

|  |  |
| :-- | :-- |
| Acronym | SD |
| Type | Difficulty Increase |
| Default shortcut key | `S` |
| Game modes | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] |
| Score multiplier | `1.00x` |
| Status | Ranked |
| Incompatible mods | [No Fail (NF)](/wiki/Gameplay/Game_modifier/No_Fail), [Perfect (PF)](/wiki/Gameplay/Game_modifier/Perfect), [Relax (RL)](/wiki/Gameplay/Game_modifier/Relax), [Autopilot (AP)](/wiki/Gameplay/Game_modifier/Autopilot), [Auto (AT)](/wiki/Gameplay/Game_modifier/Auto), [Cinema (CM)](/wiki/Gameplay/Game_modifier/Cinema) |

:::

::: alert-note
**Note:** For the [lazer](/wiki/Client/Release_stream/Lazer) version of this article, see [Sudden Death (lazer mod)](/wiki/Gameplay/Game_modifier/Sudden_Death_(lazer))
:::

::: alert-note
**Note:** For the full list of all mods, see [Game modifier](/wiki/Gameplay/Game_modifier)
:::

![Sudden Death Gameplay](img/sudden-death.gif "Sudden Death in osu!")

The **Sudden Death (SD)** mod is a difficulty-increasing game modifier that makes the player fail a beatmap as soon as they [break their combo](/wiki/Gameplay/Judgement/Combobreak). It is used by players going for a [full combo](/wiki/Gameplay/Full_combo), as it ends the attempt the moment a full combo is no longer possible.

[Perfect (PF)](/wiki/Gameplay/Game_modifier/Perfect) is a stricter variant of the mod, which fails the play as soon as an SS [grade](/wiki/Gameplay/Grade) is no longer possible and restarts the beatmap automatically. Sudden Death shows the regular fail screen instead.

When [Easy (EZ)](/wiki/Gameplay/Game_modifier/Easy) is combined with Sudden Death, it does not provide extra lives.

## Fail conditions

As previously stated, Sudden Death is triggered only by combobreaks.

### ![][osu!] osu!

A MISS on a [hit circle](/wiki/Gameplay/Hit_object/Hit_circle), [slider](/wiki/Gameplay/Hit_object/Slider) or [spinner](/wiki/Gameplay/Hit_object/Spinner) fails the play, as well as a [slider break](/wiki/Gameplay/Judgement/Slider_break) (missing any of the slider parts except the end).

The [combo](/wiki/Gameplay/Combo_(score_multiplier)) is not reset on missing the [slider end](/wiki/Gameplay/Hit_object/Slider/Slidertail) or releasing the key over an empty part of the slider body that has no [slider ticks](/wiki/Gameplay/Hit_object/Slider/Slider_tick).

### ![][osu!taiko] osu!taiko

Missing a [note](/wiki/Gameplay/Hit_object/Hit) fails the play, including hitting it with a key of the wrong colour.

In [ScoreV1](/wiki/Gameplay/Score/ScoreV1/osu!taiko), drumrolls and [swells](/wiki/Gameplay/Hit_object/Swell) do not give [judgements](/wiki/Gameplay/Judgement/osu!taiko#judgement-mechanics) and cannot fail the play.

### ![][osu!catch] osu!catch

Missing a [fruit](/wiki/Gameplay/Hit_object/Fruit) or a drop (the larger part of a [juice stream](/wiki/Gameplay/Hit_object/Juice_stream)) fails the play.

Small droplets and [bananas](/wiki/Gameplay/Hit_object/Banana) do not affect the combo.

### ![][osu!mania] osu!mania

A MISS on a [note](/wiki/Gameplay/Hit_object/Note) or a [hold note](/wiki/Gameplay/Hit_object/Hold_note) fails the play, as well as a [hold break](/wiki/Gameplay/Hit_object/Hold_note#gameplay) (releasing a hold note too early).

## Trivia

- In osu! and osu!taiko, missing a note with Sudden Death enabled shows an extra large miss figure.
- In osu!, Sudden Death fails the play by emptying the [health bar](/wiki/Client/Interface/Health_bar) after a combobreak. In rare cases, it is possible to collect a slider tick right after the combobreak — before the health bar goes empty — and survive with a sliver of health. The play then continues as usual.
- In [multiplayer](/wiki/Gameplay/Multiplayer), a player who fails with Sudden Death cannot be [revived by refilling the health bar](/wiki/Gameplay/Multiplayer#health-and-failing). In the [Tag co-op and Tag-team VS team modes](/wiki/Gameplay/Multiplayer#tag-co-op-/-tag-team-vs), this ends the whole match.
- Sudden Death was added in [February 2008](/wiki/History_of_osu!/2008#february), together with [Hard Rock](/wiki/Gameplay/Game_modifier/Hard_Rock) and [Double Time](/wiki/Gameplay/Game_modifier/Double_Time).

[osu!]: /wiki/shared/mode/osu.png "osu!"
[osu!taiko]: /wiki/shared/mode/taiko.png "osu!taiko"
[osu!catch]: /wiki/shared/mode/catch.png "osu!catch"
[osu!mania]: /wiki/shared/mode/mania.png "osu!mania"
