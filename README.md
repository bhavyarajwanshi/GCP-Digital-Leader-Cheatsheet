☁️ Google Cloud Digital Leader: Complete Study Notes


1. Cloud Service Models
IaaS (Infrastructure as a Service)
IaaS allows organizations to lease the resources they need instead of having to buy hardware outright, and they only pay for what they use. This helps to reduce their capital expenditures and transform them into operational expenses.
The cloud provider manages the infrastructure, and businesses can concentrate on installing, configuring, and managing software and keeping their data secure.
* Cloud: Infrastructure
* Business: Installing, configuring, managing, and data security
Example: Compute Engine (create and run VMs) and Cloud Storage (store any type of data).
Benefits:
* Economical: Pay for what you use.
* Efficient: Resources are available when needed.
* Productivity: Provider is responsible for setting up and maintaining physical infra and IT.
* Reliable: No single point of failure.
* Scalable.
Use Cases:
* Having an unpredictable workload or needing to respond quickly to fluctuations.
* High business growth and infrastructure scalability.
PaaS (Platform as a Service)
Offers a cloud-based platform for developing, running, and managing applications. Developers can build and use the platform to create apps. It includes built-in software components and low-code options.
Example: Cloud Run (fully managed serverless for hosting and scaling) and BigQuery (data warehouse to manage and analyze data).
Benefits:
* Reduces development time.
* Direct coding with no installing.
* Scalable (takes advantage of inherent scalability).
* Reduces management.
* Flexible.
Use Cases:
* Create unique and custom apps with low investment and infra management.
* Rapidly test and deploy apps.
* Grow and update apps as quickly as possible.
* Reduce time-consuming tasks (maintenance).
SaaS (Software as a Service)
Offers an entire app managed by the cloud provider. It hosts the app in the cloud and delivers it through a browser. No download or installation is required. It is appealing because it abstracts technology completely from the consumer. There is no infra responsibility; all responsibility lies with the cloud.
Example: Google Workspace (Drive, Docs, etc.).
Benefits:
* Low maintenance.
* No need to install the app on each computer.
* Manages all potential tech issues such as data, servers, and storage.
* Cost-effective subscription model.
* Flexible and accessible from anywhere.
* Suitable for organizations requiring minimal customization.

2. Model Summaries
* IaaS: Highly flexible and scalable while maintaining control of infra. Requires the most management responsibilities and technical expertise.
* PaaS: Platform design for building software products. Cost-effective to build apps; requires some technical expertise and less management.
* SaaS: For users who want features ready to use with no installation. Requires the least management responsibilities, technical expertise, and less control/customization.

3. Data and Storage
Data Types
* Structured data is saved in data warehouses, whereas semi-structured data is in data lakes.
* 80% of data is unstructured.
* BLOBs and other unstructured data are stored in their native format in a data lake.
Database Services
* Cloud SQL: Common database; local.
* Cloud Spanner: Enterprise-grade, fully managed service. Combines SQL, transactions, and massive data amounts (1 billion requests/sec). Offers high availability and higher performance.
* Cloud BigQuery: Fully managed, petabyte-scale, and cost-effective data warehouse for vast amounts of data in real time. Serverless, high speed, and scalable. Supports real-time analytics with streams from Pub/Sub, Dataflow, and Datastream.
* Bigtable: Scalable NoSQL for large analytical and operational workloads. Key-value store with low latency. Stored in instances with up to 4 nodes in different zones. (e.g., time-series data, marketing/financial data, IoT).
* Firestore: Fully managed, scalable, serverless NoSQL. Live synchronization and offline mode allow multi-user mobile and web apps. (Use cases: live asset and activity tracking, real-time media, and product catalogs).
Cloud Storage (Data Lake)
* Data Lake: Stores unstructured data (docs, videos, images).
* Buckets can be regional or multi-regional; supports folders and subfolders.
* Information is granted by team or people.
* Storage Classes:
    * Standard: Most frequent access.
    * Nearline: Once per month.
    * Coldline: Once every 90 days.
    * Archive: Less than once a year.

