# Settings and Themes

## The settings page

![The settings page](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/settings.jpg)

Open it from the header: the gear icon (**RuleDesk**). The sections are listed on the left with the script's version and a search that finds a setting by its name or description. Each section has its own address, for example `#rdw/settings/video`.

**Enable page tweaks** at the top is one switch over all feature switches.

| Section | What is there |
|---|---|
| Appearance | Site theme; for Custom: Base, Background image, Dim, Reset theme; Grid size; Motion |
| Header, Grid and thumbnails, Post page, Video, Feed, AI posts, Search and sidebar, Collections | A switch for each page feature, grouped by the part of the site it changes. Also "Statistics in site menu", "Keep the header and the sidebar in place while scrolling", "Feed in site menu", "Artists per search", "Hide AI posts everywhere", "Look up the kind of unknown tags" and "Collection part size" |
| Favorites | Favorite buttons in the grid; Bulk remove favorites; Sync favorites and Full resync, with progress |
| Downloads | The download manager switch, your API key and the file name |
| Upload | Your sets of tags for the Upload page: a name and the tags of each |
| Blacklist | The site's tag blacklist for this browser, as chips |
| Data | Export and Import (Merge or Replace), with "Include background image" and "Include favorites"; when the last backup was made |

A feature that only changes styles applies at once; any other reloads the page.

## Themes

RuleDesk → Appearance → Site theme.

| Theme | What it is |
|---|---|
| Light, Dark | The script's own themes. The whole site is restyled with one font, one set of colours, cards and the script's controls |
| Custom | Light or Dark as a base, plus a background picture from a link or a file, with a dim slider |
| Site default, Site dark | The site's own looks. The script does not restyle the site; its additions are drawn in the site's colours and can look out of place beside the site's plain controls |

Light, Dark or Custom is recommended: that is where the script looks as designed. To get the untouched site back, choose **Site default** and turn off **Enable page tweaks**.

## Statistics

![The Statistics page](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/statistics.jpg)

The script's own page, counted from its data in this browser:

- tiles: followed, collections, posts in custom collections, favorites, seen posts, stored data size
- collections by post count, largest first
- top tags in your favorites (after a favorites sync)
- **Site profile**: account age, level, uploads, comments, edits. Read from your profile page on the site (two requests) when Statistics is opened, at most once in 15 minutes; **Refresh profile** reads it at once. You must be logged in. Your user id is not stored

The Data section of settings reminds you when the last export is old; the dot on the gear is the same reminder.

## The site's other pages

In the script's themes these pages are restyled; in all themes they get these additions:

| Page | What is added |
|---|---|
| Forum | **new** and **updated** marks on topics since your last visit; a toolbar with All / New for me / Mark all as read |
| Artists | A **Follow** button in each row |
| Tags | **Follow** and **Save as collection** in each row |
| Comments | Long tag lists are folded |
| Upload | Tags counted against the site's minimum of five; repeated tags dropped; in the script's themes a drop zone with a preview; your own sets of tags as buttons under the Tags field |

![The Upload form](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/upload.jpg)

Tag sets for Upload are edited in RuleDesk → Upload. Pressing a set's button adds its tags, none of them twice.
