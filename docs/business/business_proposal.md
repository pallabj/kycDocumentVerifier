# Business Proposal — KYC Document Verification AI Agent

> **Research snapshot:** 22 December 2026. This document covers POC Template Section 1: POC identification and business problem/opportunity. Product and regulatory references should be revalidated before implementation or any production use. This is a research-backed POC proposal, not a legal opinion or a claim of regulatory compliance.

## 1. POC identification

| Field | Proposed details |
|---|---|
| POC ID | KYC-AI-POC-01 (provisional) |
| POC title | Building a KYC Document Verification AI Agent With Human Approval Gates |
| Industry | Banking and financial services; applicable patterns also extend to fintech, payments, lending, marketplaces, and virtual asset service providers |
| Engineering category | AI, workflow automation, document processing, compliance technology |
| Business problem category | Customer onboarding, identity-document review, sanctions screening, operational risk, auditability |
| Target audience | KYC operations, AML/compliance, fraud operations, product, and engineering teams evaluating an assisted-review workflow |
| Target geography / local market | To be selected with the sponsor. Use synthetic data and a clearly labelled sample sanctions dataset in the POC; do not imply jurisdictional coverage. |
| POC owner / technical reviewer | Owner: Pallab Jyoti Singha; technical reviewer: To be assigned |
| Start / submission date | Start: 22 December 2026; submission: To be assigned |
| Effort budget | 60 engineering hours, per the supplied POC template |
| Complexity | Medium (provisional): workflow and controls are bounded, while document variation, matching quality, and evidence handling require careful evaluation |
| Repository / deployment URL | To be assigned after implementation |

## 2. Business problem and opportunity

### 2.1 Business problem statement

Financial and other regulated businesses must collect identity evidence, establish that submitted information is sufficiently reliable for the intended customer relationship, screen relevant parties against applicable lists, and retain records that explain what was checked and who made the decision. Remote onboarding increases volume and variation in document quality, formats, scripts, names, and customer circumstances. A basic OCR result or a name similarity score cannot, by itself, establish identity or resolve a potential sanctions match.

Operational teams commonly work across a sequence of collection forms, OCR/IDV services, screening providers, internal rules, case queues, and audit records. Where these steps are split across tools or manual handoffs, reviewers may need to reconcile inconsistent extracted values, locate the evidence behind a flag, repeat work, and record their rationale separately. Automation can reduce routine handling, but opaque or overconfident recommendations can create missed alerts, unjustified rejections, inconsistent escalation, and weak decision evidence.

The POC will demonstrate a controlled alternative workflow using **synthetic documents and a sample sanctions list**: extract candidate fields with field-level confidence and provenance; validate formats and cross-field consistency; screen names and available identifiers using explainable sample matching; apply explicit escalation rules; present evidence and uncertainty to a human reviewer; and append each system and human action to an audit trail. The agent may prepare and route a case, but it will not independently make the final customer-approval or sanctions disposition.

The business opportunity is to test whether this workflow can make reviews more consistent and traceable while directing human attention to ambiguous, incomplete, or higher-risk cases. The POC will establish a reproducible baseline rather than promise a production accuracy or savings figure.

### 2.2 Existing solution landscape

Existing offerings are mature and often combine multiple capabilities. The categories below are complementary; a business may buy one platform or assemble several services.

