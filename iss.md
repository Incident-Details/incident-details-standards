# ISS: Incident Severity Score

**Version 1.0 (draft)**

ISS is a 0.0 to 10.0 score of the harm a cyber incident caused. It is built on one question: **who was harmed, and
how badly?** It is published with a vector string, so anyone can recompute it from public facts.

The key words MUST, MUST NOT, SHOULD and MAY are used as described in RFC 2119.

## The idea

"How severe was it?" has no single answer, because an incident harms different parties in different ways. ISS
separates three:

| Sub-score | Who | Measured |
|---|---|---|
| **Organisation** (O) | The victim itself | Its own information (source code, contracts, internal documents: not personal data, which counts under People), its own systems and downtime, and its loss as a share of its revenue, which makes it relative to its size. The same $10 million is a footnote for a multinational and can end a firm of forty people. |
| **People** (P) | The individuals whose data or safety was affected | Absolute: how many, how sensitive the data was, what became of it, and whether anyone's physical safety was put at risk. A person is harmed the same whether the organisation holding their data was large or small. |
| **Society** (S) | Everyone else | An essential service the public depends on, other organisations hit through the victim, and the total economic loss. |

Each sub-score runs from 0 to 10, and the three combine into the ISS. An incident can ruin a small firm and matter
to nobody else (O high, P and S low). It can also barely dent a giant while exposing a hundred million people
(O low, P high). One number cannot tell these apart; three can. Every ISS is published with its three sub-scores.

ISS measures **harm done**, not the attacker's skill, the risk to others or the likelihood of a repeat.

## The vector

The vector lists the twelve metrics in a fixed order:

<!-- generated:order -->
`ISS:1.0/OC:_/OI:_/OA:_/OL:_/PN:_/PD:_/PC:_/PS:_/SE:_/SR:_/SC:_/SL:_`
<!-- /generated:order -->

For example: `ISS:1.0/OA:X/OI:L/OL:L/PN:X/PD:S/PC:T/PS:R/SE:H/SR:C/SC:X/SL:X`.

A vector is valid only if all of the following hold:

1. It starts with `ISS:1.0`.
2. It has all twelve metrics, in this order, each written `KEY:VALUE`.
3. Each value is one listed for that metric below, or `U` (unknown).

An implementation MUST reject any other vector rather than guess. `test-vectors/iss-1.0.json` lists invalid
examples.

## Metrics

Every metric value has a **weight** between 0 and 1. For most metrics the weight is a *harm fraction*: the share of
the worst harm that value represents. Three metrics are *multipliers* instead: they scale another harm and add
nothing on their own.

<!-- generated:metrics -->
#### Organisation

**OC, Confidentiality**

| Value | Meaning | Weight |
|---|---|---|
| `N` | none of the organisation's own information taken | 0 |
| `L` | internal information taken or published: internal email, documents, staff directory | 0.15 |
| `M` | confidential business information: contracts, financial or legal records, customer lists, plans, bids | 0.35 |
| `H` | its most protected information: source code, trade secrets, designs, classified information, signing keys | 0.6 |
| `U` | unknown | 0 (contributes nothing) |

**OI, Integrity**

| Value | Meaning | Weight |
|---|---|---|
| `N` | nothing altered | 0 |
| `L` | data or systems altered or encrypted, then recovered | 0.25 |
| `H` | data or systems destroyed or permanently lost | 0.6 |
| `U` | unknown | 0 (contributes nothing) |

**OA, Availability**

| Value | Meaning | Weight |
|---|---|---|
| `N` | no disruption | 0 |
| `L` | disrupted under 24 hours, or for a time not yet known | 0.15 |
| `M` | 1 to 6 days | 0.35 |
| `H` | 7 to 29 days | 0.55 |
| `X` | 30 days or more | 0.75 |
| `U` | unknown | 0 (contributes nothing) |

**OL, Loss relative to revenue**

