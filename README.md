# Android Setup Wizard: Pre-Provisioned State Escape (Multiple Entry Vectors)

**Researcher:** Major Johnson IV
**Reported to:** Google Android & Devices VRP (Bug Hunters)
**First reported:** July 29, 2025
**Vendor status:** Accepted as **Moderate** severity. External ticket closed as Won't Fix (Infeasible) on November 25, 2026, which Google states is how it closes Moderate reports. No fix timeline.
**Disclosed:** November 26, 2026 (GitHub, with a notice to the Full Disclosure mailing list). The repository was private from that day until December 1, 2026 while Google reviewed it for technical accuracy.
**CVE:** None assigned
**Affected (tested):** Google Pixel, Samsung (One UI 7 and 8), Motorola, TCL, OnePlus, Sony, Nothing and Oppo devices, Android 14 through 17 (see [OEM scope](#oem-scope))
**Status as of disclosure:** **Unpatched.** Vector 1 last confirmed in November 2026 on a retail Pixel 11 Pro Fold and Galaxy Z Fold 8. Google confirmed the escape in its own testing on November 26, 2026 (comment #31)

---

## TL;DR

On a new or factory-reset Android device, the Setup Wizard (OOBE) can be escaped
before setup is complete. The device ends up in a **pre-provisioned state**
(`user_setup_complete=0`, `device_provisioned=0`) where apps can be sideloaded
and run, settings changed, and the launcher reached, while the device still
shows the normal "Welcome" / "Hello" screen to the next person who picks it up.

I found several independent ways into this same state, reported three of them
to Google across four tickets, and documented the impact: pre-setup app installs
that survive reboot, carrier-lock circumvention, a partial FRP bypass, and Repair
Mode access. After 16 months under review, Google accepted the report as
Moderate severity and closed the external ticket, with no fix timeline and no
further updates planned. Google has since stated that its own testing confirmed
the Setup Wizard escape to Chrome, app installation and Repair Mode access. I
told Google on the ticket that I would publish, and I'm publishing so device
owners, resellers and enterprise admins know about it.

What was reported to Google is documented here in full, including reproduction
steps. The only part of those reports withheld is the source code of the
callback PoC app.

---

## Contents

**Entry vectors**

| # | Vector | Needs | Internet | Google ticket | Page |
|---|---|---|---|---|---|
| 1 | EMM QR enrollment failure → Chrome | A QR code | Yes | 434909818 – accepted as Moderate; ticket closed | [vectors/01-emm-qr.md](vectors/01-emm-qr.md) |
| 2 | "Set up using another device" → lock screen | A second Android phone | No | 438558569 – Duplicate | [vectors/02-another-device.md](vectors/02-another-device.md) |
| 3 | PUK-locked SIM → lock screen | A PUK-locked SIM | No | 439921166 – Won't Fix (NSBC); 444763720 – Duplicate | [vectors/03-puk-sim.md](vectors/03-puk-sim.md) |

Additional entry vectors into the same state exist. They were not submitted to
Google and are not part of this release; they will be published here at a later
date.

**Impact**

- [Supply-chain attack scenario](impact/supply-chain.md): pre-setup implants, sealed devices, callback PoC, and why the risk has grown since 2025
- [Carrier-lock persistence](impact/carrier-lock.md): full steps
- [Partial FRP bypass](impact/partial-frp.md): full steps
- [Prepaid carrier setup lockouts](impact/prepaid-lockouts.md)

**Disclosure**

- [Timeline](disclosure/timeline.md)
- [Reproduction history](disclosure/reproduction-history.md): what happened each time Google said it couldn't reproduce
- [The closed reports](disclosure/closed-reports.md): the two Duplicate closures and the NSBC closure, and the responses to each

---

## Background

Android's Setup Wizard is the first thing a user sees on a new or reset device.
Until it completes, the platform treats the device as unprovisioned: the launcher
is hidden, ADB is blocked, and carrier/enterprise configuration (for example,
`com.google.android.apps.work.oobconfig`, "Device Setup") has not been applied.
The protection assumes that the only way out of the Setup Wizard is to finish it.

Each vector below breaks that assumption through a different, legitimate feature
of the setup flow, and all of them land in the same place.

## The shared root cause: the pre-provisioned state

Every vector ends with the attacker having **interactive access to the device
while it is still marked unprovisioned**:

| Setting | Table | Value in this state |
|---|---|---|
| `user_setup_complete` | secure | `0` |
| `device_provisioned` | global | `0` |

In this state:

- APKs can be installed (via Chrome downloads or the Files/Storage tile from USB).
- Installed apps can run, keep running, and survive a reboot.
- The Setup Wizard can be uninstalled for the current user, or its activities
  launched directly, exposing Pixel Launcher.
- System app settings (network access, storage, permissions) can be changed
  before carrier/enterprise configuration has been fetched.
- On reboot the device goes back to a normal-looking "Welcome" / "Hello" screen,
  and **the Setup Wizard gives no warning that the device has been modified**.

The individual vectors are the doors; this state is the room they all open into.
Fixing one door leaves the rest open, which is why I'm treating them as a single
issue.

---

## What can be done from the pre-provisioned state

All of these are interchangeable across vectors:

| Capability | Demonstrated in |
|---|---|
| Install and run arbitrary APKs before setup | V1, V2, V3 |
| Reach Pixel Launcher without completing setup | V1, V2, V3 |
| Apps survive reboot back to a clean-looking "Hello" screen | V3 + [callback PoC](impact/supply-chain.md#callback-poc-supply-chain-scenario) |
| Apps hidden in Private Space with an attacker-chosen password | V2 |
| Install a work profile / device owner via a third-party DPC | V1, V2 |
| Make the Setup Wizard complete itself | V1 (TestDPC), V2 (activity launch) |
| Persistent carrier-lock circumvention | V2 ([full steps](impact/carrier-lock.md)); a shorter variant via V1 |
| Enter Repair Mode (DSU, device-owner affiliated, ADB available) | V1 |
| Partial FRP bypass on an FRP-locked device | V3 |
| Bypass prepaid carrier setup lockouts | V1 ([details](impact/prepaid-lockouts.md)) |

Google's own testing (comment #31, November 2026) confirmed the escape to Chrome,
app installation and Repair Mode access. It found that carrier SIM locks
remained enforced, which differs from my results; see
[Carrier-lock persistence](impact/carrier-lock.md).

---

## OEM scope

I have been testing this since 2024, across Android 14 through 17. Results differ
by vendor because each OEM ships its own Setup Wizard and Quick Settings.

| OEM | V1 – EMM QR | V2 – Another device | V3 – PUK SIM | Notes |
|---|---|---|---|---|
| Google Pixel | Yes | Yes | Yes | All vectors |
| Samsung (One UI 7, One UI 8) | Yes | Yes | | Further Samsung-specific findings are not part of this release |
| Motorola | Yes | Yes | Yes | |
| TCL | Yes | | Yes | |
| OnePlus | Yes | | | |
| Sony | Yes | | | |
| Nothing | Yes | | | |
| Oppo | Yes | | | |

A blank cell means the combination is not covered in this release. It does not
mean the device is unaffected.

**V1 (the EMM QR vector) reproduced on every device I tested that offers QR
provisioning.** The QR enrollment flow and its failure page are part of Android's
shared device-policy provisioning code, not OEM code. I therefore expect it to
affect any Android device that supports EMM QR enrollment, whoever makes it.

**Google's statement on scope.** In its review of this write-up, Google
attributed the escape to Chrome to the Help & Feedback share flow reachable from
the provisioning error screen, rather than to Setup Wizard provisioning code
alone, "which is why it reproduces across GMS-certified Android devices." Google
did not say which devices it tested beyond the Pixel.

See also [Prepaid carrier setup lockouts](impact/prepaid-lockouts.md).

---

## Impact

- **Supply chain / resale:** see [Supply-chain attack scenario](impact/supply-chain.md).
  A device can be pre-loaded by anyone who handles it before its first owner,
  including sealed stock, and still look factory-fresh.
- **Prepaid lockouts:** carrier setup lockouts on prepaid devices can be removed ([details](impact/prepaid-lockouts.md)).
- **Carrier and financing controls:** in my testing, carrier SIM locks used to
  enforce device financing can be circumvented without unlocking the bootloader
  or using root. Google reports that SIM locks remained enforced in its testing.
- **Lost/stolen devices:** Vector 3 gave substantial use of an FRP-locked device
  without the owner's credentials (partial bypass; GMS stays locked). Tested on
  BP2A.250805.005 in August 2025.
- **Enterprise:** EMM/zero-touch assumptions about what can run before enrollment
  don't hold.

**No root, bootloader unlock, ADB or developer options are needed for any entry
vector.** The bootloader stayed locked throughout.

**Vendor severity:** Google rated ticket 434909818 **Moderate**. Its stated
reason (comment #31) is that the issue requires physical access before setup and
"only allows running standard apps." In comment #13 on that ticket I
cross-referenced the other three reports and explained how they connect. Google
did not say whether its rating covers them. I'm reporting the rating as given,
not disputing it. This disclosure is for
awareness, not to suggest an emergency.

---

## Tested builds

| Device | Build | Vectors | Date tested |
|---|---|---|---|
| Pixel 9 Pro (AT&T locked) | `BP2A.250705.008` | V1 | 2025-07-29 |
| Pixel 9 Pro (AT&T locked) | `google/caiman/caiman:16/BP2A.250805.005/13691446:user/release-keys` | V1, V2, V3 | 2025-08 / 2025-09-11 |
| Pixel 9 Pro | `google/caiman/caiman:16/BP3A.250905.014/13873947:user/release-keys` | V3 (Modes tile route) | 2025-09-15 |
| Pixel 9 Pro | `google/caiman/caiman:16/BP3A.251005.004.B1/14042072:user/release-keys` | V3 + callback PoC | 2025-10-17 |
| Pixel 9 Pro | QPR2 Beta 1 `BP41.250725.006` | V3 | 2025-08-22 |
| Pixel 10 Pro XL (unlocked) | `google/mustang/mustang:16/BD3A.250721.001.B7/13955164:user/release-keys` | V1 | 2025-09-11 |
| Pixel 10 Pro XL | `CP1A.260505.005` | Quick Settings reached before setup (video sent on 438558569) | 2026-06-02 |
| Galaxy S23 Ultra | One UI 7 | V1 | 2025-08-06 |
| Galaxy S25 | One UI 7 | V1 | 2025-08-06 |
| Galaxy Z Flip 7 | One UI 8 | V1 | 2025-09-11 |
| Pixel 11 Pro Fold (retail) | Android 17 launch build (CD1A.260618.001 series) | V1 | 2026-11 |
| Galaxy Z Fold 8 (retail, SM-F976U) | `CP2A.260605.016.F976USQU1AZFW` | V1 | 2026-11 |

Motorola, TCL, OnePlus, Sony, Nothing and Oppo results are summarised in
[OEM scope](#oem-scope).

---

## Mitigations and recommendations

**For buyers of new, used or refurbished devices**
- Factory-reset the device **yourself** before first use, even if it arrives
  sealed or "freshly reset". A pre-setup app survives a reboot but not a factory
  reset.
- Install all available system updates straight after setup. A boxed device is
  only as patched as its build date.
- After setup, check **Settings → Apps → See all apps** (show system apps),
  **Settings → Security & privacy → Private space**, and **Settings → Passwords &
  accounts / Work profile** for anything you didn't add.

**For resellers, refurbishers and enterprise IT**
- Treat "device is at the Welcome screen" as **not** proof of a clean device.
- Factory-reset devices on receipt and before issuing them, and verify the app
  inventory after enrollment.

**For platform vendors (suggested fixes)**
- Don't allow share sheets, browsers or other intent targets from failure or help
  screens reachable before provisioning.
- Don't allow a lock screen, or Quick Settings tile editing, while
  `device_provisioned=0`.
- Block package installs from all sources until provisioning completes, or have the
  Setup Wizard detect and flag user-installed packages present at first run.
- Fail closed when carrier/enterprise configuration (oobconfig) can't be fetched.
- Don't allow Repair Mode to be started before provisioning completes.

---

## Vendor response

**November 25, 2026 (comment #29).** Google rated the report Moderate and said it
would be passed to the feature team, with remediation possibly in an upcoming
release and no further updates. The ticket was closed as Won't Fix (Infeasible).

**November 26, 2026 (comment #31).** After I told Google I would publish, it
replied with a clarification and its own test results:

- **Status:** the Won't Fix (Infeasible) status does not mean the report was
  rejected. It was accepted as a Moderate severity issue and sent to engineering
  to address in a potential future release. Google closes the external ticket
  after assessment because Moderate issues have no fixed timeline or ongoing
  status updates.
- **Google's testing:** its recent testing confirmed the Setup Wizard escape to
  Chrome, app installation and Repair Mode access. Carrier SIM locks remained
  enforced in that testing.
- **Severity reasoning:** the issue requires physical access before setup and
  only allows running standard apps.
- **Fix:** no timeline.
- **Disclosure:** Google said it does not grant or deny permission to publish,
  and asked when and where I planned to publish and to review a draft for
  technical accuracy.

I had already published the write-up and posted a notice to the Full Disclosure
mailing list that day. I set the repository to private so Google could review
it, gave Google a copy on the ticket, and made it public again on December 1,
2026.

**November 2026 (review of this write-up).** Google described the timeline and
mitigation steps as clear and asked me to consider some clarifications. The ones
recorded in this write-up:

- **Its carrier-lock test** was on a carrier-locked Pixel 8 running Android 17,
  using the EMM QR → Chrome → TestDPC work profile route. I have never tested or
  reported a Pixel 8. See [Carrier-lock persistence](impact/carrier-lock.md).
- **The `oobconfig` crash log** is from a build that predates the fixes Google
  cites (Android 16 QPR1 and CVE-2026-0118).
- **Ticket ID 438741559** is an internal reference for my own report 438558569.
  See [closed reports](disclosure/closed-reports.md).
- **Component:** Google attributes the Vector 1 escape to the Help & Feedback
  share flow on the provisioning error screen.
- **Remediation:** Google states that the Help & Feedback share flow issue is
  actively assigned to its engineering team for a future update, with no public
  timeline. That flow is the route used by Vector 1. Google's reply did not
  address Vectors 2 and 3.

On the primary ticket the Android Security Team answered every status request,
and I appreciate that. My final replies on the closed tickets (438558569 and
439921166) went unanswered. I kept all of these reports confidential for the
full review period.

Full history: [timeline](disclosure/timeline.md) · [reproduction history](disclosure/reproduction-history.md) · [the closed reports](disclosure/closed-reports.md)

---

## Credit

Discovered and reported by **Major Johnson IV**.

If you reference this research, please credit the author and link back to this
repository.

Licensed under [CC BY 4.0](LICENSE.md).
