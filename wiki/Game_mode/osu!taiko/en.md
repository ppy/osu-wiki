# osu!taiko

osu!taiko is a game mode that requires the player to play a virtual japanese *taiko drum*, which can be used to hit incoming notes on a side-scrolling lane.

## Song selection

To access the osu!taiko game mode press `Ctrl` + `2` at the same time, use the `Mode` button and select `osu!taiko` in osu!(stable), or click the ![](/wiki/shared/mode/taiko.png) icon at the top of the screen for osu!(lazer).

To download more beatmaps for osu!taiko, head to the [beatmap listing](https://osu.ppy.sh/beatmapsets) on the osu! website, or while in osu!(lazer) press `Ctrl` + `B` or click the `beatmap listing` button.

![osu!(lazer) beatmap listing button](/wiki/shared/lazer_beatmap_listing.png)

## Drum controls

In osu!taiko, notes incoming on a side-scrolling lane mainly appear in 2 colours - red and blue. The red "don" notes can only be hit with the inner surface of the drum, while blue "ka" notes can only be hit with the rims of the drum. The player gets to control the right and left sides of the drum separately, with the default keys to doing so being:

- the `F` and `J` buttons for the activation of the inner surfaces of the drum respectively.
- the `D` and `K` buttons for the activation of the rims of the drum respectively.

The corresponding part of the drums surface will flash in the colour of the notes it can hit.

![osu!taiko control scheme](img/osu!taiko_drum_default_keys.png "In-game screenshot of the activated taiko drum with the default keys labled")

The placement of the in-game cursor does not affect gameplay under any circumstance.

When the [relax](/wiki/Gameplay/Game_modifier/Relax) mod is used, the game will only judge the timing the notes are hit in, ignoring their colour.

osu!taiko can also be played using a *TaTaCon* drum controller, which was primarily made for the home ports of *[Taiko no Tatsujin](https://en.wikipedia.org/wiki/Taiko_no_Tatsujin)* (also known as *Taiko: Drum Master*) , but is not as commonly used for osu!taiko. To use a TaTaCon in osu!taiko, you need to enable the `Device: Joystick / Gamepad` input setting in the [options](/wiki/Client/Options#other) menu, then head to `Input > Shortcuts and gameplay bindings > osu!taiko` and set input bindings to the corresponding sides of the drum.  

## Hit objects

osu!taiko has 3 main hit objects:

- Hits
- Drum rolls
- Swells

### Hits

![Taiko hits](/wiki/shared/Taiko_hitcircles.jpg "osu!taiko hit notes")

**Hits** appear as either a red or a blue circle, which are moving from right-to-left. To get as much score from a hit as possible, activate a surface of the drum of a corresponding colour as it overlaps with a smaller gray *judgement circle* on the right side of the drum. 

Red hits are often called "Don", while blue notes are often called "Ka", "Kat" or "Katsu".

Depending on how accurately the user will time their hits to the rhythm, a hit can reward a `GREAT` judgement (rewarding 300 score) or a `OK` judgement (rewarding 100 score). Hits will always increment combo by 1, unless it was considered a `MISS`.

### Drumrolls

![Taiko drumroll](/wiki/shared/Taiko_drumroll.jpg "osu!taiko drumroll")

**Drumrolls** appear as extended yellow hit, inside of which are visible small white *ticks*. Each successful hit on a tick gives a static 300 score and adds to the `DRUM TICK` judgement.

Drumrolls can be ignored with no health penalty, as they do not recover the health bar regardless of judgement, but if done so no score will be rewarded.

### Swells

![Taiko swell](/wiki/shared/Taiko_spinner.jpg "osu!taiko swell")

To properly play a **swell**, the player has to hit the inner surface of the drum and its rim *interchangeably in order* until the swell disappears. The starting colour does not matter as you can start with either don or katsu, but hitting the same colour on repeat will not progress the swell.

Swells do not increment the combo counter, and do not recover the health bar in any way. Each successfully completed swell will only give a static 50 score and increment the `BONUS` judgement. Failing to complete it will incur a health penalty, but will not break combo. 

## Finishers

Hits and drumrolls can sometimes appear in their **finisher** variant, which are larger visually compared to regular hits.

If the hit is a finish variant, the player can get double the score by activating both sides of the finishers respective colour at the same time, which also increments the `BONUS` judgement. Doing so, also results in the hit playing a stronger, more distinct sound from other hits.

Drumrolls in a finisher variant however, will reward double the score and increment the `BONUS` judgement regardless if the player hits a tick with both sides of the drum, or only one.


## Difficulty settings

osu!taiko has 3 difficulty settings with each affecting the gameplay differently:

- [HP drain](/wiki/Beatmap/HP_drain_rate) (HP): Defines how much health is gained and lost while playing.
- [Scroll speed](/wiki/Beatmap/Approach_rate) (SV): Regulates the speed all hit objects scroll at on the playfield.
- [Overall difficulty](/wiki/Beatmap/Overall_difficulty) (OD): Controls the strictness of timings. 

Each setting is often referred to as HP, SV, and OD respectively. Click on the linked articles above for more detailed information.

In osu!(lazer), each of the settings can be altered to the user's preferences using the [Difficulty Adjust](/wiki/Gameplay/Game_modifier/Difficulty_Adjust) mod.

## Play Styles

*Refer to [Play Styles page under osu!taiko](/wiki/Gameplay/Play_style).*

## Scoring

[Score in osu!taiko](/wiki/Gameplay/Score/ScoreV1/osu!taiko) is a weighted sum of multiple components of gameplay. It depends on the following:

- [Judgments](/wiki/Gameplay/Judgement/osu!taiko) determine a hit object's base scoring value (300, 100, or 0 in case of a miss). The value of regular and finisher hits depends on hit timing, while every other object's base value is constant.
- [Accuracy](/wiki/Gameplay/Accuracy#osu!taiko) is dependent on judgments and shows how precise hits are. Late or early key presses, as well as misses, decrease overall accuracy.
- [Combo](/wiki/Gameplay/Combo_(score_multiplier)) is a score multiplier: Clearing a hit object contributes more to the total score when combo is high and vice versa. Combo may be [broken](/wiki/Gameplay/Judgement/Combobreak) by a `MISS` judgement. In osu!taiko, the score multiplier derived from combo is limited and does not affect total score as much as it does in osu! or osu!catch.
- [Kiai time](/wiki/Gameplay/Kiai_time): In osu!taiko, kiai time increases score gain by 20%, similarly to the original *Taiko no Tatsujin* series.

In addition to giving score, each cleared object fills a small part of the [health bar](/wiki/Client/Interface/Health_bar), which must be at least **50% full** when finishing the map for a player to pass.

After completing a beatmap, the score is assigned a [grade](/wiki/Gameplay/Grade#osu!taiko), a short accuracy assessment in the form of a single letter. A golden or silver SS denotes 100% accuracy, and everything else, from S to D, is dependent on the judgments the score contains.

## Skinning

*Refer to [Skinning page of osu!taiko](/wiki/Skinning/osu!taiko) for full information.*

## Beatmapping

### osu! conversion notes

- Hit circles will be converted into don or katsu hits based on their hitsounds.
- Very short sliders (usually less than a beat) are converted to don or kat hits, depending on their hitsound.
- Longer sliders (usually longer than a beat) are converted into drumrolls.
- Spinners are converted into swells.
- For maps with 125 BPM or lower, the ticks of drumrolls appear in a 1/8 rhythm instead of 1/4 rhythm.

**Note:** Ticks of a drumroll appear in a 1/6 rhythm if the slider tick rate of **3** was used in the original map.

## Trivia

### Gameplay

- When played by [auto](/wiki/Gameplay/Game_modifier/Auto), the player name will be shown as *mekkadosu!*.
- Playing on an empty playfield does not decrease the HP bar, break combo or grant a miss.
- Unlike the other game modes, *Kiai Time* influences score gain, which is based off of the *"Go-Go Time"* in *Taiko no Tatsujin*. 
  - All hit notes except for swells gain a 1.2x score multiplier inside of Kiai time.
  - While *Kiai Time* is active, hit objects will also flash white to the rhythm of the song.
- The upper limit on number of ticks on a drumroll is:
  - 4 times the length of slider.
  - 8 times the length of the slider, in songs that have a BPM equal or lower than **125**.
- The official mascot for osu!taiko is [Mocha](/wiki/Mascots#mocha), however, osu!taiko also has multiple mascots created by the community, such as [Aiko](/wiki/Mascots#aiko), [Alisa](/wiki/Mascots#alisa), [Chirou](/wiki/Mascots#chirou), [Taikonator](/wiki/Mascots#taikonator) and [Tama](/wiki/Mascots#tama)

### Differences between Taiko no Tatsujin and osu!taiko

- In osu!taiko, the health bar must be at least 50% full to pass the song, unlike Taiko no Tatsujin where the health bar must be atleast 70 or 80% full to pass the song, depending on difficulty.
- Background differences
  - Videos will only take up the lower portion of the screen, under the scrolling lane.
  - There are no dancers at the bottom of the screen by default, unless it is [storyboarded](/wiki/Storyboard) into the beatmap itself
  - If the map has been storyboarded, the storyboard can take over the entire screen, but will stay behind the scrolling lane most of the time.
- Drumrolls have ticks that have to be hit or score will not be rewarded by them, unlike in *Taiko no Tatsujin* where such ticks are not present and score is rewarded based on being able to hit as fast as possible.

### History

![osu!taiko logo in the Special Modes](img/Taiko_logo.jpg "Taiko logo in Special Mode")

- The `Use Taiko skin for Taiko mode` option in the options menu under the `Skin` section will toggle the use of `taiko` folder's skin elements when playing in osu!taiko, regardless of the current skin's taiko elements. The folder used to hold the skin *[Taiko by LuigiHann](https://osu.ppy.sh/community/forums/topics/41319)*, which could be downloaded from the now-deprecated `osume.exe` (the original update system, before it was integrated into the game) under `Skin` tab.
- The first ranked beatmap to contain an osu!taiko difficulty was [Taiko no Tatsujin - Saitama2000](https://osu.ppy.sh/beatmapsets/210) by [Kharl](https://osu.ppy.sh/users/452).
- The first ranked beatmap to contain only osu!taiko difficulties was [Mutsuhiko Izumi - Red Goose](https://osu.ppy.sh/beatmapsets/55920) by [lepidopus](https://osu.ppy.sh/users/194807).
