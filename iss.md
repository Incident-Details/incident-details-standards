# ISS: Incident Severity Score

**Version 1.0 (draft)**

ISS is a 0.0 to 10.0 score of the harm a cyber incident did: **who was harmed, how many of them, and how badly for
each one**. It is published with a vector string, so anyone can recompute it from public facts.

The key words MUST, MUST NOT, SHOULD and MAY are used as described in RFC 2119.

## 1. Principle

ISS measures harm done. It does not measure the attack's sophistication, the attacker's notoriety, the publicity,
the ransom demanded or the risk of future harm. These are shown beside the score as Supplemental metrics and never
change it.

The Base does not list technologies. Every incident, of any kind, is described by the same few questions about the
same three parties. The concrete cases (personal data, downtime, stolen keys) live in the
[rating guidance](iss-guidance.md), which can grow without changing the standard.

## 2. Metric groups and score names

The structure follows CVSS v4.

| Group | Question | Effect |
|---|---|---|
| **Base** | Who was harmed, how many, how badly? | Sets the score |
| **Assurance** | How well established is it? | Lowers it |
| **Context** | How much does it matter to me? | Adjusts it, for one reader only |
| **Supplemental** | What else should a reader know? | None |

| Score | Groups | Use |
|---|---|---|
| `ISS-B` | Base | The harm as recorded |
| `ISS-BA` | Base, Assurance | A record's headline score |
| `ISS-BC`, `ISS-BAC` | with Context | A reader's own score; never published as a record's score |

A score is cited with its name, its vector and its date, because the facts change:
`ISS-BA 7.3 · ISS:1.0/PB:M/PS:2/OB:L/OS:3/SB:H/SS:3/H:P-PRI2+O-FUN3+S-FUN3/AS:C · as of 2026-12-02`.

## 3. Base metrics

### 3.1 Parties

| Party | Who counts |
|---|---|
| **People** (P) | Individuals harmed: customers, patients, staff, citizens |
| **Organisations** (O) | The victim, and organisations harmed through it: clients of a breached supplier, hospitals behind a clearing house, members of a platform |
| **Society** (S) | A population, through a function it shares: essential services, institutions, national security, public information |

### 3.2 Breadth: how many (PB, OB, SB)

<!-- generated:breadth -->
| Value | People | Organisations | Society |
|---|---|---|---|
| `N` | none (0) | none (0) | none (0) |
| `L` | fewer than 1,000 (0.3) | 1 (0.3) | local: one municipality (0.4) |
| `M` | 1,000 to 99,999 (0.5) | 2 to 9 (0.45) | regional: one first-level region (ISO 3166-2) (0.6) |
| `H` | 100,000 to 9.9 million (0.7) | 10 to 99 (0.6) | national: several regions of one country, or a nationwide function (0.8) |
| `V` | 10 million to 99.9 million (0.85) | 100 to 999 (0.8) | several countries (0.9) |
| `X` | 100 million or more (1) | 1,000 or more (1) | global: countries on several continents (1) |
| `U` | unknown | unknown | unknown |
<!-- /generated:breadth -->

Society's breadth is read from administrative units (ISO 3166-2). One municipality is local and one first-level
region is regional. Several regions of one country, or a nationwide function, is national.

### 3.3 Severity: how badly, for each one (PS, OS, SS)

There is one scale for every party and every kind of harm. Duration and irreversibility are part of it: what cannot
be undone is `4`.

<!-- generated:severity -->
| Value | Level | Meaning | Weight |
|---|---|---|---|
| `0` | None | no harm | 0 |
| `1` | Minor | inconvenience, fully recoverable without outside help | 0.2 |
| `2` | Significant | real damage, recoverable with effort, time or outside help | 0.45 |
| `3` | Serious | lasting damage, hard to recover from | 0.7 |
| `4` | Critical | irreversible or existential: death, ruin, permanent loss of an essential function | 1 |
| `U` | Unknown | | |
<!-- /generated:severity -->

### 3.4 Harms: what kind (H)

Each party can suffer several harms. Each is written `party-KIND severity`, such as `P-PRI3`.

