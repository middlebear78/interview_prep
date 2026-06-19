# Exam Coach — AWS

Ideal answers for the AWS topic, built by `/exam-coach`. Source bank: `Interview Question Bank 2026.pdf`.

---------------

## AWS — Describe your experience with AWS services and their use cases. (Prepare a comprehensive list with real-world usage examples, ready to discuss implementation details.)

**What it is:** A structured tour of the AWS services you've actually run, grouped by purpose, each with a concrete use case.
**How it works:** Present by category — **compute** (EC2 servers, EKS managed Kubernetes), **storage** (S3 for uploads, EBS for cluster PVCs, ECR for images), **networking** (VPC + subnets, security groups, an NLB fronting ingress, NAT gateway), **identity/ops** (IAM + IRSA for keyless access, Secrets Manager via ESO, DynamoDB for Terraform state locking, AWS Budgets for cost). Naming the *why* per service ("IRSA so pods reach AWS with no static keys") is what shows experience, not just a list.
**Example:** your i-do stack — EKS in a VPC, EBS-backed Postgres, S3 uploads via IRSA, ECR images pushed by Jenkins, secrets from Secrets Manager, state locked in DynamoDB.

---------------

## AWS — What are the different LB types? (Know all AWS load balancer types and their appropriate use cases.)

**What it is:** AWS has three current load balancer types (plus the legacy Classic), differing by network layer and use case.
**How it works:** **ALB** (Application LB) works at layer 7 (HTTP/HTTPS) and routes by host/path — for web apps and microservices; **NLB** (Network LB) works at layer 4 (TCP/UDP), is extremely fast with a static IP — for high-throughput/low-latency or non-HTTP traffic. **GLB** (Gateway LB) is layer 3 for inserting virtual appliances (firewalls/IDS), and **CLB** (Classic) is the deprecated legacy option.
**Example:** an ALB routing `/api` vs `/` for a web app; an NLB fronting your nginx ingress (your setup) for raw TCP at scale.

---------------

## AWS — When will we use IAM roles? (Have multiple concrete examples ready for IAM role usage.)

**What it is:** An IAM role is a set of permissions that an entity *assumes temporarily*, receiving short-lived credentials instead of long-lived access keys.
**How it works:** Unlike a user (permanent keys), a role has no credentials of its own — a trusted principal (an EC2 instance, a Lambda, an EKS pod, or another account) **assumes** it via STS and gets temporary keys that auto-expire. You reach for roles whenever you want keyless, least-privilege access: EC2 instance profiles, IRSA for pods, cross-account access, and federated/SSO logins.
**Example:** your Jenkins box's instance-profile role for ECR push, IRSA roles for ESO/S3, and the cross-account `nexara-cost-read` role for billing — none use static keys.

---------------

## AWS — Given a subnet, how do you check if it is a private or a public subnet? (Cover what an Internet Gateway is, and how to determine private vs public.)

**What it is:** Whether a subnet is public or private is decided by its **route table** — specifically whether it has a route to an Internet Gateway.
**How it works:** An **Internet Gateway (IGW)** is the VPC component that allows direct two-way traffic between a subnet and the internet. A subnet is **public** if its route table has a default route (`0.0.0.0/0`) pointing to an IGW; it's **private** if it has no IGW route — it reaches the internet only *outbound* through a NAT gateway, or not at all.
**Example:** check the subnet's route table — `0.0.0.0/0 → igw-xxxx` = public; `0.0.0.0/0 → nat-xxxx` (or no default route) = private.

---------------

## AWS — We want to deploy a web app, including Nginx as front-end, Flask as back-end and MySQL database - how would you recommend doing it? (Design a complete cloud architecture, how to expose services to the web, and database options in AWS.)

**What it is:** A reference three-tier architecture on AWS — frontend public, backend and DB private.
**How it works:** Put it in a VPC with public + private subnets across two AZs — an internet-facing **ALB** (public subnets) terminates TLS and routes to the Nginx/Flask tier on EC2/ECS/EKS in **private** subnets, which reach the internet outbound via a **NAT gateway**. For the database use managed **RDS for MySQL** (multi-AZ for HA, automated backups) in private DB subnets, reachable only from the app's security group — avoid self-managing MySQL on EC2 unless you must.
**Example:** ALB (public) → Flask/Nginx on EKS/ECS (private) → RDS MySQL (private); security groups chain ALB→app→DB, secrets in Secrets Manager.