| Solution category | Representative offerings / documented capabilities | What this means for the POC |
|---|---|---|
| End-to-end identity verification (IDV) platforms | **Sumsub** documents document OCR and authenticity checks, biometrics/NFC and database validation options, configurable verification flows, AML screening, and manual review. **Veriff** describes document checks, biometric/liveness capabilities, and optional sanctions/PEP screening. **Trulioo** describes broad document coverage, OCR, document classification and anomaly flags, and biometric options. | These products already address much of production onboarding. The POC should not claim that a small prototype replaces their document coverage, authoritative checks, or fraud controls. It can demonstrate an inspectable workflow pattern on a narrow synthetic dataset. |
| Workflow orchestration and case management | **Persona** documents configurable workflows, watchlist/database checks, Cases for manual review, decision history, and audit logs. Vendors in the IDV category also expose review queues and configurable outcomes. | Human review and routing are existing capabilities. The research opportunity is to make the POC’s handoff, evidence bundle, approval gate, and event history explicit and assessable. |
| AML / sanctions screening services | Screening products and IDV suites screen customer data against sanctions, PEP, adverse-media, or other watchlists, using matching and ongoing monitoring features that vary by provider and subscription. OFAC’s own search tool uses approximate string matching. | A name hit is a candidate requiring investigation. Production screening requires current, appropriately scoped lists, data refresh controls, jurisdiction-specific rules, and a maintained alert disposition process. The POC’s sample list is only a demonstration fixture. |
| Government / trusted digital identity and database checks | FATF recognizes digital ID as a possible source for customer due diligence where the system’s assurance and reliability are assessed in context. National or commercial databases and eID schemes may provide stronger corroboration than document transcription alone, depending on access and jurisdiction. | OCR is not authoritative identity verification. The POC should label the source of every field and distinguish document-derived values from externally corroborated values; external authoritative lookups are out of scope unless later selected. |
| Internal/manual operating model | Teams may use spreadsheets, inboxes, document viewers, shared screening tools, and case-management systems, with policy decisions made by trained staff. This can be flexible but may involve repeated entry and fragmented evidence. | The POC can show one consolidated review journey and a structured audit record. Whether this improves throughput or quality must be measured against a defined baseline. |
| Custom-built / composable stacks | Organizations integrate OCR, identity, screening, rules, case management, storage, and reporting through APIs and internal services. | Integration, data lineage, vendor dependency, policy ownership, and consistent audit identifiers become key design concerns. The POC can use adapter-like boundaries and synthetic fixtures to expose these concerns without claiming broad integration. |

