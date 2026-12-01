# Installation

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. In Chrome, Edge or another Chromium browser: right-click the Tampermonkey icon, choose **Manage extension** and turn on **Allow User Scripts**. On browsers older than Chrome 138, turn on Developer mode at `chrome://extensions` instead. Without this, Tampermonkey runs no scripts at all.
3. Open the script's page on Sleazy Fork, press the install button and confirm the installation in Tampermonkey: https://sleazyfork.org/scripts/606528-ruledesk-web
4. In Tampermonkey open **Dashboard → Settings → Security → Content Script API** and choose **UserScripts API Dynamic**. Without it, the site's original look flashes on every page load and pages open slower.

When you start your first bulk download, Tampermonkey asks once for access to browser downloads. Allow it, or files cannot be saved.

## Where it is tested

Desktop Chrome (version 158 on Windows) with Tampermonkey in the UserScripts API Dynamic mode is the only setup the script is made and checked on. Other script managers, other browsers and mobile devices have not been tried.

## Updates

Updates come through the script manager from Sleazy Fork. Tampermonkey checks on its own schedule, once a day by default; the interval is under "Userscript Update" in Tampermonkey's settings.

- To check now: Tampermonkey icon → **Utilities** → **Check for userscript updates**
- After an update, reload the site's page: an open page keeps running the old version
- Right after a release, Sleazy Fork may take a few minutes to pick up the new version

A copy installed from the GitHub repository before the script was on Sleazy Fork keeps updating from the repository. Sleazy Fork is the recommended source: install from it over the old copy, and your collections, follows and settings stay.

## Which version do I have?

Open RuleDesk (the gear in the header). The line under the name at the top left reads "Settings · " followed by the version. The Tampermonkey dashboard shows it too.

## Getting the plain site back

Without uninstalling: in RuleDesk → Appearance → Site theme choose **Site default**, and turn off **Enable page tweaks** at the top of the settings.
