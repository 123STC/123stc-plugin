---
name: explain-stc-claims
description: Explain where a 123STC job and its certificate claims stand - status, solar and battery STCs, BESS PRCs, payment - and what to do next. Use when the user asks about one job by its STC- reference or their own job number, asks why a job has not been paid, what a status or RFI means, how many STCs or PRCs a job has, or asks what STC, PRC, SRES, PDRS or CER mean.
---

# Explain a job's STC and PRC claims

Explain one job in plain words: where it is, what each claim side is doing, and the next step for the retailer. Read only. Uses the 123STC connector's tools: `whoami`, `choose_organisation` and `get_job`.

## 1. Find the job

Call `whoami`. If `organisation` is null, ask which organisation, then call `choose_organisation`.

Call `get_job` with what the user gave you: the 123STC reference (such as STC-01042), the retailer's own job number, or the id. If the reply lists several jobs sharing that job number, show their references and ask which one. If it is not found, say so and offer to look in another of the user's organisations.

## 2. Explain the job status

| `status` | Say |
|---|---|
| `DRAFT` | The job is set up and waiting for the install and its paperwork in 123STC. |
| `INSTALLATION_COMPLETE` | Installed. The paperwork, including the signed declarations, is still being finished in 123STC. |
| `COMPLIANCE_PASSED` | Compliance checks passed. Rarely seen: most jobs go straight from installed to declarations signed. |
| `SIGNOFF_COMPLETE` | Every declaration is signed. The retailer now completes the job in 123STC to submit it for payment. |
| `COMPLETED` | The retailer has submitted the job for payment. This does not mean the install just finished. |
| `REJECTED` | The job was rejected. The reason is in 123STC. |

Add `statusChangedAt` as "since <date>". Give booked dates from `bookedInstallDate` and actual install dates from `installation` (null until installed).

## 3. Explain each claim side

`claims` has up to three sides. A side is null when the job has no claim on it, or has not been submitted yet. Explain only the sides that apply to the job's `systemType`.

- **`solar`**: STCs under the Small-scale Renewable Energy Scheme (SRES) for the solar panels.
- **`battery`**: STCs under the SRES for the home battery.
- **`bess`**: PRCs (peak reduction certificates) under the NSW Peak Demand Reduction Scheme (PDRS) for the same battery. It is a separate claim that can sit alongside the battery's STC claim and is paid separately.

For each side:

| Side `status` | Meaning and next step |
|---|---|
| `SUBMITTED` | Submitted and in progress: being reviewed by 123STC or lodged with the Clean Energy Regulator (CER). Nothing for the retailer to do. A side can stay here until it is paid. |
| `RFI_OPEN` | 123STC's reviewers have asked for more information or replacement evidence. **The claim waits until the retailer answers it in 123STC.** Say this first. |
| `ACCEPTED` | Accepted. Payment comes next. |
| `REJECTED` | Rejected by 123STC's review or by the CER. The reason is on the claim in 123STC. |
| `PAID` | Paid on `paidDate`. |

`stcCount` is the number of certificates on that side: STCs for solar and battery, PRCs for BESS. It may be null before it is set.

## 4. Explain payment

- `paidAmount` is what was paid to the retailer for that side, excluding GST, after any offset deducted at payment.
- `paidGst` is the GST on top. It is only more than zero when the owner gave an ABN.
- When the side is `PAID` but both are null, the user's role does not show payment amounts in 123STC. Say so. Do not guess an amount.

## 5. Give one next step

End with the single most useful action, for example "Answer the RFI on the battery claim in 123STC", "Complete the job in 123STC to submit it", or "Nothing to do. It is with the regulator."

## Rules

- Only explain what the job data shows. The connector does not give the reason for an RFI or rejection, the installer, or the full claim history. Send the user to the job in 123STC for those.
- Do not estimate certificate numbers, certificate prices or payment dates. These depend on things the connector does not show.
- Mention homeowner email or phone only if the user asks.
