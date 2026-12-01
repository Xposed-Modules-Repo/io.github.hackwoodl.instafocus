# InstaFocus

**English** | [简体中文](https://github.com/HackwoodL/insta-focus/blob/main/README_ZH.md)

An LSPosed / Xposed self-discipline module for Instagram (`com.instagram.android`). Blocks passive scrolling across the Home feed, Reels tab, and Explore recommendation grid while keeping the Explore search bar, Search results, Direct Messages, Profile, Notifications, and single posts or Reels usable.

- Source Code: https://github.com/HackwoodL/insta-focus

<p align="center">
  <img src="https://raw.githubusercontent.com/HackwoodL/insta-focus/main/docs/screenshots/shield-explore-en.png" width="240" alt="Daylight paper-white Explore shield keeping the search bar usable" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/HackwoodL/insta-focus/main/docs/screenshots/shield-dark-en.png" width="240" alt="AMOLED pure-black Home shield in cooldown lock" />
</p>

## Features

- **Three Passive Feeds Shielded**: Locally hides the Home feed, Reels tab stream, and the Explore waterfall grid below the search bar. The Explore search bar and search results stay fully usable, with rotating search prompts cleaned by default.
- **Focus-Gated Audio Mute**: Silences auto-playing audio on shielded feeds to stop background sound leaks, and restores normal playback and audio immediately when opening DMs, Search results, Profile, or single posts and Reels.
- **Adaptive Light / Dark Shield**: Follows Instagram light paper-white and dark AMOLED black themes automatically, or locks to pure black all day in Rules.
- **Timed Breaks / Permanent Block**: Default 15 min break (5 / 10 / 15 min or custom up to 30 min) followed by a 2h mandatory cooldown with one-tap early lock, or enable Permanent Block Mode to remove break access completely.
- **Optional Limits & Cleanup**: Daily quota cap, scheduled curfew, and optional toggles to hide the bottom Reels tab, bottom `+` Create button, and Home Stories tray (all off by default).
- **Zero-Restart Sync**: Material 3 interface with EN/ZH switching and instant live hot-sync over local Binder IPC.

## Usage

1. Install this module and enable it in LSPosed Manager with scope set to **Instagram** (`com.instagram.android`) only.
2. Force-stop and relaunch Instagram.

## Notes & License

- Supports Android 8.1 to 17 and LSPosed v1.9 to v2.x; verified on Instagram `457.0.0.55.73`.
- Unofficial third-party open-source project (GPL-3.0) unaffiliated with Instagram or Meta. Local UI shield and audio mute only, zero network access or telemetry, for personal digital wellbeing.
