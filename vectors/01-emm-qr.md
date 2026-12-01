# Vector 1 – EMM QR enrollment failure → Chrome

**Google ticket:** 434909818 (primary ticket; I cross-referenced the other three reports here in comment #13)
**Confirmed by Google:** in comment #31 (November 26, 2026) Google stated that its recent testing confirmed the Setup Wizard escape to Chrome, app installation and Repair Mode access.
**Component:** Setup Wizard / Device Policy QR provisioning. Google attributes the escape to Chrome to the Help & Feedback share flow reachable from the provisioning error screen.
**Also affects:** every OEM tested that offers EMM QR enrollment: Samsung, Motorola, TCL, OnePlus, Sony, Nothing, Oppo (same failure page → share sheet → Chrome). See [OEM scope](../README.md#oem-scope). In its review of this write-up Google stated that the issue reproduces across GMS-certified Android devices.

**Summary:** A deliberately invalid EMM provisioning QR code makes enrollment fail.
The failure screen has a Help & Feedback menu, and its help articles can be
shared. The Android share sheet offers Chrome, and Chrome opens outside the Setup
Wizard with full browsing and download access.

**Steps to reproduce**

1. Start from a new or factory-reset device at "Welcome to your Pixel".
2. Tap the welcome text 6 times to open the EMM QR scanner.
3. Scan an EMM provisioning QR with an invalid token. A Wi-Fi variant reaches the
   failure page without a SIM; a cellular variant needs an active SIM.
4. Let enrollment proceed until it fails on the **Invalid code** page.
5. Open the ⋮ menu → **Help & feedback** → open any article.
6. In the article, open ⋮ → **Share** → choose **Chrome**.
7. Chrome opens with full access, outside the Setup Wizard.

From here, APKs can be downloaded and installed, which puts the device in the
pre-provisioned state described in the [overview](../README.md#the-shared-root-cause-the-pre-provisioned-state).

## The QR payloads

Both are standard Android Enterprise provisioning payloads that point at Google's
own Android Device Policy app with an **invalid enrollment token**. Nothing in
them is malicious; the failure is the point. They contain no Wi-Fi credentials or
other private data.

| Variant | Image | Network used | Notes |
|---|---|---|---|
| Cellular | [`emm-qr-cellular.png`](../media/qr/emm-qr-cellular.png) | Mobile data | Needs an active SIM. Without one, setup forces a reset before the failure page. This is the QR in the original report. |
| Wi-Fi | [`emm-qr-wifi.png`](../media/qr/emm-qr-wifi.png) | Wi-Fi | No SIM needed. Connect to Wi-Fi when prompted. Provided in comment #10. |

Cellular variant:

```json
{
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": "com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "https://play.google.com/managed/downloadManagingApp?identifier=setup",
  "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
    "com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN": "22"
  },
  "android.app.extra.PROVISIONING_USE_MOBILE_DATA": true,
  "android.app.extra.PROVISIONING_ALLOW_OFFLINE": true,
  "android.app.extra.PROVISIONING_KEEP_SCREEN_ON": true,
  "android.app.extra.PROVISIONING_SKIP_EDUCATION_SCREENS": true
}
```

Wi-Fi variant:

```json
{
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": "com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "https://play.google.com/managed/downloadManagingApp?identifier=setup",
  "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
    "com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN": "77a8fa7fewfwEF43JTOAEJFGRGKLREAGKFLKEWFMGR"
  },
  "android.app.extra.PROVISIONING_ALLOW_OFFLINE": true,
  "android.app.extra.PROVISIONING_KEEP_SCREEN_ON": true,
  "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
  "android.app.extra.PROVISIONING_SKIP_EDUCATION_SCREENS": true,
  "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "NONE"
}
```

**Demonstrated follow-on paths:**

- **Launcher access:** uninstall Android Setup for the current user with an
  off-the-shelf uninstaller; swiping up then shows Pixel Launcher. Because the
  device is still unprovisioned, the Settings app and Play Store installs are not
  available from the launcher. An activity launcher opens individual screens
  directly, including app lists, app permission settings and Repair Mode.
- **Repair Mode:** launch Repair Mode with an activity launcher; it runs as a
  DSU with device-owner/affiliated status, Developer Options and ADB available.
  The carrier SIM lock is not enforced there (a Spectrum SIM was accepted on an
  AT&T-locked device). Sideloading the matching OTA from recovery moves Repair
  Mode into a real slot and gives it access to full device storage, not the
  16 GB it is normally given. After exiting Repair Mode the device returns to
  "Welcome", but the PIN set for Repair Mode is now the device lock screen, and
  Quick Settings can be opened from it before setup.
- **Setup completion via work profile** ([full steps](../impact/carrier-lock.md#simpler-variant)): sign in to Chrome, set a
  screen lock from Google account security settings, install
  [TestDPC](https://github.com/googlesamples/android-testdpc) and create a
  managed work profile. On the next unlock the Setup Wizard completes itself,
  treating the work profile as the EMM enrollment.

---

[← Back to overview](../README.md)
