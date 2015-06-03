# Differences between Iridium and Chromium

This page describes the changes we did in Iridium compared to the Chromium base version. Please note that this list might not be exhaustive, so always check the Git repository at https://git.iridiumbrowser.de/cgit.cgi/iridium-browser/ for the latest changes.

## Security improvements
* Increase RSA keysize to 2048 bits for self-signed certificates (used by WebRTC).
* Generate a new WebRTC identity for each connection instead of reusing identities for 30 days.
* Generate a new ECDHE keypair for each WebRTC connection instead of reusing them for multiple connections.
* Disable using system-provided plugins (i.e. Java, Flash, etc.).

## Privacy enhancements
* Disable "Use a web service to help resolve navigation errors".
* Disable autocomplete through prediction service when typing in Omnibox.
* Always send "Do-Not-Track" header.
* Network/DNS prediction is disabled by default
* Block third-party cookies by default.
* Autoupdate is disabled
* Link auditing (`<a ping="...">`) is disabled by default.
* Disable translation service.
* Disable Google promotion fetching.
* Fetch safebrowsing list from `iridiumbrowser.de` where it will be updated regularly.
* Fetch plugins list from `iridiumbrowser.de` where it will be updated regularly.
* GCM status check is hard-disabled
* Site data (cookies, local storage, etc.) is only kept until exit, by default.
* Passwords are not stored by default
* Input form autofill is disabled by default
* For IPv6 probes, use a DNS root server instead of Google

## Networking changes
* Network/DNS prediction is disabled by default to save on network traffic
* Link auditing (`<a ping="...">`) is disabled by default to save on network traffic.

## Disabled features
* Disable automatic fillout of forms.
* Don't store passwords by default.
* Disable cloud printing.
* Disable background mode.
* Disable EV certificates, so they are shown just like "normal" certificates.

## Other changes
* Change default search engine to Qwant and add DuckDuckGo as selection.
* Add certificate pinning for `iridiumbrowser.de`.
* Let user confirm downloading translation dictionaries from Google.
* Always prompt for download directory.
* Don't ask to send settings to Google by default on profile reset.
* Don't warn about missing API keys (services are not used anyway).
