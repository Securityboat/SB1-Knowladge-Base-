# Reports

The **Reports** tab is the workspace for the engagement report. It is visible to the **Lead Researcher**, the client, and SecurityBoat staff.

!!! important "Role restriction"
    Standard **Researchers** do not see this tab. The **Lead Researcher** writes and submits the report.

---

![Reports Tab](../../../images/V2_Images/res_engagement_reports.png)

## Report lifecycle

The report is signed off in two stages: first by the client, then by SecurityBoat.

```mermaid
flowchart LR
    D([Draft]) -->|Lead: Submit for review| IR([In review])
    IR -->|client: Approve report| CA([Client Approved])
    IR -->|client: Request changes| RJ([Rejected])
    RJ -->|Lead revises and resubmits| IR
    CA -->|SecurityBoat: Mark Final| F([✓ Final])
    CA -->|SecurityBoat sends back| RJ
    F -->|after retest| PR([✓ Post-Retest Final])
```

| Status | What it means |
| :--- | :--- |
| **Draft** | The Lead Researcher is writing the narrative. |
| **In review** | Submitted. The client (Client Admin or Client TPM) reviews it. |
| **Rejected** | Changes were requested. Revise and resubmit. |
| **Client Approved** | The client approved it; SecurityBoat is doing the final review. |
| **✓ Final** | Released to the client for download. |
| **✓ Post-Retest Final** | Re-issued after findings were retested. |

---

## Who can do what

| Action | Who | When |
| :--- | :--- | :--- |
| **Preview** the report | Lead Researcher, client, SecurityBoat | Any status |
| **Edit narrative** and **Save progress** | Lead Researcher, SecurityBoat | While the engagement is **Live** or in **Report drafting** |
| **Submit for review** | Lead Researcher, SecurityBoat | Report is Draft or Rejected, the engagement is in **Report drafting**, and methodology coverage is 100% |
| **Approve report** / **Request changes** | Client Admin, Client TPM | Report is In review |
| **Mark Final** | SecurityBoat | Report is Client Approved |
| **Re-issue (post-retest)** | SecurityBoat | Report is Final |
| **Download PDF** | Client and SecurityBoat | Clients from Final onward. The Lead Researcher previews but does not download. |

### Submit-for-review checks

**Submit for review** is always shown on a Draft or Rejected report, but it only works when:

1. **The engagement is in Report drafting.** Otherwise you see: *"A report can only be submitted while the engagement is in Report Drafting."*
2. **Methodology coverage is 100%.** The tab shows *"✓ Methodology coverage 100% … Ready to submit for review."* when every required item on the **Coverage** tab is marked; otherwise it asks you to mark every item first.

Outside Live and Report drafting, **Edit narrative** and **Submit for review** are shown blurred with a tooltip explaining why.

---

![Report Content — Scrolled](../../../images/V2_Images/res_engagement_reports_scroll.png)

## Narrative sections

| Section | Renders in | Guidelines |
| :--- | :--- | :--- |
| **Title** | Report cover | **Required.** The scheduled month and year are added automatically (e.g. *"— Oct — 2026"*), so don't type them. |
| **Executive Summary** | Summary section | What was tested, when, and the headline outcome. |
| **Executive Analysis** | Summary section | Vulnerability trends, root causes, and risk themes. |
| **Assessment Limitations** | Constraints section | Optional. Hidden if empty. |
| **Summary of Recommendations** | Priority recommendations | The top remediation priorities for the client. |

See [Edit Narrative](edit-narrative.md) for the editor.

---

## Scope tables

The Lead Researcher also maintains the **scope tables**, which map assets to their environments. The environment can be Production, UAT, Staging, QA, or Development.

| Asset type | Columns |
| :--- | :--- |
| **Web Application** | URL, Environment |
| **API / Web Services** | Base URL, Environment |
| **Mobile Application** | App Name/Binary, Bundle ID, Platform, Environment |
| **Cloud Infrastructure** | Account / Subscription ID, Region, Environment |
| **Thick Client** | App Name, Version, Environment |
| **IoT / Embedded** | Device Name, Firmware Version, Environment |
| **Other** | Name, Notes |