<!-- generated:harms -->
| Code | Kind |
|---|---|
| `LIF` | Life and health |
| `MIN` | Mental wellbeing |
| `PRI` | Privacy and confidentiality |
| `PRO` | Property and money |
| `FUN` | Ability to function |
| `SEC` | Security |
| `TRU` | Trust |
<!-- /generated:harms -->

### 3.5 Rules

1. **A party's severity is its worst harm.** Several harms of one party do not add up.
2. **Each harm is rated for the party it falls on.** A company's closure is a harm to the company (`O-FUN4`) and
   another to its staff (`P-PRO` or `P-FUN`).
3. **Established, not feared.** A harm is recorded only when a source establishes it. A feared harm is Supplemental.
4. **Never the attacker's word.** A figure or a harm that only the attacker gives MUST NOT set the Base. A count the
   attacker gave MAY be used once the incident itself is confirmed by the victim or an authority.
5. **Absolute breadth, relative severity.** Breadth counts parties in absolute numbers. Severity is how bad it was
   for each one, so a loss is judged against the size of whoever suffered it.
6. **Breadth and severity describe the same parties.** When the victim suffered badly and many others mildly, both
   pairs are rated and the one with the larger harm is kept. Only its harms are listed.

## 4. Vector

```
ISS:1.0/PB:_/PS:_/OB:_/OS:_/SB:_/SS:_[/H:…][/AS:_][/AC:_][/CN:_][/OA:_][/CO:_][/RN:_][/DP:_][/SP:_][/NT:_]
```

1. The six Base metrics are mandatory and in this order.
2. `H` lists the harms, separated by `+`. When `H` lists a harm for a party, that party's severity MUST equal its
   worst harm.
3. The optional metrics follow in the order above, each at most once. A metric left out is `X`, not defined.
4. An implementation MUST reject any other vector rather than guess.

## 5. Scoring

```
harm(party) = w(breadth) × w(severity)
ISS-B       = 10 × [ 1 − (1 − harm_P)(1 − harm_O)(1 − harm_S) ]
ISS-BA      = ISS-B × w(AS)
```

The party harms are published too, as `10 × harm(party)`.

**Unknowns.** A party with one dimension known and the other `U` takes the lowest value of the unknown one (`L` or
`1`). A party with both unknown counts for nothing, as does one whose breadth is `N` or whose severity is `0`. When
no party is known at all there is no score, because no harm is established. The score is a floor that rises as
facts come out.

**Rounding.** Each intermediate product is rounded to 5 decimals, then each score to 1 decimal, half up.

## 6. Assurance (AS)

<!-- generated:assurance -->
| Value | Meaning | Weight |
|---|---|---|
| `C` | Confirmed: by the victim, a regulator, a court or law enforcement | 1 |
| `R` | Reported: by credible press or researchers, with no statement from the victim | 0.9 |
| `D` | Disputed: denied, or contradicted by the evidence | 0.4 |
| `A` | Claimed: by the attacker only: no harm is established and there is no score | no score |
| `X` | Not defined: treated as confirmed | 1 |
<!-- /generated:assurance -->

A bare attacker's claim establishes no harm. It has no score until a source other than the attacker establishes one.

## 7. Context (the reader's view)

| Metric | Values | Effect |
|---|---|---|
| `RP`, `RO`, `RS` | `L` 0.5 · `M` 1.0 · `H` 1.5 · `X` = M | How much the people, organisations or society harmed matter to the reader. Multiplies that party's harm, capped at 1 |
| `RC` | `Y` · `X` | Attack complexity counts for the reader: ISS-BC is multiplied by `T` 1.25 · `O` 1.00 · `A` 0.85 · `U` 1.00, capped at 10 |
| `M*` | any Base value | A Base metric the reader replaces with what they know privately, such as `MPB:V` |

## 8. Supplemental (shown, never scored)

| Metric | Values |
|---|---|
| `AC` Attack complexity | `T` trivial · `O` ordinary · `A` advanced · `U` not established |
| `CN` Claimed count | the attacker's figure, in the PB bands |
| `OA` Onward access | `N` none · `L` own staff's credentials · `H` access into others' systems · `LR`, `HR` the same, revoked |
| `CO` Cost | order of magnitude in US dollars: `3` thousands … `9` billions or more |
| `RN` Ransom | `N` none demanded · `R` refused · `P` paid |
| `DP` Depth of compromise | `B` business network · `O` operational systems · `S` safety systems |
| `SP` Spread | `S` single victim · `C` part of a campaign · `O` origin of a supply-chain attack |
| `NT` Notification of the people affected | `T` timely · `L` late · `N` none |

