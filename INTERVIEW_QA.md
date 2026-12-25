# Cloud Architecture & Zero Trust Playbook

A hands-on guide to designing, securing, scaling, and troubleshooting production AWS infrastructure. Covers interactive **3-Tier & 4-Tier Multi-AZ architectures**, least-privilege **Security Group chaining**, **Redis caching vs. RDS Proxy connection pooling**, automated **Scale-Out / Scale-In with CloudWatch & SNS alerts**, and **20 advanced, scenario-based interview Q&As**.

---

## Core Architecture Blueprints

- **3-Tier Multi-AZ:** `Public ALB → App ASG (Node.js/Python/Java) → Redis Cache → RDS Proxy → Multi-AZ DB`
- **4-Tier Multi-AZ:** `Public ALB → Web ASG (Nginx) → Internal ALB → App ASG (Node.js/Python) → Redis Cache → RDS Proxy → Multi-AZ DB`

---

## 20 Scenario-Based Advanced Interview Questions & Answers

### Part 1: Core Architecture, Zero Trust, Caching & Scaling (Q1–Q8)

#### 1. Your database is in a Private Subnet, but its Security Group allows `0.0.0.0/0` on port `5432`. Is it publicly exposed?
* **Short Answer:** **No**, it is not publicly exposed—but it **fails Zero Trust** and is a critical lateral-movement risk.
* **Details:** Because it sits in a Private Subnet (no Internet Gateway route, `publicly_accessible = false`), internet traffic cannot reach it directly. However, `0.0.0.0/0` allows **every resource inside the VPC** (a compromised bastion host, dev container, rogue EC2, or Lambda) to connect directly to the DB.
* **Fix:** Remove `0.0.0.0/0` and chain the Security Group strictly (`db-sg` allows `5432` only from `proxy-sg` or `app-sg`).

#### 2. Your App Tier works fine at 500 req/s, but during a flash sale Auto Scaling spins up 15 new instances—and the DB crashes with `too many connections`. Why, and how do you fix it?
* **Short Answer:** Connection exhaustion (`max_connections` hit). Fix it with **RDS Proxy** (or PgBouncer).
* **Details:** Each App instance opens its own connection pool (e.g., 20–50 connections). `15 × 40 = 600` new TCP/TLS connections hit PostgreSQL/MySQL simultaneously.
* **Fix:** Place **RDS Proxy** between the App Tier and RDS to multiplex thousands of short-lived app connections into a small, fixed pool of persistent DB connections. It also speeds up Multi-AZ failover by avoiding manual reconnect storms.

#### 3. We already have RDS Proxy. Why would we still pay for Redis (ElastiCache)?
* **Short Answer:** They solve **different bottlenecks**—Redis reduces *query volume*, while RDS Proxy reduces *connection overhead*.
* **Details:** If 10,000 users request the exact same product catalog every second, RDS Proxy passes all 10,000 queries down to the DB, spiking DB CPU to 100%. **Redis** serves repeated reads from memory in `<2 ms` (cache-aside pattern).
* **Rule of thumb:** Skip Redis in Dev or on write-heavy unique queries; add it in Prod when read ratio is high (70–80%+ repeated reads).

#### 4. What happens if Redis goes down in production—does your entire application crash?
* **Short Answer:** Not if you design for **graceful degradation**, though you risk a **thundering herd (cache stampede)** on the DB.
* **Fixes:**
  1. Deploy **Multi-AZ Redis with Automatic Failover**.
  2. Add a **circuit breaker / fallback** with rate-limiting in the App Tier.
  3. Use **jittered TTLs** (e.g., `300s ± 30s`) so keys don't expire simultaneously.

#### 5. In a 4-Tier architecture, why put an Internal ALB between the Web Tier (Nginx) and App Tier (Node.js/Python) instead of calling App servers directly?
* **Short Answer:** **Decoupled Auto Scaling, health checks, and strict Zero Trust boundaries.**
* **Details:** Without an Internal ALB, Nginx would need hardcoded IPs or custom service discovery as App nodes scale. An Internal ALB lets Web and App tiers scale **independently** across AZ-a & AZ-b and keeps SG chaining (`web-sg → alb-int-sg → app-sg`) clean and auditable.

#### 6. When traffic drops after peak hours, Auto Scaling scales *in*—but users report random `502 Bad Gateway` errors. What's happening?
* **Short Answer:** Instances are terminating while still serving **in-flight requests**.
* **Fix:** Enable **ALB Connection Draining (Deregistration Delay)** (e.g., 30–60 seconds) so active requests finish cleanly, and ensure your application handles `SIGTERM` gracefully.

#### 7. Traffic is healthy, ALB returns `504 Gateway Timeout`, and CloudWatch shows App CPU is only 15%. Where do you look first?
* **Short Answer:** **Downstream blocking**—slow DB queries, exhausted connection pools, or a Security Group/NACL silently dropping packets.
* **Details:** `504` means the ALB timed out waiting for a response (default 60s). Low CPU means the app is waiting on I/O, DB locks, a hung Redis call, or a `DROP` firewall rule.

