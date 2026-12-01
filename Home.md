# RuleDesk

RuleDesk is a userscript for `rule34.xxx`. It adds a feed of the artists, characters and copyrights you follow, collections, search inside your own favorites, a search panel with controls instead of typed syntax, a reworked post page, a download manager, statistics and themes, and it tidies the site's other pages. It runs in your browser on the site's pages, keeps all its data on your computer and has no server or account.

It is for people who browse the site regularly and want to follow artists, keep posts in collections or search their favorites, which the site itself cannot do.

![The Favorites page with the script's column of filters](https://raw.githubusercontent.com/KazeKaze93/RuleDesk/main/docs/img/favorites.jpg)

*Screenshots are taken on a local test page with grey boxes in place of pictures.*

## Supported setups

The script is made and checked on one setup: desktop Chrome with Tampermonkey, using Tampermonkey's "UserScripts API Dynamic" mode. Violentmonkey and other script managers, Firefox and other browsers, phones and tablets have not been tried. It may work there; if it does not, a bug report naming the browser and the manager is welcome.

## Pages

- [[Installation]]: install, the required Tampermonkey settings, updates
- [[Browsing]]: the header, the search panel, the grid and the post page
- [[Feed and Collections]]: Follow, Feed, Following and the two kinds of collections
- [[Favorites and Downloads]]: searching your favorites and saving files in bulk
- [[Settings and Themes]]: the settings page, themes, Statistics and the site's other pages
- [[Data and Privacy]]: where data lives, what is requested from the site, backup and restore
- [[FAQ]]: common questions and troubleshooting

## Links

- Releases: https://github.com/KazeKaze93/RuleDesk/releases
- Discussions: https://github.com/KazeKaze93/RuleDesk/discussions
- Bug reports: https://github.com/KazeKaze93/RuleDesk/issues/new/choose
- Changelog: https://github.com/KazeKaze93/RuleDesk/blob/main/CHANGELOG.md
- Full feature reference: https://github.com/KazeKaze93/RuleDesk/blob/main/docs/features.md

## For developers

RuleDesk is one userscript file, `dist/ruledesk-web.user.js`, built from TypeScript with Vite and `vite-plugin-monkey`; its own interface is Preact. Main commands: `npm install`, `npm run dev`, `npm run build`, `npm run typecheck`, `npm test`. Changes reach `main` only through pull requests.

- Development and release steps: https://github.com/KazeKaze93/RuleDesk/blob/main/docs/development.md
- Architecture: https://github.com/KazeKaze93/RuleDesk/blob/main/docs/architecture.md
- Rules for talking to the site and its limits: https://github.com/KazeKaze93/RuleDesk/blob/main/docs/site.md
- Backup file format: https://github.com/KazeKaze93/RuleDesk/blob/main/docs/data-format.md
