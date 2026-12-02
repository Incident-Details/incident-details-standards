# IRF: Incident Record Format

**Version 1.0 (draft)**

IRF is the JSON shape of one incident record. The normative definition is the JSON Schema in
[`schema/irf-1.0.json`](schema/irf-1.0.json). Every record served by `https://www.incidentdetails.com/api/v1/incidents/{id}`
validates against it.

## Fields

| Field | Content |
|---|---|
| `irf` | Format version, currently `"1.0"`. |
| `marking` | The Traffic Light Protocol marking. Always `"TLP:CLEAR"`: the record may be shared without restriction. |
| `id` | The [INC ID](inc-id.md). |
| `url` | The record's page. |
| `state` | `"published"` or `"withdrawn"`. A withdrawn record keeps its identifier. |
| `lang`, `title`, `summary` | The language of the text, and the text. |
| `dates` | `disclosed` (required), `occurred`, `confirmed`, `published`, `updated`. Calendar dates are `YYYY-MM-DD`; `published` and `updated` are timestamps. |
| `claim` | For a record that started as an attacker's claim: `claimedOn`, `victimResponse`, `responseOn`, `responseSource`, `checkedOn`, `checkMethod`. Otherwise `null`. |
| `classification` | `vector` (how they got in), `impact` (what happened), `motive` (why), `causes` ([ICE](ice.md) identifiers), `confidence`, `actorType`, `responseStatus`. |
| `severity` | The [ISS](iss.md): `system`, `version`, `score`, `level`, `provisional`, `subscores` (organisation, people, society), `metricsKnown` and the `vector`. |
| `harm` | What happened, one field per kind of harm: `data`, `sensitivity`, `integrity`, `disrupted`, `safety`, `service`, `reach`, `downstreamOrgs`. These are the facts the ISS vector is set from. |
| `victim` | `id` (ORG ID), `name`, `kind`, `slug`, `sectors`, `naics` (the same sectors as NAICS 2022 codes), `countries` (ISO 3166-1 alpha-2), `annualRevenueUsd`, `employees`. Optional: `sameEvent` (other records of the same event), `eventFigures`, `stateAttributions`. |
| `actors`, `individuals`, `malware`, `products`, `campaigns`, `thirdParties` | Linked parties and things. Each has a `name` and a stable `slug`, and may have an `id` (ACT or ORG ID), `aliases`, `externalIds` and `attribution` (`basis`, `certainty`, `source`). |
| `supplyChain` | `role` (`"origin"`, `"second-order"` or `null`), `origins` (the incidents this one is downstream of), `downstream` (the first 200 incidents downstream of this one), `downstreamTotal`, and `affected` (organisations affected through the victim that have no record of their own). |
| `impact` | `recordsAffected`, `peopleAffected`, `countBasis`, `lossUsd`, `ransomDemandedUsd`, `ransomPaidUsd`, `downtimeHours`. `null` means unknown. |
| `vulnerabilities` | CVE identifiers exploited in the incident. |
| `techniques` | MITRE ATT&CK technique identifiers. |
| `indicators` | Indicators of compromise: type, value, and an optional note and source. |
| `timeline` | Dated events. Dates may be partial (`YYYY` or `YYYY-MM`). |
| `references` | Source URLs. At least one is required. |
| `crosswalk` | The same incident's identifier in other databases, keyed by database name. |
| `veris` | The classification projected onto VERIS action, attribute and actor categories. |
| `license` | The licence of the record's data: `"CC-BY-4.0"`. |

## Confidence

| Value | Meaning |
|---|---|
| `confirmed` | The record's sources cite a statement by the victim, a regulator's filing, a court or a law-enforcement body. |
| `reported` | Credible press or researcher reporting, with no statement from the victim. |
| `claimed` | Claimed by the attacker only, for example on a leak site. Not verified. |
| `disputed` | Denied by the victim, or contested by the evidence. |

A record that starts as `claimed` and is later acknowledged moves to `confirmed`, and `dates.confirmed` records when.
The difference between `dates.disclosed` and `dates.confirmed` is the time the victim took to acknowledge the
incident.

## Counts

`countBasis` says who gives `recordsAffected` and `peopleAffected`:

- `"stated"`: the victim, a regulator, a court or credible reporting.
- `"claimed"`: the attacker alone. A claimed count is shown and never added to a total. It enters the ISS only once
  the incident is confirmed.

## Compatibility

- New optional fields may be added within version 1.x. Consumers SHOULD ignore fields they do not know.
- Removing a field or changing its meaning requires a new major version, served alongside the old one.
- An unknown fact is `null` or the value `"unknown"`. It is never left out silently and never guessed.
