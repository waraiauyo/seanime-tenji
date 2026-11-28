# iPad build

How to build this fork and install it on an iPad. What the fork is and what it changes compared to
[Seanime Tenji](https://github.com/5rahim/seanime-tenji) is in the [main README](../README.md).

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
