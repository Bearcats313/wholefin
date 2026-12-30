# Wholphin, custom build

An **unofficial, modified build** of [Wholphin](https://github.com/damontecres/Wholphin), the Jellyfin client for Android TV. It is not made, endorsed or supported by the Wholphin project. Please don't report problems with this build to them.

What is different:

- **Channel groups open the TV guide directly.** With the [Live-TV Control Center](https://github.com/iEnki/jellyfin-plugin-livetv-control-center) plugin, picking a group skips the extra two-tile screen.
- **Separate app.** It installs beside the official app as "Wholphin Custom", with a green banner, and updates from this repository.

This repository holds only the changes ([`patches/`](patches)) and the [workflow](.github/workflows/build.yml) that applies them to each official release. The license is [GPL-2.0](LICENSE), the same as Wholphin.

## Routine

1. Every Monday, GitHub checks for a new official release. If there is one, it builds it and publishes a **pre-release** under [Releases](../../releases). TVs don't see pre-releases.
2. Install the pre-release on one TV and go through the checklist below.
3. If it's good, open the release, click the pencil (Edit), untick **Set as a pre-release**, tick **Set as the latest release**, and click **Update release**. The other TVs then offer the update.
4. If the build failed, there is an open [issue](../../issues) instead, and nothing was published. Usually a patch needs refreshing: give the issue to Claude Code.

To build right away, go to **Actions > Build > Run workflow**. Leave the tag blank for the latest official release.

Don't use "Re-run jobs" on a build that already published. Start a new run instead, because each version needs a new number.

### Checklist

- [ ] Installs beside the official Wholphin and signs in
- [ ] Plugin folder appears in the side menu
- [ ] Picking a group opens the filtered guide directly
- [ ] Back returns to the group list
- [ ] Switching groups shows the right channels
- [ ] "All channels" restores the full guide
- [ ] A live channel, a movie and an episode all play with sound
- [ ] MPV playback works
- [ ] Settings > Update URL points to this repository

## If the builds stop

GitHub turns off scheduled workflows in public repositories after 60 days without repository activity. Publishing a release may not count as activity, but a commit does. You may not get a notice, so glance at the Actions tab if things have been quiet.

To turn it back on, go to **Actions > Build** and click **Enable workflow**. Manual runs work again after that too.

The `EXTENSIONS_PASSWORD` token can also expire. The build then fails and opens an issue. Create a new token and update the secret.

## First-time setup

### 1. Create the signing key, on your own computer

You need `keytool`, which comes with Java (for example [Temurin 21](https://adoptium.net/)). In a folder outside of any repository:

```bash
keytool -genkeypair -v -keystore wholphin-custom.jks -storetype PKCS12 -alias wholphin -keyalg RSA -keysize 4096 -validity 20000
```

It asks for a password, then a few name questions. The answers become part of the public signature, so you can leave them blank. This kind of keystore uses one password for everything.

**Back up `wholphin-custom.jks` and its password now**, for example in a password manager. If either is lost, no TV can update again: each one must uninstall the app and start over. Never commit the file or paste it into a chat.

Then turn it into text for GitHub. On macOS this copies it to the clipboard:

```bash
base64 -i wholphin-custom.jks | tr -d '\n' | pbcopy
```

On Windows (PowerShell):

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\wholphin-custom.jks")) | Set-Clipboard
```

On Linux, this prints it on one line to copy:

```bash
base64 -w0 wholphin-custom.jks
```

### 2. Create the token for the playback extensions

On GitHub: your picture > **Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token (classic)**. Tick only **read:packages**.

### 3. Add the secrets

In this repository: **Settings > Secrets and variables > Actions > New repository secret**.

| Name | Value |
|---|---|
| `SIGNING_KEY` | The text from step 1 |
| `KEY_ALIAS` | `wholphin` |
| `KEY_PASSWORD` | The keystore password |
| `KEY_STORE_PASSWORD` | The keystore password again |
| `EXTENSIONS_USERNAME` | Your GitHub username |
| `EXTENSIONS_PASSWORD` | The token from step 2 |

## Things to leave alone

- **The workflow's file name.** Build numbers restart if it changes, and TVs would stop seeing updates.
- **The release title and APK names.** The updater depends on their exact form.
- **The app's `app_name` text.** Jellyfin receives it as the client name, and the plugin only works with clients named `Wholphin`.
- **Tags starting with `v` or `p`.** Wholphin works out its version from those, so releases here use `custom-`.