---

## Document control

Every action (submit, approve, request changes, mark final, re-issue) asks for a **Description of Changes** of at least 5 characters. The note is saved to the version history and printed in the report's document-control log.

If a report waits more than 3 days for client review, the client and TPM are reminded.

---

## CERT-In and CREST audit engagements
Some engagements are run as a **CERT-In** audit, a **CREST** assessment, or both. The title usually says so, for example *"Payments Switch CERT-In + CREST Audit"*. SecurityBoat staff turn this on when they create the engagement.

**Your work does not change.** You write the narrative, complete coverage and submit for review exactly as on any other engagement. The audit type only adds extra pages and files that SecurityBoat staff handle.

| Term | What it means |
| :--- | :--- |
| **CERT-In** | India's national cyber-security agency. A CERT-In audit ends with a **Safe-to-Host certificate** for the client and a data sheet sent to CERT-In. |
| **CREST** | An international body for penetration-testing standards. A CREST engagement adds a **Sign-Off and Attestation** letter as the last page of the report. |

![Reports tab as seen by the Lead Researcher on a CERT-In + CREST engagement.](../../../images/V2_Images/res_reports_certin.png)

!!! note "What you see"
    You see the report **preview**, including the CERT-In QR code on the cover and the CREST letter at the end. You do **not** see certificates, the Integrations tab, or the **Upload QR**, **Safe to Host** and **Metadata** buttons. Only SecurityBoat staff (TPM, CSM, admin) use those, and the platform blocks researchers from them.

### The CREST letter
The letter is added automatically as the last page and **cannot be edited** in **Edit narrative**. It contains:

1. A **Disclaimer**.
2. An **Attestation** with the test type, client, test dates, tested application, and the number of vulnerabilities by severity (Critical, High, Medium, Low). The names of the vulnerabilities are listed only when there are five or fewer kinds.
3. The retest result: how many vulnerabilities were verified as resolved and how many are open. If no retest has happened, it says *"Retesting has not yet been performed."*
4. The **Authorized Signatory** block (SecurityBoat's Founder & CEO) and SecurityBoat's contact details.

If nothing at Critical, High, Medium or Low severity was found, the platform uses a shorter letter that says so.

### What the letter takes from your work
The letter is built from the platform data, so these details must be right before you submit:

| Letter detail | Where it comes from | What you should check |
| :--- | :--- | :--- |
| Number of vulnerabilities by severity | Findings visible to the client | Severity is correct on every finding. **Informational** findings are not counted. Findings marked Duplicate or Not applicable are left out. |
| Vulnerability names | **Vulnerability type** of each finding (or the title if the type is empty) | Each finding has a clear vulnerability type. |
| Test dates | Actual start and end dates of the engagement, or the scheduled dates if there are no actual dates | The dates match when testing really happened. |
| Tested application | Asset name, or the engagement title if there is no asset | The asset name is correct. |
| Resolved and open counts | Finding status | After a retest, findings that were fixed are marked **Resolved**. |

If something in the letter looks wrong, fix the finding, date or asset and click **Refresh** on the preview. You cannot edit the letter text itself.

### What staff do for a CERT-In audit
You do not do these steps, but they explain why files appear after you submit:

1. From **Report review** to **Remediation**, staff fill in the CERT-In data sheet (an Excel file for CERT-In) using your findings, scope and team list.
2. In **Remediation**, staff add the **CERT-In QR code** to the report cover. Because it is added late, the preview you saw earlier may not show it.
3. Staff create the **Safe-to-Host certificate**, the CEO signs it, and staff upload the signed copy.
4. When the report is **Final**, the client can download the signed certificate from the Reports tab.

---
← Previous: [Analytics](analytics.md) | Next: [Edit Narrative →](edit-narrative.md)
