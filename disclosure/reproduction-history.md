# Reproduction history

Whether Google could reproduce the issue came up repeatedly. This is what
happened on ticket 434909818, by comment number.

**Comment #7 (Sep 11, 2025): Google could not reproduce.**
Google reported that at the "Getting ready for work setup..." page, the device
forced a reset instead of reaching the Invalid code page, so Chrome was never
reached. They asked for updated steps, the device fingerprint, and a recording
from a second device proving the test phone was carrier locked before the reset.

**Comment #8 (Sep 11, 2025): cause identified, everything requested supplied.**
The original QR needs an active cellular connection to reach the Invalid code
page. Without a SIM, enrollment fails earlier and the Setup Wizard forces a
reset, which is exactly what Google described. The same day I provided:
- A new recording of the full repro on a Pixel 9 Pro on a newer build
  (`google/caiman/caiman:16/BP2A.250805.005/13691446:user/release-keys`)
- A repro on a carrier-unlocked Pixel 10 Pro XL
  (`google/mustang/mustang:16/BD3A.250721.001.B7/13955164:user/release-keys`)
- A repro on a Samsung Galaxy Z Flip 7
- The requested carrier-lock proof: a second-device recording of another
  carrier's SIM being rejected, plus a screenshot showing OEM unlocking
  unavailable

**Comment #9 (Sep 12, 2025):** Google acknowledged and said the team would
review it.

**Comment #10 (Sep 17, 2025): SIM requirement removed.**
To take the SIM out of the equation entirely, I made a new provisioning QR that
reaches the Invalid code page over **Wi-Fi only**. With this QR, the tester only
has to connect to Wi-Fi when prompted.

**Comment #12 (Sep 24, 2025): the question moved to the carrier lock.**
After the Wi-Fi QR, Google's next message did not report any problem reaching the
Invalid code page or Chrome. It describes restarting the device, waiting 60
seconds, turning off Airplane Mode and unlocking the device. Those are the steps
that come *after* the escape, from the work-profile path in comment #3.

What Google said it could not reproduce this time was the carrier-lock bypass:
in its test, carrier restrictions applied again within 20 seconds of unlocking.
It asked three things:

1. Whether, in my experience, the device was usable without carrier-lock
   restrictions at that point.
2. If not, what the impact of bypassing the Setup Wizard this way was.
3. If so, for a full walkthrough screen recording showing a carrier-locked device
   staying unlocked, with an updated fingerprint if needed.

**Comment #13 (Sep 24, 2025): my answer.**
- **On 1:** yes. I stated that the device stays usable without carrier-lock
  restrictions across reboots, with Spectrum, T-Mobile and Google Fi SIMs
  tested, and that this comes from changes made in the pre-provisioned state that
  crash Device Setup (`oobconfig`). The crash logs were already on file in
  438558569.
- **On 2:** I listed the impact beyond the Setup Wizard itself: arbitrary app
  installs before setup, apps hidden in other users, profiles or Private Space,
  work-profile persistence, carrier and financing circumvention, and
  supply-chain risk.
- **On 3:** I did not record a new walkthrough. I pointed to the videos and
  fingerprints already attached to this ticket and to the three cross-referenced
  tickets (438558569, 439921166 and 444763720, the last on the then-current
  build BP3A.250905.014), and offered to help with reproduction.

I also asked for the report to be escalated for a secondary review.

**Comment #14 (Sep 24, 2025):** Google acknowledged the additional information
and said it would be reviewed.

**After comment #13: no further requests.**
From that point until the ticket closed 14 months later, Google did not again
report being unable to reproduce anything, did not repeat the request for a
recording, and did not ask for anything else. It also never said whether comment
#13 answered its questions. On October 17, 2025 (comment #15) I added the callback
PoC app and its video on my own initiative.

Later updates cited the complexity of the report: on July 29, 2026 (comment #26)
Google said the assessment was taking longer than usual "because of the
complexity of the report and the need to test on specific carrier-locked
devices." On November 25, 2026 the report was rated **Moderate** and closed.

**Comment #31 (Nov 26, 2026): Google confirms the escape.**
After I gave notice of disclosure, Google stated its test results for the first
time. Its recent testing confirmed:

- the Setup Wizard escape to Chrome
- app installation
- Repair Mode access

In the same testing, carrier SIM locks remained enforced. That is the one part
of the report Google says it did not reproduce, and it matches the question it
raised in comment #12. My own results on the carrier lock are on the
[carrier-lock page](../impact/carrier-lock.md).

Google later said, in its review of this write-up, that this test was run on a
carrier-locked Pixel 8 running Android 17 using the EMM QR → Chrome → TestDPC
work profile route. I have never tested or reported a Pixel 8, and that route is
the simpler of the two on the carrier-lock page.

---

[← Back to overview](../README.md)
