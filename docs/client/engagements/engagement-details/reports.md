## Reports

![Reports tab — engagement report with its status badge and review actions.](../../../images/V2_Images/client_engagement_reports.png)

---

The Reports tab is where you review and receive the engagement's deliverable — the penetration test report. Your team signs the report off first, then SecurityBoat completes a final review and releases it for download.

---

### 1. The report approval lifecycle

```mermaid
flowchart LR
    D([Draft]) -->|testing team submits| IR([In review])
    IR -->|you: Approve report| CA([Client Approved])
    IR -->|you: Request changes| RJ([Rejected])
    RJ -->|revised and resubmitted| IR
    CA -->|SecurityBoat: Mark Final| F([✓ Final])
    CA -->|SecurityBoat sends back| RJ
    F -->|after retest| PR([✓ Post-Retest Final])
```

| Status | What it means for you |
|--------|------------------------|
| **Draft** | The testing team is writing the report. You can preview the current version. |
| **In review** | The report is ready for **your** review. Client Admin or Client TPM approves it or requests changes. |
| **Rejected** | Changes were requested. The testing team revises and resubmits it. |
| **Client Approved** | You approved the report. SecurityBoat is completing its final review. |
| **✓ Final** | The report is released — **you can now download the PDF**. |
| **✓ Post-Retest Final** | The report was re-issued after a retest confirmed your fixes. Also downloadable. |

A coloured badge at the top of the Reports tab always shows the current status, and a banner tells you what happens next.

---

### 2. What you can do

| Action | Client Admin | Client TPM | Client Viewer |
|--------|:---:|:---:|:---:|
| **Preview the report** | ✅ | ✅ | ✅ |
| **Approve report** (while In review) | ✅ | ✅ | ❌ |
| **Request changes** (while In review) | ✅ | ✅ | ❌ |
| **Download the PDF** | ✅ (Final / Post-Retest Final) | ✅ (Final / Post-Retest Final) | ✅ (Final / Post-Retest Final) |

---

### 3. Reviewing the report (Client Admin / Client TPM)

When the report reaches **In review**, you are notified and the tab shows:

> ⏳ *Ready for your review, sent (time). Approve the report or request changes.*

1. Read the inline preview: executive summary, scope, findings, and recommendations.
2. Choose one:
    - **Approve report** records your approval and sends the report for SecurityBoat's final review. The download unlocks once that review is complete.
    - **Request changes** sends the report back to the testing team with your feedback.
3. In the dialog, enter a **Description of Changes** (at least 5 characters). This is your approval note or the changes you want. It is recorded in the report's document-control history.

After you approve, the tab reads:

> ✓ *You approved this report. SecurityBoat is completing the final review. The download will unlock once that is done.*

If a report waits for review for more than 3 days, your team and your TPM receive a reminder.

---

### 4. Downloading the final PDF

Once the report reaches **✓ Final** or **✓ Post-Retest Final**, the tab reads *"✓ Final (time) — the report is ready to download."*

1. Open the **Reports** tab.
2. Click **Download PDF**.

> **Report title:** every report has a title, and the scheduled month and year are added to it automatically (for example *"— Oct — 2026"*).

> **Post-Retest Final:** after you remediate findings and they are retested, SecurityBoat may re-issue the report as Post-Retest Final. It confirms which findings were resolved and is the authoritative post-remediation record.

---

### 5. CERT-In and CREST audits
Some engagements are run as a **CERT-In** audit, a **CREST** assessment, or both. The engagement title usually says so, for example *"Trade Finance Platform CERT-In + CREST Audit"*. SecurityBoat turns this on when the engagement is set up. You do not need to do anything to enable it.

| Term | What it means |
|------|---------------|
| **CERT-In** | India's national cyber-security agency. A CERT-In audit ends with a **Safe-to-Host certificate**, which states that the application was tested and can be hosted publicly. |
| **CREST** | An international body for penetration-testing standards. A CREST engagement ends with a **Sign-Off and Attestation** letter at the back of the report. |

The review and approval steps in sections 1 to 4 are the same. The audit type adds three things:

| What you get | Where | When it appears |
|--------------|-------|-----------------|
| **CERT-In QR code** | Report cover | After SecurityBoat registers the audit on the CERT-In portal and adds the QR code. |
| **Safe-to-Host certificate** (one or two) | Top of the Reports tab | When the signed copy is uploaded **and** the report is **✓ Final** or **✓ Post-Retest Final**. |
| **Sign-Off and Attestation letter** | Last page of the report | Whenever the report is shown, for CREST engagements. |

#### CERT-In QR code on the report cover
The cover has a **CERT-IN QR CODE** card with the text *"Scan to verify this report's authenticity."*

![Report cover with the CERT-In QR code card.](../../../images/V2_Images/client_reports_certin_qr_cover.png)

