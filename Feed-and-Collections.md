# Feed and Collections

## Following a tag

Press **Follow** next to an artist, character or copyright tag in the sidebar, in a row of the site's Artists or Tags page, or use "Add artists" on the Following page (one or several tags at once).

## Feed

**Feed** in the header shows the posts of everyone you follow as one grid, newest first.

- New posts carry a **NEW** mark. **Mark all seen** moves the mark to the newest post; **Only new** hides the rest
- "Seen up to post #..." names the newest post that was in your feed when you last pressed Mark all seen
- One site search can hold only a limited number of tags. With more followed tags than that (400 by default, set by "Artists per search"), the feed is assembled from several searches and merged by date. "Only new" is not offered on such a feed
- The number beside Feed in the header is the new-post counter. It asks the site at most once in 15 minutes and has its own switch

## Following

![The Following page](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/following.jpg)

The script's own page with everyone you follow, as tiles or a list.

- A card shows a cover of four thumbnails, the name, the post count, a NEW mark, and the kind when it is a character or copyright
- Toolbar: All / New, filter by name, sort (name, post count, date followed), filter by type, Tiles / List, **Select** (unfollow or move several at once), **Refresh**
- To filter by several names, separate them with spaces or commas; a card shows when any of them matches. A name with a space in it is typed with an underscore
- **Groups** are tabs under the toolbar. A card is in one group or none; move it with "Move to group" or by dragging it onto a tab. Rename or delete a group from the "Group options" button or with a right click on its tab. Deleting a group moves its cards to "No group"
- **Refresh** reads the first page of every followed tag for a fresh cover and count, one request every 1.5 seconds, after a confirmation. It stops at the first error from the site; wait a minute and try again
- A card that says "not opened yet" has never been seen by the script: open the tag's page once, or press Refresh

## Collections

![The Collections page](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/collections.jpg)

There are two kinds of collection on one page:

| | Custom | Dynamic |
|---|---|---|
| What it is | Posts picked by hand | A saved search |
| How it is made | "+" on a thumbnail or a post; Select → Add to collection; "New" on the page | "Save as collection" in the search panel or on the site's Tags page; "New" on the page |
| Where it opens | On the script's own page, at once | On the site, as that search |
| Order | By hand: drag posts | The site's |
| Post count | Exact | Exact for one tag; a lower bound with "+" for several |

On the Collections page:

- Toolbar: All / Custom / Dynamic, filter by name (separate several names with commas; a space is part of a name), sort (Newest first, Oldest first, Name, Most posts), Tiles / List, Select, **Check for new**, New
- **Groups** work as on Following, with their own set of groups
- The cross on a card deletes the collection after a confirmation
- **Check for new** reads the first page of every dynamic collection, one at a time with a pause, and marks those with newer posts. It also refreshes covers and counts

A custom collection can be shuffled ("Original order" restores it), renamed, deleted and, with an API key, downloaded ("Download all"). Select on its page removes posts (with Undo) or downloads only the selected ones. A post opened from a custom collection gets previous / next arrows through it.

A dynamic collection opened from the Collections page shows a bar above the grid with Shuffle, Edit query, Rename and Delete. The same search typed by hand is an ordinary search and has no bar.
