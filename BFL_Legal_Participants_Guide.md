# Bajaj Finance Limited — Legal Team
## M365 Copilot — Meta Prompting Guide

**Organisation:** Bajaj Finance Limited (BFL)
**Audience:** Legal Team — Contract Review, Documentation, Research, Advisory, Regulatory Analysis
**Copilot Interface:** M365 Copilot Chat (microsoft365.com/chat or Teams)
**Prepared by:** Technizer Edge Pvt. Ltd.
**Session Date:** June 2026

---

## How This Works — The 3-Step Approach

Every demo in this guide follows the same three steps:

| Step | What You Do |
|------|-------------|
| **Step 1 — Meta Prompt** | Paste the Meta Prompt → Copilot builds a role-specific working prompt for you |
| **Step 2 — Review** | Read the generated working prompt — this is what you'll use with your document |
| **Step 3 — Live Apply** | Attach the PDF using the paperclip icon in Copilot Chat and run the working prompt |

---

## The Meta Prompt Template (RTCFT Framework)

Use this structure across all exercises:

```
Act as a Microsoft Copilot prompt expert.

Role: I am a [YOUR ROLE] at Bajaj Finance Limited.
Task: I need to [WHAT YOU WANT TO DO] using the attached document.
Context: [BRIEF CONTEXT ABOUT THE DOCUMENT OR SITUATION]
Format: [HOW YOU WANT THE OUTPUT — table, summary, bullet points, etc.]
Tone: [Formal / Advisory / Objective / Escalation-ready]

Write me a detailed, structured Copilot prompt I can use for this task.
The prompt should specify role, task, context, output format, and tone.
```

---

## DEMO 1 — Contract Review
**Use Case:** Analysing contracts and identifying key clauses, obligations, and risks
**Document:** `BFL_Legal_Demo1_VendorServicesAgreement.pdf`
**Attach using:** Paperclip icon in Copilot Chat

---

### Step 1 — Paste This Meta Prompt

```
Act as a Microsoft Copilot prompt expert.

Role: I am a Legal Counsel at Bajaj Finance Limited (BFL), reviewing a Vendor Services Agreement with TechServe Solutions Pvt. Ltd. for IT Infrastructure Managed Services.
Task: I need to perform a structured contract review of the attached agreement — identifying key clauses, BFL's obligations, vendor obligations, and risk areas requiring negotiation or escalation.
Context: This is a 3-year IT managed services contract with a contract value of INR 4.8 crore. Key concerns include SLA penalties, confidentiality obligations, data protection under DPDP Act 2023, indemnification caps, and termination rights.
Format: Structured review report with sections for: (1) Parties and Term Summary, (2) Key Obligations Table, (3) Commercial Risk Flags, (4) Legal Risk Flags, (5) Recommended Negotiation Points.
Tone: Formal, precise, suitable for review by the Chief Legal Officer.

Write me a detailed Copilot prompt I can use to complete this contract review.
```

---

### Step 2 — Copilot Generates This Working Prompt

```
You are a Legal Counsel at Bajaj Finance Limited reviewing a Vendor Services Agreement.

Task: Perform a full contract review of the attached Vendor Services Agreement between BFL and TechServe Solutions Pvt. Ltd. and produce a structured legal review report.

Review the following:
1. Parties and Key Terms — Identify parties, effective date, contract value, and initial term.
2. Obligations Table — List BFL's obligations and Vendor's obligations separately with the relevant clause number.
3. Commercial Risk Flags — Flag any SLA penalty structures, payment terms, or financial caps that expose BFL to risk. Note any clauses that are heavily vendor-favourable.
4. Legal Risk Flags — Identify clauses related to: (a) DPDP Act 2023 compliance in data protection provisions; (b) indemnification scope and limitation of liability caps; (c) termination triggers and notice periods; (d) governing law and dispute resolution.
5. Recommended Negotiation Points — List the top 5 clauses BFL should push back on or strengthen, with brief reasoning.

Format: Structured report with section headers, tables where applicable.
Tone: Formal, precise, suitable for review by the Chief Legal Officer.
```

---

### Step 3 — Live Apply (Attach PDF via paperclip icon)

