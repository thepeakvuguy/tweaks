# 26Home Missing Icons repo

APT repository for **26Home Online Icon Fetcher** (`com.ios26iconpack.26homefetcher`), an add-on tweak for 26Home 1.1.7.
It fetches App Store artwork for installed apps that have no icon in the 26Home
SolidGlass pack and saves Light, Dark, ClearLight and ClearDark icons in the
stock pack style.

Repo URL: <https://thepeakvuguy.github.io/tweaks/>

## Add the repo

- **Sileo:** <sileo://source/https://thepeakvuguy.github.io/tweaks/>
- **Zebra:** <zbra://sources/add/https://thepeakvuguy.github.io/tweaks/>
- **Cydia:** <cydia://url/https://cydia.saurik.com/api/share#?source=https://thepeakvuguy.github.io/tweaks/>

Or open <https://thepeakvuguy.github.io/tweaks/> in Safari and tap the Sileo, Zebra or Cydia button.

## Install

1. Install 26Home 1.1.7 first.
2. Add this repo in Sileo, Zebra or Cydia.
3. Install **26Home Online Icon Fetcher** (version 1.1.3).
4. Open Settings -> 26Home Icons -> Fetch Missing Icons (Online) -> Fetch -> Respring Now.

Requires iOS 15 or newer. Rootless (`iphoneos-arm64`) and rootful (`iphoneos-arm`) packages are both in `debs/`.

## Files

- `Packages`, `Packages.gz`, `Packages.bz2`, `Release` - APT repository index
- `debs/` - the `.deb` packages
- `sileo-depiction.json`, `depiction.html` - package info and changelog shown by Sileo, Zebra and Cydia
- `CydiaIcon.png`, `header.png`, `icons/` - repo and package images
- `index.html` - the same guide as the main site, with Add repo buttons

## Changelog

**1.1.3** (22 Dec 2026)

- New download home: the 26Home repo on GitHub, thepeakvuguy.github.io/tweaks. Add the repo in Sileo, Zebra or Cydia with the buttons on the guide page.
- Sileo, Zebra and Cydia package pages now show full package info, how to use it and the full changelog (1.0.0 to 1.1.3).
- Same icon renderer as 1.1.2. This is a version bump so the package managers see the new build.

**1.1.2** (22 Dec 2026)

- New Clear and Tinted renderer for full-art and text-logo icons.
- 1.1.1.1: clean white 1^4 numerals on the glass tile, like the stock Instagram icon.
- Dig2China and Dig2China Free: grey etched artwork with the miner helmet, goggles, face, shirt and outlines, like the stock pack busy icons.
- Busy full-art icons: whole-art luminance as white alpha, like stock Minecraft / Pokemon GO / Maps.
- Clean logos on a simple background keep the 1.1.1 mask: Three+, DuckDuckGo, YouTube, Discord, Chrome, Gmail and others do not change.
- Better background detect: dominant border colour first, then an outlier-weighted vertical gradient fit.
- Upgrade from 1.1.1: tap Fetch again. It refreshes the Clear files that 1.1.1 wrote and does not touch stock pack icons or Light/Dark files.

**1.1.1** (22 Dec 2026)

- Writes all four main SolidGlass folders: Light and Dark (264x264), ClearLight and ClearDark (250x250), each named after the app bundle ID, for example com.example.app-large.png.
- New pack-style renderer: squircle shape, Light glass rim, Dark glass tile with the app glyph, Clear glass tile with a white glyph.
- Clears the 26Home icon caches and posts clearCache, PurgeCaches and UpdateIconStyle.
- Upgrade from 1.1.0: old 256x256 Light/Dark sets are replaced. Partial sets only fill the missing files.
- DarkNS and DefaultNS are not filled. Stock DarkNS icons stay untouched.

**1.1.0** (21 Dec 2026)

- New standalone PreferenceBundle page 26Home Icons. No MobileSubstrate dylib and no hooks.
- Fixes the Settings crash from 1.0.4 and 1.0.5. The postinst removes the old dylib and filter plist.
- Fetch button, result alert and Respring Now button.

**1.0.4 - 1.0.5** (21 Dec 2026)

- Hooked 1.0.x builds. 1.0.4 put the phone in Safe Mode and 1.0.5 crashed the Settings app on iOS 15.8.4.
- Do not use these versions. Install 1.1.2 and remove 1.0.5 first if Settings still crashes.

**1.0.2 - 1.0.3** (21 Dec 2026)

- Early 1.0.x builds. Superseded by 1.1.2.

**1.0.1** (21 Dec 2026)

- Fixed the "unsupported PAX tar header type 'x'" install error on old dpkg (iOS 15). Debs use GNU tar format with no PAX headers.

**1.0.0** (21 Dec 2026)

- First package. Fetched missing icons from the App Store (256x256 Light and Dark only).

## Links

Guide, downloads and support: <https://26home-icons-23lacw.freebuff.site/>