| Value | Meaning | Weight |
|---|---|---|
| `N` | under 0.1% of annual revenue | 0 |
| `L` | 0.1% to 0.9% | 0.2 |
| `M` | 1% to 4.9% | 0.45 |
| `H` | 5% to 19.9% | 0.7 |
| `X` | 20% of annual revenue or more | 0.9 |
| `U` | unknown | 0 (contributes nothing) |

#### People

**PN, People affected**

| Value | Meaning | Weight |
|---|---|---|
| `N` | fewer than 1,000 | 0.08 |
| `L` | 1,000 to 99,999 | 0.25 |
| `M` | 100,000 to 9.9 million | 0.5 |
| `H` | 10 million to 99.9 million | 0.7 |
| `X` | 100 million or more | 0.85 |
| `U` | unknown | 0 (contributes nothing) |

**PD, Data sensitivity** (a multiplier)

| Value | Meaning | Weight |
|---|---|---|
| `N` | no personal data | 0 |
| `B` | contact details and other basic data | 0.6 |
| `C` | passwords or other credentials | 0.8 |
| `F` | financial data or government identifiers | 0.9 |
| `S` | health, biometric, children's or other specially protected data | 1 |
| `U` | unknown | 0.6 (the lowest real value) |

**PC, Data outcome** (a multiplier)

| Value | Meaning | Weight |
|---|---|---|
| `N` | data not affected | 0 |
| `E` | exposed, no evidence it was taken | 0.5 |
| `T` | taken by the attacker | 0.85 |
| `P` | published or sold | 1 |
| `U` | unknown | 0.5 (the lowest real value) |

**PS, Physical safety**

| Value | Meaning | Weight |
|---|---|---|
| `N` | no one put at risk | 0 |
| `R` | people put at risk, for example care or emergency services degraded | 0.5 |
| `I` | people injured | 0.7 |
| `D` | one or more deaths attributed | 0.95 |
| `U` | unknown | 0 (contributes nothing) |

#### Society

**SE, Essential service**

| Value | Meaning | Weight |
|---|---|---|
| `N` | no essential service affected | 0 |
| `D` | an essential service degraded | 0.3 |
| `H` | an essential service halted | 0.6 |
| `U` | unknown | 0 (contributes nothing) |

**SR, Reach** (a multiplier)

| Value | Meaning | Weight |
|---|---|---|
| `L` | local | 0.5 |
| `R` | regional | 0.75 |
| `C` | country-wide | 1 |
| `G` | several countries | 1 |
| `U` | unknown | 0.5 (the lowest real value) |

**SC, Other organisations affected**

| Value | Meaning | Weight |
|---|---|---|
| `N` | no other organisation affected | 0 |
| `L` | fewer than 10 | 0.15 |
| `M` | 10 to 99 | 0.35 |
| `H` | 100 to 999 | 0.55 |
| `X` | 1,000 or more | 0.75 |
| `U` | unknown | 0 (contributes nothing) |

**SL, Economic loss**

| Value | Meaning | Weight |
|---|---|---|
| `N` | under $1 million | 0 |
| `L` | $1 million to $9.9 million | 0.1 |
| `M` | $10 million to $99.9 million | 0.25 |
| `H` | $100 million to $999 million | 0.45 |
| `X` | $1 billion or more | 0.65 |
| `U` | unknown | 0 (contributes nothing) |
<!-- /generated:metrics -->

## How the numbers combine

Harm fractions combine the way CVSS combines confidentiality, integrity and availability:

```
combine(a, b, …) = 1 − (1 − a)(1 − b)…
```

Each further harm raises the result, with diminishing returns. The total approaches 10 but never needs capping.

Writing `w(K)` for the weight of metric K's value:

