# AWS — Rule of Thumb

Memory-friendly cheat-sheet. Full answers in `exam_answers/aws.md`.

---------------

## Your AWS experience (services + use cases)
Group by purpose: compute (EC2, EKS), storage (S3 uploads, EBS for PVCs, ECR images), networking (VPC, security groups, NLB, NAT), identity/ops (IAM+IRSA, Secrets Manager via ESO, DynamoDB for Terraform state lock). Say the *why* per service, not just the name.

**How:** present services grouped by purpose, each with its one-line "why".

**Example:** your i-do stack — EKS, EBS-backed Postgres, S3 via IRSA, ECR, Secrets Manager, DynamoDB lock.

**Rule of thumb:** Group by purpose and name the "why" — that's what shows experience, not a list.

## The AWS load balancer types
| Type | Layer / use |
|---|---|
| **ALB** | L7 (HTTP), routes by host/path — web apps |
| **NLB** | L4 (TCP), fast, static IP — raw throughput (fronts your nginx ingress) |
| **GLB** | L3, inserts firewall/IDS appliances |
| **CLB** | legacy, deprecated |

**How:** pick the type when you create the load balancer (or via a Service/ingress annotation).

**Example:** an NLB fronting your nginx ingress for raw TCP at scale.

**Rule of thumb:** ALB = smart HTTP routing, NLB = fast raw TCP. The rest are edge cases.

## When do you use IAM roles?
A role = permissions you *assume temporarily* for short-lived creds, instead of permanent keys. Use it whenever you want keyless access: EC2 instance profiles, IRSA for pods, cross-account, SSO.

**How:** create a role with a trust policy, then let the principal (EC2/pod/account) assume it via STS.

**Example:** the Jenkins box's instance-profile role for ECR push; IRSA roles for ESO/S3.

**Rule of thumb:** Want access with no static keys? Use a role.

## Is a subnet public or private?
Check its route table. `0.0.0.0/0 → Internet Gateway` = public. No IGW route (internet only outbound via NAT, or none at all) = private.

**How:** look at the subnet's route table for a `0.0.0.0/0` route and where it points.

**Example:** `0.0.0.0/0 → igw-xxxx` = public; `→ nat-xxxx` or no default route = private.

**Rule of thumb:** Route to an Internet Gateway = public. No IGW route = private.

## Design a web app (nginx + flask + mysql)
VPC with public + private subnets across 2 AZs: an internet-facing **ALB** (public) terminates TLS → nginx/flask app in **private** subnets (outbound via NAT) → managed **RDS MySQL** in private DB subnets, reachable only from the app's security group. Don't self-host MySQL.

**How:** build it in a VPC — ALB in public subnets, app + RDS in private, SGs chaining the tiers.

**Example:** ALB (public) → Flask/Nginx on EKS (private) → RDS MySQL (private).

**Rule of thumb:** ALB public, app + DB private, RDS not DIY MySQL. SGs chain ALB→app→DB.

## Pod in EKS writes to S3 — how?
**IRSA**: make an IAM role with an S3 policy that trusts the cluster's OIDC for a specific namespace+ServiceAccount, then annotate the SA with the role ARN. The pod swaps its token via STS for temporary AWS creds — keyless.

**How:** annotate the ServiceAccount with `eks.amazonaws.com/role-arn` pointing at an S3 role that trusts the cluster OIDC.

**Example:** SA `prod/ido-backend` annotated with role `i-do-eks-ido-s3-irsa` → boto3 writes uploads, no keys.

**Rule of thumb:** IRSA = annotate the ServiceAccount with a role ARN; the pod gets keyless S3 access.

## AWS vs GCP?
| | |
|---|---|
| **AWS** | broadest catalog, biggest adoption — the safe default |
| **GCP** | strong data/ML (BigQuery), Kubernetes (GKE), simpler networking |

**How:** choose by existing footprint, team skills, and the services you need.

**Example:** a data/ML team on BigQuery + GKE picks GCP; a breadth-first enterprise picks AWS.

**Rule of thumb:** Breadth/enterprise → AWS. Data/ML/K8s → GCP. Mostly follows your existing footprint.

## Managed vs self-managed on EC2?
Managed (RDS/EKS) = AWS handles patching/backups/HA — less work, costs more, less control. Self-managed on EC2 = full control, cheaper compute, but you own all the ops.

**How:** pick the managed service unless you need config the managed one can't give.

**Example:** RDS instead of MySQL-on-EC2 for automatic multi-AZ + backups.

