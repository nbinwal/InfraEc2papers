# ZG538 — Infrastructure Management
## BITS Pilani WILP | Past Question Papers with Answers
### First Semester 2025–2026 | Course: SS-ZG538

---

> **Papers Covered:**
> - **EC2** — Mid-Semester Test (20 Sep 2025) · 30% Weightage · 6 Questions
> - **EC3** — Compre-Semester Test (29 Nov 2025) · 40% Weightage · 8 Questions
>
> Exam Type: Closed Book · Duration: 2.5 Hours each

---

## Table of Contents
- [EC2 Paper — September 2025 (30%)](#ec2-paper--september-2025-30)
  - [Q1 — University Exam Portal (3 Marks)](#q1--university-exam-portal-3-marks)
  - [Q2 — Smart City IoT Deployment (3 Marks)](#q2--smart-city-iot-deployment-3-marks)
  - [Q3 — Government Agency IT Infrastructure (6 Marks)](#q3--government-agency-it-infrastructure-6-marks)
  - [Q4 — Global Airline Data Center (6 Marks)](#q4--global-airline-data-center-6-marks)
  - [Q5 — Media Company Cloud Migration (6 Marks)](#q5--media-company-cloud-migration-6-marks)
  - [Q6 — EdTech Cloud Cost Optimization (6 Marks)](#q6--edtech-cloud-cost-optimization-6-marks)
- [EC3 Paper — November 2025 (40%)](#ec3-paper--november-2025-40)
  - [Q1 — HCI vs Disaggregated HCI (3 Marks)](#q1--hci-vs-disaggregated-hci-3-marks)
  - [Q2 — E-Commerce Peak Load Failures (3 Marks)](#q2--e-commerce-peak-load-failures-3-marks)
  - [Q3 — Global Analytics Private Cloud (5 Marks)](#q3--global-analytics-private-cloud-5-marks)
  - [Q4 — SaaS Provider Multi-Cloud Costs (5 Marks)](#q4--saas-provider-multi-cloud-costs-5-marks)
  - [Q5 — Healthcare Cloud-Native EHR (6 Marks)](#q5--healthcare-cloud-native-ehr-6-marks)
  - [Q6 — Multinational Retail Data Center (6 Marks)](#q6--multinational-retail-data-center-6-marks)
  - [Q7 — Financial Services Resilience (6 Marks)](#q7--financial-services-resilience-6-marks)
  - [Q8 — Insurer Privilege Sprawl (6 Marks)](#q8--insurer-privilege-sprawl-6-marks)

---

# EC2 Paper — September 2025 (30%)

> **6 Questions · Closed Book · 2.5 Hours**

---

## Q1 — University Exam Portal (3 Marks)

> **Scenario:** A university's online exam portal crashes when thousands of students log in at once.

### (a) Infrastructure challenges that cause outages during peak loads

When thousands of students attempt simultaneous login, several infrastructure bottlenecks compound each other:

- **Fixed-capacity compute:** Servers provisioned for average load become saturated under peak concurrency, exhausting CPU and memory.
- **Database bottlenecks:** A single relational database instance faces connection pool exhaustion, query queuing, and lock contention—especially for authentication lookups across a large student table.
- **Absence of caching:** Without an in-memory cache (e.g., Redis, Memcached), every login triggers a round-trip to the database even for repeated read queries (e.g., fetching exam schedules).
- **Monolithic architecture:** A single deployment unit means one overloaded service (e.g., authentication) can degrade all other services (e.g., exam submission) on the same host.
- **No content delivery layer:** Static assets (JS, CSS, images) served from origin increase server load unnecessarily.
- **Insufficient network bandwidth/ingress:** High concurrent HTTP connections can saturate load balancer or NIC capacity.
- **No pre-warming:** Instances spin up cold during the surge, adding latency precisely when demand is highest.

### (b) How load balancing and horizontal scaling improve reliability

**Load Balancing:**
- A load balancer (L4 for TCP, L7 for HTTP) distributes incoming student requests across multiple application server instances using strategies such as round-robin, least-connections, or IP-hash.
- Health checks remove unhealthy instances from the rotation automatically, preventing requests from reaching failed nodes.
- Session affinity (sticky sessions) or a shared session store (Redis) ensures exam state is preserved regardless of which server handles each request.

**Horizontal Scaling:**
- Rather than upgrading a single large server (vertical scaling), horizontal scaling adds more identical instances to absorb load.
- Auto-Scaling Groups (AWS ASG, GCP MIG) can launch new instances within minutes based on CPU, request rate, or queue depth metrics.
- Stateless application design is essential—application servers must not store local session state, enabling any instance to serve any student's request.
- Database read replicas handle the heavy read load of exam retrieval, while the primary handles writes (submissions).

Together, these mechanisms ensure no single server is a ceiling, and the system can grow to meet demand dynamically.

### (c) Architectural patterns to prevent single points of failure

- **Active-Active Multi-Zone Deployment:** Run identical stacks in two or more availability zones; traffic flows to both simultaneously. A zone failure causes automatic re-routing with no manual intervention.
- **Microservices Decomposition:** Separate authentication, exam delivery, and submission into independent services. A failure in the grading service does not affect exam taking.
- **Circuit Breaker Pattern:** Services that depend on downstream components (e.g., authentication calling the user database) break the circuit and return a graceful fallback when the downstream is slow or unavailable.
- **Asynchronous Queuing for Submissions:** Use a message queue (SQS, RabbitMQ) for exam submission processing. Students receive immediate acknowledgment; results are processed asynchronously—preventing submission loss under load.
- **Database Clustering:** Use a primary-replica setup with automatic failover (e.g., Amazon RDS Multi-AZ), or a distributed database (e.g., CockroachDB) that tolerates node loss.
- **CDN for Static Assets:** Offload all static content to a CDN, removing that load entirely from origin servers.

---

## Q2 — Smart City IoT Deployment (3 Marks)

> **Scenario:** A smart city initiative deploys IoT sensors to monitor traffic and pollution levels.

### (a) Metrics to evaluate IoT network performance

| Category | Key Metrics |
|---|---|
| **Connectivity** | Device uptime %, packet delivery ratio, reconnection frequency |
| **Latency** | End-to-end message latency, sensor-to-cloud round-trip time |
| **Throughput** | Data volume per device per hour, network bandwidth utilization |
| **Power** | Battery level per sensor, estimated remaining lifespan |
| **Data Quality** | Missing reading rate, sensor drift frequency, calibration error rate |
| **Security** | Unauthorized access attempts, certificate expiry status |
| **Coverage** | Signal strength (RSSI) per zone, geographic dead spots |

Collecting these metrics enables SLA reporting for city departments and early identification of degraded nodes before they fail completely.

### (b) Edge computing and real-time analytics improving efficiency

**Edge Computing:**
- Processing data at edge gateways (installed at traffic junctions or lamp posts) eliminates the need to send raw sensor readings to a central cloud.
- Local filtering retains only anomalies and aggregated summaries—e.g., "average PM2.5 over 5 minutes exceeded 150 µg/m³"—reducing data volume by up to 90%.
- Latency for time-critical actions (e.g., adjusting traffic signal timing based on congestion) drops from seconds to milliseconds.

**Real-Time Analytics:**
- Stream processing frameworks (Apache Flink, Apache Kafka Streams) on edge nodes detect events such as accident congestion or pollution spikes and trigger alerts instantly.
- Fog computing nodes aggregate data from multiple edge gateways and apply city-wide analytics (e.g., traffic flow optimization across corridors) before sending summarized results to cloud.
- This tiered architecture ensures that city dashboards reflect near-real-time conditions without incurring prohibitive cloud egress costs.

### (c) Scalability and resilience strategies for large-scale IoT

- **Lightweight Protocols:** Use MQTT (publish-subscribe) or CoAP (lightweight REST for constrained devices) instead of HTTP to support tens of thousands of concurrent devices on limited bandwidth.
- **Hierarchical Architecture:** Sensors → Edge Gateways → Fog Nodes → Cloud. Each tier aggregates and filters, preventing the cloud from being overwhelmed.
- **Device Provisioning Automation:** Zero-touch enrollment using X.509 certificates (e.g., AWS IoT Fleet Provisioning) scales to thousands of devices without manual configuration.
- **OTA (Over-the-Air) Updates:** Firmware updates pushed remotely ensure security patches without field visits.
- **Redundant Connectivity:** Primary LoRaWAN/NB-IoT with cellular (LTE-M) failover per gateway ensures connectivity even if one network is degraded.
- **Data Partitioning and Sharding:** Partition device telemetry by geographic zone in the data store (Apache Cassandra, InfluxDB) to scale horizontally without hotspots.
- **Resilience Testing:** Chaos engineering drills (e.g., simulating gateway failure) validate that the system degrades gracefully and recovers automatically.

---

## Q3 — Government Agency IT Infrastructure (6 Marks)

> **Scenario:** A government agency is building resilient IT infrastructure for citizen services like digital ID and tax filing.

### (a) Fundamental components and optimization

A government IT infrastructure for citizen-facing services comprises the following layers:

**Compute Layer:**
- Virtualized servers using a hypervisor (VMware vSphere, KVM) or container orchestration (Kubernetes) for workload isolation and density.
- Separate clusters for stateless web/API services and stateful database workloads.
- Right-sizing VMs and containers based on observed CPU/memory utilization to avoid over-provisioning.

**Storage Layer:**
- Redundant SAN/NAS with RAID for structured data (citizen records, tax transactions).
- Object storage (Ceph, MinIO) for documents, certificates, and audit logs.
- Tiered storage: hot NVMe SSDs for active transactions, warm spinning disk for recent history, cold archival (tape/cloud archive) for compliance retention.

**Network Layer:**
- Software-Defined Networking (SDN) for programmable routing and micro-segmentation.
- Redundant uplinks with BGP failover to two ISPs.
- DMZ architecture: public-facing web servers in a separate zone, application and database servers in internal zones.

**Security Layer:**
- Web Application Firewall (WAF) to filter malicious traffic targeting citizen portals.
- IDS/IPS for real-time threat detection.
- Identity and Access Management (IAM) with MFA for all government employees.

**Optimization Practices:**
- Automated resource reclamation for idle VMs using orchestration policies.
- Scheduled batch workloads (e.g., bulk tax computation) run during off-peak hours.
- Capacity reviews quarterly using performance trending dashboards.

### (b) Ensuring minimal downtime and service continuity

**High Availability Architecture:**
- **Active-Active Deployment:** Two geographically separate data centers both serve live traffic. In the event of a data center failure, the surviving site absorbs all traffic with no manual intervention required.
- **Recovery Objectives:** Define RTO (Recovery Time Objective) of ≤15 minutes and RPO (Recovery Point Objective) of ≤5 minutes for Tier-1 services (digital ID, tax payment). Lower criticality services may tolerate longer values.
- **Database Replication:** Synchronous replication between primary and secondary data centers for Tier-1 services ensures zero data loss on failover. Asynchronous replication is acceptable for archival systems.
- **DNS-Based Traffic Routing:** Health-check-driven DNS failover (e.g., Route 53, Cloudflare) redirects citizen traffic away from a failed site within seconds.
- **Graceful Degradation:** If a non-critical service (e.g., real-time subsidy calculation) is unavailable, the citizen portal continues to accept submissions and queues them for later processing rather than blocking.
- **Blue-Green Deployments:** Maintain two identical production environments. New releases are deployed to the inactive environment, tested, and then traffic is switched instantly—eliminating downtime during software updates.
- **Regular DR Drills:** Full failover exercises at least twice a year validate that runbooks work and teams are practiced.

### (c) Protecting critical public sector data

- **Data Classification:** Label all data assets as Public, Official, Sensitive, or Restricted. Apply access controls, encryption, and retention policies aligned to classification.
- **Encryption:** AES-256 encryption at rest for databases and file stores; TLS 1.3 in transit for all service communications including internal service-to-service calls.
- **Zero-Trust Architecture:** Every access request is authenticated and authorized regardless of network location (inside or outside the data center). No implicit trust based on network segment.
- **Least-Privilege IAM:** Role-Based Access Control ensures government employees access only the data required for their specific function. Privileged access to production systems requires approval and is time-limited.
- **Audit Logging:** All access to citizen records, administrative actions, and configuration changes are logged to an immutable audit store (WORM storage) for compliance and forensic investigation.
- **SIEM:** Security Information and Event Management platform correlates logs across all systems to detect suspicious patterns (e.g., bulk citizen data export attempts).
- **Vulnerability Management:** Monthly automated vulnerability scans, quarterly penetration testing by certified ethical hackers, and a responsible disclosure program for external researchers.
- **Compliance Alignment:** Adherence to India's DPDP Act, IT Act 2000, and relevant government cybersecurity frameworks (MeitY guidelines).
- **Incident Response Plan:** A documented and tested plan covering detection, containment, eradication, recovery, and post-incident review, with defined escalation paths to CERT-In.

---

## Q4 — Global Airline Data Center (6 Marks)

> **Scenario:** A global airline is designing a new data center for reservation and flight operations systems.

### (a) Primary objectives for a mission-critical airline data center

- **Availability:** Five-nines (99.999%) uptime target for the reservation system, equating to less than 5.26 minutes of downtime per year. Flight operations systems have zero-downtime requirements during active flights.
- **Performance:** Sub-second response times for seat availability queries, booking confirmations, and check-in transactions even under global peak load.
- **Regulatory Compliance:** IATA and ICAO data handling standards; PCI-DSS for payment card processing; GDPR and local data residency regulations for passenger PII.
- **Data Consistency:** Real-time, globally synchronized flight inventory to prevent double-booking across multiple booking channels (direct, GDS, OTA).
- **Disaster Recovery:** RTO of <15 minutes and RPO near-zero for reservation data; proven failover to secondary data centers with no data loss.
- **Security:** Protection of passport information, payment card data, and frequent flyer accounts against breaches that carry severe regulatory and reputational consequences.

### (b) Architecture for scalability, performance, and high availability

- **Active-Active Multi-Site:** Primary data centers in at least two geographies (e.g., Amsterdam + Singapore) both serving live booking traffic, with real-time data synchronization. Either site can absorb 100% of traffic on failover.
- **Global Load Balancing:** Anycast-based or GeoDNS load balancing routes passengers to the nearest healthy data center, minimizing latency and distributing load globally.
- **In-Memory Caching:** Redis or Memcached clusters cache flight seat availability and pricing, reducing database read load by orders of magnitude. Cache invalidation is event-driven on booking transactions.
- **Event-Driven Architecture:** Apache Kafka streams booking events, flight status changes, and inventory updates across all systems in real time, decoupling producers from consumers.
- **Microservices:** Independent services for reservation, check-in, baggage, catering, and loyalty programs. Each scales independently based on its own demand profile.
- **Geo-Distributed Database:** A distributed SQL database (CockroachDB or Google Spanner) provides strong transactional consistency for seat inventory across all global sites without manual sharding.
- **CDN:** Customer-facing web and mobile content (seat maps, images, schedules) delivered via CDN to eliminate origin load for static assets globally.

### (c) Threats and risks relevant to airline data centers

- **DDoS Attacks:** Flash-sale or flight-deal announcements are frequently used as DDoS cover, overwhelming booking infrastructure with synthetic traffic.
- **Data Breaches:** Passenger PII (passport numbers, contact details), payment card data, and frequent flyer credentials are high-value targets for financially motivated attackers.
- **Ransomware:** Attackers encrypting reservation or check-in systems could ground flights and incur regulatory penalties, particularly if recovery causes a multi-hour operational disruption.
- **Third-Party Supply Chain Risk:** Dependence on Global Distribution Systems (Amadeus, Sabre, Travelport) means a compromise in a GDS partner propagates to the airline.
- **Insider Threats:** Employees with administrative access to booking systems or passenger data can exfiltrate or sabotage records, especially during labor disputes.
- **Single-Zone Dependency:** Data centers in a single city or region are exposed to natural disasters, power outages, or civil disruptions.
- **Legacy System Integration:** Older departure control and revenue management systems often lack modern security controls, creating attack vectors when integrated with cloud-native components.

### (d) Monitoring and access control methods

**Monitoring:**
- **24/7 Network Operations Center (NOC):** Real-time dashboards (Grafana, Datadog) showing transaction volumes, error rates, and infrastructure metrics across all global sites.
- **Application Performance Monitoring (APM):** Distributed tracing (Dynatrace, New Relic) tracks individual booking transactions end-to-end, identifying latency bottlenecks across microservices.
- **Synthetic Monitoring:** Automated scripts simulate booking flows from global locations every minute to detect degradation before customers report it.
- **SLO-Based Alerting:** Alerts fire when error budget consumption rate indicates an SLO breach is imminent, not after the breach occurs.

**Access Control:**
- **Privileged Access Management (PAM):** Solutions like CyberArk provide a vault for administrative credentials. All privileged sessions are recorded and subject to just-in-time approval workflows.
- **MFA Everywhere:** Multi-factor authentication enforced for all employee, contractor, and partner access—including VPN and cloud console access.
- **Network Micro-Segmentation:** Firewall rules restrict lateral movement; the reservation service cannot directly communicate with the HR payroll system, for example.
- **SIEM:** Correlated log analysis across all systems flags anomalies such as off-hours admin logins, bulk data exports, or failed authentication spikes.
- **Quarterly Access Reviews:** Manager-certified review of all user permissions, with automatic revocation of uncertified access.

---

## Q5 — Media Company Cloud Migration (6 Marks)

> **Scenario:** A media company migrates its video editing and distribution platform to the cloud.

### (a) CI/CD pipeline design for frequent updates in media applications

**Pipeline Structure:**
A multi-stage CI/CD pipeline for a media platform handles both application code and infrastructure changes:

1. **Source:** Code and IaC committed to Git; feature branches trigger pipeline on pull request.
2. **Build:** Docker images built and pushed to a container registry (Amazon ECR, Docker Hub). Video encoding workers containerized for consistent runtime environments.
3. **Test:** Automated test suite covering unit tests (codec wrappers, API logic), integration tests (encoding pipeline end-to-end), and performance tests (simulating concurrent video upload).
4. **Security Scan:** Static analysis (SonarQube), dependency vulnerability scanning (Snyk), and secrets detection (Gitleaks) run on every commit.
5. **Staging Deploy:** Application deployed to a staging environment that mirrors production. QA team validates new encoding profiles or UI features.
6. **Production Deploy:** Canary release routes 5% of traffic to the new version; error rate and latency monitored. Automated promotion or rollback based on defined thresholds.

**Additional Practices:**
- **Feature Flags:** New content formats or distribution features are toggled on for internal users or specific regions before full rollout.
- **Artifact Versioning:** Every build produces an immutable versioned artifact (container image tagged with Git SHA). Rollback means redeploying a previous image, not rebuilding.

### (b) Compliance and data protection in CI/CD for creative assets

- **Digital Rights Management (DRM) Integration:** Automated pipeline stage validates that all video assets are DRM-wrapped (Widevine, FairPlay) before being pushed to distribution. A build fails if DRM metadata is missing.
- **Secrets Management:** No credentials, API keys, or DRM license server URLs appear in source code. All secrets are retrieved at runtime from AWS Secrets Manager or HashiCorp Vault. Rotation is automated.
- **Content Watermarking:** Automated invisible watermarking applied to master assets before distribution, enabling leak tracing if content is pirated.
- **Immutable Audit Trails:** Every pipeline execution, deployment decision, and approval is logged to a tamper-evident audit log (e.g., AWS CloudTrail + S3 with Object Lock). This satisfies licensing agreements that require provenance tracking.
- **PII and GDPR Compliance:** Automated PII scanning tools run on logs before they are shipped to observability platforms, ensuring viewer personal data (watch history, account details) is redacted from log streams.
- **Environment Segregation:** Developers cannot push directly to production. All production deployments require pipeline execution with documented approval steps.

### (c) Infrastructure as Code with Terraform for video workloads

**Provisioning Video Storage and Compute:**

```hcl
# Parameterized object storage for raw and transcoded video
resource "aws_s3_bucket" "video_raw" {
  bucket = "${var.environment}-video-raw"
  lifecycle {
    prevent_destroy = true
  }
}

# Auto-scaling group for encoding workers
resource "aws_autoscaling_group" "encoding_workers" {
  desired_capacity = var.encoding_worker_count
  max_size         = 50
  min_size         = 2
  # Scale based on SQS queue depth (jobs waiting to be encoded)
}
```

**Key Terraform Practices for Media:**
- **Modules:** Reusable Terraform modules encapsulate patterns like "video storage bucket + lifecycle policy + CDN distribution," used consistently across dev, staging, and production.
- **Remote State:** State stored in S3 with DynamoDB locking prevents concurrent modifications from multiple engineers from corrupting the state file.
- **Variable Files per Environment:** `dev.tfvars`, `staging.tfvars`, `prod.tfvars` parameterize instance sizes and replication factors without duplicating code.
- **GPU Instance Provisioning:** Encoding-intensive workloads automatically provision GPU instances (p3 or g4dn families) via Terraform when the encoding queue exceeds thresholds—and deprovision them when the queue drains.
- **Drift Detection:** Regular `terraform plan` runs in CI detect any manual changes made outside IaC. Alerts are raised when drift is detected, enforcing that all infrastructure changes go through the pipeline.
- **CDN Configuration:** Terraform manages CloudFront distribution configurations, caching behaviors per content type, and signed URL policies for paid content—all versioned and reviewable.

---

## Q6 — EdTech Cloud Cost Optimization (6 Marks)

> **Scenario:** An EdTech company running online classes struggles with rising cloud expenses.

### (a) Forecasting models for infrastructure costs during seasonal peaks

**Challenge:** EdTech platforms experience highly predictable seasonal spikes: mid-semester exams, final exams, admission season, and orientation weeks. Costs spike dramatically during these windows and collapse afterward.

**Forecasting Approaches:**
- **Academic Calendar–Driven Models:** Overlay historical cloud usage data with the academic calendar. Peaks correlate strongly with exam dates; this correlation produces reliable cost forecasts by semester week.
- **Time-Series Forecasting:** Apply ARIMA or Facebook Prophet models to 2–3 years of historical monthly cloud spend. These models capture trend (year-over-year growth), seasonality (intra-semester cycles), and residual noise.
- **Enrollment-Correlated Regression:** Build a regression model that takes enrolled student count as an input variable and predicts compute, storage, and bandwidth consumption. A 10% increase in enrollment predicts a measurable increase in cloud spend.
- **Scenario Planning:** Maintain three forecast scenarios—base (enrollment grows 10%), optimistic (enrollment grows 30%), stress (national exam coincides with platform launch)—and pre-approve budget ranges for each.
- **Budget Alerts:** Automated cost anomaly detection (AWS Cost Anomaly Detection, Azure Cost Management) fires alerts when actual spend deviates more than 20% from forecast, enabling immediate investigation.

### (b) Factors for cloud cost models in virtual classrooms

A cloud cost model for an online classroom platform must account for:

| Cost Driver | Considerations |
|---|---|
| **Video Streaming** | Egress bandwidth is typically the largest cost. Model per-student-hour of live and recorded video consumption. CDN costs must be separated from origin compute costs. |
| **Compute** | Web application servers, video conferencing infrastructure (WebRTC media servers), quiz engines, and real-time collaboration tools all have distinct scaling profiles. |
| **Storage** | Lecture recordings accumulate continuously. Model growth rate (GB/semester) and apply lifecycle policies (hot → warm → cold) to limit active storage costs. |
| **Database** | Per-student quiz results, progress tracking, and attendance records grow linearly. Choose serverless databases (DynamoDB, Aurora Serverless) that scale to zero in off-peak periods. |
| **Licensing** | SaaS tools (Zoom, MS Teams, plagiarism detection) charge per-seat or per-usage; include in total cost model. |
| **Peak Multiplier** | Exam periods may generate 5–10x normal concurrent user load. The cost model must include the burst overhead, not just the average. |

### (c) Usage trend analysis to uncover savings

**Identifying Savings Opportunities:**
- **Idle Resource Detection:** CloudWatch/Datadog dashboards show that video servers, quiz engines, and collaboration tools sit at <5% CPU utilization during semester breaks (December–January, May–June). Auto-scaling policies or scheduled shutdown of non-essential services during these windows eliminate waste.
- **Right-Sizing:** AWS Compute Optimizer or Azure Advisor analyzes 14–30 days of utilization metrics and recommends downsizing over-provisioned instances. Switching from `m5.4xlarge` to `m5.2xlarge` for application servers that average 20% CPU saves ~50% on that instance line.
- **Reserved Instances and Savings Plans:** Baseline compute (always-on application servers, databases) is committed to 1-year Reserved Instances for 30–40% savings. Variable burst capacity uses On-Demand pricing. Batch workloads (lecture processing, grade computation) run on Spot Instances at up to 70% discount.
- **Storage Lifecycle Policies:** Lecture recordings older than 90 days automatically transition to S3 Standard-IA (Infrequent Access), and recordings older than 1 year move to S3 Glacier. This alone can reduce storage costs by 60–70% for a platform with years of accumulated content.
- **Egress Cost Analysis:** Video streaming egress is the dominant cost. Trend analysis may reveal that a high proportion of views come from specific geographies—justifying a CDN PoP addition in those regions, which dramatically reduces origin egress charges while improving student experience.
- **FinOps Culture:** Publish a monthly cost dashboard visible to each course team. When teams can see the compute and egress cost of their course content, behavior changes (e.g., compressing video, removing duplicate recordings) without mandating it.

---

# EC3 Paper — November 2025 (40%)

> **8 Questions · Closed Book · 2.5 Hours**

---

## Q1 — HCI vs Disaggregated HCI (3 Marks)

> **Scenario:** A large enterprise is evaluating a transition from traditional HCI to Disaggregated HCI (dHCI).

### (a) How architectural coupling in traditional HCI restricts independent scaling

In traditional Hyperconverged Infrastructure (HCI), compute (CPU/RAM), storage (SSDs/HDDs), and networking are physically co-located and tightly bundled within the same node (e.g., a Nutanix or vSAN node):

- **Forced co-scaling:** Adding compute capacity requires purchasing an entire new node, which also adds storage capacity—even if storage is not needed. The inverse is equally true: a workload that demands more storage must purchase unnecessary compute.
- **Rigid granularity:** Scaling increments are whole nodes (e.g., 2TB storage + 512GB RAM + 48 cores per node). There is no way to add just 10TB of storage without also adding compute resources.
- **Hardware refresh coupling:** When compute hardware becomes obsolete (typically after 3–4 years), the storage must also be replaced even if it remains functional—increasing TCO.
- **Workload homogeneity assumption:** Traditional HCI is optimized for a uniform workload mix. Environments with diverse profiles (compute-intensive machine learning alongside storage-intensive databases) face chronic over-provisioning of one resource type.

### (b) How dHCI enhances flexibility and scalability while maintaining unified management

Disaggregated HCI physically separates compute nodes from storage arrays while retaining a unified management plane:

- **Independent scaling:** Compute nodes (CPU/GPU/RAM) and storage arrays (NVMe/SAS/SATA) scale independently along their own lifecycle and capacity trajectories. An organization can add 10 compute nodes to support a new analytics workload without adding a single gigabyte of storage.
- **Best-of-breed hardware:** Compute nodes can be optimized for high-frequency CPU cores, while storage nodes are optimized for high-density, low-latency NVMe—each procured from the most suitable vendor.
- **Unified management plane:** Despite physical disaggregation, solutions like HPE dHCI (using InfoSight and Nimble Storage) present a single management interface for provisioning, monitoring, and lifecycle management across both compute and storage—preserving the operational simplicity that made HCI attractive.
- **Performance isolation:** In traditional HCI, noisy-neighbor effects occur when one VM's storage I/O saturates shared local storage on a node, impacting co-resident VMs. In dHCI, dedicated storage arrays with Quality of Service guarantees eliminate this cross-contamination.

### (c) Operational and economic benefits of dHCI for diverse workload environments

- **Cost efficiency:** Organizations pay for only the compute or storage they actually need. A workload requiring 500TB of storage and modest compute no longer forces purchase of 100+ compute nodes to achieve the storage target.
- **Independent refresh cycles:** Compute hardware refreshes every 3–5 years; enterprise storage arrays may serve reliably for 7+ years. dHCI allows each to follow its own refresh cycle without forcing simultaneous replacement.
- **Mixed workload optimization:** VDI deployments (compute-heavy, storage-light) and database servers (storage-heavy, compute-light) can coexist in the same dHCI environment without either over-provisioning their secondary resource type.
- **Reduced sprawl:** Fewer wasted resources translate directly to lower power consumption, cooling costs, and data center floor space requirements.
- **Procurement flexibility:** Individual components can be sourced from market competition rather than being locked into a single bundled vendor's node pricing.

---

## Q2 — E-Commerce Peak Load Failures (3 Marks)

> **Scenario:** An e-commerce enterprise experiences severe performance degradation during large product launches despite substantial hardware provisioning.

### (a) Architectural limitations constraining rapid scalability during demand surges

- **Static, fixed-capacity infrastructure:** Traditional on-premises hardware is provisioned for average load. Even generous over-provisioning cannot match the 10–50x traffic spikes typical of flash sales or viral product drops within minutes of launch.
- **Monolithic application architecture:** In a monolithic system, a bottleneck in one component (e.g., the product catalog service under high read load) degrades all functionality. There is no way to scale just the bottlenecked component.
- **Synchronous, tightly coupled services:** When service A (inventory check) synchronously calls service B (pricing engine) which calls service C (personalization), a slowdown at any point propagates as increased latency for the entire user request chain. Under extreme load, this causes cascading timeouts.
- **Database connection pool exhaustion:** Relational databases have finite connection limits. During a surge, thousands of application threads queue for database connections, causing request timeouts even if the database itself is not CPU-bound.
- **Absence of caching:** Without a caching layer, every user request for product details, pricing, and availability triggers a live database query. Under surge conditions, this overwhelms even well-indexed databases.
- **No pre-warming:** Instances launched reactively (after load is detected) take several minutes to become healthy, during which degradation has already impacted customers and potentially caused purchases to be abandoned.

### (b) Hybrid/cloud-bursting models for dynamic workload distribution at peak

A hybrid cloud-bursting model keeps baseline operations on owned infrastructure while elastically overflowing peak demand to a public cloud provider:

- **Baseline on-premises + cloud burst:** The static on-premises infrastructure handles predictable everyday traffic. When monitoring detects traffic approaching capacity thresholds (e.g., 70% CPU), auto-scaling policies launch equivalent instances in a connected cloud region (AWS, Azure, GCP).
- **Traffic routing:** Application-layer load balancers (or DNS-based routing) distribute traffic across both on-premises and cloud instances. The routing policy can be weighted (e.g., 60% on-premises, 40% cloud) or failover-based.
- **Stateless tiers burst first:** Frontend web servers and API layers are stateless and burst to cloud instantly. Stateful components (databases, session stores) remain on-premises or use managed cloud services with pre-provisioned read replicas.
- **CDN absorption:** A Content Delivery Network handles static asset delivery (product images, CSS, JavaScript) from edge caches globally, removing this load entirely from both on-premises and cloud origin servers—often absorbing 60–80% of total HTTP traffic during a launch.
- **Cost optimization:** Cloud instances are terminated as demand subsides post-event, so burst costs are incurred only during the spike window (hours, not months).

### (c) Observability and automation mechanisms for real-time extreme traffic management

- **Distributed Tracing:** Tools like Jaeger or AWS X-Ray trace individual user requests across all microservices. Under surge conditions, traces identify exactly which service or database call is the bottleneck within seconds, enabling targeted remediation.
- **Predictive Auto-Scaling:** Rather than scaling when CPU is already at 90% (reactive), ML-based predictive scaling analyzes historical launch patterns and pre-warms additional instances 10–30 minutes before a known event starts.
- **SLO-Based Alerting:** Alerts are configured on error budget burn rate, not just on raw metrics. If 20% of the error budget for checkout latency is consumed in 1 hour, the system escalates immediately—long before the SLO is actually breached.
- **Circuit Breakers:** When the inventory service slows beyond a threshold, the circuit breaker trips and returns a cached "in stock" approximation to the product catalog service rather than queuing requests that will time out. This maintains user-facing availability at the cost of perfect accuracy.
- **Event-Day Runbooks:** Pre-prepared automation scripts execute validated procedures (e.g., pre-warming specific instance counts, disabling non-essential analytics features to free resources) when a major launch begins.
- **Chaos Engineering:** Pre-event chaos testing (e.g., randomly terminating instances, injecting latency) validates that the system's failure-handling logic actually works before the launch, not discovered during it.
- **Dark Launch Traffic Replay:** Before a major product launch, replay last year's peak traffic (at scale) against the new infrastructure in a staging environment to validate capacity assumptions.

---

## Q3 — Global Analytics Private Cloud (5 Marks)

> **Scenario:** A global analytics firm has inconsistent performance and synchronization issues in its newly deployed private cloud platform. Compute and storage layers show saturation under load.

### (a) Capacity planning strategy balancing growth, workload profiling, and provisioning

**Step 1 — Workload Profiling:**
Categorize all workloads by resource consumption pattern:
- **Batch analytics:** High CPU/memory burst for 2–4 hours nightly; low storage IOPS.
- **Interactive dashboards:** Low sustained CPU; high read IOPS with strict latency SLA.
- **Data ingestion pipelines:** High network throughput and sequential write IOPS; moderate CPU.
- **Ad hoc query engines:** Highly variable; can consume entire cluster capacity unpredictably.

**Step 2 — Baseline Measurement:**
Instrument all workloads to capture actual peak, average, and P99 utilization for CPU, memory, storage IOPS, and network throughput over a minimum 90-day window spanning business cycles.

**Step 3 — Growth Forecasting:**
- **Short-term (3 months):** Extrapolate from current trend with ±20% confidence bounds.
- **Medium-term (12 months):** Incorporate confirmed new data pipelines and customer commitments from the business pipeline.
- **Long-term (3 years):** High-level strategic capacity aligned with company growth targets.

**Step 4 — Provisioning with Headroom:**
- Maintain a **20–30% utilization headroom** above measured peak across all resource dimensions. Headroom compensates for measurement blind spots, unexpected workload spikes, and hardware failure re-distribution.
- Tier resources: Gold (NVMe, highest performance) for production analytics; Silver (SSD) for staging; Bronze (HDD) for archival.

**Step 5 — Cloud Overflow:**
Provision cloud burst capacity (AWS, Azure) for workloads that temporarily exceed on-premises capacity. This prevents over-building permanent capacity for statistical peaks.

**Step 6 — Governance:**
A quarterly Capacity Review Board compares forecasts against actuals, adjusts models, and triggers hardware procurement aligned to delivery lead times (often 12–16 weeks for enterprise storage arrays).

### (b) Multi-layer capacity management for system stability

Saturation in an analytics platform typically originates at one layer and cascades to others. Multi-layer management addresses each independently:

**Application Tier:**
- Resource quotas per tenant/team in Kubernetes namespaces prevent any single team's workload from monopolizing cluster resources.
- Horizontal Pod Autoscaler (HPA) adds compute pods when CPU or memory utilization exceeds thresholds; Cluster Autoscaler provisions new VM nodes when pod scheduling is pending.
- Priority classes ensure production analytics jobs preempt development or batch workloads during contention.

**Infrastructure Tier:**
- NUMA-aware workload scheduling on hypervisors ensures memory-intensive analytics jobs are allocated memory local to the CPU socket, avoiding cross-NUMA latency.
- Network QoS policies prioritize interactive dashboard traffic (low latency) over bulk data ingestion (high throughput, latency-tolerant).
- Storage I/O scheduling with Quality of Service limits ensures data ingestion pipelines cannot saturate IOPS and starve interactive queries.

**Storage Tier:**
- Automated storage tiering migrates hot data to NVMe SSDs, warm data to capacity SSDs, and cold data to dense HDDs based on access frequency—without manual intervention.
- Storage capacity alerts at 70% and 85% utilization trigger proactive expansion before the system reaches critical thresholds.

**Cross-Layer Correlation:**
A unified observability platform (Prometheus + Grafana, or Datadog) correlates metrics across all three tiers. When application latency spikes, dashboards immediately show whether the cause is compute saturation, storage IOPS exhaustion, or network congestion—enabling targeted remediation rather than guesswork.

### (c) Maintaining data integrity and consistency when scaling or replicating

**Write-Ahead Logging (WAL):**
All writes are committed to a durable, sequential WAL before the database acknowledges success to the client. If a node fails mid-write, the WAL enables exact recovery of the last committed state—no partial writes survive a crash.

**Consensus Protocols:**
Distributed components (metadata stores, coordination services) use Raft or Paxos consensus algorithms. A write is only acknowledged when a majority quorum of nodes has persisted it. This prevents split-brain scenarios where two nodes independently believe they are the authority.

**Checksumming and Validation:**
End-to-end checksums (SHA-256 or xxHash) are computed on data blocks at write time and verified on every read. Silent data corruption (bit rot) is detected immediately rather than propagating into query results.

**Quorum-Based Read/Write Configuration:**
For distributed data stores (e.g., Cassandra, ScyllaDB), configure quorum reads (read from a majority of replicas) and quorum writes. This provides strong consistency guarantees: a read will always see the most recently acknowledged write.

**Consistency Levels per Workload:**
Not all analytics data requires strong consistency. Eventual consistency is acceptable for aggregated reporting metrics; strong consistency is required for financial analytics. Configuring appropriate consistency levels per data type prevents over-engineering and unnecessary performance penalties.

**Snapshot and Validation Jobs:**
Scheduled jobs periodically snapshot all replicas of a dataset and compare checksums across replicas. Divergence triggers automatic re-synchronization from the authoritative replica.

**Data Lineage Tracking:**
A data lineage system (Apache Atlas, OpenMetadata) records the origin, transformations, and destinations of every dataset. If corruption is detected, the lineage graph identifies exactly which downstream datasets are affected and enables targeted rollback rather than broad restoration.

---

## Q4 — SaaS Provider Multi-Cloud Costs (5 Marks)

> **Scenario:** A SaaS provider across multiple cloud regions faces escalating costs with limited visibility.

### (a) Comparison of key cloud cost models

| Cost Model | Description | Predictability | Flexibility | Best Fit |
|---|---|---|---|---|
| **On-Demand** | Pay by the hour/second with no commitment | Low (spend varies with usage) | Highest | Unpredictable spikes, new workloads |
| **Reserved Instances (1 or 3 yr)** | Commit to specific instance type/region for 30–72% discount | High (fixed monthly cost) | Low (change is penalized) | Stable, predictable baseline workloads |
| **Savings Plans** | Compute commitment ($/hr) for 1–3 years; applies flexibly across instance types, sizes, regions | High | Medium | Baseline compute with evolving instance type needs |
| **Spot/Preemptible** | Spare cloud capacity at 60–90% discount; can be interrupted with 2-minute warning | Very Low | High | Fault-tolerant batch, ML training, data processing |
| **Serverless (Pay-per-request)** | Billed per invocation and execution duration; zero cost at zero traffic | Medium | Highest | Highly sporadic workloads; unpredictable at very large scale |

**Recommended Mix:** Reserve baseline compute (60–70% of steady-state) with Savings Plans, use On-Demand for growth buffer, run all batch processing on Spot. This blended approach achieves 40–55% average savings compared to pure On-Demand.

### (b) Governance framework for multi-cloud financial monitoring

**1. Cost Tagging Taxonomy (Foundation):**
Establish mandatory tag standards applied to every cloud resource:
- `team:` — engineering team owner
- `environment:` — production / staging / development
- `workload:` — product area or feature name
- `cost-center:` — business unit code for chargeback
- `managed-by:` — terraform / manual (enables identifying drift)

Policy enforcement: IaC templates enforce tag requirements at provisioning time. Untagged resources are automatically flagged and subject to automated shutdown after 48 hours in non-production environments.

**2. Financial Monitoring:**
- A multi-cloud cost management platform (CloudHealth by VMware, Apptio Cloudability, or native tools—AWS Cost Explorer + Azure Cost Management + GCP Billing) provides a unified view across all cloud providers.
- Real-time dashboards break cost down by team, workload, region, and service type.

**3. Budget Forecasting and Alerting:**
- Per-team monthly budgets set at the start of each quarter based on approved forecasts.
- Automated alerts at 80% budget consumption (warning) and 100% (escalation to engineering manager and FinOps team).
- Forecast vs. actuals reviewed in monthly FinOps meeting with engineering leads.

**4. Showback and Chargeback:**
- Showback: every team receives a monthly cost report for their workloads (awareness without financial consequence).
- Chargeback: business unit P&L includes allocated cloud costs, creating strong economic incentive for teams to optimize.

**5. FinOps Practice:**
Establish a FinOps Center of Excellence with representatives from finance, engineering, and procurement. This team owns optimization targets, reviews anomalies, and maintains cloud cost policies.

### (c) Automated optimization practices

**Rightsizing:**
- AWS Compute Optimizer, Azure Advisor, and GCP Recommender analyze 2–8 weeks of utilization metrics and generate rightsizing recommendations (e.g., downsize from `c5.4xlarge` to `c5.2xlarge` for instances averaging 25% CPU).
- Recommendations are reviewed monthly by FinOps and implemented via automated IaC PRs that require engineering team approval.

**Idle Resource Elimination:**
- Automated scans identify instances, databases, and load balancers with zero or near-zero utilization over the past 7 days.
- Non-production resources are auto-terminated after 72 hours of idleness; production resources generate a Jira ticket for human review.

**Scheduled Scaling:**
- Development and staging environments scale to 10% capacity outside business hours (e.g., 8 PM–7 AM local time) and on weekends, saving up to 50% of non-production compute cost.
- Kubernetes CronJobs or AWS Instance Scheduler automate this without manual intervention.

**Storage Lifecycle Management:**
- Data stored in object storage follows automated tiering: active data in Standard, data not accessed in 30 days moves to Infrequent Access, data not accessed in 90 days moves to Glacier. Cost reduction of 60–70% on accumulating data sets.

**Continuous Feedback Loop:**
- Cost anomaly detection (AWS native or third-party) identifies unexpected spending spikes (e.g., a misconfigured NAT Gateway generating millions of bytes of unexpected egress) within hours rather than at month-end billing.
- Anomaly → automated root-cause tagging → Slack alert to owning team → remediation within 24 hours → validation that cost normalizes.

---

## Q5 — Healthcare Cloud-Native EHR (6 Marks)

> **Scenario:** A national healthcare agency is redesigning its Electronic Health Record (EHR) system using cloud-native technologies. The DevOps team must balance rapid delivery, data protection, and strict compliance.

### (a) Automated testing, monitoring, and feedback loops for healthcare resilience

**Shift-Left Testing Strategy:**
Testing begins at the earliest stage of development rather than at deployment:
- **Unit Tests:** Validate individual functions—e.g., medication dosage calculation logic, HL7 FHIR resource parsing.
- **Integration Tests:** Verify service-to-service interactions—e.g., that the lab results service correctly writes to the patient record service.
- **Contract Tests (Pact):** Ensure that API changes in one service do not break consuming services. In a microservices EHR, dozens of services exchange clinical data; contract tests catch breaking changes before they reach production.
- **Security Tests:** SAST (Static Application Security Testing) and DAST (Dynamic Application Security Testing) run automatically on every build. OWASP ZAP tests running applications for injection vulnerabilities and authentication flaws.

**Observability Stack:**
- **Distributed Tracing (OpenTelemetry):** Traces the journey of a patient record retrieval request across authentication, authorization, record service, and audit logging. Bottlenecks and latency outliers become visible.
- **Synthetic Monitoring:** Automated scripts simulate a clinician logging in and retrieving a patient record every 60 seconds from multiple regions. If any step fails or exceeds latency thresholds, an alert fires—before any real clinician is affected.
- **SLO-Based Alerting:** Define SLOs for critical operations: "99.9% of EHR record retrievals complete within 2 seconds." Alert on error budget burn rate, not just point-in-time threshold violations.

**Automated Recovery:**
- **Automated Rollback:** If a newly deployed version increases the EHR error rate above 1%, the CI/CD pipeline automatically reverts to the previous version without waiting for human intervention. In healthcare, a prolonged outage can be life-threatening.
- **Chaos Engineering (Gremlin):** Controlled failure injection (e.g., terminating database pods, injecting network latency) in a staging environment validates that the system degrades gracefully and recovers within defined RTO boundaries.

### (b) Structured Change Management for high-compliance healthcare ecosystems

Healthcare IT operates under HIPAA (in the US), IT Act 2000 and DISHA (India), and organizational accreditation standards. Change management must satisfy auditors that every modification to the system is authorized, tested, and traceable.

**Change Classification:**
- **Standard Changes:** Pre-approved, low-risk, routine changes (e.g., scaling a Kubernetes deployment to handle projected load). Executed via automated pipeline without CAB review.
- **Normal Changes:** New features, configuration changes, or dependency upgrades. Require a Change Record documenting: purpose, rollback plan, test evidence, risk assessment. Reviewed by the Change Advisory Board (CAB) weekly. Approved before a deployment window.
- **Emergency Changes:** Urgent security patches or critical bug fixes. Follow a fast-track process: immediate implementation with retrospective CAB documentation within 24 hours.

**Auditability Requirements:**
- Every change is linked to a Change Request ticket (ServiceNow/Jira) and a Git commit SHA. The chain from "business requirement → ticket → code → deployment" is navigable by auditors.
- **Separation of Duties:** The engineer who codes a change cannot approve the deployment to production. A different authorized approver (tech lead or change manager) must sign off.
- **Digital Approval Signatures:** Approvals are cryptographically signed, providing non-repudiation—auditors can verify who approved what and when.
- **Deployment Windows:** Changes to EHR production systems occur only during defined maintenance windows (e.g., 2 AM–5 AM), minimizing patient care disruption.

### (c) Versioning and collaboration best practices for large-scale IaC

**Git Branching Strategy:**
- **Trunk-Based Development:** All engineers commit to a single main branch frequently (daily or more). Feature branches are short-lived (hours to days). This minimizes merge conflicts and ensures the main branch always reflects integrated, deployable infrastructure state.
- **Environment Promotion:** Infrastructure changes flow from dev → staging → production via GitOps pipelines (Argo CD, Flux). No manual changes to production Kubernetes clusters.

**Module Versioning:**
- Infrastructure is organized into reusable Terraform modules (e.g., `ehr-database`, `audit-log-bucket`, `patient-api-service`).
- Modules are published to a private Terraform registry with semantic versioning (`v2.1.3`). Breaking changes increment the major version, triggering explicit opt-in by consuming teams.
- Pin module versions in consuming configurations: `source = "registry.internal/ehr/database?ref=v2.1.3"`. This prevents unintended upgrades when a module is updated.

**Code Review Requirements:**
- All infrastructure changes require review by at least 2 engineers, including one with security expertise for changes affecting IAM policies, network rules, or encryption configurations.
- Automated pre-commit hooks run linting (`tflint`), formatting (`terraform fmt`), and security scanning (`checkov`) before code even reaches the review queue.

**Documentation as Code:**
- `terraform-docs` auto-generates documentation from module input variables and outputs. Documentation stays in sync with code without manual maintenance.
- Architecture Decision Records (ADRs) are stored as Markdown files in the repository, providing a historical record of why specific design choices were made.

**Secrets and Sensitive Data:**
- No secrets, patient data, or credentials appear in IaC code or state files. Terraform uses data sources to retrieve secrets from Vault or AWS Secrets Manager at apply time.
- Terraform state files are stored with encryption in S3 with strict IAM access controls, as state files may contain resource metadata.

---

## Q6 — Multinational Retail Data Center (6 Marks)

> **Scenario:** A multinational retail organization is building a next-generation data center to handle rapid online transaction growth and global customer demand.

### (a) Design strategies for elastic scalability and fault tolerance

**Multi-Zone/Multi-Region Active-Active Deployment:**
The data center architecture spans at least two geographically distinct regions (e.g., Mumbai + Singapore for Asia-Pacific). Both regions serve live customer traffic simultaneously. If one region experiences a failure, global load balancers redirect all traffic to the surviving region within seconds—no manual failover intervention required.

**Predictive Auto-Scaling:**
Retail traffic is highly predictable: Black Friday, Diwali, end-of-season sales. Auto-scaling policies combine reactive scaling (triggered by real-time CPU/request-rate metrics) with predictive scaling (pre-warms instances 30 minutes before known events based on historical patterns). This eliminates the scale-up latency that causes degradation at event start.

**Stateless Application Design:**
All web/API servers are stateless—they store no session data locally. Shopping cart contents and session state are stored in a distributed cache (Redis Cluster). This enables any request to be handled by any server instance, making horizontal scaling seamless.

**Event-Driven Order Processing:**
Order placement is decoupled from inventory and payment processing via a message queue (Apache Kafka). A customer receives an immediate order acknowledgment while inventory deduction and payment authorization are processed asynchronously. This prevents a slow payment gateway from blocking the customer-facing checkout flow under load.

**CDN for Global Performance:**
Product catalog, images, promotional banners, and JavaScript/CSS are served from CDN edge nodes in 50+ countries. During a flash sale, 80%+ of traffic is absorbed by the CDN, protecting origin infrastructure regardless of traffic volume.

**Circuit Breakers and Bulkheads:**
If the personalization service (product recommendations) becomes slow under load, circuit breakers prevent cascading slowdowns from reaching the core checkout flow. Bulkheads ensure the payment processing service has dedicated resource pools isolated from less-critical services.

### (b) Security and operational vulnerabilities in large-scale retail

**Payment Card Security (PCI-DSS):**
Retailers process millions of card transactions. PCI-DSS compliance mandates encryption of card data, network segmentation of cardholder data environments, quarterly vulnerability scans, and annual penetration testing. Non-compliance carries fines and the loss of card processing rights.

**DDoS During Promotions:**
Flash sales and exclusive product drops attract not only genuine customers but also automated bot traffic (scalpers) and adversarial DDoS attacks. The correlation between public promotional announcements and attack timing is well-established.

**Third-Party Supply Chain Risks:**
Retail infrastructure integrates with payment gateways, logistics APIs, ERP systems, and marketing platforms. A compromise in any third-party partner creates an entry vector into the retailer's environment.

**Data Privacy Across Jurisdictions:**
Operating globally means complying with GDPR (EU), India's DPDP Act, CCPA (California), and other regulations simultaneously. Customer PII handling, consent management, and data residency requirements must be satisfied in each jurisdiction.

**Insider Threat:**
Seasonal workforce expansion during sales periods introduces a higher population of employees with varying access levels. Terminated employees' access not being revoked promptly is a documented vulnerability.

**Legacy POS Integration:**
Point-of-sale systems in physical stores often run older operating systems with known vulnerabilities. When integrated with cloud-based inventory and loyalty systems, they create attack vectors if not properly segmented.

### (c) Access control and continuous auditing mechanisms

**Zero-Trust Architecture:**
Every request—whether from a customer browser, an internal service, or an administrative user—must be authenticated and authorized. Network location (inside or outside the corporate network) confers no implicit trust. All traffic is encrypted in transit; all identities are verified.

**Privileged Access Management (PAM):**
Administrative access to production systems is managed through a PAM solution (CyberArk, BeyondTrust). Administrators check out credentials from a vault for defined time periods; all privileged sessions are recorded and stored for forensic review. Standing administrative access to production databases is eliminated.

**Just-in-Time (JIT) Privilege Escalation:**
Engineers do not have permanent elevated permissions. When a production incident requires elevated access, a JIT request triggers an approval workflow. Elevated permissions are granted for a specific task and specific duration (e.g., 2 hours), then automatically revoked.

**Continuous Audit Logging:**
All API calls, database queries, configuration changes, and administrative actions are logged in real time to an immutable log store (AWS CloudTrail + S3 with Object Lock, or equivalent). Logs cannot be modified or deleted—ensuring a forensically reliable audit trail.

**SIEM with Behavioral Analytics:**
Security Information and Event Management (SIEM) ingests logs from all systems and applies behavioral analytics models to detect anomalies: unusual login times, data export volumes inconsistent with role, or access from unexpected geographies. Alerts fire in real time to the security operations team.

**Automated Compliance Reporting:**
Scheduled jobs scan the cloud environment against CIS Benchmark controls, PCI-DSS requirements, and internal policy rules. Compliance scores are reported to leadership monthly, and failing controls trigger automated remediation tickets.

**Regular Penetration Testing and Red Team Exercises:**
Quarterly penetration testing by certified external teams, and annual red team exercises that simulate sophisticated adversaries, continuously validate the effectiveness of controls and identify gaps before attackers do.

---

## Q7 — Financial Services Resilience (6 Marks)

> **Scenario:** A financial services provider experiences regional outages due to single-zone deployments and limited disaster recovery. The company plans to redesign for resilience and business continuity.

### (a) How dynamic business and technology landscapes influence resilient system design

**Regulatory Evolution:**
Financial services operate under continuously evolving regulation (Basel III, RBI's Business Continuity guidelines, SEBI regulations). Resilient design must accommodate new compliance requirements without full architectural rework. Systems should be modular so that regulatory mandates (e.g., mandatory RTO/RPO targets for payment systems) can be implemented in isolated components without destabilizing the whole.

**Market Volatility and Demand Spikes:**
Financial markets generate extreme, unpredictable transaction volume spikes—IPOs, budget announcements, market crashes. A system designed for average load that cannot scale to 10–50x during these events fails precisely when it matters most to customers and regulators.

**Mergers and Acquisitions:**
Financial institutions frequently acquire other firms or integrate with payment networks. Architecture must be composable—new systems should be integrable without requiring the redesign of core transaction processing.

**Evolving Threat Landscape:**
Nation-state actors, ransomware groups, and insider threats targeting financial systems grow more sophisticated annually. Resilient design must incorporate defense-in-depth, not perimeter-only security—assuming breach and designing for recovery, not just prevention.

**Customer Expectation of 24×7 Availability:**
Digital banking customers expect continuous availability for transfers, payments, and account access. Planned downtime windows are no longer acceptable. This drives design toward rolling updates and zero-downtime deployment patterns.

### (b) Architectural approaches to strengthen fault tolerance

**Active-Active Failover:**
Two or more data centers (or cloud regions) each process live transaction traffic simultaneously. Each site is capable of handling 100% of load independently. Synchronous replication ensures both sites reflect identical committed transaction state. If one site fails, traffic routes to the other within seconds with no data loss—this is the only architecture that can guarantee near-zero RPO and near-zero RTO simultaneously.

**Distributed Quorum Systems:**
Critical coordination data (system configuration, leader election, distributed lock state) is managed by a quorum-based system (etcd, Apache ZooKeeper, Consul). Changes require agreement from a majority (quorum) of nodes before taking effect. This prevents split-brain scenarios where two components independently believe they are authoritative after a network partition.

**Geo-Distributed Transactional Databases:**
For payment and core banking records requiring strong consistency across geographic sites, geo-distributed databases (Google Spanner, CockroachDB) provide externally consistent transactions globally—combining ACID guarantees with geographic distribution without traditional sharding complexity.

**Event Sourcing:**
All state changes in the financial system are recorded as an immutable sequence of events (transactions, account updates). The current system state can be reconstructed from the event log at any point. After a failure, replaying events from the log to a clean instance recovers the system without requiring a traditional database restore—and provides a forensically complete audit trail.

**Bulkhead Isolation:**
Core payment processing, fraud detection, reporting, and customer onboarding each have dedicated resource pools. A resource exhaustion event in reporting (e.g., a runaway analytics query) cannot consume resources allocated to payment processing.

### (c) Recovery strategy integrating automation, failback, and consistency validation

**Recovery Objectives:**
- Tier-1 (payment processing, core banking): RTO ≤ 4 hours, RPO ≤ 15 minutes.
- Tier-2 (internet banking, mobile app): RTO ≤ 8 hours, RPO ≤ 1 hour.
- Tier-3 (reporting, analytics): RTO ≤ 24 hours, RPO ≤ 4 hours.

**Automated Failover:**
DNS health-check routing (Route53 health routing, Cloudflare load balancing) detects primary site unavailability within 10–30 seconds and automatically redirects traffic to the secondary site. Automation scripts (Ansible playbooks, Terraform configurations) bring services to operational state on the secondary site without requiring manual SSH commands under pressure.

**Data Consistency Validation Post-Failover:**
Before declaring recovery complete:
1. Transaction count reconciliation: verify that the transaction count in the secondary matches the primary's last known state.
2. Checksum validation: compare checksums on critical tables (account balances, pending transactions) between the failed primary (when accessible) and the active secondary.
3. Regulatory reporting reconciliation: confirm that any transactions processed during the outage window are captured in regulatory reporting streams.

**Failback Procedure:**
Recovery is not complete when the primary site is restored—failback must be planned:
1. Replay event logs from the secondary to the primary, catching up all transactions that occurred during the outage.
2. Run full consistency validation (checksums, counts, spot-checks of recent transactions).
3. Switch traffic back to primary during a low-volume window.
4. Run secondary in shadow mode for 24 hours to validate no divergence before demoting it back to standby.

**Quarterly DR Drills:**
Full end-to-end failover drills (announced and unannounced) quarterly. Results are measured against RTO/RPO targets and deficiencies feed back into architecture improvements.

---

## Q8 — Insurer Privilege Sprawl (6 Marks)

> **Scenario:** A multinational insurer discovers over-privileged user accounts and service roles across its cloud ecosystem during a compliance audit.

### (a) Security implications of privilege sprawl in a large-scale multi-tenant cloud environment

**Expanded Blast Radius:**
When every employee, service account, and contractor has broad permissions, compromising a single credential grants an attacker access to far more resources than necessary. A phishing attack on a junior analyst's account that has been granted administrator privileges (due to sprawl) is equivalent to compromising an administrator.

**Lateral Movement:**
Once inside the environment, an attacker with over-privileged credentials can move laterally—accessing policyholder data, actuarial models, reinsurance contracts, and financial systems—without triggering alerts because all these accesses appear within the account's granted permissions.

**Insider Threat Amplification:**
Malicious or negligent insiders with excessive permissions can exfiltrate sensitive data (claim histories, medical records, premium structures) or accidentally delete critical datasets. Detection is harder when the action is within the account's permission boundary.

**Regulatory and Compliance Risk:**
IRDAI (Insurance Regulatory and Development Authority of India), GDPR, and HIPAA-equivalent frameworks require demonstrable least-privilege enforcement. Audit discovery of privilege sprawl directly triggers regulatory findings, remediation mandates, and potential fines.

**Audit Accountability Failure:**
When multiple users or services share administrative roles or when permission assignments are undocumented, audit logs cannot be reliably attributed to specific individuals. Non-repudiation—a fundamental requirement for financial services audit—is compromised.

**Legacy Permission Accumulation:**
In long-lived cloud environments, permissions are typically added (for project needs, troubleshooting, temporary access) but rarely removed. This "permission creep" means even current employees accumulate access to systems they no longer work with, and departed employees' service accounts may remain active in automated pipelines.

### (b) Role management framework combining RBAC, ABAC, and JIT

**Foundation: Role-Based Access Control (RBAC)**

Define job-function-aligned roles that map to the minimum permissions required for each function:
- `claims-adjuster-read`: read access to claims in assigned region.
- `underwriter-write`: read/write access to policy issuance within approved limits.
- `actuary-data-access`: read access to anonymized policyholder datasets.
- `platform-admin`: infrastructure administration (never assigned to application users).

Users are assigned one or more roles based on their job function. Role definitions are version-controlled and reviewed quarterly. RBAC provides the structural baseline—predictable, manageable, auditable.

**Layer 2: Attribute-Based Access Control (ABAC)**

RBAC cannot express nuanced access rules without role explosion (hundreds of micro-roles). ABAC applies dynamic policies based on request attributes at evaluation time:
- **User attributes:** department, seniority, geographic location, security clearance level.
- **Resource attributes:** data classification (public / confidential / sensitive), data residency region, record age.
- **Environmental attributes:** time-of-day, device posture (managed vs. unmanaged), network location.

Example ABAC policy: `Underwriters in the India region may write to policies in the India data store during business hours from managed devices only.` This single policy replaces dozens of RBAC roles that would otherwise be needed to express geographic and temporal constraints.

**Layer 3: Just-in-Time (JIT) Privilege Assignment**

No standing elevated access. Engineers and administrators do not possess administrator credentials permanently:
- An engineer needing elevated access submits a JIT request specifying: task, target resource, duration required (e.g., 2 hours).
- The request triggers an automated approval workflow: manager or peer approval required for standard elevation; dual approval for production database access.
- Upon approval, the identity provider grants the elevated role for the specified duration only.
- At expiry, permissions are automatically revoked with no action required from the user or approver.
- All JIT sessions are logged with the original request, approvals, and actions taken during the session.

**Service Account Governance:**
Service accounts (used by automated pipelines and integrations) follow the same least-privilege model:
- Each service account is scoped to the single service it supports (not shared across multiple services).
- Service account credentials rotate automatically (90-day maximum lifetime, shorter for high-sensitivity services).
- Service accounts that have not authenticated in 30 days are automatically flagged and disabled pending review.

### (c) Continuous monitoring and remediation for least privilege enforcement

**Privileged Access Management (PAM) Platform:**
Deploy a PAM solution (CyberArk, BeyondTrust, HashiCorp Vault) that:
- Vaults all privileged credentials—administrators never know the actual password; they check out a session.
- Records full video and keylog of every privileged session for forensic review.
- Provides session termination capability: security team can terminate a live session instantly if suspicious activity is observed.

**Access Certification Campaigns:**
Quarterly access reviews require every manager to certify the permissions of their direct reports. The review interface presents current access alongside a risk score (based on permission breadth and recent usage). Certifying access that is never used triggers a remediation recommendation. Uncertified access is automatically revoked after the certification window closes.

**Permission Creep Detection:**
Automated tooling (AWS IAM Access Analyzer, Azure AD Access Reviews, or Prisma Cloud) continuously evaluates the gap between granted permissions and actually-used permissions over a rolling 90-day window. Accounts where granted permissions exceed used permissions by more than 50% generate a rightsizing recommendation.

**Orphaned Account Detection:**
Accounts that have not authenticated in 30 days are automatically disabled; accounts inactive for 90 days are scheduled for deletion pending HR confirmation. This prevents departed employees' credentials from remaining as dormant entry points.

**SIEM Integration with Behavioral Analytics:**
SIEM (Splunk, Microsoft Sentinel, IBM QRadar) ingests all IAM logs and applies user behavior analytics (UEBA):
- Baseline normal behavior per user (typical access hours, typical resources accessed).
- Alert when behavior deviates significantly: a claims adjuster accessing actuarial databases at 3 AM from an unusual location triggers immediate investigation.
- Correlate access events with threat intelligence feeds to identify compromised credentials.

**Policy Enforcement via IaC:**
All IAM policies are defined as code (Terraform, AWS CDK). Manual changes to IAM policies in the cloud console are detected as drift and trigger automated alerts. This ensures the documented, reviewed policy is the enforced policy—preventing shadow permission grants.

**Continuous Compliance Scoring:**
Automated daily scans measure the environment against CIS Cloud Foundations Benchmarks and internal least-privilege standards. A compliance score (0–100) is reported to the CISO weekly, with failing controls categorized by severity and assigned automatic remediation tickets with defined SLAs.

---

*Answers prepared based on infrastructure management principles as taught in SS-ZG538 | BITS Pilani WILP*
