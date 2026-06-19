# Exam Coach — Networking & Security

Ideal answers for the Networking & Security topic, built by `/exam-coach`. Source bank: `Interview Question Bank 2026.pdf`.

---------------

## Networking & Security — How do you design secure network architecture? (Cover defense-in-depth principles and network-segmentation strategies.)

**What it is:** Designing the network in layers so no single breach exposes everything — defense-in-depth plus segmentation.
**How it works:** **Defense in depth** stacks multiple independent controls (security groups, network ACLs, WAF, TLS, IAM least-privilege) so an attacker must beat several, not one. **Segmentation** splits the network into isolated zones — public subnets for internet-facing load balancers, private subnets for app servers, locked-down subnets for databases — so each tier talks only to the next, and a compromised web tier can't reach the DB directly.
**Example:** a VPC with public subnets (ALB only), private subnets (app), and isolated DB subnets; security groups allow ALB→app→DB and nothing else, the DB reachable only from the app's security group.

---------------

## Networking & Security — What's the principle of least privilege and how do you apply it in practice? (Cover the principle and why it matters, applying it in IAM (scoped roles, no wildcards), in Kubernetes and at the network layer, and permissions creep.)

**What it is:** The principle that every user, service, or component gets only the minimum permissions it needs — nothing more.
**How it works:** You scope access narrowly at every layer — in **IAM**, specific actions on specific resources (no `*` wildcards, no `AdministratorAccess`); in **Kubernetes**, RBAC Roles bound to one ServiceAccount per workload; at the **network** layer, security groups/NetworkPolicies allowing only the exact ports/sources needed. It shrinks the **blast radius** (a leaked credential or compromised pod can only touch its narrow grant, not the whole account), and you fight **permissions creep** (access piling up over time) with periodic audits that strip unused grants.
**Example:** the Nexara ServiceAccount reads cluster-wide but writes only in `prod` and has no Secrets access — so a compromised Nexara can't read secrets or touch other namespaces.

---------------

## Networking & Security — What is zero-trust networking and how does it differ from perimeter security? (Cover perimeter security and its limitations, the zero-trust model, the practical building blocks, and why the industry is shifting.)

**What it is:** A security model that trusts nothing by default — every request must authenticate and be authorized whether it comes from inside or outside the network.
**How it works:** Traditional **perimeter security** ("castle and moat") trusts anything already inside the network, so once an attacker breaches it they move freely. **Zero-trust** drops that — "never trust, always verify": every service-to-service call carries identity (mTLS, short-lived tokens), authorization is checked per request, and access stays least-privilege and continuously evaluated. The industry shifted because the perimeter dissolved (cloud, remote work, microservices), making a hard shell with a soft inside indefensible.
**Example:** instead of "you're on the VPN so you're trusted," each microservice presents a signed identity and is authorized per call — e.g. a service mesh enforcing mTLS (mutual TLS, both sides prove identity).

---------------

## Networking & Security — Compare AWS Security Groups vs NACLs vs WAF. (Cover Security Groups: stateful, instance-level, allow rules only; NACLs: stateless, subnet-level, allow and deny rules; WAF: application layer, protects against web exploits.)

**What it is:** Three AWS controls at different layers — Security Groups and NACLs filter network traffic, WAF filters web/application traffic.
**How it works:** A **Security Group** is *stateful* (return traffic auto-allowed), attached to an instance/ENI, allow-rules only — your primary instance-level firewall. A **NACL** (Network ACL) is *stateless* (you must allow both directions), attached to a subnet, supports allow *and* deny — a coarse subnet-level backstop; a **WAF** works at layer 7 (HTTP), inspecting requests to block web exploits like SQL injection and XSS, attached to an ALB or CloudFront.
**Example:** an SG lets the app reach the DB on 5432; a NACL denies a known-bad IP range at the subnet edge; WAF blocks an SQL-injection attempt before it reaches the app.

---------------

