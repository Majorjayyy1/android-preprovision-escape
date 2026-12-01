# Vector 2 – "Set up using another device" → lock screen → Quick Settings

**Google ticket:** 438558569. Closed as **Duplicate** of 427469428 (another researcher's report).
**Component:** Setup Wizard "Set up using another device"

**Summary:** Starting device-to-device setup and verifying with the second
phone's PIN (with "Also use PIN to unlock this device" checked) sets a lock screen
on the new device. Pressing back returns to the welcome screen, but the lock
screen stays. From the lock screen, Quick Settings can be edited to add the
**Storage** tile (Files by Google), which allows APKs to be installed from USB.

**Steps to reproduce (to entry)**

1. Factory-reset the target with no SIM and eSIMs disabled.
2. At "Welcome", tap **Get started** → **Set up using another device** →
   **Pixel or Android device**.
3. Pair with a second Android phone that has a lock screen set and no Wi-Fi
   network saved. Enter that phone's PIN on the target with **Also use PIN to
   unlock this device** checked.
4. As soon as verification passes and the Wi-Fi page appears, press **Back**.
   The device is back at "Welcome" with a lock screen set. `user_setup_complete`
   and `device_provisioned` are still `0`, so ADB cannot be used yet.
5. Lock and wake the device. Pull down Quick Settings → **Edit** → unlock with the
   PIN → add the **Storage** tile.
6. Open the Storage tile and install APKs from a USB drive.

**Demonstrated impact:**

- Launcher access before setup.
- Device-owner / work-profile installation with third-party DPCs (e.g. OwnDroid).
- Changing system app settings before setup with an activity launcher, such as
  mobile data access and app storage.
- Completing setup by launching a Setup Wizard activity directly, which skips the
  rest of the flow ([full steps](../impact/carrier-lock.md)).
- **Hidden pre-setup apps via Private Space:** a Private Space can be created
  with its own password, and apps installed there stay hidden from the eventual
  owner unless they go looking for it.
- **Persistent carrier-lock circumvention** ([full steps](../impact/carrier-lock.md)): blocking network access for Device
  Setup (`com.google.android.apps.work.oobconfig`) before it fetches the carrier
  configuration makes it crash on every boot with
  `MissingForegroundServiceTypeException`, so the SIM lock is never applied.
  Google has since patched an oobconfig EoP as
  **CVE-2026-0118** (A-427469428, March 2026 Pixel Update Bulletin). The Setup
  Wizard entry vector itself is separate from that fix.

**Excerpt of the crash (full log in [`logs/oobconfig-crash.txt`](../logs/oobconfig-crash.txt)):**

```
E AndroidRuntime: FATAL EXCEPTION: main
E AndroidRuntime: Process: com.google.android.apps.work.oobconfig
E AndroidRuntime: java.lang.RuntimeException: Unable to start service
  com.google.android.apps.work.oobconfig.ForegroundService ...:
  android.app.MissingForegroundServiceTypeException: Starting FGS without a type
  ... targetSDK=35
E AndroidRuntime:   at android.app.Service.startForeground(Service.java:776)
E AndroidRuntime:   at com.google.android.apps.work.oobconfig.ForegroundService
                      .onStartCommand(ForegroundService.java:50)
W ActivityManager: Process com.google.android.apps.work.oobconfig has crashed too
  many times, killing! Reason: crashed quickly
```

**Status dispute:** Google stated on June 1, 2026 that Quick Settings access in
this state "is no longer accessible on builds starting with BP3A." On June 2,
2026 I sent a video showing Quick Settings still reachable on a **Pixel 10 Pro XL
running CP1A.260505.005**. The ticket remains closed as a duplicate. Full account: [the closed reports](../disclosure/closed-reports.md).

---

[← Back to overview](../README.md)
