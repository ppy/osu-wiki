---
tags:
  - beatmap discussions
  - modding V2
  - MV2
  - markdown
---

# Beatmap discussion

**Beatmap discussion**, also known as *Modding v2*, is a system for leaving [constructive feedback](/wiki/Modding) and general praise on beatmaps. It was introduced for public testing in April 2016[^mv2-pilot] as a long-awaited replacement of the [forum-based modding](/wiki/Modding/Forum_modding), and became the default for all newly submitted beatmaps by the end of 2017.[^mv2-full-rollout]

Through the discussion page, modders can leave suggestions regarding specific [patterns](/wiki/Beatmap/Pattern) or moments in a beatmap [difficulty](/wiki/Beatmap/Difficulty), as well as the whole set. Each suggestion creates a separate thread where mappers and other users can reason about their points of view and eventually come to a resolution. Helpful posts can be upvoted to raise the [modding rating](/wiki/Modding/Kudosu) of their authors, which generally shows how helpful or active a user is in modding.

Outside of modding, the discussion page can be used to [praise beatmaps](/wiki/Beatmap/Hype) and potentially help them [get ranked](/wiki/Beatmap_ranking_procedure). Beatmap [hosts](/wiki/Beatmap/Beatmap_host) can also assign [difficulty owners](/wiki/Beatmap/Guest_difficulty) there.

[Beatmap Nominators](/wiki/People/Beatmap_Nominators) use the discussion page to nominate beatmaps, and full Beatmap Nominators, along with [moderators](/wiki/People/Global_Moderation_Team) and members of the [Nomination Assessment Team](/wiki/People/Nomination_Assessment_Team), can disqualify them.

## Overview

By default, the beatmap discussion page shows a difficulty recommended to the viewer according to their skill level. Pressing the game mode icons in the top right corner switches to difficulties of the respective game mode.

Below the header and general information — beatmap's [length](/wiki/Beatmap/Play_time) and [drain time](/wiki/Beatmap/Drain_time), [tempo (BPM)](/wiki/Music_theory/Tempo) and number of different [hit objects](/wiki/Gameplay/Hit_object) — is a timeline with comments. Each comment is shown with an icon of its [type](#discussion-types), and resolved comments are displayed as green checkmarks.

The section below the timeline shows the beatmap's progress toward the [ranked](/wiki/Beatmap/Category#ranked) status: the number of [hypes](/wiki/Beatmap/Hype) it received, and, once it has enough of them, nominations cast by [Beatmap Nominators](/wiki/People/Beatmap_Nominators).