```
I am attaching the Vendor Services Agreement with TechServe Solutions Pvt. Ltd. (BFL/LEGAL/VSA/2025-26/0047).

1. Summarise the key commercial terms — contract value, payment schedule, and SLA penalty structure in a table.
2. List all clauses where BFL has obligations and flag any that impose unreasonable burden or lack adequate safeguards.
3. Identify the top 3 legal risk areas and recommend specific clause amendments BFL should propose.
4. Does this agreement adequately address DPDP Act 2023 obligations for vendor data processing? Highlight any gaps.

Format: Structured review report with numbered sections and a final recommendations box.
Tone: Formal, suitable for CLO review.
```

> **What Copilot will produce:** Party summary → obligations table → commercial and legal risk flags → DPDP gap analysis → top negotiation recommendations

---

## DEMO 2 — Legal Document Summarization
**Use Case:** Summarising lengthy agreements and legal documentation
**Document:** `BFL_Legal_Demo2_ShareholdersAgreement.pdf`
**Attach using:** Paperclip icon in Copilot Chat

---

### Step 1 — Paste This Meta Prompt

```
Act as a Microsoft Copilot prompt expert.

Role: I am a Company Secretary at Bajaj Finance Limited preparing a Board-level briefing on a Shareholders Agreement for the joint venture company, BFL Digital Payments Solutions Pvt. Ltd.
Task: I need to summarise the Shareholders Agreement in plain language — covering shareholding structure, governance rights, transfer restrictions, exit provisions, and key protections — so Board members can understand it quickly without reading the full document.
Context: The SHA involves three parties: BFL (51%), Bajaj Finserv (29%), and FinVenture Capital Partners (20%). It covers Reserved Matters requiring supermajority approval, ROFR, Tag-Along, Drag-Along rights, anti-dilution protection, and IPO/Strategic Sale exit options.
Format: Executive Summary (one page equivalent) with: (1) Shareholding Table, (2) Key Governance Highlights, (3) Transfer Restrictions Summary, (4) Exit Options, (5) Key Risks for BFL's attention.
Tone: Clear, jargon-minimised, suitable for a Board presentation.

Write me a detailed Copilot prompt I can use for this legal document summarisation task.
```

---

### Step 2 — Copilot Generates This Working Prompt

```
You are a Company Secretary at Bajaj Finance Limited preparing a Board briefing on a Shareholders Agreement.

Task: Read the attached Shareholders Agreement for BFL Digital Payments Solutions Pvt. Ltd. and produce a concise, Board-ready executive summary covering all major commercial and governance provisions.

Produce the following:
1. Shareholding Structure Table — Party names, equity percentages, Board seats, and voting rights.
2. Key Governance Highlights — Explain Reserved Matters: which decisions require supermajority and FVC's affirmative vote.
3. Transfer Restrictions Summary — Explain Lock-in Period, ROFR, Tag-Along, and Drag-Along rights in plain language.
4. Exit Options — Summarise IPO timeline, Strategic Sale trigger mechanism, and valuation methodology.
5. Anti-Dilution Protection — Explain what this means for BFL in a Down Round scenario.
6. Key Risks for BFL — Identify 3–5 provisions that limit BFL's flexibility or impose obligations.

Format: Board-ready executive summary with section headers, tables, and plain-language explanations.
Tone: Clear, professional, minimise legal jargon, suitable for a Board presentation.
```

---

### Step 3 — Live Apply (Attach PDF via paperclip icon)

```
I am attaching the Shareholders Agreement for BFL Digital Payments Solutions Pvt. Ltd. (BFL/LEGAL/SHA/2025-26/0012).

1. Summarise the entire agreement in a one-page executive brief suitable for Board members who have not read the document.
2. Create a table showing each party's: equity %, board seats, voting rights, and special rights.
3. Explain the ROFR, Tag-Along, and Drag-Along provisions in simple terms — what do they mean for BFL if FinVenture Capital Partners wants to exit?
4. What are the top 3 provisions in this agreement that BFL's legal team should monitor closely post-signing?

Format: Executive summary with tables. Use plain English — no Latin legal terms.
Tone: Board presentation style — clear, structured, to the point.
```

> **What Copilot will produce:** Shareholding table → governance summary → plain-language rights summary → exit options → BFL risk watch list

---

## DEMO 3 — Legal Research Support
**Use Case:** Extracting relevant legal information from regulatory or policy documents
**Document:** `BFL_Legal_Demo3_RBI_NBFC_Circular.pdf`
**Attach using:** Paperclip icon in Copilot Chat

---

### Step 1 — Paste This Meta Prompt