---------------

## AWS — Given a pod in EKS that has to write to S3, how do we make it happen? (Cover Kubernetes service accounts and how to configure proper access from EKS to S3.)

**What it is:** You give the pod AWS permissions through **IRSA** (IAM Roles for Service Accounts) — no keys in the pod.
**How it works:** You create an IAM role with an S3-write policy and a trust policy bound to the cluster's OIDC provider for a specific namespace+ServiceAccount, then annotate that ServiceAccount with the role ARN. The pod using that SA gets a projected token, exchanges it via STS `AssumeRoleWithWebIdentity` for temporary AWS creds, and boto3 writes to S3 — all keyless.
**Example:** SA `prod/ido-backend` annotated with role `i-do-eks-ido-s3-irsa` → boto3 writes uploads to the bucket, no static keys (your exact setup).

---------------

## AWS — Compare AWS vs GCP for enterprise workloads. (Cover AWS strengths, GCP advantages, and factors like regional availability, pricing models, support.)

**What it is:** Two major clouds; the choice turns on maturity/breadth vs data/ML strengths and existing footprint.
**How it works:** **AWS** has the broadest service catalog, the largest market share, and the deepest enterprise adoption/ecosystem — the safe default for breadth. **GCP** is strong in data analytics (BigQuery), ML/AI, and Kubernetes (GKE, since Google created K8s), often with simpler networking; the decision usually follows existing skills, the services you need, and pricing/commitments.
**Example:** an enterprise wanting the widest managed catalog picks AWS; a data/ML-heavy team leaning on BigQuery + GKE picks GCP.

---------------

## AWS — When would you use AWS managed services vs self-managed on EC2? (Cover control vs operational overhead, cost implications, and examples like RDS vs DB on EC2.)

**What it is:** The trade-off between offloading operations to AWS (managed) vs running it yourself on EC2 for control.
**How it works:** Managed services (RDS, EKS, ElastiCache) handle patching, backups, HA, and scaling for you — less operational overhead and faster, but a price premium and less control. Self-managing on EC2 gives full control and can be cheaper on raw compute, but you own all the ops (patching, HA, backups), so it only wins when you need custom config or already have the team.
**Example:** RDS instead of MySQL-on-EC2 for automatic multi-AZ + backups; self-manage only for a special engine/version AWS doesn't offer.

---------------

## AWS — What's the difference between high availability and disaster recovery? (Cover what HA covers vs DR, RTO and RPO, DR strategies, and that HA does not give you DR.)

**What it is:** HA keeps a system running through small/local failures; DR recovers it after a large/regional disaster.
**How it works:** **High availability** = redundancy within a region (multi-AZ, load balancing, auto-healing) so a node/AZ failure causes little or no downtime — it's about *staying up*. **Disaster recovery** = restoring service after a major event (region outage, data loss) from backups/replicas elsewhere, measured by **RTO** (how fast you recover) and **RPO** (how much data you can lose); HA does not give you DR.
**Example:** multi-AZ RDS = HA; cross-region backups + a tested restore plan with RTO/RPO targets = DR.

---------------

## AWS — Advanced — Explain NAT Gateway functionality. (Cover how NAT Gateways enable outbound internet access, and NAT Gateway vs NAT Instance.)

**What it is:** A managed AWS component that lets resources in private subnets reach the internet *outbound* without being reachable inbound.
**How it works:** Private instances route `0.0.0.0/0` to the NAT gateway (which sits in a public subnet), and it translates their private IPs to its own public IP for outbound traffic and returns the responses — so they can pull updates/call APIs, but nothing on the internet can initiate a connection to them. A **NAT gateway** is AWS-managed and HA within its AZ, vs a **NAT instance** (a self-managed EC2 doing NAT — cheaper but you maintain and scale it).
**Example:** EKS nodes in private subnets pulling images and calling AWS APIs through a NAT gateway.

---------------

## AWS — Advanced — How do you manage cross-VPC communication? (Cover VPC Peering and Transit Gateway, and when to use each.)