Further down are [filters](#filters), [tabs](#tabs) for every [category](#discussion-categories) of discussions, a form for new posts and the [discussions](#discussions) themselves.

## Usage

::: alert-note
**See also:** [Modding](/wiki/Modding)
:::

Before posting, it is recommended to read the [code of conduct for modding and mapping](/wiki/Rules/Code_of_conduct_for_modding_and_mapping) to understand general expectations.

To start modding:

- Play the beatmap or open it in the editor and find a section that could be improved.
- Select the difficulty in the header and switch to the tab that fits the feedback (usually `Timeline`).
- [Select hit objects](#timestamps) in the beatmap editor, copy them using `Ctrl` + `C` and paste using `Ctrl` + `V` into a comment field under `New Review` or `New Discussion`.
- Explain how the finding could be improved and click one of the [feedback type](#discussion-types) buttons to open a new discussion.

Each discussion should address only one issue. To point out several issues at once, post them separately or combine them into a [review](#discussion-categories). If the timestamp already contains someone else's suggestion or problem, these will appear under the text input. To post a new comment regardless, verify that none of the links mention the issue described, and tick the `None of the posts address my concern` checkbox.

Upvote valuable suggestions coming from modders to give them [kudosu](#voting) points.

### Discussion categories

Discussions can belong to three different categories:

- **General** comments touch on the whole beatmap (`General (All difficulties)`) or the selected difficulty (`General (<difficulty name>)`) and are meant for describing a modder's impression at large, without going into specific timestamps or patterns.
- **Timeline** suggestions or problems are attached to a specific moment in the beatmap and will surface on the above timeline. They need to contain a beatmap editor [timestamp](#timestamps).
- **Reviews** are for feedback that includes several points at once — it may belong to one or more difficulties and cover general suggestions. New items are added to a review using the `+` sign that appears on hover, and every item by default is associated with the currently selected difficulty. Once the review is posted, its suggestions, problems, praises and notes become separate discussions available under `General` or `Timeline` tabs.

Timeline discussions and each item of a review are limited to 750 characters.

### Discussion types

Discussions can belong to one of the following types:

- **[Hypes](/wiki/Beatmap/Hype)** show user interest in the beatmap. A certain amount of hypes is required for it to be [considered for ranking](/wiki/Beatmap_ranking_procedure).
- **Notes** typically provide more context around the beatmap or its modding process. For example, a note may contain a proof of [valid metadata](/wiki/Ranking_criteria/Metadata) or a mapper's commentary on something.
- **Praises** are meant for expressing endorsement. They currently do not affect anything.
- **Suggestions** are actionable comments that require the mapper to respond and eventually resolve the suggestion in one way or another.
- **Problems** are meant for expressing concerns about the beatmap that need to be addressed, such as mistakes or oversights, or [ranking criteria](/wiki/Ranking_criteria) violations. Open problems prevent a beatmap from being ranked.

### Timestamps

[Timestamps](/wiki/Modding/Timestamp) in posts are automatically turned into `osu://edit/` links. Clicking one while the [beatmap editor](/wiki/Client/Beatmap_editor) is open jumps to that point in the beatmap. To get such a timestamp, select hit objects in the editor, copy them with `Ctrl` + `C` and paste the result into the post. Pressing `Ctrl` + `C` without active selection copies current time.

To open a discussion, write something under `New Discussion` 

### Formatting

Posts and replies on discussion pages support a limited set of [Markdown](https://en.wikipedia.org/wiki/Markdown) syntax, most of which can be applied with the buttons below the text box. To display a character that has a special meaning in Markdown (such as `*` or `_`) as is, put a backslash (`\`) before it.

| Element | Syntax |
| :-- | :-- |
| Bold | `**text**` |
| Italic | `*text*` or `_text_` |
| Inline code | `` `text` `` |
| Link | `[text](https://example.com)` |
| Image | `![](https://example.com/image.png)` |
| Quote | `> text` at the start of a line |

::: alert-note
**Note:** Text in reviews, which are posted through the `Reviews` tab, supports fewer elements. Quotes, lists, inline code and code blocks are not available there.
:::

**Code blocks** are applied using triple backticks before and after the text:

````md
```
[TimingPoints]
434,526.339130434784,4,2,1,20,1,0
```
````

There are also bulleted and numbered **lists**:

```md
- first item of a bulleted list
- second item

1. first item of a numbered list
2. second item
```

## Page contents

### Filter

It is possible to filter by comment author, as well as 


- Mode selection
- Beatmap header
- Difficulty menu
- Sorting options
- Visual timeline
- Beatmap status
- Modding tabs
- Submission field
- Discussions

You can follow along with our images from [this beatmap](https://osu.ppy.sh/beatmapsets/924551/discussion) to get familiar with beatmap discussions or try opening a discussion page yourself!

## Quick-start

It is important to keep a few things in mind to use beatmap discussion pages effectively:

- Choose the correct mode and difficulty you wish to mod.
- Select the proper section you are submitting your mod to.
- **Only post one issue at a time.** Do not submit multiple issues in a single post.
- Check to see if the issue has already been addressed when the similar post warning pops up.
- If you like the beatmap, consider hyping it to push it closer to nomination.

## Mode selection

![](img/mode-selection.png "Mode selection")

Mode selection changes the [game mode](/wiki/Game_mode) you are modding. It is only possible to select a game mode if the beatmap has a difficulty of that game mode. This is only used with beatmaps that contain multiple game modes; otherwise, it will default to the mapped game mode.

## Beatmap header

::: alert-note
**Note:** For information about setting metadata, see [Song Setup § General](/wiki/Client/Beatmap_editor/Song_setup#general)
:::

![](img/beatmap-header.png "Beatmap header")

The beatmap header displays the title and artist provided in the [beatmap editor](/wiki/Client/Beatmap_editor). Clicking the beatmap header will navigate back to the info page.

## Difficulty menu

![](img/difficulty-menu.png "Difficulty menu")

You can select different [difficulties](/wiki/Beatmap/Difficulty) through the dropdown menu. This will show all currently available difficulties, along with older, deleted ones that have had suggestions/problems. The number that appears besides a difficulty's name is the number of unresolved posts on that specific difficulty. It is important to double-check this menu before submitting any mods.

## Sorting options

![](img/sorting-options.jpg "For your sorting needs")

Sorting options change the way beatmap discussions are viewed. When an option is chosen, it changes both the modding timeline and the modding section to only include the selected type of post. This is especially useful for seeing pending posts on a discussion page. Different options include:

- `Mine` shows your own posts
- `Notes` shows any notes by the mapper or [Beatmap Nominators](/wiki/People/Beatmap_Nominators)
- `Resolved` shows resolved posts
- `Pending` shows pending posts
- `Praises` shows praise and hype posts
- `All` shows all posts

## Visual timeline

![](img/visual-timeline.jpg "Mod posts spread out on the timeline")

The visual timeline displays all of the mods made for a difficulty which use a timestamp. Clicking on any of these will scroll down to the mod posted at that timestamp. Note that any filtering options will change what is displayed here. The visual timeline is a useful tool for seeing how much a beatmap has been modded at a glance. A tightly packed timeline would mean that a beatmap has received a lot of attention already. The selected difficulty's settings are also displayed on the top-right of the visual timeline. From left-to-right these describe a difficulty's `Length`, `BPM`, `Circle Count` and `Slider Count`.

## Beatmap status

![](img/beatmap-status.jpg "Contains important information!")

The beatmap status bar shows everything relevant to a beatmap's spot in the [Beatmap Ranking Procedure](/wiki/Beatmap_ranking_procedure). This includes:

- Hype train
- General info
- Watch/Unwatch buttons
- Beatmap Page button

### Hype train

The hype train tracks how many [hypes](/wiki/Beatmap/Hype) a mapset has received. Once 5 hypes have been achieved, the beatmap can be nominated by [Beatmap Nominators](/wiki/People/Beatmap_Nominators). Hypes can only be given by going to the `General (All Difficulties)` tab, as it will not work through the `General` or the `Timeline` tabs. Clicking the `Hype` button will automatically move you to the correct tab.

### Nomination status

The nomination status bar tracks a beatmap's nominations. Once a beatmap has received two nominations it will be [qualified](/wiki/Beatmap/Category#qualified)

### General info

General info shows the creator of the beatmap, the submission date and the date it was last updated. [Status changes](/wiki/Beatmap), such as a beatmap getting Ranked, Loved or Graveyarded, are also considered updates and will be displayed here.

### Watch/Unwatch

The `Watch` and `Unwatch` buttons allow for following/unfollowing the developments of a beatmap. If a beatmap is followed, new posts and replies on that beatmap's discussion page will create notifications on osu!web. Subscriptions can be managed through the [modding watchlist](https://osu.ppy.sh/beatmapsets/watches), which can be found through the home page menu.

### Beatmap page

The `Beatmap Page` button will navigate to a beatmap's info page. This can also be done by clicking on the [beatmap header](#beatmap-header).

## Modding tabs

![](img/modding-tabs.jpg "Modding tabs.")

Modding happens through three tabs, which separate posts of different types and split them up into readable formats. Additionally, a fourth tab logs all changes. The number beside each tab describes the amount of posts in it.

`General (All difficulties)` shows posts that apply to all difficulties. Common posts in this tab include metadata, notes and discussion on the beatmap as a whole.

`General (This difficulty)` shows posts that only apply to the currently selected difficulty. Common posts in this tab include beatmap settings, recurring issues and general discussion on the selected difficulty.

`Timeline` shows posts at specific points of a difficulty according to the first timestamp placed. Every post in this tab must include a timestamp to be posted. Any timestamps later on will have no influence on post order.

`History` logs all changes to a discussion page in chronological order. Changes are colour-coded with green being resolved posts and status changes, red being new problems after nomination, and blue being everything else. Clicking on any reference number will jump to the specific post. This tab is not used while modding, but is useful for [Beatmap Nominators](/wiki/People/Beatmap_Nominators) and other staff to check issues.

## Submission field

![](img/submission-field.jpg "Where mods are written.")

The submission field is where [mods](/wiki/Modding) are written. Once written, the mod must be submitted to the discussion page. This can be done by pressing one of the three type buttons; `Praise`, `Suggestion` or `Problem`. The buttons below the text box can be used to add [formatting](#formatting) to the post.

`Praise` is used for praise and encouragement. `Suggestion` is used for posts which aren't directly in conflict with any rules. `Problem` is used for posts which are in direct conflict with the [Ranking Criteria](/wiki/Ranking_criteria), or which are considered intersubjectively wrong. Once a button is pressed the mod will be submitted to the discussion page.

If you post in the `Timeline` tab, you must include a [timestamp](#timestamps) in your post and keep it within 750 characters. If your timestamp is close to another mod, you will have to confirm that it doesn't address the issue you are currently submitting. **Check each post before checking the box!** It might be beneficial to `Pin` the modding field while checking other issues. Enabling the pin will allow the submission field to scroll with you.

## Discussions

![](img/discussions.jpg "Where the discussion takes place!")

Discussions are where posts from the [submission field](#submission-field) are placed once submitted. Users visiting a discussion page can see posts made by all other users, and will be able to participate in discussion on posts. This is done by clicking the `Respond` or `Reply` buttons below a post and writing a response. After finishing a response, pressing `Enter` or clicking `Reply` will submit it to the discussion.

The beatmap creator and authors of modposts have the ability to close issues with the `Mark as Resolved` button. This marks the issue has having been dealt with to other users and removes it from the `Pending` [sorting option](#sorting-options). Modposts can be reopened by any user by adding further replies to a post and clicking `Reply and Reopen`. This is used when modders stumble upon closed issues which have not been fixed fully, or a topic needs further discussion.

### Discussions sorting

Discussions can be sorted through with the buttons below the `Discussions` title. Initially, `Timeline` tab posts will be sorted chronologically based on the first timestamp provided. `General (All difficulties)` and `General (This difficulty)` posts will be sorted by last update. Note that any selected [sorting options](#sorting-options) will change what is displayed here as well. Other buttons at the top of the discussion field which change how discussions are viewed include `Collapse all` and `Expand all` which will show/hide posts respectively.

### Thumbs up/down

If a modpost was helpful [Kudosu!](/wiki/Modding/Kudosu) can be given. This can be done by anyone except the post creator by giving the post a thumbs up. This is useful for modders as Kudosu! is needed for entry into the [Beatmap Nominators](/wiki/People/Beatmap_Nominators). If this feature is abused, [BN](/wiki/People/Beatmap_Nominators), [NAT](/wiki/People/Nomination_Assessment_Team), and [GMT](/wiki/People/Global_Moderation_Team) members can give a thumbs down to deny any Kudosu! given. If the abuse is done maliciously a penalty can also be given to abusers.

### Discussion timeline

The timeline to the left of a discussion shows the timestamp the post addresses. This is only available in the `Timeline` section. Otherwise the discussion timeline will be left blank.

### Tags

Tags display [important roles](/wiki/People/osu!_team) below a users name. Only roles relevant for the beatmap discussion are shown. These include `MAPPER`, `BN`, `NAT`, `GMT`, and `DEV` members who have more options than a regular user looking at a discussion page.

### Post options

Each post on a discussion page has several options below it. These include permalinks, edits and deletions.

`Permalink` grabs a direct link to a post. This will show up as a reference number (e.g. `#1234567`) to other users, which can be clicked to quickly move to the referenced post. This is especially useful when referencing issues across modposts.

`Edit` allows a user to edit their submission in case of mistakes. This is not intended to be used for replying to messages. Create a new reply instead.

`Delete` allows the submitter to remove their submission in case of severe mistakes. This feature is disabled for posts with discussion on them to hinder deletions caused by heated discussion.

<!--TODO: insert lots of links-->

## References

[^mv2-pilot]: https://osu.ppy.sh/community/forums/posts/5031348
[^mv2-full-rollout]: https://osu.ppy.sh/community/forums/posts/6335815