```
Act as a Microsoft Copilot prompt expert.

Role: I am a Legal & Compliance Manager at Bajaj Finance Limited, classified as an NBFC – Upper Layer entity, reviewing a new RBI Circular on Liquidity Risk Management and Stress Testing.
Task: I need to extract all compliance obligations that apply specifically to BFL as an NBFC-UL entity — including effective dates, LCR requirements, stress testing mandates, disclosure requirements, and penalty provisions.
Context: This RBI Circular (RBI/2025-26/DOR/NBFC/Cir/88) revises the Liquidity Coverage Ratio framework and introduces mandatory stress testing for NBFC-UL entities from 01 July 2026. BFL needs to assess which provisions are already complied with and which require immediate action.
Format: (1) Applicability Summary for BFL, (2) Obligation Register Table (Requirement | Effective Date | Action Owner | BFL Gap?), (3) Penalty Summary, (4) Priority Action List for BFL.
Tone: Objective, precise, regulatory compliance language.

Write me a detailed Copilot prompt I can use to extract compliance obligations from this RBI Circular.
```

---

### Step 2 — Copilot Generates This Working Prompt

```
You are a Legal & Compliance Manager at Bajaj Finance Limited (NBFC – Upper Layer) reviewing an RBI Circular on Liquidity Risk Management.

Task: Analyse the attached RBI Circular and extract all provisions that are directly applicable to BFL as an NBFC-UL entity. Produce a structured compliance obligation register.

Produce the following:
1. Applicability Summary — Confirm which sections of the circular apply to NBFC-UL entities and from which effective date.
2. Obligation Register — Create a table with columns: Circular Section | Requirement | Effective Date | Compliance Nature (Mandatory/Advisory) | Suggested Action Owner (Legal / Finance / Risk / Technology)
3. LCR Requirements — Summarise the minimum LCR threshold, HQLA asset categories with applicable haircuts, and run-off rate requirements.
4. Stress Testing Requirements — List all mandatory stress test types, frequency, governance requirements, and breach thresholds.
5. Disclosure Requirements — List all quarterly and annual disclosure items mandated.
6. Penalty Summary — Summarise the penalty provisions for LCR breach and misreporting.
7. Priority Action List — Based on the circular, list the top 5 actions BFL must take before 01 July 2026.

Format: Structured report with numbered sections and tables. Use regulatory language appropriate for a compliance submission.
Tone: Objective, precise, compliance-oriented.
```

---

### Step 3 — Live Apply (Attach PDF via paperclip icon)

```
I am attaching the RBI Circular on NBFC Liquidity Risk Management (RBI/2025-26/DOR/NBFC/Cir/88).

1. Extract all obligations that apply specifically to NBFC – Upper Layer entities like BFL — list each requirement with its effective date.
2. Explain the LCR formula and HQLA asset categories in simple terms — include the haircut percentages in a table.
3. What are the stress testing obligations? How often must BFL conduct each test, and who must review the results?
4. Summarise the penalties BFL faces for non-compliance — under which sections of the RBI Act do these arise?
5. Create a Priority Action List of the 5 most urgent compliance steps BFL must take before the 01 July 2026 effective date.

Format: Structured compliance brief with numbered sections and an obligation table.
Tone: Regulatory compliance language — precise and suitable for submission to BFL's ALCO.
```

> **What Copilot will produce:** Applicability summary → obligation register table → LCR and stress testing breakdown → penalty summary → 5-point priority action list for BFL

---

## DEMO 4 — Legal Communication
**Use Case:** Drafting internal legal notes, legal opinions, or advisory summaries
**Document:** `BFL_Legal_Demo4_LegalAdvisoryNote.pdf`
**Attach using:** Paperclip icon in Copilot Chat

---

### Step 1 — Paste This Meta Prompt

```
Act as a Microsoft Copilot prompt expert.

Role: I am the Deputy General Manager (Legal) at Bajaj Finance Limited, working under the Chief Legal Officer, preparing communications for the Board Risk Management Committee on compliance gaps in co-lending agreements under the RBI Digital Lending Directions 2025.
Task: I need to draft a formal Board communication note summarising the compliance gaps identified in BFL's co-lending agreements, the legal risks, recommended actions, and timeline — based on the attached internal legal advisory note.
Context: The attached advisory note identifies five compliance gaps (two HIGH severity) in BFL's seven co-lending arrangements with SBI, IndusInd Bank, and Kotak Mahindra Bank. Two key issues are a pass-through disbursal structure and an FLDG exceeding the 5% cap.
Format: Board Communication Note with: (1) Subject and Executive Summary, (2) Regulatory Background, (3) Compliance Gaps Summary Table, (4) Recommended Actions with Timeline, (5) Resolution sought from the Board.
Tone: Formal, escalation-ready, appropriate for Board-level presentation.

Write me a detailed Copilot prompt I can use to draft this Board Communication Note.
```

