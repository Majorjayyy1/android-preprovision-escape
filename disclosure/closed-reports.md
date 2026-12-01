# The closed reports

Three of the four reports were closed before the primary ticket (434909818) was
assessed. This page records what was said on each, by comment number. I
cross-referenced all three in comment #13 on 434909818 and explained how they
connect. Google acknowledged that comment but never said whether it treated the
closed reports as part of that ticket.

## 438558569 – "Set up using another device" (closed as Duplicate)

**What the report was about:** Setup Wizard's "Set up using another device"
feature can be used to set a lock screen before provisioning, giving access to
Quick Settings and from there the launcher. The `oobconfig` crash and the
carrier-lock result were included as one consequence of reaching that state.

| Date | Comment | What happened |
|---|---|---|
| 2025-08-13 | #1 | Report filed with three videos, a bug report and the full `oobconfig` crash log. |
| 2025-08-15 | #3 | Private Space PoC added: apps installed pre-setup stay hidden from the eventual owner. |
| 2025-09-12 | #5 | Closed as **Duplicate of 427469428**, described as an issue "previously reported by another external researcher." |
| 2026-03 | – | **CVE-2026-0118** published in the March 2026 Pixel Update Bulletin with reference A-427469428. It is described as an elevation of privilege in `oobconfig`. |
| 2026-06-01 | #6 | I asked for the ticket to be reopened. The CVE attached to 427469428 addressed `oobconfig`, while my report was about the Setup Wizard entry, which was still working. I offered fresh logs or a new PoC on the latest build. |
| 2026-06-01 | #7 | Google kept the Duplicate status. See below. |
| 2026-06-02 | #8, #9 | I replied with a video showing Quick Settings still reachable on a Pixel 10 Pro XL on **CP1A.260505.005**, and accepted the ticket status. |
| – | – | No further reply from Google. |

**Google's response in comment #7** made three points:

1. The report "is still a duplicate of a vulnerability that was already reported
   by another researcher." The bypass through "Set up using another device" and
   the access to Quick Settings tiles "in the pre-provisioned state" were said to
   be already tracked under a previous report. The ID of that report was not
   given.
2. Google acknowledged the distinction I had raised between the `oobconfig` fix
   (CVE-2026-0118) and the Setup Wizard flow.
3. Google stated that in its testing, the Quick Access menu "is no longer
   accessible on builds starting with BP3A," which addressed the bypass.

**On point 3:** BP3A did change what is reachable. The full Quick Settings edit
screen was no longer offered, which I noted myself when filing 444763720 on
BP3A.250905.014. But the state was still reachable on BP3A through the Modes
tile (444763720, September 2025), the callback PoC was recorded on
BP3A.251005.004.B1 (434909818 comment #15, October 2025), and the video I sent
the day after Google's reply (comment #9) shows Quick Settings reached on
CP1A.260505.005, a later build.

**Where this leaves the report:** the only public fix associated with the
duplicate ID is the `oobconfig` change. The Setup Wizard entry described in
438558569 has no CVE, no bulletin entry and no stated fix that held up on the
builds I tested.

## 439921166 – PUK-locked SIM (closed as Won't Fix, NSBC)

**What the report was about:** two things. A PUK-locked SIM brings up the lock
screen during setup, which gives (a) a partial FRP bypass on an FRP-locked
device and (b) access to the launcher before provisioning, the same state as the
other two reports.

| Date | Comment | What happened |
|---|---|---|
| 2025-08-19 | #1 | Report filed with three videos. |
| 2025-08-22 | #3 | Reproduced on QPR2 Beta 1 (BP41.250725.006) with a shorter route into Settings. Video added. |
| 2025-08-28 | #5 | Closed as **Won't Fix (Infeasible)**: "NSBC (Not Security Bulletin Class) due to not demonstrating a full FRP bypass." Logged for potential remediation in a future version. The message said to submit a new report if I believed the closure was an error. |
| 2025-08-28 | #6 | I replied that the partial FRP bypass was not the only thing reported, quoting the report's own text on launcher access before provisioning and its link to 434909818 and 438558569. |
| – | – | No reply. The closure message states that closed reports are no longer monitored. |

The closure addressed the FRP half of the report. The pre-provisioning half was
not assessed on this ticket. I filed the new report the closure message invited
as 444763720, below.

## 444763720 – PUK entry to the pre-provisioned launcher (closed as Duplicate)

**What the report was about:** a combined report filed after the two closures
above. It stated plainly that it joined the PUK entry vector (439921166, closed
on the FRP question) to the pre-provisioned launcher state (438558569, closed as
a duplicate of a different entry vector), and gave new steps for the then-current
build, BP3A.250905.014.

| Date | Comment | What happened |
|---|---|---|
| 2025-09-15 | #1 | Report filed with video, on `google/caiman/caiman:16/BP3A.250905.014/13873947:user/release-keys`. |
| 2025-09-24 | #3 | Closed as **Duplicate of 438741559**, described as "a duplicate of an issue previously reported by you." |

The ID 438741559 is not the tracker ID of any report I filed (434909818,
438558569, 439921166). The closure did not say which of my reports it referred
to. The same day, I cross-referenced this ticket in comment #13 on 434909818.

In its review of this write-up in November 2026, Google clarified that
438741559 is an internal tracking reference for my own report 438558569. The
chain is therefore: 444763720 (PUK entry, filed on BP3A) was closed as a
duplicate of 438558569 ("Set up using another device"), which was closed as a
duplicate of 427469428 (CVE-2026-0118, `oobconfig`).

## Summary of the four tickets

| Ticket | Subject | Outcome |
|---|---|---|
| 434909818 | EMM QR failure → Chrome; comment #13 cross-references the other three | Accepted as Moderate; ticket closed Won't Fix (Infeasible), 2026-11-25 |
| 438558569 | "Set up using another device" | Duplicate of 427469428 (another researcher), 2025-09-12 |
| 439921166 | PUK-locked SIM; partial FRP | Won't Fix, NSBC, 2025-08-28 |
| 444763720 | PUK entry to pre-provisioned launcher on BP3A | Duplicate of 438741559 (Google's internal reference for 438558569), 2025-09-24 |

---

[← Back to overview](../README.md)
