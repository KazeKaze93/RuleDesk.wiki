# Data and Privacy

## Where your data is stored

- Collections, followed tags, seen marks and settings live in the script manager's storage, in this browser only. There is no server and no account, and nothing is sent anywhere
- The blacklist and the site theme are the site's own cookies
- Login cookies are never read, and account settings are never changed

## What the script asks the site for

The script mostly reads the pages you open. It makes a request only when you do something that needs one: favorite a post, sync favorites, start a download, type in a tag field, scroll to the next page, open a feed that spans several searches, press Refresh or Check for new, open Statistics, click the "?" of a tag, or open the Related posts tab. Requests go one at a time with a pause.

A few things ask without a button, and each one that runs on any page has its own switch in the settings:

- the new-post counter beside Feed, at most once in 15 minutes
- the kind of a tag the script has not met yet, asked once per tag from the site's tag suggestions, to colour its chip ("Look up the kind of unknown tags")
- the profile numbers on the Statistics page, at most once in 15 minutes
- a favorites sync that was cut short, which continues on the next page

The download manager's API requests go only to `api.rule34.xxx`, through the script manager.

## Backup and restore

RuleDesk → **Data**:

- **Export** saves one JSON file named `ruledesk-web-backup-<YYYY-MM-DD>.json`
- **Import** restores it. **Merge** adds the file to what you have: collections, followed tags and marks are joined, settings come from the file. **Replace** makes the stored data exactly what the file holds
- "Include favorites" adds your local favorites list to the file (normally favorites are restored with Sync favorites instead); "Include background image" adds the Custom theme's picture
- Before an import, the current data is copied to a backup key in the script manager's storage

Export and Import are the only way to move to another browser or device: there is no sync.

### Not in the file

- the blacklist and the site theme (site cookies)
- the API key: paste it again after moving
- your account id and the numbers read from your profile for Statistics
- picture addresses that are not on the site are not taken from a file on import

A file whose background image is not a valid embedded picture within the size limit is refused whole, before anything is written.

The full format of the file is described in [docs/data-format.md](https://github.com/KazeKaze93/RuleDesk/blob/main/docs/data-format.md).

## Limits

These come from the site or from what a userscript is, and are not bugs:

- No background updates: covers, counts and "new" marks change when you open a page or press Refresh / Check for new
- No sync between browsers or devices
- It cannot show what the site does not give: no post dates in the grid, no avatars, no exact count for a multi-tag search (shown as "12,516+")
- Files can only be saved into the browser's download folder
- On "too many requests" from the site, Refresh, Check for new and favorites sync stop; wait a minute and start again
- When the site changes its pages, a feature on the changed page can stop working until the script is updated. The site itself keeps working

The technical list is in [docs/site.md](https://github.com/KazeKaze93/RuleDesk/blob/main/docs/site.md#limits-that-come-from-the-site).