---

### Step 2 — Copilot Generates This Working Prompt

```
You are the Deputy General Manager (Legal) at Bajaj Finance Limited drafting a Board Risk Management Committee communication note.

Task: Based on the attached Internal Legal Advisory Note, draft a formal Board Communication Note on compliance gaps in BFL's co-lending agreements under the RBI Digital Lending Directions 2025.

Draft the following:
1. Subject Line and Executive Summary — 3–4 sentences summarising the issue, severity, and what the Board is being asked to approve.
2. Regulatory Background — Brief explanation of the RBI Digital Lending Directions 2025 and their key provisions relevant to co-lending.
3. Compliance Gaps Summary Table — Gap ID | Agreement/Area | Issue Description | Risk Level | Recommended Action.
4. Recommended Actions with Timeline — Immediate (0–30 days), Short-Term (30–90 days), and Regulatory Engagement actions.
5. Board Resolution Sought — Draft the specific resolution text for the Board to approve the compliance roadmap and authorise the legal team to execute remediation.

Format: Formal Board Communication Note with section headers, gap summary table, and resolution draft.
Tone: Formal, escalation-ready, appropriate for a Board Risk Management Committee.
```

---

### Step 3 — Live Apply (Attach PDF via paperclip icon)

```
I am attaching the Internal Legal Advisory Note on RBI Digital Lending Directions 2025 — Co-Lending Compliance Assessment (BFL/LEGAL/ADV/2025-26/0033).

1. Summarise the five compliance gaps identified in the advisory note — use a table showing: Gap ID | Issue | Risk Level | Affected Agreement.
2. Draft a formal email from the Chief Legal Officer to the MD & CEO, flagging the two HIGH-severity gaps (G-01 and G-02) and requesting urgent sign-off on the remediation plan.
3. Based on the recommended actions in the note, draft a formal Board Resolution authorising the Legal and Risk teams to execute the compliance roadmap.
4. What are the regulatory consequences BFL could face if the HIGH-severity gaps are not remediated before the next RBI inspection?

Format: (a) Table of gaps, (b) Email draft, (c) Board Resolution draft, (d) Risk consequence summary.
Tone: Formal, escalation-ready, Board presentation standard.
```

> **What Copilot will produce:** Gaps table → CLO escalation email → Board resolution draft → regulatory consequence summary

---

## DEMO 5 — Regulatory Analysis
**Use Case:** Reviewing regulatory updates and identifying potential legal implications
**Document:** `BFL_Legal_Demo5_DPDP_RegulatoryUpdate.pdf`
**Attach using:** Paperclip icon in Copilot Chat

---

### Step 1 — Paste This Meta Prompt

```
Act as a Microsoft Copilot prompt expert.

Role: I am a Regulatory Affairs Counsel at Bajaj Finance Limited, responsible for monitoring and analysing regulatory developments affecting BFL's data processing operations.
Task: I need to analyse the attached Regulatory Update Brief on the DPDP Rules 2025 and produce a legal implications report — identifying which new requirements apply to BFL, the compliance gaps, and the legal risks of non-compliance, for presentation to BFL's Data Protection Steering Committee.
Context: BFL is likely to be classified as a Significant Financial Data Fiduciary (SFDF) under the DPDP Rules 2025. The brief identifies seven compliance gaps including consent architecture, data localisation, children's data processing, breach notification timelines, and DPO appointment. BFL processes data of 8.9 crore customers.
Format: Regulatory Implications Report with: (1) SFDF Classification Basis, (2) Provision-by-Provision Implications Table, (3) Compliance Gap Heat Map Summary, (4) Legal Risk of Non-Compliance, (5) Recommended Actions and Owners.
Tone: Objective, regulatory compliance language, suitable for a Data Protection Steering Committee.

Write me a detailed Copilot prompt I can use to produce this regulatory analysis.
```

---

### Step 2 — Copilot Generates This Working Prompt

