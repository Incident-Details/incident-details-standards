# INC ID: incident identifiers

**Version 1.0 (draft)**

INC ID is a permanent, citable identifier for each cyber incident, written `INC-YYYY-NNNNN`. It does for incidents
what the CVE ID does for vulnerabilities.

The key words MUST, MUST NOT, SHOULD and MAY are used as described in RFC 2119.

## Format

```
INC-YYYY-NNNNN
```

- `INC` is a fixed prefix.
- `YYYY` is the year the incident became public. If that is unknown, it is the year the incident occurred.
- `NNNNN` is a sequence number within that year. It has at least five digits and is padded with zeros.

Identifiers are written in upper case. They are matched without regard to case, so `inc-2026-00042` in a URL
refers to `INC-2026-00042`. The pattern is:

```
^INC-\d{4}-\d{5,}$
```

## What counts as one incident

One identifier covers **one victim organisation affected by one intrusion or event**.

- When a single campaign hits many organisations, each victim gets its own identifier. The records are linked
  through the shared campaign or event.
- When one organisation is breached twice in unrelated events, each event gets its own identifier.
- When one event names several organisations as a single victim ("a bank, a card network and their processor"),
  each organisation gets its own identifier. The provider through which they were reached is recorded as a third
  party.
- A victim MUST be an organisation. A credential compilation, a scraped data set or a collection of stealer logs
  is not an incident at an organisation and gets no identifier.

## Rules

1. **Permanent.** Once assigned, an identifier always refers to the same incident.
2. **Never reused.** A withdrawn record keeps its identifier, for example because it duplicated another. When two
   records turn out to describe the same incident, one is kept. The other is withdrawn and points to the one that
   was kept.
3. **Not a ranking.** The number means only the order of assignment. Gaps are normal.
4. **The year does not change.** If the disclosure date is later corrected to another year, the identifier is
   kept.
5. **Claims get identifiers too.** An unverified claim, such as a post on a ransomware leak site, gets an
   identifier with the confidence `claimed`. Its later confirmation or denial is recorded against the same ID.

## Citing an incident

Give the identifier and, where the medium allows, the link:

```
INC-2026-00042 (https://www.incidentdetails.com/en/incident/inc-2026-00042)
```

## Crosswalk

Each record lists the same incident's identifier in other trackers and registers, where one exists. These include
breach-notification registers, leak-site trackers and regulatory filings. The crosswalk is part of the open data, so
other datasets can be joined on INC IDs.

## Incidents that spread through a supplier

One identifier still means one victim and one event. When harm spreads, the records are linked:

| Situation | How it is recorded |
|---|---|
| A supplier is breached and its clients' data is taken | One incident at the supplier, the *origin*. One incident per client, marked *downstream of* the origin, with the supplier as third party and cause `ICE-401`. |
| A supplier goes down and its clients cannot operate | One incident at the supplier, listing the organisations *affected through* it. A client gets its own record only if a source documents its own harm. |
| One product is exploited at many customers | No origin incident, because the vendor was not breached. Each victim's record names the exploited product and CVE, and a shared campaign ties them together. |
| Customer accounts on a shared platform are compromised | As above, with the platform as third party and cause `ICE-403`. |

An origin record is created only when a source says the provider itself was breached. Totals never count the same
people twice. People counted in an origin incident are not added again from its downstream records.

## ACT and ORG: identifiers for the parties

```
ACT-NNNNN   an adversary: a threat group, a handle, a named attacker
ORG-NNNNN   an organisation: a victim, a supplier, a parent company
```

Patterns: `^ACT-\d{5,}$` and `^ORG-\d{5,}$`.

The two families are kept apart on purpose. An organisation that was breached is not an "actor", and giving it the
attackers' prefix would read as an accusation. Every name a party is known by resolves to its one identifier.
*APT28*, *Fancy Bear* and *Forest Blizzard* are one ACT record.

### Roles belong to the incident, not the party

What a party did is recorded on its link to each incident. The roles are victim, attacker, third party, affected
through the victim, named individual, responder and authority. The same ORG can be the victim in one record and the
compromised supplier in another.

### Attribution has a basis

An attacker link states who says so:

- claimed by the group itself;
- stated by the victim;
- attributed by a government;
- established in court;
- attributed by a security firm;
- reported by the press.

The link also states its certainty: `stated`, `suspected` or `alleged`. A name on a leak site is a claim and is
labelled as one. No ACT record is created for an attacker who is not identified.

### Parties are related

Relations are recorded once and shown on both sides: *subsidiary of*, *member of*, *affiliate of*, *successor of*,
*supplier of*, *product of*, *overlaps with*.

- **Separate legal entities are separate organisations.** A subsidiary is related to its parent, not merged into
  it. Sister companies are related through their common parent. An employee benefit plan is its own legal entity.
- **One legal entity under two names is one record.** A brand, platform, registry or card belongs to the body that
  runs it.
- **Different bodies stay apart.** For example, a national police force, a gendarmerie and a data-protection
  authority are three organisations.
- **Overlaps are not merges.** Security vendors' clusters often overlap without being identical. Records that share
  names are related as *overlaps with* and merged only on evidence.
- **Both at once.** An entity that is both an organisation and an adversary, such as a spyware vendor that was
  itself breached, has an ORG record and an ACT record, related to each other.

### Cross-references

- ACT records carry the MITRE ATT&CK group ID (such as `G0007`) where one exists.
- ORG records carry legal-entity identifiers (LEI, national registry numbers) and the registered legal name once
  matched. Where the organisation makes software, they also carry the vendor name used in CVE data.

### Rules

1. Identifiers are permanent and never reused. The number means nothing.
2. **Merges.** When new information shows two records are the same party, one is folded into the other. Its
   incidents, names and relations move, and its identifier forwards to the survivor for ever. Nothing cited breaks.
3. **Splits.** When one record turns out to cover two parties, a new record gets a new identifier and takes the
   incidents and names that belong to it. The two stay related as *overlaps with*.
4. **A handle is not a person.** An individual operating under a handle is recorded under the handle.
5. **Real names only on a conviction.** An indictment or a sanction is an accusation, and a claim is a boast.
   Neither names a person. Until a court has convicted someone, the record carries the group or the handle.
