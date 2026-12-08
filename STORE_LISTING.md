# Store listing prep

Drafts for publishing this package outside GitHub. Nothing here has been submitted.

## Unity Asset Store

### Listing fields

- **Title:** Gamebeast: Analytics, A/B Testing, and Remote Config
- **Category:** Tools > Integration
- **Price:** Free
- **Unity version:** 2021.3 or later
- **Dependencies:** `com.unity.nuget.newtonsoft-json` 3.2.1 (resolved by Package Manager)
- **Documentation:** https://docs.gamebeast.gg/sdk/unity
- **Support:** support@gamebeast.gg, https://github.com/GamebeastGG/UnitySDK/issues
- **Publisher website:** https://gamebeast.gg

### Short description

Add analytics, experiments, and remote config to your Unity game in one step. Send events, change values from the dashboard, and run A/B tests without shipping an update.

### Long description

Gamebeast is an analytics and experimentation platform for apps, websites, and games. This package is its Unity SDK.

Set it up with no code (a settings asset with your SDK key) or with one call to `GamebeastSdk.Setup`, then:

- **Analytics markers:** send events with `GamebeastSdk.Markers.SendMarker`. Markers are batched, retried with backoff, and saved to disk when the app quits or goes to the background, so they arrive on the next launch. Payloads can carry Unity types like `Vector3` for heatmaps.
- **Remote configurations:** read values published from the Gamebeast dashboard by path, react to live changes with `Observe` and `OnChanged`, and start from an on-device cache so values are ready on launch and offline.
- **Experiments:** configurations come back with the user's A/B test group already applied, so an experiment needs no extra code. Read assignments for display and segmentation.
- **Cohorts:** check whether the local user belongs to a segment built on the dashboard.
- **User identity:** an anonymous id is created and saved per device. Call `Identify` after login and `ResetIdentity` after logout.
- **Heatmaps editor window:** Tools > Gamebeast > Heatmaps creates heatmaps and uploads overhead renders of your scenes.

AI agents can set up the SDK and plan your events through the Gamebeast MCP server: https://docs.gamebeast.gg/docs/mcp

A Gamebeast account is required. Sign up at https://dashboard.gamebeast.gg/.

### Technical details

- Unity 2021.3 or later.
- Runtime assembly `Gamebeast.Runtime`, editor assembly `Gamebeast.Editor`.
- Uses `UnityWebRequest` for networking and Newtonsoft JSON for serialization.
- Standard device and app properties (platform, operating system, device model, device type, system language, and app version) are sent for experiment targeting.

### Keywords

analytics, product analytics, game analytics, A/B testing, experiments, remote config, live ops, cohorts, heatmaps, MCP

### Packaging steps

1. Create an empty Unity 2021.3 project and install the Asset Store Publishing Tools from Package Manager.
2. Add this package to the project. If the Publisher Portal offers the UPM (hybrid) package upload type, upload the package as-is so `package.json` and its Newtonsoft dependency carry over. Otherwise copy the package folder to `Assets/Gamebeast/` and upload it as a classic package, with the Newtonsoft dependency declared in the upload.
3. Import the result into a second clean project, run the no-code setup with a test key, and check that a marker arrives on the dashboard.
4. Fill in the listing fields above in the Publisher Portal, add the media, and submit for review.

## OpenUPM

The `data/packages/com.gamebeast.sdk.yml` file for the openupm/openupm repository is in the description of the pull request that added this file. Before submitting:

1. Push a git tag that matches `version` in `package.json` (for example `1.0.0`). OpenUPM builds from tags, and the tag version must match `package.json`.
2. Add a license file (see below).

## What's still needed

- **License.** This repository has no LICENSE file and `package.json` has no `license` field. OpenUPM only accepts open-source packages. The other Gamebeast engine SDKs use the Gamebeast Community License.
- **Version.** `package.json` says 1.0.0 and `GamebeastApiClient.SdkVersion` says 0.1.0. Pick one before tagging.
- **Unity Asset Store publisher account** (Unity ID, publisher profile, and the publisher terms accepted). Payment and tax details only matter for paid assets.
- **Media:** icon image (160x160), card image (420x280), cover image (1950x1300), social media image (1200x630), and at least a few screenshots of the dashboard and the Heatmaps window. Check the sizes in the Publisher Portal's Media tab when uploading.
- **Optional trailer** (YouTube or Vimeo link).
- **Support email** confirmed for the listing (support@gamebeast.gg is in `package.json`).
