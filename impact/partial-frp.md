# Partial FRP bypass (full steps)

From ticket 439921166. Tested on an FRP-locked, AT&T-locked Pixel 9 Pro,
BP2A.250805.005 (August 2025). These are the steps as reported for that build.
From BP3A the Quick Settings edit screen used in Stage 1 is no longer offered;
see [Vector 3](../vectors/03-puk-sim.md) for the Modes-tile route into Settings.

**"PUK action"** below means: insert the PUK-locked SIM, wait for the lock screen,
remove the SIM. Repeat it whenever the device drops back to the Setup Wizard.

**Stage 1 – Quick Settings**
1. At "Welcome", do the PUK action.
2. Pull down the shade → Quick Settings → **Edit**.
3. Add the tiles **Focus mode** (Digital Wellbeing), **Song Search**,
   **Data Saver** and **Storage**.

**Stage 2 – Restrict system apps**
1. Turn on **Battery Saver** → **Extreme**.
2. Turn on **Data Saver**.
3. Turn on **Focus Mode** and select every listed app.

**Stage 3 – Reach Settings**
1. Tap **Song Search** and approve the prompts to un-pause it (Digital Wellbeing
   and Battery Saver). It opens Google Search.
2. Search for any business with a phone number and tap **Call**. The Dialer opens.
3. Do the PUK action again if needed, and turn on Airplane Mode.
4. In the Dialer: Settings → **Flip to Shhh**. Android Settings opens with the
   search bar available.

*On QPR2 Beta 1 (BP41.250725.006) this is shorter: Modes tile → settings →
Create your own mode → Flip to Shhh → Settings search.*

**Stage 4 – Change system state** (each via Settings search, in order)
1. **Wallpaper & style:** add a Camera shortcut to the lock screen.
2. **Special app access:** in every sub-menu, turn off access for every app.
3. **Date & time:** turn off automatic time; set the year to 2100.
4. **Encryption & credentials:** Clear credentials.
5. **App pinning:** turn on; turn on "Lock device when unpinning"; switch the
   unpinning security between Swipe and None three times, ending on **None**.
6. **Date & time:** turn automatic time back on.
7. **Default apps:** set the default home app to the launcher.
8. **Storage → Apps:** Show system, sort by name, and **Clear storage** for every
   app.

**Stage 5 – Launcher**
1. Search **Back up or copy data** and choose the data-transfer option. Pixel
   Setup relaunches and may crash or hang; repeat if needed.
2. Continue through the transfer screens. When the navigation bar appears, swipe
   up.

**Result:** full launcher access on an FRP-locked device. All non-GMS apps work,
Chrome can sign in to a Google account, and any SIM is accepted. **Limit:**
Google Mobile Services apps (Play Store, Gmail) redirect to the previous owner's
PIN prompt, which is why Google classed this as a partial bypass.

---

[← Back to overview](../README.md)
