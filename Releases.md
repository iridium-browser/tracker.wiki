# Iridium Browser releases

This is a list of all our public releases. Newest release is found at the top.

## future release

- Dictionary download from cache.iridiumbrowser.de host [#2](https://github.com/iridium-browser/iridium-browser/issues/2)
- Remove request to android.clients.google.com and mtalk.google.com [#19](https://github.com/iridium-browser/iridium-browser/issues/19)

## 51.0 (beta)

- Chromium 51.0.2704.22
- inherited: NPAPI support is removed

## 50.0

- Chromium 50.0.2661.86

## 49.0

- Chromium 49.0.2623.75

## 48.2

- Chromium 48.0.2564.116

## 48.1

- Chromium 48.0.2564.109

## 48.0

- Chromium 48.0.2564.48
- not released because of a crash in the URL processor for `trk:`

## 47.0 (current release)

- Chromium 47.0.2526.106

## 46.0

- Chromium 46.0.2490.80
- Remove request to translate.googleapis.com when settings are opened [#18](https://github.com/iridium-browser/iridium-browser/issues/18)
- Delete the "Sign in to Iridium..." menu entry [#23](https://github.com/iridium-browser/iridium-browser/issues/23)

### 46.0~rc1

- Chromium 46.0.2490.71

### 45.0~rc1

- Chromium 45.0.2454.93

## 44.1

- Chromium 44.0.2403.157
- Disable avatar menu [#41](https://github.com/iridium-browser/iridium-browser/issues/41)
- Re-enable the dropdown showing for form text fields when typing or Down key is pressed

## 44.0

- Disable cookies for safebrowsing background requests [#37](https://github.com/iridium-browser/iridium-browser/issues/37)
- Disable battery status API [#40](https://github.com/iridium-browser/iridium-browser/issues/40)

#### 44.0~rc1

- Based on Chromium 44.0.2403.125

## 43.8

- Remove non-working solution for [#10](https://github.com/iridium-browser/iridium-browser/issues/10), SB lists are now directly fetched from Google again

#### 43.8~rc1

- Based on Chromium 43.0.2357.132

#### 43.7~rc2

- Disable auto-import of settings from other browsers [#7](https://github.com/iridium-browser/iridium-browser-ubuntu/issues/7)
- Use cached safebrowsing lists [#10](https://github.com/iridium-browser/iridium-browser/issues/10)
- Add trk:220 marker for translation service [#18](https://github.com/iridium-browser/iridium-browser/issues/18)
- Always show component extensions in `chrome://extensions` [#28](https://github.com/iridium-browser/iridium-browser/issues/28)
- Autofill triggered trk:158 [#30](https://github.com/iridium-browser/iridium-browser/issues/30)
- Change setting for notifications about new network printers to be off by default [#31](https://github.com/iridium-browser/iridium-browser/issues/31)
- Show about:blank instead of search page in new tabs [#32](https://github.com/iridium-browser/iridium-browser/issues/32)
- Avoid invoking Google promotion fetching [#33](https://github.com/iridium-browser/iridium-browser/issues/33) instead of search page
- Disable reporting of safebrowsing incidents and safebrowsing override actions

#### 43.6~rc1

- Based on Chromium 43.0.2357.130
- Omnibar with Qwant backend will only search the "Web" space (rather than "Web, Images and News") [#15](https://github.com/iridium-browser/iridium-browser/issues/15)
- Disable Google Now extension
- Additional code paths of Hotword, New Tab Page Promo, and Network Prediction have been disabled
- Flag more GCM addresses for now [#19](https://github.com/iridium-browser/iridium-browser/issues/19)

## 43.5

- Avoid even building the HotWording C code and browser extension

## 43.4

- Based on Chromium 43.0.2357.125
- Replace Javascript alert box on trk: URL access by a yellow notification bar [#11](https://github.com/iridium-browser/iridium-browser/issues/11)

## 43.3

- Resolve crash in UpdateCheckerImpl::OnRequestSenderComplete (was introduced in 43.2)

## 43.2

- Based on Chromium 43.0.2357.83
- Do not nag when Omnibar is set to use Google Search [#1](https://github.com/iridium-browser/iridium-browser/issues/1)
- When downloading dictionaries, replace trk:173 alert by confirm dialog [#2](https://github.com/iridium-browser/iridium-browser/issues/2)
- Open about:blank in new tabs [#4](https://github.com/iridium-browser/iridium-browser/issues/4)
- Use Iridium wording in "Add people" strings [#6](https://github.com/iridium-browser/iridium-browser/issues/6)
- Disable experiment status check [#8](https://github.com/iridium-browser/iridium-browser/issues/8)
- Disable update check [#9](https://github.com/iridium-browser/iridium-browser/issues/9)

## 43.1

- Based on Chromium 43.0.2357.83
- Installation of extensions (broken in 43.0) works again

## 43.0

- Not announced; except for source, not released
- Based on Chromium 43.0.2357.83
- Mouse events in Virtualbox work again [#5](https://github.com/iridium-browser/iridium-browser/issues/5)
- Accessing trk URLs will now show a Javascript alert box
- URLs to be retrieved are now printed to stderr

## 42.0

- Based on Chromium 42.0.2311.138
- [Qwant](https://www.qwant.com) is now the default search engine
- IPv6 is now probed with a DNS root server address

## 41.2

- IDS_SSL_* compile warnings resolved
- Mismatch of printf arguments with format specifier string resolved
- User-Agent updated to match Chromium base version

## 41.1

- Replace gstatic.com/.../plugins_2 by copy cached on safebrowsing.iridiumbrowser.de
- __FUNCSIG__ replacement for Windows
- MacOS branding and appstore sandboxing patches included

## 41.0

- Based on Chromium 41.0.2272.118

## 40.2

## 40.1

- Based on Chromium 40.0.2214.111

## 40.0

- Based on Chromium 40.0.2214.93

## 39.2

## 39.1

- Based on Chromium 39.0.2171.95

## 39.0

- Based on Chromium 39.0.2171.65

## 38.0

## 37.3

## 37.2

## 37.1

## 37.0

- Based on Chromium 37.0.2062.94

## 36.0

- Based on Chromium 36.0.1985.125
- Initial public release on 2014-09-22