# KYC Document Verification AI Agent

## POC Product Summary

**Owner:** Pallab Jyoti Singha  
**Start date:** 22 December 2026  
**Submission date:** 8 January 2027  
**Complexity:** High  
**Repository:** [github.com/pallabj/kycDocumentVerifier](https://github.com/pallabj/kycDocumentVerifier)

**Test markets:** India, United States, and United Kingdom (limited synthetic-data scenarios; not comprehensive country coverage)

**Document purposes:** Identity, address, and income/employment, using a small set of synthetic examples per market.

**Target organizations:** Fintechs, banks, payment providers, lenders, neobanks, digital financial services, virtual asset service providers, marketplaces, and compliance technology teams.

### The idea

A human-in-the-loop KYC review assistant that turns synthetic identity documents into an explainable review case. It helps reviewers find relevant information and potential risks while keeping the final decision with an authorized person.

### What the POC will demonstrate

1. **Extract** key identity fields from synthetic documents and show confidence and source evidence.
2. **Check** basic field formats and consistency, highlighting missing or uncertain information.
3. **Screen** extracted names against a clearly labelled sample sanctions list and show possible matches with the reasons they were flagged.
4. **Escalate** cases using transparent rules, such as low-confidence extraction, conflicting fields, or a possible list match.
5. **Require human review** for escalated cases, with approve, reject, or request-more-information actions and a recorded rationale.
6. **Keep an audit trail** of processing steps, rule outcomes, and reviewer decisions.

### Intended value

Show how an AI-assisted workflow could help KYC teams review cases more consistently, focus attention on uncertain or higher-risk cases, and reconstruct how each decision was reached. The business baseline is **to be measured during the POC** by comparing manual and assisted review on the same synthetic cases; benefits remain hypotheses until measured.

### Human review: research finding and POC focus

KYC providers already use human-review queues and case tools for uncertain checks, possible sanctions matches, and other escalations. The POC is not proposing human approval as a new capability. It will test whether a compact review screen can make the work easier by bringing the document, extracted fields, flag reasons, rule results, and decision history together.

**Reviewer flow:** inspect evidence → see why the case was flagged → approve, reject, request information, or escalate with a reason → leave a traceable event. We will compare time to disposition and evidence/audit completeness on the same synthetic cases; no efficiency gain is claimed before measurement.

### What this POC is—and is not

It is a workflow demonstration using synthetic data and a sample list. It does not prove document authenticity, confirm a person’s identity, provide complete or current sanctions screening, or make production onboarding decisions. A “no match” means only that the sample-list check found no candidate under the demonstrated rules.

### Success looks like

- Synthetic cases can move through extraction, checks, sample screening, escalation, and review.
- Ambiguous or flagged cases are routed to a human rather than silently auto-approved.
- Reviewers can see the evidence and reasons behind flags and record their disposition.
- The audit trail captures the important system and human actions for each case.

### One-line pitch

**An AI-assisted KYC review workflow that extracts, checks, and flags synthetic identity cases, while keeping consequential decisions explainable and human-approved.**
