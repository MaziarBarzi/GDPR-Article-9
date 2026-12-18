# GDPR Article 9 in practice

A field guide for teams that design, build or run software processing **health data** in Germany and the EU.

**Read the guide: [GDPR-Article-9.md](GDPR-Article-9.md)**

## What it is

Article 9 of the GDPR puts health data in a special category. This guide turns the GDPR, the German law around it
(BDSG, § 203 StGB, the social and health codes, TDDDG, TKG and others) and the guidance of the data protection
authorities into rules an engineering team can apply. For each topic it gives:

- what the law asks;
- what follows for the design;
- the patterns that make it hold in a running system.

Its examples come from health and social care: practice systems, clinic modules, therapy documentation, patient apps,
and the scheduling, messaging, documents and billing around them. In such software the clinical notes are health data,
and so, by context, is almost everything else it holds.

## Who it is for

- **Teams designing new medical or health software.**
- **The people who run such software**: the controller (a practice owner, clinic management), the administrator, the
  operator of the servers.
- **Anyone who has to explain** to a data protection officer, a client or an auditor what the software protects, and
  what it does not.

## What is inside

| Section | Content |
|---|---|
| 0 | Purpose, a disclaimer, and **ten rules** if you read nothing else |
| 1 | The legal frame, norm by norm, each with what it means for an engineer |
| 2 | Points specific to medical software: medical-device law, record keeping, hospital IT security, websites and trackers, research |
| 3 | The core: patterns as **Rule → Why → How → Pitfalls** |
| 4 | A DPIA outline and a one-page checklist |
| 5 | Common design trade-offs: an option, its risk and a safer alternative |
| A, B | German terms you will meet, and the public sources |

The patterns in section 3 cover:
- network exposure, authentication, authorisation;
- encryption at rest and post-quantum cryptography;
- the audit log, data minimisation, the clinical record, deletion and retention;
- consents and transparency notices;
- mobile and shared devices, printing, untrusted files;
- third parties and processing agreements, with a tick list for checking one contract;
- voice calls, voicemail, transcripts and audio;
- AI and large language models;
- backups, logging, CI/CD and the software supply chain;
- operations, incident response, people and organisation.

## How to use it

- **Start with the ten rules** in section 0.5.
- **Use the checklist** in section 4.3 when you review a design or a release.
- **Read every legal statement against the current consolidated text.** Points marked *check this* are pointers, not
  settled answers.
- **Settings are left open on purpose.** Values that are settings rather than norms — time-outs, lockouts, retention
  schedules — are yours to set from your own risk assessment.

## Not legal advice

This is engineering guidance, not legal advice. It was compiled with AI assistance and has been reviewed by no lawyer
and no data protection officer. Laws, court decisions, guidance and adequacy decisions change, and some statements can
be out of date by the time you read them. Before you rely on any statement about the law, have a lawyer specialised
in medical and data-protection law and a data protection officer confirm it for your facts.

## Licence

The guide and this README are licensed under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); the
full text is in [LICENSE](LICENSE).

You may share and adapt the material for any purpose, commercial use included. You must give appropriate credit, link
to the licence, and say whether you changed it. A credit line could read:

> "GDPR Article 9 in practice", https://github.com/MaziarBarzi/GDPR-Article-9, licensed under CC BY 4.0.

The licence gives no warranty, and it does not make the guide legal advice (see above).

## Status

As of December 2026. The date at the top of the guide says when it was last revised.

The guide is written in English, with the German legal terms you will meet in practice; Appendix A explains them.
