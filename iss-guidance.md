# ISS rating guidance

**Version 1.0 (draft), non-normative.** How to rate one incident from its sources. The normative definition is
[iss.md](iss.md); this document turns concrete facts into harms and severities, and grows with new kinds of
incident without changing the standard.

You rate the **harm the incident did**, from what the sources establish. Rate what you can point to in a source;
never estimate.

ISS asks, for each of three parties: **how many** were harmed (breadth) and **how badly for each one** (severity),
and records **each harm** with its kind.

## Writing it down

The six Base metrics in order, then `/H:` and the harms joined by `+`, for example
`PB:M/PS:2/OB:L/OS:3/SB:N/SS:0/H:P-PRI2+O-FUN3`. Each party's severity equals its worst harm.

## Parties

- **P People**: individuals: customers, patients, staff, citizens.
- **O Organisations**: the victim, and organisations harmed *through* it (clients of a breached supplier, hospitals
  behind a clearing house, tenants of a hacked platform).
- **S Society**: a population, through a function it shares: an essential service, institutions, national
  security, public information.

## Breadth

| | PB people | OB organisations | SB society |
|---|---|---|---|
| N | none harmed | none | no shared function affected |
| L | fewer than 1,000 | 1 | local: one municipality |
| M | 1,000–99,999 | 2–9 | regional: one first-level region (a US state, a French région, a German Land, a province) |
| H | 100,000–9,999,999 | 10–99 | national: several regions of one country, or a nationwide function |
| V | 10,000,000–99,999,999 | 100–999 | several countries |
| X | 100,000,000 or more | 1,000 or more | global: countries on several continents |
| U | harmed, number unknown — or nothing known | unknown | unknown |

- People: use the number of **people**; when only records are given, use records. Never use a count that only the
  attacker gives unless the incident is confirmed by the victim or an authority.
- Organisations: the victim counts as 1. Add the organisations harmed through it when a source states or names them.
- For every party, breadth and severity describe **the same** people, organisations or population: see settled
  case 1 (weights: people breadth L .30 M .50 H .70 V .85 X 1; organisations L .30 M .45 H .60 V .80 X 1;
  society L .40 M .60 H .80 V .90 X 1; severity 1 .20 2 .45 3 .70 4 1).
- Society: only when a shared function was actually affected (see S harms). Being in a critical sector is not enough.

## Severity: one scale for every party and every harm

| | Level | For the party harmed |
|---|---|---|
| 0 | None | no harm |
| 1 | Minor | inconvenience; fully recoverable without outside help |
| 2 | Significant | real damage; recoverable with effort, time or outside help |
| 3 | Serious | lasting damage, hard to recover from |
| 4 | Critical | irreversible or existential: death, ruin, permanent loss of an essential function |
| U | Unknown | |

Duration and irreversibility are part of severity: what cannot be undone is 4.

## Harms: `party-KIND severity`, e.g. `P-PRI3`