**Rule of thumb:** Managed unless you need special control. RDS over MySQL-on-EC2 by default.

## HA vs DR?
HA = staying up through small/local failures (multi-AZ, redundancy). DR = recovering after a big disaster (region outage), measured by RTO (how fast you recover) and RPO (how much data you can lose). HA does not give you DR.

**How:** HA via multi-AZ/redundancy in-region; DR via cross-region backups/replicas + a tested restore plan.

**Example:** multi-AZ RDS = HA; cross-region backups with RTO/RPO targets = DR.

**Rule of thumb:** HA = stay up (local). DR = come back (disaster). One doesn't give the other.

## NAT Gateway — what it does (Advanced)
Lets private-subnet resources reach the internet *outbound* only — nothing on the internet can start a connection to them. Managed + HA per AZ (vs a self-run NAT instance you maintain).

**How:** put a NAT gateway in a public subnet and route private subnets' `0.0.0.0/0` to it.

**Example:** EKS nodes in private subnets pulling images and calling AWS APIs through a NAT gateway.

**Rule of thumb:** NAT = private boxes call out, nobody calls in.

## Cross-VPC communication (Advanced)
| | |
|---|---|
| **VPC peering** | direct 1:1 link, doesn't scale (no transitive routing) |
| **Transit Gateway** | hub-and-spoke router for many VPCs + on-prem |

**How:** set up a peering connection (two VPCs) or attach VPCs to a Transit Gateway (many).

**Example:** peering for two VPCs; a Transit Gateway for a dozen across teams.

**Rule of thumb:** Two VPCs → peering. Many VPCs → Transit Gateway.

## Secure a managed DB (Advanced)
Encrypt at rest (KMS) + in transit (TLS), put it in private subnets, SG admits only the app tier, use IAM auth or rotated Secrets-Manager creds, add audit logging.

**How:** enable KMS + TLS, place it in private subnets, SG from the app only, creds in Secrets Manager with rotation.

**Example:** RDS in private subnets, KMS-encrypted, SG admits only the app's SG, audit logs to CloudWatch.

**Rule of thumb:** Private subnet + encrypt both ways + SG from the app only + rotate creds.

## Backup strategy per storage type (Advanced)
EBS → snapshots. RDS → automated backups + point-in-time recovery. S3 → versioning + cross-region replication. Size to RPO/RTO and **test the restore**.

**How:** schedule per type — EBS snapshots, RDS automated backups/PITR, S3 versioning + replication.

**Example:** nightly EBS snapshots, RDS PITR with 7-day retention, S3 versioning + cross-region replication.

**Rule of thumb:** Snapshots (EBS), PITR (RDS), versioning (S3) — and an untested backup isn't a backup.

## Min/max NAT gateways for 2 public + 2 private subnets (Advanced)
Min = **1** (one NAT serves both private subnets — cheap, single point of failure, cross-AZ charges). Max = **2** (one per AZ — HA, no cross-AZ cost). More NATs than AZs adds nothing.

**How:** deploy 1 NAT shared, or 1 per AZ for HA, and route each private subnet to a NAT.

**Example:** 1 NAT GW = cheapest/dev; 2 NAT GWs (one per AZ) = production HA.

**Rule of thumb:** 1 NAT = cheap/dev, 2 NATs (one per AZ) = prod HA.

## DNS TTL and failover (Advanced)
TTL = how long resolvers cache a record. Low TTL = changes propagate fast (more queries); high TTL = cheaper but slow to change. Lower it before a planned cutover. DNS caching makes it an imperfect failover.

**How:** set the record's TTL low (e.g. 60s) ahead of a planned cutover.

**Example:** drop a record's TTL from 3600s to 60s a day before a migration so the IP change propagates fast.

**Rule of thumb:** Low TTL = fast change, high TTL = cheap. Drop it before a cutover.

## Weighted / canary traffic routing (Advanced)
DNS weights (Route 53, e.g. 90/10) = simple but limited by caching/stickiness. LB or service-mesh splitting = shifts a % at the connection level, no caching lag. Blue/green = flip 100% at once; canary = ramp 5→50→100 while watching metrics.

**How:** set Route 53 weights for a DNS split, or shift a % at the ALB/service-mesh for a clean canary.

**Example:** an ALB/mesh sending 5% of traffic to the new version, ramping as error rates stay clean.

**Rule of thumb:** Split at the LB/mesh, not DNS, for clean canaries. Blue/green flips, canary ramps.
