STRIDE cheat sheet


| Element Type | S | T | R | I | D | E |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **External entity** | ✓ | | ✓ | | | |
| **Process** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Data flow** | | ✓ | | ✓ | ✓ | |
| **Data store** | | ✓ | ? | ✓ | ✓ | |

| # | Element | Interaction | S | T | R | I | D | E |
|---|---|---|---|---|---|---|---|---|
| 1 | Process | Outbound data flow to a data store | ✓ | | | ✓ | | |
| 2 | Process | Sends output to another process | ✓ | | ✓ | ✓ | ✓ | ✓ |
| 3 | Process | Sends output to an external interactor (code) | ✓ | | ✓ | ✓ | ✓ | |
| 4 | Process | Sends output to an external interactor (human) | | | ✓ | | | |
| 5 | Process | Inbound data flow from a data store | ✓ | ✓ | | | ✓ | ✓ |
| 6 | Process | Inbound data flow from a process | ✓ | | ✓ | | ✓ | ✓ |
| 7 | Process | Inbound data flow from an external interactor | ✓ | | | | ✓ | ✓ |
| 8 | Data flow | Crosses a machine boundary | | ✓ | | ✓ | ✓ | |
| 9 | Data store | Process has outbound data flow to the data store | | ✓ | ✓ | ✓ | ✓ | |
| 10 | Data store | Process has inbound data flow from the data store | | | ✓ | ✓ | ✓ | |
| 11 | External interactor | Passes input to a process | ✓ | | ✓ | ✓ | | |
| 12 | External interactor | Gets input from a process | ✓ | | | | | |

Attacker positions: a reusable catalog for threat modeling any system

HOW TO USE THIS

A position is where the attacker stands plus the access they already hold. Never think "a hacker". Pick a position, then ask what that position lets them do to the flow or element in front of you.

For every position, ask four questions:
1. Where are they? (outside, on the network, inside the app, inside the company, physically near)
2. What do they already hold? (nothing, a valid account, a stolen key, admin rights, code running in the system)
3. What can they do from there that the system does not intend?
4. Why would they bother? (money, data, disruption, access, harassment, coercion)

----------------------------------------

PART 1: UNIVERSAL POSITIONS (apply to any system)

A. Outside, no access

| ID | Position | Holds | Can do | Usually cannot | STRIDE usually in play |
|---|---|---|---|---|---|
| P1 | Anonymous internet attacker | Nothing; can reach public endpoints | Probe, guess, flood, send crafted input | See others' traffic; reach internal services | S, D, E |
| P2 | Automated bot or scanner | Scripts at scale, leaked credential lists | Credential stuffing, scraping, scanning for known flaws | Do targeted multi-step work | S, I, D |
| P3 | Targeted external attacker (organized crime, state-level) | Time, budget, custom tooling | Chain steps, phish, exploit, persist | Nothing assumed; treat as capable | All |
| P4 | Social engineer or phisher | Contact with people, not systems | Trick users, support staff or admins into revealing secrets or acting | Bypass technical controls directly | S, I |

B. Network position

| ID | Position | Holds | Can do | Usually cannot | STRIDE |
|---|---|---|---|---|---|
| P5 | Passive observer | Sees traffic on a path | Read unprotected data; collect metadata (who, when, how much) | Alter traffic; read properly encrypted content | I |
| P6 | Active on-path attacker (man in the middle) | Can read, drop, change and replay traffic | Tamper, replay, downgrade protection | Break correct cryptography | T, I, S |
| P7 | Service impersonator | Control of DNS, routing, a rogue access point or a lookalike domain | Present a fake server, redirect users | Pass a correct certificate or identity check | S, I |
| P8 | Adjacent network neighbor | Same LAN, Wi-Fi, subnet or VPC | Scan neighbors, intercept local traffic, move sideways | Reach isolated segments | S, T, I, D |

C. Legitimate access

