# osu!taiko

osu!taiko is a game mode that requires the player to play a virtual japanese *taiko drum*, which can be used to hit incoming notes on a side-scrolling lane.

## Song selection

To access the osu!taiko [game mode](../) press `Ctrl` + `2` at the same time, use the `Mode` button and select `osu!taiko` in osu!(stable), or click the ![](/wiki/shared/mode/taiko.png) icon at the top of the screen in osu!(lazer).

To download more [beatmaps](/wiki/Beatmap) for osu!taiko, head to the [beatmap listing](https://osu.ppy.sh/beatmapsets) on the osu! website, or while in osu!(lazer) press `Ctrl` + `B` or click the `beatmap listing` button.

![osu!(lazer) beatmap listing button](/wiki/shared/lazer_beatmap_listing.png)

## Drum controls

::: Infobox
![osu!taiko control scheme](img/osu!taiko_drum_default_keys.png "In-game screenshot of the activated taiko drum with the default keys labeled")
:::

In osu!taiko, notes incoming on a side-scrolling lane mainly appear in two colours — red and blue. The red "don" notes can only be hit with the inner surface of the drum, while blue "ka" notes can only be hit with the rims of the drum. The player gets to control the right and left sides of the drum separately, with the default key bindings being:

- the `F` and `J` buttons for the activation of the inner surfaces of the drum respectively,
- the `D` and `K` buttons for the activation of the rims of the drum respectively.

The corresponding part of the drum's surface will flash in the colour of the notes it can hit.

The placement of the in-game cursor does not affect gameplay under any circumstance.

When the [Relax](/wiki/Gameplay/Game_modifier/Relax) mod is used, the game will only judge the timing the notes are hit in, ignoring their colour.

osu!taiko can also be played using a *TaTaCon* drum controller, which was primarily made for the home ports of [Taiko no Tatsujin](https://en.wikipedia.org/wiki/Taiko_no_Tatsujin) (also known as *Taiko: Drum Master*) , but is not as commonly used for osu!taiko. To use a TaTaCon in osu!taiko, you need to enable the `Device: Joystick / Gamepad` input setting in the [options](/wiki/Client/Options#other) menu, then head to `Input > Shortcuts and gameplay bindings > osu!taiko` and set input bindings to the corresponding sides of the drum.

## Hit objects

osu!taiko has 3 main [hit objects](/wiki/Gameplay/Hit_object):

- [Hits](/wiki/Gameplay/Hit_object/Hit)
- [Drumrolls](/wiki/Gameplay/Hit_object/Drumroll)
- [Swells](/wiki/Gameplay/Hit_object/Swell)

### Hits

![osu!taiko hit notes](/wiki/shared/Taiko_hitcircles.jpg "osu!taiko hit notes")

**Hits** appear as either a red or a blue circle, which are moving from right-to-left. Red hits are often called "Don", while blue notes are often called "Ka", "Kat" or "Katsu".

Depending on how accurately the user times their hits to the rhythm, a hit can reward a `GREAT` [judgement](/wiki/Gameplay/Judgement/osu!taiko) (rewarding 300 score) or an `OK` judgement (rewarding 100 score). Hits always increment the [combo](/wiki/Gameplay/Combo_(score_multiplier)) by 1, unless it was considered a `MISS`, in which case the combo is reset to 0.

### Drumrolls

![osu!taiko drumroll](/wiki/shared/Taiko_drumroll.jpg "osu!taiko drumroll")

**Drumrolls** appear as extended yellow hits, containing multiple small white *ticks* which can be hit with any key. Each successful hit on a tick gives a static 300 score and adds to the `DRUM TICK` judgement.

Drumrolls can be ignored with no [health](/wiki/Gameplay/Health) penalty, but if done so, no score will be rewarded. They do not refill the [health bar](/wiki/Client/Interface/Health_bar) regardless of the judgement.

### Swells

![osu!taiko swell](/wiki/shared/Taiko_spinner.jpg "osu!taiko swell")

To properly play a **swell**, the player has to hit the inner surface of the drum and its rim *interchangeably in order* until the swell disappears. The starting colour does not matter, meaning the player can start with either don or katsu, but hitting the same colour on repeat does not progress the swell.

Swells do not increment the combo counter, and do not refill the health bar in any way. Each successfully completed swell only gives a static 50 score and increments the `BONUS` judgement. Failing to complete it will incur a health penalty, but will not break the player's combo.

## Finishers

Hits and drumrolls can sometimes appear in their [finisher](/wiki/Gameplay/Hit_object/Hit#finishers) variants, which are larger visually compared to regular objects.

If a hit is a finisher, the player can get double the score by activating both sides of the finishers respective colour at the same time, which increments the `BONUS` judgement. Doing so also results in the hit playing a stronger, more distinct sound from other hits.

Drumrolls in their finisher variant however, reward double the score and increment the `BONUS` judgement regardless of whether the player hits its ticks with both sides of the drum or only with one.

## Difficulty settings

osu!taiko has 3 difficulty settings which affect the gameplay in different ways:

- [HP drain](/wiki/Beatmap/HP_drain_rate) (HP): Defines how much health is gained and lost while playing.
- [Scroll speed](/wiki/Gameplay/Hit_object/Slider/Slider_velocity) (SS): Regulates the speed all hit objects move at on the playfield.
- [Overall difficulty](/wiki/Beatmap/Overall_difficulty) (OD): Controls the strictness of timings.

In osu!(lazer), each of the settings can be altered to the user's preferences using the [Difficulty Adjust](/wiki/Gameplay/Game_modifier/Difficulty_Adjust) mod.

## Play styles

::: alert-note
**Note:** For play styles in osu!taiko, see [Play style § osu!taiko](/wiki/Gameplay/Play_style#osu!taiko)
:::

## Scoring

[Score in osu!taiko](/wiki/Gameplay/Score/ScoreV1/osu!taiko) is a weighted sum of multiple components of gameplay. It depends on the following:

- [Judgements](/wiki/Gameplay/Judgement/osu!taiko) determine a hit object's base scoring value (300, 100 or 0 in case of a miss). The value of regular and finisher hits depends on hit timing, while every other object's base value is constant.
- [Accuracy](/wiki/Gameplay/Accuracy#osu!taiko) is dependent on judgements and indicates how precise hits are. Late or early key presses, as well as misses, decrease overall accuracy.
- [Combo](/wiki/Gameplay/Combo_(score_multiplier)) serves as a score multiplier: Clearing a hit object contributes more to the total score when the combo is high and vice versa. The combo may be [broken](/wiki/Gameplay/Judgement/Combobreak) by a `MISS` judgement. In osu!taiko, the score multiplier derived from the combo is limited and does not affect the total score as much as it does in [osu!](../osu!) or [osu!catch](../osu!catch).
- [Kiai time](/wiki/Gameplay/Kiai_time) increases score gain by 20%, similarly to the original *Taiko no Tatsujin* series.

In addition to giving score, each cleared object fills a small part of the health bar, which must be at least **50% full** at the end of the map for a player to pass.

After completing a beatmap, the score is assigned a [grade](/wiki/Gameplay/Grade#osu!taiko), a short accuracy assessment in the form of a single letter. A golden or silver SS denotes 100% accuracy, and everything else, from S to D, is dependent on the judgements the score contains.

## Skinning

::: alert-note
**Note:** For skinning in osu!taiko, see [osu!taiko skinning](/wiki/Skinning/osu!taiko)
:::

## Beatmapping

### osu! conversion notes

::: alert-note
**See also:** [Converts § osu! to osu!taiko conversion](/wiki/Beatmap/Converts#osu!-to-osu!taiko-conversion)
:::

osu! beatmaps are converted to osu!taiko in the following way:

- [Hit circles](/wiki/Gameplay/Hit_object/Hit_circle) are converted to don or katsu hits based on their [hitsounds](/wiki/Beatmapping/Hitsound).
- Very short [sliders](/wiki/Gameplay/Hit_object/Slider) (usually less than a [beat](/wiki/Music_theory/Beat)) are converted to don or kat hits, depending on their hitsounds.
- Longer sliders (usually longer than a beat) are converted to drumrolls.
- [Spinners](/wiki/Gameplay/Hit_object/Spinner) are converted to swells.
- For maps with 125 BPM or lower, the ticks on a drumroll appear in a 1/8 rhythm instead of a 1/4 rhythm.

::: alert-notice
**Notice**
Ticks on a drumroll appear in a 1/6 rhythm if the slider tick rate of **3** was used in the original map.
:::

## Trivia

### Gameplay

- When a beatmap is played by [Auto](/wiki/Gameplay/Game_modifier/Auto), the username shown in the leaderboard is *mekkadosu!*.
- Playing on an empty [playfield](/wiki/Client/Playfield) does not decrease the HP bar, break combo or grant a miss.
- Unlike in the other game modes, kiai time influences score gain, which is based off of the *Go-Go Time* in *Taiko no Tatsujin*.
  - All hit notes except for swells gain a 1.2x score multiplier during kiai time.
  - While kiai time is active, hit objects flash white to the rhythm of the song.
- The upper limit on the number of ticks on a drumroll is:
  - 4 times the length of the slider,
  - 8 times the length of the slider, in songs with a BPM of 125 or lower.
- The official mascot for osu!taiko is [Mocha](/wiki/Mascots#mocha), however, osu!taiko also has multiple mascots created by the community, such as [Aiko](/wiki/Mascots#aiko), [Alisa](/wiki/Mascots#alisa), [Chirou](/wiki/Mascots#chirou), [Taikonator](/wiki/Mascots#taikonator) and [Tama](/wiki/Mascots#tama).

### Differences between Taiko no Tatsujin and osu!taiko

- In osu!taiko, the health bar must be at least 50% full to pass the song, unlike in *Taiko no Tatsujin* where the health bar must be at least 70% or 80% full to pass the song, depending on difficulty.
- Background differences:
  - Videos only take up the lower portion of the screen, under the scrolling lane.
  - There are no dancers at the bottom of the screen by default, unless they are [storyboarded](/wiki/Storyboard) into the beatmap itself.
  - If the map has been storyboarded, the storyboard can take over the entire screen, but will stay behind the scrolling lane for most of the time.
- Drumrolls consist of ticks that have to be hit or score will not be rewarded by them, unlike in *Taiko no Tatsujin* where such ticks are not present and score is rewarded based on the ability to hit them as fast as possible.

### History

![osu!taiko logo in special mode](img/Taiko_logo.jpg "osu!taiko logo in special mode")

- The `Use Taiko skin for Taiko mode` setting in the options menu under the `Skin` section will toggle the use of the `taiko` folder's skin elements when playing in osu!taiko, regardless of the current skin's taiko elements. The folder used to hold the skin [Taiko by LuigiHann](https://osu.ppy.sh/community/forums/topics/41319), which could be downloaded from the now-deprecated `osume.exe` (the original update system, before it was integrated into the game) under the `Skin` tab.
- The first ranked beatmap to contain an osu!taiko difficulty was [Taiko no Tatsujin - Saitama2000](https://osu.ppy.sh/beatmapsets/210) by [Kharl](https://osu.ppy.sh/users/452).
- The first ranked beatmap to contain only osu!taiko difficulties was [Mutsuhiko Izumi - Red Goose](https://osu.ppy.sh/beatmapsets/55920) by [lepidopus](https://osu.ppy.sh/users/194807).
