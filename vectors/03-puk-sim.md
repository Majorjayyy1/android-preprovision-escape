# Vector 3 – PUK-locked SIM → lock screen → Quick Settings

**Google tickets:** 439921166, closed **Won't Fix (Infeasible)** as NSBC ("not a
full FRP bypass"), and 444763720, closed as **Duplicate**. Full account:
[the closed reports](../disclosure/closed-reports.md).
**Component:** SIM PUK lock screen during setup / Keyguard

**Summary:** Inserting a PUK-locked SIM during setup brings up the lock screen.
After the SIM is removed, the lock screen remains, and the notification shade and
Quick Settings can be opened. **No internet connection is needed**, which makes
this the least visible way to install a pre-setup app.

**Steps to reproduce (to entry)**

1. PUK-lock any SIM (enter the wrong SIM PIN repeatedly on any phone).
2. At "Welcome", insert the PUK-locked SIM and wait for the lock screen.
3. Remove the SIM. The lock screen stays.
4. Pull down the shade, then Quick Settings → **Edit** → add the **Storage** tile.
5. Install APKs from USB through the Storage tile.

**Route on BP3A builds (ticket 444763720, BP3A.250905.014)**

From BP3A the full Quick Settings edit screen is no longer offered here, but the
**Modes** tile still is:

1. At "Welcome", insert the PUK-locked SIM. When the PUK screen appears, remove
   the SIM. The lock screen stays over the Setup Wizard.
2. Pull down the shade → **Modes** tile → settings.
3. **Create your own mode** → **Driving**. Back out, select Driving again, then
   exit Modes. The device returns to "Welcome".
4. Repeat steps 1–2. **Create your own mode** → **Digital Wellbeing** →
   **Flip to Shhh**.
5. The Settings search bar is now available. Search **Storage**, open the Files
   app and install APKs.
6. Uninstall Android Setup for the current user (e.g. with
   [Hail](https://github.com/aistra0528/Hail)). When the navigation bar appears,
   swipe up to Pixel Launcher.

**Demonstrated impact:**

- The same pre-provisioned launcher access as Vectors 1 and 2.
- **Partial FRP bypass on an FRP-locked device** ([full steps](../impact/partial-frp.md)): a chain of Quick Settings tiles
  and Settings deep links gives broad use of the device (launcher, non-GMS apps,
  Chrome, any SIM). Google Mobile Services sign-in still asks for the previous
  owner's PIN. Google rated this NSBC because it is not a *full* FRP bypass.
- On **QPR2 Beta 1 (BP41.250725.006)**, the Modes tile alone gave a direct route
  into the Settings search bar.

---

[← Back to overview](../README.md)
