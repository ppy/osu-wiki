---
tags:
  - beatmap discussions
  - modding V2
  - MV2
  - markdown
---

# Beatmap discussion

::: Infobox
![](img/discussion/discussion-showcase.png "A resolved timeline discussion")
:::

**Beatmap discussion**, also known as *Modding v2*, is a system for leaving [constructive feedback](/wiki/Modding) and general praise on [beatmaps](/wiki/Beatmap). It was introduced for public testing in April 2016[^mv2-pilot] as a long-awaited replacement of [forum-based modding](/wiki/Modding/Forum_modding), and became the default for all newly submitted beatmaps by the end of 2017.[^mv2-full-rollout]

Through the discussion page, [modders](/wiki/Modding/Modder) can leave suggestions regarding specific [patterns](/wiki/Beatmap/Pattern) or moments in a beatmap [difficulty](/wiki/Beatmap/Difficulty), as well as the whole set. Each suggestion creates a separate thread where mappers and other users can reason about their points of view and eventually come to a resolution. Helpful posts can be upvoted to raise the [kudosu ranking](/wiki/Modding/Kudosu) of their authors, which generally shows how helpful or active a user is in modding.

Outside of modding, the discussion page can be used to [praise beatmaps](/wiki/Beatmap/Hype) and potentially help them [get ranked](/wiki/Beatmap_ranking_procedure). Beatmap [hosts](/wiki/Beatmap/Beatmap_host) can also assign [difficulty owners](/wiki/Beatmap/Guest_difficulty) there. Guest mappers are shown next to their difficulties in the [difficulty list](#overview) and can resolve discussions on them.

[Beatmap nominators](/wiki/People/Beatmap_Nominators) use the discussion page to nominate beatmaps, and full beatmap nominators, along with [moderators](/wiki/People/Global_Moderation_Team) and members of the [Nomination Assessment Team](/wiki/People/Nomination_Assessment_Team), can disqualify them.

## Overview

::: Infobox
![](img/discussion/discussion-overview.png "Discussion page of a qualified beatmap")
:::

By default, the beatmap discussion page shows a difficulty recommended to the viewer according to their skill level. Pressing the [game mode](/wiki/Game_mode) icons in the top right corner switches to difficulties of the respective game mode, and other difficulties can be selected from the list under the beatmap's title.

Below the header and general information — beatmap's [length](/wiki/Beatmap/Play_time) and [drain time](/wiki/Beatmap/Drain_time), [tempo (BPM)](/wiki/Music_theory/Tempo) and number of different [hit objects](/wiki/Gameplay/Hit_object) — is a timeline with comments. Each comment is shown with an icon of its [type](#discussion-types), and resolved comments are displayed as green checkmarks (![][resolved]).

The section below the timeline shows the beatmap's progress toward [Ranked](/wiki/Beatmap/Category#ranked) status: the number of [hypes](/wiki/Beatmap/Hype) it received, and, once it has enough of them, nominations cast by [beatmap nominators](/wiki/People/Beatmap_Nominators).

Further down are [filters](#filters), tabs for every [category](#discussion-categories) of discussions, a comment box for new posts and the discussions themselves.

## Usage

::: alert-note
**See also:** [Modding](/wiki/Modding)
:::

Before posting, it is recommended to read the [code of conduct for modding and mapping](/wiki/Rules/Code_of_conduct_for_modding_and_mapping) to understand general expectations.

To start modding:

- Play the beatmap or open it in the editor and find a section that could be improved.
- Select the difficulty in the header and switch to the tab that fits the feedback (usually `Timeline`).
- [Select hit objects](#timestamps) in the beatmap editor, copy them using `Ctrl` + `C` and paste using `Ctrl` + `V` into a comment field under the chosen [discussion category](#discussion-categories).
- Explain how the finding could be improved and click one of the [feedback type](#discussion-types) buttons to open a new discussion.

Each discussion should address only one issue. To point out several issues at once, post them separately or combine them into a [review](#discussion-categories). If the timestamp already contains someone else's suggestion or problem, these will appear under the text input. To post a new comment regardless, verify that none of the links mention the issue described, and tick the `None of the posts address my concern` checkbox.

While checking comments, the comment submission box can be pinned using the respective button to keep it on the screen while scrolling.

Upvote valuable suggestions coming from modders to give them [kudosu](#voting) points.

### Discussion categories

![](img/discussion/discussion-categories.png "Discussion tabs")

::: Infobox
![](img/discussion/discussion-history.png "Events in the History tab")
:::

Discussions can belong to three different categories, which are split between tabs showing the number of discussions in each:

- **General** comments touch on the whole beatmap (`General (All difficulties)`) or the selected difficulty (`General (<difficulty name>)`).
  - `General (All difficulties)` is usually meant for describing a modder's impression at large, without going into specific timestamps or patterns.
  - `General (<difficulty name>)` allows modders to address issues found across multiple timestamps or patterns in a difficulty without the need to make multiple individual posts for them.
- **Timeline** suggestions or problems are attached to a specific moment in the beatmap and will surface on the above timeline and in the `Timeline` tab. They need to contain a beatmap editor [timestamp](#timestamps).
- **Reviews** are for feedback that includes several points at once — it may belong to one or more difficulties and cover general suggestions. New items are added to a review using the `+` sign that appears on hover, and every item by default is associated with the currently selected difficulty.

Once the review is posted, its suggestions, problems, praises and notes become separate discussions available under `General` or `Timeline` tabs, while the review itself stays in the `Reviews` tab as a single slab of text. Each of these discussions links back to the review with the ![][review] icon next to its voting buttons.

Timeline discussions and each item of a review are limited to 750 characters.

The `History` tab contains nominations, disqualifications, resolved and reopened issues, and kudosu changes, all in chronological order. It is not used while modding, but provides a helpful overview to beatmap nominators.

### Discussion types

Discussions can belong to one of the following types:

- ![][hype] **[Hypes](/wiki/Beatmap/Hype)** show user interest in the beatmap. A certain amount of hypes is required for it to be [considered for ranking](/wiki/Beatmap_ranking_procedure).
- ![][note] **Notes** typically provide more context around the beatmap or its modding process. For example, a note may contain a proof of [valid metadata](/wiki/Ranking_criteria/Metadata) or a mapper's commentary on something.
- ![][praise] **Praises** are meant for expressing endorsement. They currently do not affect anything.
- ![][suggestion] **Suggestions** are actionable comments that require the mapper to respond and eventually resolve the suggestion in one way or another.
- ![][problem] **Problems** are meant for expressing concerns about the beatmap that need to be addressed, such as mistakes or oversights, or [ranking criteria](/wiki/Ranking_criteria) violations.

Open suggestions and problems prevent a beatmap from being nominated or ranked.

Depending on the beatmap's status and the user's role, the `Problem` button may be named differently:

- `Reset Nomination` when [posting a problem](/wiki/Beatmap_ranking_procedure#nomination-resets) on a nominated beatmap
- `Disqualify` when posting a problem on a [qualified](/wiki/Beatmap/Category#qualified) beatmap
- `Report Problem` when the problem is discovered by regular modders (this will notify nominators)

### Timestamps

[Timestamps](/wiki/Modding/Timestamp) in posts are automatically turned into `osu://edit/` links. Clicking one while the [beatmap editor](/wiki/Client/Beatmap_editor) is open jumps to that point in the beatmap. To get a timestamp, select hit objects in the editor, copy them with `Ctrl` + `C` and paste the result into the post. Pressing `Ctrl` + `C` without an active selection copies the current time instead.

### Formatting

Posts and replies on discussion pages support a limited set of [Markdown](https://en.wikipedia.org/wiki/Markdown) syntax, most of which can be applied with the buttons below the text box. To display a character that has a special meaning in Markdown (such as `*` or `_`) as is, put a backslash (`\`) before it.

| Element | Syntax |
| :-- | :-- |
| ![][bold] Bold | `**text**` |
| ![][italic] Italic | `*text*` or `_text_` |
| ![][inline-code] Inline code | `` `text` `` |
| ![][link] Link | `[text](https://example.com)` |
| ![][image] Image | `![](https://example.com/image.png)` |
| ![][quote] Quote | `> text` at the start of a line |

**Code blocks** are applied using the ![][code-block] button or triple backticks before and after the text:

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

::: alert-notice
**Notice**
Text in reviews supports fewer elements: quotes, lists, inline code and code blocks are not available.
:::

### Replying and resolving

::: Infobox
![](img/discussion/discussion-showcase.png "A resolved timeline discussion")
:::

To reply to a discussion, click `Respond` below it, write a response and press `Enter` or click `Reply`. `Shift` + `Enter` starts a new line instead.

Suggestions and problems can be marked as resolved with `Reply and Resolve` (or `Ctrl` + `Enter`) once they are dealt with. Resolved discussions are removed from the `Pending` filter.

Anyone can reopen a resolved discussion with `Reply and Reopen`. This is used when modders stumble upon closed issues which have not been fixed fully, or if a topic needs further discussion.

### Voting

::: Infobox
![](img/discussion/discussion-upvote.png "An upvoted discussion")
:::

Every discussion has upvote and downvote buttons. Upvotes on suggestions and problems award [kudosu](/wiki/Modding/Kudosu) to their author:

- 1 upvote gives 1 kudosu
- 2 upvotes give 2 kudosu
- 5+ upvotes give 3 kudosu

A single modder can receive an unlimited amount of kudosu from a single beatmap, although before July 2025 there's been a limit of 40 kudosu per beatmap.[^kd-limit]

Downvotes do not remove kudosu, but if voting is abused, Beatmap Nominators, NAT and GMT members can reset them using the `deny kudosu` button below posts.

### Following beatmaps

The `Watch` and `Unwatch` buttons allow for following/unfollowing the developments of a beatmap. If a beatmap is followed, new posts and replies on that beatmap's discussion page will create notifications on the website. Subscriptions can be managed through the [modding watchlist](https://osu.ppy.sh/beatmapsets/watches), which can be found through the home page menu.

### Filters

![](img/discussion/discussion-filters.png "Discussion filters")

The filters above the tabs (`Mine`, `Notes`, `Resolved`, `Pending`, `Praises` and `All`) leave only discussions of the selected type. The `Filter by user` dropdown does the same for discussions started by specific users. The order of discussions can be changed with the sorting buttons above them.

### User tags

Next to their name, the author of each post has a tag of their [user group](/wiki/People/User_groups), which helps to tell users apart in a discussion:

- `MAPPER`: The beatmap's [host](/wiki/Beatmap/Beatmap_host).
- `GUEST`: Owner of a [guest difficulty](/wiki/Beatmap/Guest_difficulty) in discussions about that difficulty.

In other cases, the tag of the user's main group is shown, such as `BN` for [Beatmap Nominators](/wiki/People/Beatmap_Nominators), `NAT` for the [Nomination Assessment Team](/wiki/People/Nomination_Assessment_Team) or `GMT` for the [Global Moderation Team](/wiki/People/Global_Moderation_Team). Tags of groups tied to game modes are followed by their respective icons. Probationary beatmap nominators have a dimmed `BN` tag.

## References

[^mv2-pilot]: [Forum thread by Loctav (2016-04-11) "Modding v2: Modding Panel - Feedback Thread"](https://osu.ppy.sh/community/forums/posts/5031348)
[^mv2-full-rollout]: [Forum post by -Keitaro (2017-11-04) in "Modding Discussion Guide (MV2) (Updated: January 3 2018)"](https://osu.ppy.sh/community/forums/posts/6335815)
[^kd-limit]: [GitHub issue by Serizava-Haruki (2023-01-15) "Remove kudosu limit per map"](https://github.com/ppy/osu-web/issues/9746)

[resolved]: img/discussion-types/resolved.png "Resolved"
[review]: img/discussion-types/review.png "View Review Post"
[hype]: img/discussion-types/hype.png "Hype!"
[note]: img/discussion-types/mapper-note.png "Note"
[praise]: img/discussion-types/praise.png "Praise"
[suggestion]: img/discussion-types/suggestion.png "Suggestion"
[problem]: img/discussion-types/problem.png "Problem"
[bold]: img/formatting/bold.png "Bold"
[italic]: img/formatting/italic.png "Italic"
[inline-code]: img/formatting/inline-code.png "Inline code"
[link]: img/formatting/link.png "Link"
[image]: img/formatting/image.png "Image"
[quote]: img/formatting/quote.png "Quote"
[code-block]: img/formatting/code-block.png "Code block"
