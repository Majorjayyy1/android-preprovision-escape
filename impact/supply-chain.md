# Supply-chain attack scenario

This is the impact I consider most important, and the one that comment #15 on
ticket 434909818 and its video were written to demonstrate.

## Why this is different from a normal Android RAT

Android remote-access trojans and banking malware generally share one dependency:
**they have to trick the victim.** The user must be persuaded to install the app,
allow installs from unknown sources, and then grant the sensitive permissions
(accessibility service, notification access, device admin, SMS, overlay) that
make the malware useful. Play Protect prompts, permission dialogs and restricted
settings exist to interrupt exactly that chain.

Recent examples. Each is delivered as an app that the victim has to be tricked
into installing:

- **ZeroDayRAT** ([SecurityWeek, February 2026](https://www.securityweek.com/new-zerodayrat-spyware-kit-enables-total-compromise-of-ios-android-devices/)):
  a commercial spyware kit sold over Telegram. Buyers get a builder that produces
  the malicious app and a control panel. Getting the app onto a phone is left to
  the buyer, through phishing links, smishing, trojanized apps or social
  engineering.
- **BTMOB** ([SecurityWeek, May 2026](https://www.securityweek.com/new-btmob-android-malware-enables-full-device-takeover/)):
  a remote-access trojan sold with an APK builder. Victims are sent by phishing
  messages to fake app stores that serve the APK, which then abuses Accessibility
  Services to take over the device.
- **Mirax** ([Group-IB, November 2026](https://www.group-ib.com/blog/mirax-android-device-takeover-rat/)):
  poses as "Google Play Services" and pressures the victim into granting
  Accessibility Service access, the one permission that gives it full remote
  control.

Kits like these already hand a buyer a finished APK and a control panel. What
they do not provide is a way onto the victim's phone, which is why every one of
them depends on deception.

The pre-provisioned state removes that dependency. The attacker has the device in
hand **before the owner exists**, so the attacker is the one tapping "Install",
"Allow" and "Grant":

- **No social engineering.** Nothing has to be sent to the victim, and the victim
  never sees an install prompt or a permission dialog.
- **Permissions can be granted in advance.** App permission and
  special-app-access screens are reachable in this state (shown in the recordings
  provided to Google), so they can be set before the owner ever touches the
  device.
- **Nothing looks wrong.** After a reboot the device shows the normal "Hello"
  screen. The Setup Wizard runs to completion over the top of the implant and
  raises no warning.
- **It's active from the first network connection.** In the callback PoC the app
  reached its server the moment Wi-Fi was joined inside the Setup Wizard, before
  the owner had signed in or finished setup.
- **It can be hidden.** Private Space (with the attacker's password), a secondary
  user, or a work profile keeps the app out of the owner's app list.

What is normally a user-installed threat becomes a hidden install that is
present before the owner's first setup.

## Sealed devices

None of the entry vectors needs anything from the device beyond powering it on.
A **new, sealed** device can be opened, modified through any vector, powered off
and resealed. The buyer unboxes a phone that boots to the factory "Hello" screen
exactly as a new one does.

A recorded demonstration on a sealed retail device will be published
separately.

## What the attacker needs

One of:

| Requirement | Vector | Internet needed? |
|---|---|---|
| A provisioning QR code (printed or on another screen) | V1 | Yes (Wi-Fi or cellular) |
| A PUK-locked SIM | V3 | **No** |
| A second Android phone with a lock screen set | V2 | No |

Plus a USB drive or a download link for the APK. No root, no unlocked bootloader,
no ADB, no exploit code, and a few minutes per device.

## Who is exposed

Anyone who handles devices between the factory and the first owner, or between
owners: warehouses and distribution centres, carrier and retail stock rooms,
third-party marketplace sellers, refurbishers, trade-in and repair operations,
and enterprise IT stock waiting to be issued. A single person with physical
access at any of these points can prepare devices in bulk.

## Why the risk has grown since 2025

A device cannot install security updates until setup is complete. Code that runs
in the pre-provisioned state therefore runs against whatever security patch level
is on the device. For sealed retail stock, that is the level it left the factory
with, which can be many months old.

Since this issue was reported, Linux kernel privilege-escalation vulnerabilities
have been published with public proof-of-concept code, including code written
for Android devices. Two examples, both disclosed in May 2026:

- **CVE-2026-43284** (kernel networking)
- **CVE-2026-43499** (kernel locking)

Google lists both as High-severity elevation-of-privilege issues in the
[Android Security Bulletin for November 2026](https://source.android.com/docs/security/bulletin/2026/2026-11-01),
fixed at the **2026-11-05** security patch level. A device on an earlier patch
level does not have those fixes. That includes sealed retail stock built before
November 2026, which cannot update until setup is complete.

Google's assessment in comment #31 rates this issue Moderate in part because it
"only allows running standard apps." On a device that lacks these fixes, the
ability to run an app before setup is the starting point a local
privilege-escalation exploit needs. I have not tested that combination, and I
have not published and will not publish a chain.

**Recommendation:** install all available system updates immediately after
setup, and treat a boxed device as only as patched as its build date.

## What was demonstrated vs. what follows from it

- **Demonstrated (comment #15, video):** an app installed pre-setup via V3 with no
  network, device rebooted to a clean "Hello" screen, app calls a remote server
  every 10–40 seconds starting the moment the owner joins Wi-Fi in the Setup
  Wizard.
- **Demonstrated (438558569 comment #3, video):** apps installed into a Private
  Space pre-setup remain hidden after the owner completes setup.
- **Follows from the above:** an app with real malicious capability (credential
  capture during setup, a RAT) could be delivered the same way. I did not build
  or test one.

## Callback PoC (supply-chain scenario)

To show the pre-setup install risk, I built a small app (**source not
published**) and installed it through Vector 3 with no internet connection. It
was opened once, then the device was powered off.

On next boot the device showed the normal Setup Wizard "Hello" screen with no
warning. **As soon as the device connected to Wi-Fi during setup, the app began
calling a remote server every 10–40 seconds**, before the user had finished
setup or signed in.

```
{ "message": "Silent background callback triggered.",
  "timestamp": "<timestamp>",
  "device_id": "POC_DEVICE_BACKGROUND_001" }
```

Requests received by the test server, as included in comment #15:

| Received | Size |
|---|---|
| 2025-10-17 04:14:28 | 131 bytes |
| 2025-10-17 04:14:39 | 131 bytes |
| 2025-10-17 04:14:50 | 131 bytes |
| 2025-10-17 04:15:34 | 131 bytes |

The PoC only sends a harmless beacon. A real attacker in the resale or
distribution chain could ship an app that runs before the owner ever sees a home
screen.

Tested on `google/caiman/caiman:16/BP3A.251005.004.B1/14042072:user/release-keys`.

A recording of this PoC was provided to Google with comment #15. A new recording
on a current build will be added here.

---

[← Back to overview](../README.md)
