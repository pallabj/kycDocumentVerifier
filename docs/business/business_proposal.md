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
| Target audience | Customer organizations: fintechs, banks, payment service providers, lenders, neobanks, digital financial services, virtual asset service providers, and marketplaces. Users: KYC operations, AML/compliance, fraud operations, product, engineering, and audit teams. |
| Target geography / local market | India, United States, and United Kingdom as limited test markets. Use synthetic data and a clearly labelled sample sanctions dataset; this selection does not imply full country or regulatory coverage. |
| POC owner / technical reviewer | Owner: Pallab Jyoti Singha; technical reviewer: N/A for now (to be added after technical work is complete) |
| Start / submission date | Start: 22 December 2026; submission: 8 January 2027 |
| Effort budget | 60 engineering hours, per the supplied POC template |
| Complexity | High |
| Repository / deployment URL | Repository: [github.com/pallabj/kycDocumentVerifier](https://github.com/pallabj/kycDocumentVerifier); deployment: To be assigned if applicable |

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

**Target customer groups for this POC:** teams in the following organization types that evaluate or design digital customer-onboarding operations and need an auditable handoff from document extraction and list screening to a human decision. The POC demonstrates a shared workflow and is not customized to the policies of any one segment:

- Fintechs, neobanks, payment providers, lenders, and digital financial services with remote onboarding and a meaningful manual-review queue.
- Banks and regulated financial institutions exploring workflow automation around existing IDV/AML vendors, subject to internal security, procurement, and model-risk review.
- Payment service providers, payment processors, and merchant-acquiring businesses onboarding individuals, merchants, or business representatives.
- Virtual asset service providers and marketplaces that must assess identity and financial-crime risk, subject to the rules of their operating jurisdictions.
- Consumer and business lenders that collect identity and, where relevant to the credit product, income or employment evidence.
- Compliance technology teams and system integrators prototyping case orchestration, reviewer experience, or evidence/audit workflows.

**Operational users:** KYC analysts, sanctions/AML investigators, onboarding operations leads, compliance policy owners, quality assurance reviewers, and auditors. **Technical stakeholders:** product managers, security/privacy teams, data/ML engineers, enterprise architects, and vendor/integration owners.

The POC is not aimed at consumers as a standalone identity service, nor at replacing a regulated institution’s policy owner or compliance function. A later production business case would need a named customer segment, jurisdiction, volumes, document mix, current vendor stack, current manual-review baseline, and measurable cost/quality targets.

### 2.5 Business impact hypothesis

**Business baseline:** To be measured during the POC. Use the same fixed synthetic cases to compare a manual-review flow with the assisted case view; report the measurement method and sample size. This establishes a reproducible POC baseline, not a live-customer operational baseline.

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
- India, the United States, and the United Kingdom are selected as limited POC test markets, not as a claim of comprehensive country coverage. The document catalog below is proposed for representative synthetic scenarios. Customer-specific policies, wider document variants, and the current-state baseline remain to be confirmed before production-oriented design or regulatory mapping.
- All performance and business impact values are to be measured during implementation. No actual results exist at proposal stage.

### 2.8 Proposed synthetic document set

The POC will cover three document purposes in each selected market: **identity**, **address**, and **income/employment**. These are representative examples for workflow testing, not a universal list of required or accepted documents. Institutions choose evidence according to product, customer risk, policy, and applicable jurisdiction. In particular, ordinary KYC does not universally require proof of income; it is included here to demonstrate extraction and cross-document consistency for use cases such as lending or enhanced onboarding.

| Market | Purpose | Candidate synthetic document types | Example fields to extract / compare |
|---|---|---|---|
| India | Identity | Passport; Election Commission voter identity card (EPIC) | Name, date of birth, document number, issue/expiry where present, address where present |
| India | Address | Utility bill; bank statement | Customer/account holder name, service or mailing address, issuer, statement/bill date, account reference (masked) |
| India | Income / employment | Salary slip; Form 16 (salary TDS certificate) | Employee name/ID, employer, pay period, gross/net pay, annual salary and tax fields, financial/tax year |
| United States | Identity | U.S. passport; state-issued driver’s license (one illustrative state layout only) | Name, date of birth, document number, state/issuer, expiry, address if present |
| United States | Address | Utility bill; bank statement | Account holder, residential/mailing address, issuer, statement date, masked account reference |
| United States | Income / employment | Pay stub; Form W-2 (Wage and Tax Statement) | Employee and employer names, pay period or tax year, wages, withholding, year-to-date amounts |
| United Kingdom | Identity | UK passport; UK photocard driving licence | Name, date of birth, document number, issuing authority, expiry, address if present |
| United Kingdom | Address | Council Tax bill; bank/building society statement (utility bill as an alternate test case) | Name, address, issuing authority/provider, billing or statement date, masked account reference |
| United Kingdom | Income / employment | Payslip; P60 for employed income; SA302 tax calculation plus tax-year overview for self-employed income | Name, employer where applicable, pay/tax year, gross pay, tax/NI fields, self-assessment income/tax totals |

**Evidence basis and limits:** RBI’s current KYC direction defines Officially Valid Documents (OVDs), and separately describes limited-purpose address evidence; it does not make every document in the table universally interchangeable. The [RBI KYC Master Direction](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=11261) and [June 2025 KYC FAQ](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/KYC09062025.pdf) are the India references. In the US, FinCEN’s bank Customer Identification Program is risk-based and provides for documentary and non-documentary methods; it does not create a single universal document checklist for all customer onboarding. See the [FFIEC CIP manual](https://bsaaml.ffiec.gov/manual/AssessingComplianceWithBSARegulatoryRequirements/01) and CFPB’s [mortgage application document examples](https://www.consumerfinance.gov/owning-a-home/prepare/create-a-loan-application-packet/). For the UK examples, GOV.UK publishes an [identity evidence checklist](https://www.gov.uk/government/publications/proof-of-identity-checklist/proof-of-identity-checklist), and HMRC explains [P60](https://www.gov.uk/paye-forms-p45-p60-p11d//p60) and [SA302](https://www.gov.uk/sa302-tax-calculation) income evidence. The accepted evidence still depends on the institution and use case.

**Recommended implementation subset for the 60-hour POC:** one synthetic example for each of the three purposes in each market (nine base documents), with controlled variants for poor image quality, missing/expired fields, name/address mismatch, and inconsistent income values. Use simplified, clearly watermarked synthetic layouts rather than reproducing usable government documents. The broader list above is the scenario catalog; the POC should not claim to support all issuers, states, document versions, languages, or layouts. A complete document-type extraction inventory is a future expansion.

Candidate core set: India passport + utility bill + salary slip; US passport + bank statement + pay stub; UK passport + council tax bill + payslip. If time permits, add annual-income layouts (India Form 16, US W-2, and UK P60) and one UK self-employment case (SA302 plus tax-year overview). Do not treat extracted values as externally verified.

### 2.9 Country × customer-group coverage matrix

The document set is designed to exercise the same **natural-person review workflow** for every listed customer group. It cannot cover every document, institution policy, applicant circumstance, or jurisdictional rule. “Covered” below means that a synthetic scenario is in the proposed POC test set; it does not mean the POC can legally or operationally onboard that real-world segment.

| Country | Banks / fintechs / neobanks / digital finance / VASPs | Payment providers / processors | Consumer lenders | Marketplaces | Business / merchant customers | Compliance technology / system integrators |
|---|---|---|---|---|---|---|
| India | **Covered (individual applicant):** passport + address evidence + salary slip; test sample sanctions match and human review | **Covered (individual user/representative only):** same natural-person pack | **Covered (individual borrower):** identity + address + salary slip; Form 16 as an extended income scenario | **Covered (individual seller/user only):** same natural-person pack | **Out of scope (KYB):** no incorporation, registration, ownership, or business-address pack | **Covered as evaluator:** can inspect the same case and audit workflow; not an applicant-document category |
| United States | **Covered (individual applicant):** passport + address evidence + pay stub; test sample sanctions match and human review | **Covered (individual user/representative only):** same natural-person pack | **Covered (individual borrower):** identity + address + pay stub; W-2 as an extended income scenario | **Covered (individual seller/user only):** same natural-person pack | **Out of scope (KYB):** no formation, EIN, beneficial ownership, or business-address pack; driver’s-license layout is only one illustrative state | **Covered as evaluator:** can inspect the same case and audit workflow; not an applicant-document category |
| United Kingdom | **Covered (individual applicant):** passport + council tax/address evidence + payslip; test sample sanctions match and human review | **Covered (individual user/representative only):** same natural-person pack | **Covered (individual borrower):** identity + address + payslip; P60 and one SA302/tax-year-overview case as extended income scenarios | **Covered (individual seller/user only):** same natural-person pack | **Out of scope (KYB):** no Companies House, incorporation, ownership, or business-address pack | **Covered as evaluator:** can inspect the same case and audit workflow; not an applicant-document category |

**Coverage rules and exclusions**

- **Identity and address:** the base workflow tests one representative synthetic layout per country and purpose. Variants exercise unreadable/low-confidence fields, expired or missing values, and name/address mismatches. They do not represent all issuers, document generations, language/script combinations, residency types, or acceptable evidence routes.
- **Income:** included when the use case calls for affordability or source-of-income evidence; it is not assumed to be a universal KYC requirement. Salaried and self-employed income documents have different structures. The proposed core set tests one salaried example per country; annual tax forms and a UK self-employment example are extensions.
- **Business onboarding (KYB):** out of scope for this document set. Business customers may require legal-entity existence, registration, ownership/control, beneficial-owner identity, and business-address evidence. Individual documents for a merchant representative or beneficial owner do not verify the business itself.
- **Payments and marketplaces:** the matrix covers individual customers, users, sellers, or authorized representatives only. Merchant/entity onboarding, source-of-funds evidence, transaction monitoring, and business ownership checks are not covered.
- **Sanctions:** sample-list screening is a separate workflow check over synthetic identities and a sample list; it is not country-complete screening and does not establish clearance.
- **Safe synthetic artifacts:** use clearly watermarked, fictional, non-functional layouts. Do not reproduce production-ready government credentials or use real personal data.

Therefore, we can deliberately include **all listed organization groups as workflow audiences** and test representative individual-document scenarios across all three selected countries, while explicitly marking KYB and the long tail of document/regulatory variation as out of scope. Any claim of “each and every case” would require defined jurisdiction-by-jurisdiction policy, document-version inventories, authoritative verification integrations, and a much larger validated corpus than a 60-hour POC permits.

### 2.10 Human review in existing KYC platforms and POC opportunity

Public vendor documentation shows that human review is already a normal part of commercial identity and AML operations. Automation commonly performs intake and initial checks, then leaves unresolved, contradictory, or higher-risk cases for a customer’s operations or compliance staff. Details differ by provider and configuration.

| Provider / source | Documented human-review pattern | Reviewer-facing information and actions | Operational control / traceability |
|---|---|---|---|
| **Sumsub** | Applicants can enter statuses such as Pending, Requires action, or on hold for manual review. Profiles and AML alerts can be reviewed in the Dashboard. | Officers can inspect applicant/document/check outcomes, resolve watchlist matches (including false positives), approve, reject with a reason, or request resubmission. Manual review can be assigned to an officer. | Configurable roles restrict what staff can see or do. AML screening events record timestamp, actor, device/IP, status and reason changes. |
| **Persona** | Workflows can route cases to human review; Cases group evidence and history. Its newer Case Review Agents can recommend, resolve configured eligible cases, or escalate to people depending on policy and settings. | Reviewers see submitted evidence, verification and screening results, prior history, and case context; they can investigate and record a disposition. | Workflows, Cases, role-based access, and case histories provide configurable handoffs and audit records. Agent tool access and decision authority are separately configurable. |
| **Veriff** | A submission requiring additional review may be manually checked by a verification specialist. Customer teams can find and review verification sessions in the portal. | Portal documentation describes search/filtering for sessions and viewing verification details, document data, status, and risk labels. Provider help notes manual specialist review for cases needing it. | Session status and webhook details expose progress/result information to the customer integration. Public materials reviewed here give less detail about customer-defined case dispositions than Persona or Sumsub. |
| **Entrust / Onfido** | Product documentation describes automated document checks and human review for some checks or warning cases; the final service configuration determines whether expert review is included or the customer’s own team reviews. | Reports provide extracted and checked data to the business client; client operations can use the report with other information to decide what to do. | The business client remains responsible for its own onboarding decision and policy. Public product descriptions distinguish automated check outputs from the client’s final decision. |

Sources: [Sumsub applicant statuses](https://docs.sumsub.com/docs/applicant-statuses), [manual approval/rejection](https://docs.sumsub.com/docs/approve-and-decline-applicants-manually), [user roles](https://docs.sumsub.com/docs/user-roles), and [AML screening events](https://docs.sumsub.com/docs/aml-screening-events); [Persona individual verification and Cases](https://help.withpersona.com/articles/2zTxJpHEHx8vc0WSf9H5DA/), [Cases](https://withpersona.com/product/cases), and [Case Review Agents](https://help.withpersona.com/articles/44UKvqlhVbsaNTcVDrepbD/); [Veriff review portal](https://devdocs.veriff.com/docs/how-to-review-verification-in-veriff-customer-portal) and [manual specialist review](https://support.veriff.com/s/article/Follow-these-steps-to-verify-your-account); [Entrust/Onfido document check](https://support.identity.entrust.com/s/article/Document-Verification-Identity-Document-Check) and [ICO sandbox report on Onfido’s human-in-the-loop service](https://ico.org.uk/media2/for-organisations/documents/2618551/onfido-sandbox-report.pdf). Product behavior is plan-, configuration-, and date-dependent; links describe vendor documentation rather than independent performance evidence.

#### What makes manual review easier for operations

Across these documented patterns, the practical operating model is: **collect and run configured checks → route exceptions → gather evidence in a case → review and decide → record the outcome and any follow-up**. A reviewer needs to understand not only that a case was flagged, but which evidence caused the flag, what was uncertain, what policy/rule applies, what action is permitted, and what has already happened.

The POC will test whether the following design reduces avoidable reviewer effort while preserving control:

| Operational pain point to test | POC feature | How the feature may help | Measure in the POC |
|---|---|---|---|
| Reviewer must open documents and separately locate extracted data | A single case view with the synthetic source document beside extracted fields and source/provenance | Reduces switching and lets the reviewer verify a field against its source | Time and number of navigation steps to find required evidence |
| A generic “flag” does not show why the case needs attention | Explainable flags showing low-confidence/missing fields, mismatches, sample-list candidate identifiers, and triggered rules | Helps the reviewer focus on the relevant evidence and distinguish a data-quality issue from a possible risk match | Correct identification of seeded reasons; reviewer time per case |
| Cases can be handled inconsistently or closed without a clear rationale | Structured outcomes (approve, reject, request information, escalate), reason codes, and mandatory note for consequential disposition | Prompts consistent handling and leaves a usable explanation for a later reviewer | Agreement with expected scenario routing; completeness of disposition reasons |
| Cases with unresolved risk may proceed accidentally | Explicit approval gate; unresolved sample-list matches or critical missing/uncertain fields remain blocked and escalate | Makes the configured control visible and fail-closed in the demonstration | Count of seeded unresolved cases that remain blocked; zero prohibited autonomous final decisions |
| It is hard to reconstruct what the automation and reviewer did | Case timeline logging extraction/check results, list fixture and rule version, reviewer identity, action, reason, and timestamps | Gives the team a case-level sequence of events to inspect | Percentage of required events and references present in the audit record |
| Review queues may prioritize poorly | Visible status and escalation reason for each case; no autonomous prioritization claim in the first slice | Gives a basic basis for queue triage without hiding why the case is waiting | Correct routing and time spent on routine versus escalated synthetic cases |

These are **hypotheses for the POC to measure**, not verified gaps in the named providers. Sumsub and Persona already document several of the same capabilities, including manual decisions, workflow routing, case views, and audit histories. The POC’s contribution is to create a small, inspectable reference workflow for our selected synthetic cases and let the sponsor evaluate its reviewer experience and controls before choosing integrations or a production platform.

#### POC human-review workflow

1. **Prepare case:** normalize fields extracted from the synthetic documents; preserve the source document and field-level evidence/confidence.
2. **Run deterministic checks:** field format and cross-document consistency checks, then a sample sanctions-list comparison with candidate-by-candidate reasons. The language model must not invent matching evidence.
3. **Route:** mark a case routine, needs-more-information, or escalated according to explicit rules. A possible sample-list match, critical missing field, or material mismatch requires human review.
4. **Review:** show the evidence, rule triggered, uncertainty, and permitted next actions together. The reviewer can approve, reject, request more information, or escalate, and records a reason.
5. **Record:** append system and human events with case ID, event time, actor, action, relevant rule/list fixture version, and reason. The POC log is demonstrative and not claimed to be tamper-proof.

**Efficiency acceptance hypothesis:** on a fixed synthetic case set, the consolidated screen should reduce median time to find evidence and complete a disposition versus a baseline where a reviewer uses separate document and result views, without lowering correct escalation or audit completeness. Record both times using the same cases and reviewer instructions. Also report routing correctness, disposition-reason completeness, and false/missed seeded list candidates separately. There is no efficiency claim until this comparison is run; synthetic results do not establish production savings or compliance effectiveness.

## Sources

1. FATF, [Guidance on Digital ID](https://www.fatf-gafi.org/en/publications/financialinclusionandnpoissues/documents/digital-identity-guidance.html), 6 March 2020.
2. European Banking Authority, [Guidelines on the use of remote customer onboarding solutions](https://www.eba.europa.eu/legacy/regulation-and-policy/regulatory-activities/anti-money-laundering-and-countering-financing-4), final guidelines published 2022.
3. U.S. Treasury OFAC, [FAQ 5: assessing potential sanctions matches](https://ofac.treasury.gov/faqs/5/).
4. U.S. Treasury OFAC, [A Framework for OFAC Compliance Commitments](https://ofac.treasury.gov/system/files/126/framework_ofac_cc.pdf).
5. Sumsub, [ID verification](https://docs.sumsub.com/docs/identity-verification) and [user verification workflows](https://docs.sumsub.com/docs/user-verification).
6. Veriff, [Identity verification product overview](https://www.veriff.com/product/identity-verification).
7. Trulioo, [Document verification](https://www.trulioo.com/products/document-verification).
8. Persona, [Individual verification and case review](https://help.withpersona.com/articles/2zTxJpHEHx8vc0WSf9H5DA/).
9. Reserve Bank of India, [Master Direction – Know Your Customer (KYC) Direction](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=11261) and [KYC FAQs (June 2025)](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/KYC09062025.pdf).
10. FFIEC, [Customer Identification Program manual](https://bsaaml.ffiec.gov/manual/AssessingComplianceWithBSARegulatoryRequirements/01); CFPB, [Create a loan application packet](https://www.consumerfinance.gov/owning-a-home/prepare/create-a-loan-application-packet/).
11. GOV.UK, [Proof of identity checklist](https://www.gov.uk/government/publications/proof-of-identity-checklist/proof-of-identity-checklist), [P60](https://www.gov.uk/paye-forms-p45-p60-p11d//p60), and [SA302 tax calculation](https://www.gov.uk/sa302-tax-calculation).
12. Income Tax Department of India, [Forms applicable to salaried individuals](https://www.incometax.gov.in/iec/foportal/help/individual/return-applicable-1?mobile-app=1).
