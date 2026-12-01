# Disclosure timeline

| Date | Event |
|---|---|
| 2025-07-29 | Vector 1 reported to Google (434909818). Triaged same day. |
| 2025-07-31 | Simpler PoC added (TestDPC work-profile path) with bug report. |
| 2025-08-06 | Samsung S23 Ultra / S25 impact added. |
| 2025-08-13 | Vector 2 reported (438558569). |
| 2025-08-15 | Private Space hidden-app PoC added to 438558569. |
| 2025-08-19 | Vector 3 reported (439921166). |
| 2025-08-22 | Vector 3 reproduced on QPR2 Beta 1. |
| 2025-08-28 | 439921166 closed Won't Fix (NSBC – partial FRP). I replied that the report also covered launcher access before provisioning. |
| 2025-09-11 | Comment #7: Google could not reproduce (device forced a reset before the Invalid code page). Same day, comment #8: cause identified (original QR needs an active SIM); new repro video, fingerprints, Pixel 10 Pro XL and Z Flip 7 repros, and carrier-lock proof provided. |
| 2025-09-12 | Comment #9: Google acknowledged. Separately, 438558569 closed as duplicate of 427469428. |
| 2025-09-15 | 444763720 filed: PUK entry to the pre-provisioned launcher on BP3A.250905.014, combining the two closed reports. |
| 2025-09-17 | Comment #10: new Wi-Fi-only QR provided, removing the SIM requirement. |
| 2025-09-24 | Comment #12: Google reports it could not reproduce the carrier-lock bypass (restrictions reapplied within 20 seconds of unlock), and asks for a full walkthrough recording and the impact beyond bypassing the Setup Wizard. Comment #13: I pointed to the videos and fingerprints already on file, cross-referenced the other three tickets, explained persistence and impact, and requested a secondary review. Comment #14: Google acknowledged. Same day, 444763720 closed as duplicate of 438741559 ("previously reported by you"). |
| 2025-10-17 | Callback PoC app + video provided on latest stable build. |
| 2025-12-26 | Status request. "Still actively investigating." |
| 2026-03 | CVE-2026-0118 (A-427469428, oobconfig) published in Pixel Update Bulletin. |
| 2026-03-18 | Status request. "Still under active internal review." |
| 2026-04-02 | Google update: still triaging. |
| 2026-06-01 | Requested 438558569 be reopened. Google kept it as a duplicate and said Quick Settings access was fixed in BP3A. |
| 2026-06-02 | Sent video of Quick Settings still reachable on CP1A.260505.005. |
| 2026-07-02 | Google update: still working. |
| 2026-07-29 | One-year follow-up. Google cited complexity of carrier-locked testing; no timeline. |
| 2026-09-10 | Status request. No timeline. |
| 2026-11 | Retested on retail Pixel 11 Pro Fold and Galaxy Z Fold 8: still reproducible. |
| 2026-11-25 | Comment #29: 434909818 rated **Moderate**, closed **Won't Fix (Infeasible)**, no further updates planned. Comment #30: I told Google I would publicly disclose. |
| 2026-11-26 | Write-up published on GitHub and a notice posted to the Full Disclosure mailing list, about 16 months after the first report. |
| 2026-11-26 | Comment #31: Google clarified that the report was accepted as Moderate and that Won't Fix (Infeasible) is how it closes Moderate tickets. It said its recent testing confirmed the Setup Wizard escape to Chrome, app installation and Repair Mode access, with carrier SIM locks remaining enforced. It gave no fix timeline and asked to review the write-up for technical accuracy. |
| 2026-11-26 | Repository set to private for that review. A copy was given to Google on the ticket. |
| 2026-11 | Google's review of the write-up. It said its carrier-lock test was on a Pixel 8 running Android 17 via the TestDPC work profile route, clarified that 438741559 is an internal reference for 438558569, attributed the Vector 1 escape to the Help & Feedback share flow, and stated that this flow is assigned to engineering for a future update. |
| 2026-12-01 | Repository public again. |

See also: [Reproduction history](reproduction-history.md) · [The closed reports](closed-reports.md)

---

[← Back to overview](../README.md)