| Kind | Meaning |
|---|---|
| LIF | life and health |
| MIN | mental wellbeing (distress, sextortion, harassment, intimidation) |
| PRI | privacy and confidentiality (personal data; an organisation's secrets; state secrets) |
| PRO | property and money |
| FUN | ability to function (access to care, money, documents; an organisation's operations; an essential service) |
| SEC | security (control of systems lost; national security, sovereignty) |
| TRU | trust (an organisation's reputation; trust in institutions, elections, public information) |

### People

- **P-PRI** personal data:
  - exposed (reachable, no evidence taken): basic contact data 1 · credentials 1 · payment cards or bank details 2 · government identifiers (SSN, passport, national ID), health, biometric, children's data 2
  - taken, or accessed by an attacker: basic 1 · credentials 2 · cards or bank details 2 · government identifiers, health, biometric, children's, criminal-record or sexual data 3
  - published or sold: basic 2 · credentials 2 · cards or bank 3 · government identifiers, health, biometric, children's 3
  - data that puts people in danger (abuse victims' locations, dissidents, informants, intelligence staff) 4
  - kind of data not stated: 1
- **P-PRO** money stolen from individuals: 2; life-changing sums 3.
- **P-FUN** people deprived of care, money, documents or a public service: hours 1 · days 2 · weeks 3.
- **P-LIF** put at risk (care delayed or diverted) 2 · injured 3 · deaths attributed 4.
- **P-MIN** sextortion, harassment, threats against the individuals 2–3.

### Organisations

- **O-FUN** operations disrupted: under a day, or disrupted for an unknown time 1 · 1–6 days 2 · a week or more,
  or systems rebuilt / data destroyed 3 · closed down for good 4.
- **O-PRI** its own information taken or published: internal documents or email 1 · confidential business
  information (contracts, financial or legal records, customer lists) 2 · source code, trade secrets, designs,
  classified information, signing keys 3.
- **O-PRO** money, judged against the organisation's size: under 1% of revenue 1 · 1–5% 2 · 5–20% 3 · its survival
  threatened, bankruptcy 4. Revenue unknown: judge from what the record says of its size; leave it out if you cannot.
  A ransom paid counts.
- **O-TRU** reputation damage the record establishes (customers lost, executives resigned, contracts cancelled) 2–3.
- **O-SEC** control of its systems, domain, keys or accounts lost to the attacker for a time 2; lasting 3.
- A breach the record establishes but whose harm to the victim it does not describe: `OB:L/OS:U` (no O harm listed).

### Society

- **S-FUN** an essential service the public depends on — health care, energy, water, transport, payments and
  banking, emergency services, telecommunications, core government services — degraded 2 · halted for days 3 ·
  halted for weeks or lost for good 4. A hospital's, utility's, transit agency's or city's own downtime **is** such a
  service when it stopped serving the public. Breadth = the area it serves (a hospital: local, unless the record
  says more).
- **S-LIF** deaths or a public-health risk attributed to the incident 3–4.
- **S-SEC** state or military secrets, espionage against a government, critical-infrastructure control 3; at a
  scale threatening national security 4.
- **S-TRU** trust in elections, institutions or public information damaged 2–3.

## Rules

1. Only what the sources establish. An attacker's claim (a leak-site post, a claimed count) establishes nothing.
2. Each harm is rated for the party it falls on. A company's closure: `O-FUN4` for the company, and the staff who
   lost their jobs `P-PRO` / `P-FUN` if the record says so.
3. Unknown is a value. A party with nothing known: breadth `U`, severity `U`. A party established as not harmed:
   `N` / `0`. Do not guess.
4. Prefer the lower level when two are plausible.
5. Note the facts used beside each rating ("health data of 5.6M patients taken; hospitals on diversion for weeks").

## Settled cases

These answer the questions raters met most often. They apply to every party.

1. **The larger pair, for every party.** Breadth and severity describe the same people, organisations or
   population. When a few suffered badly and many mildly, rate both pairs and keep the one with the larger product:
   57 million users with basic data taken (V × 1: 0.17) and 600,000 drivers whose licence numbers were taken
   (H × 3: 0.49) give `PB:H/PS:3`. List only the harms of the pair kept.
2. **Organisations reached through a supplier.** A client whose customers' data was taken through its supplier
   suffers a harm of its own: notifications to make, customers' trust. Rate it `O-TRU1`, or `O-TRU2` when a source
   states contracts lost, regulators involved or a clear public cost to the client. Rate `O-PRI` only for the
   client's own business information (contracts, pricing, its own customer list as a business asset). Do not copy
   the people's privacy harm onto the organisations.
3. **Loss of control (`O-SEC`)** means the attacker held administrative control: domain or directory
   administration, signing keys, the systems as a whole, a defaced public site. One employee's mailbox or account
   taken is not loss of control: it is the way in. Temporary 2, lasting 3.
4. **Sale listings.** A data set offered for sale is established when someone other than the seller examined it
   (the victim, a regulator, a journalist, a researcher, Have I Been Pwned). Otherwise it is a claim, and
   establishes nothing.
5. **Counts.** Use the count the victim, an authority or a credible examiner gives. On a confirmed incident, an
   attacker's count the victim has not confirmed stays out (`PB:U`). A range: its lower bound. "Up to N" from the
   victim: N.
6. **Kinds of personal data not in the table:**
   - welfare, income or debt situation, insurance claims: like financial data (taken 2, published 3);
   - union membership, political opinion, religion, sexual life, criminal records: like health data (taken 3);
   - data that only reveals someone is a patient of an ordinary practice: 2; clinical or specialist data: 3;
   - membership of an adult or dating site: like sexual data (taken 3).
7. **Children's data** only when the source says the people are minors, or the organisation serves only minors
   (schools, youth clubs). Members of a federation or students of a university are not, by that alone.
8. **Money without revenue.** When revenue is unknown, rate `O-PRO` only from what a source says of its weight:
   a loss covered from reserves 2, a loss the organisation needed outside help to survive 3, insolvency 4.
   Otherwise leave it out.
9. **Products exploited at many victims** with no single victim named: organisations' breadth from the stated
   count of victims, severity from what was done to them; `OB:U` when no count is given.

## Examples

- Change Healthcare 2024 (health data of ~190M taken; thousands of providers could not bill for weeks; national
  care payments disrupted): `PB:X/PS:3/OB:X/OS:3/SB:H/SS:3/H:P-PRI3+O-FUN3+O-PRO3+S-FUN3`
- Colonial Pipeline 2021 (fuel supply cut across several US states for six days; ~6,000 people's data taken):
  `PB:M/PS:2/OB:L/OS:3/SB:H/SS:3/H:P-PRI2+O-FUN3+S-FUN3`
- A firm's exposed database with 3,000 clients' ID documents taken: `PB:M/PS:3/OB:L/OS:U/SB:N/SS:0/H:P-PRI3`
- A company down for two days by ransomware, nothing else known: `PB:U/PS:U/OB:L/OS:2/SB:U/SS:U/H:O-FUN2`
- A breach notice with no count and no kind of data: `PB:U/PS:1/OB:L/OS:U/SB:U/SS:U/H:P-PRI1`
