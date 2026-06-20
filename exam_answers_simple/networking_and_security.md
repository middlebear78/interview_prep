# Networking & Security — Rule of Thumb

Memory-friendly cheat-sheet. Full answers in `exam_answers/networking_and_security.md`.

---------------

## How do you design secure network architecture?
Two ideas. **Defense in depth** = stack multiple independent controls (SG, NACL, WAF, TLS, IAM) so beating one isn't enough. **Segmentation** = split into zones (public subnet for the LB, private for the app, locked-down for the DB) so a breached web tier can't reach the DB.

**How:** layer controls (SG/NACL/WAF/TLS/IAM) and segment into public/app/DB subnets with SGs between tiers.

**Example:** a VPC with public (ALB), private (app), isolated (DB) subnets; SGs allow ALB→app→DB only.

**Rule of thumb:** Layers + zones. Many controls, and each tier talks only to the next.

## Principle of least privilege — in practice?
Give every user/service only the minimum it needs. IAM: specific actions on specific resources (no `*`). K8s: one RBAC Role per ServiceAccount. Network: SGs/NetworkPolicies allow only the exact ports/sources. It shrinks the blast radius; audit regularly to fight permissions creep.

**How:** scope IAM to specific actions/resources, bind one RBAC Role per ServiceAccount, SGs to exact ports/sources.

**Example:** the Nexara ServiceAccount reads cluster-wide but writes only in `prod` and has no Secrets access.

**Rule of thumb:** Least privilege = smallest grant that works. Limits the damage when something leaks.

## Zero-trust vs perimeter security
Perimeter ("castle and moat") trusts anything inside — breach the wall, roam free. Zero-trust = "never trust, always verify": every call carries identity (mTLS, short-lived tokens) and is authorized per request, even internally.

**How:** require identity + authorization on every call (mTLS, short-lived tokens), even inside the network.

**Example:** a service mesh enforcing mTLS so each service proves identity per call — not "you're on the VPN."

**Rule of thumb:** Perimeter trusts the inside; zero-trust trusts nothing — verify every call.

## Security Groups vs NACLs vs WAF
| | What it is |
|---|---|
| **Security Group** | stateful, instance-level, allow-only — your main firewall |
| **NACL** | stateless, subnet-level, allow *and* deny — coarse backstop |
| **WAF** | L7, blocks web exploits (SQLi, XSS) on an ALB/CloudFront |

**How:** attach an SG to the instance/ENI, a NACL to the subnet, a WAF to the ALB/CloudFront.

**Example:** an SG lets the app reach the DB on 5432; a NACL denies a bad IP range; WAF blocks SQL injection.

**Rule of thumb:** SG = stateful instance firewall, NACL = stateless subnet backstop, WAF = web-exploit filter.

## Connect on-prem to a cloud VPC
**Site-to-site VPN** = encrypted tunnel over the internet (quick, cheap, internet-dependent latency). **Direct Connect** = a private physical line, high consistent bandwidth. **PrivateLink** = expose one service privately without peering whole networks.

**How:** stand up a VPN tunnel, order a Direct Connect line, or expose one service via PrivateLink.

**Example:** a VPN tunnel for a small office; Direct Connect for a data-heavy migration; PrivateLink for one SaaS API.

**Rule of thumb:** VPN = quick over internet, Direct Connect = dedicated line, PrivateLink = one private service.

## How does HTTPS / the TLS handshake work?
HTTPS = HTTP wrapped in TLS. Client hello → server presents its CA-signed cert (proves identity) → key exchange agrees a shared **symmetric** key (ephemeral Diffie-Hellman = forward secrecy) → fast symmetric encryption for the data. TLS 1.3 is 1 round-trip and drops weak ciphers. Gives confidentiality + integrity + authenticity.

**How:** it runs automatically when a client opens an `https://` connection to a server holding a CA-signed cert.

**Example:** visiting `https://ido.ddns.net` → server presents the Let's Encrypt cert → session key agreed → page loads encrypted.

**Rule of thumb:** Prove identity with a cert, agree a shared key, then encrypt fast. TLS 1.3 = faster, safer.

## How do you manage SSL certificates?
In Kubernetes, **cert-manager** requests certs from an issuer (Let's Encrypt or an internal CA), stores them in Secrets, and **auto-renews** them before expiry. The discipline is automation + monitoring expiry — a lapsed cert downs the site.

**How:** install cert-manager and create a `Certificate` (or annotate the Ingress) pointing at an issuer.

**Example:** cert-manager issuing and auto-renewing the `ido-tls` cert for `ido.ddns.net`, with no human touching it.

**Rule of thumb:** Let cert-manager issue and auto-renew. A hand-renewed cert eventually expires and takes you down.

## SSL provisioning + renewal (ACME)
**ACME** proves you own the domain via a challenge: **HTTP-01** (serve a token file at a URL on the domain) or **DNS-01** (publish a TXT record — also enables wildcards). Then the CA signs. Renewal = the same flow re-run automatically before the ~90-day expiry.

**How:** cert-manager runs the ACME challenge — serve an HTTP-01 token file or publish a DNS-01 TXT record.

**Example:** cert-manager solving HTTP-01 through the nginx ingress to get `ido.ddns.net`, then re-running before expiry.

**Rule of thumb:** ACME = prove domain control (HTTP file or DNS record), get signed, auto-renew before 90 days.

## How do you protect against DDoS?
Absorb and filter in layers: a **CDN** + scrubbing service soak up volumetric floods at the edge, **rate limiting** caps per-client requests, a **WAF** blocks L7 patterns. On AWS: **Shield** (Standard is free/automatic; Advanced adds more + a response team) plus WAF and CloudFront.

**How:** front the origin with a CDN + Shield, add WAF rules and per-client rate limits.

**Example:** CloudFront + AWS Shield absorbing a volumetric flood while WAF rate-limits and blocks the pattern.

**Rule of thumb:** Soak it at the edge (CDN/Shield), rate-limit clients, WAF the bad patterns.
