# Personal Intel Mac builds from upstream releases

Keep `master` as a mirror of `herdrdev/herdr-app`. Keep `personal` as a
linear series of your own commits, including the Intel workflow. For each
release you want to build, start a separate `build/v<version>` branch at
the upstream tag and replay those commits in order.

## Local setup

The `personal-base` branch marks `1180a5c`, the parent of the first
personal commit. In a fresh clone, recreate the marker once.

```sh
git branch personal-base 1180a5c
```

Keep this marker fixed while adding changes to `personal`. Check the
patch series with `git log --reverse --oneline personal-base..personal`.
Avoid merging `master` into `personal` so the range stays limited to your
own changes. Run `./scripts/sync-fork` from `personal` when you want to
refresh the mirror.

The [personal macOS workflow](.github/workflows/personal-macos-intel.yml)
runs on demand. Keep its commit on `personal` so each release branch
inherits it. GitHub requires the workflow on the fork's default branch
to show **Run workflow**. After publishing the workflow on `personal`,
set the fork's default branch to `personal` under **Settings → General →
Default branch**. Continue using `master` as the upstream mirror.

[GitHub's manual workflow requirements](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

## Build a release

Commit the changes you want to ship on `personal` first. The replay uses
commits, so local edits such as the current tab-pinning work need a commit
before they can go into a build.

From the main checkout, run the release helper with the upstream tag.

```sh
./scripts/build-from-tag v0.1.18
```

The helper fetches the exact tag from upstream into
`refs/tags/upstream/v0.1.18`, creates `build/v0.1.18` in the sibling
worktree `../herdr-app-v0.1.18`, and cherry-picks
`personal-base..personal` there. Your development checkout stays in
place. The push is a separate step after review.

If a cherry-pick stops, open the release worktree and run `git status`
to see the conflicted files. Resolve them there, stage the resolutions,
and run `git cherry-pick --continue`. Use `git cherry-pick --abort` in
that worktree to abandon the replay.

The two existing personal commits replayed cleanly on `v0.1.18`. A trial
replay of the tab-pinning edits hit one conflict in `defaults/AGENTS.md`
because a paragraph next to the new pin instructions was added after the
tag. Keep the release's text and add the pin instructions.

Check the upstream tag's `.github/workflows/release.yml` for its Rust and
Zig versions. For `v0.1.18`, Rust `1.95.0` and Zig `0.16.0` already
match the Intel workflow. Adapt the versions on the release branch if
an older tag needs different tooling.

Review the replay and push the release branch.

```sh
git -C ../herdr-app-v0.1.18 log --reverse --oneline upstream/v0.1.18..HEAD
git push --no-follow-tags -u origin build/v0.1.18
```

In the fork's **Actions** tab, open **Personal macOS build** and click
**Run workflow**. Select the `build/v0.1.18` branch and the target you want.

| Target | Artifact |
| --- | --- |
| `intel` | **herdr-app-macos-x86_64**, containing the Intel app as a `.tar.gz` |
| `universal-dmg` | **herdr-app-macos-universal-dmg**, containing the signed and notarized `Herdr-Universal.dmg` for Intel and Apple Silicon |

The universal job uses the Apple credentials below. Download the result
from the run's **Artifacts** section. You can also start either build
from the CLI.

```sh
gh workflow run personal-macos-intel.yml --ref build/v0.1.18 -f target=intel
gh workflow run personal-macos-intel.yml --ref build/v0.1.18 -f target=universal-dmg
```

[Fork's Actions tab](https://github.com/pcarion/herdr-app/actions)

For another build of the same tag, run
`./scripts/build-from-tag v0.1.18 2` to create `build/v0.1.18-r2` in its
own worktree. Push the new branch, then select it when you run the workflow.

## Set up Apple credentials for a notarized Intel DMG

Use your Apple Developer Program team for both the Developer ID signing identity
and the App Store Connect API key. The signing identity can be the one you already
use for Carnet. Its local `notarytool` Keychain profile stays on that Mac, so
GitHub Actions needs its own access to the notary service.

### Export the signing identity from Keychain Access

1. On the Mac you use to sign Carnet, open **Keychain Access** from Spotlight.
   Select the **login** keychain, then **My Certificates**.
2. Find the valid **Developer ID Application** certificate for your team.
   Expand its disclosure arrow and confirm a private key is listed underneath.
   If several certificates are listed, run `security find-identity -v -p codesigning`
   to see which signing identities macOS can use.
3. Select the signing identity under **My Certificates**, choose **File → Export
   Items**, and pick **Personal Information Exchange (.p12)**. Save it outside
   the repo, for example as `~/Downloads/Herdr-Developer-ID.p12`.
4. Set an export password when prompted. Use that password for
   `APPLE_CERTIFICATE_PASSWORD`. If macOS separately asks to unlock or allow
   access to the keychain, that prompt uses your Keychain password.

If the certificate has no private key on this Mac, export the identity from
the Mac that holds the key or import a backed-up `.p12`. The `.cer` download
from Apple contains the public certificate only. If you need a new identity,
the Apple Developer Program Account Holder can create one.

1. In **Keychain Access → Certificate Assistant → Request a Certificate From
   a Certificate Authority**, enter your email and a common name. Leave the
   CA email blank and choose **Saved to disk** to create a CSR.
2. In **Certificates, Identifiers & Profiles → Certificates**, click **+**
   and select **Developer ID Application** under the Developer ID options.
   Upload the CSR, then download the generated `.cer`.
3. Open the `.cer` on the Mac that created the CSR so it pairs with the
   private key. Check **My Certificates** again and export the `.p12` as above.

[Export items from Keychain Access](https://support.apple.com/guide/keychain-access/import-and-export-keychain-items-kyca35961/mac) · [Create a CSR](https://developer.apple.com/help/account/certificates/create-a-certificate-signing-request) · [Create a Developer ID certificate](https://developer.apple.com/help/account/certificates/create-developer-id-certificates)

### Get the notary credentials from App Store Connect

1. Sign in to App Store Connect and select the team that owns your Developer ID
   certificate. Go to **Users and Access → Integrations → App Store Connect
   API → Team Keys**. If access has never been enabled, the Account Holder
   first uses **Request Access** in **Integrations**.
2. As an Account Holder or Admin, click **Generate API Key** or **+**. Give it
   a recognizable name such as **Herdr Intel notarization**, select the
   role under **Access**, and click **Generate**. Use a team key because
   Apple excludes individual API keys from `notarytool`.
3. On the **Team Keys** page, copy the **Issuer ID** for
   `APPLE_API_ISSUER`. It is a UUID separate from the Developer Team ID.
   Copy the **Key ID** from the new key's row for `APPLE_API_KEY_ID`.
4. Choose **Download API Key** for that same row. Save the
   `AuthKey_<KEY_ID>.p8` file somewhere secure outside the repo. Apple
   allows one download. Put the raw file contents, including the
   `BEGIN PRIVATE KEY` and `END PRIVATE KEY` lines, in `APPLE_API_KEY`.

To check that the three values work together before adding them to GitHub,
substitute your file path, key ID, and issuer UUID in this command. An empty
history is normal for a team that has yet to submit anything with `notarytool`.

```sh
xcrun notarytool history \
  --key "$HOME/Downloads/AuthKey_KEY_ID.p8" \
  --key-id "KEY_ID" \
  --issuer "ISSUER_UUID"
```

[App Store Connect](https://appstoreconnect.apple.com/) · [Create and download team API keys](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api) · [Find the key and issuer IDs](https://developer.apple.com/documentation/appstoreconnectapi/generating-tokens-for-api-requests) · [Test notary credentials](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-tool)

### Add the secrets to the Herdr fork

In `pcarion/herdr-app`, open **Settings → Secrets and variables → Actions**
and use **New repository secret** for each value.

| Secret | What to enter |
| --- | --- |
| `APPLE_CERTIFICATE_P12` | Base64 text of the exported `.p12` identity |
| `APPLE_CERTIFICATE_PASSWORD` | Password chosen when exporting the `.p12` |
| `APPLE_API_KEY` | Raw `.p8` contents, with line breaks preserved |
| `APPLE_API_KEY_ID` | Key ID from the matching team key row |
| `APPLE_API_ISSUER` | Issuer ID from the Team Keys page |

For the web form, copy the encoded certificate directly to your clipboard.
Base64 preserves the binary file for transport. Keep the export and its
encoded contents out of Git.

```sh
base64 -i "$HOME/Downloads/Herdr-Developer-ID.p12" | tr -d '\r\n' | pbcopy
```

If you prefer the authenticated GitHub CLI, use these commands in place
of the web form. The password command prompts for the value. Substitute
your real key filename below.

```sh
base64 -i "$HOME/Downloads/Herdr-Developer-ID.p12" | tr -d '\r\n' |
  gh secret set APPLE_CERTIFICATE_P12 -R pcarion/herdr-app
gh secret set APPLE_CERTIFICATE_PASSWORD -R pcarion/herdr-app
gh secret set APPLE_API_KEY -R pcarion/herdr-app < "$HOME/Downloads/AuthKey_KEY_ID.p8"
gh secret set APPLE_API_KEY_ID -R pcarion/herdr-app
gh secret set APPLE_API_ISSUER -R pcarion/herdr-app
gh secret list -R pcarion/herdr-app
```

The last command shows secret names only. The `universal-dmg` target passes
these values to [mac-sign](scripts/mac-sign) and [mac-dmg](scripts/mac-dmg).
It builds the two architectures on native runners, combines them, then signs
the app and submits the disk image to Apple. The job uploads the DMG after
Apple accepts it and the script staples and verifies the ticket.

[Herdr fork's Actions secrets](https://github.com/pcarion/herdr-app/settings/secrets/actions) · [GitHub's secret setup guide](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
