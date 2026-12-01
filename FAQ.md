# FAQ

Short answers to common questions. The full FAQ is in [FAQ.md](https://github.com/KazeKaze93/RuleDesk/blob/main/FAQ.md) in the repository.

## First check

Turn off **Enable page tweaks** at the top of the RuleDesk settings and look again. If the problem is still there, it comes from the site or from another script or extension, not from RuleDesk.

## Installing and updating

**The site's old look flashes before the script's on every page.**
In Tampermonkey: Dashboard → Settings → Security → Content Script API → **UserScripts API Dynamic**.

**Nothing runs at all.**
In Chromium browsers turn on "Allow User Scripts" for Tampermonkey (or Developer mode on browsers older than Chrome 138). See [[Installation]].

**I updated, but nothing changed.**
Reload the site's page: an open page keeps running the old version. Right after a release Sleazy Fork may need a few minutes to pick up the new version.

**Does it work in Firefox, Violentmonkey or on a phone?**
Not tried. The tested setup is desktop Chrome with Tampermonkey.

## Feed, Following and Collections

**A card is empty and says "not opened yet".**
Open the tag's page once, or press Refresh on Following.

**Refresh stopped with an error.**
The site limits how often it can be asked. Wait a minute and press Refresh again.

**The bar with Shuffle and Edit query is missing above my saved search.**
It shows only when the dynamic collection is opened from the Collections page.

## Favorites

**There is no search on my Favorites page.**
Run RuleDesk → Favorites → **Full resync** once.

**I type a word and the page does not change.**
While the suggestions list is open, the grid keeps the last result. Pick a suggestion, press Enter or a space, or click elsewhere.

**`rating:safe` does nothing in the favorites search.**
The local list holds tags and ids only. Such metatags work in the search on Posts.

**A favorite added on another device is missing.**
Run **Sync favorites**. For tags changed on the site, run **Full resync**.

## Post page and video

**A GIF does not move.**
Turn on "Play GIFs on the post page" in RuleDesk → Post page.

**I do not want the zoom viewer on click.**
Turn off "Zoom the picture on click" in RuleDesk → Post page.

**The preview does not play when I point at a video.**
"Video preview on hover" is off by default; turn it on in RuleDesk → Video. On Favorites and Comments the script recognises videos by the `video` tag, so untagged videos get no preview or play sign there.

## Downloads

**There are no download buttons.**
Bulk downloads need your own API key in RuleDesk → Downloads. See [[Favorites and Downloads]].

**The browser asked for a permission when I started a download.**
Tampermonkey asks once for access to browser downloads. Without it files cannot be saved.

**Can I save files somewhere other than the download folder?**
No. Change the browser's download folder instead.

**The browser's download icon blinks for every file.**
That is the browser reporting each saved file; the script cannot turn it off.

## Settings and data

**My blacklist changed back.**
The script keeps the blacklist in the site's cookie in this browser. The list in your account settings on the site is separate and may replace it after you log in again.

**The page looks like the plain site.**
Site default and Site dark do not restyle the site. Pick Light, Dark or Custom in RuleDesk → Appearance.

**I switched a feature and the page reloaded.**
Style-only features apply at once; features that add controls need a reload.

**How do I move everything to another browser?**
Export and Import in RuleDesk → Data. See [[Data and Privacy]].

## Reporting a bug

Use [Issues on GitHub](https://github.com/KazeKaze93/RuleDesk/issues/new/choose) only. The form asks for the script version, browser, script manager, theme, page and steps. Do not include your API key or account id. Issues are public: crop screenshots to the part that is wrong.
