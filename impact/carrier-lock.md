# Carrier-lock persistence (full steps)

From ticket 438558569. Tested on an AT&T-locked Pixel 9 Pro, BP2A.250805.005.
Any entry vector works; these steps continue from
[Vector 2](../vectors/02-another-device.md) step 6. Keep Airplane Mode on and no
SIM inserted until the last step.

1. From the Storage tile, install from USB: a DPC (e.g.
   [OwnDroid](https://github.com/BinTianqi/OwnDroid)) and an
   [activity launcher](https://f-droid.org/en/packages/de.szalkowski.activitylauncher/).
2. Open the DPC and create a work profile.
3. In the activity launcher, open Settings → **Reset mobile network settings** and
   reset.
4. In the activity launcher, open Settings → **Data saver → Unrestricted mobile
   data** and turn it off for all apps. Confirm it is off for **Device Setup**
   (`com.google.android.apps.work.oobconfig`).
5. In the activity launcher, find **Android Setup** and launch the
   **DeferredSetupTrampoline** activity. The Setup Wizard finishes and sets
   `user_setup_complete` and `device_provisioned` to `1`.
6. Open Settings → Apps → **Device Setup**: clear its cache and re-check that
   unrestricted data is off. If the cache won't clear, clear it after the next
   reboot.
7. Insert any SIM or download an eSIM.

**Result:** Device Setup can't fetch the carrier configuration and crashes on
every boot (`MissingForegroundServiceTypeException`, log in
[`logs/oobconfig-crash.txt`](../logs/oobconfig-crash.txt)), so the SIM lock is
never applied. Physical SIMs and eSIMs from other carriers work (tested:
Spectrum, T-Mobile, Google Fi). The state survives reboots until Device Setup is
given network access again; after a factory reset the steps can be repeated.

**Status:** Google patched an `oobconfig` issue as CVE-2026-0118 in March 2026.
In my testing, carrier-lock circumvention from the pre-provisioned state is still
reproducible as of November 2026. The steps on this page are the ones reported
to Google in 2025; no newer details are added here.

**Google's result differs, on a different device and route.** In comment #31
(November 26, 2026) Google stated that in its recent testing carrier SIM locks
remained enforced. In its review of this write-up it said that test was on a
carrier-locked Pixel 8 running Android 17, using the EMM QR → Chrome → TestDPC
work profile route. That is the simpler variant below, not the main steps on
this page. Google did not say whether it used a physical SIM or an eSIM. I have
never tested or reported a Pixel 8, so I make no claim about that device either
way. I also do not know whether the Pixel 8 applies its carrier lock the way the
Pixel 9 Pro I tested does, through the Device Setup app, or in the modem.
Google's earlier attempt (comment #12, September 2025) also used the
simpler variant.

**About the log.** In the same review Google stated that the
`MissingForegroundServiceTypeException` crash loop was resolved in Android 16
QPR1 (BP3A), and that the `oobconfig` carrier-restriction bypass was patched as
CVE-2026-0118 at the 2026-03-05 security patch level. The log on this page was
captured on BP2A.250805.005 in August 2025, before both.

## Simpler variant

From ticket 434909818 comment #3, via [Vector 1](../vectors/01-emm-qr.md). In Chrome, sign in
to a Google account → Manage account → Security tips → set a screen lock PIN.
Install [TestDPC](https://github.com/googlesamples/android-testdpc) and create a
work profile. Turn on Airplane Mode, power off, swap the SIM, power on, wait 60
seconds on the lock screen, turn off Airplane Mode, unlock. The Setup Wizard
completes itself.

Google reported in comment #12 that with this variant it saw carrier
restrictions reapply within about 20 seconds of unlocking. In my testing the
SIM was accepted. The durable result comes from the main steps above, where
Device Setup is prevented from fetching the carrier configuration, as I
explained in comment #13.

---

[← Back to overview](../README.md)
