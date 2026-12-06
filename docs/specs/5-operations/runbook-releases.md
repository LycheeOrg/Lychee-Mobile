# Runbook: Releases

How alpha and production builds reach testers and the stores (ADR-0002). Everything signing-related lives in GitHub secrets; nothing is committed.

## Tracks

| Trigger | Track | iOS | Android |
|---------|-------|-----|---------|
| Push to `main` (code changes) | `alpha` | TestFlight | Google Play internal testing |
| GitHub release published, tag `vX.Y.Z` | `production` | App Store Connect, submitted for review, released manually after approval | Google Play production track, as a draft rolled out from the console |
| Manual "Run workflow" | `alpha` | same as alpha | same as alpha |

Versions: the marketing version is the tag (`v1.2.3` → `1.2.3`) for production and `package.json` `version` for alpha; the build number / version code is the run number of `release.yml`, shared by both tracks.

Until the secrets below exist, each release job prints a notice and skips, so the workflow stays green.

## One-time setup

### GitHub
1. Settings → Environments: `alpha` and `production` are created on the first run; give `production` a required reviewer (the owner).
2. Add the secrets below as repository secrets (or per environment).
3. Commit `Gemfile.lock` after the first `bundle install` (Ruby ≥ 3.2) so CI resolves the same fastlane version.

### Apple (iOS)

No Mac is needed at any step. The developer account, App Store Connect and the API key are web pages. The one step that used to need a Mac, creating the signing certificate, runs on a GitHub macOS runner (`.github/workflows/ios-signing.yml`). `gh secret set <NAME> -R LycheeOrg/Lychee-Mobile` reads a secret from stdin, so values stay out of shell history and the clipboard.