- Without a QR code, the cover has no QR card. Nothing is missing on your side.
- SecurityBoat adds the QR code late in the process (during **Remediation**). If you downloaded the PDF earlier, click **Refresh** and download it again to get the QR code.

#### Safe-to-Host certificates
Signed certificates are listed above the report. There can be two:

- **CERT-In Safe-to-Host certificate** covers the tested application.
- **CERT-In Safe-to-Host certificate — Compliance audit** covers the infrastructure compliance audit. It appears only if that audit was done.

![Reports tab with the two CERT-In Safe-to-Host certificate cards above the report.](../../../images/V2_Images/client_reports_certin_certificates.png)

To download a certificate:

1. Open the engagement and select the **Reports** tab.
2. Click **Download** next to the certificate.

The certificate is a one-page PDF. It shows:

- the client name and the application (or, for the compliance audit, the audit name and scope);
- the audit start and end dates;
- a **certificate number** such as `SB-2026-10-62` and the **issue date**;
- the **validity**: one year from the issue date, or until significant changes are made to the application, whichever comes first;
- the standards used (for example OWASP Top 10 for an application, or ISO/IEC 27001 for a compliance audit);
- the signature of SecurityBoat's Founder & CEO and a **QR code** to verify the certificate.

![Sample Safe-to-Host certificate (demo data).](../../../images/V2_Images/client_certin_safe_to_host_certificate.png)

> The sample above is from the demo environment and carries a "Demo sample" watermark. Real certificates do not.

Good to know:

- **Who can download:** Client Admin, Client TPM and Client Viewer.
- **Why a certificate is missing:** it has not been signed and uploaded yet, or the report is not yet **Final**. While the report is **In review** or **Client Approved**, no certificate is shown.
- **Only the signed copy is shared.** Drafts and the CERT-In audit data sheet that SecurityBoat sends to CERT-In stay internal.
- **Updated certificate:** if SecurityBoat corrects a date or the QR code, it re-issues the certificate. The number usually stays the same. Download the new copy and stop using the old one.

#### CREST Sign-Off and Attestation letter
For CREST engagements, the report ends with a one-page letter titled **Sign-Off and Attestation**. It has a SecurityBoat header with a **Confidential** tag, the letter text, an **Authorized Signatory** block (Ninad Mathpati, Founder & CEO), and SecurityBoat's contact details at the bottom.

![Sign-Off and Attestation letter, the last page of a CREST report (text section shown).](../../../images/V2_Images/client_reports_crest_attestation.png)

The letter has two parts:

- **Disclaimer:** the report is confidential, is based on the agreed scope and time, and does not guarantee that the application has no vulnerabilities.
- **Attestation:** SecurityBoat confirms that the report is accurate. It states the type of test (for example *Grey Box Penetration Testing*), the client, the test dates and the tested application. It then gives the number of vulnerabilities found, split by severity, for example *"5 vulnerabilities were identified: Critical 1, High 1, Medium 2, Low 1"*. The vulnerability names are listed only when there are five or fewer kinds.

What the last sentence of the Attestation says depends on the retest status:

| Situation | What the letter says |
|-----------|----------------------|
| Not retested yet | *"Retesting has not yet been performed"*, followed by the number of open vulnerabilities. |
| Retested, some fixed | *"3 of the 5 vulnerabilities were retested and verified as resolved"*, followed by the number still open. |
| Retested, all fixed | All vulnerabilities were verified as resolved, with 0 open. |
| Retested, none fixed | None were verified as resolved, followed by the number still open. |
| No vulnerabilities found | A shorter letter says that no critical, high, medium or low severity vulnerabilities were identified. |

Notes:

- The numbers come straight from your findings, so nobody types them in. They change when findings are marked **Resolved**. Download the report again after a retest to get the new numbers.
- **Informational** findings are not counted. Findings marked Duplicate or Not applicable are not counted either.
- The letter is a printed attestation with a signature line. It is not a separate digital signature file.

---
### Best practices

- **Review promptly** — testing is not complete for you until the report is signed off.
- **Request changes with specifics** — name the section and what is wrong (scope URL, contact name, severity wording).
- **Wait for the Final badge** before sharing the report externally.
- **Keep both versions** if a Post-Retest Final is issued.

### Troubleshooting

| Symptom | Cause / Fix |
|---------|-------------|
| **No Approve / Request changes buttons** | The report isn't **In review**, or you are Client Viewer. |
| **Download PDF is greyed out after I approved** | SecurityBoat's final review is still pending. The download unlocks at **Final**. |
| **I can't see the Safe-to-Host certificate** | The report is not **✓ Final** yet, or SecurityBoat has not uploaded the signed certificate. Contact your TPM. |
| **The report cover has no CERT-In QR code** | The QR code has not been added yet. SecurityBoat adds it after the CERT-In portal registration. |
| **Report preview is empty** | The testing team hasn't started the narrative yet. This is normal during Live testing. |

---

← Previous: [Analytics](analytics.md) | Next: [Chat →](chat.md)