```
Organisation = combine( w(OA), w(OI), w(OL) )

data         = w(PN) × w(PD) × w(PC)              when data was touched, else 0
People       = combine( data, w(PS) )

service      = w(SE) × w(SR) × duration(OA)        0 when SE is N or U
Society      = combine( service, w(SC), w(SL) )

ISS          = 10 × combine( Organisation, People, Society )
```

Sub-scores are reported as `10 × Organisation`, `10 × People` and `10 × Society`. The ISS and each sub-score are
rounded to one decimal, half up. The ISS is computed from the unrounded sub-scores.

**Data was touched** unless PC is `N`, or PD is `N`, or PN, PD and PC are all `U`. A million medical records
published is not the same harm as a million email addresses left exposed. That is why data harm multiplies the
count by sensitivity and by what became of the data.

**Duration.** How long the service was down scales the harm to society. It is read from OA:

<!-- generated:duration -->
| OA value | Duration factor |
|---|---|
| `U` | 0.35 |
| `N` | 0 |
| `L` | 0.35 |
| `M` | 0.6 |
| `H` | 0.85 |
| `X` | 1 |
<!-- /generated:duration -->

## Unknowns

Every metric accepts `U`, unknown.

- An unknown **harm** contributes nothing (weight 0).
- An unknown **multiplier** (PD, PC, SR) takes its lowest real value.
- An unknown **count** (PN `U`) still means "some people" once data is known to have been touched. The data harm
  then uses the weight of PN `N`, the smallest count.

The score is therefore a **floor**: it rises as harms come to light. A fact that rules a harm out, for example PC
becoming `N`, can lower it.

<!-- generated:provisional -->
A score is **provisional** when fewer than 4 of the 12 metrics are known.
<!-- /generated:provisional -->
A provisional score SHOULD be shown as "at least" the number.

## Levels

| ISS | Level |
|---|---|
| 9.0 to 10.0 | critical |
| 7.0 to 8.9 | high |
| 4.0 to 6.9 | medium |
| 0.0 to 3.9 | low |

## Setting the metrics from the facts

A metric is set from what a public source states. When no source states it, it is `U`. It is never estimated.

| Metric | Rule |
|---|---|
| OA | How long the victim's main services were unavailable or degraded. When a source reports a disruption without a duration, use `L`. Zero hours is `N`. |
| OI | Whether the victim's data or systems were changed. Ransomware encryption is `L` when systems were restored and `H` when data was permanently lost. Wipers are `H`. |
| OL | The victim's total loss divided by its annual revenue around the time of the incident. The loss includes ransom paid, interruption, remediation, fines and settlements. For public bodies and non-profits, use the annual budget. If either figure is unknown, OL is `U`. |
| PN | The number of people affected. When only a record count is published, use it. A later, larger figure from the victim or a regulator replaces an earlier estimate. |
| PD | The most sensitive kind of personal data involved. |
| PC | What became of the data. *Exposed* means reachable with no evidence that anyone took it. |
| PS | Harm to physical safety. `R` needs a source saying that people were put at risk, for example that emergency care was diverted. `D` needs an attribution by an authority or a court. |
| SE | The effect on a service the public depends on: care, energy, water, transport, payments, emergency response, core government services. Being in a critical sector is not enough; the service itself must have been affected. |
| SR | How widely that service was affected. |
| SC | Other organisations affected through the victim, for example customers of a compromised supplier, members of a hacked platform, or hospitals behind a clearing house. |
| SL | The total economic loss in US dollars, across the victim and others, where reported. |

**Claimed figures.** A count given only by the attacker, for example on a leak site, MUST NOT set PN until the
incident is confirmed by the victim, a regulator or a court. It is shown, marked as claimed, and it is not added to
any total.

**Supply chains.** People counted in an origin incident are not counted again in its downstream records. The number
of downstream incidents and affected organisations sets SC on the origin record.

## Reference incidents

These vectors fix the scale. Any change to a weight must keep them in a defensible order. The figures are the
publicly reported ones, rounded.

