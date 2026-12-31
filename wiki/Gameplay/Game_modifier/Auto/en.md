---
stub: true
tags:
  - auto
  - autoplay
  - auto play
  - AT
  - AO
  - mod
  - game modifier
---

# Auto (mod)

::: Infobox

<!-- lint ignore heading-increment -->

#### Auto

![Auto mod icon](/wiki/shared/mods/AT.png)

*Watch a perfect automated play through the song.*<!-- yes, that is written correctly -->

|  |  |
| :-- | :-- |
| Acronym | AT |
| Type | Special |
| Default shortcut key | `V` (or `Ctrl` + `Enter` to start the beatmap) |
| Game modes | ![][osu!] ![][osu!taiko] ![][osu!catch] ![][osu!mania] |
| Score multiplier | `1.00x` |
| Status | Unranked |
| Incompatible mods | [Sudden Death (SD)](/wiki/Gameplay/Game_modifier/Sudden_Death), [Perfect (PF)](/wiki/Gameplay/Game_modifier/Perfect), [Relax (RL)](/wiki/Gameplay/Game_modifier/Relax), [Autopilot (AP)](/wiki/Gameplay/Game_modifier/Autopilot), [Spun Out (SO)](/wiki/Gameplay/Game_modifier/Spun_Out), [Cinema (CM)](/wiki/Gameplay/Game_modifier/Cinema) |

:::

::: alert-note
**Note:** For the [lazer](/wiki/Client/Release_stream/Lazer) version of this article, see [Autoplay (lazer mod)](/wiki/Gameplay/Game_modifier/Autoplay_(lazer))
:::

::: alert-note
**Note:** For the full list of all mods, see [Game modifier](/wiki/Gameplay/Game_modifier)
:::

::: alert-note
**Note:** Not to be confused with [Autopilot (mod)](/wiki/Gameplay/Game_modifier/Autopilot).
:::

![osu! Auto screenshot](img/auto.jpg "Screenshot of an osu! beatmap with Auto on")

The **Auto (AT)** mod is a game modifier that allows players to watch a perfect playthrough of the selected [beatmap](/wiki/Beatmap). Plays with the Auto mod are unranked and are not saved to the local leaderboards.

The variant of Auto, [Cinema (CM)](/wiki/Gameplay/Game_modifier/Cinema) hides all [hit objects](/wiki/Gameplay/Hit_object) and leaves only the background, video and [storyboard](/wiki/Storyboard).

The mod functions exactly like a [replay](/wiki/Gameplay/Replay), with the options for 0.5x/1.0x/2.0x speed playback to be used and comments on the beatmap to be seen and made like normal. The Auto mod will always get an SS grade, with the exception of a few special cases.

## osu!

In [osu!](/wiki/Game_mode/osu!), when encountered with a spinner, the Auto mod will spin to a maximum of 477.46 spins per minute (SPM)[^stable-spm] (0.05 [rad](https://en.wikipedia.org/wiki/Radian)/ms) in an anticlockwise rotation.

## osu!taiko

In [osu!taiko](/wiki/Game_mode/osu!taiko), the Auto mod will attempt a perfect playthrough, but won't always get an SS grade. It will occasionally miss a tick on drum rolls that do not start on a whole or half beat and will not always be able to complete dendens on maps with a very high overall difficulty.

## osu!catch

In [osu!catch](/wiki/Game_mode/osu!catch), the Auto mod will actually go beyond perfect and use unlimited speed to catch *every single banana* in a spinner, despite such a feat being impossible for a human player.

## osu!mania

In [osu!mania](/wiki/Game_mode/osu!mania), the Auto mod will attempt a perfect playthrough, but may miss objects in the same column that are overlapping or placed within 1 ms of each other.

## Trivia

- When watching an Auto replay, the username displayed in the leaderboard will be "osu!".
- After watching an Auto replay, the mod will deselect itself and the user will be forced to reselect the mod if they wish to watch the replay again. This will happen whether or not the replay is watched all the way through.

## References

[^stable-spm]: [Comment by bdach (2023-17-11) in "Refactor `OsuAutoGenerator` to allow custom SPM specifications"](https://github.com/ppy/osu/pull/25490#discussion_r1397261461)

[osu!]: /wiki/shared/mode/osu.png "osu!"
[osu!taiko]: /wiki/shared/mode/taiko.png "osu!taiko"
[osu!catch]: /wiki/shared/mode/catch.png "osu!catch"
[osu!mania]: /wiki/shared/mode/mania.png "osu!mania"