## Networking & Security — How do you connect on-prem networks to a cloud VPC — what are the common options? (Cover site-to-site VPN, dedicated connections like Direct Connect/ExpressRoute, private endpoint services like PrivateLink, and what drives the choice.)

**What it is:** Ways to privately link an on-prem datacenter to a cloud VPC so they behave like one network.
**How it works:** The quick/cheap option is a **site-to-site VPN** — an encrypted IPsec tunnel over the public internet (fast to set up, but internet-dependent latency). For higher, consistent bandwidth you use a **dedicated connection** (AWS Direct Connect / Azure ExpressRoute) — a private physical line that bypasses the internet; **PrivateLink** exposes a single service privately without peering whole networks.
**Example:** a VPN tunnel for a small office; Direct Connect for a data-heavy on-prem→AWS migration; PrivateLink to reach one SaaS API privately.

---------------

## Networking & Security — How does HTTPS work end-to-end? Walk through the TLS handshake. (Cover the handshake steps, key exchange + symmetric encryption, TLS 1.2 vs 1.3, and what each piece protects — confidentiality, integrity, authenticity.)

**What it is:** HTTPS is HTTP wrapped in TLS, and the TLS handshake is how the browser and server agree on encryption before any data flows.
**How it works:** The client says hello (offers cipher suites), the server presents its CA-signed certificate (proving identity), they do a key exchange to agree a shared **symmetric** key (modern TLS uses ephemeral Diffie-Hellman for forward secrecy), then switch to fast symmetric encryption for the actual data. TLS 1.3 is faster (1 round-trip vs 2) and drops old weak ciphers; together TLS gives confidentiality (encryption), integrity (tamper detection), and authenticity (the CA-signed cert).
**Example:** visiting `https://ido.ddns.net` → server presents the Let's Encrypt cert → handshake agrees a session key → the page loads encrypted.

---------------

## Networking & Security — How do you manage SSL certificates? (Cover cert-manager in Kubernetes and certificate lifecycle management.)

**What it is:** Handling the full certificate lifecycle — issue, install, renew before expiry, revoke — ideally automatically.
**How it works:** In Kubernetes you use **cert-manager**, which requests certs from an issuer (Let's Encrypt or an internal CA), stores them in Secrets, and auto-renews them before they expire so nothing lapses. The key discipline is automation plus monitoring expiry, because a manually-managed cert that expires takes the site down.
**Example:** cert-manager issuing and auto-renewing the `ido-tls` cert for `ido.ddns.net`, with no human touching it.

---------------

## Networking & Security — Explain how SSL certificate provisioning and renewal works. (Cover the ACME protocol for Let's Encrypt and DNS vs HTTP validation methods.)

**What it is:** How a CA like Let's Encrypt automatically proves you own a domain and issues/renews a cert, via the ACME protocol.
**How it works:** **ACME** has the client request a cert and complete a challenge proving domain control — **HTTP-01** (serve a token file at a URL on the domain) or **DNS-01** (publish a TXT record, which also enables wildcard certs) — after which the CA signs the cert. Renewal is the same flow re-run automatically before the ~90-day expiry.
**Example:** cert-manager solving an HTTP-01 challenge through the nginx ingress to get the `ido.ddns.net` cert, then re-running it before expiry.

---------------

## Networking & Security — How do you protect against DDoS attacks? (Cover rate limiting and CDN usage, and AWS Shield and WAF.)

**What it is:** Defending against attacks that flood your service with traffic to knock it offline.
**How it works:** You absorb and filter the flood in layers — a **CDN** + managed scrubbing service soak up volumetric attacks at the edge, **rate limiting** caps requests per client, and a **WAF** blocks malicious layer-7 patterns. On AWS the standard stack is **Shield** (Standard is automatic and free; Advanced adds deeper protection + a response team) plus WAF and CloudFront.
**Example:** CloudFront + AWS Shield absorbing a volumetric flood while WAF rate-limits and blocks the attacking pattern, keeping the origin up.