**Attack complexity is derived from the established [ICE](ice.md) cause**, never from how the victim describes the
attack:
- **trivial:** ICE-105, ICE-501, ICE-502, ICE-503, ICE-701;
- **advanced:** ICE-103, ICE-202, ICE-402;
- **ordinary:** every other cause.

When several causes are established, the simplest sets it, because it is the one that let the incident happen.

## 9. Levels

| Level | ISS-BA | Typically means |
|---|---|---|
| None | 0.0 | No harm established |
| Low | 0.1–3.9 | Harm limited and recoverable |
| Medium | 4.0–6.9 | Real harm to many, or lasting harm to a few |
| High | 7.0–8.9 | Serious harm to millions, or to a function a population depends on |
| Critical | 9.0–10.0 | Serious harm at national or wider scale, or loss of life |

## 10. Reference incidents

<!-- generated:anchors -->
| Incident | Vector | ISS-B | ISS-BA |
|---|---|---|---|
| **Change Healthcare (2024)**<br>Health data of about 190 million people taken; thousands of providers unable to bill; US care payments disrupted. | `ISS:1.0/PB:X/PS:3/OB:X/OS:3/SB:H/SS:3/H:P-PRI3+O-FUN3+O-PRO3+S-FUN3/AS:C/AC:O/RN:P/SP:O` | 9.6 | 9.6 critical |
| **Equifax (2017)**<br>Identity data of 147 million people taken; national trust in credit reporting hit. | `ISS:1.0/PB:X/PS:3/OB:L/OS:3/SB:H/SS:2/H:P-PRI3+O-PRO2+O-TRU3+S-TRU2/AS:C/AC:O` | 8.5 | 8.5 high |
| **Colonial Pipeline (2021)**<br>Fuel supply cut across several US states for six days; about 6,000 people's data taken. | `ISS:1.0/PB:M/PS:2/OB:L/OS:3/SB:H/SS:3/H:P-PRI2+O-FUN3+S-FUN3/AS:C/AC:O/RN:P` | 7.3 | 7.3 high |
| **Microsoft signing key (2023)**<br>Email of about 25 organisations read, including US government agencies. | `ISS:1.0/PB:U/PS:U/OB:M/OS:3/SB:H/SS:3/H:O-PRI3+S-SEC3/AS:C/AC:A/OA:HR` | 7.0 | 7.0 high |
| **A 50-person firm, exposed database**<br>3,000 clients' identity documents taken from a database left open. | `ISS:1.0/PB:M/PS:2/OB:L/OS:2/SB:N/SS:0/H:P-PRI2+O-TRU2/AS:C/AC:T` | 3.3 | 3.3 low |
| **A software vendor's source code stolen**<br>Repositories taken; nothing else known. | `ISS:1.0/PB:N/PS:0/OB:L/OS:3/SB:N/SS:0/H:O-PRI3/AS:C/AC:U/OA:H` | 2.1 | 2.1 low |
| **A bare leak-site claim**<br>A group lists a company. No harm is established, so there is no score. | `ISS:1.0/PB:U/PS:U/OB:L/OS:U/SB:U/SS:U/AS:A/CN:H` | 0.6 | not scored |
<!-- /generated:anchors -->

`test-vectors/iss-1.0.json` holds these and further vectors at the edges of the formula, with the scores an
implementation must give.

## 11. Calibration, before ISS is declared stable

1. **Ordering targets:** pairs of real incidents whose order nobody disputes. The weights must respect them.
2. **Expert ranking:** practitioners rank pairs of real records. The weights are fitted to their rankings and the
   data is published.
3. **Agreement test:** two analysts rate the same records independently. The guidance is rewritten wherever they
   disagree.

## 12. Limits

- The weights are provisional: set by judgement and checked against the reference incidents.
- A record not rated by an analyst is rated by the rules of the guidance from its stored facts, which often leaves a
  party unknown.
