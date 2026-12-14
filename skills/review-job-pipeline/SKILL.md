---
name: review-job-pipeline
description: Review a retailer's 123STC jobs - what changed since a time, and what needs attention. Use when the user asks what happened on their jobs since yesterday, this week or a date, wants a morning or weekly summary, asks which jobs are stuck, which claims have an open RFI or were rejected, which jobs were paid, or which installs are coming up.
---

# Review the 123STC job pipeline

Give the user a short, scannable picture of their jobs: what changed, and what needs them. Read only: this skill never creates or changes a job. Uses the 123STC connector's tools: `whoami`, `choose_organisation`, `list_jobs` and `get_job`.

## 1. Know the organisation

Call `whoami`. If `organisation` is null, ask which of the `available` organisations to review, then call `choose_organisation`. Name the organisation at the top of the summary.

## 2. Pick the window

- If the user names a time ("since Monday", "this week"), use it.
- Otherwise use the start of the previous business day.
- 123STC retailers are in Australia. Use the user's time zone if you know it; otherwise use Sydney time and say so. `updatedSince` needs a full timestamp with offset, for example `2026-11-09T00:00:00+11:00`.

## 3. Fetch the jobs

**What changed:** call `list_jobs` with `updatedSince`. This returns only jobs whose status, claim or payment changed after that time, oldest change first. Keep passing `nextCursor` back as `cursor`, with the same `updatedSince`, until it is null.

**What needs attention:** call `list_jobs` without `updatedSince` (newest first) and follow `nextCursor`. Stop after about 500 jobs and tell the user the review covers the most recent ones only.

## 4. Sort what you found

Each job has `status`, `bookedInstallDate`, `installation` dates and `claims` with `solar`, `battery` and `bess` sides. A side is null when the job has no claim on it yet.

**Needs the retailer now**

- Claim side `RFI_OPEN`: 123STC's claim reviewers have asked for more information or replacement evidence. Most urgent: the claim waits until the retailer answers it in 123STC.
- Claim side `REJECTED` (by 123STC's review or by the Clean Energy Regulator), or job status `REJECTED`.
- Job status `SIGNOFF_COMPLETE`: every declaration is signed and the job is waiting for the retailer to complete it (submit it for payment) in 123STC.
- `DRAFT` job with a booked install date in the next 7 days.
- `DRAFT` job with a booked install date in the past and no installation date: the install may have happened without being recorded, or the booking may need moving.

**Moving along** (in the "what changed" list only)

- Job moved to `INSTALLATION_COMPLETE` or `COMPLETED`. `COMPLETED` means submitted for payment, not that the install just finished.
- Claim side moved to `SUBMITTED` or `ACCEPTED`. `SUBMITTED` covers the whole time a claim is in review and lodged with the regulator, so a side can stay `SUBMITTED` until it is paid.
- Claim side `PAID`: give `paidDate`, and `paidAmount` and `paidGst` when they are not null.

## 5. Write the summary

- Lead with one line of counts, for example "4 need you, 11 moved along, 2 paid".
- Then one short table per group: reference, retailer job number, what it is or what changed, and the next action. Show booked dates as dates, not times.
- Order "needs the retailer now" by urgency: RFIs first, then rejections, then installs coming up.
- Leave out homeowner email and phone unless the user asks for them.
- If nothing changed, say so in one line.

## What this review cannot see

- **Installers:** `list_jobs` does not say whether a job has an installer. Do not say a job is missing one. If the user asks, they can check it in 123STC.
- **Why a claim has an RFI or was rejected:** the connector gives status only. Point the user to the job's claim in 123STC for the reviewer's message.
- **Payment amounts:** null for roles that may not see payments in 123STC. Then show status and date only and say amounts are hidden for their role.

Offer to explain any single job in more detail. Use `get_job` with its reference.