1. **Apple Account** with two-factor authentication ([account.apple.com](https://account.apple.com)). A trusted phone number that receives SMS codes is enough; no Apple device is required.
2. **Apple Developer Program** ([developer.apple.com/programs/enroll](https://developer.apple.com/programs/enroll/), in any browser, or the Apple Developer app on an iPhone or iPad): 99 USD a year.
   - *Organization*: needs a legal entity and its D-U-N-S number (free, can take a couple of weeks). The App Store shows the organization as the seller.
   - *Individual*: the App Store shows the member's legal name as the seller.
   - Account → Membership details → **Team ID** → secret `APPLE_TEAM_ID`.
3. Certificates, Identifiers & Profiles → Identifiers → + → App IDs → App: explicit bundle ID `dev.lycheeorg.lychee` (ADR-0005), no extra capabilities.
4. App Store Connect → Apps → + → New App: iOS, bundle ID `dev.lycheeorg.lychee`, any SKU. The App Store name must be unique across the store; if "Lychee" is taken, use a longer one (e.g. "Lychee Photo Gallery"). The home-screen name stays "Lychee" (`CFBundleDisplayName`).
5. App Store Connect → Users and Access → Integrations → App Store Connect API → Team Keys → generate a key (the Account Holder requests API access the first time). The `.p8` file downloads only once; keep it outside the repository.
   - Role **Admin**: step 7 creates a certificate, which App Manager keys cannot do. Uploads only need **App Manager**, so once step 7 has run you can switch the three secrets below to an App Manager key and revoke the Admin one.
   - `ASC_KEY_ID` (Key ID), `ASC_ISSUER_ID` (Issuer ID)
   - `ASC_KEY_P8_BASE64`: `base64 < AuthKey_XXXX.p8 | tr -d '\n' | gh secret set ASC_KEY_P8_BASE64 -R LycheeOrg/Lychee-Mobile`
6. Certificates repository for fastlane match:
   - Create an empty **private** repository, e.g. `LycheeOrg/Lychee-Mobile-certs`; `MATCH_GIT_URL` = its HTTPS URL.
   - A fine-grained PAT owned by LycheeOrg (the organization must allow fine-grained tokens), for that repository only, with Contents read and write. `MATCH_GIT_BASIC_AUTHORIZATION`:
     ```sh
     printf 'PAT: '; read -rs PAT; echo
     printf '%s:%s' '<github-username>' "$PAT" | base64 | tr -d '\n' | gh secret set MATCH_GIT_BASIC_AUTHORIZATION -R LycheeOrg/Lychee-Mobile
     unset PAT
     ```
   - `MATCH_PASSWORD`: a new passphrase that encrypts the certificates (e.g. `openssl rand -base64 32`). Keep a copy in the owner's password manager: without it the certificates repository cannot be decrypted.
7. **Create the certificate and profile:** Actions → iOS signing → Run workflow, then approve the `production` environment. fastlane match, in write mode, creates the Apple Distribution certificate and the `match AppStore dev.lycheeorg.lychee` profile in the developer account and pushes both, encrypted, to the certificates repository. This is a write operation: owner only. Run it again when the certificate expires (after one year).
8. Actions → Release → Run workflow (or a push to `main`): the iOS job now uploads to TestFlight. App Store Connect takes a few minutes to process each build.
9. TestFlight → Internal Testing: create a group and add testers (App Store Connect users, up to 100). They install the app with the TestFlight app on an iPhone or iPad. External testers (anyone, by email or public link) need a one-off Beta App Review.

### First App Store submission (iOS)

The production lane uploads the build and submits it for review, but sends no metadata or screenshots (`skip_metadata`, `skip_screenshots`). Before the first production release, fill in the app's page in App Store Connect:

- **App Information:** subtitle, category (Photo & Video), content rights, age rating questionnaire.
- **Privacy Policy URL** (required for every app) and **Support URL**.
- **App Privacy:** "Data Not Collected". Photos, credentials and location go only to the user's own Lychee server, never to LycheeOrg; this matches `ios/App/App/PrivacyInfo.xcprivacy`.
- **Screenshots:** iPhone 6.9" (1320 × 2868 or 1290 × 2796). The app also runs on iPad (`TARGETED_DEVICE_FAMILY = 1,2`), so iPad 13" (2064 × 2752 or 2048 × 2732) is required too. Without a Mac, take them on a TestFlight install on a large iPhone and iPad, or from the iOS simulator on a macOS runner.
- **App Review Information:** the URL of a Lychee server reachable from the internet, a demo account (username and password), and a note that the app is a client for self-hosted Lychee servers. App Review rejects an app it cannot sign in to.
- **Pricing and Availability:** free. Distribution in the EU also needs the Digital Services Act trader status, declared under App Store Connect → Business.
- **Export compliance** is already answered by `ITSAppUsesNonExemptEncryption = false` in `Info.plist` (HTTPS and the Keychain through iOS only).

### Google (Android)
1. Google Play Console developer account; create the app with package `dev.lycheeorg.lychee` (ADR-0005).
2. Upload keystore (keep a backup outside the repository):
   ```sh
   keytool -genkeypair -v -keystore upload.keystore -alias upload -keyalg RSA -keysize 4096 -validity 10000
   ```
   - `ANDROID_KEYSTORE_BASE64`: `base64 -i upload.keystore | pbcopy`
   - `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` (`upload`), `ANDROID_KEY_PASSWORD`
3. Enrol in Play App Signing (Google holds the app signing key; the keystore above is the upload key).
4. Google Cloud: service account with access to the Play Console app (Users and permissions → invite the service account, release permissions), JSON key → `PLAY_STORE_SERVICE_ACCOUNT_JSON` (the whole file content).
5. **First upload is manual:** Google's API cannot upload to an app that has never had a bundle. Build a release bundle signed with the upload key (the pull-request CI artifact is a debug APK and cannot be used), upload it once to Internal testing in the console; afterwards fastlane takes over.
   ```sh
   # Prompt for the passwords without echo, so they stay out of shell history (works in bash and zsh).
   printf 'Keystore password: '; read -rs ANDROID_KEYSTORE_PASSWORD; echo
   printf 'Key password: '; read -rs ANDROID_KEY_PASSWORD; echo
   export ANDROID_KEYSTORE_PASSWORD ANDROID_KEY_PASSWORD
   export ANDROID_KEYSTORE_PATH=/path/to/upload.keystore ANDROID_KEY_ALIAS=upload VERSION_CODE=1 VERSION_NAME=0.1.0

   # Stops at the first failure, so Gradle never bundles stale web assets.
   npx vp run build && npx cap sync android && (cd android && ./gradlew bundleRelease)
   # → android/app/build/outputs/bundle/release/app-release.aab

   unset ANDROID_KEYSTORE_PASSWORD ANDROID_KEY_PASSWORD
   ```
   The automated uploads use the `release.yml` run number as the version code, so it must already be above the manual `VERSION_CODE`. If `release.yml` has never run, start it once (Actions → Release → Run workflow) before adding the Android secrets; it skips without them and uses up run number 1. A re-run keeps its run number, so only a new run moves the number on.
6. Internal testing → Testers: add the tester list.

## Pull request builds (sideload)

Every CI run (pull requests and pushes to `main`) uploads the Android debug APK as a workflow artifact, kept 14 days. It needs no secrets, so pull requests from forks get one too.

- **Download:** the PR's Checks tab → CI → Summary → Artifacts → `lychee-android-pr<N>-<sha>` (signed-in GitHub users only). It arrives as a zip containing `app-debug.apk`. `<sha>` is the PR's head commit, so it matches the PR's commit list; the APK itself is built from that commit merged into the PR's base branch, usually `main` (what GitHub Actions checks out for pull requests).
- **Install:** copy the APK to the phone and open it, allowing "Install unknown apps" for the browser or file manager when asked; or `adb install -r app-debug.apk`.
- **Identity:** debug builds use the app ID `dev.lycheeorg.lychee.debug` and the name "Lychee Dev" (`android/app/build.gradle` `applicationIdSuffix`, `android/app/src/debug/res/values/strings.xml`), so they install beside the store app with their own settings and stored credentials. The version reads `<package.json version>-pr<N>-<sha>-debug`.
- **Updating:** each CI runner signs with a freshly generated debug key, so a newer artifact won't install over an older one: uninstall "Lychee Dev" first.
- iOS has no sideload artifact: an iPhone only installs signed builds (TestFlight).

## Cutting a production release

1. Make sure `main` is green and the alpha of that commit was tested.
2. Bump `version` in `package.json` on `main` (e.g. `1.2.0`), merge.
3. GitHub → Releases → Draft a new release, tag `v1.2.0` on `main`, publish.
4. Approve the `production` environment when asked.
5. App Store Connect: after review approval, release the version. Play Console: review the draft on the production track and roll it out.

Before the first production release that includes Feature 009: Play Console → App content → Photo and video permissions: declare why the app uses `READ_MEDIA_IMAGES`/`READ_MEDIA_VIDEO` (keeping the camera's file names on photos uploaded to the user's Lychee gallery, ADR-009-01). Before the first production release that includes Feature 012: declare the `dataSync` foreground service (App content → Foreground service permissions: user-started uploads to the user's own server, ADR-012-01).

## Troubleshooting

- **"skipping" notice:** a required secret is empty (see the `CONFIGURED` expressions in `release.yml`).
- **Build number already used:** both stores reject reused numbers. A re-run of a failed run keeps its run number and is rejected again once that number was uploaded; start a new run instead (push to `main` or Run workflow).
- **match fails to decrypt:** `MATCH_PASSWORD` differs from the one used to create the certificates.
- **iOS signing fails with a permission error:** the App Store Connect API key is not Admin (Apple step 5).
- **iOS upload refused because of an agreement:** the Account Holder accepts the updated Apple Developer Program License Agreement in the developer account or App Store Connect → Business.
<<<<<<< HEAD
- **ITMS-91053 "Missing API declaration"** (email after an upload): a library calls another "required reason" API. Add the category and reason named in the email to `ios/App/App/PrivacyInfo.xcprivacy`.
- **ITMS-90683 "Missing purpose string"**: add the `NS…UsageDescription` named in the email to `ios/App/App/Info.plist`.
=======
>>>>>>> main
