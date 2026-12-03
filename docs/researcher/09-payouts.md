# Payouts

### 1. Where you get paid

**Payouts** is your personal earnings page. It combines both sources of income:

- **Bug Bounty** — a reward per verified finding on a paid program.
- **Pentest engagements** — your researcher payout per engagement.

It tracks each payout from verification to payment and lets you download invoices. Statuses are view-only for researchers.

### Navigation

Click **My Payouts** in the sidebar (or **Settings → Payouts**).

---

### 2. Earnings summary

![Payouts — Total Earned / Pending / Total Payouts tiles above the payouts table.](../images/V2_Images/res_payouts.png)

| Tile | Meaning |
|------|---------|
| **Total Earned** | Sum of payouts that have been paid. |
| **Pending** | Sum of payouts not yet paid (excluding rejected ones). |
| **Total Payouts** | Number of payout records. |

Use the tabs **All**, **Bug Bounty**, and **PTaaS** (each with a count) to filter the table.

---

### 3. The payouts table

| Column | Meaning |
|--------|---------|
| **Source** | **BB** (Bug Bounty) or **PT** (pentest). |
| **Description** | The finding title and ID (with severity and program), or the engagement title and Project ID. Click it for the payout detail page. |
| **Amount** | The payout amount and currency. |
| **Days Left** | For pentest payouts, the days left in the 7-day buffer period, with the eligible date; **Eligible** once reached; "—" after payment. |
| **Status** | The current status (see below), with the approval date once approved. |
| **Invoice** | The invoice number with a download link once the payout is approved; **After approval** before that. |

---

### 4. Payout statuses
**Disbursement schedule:** payouts are processed manually by SecurityBoat on the **1st** and **15th** of every month. A payout that completes the 7-day buffer is considered for the next of these dates.


```mermaid
flowchart LR
    P([Verified / Pending approval]) --> A([Approved by SB Admin])
    A --> PI([Payment Initiated])
    PI --> TA([Transaction Approved])
    TA --> PD([Payment Done])
    PD --> T([TDS])
```

| Status | Meaning |
|--------|---------|
| **Verified** *(Bug Bounty)* | Your finding is verified and the reward is waiting for approval. On Self-Managed programs the client approves first, then SecurityBoat. |
| **Pending approval** *(Pentest)* | The payout is waiting for SecurityBoat's approval. Pentest payouts have a **7-day buffer period** before they become eligible. No payout is processed during the buffer. After it ends, an SB Admin reviews the payout and includes it in the next disbursement date. |
| **Approved by SB Admin** | Approved. Your invoice can be downloaded. |
| **Payment Initiated** | SecurityBoat has started the payment on a disbursement date (1st or 15th of the month). |
| **Transaction Approved** | The bank transaction is approved. |
| **Payment Done** | You have been paid. |
| **TDS** | Tax deducted at source (10%) has been recorded against the payout. TDS is deducted in the month **after** the disbursement month. The row shows *"TDS will be credited"* — the TDS amount is credited to you on the date SecurityBoat communicates. |
| **Rejected** | The payout was rejected. Check the payout detail page or contact SecurityBoat. |

> **Before you can be paid:** complete your **bank details** in **Settings → Account** and finish **Identity Verification**.

---

### Best practices

- **Complete Identity Verification and bank details early.**
- **Download invoices** for your tax records as soon as they are available.

---

### Troubleshooting

| Symptom | Cause / Fix |
|---------|-------------|
| **"No payouts yet"** | You have no verified paid findings or completed pentest payouts yet. |
| **Invoice shows "After approval"** | The payout is not approved yet. |
| **Pentest payout shows days left** | The payout is still in its 7-day buffer period. |
| **Eligible but not paid yet** | Eligible payouts are reviewed by an SB Admin and paid on the next disbursement date (1st or 15th). |
| **Payment delayed** | Check your bank details and that your identity is **Verified**. |

---

← Previous: [Findings](07-findings.md) | Next: [Identity Verification →](10-verification.md)
