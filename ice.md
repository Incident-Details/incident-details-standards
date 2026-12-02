# ICE: Incident Cause Enumeration

**Version 1.0 (draft)**

ICE is a short, stable list of the ways incidents start. It plays the role CWE plays for vulnerabilities: it names
the class of failure, so incidents can be counted and compared by cause. For example: "how many breaches this
quarter began with stolen credentials on an account without MFA?"

<!-- generated:count -->
ICE 1.0 has 23 entries in 8 groups.
<!-- /generated:count -->
The machine-readable list is `ice/ice-1.0.json`.

## ICE and ATT&CK

ICE does not replace MITRE ATT&CK. ATT&CK describes what the attacker did, step by step. ICE names **the one
condition that let the incident begin**. Each entry lists the ATT&CK techniques it usually corresponds to, and the
IRF entry vector it falls under.

## Rules

1. **Identifiers are permanent.** An entry may be deprecated, never renumbered or reused.
2. **How it began, not everything that went wrong.** An ICE cause names the condition that let the incident
   begin, not every weakness found afterwards.
3. **Stated, not inferred.** A cause is assigned only when a source states it. A record with no stated cause has
   an empty list of causes, which reads as `ICE-000`.
4. **Identifiers have a group digit.** The hundreds digit is the group: 1 identity and access, 2 vulnerabilities,
   3 people, 4 third parties, 5 configuration and exposure, 6 insiders, 7 physical. New entries take the next free
   number in their group.

## Entries

<!-- generated:entries -->
### Undetermined

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-000` | Cause not determined | The way the incident began has not been established or made public. | unknown | none |

### Identity and access

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-101` | Stolen credentials on an account without MFA | A valid username and password, obtained elsewhere, were used on an account or service that did not require a second factor. | credential-abuse | T1078 |
| `ICE-102` | Credential stuffing or password reuse | Passwords leaked from other services were replayed at scale against the victim's login. | credential-abuse | T1110.004 |
| `ICE-103` | Multi-factor authentication bypassed | A second factor was in place and was defeated: push fatigue, SIM swap, stolen session token or adversary-in-the-middle proxy. | credential-abuse | T1621, T1539, T1557 |
| `ICE-104` | Compromised key, token or secret | An API key, access token, signing key or other machine credential was stolen or leaked and then used. | credential-abuse | T1552, T1528 |
| `ICE-105` | Weak, default or guessed password | Access was gained by guessing or brute-forcing a password, or by using one left at its default. | credential-abuse | T1110, T1078.001 |

### Vulnerabilities

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-201` | Known vulnerability left unpatched | A publicly known vulnerability with an available fix was exploited on a system that had not been updated. | vulnerability-exploit | T1190, T1210 |
| `ICE-202` | Zero-day exploitation | A vulnerability was exploited before the vendor had released a fix. | zero-day | T1190, T1203 |
| `ICE-203` | Flaw in the victim's own application | A defect in software the victim built or operates (injection, broken access control, exposed object reference) was exploited. | vulnerability-exploit | T1190 |

### People

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-301` | Phishing message | An employee acted on a deceptive email or message: opened an attachment, followed a link or entered credentials. | phishing | T1566 |
| `ICE-302` | Voice or help-desk social engineering | An attacker persuaded staff by phone or chat, typically a help desk, to reset credentials or grant access. | social-engineering | T1566.004, T1656 |
| `ICE-303` | Payment or invoice fraud | Staff were deceived into sending money or changing payment details, usually through a compromised or spoofed mailbox. | social-engineering | T1534, T1656 |
| `ICE-304` | Malicious download | A user installed malware presented as legitimate software, an update or a document, including through malicious advertising. | malware | T1204, T1189 |

### Third parties

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-401` | Compromise of a supplier or service provider | The attacker reached the victim, or the victim's data, through a vendor that had access to it. | supply-chain | T1199 |
| `ICE-402` | Compromised software update or dependency | Malicious code arrived inside software, an update or a library the victim trusted. | supply-chain | T1195 |
| `ICE-403` | Compromise of a shared platform | The victim's tenant or account on a shared cloud or SaaS platform was accessed as part of a wider campaign against that platform's customers. | supply-chain | T1199, T1078.004 |

### Configuration and exposure

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-501` | Publicly exposed database or storage | A database, storage bucket or file share was reachable from the internet without authentication. | misconfiguration | T1530 |
| `ICE-502` | Exposed remote access or admin service | A remote desktop, VPN, management interface or similar service was reachable from the internet and used as the way in. | misconfiguration | T1133 |
| `ICE-503` | Accidental disclosure | Data was published, sent to the wrong recipient or otherwise released by mistake, with no attacker involved in the initial exposure. | misconfiguration | none |

### Insiders

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-601` | Malicious insider | A current or former employee or contractor deliberately caused the incident. | insider | T1078 |
| `ICE-602` | Misuse of legitimate access | Someone with authorised access used it beyond what their role permitted, without intent to harm the organisation. | insider | T1078 |

### Physical

| ID | Name | Definition | Vector | ATT&CK |
|---|---|---|---|---|
| `ICE-701` | Lost or stolen device or media | A laptop, phone, drive or paper record holding data was lost or stolen. | physical | T1052 |
| `ICE-702` | Physical intrusion or tampering | An attacker gained physical access to premises or equipment, including planted devices and card skimmers. | physical | T1200 |
<!-- /generated:entries -->