**What it is:** Connecting separate VPCs so resources can talk privately.
**How it works:** **VPC peering** is a direct 1:1 private link between two VPCs — simple, but it doesn't scale (no transitive routing, so N VPCs need many peerings). **Transit Gateway** is a hub-and-spoke router connecting many VPCs (and on-prem) through one central point — the choice once you have more than a handful of VPCs.
**Example:** peering for two VPCs that just need to talk; a Transit Gateway when you have a dozen VPCs across teams.

---------------

## AWS — Advanced — How do you secure a managed database service? (Cover encryption at rest and in transit, network isolation, IAM authentication and credential rotation, audit logging and parameter-group hardening.)

**What it is:** Layering controls around a managed DB (RDS) so data and access are protected.
**How it works:** Enable **encryption at rest** (KMS) and **in transit** (TLS), put the DB in **private subnets** with a security group that admits only the app tier, and use **IAM authentication** or rotated credentials (Secrets Manager) instead of static passwords. Add **audit logging** and harden the parameter group (e.g. force SSL).
**Example:** RDS in private subnets, KMS-encrypted, SG admits only the app's SG, credentials in Secrets Manager with rotation, audit logs to CloudWatch.

---------------

## AWS — Advanced — What's your backup strategy for different storage types? (Compare backup strategies for EBS, RDS, and S3, and RPO/RTO considerations.)

**What it is:** Matching the backup mechanism to each storage type, driven by RPO/RTO.
**How it works:** **EBS** → scheduled snapshots (incremental, stored in S3); **RDS** → automated backups + point-in-time recovery + manual snapshots; **S3** → versioning + cross-region replication + lifecycle to Glacier. Size the schedule to your **RPO** (acceptable data loss) and **RTO** (acceptable recovery time), and *test restores* — an untested backup isn't a backup.
**Example:** nightly EBS snapshots, RDS PITR with 7-day retention, S3 versioning + cross-region replication for critical buckets.

---------------

## AWS — Advanced — In a VPC design with two public and two private subnets, what is the minimum and maximum number of NAT Gateways needed? (Cover HA vs cost optimization trade-offs and NAT Gateway data-transfer costs.)

**What it is:** The HA-vs-cost trade-off for NAT gateways across two AZs.
**How it works:** The **minimum is 1** — a single NAT gateway in one public subnet can serve both private subnets (cheapest, but a single point of failure and cross-AZ data charges). The practical **maximum is 2** — one NAT gateway per AZ so each private subnet uses the NAT in its own AZ, giving HA and avoiding cross-AZ traffic costs (more NAT gateways than AZs adds nothing).
**Example:** 1 NAT GW = cheapest/dev; 2 NAT GWs (one per AZ) = production HA.

---------------

## AWS — Advanced — How does DNS TTL work and how does it affect failover and caching? (Cover what TTL controls, the low vs high TTL trade-off, TTL strategies around cutovers, and the limits of DNS as failover.)

**What it is:** TTL (time to live) is how long resolvers cache a DNS record before re-querying.
**How it works:** A **low TTL** expires caches fast, so changes (like a failover to a new IP) propagate quickly — at the cost of more DNS queries; a **high TTL** is cheaper and snappier for clients but makes changes slow to take effect. Before a planned cutover you lower the TTL ahead of time so the switch propagates fast; DNS caching makes it an imperfect failover mechanism (some resolvers ignore TTL).
**Example:** drop a record's TTL from 3600s to 60s a day before a migration so the IP change propagates within a minute.

---------------

## AWS — Advanced — How do you implement gradual or weighted traffic routing for deployments (e.g., blue/green, canary)? (Cover DNS-based weighted routing, LB-level traffic splitting, mapping to deployment strategies, and the limitations of each layer.)

**What it is:** Shifting a fraction of traffic to a new version for blue/green or canary releases.
**How it works:** One mechanism is **DNS-based weighted routing** (Route 53 weights, e.g. 90/10 across two endpoints) — simple but limited by DNS caching and session stickiness; the better mechanism is **load-balancer / service-mesh traffic splitting**, which shifts a percentage at the connection level with no caching lag. Map this to strategies — blue/green (flip 100% at once) vs canary (ramp 5%→50%→100% while watching metrics).
**Example:** an ALB/mesh sending 5% of traffic to the new version (canary), ramping as error rates stay clean; Route 53 weights for a coarse DNS-level split.
