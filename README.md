<p align="center">
<a href="https://seanime.app/">
<img src="src/assets/images/logo_2.png" alt="Seanime logo" width="70px"/>
</a>
</p>

<h1 align="center"><b>Seanime Tenji, iPad and Apple TV fork</b></h1>

<p align="center">
  <a href="https://github.com/5rahim/seanime-tenji">Upstream project</a> |
  <a href="ipad/README.md">Build and install</a> |
  <a href="https://seanime.app/docs">Seanime documentation</a>
</p>

This is a personal fork of [Seanime Tenji](https://github.com/5rahim/seanime-tenji), the mobile and TV
client for a [Seanime](https://seanime.app/) media server. It is built from source and installed on an
iPad and an Apple TV with Xcode and an Apple developer account, so it can carry fixes and features
that the official Tenji release does not have yet.

It is not a replacement for Tenji and has no App Store or TestFlight build. To use Tenji normally,
install the [official release](https://github.com/5rahim/seanime-tenji/releases).

## Why this fork exists

- **iPad issues.** The official build leaves the status bar over the video on iPadOS
  ([5rahim/seanime-tenji#49](https://github.com/5rahim/seanime-tenji/issues/49), still open).
- **Apple TV issue.** The official build darkens the whole picture while a subtitle is on screen.
  There is no upstream issue for it yet.
- **Fixes that are not released yet**, such as an open upstream pull request.
- **Personal features:** a French interface, and choosing multi-sub releases when a torrent is
  picked automatically.

Each change is a separate commit on top of an upstream release (currently v0.4.0), so the fork can
follow new Tenji versions. A change is dropped once upstream ships the same thing.

## What changes compared to upstream

### iPad and iOS display

- **No status bar over the video.** The status bar is hidden in the player, and in the manga reader
  while its controls are hidden. iPadOS ignored the API the app relied on
  ([#49](https://github.com/5rahim/seanime-tenji/issues/49)).
- **Readable status bar text.** On screens that set no style, the status bar text switches between
  light and dark depending on the content behind it again. This is a patch to react-native-screens,
  in [`patches/`](patches).
- **Liquid Glass bars.** On iOS 26 and later, the main tab bar and the anime and manga view
  switchers use the system Liquid Glass material, with brighter unselected icons. Other platforms
  keep the solid bar.

### Apple TV

- **Subtitles no longer darken the video.** While a subtitle was on screen, mpv merged it into each
  video frame by re-rendering the frame as RGB, and tvOS showed those frames darker than the
  decoder's own, so the picture dimmed until the subtitle went away. Merging subtitles into the
  frames exists for Picture in Picture and rotation, which tvOS does not have. On tvOS, mpv now
  draws subtitles on a layer above the video, as it already did in the simulator. iPhone and iPad
  keep merging them. The change is in
  [`MPVLayerRenderer.swift`](modules/expo-mpv-player/ios/MPVLayerRenderer.swift).

### Torrent streaming

- **Typed searches are kept.** A release name typed in smart search is no longer replaced by the
  show's title. This comes from the open upstream pull request
  [5rahim/seanime-tenji#44](https://github.com/5rahim/seanime-tenji/pull/44).
- **Auto-Select Profile screen** (Profile → Streaming). It sets how the server treats multi-sub
  and multi-audio releases when it picks a torrent by itself: Never, Avoid, Neutral, Prefer or
  Only.
  - The profile is stored on the Seanime server, so it also applies to the server's other clients.
  - Prefer only breaks ties between otherwise equal torrents. To require multi-sub, use Only.
    Auto-select then fails when no multi-sub release is found.
  - The server ignores the preferred streaming resolution once a profile exists. The first save
    copies that resolution into the profile.

### Language

- **French interface** on phone, tablet and TV. The language follows the device and can be changed
  in Profile → Language, which reloads the app. Content from the server or AniList, such as titles
  and synopses, stays as the server sends it.
- To add text or another language, see [`src/lib/i18n/README.md`](src/lib/i18n/README.md).

### Build

- **One-command build** for a connected iPad: [`ipad/build.sh`](ipad/build.sh).
- **Pinned dependencies.** `package-lock.json` pins the versions Tenji v0.4.0 was released with.
  Newer Expo packages expect a newer React Native, and the app crashes at launch.

## Build and install

You need a Mac with Xcode, a paid Apple developer account and the iPad connected to the Mac. Then:

```bash
./ipad/build.sh
```

The script installs the dependencies, applies `patches/`, generates the iOS project, builds in
Release and installs the app on the first paired iPad. It signs with the fork owner's team: with
another account, set `TEAM_ID` to your Apple team ID. Faster rebuilds, other devices and updating
to a new Tenji version are covered in [`ipad/README.md`](ipad/README.md).

The Apple TV has no build script yet. Its manual steps are in
[`ipad/README.md`](ipad/README.md#apple-tv).

> [!WARNING]
> Decline the in-app quick updates (OTA). They replace the app's code with the upstream version and
> undo the changes above until the app is rebuilt.

## About Seanime Tenji

Seanime Tenji is a mobile and TV **client app** for a Seanime media server, with a **built-in
player** and **offline support** for streaming anime and reading manga. All of it is the work of the
upstream project, by [5rahim](https://github.com/5rahim):

- Android, Android TV, iOS and tvOS apps
- A built-in player powered by libmpv
- Playback from the server's local files, torrents, debrid services and online streaming
- A manga reader, with chapter downloads on iOS and Android
- Episode and chapter downloads to the device, and an offline mode to use them
- Opening media in external players such as VLC, MX Player or Outplayer

Development setup is described in the [Contributing Guide](CONTRIBUTING.md). Support the upstream
project by [sponsoring its author](https://github.com/sponsors/5rahim).

> [!IMPORTANT]
> Seanime Tenji does not provide, host, or distribute any media content. Users are responsible for
> obtaining media through legal means and complying with their local laws.

## License

Like Seanime Tenji, this fork is licensed under the [GNU GPL v3](LICENSE). For copyright-related
requests about Seanime Tenji, contact its maintainer through
[the Seanime website](https://seanime.app/docs/policies).
