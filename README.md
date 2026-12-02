# Incident Details standards

Open specifications for naming, scoring, classifying and exchanging records of cyber incidents.

A vulnerability has one name everywhere. An incident has a different name in every news article, tracker and
report. There is no agreed measure of how bad it was and no shared vocabulary for how it began. That makes
incidents hard to count, compare or cross-reference. These specifications define the naming, scoring and
classification. Everything else is left to standards that already work.

| Standard | What it defines | Vulnerability equivalent | Specification |
|---|---|---|---|
| **INC ID** | A permanent identifier for each incident, such as `INC-2026-00042` | CVE ID | [inc-id.md](inc-id.md) |
| **ACT ID · ORG ID** | Permanent identifiers for the parties: `ACT` for adversaries, `ORG` for organisations | MITRE group ID · LEI, CPE vendor | [inc-id.md#act-and-org](inc-id.md#act-and-org-identifiers-for-the-parties) |
| **ISS** | Incident Severity Score: a 0 to 10 score of the harm done, with a vector string | CVSS | [iss.md](iss.md) |
| **ICE** | Incident Cause Enumeration: the ways incidents start | CWE | [ice.md](ice.md) |
| **IRF** | Incident Record Format: the JSON shape of a record | CVE JSON record | [irf.md](irf.md) |

Each standard can be used without the others. You can cite an INC ID in a report, score an incident with ISS in a
spreadsheet, or tag your own cases with ICE causes.

## Status

**Draft, version 1.0.** The specifications are being worked out against real records. Until a standard is declared
stable, version 1.0 is corrected in place and its version number does not change. The history of this repository
records every change. Once a standard is declared stable, any change that alters a result gets a new version, and
older versions stay valid.

## What is reused, not reinvented

- **CVE** identifies the vulnerabilities exploited in an incident.
- **MITRE ATT&CK** describes attacker techniques. Each ICE entry lists the techniques it usually corresponds to.
- **VERIS** categories are included in every IRF record, so existing tools can read them.
- **STIX 2.1** is offered as an export of every record.
- **ISO 3166-1 alpha-2** codes name the countries affected.
- **NAICS 2022**, at its 20-sector level, classifies the victim's industry.
- **TLP** marks every record. Everything published under these standards is `TLP:CLEAR`.

## Design rules

1. **Computable from public facts.** Nothing depends on private judgement or inside knowledge.
2. **Unknown is a value.** A missing fact is recorded as unknown, never guessed.
3. **Claims are not confirmations.** Every record states whether the incident is confirmed, reported, claimed or
   disputed. A figure given only by the attacker is shown as a claim and does not enter the score.
4. **Permanent.** Identifiers are never changed or reused.
5. **Free.** Anyone may implement the standards, with or without Incident Details.

## Files

| Path | Content |
|---|---|
| `inc-id.md`, `iss.md`, `ice.md`, `irf.md` | The specifications |
| `iss-guidance.md` | How to rate an incident with ISS: the rubric and the settled cases |
| `schema/irf-1.0.json` | The IRF JSON Schema (normative) |
| `ice/ice-1.0.json` | The ICE entries, machine-readable |
| `test-vectors/iss-1.0.json` | ISS vectors with the scores an implementation must give |

The tables of numbers in `iss.md` and `ice.md`, and the three JSON files, are generated from the reference
implementation used by [incidentdetails.com](https://www.incidentdetails.com). They are never typed by hand.

## Proposing a change

Open an issue that describes the problem with a real incident. Name the record, the sources, the result the
standard gives and the result you expect. Changes are made by pull request. The commit message says why.

## Licence

The specifications, schema, ICE list and test vectors are dedicated to the public domain under
[CC0 1.0](LICENSE). Anyone may implement them, in commercial work too, without asking. The records published by
Incident Details are a separate matter: they are licensed CC BY 4.0.
