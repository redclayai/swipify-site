---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Swipify Privacy Policy

*Last updated: June 4, 2026*

Swipify is a photo-cleanup app for iOS. **We do not collect, transmit, or store any of your data.** Everything happens on your device.

This policy describes, in plain terms, what Swipify can access and what it does with that access.

## What Swipify accesses

**Your photo library** — Swipify asks for **read/write access to your photos** so it can:

- Show you photos one at a time so you can decide whether to keep or delete them.
- Mark photos as favorites in your library when you swipe up.
- Submit deletion requests to iOS when you confirm a batch. iOS itself shows the final "Delete N photos?" confirmation — Swipify cannot delete a photo without you tapping Delete in that system dialog.
- Read photo metadata (creation date, dimensions, file size, location) to power categories, "On This Day", and the photo details sheet.
- Run an **on-device Vision pass** to find visual duplicates. The Vision results stay on your device.

You can grant **Full Access** or **Limited Access** at any time in iOS Settings → Privacy & Security → Photos → Swipify. Limited Access means Swipify only sees the photos you've selected.

## What Swipify does NOT do

- **No servers, no cloud.** Swipify has no backend. We never see your photos, your stats, or even that you opened the app.
- **No accounts.** You don't sign up, sign in, or create a profile.
- **No analytics.** We don't use Firebase, Mixpanel, Amplitude, App Center, Crashlytics, or any other analytics SDK.
- **No tracking.** We don't track you across other apps or websites.
- **No third-party SDKs.** Swipify is built entirely on Apple frameworks (SwiftUI, PhotoKit, Vision, SwiftData, WidgetKit) plus the iOS standard library.
- **No advertising.**
- **No data sales.** We have nothing to sell — we have nothing.

## What is stored

Swipify stores the following **locally on your device only**:

- Which photos you've already reviewed (so they don't reappear in future sessions).
- Your XP, level, streak history, completed-month list, and unlocked achievements.
- Cumulative bytes freed and total photos deleted.
- Vision feature prints for photos you've included in a duplicate-finder scan, so the scan doesn't have to repeat on every session.
- Your preferences (color scheme, etc).

This data is held in SwiftData and `UserDefaults` inside the Swipify app sandbox. Resetting your progress in Settings deletes it. Uninstalling Swipify deletes it.

The Home Screen / Lock Screen widget reads a small JSON snapshot (level, streak, daily progress) from an iOS App Group container shared between the main app and the widget extension. The snapshot lives only on your device.

## iCloud Photos

If your photo library uses iCloud Photos, Apple's own iCloud privacy policy applies to your photos. Swipify reads photos from your local library — if a photo is only stored in iCloud, iOS downloads a copy on demand. Swipify cannot see, sync, or transmit anything to iCloud separately.

## Children's privacy

Swipify is rated 4+. We don't knowingly collect data from anyone of any age — see above.

## Changes

If we ever change anything in this policy, the "Last updated" date at the top will change and the new policy will appear at this URL. There's nothing to opt out of, so we won't email you about it.

## Contact

Questions? Reach out: **Danny.Baute@fcmpartners.com**

---

*This policy is intentionally short because Swipify is intentionally simple. If you want to verify any of these claims, the source is open at [github.com/redclayai/swipify](https://github.com/redclayai/swipify).*
