# KYC Document Verification AI Agent

## POC Product Summary

**Owner:** Pallab Jyoti Singha  
**Start date:** 22 December 2026  
**Submission date:** 8 January 2027  
**Complexity:** High  
**Repository:** [github.com/pallabj/kycDocumentVerifier](https://github.com/pallabj/kycDocumentVerifier)

**Test market:** India only for this POC. Other countries may be considered later if time permits.

**Document purposes:** Indian identity, address, and income/employment, using a small set of synthetic examples.

**Target organizations:** Fintechs, banks, payment providers, lenders, neobanks, digital financial services, virtual asset service providers, marketplaces, and compliance technology teams.

### The idea

A human-in-the-loop KYC review assistant that turns synthetic Indian identity documents into an explainable review case. It compares extracted fields with seeded mock identity records and sample sanctions data, then helps reviewers inspect exceptions while keeping the final decision with an authorized person.

### What the POC will demonstrate

1. **Extract** key fields from synthetic Indian documents and show confidence and source evidence.
2. **Check** field formats and consistency, then compare selected attributes against a seeded mock identity-record database.
3. **Screen** extracted names against a clearly labelled sample sanctions list and show possible matches with the reasons they were flagged.
4. **Escalate** auto-verification exceptions using transparent rules, such as low-confidence extraction, missing or mismatched mock records, or a possible sanctions-list match.
5. **Require human review** with approve, reject, request-more-information, or escalate actions and a recorded rationale.
6. **Keep an audit trail** of processing steps, rule outcomes, evidence references, and reviewer decisions.

### Intended value

Show how an AI-assisted workflow could help KYC teams review cases more consistently, focus attention on uncertain or higher-risk cases, and reconstruct how each decision was reached. The business baseline is **to be measured during the POC** by comparing manual and assisted review on the same synthetic cases; benefits remain hypotheses until measured.

### Human review: research finding and POC focus

KYC providers already use human-review queues and case tools for uncertain checks, possible sanctions matches, and other escalations. The POC is not proposing human approval as a new capability. It will test whether a compact review screen can make the work easier by bringing the document, extracted fields, flag reasons, rule results, and decision history together.

**Reviewer flow:** inspect evidence → see why the case was flagged → approve, reject, request information, or escalate with a reason → leave a traceable event. We will compare time to disposition and evidence/audit completeness on the same synthetic cases; no efficiency gain is claimed before measurement.

### What this POC is—and is not

It is a workflow demonstration using synthetic data, a mock identity-record database, and a sample sanctions list. It does not connect to government records, prove document authenticity, confirm a person’s identity, provide complete or current sanctions screening, or make production onboarding decisions. A “record match” only means the seeded mock data agreed under the demonstrated rules; a “no sanctions match” only describes the sample-list check.

### Success looks like

- Synthetic cases can move through extraction, checks, sample screening, escalation, and review.
- Ambiguous or flagged cases are routed to a human rather than silently auto-approved.
- Reviewers can see the evidence and reasons behind flags and record their disposition.
- The audit trail captures the important system and human actions for each case.

### One-line pitch

**An AI-assisted KYC review workflow that extracts, checks, and flags synthetic identity cases, while keeping consequential decisions explainable and human-approved.**
