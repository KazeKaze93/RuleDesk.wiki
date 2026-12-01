# Favorites and Downloads

## Searching your favorites

![The Favorites page with the column of filters](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/favorites.jpg)

The site cannot search inside favorites. RuleDesk can, because it keeps a local list of your favorites with their ids and tags.

### First sync

1. Open RuleDesk → **Favorites**.
2. Press **Full resync**. It walks your favorites pages once, 1.5 seconds per page, and stores ids and tags.
3. Open your Favorites page: a column of filters appears beside the grid.

Later, **Sync favorites** picks up favorites added on another device; **Full resync** rebuilds the list, for example after tags changed on the site. Favorites you add or remove in this browser update the list by themselves.

### The column of filters

- Search with `tag`, `-tag`, `ta*g` and `( a ~ b )`; the "?" lists the syntax
- Suggestions from your own favorites as you type, with counts. Up, Down, Enter or Tab pick; Esc closes. While the list is open the grid keeps the last result; the search applies on a pick, on Enter, after a space, or when you leave the field
- Search terms as chips: a click excludes or includes a tag, the cross removes it
- Type: All / Images / Videos
- Sort: Newest, Oldest or Shuffle (click Shuffle again to reshuffle)
- View: Pages or Scroll (endless)
- **Collection**: Any, Not in any collection, or one of your custom collections
- **Followed tags**: the tags from your Following page found among your favorites, with counts; a click adds or removes the tag from the search
- **Random post**, **Select** (remove several from favorites, add them to a collection, or download them), **Download all...** / **Download results...** with an API key, and **Sync favorites...**

The local list holds tags and ids only, so metatags such as `rating:`, `score:` and `user:` do not work here; a warning under the field names them. They do work in the search on Posts.

Another user's favorites (opened from their profile) are shown as the site gives them, with no column and nothing stored.

## Download manager

The download manager saves original files in bulk: a custom collection (all or selected posts), a whole search, posts picked on a results page, or all your favorites.

### Setting it up

1. Generate your API key on the site's account options page.
2. Paste the whole line it shows into RuleDesk → **Downloads**.
3. When you start the first download, allow Tampermonkey's one-time request for access to browser downloads.

Without a key the bulk download buttons are not shown at all. The single Download button on a post page works without one.

### How it works

- Files go into your browser's download folder, each job into a folder named after the collection or the search. A userscript cannot save anywhere else; to change the place, change the browser's download folder
- **File name** (RuleDesk → Downloads): pick a ready name, or "Custom..." and switch parts on and off: id, md5, rating, score, width, height, owner, date. The default is `rule34-<id>`
- A panel in the corner shows progress with Pause, Resume and Cancel. One job runs at a time, and it survives going to another page
- The API allows 60 requests a minute and the script stays under that. Posts picked by id are fetched one per request, which is why a download of picked posts starts slowly
- Since version 0.73.0 the requests that carry your key are made by the script manager, outside the page, and only to `api.rule34.xxx`. If you downloaded with an earlier version and want to be safe, make a new key and paste it again

Do not paste your API key into bug reports or anywhere public.
