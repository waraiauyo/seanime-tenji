# iPad and Apple TV build

How to build this fork and install it on an iPad or an Apple TV. What the fork is and what it
changes compared to [Seanime Tenji](https://github.com/5rahim/seanime-tenji) is in the
[main README](../README.md).

## Build and install

You need a Mac with Xcode and a paid Apple developer account. Connect the iPad to the Mac, then:

```bash
./ipad/build.sh
```

It installs the dependencies, applies `patches/`, generates the iOS project, builds in Release and
installs the app on the first paired iPad, then launches it.

The script signs the app with the team set in `TEAM_ID`, which defaults to the fork owner's team.
With another account, pass yours. The bundle identifier is derived from it:

```bash
TEAM_ID=<your Apple team ID> ./ipad/build.sh
```

| Variable          | Effect                                                                      |
|-------------------|-----------------------------------------------------------------------------|
| `SKIP_DEPS=1`     | Reuses the existing `node_modules` instead of running `npm ci`.             |
| `SKIP_PREBUILD=1` | Reuses the existing `ios/` project. Enough for JavaScript-only changes.     |
| `NO_INSTALL=1`    | Builds without installing.                                                  |
| `DEVICE=<udid>`   | Installs on that device instead of the first paired iPad.                   |
| `BUNDLE_ID=<id>`  | Overrides the bundle identifier (`app.seanime.tenji.<TEAM_ID>` otherwise).  |

For JavaScript-only changes, reuse the dependencies and the iOS project to build faster:

```bash
SKIP_DEPS=1 SKIP_PREBUILD=1 ./ipad/build.sh
```

The app stays valid until the signing certificate expires (one year with a paid account).

Decline the in-app quick updates (OTA): they replace the app's code with the upstream version and
undo the fork's changes.

## Apple TV

There is no script for the Apple TV yet. Its project is generated from the same app with
`EXPO_TV=1`, and it replaces `ios/`, so the iPad project is moved aside first and put back at the
end. Run these steps after an iPad build, which installs the dependencies and applies `patches/`.

1. Keep the iPad project aside:

   ```bash
   mv ios ../ios-ipad
   ```

2. Generate the tvOS project. Use a bundle identifier registered to your team. On the fork owner's
   Apple TV it is `app.seanime.tenji`, so a new build replaces the installed app and keeps its data.

   ```bash
   LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 EXPO_TV=1 CI=1 \
     EXPO_IOS_BUNDLE_ID=<bundle id> EXPO_APPLE_TEAM_ID=<team ID> \
     npx expo prebuild --platform ios --clean
   ```

3. Build in Release. This takes several minutes.

   ```bash
   xcodebuild -quiet \
     -workspace ios/SeanimeTenji.xcworkspace -scheme SeanimeTenji -configuration Release \
     -destination 'generic/platform=tvOS' -derivedDataPath ios/build/dd \
     -allowProvisioningUpdates CODE_SIGN_STYLE=Automatic DEVELOPMENT_TEAM=<team ID> \
     build
   ```

4. Install and launch it. `xcrun devicectl list devices` gives the Apple TV's identifier; it must
   be paired with the Mac.

   ```bash
   APP="$(ls -d ios/build/dd/Build/Products/Release-appletvos/*.app)"
   xcrun devicectl device install app --device <Apple TV identifier> "$APP"
   xcrun devicectl device process launch --device <Apple TV identifier> --terminate-existing <bundle id>
   ```

5. Put the iPad project back:

   ```bash
   rm -rf ios && mv ../ios-ipad ios
   ```

## Updating to a new Tenji version

```bash
git fetch upstream
git rebase upstream/main
./ipad/build.sh
```

Before rebasing, check whether upstream now ships one of the fork's changes, and drop that commit
if it does. The open upstream pull request
[5rahim/seanime-tenji#44](https://github.com/5rahim/seanime-tenji/pull/44) is one of them.

If a new release changes dependencies, regenerate the lockfile against its release date
(`npm install --before=<date>`) before building.
