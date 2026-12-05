---
title: "Statsig Internal Chrome extension: privacy policy"
---

# Statsig Internal Chrome extension: privacy policy

Last updated: 2026-12-04

Statsig Internal is a Chrome extension for Statsig and Amplitude employees, distributed privately to the Amplitude Google Workspace. Statsig builds and operates it. This policy describes what it handles.

## Where data goes

The extension talks to two Statsig services:

- www.statsig.me, Statsig's internal tools site, using your existing statsig.me sign-in.
- Statsig's feature flag service at featureassets.org, through the Statsig JavaScript SDK bundled in the extension, to learn which of the extension's features are turned on.

If featureassets.org cannot be reached, the SDK asks Cloudflare's public DNS resolver (cloudflare-dns.com) for the name of Statsig's backup domain and repeats the same request there; the DNS lookup contains only the name featureassets.org. The SDK may also report its own errors (error name, stack trace and SDK version; no user data) to statsigapi.net, Statsig's API.

The extension also downloads reward images from raw.githubusercontent.com, which receives no user data. When you send a dogfood report, www.statsig.me files it as an issue in Linear, Statsig's issue tracker; that is the only case where data you send leaves Statsig's own systems.

## What the extension handles, and why

| Data | Used for | Where it goes |
|---|---|---|
| Your statsig.me session cookie | Authenticating requests to www.statsig.me | Sent only to www.statsig.me by Chrome. The extension never reads, stores or forwards it |
| Your statsig.me email address | Fetching your own reward feed; shown in the popup; deciding which features are on for you | Read from www.statsig.me and sent to www.statsig.me to fetch your feed, and to Statsig's feature flag service (featureassets.org) as the user the flags are evaluated for. Cached for up to 10 minutes in session storage. While you are signed out, the popup asks www.statsig.me again each time it opens, and the extension asks once more when a www.statsig.me page finishes loading (it does not record that page's address), so a new sign-in shows at once |
| Statsig IDs or client SDK keys you look up with Lens | Showing what the ID refers to | Only a validated ID or client key is sent to www.statsig.me. Secret and console keys are refused and never sent or stored |
| Commands and company names you type in the Statsig bar | Running internal shortcuts and company search | Sent to www.statsig.me only when you press Enter on a matching command or tool, or pick a suggestion (including "Send to bunnylol anyway"); company search sends the name after 3 characters. Server and console keys are never sent, not even inside a command |
| Pull request numbers in statsig-io/statsig | Deploy status for Landed? | Sent to www.statsig.me when you click the chip, turn on auto-check, or ask to be told when a pull request lands (then every 2 minutes until it does). A first request answers fast; a second one for the same pull request fetches when each deploy group got it. Answers are cached for 2 minutes in session storage |
| Merge clicks on GitHub, status changes on Linear | Prompting an immediate check of your reward feed | Not sent anywhere; they only start a check of your own feed |
| Statsig SDK state on pages you inspect | Showing evaluations and events in SDK Inspector | Stays in the tab. Never stored or sent. Pages you inspect include sites you set to always inspect, which can be every site if you choose "Always inspect every site" (Chrome asks once for access to all sites); the inspector then reads the page's Statsig SDK from page start |
| The client SDK key of a page you inspect | Showing which Statsig customer owns it | Only while SDK Inspector shows that page: after you click Inspect, pick "Inspect the Statsig SDK on this page" from the right-click menu, or open a site you set to always inspect. Only the `client-` key (already public in the page) is sent to www.statsig.me; server and console keys are never sent. Answers are cached for 10 minutes in session storage |
| The address of your current tab, when you use the Customer Card | Working out which customer the page is about | Read and parsed in your browser. Only one token is sent to www.statsig.me per lookup: an Unthread conversation ID, a Statsig project ID taken from a console or intern address or picked from the customer's list of projects on the card, or an email domain you type (the email is reduced to its domain in your browser). The page address, title and text are never sent. Personal email domains, Statsig and Amplitude domains, and secret or console keys are refused locally |
| Customer Card results | Showing the Customer Card | Cached in session storage for 5 to 60 minutes. Your last 10 customers (ID and name) and a list of the requests the card made in the last 24 hours are also kept in session storage. Session storage is cleared when Chrome closes |
| Dogfood reports: screenshot, title, notes, page address, project ID, browser, window size, the site's origin and the extension version | Filing a bug report you review and send | Nothing is sent until you click Send. The visible tab is captured only on Statsig sites (console, including its latest and staging tiers, docs, statsig.com, statsig.me), and you can box, black out (burned into the pixels) or crop the screenshot first. You see the exact text and choose which parts go: screenshot, page address, project and environment (browser, window size and pixel ratio). Three facts always go with a report so it reaches the right team: the site's origin (for example https://console.statsig.com), the extension version, and whether the page was a console LoginAs session. The page address has token, code, key and similar values replaced with REDACTED and the part after # removed. Page text is never sent; the extension only checks the page for the LoginAs banner. A report whose text contains a server or console key is refused. On console pages in a LoginAs session (or where the extension cannot check), and on intern company pages, the screenshot starts unticked. On Send, one request goes to www.statsig.me, which files the issue in Linear with a "Reported by" line naming you and subscribes you to it |
| Dogfood drafts and sends | Letting you finish a report and find what you filed | The draft and its screenshot stay in session storage, which Chrome clears when it closes; they are discarded on Send, on Discard, or once they are 2 hours old. Only your last team pick is kept in local storage. Your last 5 filed issues (issue ID, title and Linear link) and a list of the last 24 hours of sends, described by size and parts and never their text, are also kept in session storage |
| Pinned services in Landed? | Showing the services you care about under every deploy stage | Up to 20 service names you pin. Kept in Chrome's synced extension storage (chrome.storage.sync), so they follow your Chrome profile; if Chrome sync is on, Google syncs them between your devices as it does for other extension settings. Never sent to www.statsig.me or anywhere else by the extension. Unpin to remove one |
| Settings, recent lookups, opted-in sites (or every site), overrides, deploy watches, rewards waiting to be shown | Remembering your choices | Your browser's local extension storage only. Overrides are deleted after 60 minutes, watches after 48 hours, and a reward once a page has shown it. Which tab is showing a reward is kept in session storage |
| Remote feature flags | Letting Statsig turn a feature off for everyone without a release | About every 5 minutes, and when you open the popup or side panel if the last answer is over a minute old, the bundled Statsig JavaScript SDK reads one dynamic config from Statsig's feature flag service (featureassets.org). The request identifies you by your statsig.me email when you are signed in, otherwise by a random ID the extension creates once and keeps in local storage. It also carries the SDK's version and random per-session IDs the SDK keeps only in memory. The SDK's event logging and its own storage are turned off, so it records no exposures or events. The answer (feature names and on/off) is kept in local storage; the anonymous ID stays until you remove the extension |
| Which www.statsig.me routes are deployed | Hiding a feature until the statsig.me routes it needs exist | At startup, about once a day, and when you sign in, the extension requests each route a feature needs (for example /api/ext/dogfood_report) with your sign-in and no query or body, and notes only whether the route exists. Nothing is requested while you are signed out. The answer (route names and which features to show) is kept in local storage |

## Limited Use

The use of information received from Google APIs and from your browser by this extension adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## What it does not do

- No analytics, advertising or tracking. The Statsig SDK used for feature flags has event logging turned off; the only reports it sends are its own errors, with no user data.
- No data is sold, shared with third parties, or used for anything other than the features above. The only service outside Statsig that receives data from you is Linear, and only for dogfood reports you choose to send.
- No remote code. All code ships in the extension package.

## Your controls

- Remove the extension in chrome://extensions to delete everything it stored.
- Clear recent lookups and recent customers with the Clear buttons.
- Unpin services on the Landed? card.
- Remove sites, including "Every site (http and https)", from SDK Inspector in its Sites tab, or use "Turn off inspecting every site"; Chrome then takes the access back.
- Untick any part of a dogfood report, or use Copy as Markdown instead of Send.

## Contact

Questions or requests: open an issue at https://github.com/statsig-io/statsig-chrome-extension-privacy/issues.
