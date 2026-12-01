# Browsing

What the script changes on the pages you see most: the header, the Posts results page and the post page. Each feature has its own switch in the settings (see [[Settings and Themes]]).

## The header

With **Clean header menu** on, the site's long menu becomes one row with three zones:

- left: Posts, Feed, Collections, Following, Favorites
- **More**: the site's other sections (Comments, Wiki, Aliases, Artists, Tags, Pools, Forum, Help and the rest) in a drop-down
- right, as icons: Statistics, My Account, and RuleDesk (the gear, which opens the settings)

The current section is underlined. A dot on the gear means a backup is due. **Keep the header and the sidebar in place while scrolling** is on by default. The **New posts counter beside Feed** shows how many posts on the first page of your feed are newer than the newest one you have seen; "42+" means the whole first page is new.

## Search panel

![The search panel](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/search-panel.jpg)

The panel under the site's search field turns common search syntax into controls and writes the query text for you:

| Control | What it does |
|---|---|
| Tag chips | Each tag of the query is a chip. A click excludes the tag (`-tag`), the cross removes it. The dot is coloured by the tag's kind: artist, character, copyright, metadata |
| Media: All / Images / Videos | Adds or removes `video` / `-video` |
| Sort | Newest, Oldest, Top score, Recently updated, Random |
| Min score | Adds `score:>=N` |
| AI posts: Show / Hide | Kept separately for Posts, Feed, Following and Collections |
| Reset | Clears the query |
| Save as collection | Saves the query as a dynamic collection |
| Select | Lets you pick posts in the grid, then add them to a collection or, with an API key, download them |
| Download results | With an API key: saves the files of the whole search |

The site's own field gets a magnifier, a clear button and a "?" that lists the search syntax (in the script's own themes only).

## Sidebar

- **Collapse tags**: the tag list is grouped by type (Copyright, Character, Artist, General, Meta) and each group folds; General and Meta start folded
- A **Follow** button next to each artist, character or copyright tag
- **Tag description on "?"**: a click on the "?" of a tag shows its wiki text in a small panel instead of leaving the page (two requests per click)
- **Sidebar on the right** moves the sidebar to the right side

## The grid

| Feature | What it does |
|---|---|
| Grid size | Default, Compact or Large thumbnails (Appearance → Grid) |
| Show favorite buttons in grid | A star on each thumbnail adds the post to your favorites in one click |
| Add to collection button | A "+" on each thumbnail opens the list of custom collections |
| Infinite scroll | The next page is appended at the end of the grid; after two pages in a row that add nothing it pauses and shows "Load more" |
| Dim seen posts | Posts you opened are dimmed |
| Hide blacklisted posts | Removes blacklisted posts instead of showing a placeholder |
| Hide tag tooltip on thumbnails | Stops the browser tooltip with the full tag list |
| Video preview on hover | Off by default. Plays the video in place of the thumbnail; it loads the video file itself |
| GIF label, play icon on video thumbnails | Marks animated GIFs and videos on thumbnails |
| Motion | Small hover and transition effects; can be turned off |

## The post page

The **post side panel** replaces the site's scattered links with one panel beside the picture:

- buttons: Favorite, Collections ("+"), Vote, "I came", Original (opens the full file), Download (saves the file; needs no API key). The **F** key presses Favorite
- three tabs: **Info** (id, date, uploader, size, source, rating), **Comments**, and **Related posts**
- the site's own actions (Edit, Resize image, Report to moderation, Add note) in one list
- when opened from a custom collection: previous / next through the collection and a button back to it

**Related posts** shows posts by other artists that share tags with the open post. "Similar" is a mix built from a few of the post's rarest descriptive tags, and "Another mix" asks for a new one. Each character and copyright of the post is also a source, and "Favorites" appears when some of your favorites are alike (matched locally, no request). Likeness is by tags, not by the pictures. Posts load when the tab is opened, one request per source.

A **deleted post** gets a block in place of the picture that says it was deleted and why, with the file's MD5 and a copy button. "Show related posts" in the block opens the Related posts tab.

Other post page switches:

| Feature | What it does |
|---|---|
| Zoom the picture on click | Opens a viewer: scroll to zoom, drag to move, Esc to close |
| Play GIFs on the post page | Shows the moving GIF in place of the still sample |
| Load full-size image | Off by default. Loads the original in place of the scaled-down copy; originals are often several MB |
| Video player tweaks | Remembers volume and speed, click to play or pause, "Video size" fits height, width or keeps the original size |
| Retry a failed post image on other servers | Tries the site's other image servers when the picture fails to load |

## AI posts by part of the site

The site has one switch for AI posts. The script keeps a separate choice for Posts, Feed, Following, Collections and Favorites, and moves the site's switch accordingly. **Hide AI posts everywhere** in the settings overrides all of them. On Favorites, hiding AI posts relies on the synced favorites index (see [[Favorites and Downloads]]).

## Selecting

Wherever posts or cards can be selected, the selection bar works the same way: the count, "Select all" or "Select page", "Clear", the actions, "Cancel". **Escape** cancels; **Ctrl+A** selects all. An action whose name ends in dots asks before it acts.