```
You are a Regulatory Affairs Counsel at Bajaj Finance Limited producing a regulatory implications report on the DPDP Rules 2025 for the Data Protection Steering Committee.

Task: Analyse the attached Regulatory Update Brief and produce a structured legal implications report assessing the impact of the Draft DPDP Rules 2025 on BFL's operations.

Produce the following:
1. SFDF Classification Assessment — Explain the criteria for SFDF classification and assess whether BFL meets them based on the brief's context (8.9 crore customers, NBFC classification, data processing scale).
2. Provision-by-Provision Implications Table — For each of the 6 key provisions (Consent Manager, Data Localisation, Children's Data, Breach Notification, Data Retention, DPO Appointment): Provision | What It Requires | BFL's Current Position | Gap | Legal Risk if Non-Compliant.
3. Compliance Gap Heat Map — Categorise the 7 gaps from the brief as: RED (High Risk / Immediate Action), AMBER (Medium Risk / Short-Term), GREEN (Low Risk / Monitoring).
4. Legal Risk Summary — What enforcement actions, penalties, and reputational risks does BFL face under the DPDP Act 2023 for the HIGH-severity gaps?
5. Recommended Actions and Owners — Cross-functional action plan: Legal | Technology | Risk | HR | Product, with proposed timeline per the brief's four-phase plan.

Format: Structured report with tables, a gap heat map summary, and a cross-functional action plan.
Tone: Objective, regulatory compliance language, suitable for Data Protection Steering Committee presentation.
```

---

### Step 3 — Live Apply (Attach PDF via paperclip icon)

```
I am attaching the Regulatory Update Brief on DPDP Rules 2025 (BFL/LEGAL/REG/2025-26/0019).

1. Based on this brief, confirm whether BFL qualifies as a Significant Financial Data Fiduciary (SFDF) under the Draft Rules and explain the implications of that classification.
2. Create a compliance gap table for all seven gaps identified — showing: Gap | Current BFL Position | Action Required | Priority.
3. Identify the top 3 legal risks BFL faces if the HIGH-priority gaps are not addressed before the Rules are notified. What enforcement actions can the DPBI take?
4. Draft a brief agenda for a cross-functional Data Protection Steering Committee meeting to kick off Phase 1 compliance — include suggested attendees, agenda items, and decisions required.
5. Are there any provisions in the DPDP Rules that conflict with BFL's existing obligations under RBI KYC Directions? Identify and explain any such conflicts.

Format: (a) SFDF classification note, (b) Gap table, (c) Legal risk summary, (d) Committee meeting agenda draft, (e) Regulatory conflict analysis.
Tone: Regulatory compliance language — objective, structured, suitable for a Steering Committee.
```

> **What Copilot will produce:** SFDF classification assessment → 7-gap compliance table → legal risk summary → Committee agenda draft → RBI/DPDP conflict analysis

---

## Self-Practice Template

Use this template to build your own prompt for any legal task:

```
Act as a Microsoft Copilot prompt expert.

Role: I am a [YOUR LEGAL ROLE] at Bajaj Finance Limited.
Task: I need to [WHAT YOU WANT TO DO] using the attached [DOCUMENT TYPE].
Context: [BRIEF CONTEXT — what the document is about, what specific provisions or issues matter].
Format: [HOW YOU WANT THE OUTPUT — e.g., summary table, legal opinion, structured report, email draft].
Tone: [Formal / Advisory / Escalation-ready / Plain language for non-legal audience].

Write me a detailed Copilot prompt I can use to complete this task.
The prompt should specify role, task, context, output format, and tone.
```

---

## Document Reference

| Demo | Use Case | PDF File |
|------|----------|----------|
| Demo 1 | Contract Review | `BFL_Legal_Demo1_VendorServicesAgreement.pdf` |
| Demo 2 | Legal Document Summarization | `BFL_Legal_Demo2_ShareholdersAgreement.pdf` |
| Demo 3 | Legal Research Support | `BFL_Legal_Demo3_RBI_NBFC_Circular.pdf` |
| Demo 4 | Legal Communication | `BFL_Legal_Demo4_LegalAdvisoryNote.pdf` |
| Demo 5 | Regulatory Analysis | `BFL_Legal_Demo5_DPDP_RegulatoryUpdate.pdf` |

---

*Bajaj Finance Limited | M365 Copilot Legal Team Training | Prepared by Technizer Edge Pvt. Ltd. | FY 2026-27*
*For internal training use only. All documents are fictional and created for demonstration purposes.*