4. Compute and Modernization
Definitions
* VMs: Host all kinds of machines; creates a full version of hardware.
* Containers: Faster startup, customization, and app portability. Only virtualize the OS, making it easier to isolate and repair issues that may arise.
* Kubernetes: Open-source container orchestration platform.
* Serverless (App Engine, Cloud Function, Cloud Run): Code execution is fully managed by the cloud. Features include zero management, instant scaling, billing only when code executes, faster development and deployment, and reduced latency.
Product Grouping
* Virtual Machines: Compute Engine, Bare Metal, VMware Engine.
* Containers: Kubernetes Engine, Anthos, Cloud Run.
* Serverless: App Engine, Cloud Function, Cloud Run.
Service Details
* Compute Engine: Supports VMs or instances. Takes time to boot and is customizable with predefined configurations. Not for containers; slow at scaling.
* Bare Metal: Supports specialized, high-performance workloads (e.g., Oracle DB). GCP connectivity offers 2ms latency.
* VMware Engine: Supports VMware-based apps. Suitable for private cloud; often used for "lift and shift" scenarios.
* Kubernetes: Clusters of VMs used in CI/CD.
* Anthos: Platform for working with hybrid/multicloud and Google Cloud. Runs Kubernetes Engine; useful in migration scenarios.
* Cloud Run: Fully managed, scales down to 0 instances. Straightforward deployment of microservices. Portable. Not possible if not containerized. Billed only when code executes. Integrates with CI/CD.
* App Engine: Fully managed serverless (PaaS). Very rapid scaling; great for websites. No request management.
* Cloud Function: Event-driven serverless. Runs code with no servers; triggers directly.
* Cloud Run: Serverless platform, rapid effortless scaling, integrates with other GCP, no customization.

5. Modernization & Integration
Legacy Systems
* Traditional/Monolithic: To change one thing, everything needs to be changed.
* Spaghetti Code: Difficult to update.
* Legacy Limits: Cannot match the scale and velocity of modern cloud computing systems. Data is often locked in older systems that cannot properly connect to newer systems. Older systems typically work only with batch data and are unable to process streaming data in real time. Data locked in legacy systems limits the growth of the company.
Integration Tools
* Apigee: GCP tool for developing and managing APIs. Supports the entire API lifecycle and connects legacy systems and apps.
* Pub/Sub: Distributed messaging service that can receive messages from various device streams (e.g., gaming events, IoT devices, and application streams).
* Dataflow: Creates a pipeline to process both streaming data and batch data.

6. Operations & Monitoring
Concepts
* Virtual Machines: Virtualize an entire machine down to the hardware layers.
* Containers: Only virtualize software layers above the operating system level.
* Visual Dashboard: Fully customizable dashboards, as well as built-in default options for full data visualization.
* Health Monitoring: Associate uptime checks with URLs, groups, or resources.
* Service Monitoring: Set, monitor, and alert your teams as needed, based on Service Level Objectives (SLOs).
* Data Studio: While it is a good tool for visualizations, it does not include the data analytics aspect needed for this task.
* Looker: Google Cloud's business intelligence tool. Perfect for analyzing and visualizing company-generated data. Helps explore, analyze, and share real-time business analytics. Built-in custom data visualization and dashboard. Integrates with BigQuery, Bigtable, and Cloud Storage.
* Cloud Profiler: Helps optimize CPU and memory usage, thus keeping costs in line.
* Cloud Trace: Used to identify and optimize the latency of deployed applications.
* Cloud Logging: Fully managed service to store, search, analyze, monitor, and alert on logging data and events from Google Cloud and AWS. (Read/write logs, query logs, export to others).
* Cloud Debugger: Used for inspecting code.
* Cloud Monitoring: Collects measurements of the GCP resources used and visualizes them.

7. AI and Machine Learning (AutoML)
AutoML: Trains models without coding and allows custom training of models.
Process: Create dataset and upload data → Train ML model on your data → Upload and store model → Deploy model to URL for predictions → Request and receive predictions → Manage models.
* AutoML Natural Language: Supervised learning to train computers to recognize patterns from labeled data.
* AutoML Tables: Ingests structured data to predict a value in one column (numeric or text).
* AutoML Vision: Works with labeled images to identify content (full images or bounding boxes).
* AutoML Video Intelligence: Train models with videos for action recognition, classification, or object tracking.