Representative primary product references: [Sumsub ID verification](https://docs.sumsub.com/docs/identity-verification), [Sumsub verification workflows](https://docs.sumsub.com/docs/user-verification), [Veriff identity verification](https://www.veriff.com/product/identity-verification), [Trulioo document verification](https://www.trulioo.com/products/document-verification), [Persona individual verification and Cases](https://help.withpersona.com/articles/2zTxJpHEHx8vc0WSf9H5DA/). Vendor pages describe vendor capabilities and are not independent comparative evaluations.

### 2.3 Major gaps and opportunity areas

The points below are **design risks and evaluation opportunities**, not assertions that every existing provider lacks the capability. Public product descriptions do not establish comparative error rates, coverage for every document, or how a particular customer has configured its controls.

| Gap / risk to investigate | Why it matters | Proposed POC response / evaluation |
|---|---|---|
| Extraction confidence can be mistaken for truth | OCR can misread low-quality images, layout variants, handwriting, transliteration, or fields with similar characters. A plausible value may still be wrong. | Show field-level confidence, source location/provenance, missing/ambiguous values, and validation results. Escalate low-confidence critical fields. Evaluate by field and document class, not only whole-document pass rate. |
| Document validity and identity ownership are different questions | A readable or apparently valid document does not establish that it is genuine, current, issued by an authoritative source, or belongs to the person presenting it. | Separate “extracted,” “format-checked,” “cross-field consistent,” “authenticity checked,” and “identity corroborated” states. In the synthetic POC, mark unavailable checks as not performed. |
| Sanctions name matching creates both false positives and missed matches | Spelling, aliases, transliteration, word order, incomplete data, and common names affect matching. A high string score does not prove a match; a low score does not prove absence. OFAC advises comparing the complete listing with available identifiers and notes that many alerts are false positives. | Display candidate evidence and the specific fields that agree/disagree; use conservative thresholds and escalation bands. Keep sample list version/date in the record. Do not label a “no sample hit” as sanctions clearance. |
| Rules and policies vary by jurisdiction and institution | Customer types, products, geography, screening scope, escalation obligations, retention and reporting requirements differ. A global-looking flow can conceal policy assumptions. | Make jurisdiction and policy assumptions explicit inputs to a future design. For this POC, avoid jurisdictional claims and use configurable illustrative rules. FATF guidance frames digital-ID suitability and CDD as risk-based and context-dependent. |
| Opaque automation weakens reviewer control | A reviewer cannot make a sound decision from an unexplained score or summary without seeing source evidence, uncertainty, and triggered policy. | Keep reviewer approval as a mandatory gate for escalated cases. Show original synthetic document, extracted values, matching rationale, triggered rules, and editable disposition with reason. Capture reviewer identity/time. |
| Audit events may not reconstruct the decision | A final status alone does not show which document/version, list snapshot, model/config, rules, or reviewer evidence produced it. | Record a linked, timestamped event sequence for upload, extraction, validation, screening, rule evaluation, reviewer actions, and final disposition; include versions and reason codes. Define tamper resistance and access controls as production follow-up. |
| Performance claims can obscure uneven quality | Aggregate accuracy or average processing time can hide failures by document type, language, image quality, or customer segment. Vendor marketing metrics are not directly comparable. | Define a synthetic test corpus with positive, negative, boundary, and failure cases. Report per-scenario outcomes, false alerts, missed seeded matches, abstentions/escalations, and latency; do not extrapolate to live customers. |
| Privacy and data minimization are foundational | KYC documents and biometrics can be highly sensitive. Storing more data or sending it to an external model/provider expands exposure and governance needs. | Use synthetic-only data; minimize retained fields; document retention/deletion and access-control assumptions. Production assessment must address applicable privacy law, data residency, processor contracts, and security controls. |
| AI agents introduce new failure and permission risks | Models may hallucinate explanations, be manipulated by document text (prompt injection), call unauthorized tools, or blur extracted facts with generated inference. | Treat documents as untrusted input; keep sanctions/rules lookup deterministic and allow-listed; constrain agent permissions; validate structured outputs; prevent model text from directly approving/declining; log model/tool/config versions and fallback paths. |

These opportunities follow from the scope of public product descriptions and guidance, not from proof of universal shortcomings. FATF’s [Guidance on Digital ID](https://www.fatf-gafi.org/en/publications/financialinclusionandnpoissues/documents/digital-identity-guidance.html) calls for assessing whether a digital-ID system is appropriate for customer due diligence. The [EBA remote customer onboarding guidelines](https://www.eba.europa.eu/legacy/regulation-and-policy/regulatory-activities/anti-money-laundering-and-countering-financing-4) similarly expect institutions to assess a solution against identified ML/TF risks and integrate it into internal controls. OFAC’s [potential-match guidance](https://ofac.treasury.gov/faqs/5/) supports multi-identifier review rather than treating a name alert as a final decision. Its [Sanctions Compliance Framework](https://ofac.treasury.gov/system/files/126/framework_ofac_cc.pdf) emphasizes risk assessment, internal controls, testing/auditing, and training.

### 2.4 Target customers and users

**Primary organizational audience for this POC:** teams evaluating or designing digital customer-onboarding operations that need an auditable handoff from document extraction and list screening to a human decision. Likely early adopters include:

- Fintechs, neobanks, payment providers, lenders, and digital financial services with remote onboarding and a meaningful manual-review queue.
- Banks and regulated financial institutions exploring workflow automation around existing IDV/AML vendors, subject to internal security, procurement, and model-risk review.
- Virtual asset service providers and marketplaces that must assess identity and financial-crime risk, subject to the rules of their operating jurisdictions.
- Compliance technology teams and system integrators prototyping case orchestration, reviewer experience, or evidence/audit workflows.

**Operational users:** KYC analysts, sanctions/AML investigators, onboarding operations leads, compliance policy owners, quality assurance reviewers, and auditors. **Technical stakeholders:** product managers, security/privacy teams, data/ML engineers, enterprise architects, and vendor/integration owners.

The POC is not aimed at consumers as a standalone identity service, nor at replacing a regulated institution’s policy owner or compliance function. A later production business case would need a named customer segment, jurisdiction, volumes, document mix, current vendor stack, current manual-review baseline, and measurable cost/quality targets.

### 2.5 Business impact hypothesis

| Potential benefit | POC measure (to be established) | Guardrail |
|---|---|---|
| Less routine manual handling | Reviewer time per synthetic case, split by routine versus escalated cases | Compare with a documented manual baseline using the same case set |
| More consistent escalations | Share of seeded cases routed to the intended queue and agreement with expected rule outcomes | Test ambiguous and conflicting evidence; never optimize only for fewer escalations |
| Better reviewer context | Time to locate evidence and completeness of reviewer rationale | Reviewer retains final disposition authority |
| More reconstructable decisions | Percentage of workflow actions with required actor, timestamp, evidence/version references, and reason | Do not call a basic application log a tamper-proof audit system |
| Faster processing | End-to-end processing latency and queue time in the POC | Measure on stated local hardware and sample size; label projections separately |
| Safer automation boundaries | Count of prohibited autonomous final decisions; successful fail-closed behavior for missing/uncertain evidence | The agent must not approve a customer or clear a sanctions hit on its own |

Potential reduction in cost, onboarding friction, fraud, or compliance exposure is a **hypothesis**, not a result. No benefit should be claimed until measured against an explicit baseline.

### 2.6 Existing approach versus proposed POC

| Parameter | Common existing approach | Proposed POC contribution |
|---|---|---|
| Processing | IDV and screening products automate many checks; internal operations may combine these with manual tools and queues. | Demonstrate an end-to-end, narrow workflow over synthetic inputs: extract → validate → sample screen → apply escalation rules → human disposition. |
| Decisioning | Vendor/platform rules can automatically approve, decline, or route according to customer configuration. | Explicit approval gate for escalated cases and visible reasons for every route. No autonomous final approval or sanctions clearance. |
| Evidence | Capabilities vary; platforms document reports, case context, or audit history. | Make field provenance, uncertainty, list fixture/version, rule triggers, and reviewer rationale visible together in the demo record. |
| Screening | Commercial screening commonly provides current lists and configurable matching/monitoring under vendor-specific coverage. | Small, synthetic sample-list check to validate workflow and explainability only; no live screening or completeness claim. |
| Reliability | Production platforms may have broad document libraries, integrations, operational teams, and service commitments. | Limited document formats and synthetic scenarios; measure known behavior and fail safely when input is unsupported or ambiguous. |
| Business value | Established providers may reduce integration burden but introduce licensing, configuration, data-flow, and dependency considerations. | Help the sponsor assess the human-gated workflow and integration requirements before selecting/building production components. |

### 2.7 Scope boundary and assumptions for the business case

- Inputs are synthetic identity documents and synthetic or clearly identified sample list records only.
- The POC tests document-field extraction, basic consistency/format checks, sample sanctions candidate matching, escalation rules, human approval, and event logging.
- The POC does not prove document authenticity, identity ownership, liveness, government-record corroboration, global sanctions coverage, ongoing monitoring, or regulatory compliance.
- A “no candidate found” result means only that no candidate was found in the named sample fixture under the stated matching configuration.
- Target geography, document types, intended customer segment, and current-state baseline remain sponsor decisions; these are required before a production-oriented design or regulatory mapping.
- All performance and business impact values are to be measured during implementation. No actual results exist at proposal stage.

## Sources

1. FATF, [Guidance on Digital ID](https://www.fatf-gafi.org/en/publications/financialinclusionandnpoissues/documents/digital-identity-guidance.html), 6 March 2020.
2. European Banking Authority, [Guidelines on the use of remote customer onboarding solutions](https://www.eba.europa.eu/legacy/regulation-and-policy/regulatory-activities/anti-money-laundering-and-countering-financing-4), final guidelines published 2022.
3. U.S. Treasury OFAC, [FAQ 5: assessing potential sanctions matches](https://ofac.treasury.gov/faqs/5/).
4. U.S. Treasury OFAC, [A Framework for OFAC Compliance Commitments](https://ofac.treasury.gov/system/files/126/framework_ofac_cc.pdf).
5. Sumsub, [ID verification](https://docs.sumsub.com/docs/identity-verification) and [user verification workflows](https://docs.sumsub.com/docs/user-verification).
6. Veriff, [Identity verification product overview](https://www.veriff.com/product/identity-verification).
7. Trulioo, [Document verification](https://www.trulioo.com/products/document-verification).
8. Persona, [Individual verification and case review](https://help.withpersona.com/articles/2zTxJpHEHx8vc0WSf9H5DA/).
