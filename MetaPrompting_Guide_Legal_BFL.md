# Meta-Prompting Guide — Legal
**Microsoft Copilot Training | Bajaj Finance Limited**

---

## What Is Meta-Prompting?

Instead of writing a prompt yourself, you ask Copilot to write the prompt for you — by telling it your role, your task, and what you need.

You are essentially saying:

> *"You are a prompt expert. You know how to talk to AI. Write me a prompt I can use for my actual work."*

The output becomes your **reference prompt** — something you refine and reuse across different legal workflows, contract reviews, and regulatory analysis tasks.

---

## The Core Meta-Prompt Formula

```
Act as a Microsoft Copilot prompt expert.
I am a [YOUR ROLE] at [COMPANY/CONTEXT].
I need to [WHAT YOU WANT TO DO].
My audience is [WHO WILL READ THE OUTPUT].
Write me a detailed, structured Copilot prompt I can use to complete this task.
The prompt should specify: role, task, context, output format, and tone.
```

---

## Meta-Prompts for Legal — Bajaj Finance

Use these as your starting point. Copy, paste, and run in Copilot. Use the output as your working prompt for your exercises.

---

### 1. Contract Review

```
Act as a Microsoft Copilot prompt expert.
I am a Legal Counsel at Bajaj Finance Limited, an NBFC. I review vendor and counterparty
agreements — including IT services contracts, outsourcing agreements, and co-lending arrangements.
I need to perform a structured contract review of an attached agreement — identifying key clauses,
BFL's obligations, counterparty obligations, commercial risk flags, and legal risk areas requiring
negotiation or escalation.

My audience is the Chief Legal Officer and senior leadership who will use this review to take a
decision on signing or renegotiating the agreement.

Write me a detailed, structured Copilot prompt I can use to complete this contract review. The
prompt should specify: my role, the task, what to look for in each clause, the exact output format
(obligations table, risk flags, negotiation recommendations), and the appropriate formal tone.
```

---

### 2. Legal Document Summarisation

```
Act as a Microsoft Copilot prompt expert.
I am a Company Secretary at Bajaj Finance Limited. I review lengthy legal agreements —
shareholders agreements, joint venture documents, loan agreements, and MOUs — and need to
produce concise, plain-language summaries for Board members and senior leadership who have not
read the full document.

My audience is the Board of Directors and C-suite — non-legal stakeholders who need to understand
the key commercial and governance provisions quickly.

Write me a Copilot prompt I can use to summarise a complex legal agreement. The prompt should
tell Copilot exactly what to extract (parties, key terms, rights, restrictions, exit provisions),
how to present it (executive summary + tables), and what tone to use (clear, jargon-minimised,
Board-ready).
```

---

### 3. Legal Research Support

```
Act as a Microsoft Copilot prompt expert.
I am a Legal & Compliance Manager at Bajaj Finance Limited, classified as an NBFC – Upper Layer
entity under the RBI's Scale Based Regulation framework. I regularly review RBI circulars, SEBI
regulations, MCA notifications, and MeitY guidelines to extract compliance obligations that apply
specifically to BFL.

My audience is BFL's ALCO, Risk Management Committee, and the Chief Legal Officer — who need a
precise compliance obligation register, not a general summary.

Write me a Copilot prompt that will extract all obligations applicable to BFL from an attached
regulatory document. The prompt should specify format (applicability summary + obligation register
table + priority action list), tone (objective, regulatory compliance language), and how to flag
effective dates and penalty provisions.
```

---

### 4. Legal Communication

```
Act as a Microsoft Copilot prompt expert.
I am the Deputy General Manager (Legal) at Bajaj Finance Limited, working under the Chief Legal
Officer. I draft internal legal notes, Board communications, advisory summaries, and escalation
memos — based on legal assessments and regulatory analysis already completed by the team.

My audience varies: sometimes the MD & CEO and Board Risk Management Committee (formal escalation),
sometimes business unit heads (advisory), and sometimes external counterparties (legal notices).

Write me a Copilot prompt I can use to draft a formal internal legal communication — such as a
Board note, CLO advisory memo, or compliance escalation — from an attached legal assessment
document. The prompt should specify format (subject, executive summary, issues table, recommendations,
resolution sought), tone (formal, escalation-ready, Board presentation standard), and how to handle
varying audiences.
```

---

### 5. Regulatory Analysis

```
Act as a Microsoft Copilot prompt expert.
I am a Regulatory Affairs Counsel at Bajaj Finance Limited. I monitor and analyse regulatory
updates — from RBI, SEBI, MCA, MeitY, IRDAI, and FIU-IND — and assess their legal and operational
implications for BFL's business. I need to produce a Regulatory Implications Report from an
attached regulatory update brief.

My audience is BFL's Data Protection Steering Committee, Risk Management Committee, or senior
leadership — depending on the regulation — who need actionable insight on compliance gaps and
legal risks, not a verbatim restatement of the regulation.

Write me a Copilot prompt that will produce a regulatory implications report from an attached
regulatory update document. The prompt should specify format (SFDF / applicability assessment +
provision-by-provision implications table + compliance gap heat map + legal risk summary +
cross-functional action plan), tone (objective, regulatory compliance language), and how to flag
conflicts with existing BFL obligations under RBI or other regulators.
```

---

## Still Confused? Run This.

If the prompt Copilot wrote doesn't feel right — too generic, wrong format, wrong tone — don't rewrite it yourself. Use this follow-up prompt instead:

```
The prompt you wrote is a good start, but I need you to adjust it.
Here is what I want to change:

- [Describe what felt off — e.g., "the format doesn't match what our CLO expects"]
- [Describe what's missing — e.g., "it doesn't tell Copilot to flag DPDP Act 2023 gaps"]
- [Describe the tone issue — e.g., "it sounds too generic — it needs to reference BFL as an NBFC-UL"]

Please rewrite the prompt with these corrections.
Keep the same structure (Role / Task / Context / Format / Tone) but fix the parts I've described.
```

---

## What to Do With the Output

Once Copilot gives you a well-structured prompt:

1. **Read it** — does it reflect your actual legal role and BFL's regulatory context?
2. **Replace the placeholders** — swap generic text with the specific agreement, circular, or document you are working on.
3. **Run it** — attach the relevant PDF and use the generated prompt in Copilot Chat.
4. **Save it** — this is your reusable reference prompt for that legal task type.

---

*Bajaj Finance Limited | AI Academy — Legal | Microsoft Copilot Training Programme*
