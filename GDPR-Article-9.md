# GDPR Article 9 in practice — a guide for health-data software

Compiled December 2026.

---

## Contents

- [0. About this guide](#0-about-this-guide)
- [1. The legal frame, for engineers](#1-the-legal-frame-for-engineers)
- [2. Points specific to medical software](#2-points-specific-to-medical-software)
- [3. Architecture and patterns](#3-architecture-and-patterns)
  - [3.1 Foundation: classify once, decide restrictively, write it down](#31-foundation-classify-once-decide-restrictively-write-it-down)
  - [3.2 Network exposure](#32-network-exposure)
  - [3.3 Authentication and sessions](#33-authentication-and-sessions)
  - [3.4 Authorisation](#34-authorisation)
  - [3.4a People: data that must not leave, staff access over time, confidentiality undertakings](#34a-people-data-that-must-not-leave-staff-access-over-time-confidentiality-undertakings)
  - [3.5 Encryption at rest](#35-encryption-at-rest)
  - [3.5a Post-quantum cryptography](#35a-post-quantum-cryptography)
  - [3.6 Search without blind indexes over quasi-identifiers](#36-search-without-blind-indexes-over-quasi-identifiers)
  - [3.7 The audit log](#37-the-audit-log)
  - [3.8 Data minimisation in every output](#38-data-minimisation-in-every-output)
  - [3.9 The clinical record: integrity, versions, concurrent edits](#39-the-clinical-record-integrity-versions-concurrent-edits)
  - [3.10 Deletion and retention](#310-deletion-and-retention)
  - [3.11 Consents](#311-consents)
  - [3.12 Transparency notices](#312-transparency-notices)
  - [3.13 Devices: mobile and shared devices](#313-devices-mobile-and-shared-devices)
  - [3.14 Printing and paper](#314-printing-and-paper)
  - [3.15 Files, uploads and untrusted documents](#315-files-uploads-and-untrusted-documents)
  - [3.16 Third parties: processors, integrations, e-mail and AI assistants](#316-third-parties-processors-integrations-e-mail-and-ai-assistants)
  - [3.16a Voice calls, voicemail, transcripts and audio](#316a-voice-calls-voicemail-transcripts-and-audio)
  - [3.17 AI and large language models](#317-ai-and-large-language-models)
  - [3.18 Backups](#318-backups)
  - [3.19 Logging, URLs and the browser](#319-logging-urls-and-the-browser)
  - [3.20 CI/CD and engineering practice](#320-cicd-and-engineering-practice)
  - [3.21 Operations](#321-operations)
  - [3.22 Incident response](#322-incident-response)
  - [3.23 People and organisation](#323-people-and-organisation)
- [4. A DPIA outline and a one-page checklist](#4-a-dpia-outline-and-a-one-page-checklist)
- [5. Common design trade-offs](#5-common-design-trade-offs)
- [Appendix A. German terms you will meet](#appendix-a-german-terms-you-will-meet)
- [Appendix B. Public sources](#appendix-b-public-sources)

---

## 0. About this guide

### 0.1 Purpose

This guide is for teams that build or run software processing health data in Germany and the EU. It is compiled from
the law, the guidance of the data protection authorities and common engineering practice, and arranges them as rules a
team can apply: what the law asks, what follows for the design, and the patterns that make it hold in a running system.
Its examples come from health and social care — practice systems, clinic modules, therapy documentation, patient apps,
and the scheduling, messaging, documents and billing around them. In such software the clinical notes are health data
under Article 9 GDPR, and so — by context — is almost everything else it holds.

### 0.2 Audience

- A team designing new medical or health software (a practice system, a clinic module, a patient app, a therapy
  documentation tool).
- The people who run such software: the controller (practice owner, clinic management), the administrator, the
  operator of the servers.
- Anyone who has to explain to a data protection officer, a client or an auditor what the software protects and what it
  does not.

### 0.3 Disclaimer — read this first

**This is engineering guidance, not legal advice.** It describes technical and organisational measures and the
reasoning behind them. This guide was compiled with AI assistance and reviewed by no lawyer and no data protection
officer. Laws, court decisions, guidance and adequacy decisions change — some of the points below can be false by the
time you read them.

Before you rely on any statement about the law, **have a lawyer specialised in medical and data-protection law and a
data protection officer (DPO) confirm it for your facts.** Section 2 in particular is a list of pointers, each marked
*check this*, not research. Where a norm number or date is given, read the current consolidated text.

### 0.4 How to read it

- Section 1 explains each relevant norm in one or two sentences and what it means for an engineer.
- Section 2 lists points specific to medical software (medical-device law, record-keeping duties, hospital IT security,
  the telematics infrastructure, websites and trackers, research, minors).
- Section 3 is the core: each pattern as **Rule → Why → How → Pitfalls**.
- Section 4 gives a DPIA outline and a checklist a team can tick.
- Section 5 lists common design trade-offs: an option, its risk and a safer alternative.

**Markers used throughout:**

- **[MEDICAL]** — a point that matters mainly for medical software (devices, clinical records, hospitals); less
  settled than the rest, so read it with your regulatory adviser. Everything not marked is meant to hold for any
  software that processes health data.
- **Check this** — the guide cannot be sure; verify before relying on it.

Values that are settings rather than norms — time-outs, lockouts, thresholds, retention schedules — are deliberately
left open. Set your own from your risk assessment and document them.

### 0.5 Ten rules, if you read nothing else

These are **recommendations**. Where they go beyond what the law requires, they say so ("stricter than the legal
minimum"); the law itself asks for measures appropriate to the risk (Art. 32 GDPR, § 22(2) BDSG).

1. **Treat everything that reveals who is a patient as Article 9 data** — names, calendars, phone numbers, SMS logs,
   e-mail subjects — not only the clinical notes.
2. **Base the care record on Article 9(2)(h) and professional secrecy, not on consent.** Use consent only for optional
   extras such as reminders — and remember that a release from professional secrecy is a different thing (1.1).
3. **Patient records are never reachable from the internet.** The staff application and its API answer only through a
   VPN; no public route ever serves a record, a note, a document, a report or a list of patients. An internet path that
   is truly needed (for example a patient portal or a partner interface) opens separately, with a written threat
   table, behind a switch that is off by default, and carries only its narrow data — never a record. No norm names a
   VPN (Art. 32 asks for measures appropriate to the risk); this is a firm rule of this guide, not a default to trade
   for convenience (3.2).
4. **One policy layer decides every access, deny by default.** One narrow read gate for the most sensitive kind of
   document; management's wider access is allowed but logged as elevated.
5. **Encrypt every personal field and every file inside the application** with authenticated encryption (stricter than
   the legal minimum: the law names encryption as a measure to weigh); keep the keys outside the database; build no
   searchable index over quasi-identifiers such as the date of birth.
6. **Log every write and every read** in an append-only, hash-chained audit log that itself contains no personal data
   in clear (the law asks for input control; logging reads is a choice, and the authorities' expectation for clinical
   systems).
7. **Nothing leaves the system with more than its recipient needs**: name-free messages, closed response schemas,
   small-count suppression in statistics.
8. **Records are never silently changed or deleted.** Corrections are new entries; deletions are named exceptions
   guarded by the database; retention periods are the controller's legal decision.
9. **Every third party is either a contracted processor** (processing agreement; EU/EEA location as policy, required by
   sector law in some cases; a § 203 StGB secrecy obligation where it applies, in writing as proof) **or receives
   nothing.** The same circle holds inside: every person signs a confidentiality undertaking before her account
   exists, patient data never go to a private device, account or messenger, and her access ends on her last day
   (3.4a).
10. **Prove it, and say what is not protected**: tests on the raw wire, CI gates that make rules mechanical, restore
    tests that decrypt, and a written list of the residual risks the controller has accepted.

---

## 1. The legal frame, for engineers

Each entry: what the norm says, in plain words, and what it means for the people who build and run the software.
German law is included because this guide is written for Germany; in other EU states, look for the national
equivalents.

### 1.1 Article 9 GDPR — the special categories

**What it says.** Article 9(1) prohibits processing of special categories of personal data: racial or ethnic origin,
political opinions, religious or philosophical beliefs, trade-union membership, genetic data, biometric data used to
identify a person, **data concerning health**, and data concerning sex life or sexual orientation. Processing is
allowed only if one of the conditions of Article 9(2) applies. "Data concerning health" (Art. 4(15)) includes
information about the provision of health care that reveals something about a person's health. The CJEU (C-184/20,
01.08.2022) held that data which reveal a special category **indirectly** — by inference — are covered too, and
(C-21/23, 04.10.2024) that the data a customer enters when ordering pharmacy-only medicines online are health data, even
without a prescription: "health data" is broad.

**For the engineer.** Classify the whole system, not just the "clinical" fields. For a psychiatric practice, an
addiction clinic or a psychotherapy practice, the mere fact that someone is a patient reveals health: the patient list,
the appointment calendar, a phone number in the SMS log, the sender name on an e-mail are Article 9 data by context.
Design every channel accordingly.

**The conditions that matter for health software:**

- **Art. 9(2)(h) — health or social care.** Processing necessary for preventive or occupational medicine, the
  assessment of the working capacity of an employee, medical diagnosis, the provision of health or social care or
  treatment, or the management of health or social care systems, on the basis of law or a contract with a health
  professional, and subject to Article 9(3). *For the engineer:* this is the basis of the care record. You do not need,
  and should not build, a GDPR "consent to the processing of my data" checkbox for it (see 3.11) — which does not mean
  that no patient signature is ever needed (see *Three different things* below).
- **Art. 9(2)(c) — vital interests.** Emergency disclosure when the patient is physically or legally unable to consent.
  *For the engineer:* the legal hook for a break-glass disclosure (2.3); log it and its reason.
- **Art. 9(2)(f) — legal claims.** Establishing, exercising or defending legal claims. *For the engineer:* what
  justifies handing records to a lawyer or liability insurer and keeping them beyond the duty period where a claim is
  realistic (2.2).
- **Art. 9(2)(i) — public health.** For reasons of public interest in public health (cross-border threats, quality
  and safety of care and of medicinal products or devices), on the basis of law with safeguards such as professional
  secrecy. *For the engineer:* rarely the basis of a product itself; it can cover reporting and vigilance duties that a
  law imposes.
- **Art. 9(2)(a) — explicit consent.** Specific, informed, freely given, unambiguous, explicit, revocable at any time.
  *For the engineer:* use it only for optional extras (reminders by SMS or e-mail), or as an additional safeguard
  before something unusual (for example sending clinical text to an AI model, 3.17). Consent is fragile where there is
  a power imbalance (Art. 7(4), recital 43): a patient who fears worse care if she refuses is not free.
- **Art. 9(2)(j) — research and statistics**, with national safeguards (in Germany § 27 BDSG). Relevant for research
  exports and some internal statistics; internal planning statistics are often based on (h) together with
  Art. 6(1)(f) — the usual reading, not legal certainty. *Check this* for your case.

**Article 9(3) — professional secrecy.** Data processed under 9(2)(h) must be processed by or under the responsibility
of a professional bound by secrecy. *For the engineer:* everyone who touches the data — staff, IT helpers, hosting and
support — must be inside that circle of secrecy, in writing (the law sets no form; writing is your proof; see § 203
StGB below).

**Article 9(4) — national extra conditions.** Member States may add conditions for genetic, biometric and health data.
This is the hook for German rules on top of the GDPR: § 203 StGB, § 22 BDSG, the state hospital acts and others (1.19).

**Three different things — keep them apart.** A GDPR consent (Art. 9(2)(a)) ≠ a **release from professional secrecy**
(*Schweigepflichtentbindung*, § 203 StGB) ≠ **informed consent to treatment** (§ 630d BGB). Article 9(2)(h) covers the
care record under data protection law, but in Germany a disclosure beyond the treating relationship still needs a legal
permission or the patient's release from secrecy, often together with an Art. 9(2)(a) consent. Examples: a private
billing service or factoring (BGH VIII ZR 296/90, 1991; *check* how far the 2017 reform of § 203(3) StGB changed this);
handing records to a practice buyer (BGH VIII ZR 4/91, 1991; 2.2); reports to insurers or employers; information to
relatives; a GP collecting other providers' findings (§ 73(1b) SGB V). *For the engineer:* a release-of-secrecy record
per recipient and purpose, kept apart from GDPR consents, checked before each such disclosure. *Check this.*

### 1.2 Article 5 — the principles

Each principle becomes a design rule:

| Principle | What it means in the software |
|---|---|
| Lawfulness, fairness, transparency (5(1)(a)) | Every purpose has a basis; the privacy notice says exactly what happens (3.12). |
| Purpose limitation (5(1)(b)) | Data collected for care are not reused for something new without a new basis and a new notice — for example a bulk re-validation of stored addresses against a registry is a new purpose. |
| Data minimisation (5(1)(c)) | Each output carries only what its recipient needs (3.8); data you only transmit are not stored; stored requests are emptied after their purpose. |
| Accuracy (5(1)(d)) | No lost updates (version guards, 3.9); AI output is checked by a human (3.17). |
| Storage limitation (5(1)(e)) | A written deletion concept instead of "keep forever"; backups age out (3.10). |
| Integrity and confidentiality (5(1)(f)) | Encryption, access control, audit log, network boundary (3.2–3.7). |
| Accountability (5(2)) | You must be able to *show* compliance: a decision log, a security document, test evidence. |

### 1.3 Article 6 — the general legal bases

**What it says.** Every processing needs a basis in Article 6(1). The CJEU requires both for Article 9 data
(C-667/21, *Krankenversicherung Nordrhein*, 21.12.2023): an Article 6(1) basis **and** an Article 9(2) condition.

**For the engineer.** List your purposes and give each one basis; the notice names them. A typical mapping:

- **6(1)(b) contract** — appointments, the treatment relationship.
- **6(1)(c) legal obligation** — documentation duties, tax and commercial retention of invoices; arguably also security
  logging and backups as measures required by Art. 32 GDPR and § 22(2) BDSG, which brings no right to object.
- **6(1)(f) legitimate interest** — internal statistics and, in many designs, the access log, backups and security
  monitoring. This basis brings the **right to object (Art. 21)**, which the notice must name.
- **6(1)(a) consent** — only optional channels such as reminders.
- **Public bodies** (public hospitals, health offices) cannot use 6(1)(f) for their tasks (Art. 6(1) subparagraph 2);
  they use (c) or (e) with state law (1.19).

**Logs are Article 9 data too.** An access log of a health record reveals who is a patient, so it needs an Art. 9(2)
condition as well — usually the same (h) with § 22 BDSG, the log being a measure § 22(2) itself names. *Check this.*

### 1.4 Articles 13 and 14 — transparency notices

**What they say.** At collection (Art. 13) — or within a month when the data come from someone else, such as a
referral or an import (Art. 14) — the person is told who the controller is, the purposes and bases, the recipients,
any third-country transfer and its safeguard, retention, her rights and whether she must provide the data. A new
purpose needs the information before the further processing begins (Art. 13(3)). Requests under Articles 15 to 22 are
answered within one month, extendable by two months where necessary (Art. 12(3)).

**Exemption met daily in medicine.** Third-party data in an anamnesis (a relative's illness, a partner's behaviour) come
"from someone else", but those relatives are not informed where a secrecy obligation covers the data (Art. 14(5)(d),
and § 29(1) sentence 1 BDSG). *Check this* for your case.

**For the engineer.** The notice is a product artefact, not a web page written once: versioned, derived from facts in
the system, approved word for word by the controller, and gated in code so an unapproved draft cannot be printed
(3.12).

### 1.5 Articles 15 to 22 — the data subject's rights

- **Access (Art. 15).** A copy of everything: master data, appointments, consents, documents (including withdrawn or
  superseded ones), versions, logs about her where they are her data. The CJEU decided two points that matter for a
  read log: the person is entitled to the dates and purposes of consultations of her data, in principle not to the
  identity of the employees who consulted them (C-579/21, *Pankki S*, 22.06.2023); and Art. 15 requires the **actual
  recipients**, not only their categories (C-154/21, 12.01.2023) — the categories of Art. 13(1)(e) are enough for the
  notice, not for an access request. *Engineer:* plain person-id columns on every row so an export finds everything
  without decrypting the whole database; one printable access report, itself logged, that can list consultations
  (date, purpose, role) and named recipients (3.7).
- **Rectification (Art. 16).** Correct wrong data. *Engineer:* an immutable audit log keeps the old value readable to
  its readers; state this honestly and keep the old value behind the log's strictest view (3.7).
- **Erasure (Art. 17).** Delete when no longer needed, unless a legal retention duty applies (17(3)(b)), public
  health requires it (17(3)(c)) or the data are needed for legal claims (17(3)(e); 2.2). *Engineer:* deletion must
  reach every table, file, version and backup (3.10).
- **Restriction (Art. 18).** The person's right, on four grounds only: accuracy contested, unlawful processing, data
  needed for her legal claims, an objection pending. It is not the legal source of a block during a statutory retention
  period (2.2).
- **Portability (Art. 20).** Only for processing based on consent or contract and carried out by automated means — it
  may apply to a treatment contract — and only for data she **provided** (observed data yes; inferred or derived data
  such as diagnoses no; WP 242 rev.01). *Check this.*
- **Objection (Art. 21).** Against processing based on 6(1)(e) or (f). For statistics, build a way to honour it (an
  exclusion flag). For security logging, compelling legitimate grounds (Art. 21(1)) usually override an objection —
  **never promise an opt-out from the access log**.
- **No solely automated decisions (Art. 22).** A human writes, checks and signs. "Merely nodding through" a machine
  proposal is not human review.

### 1.6 Article 25 — data protection by design and by default

**What it says.** Build protection in from the start; by default, process only what is necessary.

**For the engineer.** Encrypt from the first table, not later. Every new path ships switched off. Defaults are the
restrictive option. Retrofitting encryption means a migration, a re-encryption pass and a window in which both forms
exist on disk.

### 1.7 Article 28 — processors

**What it says.** A service that processes personal data on your behalf must be bound by a contract (in German:
*Auftragsverarbeitungsvertrag*, AVV), in writing or in electronic form (28(9)). The contract names the subject-matter,
duration, nature and purpose of the processing, the types of data, the categories of data subjects and the controller's
rights and obligations (28(3), first sentence). It binds the processor to:

- (a) act only on documented instructions, transfers included — a deviation only where EU or Member State law requires
  it, told to the controller beforehand;
- (b) bind its staff to confidentiality;
- (c) take the measures of Art. 32;
- (d) engage sub-processors only with the controller's prior authorisation (28(2)), passing the same duties down the
  chain (28(4));
- (e) help with the data subjects' rights;
- (f) help with Arts. 32–36 (security, breaches, DPIA);
- (g) delete or return everything at the end, as the controller chooses;
- (h) make available what shows compliance, and allow audits and inspections.

It warns the controller at once of an instruction it thinks unlawful. A processor that decides purposes or means itself
becomes a controller for that part (28(10)).

**For the engineer.**

- **Keep an inventory** of every service that touches the data, including the hidden ones: the SMS app that relays
  through its maker's cloud, voicemail transcription, cloud accounting, workflow automation that stores executions,
  crash reporting, a CDN, push services, the e-mail provider. Maintenance with possible access to data counts as
  processing (German DSK short paper no. 13).
- **A contract that only repeats Art. 28 is not enough** (EDPB Guidelines 07/2020). Name the types of data concretely
  ("special categories under Art. 9" is too vague). The measures must be concrete enough to assess. Nothing mandatory
  may sit only behind a link the provider can change. The contract also covers processing that continues after its end
  (a German state authority's checklist for processing agreements).
- **"Required by law or by order of a public body"** is no documented instruction and frees the processor of nothing.
  Only EU or Member State law justifies a deviation (EDPB Opinion 22/2024). Limit a deletion exception for "the
  processor's legal obligations" the same way.
- **The Commission's standard clauses for Art. 28** (Implementing Decision (EU) 2021/915) are optional. Used unaltered,
  with their annexes filled in, they meet Art. 28(3) and (4), and they may sit inside a wider contract. The transfer
  clauses' modules 2 and 3 (2021/914) already contain the Art. 28 terms (the Commission's questions and answers on the
  clauses).
- **A processing agreement gives no permission under § 203 StGB** (DSK short paper no. 13; the German Medical
  Association and the KBV, 2025). The secrecy obligation of the firm, and of every person it sends, is a clause of its
  own (1.16).
- **Some services are not processors**: tax advisers, lawyers, medical laboratories, private billing services, and a
  successor who takes over the practice's records. Each needs its own legal basis, often the patient's release.
- **Without a contract, a service receives no patient data.** The tick list for one contract is in 3.16.

### 1.7a Article 26 — controllers, joint controllers and the vendor's own role

**[MEDICAL]** Decide the roles in writing before the data model (EDPB Guidelines 07/2020).

- **Joint controllers** (Art. 26) decide purposes and means together: a group practice or medical care centre sharing
  one record, a hospital network, a platform that decides purposes with its customers. They need an arrangement whose
  essence is made available to patients. Partners in a shared building who keep **separate** records but share
  software are not joint controllers — and the software must keep their records separated.
- **The vendor's own purposes.** A vendor that uses customer data for its own ends (product analytics, model
  training, benchmarking) becomes a **controller** for them. It then needs its own Art. 6 and Art. 9 basis, which it
  rarely has, and it discloses secrets outside § 203 StGB. *For the engineer:* no telemetry, analytics or training data
  from customer records; usage metrics only from data that contain nothing of a patient.

### 1.8 Article 30 — records of processing activities

**What it says.** The controller keeps a record of each processing activity: purposes, categories, recipients,
transfers, retention, security measures. The exemption for small organisations does not apply when special categories
are processed.

**For the engineer.** Keep it next to the system's facts table (3.12), with each processor's legal name and seat.
Self-hosting moves duties such as patching to the controller; they belong in this record.

### 1.9 Article 32 — security of processing

**What it says.** Measures appropriate to the risk, considering the state of the art: pseudonymisation and encryption;
confidentiality, integrity, availability and resilience; the ability to restore after an incident; regular testing.

**For the engineer.** The security document *is* the Article 32 description. Write it in the controller's language,
with a section "what is honestly not protected" under each topic, and test restores (3.18). The state of the art now
includes a hybrid post-quantum key exchange for data that must stay confidential for years (3.5a).

### 1.10 Articles 33 and 34 — personal data breaches

**What they say.** Notify the supervisory authority within 72 hours unless the breach is unlikely to result in a risk;
notify the affected people when the risk is high. Encryption that makes the data unintelligible can remove the duty to
inform the people (34(3)(a)). Every breach is documented (33(5)), even when not notified. Where the facts are not yet
complete, notify in phases (33(4)): a provisional notification within the 72 hours, completed later; a late
notification states the reasons for the delay (33(1)).

**In Germany** each state authority takes notifications through its own online form (a PDF form as fallback), and
some charge a private body a fee for handling one. Find your authority's channel before an incident and write it into
the runbook (3.22).

**For the engineer.** EDPB Guidelines 01/2021 give the useful rule of thumb: a stolen device that was **off, encrypted,
strongly protected and backed up** needs only internal documentation; an unencrypted one needs notification to the
authority and the people. Build the audit log well enough to reconstruct what a thief did; write runbooks (3.22).

**If you are the processor.** You notify the controller "without undue delay" (Art. 33(2)); the 72 hours run for the
controller, not for you. You must assist with notification and with the DPIA (Art. 28(3)(f)). Fix a deadline in hours
in the AVV and have a runbook that produces what the controller needs: what happened, which records, since when.

### 1.11 Article 35 — data protection impact assessment (DPIA)

**What it says.** Where processing is likely to result in a high risk, assess it before you start. Large-scale
processing of special categories always needs one (35(3)(b)). The German authorities' must-list under Art. 35(4) (for
the private sector a joint list, version 1.1 of 17.10.2018, published by every state authority) and the EDPB's criteria
(WP 248 rev.01: sensitive data, vulnerable data subjects, new technology, …) make health software a frequent case.
Recital 91: the patients of one individual physician are not "large scale" — **but several entries of the German list
need no large scale at all** (AI that talks with patients, Article 9 data collected through mobile apps; 4.1). The list
is not exhaustive: a processing that is not on it may still need a DPIA.

**For the engineer.** A DPIA is a design document. Write the threat table of each risky path before it opens (4.1).
Article 36: prior consultation of the authority only if the DPIA leaves a high risk you cannot reduce.

### 1.12 Article 37 and § 38 BDSG — the data protection officer

**What it says.** A DPO is required when the core activity is large-scale processing of special categories
(Art. 37(1)(c)). This binds **controllers and processors**: a hospital's patient data are large scale, a single
physician's are not (WP 243 rev.01). In Germany, § 38 BDSG also requires one when, as a rule, at least 20 persons are
constantly involved in automated processing — heads count, not full-time equivalents, so part-time staff, reception
and trainees who use the system count — and **regardless of size whenever a DPIA is required** (§ 38(1) sentence 2).
Once appointed, the DPO's contact details are **published** (the privacy notice) and **communicated to the supervisory
authority** (Art. 37(7)); the German state authorities run online portals for that notification.

**For the engineer.** This applies to you as a processor too: a SaaS vendor hosting many practices' records is the
textbook case and needs its own DPO, whatever its headcount. If your customers are clinics, they will have a DPO who
will ask for your TOMs, your AVV, your sub-processor list and input to their DPIA. Have these ready.

### 1.13 Chapter V (Articles 44 to 49) — transfers to third countries

**What it says.** Personal data may go to a country outside the EU/EEA only with an adequacy decision, appropriate
safeguards (standard contractual clauses, binding corporate rules) plus, in practice, a transfer impact assessment, or
a narrow derogation. Remote access from a third country is a transfer.

**For the engineer.**

- Record the data-centre region of every provider **before** setup.
- **Standard contractual clauses** are Decision (EU) 2021/914: module 2 (controller to processor) or module 3
  (processor to sub-processor) — also down the chain of sub-processors.
- The EU–US Data Privacy Framework (Decision (EU) 2023/1795) covers only the named, certified US entity — check the
  list for each sub-processor, not only for the main provider. It was upheld by the General Court on 03.09.2025
  (T-553/23); the appeal C-703/25 P, lodged on 31.10.2025, is undecided. Treat it as a fact that can expire: if it
  falls, a sentence in your notice is false that day.
- **Remote support or "follow-the-sun" administration from a third country is a transfer**, even when the data stay in
  an EU data centre.
- **Sector rules** go further than the GDPR.
  - **§ 80 SGB X** binds a social body that engages a processor:
    - it tells its supervisory authority in good time beforehand;
    - it uses a non-public processor only where its operations would otherwise be disrupted, or where this is
      considerably cheaper; maintenance with possible access is exempt from that condition, but disruptions are
      reported;
    - the processing stays in the EU/EEA, Switzerland or an adequacy country (§ 80(2) with § 35(7) SGB I).

    A private recipient of social data is bound by § 78 SGB X: the same purpose and the same secrecy. Whether § 80
    reaches that recipient's own processors is unsettled; ask a lawyer.
  - **§ 393 SGB V** binds the service providers of the statutory health insurance (Chapter 4 SGB V: practices,
    hospitals), the insurers and their processors. Cloud processing of health data needs a current C5 Type 2
    attestation (since 01.07.2025), and runs only in Germany, the EU/EEA, an equivalent state (§ 35(7) SGB I) or an
    adequacy country (*check* whether processing in an adequacy country needs a branch in Germany). A US provider
    certified under the Data Privacy Framework is not excluded. Outside that context it is a yardstick.
  - **The DiGA rules** allow only the EU/EEA, Switzerland or adequacy countries (*check this*).
- **§ 203 StGB abroad.** The reasoning of the 2017 reform (BT-Drs. 18/11936) expects secrecy protection abroad
  comparable to Germany's before a helper there is used (*check this*).
- **A non-EU vendor** offering services in the EU needs an EU representative (Art. 27).
- An EU region of a US provider removes the transfer for normal processing but not US jurisdiction (CLOUD Act, 18
  U.S.C. § 2713) — a residual risk for the DPIA, not automatically a ban.
- EDPB Recommendations 01/2020: no technical measure helps when the importer needs the cleartext. End-to-end
  encryption helps only where the provider never needs to read.

### 1.14 § 22 BDSG — the German basis and its required measures

**What it says.** § 22(1) no. 1 (b) BDSG allows processing of special categories for health and social care by, or
under the responsibility of, persons bound by secrecy. § 22(2) then demands "appropriate and specific measures" and
lists **examples** ("can include in particular"): the controller chooses an appropriate set by the state of the art,
cost and risk, and documents the choice. It is not a checklist in which every item is mandatory. Note that it asks for
**input control** (who entered, changed, removed), not for logging reads. The examples map almost one to one onto
features:

| § 22(2) BDSG example measure | Typical feature |
|---|---|
| Technical and organisational measures so that processing follows the GDPR | A policy layer, gates in CI, a security document |
| **Subsequent verification of whether and by whom data were entered, changed or removed** | An append-only, hash-chained audit log (3.7) |
| Sensitisation of the people involved | Confidentiality undertakings, written instructions, regular reviews |
| Appointment of a DPO | Required in many settings (1.12) |
| Restriction of access inside the controller and its processors | Assignment-based access, one narrow read gate for the most sensitive documents (3.4) |
| Pseudonymisation | A random record number used as a pseudonym in every output that carries no name (logs, exports; 1.21) |
| Encryption | Application-level encryption of fields and files (3.5) |
| Confidentiality, integrity, availability, resilience; rapid restore | A VPN boundary, backups pulled off-site, regular restore tests (3.18) |
| Regular review of the measures' effectiveness | An automated daily check and fixed review routines (3.21) |
| Specific rules for transfer or use for other purposes | Closed response schemas; name-free outbound messages; statistics without small counts (3.8) |

### 1.15 § 26 BDSG and co-determination — employee data

The audit log, filtered by person, is a record of each employee's work. Staff must be told. Where a works council
exists, technical systems able to monitor employees are subject to co-determination (§ 87(1) no. 6 BetrVG). The
applicability of § 26(1) BDSG itself is in doubt after CJEU C-34/21 (2023); *check this* with your lawyer. Avoid a
location trail of employees: show no IP address on ordinary work rows of the log (3.7).

### 1.16 § 203 StGB — professional secrecy

**What it says.** Physicians, dentists, pharmacists, psychologists with a state-recognised qualification,
psychotherapists, recognised counsellors (marriage, family, youth, addiction), state-recognised social workers and
others commit a crime if they disclose a secret entrusted to them. § 203(3) sentence 2 allows disclosure to "other
persons who contribute" (IT, hosting, writing work) as far as necessary; § 203(4) sentence 2 no. 1 makes the
professional liable if she did not take care that such a helper was obliged to secrecy (the criminal law sets no form;
writing is your proof). The professional's assistants — medical assistants and trainees — are bound themselves
(§ 203(3) sentence 1 and (4) sentence 1 StGB); nurses and other health professions with state-regulated training are
bound in their own right ((1) no. 1; *check this*). Prosecuted only on the complaint of the person whose secret it is
(§ 205). Data protection law applies on top (BT-Drs. 18/11936).

**For the engineer.**

- As a vendor providing hosting, support or maintenance you are a contributing person. Sign a written confidentiality
  undertaking; get one from every sub-contractor and technician.
- Minimise your own access: application-level encryption means a database administrator sees ciphertext; no standing
  support access to production.
- Which staff members are bound depends on each one's role and qualification. Record it, and bind everyone in writing
  anyway. § 203 binds people, not the organisation, and only where someone in the chain is a § 203(1) or (2) person;
  where nobody is, the undertaking binds by contract and labour law alone, and Art. 9(3) GDPR needs a separate look
  (3.4a C).

### 1.17 Professional codes (*Berufsordnung*)

Each profession's chamber has its own code: for physicians the model code (MBO-Ä) with secrecy (§ 9) and documentation
including a ten-year retention (§ 10); for psychotherapists their chamber's code; associations of counsellors have
their own ethics codes. *For the engineer:* the codes add documentation and retention duties and sometimes rules for
telemedicine and video; read the one for your users. *Check this* per profession and federal state.

### 1.18 Sector law you may meet

- **Social code (SGB).** Data that a statutory payer or authority transmits — a referral, an insurance or membership
  number — stay bound to their purpose and to social secrecy at the recipient (§ 35 SGB I, § 78 SGB X); the payer
  itself may use processors only inside the EU/EEA or adequate countries (§ 80 SGB X).
- **Tax and commercial law (AO, HGB).** Invoices and billing records have their own retention periods.
- **§ 201 StGB.** Recording another person's non-public spoken word without the right to do so is a crime (§ 201(1)
  no. 1), and so is listening in with a device to words not meant for the listener, even when nothing is recorded
  (§ 201(2) no. 1) — relevant to any call recording, to silent listening and, arguably, to live transcription (3.16a).
- **EU AI Act (Reg. (EU) 2024/1689).** Drafting help for a human is generally not high-risk; an AI medical device that
  needs a notified body (MDR class IIa or higher, or IVDR classes B–D) is high-risk (Art. 6(1), Annex I; 2.1). In the
  original text the AI-literacy duty (Art. 4) binds providers **and** deployers and has applied since 02.02.2025; a
  system that talks with people — such as a voice or chat assistant (3.16) — must tell them they are dealing with an
  AI (Art. 50(1), from 02.08.2026); building a model call into your own product may make you a "provider" with
  transparency duties (Art. 50(2)). **The "Digital Omnibus" on AI is law**: Regulation (EU) 2026/1744 of 08.07.2026
  (Official Journal of 24.07.2026, in force since 27.07.2026).
  - The high-risk duties apply from 02.12.2027 to stand-alone systems of Annex III, and from 02.08.2028 to systems in
    regulated products such as medical devices (Annex I).
  - Art. 4 stays with providers and deployers: they take measures that support their staff's AI literacy, with no
    level guaranteed, and the Commission and the Member States support them.
  - Art. 10(5), on special-category data for detecting bias, is replaced by Art. 4a:
    - for providers of high-risk systems, under six conditions: synthetic or anonymised data would not do;
      pseudonymisation; strict access; no transfer to third parties; deletion; and the reasons in the Art. 30 record;
    - for other providers and for deployers, only exceptionally and where strictly necessary.

    Art. 4a never justifies sending health data to a vendor.
  - **Health in Annex III**: point 5(a), public decisions on eligibility, healthcare services included; point 5(d),
    emergency patient triage; point 5(c), risk assessment and pricing in life and health insurance; and point 1(c),
    emotion recognition.
  - **Art. 5(1)(f)** forbids recognising the emotions of staff, except for medical or safety reasons.
  - **Deployer duties** (Art. 26) apply only to high-risk use, from the dates above: following the instructions, human
    oversight by competent people, relevant input data, monitoring, logs kept at least six months, informing workers,
    and informing affected persons for Annex III systems.
  - **The fundamental-rights impact assessment** (Art. 27) is due only for Annex III systems (not point 2): from
    public bodies and private entities providing public services, healthcare among them (recital 96), and from every
    deployer of points 5(b) and 5(c). It may refer to the DPIA. Art. 86 gives a right to an explanation of a decision
    based on an Annex III system.

  *Read the consolidated text before relying on a date or a duty.*
- **Cyber Resilience Act (Reg. (EU) 2024/2847).** Covers health software sold as a product (practice systems, patient
  apps) that is not an MDR or IVDR device — devices are excluded. Reporting of actively exploited vulnerabilities from
  11.09.2026, the other duties from 11.12.2027. Pure SaaS is mostly outside it but may meet NIS2 (2.3). *Check this.*
- **Product Liability Directive (EU) 2024/2853.** Treats software as a product: no-fault liability for defects,
  including missing security updates, for products placed on the market after 09.12.2026. *Check the national
  transposition.*
- **Data Act (Reg. (EU) 2023/2854)**, applicable since 12.09.2025: switching duties for cloud and SaaS providers
  (exports, no lock-in) and data-access rights for users of connected devices. *Check this.*

### 1.19 Who the customer is changes the law

**[MEDICAL] — check this table for each customer.**

| Customer | Data protection law | Supervisory authority |
|---|---|---|
| Private practice, private clinic, a private vendor | GDPR and BDSG | The state authority of the federal state; Bavaria has a separate one for the private sector |
| Public hospital of a state or municipality, health office | GDPR, the state data protection act and the **state hospital act** (*Landeskrankenhausgesetz*): own rules on processors, research and access; Art. 6(1)(c)/(e), not (f) | The state data protection commissioner |
| Federal public bodies | GDPR and BDSG (public part) | The federal commissioner (BfDI) |
| Catholic hospitals and care services | Church law, **KDG** (Art. 91 GDPR) | The Catholic church's data protection authority |
| Protestant hospitals and care services | Church law, **DSG-EKD** (Art. 91 GDPR) | The Protestant church's data protection authority |
| Social authorities, statutory insurers | GDPR with SGB I and SGB X (social data) | The federal commissioner for federal bodies, else the state authority |

Church-run hospitals and care services are a large share of German hospitals; their processor and security rules
differ in detail from the BDSG. Some state hospital acts bind every hospital in the state, private and church-run ones
included, not only public ones — *check the act of the state your customer is in*.

### 1.20 Liability

- **Fines (Art. 83).** Infringements of Article 9 (and of Articles 5 to 7, the rights and the transfer rules) fall in
  the higher tier: up to €20 million or 4 % of worldwide annual turnover (Art. 83(5); for Article 9, point (a)). German
  public bodies are exempt from fines (§ 43(3) BDSG; *check this*).
- **Damages (Art. 82)** for material and non-material harm, against controller and processor (the processor for its
  own duties or for acting against instructions, 82(2)). There is no de-minimis threshold, but the damage must be shown
  (C-300/21, 04.05.2023); fear of misuse after a breach can itself be damage (C-340/21, 14.12.2023).
- **Competitors** may sue for GDPR breaches under unfair-competition law (C-21/23, 04.10.2024).
- **Criminal law:** § 203 StGB (1.16) and § 42 BDSG; product liability (1.18).

### 1.21 Pseudonymisation and anonymisation — definitions

- **Pseudonymised data** (Art. 4(5)): the additional information that re-identifies a person is kept separately and
  protected by technical and organisational measures. They **stay personal data** for anyone who can re-identify by
  means reasonably likely to be used (recital 26). For a recipient without such means the CJEU judges from that
  recipient's side (C-413/23 P). Guidance: EDPB Guidelines 01/2025 on pseudonymisation (draft).
- **A record number shown next to the name inside the same system is an identifier, not a pseudonym.** It acts as a
  pseudonym only in outputs (logs, exports) where the mapping is out of the recipient's reach.
- **Anonymous data** are outside the GDPR — but anonymising is itself processing that needs a basis, and the result
  must survive a re-identification test with the means reasonably likely to be used.
- **Removing names is not anonymisation.** "A letter from a psychiatric practice about the patient seen on Tuesday at
  ten" identifies her to anyone who knows the context.

---

## 2. Points specific to medical software

Software that diagnoses, treats or documents medical care usually carries more duties than general health or
social-care software. Everything in this section is marked **[MEDICAL]**: it is less settled than the rest of the guide
and full of **check this**. Use it as a list of questions for your lawyer, your regulatory consultant and your DPO.

### 2.1 Is your software a medical device?

**[MEDICAL] — check this early; it changes the whole project.**

- **The test.** Under the Medical Device Regulation (EU) 2017/745 (MDR, Art. 2(1)), software is a medical device when
  its manufacturer *intends* it for a medical purpose: diagnosis, prevention, monitoring, prediction, prognosis,
  treatment or alleviation of disease, injury or disability. The intended purpose follows from your own claims —
  labelling, instructions, marketing text, sales pitch. Guidance: MDCG 2019-11 rev.1 (2025) on qualification and
  classification of software (*check for the latest revision*).
- **Usually not a device:** scheduling, billing, plain storage and retrieval of records, communication, a documentation
  tool that only stores what the clinician wrote.
- **Usually a device:** decision support that proposes a diagnosis or a dose, triage, symptom checkers, risk scores,
  analysis of images or signals, monitoring with alarms, a digital therapy programme.
- **Rule 11 (MDR Annex VIII)** classifies most such software:
  - software that provides information used to take diagnostic or therapeutic decisions is **class IIa**, **IIb** if
    the decision could cause a serious deterioration of health or a surgical intervention, **III** if it could cause
    death or an irreversible deterioration;
  - software that monitors physiological processes is **IIa**, **IIb** for vital parameters whose variation could mean
    immediate danger;
  - all other software is **class I**.
  In practice, most medical-device software under the MDR lands in IIa or higher, which means a notified body.
- **Software that drives or influences a device** takes that device's class (Annex VIII, implementing rule 3.3).
- **Class I is not "no duties".** Without a notified body, the manufacturer still needs a quality management system
  (Art. 10(9)), technical documentation, clinical evaluation, post-market surveillance, a person responsible for
  regulatory compliance (Art. 15), registration and UDI, the EU declaration of conformity and the CE mark.
- **Related rules — check this:** the in-house exemption for software a health institution makes and uses only inside
  itself (Art. 5(5) MDR, with its own conditions); the IVDR (Regulation (EU) 2017/746) for software that interprets
  in-vitro diagnostic data such as laboratory results; in Germany the MPDG, and for hospitals using device software the
  operator duties of the MPBetreibV; the transition for legacy devices (Art. 120 as extended by Regulation (EU)
  2023/607).
- **What it brings:** a quality management system (ISO 13485), a software life cycle (IEC 62304), risk management (ISO
  14971), usability engineering (IEC 62366-1), health-software product safety (IEC 82304-1 for stand-alone software),
  clinical evaluation, technical documentation, UDI and EUDAMED registration, post-market surveillance and vigilance,
  and cybersecurity requirements (MDCG 2019-16).
- **Design tip:** keep any decision-support function in a clearly separated module with its own intended purpose. MDCG
  2019-11 allows the qualification to be assessed per module, so the record-keeping part need not carry device
  obligations. Write the intended purpose down before marketing writes it for you.
- **AI Act link:** an AI system that is a medical device (or its safety component) subject to third-party conformity
  assessment is **high-risk** under the AI Act (Art. 6(1), Annex I), with its own obligations on data governance,
  logging, human oversight and transparency, applicable from 02.08.2028 (Regulation (EU) 2026/1744, 1.18).
  - The class under the MDR or IVDR decides whether a device is high-risk under the AI Act. Plan one set of technical
    documentation and one quality system for both (MDCG 2025-6, MDCG and AI Board, June 2025).
  - Under the amendment, AI used only to assist the user, to automate or for convenience is no safety component, unless
    its failure could endanger health (Art. 6(1a), (1b)).
  - A delegated act due by 02.08.2027 may narrow the high-risk requirements for devices (Art. 2(13)).
  - *Check the consolidated text.*
- **Patient apps reimbursed by statutory insurance (DiGA)** need device conformity (class I, IIa or, since 2024, IIb)
  plus proof of data protection and information security under § 139e SGB V and its ordinance (DiGAV). The data may be
  processed only in Germany, the EU/EEA, Switzerland or an adequacy country (DiGAV; *check* § 4(3)). A certificate under
  the BSI Technical Guideline **TR-03161** (security requirements for applications in health care: mobile, web and
  backend) and the data-protection criteria are now mandatory, not only yardsticks. *Check the current dates and
  certification duties.*

### 2.2 Keeping records versus erasing them

**[MEDICAL]**

- **The duty to document.** The treatment contract in the German Civil Code obliges the provider to keep a patient
  record (§ 630f BGB). **Corrections and changes are allowed only if the original content stays recognisable together
  with the time of the change — expressly also for electronic records** (§ 630f(1)). The pattern "a saved entry never
  changes; what follows is a new entry" (3.9) is, for medical records, law. Software must make silent edits
  impossible. § 630f(2) lists what must be documented, and § 630h(3) presumes that a measure that was not documented
  was not taken — the record's integrity is evidence.
- **Ten years.** The record is kept for ten years after the end of treatment unless other law sets another period
  (§ 630f(3) BGB; the physicians' code says the same). Longer periods exist in special laws — for example
  radiation-protection records and transfusion documentation (the Transfusion Act requires 30 years for certain
  records). *Check this* for each record type you hold.
- **Longer for liability?** Claims for injury to life, body or health can be raised up to 30 years later (§ 199(2) BGB),
  so some providers want to keep records longer. That is a controller decision with a lawyer, and it must be justified
  under storage limitation (Art. 5(1)(e)); the hooks are Art. 9(2)(f) and 17(3)(e) (legal claims). Do not hard-code it.
- **Erasure requests during the retention period.** Article 17(3)(b) excludes erasure while a statutory retention duty
  runs. Block the record for normal use — good practice under Art. 5(1)(b), (c) and (e); § 35(3) BDSG covers only
  periods set by contract or by the statutes of a body. Article 18 is a separate right with its own four grounds
  (1.5). Build a blocked state: the record stays, normal use stops, access is logged.
- **The patient's copy.** § 630g BGB gives the patient the right to inspect the record and to receive copies. Under
  Art. 15(3) GDPR the first copy is free, including for medical records (CJEU C-307/22, 26.10.2023). Build an export.
- **Refusing inspection.** § 630g(1) lets the provider refuse inspection where significant therapeutic reasons or
  significant rights of third parties stand against it, and a refusal must be reasoned. How this sits with Art. 15,
  which has no such exception (only Art. 15(4) and Art. 23), is disputed; *check this*. Important for psychiatry and
  psychotherapy: build partial release and redaction of third-party content, with the refusal and its reason recorded.
- **After death.** The GDPR does not apply to the dead (recital 27), but § 203 StGB secrecy continues, and § 630g(3)
  BGB gives heirs (for property interests) and next of kin (for immaterial interests) inspection unless the patient's
  express or presumed wishes stand against it.
- **Closing or selling a practice.** The records must still be kept (MBO-Ä § 10(4)), and a successor may open a
  predecessor's records only after the patient agrees (BGH VIII ZR 4/91). Practice software therefore needs a locked
  "predecessor archive" that opens per patient on recorded consent (the *Zwei-Schrank-Modell*, "two-cabinet model").
  *Check this.*
- **Design consequences:** a retention clock per record (starting at the end of treatment, not at the last login), a
  legal hold, a blocked state, a per-document "withheld from the patient copy" flag with its reason, a log of what was
  released to whom, a deletion job that is shipped disabled until the controller sets the periods and switched on before
  the first period ends (3.10), and backups that age out.

### 2.3 Hospitals, practices and IT security law

**[MEDICAL] — check this; several of these norms were renumbered or are being changed.**

- **Hospitals as critical infrastructure.** Hospitals above a threshold of inpatient cases (30,000 a year under the BSI
  KRITIS ordinance) are critical infrastructure under the BSI Act; they implement and prove a security standard, in
  practice the industry standard **B3S "Medizinische Versorgung"**.
- **All hospitals.** Statutory health insurance law obliges every hospital to take IT security measures according to
  the state of the art (formerly § 75c SGB V, moved to § 391 SGB V by the 2024 Digital Act — *check this*). The
  Hospital Future Act (KHZG) funding required a share of at least 15 % for IT security.
- **NIS2.** The German implementation of the NIS2 directive (NIS2UmsuCG, in force since 06.12.2025, with a rewritten BSI
  Act) widens the circle of regulated health entities considerably and adds supply-chain duties that flow to you as a
  vendor; regulated entities must register with the BSI (*check the deadline*); § 30(2) no. 8 BSIG asks for concepts and
  processes for cryptography (3.5a). *Check whether your customers are
  "important" or "essential" entities.*
- **Practices.** Statutory-insurance practices follow the IT security guideline of the national association of
  statutory health insurance physicians (KBV), staged by practice size (formerly § 75b SGB V, now § 390 SGB V — *check
  this*). Your product will be measured against it.
- **Cloud use.** Providers and payers in statutory health insurance may process health and social data in a cloud only
  under conditions on location and with a current **C5** attestation of the cloud service (§ 393 SGB V, introduced in
  2024). *Read the current text before choosing a host.*
- **What the cloud evidence means — check this.** C5 (the BSI's Cloud Computing Compliance Criteria Catalogue) is an
  auditor's attestation (ISAE 3000), not a certificate: Type 1 covers the design at a point in time, Type 2 the
  effectiveness over a period. § 393 SGB V asks for Type 2 since 01.07.2025 and accepted Type 1 only in a transition
  (its location rule in 1.13). The attestation covers the provider; you must still
  implement C5's "complementary customer criteria". ISO/IEC 27001 (alone or based on IT-Grundschutz) shows a
  management system for a stated scope, not that your data are safe there. Approved codes of conduct (Art. 40, for
  example the EU Cloud Code of Conduct) and Art. 42 certifications are supporting evidence of the Art. 28 guarantees.
  None of them replaces reading the AVV and the sub-processor list.
- **Availability is a different requirement in a hospital.** A small practice may accept working without the system
  while its line is down; a ward cannot. You will need break-glass access (opening a record outside the normal rules
  with a stated reason, heavily logged and reviewed — the same idea as elevated access, 3.4; in an emergency Art.
  9(2)(c), 1.1), offline procedures and tested failover.

### 2.4 Telematics infrastructure, ePA and certified interfaces

**[MEDICAL] — check this; this alone can be a project.**

If your software is a practice or hospital information system, a pharmacy system or a psychotherapy practice system in
the German statutory system, it will likely need to connect to the **telematics infrastructure (TI)** operated under the
national agency (gematik): connectors or the TI gateway, secure mail between providers (KIM), the e-prescription, the
electronic sick note and the **electronic patient record (ePA)**, which became opt-out in 2025 for persons insured under
statutory health insurance (SGB V §§ 341 ff.; private insurers may offer one). The ePA brings provider duties to inform
patients before especially stigmatising data (mental health, sexually transmitted infections, abortions) are uploaded,
and the patient's objection rights per document — design for them in psychiatry and psychotherapy systems; *check the
current duties*. These components have their own approval and conformity procedures, and billing with statutory
insurance requires certification of the software (KBV test number). Scope this before you design the data model.

### 2.5 The web part: cookies, trackers, embeds and analytics

**[MEDICAL]** — and for the public website of any practice or health service, which is where patients look first.

- **§ 25 TDDDG** (the German Telecommunications and Digital Services Data Protection Act, formerly TTDSG) requires
  consent for storing or reading information on the user's device unless it is strictly necessary for the service the
  user asked for. A session cookie and a CSRF cookie are strictly necessary; analytics and marketing are not. The
  rule is not only about cookies: the EDPB reads its European source (Art. 5(3) ePrivacy Directive) as covering
  tracking pixels, tracking links, local storage, fingerprinting and similar techniques too (Guidelines 2/2023,
  version 2.0 of 07.10.2024; *check the use cases*). The German authorities' guidance for digital services (DSK
  *Orientierungshilfe Digitale Dienste*, version 1.2) explains § 25 in detail.
- **On health pages, trackers transmit Article 9 data.** An analytics pixel on the appointment page of an oncology or
  psychiatry clinic tells the tracker who is a patient of whom. The CJEU held that data collected when someone visits
  websites or apps about health, linked to her, are special-category data, and that visiting them is not "manifestly
  making them public" (C-252/21, *Meta Platforms*, 04.07.2023). A cautionary case from the US: an online counselling
  service shared its clients' health information with advertising platforms through such tools and paid 7.8 million
  dollars under an FTC order (*BetterHelp*, 2023). The right design is no third-party script, font, pixel or embed at
  all on any page of a patient portal or a health service's website: load nothing from an external origin (3.19). A
  German court even awarded a visitor damages because a site loaded web fonts from a third party (LG München I, 2022).
- **A service that uses the visitor's data for its own purposes needs consent, before it loads.** The German
  authorities hold that analytics services such as Google Analytics, whose provider also uses the data for its own
  ends, are lawful only with consent; a banner that counts scrolling on as consent, pre-ticked boxes, nudging, and
  third parties loaded before the visitor chose are the usual faults the authorities find. Where a banner offers
  "accept all", **"reject all" must stand on the first layer, as visible** (BGH I ZR 7/16, 2020, and CJEU C-673/17 on
  consent; a German administrative court confirmed the authority's "reject all" requirement in March 2025 — *check
  your authority's current guidance on consent banners*). For Article 9 context a banner consent is weak ground
  (explicit consent, Art. 9(2)(a), freely given, 1.1): better not to track at all.
- **Embedding makes you a joint controller.** A site that embeds a third party's button, map, video, font, captcha,
  chat or booking widget decides that the visitor's data go there: it is jointly responsible for that collection and
  transmission (CJEU C-40/17, *Fashion ID*, 29.07.2019), needs a basis and, under § 25, usually consent — so load
  such content only after a click ("two-click") or host it yourself. The same holds for a page on a social network
  that the organisation runs (C-210/16, *Wirtschaftsakademie*, 05.06.2018): an Art. 26 arrangement with the network is
  needed, and the German authorities doubt such pages can be run lawfully (*check the current position*). Never
  discuss a patient's matter in a social network's comments or messages.
- **If you want numbers, count without tracking**: totals from your own server's logs, kept short, without a cookie,
  fingerprint or third party, give a practice everything it needs (visits per page, per day). Anything that follows a
  person across visits or sites is tracking.
- **Contact forms and booking pages** pull health data into channels you then have to control: each one must be
  secured, minimised and named in the notice, and its inbox becomes part of the record. Weigh each before you offer
  it. **Booking platforms** that also run their own patient portal often process for their own purposes too — read
  their terms for that before choosing one (1.7a).

### 2.6 Research, secondary use and the European Health Data Space

**[MEDICAL] — check this.**

The German Health Data Use Act (GDNG, 2024) and the European Health Data Space Regulation (EU) 2025/327 (EHDS) create
rules for secondary use of health data and **essential requirements for electronic health record systems**
(interoperability and logging components, conformity and labelling), applying in stages over the coming years. If you
build an EHR system, find out which dates apply to your product category.

**Research — the points a team will meet** (*check each*):

- **Art. 89(1):** safeguards, and pseudonymisation as soon as the purpose allows; **§ 27(3) BDSG:** anonymise as soon as
  possible (definitions in 1.21).
- **Art. 89(2) and § 27(2) BDSG:** rights may be restricted where they would make the research impossible.
- Research is presumed compatible with the original purpose (Art. 5(1)(b)) and may justify longer storage
  (Art. 5(1)(e)); broad consent for areas of research is possible (recital 33).
- The basis is Art. 9(2)(j) with § 27(1) BDSG, or consent; **§ 6 GDNG** lets health institutions further process their
  own care data for quality, patient safety and research; for public hospitals the research clauses of the state
  hospital acts take precedence (1.19).
- **§ 203 StGB still applies**: a disclosure to external researchers needs a legal permission or the patient's release.
- Ethics committee approval, and pseudonymisation or anonymisation that survives a re-identification test (3.8).

**Training or fine-tuning a model on patient data:**

- **§ 6 GDNG** covers the institution's own lawfully stored data:
  - pseudonymised, and anonymised as soon as possible;
  - the public informed (§ 6(4));
  - disclosure to others only with consent, under another law, anonymised, or within approved consortia (§ 6(3)).

  On a fair reading it does not cover training a vendor's product.
- **The EHDS** applies from 26.03.2027. Its secondary use, which includes training algorithms through the health data
  access bodies, applies from 26.03.2029, and to some categories from 2031.
- **EDPB Opinion 28/2024 does not analyse Art. 9** (para. 17): its legitimate-interest route does not carry health
  data. A model is anonymous only if getting training data out of it — by extraction or through queries — is no more
  than insignificantly likely (para. 43).
- **Erasure can reach the model itself.** Plan for unlearning or retraining (DSK guidance on technical and
  organisational measures for AI systems, June 2025). A retrieval layer (RAG) does not cure a model that was trained
  unlawfully (DSK guidance on RAG, 17.10.2025).
- **The planned GDPR amendment of the digital omnibus** (a new Art. 9(2)(k) and Art. 88c for AI) is still being
  negotiated. Do not build on it.

### 2.7 Other medical-specific points

- **Telemedicine and video.** Professional codes and the statutory-insurance rules allow remote treatment under
  conditions; video consultation services in statutory care must be certified. Where sessions take place by video
  through an outside service, that service is a processor of Article 9 data — processing agreement, EU/EEA location,
  end-to-end encryption where offered, no recording without consent (Anlage 31b BMV-Ä § 3; 3.16a), no account forced on
  the patient — and belongs in the notice and the Art. 30 record (the German authorities' guidance on video conferencing
  systems, 2020; *check the current edition*). **[MEDICAL] check this.**
- **Interfaces.** Laboratory results, imaging (DICOM, PACS), HL7 and FHIR feeds: every interface partner is a
  processor or a recipient (3.16), and every parser of foreign data is attack surface (3.15).
- **Minors and representatives.** **[MEDICAL] check this.** Who may exercise a minor's rights, when an adolescent's
  confidentiality outweighs a parent's request, and who may read the record is professional and family law, not
  software. Points to know:
  - Art. 8 GDPR (16 years in Germany) applies only to information-society services offered directly to a child on the
    basis of consent (a patient app), not to the treatment record;
  - capacity to consent to treatment depends on maturity, not on a fixed age, so who may see an adolescent's record must
    be decidable per case — including parental access against her confidentiality;
  - children merit specific protection (recital 38) and are "vulnerable data subjects" for the DPIA (4.1);
  - some special laws keep minors' records longer (for example radiation-protection records until the 28th birthday;
    *check*).
  Design consequence: representative roles per record, an "adolescent confidential" flag with its reason, logged
  decisions, and retention clocks that know the date of birth.
- **Sender names reveal specialties.** A reminder SMS from "Practice for Psychiatry" tells everyone who sees the lock
  screen. Name-free messages (3.8) matter even more in specialist medicine.

---

## 3. Architecture and patterns

Each pattern is written as **Rule → Why → How → Pitfalls**, at the level of a security guideline: what to achieve, why,
and the usual techniques. Where a value is a setting (a time-out, a threshold, a period), choose your own from your
risk assessment and write down the reason.

### 3.1 Foundation: classify once, decide restrictively, write it down

**Rule.** Treat the whole system as Article 9 by context. When in doubt, choose the more restrictive option, and record
every judgement call with its reason.

**Why.** Context makes names, calendars and phone numbers health data (C-184/20). Safeguards that nobody wrote a reason
for get "optimised away" a year later by someone who never saw the risk.

**How.**

- **Keep a data inventory**: for each field its category, whether it is encrypted (and why not), who reads it, and
  whether and in what form it ever leaves the organisation.
- **Make encryption the default and plain text the recorded exception** — even for a three-value field such as gender,
  which in a stolen dump narrows a person measurably.
- **Keep a decision log next to the code**: the decision, who took it, the options, the reason, the date. Amend the
  specification with dated notes rather than rewriting its history.
- **Do not extend exceptions by analogy.** A deletion, a read gate, a display rule or an index applies exactly where it
  was decided; anything else needs its own decision. This one habit prevents most quiet erosion of safeguards.
- **Write a security document in the controller's language**, each topic ending with *what is honestly not protected*
  and, for internet paths, a table *threat → what is built → what remains*; the controller accepts each residual risk
  by name and date.
- **Ship every new risky path switched off**, and switch it on by one audited act.

**Pitfalls.** Treating only "the notes" as sensitive. Documentation that overstates protection ("all data are
encrypted" when some fields are plain). Legal and security texts drafted with AI help and never reviewed by someone who
knows the law.

### 3.2 Network exposure

**Rule. Patient records are never reachable from the internet.** The staff application and its API answer only through
a VPN. No public route serves a record, a note, a document, a report, a file or a list of patients — not behind a
login, not for an administrator, not "for an emergency". Every internet-facing path is a separate, enumerated, narrow
surface with its own limits, and what it may carry is closed (3.8) — never a record. (No norm names a VPN; Art. 32 asks
for measures appropriate to the risk. For Article 9 records this guide treats the rule as fixed: build every later
internet path around it, not through it.)

**Why.** "Public HTTPS plus a second factor" is simpler, but it makes every flaw in login, sessions, CSRF or any route
reachable from the whole internet. A VPN shrinks the attack surface to the people holding a device profile.
**[MEDICAL]** A hospital keeps records on its own network or the telematics infrastructure (2.4). A patient portal that
shows patients their own record over the internet is a different class of system: its own DPIA, phishing-resistant
authentication of the patient and a separate store holding only what the portal shows — never the staff record behind
a public login.

**How.**

- **A VPN profile per device**, its private key generated on the device, and a preshared key on top (the tunnel's
  post-quantum protection, 3.5a); a split tunnel that routes only the server's addresses; a lost device removed in one
  step, effective at once.
- **Defence in depth**: check the boundary in more than one place, so one misconfiguration does not open it; from
  outside, a plain refusal with no login page and no hint of what runs there.
- **A second factor** on top of the VPN for privileged roles.
- **Enumerate the public surface exactly** (a health check, the routes of a named integration), never by path prefix,
  and fail closed: a route that does not declare its access rules stops the service from starting.
- **Keep any internet-facing surface apart** from the staff application — ideally its own service with its own limits,
  error handling and log redaction — and never give it a route for records, documents, reports, users or settings.
  Rate-limit before any database work, for IPv6 per prefix rather than per address.
- **Do not trust the office network**; devices on it reach the server only through narrow, authenticated paths.
- **Verify the firewall's live state** regularly, for IPv4 and IPv6, not only its saved configuration.
- **Decide in writing** who may connect from where and what happens when the VPN is unavailable.

**Pitfalls.** IPv6 rules forgotten when the host has AAAA records. Connections already tracked survive a changed
firewall rule. "No remote desktop from home into an office PC" is an organisational rule, not a technical one — the
server only sees the office PC. A TLS-terminating tunnel service (CDN tunnels and the like) decrypts the traffic and is a
processor of Article 9 data, often in the US; a layer-4 relay that forwards TLS unopened is not. An internet-facing
service in the same process and database role as the staff application reaches the keys and every table if it falls.
**[MEDICAL]** A hospital cannot accept "no emergency access" (2.3).

### 3.3 Authentication and sessions

**Rule.** Strong authentication in the staff application; phishing-resistant authentication on any internet path;
short sessions held on the server; new devices enrolled only from a strongly authenticated session.

**Why.** On the internet, passwords and one-time codes can be phished and accounts locked out by strangers. A shared
device cannot name a person. Sessions held only in the browser cannot be ended by the server.

**How — staff application.**

- **Passwords** under a memory-hard hash (Argon2id, parameters per current OWASP guidance), a minimum length checked on
  the server (NIST SP 800-63B); initial passwords shown once, changed at first login, handed over in person or through a
  password manager — never by e-mail or chat.
- **A second factor** mandatory for privileged roles and offered to everyone; enrolment codes rendered on your own
  server, never by an external service; secrets encrypted; a replay guard; single-use recovery codes stored only as
  keyed hashes.
- **One answer** for wrong user, wrong password and disabled account; throttling or a temporary lockout after a few
  failures, second-factor codes included (set and document your own values).
- **Server-side sessions** with a short idle timeout and an absolute lifetime; the id rotated at login and at every
  privilege change; all sessions ended on deactivation and on a password change. Cookies `HttpOnly; Secure; SameSite`;
  CSRF protection on every mutating request (a token plus `Origin` and Fetch Metadata checks).
- **Step-up**: a fresh second factor for sensitive acts (bank details, stored credentials, issuing API keys).
- **Background polling never renews the idle timer**; an application screen lock is enforced on the server.
- **No names or secrets in command arguments or shell history**, also when the first administrator account is created.

**How — internet paths.** Use phishing-resistant login (passkeys) on internet paths; enrol new devices only from a
strongly authenticated session.

**How — shared devices.** A device credential identifies the device, never a person; an account still equals a person.

**Pitfalls.** Shared accounts, which destroy the audit log. **Synced passkeys** live on every device of the user's
platform account: after a loss, remove the lost device from that account *before* enrolling a new one. Pages that do
not need WebAuthn should deny it (`Permissions-Policy`) and sever popups (`Cross-Origin-Opener-Policy`). Sessions and
login challenges are credentials, deleted when they end; users are deactivated, never deleted, so old log entries still
resolve.

### 3.4 Authorisation

**Rule.** One policy layer decides every access. Deny by default. Access to a record by assignment. One narrow read gate
for the most sensitive kind of document. Wider access for management is allowed but logged as elevated.

**Why.** Permission checks scattered over route handlers drift apart; a second, "similar" check added later is the hole
that grows quietly. A rule enforced on the wire can be tested; a rule enforced only in the UI cannot.

**How.**

- **Roles as a closed, typed set**, handled explicitly by every policy function, so a new role is a compile error where
  it matters, not a silent hole.
- **Route handlers never query the database or decide permissions**; every service that takes a patient id asks the
  policy layer first, with the acting user.
- **Need-to-know by assignment**, the refusal logged before it is answered. 404 for ids that do not exist; for records
  that exist but are not hers, choose deliberately between hiding existence and a helpful refusal.
- **Elevated access**: management may open every record, but each open of a record not assigned to them, and every read
  of the most sensitive documents, is marked as elevated in the log and reviewed regularly.
- **One read gate inside a record, keyed by document kind, never by a sensitivity label.** Where a role may open a
  record but not its most sensitive documents, the role learns that such documents exist, not their content. Keep such
  gates few, explicit and tested.
- **Refuse before decrypting, log before refusing**, on every path to protected content — view, download, print,
  convert, preview. Printing, versions and exports are reading and pass the same gate.
- **Writers are narrower than readers**; a draft is changed only by its author.
- **Enforce module boundaries in CI**, so no code path leads from clinical content into outgoing documents unless
  deliberately designed.
- **Hidden areas** (the audit log, management reports) answer 404 to roles that must not know of them.
- **Scoped searches**: a search runs only over records the user may open, so a hit never reveals a stranger's data.
- **Display rules are not read gates.** Hiding a figure on screen while the API answers every role alike is a display
  choice; label it as such in code and tests.
- **Prove it on the wire**: a test compares, per route, the raw JSON a restricted role receives with an authorised
  role's, field by field, except the enumerated protected cases. The UI never offers what the server would refuse, so
  every refusal in the log is worth a look.

**Pitfalls.** A duplicate check confirms to the typist that a person exists; limit what it reveals and log the check.
**[MEDICAL]** Hospitals need access by treatment relationship and
break-glass with a reason field and review — the elevated-access pattern with a reason added.

### 3.4a People: data that must not leave, staff access over time, confidentiality undertakings

Software decides what a role may open. It cannot stop a person from photographing a screen, forwarding a mail or
taking a folder home. This section collects the rules about people that sit next to 3.4. Most of it is organisational —
write it down, train it, check it (3.23).

#### A. Data that must not leave

**Rule.** Patient data exist only inside the system, on the devices it has enrolled, and on paper kept on the premises.
Technique closes every path it can; a written policy names the rest; the audit log is read for signs that someone used
them.

**Why.** Many disclosures by staff are not attacks but convenience: a photo "to remember", a forward "to finish at
home", a chat message, a text pasted into a translator. Each puts Article 9 data at a company without a processing
agreement, often outside the EU (1.13), outside the circle of secrecy (1.16) and beyond any deletion the controller can
reach. A rule that exists only as habit cannot be shown to be a measure (Art. 5(2), 24, 32 GDPR; § 22(2) BDSG); a
written, trained and checked one can.

**How — what the software can do.** A VPN-only staff application on enrolled devices means nobody opens a record from a
private computer (3.2). Mobile apps show only what each person needs and store nothing (3.13). There is no "export
all", no bulk download and no exportable patient list: what leaves goes one item at a time, each logged before the bytes
leave (3.7), under neutral file names, and outbound messages name nobody (3.8). Automation stays inside your own trust
boundary — an outside workflow tool that stores its executions is a processor holding Article 9 data (1.7).

**How — what the written policy states**, each rule with its reason. Where a works council exists, rules on conduct on
the premises (private phones at the desk, photos, a clean desk) may be co-determined (§ 87(1) no. 1 BetrVG); a plain
restatement of statutory secrecy usually is not (*check this*).

- **No patient data on private devices, media or accounts** — no private laptop, USB stick, cloud storage, e-mail or
  messenger; block USB storage where the operating system allows. If staff use their own devices for work, that is the
  controller's recorded decision and can only be voluntary, with an alternative and the costs reimbursed (*check
  this*).
- **No photos, screenshots or screen recordings** of records; **no forwarding** of work mail to private accounts.
- **No patient data in AI tools, translators, grammar checkers or dictation services** other than contracted ones
  (3.17); such browser extensions removed from practice computers.
- **Working from home**, if allowed: only on an enrolled device of the organisation inside the VPN, out of others'
  sight, no printing at home, under a written agreement (co-determined where a works council exists, § 87(1) no. 14
  BetrVG). Remote desktop from a private computer into an office computer is forbidden in writing (3.2).
- **Paper**: a clean desk, locked cabinets, print only what is needed and collect it at once (3.14), nothing taken home,
  destruction to DIN 66399 / ISO/IEC 21964 (a standard, not law — the usual proof of an appropriate Art. 32 measure;
  *check the current edition*), protection class 3, security level P-4 or higher, and a shredding service only with a
  processing agreement, a secrecy obligation (C) and a destruction certificate.
- **Reception and telephone**: names and dates of birth not said aloud where others wait; screens turned away and
  locked when the desk is left; nothing confirmed to an unverified caller — not even that someone is a patient — call
  back on the number in the record; relatives, employers and authorities learn nothing without a legal permission or
  a release from secrecy (1.1); no smart speaker or phone voice assistant where patient data are spoken.

**How — detect and respond.**

- **Read the log per person.** A regular review counts views, downloads and prints per account; a burst (many records,
  records outside her assignments, night work) is a question, not a verdict. Staff know the review exists (1.15). Where
  a works council exists, the review, its triggers and its readers are agreed in a works agreement before it starts
  (§ 87(1) no. 6 BetrVG), and that agreement must itself meet the GDPR, which courts review in full (CJEU C-65/23,
  2024); in public bodies the staff council, in church bodies the employee representation has the same say.
- **A suspected disclosure** has its own runbook (3.22). Before searching one person's rows, write down the facts that
  ground the suspicion, who knows of it and why no milder step suffices: courts accept such a search only on documented
  facts and when it is proportionate, and evidence gathered otherwise may be excluded (§ 26(1) sentence 2 BDSG; 1.15;
  *check this*). Then secure the audit rows and the chain head; end the person's access if the suspicion is serious;
  ask for the return and written deletion of what left; the controller decides within 72 hours whether to notify
  (Art. 33, 34). Labour-law steps go with a lawyer and, where one exists, the works council. Prosecution under § 203
  StGB needs the patient's own complaint (§§ 205, 77b StGB); the controller may file only under § 42(3) BDSG, where that
  offence's elements are met.

**Pitfalls.** A policy nobody signed, trained or checks. Copy and paste into a private chat cannot be prevented
technically — say so. A leased copier returned with its disk full of scans. The team's private group chat "only for
shift swaps". A work phone backed up to a private cloud account.

#### B. Staff access over time

**Rule.** Access follows the job. One account per person, never shared; the narrowest role that fits; records by
assignment. Granted through a recorded step on the first day, changed when the job changes, ended on the last day — by
deactivation, never deletion.

**Why.** A shared account destroys the audit log. Rights pile up when people change jobs. A leaver's live account, VPN
profile or passkey is a door nobody watches. Restricting access inside the controller and reviewing the measures are
both § 22(2) BDSG measures (nos. 5 and 9).

**How.**

- **Joiner**: the undertaking (C) signed and the first training given **before** the account exists; the role written
  down with its reason and date (the authorisation concept, *Berechtigungskonzept*); the initial password handed over
  in person and the second factor set up on day one; devices enrolled through a recorded step.
- **Mover**: a role change ends every session and every access tied to the old role; old assignments are reviewed; a
  temporary wider role gets an end date.
- **Leaver, the same day**: the account deactivated — in a dismissal at the moment of the conversation —, and with it
  every session and device credential. From a written checklist: her VPN profiles removed; her accounts outside the
  system closed (external service accounts, hosting panel, portals, the bank); keys, badges, paper and devices
  returned and signed for; every shared secret she knew changed (Wi-Fi, device administrator passwords, shared
  mailboxes, door codes); her drafts, tasks and patients handed over; her mailbox handled by a written rule (where
  private use was allowed, the employer's access is delicate — *check this*). An administrator who leaves: remove her
  server, backup, CI and provider access, reset the second factors she administered, rotate the data key if she could
  read it (3.5). A written reminder that her secrecy continues (C).
- **Review**: at fixed intervals, a written list of every account with role, last sign-in, assignments and devices,
  signed by the controller; unused accounts deactivated. Administrators under the same rules: a personal account, every
  act in the audit log, never another person's personal credentials. Temporary staff and placements get the narrowest
  role and an end date set at creation; where shadowing is enough, no account at all.

**Pitfalls.** "We'll deactivate her next week"; deleting a leaver's account to "tidy up"; a shared reception login; the
accounts outside the system forgotten; a synced passkey that keeps working until the server revokes it; an access review
without a written result.

#### C. Confidentiality undertakings

**Rule.** Everyone who can come near patient data — employees, trainees, temporary staff and every external helper —
commits in writing to confidentiality before the first access, is trained at hiring and every year, and the signed paper
is kept. External helpers do so alongside the processing agreement and reach the data only under supervision or
through logged, time-limited paths.

**Why — the legal hooks, plainly** (*check this*, 0.3).

- **Who is bound.** § 203 StGB applies only where the person the patient confides in is one of the professions of
  § 203(1) (or a public official under (2)) — for marriage, family, youth and addiction counsellors, only in a centre
  recognised by a public body. Everyone else is bound only through her: assistants and trainees ((3) sentence 1) and
  other contributing persons ((3) sentence 2), all under (4). § 203 binds people, not the organisation. Where no one in
  the chain is a § 203 professional, the undertaking binds by contract and labour law only, and whether the secrecy
  that Art. 9(3) GDPR and § 22(1) no. 1(b) BDSG require is met needs a separate look (*check this*).
- **Art. 29 and 32(4) GDPR.** Anyone acting under the controller's authority processes data only on instructions, and
  the controller must take steps to ensure this (with Art. 24 and 5(1)(f)). Neither article asks for a signature;
  written instructions and a signed undertaking are the usual proof (Art. 5(2)). **Art. 28(3)(b)** requires a processor
  to ensure the same of its people; the AVV states it.
- **§ 203 StGB in detail** (1.16). Making secrets accessible to assistants and trainees is not a disclosure ((3)
  sentence 1); disclosure to other contributing persons (IT, hosting, maintenance, shredding) is allowed as far as
  necessary ((3) sentence 2); all of them are punishable themselves ((4) sentence 1). The professional is punishable if
  she did not take care that an "other contributing person" was obliged to secrecy ((4) sentence 2 no. 1; not where the
  helper is herself a professional under (1) or (2)), and a helper must oblige her own sub-helpers (no. 2). Where the
  line between assistants and other contributing persons runs (an employed IT person, an agency temp, an on-site
  freelancer) is not settled, so oblige everyone; for physicians the code asks it anyway (MBO-Ä § 9(3)). The criminal
  law sets no form; writing is the proof. Penalty: up to one year or a fine, up to two years for payment or with intent
  to enrich or harm (§ 203(6)); prosecuted only on complaint (§ 205). The duty does not end with the job or the
  patient's death (§ 203(5)); whoever takes over a deceased professional's records is bound too ((4) sentence 2 no. 3).
- **No statutory "Datengeheimnis" for private bodies any more.** The former § 5 BDSG (until 24.05.2018) is gone; today's
  § 53 BDSG applies only within Part 3 of the BDSG (public bodies prosecuting offences or executing penalties, § 45
  BDSG; *check this*). For a practice the duty follows from Art. 29, 32(4), 24, 5(1)(f) and 5(2) GDPR (DSK short paper
  no. 19; *check the current edition*); a form headed "obligation under § 5 BDSG" is outdated. Church law keeps its own
  undertaking (§ 5 KDG, in writing; § 26 DSG-EKD — *check this*).
- **Social data.** Staff who process social data (§ 67 SGB X) received from an authority or statutory payer must be
  told that they keep them secret to the same extent as the sending body and use them only for their purpose (§ 78(1)
  and (2) SGB X; *check this*).
- **Labour law.** Confidentiality is an ancillary duty of every employment contract (§ 241(2) BGB). Internal security
  details are business secrets only where appropriate secrecy measures exist (§ 2 no. 1 GeschGehG) — a signed
  undertaking naming the categories is one; a catch-all clause in a standard form may be void (§§ 307, 310(4) BGB;
  *check this*). Patients' secrets are protected by § 203 and the GDPR, not by the GeschGehG.
- **Public administration.** Employees who are not civil servants, outside contractors and staff of a private body
  performing public tasks can be formally obliged under the *Verpflichtungsgesetz*, bringing them under official
  secrecy (§ 11(1) no. 4, § 203(2) StGB; § 1(1) no. 1 VerpflG). *Check this.*

**How — what a written undertaking should contain** (a starting point for a lawyer, *check this*):

1. **Parties**: the controller and the person (name, role, start date); for a helper also her employer and contract.
2. **What is confidential**: everything about patients, including **the fact that someone is a patient**; social data
   with their purpose (§ 78 SGB X); colleagues' data; internal security details named by category, not "everything you
   learn here".
3. **Only on instructions, only for the job**: no curious searches, no use for her own purposes.
4. **Professional secrecy under § 203 StGB** where it applies, in plain words, with the penalty and its duration.
5. **Data protection**: the principles in one paragraph; that reads are logged and reviewed, and what the log records
   about her (1.15).
6. **The rules of part A.**
7. **Reporting**: a suspected breach, a lost device, a misdirected letter — at once, to a named person and deputy; an
   honest mistake reported at once leads to no labour-law sanction (the employer cannot waive criminal liability, the
   patient's complaint or its own Art. 33/34 duties).
8. **What it does not forbid**: reports under the Whistleblower Protection Act (HinSchG) — employers with 50 or more
   staff run an internal reporting office (§ 12) —, and turning to the DPO or the supervisory authority; professional
   secrecy keeps priority (§ 5(2) HinSchG); a clause restricting protected reports is void (§ 39 HinSchG; *check
   this*).
9. **Duration**: without limit in time for patient secrets; never a disguised non-compete (*check this*).
10. **At the end**: return of keys, paper, devices and data carriers, and a written confirmation that no copies remain.
11. **Consequences**: labour law up to dismissal and recourse within the limits of employee liability; § 203 and § 204
    StGB, § 42 BDSG. Looking without need is not a § 203 offence, but a breach of instructions (Art. 29), a breach the
    controller must assess and a breach of contract; an employee who uses data for her own purposes can be fined herself
    as a controller (*check this*).
12. **Acknowledgement** of training and written instructions received; **signatures and date**; kept as long as it may
    be needed as proof (*check the periods with your lawyer*), then destroyed.

**How — training.** At hiring, before the account, and every year; short and concrete — the rules of part A, how to
report, what the log shows, recent incidents, phishing, and AI literacy where AI tools are allowed (1.18); recorded with
date, topics and signature (§ 22(2) no. 3 BDSG names sensitisation). If the privacy notice states that everyone has
signed, one missing signature makes it false (3.12).

**How — external helpers** (IT support, hosting, technicians, shredding, copier service): an AVV wherever they process or
may see data — maintenance with possible access counts (1.7) — with a written secrecy obligation per person or through
the firm, which obliges everyone it sends (§ 203(4) sentence 2 no. 2); access only supervised or through a logged,
time-limited path, never standing remote access; never real patient data in a ticket, a screenshot or a test system
(3.20). An external DPO is bound by § 203(4) sentence 1 StGB and § 38(2) with § 6(5) BDSG. Cleaning staff are usually
not contributing persons (*check this*): keep them from the data by locked cabinets and a clean desk, and give their
contract a confidentiality clause.

**Pitfalls.** Undertakings signed once and never revisited; a form quoting the repealed § 5 BDSG or omitting § 203 StGB;
an IT firm whose AVV lacks the secrecy obligation; a helper at the printer while the reception screen is open; an
undertaking signed after the account was created.

### 3.5 Encryption at rest

**Rule.** Encrypt every personal field and every file inside the application with authenticated encryption; keep the
keys outside the database; encrypt from the first table. (Stricter than the legal minimum: Art. 32 GDPR and § 22(2)
no. 7 BDSG name encryption as a measure to weigh, and most certified hospital systems do not encrypt field by field.)

**Why — written plainly.** It protects against a dump leaving the building, a provider's backup being read, a stolen
database password and an SQL injection that reads rows. It does **not** protect against code execution on the server,
anyone who can read the key, or a logged-in user abusing legitimate access.

**How.**

- **An authenticated cipher** (for example AES-256-GCM) with a fresh random nonce per encryption, the key id stored with
  each value, and the table, column and row bound as associated data so a ciphertext copied into another row fails.
- **One place encrypts and decrypts** — the data-access layer; no handler or UI component sees ciphertext.
- **Keys outside the database**, readable only by the service, checked at start (a missing or short key stops it; never
  a default); a separate secret (a pepper) for keyed hashes and blind indexes.
- **Files** encrypted the same way, stored as opaque blobs under random names, original names and descriptions in
  encrypted columns, integrity checked on read, a half-written file never served.
- **No plaintext on disk**: no proxy spooling of bodies to temporary files, no swap for the application (or encrypted
  swap), RAM-only temporary directories and no core dumps for anything that handles plaintext.
- **Write down what stays plain** (ids, foreign keys, times, statuses, sizes, amounts) and what a stolen dump still
  shows — honest documentation, not "everything is encrypted".
- **A random record number**, not a sequence, as the human-facing key; inside the system it is an identifier, outside
  in name-free outputs a pseudonym (1.21).
- **Low-cardinality fields** (gender, language) are encrypted without index or constraint; reports decrypt and count in
  code — slower, knowingly.
- **Secrets the application needs** (mail passwords, bank details, signing keys) stored encrypted, never displayed
  again, never logged.
- **Fail closed on decryption errors**, logging only the item's id; run a regular job that decrypts everything and
  recomputes every hash.
- **Key rotation** as a resumable batch, old keys retired rather than deleted while any row needs them; rotate on
  suspicion and on a schedule.
- **Full-disk encryption** is needed on your own premises, where the box can be carried away; follow the BSI
  IT-Grundschutz guidance on disk encryption.

**Pitfalls.** Encrypting "later" (a migration and a period with both forms on disk). An ORM error object that logs every
bound value (3.19). An unkeyed file hash that lets anyone with the same file confirm it is in a record. Plaintext in
temporary files, swap, crash dumps or proxy buffers.

### 3.5a Post-quantum cryptography

**Rule.** Every public-key key exchange that carries Article 9 data, or wraps a key to it, is **hybrid now**: a
classical algorithm plus ML-KEM. Symmetric encryption uses 256-bit keys. Signatures may stay classical for now, but
they go into an inventory and must be replaceable.

**Why.**
- **"Harvest now, decrypt later."** Traffic and ciphertext recorded today can be read once a quantum computer breaks
  RSA and elliptic curves. Health records must stay confidential for ten years or more (§ 630f(3) BGB; longer under
  special laws, for example 30 years under the Transfusion Act).
- **The EU's roadmap counts such data as high-risk.** Data that must stay confidential for ten years or more is
  high-risk, to be migrated by the end of 2030 (NIS Cooperation Group, roadmap v1.1 of 11.06.2025, § 4.2, built on
  Mosca's theorem, § 5).
- **The state of the art includes it.** Art. 32 GDPR asks for the state of the art. The German federal guideline on the
  move to post-quantum cryptography (BMDS, BMI and BSI, as of August 2026, published 12.10.2026, § 4.4) calls it the
  state of the art and points to TR-02102. No data-protection authority has said more yet.

**The timeline.**
- **The EU roadmap** (Commission Recommendation (EU) 2024/1101 of 11.04.2024; NIS Cooperation Group roadmap, § 4.1):
  - national plans and first pilots by 31.12.2026;
  - high-risk uses migrated by 31.12.2030, after which quantum-vulnerable public-key cryptography is not used alone;
  - medium-risk uses by 31.12.2035.
- **The German guideline** adopts these dates, and asks for a first cryptographic inventory by the end of 2026
  (IT-Grundschutz CON.1.A19, "Krypto-Kataster"; a CBOM in CycloneDX).
- **The BSI, TR-02102-1 version 2026-01:**
  - classical key agreement alone is recommended only until the end of 2031, and until the end of 2030 for very high
    protection needs;
  - classical signatures alone until the end of 2035;
  - hybrid key agreement combined by CatKDF or KeyCombine;
  - ML-KEM-768 and -1024 or FrodoKEM; Classic McEliece is no longer for new developments (BSI notice, 01.10.2026);
  - 256-bit symmetric keys for long-term protection.
- **NIST:** FIPS 203 (ML-KEM), 204 (ML-DSA) and 205 (SLH-DSA), final since 13.08.2024. NIST IR 8547 (final,
  27.10.2026) deprecates quantum-vulnerable public-key algorithms after 2030 and disallows them after 2035.
- **NIS2 entities:** § 30(2) no. 8 BSIG asks for concepts and processes for the use of cryptography. TeleTrusT's
  *Handreichung zum Stand der Technik* (06/2025) calls crypto-agility indispensable.
- **Health:** the electronic patient record's secure channel already uses a hybrid key exchange (gematik,
  gemSpec_Krypt).

**How.**

- **TLS.** TLS 1.3 for Article 9 traffic: TLS 1.2 has no hybrid group. TR-02102-2 (2026-01) tolerates TLS 1.2
  elsewhere until the end of 2031.
  - Offer the hybrid group X25519MLKEM768, which the BSI accepts now. It needs OpenSSL 3.5 or later (08.04.2025), where
    it is the default.
  - A classical-only `ssl_ecdh_curve` in nginx silently drops it: leave the setting unset, or list the hybrid first.
  - Current browsers send it by default.
  - The NIST-curve hybrids SecP256r1MLKEM768 and SecP384r1MLKEM1024 (RFC 10024) are to follow in the next TR-02102-2.
- **SSH.** The key exchange is restricted to the hybrids:
  - `mlkem768x25519-sha256` (OpenSSH 9.9, the default since 10.0);
  - `sntrup761x25519-sha512` (the default since OpenSSH 9.0).

  An old OpenSSH on a backup target or a NAS is classical-only. Route that link through a tunnel that is protected
  (below), or upgrade it. TR-02102-4 does not yet name the X25519 hybrids; it intends mlkem768nistp256 and
  mlkem1024nistp384 (RFC 10042).
- **WireGuard** has no post-quantum handshake. Its preshared key is the post-quantum protection: one per peer, handed
  over in person and never by e-mail. Rosenpass rotates it automatically if wanted.
- **Encrypting files and backups to a public key**: use a hybrid recipient, for example age 1.3 or later with
  ML-KEM-768 + X25519 (`age1pq…`). A classical recipient makes a long-lived key a harvest-now target for the backups'
  whole lifetime, off-site copies included.
- **Never wrap a data key with a classical-only public key.** AES-256-GCM for the data itself is quantum-safe enough.
- **E-mail and web push.** The hops between mail servers are usually classical only, so mailed content is exposed to
  later decryption. Web Push encryption (RFC 8291) uses classical ECDH. In both, **no health content in the message**
  is the real protection.
- **Signatures are not urgent yet**, unlike key exchange. Passkeys, TOTP, VAPID, certificates and app-signing keys stay
  classical until the end of 2035 (BSI). Put them in the inventory and plan their replacement, starting with the keys
  that sign software updates (roadmap § 5).
- **The inventory.** Record every key exchange and every key, each marked hybrid or classical, with the component and
  the version that would make it hybrid. Review it when an operating system or a library changes.

### 3.6 Search without blind indexes over quasi-identifiers

**Rule.** Exact lookups use a short, closed list of keyed hashes ("blind indexes"); everything else is searched by
decrypting in memory and comparing in code.

**Why.** A blind index over a quasi-identifier turns a stolen dump into a person list. A date of birth has about 36,500
values per century: once the pepper leaks, every index over it is reversed in seconds; with the surname it identifies
almost everyone.

**How.** A blind index is a keyed hash (HMAC) over the normalised value, and each one leaks equality. Avoid searchable
indexes (blind indexes) over low-entropy quasi-identifiers such as a date of birth; keep the list of indexes short,
closed and reviewed. Other searches decrypt in memory per request, scoped by role (3.4), never cached; revisit the
method as the data grow. Search terms travel in request bodies, never in URLs or logs. Never use an unkeyed hash of
low-entropy personal data.

**Pitfalls.** "Just one more index for convenience." **[MEDICAL]** Decrypt-and-compare works for thousands of records,
not for a hospital with millions; large systems need a different design (a separate search service in its own trust
zone, carefully chosen tokenised search) with its own DPIA entry. *Check this.*

### 3.7 The audit log

**Rule.** Every write and every read of personal data is a row in an append-only, tamper-evident log whose readable
text contains no personal data.

**Why.** For Article 9 data, who **read** a note matters as much as who wrote it. § 22(2) BDSG asks for input control
(who entered, changed, removed); logging reads goes further — a choice, the authorities' expectation for clinical
systems (DSK *Orientierungshilfe Krankenhausinformationssysteme*), and needed to reconstruct a breach and to answer an
access request (1.5). A read log is also employee monitoring data (1.15). A log with names in clear undoes the
encryption of the patient table.

**How.**

- **A closed, typed list of actions**: every create, change and delete; every open of a record, file or note; every
  print, export, download, login, consent, setting change and token issue.
- **No personal data in the readable text**: fixed fragments with a placeholder for the patient resolved at display
  time; before and after values encrypted.
- **Hash-chain every row over all its content columns** (the ciphertext included), inserted under a transaction-scoped
  lock — without it, concurrent writes break the chain silently. Database triggers refuse UPDATE, DELETE and TRUNCATE;
  one module writes the table; no migration alters its rows; and **the head hash and row count leave the server
  daily**, so a rewritten chain no longer matches.
- **Log before the bytes leave**: a print, export, file view or outbound message writes its row first, and nothing is
  handed out if the row cannot be written.
- **Log refusals**, rate-limited ones once per reason and window.
- **Show details through a closed allow-list** per action; free texts, file names, secrets and setting values are never
  shown. Reading the log is itself logged.
- **[MEDICAL] Keep the read log disclosable to the patient** (time, role or institution, purpose): Art. 15 as
  interpreted in C-579/21 (1.5), and the EHDS's right to know which professionals accessed the data. Hide views from
  staff screens if you wish, never from an access request.
- **No location trail of staff**: network data where security needs them (logins, refusals), not on every work row.
- **No audit row carries what a permitted deletion must remove later** (file names, document text); plain person-id
  columns so access and erasure requests find the rows without decrypting.
- **Review regularly**: elevated accesses, bursts of refusals, unusual reads or prints of clinical notes.

**How — when the chain breaks.**

- **What a break means.** A row whose recomputed hash does not match, or whose previous-hash is not the hash of the row
  before, was **written, changed or removed outside the application's one writer** — by someone who can bypass the
  triggers (database superuser, root, the owning role) or by a restore or migration that touched the log. Likely
  causes: rows edited or deleted by hand (covering tracks, or "tidying up" test rows); a row inserted by hand; a mixed
  restore or a migration or key rotation that rewrote log rows; a writer bug (an insert without the lock, visible as
  two rows with one predecessor); storage corruption. Treat each as an incident until shown otherwise.
- **What to do.** Never "repair" it — a rewrite is a second tampering. Note the first broken id, preserve a dump, find
  the last day the off-site digest still matched, check who had database or root access since, tell the controller —
  who decides within 72 hours whether to notify (Art. 33) — and leave the chain broken at that id (3.22).
- **What the chain cannot show — say it honestly.** A direct change to the records themselves writes no log row and
  leaves the chain whole: the chain proves the log's rows unchanged, not that every change was logged. Close the gap
  otherwise: no hand changes to production data (one-off changes as command-line tasks that log themselves, 3.10);
  database and root access for named administrators only, every session in the system journal; immutable tables
  guarded by triggers; a regular decrypt check that catches values written by hand (3.5); backups to compare (3.18).
  Rows cut from the end, or a chain recomputed from scratch, show only against the off-site digests — and rows written
  since the last digest are not yet covered.

**Pitfalls.** A chain without the lock, or over a subset of columns. TRUNCATE, which row triggers do not catch. Key
rotation that re-encrypts audit rows. A value corrected under Article 16 that stays readable in the log — say so in the
notice. A person filter that makes the log a record of each employee's work — tell staff (1.15).

### 3.8 Data minimisation in every output

**Rule.** Every output carries exactly what its recipient needs, and a test enforces it.

**Why.** Each channel — an app's API, an SMS, an e-mail, a report, a PDF for an outside body — is a place where data
leave your protection. Over-sharing is the normal failure: a field added "for later", an error body that echoes the
record.

**How.**

- **Closed answers.** Each outward channel has its own closed response schema and a list of forbidden keys; a test
  seeds recognisable values and asserts that none appears in the raw JSON of any answer or error body. Avoid answers
  whose content or timing reveals hidden state.
- **Name-free messages.** A reminder SMS names neither the patient nor the organisation — a choice, not a legal
  requirement (many practices lawfully name themselves on consent), strongly advised for psychiatry, addiction, sexual
  health and similar specialties. Keep e-mails to patients free of names and clinical context. The sender's domain
  still names the organisation (3.16).
- **Only to the consented address** (3.11).
- **Don't store what you only transmit**; give downloads neutral file names.
- **Empty what is kept for a purpose** once the purpose is served — emptying is not deleting, but it is minimisation.

**How — statistics.** Publish aggregate figures only, never lists of persons, and apply standard statistical disclosure
control: a minimum cell size, complementary suppression, and no free date ranges that allow differencing. Statistics
are **never used for a decision about a person** (recital 162).

**Pitfalls.** Error bodies that echo fields; timing differences that reveal hidden state; imported reference data
treated as trusted rather than as hostile input.

### 3.9 The clinical record: integrity, versions, concurrent edits

**Rule.** A saved entry never changes; what follows is a new entry. Every save is a version that is never deleted.
Nothing typed is lost silently, and no save silently overwrites someone else's.

**Why.** Integrity and accuracy (Art. 5(1)(d)); evidence in a dispute; for medical records, § 630f BGB (2.2).

**How.**

- **Draft → final only**, enforced by the database (no final → draft, no DELETE of entries or versions).
- **An entry on the wrong patient is corrected, not deleted**: a new entry says it does not belong there, and the entry
  is written again on the right patient — all logged.
- **Keep every version.** If users can see version history, tell them before they type that deleted text stays
  readable, and log every look as a read.
- **Autosave that never loses text**: idempotent retries, never into browser storage, and never shown to the next
  person who signs in.
- **Templates never carry clinical content**, and nothing copies clinical text into a letter by default.
- **A final document is its stored bytes**: sent or printed only as the stored, integrity-checked file; drafts marked
  "draft" on every page.
- **Optimistic concurrency**: a dialog that saves a whole record sends what it opened with; the server compares under
  its row lock and refuses a difference, naming who saved last and which fields changed — never their values.

**Pitfalls.** Drafts in `localStorage`; an "edit" button on a signed record; lost updates; a free placeholder that lets
clinical text slip into a letter template.

### 3.10 Deletion and retention

**Rule.** No ad-hoc hard delete: each deletion outside retention is a named exception ordered by the controller and
guarded by the database. Retention periods are the controller's legal decision, and the deletion job that enforces them
runs before the first period ends. Backups age out on their own schedule.

**Why.** A record that can be deleted by a bug, a script or a curious user is not a record. But storage limitation and
erasure are real duties: **a record kept past its period is held unlawfully** (Art. 5(1)(e), Art. 17), and German
authorities have fined archives without a deletion concept.

**How.**

- **Database triggers refuse DELETE and TRUNCATE** on record tables; each permitted exception has its own guard, a
  confirmation question and an audit row; keep the list short, written down, and never extended by analogy.
- **Mark, don't delete, for mistakes**: a wrong upload leaves the visible list but keeps its bytes and history.
- **One-off destructive tasks** are scripted, previewed, logged and run by a named person.
- **Users are deactivated, never deleted**; sessions and login challenges are credentials, deleted when they end.
- **Build retention, ship it disabled, and let it refuse to run until the controller has set the periods** — then
  switch it on before the first period ends. Do not invent a legal period.
- **A deletion concept per category** (record, log, messages and recordings, stored requests, backups, billing
  documents under tax law), each with its period, legal source and trigger; plain person-id columns so deletion reaches
  everything without decrypting.
- **Decide early** what counts as "last activity", what deletion means for versions, files, relations and the log's
  encrypted payloads without breaking the chain, and how billing records with their own periods stay apart.
  *Suggestion:* a per-person key makes erasure reach backups too, by destroying the key ("crypto-shredding").
- **Backups age out** on a documented schedule; the notice states the maximum age.
- **Paper** destroyed and the destruction recorded; DIN 66399 (a standard, not law) recommends protection class 3,
  security level 4 or higher for health data.
- **[MEDICAL]** For medical records the ten-year duty of § 630f BGB and longer special periods apply (2.2); erasure is
  excluded during them (Art. 17(3)(b)) and the record is blocked instead.

**Pitfalls.** Forgotten backups, provider snapshots, staging copies, downloads and printouts; names left in audit rows;
a "soft delete" flag every query must remember — prefer states the database enforces.

### 3.11 Consents

**Rule.** Consent only for optional extras, never for the care record; per person and channel; immutable; pinned to the
number or address it was given for. A release from professional secrecy is a separate record (1.1).

**Why.** Consent as the basis of the core processing misstates the basis — withdrawal could not stop it — and is
fragile under a power imbalance. A consent that silently changes, or follows a number to its next owner, is worse than
none.

**How.**

- **No GDPR "consent to the processing of my data"** for the record itself (Art. 9(2)(h) applies); **but a release from
  secrecy** where the law needs one, per recipient and purpose, kept apart from GDPR consents (1.1).
- **Consent for optional channels only** (SMS or e-mail reminders), with the statement that care does not depend on it;
  boxes **never pre-ticked** (CJEU C-673/17, *Planet49*).
- **Immutable rows**, enforced by the database: a withdrawal is a new row, a mis-entry a correction row that names the
  row it corrects; the current state is computed on the server. Record when consent was given as well as when it was
  entered.
- **Enumerated sources**, never a free-text "other".
- **Pinned to its channel value**: the covered number or address stored encrypted, compared before every send, and a
  send only to that value. Record a consent only when the person has that channel; a withdrawal never needs one.
- **A landline is not a mobile**: an SMS to a landline may be read aloud to whoever answers.
- **Record which version of the wording** each consent was given under.

**Pitfalls.** A withdrawal that requires the channel to still exist; a free-text source; wording nobody can match to a
row.

### 3.12 Transparency notices

**Rule.** The privacy notice is a versioned artefact derived from a table of facts, approved word for word by the
controller, and gated in code.

**Why.** A notice written once drifts from the system within months. A notice that promises less access than exists is
a false statement to a patient.

**How.**

- **A facts table**: every statement of the notice is a row with its source and a "changes when" condition; a release
  that changes a fact produces a new numbered version that needs new approval.
- **Gated in code**: an unapproved version is never printed or handed out except as a marked draft.
- **A workable structure:** controller · purposes · data categories · special channels (apps, automated assistants,
  messaging) · where and how data are stored · **who inside sees what, by role, including what a role cannot see** ·
  recipients outside, with what their agreements actually say and the transfer basis · legal basis per purpose ·
  retention per kind of data · rights, including objection, withdrawal and the supervisory authority · whether
  providing the data is required.
- **Claim no more than is true**; name a recipient without a processing agreement as a recipient, never as acting on
  instruction, with its third-country basis (Art. 13(1)(f)); never invent a legal entity — name the provider and add the
  legal names to the Art. 30 record, since an access request needs the actual recipients (C-154/21).
- **Track adequacy decisions as facts that can expire**; update the notice **before** a new purpose (Art. 13(3)); inform
  staff about the processing of their data too.
- **The safe direction**: if the notice promises *more* access than exists, fix it at the next version; if *less*,
  before the release. Decide how patients who received an older version learn of a change that concerns them.

**Pitfalls.** Hidden processors not named; a facts table not updated with a release; legal texts approved without being
read in their final printed form.

### 3.13 Devices: mobile and shared devices

**Rule.** Nothing of a patient is stored on a device that leaves the premises; on a shared device, every sign-out
leaves nothing of the session behind.

**Why.** Phones are lost, synced, backed up to clouds and photographed by the app switcher. A shared device passes from
hand to hand.

**How — mobile apps for staff.**

- **Calendar feeds or sync** can make the calendar provider a processor of health data; assess before offering one.
- **Nothing stored on the phone**: no local storage, IndexedDB, readable cookie or cached API response; contents hidden
  when the app goes to the background.
- **Each user sees only what her own work needs**; one refusal for "not yours" and "not there".
- **Writes follow the same business rules as the staff application**; decide what bounds a stolen session and record
  the residual risk.
- **Push notifications carry no patient data.**
- **Revocation of a device or a person in one step**; write a threat table before an internet path opens.

**How — native apps and shared devices.** Follow OWASP MASVS: no local copies of patient data, screenshots blocked, no
third-party SDKs, and remote removal of a device.

### 3.14 Printing and paper

**Rule.** Paper is outside every technical protection: print only what is needed, collect it at once, and close the
paths that turn a print into an unencrypted file.

**Why.** Printed notes are Article 9 data in a tray. Print-to-file creates unencrypted copies that no access rule
reaches.

**How.** Mark every page of clinical content ("confidential", the record number, page *x* of *y*; drafts watermarked) —
the record number also prevents filing a sheet into the wrong record. Log "generated for printing" before the bytes
leave (3.7). Collect at once, into the locked file or the shredder (3.10). Remove print-to-file targets and "keep
printed jobs" on practice computers by policy, and say that the application cannot enforce it.

### 3.15 Files, uploads and untrusted documents

**Rule.** The process that holds the keys never opens an uploaded file. A preview, when one is needed, is made by a
disposable sandbox without network.

**Why.** Parsers of PDF, office and image formats are among the most attacked code there is. A file a patient or a
referrer sent is untrusted input; if a parser in the key-holding process is taken over, every record is.

**How.**

- **Type from the bytes** (magic numbers, container structure), never from the name or the browser's claim; a small
  allow-list and a size limit; beware permissive type-sniffing libraries — a security boundary that fails quietly.
- **Never open a stored file in the application**: no parser, renderer or thumbnailer there. Serve files as attachments
  with `Content-Security-Policy: sandbox` and `X-Content-Type-Options: nosniff`.
- **Metadata**: photos keep EXIF and GPS unless converted; say so, and strip them in any conversion.
- **Previews in a disposable sandbox**: unprivileged, without network or access to keys, with resource limits and
  macros disabled; output never stored or cached, so no derivative of Article 9 data accumulates. Alert on crashes — a
  crash may be the only visible sign of an attack.
- **No PDF parser, image decoder or headless browser in the key-holding process**, enforced by a CI gate; upload and
  download paths unbuffered at the proxy.

**Pitfalls.** Without a malware scanner a malicious upload stays and is as dangerous to download as before — a residual
risk to name. **[MEDICAL]** DICOM, HL7 and FHIR parsers belong to the same class of risk.

### 3.16 Third parties: processors, integrations, e-mail and AI assistants

**Rule.** A third party is either a contracted processor (processing agreement; an EU/EEA location as policy, required
by sector law in some cases, 1.13; a secrecy obligation under § 203(4) StGB, in writing as proof) or it receives
nothing — or, if it must receive something without a contract, it is named honestly as a recipient with its basis.
Integrations reach the system through narrow, closed APIs.

**Why.** Nothing about a patient may reach a third-party service that is not already a processor. The cheap tool that
relays through its maker's cloud is the usual leak.

**How — processors.**

- **Inventory the hidden processors**: voicemail transcription, SMS apps that relay through their maker's cloud, cloud
  accounting, telephony accounts and their region, workflow tools that store executions, push services, CDNs, crash
  reporters.
- **Read each agreement** and record what it actually says: where content is processed, who may access from outside
  the EU, which metadata go to the US, the transfer basis.
- **Look for the provider's own purposes** ("to improve our services", "to train our models", "aggregated usage
  data"): for that part it is a controller with no Art. 9 basis and outside the circle of secrecy (1.7a, 1.16). Strike
  the clause, switch the use off in writing, or choose another provider.
- **Sub-processors.** Under a general written authorisation, the processor must **tell you in advance** of every
  intended change and give you time to object (Art. 28(2)).
  - A list on its website, or a mailing list you have to join, does not meet this (EDPB Guidelines 07/2020).
  - A German state authority's checklist asks for at least 14 days, more where the service is hard to replace, and
    no exceptions for maintenance firms or group companies.
  - Each entry names the legal entity, its address, its task and its location.
  - The processor passes its own duties down the chain (Art. 28(4)).
  - Record each change.
- **The whole chain** (EDPB Opinion 22/2024).
  - At any time you can know the name, address, contact and task of every processor at every level, whatever the risk;
    the processor supplies this without being asked.
  - You verify the chain's guarantees, more closely for health data. You need not ask for every sub-contract; you
    decide case by case.
  - For a transfer between sub-processors, the exporting processor prepares the documents and you assess them.
- **Audits** (Art. 28(3)(h)).
  - An audit right replaced by certificates or reports alone, or limited to documents, falls short.
  - A certification is only one element of sufficient guarantees (Art. 28(5)).
  - You choose the auditor, and fees must not deter an audit (EDPB Guidelines 07/2020).
  - Ask for the evidence instead of trusting a badge (2.3).
- **Record the data-centre region before setup**; ask who at the provider can access a snapshot; provider snapshots are
  a convenience, not a backup.
- **At the end** you choose deletion or return (Art. 28(3)(g)). Every copy goes, backups and snapshots included, with
  written confirmation within a fixed period. Strike "only on request" and "within a reasonable time".
- **Liability.** Where both are responsible for a damage, each is liable to the data subject for the whole of it
  (Art. 82(2), (4)); no contract changes that. A cap must not touch Clause 12 of the transfer clauses. A clause that
  bills you for work caused by the
  provider's own breach is a red flag.
- **AI and model vendors** (3.17):
  - no use of inputs, outputs or telemetry for training or "improvement" — if the terms keep that right, send no
    personal data (DSK Orientierungshilfe KI; Hamburg authority's checklist on LLM chatbots, 13.11.2023);
  - retention for abuse monitoring stated: how long, where, and whether people read it (human review is access);
  - zero retention in writing for the endpoints actually used;
  - the model host and the inference region on the sub-processor list;
  - deletion that reaches logs, uploaded files, vector stores and fine-tuned models.
- **Technicians and IT firms**: an Article 28 contract where access cannot be excluded, and a written § 203
  undertaking.

**Checking one processing agreement — the tick list:**

- [ ] Signed or electronic, every annex attached, nothing mandatory only linked; it covers all processing, also after
      the end (28(9))
- [ ] Subject-matter, duration, nature, purpose, the types of data and the data subjects named concretely; the
      controller's rights stated (28(3))
- [ ] Documented instructions, transfers included; a deviation only for EU or Member State law, told beforehand
      (28(3)(a))
- [ ] No own purposes: no telemetry, training or "product improvement" from your data (28(10))
- [ ] The processor warns at once of an unlawful instruction, and the contract says what follows
- [ ] Staff confidentiality (28(3)(b)); for § 203 secrets, the firm obliges every person and every sub-helper in
      writing, and they learn only what the task needs (§ 203(4) StGB)
- [ ] Security measures concrete enough to assess, health data's safeguards named, changes only with approval
      (28(3)(c))
- [ ] Sub-processors authorised specifically or generally in writing; the list names entity, address, task and
      location (28(2))
- [ ] Changes told to you in advance; an objection period of at least 14 days; no exception for maintenance or
      affiliates
- [ ] The same duties down the chain, audit rights included; the processor fully liable for them (28(4))
- [ ] The whole chain known at all times; transfer documents for each link (EDPB Opinion 22/2024)
- [ ] Help with data-subject rights and with Arts. 32–36 described concretely (28(3)(e), (f))
- [ ] A breach told to you within a fixed number of hours (33(2))
- [ ] Audits, on site too, by you or an auditor you choose; certificates only in addition; no deterrent fees
      (28(3)(h), 28(5))
- [ ] At the end your choice of deletion or return, every copy and backup, written confirmation within a fixed period
      (28(3)(g))
- [ ] The processing location and any remote access known; a transfer tool for each link (1.13)
- [ ] Liability clauses touch neither the data subject's claims nor Clause 12 of the transfer clauses (82(4))
- [ ] Standard clauses (2021/915, or 2021/914 module 2 or 3), if used, unaltered and with their annexes filled in
- [ ] AI vendors: no training; retention stated; zero retention in writing; the model host listed; deletion reaching
      logs and vector stores

**How — analytics, telemetry and error reporting.** No product analytics, session replay, heatmap or crash-reporting SDK
in the staff application, the apps or a patient portal: they ship screens, keystrokes, request bodies and staff profiles
to a third party, mostly in the US, that uses much of it for itself. Take usage counts from your own audit log and
health check, errors from your own redacted journal. If an error tracker is wanted anyway, host it inside your trust
boundary, scrub it, and treat it as Article 9 storage. In mobile apps: no Firebase, no advertising identifier, no SDK
that phones home. External uptime monitoring fetches only the public health route.

**How — outbound connections.**

- **An enumerated list**; mail submission with mandatory STARTTLS, TLS 1.2 or higher (1.3 and the hybrid group where
  offered, 3.5a), the certificate verified, never a plain fallback; every resolved address checked against private and
  internal ranges (SSRF), no redirects.
- **Never disable certificate verification**, globally or "just for one device".
- **SMS has no end-to-end protection**: name-free text, **no links**, only to consented mobile numbers; a cloud SMS app
  relaying through its maker's servers is a processor.
- **Make sends idempotent**; report an unclear outcome rather than retrying blindly.
- **No test or development process can reach a real mail, SMS, push or telephony service** (3.20).

**How — integration APIs.** Narrow scopes; tokens shown once, stored hashed and revocable at once; no access to clinical
content. A voice or chat assistant that talks with patients needs a DPIA (must-list entry 11), AI-Act transparency and
a processing agreement with every vendor in the chain. Do not let such an assistant rank people by urgency:
that moves towards emergency triage (AI Act Annex III point 5(d)) and towards a medical device (2.1).

**How — e-mail beyond your own server** (the German authorities' guidance on e-mail transport, *Orientierungshilfe*
of the DSK's technical working group, 2020, revised 2021 — *check the current edition*):

- **Submitting with STARTTLS to your own mail host protects one hop.** For any personal data the guidance asks for
  **mandatory transport encryption** to the recipient — the sending server aborts rather than falls back to plain text.
  Ask your mail host whether it enforces this, and record the answer.
- **High risk** — health data in the content, and by context even an appointment list from a psychotherapy practice —
  calls for **end-to-end encryption and qualified transport encryption** (state-of-the-art TLS with forward secrecy,
  the receiving server authenticated, for example by DANE over DNSSEC). Whether either may be dropped depends on the
  risk, the route and compensating measures; decide per message type and write the reasoning down.
- **Professionals under § 203 StGB** must in addition make sure by encryption that only those to whom the content may
  be disclosed can read it; a mail provider in between is kept out by end-to-end encryption or brought into the circle
  of secrecy as an obliged contributing person (1.16; *check this*).
- **A patient's wish for plain e-mail** may justify leaving out such a measure only in a documented single case, at
  her own explicit initiative, about her own data, after she was told the risk — never as a default ticked on a
  consent form (DSK resolution of 24.11.2021).
- **Name-free messages lower the risk but do not remove it**: the sender's domain and the recipient's address still
  tell that she is a patient. Decide the level per kind of message.
- **Sender authentication**: publish SPF, DKIM and a DMARC policy (reporting first, then quarantine).
- **Mail you receive** with high-risk content: make qualified transport encryption and end-to-end encrypted mail
  possible.

### 3.16a Voice calls, voicemail, transcripts and audio

**Rule.** A call is not recorded, and nobody listens in without the other side knowing. What is kept of a call is its
metadata, and that is health data: the fact of a call to a health or counselling practice says who is in care.
Content — voicemail audio, a transcript — is a working copy: what care needs goes into the record, then the copy is
deleted on a fixed date.

**Why.**
- **Recording and listening are crimes.** § 201 StGB punishes recording another person's non-public spoken word
  (§ 201(1) no. 1), and listening in with a device to words not meant for the listener, even when nothing is
  recorded (§ 201(2) no. 1).
- **A call list reveals who is in care.** A practice's call list says who is in treatment, the reasoning of C-184/20 and
  C-252/21.
- **A voicemail holds whatever the caller chose to say.**
- **Every copy is another place to protect and to delete:** the provider's, the router's, an e-mail's, a transcript's.

**How — the call itself.**

- **No recording and no silent listening.** Build no feature to record, monitor, whisper or barge in.
  - A built-in speakerphone is no listening device (BGHSt 39, 335).
  - Whoever lets a colleague listen tells the other side first (BVerfG 1 BvR 1611/96; BAG 5 AZR 508/96).
  - Evidence gained by secret listening is as a rule not usable in court.
  - Every party added to a call is announced.
- **If a recording is ever wanted** (for training or supervision, say), it needs consent before it starts, given by an
  active yes.
  - Never make it a condition of the call: offer the same call without it (DSK resolution on recording telephone
    calls, 23.03.2018).
  - Psychotherapists need prior consent for any sound or picture recording, keep its use under secrecy, and tell the
    patient she may ask for its deletion (MBO-PP § 8(7), as amended on 15.11.2025).
  - Consent to a recording never covers voice biometrics.
- **Treat live transcription as a recording.** Whether § 201 reaches it without stored audio is open; a vendor that
  receives the audio is the likelier "listener". Ask before the start and get an active yes: offering an objection
  and going on is not consent (3.17, AI scribes).
- **Video consultations in statutory care** (Anlage 31b BMV-Ä, version of 19.12.2025):
  - a recording to document treatment only with consent, and everyone in the room introduced at the start (§ 3);
  - the provider can neither view nor store the content, and deletes metadata within three months (§ 2(4));
  - end-to-end encryption to BSI TR-02102 (§ 2(3)), peer-to-peer where possible (§ 2(2));
  - processing only in Germany, the EU, an equivalent state or an adequacy country (§ 2a(2)).
- **The information duty on the phone.** Give the essentials in the call: who is responsible, the purpose, the rights,
  anything surprising. Give the rest by link or e-mail (WP260 rev.01, para. 38 and annex). A recorded notice can be
  repeated on request (para. 21).
- **Caller ID proves little.** A number can be spoofed, and a German number arriving from a foreign network shows as
  withheld (§ 120(4) TKG).
  - Give no information on the strength of a number alone. Identify the caller, or call back to the number on record.
  - Send as caller ID only numbers assigned to the practice (§ 120(1), (2) TKG).
- **The practice's number on a patient's phone** tells her household who called. Offer number suppression per person
  or per call where she wants it (§ 15(1) TDDDG); some patients reject anonymous calls.
- **Secrecy of telecommunications** (§ 3(2) TDDDG) binds those who provide telecommunications services on a business
  basis. Whether an employer that allows private calls is one is disputed: the DSK said yes in 2016, the North
  Rhine-Westphalia authority said no in its report for 2023. Forbid private use of practice telephony in writing.
- **Staff.**
  - Collecting staff call data needs the works council (§ 87(1) no. 6 BetrVG; BAG 1 ABR 48/84).
  - Inferring staff emotions from their voice is prohibited (AI Act Art. 5(1)(f)).

**How — the provider.**

- **A carrier that only transmits calls** is a controller of its traffic and billing data, not a processor of the
  content (EDPB Guidelines 07/2020, the telecom example).
- **Once the provider records, transcribes, stores voicemail or runs AI for you**, it processes content for you. That
  needs a processing agreement (1.7) and a § 203(4) obligation (1.16). The notice names where it processes metadata,
  often the United States.
- **Itemised bills.** Order the practice's own bills with the last digits cut (§ 11 TDDDG).
  - Calls to lines on the Federal Network Agency's list do not appear on callers' itemised bills.
  - Counselling services of the § 203(1) professions may apply for the list with a certificate from a public body
    (§ 11(5), (6) TDDDG). *Check* whether a practice with named clients qualifies.
- **Security of VoIP** (BSI IT-Grundschutz NET.4.2, edition 2023): protect every VoIP packet that leaves the LAN;
  encrypt the signalling (SIP over TLS) and the media (SRTP); separate the voice and data networks.
- **WebRTC** encrypts all media with DTLS-SRTP (RFC 8827).
  - The signalling server can swap the key fingerprints, so it is part of the trust base.
  - A TURN relay forwards ciphertext; it sees addresses, timing and sizes.
- **Where cleartext exists.**
  - With SDES keying every SIP hop can read the keys: that is hop-by-hop protection, not end-to-end.
  - The gateway to the public telephone network always holds cleartext, and so does any recording or transcription
    point.

**How — voicemail.**

- **Its content is health data.** Decide who may listen, by role, and log each playback.
- **The greeting**:
  - says who is responsible;
  - asks for a name and a number to call back, nothing more;
  - says where the privacy notice is;
  - discloses an AI transcription.

  A greeting never replaces consent to a recording.
- **A mailbox at a telecom provider** is under telecom secrecy, and is not processing on behalf (the Bavarian
  authority's view, as the KVB reports it, 21.07.2026).
- **A voicemail forwarded by e-mail** must be encrypted to the state of the art and readable only by the practice
  (§ 6 TDDDG; the DSK e-mail guidance).
- **Fetch it, then delete the router's or the provider's copy**, and switch the e-mail forwarding off.
- **A speech-to-text service is a processor of Article 9 data** (1.7, 3.17). Its region, its own retention and its
  training belong in the contract. Check the endpoint the code actually calls, not only the contract: a vendor's
  "EU processing" often means a separate EU endpoint or plan.

**How — transcripts and audio, and how long.**

- **No authority sets a period** for call recordings, transcripts or voicemails.
  - Copy what care needs into the record (§ 630f(2) BGB; MBO-PP § 9(2)). Only that copy carries the record's ten
    years.
  - Delete the audio and the transcript as working copies, on a fixed, short date.
  - An item that waits for someone to mark it done needs a time limit as well: "until done" is no period.
- **While they are kept, recordings and transcripts fall under the right of access** (EDPB Guidelines 01/2022,
  paras. 22 and 106; the first copy is free). Store them under the person, never in a mailbox nobody searches.
- **A deletion concept.** Use DIN EN ISO/IEC 27555:2025-09, which replaced DIN 66398 when it was withdrawn, and the
  authorities' SDM module 60 *Löschen und Vernichten*.

### 3.17 AI and large language models

**Rule.** No person-related data go to a model unless the full list of conditions holds. Never a consumer account.
Never an AI that decides or assesses instead of the clinician. Every output is checked by a human.

**Why.** Even "a letter from a psychiatric practice to X" reveals health. Removing names is usually not anonymisation —
the context identifies (1.21). Hallucinated statements about a person breach accuracy (Art. 5(1)(d)). Sending patient
data to a provider makes it a processor, often in a third country, and an outsider to professional secrecy unless it
is obliged under § 203(4) StGB.

**How — three tiers:**

1. **Text with no person in it** — templates, standard wording, phrasing questions: lawful on a **business** account
   with training switched off and a written staff instruction. No DPIA, no notice change.
2. **Letters about a person**: let the model write with placeholders, and let the system fill the person in afterwards.
3. **Clinical reports and session notes**: a no-go unless **all** of the following hold — a business contract with a
   processing agreement, no training, ideally zero retention; a valid transfer tool (adequacy listing, or SCCs with a
   transfer impact assessment, the CLOUD Act assessed); a § 203 secrecy obligation (in writing) or the patient's
   release; a DPIA, and therefore a DPO (§ 38 BDSG); an updated notice, Art. 30 record, written staff instruction and
   AI-literacy measures; a legal basis as below; and the clinician checks and signs every word.

**The legal basis for AI in care.**

- **The DSK's example** (Orientierungshilfe KI, 2024, para. 63, AI in skin-cancer screening): where the AI meets the
  professional standard **and** is approved as a medical device, Art. 9(2)(h) with the treatment contract *can* carry
  the processing. Otherwise informed, explicit consent comes into consideration (Art. 9(2)(a)), preceded by an
  explanation of how the AI works; it is freely given and revocable.
- **Baden-Württemberg's authority** (39th report, 2023, pp. 26–27): diagnostic AI is not yet standard care, so the
  treatment contract does not cover it. Using patient data to improve the system needs explicit consent, and it cannot
  ride on a processing agreement.
- **The psychotherapists' chamber** (BPtK, Praxis-Info no. 01, February 2026): an AI that listens in always needs
  consent, preferably in writing. Data processed off the premises are anonymised or encrypted, a C5 attestation is
  looked for, and the vendor is obliged to secrecy. Its date for the deployer duties is out of date (1.18).
- **The physicians' bodies**: the German Medical Association's statement on AI in medicine (14.01.2025) and its paper
  of 27.05.2025, and the KBV's *PraxisWissen KI* (05/2025, updated 11.12.2025). The Ärztetag of 2025 resolved that AI
  makes no automated decisions.

**AI scribes (ambient documentation).** A tool that listens to a consultation and drafts the note:

- **Recording**: § 201 StGB makes every speaker's consent necessary — companions and interpreters too. Treat live
  transcription as a recording; whether § 201 reaches it without stored audio is open (3.16a).
- **The vendor** is a processor (1.7): a contract, a § 203(4) secrecy undertaking, and no training on the data.
- **The clinician** reviews and signs the note. Responsibility stays with her, and so does the personal service.
- **The audio**: no official retention rule is known. Delete it once the note is approved; only the approved note is
  the record (§ 630f BGB).
- **The AI Act**: a scribe does not talk to the patient, so Art. 50(1) does not apply, but the GDPR's information
  duties do. A scribe that suggests diagnoses or codes raises the medical-device question (2.1).

**Scores, triage and automated decisions.**

- **A score can be the decision.** A score that a third party relies on decisively is itself a "decision" under Art. 22
  (CJEU C-634/21, *SCHUFA*), so a vendor's risk or triage score can fall under it.
- **Art. 22(4)**: decisions based on health data need explicit consent (Art. 9(2)(a)) or Art. 9(2)(g), suitable
  safeguards, and one of the grounds of Art. 22(2).
- **A merely formal human role is not enough** (DSK Orientierungshilfe KI, para. 12).
- **The explanation** must let the person understand and contest the decision; trade secrets are weighed by the
  authority or the court, never used to refuse (CJEU C-203/22, *Dun & Bradstreet*, 27.02.2025).
- **Information duties**: Art. 13(2)(f) and 15(1)(h) bite where Art. 22 applies. Baden-Württemberg's authority still
  asks that the AI's working be explained in the notice.

**Always:** never a consumer account or a private account — forbid "shadow AI" in writing; keep social data and payer
identifiers out of prompts (§ 78 SGB X, minimisation); pseudonymised data stay personal data for you (C-413/23 P helps
only a recipient without means to re-identify); a model on hardware you control avoids the third country but still
needs a DPIA for clinical text. **AI Act**: drafting help is not high-risk while the model only words what the human
decided — it must never propose an outcome or an assessment of the patient; polishing the user's own text is safer than
generating text from keywords (the "provider" question of Art. 50(2)); a model that supports diagnosis is likely a
medical device (2.1). AI coding assistants never see real patient data, secrets or production logs (3.20).

**Also:**

- **Name the model vendor as a recipient.** The second holding of CJEU C-413/23 P (04.09.2025) judges
  identifiability, for the information duty, from the controller's side at collection: name the model vendor as a
  recipient even when it cannot re-identify anyone. On anonymisation see also the EDPB's draft guidelines of 08.07.2026
  (no singling out, no linkage, no inference). The pseudonymisation guidelines 01/2025 are still a draft.
- **A vendor in the United States**: the Data Privacy Framework stands (General Court T-553/23 of 03.09.2025). The
  appeal C-703/25 P was lodged on 31.10.2025 and is undecided. A provider's retention for abuse monitoring, and "zero
  retention", have no official German guidance: write them into the contract (3.16) and state them as residual risks.

**If a model feature is built**, send the least data possible, show the user what will be sent, and keep the feature
off by default. **Residual risks:** re-identification from free text, hallucination, prompt injection, over-reliance
("nodding through", Art. 22).

### 3.18 Backups

**Rule.** Backups are encrypted, pulled by a machine the server cannot reach, kept apart from their key, aged out on a
schedule, and proven by restore tests that decrypt.

**Why.** A backup that has never been restored is a hope, not a backup. A backup the server can reach is encrypted by
the same ransomware. A backup stored next to its password protects nothing.

**How.**

- **Pull, not push**: the backup target fetches the backup, so a compromised server cannot read, delete or encrypt it.
  The link uses a post-quantum key exchange at both ends, or runs through a protected tunnel (3.5a).
- **Encrypted by the backup tool**, aged out on a documented schedule, ideally a second off-site copy holding ciphertext
  only, with immutable snapshots (3-2-1).
- **Keep the backup password away from the backup machine**, and never next to the application key; leave no plaintext
  copy inside snapshots. A key file inside the backup is encrypted to a **hybrid post-quantum** public key whose private
  half only the controller holds (3.5a).
- **Test restores**, including decryption, at setup and at regular intervals; destroy the copies afterwards.
- **Alert** when the last successful backup is older than expected.
- **Whoever administers the backup target** is trusted with Article 9 data: processing agreement and § 203 undertaking.
  Backups keep deleted data up to their maximum age; the notice says so (3.10).

### 3.19 Logging, URLs and the browser

**Rule.** No personal data in a URL, a log line, an error message or anything the browser stores; nothing loaded from
an external origin.

**Why.** Logs are copied, rotated, shipped and read by people who never see the database. URLs land in access logs,
referrers, browser histories and proxies.

**How.**

- **Structured logging with a redaction list** (credentials, tokens, cookies, every encrypted field, names, contact
  data, message and document texts); a test seeds secrets and asserts that none reaches the output; never log request
  or response bodies; log a failed query by its error code and message only — the ORM's error object carries every bound
  value.
- **Monitoring findings are counts**, safe for an external alert channel.
- **Identifiers in URLs** are numeric ids or random record numbers, never names; search terms and person references go
  in request bodies.
- **Reverse proxy**: an access-log format without the `Referer` (it carries the open record's URL on every API call),
  a strict `Referrer-Policy`, logging switched off consistently in fallback locations, error logs rotated and kept
  briefly; a test requests a fake record number and checks the logs.
- **Never compress API responses** containing secrets next to attacker-controlled input (BREACH-style attacks).
- **Front end**: no external origin at all (no CDN, third-party font, analytics or remotely loaded UI kit); a strict
  Content Security Policy without `unsafe-inline`; CORS off; nothing personal in browser storage or a caching service
  worker; no secret in the bundle; errors as a reader's sentence, never a stack trace.
- **Browser features that leak text**: cloud spell-check and synced autofill switched off by policy on practice
  computers; spell-check disabled in clinical and address fields.

### 3.20 CI/CD and engineering practice

**Rule.** The build runs in CI, never on the server; the rules are enforced by gates and tests; no real patient data, no
secret and no real recipient ever enters the development process.

**Why.** Rules that depend on everyone remembering them are broken by the first tired evening. A test environment that
can send a real SMS will one day send one.

**How.**

- **Build in CI, never on the server**; the server cannot write to the repository; every release tagged, with a
  changelog, its version visible and an audit row at deployment.
- **Dependencies**: exact versions and a committed lockfile; a written reason per new direct dependency; a high-severity
  audit fails the build, accepted advisories expire; prefer the standard library and well-reviewed libraries, and record
  why each one is there.
- **Supply-chain attacks are the dependency risk an audit does not catch.** A fresh malicious release has no advisory.
  The pattern of recent years: a maintainer's account taken over and a new version published with an install script —
  the npm worm "Shai-Hulud" (September and November 2025) stole npm, GitHub and cloud tokens from developers' machines
  and CI, published itself into its victims' packages and in its second wave wiped files; a popular GitHub Action had
  its version tags moved to a commit that dumped CI secrets (March 2025); a compromised build tool asked the developer's
  local AI command-line tools to hunt for secrets (August 2025); a long-planned backdoor reached a compression library
  (xz, 2024); a CDN domain changed owner and served malware to every site that loaded it (polyfill.io, 2024). In a
  health system a dependency runs with the server's rights. **How:**
  - **Fewer dependencies**, each a written decision.
  - **Lockfile-only installs** with integrity hashes (`npm ci`), never resolving anew; a lockfile change in review is
    read like code.
  - **A cooldown**: no version younger than a few days (npm's `min-release-age` since 11.10, pnpm's
    `minimumReleaseAge`, Dependabot's `cooldown`; *check your tool's option*); urgent security fixes by recorded
    exception.
  - **No install scripts by default** (`ignore-scripts` or the package manager's allow-list — npm 12 turns them off by
    default, *check your version*), allowed per package as a decision.
  - **CI**: actions pinned to a full commit SHA, few third-party actions, read-only tokens by default, no production
    secret, no deployment from CI to the health server — the server installs a built artifact whose hash it checks.
  - **Every ecosystem the same way**: checksum verification of build-tool dependencies, container images by digest, OS
    packages only from signed distribution repositories.
  - **Build machines away from the crown jewels**: no server key, signing key, password manager or real data reachable
    from installs and builds; short-lived, narrow registry tokens; trusted publishing with two factors for your own
    packages.
  - **AI coding assistants** add dependencies only through the same decision; check that a suggested package exists and
    is the one you mean — attackers register the names models invent; keep secrets out of an agent's reach (3.17).
  - **An SBOM per release** (CycloneDX or SPDX), so "are we affected?" takes minutes; the Cyber Resilience Act requires
    one for products in its scope (1.18; BSI TR-03183-2; *check this*).
  - **When an ecosystem incident is announced**: search the lockfiles, rotate every token the build machines held, and
    treat a hit as an incident (3.22).
- **Strict typing**, so a new role or field is a compile error where it matters.
- **Turn key rules into automated CI checks**; keep signing keys off build machines.
- **Synthetic data only**: never real data in tests, fixtures, screenshots, tickets or AI prompts.
- **No test can send**: tests reach only fakes and reserved domains, and production refuses test settings.
- **Secrets never in git, chat or AI-assistant output**; **feature switches default off**, flipped by an audited act.
- **Automated or AI code review does not replace an independent penetration test**; commission one before go-live and
  after major changes.

### 3.21 Operations

**Rule.** Run the server as if it held Article 9 data — because it does: minimal, patched, monitored, with short
routines that actually get done.

**Why.** An unpatched machine holding Article 9 data is the most likely way this ends badly. A list that is done beats
a list that is admired.

**How.**

- **Check the machine's identity** (host name, interfaces) before any change.
- **Base hardening**: the database on localhost with a dedicated, non-superuser role, `PUBLIC` privileges revoked, SCRAM
  authentication and data checksums; the application on localhost behind the reverse proxy; the service unprivileged
  with systemd hardening; secrets readable only by the service. SSH by key only, no root login, an allow-list of users,
  brute-force protection, the SSH key exchange restricted to the post-quantum hybrids. HSTS, TLS 1.3 for Article 9
  traffic (TLS 1.2 has no hybrid group), the hybrid group X25519MLKEM768 offered (3.5a), server tokens off, IPv6 as
  carefully as IPv4.
- **Patching**: patch promptly outside working hours; make services restart cleanly after updates; deploy in change
  windows.
- **State the single point of failure honestly**, with a fallback path for the people who depend on the system,
  alerting and a tested restore. Stay portable: no provider-specific service, configuration by environment.
- **Monitoring**: a daily automated check (backup age, certificates, disk, the audit chain), its findings counts only,
  safe for an off-site alert channel; follow the BSI IT-Grundschutz modules on logging and monitoring. An alert that
  fires often gets ignored.
- **Routines** (fit the cadence to your size): weekly updates and CI health; monthly elevated-access review, refusal
  bursts, views per person, dependency alerts, stale devices removed; quarterly restore test and review of users, tokens
  and keys; yearly life-cycle check, retention review and key rotation.
- **Own premises**: self-hosting moves duties into the Art. 30 record and the Art. 32 measures; for physical security
  and disk encryption follow the BSI IT-Grundschutz modules for servers, rooms and operations.

### 3.22 Incident response

**Rule.** Every likely incident has a short written runbook, and every runbook ends with the same step: the controller
decides within 72 hours whether to notify the authority (Art. 33) and the people (Art. 34).

**Why.** In a breach there is no time to design a process, and the first instinct — to "fix" the evidence — is wrong.

**How.**

- **Runbooks** for: a broken audit chain; a failed decryption; a lost mobile or shared device; a leaked credential; a
  leaked integration key; a compromised server; a suspected disclosure by a staff member or helper (3.4a).
- **Preserve before you fix**: a broken chain is never repaired (3.7); a row that fails to decrypt is left untouched and
  its id recorded.
- **Lost device**: revoke it on the server at once; remove it from the user's platform account before enrolling a new
  one (3.3); reconstruct from audit rows by session and device; undo what was changed; tell affected patients.
- **Leaked credential or key**: stop what it can do, change it at the source and in the application, query the audit
  log; a revoked key still in use shows in the log and the daily report.
- **Notifying**: the runbook names the authority's online form and its fallback; notify in phases, with reasons when
  later than 72 hours (Art. 33(1), (4); 1.10). Document every breach, notified or not (Art. 33(5)); EDPB Guidelines
  01/2021, case 10 (a stolen device that was off, encrypted, strongly protected and backed up: documentation only)
  against case 11 (unencrypted: notify the authority and the people).
- **Who decides**: a named person and deputy, and the DPO where there is one. **As a processor**: tell the controller
  within the hours the AVV fixes and deliver what it needs (1.10).

### 3.23 People and organisation

**Rule.** Technique carries most rules, but some can only be organisational — name them as such, write them down, and
check them.

**How.** A confidentiality undertaking before every account, and a § 203 undertaking from every helper where § 203
applies (3.4a; writing is the proof, 1.16, 1.17). One person, one account. Written instructions where technique cannot
reach: no remote desktop from home, no patient data in a private AI account, printed notes collected at once,
print-to-file removed, device screen locks. Sensitisation (§ 22(2) no. 3 BDSG): staff know what the log records about
them and what to report at once. Statements the notice makes as facts become the controller's tasks — deleting stored
recordings and transcripts on schedule, if any are kept, keeping processing agreements current, locking paper files.
The controller approves every privacy text word for word and approves destructive operations on production data in
advance.

---

## 4. A DPIA outline and a one-page checklist

### 4.1 Do you need a DPIA?

For health software, assume **yes** unless a DPO confirms otherwise in writing. The usual triggers (Art. 35(3)(b), the
DSK must-list, WP 248 rev.01): special-category data; vulnerable data subjects (patients, children); new technology (a
chatbot, a symptom-tracking app, a telemedicine portal); systematic monitoring (the audit log of employees); large scale
(a clinic, a platform serving many practices). Recital 91 exempts the patients of a single physician from "large scale",
but the other criteria may still apply. **If a DPIA is required, a DPO is required in Germany regardless of size
(§ 38(1) sentence 2 BDSG).**

**The German must-list, entry by entry** (private sector, joint DSK list, version 1.1 of 17.10.2018, published by
every state authority; *check the current version on your authority's site*). An entry makes a DPIA mandatory; it says
nothing about whether the processing is lawful. Entries a health-software team meets:

| Entry | What it covers (short) | Large scale needed? | Where it bites |
|---|---|---|---|
| 11 | AI used to steer the interaction with data subjects or to assess personal aspects; example: a system that talks with customers | No | A chatbot that talks with patients |
| 16 | Art. 9 data collected repeatedly through the innovative use of sensors or mobile apps and received and processed centrally; example: telemedicine | No | A symptom-tracking app; a telemedicine portal |
| 15 | Anonymising Art. 9 data, not only in single cases, to pass to third parties | — | Regularly passing anonymised figures to others |
| 3 | Large-scale processing of data under social, professional or official secrecy, even if not Art. 9 | Yes | Large care providers and platforms |
| 8 | Large-scale processing of employees' behaviour that can be used to assess their work; example: data-loss-prevention profiles | Yes | A per-person review of the audit log (3.4a) is close; *check* at your size |

Not being on the list does not mean no DPIA: Art. 35(1) and (3) still apply, and two of the WP 248 criteria together
usually mean one is needed.

Do not decide "no DPIA" alone: get a DPO's or lawyer's written view, especially for a chatbot (entry 11), AI on
clinical text, an app that collects health data (entry 16) or a change of hosting. The threat tables of 4.2 are most of
a DPIA's work anyway.

### 4.2 Outline (Art. 35(7))

Use one document per system, with one section per risky path (each application, interface, outbound channel, AI use
and hosting place). A path opens only after its section is written and its residual risks accepted.

```text
1. Description of the processing
   1.1 Purposes, each with its Art. 6 basis and Art. 9(2) condition
   1.2 Data subjects (patients, relatives, staff, referrers) and data categories, per field (link the data inventory)
   1.3 Data flows: sources, systems, recipients, processors, sub-processors, third countries (a diagram)
   1.4 Assets: servers, devices, networks, backups, paper, third-party services
   1.5 Retention per category; deletion and restriction; backups' maximum age
2. Necessity and proportionality
   2.1 Why each category is needed; what was minimised and how (closed schemas, name-free messages, statistics rules)
   2.2 Legal basis per purpose; consent only where nothing else fits; how consent is recorded and withdrawn
   2.3 Transparency: notice versions, facts table, how patients receive it
   2.4 Rights: access export, rectification, erasure/restriction, objection; how each is honoured technically
   2.5 Processors: agreements, locations, transfer tools and transfer impact assessments, § 203 undertakings
3. Risks — one table per path
   | Threat | Source | Likelihood | Severity for the person | What is built | What remains |
   Threats to consider: a stolen dump; a compromised server; an insider reading beyond need; a stolen or unlocked
   device; phishing; impersonation by phone or e-mail; a hostile upload; a misconfigured proxy or firewall; a
   processor's breach or foreign-law access; re-identification from statistics or AI prompts; loss of availability;
   loss of integrity (silent edits, lost updates); a broken backup; human error (wrong record, wrong recipient,
   misfiled paper).
   Severity is judged from the patient's view: stigma, discrimination, loss of employment or insurance, family
   conflict, loss of continuity of care.
4. Measures
   Map each risk to the measures of section 3 and to § 22(2) BDSG (1.14); name what is untested.
5. Residual risk and decision
   Each residual risk accepted by name, dated, in the controller's words; the DPO's advice (Art. 35(2)) and how it was
   followed; the views of data subjects or their representatives where appropriate (Art. 35(9)); prior consultation
   (Art. 36) if a high risk cannot be reduced.
6. Review
   Triggers: a new path, a new processor or hosting place, AI, a new category of data, an incident, a change of law or
   of an adequacy decision; and a fixed yearly date.
```

### 4.3 One-page checklist

**Law and governance**

- [ ] Purposes listed, each with its Art. 6 basis and Art. 9(2) condition; consent used only for optional extras
- [ ] Releases from professional secrecy recorded per recipient and purpose, apart from GDPR consents (1.1)
- [ ] Controller, joint-controller and processor roles decided in writing; no use of customer data for the vendor's own
      purposes (1.7a); the law that applies to each customer type known (1.19)
- [ ] Medical-device qualification decided in writing; intended purpose written before marketing (2.1)
- [ ] Record-keeping and retention duties per record type identified with a lawyer (2.2)
- [ ] DPIA written (or a DPO's written view that none is needed), checked against the German must-list entry by entry
      (4.1), not only Art. 35(3); DPO appointed where required (also as a processor), her contact published and
      communicated to the authority (Art. 37(7))
- [ ] Breach runbook names the authority's notification channel; phased notification known (Art. 33(4))
- [ ] Record of processing activities (Art. 30) with each processor's legal name and seat
- [ ] Processing agreement with every processor, checked against the tick list of 3.16; sub-processor list;
      data-centre regions recorded before setup; transfer tools per sub-processor (1.13)
- [ ] § 203 secrecy undertakings from staff and every helper, in writing as proof (details under **People**)
- [ ] Access report lists consultations and named recipients; patient copy, refusals and redactions recorded (1.5, 2.2)
- [ ] Privacy notice built from a facts table, versioned, approved word for word, gated in code
- [ ] Staff informed about the audit log; works council involved where one exists
- [ ] Decision log and security document with "what is not protected" per topic

**People** (3.4a)

- [ ] A written policy on data that must not leave: no private devices, media, cloud, mail or messengers; no photos or
      screenshots; no forwarding to private mail; no AI, translation or dictation tools outside the contracted ones;
      home-office rules; paper (clean desk, locked cabinets, nothing taken home, DIN 66399 / ISO/IEC 21964); reception
      and telephone
- [ ] No bulk export; every view, download and print logged before the bytes leave; neutral file names
- [ ] Regular per-person review of views, downloads and prints, agreed with the works council where one exists; a
      runbook for a suspected disclosure by a person that records the grounds before one person's rows are searched
- [ ] One account per person, the narrowest role, a written authorisation concept; second factor from day one
- [ ] Joiner, mover and leaver checklists; a leaver deactivated the same day, never deleted; her sessions, VPN
      profiles and device credentials ended; keys, paper and devices returned; shared passwords changed
- [ ] Access review at fixed intervals with a written result; administrators under the same rules; temporary accounts
      with an end date set at creation
- [ ] Confidentiality undertaking — the usual proof of the steps Art. 29, 32(4), 24 and 5(2) GDPR require and of the
      care § 203(4) StGB asks where it applies (no form in law; signing before the first access is practice) — naming
      the categories, leaving protected reports free, kept as long as it may be needed as proof; training at hiring and
      yearly, recorded
- [ ] External helpers: AVV plus a written secrecy obligation per person or through their employer; access only
      supervised or through logged, time-limited paths

**Architecture** (recommendations; several go beyond the legal minimum, see 0.5)

- [ ] Patient records never reachable from the internet: the staff application only through a VPN; the boundary
      checked in more than one place; no public route serves a record, note, document, report or patient list
- [ ] Public routes an exact, test-pinned list; each internet path a separate, narrow surface with closed schemas
- [ ] Every route declares its access rules; the service refuses to start otherwise
- [ ] One policy layer; deny by default; assignment-based access; one narrow read gate; elevated access logged
- [ ] Raw-JSON tests per role and per external channel (forbidden keys, error bodies included)
- [ ] Every personal field and file encrypted in the application (authenticated encryption, key id per value); keys
      outside the database
- [ ] Blind indexes a short, closed, reviewed list; none over low-entropy quasi-identifiers such as a date of birth
- [ ] No plaintext on disk: proxy buffering, swap, temporary files and core dumps checked
- [ ] Append-only, hash-chained audit log with a lock; no personal data in summaries; every write logged (input
      control) and every read logged (a choice; expected for clinical systems)
- [ ] Off-server daily digest of the audit chain's head and row count; the full chain walked regularly and on demand; a
      runbook for a break; no hand changes to production data (a direct change leaves no log row and no break, 3.7)
- [ ] Saved records never change; corrections are new entries; versions never deleted; version guard on saves
- [ ] No ad-hoc hard deletes except named exceptions guarded by triggers; TRUNCATE forbidden; retention job built,
      shipped off, and switched on before the first period ends
- [ ] Consents immutable, per person and channel, pinned to their number or address, never pre-ticked
- [ ] Uploads typed from bytes and never opened by the key-holding process; previews in a network-less sandbox
- [ ] Outbound messages name-free; what is only transmitted is not stored; no links in SMS
- [ ] E-mail: mandatory transport encryption on every hop confirmed with the mail host; the protection level decided
      per message type (end-to-end for high-risk content); no plain e-mail by a consent form's default; SPF, DKIM
      and DMARC published
- [ ] Statistics counted, never listed; small-count and complementary suppression; no free date ranges
- [ ] No external origin in the front end; strict CSP; nothing in browser storage; search terms not in URLs
- [ ] No product analytics, session replay or crash-reporting SDK in the product or the apps; any self-hosted error
      tracker scrubbed and treated as Article 9 storage
- [ ] Public website: no third-party script, font, pixel or embed before consent (two-click or self-hosted); "reject
      all" as visible as "accept all" on the first layer; no tracking on any health-related page; counts only from
      the server's own logs
- [ ] Processing agreements read for the provider's own purposes; sub-processor changes notified with a right to
      object (Art. 28(2))
- [ ] Devices: no local copies of patient data; OWASP MASVS followed for native apps
- [ ] AI: no person-related data to any model without the full list of conditions; no consumer accounts
- [ ] Cryptographic inventory: every key exchange and key marked hybrid or classical, a first version by the end of
      2026; TLS, SSH, VPN and backup recipients hybrid where the software allows (3.5a)
- [ ] Calls: no recording or silent listening; call metadata treated as health data; voicemail and transcripts copied
      into the record where needed, then deleted on a fixed date; the telephony provider's role decided (3.16a)

**Operations**

- [ ] Build in CI, never on the server; dependencies pinned and justified; secrets never in git or chat
- [ ] Supply chain: lockfile-only installs; a release-age cooldown; install scripts off or allow-listed; CI actions
      pinned by commit SHA with read-only tokens; build machines hold no server or signing key; an SBOM per release
- [ ] Tests use synthetic data only and cannot reach real mail, SMS, push or telephony services
- [ ] New paths ship switched off; switches flipped only by an audited act
- [ ] Prompt patching outside working hours; services restart cleanly after updates; deployments in change windows
- [ ] Encrypted backups pulled off-site; password and key never in the same place; regular restore test that decrypts
- [ ] Daily health check with counts-only findings; regular elevated-access review
- [ ] Log redaction tested; failed queries logged without bound values; no `Referer` in access logs
- [ ] Runbooks for lost devices, broken chain, failed decryption, leaked keys; Art. 33/34 decision owner named
- [ ] Print-to-file and cloud spell-check removed by policy on workstations; paper locked or shredded (DIN 66399 /
      ISO/IEC 21964)
- [ ] A human penetration test before go-live and after major changes

---

## 5. Common design trade-offs

| Option | Risk | Safer alternative |
|---|---|---|
| Consent as the basis for the care record | Misstates the basis (withdrawal could not stop the processing); fragile under a power imbalance | Art. 9(2)(h) with § 22 BDSG; consent only for optional extras such as reminders |
| The staff application on the public internet (HTTPS plus a second factor) | Every flaw in login, sessions or any route is reachable from the whole internet | VPN only, the boundary checked in more than one place, a second factor on top; records never on a public route |
| Searchable indexes (blind indexes) over low-entropy quasi-identifiers such as a date of birth | Turn a stolen dump into a person list once the key leaks | Keep the list of indexes short, closed and reviewed; search other fields in memory |
| An unkeyed hash of low-entropy personal data | Brute-forceable | A keyed hash, or no hash at all |
| Trackers, CDNs and third-party fonts on the product or a health website | Article 9 data to third parties; joint controllership; consent duties; supply-chain exposure | Nothing from an external origin; counts from your own server logs; embeds only after a click or self-hosted |
| Calendar feeds or sync | Can make the calendar provider a processor of health data | Assess before offering one |
| Caching converted documents | A stored derivative of Article 9 data that accumulates | Convert on each view in a sandbox, never store |
| A second, "similar" permission check | The hole that grows quietly | Keep such gates few, explicit and tested |
| Statistics with free date ranges or small cells | Differencing and small cells identify people | Aggregate figures only, with standard statistical disclosure control |
| AI features without the full conditions | Third-country processor, outsider to secrecy, hallucination, re-identification from context | Text without a person only; for clinical text the full list of conditions (3.17), or nothing |
| Analytics, session replay or a crash-reporting SDK in the product | Ships screens, inputs, request bodies and staff profiles to a third party that also uses them for itself | Counts from your own logs; errors in your own redacted journal |
| Silent edits or hard deletes of clinical entries | Integrity of the record; § 630f BGB for medical records | Corrections as new entries; named, guarded deletion exceptions only |

---

## Appendix A. German terms you will meet

| German | English | Note |
|---|---|---|
| Auftragsverarbeitungsvertrag (AVV) | Processing agreement | Art. 28 GDPR |
| Verantwortlicher | Controller | The practice or clinic, not the vendor |
| Auftragsverarbeiter | Processor | Hosting, support, SaaS |
| Gemeinsam Verantwortliche | Joint controllers | Art. 26 GDPR |
| Datenschutzbeauftragte:r (DSB) | Data protection officer | § 38 BDSG |
| Datenschutz-Folgenabschätzung (DSFA) | DPIA | Art. 35 GDPR |
| Verzeichnis von Verarbeitungstätigkeiten (VVT) | Record of processing activities | Art. 30 GDPR |
| Technische und organisatorische Maßnahmen (TOM) | Technical and organisational measures | Art. 32 GDPR |
| Datenschutzhinweis / Informationspflichten | Privacy notice | Arts. 13, 14 GDPR |
| Berufsgeheimnisträger | Professional bound by secrecy | § 203 StGB |
| mitwirkende Person | Contributing person (helper) | § 203(3), (4) StGB |
| Verpflichtung zur Verschwiegenheit / Vertraulichkeit | Confidentiality undertaking | Art. 29, 32(4) GDPR; § 203 StGB (3.4a) |
| Datengeheimnis | Data secrecy | The former statutory undertaking (§ 5 BDSG old); today § 53 BDSG for criminal-law public bodies only (3.4a) |
| Berechtigungskonzept | Authorisation concept | Who holds which role and why (3.4a) |
| Schweigepflichtentbindung | Release from secrecy | Given by the patient; not a GDPR consent (1.1) |
| Patientenakte | Patient record | § 630f BGB |
| Aufbewahrungsfrist | Retention period | |
| Einschränkung der Verarbeitung | Restriction of processing | Art. 18 GDPR; § 35(3) BDSG for contractual periods (2.2) |
| Sozialdaten / Sozialgeheimnis | Social data / social secrecy | § 35 SGB I, SGB X |
| Landeskrankenhausgesetz | State hospital act | Public hospitals, in some states all hospitals; takes precedence in its field (1.19) |
| DSFA-Muss-Liste | DPIA must-list | Art. 35(4) GDPR; the German private-sector list (4.1) |
| Aufsichtsbehörde | Supervisory authority | One per federal state (Bavaria two); the federal commissioner for federal bodies; church authorities under KDG and DSG-EKD (1.19) |
| DSK | Conference of German data protection authorities | Issues short papers and guidance |
| Medizinprodukt | Medical device | MDR |
| Telematikinfrastruktur (TI), ePA | Telematics infrastructure, electronic patient record | gematik |

## Appendix B. Public sources

Read the current consolidated texts; numbers and dates change.

- **EU law:** GDPR (Regulation (EU) 2016/679), especially Arts. 4, 5, 6, 7, 8, 9, 12–22, 25–28, 30, 32–37, 44–49, 82,
  83, 89, 91 and recitals 26, 27, 33, 38, 43, 91, 162; Medical Device Regulation (EU) 2017/745 (Arts. 5(5), 10, 15,
  120; Annex VIII Rule 11) and Regulation (EU) 2023/607; IVDR (EU) 2017/746; AI Act (Regulation (EU) 2024/1689) as
  amended; Cyber Resilience Act (EU) 2024/2847; Data Act (EU) 2023/2854; Product Liability Directive (EU) 2024/2853;
  European Health Data Space Regulation (EU) 2025/327; Decision (EU) 2023/1795 (EU–US Data Privacy Framework);
  Decision (EU) 2021/914 (standard contractual clauses for transfers); Decision (EU) 2021/915 (standard contractual
  clauses between controllers and processors, Art. 28(7)) and the Commission's questions and answers on both;
  Regulation (EU) 2026/1744 (the AI Act's amendment, the "Digital Omnibus" on AI).
- **Court decisions:** CJEU C-184/20 (indirect special-category data); C-667/21 (Art. 6 and Art. 9 together);
  C-21/23 (pharmacy orders are health data; competitor claims); C-579/21 and C-154/21 (access: consultations,
  recipients); C-307/22 (free first copy of a medical record); C-300/21 and C-340/21 (damages); C-673/17 (pre-ticked
  boxes); C-413/23 P (pseudonymised data and recipients); C-34/21 (national employee-data rules); C-65/23 (works
  agreements and the GDPR); C-252/21 (data from visits to health websites and apps are special-category data); C-40/17
  (*Fashion ID*: embedding a plugin makes the site a joint controller); C-210/16 (a page on a social network: joint
  controllership); BGH I ZR 7/16 (cookie consent); General Court T-553/23 (Data Privacy Framework; appeal C-703/25 P
  pending); C-634/21 (*SCHUFA*: a score as a decision); C-203/22 (*Dun & Bradstreet*: explaining automated decisions);
  BGH VIII ZR 296/90 and VIII ZR 4/91 (billing service and practice sale need the patient's consent).
- **German law:** BDSG §§ 22, 26, 27, 29, 35, 38, 42, 43, 53 (and § 5 of the former BDSG); StGB §§ 11, 201, 203, 204,
  205 and BT-Drs. 18/11936; BGB §§ 241(2), 630d, 630f, 630g, 630h, 199; GeschGehG § 2; Verpflichtungsgesetz; the
  professional codes (for physicians MBO-Ä §§ 9, 10); KDG § 5; SGB I § 35; SGB V § 73(1b) and the rules on hospital and
  practice IT security, cloud use, DiGA and telematics; SGB X §§ 67, 78, 80; TDDDG § 25; BetrVG § 87(1) nos. 1, 6 and
  14; HinSchG §§ 5, 12, 39; GDNG (especially § 6); MPDG and MPBetreibV; the state hospital acts; church data protection
  law (KDG, DSG-EKD); AO and HGB on retention; NIS2UmsuCG and the BSI Act as rewritten in 2025.
- **Guidance:** EDPB Guidelines 01/2021 (breach examples), 07/2020 (controller and processor), 05/2021 (Art. 3 and
  Chapter V), 01/2025 (pseudonymisation, draft) and 2/2023 (technical scope of Art. 5(3) ePrivacy Directive, version
  2.0);
  DSK *Orientierungshilfe Digitale Dienste* (version 1.2, on § 25 TDDDG); the state authorities' guidance on consent
  banners and third-party services on websites; the FTC's order against an online counselling service (*BetterHelp*,
  2023) as a cautionary case; EDPB Recommendations 01/2020 (supplementary measures); EDPB Opinion 28/2024 (AI models);
  EDPB–EDPS joint response on the US CLOUD Act (2019); WP 248 rev.01 (DPIA), WP 243 rev.01 (DPO), WP 242 rev.01
  (portability); the German DPIA must-list for the private sector (DSK, version 1.1 of 17.10.2018, entries 3, 8, 11, 15
  and 16; on every state authority's site); DSK short papers no. 5 (DPIA) and no. 18 (risk); DSK *Orientierungshilfe*
  on protecting personal data sent by e-mail (technical working group, 2020, revised 2021); DSK resolution of
  24.11.2021 on leaving out technical and organisational measures at the data subject's explicit request; DSK
  *Orientierungshilfe Videokonferenzsysteme* (2020); the state authorities' online forms for breach notification
  (Art. 33) and DPO notification (Art. 37(7)); DSK short paper no. 13 (processing on behalf, maintenance as processing;
  edition of 17.12.2018, under revision); EDPB Opinion 22/2024 (processors and the chain of sub-processors); the state
  authorities' checklists for checking a processing agreement; DSK short paper no. 19 (informing and obliging staff;
  *check* the number and edition); DSK *Orientierungshilfe Krankenhausinformationssysteme*; DSK Orientierungshilfe KI
  (06.05.2024), on technical and organisational measures for AI systems (June 2025) and on RAG (17.10.2025); the
  Hamburg authority's checklist on LLM chatbots (13.11.2023); LfDI Baden-Württemberg, 39th activity report (2023),
  pp. 26–27; EDPB Guidelines 07/2020 version 2.1; EDPB draft guidelines on anonymisation (08.07.2026) and on processing
  for scientific research (16.04.2026); the EDPB support pool's report on privacy risks of LLMs (April 2025, not an
  EDPB position); the joint notes of the German Medical Association and the KBV on secrecy and data processing in the
  practice (edition of October 2025); the German Medical Association on AI in medicine (14.01.2025, 27.05.2025); the
  KBV's *PraxisWissen KI* (05/2025, updated 11.12.2025); the BPtK's Praxis-Info no. 01 on administrative AI
  (February 2026); MDCG 2025-6 (the MDR/IVDR and the AI Act); MDCG
  2019-11 rev.1 (software qualification and classification) and MDCG 2019-16 (cybersecurity).
- **Post-quantum cryptography:** Commission Recommendation (EU) 2024/1101 (11.04.2024); the NIS Cooperation Group's
  coordinated implementation roadmap, version 1.1 (11.06.2025); the federal guideline on the move to post-quantum
  cryptography (BMDS, BMI and BSI, as of August 2026); BSI TR-02102-1, -2 (TLS) and -4 (SSH), version 2026-01, and the
  BSI notice of 01.10.2026 on Classic McEliece; NIST FIPS 203, 204 and 205 (13.08.2024) and NIST IR 8547 (27.10.2026);
  RFC 10024 and RFC 10042; TeleTrusT *Handreichung zum Stand der Technik* (06/2025); gematik gemSpec_Krypt;
  IT-Grundschutz CON.1.A19; BSIG § 30(2) no. 8.
- **Calls, voicemail and recordings:** StGB § 201; TDDDG §§ 3, 6, 11, 15; TKG § 120; the DSK resolution on recording
  telephone calls (23.03.2018); WP260 rev.01 (transparency), paras. 21 and 38; EDPB Guidelines 01/2022 (right of
  access), paras. 22 and 106; Anlage 31b BMV-Ä (video consultations, version of 19.12.2025); the psychotherapists'
  model professional code (MBO-PP, as amended 15.11.2025), §§ 8(7), 9; BVerfG 1 BvR 1611/96; BGHSt 39, 335; BAG
  5 AZR 508/96 and 1 ABR 48/84; BSI IT-Grundschutz NET.4.2 (VoIP); RFC 8827 (WebRTC security) and RFC 4568 (SDES);
  DIN EN ISO/IEC 27555:2025-09 (deletion, replacing the withdrawn DIN 66398) and the authorities' SDM module 60.
- **Security standards:** BSI TR-03108-1 (secure e-mail transport); BSI TR-03183-2 (SBOM);
  CycloneDX and SPDX (SBOM formats); OpenSSF guidance on securing package and CI supply chains; BSI IT-Grundschutz
  Kompendium; BSI C5 (cloud); ISO/IEC 27001; EU Cloud Code of Conduct; BSI TR-03161 (health applications); B3S
  Medizinische Versorgung; KBV IT security guideline for practices; DIN 66399 (destruction of data media); ISO 13485,
  IEC 62304, ISO 14971, IEC 62366-1, IEC 82304-1; OWASP Top 10, OWASP Top 10 for LLM applications, OWASP ASVS and
  MASVS; NIST SP 800-63B (digital identity).
- **Protocols:** WebAuthn Level 2/3, RFC 6238 (TOTP).

---

*This guide describes engineering practice. It is not legal advice. Have a lawyer and a data protection officer confirm
every legal statement for your facts before you rely on it.*