| ID | Position | Holds | Can do | Usually cannot | STRIDE |
|---|---|---|---|---|---|
| P9 | Malicious regular user | A valid account | Abuse features, edit their own requests, probe authorization (for example, change an ID to see someone else's record) | See others' data unless a flaw exists | T, R, I, E |
| P10 | Malicious tenant (multi-tenant systems) | An account in a different tenant | Try cross-tenant access, exhaust shared resources | Reach another tenant's data by design | I, D, E |
| P11 | Malicious or coerced administrator | Elevated privileges | Change configuration, read data, delete or edit logs | Nothing technical; relies on controls and oversight | All, especially R |
| P12 | Account taker-over | Stolen password, token, session or API key | Act exactly as the victim | Do more than the victim could, unless a flaw exists | S, I, E |
| P13 | Third party or API client | Partner or integration credentials | Overuse the API, abuse granted scopes, relay data onward | Exceed the granted scope, unless a flaw exists | S, I, D |

D. Inside the organization

| ID | Position | Holds | Can do | STRIDE |
|---|---|---|---|---|
| P14 | Malicious insider (employee, contractor) | Access to code, infrastructure or data | Exfiltrate, plant a backdoor, sabotage, bypass review | All |
| P15 | Compromised internal host (assume breach) | A foothold inside the network | Move laterally, steal credentials, pivot to data stores | S, T, I, E |
| P16 | Mistaken insider (a hazard, not an attacker) | Access plus an error | Misconfigure, leak, delete by accident | I, D |

E. Supply chain

| ID | Position | Holds | Can do | STRIDE |
|---|---|---|---|---|
| P17 | Malicious or compromised dependency | Code that runs inside your application | Run with your app's privileges, steal secrets | T, I, E |
| P18 | Build or CI/CD attacker | Access to the pipeline | Ship altered builds, steal deployment secrets | T, E |
| P19 | Vendor or hosting provider (compromised or malicious insider) | The infrastructure beneath you | Read or alter data at rest, see metadata | I, T, D |
| P20 | Hardware or firmware supply chain | Components below the OS | Implants that survive reinstalls | All (usually declared out of scope: say so) |

F. Physical

| ID | Position | Holds | Can do | STRIDE |
|---|---|---|---|---|
| P21 | Holder of a lost or stolen device | The device | Extract stored data and keys, reuse sessions | I, S |
| P22 | Physical access to a facility or server | Hands on hardware | Plug in devices, copy disks, reboot into other media | I, T, D |
| P23 | Tampering while unattended ("evil maid") | Brief access to a device | Install malware, alter boot or firmware | T, E |

G. Data and content

| ID | Position | Holds | Can do | STRIDE |
|---|---|---|---|---|
| P24 | Controller of input content | Files, messages, uploads, emails or pages the system processes | Malicious payloads, parser bugs, injection, hidden instructions | T, E, D |
| P25 | Controller of an external resource the system fetches | URLs, webhooks, feeds or remote servers the system contacts | Make the system fetch internal resources (server-side request forgery), return poisoned data | I, T, E |

H. Abuse and coercion

| ID | Position | Holds | Can do | STRIDE |
|---|---|---|---|---|
| P26 | Feature abuser | Normal access | Spam, fraud, harassment, scraping or stalking using intended features | D, R, I |
| P27 | Coercer of the operator | Legal or physical pressure | Force data handover or a backdoor | I |

----------------------------------------

PART 2: DOMAIN ADD-ONS

Cloud

| Position | Holds | Can do |
|---|---|---|
| Leaked cloud credential | An access key found in a repo, log or laptop | Act as that identity across the account |
| Compromised workload or container | Code execution inside one service | Reach the metadata service, pivot using the workload's role |
| Public-exposure finder | Internet scanner | Find open storage, databases, dashboards and admin consoles |
| Cross-account or cross-tenant attacker | A separate cloud account | Exploit overly broad trust policies |
| Cloud control-plane attacker | A compromised admin console or automation token | Create resources, change policies, disable logging |
| Cloud provider insider | Provider-side access | See what is not client-side encrypted |

AI and LLM systems

| Position | Holds | Can do |
|---|---|---|
| Direct prompt injector | A chat or API input | Override instructions, extract the system prompt, trigger unintended tool use |
| Indirect prompt injector | Control of content the model reads (web pages, documents, emails, tickets) | Plant hidden instructions the model obeys |
| Training or fine-tuning data poisoner | Influence over training data | Plant backdoors or biases |
| Model supply chain attacker | Malicious weights, plug-ins or serialized files | Run code when the model loads |
| Model extractor | API query access | Copy behavior or steal the model |
| Privacy attacker | Query access | Infer training data or membership |
| Adversarial-input attacker | Control of an input | Cause evasion or misclassification |
| Retrieval store poisoner | Write access to a document index | Steer answers, inject instructions |
| Excessive-agency abuser | Any input reaching a tool-using agent | Make the agent take harmful actions |
| Cost abuser | API access | Run up compute spend or exhaust quotas |

Mobile

| Position | Holds | Can do |
|---|---|---|
| Malicious app on the same device | Another installed app | Attempt to read shared data, overlay or intercept |
| Rooted or jailbroken device user | Full control of their device | Inspect memory, bypass client-side checks |
| Reverse engineer | The app binary | Extract secrets, find hidden endpoints, patch checks |

IoT and embedded

| Position | Holds | Can do |
|---|---|---|
| Debug-port or firmware attacker | Physical access | Dump firmware and extract keys |
| Radio-proximity attacker | Nearby (Bluetooth, Wi-Fi, others) | Eavesdrop, replay, jam |

Web and browser

| Position | Holds | Can do |
|---|---|---|
| Malicious website targeting a logged-in user | A page the victim visits | Cross-site request forgery, clickjacking |
| Malicious third-party script | Code on your page | Read page data, hijack sessions |

Messaging and social apps (useful for the Matrix model)

| Position | Holds | Can do |
|---|---|---|
| Malicious room or group member | Valid membership | Spam, harvest data, abuse invites, impersonate in a group |
| Malicious or compromised homeserver admin | Control of a server | Read metadata, withhold or reorder messages, abuse key handling |
| Remote federated server | Peer-server status | Send forged or malicious events, flood |
| Bridge or bot operator | Integration access | See bridged plaintext, impersonate |
| Stalker or harasser | Knowledge of a target | Use search, invites and contact features to locate or contact someone |
| Metadata observer | Network or server vantage point | Learn who talks to whom, when and how often, even with E2EE |
| Compromised participant device | A victim's endpoint | Read decrypted messages and keys |

----------------------------------------

PART 3: CHOOSING POSITIONS FOR A FLOW

Do not use all positions on every flow. Use the flow type to shortlist.

| Flow type | Shortlist |
|---|---|
| Internet-facing request (crosses TB1) | P1, P2, P3, P4, P5, P6, P7, P9, P12, P24, P26 |
| Response to a user's client | P5, P6, P7, P12, P24 |
| Service to service inside your network | P8, P14, P15, P17, P6 (if a shared network) |
| Application to database | P11, P14, P15, P19, P24 (injection via the app) |
| Stored data (data store at rest) | P11, P14, P19, P21, P22, P15 |
| Outbound fetch or integration | P7, P13, P25 |
| Admin or management plane | P4, P11, P12, P15 |
| Build and deploy path | P14, P17, P18 |

Rule of thumb: every trust boundary crossing implies attacker positions on the untrusted side of that boundary.

----------------------------------------

PART 4: STATING YOUR ASSUMPTIONS

For each position, write one line in your scope document:

| ID | In scope? | Reason |
|---|---|---|
| P5 | Yes | The user connects over networks we do not control |
| P20 | No | Hardware supply chain is outside what this model can influence |

Also state your assume-breach rule explicitly, for example: "We assume an attacker may already hold a foothold on one internal host (P15), and ask what they can reach from there."

----------------------------------------

PART 5: WORKSHEET (one per flow)

Flow: ___
Data it carries: ___
Protected by: ___ (state your assumption)
What an attacker would want: ___

| Position | STRIDE letter | Threat (position, action, target, impact) | Feasibility (H/M/L) | Why |
|---|---|---|---|---|

Checks before keeping a threat:
1. Is this position realistic for this flow?
2. Does the threat hit this element, or another one?
3. Is it under the right letter? (technique decides the letter, not the result)

----------------------------------------

PART 6: COMMON MISTAKES

- Picturing "a hacker" instead of a specific position
- Treating the user's own device as an attack on you (the user owns their browser; hostile input arriving at your server is the real concern)
- Calling a result a technique (privilege escalation is usually the result of another technique)
- Using only outsiders and forgetting insiders, suppliers and abusers of intended features
- Not writing down which positions are out of scope and why

Further references: MITRE ATT&CK (enterprise, cloud and mobile matrices), OWASP Top 10, OWASP API Security Top 10, OWASP MASVS (mobile), OWASP Top 10 for LLM Applications, MITRE ATLAS (AI systems), Cloud Security Alliance cloud threat lists.