#### 8. Why does a Multi-AZ database still not protect you from a bad SQL `DROP TABLE` or accidental data deletion?
* **Short Answer:** Multi-AZ provides **High Availability (HA)** via synchronous replication—not **Backup / Disaster Recovery**.
* **Details:** Synchronous replication copies every `DELETE` or `DROP TABLE` to the standby AZ instantly. Combine Multi-AZ with **Automated Backups / Point-in-Time Recovery (PITR)** and least-privilege DB roles.

---

### Part 2: Networking & Firewall Troubleshooting (Q9–Q12)

#### 9. You allowed port `5432` in the DB Security Group, yet your App Tier still gets connection timeouts. What else inside the VPC could be blocking it?
* **Short Answer:** **Network ACLs (NACLs)**, missing **return ephemeral ports**, or a **wrong Route Table entry**.
* **Details:** Security Groups are **stateful**; **NACLs are stateless**—you must explicitly allow both inbound `5432` *and* outbound ephemeral ports (`1024–65535`).

#### 10. Your App Tier sits in a Private Subnet with no public IP, yet it needs to pull security patches and talk to S3. How do you design this securely?
* **Short Answer:** Use a **VPC Gateway Endpoint for S3** (free, stays on the AWS backbone) and a **NAT Gateway** for external internet updates.
* **Details:** Deploy **one NAT Gateway per AZ** (AZ-a & AZ-b) for high availability so a single AZ failure doesn't cut off outbound internet access.

#### 11. What is the difference between a `502 Bad Gateway` and a `504 Gateway Timeout` on an ALB?
* **`502`:** The target *rejected or crashed* the connection (app crash, wrong target port, malformed HTTP, TLS mismatch).
* **`504`:** The target *accepted or silently dropped* the request and never responded before the ALB idle timeout expired.

#### 12. Why should you use Security Group IDs (e.g., `app-sg`) instead of CIDR IP ranges (e.g., `10.0.1.0/24`) when chaining tiers?
* **Short Answer:** **Auto Scaling changes IPs constantly**—SG IDs are dynamic and automatically follow every new instance, enforcing Zero Trust without manual IP updates.

---

### Part 3: High Availability & Multi-AZ Resilience (Q13–Q15)

#### 13. One Availability Zone (AZ-a) goes completely down. What happens to your 4-Tier architecture, and where could traffic still fail?
* **Short Answer:** Public ALB, Internal ALB, Web/App ASGs, and Multi-AZ RDS fail over to **AZ-b**—unless you have single-AZ bottlenecks (single NAT Gateway, single Redis node, or insufficient standby capacity in AZ-b).

#### 14. What's the difference between a Multi-AZ Standby DB and a Read Replica?
* **Multi-AZ Standby:** Synchronous replication for **HA / automatic failover** (cannot read from it).
* **Read Replica:** Asynchronous replication for **read scaling** (can route `SELECT` queries to it).

#### 15. Why is Auto Scaling's `Cooldown Period` important during a traffic spike?
* **Short Answer:** It prevents **thrashing (flapping)**—launching or terminating too many instances before newly launched instances finish booting, passing health checks, and taking traffic.

---

### Part 4: Security, Secrets & Observability (Q16–Q20)

#### 16. Where should your App Tier store database passwords and Redis auth tokens—and how do you rotate them without downtime?
* **Short Answer:** **AWS Secrets Manager** (or Parameter Store SecureString) + **IAM Roles** attached to EC2/EKS pods—never hardcoded in `.env` or Git. RDS Proxy integrates directly with Secrets Manager for seamless rotation.

#### 17. Should your ALB terminate TLS (HTTPS) and talk HTTP to the App Tier inside the Private Subnet, or use end-to-end HTTPS?
* **Short Answer:** **TLS termination at ALB** saves CPU and simplifies cert management for standard workloads. For regulated / strict Zero Trust environments (HIPAA, PCI-DSS), use **end-to-end TLS**.

#### 18. Your CloudWatch alarm is configured on `Average CPU > 70%`, yet users complain of slow responses. What metric should you alert on instead?
* **Short Answer:** **P95/P99 latency, 5xx error rate, and request count per target** (Golden Signals). A service blocked on slow DB queries can sit at 15% CPU while users time out.

#### 19. How do you prevent an Auto Scaling event from flooding engineers with 50 SNS emails in 10 minutes?
* **Short Answer:** Set **evaluation periods / datapoints to alarm** (e.g., 3 out of 5 minutes), use **composite alarms**, and route SNS to Slack/PagerDuty with **alert deduplication**.

#### 20. In a 4-Tier architecture, if a WAF (Web Application Firewall) is added, where does it go and what does it stop?
* **Short Answer:** Directly in front of the **Public ALB** (or CloudFront). It filters **Layer 7 attacks** (SQL injection, XSS, bot floods) *before* they consume ALB or Nginx CPU, complementing Layer 3/4 Security Groups.