<!-- generated:anchors -->
| Incident | Vector | ISS | Organisation | People | Society |
|---|---|---|---|---|---|
| **NotPetya at Maersk (2017)**<br>Global shipping halted for about ten days, 45,000 PCs rebuilt, about $300M lost on $31B revenue. | `ISS:1.0/OC:N/OI:H/OA:H/OL:L/PN:N/PD:N/PC:N/PS:N/SE:H/SR:G/SC:X/SL:H` | 9.9 critical | 8.6 | 0.0 | 9.3 |
| **Change Healthcare (2024)**<br>US claims processing down for a month, data on about 100M people stolen, $2.87B lost on about $400B revenue. | `ISS:1.0/OC:U/OI:L/OA:X/OL:L/PN:X/PD:S/PC:T/PS:R/SE:H/SR:C/SC:X/SL:X` | 10.0 critical | 8.5 | 8.6 | 9.7 |
| **Equifax (2017)**<br>Identity data on 147M people stolen, about $1.4B in costs on $3.4B revenue, no outage. | `ISS:1.0/OC:U/OI:N/OA:N/OL:X/PN:X/PD:F/PC:T/PS:N/SE:N/SR:U/SC:N/SL:X` | 9.9 critical | 9.0 | 6.5 | 6.5 |
| **Colonial Pipeline (2021)**<br>Fuel pipeline shut for six days across the US East Coast, $4.4M ransom, about 100 GB of corporate data and about 6,000 people's data stolen. | `ISS:1.0/OC:M/OI:L/OA:M/OL:U/PN:L/PD:F/PC:T/PS:N/SE:H/SR:R/SC:M/SL:L` | 8.9 high | 6.8 | 1.9 | 5.7 |
| **A 50-person firm hit by ransomware**<br>Encrypted and restored in five days, 3,000 clients' identity documents stolen, $400,000 lost on $5M revenue. | `ISS:1.0/OC:U/OI:L/OA:M/OL:H/PN:L/PD:F/PC:T/PS:N/SE:N/SR:U/SC:N/SL:N` | 8.8 high | 8.5 | 1.9 | 0.0 |
| **Source code and signing keys stolen from a software vendor**<br>Repositories and a code-signing key taken and published; no personal data, no outage. | `ISS:1.0/OC:H/OI:N/OA:N/OL:U/PN:N/PD:N/PC:N/PS:N/SE:N/SR:U/SC:U/SL:U` | 6.0 medium | 6.0 | 0.0 | 0.0 |
| **A credential breach of 8.6M accounts**<br>Email addresses and password hashes stolen and sold; nothing else known. | `ISS:1.0/OC:U/OI:U/OA:U/OL:U/PN:M/PD:C/PC:P/PS:U/SE:U/SR:U/SC:U/SL:U` | 4.0 medium, provisional | 0.0 | 4.0 | 0.0 |
| **A 90-minute DDoS on a national login service**<br>Government services unreachable country-wide for an hour and a half; no data involved. | `ISS:1.0/OC:N/OI:N/OA:L/OL:U/PN:N/PD:N/PC:N/PS:N/SE:H/SR:C/SC:N/SL:U` | 3.3 low | 1.5 | 0.0 | 2.1 |
| **An unverified leak-site claim**<br>A ransomware group lists a company. Nothing else is known. | `ISS:1.0/OC:U/OI:U/OA:U/OL:U/PN:U/PD:U/PC:T/PS:U/SE:U/SR:U/SC:U/SL:U` | 0.4 low, provisional | 0.0 | 0.4 | 0.0 |
<!-- /generated:anchors -->

`test-vectors/iss-1.0.json` holds these and further vectors at the edges of the formula, with the scores an
implementation must give.

## Limits

- ISS 1.0's weights were set by the authors and checked against the reference incidents. They have not yet been
  calibrated with a panel of incident responders.
- ISS is a floor built from public facts. Two incidents with the same score can differ in harm that was never
  made public.