8. Migration and Security
Migration Tools
* Migrate for Compute Engine: Fully managed service to migrate VMs from on-premise to Compute Engine. Provides test clone capability for pre-migration validation and replicates instance data to GCP with zero interruption.
* Migrate for Anthos and GKE: Modernizes your app to cloud-native status. Transforms workloads from source VM to target container. Includes fit assessment. Performs migration via GCP console API. Migrates workloads to GKE Autopilot or Cloud Run.
* VMware Engine: Lift-and-shift ready. Used for migrating data centers, demand spikes, disaster recovery, and high-performance apps.
Security Concepts
Defense in Depth: Hardware > Software > Storage > Identity > Network > Operation.
* Cloud Armor: Protects against SQL injection attacks by blocking traffic from IP addresses.
* Security Command Center: Security management and risk platform. Prevent, detect, and respond to threats from a single pane of glass. Integrates and monitors many security services on GCP or external. Identifies security compliance violations and misconfigurations.
* Web Security Scanner: Detects key vulnerabilities in App Engine, Compute Engine, and Kubernetes (XSS, flash injection, mixed HTTPS/HTTP content, text passwords). No DDoS protection. Crawler-based; supports public URLs and IPs. Standard tier supports custom scans; Premium tier supports managed scans. Cannot block injection attacks.
* Shields Up: Edge-level, enterprise-grade DDoS protection and Web Application Firewall (WAF). Leverages Load Balancing. Mitigates top ten risks including authentication, SQL injection, and XSS. Allows or denies traffic by IPs. Preview changes before pushing live. Configure WAF rules to reduce false positives. References named IP address lists from CDN partners (Fastly, Cloudflare, Imperva).
* Event Threat Detection: Identifies threats in near real-time by monitoring and analyzing Cloud Logging. Threats are defined by rules. Quickly detects attacks like malware, brute force, and bitcoin/crypto mining. Create custom rules by running queries on logs exported to BigQuery.
* Cloud Data Loss Prevention (DLP): Inspection, classification, and de-identification. Works for streams of data, structured text, Cloud Storage, BigQuery, and images.

9. IAM (Identity and Access Management)
Key Concepts
* IAM Definition: Who has access to which resources.
* Who (Principals): Google account, service account, Google group (collection of Google and service accounts), Google Workspace account, Cloud Identity domain, all authenticated users, all users.
* Access (Roles):
    * Primitive Roles: Owner, Editor, and Viewer.
    * Predefined: e.g., Billing account administrator, Kubernetes Engine developer, Storage object creator/viewer, Cloud SQL editor/instance user, Security admin.
    * Custom Roles: User-defined.
* Which (Resources): VM instance, GKE cluster, storage bucket, Pub/Sub topic, organization, folder, project.
* Cloud IAM: Globally manages access control for organizations. Resource access is granted to roles, and roles are granted to principals. IAM access can be granted to external identities (e.g., AWS, on-prem AD) using Workload Identity Federation.
Resource Hierarchy
Resources << Project << Folders << Organization

10. Security Service Summary Table
Service	Use Case	Key Features
Cloud Armor	Web application and service protection	DDoS protection, WAF capabilities, IP whitelisting, URL mapping, security policies.
Security Command Center	Security and risk visibility across GCP resources	Centralized security dashboard, asset inventory, threat detection, security health monitoring.
Web Security Scanner	Web application vulnerability scanning	Automated scanning, detection of common vulnerabilities (XSS, SQLi, etc.), scheduled scans, integration with CI/CD.
Shielded VMs	Protection for virtual machines against rootkits and bootkits	Secure boot, vTPM (Virtual Trusted Platform Module), runtime integrity monitoring.
Event Threat Detection	Anomaly detection and threat prevention	Real-time analysis of GCP logs, machine learning-powered anomaly detection, automated threat response.
Cloud Data Loss Prevention	Data protection and compliance	Sensitive data discovery, classification and redaction, data loss prevention (DLP) policies, integration with other GCP services.
