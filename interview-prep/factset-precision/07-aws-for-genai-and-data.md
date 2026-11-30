# 07 — AWS for GenAI and Data Systems

**Role:** Python AI/ML Engineer – GenAI & LLM Systems (via Precision Technologies, end client FactSet)
**Why this file exists:** the JD doesn't name a cloud, but FactSet works with licensed financial data, and every "how would you deploy this?" question becomes a cloud question. You started as an AWS backend engineer in 2022, so AWS is where you should sound strongest.
**Status of facts:** current as of late 2026. Anything marked **(verify)** changes often. Check it in the AWS docs or console the night before.

### How every topic in this file is laid out

1. **Definition**: 1–3 sentences you can say word for word.
2. **Drill-down**: the parts, each key term defined, how it works inside step by step, types and variants, a comparison table, when to use and when not to, advantages and limitations.
3. **Theoretical example**: a worked walk-through (steps, numbers, ASCII diagrams) plus an everyday analogy, so you understand *why*.
4. **Code / config**: only where it helps, after the theory.
5. **Common traps / misconceptions.**
6. **Q&A** at the end of each section: Basic / Intermediate / Advanced / Scenario, numbered through the whole file.

---

## Table of contents

- [0. How to use this file + your real AWS stories](#0-how-to-use-this-file--your-real-aws-stories)
- [Glossary](#glossary)
- [A. Core AWS: IAM, VPC, S3, KMS, Secrets](#a-core-aws-iam-vpc-s3-kms-secrets)
  - A1 IAM · A2 VPC and endpoints · A3 S3 · A4 KMS · A5 Secrets Manager vs Parameter Store · Q&A
- [B. Compute for AI apps](#b-compute-for-ai-apps)
  - B1 Lambda · B2 ECS and Fargate · B3 EKS · B4 EC2 GPU and AWS silicon · B5 App Runner · B6 Decision table · Q&A
- [C. APIs and integration](#c-apis-and-integration)
  - C1 API Gateway · C2 ALB · C3 SQS · C4 SNS and EventBridge · C5 Step Functions · C6 Kinesis and MSK · Q&A
- [D. GenAI on AWS](#d-genai-on-aws)
  - D1 Bedrock overview · D2 InvokeModel vs Converse, streaming, tool use · D3 Quotas, throttling, cross-region, tiers, Provisioned Throughput · D4 Batch inference · D5 Prompt caching and intelligent prompt routing · D6 Guardrails · D7 Knowledge Bases · D8 Agents and AgentCore · D9 Evaluation, customization, Custom Model Import · D10 SageMaker AI · D11 Textract · D12 Comprehend · D13 Amazon Q · Q&A
- [E. Vector and search on AWS](#e-vector-and-search-on-aws)
  - E1 Vector search theory · E2 OpenSearch · E3 pgvector on Aurora/RDS · E4 S3 Vectors · E5 MemoryDB / ElastiCache · E6 DocumentDB · E7 Kendra · E8 Comparison · Q&A
- [F. Data on AWS](#f-data-on-aws)
  - F1 S3 data lake and table formats · F2 Glue · F3 Athena · F4 EMR · F5 Redshift · F6 Lake Formation · F7 DynamoDB · F8 RDS and Aurora · F9 ElastiCache semantic cache · Q&A
- [G. Observability](#g-observability)
  - G1 CloudWatch · G2 X-Ray and ADOT · G3 Bedrock observability · G4 Cost per request · Q&A
- [H. CI/CD and Infrastructure as Code](#h-cicd-and-infrastructure-as-code)
  - H1 CI/CD pipelines · H2 Containers and ECR · H3 Deployment strategies · H4 IaC: CloudFormation, SAM, CDK, Terraform · H5 Environments and secrets · Q&A
- [I. Security and compliance for financial data](#i-security-and-compliance-for-financial-data)
  - I1 Encryption · I2 Network isolation for Bedrock · I3 Audit and threat detection · I4 WAF and Shield · I5 Tenant isolation · I6 PII protection · Q&A
- [J. Cost optimization](#j-cost-optimization)
  - J1 Pricing models · J2 Right-sizing · J3 Storage and network · J4 Bedrock cost levers + worked cost example · J5 Cost visibility tools · Q&A
- [K. Well-Architected Framework + GenAI Lens](#k-well-architected-framework--genai-lens)
- [L. Two architecture walk-throughs](#l-two-architecture-walk-throughs)
- [Cheat sheet](#cheat-sheet)
- [Top 20 most likely questions](#top-20-most-likely-questions)
- [Things to verify before the interview](#things-to-verify-before-the-interview)

---

## 0. How to use this file + your real AWS stories

### The 30-second AWS pitch (when asked "how comfortable are you with AWS?")

> "I started on AWS as a backend engineer in 2022, building serverless systems on Lambda, API Gateway, SQS, SNS, Kinesis and S3. Since then I've moved into AI engineering, so the same building blocks now carry LLM workloads. I've deployed a 7B open model on SageMaker GPU instances, built document chat over files in S3, and I run production AI apps with S3, CloudFront, RDS Postgres and CloudWatch. Infrastructure is in Terraform with CI/CD pipelines. For a financial-data company I'd design around three things: keep data inside the VPC with PrivateLink to Bedrock, enforce least-privilege IAM and entitlements at retrieval time, and make token cost visible per request."

### Your real AWS work, mapped to topics (claim only what's in your portfolio)

| Your project (from portfolio) | AWS pieces | Topics it proves | Prepare |
|---|---|---|---|
| **PTBuddy + Anya** (Bridgetown) | S3 private/public buckets, presigned URL uploads, CloudFront + HLS video, RDS PostgreSQL, SES, CloudWatch structured logging; SSE token streaming; multi-model failover | S3 security, presigned URLs, CDN, RDS, logging, streaming, resilience | `[your example]` of the presigned URL flow; how you split private and public buckets |
| **HRMS / ATS** (Bridgetown) | AWS deployment, RBAC, strict data isolation between 5 business units | Tenant isolation, IAM vs app-level RBAC | `[your example]` of how isolation was enforced (row-level? schemas? separate DBs?) |
| **Kollect AI** serverless engagement | Lambda, Pinpoint, Twilio, SMS/WhatsApp/Email/IVR | Event-driven serverless, Lambda concurrency, load testing | The portfolio says about 30% better responsiveness after load testing. Know how it was measured: `[your metric + tool]` |
| **Qwen 2.5 7B deployment** | EC2, SageMaker, `ml.g5.24xlarge`, auto-scaling | GPU sizing, SageMaker endpoints, LMI/vLLM, autoscaling | Why g5.24xlarge (4x A10G, 96 GB GPU memory total); `[your example]` scaling metric, latency numbers |
| **Claude 3.5 document chatbot** | S3 + Streamlit | Ingestion, RAG basics | Where the embeddings lived: `[your example]` |
| **Infrastructure automation** | Terraform, CI/CD, containers | IaC, environments | One concrete Terraform module you wrote: `[your example]` |
| **Enterprise multi-agent RAG / TPRM** (Atlas Systems) | Check which cloud | Agents, RAG at scale | If Azure, say so and map it to AWS (table below) |

**Rule:** never invent latency, cost or volume numbers. "I don't have the exact figure in front of me, but the approach was…" is a fine answer.

### Azure to AWS translation

| Azure | AWS |
|---|---|
| Azure OpenAI / AI Foundry | Amazon Bedrock (SageMaker AI for self-hosting) |
| Azure AI Search | OpenSearch Service / Bedrock Knowledge Bases / Kendra |
| AI Document Intelligence | Textract / Bedrock Data Automation |
| Container Apps | ECS Fargate / App Runner |
| Container Registry | ECR |
| Functions | Lambda |
| Key Vault | Secrets Manager + KMS |
| Managed identity | IAM roles (task, execution, instance profile) |
| Private Endpoint | VPC interface endpoint (PrivateLink) |
| Application Insights | CloudWatch + X-Ray / ADOT |

---

## Glossary

One line per term. Learn these first, because every later section builds on them.

### Identity, network, storage, keys

| Term | One-line definition |
|---|---|
| **IAM** | AWS's service for authentication (who you are) and authorization (what you may do) on AWS APIs. |
| **Principal** | The entity making a request: an IAM user, a role session, an AWS service, or a federated identity. |
| **IAM user** | A long-lived identity with permanent credentials (password and/or access keys). |
| **IAM role** | An identity with no permanent credentials. Whoever is trusted to assume it gets temporary credentials. |
| **STS** | Security Token Service: issues temporary credentials when a role is assumed. |
| **Policy** | A JSON document of statements (Effect, Action, Resource, Condition) that allows or denies API calls. |
| **Identity-based policy** | A policy attached to a user, group or role. |
| **Resource-based policy** | A policy attached to a resource (bucket, key, queue, function) that says who can access it, including other accounts. |
| **Trust policy** | The resource policy on a role that says which principals may assume it. |
| **SCP** | Service Control Policy: an AWS Organizations guardrail that caps the maximum permissions in member accounts. It never grants. |
| **Permission boundary** | A managed policy that caps the maximum permissions one IAM identity can ever have. |
| **ABAC** | Attribute-based access control: permissions based on tags (e.g. `tenant=acme`) instead of listing ARNs. |
| **Least privilege** | Granting only the actions, resources and conditions a workload actually needs. |
| **VPC** | Virtual Private Cloud: your logically isolated private network in an AWS region. |
| **Subnet** | A range of IPs inside a VPC, tied to one Availability Zone. Public or private depending on its route table. |
| **Route table** | Rules deciding where traffic from a subnet goes (local, IGW, NAT, endpoint, peering). |
| **Internet Gateway (IGW)** | The VPC component that allows two-way internet traffic for public subnets. |
| **NAT Gateway** | Lets private-subnet resources start outbound internet connections without being reachable from outside. |
| **Security group (SG)** | A stateful virtual firewall attached to network interfaces. Allow rules only. |
| **NACL** | Network ACL: a stateless subnet-level firewall with allow and deny rules. |
| **VPC endpoint** | A private connection from your VPC to an AWS service with no internet path. |
| **Gateway endpoint** | Free endpoint type for S3 and DynamoDB, added as a route-table entry. |
| **Interface endpoint / PrivateLink** | An ENI with a private IP in your subnet that fronts an AWS or partner service. Paid per hour and per GB. |
| **Endpoint policy** | A resource policy on a VPC endpoint limiting which principals, actions and resources can pass through. |
| **ENI** | Elastic Network Interface: a virtual network card with a private IP. |
| **Availability Zone (AZ)** | One or more isolated data centers in a region. Spread across AZs for high availability. |
| **S3** | Simple Storage Service: durable, unlimited object storage organized into buckets and keys. |
| **Storage class** | An S3 price/performance tier (Standard, Intelligent-Tiering, IA, Glacier…). |
| **Lifecycle rule** | An S3 rule that automatically transitions or deletes objects by age or prefix. |
| **Presigned URL** | A time-limited URL signed with your credentials that grants one specific S3 operation on one object. |
| **SSE-S3 / SSE-KMS** | Server-side encryption with S3-managed keys / with KMS keys you control and audit. |
| **S3 Bucket Key** | A bucket-level data key that sharply reduces the number of KMS calls for SSE-KMS. |
| **Object Lock** | WORM (write once, read many) retention for S3 objects, used for compliance. |
| **KMS** | Key Management Service: creates and guards encryption keys that never leave its HSMs. |
| **CMK (customer managed key)** | A KMS key whose policy, rotation and lifecycle you control. |
| **Data key** | A symmetric key generated by KMS to encrypt your data locally. |
| **Envelope encryption** | Encrypting data with a data key, then encrypting that data key with a KMS master key. |
| **Encryption context** | Key-value pairs bound to a KMS encrypt call. Decrypt fails if they don't match. |
| **Secrets Manager** | Stores secrets with built-in rotation, versioning and cross-account sharing. |
| **Parameter Store** | SSM's hierarchical store for config and SecureString secrets, without built-in rotation. |

### Compute and integration

| Term | One-line definition |
|---|---|
| **Lambda** | Event-driven serverless functions billed per request and per millisecond of execution. |
| **Execution environment** | The isolated micro-VM (Firecracker) that runs Lambda code and is reused across invocations. |
| **Cold start** | Extra latency when Lambda must create and initialize a new execution environment. |
| **Init phase** | The part of a cold start that runs your module-level code (imports, clients). |
| **Provisioned concurrency** | Pre-initialized Lambda environments kept warm for a function alias or version. |
| **SnapStart** | Lambda feature that restores a published version from a snapshot of an initialized environment (Python 3.12+). |
| **Reserved concurrency** | A cap (and a guarantee) on concurrent executions for one function. |
| **Function URL** | A dedicated HTTPS endpoint for a Lambda function, with optional response streaming. |
| **Response streaming** | Sending response bytes to the client as they're produced instead of buffering the whole response. |
| **Lambda Web Adapter** | A Lambda extension that lets normal web apps (FastAPI, Flask) run on Lambda, including streaming. |
| **ECS** | Elastic Container Service: AWS's container orchestrator. |
| **Fargate** | Serverless compute for containers: no EC2 instances to manage. |
| **Task definition** | The ECS blueprint: image, CPU/memory, ports, env, secrets, roles, logging. |
| **Task role / execution role** | The role your app code uses / the role ECS uses to pull images, fetch secrets and write logs. |
| **EKS** | Elastic Kubernetes Service: managed Kubernetes control plane. |
| **Karpenter** | Kubernetes node autoscaler that launches right-sized EC2 (incl. GPU/Spot) on demand. |
| **Spot Instance** | Spare EC2 capacity at a deep discount that AWS can reclaim with a 2-minute warning. |
| **Inferentia / Trainium** | AWS-designed chips for inference / training, programmed through the Neuron SDK. |
| **App Runner** | Fully managed "container or source to HTTPS URL" service. |
| **API Gateway** | Managed front door for APIs: REST, HTTP and WebSocket types. |
| **Integration timeout** | Max time API Gateway waits for the backend. 29 s default on REST. |
| **Lambda authorizer** | A Lambda that API Gateway calls to decide whether a request is allowed. |
| **ALB** | Application Load Balancer: layer-7 HTTP/HTTPS load balancer with path and host routing. |
| **Idle timeout** | How long an ALB keeps a connection open with no data flowing (default 60 s). |
| **SSE (Server-Sent Events)** | One-way HTTP streaming from server to browser. The standard way to stream LLM tokens. |
| **SQS** | Simple Queue Service: a fully managed message queue for decoupling producers and consumers. |
| **Visibility timeout** | How long a received SQS message stays hidden from other consumers. |
| **DLQ** | Dead-letter queue: where messages go after failing `maxReceiveCount` times. |
| **FIFO queue** | SQS queue with ordering per message group and deduplication. |
| **Long polling** | `ReceiveMessage` waits up to 20 s for messages, reducing empty responses. |
| **Idempotency** | Processing the same message twice gives the same result as once. |
| **SNS** | Simple Notification Service: pub/sub push fan-out to many subscribers. |
| **EventBridge** | Serverless event bus with content-based routing rules, archive/replay, Pipes and Scheduler. |
| **Step Functions** | Serverless workflow orchestrator running state machines defined in Amazon States Language. |
| **Distributed Map** | Step Functions mode that runs up to 10,000 parallel child workflows over items, e.g. S3 objects. |
| **Kinesis Data Streams** | Ordered, replayable, sharded streaming log. |
| **Shard** | Kinesis unit of capacity (about 1 MB/s or 1,000 records/s in, 2 MB/s out). |
| **MSK** | Managed Streaming for Apache Kafka. |
| **Firehose** | Managed delivery of streaming data into S3, Redshift, OpenSearch, etc. |

### GenAI, vectors, data

| Term | One-line definition |
|---|---|
| **Foundation model (FM)** | A large pre-trained model (LLM, embedding, image) adaptable to many tasks. |
| **Amazon Bedrock** | Fully managed service giving one API, security model and bill for many foundation models, plus RAG, agents, guardrails and customization. |
| **InvokeModel** | Bedrock API that takes each model's native JSON request body. |
| **Converse / ConverseStream** | Bedrock's unified, model-agnostic chat API (messages, system, tools, guardrails), with streaming variant. |
| **Tool use (function calling)** | The model asks your code to run a declared function with JSON arguments, then continues with the result. |
| **Token** | The unit models read and write (about 3/4 of an English word). Pricing and quotas are in tokens. |
| **TPM / RPM** | Tokens per minute / requests per minute: Bedrock's on-demand quota dimensions. |
| **ThrottlingException** | HTTP 429 error when a request exceeds your Bedrock quota. |
| **Inference profile** | A Bedrock resource that defines where requests route: cross-region (system-defined) or application (yours, taggable). |
| **Cross-region inference** | Routing requests across several regions in a geography (or globally) for more throughput. |
| **Application inference profile** | A user-created inference profile you tag to track cost and usage per app or tenant. |
| **Service tier** | Per-request Bedrock choice: Priority, Standard (default), Flex, or Reserved. |
| **Provisioned Throughput** | Purchased dedicated Bedrock model units for guaranteed capacity, hourly or on commitment. |
| **Batch inference** | Asynchronous Bedrock job over a JSONL file in S3, at a discount. |
| **Prompt caching** | Reusing the processed prefix of a prompt across calls to cut cost and latency. |
| **Cache point** | Marker in a Converse request that ends the cacheable prefix. |
| **Intelligent prompt routing** | Bedrock router that sends each request to the cheaper of models in one family when quality is predicted equal. |
| **Guardrails** | Bedrock's configurable input/output safety layer: content, topics, words, PII, grounding, automated reasoning. |
| **Contextual grounding check** | Guardrail that scores whether an answer is supported by the source and relevant to the query. |
| **Knowledge Base (KB)** | Bedrock's managed RAG: ingest, parse, chunk, embed, store, retrieve, generate with citations. |
| **RAG** | Retrieval-Augmented Generation: retrieve relevant documents, then have the LLM answer from them. |
| **Chunking** | Splitting documents into retrievable pieces (fixed, hierarchical, semantic). |
| **Embedding** | A dense numeric vector representing the meaning of text or images. |
| **Reranker** | A model that re-scores retrieved candidates for relevance to the query. |
| **Agents for Bedrock** | Managed, configuration-driven agents with action groups and KB access. |
| **Action group** | A set of tools for a Bedrock Agent, defined by an OpenAPI schema or function details and backed by Lambda. |
| **AgentCore** | AWS platform to deploy and operate any-framework agents: Runtime, Gateway, Memory, Identity, Code Interpreter, Browser, Observability, Policy, Evaluations. |
| **MCP** | Model Context Protocol: an open standard for exposing tools and data to LLM agents. |
| **Custom Model Import** | Bringing your own fine-tuned open-weight model into Bedrock for serverless inference. |
| **Fine-tuning / continued pretraining / distillation** | Training on labelled examples / on unlabelled domain text / teaching a small model from a big one. |
| **SageMaker AI** | AWS's ML platform for training, tuning and hosting your own models. |
| **SageMaker Unified Studio** | Single studio across data (Glue, EMR, Athena, Redshift) and AI (Bedrock, SageMaker AI). |
| **Endpoint (SageMaker)** | A managed hosted model: real-time, serverless, asynchronous, or batch transform. |
| **Inference component** | A SageMaker unit to pack several models on one endpoint with per-model scaling. |
| **LMI container** | SageMaker Large Model Inference container (DJL Serving with vLLM/TensorRT-LLM backends). |
| **vLLM** | Open-source LLM serving engine with PagedAttention and continuous batching. |
| **Continuous (rolling) batching** | Adding new requests to a running GPU batch at each token step for throughput. |
| **Tensor parallelism** | Splitting each layer's weights across several GPUs to serve one big model. |
| **HyperPod** | SageMaker's resilient, self-healing GPU clusters for large training. |
| **JumpStart** | SageMaker's model hub for one-click deploy and fine-tune of open models. |
| **Textract** | Managed OCR plus structure extraction (tables, forms, queries, layout). |
| **Bedrock Data Automation** | Generative-AI-based extraction from documents, images, audio and video using blueprints. |
| **Comprehend** | Managed NLP: entities, sentiment, key phrases, PII detection, custom classifiers. |
| **Macie** | Discovers and classifies sensitive data (PII) in S3. |
| **Vector database** | A store that indexes embeddings for approximate nearest-neighbour (ANN) search. |
| **ANN** | Approximate nearest neighbour: fast similarity search that trades a little recall for speed. |
| **HNSW** | Hierarchical Navigable Small World: graph-based ANN index with high recall and fast queries, memory-hungry. |
| **IVF** | Inverted File index: clusters vectors and searches only the closest clusters. Needs training. |
| **Quantization (vectors)** | Compressing vectors (fp16, int8, binary, PQ) to cut memory at some recall cost. |
| **Hybrid search** | Combining lexical (BM25) and vector scores for better recall on exact terms like tickers. |
| **BM25** | Classic keyword relevance scoring based on term frequency and rarity. |
| **OpenSearch Service / Serverless** | Managed OpenSearch clusters / auto-scaled collections billed in OCUs, including vector search collections. |
| **OCU** | OpenSearch Compute Unit: the billing and capacity unit for OpenSearch Serverless. |
| **pgvector** | PostgreSQL extension adding a vector type plus HNSW and IVFFlat indexes. |
| **S3 Vectors** | S3 vector buckets and indexes for cheap, large-scale, sub-second vector storage and query. |
| **Kendra** | Managed enterprise search with connectors and permission-aware results. |
| **Data lake** | Central store (usually S3) of raw and processed data in open formats. |
| **Lakehouse / Iceberg** | Data lake plus table format (Apache Iceberg) giving ACID tables, schema evolution and time travel. |
| **S3 Tables** | Managed Apache Iceberg tables stored in S3 table buckets. |
| **Glue Data Catalog** | Central metadata store (databases, tables, schemas, partitions) for the lake. |
| **Glue crawler** | Job that scans data and infers schemas and partitions into the Catalog. |
| **Glue ETL job** | Managed Spark or Python job for extract, transform, load. |
| **Athena** | Serverless SQL over S3 data, billed per data scanned. |
| **Partitioning** | Organizing data by keys like `date=` in the path so queries skip irrelevant files. |
| **Parquet** | Columnar, compressed file format. Cheaper, faster analytics than CSV/JSON. |
| **EMR / EMR Serverless** | Managed Spark/Hive/Presto clusters / serverless Spark and Hive jobs. |
| **Redshift** | AWS's columnar MPP data warehouse (provisioned or Serverless). |
| **Lake Formation** | Fine-grained (table, column, row, cell) permissions and governance over the data lake. |
| **DynamoDB** | Serverless key-value / document NoSQL database with single-digit-ms latency at any scale. |
| **Partition key / sort key** | DynamoDB's hash key deciding item placement / range key ordering items within a partition. |
| **Hot partition** | A partition key receiving disproportionate traffic, causing throttling. |
| **GSI / LSI** | Global secondary index (different partition key, eventually consistent) / local secondary index (same partition key, different sort key). |
| **Single-table design** | Modeling many entity types in one DynamoDB table using generic keys to serve access patterns. |
| **Aurora** | AWS's cloud-native MySQL/PostgreSQL-compatible database with distributed storage. |
| **ElastiCache / MemoryDB** | Managed in-memory Redis/Valkey/Memcached cache / durable Redis-compatible in-memory database. |
| **Semantic cache** | A cache keyed by embedding similarity of prompts, returning a stored answer for near-duplicate questions. |

### Observability, delivery, security, cost

| Term | One-line definition |
|---|---|
| **CloudWatch** | AWS's metrics, logs, alarms, dashboards and observability service. |
| **Logs Insights** | CloudWatch's query language for searching and aggregating logs. |
| **EMF** | Embedded Metric Format: structured JSON log lines that CloudWatch turns into metrics automatically. |
| **X-Ray** | AWS distributed tracing service. |
| **ADOT / OpenTelemetry** | AWS Distro for OpenTelemetry: vendor-neutral traces, metrics and logs. |
| **Invocation logging** | Bedrock setting that records full prompts and responses to CloudWatch Logs or S3. Off by default. |
| **Cost allocation tag** | A tag activated in Billing so costs can be grouped by it (team, app, tenant). |
| **CI / CD** | Continuous Integration (build + test every change) / Continuous Delivery or Deployment (release automatically). |
| **CodePipeline / CodeBuild / CodeDeploy** | AWS's pipeline orchestrator / managed build runner / deployment engine (blue/green, canary). |
| **OIDC federation** | CI system (e.g. GitHub Actions) exchanges a signed identity token for temporary AWS role credentials. No stored keys. |
| **ECR** | Elastic Container Registry: private Docker/OCI image registry. |
| **Blue/green deployment** | Run the new version alongside the old, then switch traffic over all at once with fast rollback. |
| **Canary deployment** | Shift a small percentage of traffic to the new version first, then the rest if healthy. |
| **Linear deployment** | Shift traffic in equal increments over time. |
| **Lambda alias** | A named pointer to a Lambda version that can split traffic between two versions. |
| **IaC** | Infrastructure as Code: defining cloud resources in versioned, reviewable code. |
| **CloudFormation** | AWS's native declarative IaC engine (JSON/YAML templates, stacks). |
| **SAM** | Serverless Application Model: CloudFormation shorthand for Lambda/API/events. |
| **CDK** | Cloud Development Kit: define infrastructure in Python/TypeScript that synthesizes to CloudFormation. |
| **Terraform** | HashiCorp's multi-cloud declarative IaC tool with its own state file. |
| **Drift** | When real infrastructure no longer matches the IaC definition. |
| **CloudTrail** | Records AWS API calls (who did what, when, from where) for audit. |
| **GuardDuty** | Managed threat detection from CloudTrail, VPC flow, DNS and runtime signals. |
| **Security Hub** | Aggregates security findings and checks against standards. |
| **AWS Config** | Records resource configuration history and evaluates compliance rules. |
| **WAF** | Web Application Firewall: rules for SQLi/XSS, rate limits and bots in front of ALB, API Gateway, CloudFront. |
| **Shield** | DDoS protection (Standard free, Advanced paid). |
| **Tenant isolation (silo/pool/bridge)** | Separate resources per tenant / shared resources with logical isolation / a mix. |
| **Savings Plans** | 1- or 3-year $/hour commitment for discounted compute (EC2, Fargate, Lambda, SageMaker). |
| **Reserved Instances** | Capacity or price commitments for specific instance types (EC2, RDS, etc.). |
| **Right-sizing** | Matching instance or memory size to real utilization. |
| **Cost Explorer / Budgets / Cost Anomaly Detection** | Analyze spend / alert on thresholds / ML-detected unusual spend. |
| **CUR** | Cost and Usage Report: line-item billing data exported to S3 for analysis. |
| **Well-Architected Framework** | AWS's six-pillar set of design best practices with review lenses (incl. a Generative AI Lens). |

---

## A. Core AWS: IAM, VPC, S3, KMS, Secrets

These five services are the foundation under every AI system on AWS. Interviewers at a financial-data company will judge your security maturity mostly from how well you explain IAM and VPC endpoints.

### A1. IAM (Identity and Access Management)

**Definition.** IAM is the AWS service that controls **authentication** (who is making a request) and **authorization** (whether that request is allowed) for every AWS API call. Permissions are written as JSON policies attached to identities or to resources, and everything is denied unless something explicitly allows it.

**Drill-down.**

*1. The parts*
- **Principal**: whoever makes the call. An IAM user, a role session, an AWS service (`lambda.amazonaws.com`), or a federated user (SSO, OIDC).
- **Identities**
  - **User**: permanent identity with long-term credentials. For humans only, and today even humans should use IAM Identity Center instead.
  - **Group**: a collection of users that share policies. Groups are not principals, so you can't put one in a trust policy.
  - **Role**: an identity with **no** permanent credentials. A trusted principal calls `sts:AssumeRole` and receives **temporary credentials** (access key, secret, session token, expiry from 15 min to 12 h).
- **Policies** (JSON documents made of statements)
  - **Statement elements**: `Effect` (Allow/Deny), `Action` (`s3:GetObject`), `Resource` (an ARN), `Condition` (extra checks such as `aws:SourceVpce`, `aws:PrincipalTag/tenant`, `aws:SecureTransport`), and `Principal` (only in resource policies).
  - **Identity-based policies**: attached to users, groups or roles. AWS-managed, customer-managed, or inline.
  - **Resource-based policies**: attached to the resource itself (S3 bucket policy, KMS key policy, SQS queue policy, Lambda resource policy, VPC endpoint policy). The only way to grant **cross-account** access without assuming a role.
  - **Trust policy**: a resource policy on a role that says who may assume it.
  - **Guardrail policies**: **SCPs** (cap a whole account or OU), **permission boundaries** (cap one identity), **session policies** (cap one assumed-role session). Guardrails never grant. They only remove.
- **ARN**: Amazon Resource Name, the unique ID of every resource, e.g. `arn:aws:s3:::fds-docs/raw/*`.

*2. How a request is evaluated, step by step*
1. AWS authenticates the caller from the signature (SigV4) on the request.
2. It collects every applicable policy: SCPs, resource policy, identity policies, permission boundary, session policy.
3. **Explicit deny check**: any matching `Deny` anywhere means the request is **denied**. Deny always wins.
4. **SCP check**: if the organization's SCPs don't allow the action, it's denied.
5. **Resource policy check**: if the resource policy explicitly allows this principal (same account), it can be allowed here.
6. **Identity policy check**: otherwise the identity policy must allow it.
7. **Boundary and session checks**: if a permission boundary or session policy exists, the action must also be inside it.
8. Nothing allowed it, so it's **implicitly denied**.
For **cross-account** calls, both sides must allow: the caller's identity policy **and** the target's resource or trust policy.

*3. Role types you will name in AI systems*

| Role | Who assumes it | Used for |
|---|---|---|
| Lambda execution role | Lambda service | What your function code can call |
| ECS task role | Your container | App calls to Bedrock, S3, DynamoDB |
| ECS task execution role | ECS agent | Pull image from ECR, fetch secrets, write logs |
| EC2 instance profile | EC2 instance | App on the VM |
| Bedrock service roles | Bedrock | KB reading S3, batch jobs writing output, agents calling Lambda |
| CI deploy role | GitHub Actions via OIDC | Deploying infrastructure |
| Cross-account reader role | Another account's principal | Reading a shared data bucket |

*4. Comparison: identity policy vs resource policy vs SCP vs permission boundary*

| | Identity policy | Resource policy | SCP | Permission boundary |
|---|---|---|---|---|
| Attached to | User/group/role | Resource | Account / OU | User/role |
| Can grant? | Yes | Yes (incl. cross-account) | No, caps only | No, caps only |
| Has `Principal` field | No | Yes | No | No |
| Typical use | "This app can call Bedrock" | "Account B may read this bucket" | "No one may use regions outside the EU" | "Developers may create roles, but never above X" |

*5. When to use what*: roles for **all** workloads; Identity Center for humans; resource policies for cross-account or service-to-service; ABAC with tags when you have many tenants or projects and don't want a policy per ARN.

*6. Advantages and limitations*: very fine-grained and fully audited in CloudTrail. But it's easy to misconfigure, policies have size limits (6,144 characters for a managed policy, 10 managed policies per role by default **(verify)**), and the evaluation logic confuses people.

**Theoretical example: tracing an allow/deny decision.**

A FastAPI container on ECS (task role `rag-api-task`) calls `bedrock:InvokeModel` on Claude through the VPC endpoint `vpce-123`.

```
Request: principal=role/rag-api-task  action=bedrock:InvokeModel  resource=claude-sonnet  via vpce-123

Step 1  Explicit Deny anywhere?
        SCP "DenyNonApprovedRegions": region us-east-1 is approved   -> no deny
        Identity policy: no Deny statement                           -> no deny
Step 2  SCP allows bedrock:* in this account?                        -> yes
Step 3  Resource policy?  Bedrock foundation models have none        -> skip
Step 4  Identity policy Allow bedrock:InvokeModel on claude-* ARN
        Condition aws:SourceVpce == vpce-123?                        -> TRUE  -> ALLOW
Step 5  Permission boundary present? none                            -> skip
Step 6  VPC endpoint policy (checked at the endpoint) allows this role -> pass
Result: ALLOWED

Same call from a laptop with the same role credentials (no VPC endpoint):
Step 4  Condition aws:SourceVpce == vpce-123?  -> FALSE -> no Allow matches
Result: IMPLICIT DENY  (stolen credentials are useless outside the network)
```

**Analogy.** IAM is an office badge system. A **user** has a permanent badge. A **role** is a visitor badge from the front desk that expires at 6 pm. A **policy** is the list of doors a badge opens. A **resource policy** is the sign on one door saying "Finance team and the auditors from Company B may enter". An **SCP** is the building rule "nobody enters floor 13", which overrides anything on your badge.

**Code / config.** Least-privilege policy for a RAG service role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InvokeOnlyApprovedModelsViaOurEndpoint",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
        "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.anthropic.claude-*"
      ],
      "Condition": { "StringEquals": { "aws:SourceVpce": "vpce-0abc123bedrockrt" } }
    },
    {
      "Sid": "ReadOnlyProcessedDocs",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::fds-research-docs/processed/*"
    },
    {
      "Sid": "DecryptOnlyViaS3",
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/1111-2222",
      "Condition": { "StringEquals": { "kms:ViaService": "s3.us-east-1.amazonaws.com" } }
    }
  ]
}
```

Converse and ConverseStream are authorized by the `InvokeModel*` actions. With cross-region inference profiles you must allow the profile ARN **and** the foundation-model ARNs in the destination regions, which is why the region is `*`.

Assuming a role from code (cross-account read):

```python
import boto3
creds = boto3.client("sts").assume_role(
    RoleArn="arn:aws:iam::444455556666:role/research-data-reader",
    RoleSessionName="rag-ingest", DurationSeconds=3600)["Credentials"]
s3 = boto3.client("s3", aws_access_key_id=creds["AccessKeyId"],
                  aws_secret_access_key=creds["SecretAccessKey"],
                  aws_session_token=creds["SessionToken"])
```

**Common traps / misconceptions**
- "SCPs grant permissions." They don't. They only cap.
- `"Action": "bedrock:*", "Resource": "*"` "for now". It never gets tightened.
- Long-lived access keys in `.env` or CI secrets. Use roles, plus OIDC for CI.
- Cross-account needs **both** sides. People fix one side and wonder why it still fails.
- KMS keys: IAM allows `kms:Decrypt` but the **key policy** doesn't delegate to the account, so you still get AccessDenied.
- Mixing up the ECS **task role** and **execution role**.
- Forgetting that cross-region inference needs the destination-region model ARNs.

---

### A2. VPC and VPC endpoints (PrivateLink)

**Definition.** A VPC (Virtual Private Cloud) is a logically isolated private network you define inside an AWS region, with your own IP ranges, subnets, route tables and firewalls. **VPC endpoints** let resources in that network reach AWS services privately, without going over the public internet.

**Drill-down.**

*1. The parts*
- **CIDR block**: the VPC's IP range, e.g. `10.0.0.0/16` (65,536 addresses).
- **Subnet**: a slice of the CIDR in **one AZ**, e.g. `10.0.1.0/24`. AWS reserves 5 IPs per subnet.
  - **Public subnet**: its route table has `0.0.0.0/0 → Internet Gateway`.
  - **Private subnet**: no IGW route. Outbound internet, if needed, goes `0.0.0.0/0 → NAT Gateway`.
  - **Isolated subnet**: no internet route at all. Only VPC endpoints. The gold standard for sensitive data.
- **Route table**: maps destination CIDRs or prefix lists to targets (local, IGW, NAT, gateway endpoint, peering, Transit Gateway).
- **Internet Gateway**: two-way internet for resources with public IPs.
- **NAT Gateway**: outbound-only internet for private subnets. Billed per hour **and per GB processed**. One per AZ for high availability.
- **Security group**: stateful, allow-only, attached to ENIs. Can reference other SGs ("allow 443 from sg-app").
- **NACL**: stateless, subnet-level, ordered allow **and** deny rules. Return traffic must be explicitly allowed.
- **VPC endpoints**
  - **Gateway endpoint**: S3 and DynamoDB only. A route-table entry pointing at the service's prefix list. **Free.**
  - **Interface endpoint (PrivateLink)**: an ENI with a private IP in each chosen subnet. Fronts almost every service (`bedrock-runtime`, `bedrock`, `bedrock-agent`, `bedrock-agent-runtime`, `secretsmanager`, `kms`, `sts`, `logs`, `ecr.api`, `ecr.dkr`, `sqs`…). Billed per AZ-hour + per GB.
  - **Private DNS**: makes the public hostname `bedrock-runtime.us-east-1.amazonaws.com` resolve to the endpoint's private IPs inside the VPC, so code needs no changes.
  - **Endpoint policy**: restricts which principals, actions and resources may use the tunnel.
- **Connectivity between networks**: VPC peering (1:1), Transit Gateway (hub for many VPCs and on-prem), Site-to-Site VPN / Direct Connect (to the corporate data center).
- **VPC Flow Logs**: metadata of accepted and rejected traffic, for debugging and security.

*2. How a private call to Bedrock works, step by step*
1. Code in a private subnet resolves `bedrock-runtime.us-east-1.amazonaws.com`.
2. Private DNS (Route 53 Resolver) returns the **interface endpoint's private IP** in the same AZ.
3. The container's **security group** must allow outbound 443. The **endpoint's security group** must allow inbound 443 from the container's SG.
4. The TLS connection goes to the endpoint ENI and travels over the **AWS backbone** to the Bedrock service, never the internet.
5. The **endpoint policy** is evaluated (principal, action, resource).
6. Bedrock evaluates the caller's **IAM** permissions (including `aws:SourceVpce` conditions).
7. The response comes back on the same path. SGs are stateful, so no extra return rule is needed.

*3. Comparison table: ways out of a private subnet*

| | NAT Gateway | Gateway endpoint | Interface endpoint |
|---|---|---|---|
| Reaches | Whole internet + AWS public endpoints | S3, DynamoDB only | One specific AWS/partner service |
| Traffic path | Over the internet (encrypted) | AWS network | AWS network |
| Cost | Hourly + **per GB** | **Free** | Hourly per AZ + per GB (lower than NAT) |
| Policy control | None (use SGs/NACLs, firewall) | Endpoint policy | Endpoint policy + SG |
| Use when | You really need third-party internet APIs | Always, for S3/DynamoDB | Sensitive data paths to Bedrock, KMS, Secrets, Logs |

*4. When to use / not use*: every production AI workload should run in private subnets with endpoints. Use a NAT only for calls that must reach the internet (third-party APIs, `pip install` at build time), ideally behind AWS Network Firewall with domain allow-lists. Don't put databases or LLM workers in public subnets.

*5. Advantages and limitations*: strong isolation and a data-exfiltration perimeter. On the other side, interface endpoints cost money per service per AZ (10 services × 3 AZs adds up), endpoint DNS needs planning in multi-VPC setups (centralized endpoints via Transit Gateway + Route 53 Resolver), and IP exhaustion in small subnets is real for Lambda, EKS and Fargate.

**Theoretical example: "Why does my private Lambda hang?"**

```
               VPC 10.0.0.0/16
 ┌────────────────────────────────────────────────────┐
 │  Private subnet (AZ-a)                             │
 │   ┌──────────┐   443   ┌─────────────────────────┐ │
 │   │ Lambda   │ ──────► │ Interface endpoint ENI  │─┼──► Bedrock Runtime (AWS backbone)
 │   │ sg-fn    │         │ bedrock-runtime  sg-vpce│ │
 │   └──────────┘         └─────────────────────────┘ │
 │        │  S3 traffic via route table               │
 │        └──────────────► Gateway endpoint (S3) ─────┼──► S3
 │   (no NAT, no IGW route = no internet)             │
 └────────────────────────────────────────────────────┘

Case 1: no bedrock-runtime endpoint, no NAT
   DNS resolves to the PUBLIC IP -> no route -> packets dropped -> botocore waits
   until connect timeout -> retries -> looks like a hang.  (Network problem, not IAM.)
Case 2: endpoint exists but sg-vpce has no inbound 443 from sg-fn
   Same symptom: connection timeout.
Case 3: endpoint + SG fine, but endpoint policy excludes this role
   Fast 403 AccessDeniedException. (Policy problem, visible error.)
```

The lesson: **timeouts mean network, 403s mean policy.**

**Analogy.** The VPC is your fenced office park. Subnets are buildings. Public buildings have a street door (IGW). Private ones only have a mail room (NAT) that sends letters out but lets nobody in. Security groups are bouncers at each room. VPC endpoints are private underground tunnels straight into AWS's buildings, so your documents never touch the street.

**Code / config** (Terraform):

```hcl
resource "aws_vpc_endpoint" "bedrock_runtime" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.us-east-1.bedrock-runtime"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
  policy = jsonencode({
    Statement = [{
      Effect = "Allow", Principal = { AWS = aws_iam_role.rag_task.arn }
      Action = ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"], Resource = "*"
    }]
  })
}

resource "aws_vpc_endpoint" "s3" {               # free gateway endpoint
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = aws_route_table.private[*].id
}
```

**Common traps / misconceptions**
- "Security groups have deny rules." They don't. That's NACLs.
- Forgetting the endpoint SG inbound rule, which gives silent timeouts.
- Pulling large models or S3 data through NAT instead of the free S3 gateway endpoint can mean a huge NAT data-processing bill.
- One NAT or endpoint subnet in one AZ means an AZ outage takes you down.
- Cross-region inference: you only need the endpoint in your **source** region. AWS forwards internally.
- Lambda in a VPC doesn't get a public IP even in a public subnet. It always needs NAT or endpoints.

---

### A3. Amazon S3 (Simple Storage Service)

**Definition.** S3 is AWS's object storage service: it stores any amount of data as **objects** (bytes + metadata) under **keys** inside **buckets**, designed for 99.999999999% (11 nines) durability. It's the default landing zone for documents, data lakes, model artifacts and embeddings on AWS.

**Drill-down.**

*1. The parts*
- **Bucket**: a globally uniquely named container, tied to one region.
- **Object**: the data (up to 5 TB) + system metadata + user metadata + tags.
- **Key**: the full "path" name, e.g. `raw/acme/2026/10-K.pdf`. S3 is flat. "Folders" are just key **prefixes**.
- **Multipart upload**: splits large uploads into parts uploaded in parallel. Needed above 5 GB, recommended above about 100 MB.
- **Versioning**: keeps every version of an object, protecting against overwrites and deletes.
- **Consistency**: strong read-after-write for all PUT, DELETE and LIST operations.

*2. Storage classes (cost vs access speed)*

| Class | Access | Min duration | Use for |
|---|---|---|---|
| Standard | ms | none | Hot data: processed chunks, current docs |
| Intelligent-Tiering | ms (archive tiers optional) | none | **Unknown or changing access**: safe default |
| Standard-IA | ms, retrieval fee | 30 days | Rarely read but needed fast |
| One Zone-IA | ms, one AZ | 30 days | Re-creatable data |
| Express One Zone | single-digit ms, one AZ | none | Hot training or inference data |
| Glacier Instant Retrieval | ms, higher retrieval fee | 90 days | Archive you might need instantly |
| Glacier Flexible Retrieval | minutes to hours | 90 days | Backups, old raw filings |
| Glacier Deep Archive | ~12 h+ | 180 days | Long-term regulatory retention |

*3. Lifecycle rules*: automate transitions (Standard → IA after 30 days → Glacier after 180) and expirations (delete temp chunks after 7 days, expire non-current versions, **abort incomplete multipart uploads**).

*4. Security controls (in the order you'd mention them)*
- **Block Public Access** on at account level.
- **Object Ownership = bucket owner enforced** (ACLs disabled, so access is policy-only).
- **Bucket policy**: deny non-TLS (`aws:SecureTransport=false`), deny access not coming from your VPC endpoint (`aws:SourceVpce`), deny principals outside your org (`aws:PrincipalOrgID`).
- **Encryption at rest**: SSE-S3 is the default for all new objects (since Jan 2023). **SSE-KMS** with a customer-managed key for regulated data, with **Bucket Keys** on. DSSE-KMS (dual-layer) for the strictest requirements.
- **Object Lock** (governance or compliance mode) for WORM retention. **Versioning + MFA delete**.
- **Access Points**: named endpoints with their own policies per app or team, useful for multi-tenant buckets.

*5. Presigned URLs*: a URL that embeds a SigV4 signature from **your** credentials, granting one operation (GET/PUT) on one key until it expires. A **presigned POST** adds a policy (max size, content type, required encryption headers).

*6. Event notifications*: on object created or removed, S3 can notify SNS, SQS, Lambda or **EventBridge**. EventBridge gives richer filtering (prefix, suffix, size, metadata), many targets, archive and replay.

*7. Performance*: about 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second **per prefix**. Scale by spreading across prefixes. Use byte-range GETs and multipart for throughput.

*8. Comparison: S3 vs EBS vs EFS*

| | S3 | EBS | EFS |
|---|---|---|---|
| Type | Object (HTTP API) | Block disk for one EC2 | Shared NFS file system |
| Access | From anywhere with IAM | One instance (mostly) | Many instances/containers/Lambdas |
| Scale | Unlimited | Up to 64 TiB per volume | Elastic, petabytes |
| Use in AI | Docs, datasets, model artifacts, lake | OS and scratch disk for GPU box | Shared model weights cache across containers |

*9. Advantages / limitations*: cheap, durable, infinitely scalable, event-driven. But it's not a file system (no append, renames are copy + delete), per-request costs matter with millions of tiny objects, and LIST is slow for huge prefixes (use S3 Inventory).

**Theoretical example: the upload-to-index flow (presigned URL + events).**

```
1. Browser  ── POST /uploads {fileName, size} ──►  API (FastAPI on Fargate)
2. API checks the user is allowed, builds key  raw/acme/doc-123.pdf
   and signs a presigned POST (expires 300 s, max 50 MB, must be PDF, must use SSE-KMS)
3. API ──► Browser: {url, fields}
4. Browser ── multipart/form-data PUT directly ──► S3   (API never handles the bytes)
5. S3 validates signature + policy conditions -> stores object encrypted with the CMK
6. S3 emits "Object Created" -> EventBridge rule (prefix raw/, suffix .pdf) -> SQS
7. Worker picks up the message -> parse -> chunk -> embed -> index
Why: the API stays small and cheap, large files never hit API Gateway's 10 MB limit,
and the pipeline is decoupled and retryable.
```

**Analogy.** S3 is an infinite warehouse. The bucket is the warehouse, the key is the shelf label, and storage classes are how far back the shelf is. Front shelves are quick and pricey, the deep basement is cheap but takes hours. A presigned URL is a one-time loading-dock pass with an expiry time.

**Code / config.**

```python
import boto3
s3 = boto3.client("s3")

def presign_upload(tenant_id: str, doc_id: str) -> dict:
    return s3.generate_presigned_post(
        Bucket="fds-research-docs",
        Key=f"raw/{tenant_id}/{doc_id}.pdf",
        Fields={"x-amz-server-side-encryption": "aws:kms"},
        Conditions=[["content-length-range", 1, 50 * 1024 * 1024],
                    {"x-amz-server-side-encryption": "aws:kms"},
                    ["starts-with", "$Content-Type", "application/pdf"]],
        ExpiresIn=300,
    )
```

```json
{ "Sid": "DenyInsecureTransport", "Effect": "Deny", "Principal": "*",
  "Action": "s3:*", "Resource": ["arn:aws:s3:::fds-research-docs", "arn:aws:s3:::fds-research-docs/*"],
  "Condition": { "Bool": { "aws:SecureTransport": "false" } } }
```

**Common traps / misconceptions**
- "A presigned URL has its own permissions." No. It only carries the **signer's** permissions, and dies when the signer's session expires.
- Presigned URLs are bearer tokens. Keep expiry short and never log them.
- Recursive triggers (Lambda writes back into the prefix that triggers it) cause an infinite loop.
- Events are **at-least-once** and can arrive out of order, so make the consumer idempotent.
- Moving millions of tiny objects to Glacier can cost more because of per-object overhead and minimum sizes.
- Thinking "folders" exist. They're prefixes.

---

### A4. AWS KMS (Key Management Service)

**Definition.** KMS is a managed service that creates, stores and controls cryptographic keys inside FIPS-validated hardware security modules. The keys never leave KMS unencrypted. Other AWS services use it for encryption at rest, and every use of a key is logged in CloudTrail.

**Drill-down.**

*1. The parts*
- **KMS key**: the logical key (ID, policy, state, rotation). Its key material stays in KMS.
  - **AWS owned keys**: invisible, used by services by default, no control.
  - **AWS managed keys** (`aws/s3`, `aws/rds`): visible, AWS-controlled policy.
  - **Customer managed keys (CMK)**: you control the policy, rotation, enable/disable and deletion. **Use these for financial data.**
  - Symmetric (AES-256, the common case) vs asymmetric (RSA/ECC for signing or public-key encryption) vs HMAC keys.
  - **Multi-Region keys**: the same key ID replicated across regions, for DR.
- **Key policy**: the primary access control. If it doesn't trust the account (`"Principal": {"AWS": "arn:aws:iam::ACCOUNT:root"}`), IAM policies alone can't grant access.
- **Grants**: programmatic, temporary delegations (services like EBS use them).
- **Data key**: generated by `GenerateDataKey`, returned in plaintext and encrypted form.
- **Encryption context**: non-secret key-value pairs bound to the ciphertext (e.g. `tenant=acme`). They must match on decrypt and appear in CloudTrail.
- **Rotation**: automatic (yearly or a custom period). Old key material is kept, so old data still decrypts.

*2. How envelope encryption works, step by step*
1. App calls `GenerateDataKey(KeyId=cmk, EncryptionContext={"tenant":"acme"})`.
2. KMS returns `Plaintext` data key + `CiphertextBlob` (the data key encrypted under the CMK).
3. App encrypts the document locally with the plaintext key (AES-GCM), then **deletes the plaintext key from memory**.
4. App stores the encrypted document + `CiphertextBlob` together.
5. To read: send `CiphertextBlob` + the same context to `Decrypt`. KMS checks IAM, the key policy and the context, then returns the plaintext data key.
6. Decrypt locally.
Why: large data never travels to KMS (requests are capped at 4 KB), the master key never leaves the HSM, and access to any data is revocable centrally by changing the key policy.

*3. Comparison: S3 encryption options*

| | SSE-S3 | SSE-KMS (CMK) | DSSE-KMS | Client-side |
|---|---|---|---|---|
| Who holds keys | S3 | KMS, your policy | KMS, two layers | You |
| Separate permission to decrypt | No | **Yes (`kms:Decrypt`)** | Yes | Yes |
| CloudTrail per use | No | Yes | Yes | Your own |
| Cost | Free | KMS requests (cut with Bucket Keys) | Higher | Your effort |
| Fit | Default | **Regulated data** | Strictest compliance | Zero-trust in provider |

*4. Advantages / limitations*: central control, audit, crypto-shredding (disable or delete the key and the data is unreadable). On the other side, request quotas (thousands per second per region, varies) can throttle high-volume SSE-KMS without Bucket Keys, a deleted key is unrecoverable after the 7–30-day waiting period, and cross-account use needs both key policy and IAM changes.

**Theoretical example: crypto-shredding a tenant.**
A client leaves and the contract requires their data be destroyed. If each tenant's documents and vector-store snapshots were encrypted with a per-tenant CMK (or under a shared CMK with `tenant` encryption context), you schedule deletion of that tenant's CMK. After the waiting period, every ciphertext that depended on it, including backups you can't easily find, becomes permanently unreadable. With one shared key and no context you'd have to find and delete every object and backup by hand.

**Analogy.** KMS is a bank vault that holds the master keys and never lets them out. To lock a big box (your file) you ask the vault for a fresh padlock key, lock the box yourself, and the vault gives you a sealed envelope containing that padlock key, sealed with its master key. To open the box later you hand the sealed envelope back to the vault, which checks your ID, unseals it and writes down that you did.

**Common traps / misconceptions**
- "My IAM policy allows `kms:Decrypt` so it should work." The key policy must also delegate.
- SSE-KMS on a hot bucket without Bucket Keys can cause KMS throttling and a big bill.
- Encryption context is not secret. Don't put PII in it, because it appears in CloudTrail.
- Rotation doesn't re-encrypt old data. It doesn't need to.

---

### A5. Secrets Manager vs SSM Parameter Store

**Definition.** **AWS Secrets Manager** stores and serves secrets (DB passwords, API keys), with built-in automatic rotation, versioning and cross-account sharing. **SSM Parameter Store** is a hierarchical store for configuration values and simple secrets (`SecureString`, KMS-encrypted), with no built-in rotation.

**Drill-down.**
- **Secret versions and staging labels**: `AWSCURRENT`, `AWSPENDING`, `AWSPREVIOUS`. Rotation moves the labels.
- **Rotation mechanics**: a rotation Lambda runs four steps: `createSecret` (generate a new value as AWSPENDING) → `setSecret` (set it in the database) → `testSecret` (log in with it) → `finishSecret` (move AWSCURRENT to the new version). RDS/Aurora also support **managed rotation** with no Lambda of your own.
- **Parameter hierarchy**: `/prod/rag/model_id`, `/prod/rag/top_k`, fetched by path. Standard tier is free (4 KB), advanced tier is paid (8 KB, policies like expiry).
- **Retrieval at runtime**: SDK call with caching, the **Parameters and Secrets Lambda Extension** (local HTTP cache), or ECS task definition `secrets` (injected as env vars at task start by the **execution role**).

| | Secrets Manager | Parameter Store |
|---|---|---|
| Purpose | Secrets that rotate or are shared | Config + static secrets |
| Rotation | Built-in | None (DIY) |
| Cross-account | Resource policy | Limited (advanced tier sharing) |
| Size | 64 KB | 4 KB / 8 KB |
| Cost | Per secret/month + per 10K calls | Standard free |
| AI use | DB creds, vendor LLM keys, OAuth client secrets | Model IDs, prompt versions, feature flags, thresholds |

**When not to use either**: for frequently changing feature flags with safe rollout, use **AppConfig** (validators, gradual deployment, rollback). Example: switching the model ID for 10% of traffic.

**Theoretical example: zero-downtime DB password rotation.**
Day 0, the app caches the secret with a 5-minute TTL. Day 30, rotation starts. `createSecret` makes password B (AWSPENDING) while A is still AWSCURRENT. `setSecret` adds B to Postgres (A still works). `testSecret` logs in with B. `finishSecret` makes B AWSCURRENT. Within 5 minutes every app instance refreshes its cache and uses B. A is removed on the next rotation. If the app cached forever, it would break when A is finally removed. That's why TTL caching matters.

**Analogy.** Secrets Manager is a safe with an automatic lock-changer that tells everyone the new combination. Parameter Store is a labeled filing cabinet. Some drawers lock (SecureString), but nobody changes the locks for you.

**Code / config.**

```python
import json, time, boto3
_sm, _cache = boto3.client("secretsmanager"), {}

def get_secret(name: str, ttl: int = 300) -> dict:
    hit = _cache.get(name)
    if hit and time.time() - hit[1] < ttl:
        return hit[0]
    val = json.loads(_sm.get_secret_value(SecretId=name)["SecretString"])
    _cache[name] = (val, time.time())
    return val
```

**Common traps**: fetching on every request (latency + cost); caching forever (breaks rotation); plain-text secrets in Lambda environment variables (visible to anyone with `lambda:GetFunctionConfiguration`); giving the task role `secretsmanager:GetSecretValue` on `*`.

---

### A — Q&A

#### Basic

**Q1. What is IAM?**
"IAM is AWS's identity and access management service. It authenticates every API call and authorizes it against JSON policies attached to identities and resources. The default is deny, so a request only succeeds if a policy explicitly allows it and nothing explicitly denies it."

**Q2. What's the difference between an IAM user and an IAM role?**
"A user is a permanent identity with long-term credentials, usually a person. A role has no permanent credentials. A trusted principal assumes it through STS and gets temporary credentials that expire. Workloads should always use roles: Lambda execution roles, ECS task roles, EC2 instance profiles. Humans should log in through IAM Identity Center rather than as IAM users with access keys."

**Q3. Identity-based vs resource-based policy?**
"An identity-based policy is attached to a user, group or role and says what that identity can do. A resource-based policy is attached to the resource, like an S3 bucket policy or KMS key policy, and has a `Principal` element saying who can access it, including principals in other accounts. Cross-account access needs the resource side to allow it."

**Q4. What is least privilege, practically?**
"Only the actions, resources and conditions the workload needs. For a RAG API: `bedrock:InvokeModel` on approved model ARNs only, `s3:GetObject` on one prefix, `kms:Decrypt` on one key via S3, and a condition that calls come through our VPC endpoint. I start from what the code actually calls and tighten with IAM Access Analyzer's policy generation from CloudTrail."

**Q5. What is a VPC, and public vs private subnet?**
"A VPC is my own isolated network in a region. A public subnet's route table sends `0.0.0.0/0` to an Internet Gateway, so resources with public IPs are reachable. A private subnet has no such route. Outbound internet goes through a NAT Gateway, and AWS services are reached through VPC endpoints. Only load balancers belong in public subnets. Apps, databases and LLM workers go in private ones."

**Q6. Security group vs NACL?**
"Security groups are stateful, allow-only, and attached to network interfaces, so return traffic is automatic. NACLs are stateless, have ordered allow and deny rules, and apply to a whole subnet, so you must allow return traffic explicitly. I do almost everything with security groups referencing other security groups."

**Q7. What is a VPC endpoint?**
"A private connection from my VPC to an AWS service that doesn't use the internet. Gateway endpoints exist for S3 and DynamoDB, are free, and work through route tables. Interface endpoints, also called PrivateLink, put an ENI with a private IP in my subnet for services like Bedrock Runtime, Secrets Manager, KMS and CloudWatch Logs. With private DNS, the normal service hostname resolves to that private IP."

**Q8. What is S3 and what are storage classes?**
"S3 is object storage: objects under keys in buckets, with 11 nines of durability. Storage classes trade cost against access speed and retrieval fees: Standard for hot data, Intelligent-Tiering when access is unknown, Standard-IA for infrequent but fast access, and the Glacier classes for archives from milliseconds to hours. Lifecycle rules move data between them automatically."

**Q9. What's a presigned URL?**
"A time-limited URL signed with my credentials that lets someone without AWS credentials do one operation, GET or PUT, on one object. The browser uploads straight to S3 instead of streaming through my API. I used this in PTBuddy. I keep expiry short and, with presigned POST, enforce content type, size and encryption."

#### Intermediate

**Q10. Walk me through IAM policy evaluation.**
"First, any explicit Deny in any applicable policy wins. Then the SCPs must allow it. Then either a same-account resource policy or the identity policy must allow it. If there's a permission boundary or session policy, the action must also fall inside it. If nothing allows it, it's an implicit deny. For cross-account calls, both the caller's identity policy and the target's resource or trust policy must allow."

**Q11. Gateway endpoint vs interface endpoint vs NAT Gateway?**
"A NAT Gateway gives private subnets outbound internet and charges per GB processed. A gateway endpoint gives private, free access to S3 and DynamoDB through the route table. An interface endpoint gives private access to one service through an ENI, charged per AZ-hour and per GB, but cheaper than NAT per GB and controllable with endpoint policies. I always add the S3 gateway endpoint, and interface endpoints for Bedrock, KMS, Secrets, STS and Logs, and only keep a NAT where we truly need internet APIs."

**Q12. What is envelope encryption and why does KMS use it?**
"KMS generates a data key. I encrypt the data locally with the plaintext data key and store the data key encrypted under the KMS key next to the data. To decrypt, KMS unwraps the data key after checking permissions. It's used because KMS requests are limited to small payloads, the master key never leaves the HSM, large data never travels to KMS, and access can be revoked centrally."

**Q13. SSE-S3 vs SSE-KMS?**
"Both encrypt at rest. SSE-KMS with a customer-managed key adds a second permission layer, `kms:Decrypt`, a CloudTrail record of each key use, and the ability to revoke or crypto-shred by changing or deleting the key. For financial data I use SSE-KMS with Bucket Keys, which cut KMS calls and avoid KMS throttling."

**Q14. Secrets Manager vs Parameter Store?**
"Secrets Manager when the value needs automatic rotation or cross-account sharing, like DB credentials or OAuth client secrets. Parameter Store for configuration and static secrets: model IDs, top-k, prompt versions. It's cheaper and hierarchical. Either way, cache in-process with a TTL and grant read on specific ARNs only."

#### Advanced

**Q15. How would you enforce tenant isolation with IAM?**
"ABAC. The backend assumes a scoped role with a session tag like `tenant=acme`, and policies use conditions such as S3 keys under `${aws:PrincipalTag/tenant}/*` or `dynamodb:LeadingKeys` equal to the tenant tag. Even if the application has a bug, IAM blocks cross-tenant reads. For stronger isolation, a silo model: per-tenant KMS keys or encryption context, or separate accounts for the largest clients."

**Q16. How do you build a data perimeter so data can't leave even with valid credentials?**
"Three layers. Identity: SCPs and conditions so our credentials only work from our network, using `aws:SourceVpce`. Resource: bucket and key policies that deny principals outside our organization with `aws:PrincipalOrgID` and deny access not via our endpoints. Network: endpoint policies that only allow our own buckets, so a compromised container can't copy data to an outside bucket through the endpoint. Plus Block Public Access and SCPs preventing anyone from disabling it."

#### Scenario

**Q17. "A private-subnet Lambda can't reach Bedrock — it just times out." Debug it.**
"A timeout, not a 403, tells me it's network. One: is there any path? No NAT and no `bedrock-runtime` interface endpoint means no route. Two: if there's an endpoint, does its security group allow inbound 443 from the Lambda's SG, and does the Lambda's SG allow outbound 443? Three: is private DNS enabled, so the hostname resolves to the private IP? I'd check resolution from inside the VPC. Four: the endpoint policy, though that gives a quick AccessDenied, not a hang. I'd also set short connect timeouts in botocore so it fails fast instead of retrying for minutes. The usual fix is the interface endpoint with private DNS, plus STS and Logs endpoints if needed."

**Q18. "Someone committed AWS access keys to GitHub."**
"Deactivate the key immediately. Deleting the commit isn't enough, because scrapers find keys in minutes. Check CloudTrail for what the key did: new users or roles, instances in odd regions, unusual Bedrock spend. Rotate anything else exposed. Then remove the root cause: CI moves to OIDC federation with no stored keys, turn on secret scanning and push protection, and add Budgets and GuardDuty alerts."

---

## B. Compute for AI apps

### B1. AWS Lambda

**Definition.** AWS Lambda is a serverless, event-driven compute service that runs your function code in response to events (HTTP requests, queue messages, file uploads, schedules). It scales automatically from zero to thousands of concurrent executions, and you pay per request and per millisecond of compute.

**Drill-down.**

*1. The parts*
- **Function**: code + runtime (e.g. Python 3.12) + handler + memory + timeout + execution role.
- **Execution environment**: a Firecracker micro-VM that holds one function instance. It handles **one request at a time** and is reused for later requests ("warm").
- **Invocation models**
  - **Synchronous**: caller waits (API Gateway, Function URL, SDK `RequestResponse`).
  - **Asynchronous**: Lambda queues the event internally and retries twice on error (S3, SNS, EventBridge). Supports failure destinations / DLQ.
  - **Event source mapping (poll-based)**: the Lambda service polls SQS, Kinesis, DynamoDB Streams, MSK and invokes with batches.
- **Concurrency**: number of in-flight requests = environments in use. Default account limit 1,000 per region (soft). **Reserved concurrency** caps and guarantees one function's share. **Provisioned concurrency** keeps N environments pre-initialized.
- **Versions and aliases**: an immutable published version (`:7`) and named pointers (`prod → 7`) that can split traffic (`prod → 90% v7, 10% v8`).
- **Layers / container images**: ways to package dependencies (zip up to 250 MB unzipped, image up to 10 GB).

*2. The lifecycle (why cold starts happen)*
1. **Init phase** (cold only): create micro-VM → download code → start runtime → **run module-level code** (imports, client creation). Python AI apps spend most of the time here (`langchain`, `pydantic`, `numpy`).
2. **Invoke phase**: run the handler.
3. **Shutdown**: an idle environment is eventually reclaimed.
A cold start happens on the first request, on scale-out (each new concurrent request needs a new environment), and after deploys.

*3. Limits that matter (verify on the quotas page)*

| Limit | Value |
|---|---|
| Max duration | 15 minutes |
| Memory | 128 MB – 10,240 MB. **CPU scales with memory** (up to 6 vCPUs) |
| `/tmp` | 512 MB default, up to 10 GB |
| Sync payload | 6 MB request / 6 MB buffered response |
| Streamed response | Larger soft limit, bandwidth-throttled after the first MBs **(verify)** |
| Async payload | 256 KB, raised to 1 MB in 2025 **(verify)** |
| Package | 50 MB zipped upload, 250 MB unzipped; 10 GB image |

*4. Cold-start mitigation options compared*

| Option | How it works | Cost | Limits |
|---|---|---|---|
| Slim package + lazy imports | Less init work | Free | Engineering effort |
| More memory | More CPU = faster init | Pay per GB-s, often neutral | Diminishing returns |
| **SnapStart** (Python 3.12+) | Snapshot after init on a published version; new environments **restore** instead of re-initializing | Cache + restore charges for Python | Not with provisioned concurrency, EFS, or `/tmp` > 512 MB; must re-seed randomness and reconnect after restore |
| **Provisioned concurrency** | N environments always initialized | Pay hourly even when idle | Over N still cold-starts |
| Move to Fargate | Long-lived processes | Pay per running task | Lose scale-to-zero |

*5. Response streaming*: Lambda can stream response bytes through **Function URLs** (`InvokeMode: RESPONSE_STREAM`) and, since Nov 2025, through **API Gateway REST APIs** (`STREAM` transfer mode, up to 15 min). **Key nuance:** the native streaming handler is a **Node.js** feature. For Python you typically run FastAPI behind the **Lambda Web Adapter** in streaming mode, or use a custom runtime.

*6. Newer variants (re:Invent 2025)*: **Lambda durable functions** (Python/Node checkpointed steps, retries and waits of up to a year without paying while idle, for agent loops and approvals) and **Lambda Managed Instances** (run functions on AWS-managed EC2 with multiple concurrent requests per environment and Savings Plans pricing) **(verify regions and limits)**.

*7. When to use / not*: **Use** for bursty, short, event-driven work: S3-triggered parsing, SQS workers, light Bedrock proxy APIs, scheduled jobs. **Avoid** for steady high-QPS APIs (Fargate is cheaper), long streams or WebSockets held for minutes, GPU work, heavy ML libraries, or anything over 15 minutes.

*8. Advantages / limitations*: no servers, scale-to-zero, per-ms billing, deep event integrations. On the other side: cold starts, 15-minute cap, payload limits, one request per environment (so DB connection storms; use RDS Proxy), and no GPUs.

**Theoretical example: concurrency math and a cold-start storm.**
Assume a chat API gets 50 requests/second at market open and each request takes 4 s (mostly waiting on Bedrock).
- Concurrency needed = rate × duration = 50 × 4 = **200 environments**.
- At 08:59 only 10 are warm, so 190 new environments cold-start in the first second. If init takes 2 s, those users see 2 s extra.
- Provisioned concurrency of 200 on the `prod` alias from 08:45 to 17:30 removes that, but you pay for 200 environments all day.
- Alternatively, a Fargate service with async FastAPI handles many concurrent I/O-bound requests per task (say 50 per task, **assumption**), so 4–5 tasks cover it with no cold start.
The insight: Lambda's one-request-per-environment model is wasteful for I/O-bound LLM calls that spend most of their time waiting.

**Analogy.** Lambda is a taxi service. You don't own a car, you pay per ride, and more taxis appear when more people need rides. A cold start is waiting for a taxi to arrive and warm up. Provisioned concurrency is paying taxis to idle at the curb. SnapStart is a photo of a warm engine you can restore instantly.

**Code / config.**

```python
import json, boto3
from botocore.config import Config

# Module scope: runs once per environment (init), reused on warm invocations
BEDROCK = boto3.client("bedrock-runtime", config=Config(
    connect_timeout=5, read_timeout=120, retries={"max_attempts": 4, "mode": "adaptive"}))

def handler(event, context):
    q = json.loads(event["body"])["question"]
    resp = BEDROCK.converse(
        modelId="us.anthropic.claude-sonnet-4-5-20250929-v1:0",   # verify current ID
        messages=[{"role": "user", "content": [{"text": q}]}],
        inferenceConfig={"maxTokens": 800, "temperature": 0.1})
    return {"statusCode": 200,
            "body": json.dumps({"answer": resp["output"]["message"]["content"][0]["text"]})}
```

**Common traps / misconceptions**
- "Lambda handles many requests per instance." Standard Lambda doesn't: one at a time per environment (Managed Instances changes this).
- Function timeout longer than the API Gateway timeout: the client gets a 504 while Lambda keeps running and billing.
- A VPC Lambda without endpoints or NAT just hangs.
- Thousands of concurrent Lambdas opening Postgres connections: use **RDS Proxy**.
- Assuming Python streaming works like Node's `streamifyResponse`.
- Unbounded concurrency can exhaust downstream quotas (Bedrock TPM). Use reserved concurrency as a throttle.

---

### B2. Amazon ECS and AWS Fargate

**Definition.** **Amazon ECS** (Elastic Container Service) is AWS's container orchestrator. It schedules and keeps containers running, scales them, and wires them to load balancers. **AWS Fargate** is a serverless compute engine for those containers, so you don't manage EC2 instances.

**Drill-down.**
- **Cluster**: a logical grouping of services and tasks.
- **Task definition**: the blueprint: image URI, CPU/memory (Fargate sizes from 0.25 vCPU/0.5 GB up to 16 vCPU/120 GB **(verify)**), ports, env vars, `secrets`, **task role**, **execution role**, log configuration (awslogs / FireLens), health check, ephemeral storage (up to 200 GB).
- **Task**: a running instance of the task definition (one or more containers sharing a network namespace, e.g. app + OTel sidecar).
- **Service**: keeps N tasks running, replaces unhealthy ones, registers them with an ALB target group, does rolling, blue/green or canary deployments.
- **Launch types / capacity providers**: Fargate, Fargate Spot (interruptible, up to about 70% cheaper), EC2 (you manage instances, the only ECS option for **GPUs**), ECS Managed Instances **(verify)**.
- **Networking**: `awsvpc` mode gives each task its own ENI and security group.
- **Autoscaling**: Service Auto Scaling with target tracking (CPU, memory, ALB `RequestCountPerTarget`) or custom metrics (SQS `ApproximateNumberOfMessagesVisible` per task).
- **Service Connect / Cloud Map**: service-to-service discovery.

**How a deploy works (rolling)**: new task definition revision → service starts new tasks → they pass ALB health checks → old tasks are drained (deregistration delay) and stopped. `minimumHealthyPercent` and `maximumPercent` control the pace. A **deployment circuit breaker** rolls back automatically on failure.

| | ECS Fargate | ECS on EC2 | EKS | Lambda |
|---|---|---|---|---|
| Manage servers | No | Yes | Nodes (unless Auto Mode/Fargate) | No |
| GPUs | No | Yes | Yes | No |
| Max request length | Unlimited | Unlimited | Unlimited | 15 min |
| Scale to zero | Manual / via queue | Manual | Possible (KEDA/Karpenter) | Native |
| Ops complexity | Low | Medium | High | Lowest |
| Best for | FastAPI LLM gateways, LangGraph services, workers | GPU containers, custom AMIs | Large platforms, GPU fleets | Event glue, bursty APIs |

**When to use**: steady API traffic, long SSE/WebSocket streams, heavy Python dependencies, background workers off SQS. **When not**: GPU inference (Fargate has none), or tiny event handlers (Lambda is simpler).

**Theoretical example: scaling workers on queue depth.**
Goal: process an ingestion queue within 10 minutes. Each task handles 2 docs/min (**assumption**). There are 600 messages in the queue at 09:00.
- Needed throughput = 600 / 10 = 60 docs/min, so 60 / 2 = **30 tasks**.
- A target-tracking policy on the custom metric "backlog per task" with target = 20 (10 minutes × 2/min) scales to 600 / 20 = 30 tasks.
- When the queue drains, it scales back to the minimum (1, or 0 with a step policy).

**Analogy.** ECS is a building manager. Fargate is a furnished serviced apartment: you bring your furniture (container) and AWS handles the building. ECS on EC2 is owning the building yourself, needed if you want special equipment like GPUs.

**Traps**: mixing up task role and execution role; health check grace period too short for slow model or tokenizer loading, so tasks get killed in a loop; ALB idle timeout cutting SSE streams; scaling LLM services on CPU when the real bottleneck is upstream Bedrock quota or concurrency.

---

### B3. Amazon EKS

**Definition.** Amazon EKS (Elastic Kubernetes Service) is a managed Kubernetes service. AWS runs and patches the Kubernetes control plane, and you run workloads on managed node groups, self-managed nodes, Fargate, or **EKS Auto Mode**.

**Drill-down.**
- **Control plane** (API server, etcd) is managed and multi-AZ. **Data plane** is your nodes.
- **Node options**: managed node groups; **Karpenter** (just-in-time right-sized nodes, including GPU and Spot); **Auto Mode** (AWS manages nodes, add-ons, scaling **(verify scope)**).
- **AI add-ons**: NVIDIA device plugin / GPU operator, **KServe**, **vLLM**, **Ray** (KubeRay), Kubeflow, KEDA (scale on queue depth), Neuron device plugin for Inferentia/Trainium.
- **IAM for pods**: **EKS Pod Identity** or IRSA (IAM Roles for Service Accounts), which give each pod its own role.
- **Networking**: VPC CNI gives each pod a VPC IP, so watch subnet IP exhaustion (use prefix delegation or larger CIDRs).

| Pick EKS when | Avoid when |
|---|---|
| Company already standardizes on Kubernetes | Small team, few services |
| GPU fleet with bin-packing, MIG, multi-model serving | You just need one API + workers (ECS is simpler) |
| Portability across clouds/on-prem | You'd be the only one maintaining the cluster |

**Theoretical example**: an inference platform serving 6 open models. Karpenter sees pending pods requesting `nvidia.com/gpu: 1`, launches a g6e node, the vLLM pod loads weights from S3 (or a shared cache), and KEDA scales replicas on the request queue. At night Karpenter consolidates onto fewer nodes and Spot instances.

**Analogy.** ECS is a company car pool with simple rules. EKS is running your own logistics company: more power and flexibility, but you hire mechanics.

**Traps**: underestimating upgrade cadence (Kubernetes minor versions roughly every 4 months, with extended support costs extra); IP exhaustion; huge container images making GPU pods start slowly; running stateful vector DBs on Kubernetes without operational expertise.

---

### B4. EC2 GPU instances and AWS silicon (Inferentia / Trainium)

**Definition.** EC2 accelerated-computing instances are virtual machines with NVIDIA GPUs or AWS-designed chips (Inferentia for inference, Trainium for training), used to train, fine-tune and serve models you host yourself.

**Drill-down.**

*1. Families*

| Family | Accelerator (memory each) | Typical use |
|---|---|---|
| g5 | NVIDIA A10G (24 GB); `g5.12xlarge`/`24xlarge` = 4 GPUs, `48xlarge` = 8 | 7B–13B inference, LoRA fine-tunes. **Your Qwen 2.5 7B work used `ml.g5.24xlarge`** |
| g6 | NVIDIA L4 (24 GB) | Cheaper inference per token for small models |
| g6e | NVIDIA L40S (48 GB) | 30B–70B (quantized) per GPU, bigger contexts |
| p4d / p4de | 8× A100 40 GB / 80 GB | Training, large-model serving |
| p5 / p5e / p5en | 8× H100 80 GB / H200 141 GB | Large training, high-throughput serving |
| p6 | NVIDIA Blackwell (B200/GB200) | Frontier scale **(verify)** |
| inf2 | Inferentia2 | Low cost per token inference via Neuron SDK |
| trn1 / trn2 | Trainium / Trainium2 | Training and inference via Neuron |

*2. What determines fit: the memory equation*
- **Weights** ≈ parameters × bytes per parameter: fp16/bf16 = 2 bytes, int8 = 1, int4 ≈ 0.5.
- **KV cache** ≈ 2 (K and V) × layers × KV heads × head dim × bytes × tokens in flight. It grows with **context length × concurrent requests**.
- **Overhead**: activations, CUDA context, framework (roughly 10–20%).

*3. Scaling one model across GPUs*: **tensor parallelism** (split each layer across GPUs in one node, needs fast NVLink) vs **pipeline parallelism** (split layers across GPUs or nodes) vs **replicas / data parallelism** (one full copy per GPU, more throughput, no splitting).

*4. Purchase options*: On-Demand, **Spot** (up to 90% off, 2-minute reclaim notice, good for training with checkpoints and batch), **Savings Plans / RIs**, and **On-Demand Capacity Reservations / Capacity Blocks for ML** (reserve GPUs for a future window, useful because GPUs are scarce).

*5. GPU vs Inferentia*: NVIDIA = best ecosystem (vLLM, TensorRT-LLM, every model works). Inferentia/Trainium = lower cost, but models must be compiled with **Neuron**, and support for new architectures can lag.

**Theoretical example: does Qwen 2.5 7B fit on one A10G?**
- Weights: 7.6 B params × 2 bytes ≈ **15 GB** (bf16).
- Free memory on a 24 GB A10G after weights and about 2 GB overhead ≈ 7 GB for KV cache.
- KV cache per token for Qwen2.5-7B (28 layers, 4 KV heads × 128 dim, GQA) ≈ 2 × 28 × 4 × 128 × 2 bytes ≈ **57 KB/token** (approximate, check the model config).
- 7 GB / 57 KB ≈ **120K tokens in flight**, e.g. about 30 concurrent requests at 4K context.
- So one GPU works. A 4-GPU `g5.24xlarge` gives either 4 replicas (4× throughput, each request on one GPU) or TP=4 (lower latency per request, larger context).
That's the reasoning to explain why you chose your instance: `[your example: replicas vs TP, what latency/concurrency target you had]`.

**Analogy.** GPU memory is a kitchen counter. The weights are the cookbook you must keep open, and the KV cache is the plates of orders in progress. A bigger counter (more VRAM) or more counters (more GPUs) means more orders at once.

**Traps**: sizing only for weights and forgetting the KV cache; picking p5 when g6e or quantization would do; ignoring GPU capacity availability in your region; paying for idle GPUs overnight (use scale-down schedules or async endpoints that scale to zero).

---

### B5. AWS App Runner

**Definition.** AWS App Runner is a fully managed service that takes a container image or source repository and runs it as an auto-scaling HTTPS web service, with no load balancers, clusters or scaling policies to configure.

**Drill-down**: you set CPU/memory, concurrency per instance, and min/max instances. It provides TLS, a domain and autoscaling on concurrent requests, can reach private VPC resources through a VPC connector, and can pause to save cost. **Limitations**: no GPUs, fewer networking and deployment controls than ECS, request timeout limits **(verify)**, and AWS has signalled limited new investment **(verify current status)**.

| | App Runner | ECS Fargate |
|---|---|---|
| Setup | Minutes | Hours (VPC, ALB, service) |
| Control | Low | High |
| Use | Internal tools, prototypes | Production services |

**Example**: a Streamlit demo of a document chatbot for an internal stakeholder demo goes on App Runner in 15 minutes. The production version moves to ECS behind an ALB with WAF and private subnets.

**Analogy**: a vending-machine restaurant. Put the food in and it serves customers, but you can't change the kitchen.

**Traps**: using it for regulated production workloads that need fine network control; assuming it supports long-lived streaming without checking timeouts.

---

### B6. Compute decision table

| Need | Pick | Why |
|---|---|---|
| Bursty API proxying to Bedrock, short requests | **Lambda** (+ API Gateway / Function URL) | Scale to zero, per-ms billing |
| Chat API with long SSE streams, steady traffic | **ECS Fargate + ALB** | No 15-min cap, many concurrent I/O-bound requests per task, warm pools |
| Document ingestion workers | **Lambda** (small docs) / **Fargate** (big PDFs, OCR, >15 min) | Match job duration |
| Self-hosted open model | **SageMaker AI endpoint** (LMI/vLLM) or **ECS/EKS on GPU EC2** | Managed autoscaling vs full control |
| Massive offline embedding/summarization backfill | **Bedrock batch inference**, Fargate Spot, SageMaker Batch Transform | Cheapest per item |
| Multi-step agent workflows with waits | **Step Functions**, **Lambda durable functions**, **AgentCore Runtime** | Durable state, retries, long sessions |
| Org already on Kubernetes / large GPU fleet | **EKS** + Karpenter | Reuse platform, bin-packing |
| Quick internal prototype | **App Runner** / Lambda Function URL | Fastest to ship |

---

### B — Q&A

#### Basic

**Q19. What is AWS Lambda?**
"A serverless compute service that runs my function in response to events, like an HTTP request, an SQS message or an S3 upload. It scales automatically from zero, and I pay per request and per millisecond. Each execution environment handles one request at a time, and the max run time is 15 minutes."

**Q20. What is a cold start and why does it happen?**
"When no warm environment is available, Lambda has to create a micro-VM, load my code, start the runtime and run my module-level init code, all before the handler runs. It happens on the first request, on every scale-out to a new concurrent environment, and after deployments. In Python AI apps the init time is mostly importing heavy libraries and creating clients."

**Q21. What's the difference between ECS and Fargate?**
"ECS is the orchestrator. It decides what containers run, how many, and wires them to load balancers. Fargate is one of the compute options under ECS (and EKS) where AWS provides the servers, so I just specify CPU and memory per task. The alternative is ECS on EC2, where I manage the instances. That's needed for GPUs."

**Q22. ECS task role vs execution role?**
"The execution role is used by ECS itself to pull the image from ECR, fetch secrets for injection, and send logs. The task role is the identity my application code uses at runtime to call Bedrock, S3 or DynamoDB. Mixing them up is a classic cause of AccessDenied."

#### Intermediate

**Q23. Lambda vs Fargate for an LLM chat API — compare them.**
"Lambda: scale to zero, per-ms billing, great for spiky short requests, but one request per environment, cold starts, a 15-minute cap and payload limits. Fargate: long-running processes, no cold starts once running, async Python handles many concurrent streams per task, connection pools stay warm. For an I/O-bound chat API with steady traffic and long streamed responses, I'd pick Fargate behind an ALB. For an event-driven ingestion step or a low-traffic internal API, Lambda."

**Q24. Provisioned concurrency vs SnapStart?**
"Provisioned concurrency keeps N environments fully initialized all the time, so there are no cold starts up to N, but I pay for them even when idle. SnapStart takes a snapshot of an initialized environment on a published version and restores it for new environments. Cold starts get much shorter but don't disappear, and it's cheaper for spiky traffic. On Python 3.12+ it charges for caching and restore, and I must handle uniqueness after restore: random seeds, network connections. You can't combine the two on one version."

**Q25. How do you reduce cold starts for a Python Lambda calling Bedrock?**
"Measure `Init Duration` in the REPORT logs first. Then: drop unnecessary dependencies, since boto3 is already in the runtime. Lazy-import heavy modules. Create clients at module scope. Raise memory, which raises CPU and init gets faster. Lambda Power Tuning finds the best setting. If that's not enough, SnapStart or scheduled provisioned concurrency on the prod alias."

**Q26. How do you decide which GPU instance to use for a model?**
"From memory. Weights are about 2 bytes per parameter in bf16. Then KV cache, which grows with context length times concurrent requests, plus about 15% overhead. That tells me the minimum GPU memory. Then throughput: replicas across GPUs for more requests per second, or tensor parallelism for lower latency and bigger models. Then cost and availability: L4 or A10G for small models, L40S or quantization for mid-size, A100 or H100 for big models or training. Finally I benchmark p95 latency and tokens per second with vLLM at real concurrency."

**Q27. Why can a Lambda in a VPC exhaust a database?**
"Each concurrent environment opens its own connection, and Lambda can scale to hundreds of environments in seconds, so Postgres hits `max_connections`. The fix is RDS Proxy, which pools and multiplexes connections, plus reserved concurrency to cap the function, or DynamoDB for that access pattern."

#### Advanced

**Q28. How do you stream LLM tokens from Python on Lambda?**
"The native streaming handler is a Node.js feature. In Python I run an ASGI app like FastAPI behind the Lambda Web Adapter in response-stream mode, exposed through a Function URL with `RESPONSE_STREAM`, or API Gateway REST with the `STREAM` response transfer mode added in late 2025. Inside, I iterate over `converse_stream` events and yield SSE frames. If streaming is central and traffic is steady, I'd put the same FastAPI app on Fargate instead. It's simpler and has no cold starts."

**Q29. When would you self-host a model instead of using Bedrock?**
"When the model isn't available on Bedrock or via Custom Model Import. When I need serving control like specific quantization, LoRA hot-swapping or speculative decoding. Or when volume is high and steady enough that a well-utilized GPU beats per-token pricing. The costs are capacity planning, patching, slow GPU autoscaling, and paying for idle GPUs. I model cost at realistic utilization, not peak."

**Q30. EKS or ECS for an AI platform team?**
"ECS if the team is small and runs a handful of services. It's simpler, integrates natively with ALB and IAM, and has less to maintain. EKS when the organization already runs Kubernetes, or we're operating a GPU fleet serving many models where Karpenter, KServe or Ray, and GPU bin-packing pay off. The deciding factor is usually operational ownership, not features."

#### Scenario

**Q31. "Lambda cold starts hurt our chat API's p95." What do you do?**
"Measure with Logs Insights on `@initDuration`: how often, and how long. Apply cheap fixes: trim dependencies, lazy imports, module-scope clients, more memory. If p95 still misses, SnapStart, or provisioned concurrency scheduled for business hours. Then I'd question the architecture: an I/O-bound chat API with steady traffic and long streams belongs on Fargate behind an ALB, with no cold starts. I'd also check time-to-first-token from the model, which often dominates and is fixed by prompt caching, a smaller model or cross-region profiles, not by Lambda tuning."

**Q32. "Our ingestion Lambda times out on big PDFs."**
"Lambda stops at 15 minutes. Options: split by page range and fan out with Step Functions Map. Use Textract's async API so Lambda only starts the job and an SNS completion event triggers the next step. Or route big files to a Fargate worker pool from the same queue based on size. And make sure the SQS visibility timeout exceeds processing time, so a message isn't redelivered mid-job."

---

## C. APIs and integration

### C1. Amazon API Gateway

**Definition.** Amazon API Gateway is a fully managed service for creating, securing and operating APIs at any scale. It's the front door that receives HTTP or WebSocket requests, authenticates and throttles them, and forwards them to backends like Lambda, HTTP services or other AWS services.

**Drill-down.**

*1. The three API types*
- **REST API**: the full-featured type. Resources, methods, request validation, mapping templates, API keys + **usage plans** (per-client quotas), caching, WAF, **private APIs** (reachable only through a VPC endpoint), canary stage deployments, and **response streaming** (Nov 2025).
- **HTTP API**: lighter, cheaper, lower latency. Native **JWT authorizers** (Cognito/OIDC), Lambda and HTTP proxy integrations, CORS. Fewer features (no usage plans, no direct WAF, no caching).
- **WebSocket API**: persistent two-way connections. Routes `$connect`, `$disconnect`, `$default` and custom routes. The backend pushes messages to clients with the `@connections` management API.

*2. Key terms*
- **Integration**: what the API calls. Lambda proxy, HTTP proxy, AWS service integration (e.g. directly to SQS or Step Functions), or a private integration via VPC Link to an ALB/NLB.
- **Stage**: a deployed snapshot (`dev`, `prod`) with its own settings and variables.
- **Authorizer**: IAM (SigV4), Cognito user pool, JWT, or **Lambda authorizer** (custom logic returning an IAM policy, cacheable).
- **Throttling**: token-bucket limits at account (default 10,000 RPS steady, 5,000 burst per region **(verify)**), stage, method and usage-plan level. Over the limit gives **429**.
- **Integration timeout**: REST default **29 s**, raisable for Regional/private REST APIs via Service Quotas (may reduce your account throttle quota). HTTP API **30 s** hard. With **REST response streaming**, up to **15 minutes**.

*3. Request flow, step by step*
Client → (CloudFront/WAF) → API Gateway: TLS termination → authorizer (cached decision) → throttling / usage-plan check → request validation → integration call (Lambda/HTTP) → wait up to the integration timeout → map the response → return. On a timeout the client gets **504** even if the backend keeps working.

*4. Comparison*

| | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| Timeout | 29 s default, raisable (Regional/private); 15 min with streaming | 30 s hard | 29 s per integration; idle 10 min; connection max 2 h |
| Streaming | **Yes** (`STREAM` mode) | No | Push messages |
| Auth | IAM, Cognito, Lambda, API keys | IAM, JWT, Lambda | IAM, Lambda on `$connect` |
| WAF / caching / usage plans | Yes / Yes / Yes | No / No / No | WAF **(verify)** / No / No |
| Cost | Highest | Lowest | Per message + connection-minute |
| Payload | 10 MB | 10 MB | 128 KB message (32 KB frames) |

*5. The 29-second problem for LLM apps, with options ranked*
1. **Stream tokens**: REST streaming, Lambda Function URL streaming, or ALB + Fargate SSE. The first token arrives in about a second and the connection stays alive.
2. **Async job pattern**: `POST /jobs` returns `202 + jobId`. Work runs on SQS/Step Functions/Fargate. The client polls `GET /jobs/{id}` or gets pushed over WebSocket.
3. **WebSocket API**: a Lambda on `$default` calls `converse_stream` and pushes each chunk with `post_to_connection`.
4. **Raise the REST integration timeout**: valid but it costs throttle quota and only moves the wall.

**Theoretical example: trace a request end to end.**

```
Analyst browser
   │ HTTPS POST /ask  (JWT from Cognito / corporate SSO)
   ▼
CloudFront + WAF (rate limit 100 req/5 min per IP, managed rule groups)
   ▼
API Gateway REST (Regional)  ──►  Lambda authorizer (validates JWT, adds tenant + entitlements to context; cached 300 s)
   │  integration: Lambda, response transfer mode STREAM
   ▼
Lambda (private subnet, Web Adapter + FastAPI)
   │ 1. retrieve chunks from OpenSearch (filter: tenant, entitlement)
   │ 2. converse_stream ─► bedrock-runtime VPC endpoint ─► Bedrock (cross-region profile)
   ▼
Tokens stream back: Bedrock → Lambda → API Gateway → CloudFront → browser
   t=0.0 s request   t≈0.2 s auth   t≈0.5 s retrieval   t≈1.2 s first token   t≈15 s done
   (timings are illustrative assumptions)
Without streaming, a 35-second answer would hit 504 at 29 s.
```

**Analogy.** API Gateway is a hotel reception. The REST API is the full concierge desk (keys, guest lists, luggage rules). The HTTP API is the express check-in kiosk. The WebSocket API is a room phone line that stays connected.

**Code / config** (async job pattern, SAM-style excerpt):

```yaml
AskJobApi:
  Type: AWS::Serverless::HttpApi
SubmitJob:
  Type: AWS::Serverless::Function
  Properties:
    Handler: submit.handler        # writes job to DynamoDB, sends SQS msg, returns 202 {jobId}
    Events: { Submit: { Type: HttpApi, Properties: { ApiId: !Ref AskJobApi, Path: /jobs, Method: post } } }
```

**Traps**: setting the Lambda timeout to 60 s behind a 29 s API (504 for the user, work continues and bills); forgetting that HTTP APIs can't attach WAF directly; caching Lambda authorizer results with a key that doesn't include the tenant; using API keys as authentication (they're for usage plans, not security).

---

### C2. Application Load Balancer (ALB)

**Definition.** An Application Load Balancer is a layer-7 (HTTP/HTTPS) load balancer that distributes incoming requests across targets (ECS tasks, EC2, IPs, Lambda), using rules on path, host, headers and query strings, with health checks and TLS termination.

**Drill-down.**
- **Listener**: port + protocol (443 with an ACM certificate). **Rules** route to **target groups**.
- **Target group**: a set of targets + a health check (path, interval, thresholds) + **deregistration delay** (connection draining).
- **Idle timeout**: default **60 s**, configurable up to 4,000 s. It closes connections with no bytes flowing, which kills quiet SSE streams.
- Features: sticky sessions, weighted target groups (used for blue/green and canary), Cognito/OIDC authentication at the listener, WAF, HTTP/2, gRPC, mutual TLS.
- Lambda as a target: 1 MB request/response limit.

| | ALB | NLB | API Gateway |
|---|---|---|---|
| Layer | 7 (HTTP) | 4 (TCP/UDP/TLS) | 7 (managed API) |
| Long connections | Yes (idle timeout up to 4,000 s) | Yes (very long) | Limited (29 s / streaming / WS) |
| Pricing | Hourly + LCU | Hourly + NLCU | Per request |
| Best for | Containers, SSE streaming | Extreme throughput, static IPs, PrivateLink services | Serverless APIs, usage plans |

**Theoretical example: keeping an SSE stream alive.**
An agent thinks silently for 70 s before the next token. ALB idle timeout is 60 s, so at 60 s the ALB closes the connection and the user sees a broken stream. Fix: raise the idle timeout to 300 s **and** send an SSE comment heartbeat (`: ping\n\n`) every 15 s so bytes keep flowing. Also disable proxy buffering (e.g. `X-Accel-Buffering: no` if nginx sits in between).

**Analogy.** An ALB is a restaurant host who reads your reservation (path/host) and seats you at the right section, skipping tables that look closed (failed health checks).

**Traps**: health checks hitting an endpoint that loads the model (slow, so it flaps); deregistration delay too short for in-flight streams during deploys; idle timeout cutting streams.

---

### C3. Amazon SQS (Simple Queue Service)

**Definition.** Amazon SQS is a fully managed message queue that lets one part of a system send messages that another part processes later, decoupling producers from consumers and buffering spikes, with at-least-once delivery.

**Drill-down.**

*1. Queue types*
- **Standard**: near-unlimited throughput, **at-least-once** (duplicates possible), best-effort ordering.
- **FIFO**: strict ordering **per `MessageGroupId`**, deduplication (5-minute window via `MessageDeduplicationId` or content hash). 300 msg/s per API action without batching, 3,000 with batching, much higher with high-throughput mode.

*2. Key terms and the message lifecycle*
- **Send**: producer sends (max size raised from 256 KB to **1 MiB** in 2025 **(verify)**. For bigger payloads, store in S3 and send a pointer, the "claim-check" pattern).
- **Receive**: consumer polls. **Long polling** (`WaitTimeSeconds` up to 20) waits for messages and cuts empty responses.
- **Visibility timeout**: after a receive, the message is hidden from others for this long (default 30 s, max 12 h).
- **Delete**: on success the consumer deletes it. If it doesn't delete before the timeout, the message **reappears** and `ApproximateReceiveCount` increments.
- **Redrive policy → DLQ**: after `maxReceiveCount` receives, SQS moves it to the dead-letter queue.
- **DLQ redrive**: after fixing the bug, move messages back to the source queue.
- **Retention**: 1 min – 14 days (default 4 days). **Delay queues** (up to 15 min).
- **Lambda event source mapping**: Lambda polls in batches. Set the queue visibility timeout ≥ **6× the function timeout**. Use **`ReportBatchItemFailures`** so only failed messages are retried. **Maximum concurrency** setting caps how many Lambdas the queue can drive, which protects Bedrock quotas.

*3. Comparison: SQS vs SNS vs EventBridge vs Kinesis*

| | SQS | SNS | EventBridge | Kinesis Data Streams |
|---|---|---|---|---|
| Model | Queue (pull) | Pub/sub (push) | Event bus with rules (push) | Ordered log (pull) |
| Consumers per message | One | Many | Many (per rule) | Many, each with own position |
| Persistence | Until deleted (≤14 d) | None (unless delivered to SQS) | Archive optional | 24 h – 365 d |
| Replay | No | No | Yes (archive) | Yes |
| Ordering | FIFO only | FIFO topics | No | Per shard |
| Use | Work queues, buffering | Fan-out | Routing by content, SaaS/AWS events | Streams, analytics, multiple readers |

**Theoretical example: one message through visibility timeout → retry → DLQ.**
Config: visibility timeout 120 s, `maxReceiveCount` = 3, a worker that crashes on a corrupt PDF.

```
t=0     Producer sends msg M (doc-123)                          receiveCount=0
t=1     Worker A receives M  -> M hidden until t=121             receiveCount=1
t=40    Worker A crashes (corrupt PDF) -> no delete
t=121   M visible again
t=122   Worker B receives M  -> hidden until t=242               receiveCount=2
t=150   Worker B fails again
t=243   Worker C receives M                                      receiveCount=3
t=260   Worker C fails
t=364   Next receive attempt: receiveCount would exceed 3 -> SQS moves M to DLQ
        CloudWatch alarm: DLQ ApproximateNumberOfMessagesVisible > 0 -> page on-call
Fix bug -> StartMessageMoveTask (DLQ redrive) -> M back on main queue -> processed once.
```

Second lesson: if processing took 150 s with a 120 s timeout, M would reappear at t=121 **while A is still working**, so two workers process the same doc. Hence: **timeout > worst-case processing**, and **idempotent writes**.

**Analogy.** SQS is the ticket rail in a restaurant kitchen. A cook takes a ticket. While they cook, it's hidden from the others (visibility timeout). If they finish, they spike it (delete). If they walk out, the ticket goes back on the rail. After three failed attempts, the ticket goes to the manager's desk (DLQ).

**Code / config.**

```python
def handler(event, context):            # SQS -> Lambda with ReportBatchItemFailures enabled
    failures = []
    for r in event["Records"]:
        try:
            process(json.loads(r["body"]))          # must be idempotent
        except Exception:
            failures.append({"itemIdentifier": r["messageId"]})
    return {"batchItemFailures": failures}
```

**Traps**: visibility timeout shorter than processing; non-idempotent consumers; no DLQ alarm; one poison message making the whole batch retry (no partial batch failures); using FIFO when you don't need ordering (lower throughput); unbounded Lambda concurrency from the queue overwhelming Bedrock.

---

### C4. Amazon SNS and Amazon EventBridge

**Definition.** **Amazon SNS** is a pub/sub messaging service that pushes each published message to all subscribers of a topic. **Amazon EventBridge** is a serverless event bus that receives events from AWS services, your apps and SaaS partners, and routes them to targets using content-based rules.

**Drill-down.**
- **SNS**: topics; subscriptions (SQS, Lambda, HTTP/S, email, SMS, mobile push, Firehose); **filter policies** on message attributes or body; FIFO topics; message fan-out to many SQS queues ("SNS → SQS fan-out"); retries with a subscription DLQ.
- **EventBridge**:
  - **Event bus**: default (AWS service events), custom, partner (SaaS).
  - **Rule**: an **event pattern** matching any JSON field (prefix, suffix, numeric ranges, exists, anything-but) → up to 5 **targets** per rule (Lambda, SQS, Step Functions, ECS task, API destinations…), with input transformation.
  - **Archive and replay**: re-send past events after a bug fix.
  - **Schema registry**: discover event schemas, generate code bindings.
  - **Pipes**: point-to-point source → filter → enrich → target (e.g. SQS → Lambda enrichment → Step Functions).
  - **Scheduler**: millions of one-off or cron schedules with retries.
  - Cross-account and cross-region buses.

| | SNS | EventBridge |
|---|---|---|
| Routing | Topic + attribute filters | Rich content patterns on any field |
| Sources | Your publishers | AWS services, SaaS, your apps |
| Throughput | Very high | High (soft limits per region) |
| Latency | Lower | Slightly higher |
| Replay | No | Yes |
| Use | Simple high-volume fan-out, SMS/push | Event-driven architectures, S3 events, cross-account |

**Theoretical example: routing uploads by type.**
S3 emits `Object Created` for `raw/acme/q3-call.mp3`, `raw/acme/10k.pdf`, `raw/acme/fundamentals.csv` to the default bus.
- Rule 1: `suffix .pdf` → SQS `pdf-ingest` → OCR/parse workers.
- Rule 2: `suffix .mp3` → Step Functions transcription workflow (Transcribe → chunk → embed).
- Rule 3: `suffix .csv` → Lambda that loads structured data into the warehouse, not the vector store.
- Rule 4: everything → archive (90 days) for replay.
A parser bug for PDFs is found on Friday. Fix it, then **replay** Friday's archived PDF events, and only PDFs get reprocessed.

**Analogy.** SNS is a loudspeaker announcement: everyone subscribed hears it. EventBridge is a mailroom sorter that reads each envelope and puts it in the right pigeonholes by any detail on it, and keeps photocopies for later.

**Traps**: assuming EventBridge or SNS guarantee exactly-once (both are at-least-once); no DLQ on targets; event loops (a target emits an event that matches its own rule); hitting the 256 KB event size **(verify)** by putting documents in events instead of S3 pointers.

---

### C5. AWS Step Functions

**Definition.** AWS Step Functions is a serverless workflow orchestrator. You define a state machine in Amazon States Language (JSON), and the service runs each step, passes data between steps, retries and catches errors, and records the full execution history.

**Drill-down.**

*1. State types*: `Task` (do work: Lambda, ECS `.sync`, Bedrock, Textract, DynamoDB, SQS, any AWS SDK call), `Choice` (branch), `Parallel` (fixed branches), `Map` (iterate over items), `Wait`, `Pass`, `Succeed`, `Fail`.

*2. Workflow types*

| | Standard | Express |
|---|---|---|
| Max duration | 1 year | 5 minutes |
| Semantics | Exactly-once step execution | At-least-once |
| Pricing | Per state transition | Per request + duration/memory |
| History | Full, 90 days in console | CloudWatch Logs |
| Use | Document pipelines, human approval, long agents | High-volume short flows, per-item children of a Distributed Map |

*3. Integration patterns*: **Request-response** (call and move on), **`.sync`** (start a job, e.g. ECS task or Glue, and wait for completion), **`.waitForTaskToken`** (pause until an external system calls `SendTaskSuccess`, used for human approval or callbacks).

*4. Map state*: **Inline** (up to 40 concurrent iterations, within the execution's history limit) vs **Distributed** (reads items from S3: a JSON/CSV manifest or an object listing; runs up to **10,000** parallel child workflows; `MaxConcurrency`, `ToleratedFailurePercentage`, `ItemBatcher`, results written to S3).

*5. Error handling*: `Retry` per error type (`ErrorEquals`, `IntervalSeconds`, `BackoffRate`, `MaxAttempts`, `MaxDelaySeconds`, `JitterStrategy`), then `Catch` → fallback state. Payload per state is limited to **256 KB** **(verify)**, so pass S3 pointers.

*6. Step Functions vs alternatives*

| | Step Functions | Chained Lambdas | SQS pipeline | Lambda durable functions | Airflow (MWAA) |
|---|---|---|---|---|---|
| Visibility | Visual + history | None | Per queue | Code + checkpoints | DAG UI |
| Retries | Declarative per step | DIY | Redrive | In code | Per task |
| Long waits | Up to 1 year | No | No | Up to 1 year | Yes |
| Best for | Orchestrated pipelines, audit trail | Never (anti-pattern) | Simple decoupled stages | Code-first agent flows | Scheduled batch data pipelines |

**Theoretical example: a 10-K processing workflow.**

```
Start (input: s3://raw/acme/10k-2026.pdf)
  │
  ▼
[Task] Textract StartDocumentAnalysis  (.waitForTaskToken via SNS callback)
  │  Retry: ThrottlingException x5, backoff 2.0, jitter FULL
  ▼
[Task] Lambda: build sections + tables -> writes chunks/*.json to S3, returns manifest key
  ▼
[Map - DISTRIBUTED] over manifest (e.g. 1,800 chunks), MaxConcurrency 50
   └─ child (Express): Bedrock InvokeModel (embedding) -> OpenSearch bulk upsert
        Retry ThrottlingException x6 ; Catch -> write to failed/ prefix
  ▼
[Choice] failed chunks > 1% ?  ── yes ──► [Task] SNS alert, status=PARTIAL
  │ no
  ▼
[Task] DynamoDB UpdateItem doc status=INDEXED, version=n
  ▼
Succeed
```

Why `MaxConcurrency 50`? Assume the embedding quota is 6,000 requests/min (**assumption**) and each child makes one call taking about 0.4 s. Then 50 parallel × 150 calls/min each = 7,500/min, which is over quota. Drop to about 35 to stay under, or batch several chunks per call. Concurrency is your throttle.

**Analogy.** Step Functions is a project manager with a checklist. It hands each task to the right person, waits, retries politely if someone's busy, escalates when something fails, and keeps a written log of everything that happened.

**Code / config** (Distributed Map excerpt):

```json
"EmbedChunks": {
  "Type": "Map",
  "ItemReader": { "Resource": "arn:aws:states:::s3:getObject",
                  "ReaderConfig": { "InputType": "JSON" },
                  "Parameters": { "Bucket": "fds-research-docs", "Key.$": "$.manifestKey" } },
  "ItemProcessor": {
    "ProcessorConfig": { "Mode": "DISTRIBUTED", "ExecutionType": "EXPRESS" },
    "StartAt": "Embed",
    "States": { "Embed": {
        "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke",
        "Parameters": { "FunctionName": "embed-chunk", "Payload.$": "$" },
        "Retry": [{ "ErrorEquals": ["ThrottlingException", "Lambda.TooManyRequestsException"],
                    "IntervalSeconds": 2, "BackoffRate": 2.0, "MaxAttempts": 6, "JitterStrategy": "FULL" }],
        "End": true } }
  },
  "MaxConcurrency": 35, "ToleratedFailurePercentage": 1, "End": true
}
```

**Traps**: passing whole documents between states (256 KB limit); Standard workflows for millions of tiny items (the per-transition cost explodes, so use Express children); unbounded Map concurrency overwhelming downstream quotas; forgetting that Express is at-least-once (idempotency again).

---

### C6. Amazon Kinesis and Amazon MSK

**Definition.** **Kinesis Data Streams** is a serverless, sharded, ordered and replayable stream for real-time data, where many consumers read the same records independently. **Amazon MSK** is managed Apache Kafka, which provides the same streaming-log model with the Kafka API and ecosystem.

**Drill-down.**
- **Kinesis terms**: **stream** → **shards** (capacity unit: about 1 MB/s or 1,000 records/s write, 2 MB/s read); **partition key** (hashed to pick the shard; same key = same shard = ordered); **sequence number**; **retention** 24 h default up to 365 days; **on-demand** vs **provisioned** capacity mode; **enhanced fan-out** (2 MB/s per consumer per shard, push); consumers via KCL, Lambda event source mapping, Flink (Managed Service for Apache Flink).
- **Firehose**: managed delivery to S3/Redshift/OpenSearch/Splunk, buffering, Parquet conversion, Lambda transform. Not a consumer API, just delivery.
- **MSK**: brokers, topics, partitions, consumer groups, offsets; MSK Serverless; MSK Connect (Kafka Connect).

| | Kinesis Data Streams | MSK | SQS |
|---|---|---|---|
| Model | Ordered log | Ordered log (Kafka) | Queue |
| Replay | Yes | Yes | No |
| Multiple independent consumers | Yes | Yes | No |
| Ops | Serverless | Brokers (or Serverless) | Serverless |
| Ecosystem | AWS-native | Kafka (Connect, Streams, Schema Registry) | AWS-native |
| Pick when | AWS-native streaming | Org standard is Kafka, very high throughput | Work distribution |

**Theoretical example: real-time news to searchable insights.**
A news vendor pushes 2,000 articles/min (**assumption**), average 4 KB each, so 8 MB/min ≈ 0.13 MB/s. That's 1 shard by bandwidth, but 2,000/60 ≈ 33 records/s, also fine. Pick 2 shards for headroom (or on-demand). Partition key = ticker, so per-ticker ordering is preserved. Consumers: (1) Lambda that embeds and indexes into OpenSearch, (2) Flink job computing per-ticker sentiment over a 5-minute window, (3) Firehose archiving to S3 as Parquet. A bug in consumer 1? Reset its iterator to 6 hours ago and replay. The others are unaffected.

**Analogy.** Kinesis is a security-camera recording: everyone can watch from any point in the last N days, at their own pace. SQS is a to-do pile: once someone takes a task, it's gone.

**Traps**: a hot partition key (one ticker on earnings day) saturating one shard; Lambda consumer errors blocking the shard (use bisect-on-error, max retries, on-failure destination); using Kinesis when you just need a queue.

---

### C — Q&A

#### Basic

**Q33. What is API Gateway, and what are its three API types?**
"A managed front door for APIs that handles auth, throttling, validation and routing to backends like Lambda. REST APIs are full-featured: usage plans, WAF, caching, private APIs, response streaming. HTTP APIs are cheaper and faster, with JWT auth but fewer features. WebSocket APIs keep a persistent two-way connection so the server can push messages."

**Q34. What is SQS and what is a dead-letter queue?**
"SQS is a managed message queue that decouples producers from consumers and buffers load, with at-least-once delivery. A DLQ is a second queue where a message lands after failing more than `maxReceiveCount` times, so poison messages don't loop forever. I alarm on DLQ depth and redrive after fixing the bug."

**Q35. SNS vs SQS?**
"SNS pushes each message to every subscriber right away. It's fan-out with no storage. SQS stores messages until a single consumer pulls and deletes them. It's buffering and work distribution. Together, SNS → several SQS queues gives every consumer its own durable copy."

**Q36. What is Step Functions?**
"A serverless orchestrator where I define a workflow as a state machine. Each step can call Lambda, ECS, Bedrock, Textract or any AWS API, with built-in retries, error catching, parallel and map steps, waits, and a full execution history. Standard workflows run up to a year with exactly-once steps. Express workflows are for high-volume runs under five minutes."

**Q37. What's an ALB and how is it different from an NLB?**
"An ALB is a layer-7 load balancer. It understands HTTP, routes on path, host and headers, terminates TLS, does health checks, and works with WAF and Cognito auth. An NLB is layer-4, TCP/UDP, extremely high throughput with static IPs, and is what you put behind a PrivateLink service. For containerized FastAPI with SSE streaming, ALB."

#### Intermediate

**Q38. How do you handle the API Gateway 29-second limit for LLM calls?**
"Don't make the client wait for the full answer: stream it. API Gateway REST now supports response streaming for up to 15 minutes, and Function URLs and ALB + Fargate stream too. For genuinely long work, like agents or big summaries, use the async pattern: return a job ID immediately, process off SQS or Step Functions, and push results over WebSocket or let the client poll. Raising the REST integration timeout is possible for Regional APIs, but it trades away throttle quota, so it's a last resort."

**Q39. What is the visibility timeout and why does it matter?**
"It's how long a received message stays invisible to other consumers. If processing takes longer, the message reappears and another worker processes it too, which means duplicates. I set it above worst-case processing time, at least six times the Lambda timeout for event source mappings. Long jobs extend it with `ChangeMessageVisibility` as a heartbeat."

**Q40. Standard vs FIFO queue?**
"Standard has near-unlimited throughput, at-least-once delivery and best-effort ordering. FIFO guarantees order within a message group and deduplicates, with lower throughput. For document embedding I use Standard, because order doesn't matter and deterministic chunk IDs make duplicates harmless. FIFO when order per entity matters, like sequential updates to the same document, with the document ID as the group ID."

**Q41. EventBridge vs SNS?**
"EventBridge for content-based routing on any field, AWS service and SaaS events, cross-account buses, archive and replay, Pipes and Scheduler. SNS for very high-throughput simple fan-out and SMS or mobile push. For S3-triggered pipelines I prefer EventBridge: filter on prefix and suffix, route file types to different pipelines, replay after a fix."

**Q42. Standard vs Express Step Functions?**
"Standard: up to a year, exactly-once step execution, full history, priced per state transition. Right for document workflows, human approvals, long agents. Express: up to five minutes, at-least-once, priced by requests and duration. Right for high-volume short flows and as the child workflows of a Distributed Map processing millions of items."

#### Advanced

**Q43. Why Step Functions instead of chaining Lambdas?**
"Chained Lambdas hide the workflow in code, make retries ad hoc, and you pay for one Lambda waiting on another. Step Functions gives a visible state machine, declarative per-step retries with backoff and jitter, catch-and-fallback, Distributed Map over S3 for massive fan-out, `.sync` and callback patterns, and direct integrations with Bedrock and Textract. The execution history is an audit trail, which matters for financial data."

**Q44. How do you make an SQS consumer idempotent?**
"Every message carries an idempotency key, for ingestion `docId#version#chunkIndex`. Writes use it as the primary key, so they're upserts. For side effects that can't be upserted, I record processed keys in DynamoDB with a conditional put on `attribute_not_exists` and a TTL, and skip duplicates. Powertools for AWS Lambda has an idempotency utility for this."

**Q45. Kinesis vs SQS vs MSK for a real-time news feed?**
"If several consumers need the same ordered stream, like indexing, sentiment and archive, with replay, that's Kinesis or MSK. Kinesis if we want serverless and AWS-native. MSK if the company is a Kafka shop or needs Kafka Connect. If it's just 'each article processed once by a pool of workers', SQS is simpler and cheaper."

**Q46. How do you protect Bedrock quotas from a burst of queue messages?**
"Limit concurrency at the consumer: SQS event source mapping maximum concurrency, or reserved concurrency on the Lambda, or `MaxConcurrency` on a Distributed Map, or a fixed Fargate worker count. Size it from the quota: allowed requests per minute divided by requests per minute per worker. Add adaptive retries with jitter for the throttles that still happen, and let the queue absorb the backlog. That's the whole point of the queue."

#### Scenario

**Q47. "Messages are processed twice and the DLQ is filling up."**
"Duplicates usually mean the visibility timeout is shorter than processing time, or the worker crashed after doing the work but before deleting. A filling DLQ means consistent failures. I'd read the DLQ messages and correlate logs by message ID. Common causes are a malformed doc, Bedrock throttling without enough retries, or timeouts. Fix: longer visibility timeout, partial batch failure reporting, idempotent writes, backoff on throttles, and only then redrive the DLQ."

**Q48. "Design an API where an analyst's question may take 2–3 minutes to answer."**
"`POST /questions` hits a Lambda that writes a job record to DynamoDB as `QUEUED`, starts a Step Functions execution or sends an SQS message, and returns 202 with the job ID. The agent runs on Fargate or AgentCore Runtime. It writes progress events (retrieving, calling a tool, drafting) to DynamoDB and pushes them over a WebSocket API keyed by connection ID, or the client polls `GET /questions/{id}`. The final answer and citations are stored with status `DONE`. That gives a responsive UI, no timeout ceiling, retries, and an audit trail."

---

## D. GenAI on AWS

### D1. Amazon Bedrock: overview

**Definition.** Amazon Bedrock is a fully managed service that gives you access to foundation models from Amazon and leading AI companies (Anthropic, Meta, Mistral, Cohere, DeepSeek, Qwen, OpenAI open-weight models and others) through one API. It runs inside AWS's security model (IAM, VPC endpoints, KMS, CloudTrail) and adds managed RAG, agents, guardrails, evaluation and customization. Your prompts and outputs aren't used to train the base models and aren't shared with model providers.

**Drill-down.**

*1. The layers of Bedrock*

| Layer | Components | One-line purpose |
|---|---|---|
| **Inference** | `InvokeModel`, `Converse`, streaming variants, OpenAI-compatible endpoints (`bedrock-runtime` / `bedrock-mantle`) **(verify feature split)** | Call models |
| **Capacity and routing** | On-demand quotas, cross-region inference profiles, service tiers (Priority/Standard/Flex/Reserved), Provisioned Throughput, batch inference | Get throughput at the right price |
| **Efficiency** | Prompt caching, intelligent prompt routing, distillation | Cut cost and latency |
| **Safety** | Guardrails (incl. contextual grounding, Automated Reasoning checks), `ApplyGuardrail` | Control inputs and outputs |
| **Knowledge** | Knowledge Bases, Bedrock Data Automation, rerankers | Managed RAG and document extraction |
| **Agents** | Agents for Bedrock, **AgentCore** (Runtime, Gateway, Memory, Identity, Code Interpreter, Browser, Observability, Policy, Evaluations) | Build and run agents |
| **Customization** | Fine-tuning, continued pretraining, distillation, reinforcement fine-tuning **(verify models)**, Custom Model Import | Adapt models |
| **Governance** | Model evaluation, invocation logging, CloudTrail, CloudWatch metrics, application inference profiles (cost tags) | Measure, audit, attribute cost |

*2. Data privacy model (say this precisely)*: inputs and outputs aren't used to train Bedrock base models and aren't shared with third-party model providers. Model providers have no access to the **model deployment accounts**. Data is encrypted in transit (TLS 1.2+) and at rest. You can use **PrivateLink** so traffic never leaves the AWS network. Invocation logging is **off by default**, and if enabled, the logs go to **your** S3 or CloudWatch with **your** KMS key. Customization jobs produce models private to your account.

*3. Model access*: you enable foundation models in the Bedrock console per account/region (some providers need a use-case form or Marketplace subscription). Access is then governed by IAM on model ARNs. **Amazon Nova** is AWS's own family: Nova Micro/Lite/Pro/Premier (gen 1), **Nova 2** (Nova 2 Lite from Dec 2025, plus Pro, Sonic for speech-to-speech, Omni **(verify GA status)**), Nova Canvas/Reel for images and video, Nova multimodal embeddings **(verify)**. Embedding options: Titan Text Embeddings V2, Cohere Embed, Nova embeddings.

*4. Bedrock vs alternatives*

| | Bedrock | SageMaker AI endpoint | Direct vendor API (e.g. Anthropic, OpenAI) |
|---|---|---|---|
| Infra management | None | You size instances | None |
| Data stays in AWS / PrivateLink | Yes | Yes | No (leaves your cloud) |
| IAM, CloudTrail, KMS | Native | Native | Vendor's own |
| Model choice | Many managed models + imported | Any model you can containerize | One vendor |
| Pricing | Per token / provisioned | Per instance-hour | Per token |
| Newest vendor features | Sometimes later | N/A | First |

*5. When to use / not*: use Bedrock by default for managed models when data governance matters, which is exactly a FactSet-style situation. Don't use it when you need a model or serving trick it doesn't support (then SageMaker or EKS), or when a vendor-only feature is critical and governance allows a direct API.

**Theoretical example: what happens on one Converse call.**

```
FastAPI task (role rag-api-task, private subnet)
  1. SigV4-signs request -> bedrock-runtime.us-east-1.amazonaws.com
  2. Private DNS -> interface endpoint ENI -> endpoint policy check
  3. Bedrock authenticates the role, IAM check on inference-profile + model ARNs
  4. Quota check: RPM/TPM for this model in this account (reserve input + maxTokens)
  5. Input guardrail (if guardrailConfig): content filters, PII, denied topics
  6. Cross-region profile picks a region with capacity (e.g. us-east-2), routes over AWS backbone
  7. Model generates tokens (streamed back if ConverseStream)
  8. Output guardrail: grounding check, PII masking
  9. Response with usage {inputTokens, outputTokens, cacheRead...} + metrics.latencyMs
 10. Side effects: CloudWatch metrics (AWS/Bedrock), CloudTrail management event,
     invocation log (prompt + response) to your S3/CloudWatch if enabled
```

**Analogy.** Bedrock is a food court of models under one roof: one entrance (API), one security guard (IAM), one bill, and the cooks (model providers) never see who the customers are or keep their orders.

**Traps**: claiming "Bedrock models are trained on our data" or the reverse without nuance; forgetting to enable model access per region; assuming every model supports every feature (tools, caching, guardrails, batch). Always check the model's feature table.

---

### D2. InvokeModel vs Converse, streaming, and tool use

**Definition.** `InvokeModel` is Bedrock's low-level inference API, where the request body is each model provider's native JSON format. `Converse` is Bedrock's unified, model-agnostic chat API with one message schema for system prompts, multi-turn messages, tool use, guardrails and inference settings. Both have streaming variants (`InvokeModelWithResponseStream`, `ConverseStream`).

**Drill-down.**

*1. Converse request anatomy*
- `modelId`: a model ID, inference profile ID/ARN, prompt router ARN, or provisioned/imported model ARN.
- `system`: list of system content blocks (text, `cachePoint`, guard content).
- `messages`: alternating `user` / `assistant` turns. Content blocks: `text`, `image`, `document`, `toolUse`, `toolResult`, `cachePoint`.
- `inferenceConfig`: `maxTokens`, `temperature`, `topP`, `stopSequences`.
- `toolConfig`: `tools` (each a `toolSpec` with name, description, JSON schema) + `toolChoice` (`auto`, `any`, or a specific `tool`).
- `guardrailConfig`: guardrail ID + version (+ `streamProcessingMode` for streaming).
- `additionalModelRequestFields`: provider-specific extras (e.g. extended thinking parameters).
- Response: `output.message`, `stopReason` (`end_turn`, `tool_use`, `max_tokens`, `stop_sequence`, `guardrail_intervened`, `content_filtered`), `usage`, `metrics.latencyMs`.

*2. Streaming event sequence (ConverseStream)*: `messageStart` → per content block: `contentBlockStart` (for tool use, carries `toolUseId` + `name`) → many `contentBlockDelta` (`text` pieces or `toolUse.input` **JSON string fragments**) → `contentBlockStop` → `messageStop` (`stopReason`) → `metadata` (usage + latency).

*3. Tool-use loop, step by step*
1. Send user message + `toolConfig`.
2. Model replies with `stopReason = tool_use` and one or more `toolUse` blocks `{toolUseId, name, input}`.
3. Append the assistant message **exactly as returned** to history.
4. Your code validates the input and runs the tool.
5. Append a **user** message containing `toolResult {toolUseId, content: [json|text], status}`.
6. Call Converse again with the full history. Repeat until `stopReason = end_turn` (cap the number of iterations).

*4. Comparison*

| | `InvokeModel` | `Converse` |
|---|---|---|
| Body | Provider-native JSON | Unified schema |
| Switching models | Rewrite request builder | Change `modelId` |
| Tool use | Provider-specific | Unified `toolUse` / `toolResult` |
| Embeddings / image generation | **Yes (only way)** | No |
| Usage + latency | Varies by model | Standard `usage`, `metrics` |
| Provider-only features | All | Most; rest via `additionalModelRequestFields` |

Say: **"Converse for chat and agents, InvokeModel for embeddings and model-specific features."**

*5. Retry configuration (botocore)*: retry modes are `legacy` (old default), `standard` (exponential backoff with jitter, retries throttling and transient 5xx, default 3 attempts), and `adaptive` (standard + a **client-side token bucket** that slows the whole client after throttles). Also set `read_timeout` (default **60 s**, too short for long generations), `connect_timeout`, `max_pool_connections`.

**Theoretical example: tool-use conversation trace.**

```
messages[0] user:       "What was ACME's FY2025 EBITDA and how did it change vs FY2024?"
-> Converse
<- assistant: toolUse{id:t1, name:get_company_fundamentals, input:{ticker:ACME, metric:ebitda, period:FY2025}}
   toolUse{id:t2, name:get_company_fundamentals, input:{ticker:ACME, metric:ebitda, period:FY2024}}
   stopReason=tool_use
messages[1] assistant:  (both toolUse blocks, unchanged)
messages[2] user:       toolResult{t1: {value: ..., source:"fundamentals-api"}}, toolResult{t2: {...}}
-> Converse
<- assistant text: "ACME's FY2025 EBITDA was ... up x% from ... (source: fundamentals-api)"
   stopReason=end_turn
Why this design: numbers come from a governed API, not from model memory -> no hallucinated figures.
```

**Analogy.** InvokeModel is talking to each chef in their own language. Converse is a waiter who speaks to all chefs for you. Tool use is the chef sending the waiter to the pantry ("bring me the 2025 numbers") before finishing the dish.

**Code / config: Converse with streaming + tool use + caching + guardrail + retries.**

```python
import json, boto3
from botocore.config import Config

brt = boto3.client("bedrock-runtime", region_name="us-east-1", config=Config(
    retries={"max_attempts": 6, "mode": "adaptive"},
    connect_timeout=5, read_timeout=300, max_pool_connections=50))

MODEL_ID = "us.anthropic.claude-sonnet-4-5-20250929-v1:0"   # cross-region profile; verify current ID

TOOLS = {"tools": [{"toolSpec": {
    "name": "get_company_fundamentals",
    "description": "Return a fundamentals value for a ticker from the internal data API.",
    "inputSchema": {"json": {"type": "object", "properties": {
        "ticker": {"type": "string"},
        "metric": {"type": "string", "enum": ["revenue", "eps", "ebitda", "net_debt"]},
        "period": {"type": "string"}}, "required": ["ticker", "metric"]}}}}],
    "toolChoice": {"auto": {}}}

SYSTEM = [{"text": "You are a financial research assistant. Use tools for every number. "
                   "Never estimate figures. Cite sources."},
          {"cachePoint": {"type": "default"}}]          # static prefix cached (if model supports it)

def stream_answer(question: str, run_tool):
    messages = [{"role": "user", "content": [{"text": question}]}]
    for _ in range(5):                                   # cap the agent loop
        resp = brt.converse_stream(
            modelId=MODEL_ID, system=SYSTEM, messages=messages, toolConfig=TOOLS,
            inferenceConfig={"maxTokens": 1000, "temperature": 0.0},
            guardrailConfig={"guardrailIdentifier": "gr-fin-prod", "guardrailVersion": "3",
                             "streamProcessingMode": "async"})
        content, tools, cur, text, stop = [], [], None, "", None
        for ev in resp["stream"]:
            if "contentBlockStart" in ev and "toolUse" in ev["contentBlockStart"]["start"]:
                s = ev["contentBlockStart"]["start"]["toolUse"]
                cur = {"toolUseId": s["toolUseId"], "name": s["name"], "input": ""}
            elif "contentBlockDelta" in ev:
                d = ev["contentBlockDelta"]["delta"]
                if "text" in d:
                    text += d["text"]; yield d["text"]          # SSE to client
                elif "toolUse" in d:
                    cur["input"] += d["toolUse"]["input"]       # JSON fragments
            elif "contentBlockStop" in ev:
                if cur:
                    cur["input"] = json.loads(cur["input"] or "{}")
                    tools.append(cur); content.append({"toolUse": cur}); cur = None
                elif text:
                    content.append({"text": text}); text = ""
            elif "messageStop" in ev:
                stop = ev["messageStop"]["stopReason"]
            elif "metadata" in ev:
                u = ev["metadata"]["usage"]                     # inputTokens, outputTokens, cache*
                print(json.dumps({"in": u["inputTokens"], "out": u["outputTokens"],
                                  "cache_read": u.get("cacheReadInputTokens", 0),
                                  "latency_ms": ev["metadata"]["metrics"]["latencyMs"]}))
        messages.append({"role": "assistant", "content": content})
        if stop != "tool_use":
            return
        results = []
        for t in tools:
            try:
                results.append({"toolResult": {"toolUseId": t["toolUseId"],
                                               "content": [{"json": run_tool(t["name"], t["input"])}]}})
            except Exception as ex:
                results.append({"toolResult": {"toolUseId": t["toolUseId"], "status": "error",
                                               "content": [{"text": str(ex)}]}})
        messages.append({"role": "user", "content": results})
```

Embeddings go through `InvokeModel`:

```python
r = brt.invoke_model(modelId="amazon.titan-embed-text-v2:0",
                     body=json.dumps({"inputText": text, "dimensions": 1024, "normalize": True}))
vector = json.loads(r["body"].read())["embedding"]
```

**Traps**: parsing tool JSON per delta instead of at `contentBlockStop`; not appending the assistant `toolUse` message before the `toolResult`; unbounded loops; default 60 s read timeout cutting long answers; assuming every model supports tool use or streaming tool use (check the Converse feature table).

---

### D3. Quotas, throttling, cross-region inference, service tiers, Provisioned Throughput

**Definition.** Bedrock on-demand inference is limited by per-account, per-region, per-model **quotas**: requests per minute (RPM) and tokens per minute (TPM). Calls over quota fail with `ThrottlingException` (HTTP 429). **Cross-region inference profiles**, **service tiers** and **Provisioned Throughput** are the three ways to get more or more predictable capacity.

**Drill-down.**

*1. How quota consumption works*
- At request start Bedrock **reserves** input tokens + `maxTokens` against TPM, then reconciles with actual output tokens at the end. An inflated `maxTokens` therefore reduces how many requests fit in parallel.
- For some newer models, **output tokens burn quota at a multiple** of input tokens **(verify the current burndown rate per model)**.
- Quotas are in **Service Quotas**. Many are adjustable through a request with usage justification.

*2. Errors you'll see*: `ThrottlingException` (429, over quota), `ServiceUnavailableException` (503, capacity), `ModelTimeoutException`, `ModelNotReadyException` (imported model scaling from zero), `ValidationException` (bad request, context too long), `AccessDeniedException` (IAM or model access not enabled).

*3. Cross-region inference*
- **System-defined inference profiles** with geographic prefixes (`us.`, `eu.`, `apac.`…) route within that geography. A **global** profile routes worldwide.
- Benefits: higher throughput, resilience to regional bursts, no code change beyond the ID. Pricing is the source region's (global profiles may be cheaper **(verify)**).
- Data residency: **geo profiles keep processing inside the geography**. Global doesn't. For regulated data, pick geo and confirm with compliance. You can restrict with SCPs.
- IAM: allow the profile ARN **and** model ARNs in all destination regions.
- **Application inference profiles**: profiles **you** create (wrapping a model or a system profile) with **tags** for cost allocation per app or tenant.

*4. Service tiers (per request, Nov 2025)*

| Tier | Price vs standard | Behavior | Use |
|---|---|---|---|
| **Priority** | Premium | Processed ahead of other tiers under load | User-facing chat at market open |
| **Standard** (default) | Base | Normal on-demand | Most traffic |
| **Flex** | Discount | May wait longer | Summaries, enrichment, evals that can tolerate latency |
| **Reserved** | Committed | Reserved capacity (contact AWS), overflow to standard | Predictable mission-critical volume |

On-demand quota is **shared** across priority/default/flex. Reserved is separate.

*5. Provisioned Throughput*: buy **model units** (each gives a defined throughput) for a model, with no commitment (hourly) or a 1- or 6-month term. Required to serve some customized (fine-tuned) models, and gives guaranteed capacity. Expensive if under-utilized.

*6. Capacity strategy ladder*: retries with jitter → cross-region profile → queue + concurrency limit → shrink prompts, `maxTokens` and caching → tier routing (priority vs flex vs batch) → quota increase → Reserved / Provisioned → multi-model fallback.

**Theoretical example: why `maxTokens` matters for throttling (assumptions).**
- Quota: 400,000 TPM for a model (**assumption**).
- Typical request: 3,000 input tokens, ~300 actual output tokens.
- With `maxTokens = 4,096`: reservation ≈ 3,000 + 4,096 = 7,096 tokens, so at most ~56 requests can be in flight per minute before throttling.
- With `maxTokens = 600`: reservation ≈ 3,600, so ~111 requests/min. **Twice the throughput with the same quota, and no quality change**, because answers were only 300 tokens.
- If output tokens count at a multiple (e.g. 5× **assumption**), output-heavy workloads hit TPM even faster, so trimming verbose outputs matters twice.

**Analogy.** On-demand quota is a highway with toll booths that let N cars per minute through. Booking a booth for a bus when you're driving a car (`maxTokens` too high) wastes capacity. Cross-region inference opens nearby highways. Priority tier is the express lane. Provisioned Throughput is renting your own private road.

**Code / config** (service tier, **verify exact parameter shape**):

```python
brt.converse(modelId=MODEL_ID, messages=msgs,
             inferenceConfig={"maxTokens": 600},
             serviceTier={"type": "flex"})          # "priority" | "default" | "flex" | "reserved"
```

**Traps**: retrying immediately without jitter (a thundering herd that makes throttling worse); using a single-region model ID in production; using a global profile for data with residency constraints; buying Provisioned Throughput for spiky traffic.

---

### D4. Bedrock batch inference

**Definition.** Bedrock batch inference runs large numbers of model requests **asynchronously**. You put records in a JSONL file in S3, start a model invocation job, and Bedrock writes the outputs to S3, typically at a substantial discount to on-demand pricing (around 50% for supported models **(verify)**).

**Drill-down.**
- **Input record**: `{"recordId": "doc-123", "modelInput": { native InvokeModel body }}`, one per line.
- **Job**: `CreateModelInvocationJob` with model ID, service role, input and output S3 URIs, optional KMS key and **VPC config** (so Bedrock reads and writes S3 through your VPC).
- **Lifecycle**: Submitted → Validating → Scheduled → InProgress → Completed / PartiallyCompleted / Failed. Output files have `.out` records + a `manifest.json.out` with success and error counts.
- **Quotas**: min/max records per job, max file size, concurrent jobs per account **(verify current values)**.
- **Completion**: EventBridge event on job state change, so you trigger the next step without polling.

| | On-demand | Flex tier | Batch |
|---|---|---|---|
| Latency | Seconds | Seconds to longer | Hours (completion window) |
| Price | Base | Discount | Discount |
| API | Sync/stream | Sync/stream | Async job over S3 |
| Use | Interactive | Tolerant online work | Backfills, offline summarization, evals |

**Theoretical example: nightly re-summarization (prices are illustrative assumptions).**
40,000 new filings sections per night × (2,000 input + 300 output tokens). Assume on-demand $1.00 / 1M input and $5.00 / 1M output (**illustrative**).
- Input: 40,000 × 2,000 = 80M tokens → $80. Output: 40,000 × 300 = 12M → $60. **On-demand ≈ $140/night.**
- Batch at ~50% → **≈ $70/night**, and no throttling of the daytime user traffic, since batch capacity is managed separately.
- Pipeline: 23:00 EventBridge Scheduler → Lambda builds JSONL → `CreateModelInvocationJob` → job-completed EventBridge event → Lambda parses outputs and writes summaries to DynamoDB/OpenSearch.

**Analogy.** On-demand is ordering à la carte. Batch is a catering order placed the day before: cheaper per plate, delivered later.

**Code / config.**

```python
boto3.client("bedrock").create_model_invocation_job(
    jobName="summarize-sections-2026-11-23",
    roleArn="arn:aws:iam::111122223333:role/BedrockBatchRole",
    modelId="anthropic.claude-haiku-4-5-20251001-v1:0",            # verify ID + batch support
    inputDataConfig={"s3InputDataConfig": {"s3Uri": "s3://fds-batch/in/sections.jsonl"}},
    outputDataConfig={"s3OutputDataConfig": {"s3Uri": "s3://fds-batch/out/",
                                             "s3EncryptionKeyId": "arn:aws:kms:...:key/..."}},
    vpcConfig={"subnetIds": ["subnet-a", "subnet-b"], "securityGroupIds": ["sg-batch"]})
```

**Traps**: expecting real-time results; under-minimum record counts; not handling partial failures (re-submit failed records); forgetting the service role needs S3 + KMS permissions.

---

### D5. Prompt caching and intelligent prompt routing

**Definition.** **Prompt caching** lets Bedrock reuse the already-processed prefix of a prompt (system instructions, long documents, tool definitions) across requests. Cached tokens are billed at a large discount and time-to-first-token drops. **Intelligent prompt routing** is a Bedrock feature where one router endpoint predicts, per request, which model in a family can answer well enough, and sends it to the cheaper one when possible.

**Drill-down: prompt caching.**
- **Cache point**: a `{"cachePoint": {"type": "default"}}` block placed in `system`, `messages` or `tools`. Everything **before** it is the cacheable prefix.
- **Cache write**: the first request processes the prefix and stores it (`cacheWriteInputTokens`, may be billed at a premium for some models **(verify)**).
- **Cache read**: later requests with an **identical prefix** within the TTL (about 5 min, refreshed on each hit; some models offer longer TTLs **(verify)**) read it (`cacheReadInputTokens`, deep discount).
- **Constraints**: minimum tokens per checkpoint (model-specific, about 1K–4K), max checkpoints per request (often 4), supported models only.
- **Design rule**: static first (system → tools → long doc), dynamic last (user question).

**Drill-down: intelligent prompt routing.**
- You call Converse/Invoke with a **prompt router ARN** as `modelId`.
- Default routers exist per family (e.g. Claude, Nova, Llama **(verify current list)**). Custom routers let you choose two models, a fallback, and a **response-quality difference threshold**.
- The router uses a model to predict each candidate's quality on this prompt, picks the cheapest within the threshold, and the response tells you which model was used.
- Limits: within one family, routing logic is opaque, and it's English-optimized **(verify)**.

| | Prompt caching | Prompt routing | Your own router | Semantic cache |
|---|---|---|---|---|
| Saves | Input token cost + TTFT on repeated prefixes | Cost on easy prompts | Cost, with full control | Whole model call for near-duplicate questions |
| Risk | None to quality | Quality on misrouted prompts | Build effort | Stale or wrong answer if similarity threshold is loose |

**Theoretical example: caching math for "chat with a 10-K" (assumptions).**
- 10-K excerpt + system + tools = 30,000 tokens. Each user question = 100 tokens. 20 questions in a session, a few minutes apart.
- Without caching: 20 × 30,100 ≈ 602,000 input tokens.
- With caching: 1 write of 30,000 + 19 reads of 30,000 at ~10% price (**assumption**) + 20 × 100 fresh. Effective cost ≈ 30,000 + 19 × 3,000 + 2,000 ≈ **89,000 token-equivalents**, about **85% less**, and later questions start answering faster.
- If the user idles longer than the TTL, the next call rewrites the cache. Still cheaper overall.

**Analogy.** Prompt caching is a teacher who has already read the textbook chapter and doesn't re-read it for every student's question. Prompt routing is a triage nurse sending simple cases to the GP and complex ones to the specialist.

**Traps**: putting a timestamp or user ID at the top of the system prompt, which breaks the prefix match every time; caching content below the minimum size (nothing happens); assuming routing works across families; skipping an evaluation of routed quality on regulated outputs.

---

### D6. Amazon Bedrock Guardrails

**Definition.** Bedrock Guardrails is a configurable safety layer that evaluates model inputs and outputs against policies you define (harmful content, denied topics, word lists, sensitive information, grounding and relevance, and automated reasoning rules) and blocks, masks or flags violations. It works on Bedrock models and, through the `ApplyGuardrail` API, on any text.

**Drill-down.**

| Policy | What it checks | Actions |
|---|---|---|
| **Content filters** | Hate, insults, sexual, violence, misconduct, **prompt attack** (jailbreak/injection), on text (and images for some) | Block, with strength None/Low/Medium/High per category, separately for input and output |
| **Denied topics** | Natural-language topic definitions, e.g. "personalized investment advice" | Block |
| **Word filters** | Custom words/phrases, profanity | Block |
| **Sensitive information filters** | Built-in PII types (name, email, SSN, account numbers…) + **custom regex** | **Block or mask** (`{EMAIL}`) |
| **Contextual grounding check** | **Grounding** score (is the answer supported by the source?) and **relevance** score (does it answer the query?) against thresholds | Block below threshold |
| **Automated Reasoning checks** | Validates statements against formal logic rules derived from policy documents | Flag as valid/invalid with explanation **(verify scope)** |

- **Versions**: draft vs immutable numbered versions. Production references a version.
- **Where applied**: `guardrailConfig` in Converse/Invoke, attached to Agents or KB RetrieveAndGenerate, or standalone `ApplyGuardrail` (e.g. guarding a self-hosted model or checking retrieved docs).
- **Streaming modes**: `sync` (buffer chunks, check, then release: safer, more latency) vs `async` (stream immediately, check in parallel: faster, a violating chunk may already be out).
- **Trace**: `trace: enabled` shows which policy fired. Useful for tuning and audit.
- **Costs**: billed per text unit per policy **(verify)**, plus added latency.

**Theoretical example: one response passing through a guardrail.**

```
User: "Summarize the risk factors in ACME's 10-K and email it to john.doe@acme.com"
Input check:
  prompt attack: none   denied topics: none   PII: email detected -> mask -> "...email it to {EMAIL}"
Model answer (with retrieved 10-K chunks as grounding source):
  "Key risks: supply-chain concentration, FX exposure... Revenue grew 40% in FY2025."
Output check:
  contextual grounding: "40%" not in source chunks -> grounding score 0.42 < threshold 0.75 -> BLOCK
  -> app returns fallback: "I couldn't verify that answer against the filing." and logs the trace
Why it matters: a hallucinated number in a research product is a compliance incident.
```

**Analogy.** Guardrails are airport security at both the entrance and the exit: bags are checked going in (prompts) and coming out (answers), and some items are confiscated (blocked) or wrapped (masked).

**Code / config.**

```python
boto3.client("bedrock-runtime").apply_guardrail(
    guardrailIdentifier="gr-fin-prod", guardrailVersion="3", source="OUTPUT",
    content=[{"text": {"text": retrieved_context, "qualifiers": ["grounding_source"]}},
             {"text": {"text": user_query, "qualifiers": ["query"]}},
             {"text": {"text": model_answer, "qualifiers": ["guard_content"]}}])
```

**Traps**: "Guardrails make RAG safe." They don't replace **entitlement checks at retrieval**. Other traps: grounding thresholds set without an eval set (too many false blocks); forgetting to pass the grounding source; `async` streaming mode in contexts where any leaked chunk is unacceptable.

---

### D7. Bedrock Knowledge Bases (managed RAG)

**Definition.** Amazon Bedrock Knowledge Bases is a fully managed retrieval-augmented generation (RAG) capability. It connects to your data sources, parses, chunks and embeds documents into a vector store, keeps them in sync, and serves retrieval (with metadata filtering, hybrid search and reranking) or retrieval plus generation with citations through an API.

**Drill-down.**

*1. Ingestion pipeline*
1. **Data source**: S3, Confluence, SharePoint, Salesforce, web crawler, or custom (push documents via API).
2. **Parsing**: default text parser, **foundation-model parser** (an LLM reads tables and figures), or **Bedrock Data Automation**.
3. **Chunking**: fixed-size (tokens + overlap), **hierarchical** (small child chunks for matching, larger parent chunks returned for context), **semantic** (split where meaning shifts), none (one chunk per file), or a **custom Lambda** transformation.
4. **Metadata**: from `<file>.metadata.json` sidecar files in S3 (e.g. ticker, doc_type, fiscal_period, entitlement_group).
5. **Embedding**: Titan v2, Cohere Embed, Nova embeddings **(verify)**.
6. **Vector store**: OpenSearch Serverless, OpenSearch Managed clusters, Aurora PostgreSQL (pgvector), Neptune Analytics (GraphRAG), **S3 Vectors**, Pinecone, Redis Enterprise, MongoDB Atlas **(verify current list)**.
7. **Sync jobs**: incremental, so only new, changed or deleted docs are reprocessed.

*2. Query side*
- **Retrieve**: returns chunks + scores + source location + metadata.
- **RetrieveAndGenerate**: retrieves, builds the prompt, calls the model, returns an answer with **citations**, and keeps session context.
- Options: `numberOfResults`, `overrideSearchType: HYBRID | SEMANTIC` (hybrid only on supported stores, not S3 Vectors), **metadata filters** (`equals`, `in`, `greaterThan`, `andAll`, `orAll`…), **reranking** (Cohere/Amazon rerank models), **query decomposition**, guardrail attachment.
- **Structured data retrieval**: natural language to SQL over Redshift / the Glue catalog.

*3. KB vs custom RAG*

| | Knowledge Bases | Custom (OpenSearch + own pipeline + LangGraph) |
|---|---|---|
| Time to production | Days | Weeks |
| Chunking control | Good options + custom Lambda | Total |
| Entitlement logic | Metadata filters | Anything (pre- and post-filtering, document-level security) |
| Hybrid tuning | Limited knobs | Full (BM25 weights, normalization, RRF) |
| Multi-index fusion, custom reranker | Limited | Yes |
| Ops | Managed sync | You run it |

**Theoretical example: one query through a KB.**

```
Q: "What did ACME say about gross-margin guidance on the Q3 2026 call?"
1. App adds filters from the user's entitlements: ticker=ACME, doc_type=transcript,
   fiscal_period=Q3-2026, entitlement_group IN [user's groups]
2. KB embeds the query (same embedding model as ingestion!)
3. Vector store: HYBRID search -> top 25 candidates (BM25 catches "gross margin", vector catches "GM outlook")
4. Reranker -> top 6 chunks
5. RetrieveAndGenerate: prompt = instructions + 6 chunks + question -> model
6. Answer + citations [chunk -> s3://.../acme-q3-2026-call.txt, page/offset]
7. Optional guardrail grounding check -> return
```

**Analogy.** A Knowledge Base is a librarian who reads every new book as it arrives, files index cards for each paragraph, and when you ask a question, pulls the most relevant cards (only from shelves you're allowed to see) and drafts an answer with footnotes.

**Code / config.**

```python
resp = boto3.client("bedrock-agent-runtime").retrieve(
    knowledgeBaseId="KB12345",
    retrievalQuery={"text": "gross margin guidance Q3 2026"},
    retrievalConfiguration={"vectorSearchConfiguration": {
        "numberOfResults": 8, "overrideSearchType": "HYBRID",
        "filter": {"andAll": [{"equals": {"key": "ticker", "value": "ACME"}},
                              {"in": {"key": "entitlement_group", "value": ["eq-research", "public"]}}]}}})
```

**Traps**: changing the embedding model without re-indexing; relying only on vector search for tickers and exact figures (use hybrid); forgetting metadata sidecar files, so there's nothing to filter on; letting the client pass the entitlement filter (it must come from the server-side identity); expecting S3 Vectors to support hybrid search.

---

### D8. Agents for Bedrock and Amazon Bedrock AgentCore

**Definition.** **Agents for Bedrock** is a managed, configuration-driven way to build agents: you give instructions, tools (action groups) and knowledge bases, and Bedrock runs the reasoning-and-acting loop. **Amazon Bedrock AgentCore** is a platform of modular services to deploy and operate agents built with **any framework and any model** (LangGraph, Strands, CrewAI, LlamaIndex, custom) with enterprise-grade runtime, tools, memory, identity, observability and policy. The core went GA in October 2025.

**Drill-down.**

*1. Agents for Bedrock parts*: instructions; **action groups** (tools defined by OpenAPI schema or function details, executed by Lambda or by **return of control** to your app); attached KBs; session attributes; memory (session summaries); code interpretation; **multi-agent collaboration** (supervisor + sub-agents); aliases and versions; traces.

*2. AgentCore services*

| Service | What it does | Problem it removes |
|---|---|---|
| **Runtime** | Serverless hosting for agent code, **session isolation** (dedicated microVM per session), long-running sessions (up to about 8 h **(verify)**), streaming, any framework | Building secure multi-tenant agent hosting |
| **Gateway** | Turns APIs, Lambda functions and OpenAPI/Smithy specs into **MCP** tools, with semantic tool search and auth | Writing MCP servers and tool plumbing |
| **Memory** | Short-term (events in a session) + long-term (extracted facts, preferences, summaries) with namespaces and metadata filtering | Building memory stores and extraction |
| **Identity** | Inbound auth (Cognito/OIDC/IAM) + outbound OAuth/API keys to third-party tools, token vault | Credential handling per user |
| **Code Interpreter** | Sandboxed code execution | Safe Python for calculations and charts |
| **Browser** | Managed headless browser | Web automation |
| **Observability** | OpenTelemetry traces/metrics in CloudWatch (agent steps, tool calls, tokens) | Agent debugging |
| **Policy** | Rules (Cedar-based) that allow or deny tool calls by agent, user and parameters, enforced at the Gateway (GA early 2026 per AWS **(verify)**) | "The agent must never call `transfer_funds` over $X" |
| **Evaluations** | Built-in and custom evaluators for agent quality **(verify status)** | Continuous agent QA |

*3. Comparison*

| | Agents for Bedrock | AgentCore | Self-hosted on ECS |
|---|---|---|---|
| Code | Low-code config | Your framework code | Your code |
| Model choice | Bedrock models | Any (Bedrock or external) | Any |
| Isolation per session | Managed | microVM per session | You build it |
| Tools | Lambda/OpenAPI | MCP via Gateway, any | You build |
| Lock-in | High | Medium (framework-agnostic) | Low |
| Best for | Simple task agents fast | Production LangGraph/Strands agents | Full control / multi-cloud |

**Theoretical example: an analyst agent on AgentCore.**

```
Analyst (SSO) ──► AgentCore Runtime session #s-91 (microVM, LangGraph graph)
   │ Identity: validates JWT, user=ana, groups=[eq-research]
   │ Memory: loads short-term events of s-91 + long-term "Ana covers semiconductors, prefers tables"
   ▼
LangGraph node "plan" (Claude via Converse) -> needs fundamentals + transcript search
   ▼
Gateway (MCP) tools: get_fundamentals (Lambda), search_transcripts (KB Retrieve), make_chart (Code Interpreter)
   │ Policy: allow get_fundamentals for group eq-research; deny export_raw_data
   ▼
Results -> "draft" node -> answer + chart + citations
Observability: one trace with spans per node, tool call, token counts -> CloudWatch
```

**Analogy.** Agents for Bedrock is a pre-built kit car: quick to assemble, limited customization. AgentCore is a professional garage with lifts, tools, security and inspection, where you bring the car you built yourself.

**Traps**: building heavy custom logic in Agents for Bedrock prompts when you need deterministic control (use LangGraph); exposing too many tools (accuracy drops, so use Gateway semantic search or fewer tools); no policy layer on destructive tools; no cap on agent iterations or cost.

---

### D9. Model evaluation, customization, and Custom Model Import

**Definition.** **Bedrock model evaluation** runs jobs that score models (or RAG knowledge bases) on your datasets using automatic metrics, LLM-as-a-judge, or human reviewers. **Model customization** adapts a base model through fine-tuning, continued pretraining, distillation or reinforcement fine-tuning. **Custom Model Import** lets you bring your own fine-tuned open-weight model into Bedrock and serve it serverlessly through the same APIs.

**Drill-down.**
- **Evaluation types**: automatic (accuracy, robustness, toxicity on built-in or custom datasets); **LLM-as-a-judge** (correctness, completeness, faithfulness, helpfulness, custom metrics); **human** (your team or AWS-managed workforce); **RAG evaluation** for Knowledge Bases or your own RAG outputs (context relevance and coverage, faithfulness, citation precision **(verify metric names)**).
- **Customization methods**

| Method | Data | Changes | Use |
|---|---|---|---|
| Fine-tuning (supervised) | Labelled prompt → completion pairs | Behavior, format, style | Consistent extraction format, tone |
| Continued pretraining | Unlabelled domain text | Domain knowledge/vocabulary | Heavy jargon domains |
| Distillation | Prompts (teacher generates answers) | Small model mimics big | Cut cost/latency at scale |
| Reinforcement fine-tuning | Prompts + reward/grader | Optimizes for a graded outcome | Tasks with checkable answers **(verify availability)** |

  Customized models often require **Provisioned Throughput** or on-demand custom deployment, depending on the model **(verify)**.
- **Custom Model Import**: upload Hugging Face-format weights (safetensors) for supported architectures (Llama, Mistral, Mixtral, Qwen and others **(verify list)**) from S3. Bedrock hosts it, you pay per active model copy per time window (**Custom Model Units**), it scales to zero (first call after idle may return `ModelNotReadyException`), and you use the same Converse/Invoke APIs, IAM and Guardrails.

**Theoretical example: decide whether to fine-tune.**
Task: extract 40 fields from credit agreements into JSON.
1. Baseline: Claude with schema + 3 examples → field-level F1 = A (**measure**).
2. Improve prompt + tool-based JSON schema → F1 = B.
3. If B meets the target, stop: no training cost or Provisioned Throughput.
4. If cost is the issue at 1M docs/year, **distil** to a smaller model and evaluate F1 against B. Keep it only if within tolerance.
5. If accuracy is the issue on domain jargon, fine-tune on about 1–5K labelled examples and compare on the same held-out set.
The rule: **evaluation set first, customization last.** Your LoRA continued-pretraining work on Llama 3 8B for legal text is the story to tell here.

**Analogy.** Evaluation is a driving test before handing over the car keys. Fine-tuning is sending the driver on a specialized course. Distillation is an experienced driver training a junior to handle routine routes cheaply.

**Traps**: fine-tuning to add **facts** (use RAG, because facts change); evaluating on the training set; forgetting the ongoing hosting cost of a custom model; LLM-as-judge without spot-checking the judge against humans.

---

### D10. Amazon SageMaker AI

**Definition.** Amazon SageMaker AI is AWS's fully managed machine-learning platform for building, training, tuning and hosting your **own** models. It provides managed training jobs, distributed training clusters (HyperPod), a model hub (JumpStart) and several hosting options, from real-time endpoints to batch transform. (The broader "Amazon SageMaker" brand now also includes **SageMaker Unified Studio**, one workspace across data and AI services.)

**Drill-down.**

*1. Training*
- **Training job**: you specify a container (built-in, framework, or your own), input data in S3, instance type/count, hyperparameters and output path. SageMaker provisions, runs, writes `model.tar.gz` to S3, and tears down.
- **Managed Spot training** with checkpoints (big savings, may be interrupted).
- **Distributed training**: data parallel / model parallel libraries, FSDP/DeepSpeed in your scripts.
- **HyperPod**: persistent, resilient GPU clusters (Slurm or EKS orchestrated) that detect and replace faulty nodes and resume from checkpoints. For weeks-long training and big fine-tunes.
- **JumpStart**: catalog of open models with one-click fine-tune and deploy.

*2. Hosting options compared*

| Option | How it works | GPU | Scale to zero | Payload / time **(verify)** | Use |
|---|---|---|---|---|---|
| **Real-time endpoint** | Always-on instances behind an HTTPS endpoint, autoscaling | Yes | No (min 1, except with inference components) | Small payloads, ~60 s default | Low-latency online LLM serving |
| **Serverless inference** | On-demand containers | **No** | Yes | Small, memory ≤ 6 GB | Light, spiky CPU models |
| **Asynchronous inference** | Internal queue; results written to S3; SNS notify | Yes | **Yes** | Up to ~1 GB, up to ~1 h | Long docs, big payloads, bursty batch-like jobs |
| **Batch transform** | Job over an S3 dataset | Yes | N/A | Large | Offline scoring |

- **Inference components**: pack several models on one endpoint with separate CPU/GPU/memory allocations and per-model scaling (including to zero).
- **LMI (Large Model Inference) containers**: DJL Serving with **vLLM**, TensorRT-LLM or Neuron backends. Continuous batching, tensor parallelism, quantization (AWQ/GPTQ/FP8), LoRA adapters, streaming, configured with env vars.
- **Autoscaling**: target tracking on `InvocationsPerInstance`, concurrency-based metrics, or custom (GPU utilization, queue backlog for async).

*3. Bedrock vs SageMaker AI*

| | Bedrock | SageMaker AI |
|---|---|---|
| Who runs the model | AWS (serverless) | You choose instances |
| Models | Catalog + imported | Anything |
| Pricing | Tokens | Instance-hours |
| Control over serving | Low | Full |
| Ops effort | Minimal | Medium |

**Theoretical example: a request to a real-time LLM endpoint.**

```
App ──InvokeEndpointWithResponseStream──► SageMaker endpoint "qwen25-7b"
  │  (private: sagemaker.runtime VPC endpoint)
  ▼
Load balancer inside SageMaker -> one of N ml.g5 instances
  ▼
LMI container (DJL Serving) -> vLLM engine
  - request joins the running batch at the next decode step (continuous batching)
  - KV cache pages allocated (PagedAttention)
  - tokens streamed back
  ▼
CloudWatch: Invocations, ModelLatency, OverheadLatency, GPUUtilization, GPUMemoryUtilization
Autoscaling: if concurrent requests per instance > target (from load tests) -> add instance
             (takes minutes: instance boot + container pull + weight load) -> keep min >= 2 in prod
```

**Analogy.** Bedrock is ordering from a restaurant. SageMaker AI is renting a professional kitchen by the hour: you choose the ovens and the recipes, and you pay while the lights are on.

**Code / config** (SageMaker Python SDK v2-style; **SDK v3 changed the interface, so verify**):

```python
from sagemaker import Model, image_uris
image = image_uris.retrieve(framework="djl-lmi", region="us-east-1", version="0.33.0")  # verify
model = Model(image_uri=image, role=role_arn, env={
    "HF_MODEL_ID": "Qwen/Qwen2.5-7B-Instruct",
    "OPTION_ROLLING_BATCH": "vllm",
    "TENSOR_PARALLEL_DEGREE": "max",
    "OPTION_MAX_MODEL_LEN": "8192",
    "OPTION_GPU_MEMORY_UTILIZATION": "0.9"})
model.deploy(instance_type="ml.g5.12xlarge", initial_instance_count=1,
             endpoint_name="qwen25-7b", container_startup_health_check_timeout=900)
```

**Traps**: scaling GPU endpoints on CPU utilization; health check timeout shorter than weight-load time; serverless inference for LLMs (no GPU); forgetting that a real-time endpoint bills 24/7; not pinning container versions.

---

### D11. Amazon Textract

**Definition.** Amazon Textract is a managed machine-learning service that extracts printed and handwritten text, **tables, forms (key-value pairs), layout elements and answers to natural-language queries** from scanned documents and PDFs, going beyond plain OCR.

**Drill-down.**
- **APIs**: `DetectDocumentText` (lines/words), `AnalyzeDocument` with feature types `TABLES`, `FORMS`, `QUERIES` ("What is the fiscal year end?"), `SIGNATURES`, `LAYOUT` (titles, headers, paragraphs, lists, reading order); specialized `AnalyzeExpense`, `AnalyzeID`, `AnalyzeLending`.
- **Sync vs async**: sync for single images/pages; **async** (`StartDocumentAnalysis` → SNS notification → `GetDocumentAnalysis`) for multi-page PDFs.
- **Output**: a graph of **Blocks** (PAGE, LINE, WORD, TABLE, CELL, KEY_VALUE_SET, LAYOUT_*) with geometry and confidence, linked by relationships. Use the `amazon-textract-textractor` library to convert to markdown/CSV.
- **Custom Queries adapters** to fine-tune query extraction on your documents.

| | Textract | Bedrock Data Automation | LLM vision directly (Claude/Nova) | Open-source (PyMuPDF, Unstructured, Docling) |
|---|---|---|---|---|
| Strength | Precise OCR, tables, geometry, confidence | Blueprint-based multimodal extraction | Flexible understanding | Free, digital PDFs |
| Weakness | Cost per page, needs post-processing | Newer, less control | Cost, possible hallucination | Weak on scans |

**Theoretical example: a 10-K income-statement table.**
Page 54 is an image. `AnalyzeDocument(TABLES, LAYOUT)` returns a TABLE block with 12 rows × 4 columns of CELL blocks (row/col index, text, confidence), plus a LAYOUT_TITLE "Consolidated Statements of Operations". The pipeline converts it to a markdown table with header row (`| Item | FY2026 | FY2025 | FY2024 |`), keeps the title and page number as metadata, and stores it as **one chunk**. Splitting a table across chunks destroys the row/column meaning the LLM needs. Cells under, say, 90% confidence are flagged for review.

**Analogy.** Plain OCR is someone typing out every word on a page. Textract is an accountant who also redraws the tables and fills in the form fields correctly.

**Traps**: using sync APIs for multi-page PDFs; sending digital (text-layer) PDFs to Textract when direct extraction is free; ignoring confidence scores; chunking tables row by row without headers.

---

### D12. Amazon Comprehend

**Definition.** Amazon Comprehend is a managed natural-language-processing service that finds entities, key phrases, sentiment, language and **personally identifiable information (PII)** in text, and supports custom classifiers and custom entity recognizers.

**Drill-down.**
- **Built-in APIs**: `DetectEntities`, `DetectKeyPhrases`, `DetectSentiment` / targeted sentiment, `DetectDominantLanguage`, `DetectSyntax`; **`DetectPiiEntities`** (types + offsets) and **`ContainsPiiEntities`** (labels only); async batch jobs with **PII redaction** to S3.
- **Custom**: custom classification (e.g. doc type) and custom entity recognition (e.g. internal product codes) trained on your labelled data, served via endpoints.
- Status: AWS has retired some less-used Comprehend features in recent years **(verify which)**. For many NLP tasks an LLM on Bedrock is now the default, but Comprehend PII stays useful: **cheap, deterministic, fast**.

| | Comprehend PII | Guardrails sensitive info filter | Macie |
|---|---|---|---|
| Where | Any text you send | Model input/output | S3 objects at rest |
| Purpose | Detect/redact before indexing or logging | Block/mask in the LLM path | Discover where PII lives |

**Theoretical example: redact before indexing.**
Broker note text contains "Contact analyst Jane Smith at +1-212-555-0100". `DetectPiiEntities` returns NAME (offsets 16–26) and PHONE (30–45) with scores. Above 0.9, replace with `[NAME]` / `[PHONE]` and store the mapping (if needed) in an encrypted table. The vector store never contains raw PII, so retrieval can't leak it.

**Analogy.** Comprehend is a highlighter-wielding editor who marks every name, place and phone number in a document, and can black them out.

**Traps**: assuming PII detection is perfect (it's probabilistic, so combine with regex for known formats like account numbers); redacting after embedding (the embedding already encoded it); using Comprehend sentiment for nuanced financial tone where a finance-tuned model or LLM does better.

---

### D13. Amazon Q (brief)

**Definition.** Amazon Q is AWS's family of generative-AI assistants: **Amazon Q Developer** for software development (code generation, reviews, security scans, upgrades, AWS console help) and **Amazon Q Business** for enterprise question-answering over company data through connectors, with permission-aware answers. AWS has been folding Q Business capabilities into **Amazon Quick Suite** **(verify current naming and packaging)**.

**Drill-down**: Q Business provides 40+ connectors, respects source ACLs, has admin controls, plugins and simple apps. Q Developer works in IDEs and the CLI. **Build vs buy**: Q/Quick Suite for internal productivity over existing tools. Custom Bedrock apps when the assistant **is the product** (FactSet's client-facing analytics), needs domain-specific retrieval, entitlement logic, citations and UX control.

**Example**: internal employees asking "what's our travel policy?" → Q Business over SharePoint. Clients asking "compare ACME's margin trajectory to peers" → a custom Bedrock + RAG + tools product.

**Analogy**: Q is an off-the-shelf office assistant. A Bedrock app is a specialist you train and brand yourself.

**Traps**: proposing Q Business for a client-facing product; assuming its answers bypass source permissions (they don't, if configured correctly).

---

### D — Q&A

#### Basic

**Q49. What is Amazon Bedrock?**
"A fully managed service that gives one API to foundation models from Amazon and leading AI companies: Claude, Nova, Llama, Mistral, Cohere and others. It runs inside AWS with IAM, PrivateLink, KMS and CloudTrail. On top it adds Knowledge Bases for RAG, Guardrails, Agents and AgentCore, batch inference, evaluation and customization. There are no servers to manage, and you pay per token or for provisioned capacity."

**Q50. Does Bedrock use our data to train models?**
"No. Prompts and outputs aren't used to train Bedrock's base models and aren't shared with the model providers. The providers have no access to the deployment accounts. Data is encrypted in transit and at rest, traffic can stay on PrivateLink, and invocation logging is off by default. If we enable it for audit, the logs go to our own bucket under our KMS key."

**Q51. What's the difference between InvokeModel and Converse?**
"InvokeModel takes each provider's native request format, so switching models means rewriting the body. Converse is one unified schema for messages, system prompts, tools, guardrails and inference settings, and returns standard usage and latency, so switching models is just changing the ID. I use Converse for chat and agents, and InvokeModel for embeddings, image models, or provider-specific features."

**Q52. What is a Bedrock Knowledge Base?**
"Managed RAG. It connects to sources like S3 or SharePoint, parses, chunks and embeds documents into a vector store I choose, keeps them in sync, and serves Retrieve, which returns chunks with metadata filters, hybrid search and reranking, or RetrieveAndGenerate, which returns an answer with citations."

**Q53. What are Bedrock Guardrails?**
"A configurable safety layer on inputs and outputs: content filters including prompt-attack detection, denied topics, word filters, PII detection with block or mask, a contextual grounding check for hallucinations against the source, and Automated Reasoning checks. They attach to Converse calls, Agents or KBs, or run standalone through ApplyGuardrail on any text."

**Q54. What is SageMaker AI and how is it different from Bedrock?**
"SageMaker AI is the platform for training and hosting my own models on instances I choose: training jobs, HyperPod clusters, JumpStart, and endpoints that are real-time, serverless, async, or batch. Bedrock is serverless access to managed models priced per token. Bedrock when a managed model fits. SageMaker when I need a custom model or full control of serving."

**Q55. What is Textract?**
"A managed document-extraction service. Beyond OCR, it returns tables with cell structure, form key-value pairs, layout elements like titles and paragraphs, and answers to natural-language queries, with confidence scores and coordinates. Multi-page PDFs use the async API with SNS notifications."

#### Intermediate

**Q56. How does tool use work with the Converse API?**
"I pass a `toolConfig` with tool specs: name, description and a JSON schema. If the model wants a tool, it stops with `stopReason: tool_use` and returns `toolUse` blocks with IDs and arguments. I append that assistant message unchanged, run the tools, and send a user message with `toolResult` blocks referencing the IDs, then call again until `end_turn`. In streaming, the arguments arrive as JSON string fragments that I join and parse at content-block stop. I cap iterations, validate arguments, and return errors as tool results so the model can recover."

**Q57. What is a cross-region inference profile, and what's the compliance catch?**
"An inference ID like `us.` or `eu.` that lets Bedrock route my request to any region in that geography with capacity, or a global profile that routes worldwide. I get more throughput and resilience with no code change. The catch: IAM must allow the profile and the model ARNs in destination regions, and for data-residency rules I'd use a geographic profile, not global, and confirm with compliance. SCPs can enforce that."

**Q58. Explain prompt caching. When does it not help?**
"I put a cache point after the static part of the prompt: system instructions, tool definitions, a long document. The first call writes the cache. Calls within the TTL with an identical prefix read it at a fraction of the input price and with faster time-to-first-token. It doesn't help when the prefix changes every call, for example a timestamp at the top, when the prefix is below the model's minimum cacheable size, or when calls are spaced further apart than the TTL."

**Q59. Compare on-demand, Priority, Flex, batch and Provisioned Throughput.**
"Standard on-demand is pay-per-token with shared quotas. Priority costs more but gets processed first under load, for user-facing latency-critical calls. Flex is cheaper for traffic that tolerates delay. Batch runs async JSONL jobs from S3 at a big discount, for offline work. Provisioned Throughput or the Reserved tier is dedicated capacity on a commitment: guaranteed throughput, and needed for some custom models, but only economical at high, steady utilization."

**Q60. How do you configure boto3 retries for Bedrock, and what's the difference between standard and adaptive?**
"In `botocore.config.Config`: `retries={'max_attempts': N, 'mode': 'adaptive'}`. Standard does exponential backoff with jitter on throttles and transient 5xx errors. Adaptive adds a client-side token bucket that slows the whole client down after throttling, so a hot client stops hammering. I also raise `read_timeout` from its 60-second default, set a short `connect_timeout`, and size `max_pool_connections` to my concurrency."

**Q61. What is intelligent prompt routing?**
"You call Bedrock with a prompt router ARN instead of a model ID. For each request, it predicts which model in a family, for example a small and a large one, will give acceptable quality, and routes to the cheaper one when the predicted quality difference is within the threshold. It saves cost on mixed traffic. Limits: within one model family, opaque decisions, so I'd evaluate routed quality on our own dataset first."

**Q62. When do you use batch inference?**
"For large offline workloads where latency doesn't matter: nightly summarization, metadata extraction over an archive, embedding backfills, evaluation runs. It's discounted and doesn't consume the on-demand quota that user traffic needs. I write JSONL records to S3, start a model invocation job with a service role and VPC config, and an EventBridge job-state event triggers post-processing."

**Q63. Hierarchical vs semantic vs fixed chunking in Knowledge Bases?**
"Fixed-size splits by token count with overlap: simple and predictable. Semantic splits where the meaning shifts, using embeddings, so chunks are topically coherent. Hierarchical stores small child chunks for precise matching but returns the larger parent chunk to the model for context. For financial filings I like hierarchical or a custom Lambda chunker that respects sections and keeps tables whole."

**Q64. Textract vs sending the PDF straight to a vision LLM?**
"Textract gives deterministic OCR with table cell structure, coordinates and confidence scores, which is ideal for numbers that must be exact and auditable. A vision LLM understands layout flexibly but can misread or hallucinate digits and costs more per page at scale. My default is direct text extraction for digital PDFs, Textract for scanned pages and tables, and an LLM for interpreting or summarizing the extracted structure."

#### Advanced

**Q65. Knowledge Bases vs a custom RAG stack — how do you decide?**
"KB when speed matters and requirements are standard: common sources, standard or hierarchical chunking, metadata filters, citations. Custom when I need financial-table chunking, entitlement logic beyond metadata filters, tuned hybrid search, custom rerankers, multi-index fusion, or strict latency control. A middle path is KB for ingestion and Retrieve, with my own LangGraph orchestration and prompts on top."

**Q66. How would you host a LangGraph agent on AWS?**
"Either AgentCore Runtime or ECS Fargate. AgentCore gives session-isolated serverless hosting with long sessions, Memory for short- and long-term state, Gateway exposing internal APIs as MCP tools, Identity for OAuth to downstream systems, Policy to restrict tool calls, and OpenTelemetry tracing in CloudWatch. Fargate with FastAPI gives full control and portability: checkpoints in Postgres or DynamoDB, my own auth and tracing. AgentCore saves me building isolation, auth and policy."

**Q67. Agents for Bedrock vs AgentCore?**
"Agents for Bedrock is configuration-driven: instructions, action groups backed by Lambda or OpenAPI, attached KBs, and Bedrock runs the loop. It's fast for simple task agents but gives limited control over the reasoning flow. AgentCore is infrastructure for agents I write in any framework with any model. It's what I'd use for a production LangGraph agent where I need deterministic graph control plus enterprise runtime, memory, identity and policy."

**Q68. How do you evaluate a model change on Bedrock before switching?**
"A golden dataset from real questions, a few hundred financial Q&As with reference answers and sources. Run Bedrock evaluation jobs with LLM-as-a-judge for correctness, faithfulness and completeness, and KB/RAG evaluation for retrieval quality. Add my own checks: numeric accuracy against source tables, citation validity, format compliance, latency and cost per answer. Switch only if quality holds. The same set then becomes a CI regression gate."

**Q69. Custom Model Import vs a SageMaker endpoint for a fine-tuned Qwen or Llama?**
"Custom Model Import if the architecture is supported. I upload the weights from S3, and Bedrock serves it serverlessly with Converse, IAM and Guardrails, billed per active model copy, scaling to zero. The trade-off is cold starts and less tuning. A SageMaker LMI/vLLM endpoint when I need specific quantization, LoRA hot-swapping, an unsupported architecture, or exact latency control. Then I manage scaling and pay for instance-hours."

**Q70. When would you fine-tune, and when not?**
"Not first. For a financial assistant, most gains come from retrieval quality, prompt structure and tools for numbers. Fine-tuning fits when I need a consistent output format at scale, domain jargon the base model mishandles, or to distil a big model into a cheaper one for high-volume extraction. Never to inject facts, because facts change and belong in RAG. I'd compare against prompt-only on the same eval set and include hosting cost. I did LoRA continued pretraining of Llama 3 8B on legal text, so I know data preparation is most of the work."

**Q71. How do you autoscale a SageMaker LLM endpoint?**
"Not on CPU. I scale on concurrent requests or invocations per instance, or custom metrics like GPU utilization or queue backlog for async. I set the target from load tests at the concurrency where p95 still meets the SLO. Because a new GPU instance plus weight loading takes minutes, I keep at least two instances in prod and scale out early with a conservative target. Scale to zero only for async or dev. For my Qwen 2.5 7B deployment: `[your example — metric, min/max instances]`."

#### Scenario

**Q72. "Bedrock is throttling us at market open." What do you do?**
"First confirm in CloudWatch: `InvocationThrottles` by model, and whether it's RPM or TPM. Check that retries are adaptive with jitter, so we're not amplifying it. Quick wins: move to a cross-region inference profile, and cut `maxTokens` to realistic values, since it's reserved against quota. Then shape traffic: a queue and concurrency limit, user chat on the Priority tier, summaries and backfills on Flex or batch. Add prompt caching to cut input tokens. Request a quota increase with our numbers. For predictable heavy peaks, the Reserved tier or Provisioned Throughput. And a fallback model so we degrade gracefully instead of failing."

**Q73. "Answers sometimes contain numbers that aren't in the source." Stop it.**
"Layered. Retrieval: make sure the right table chunk is found, with tables kept whole and metadata filters on ticker and period. Generation: instruct the model to use only numbers from context, and better, fetch figures through a fundamentals tool. Guardrails contextual grounding with a threshold tuned on an eval set. Then a deterministic post-check: extract every number from the answer and verify it appears in the retrieved context or tool output, otherwise regenerate or flag. Log failures into the eval set."

**Q74. "Our model is being deprecated next quarter." Plan the migration.**
"Bedrock publishes lifecycle dates, so we plan ahead. Because we use Converse and keep the model ID in Parameter Store or AppConfig, the code change is configuration. The real work is evaluation: run the golden set on candidates, compare quality, format compliance, latency and cost, and re-tune prompts if needed. Then canary 5–10% of traffic through AppConfig, watch quality metrics and feedback, then cut over, with rollback by flipping the config."

---

## E. Vector and search on AWS

### E1. Vector search theory (what every store implements)

**Definition.** Vector search finds the items whose **embeddings** (dense numeric vectors that capture meaning) are closest to a query embedding under a similarity metric. At scale it uses **approximate nearest neighbour (ANN)** indexes that trade a small amount of recall for orders-of-magnitude faster queries.

**Drill-down.**

*1. Similarity metrics*
- **Cosine similarity**: angle between vectors, ignoring length. The default for text embeddings.
- **Dot product (inner product)**: equals cosine when vectors are **normalized**. Fastest.
- **Euclidean (L2) distance**: straight-line distance.
Rule: use the metric the embedding model was trained for. If vectors are normalized, cosine and dot product give the same ranking.

*2. Exact vs approximate*
- **Exact (flat / brute force)**: compare the query to every vector. 100% recall, O(N). Fine up to around 100K vectors or with heavy pre-filtering.
- **ANN**: build an index structure to look at a tiny fraction of vectors.

*3. ANN index families*
- **HNSW (Hierarchical Navigable Small World)**: a multi-layer graph. Top layers have few long-range links, lower layers many short links. Search enters at the top, greedily moves to closer neighbours, drops a layer, repeats.
  - `M`: links per node (more = better recall, more memory).
  - `ef_construction`: candidate list size while building (more = better graph, slower build).
  - `ef_search`: candidate list size while querying (more = better recall, slower query).
  - Pros: high recall, low latency, incremental inserts. Cons: **memory-hungry** (vectors + graph in RAM), slow to build for billions.
- **IVF (Inverted File)**: k-means clusters the vectors into `nlist` centroids at training time. A query compares to centroids, then searches only the `nprobe` closest clusters.
  - Pros: less memory, fast build at scale. Cons: needs **training** on representative data, recall depends on `nprobe`, drifts if the data distribution changes.
- **Compression / quantization**: fp16 (half memory), int8 / byte (quarter), **binary** (1 bit per dimension, 32× smaller), **product quantization (PQ)** (split the vector into sub-vectors, encode each with a codebook). Usually paired with **re-scoring** on full-precision vectors for the top candidates.
- **Disk-based / tiered** indexes keep compressed vectors in memory and full vectors on disk to cut cost.

*4. Filtering*
- **Post-filtering**: ANN top-k, then drop items failing the filter. Risk: **too few results** if the filter is selective.
- **Pre-filtering**: filter first, then search the subset (exact or filtered ANN). Accurate, can be slower.
- **Efficient / in-graph filtering**: the engine applies the filter during the graph traversal (e.g. Lucene/Faiss efficient filtering in OpenSearch, pgvector 0.8 iterative scans).
For entitlements, the filter **must** be guaranteed, never "best effort".

*5. Hybrid search*: combine **lexical** BM25 (exact terms: tickers, CUSIPs, "EBITDA", names) with **semantic** vector scores. Fusion methods: **score normalization + weighted sum** (min-max or L2 normalize each list, then `0.3 × BM25 + 0.7 × vector`), or **Reciprocal Rank Fusion (RRF)** (`score = Σ 1/(k + rank)`, robust because it ignores raw score scales).

*6. Memory sizing formula*: raw vectors = N × dims × bytes. HNSW adds roughly N × M × 2 × 4 bytes for links (approximate).

**Theoretical example: sizing 50M chunks.**
- 50,000,000 chunks × 1,024 dims × 4 bytes (fp32) = **≈ 205 GB** of raw vectors.
- HNSW graph with M=16: about 50M × 16 × 2 × 4 B ≈ **6.4 GB** extra.
- In-memory HNSW therefore needs about 210 GB of RAM plus replicas, which is a big OpenSearch cluster.
- With **int8 quantization**: about 51 GB. With **binary + re-score**: about 6.4 GB for codes in memory, full vectors on disk.
- With **S3 Vectors**: store all 205 GB at object-storage prices and accept higher query latency (sub-second rather than ~10 ms).
Choice depends on QPS and latency SLO: a high-QPS interactive analyst search points to OpenSearch with quantization. A huge archive queried rarely points to S3 Vectors, or tiering between the two.

**Hybrid fusion worked example (RRF, k=60).**

| Doc | BM25 rank | Vector rank | RRF score |
|---|---|---|---|
| A ("ACME Q3 gross margin 41.2%") | 1 | 4 | 1/61 + 1/64 = 0.0320 |
| B ("profitability outlook improving") | 9 | 1 | 1/69 + 1/61 = 0.0309 |
| C (unrelated "ACME" press release) | 2 | 30 | 1/62 + 1/90 = 0.0272 |

A wins because it's strong on **both** signals. Pure vector search would have ranked B first and might miss the exact figure.

**Analogy.** HNSW is a city's road network: highways to get near the right neighbourhood fast, then local streets to the exact house. IVF is a library sorted into sections: you go to the 3 most relevant sections and browse only those. Hybrid search is asking both the librarian who knows exact titles (BM25) and the one who knows what books are *about* (vectors).

**Traps**: comparing embeddings from **different models** (meaningless); not normalizing when using dot product; post-filtering entitlements (results go missing, or worse, unfiltered results leak if coded wrong); tuning `ef_search` without measuring recall against exact search; forgetting re-indexing cost when changing embedding model or dimension.

---

### E2. Amazon OpenSearch Service and OpenSearch Serverless

**Definition.** Amazon OpenSearch Service is a managed service for OpenSearch, the open-source search and analytics engine that supports full-text (BM25) search, **k-NN vector search** and **hybrid search** in one index. **OpenSearch Serverless** is its serverless option, where you create **collections** (including a **vector search** collection type) that scale automatically and are billed in OpenSearch Compute Units (OCUs).

**Drill-down.**

*1. Managed clusters vs Serverless*

| | Managed domains (clusters) | Serverless (vector search collection) |
|---|---|---|
| Capacity | You choose data nodes, instance types, shards, replicas | Auto-scales OCUs for indexing and search separately |
| Cost model | Instance-hours + storage | OCU-hours + S3-backed storage; **minimum OCU floor even when idle (verify current minimum)** |
| Control | Full: plugins, engines, shard tuning, UltraWarm/cold tiers | Less: fewer settings and APIs |
| Ops | Upgrades, sizing, shard management | Minimal |
| Fit | Large steady workloads, cost-optimized at scale | Spiky or new workloads, Bedrock KB quick-create |

*2. k-NN engines and methods*
- **Faiss**: HNSW and **IVF**, supports **quantization** (fp16, byte, PQ, binary) and efficient filtering. The usual choice at scale.
- **Lucene**: HNSW with strong **efficient filtering**, good for smaller indexes with heavy filters.
- **NMSLIB**: legacy, **deprecated**, avoid for new indexes.
- Space types: `cosinesimil`, `l2`, `innerproduct`.
- **Disk-based vector search** (`mode: on_disk` with compression levels) and binary quantization cut memory dramatically with re-scoring **(verify parameters)**.

*3. Hybrid search*: a `hybrid` query combines a `match` (BM25) and a `knn` clause. A **search pipeline** with a **normalization processor** (min-max or L2) and a combination technique (arithmetic or geometric mean with weights), or **RRF**, merges the scores.

*4. Security*: VPC access or a private Serverless endpoint, IAM / fine-grained access control, **document-level and field-level security** (managed domains), encryption at rest with KMS, and Serverless data access policies per collection/index.

*5. When to use / not*: use for interactive RAG needing hybrid search, filters and low latency at moderate-to-large scale. Avoid for tiny datasets (pgvector in your existing DB is simpler) or for multi-billion-vector cold archives (S3 Vectors is cheaper).

**Theoretical example: index design for research chunks.**
Index `research-chunks-v3`, one document per chunk: `chunk_id` (= `docId#version#idx`), `text` (BM25 field with an English analyzer + a keyword subfield for tickers), `embedding` (knn_vector, 1,024 dims, Faiss HNSW, `innerproduct` on normalized vectors, M=16, ef_construction=256), and metadata `ticker`, `doc_type`, `published_at`, `entitlement_group`, `tenant_id`. Query: hybrid (BM25 on text + kNN), filter on `entitlement_group` and `published_at ≥ 2025-01-01`, normalization pipeline with weights 0.3/0.7, top 50, then a reranker picks the final 8. Index alias `research-chunks` → v3, so a re-embedding project builds v4 alongside and swaps the alias with zero downtime.

**Analogy.** OpenSearch is a library with both a card catalogue (keywords) and a librarian who understands topics (vectors), working at the same desk.

**Code / config.**

```json
PUT research-chunks-v3
{
  "settings": { "index": { "knn": true } },
  "mappings": { "properties": {
    "text":       { "type": "text", "analyzer": "english" },
    "ticker":     { "type": "keyword" },
    "entitlement_group": { "type": "keyword" },
    "published_at": { "type": "date" },
    "embedding":  { "type": "knn_vector", "dimension": 1024,
                    "method": { "name": "hnsw", "engine": "faiss", "space_type": "innerproduct",
                                "parameters": { "m": 16, "ef_construction": 256 } } }
  } }
}
```

**Traps**: Serverless's idle OCU floor surprising a small team's bill; too many small shards on managed clusters; using NMSLIB; filtering via post-filter scripts instead of efficient filters; forgetting index aliases (re-index means downtime).

---

### E3. pgvector on Amazon Aurora PostgreSQL / RDS for PostgreSQL

**Definition.** pgvector is an open-source PostgreSQL extension that adds a `vector` data type, distance operators and ANN indexes (HNSW and IVFFlat). It's available on Amazon Aurora PostgreSQL and RDS for PostgreSQL, so embeddings can live next to relational data and be queried with SQL.

**Drill-down.**
- **Types**: `vector(n)`, `halfvec` (fp16), `bit` (binary), `sparsevec`.
- **Operators**: `<->` L2, `<=>` cosine distance, `<#>` negative inner product.
- **Indexes**: **HNSW** (`m`, `ef_construction`; query-time `hnsw.ef_search`) and **IVFFlat** (`lists`; query-time `ivfflat.probes`; build after data is loaded).
- **Filtering**: SQL `WHERE` + vector `ORDER BY ... LIMIT`. pgvector 0.8 added **iterative index scans**, so filtered queries keep scanning until enough rows match **(verify Aurora version support)**. Partial indexes or partitioning per tenant also work.
- **Hybrid**: combine with Postgres full-text search (`tsvector`, `ts_rank`) and fuse with RRF in SQL.
- **Aurora features**: Aurora Serverless v2 (scales ACUs, can scale to 0 **(verify)**), Optimized Reads (NVMe cache helps large indexes), read replicas for query scale-out, **Row-Level Security** for tenant isolation, and Bedrock Knowledge Base support.

| | pgvector (Aurora) | OpenSearch |
|---|---|---|
| Strength | Joins with relational data, transactions, RLS, one DB to run | Hybrid search, BM25 quality, scale-out vector search |
| Scale sweet spot | Up to tens of millions of vectors | Tens of millions to billions |
| Lexical search | Basic (Postgres FTS) | Excellent |
| Ops | Familiar DB ops | Separate cluster |

**Theoretical example**: an app already stores documents, tenants and entitlements in Aurora. One SQL query does `WHERE tenant_id = $1 AND doc_type = 'transcript' AND published_at > now() - interval '2 years' ORDER BY embedding <=> $2 LIMIT 20`, with RLS enforcing `tenant_id = current_setting('app.tenant')`. There's no second datastore to sync, and entitlement rules are enforced by the database itself. At 3M chunks this is simpler and cheaper than OpenSearch. At 300M with heavy hybrid needs, move retrieval to OpenSearch.

**Analogy.** pgvector is adding a "similar items" shelf inside the store you already run, instead of opening a second store across town.

**Code / config.**

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE chunks (id text PRIMARY KEY, tenant_id text, ticker text, body text,
                     published_at date, embedding vector(1024));
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 200);
SET hnsw.ef_search = 100;
SELECT id, body FROM chunks
WHERE tenant_id = 'acme' AND ticker = 'ACME'
ORDER BY embedding <=> $1 LIMIT 10;
```

**Traps**: building IVFFlat before loading data (bad centroids); HNSW index larger than RAM (slow); selective filters returning fewer than LIMIT rows (use iterative scans or partial indexes); vacuum and index-build time on big tables.

---

### E4. Amazon S3 Vectors

**Definition.** Amazon S3 Vectors is S3 storage with native vector support. You create **vector buckets** containing **vector indexes**, write vectors with metadata, and run similarity queries through an API, at much lower cost than in-memory vector databases. It became generally available in December 2025 with up to 2 billion vectors per index.

**Drill-down.**
- **Vector bucket** → up to 10,000 **vector indexes** (each with a fixed dimension and distance metric: cosine or Euclidean).
- APIs: `PutVectors`, `GetVectors`, `DeleteVectors`, `ListVectors`, **`QueryVectors`** (top-k with **metadata filters**).
- **Metadata**: filterable vs non-filterable keys, size limits per vector (e.g. about 40 KB total, 2 KB filterable **(verify)**).
- **Performance**: sub-second queries, faster for frequently queried indexes **(verify latency figures)**. Write throughput limits per index **(verify)**.
- **Integrations**: Bedrock Knowledge Bases vector store (quick-create), and OpenSearch integration (export or tier hot data into OpenSearch for low latency) **(verify)**.
- **Limits**: **no hybrid / BM25**, fewer query features, higher latency than in-memory stores.

| | S3 Vectors | OpenSearch | pgvector |
|---|---|---|---|
| Cost at billions | Lowest | Highest | Mid (one big DB) |
| Latency | ~100s of ms | ~10s of ms | ~10s of ms |
| Hybrid | No | Yes | Partial |
| Ops | None | Medium | DB ops |
| Fit | Huge, infrequently queried corpora, archives, agent memory | Hot interactive search | Moderate scale with relational data |

**Theoretical example: tiered retrieval.** 20 years of filings, about 1.5B chunks. Put everything in S3 Vectors (cheap). Load the last 3 years (about 200M chunks, the most-queried) into OpenSearch with hybrid search. The query router searches OpenSearch first and falls back to (or also queries) S3 Vectors when the user asks for historical periods. You pay in-memory prices only for the hot slice.

**Analogy.** S3 Vectors is a vast, cheap warehouse with a decent catalogue. OpenSearch is the high-street showroom with expert staff, for the things people ask for every day.

**Traps**: expecting hybrid or keyword search; latency-sensitive autocomplete on S3 Vectors; overstuffing metadata beyond the limits.

---

### E5. MemoryDB and ElastiCache vector search

**Definition.** **Amazon MemoryDB** is a durable, Redis/Valkey-compatible in-memory database whose vector search gives single-digit-millisecond queries with high recall. **ElastiCache** (Valkey/Redis OSS) is a managed in-memory cache, and ElastiCache for Valkey also supports vector search **(verify GA)**. Both suit semantic caching and real-time similarity at moderate scale.

**Drill-down**: indexes via `FT.CREATE` with `VECTOR` fields (HNSW or FLAT), `FT.SEARCH` with KNN and tag/numeric filters. Everything is in memory, so it's the fastest but the most expensive per GB. MemoryDB adds a multi-AZ transaction log for durability. ElastiCache is a cache (data may be evicted).

**When**: semantic cache for LLM answers, real-time recommendations, session memory for agents. **Not** for the primary store of 100M+ document chunks (RAM cost).

**Theoretical example**: semantic cache. Question → embed → `FT.SEARCH` KNN 1 with filter `tenant=acme` → similarity 0.97 ≥ threshold 0.95 → return the cached answer (2 ms) instead of RAG + LLM (3 s). TTL 24 h, and invalidate when the underlying documents update. Details in F9.

**Analogy**: a sticky-note board right next to your desk. Instant, but only room for so many notes.

**Traps**: thresholds too loose ("ACME Q3 revenue" vs "ACME Q2 revenue" are very similar vectors but different answers, so include ticker and period in the cache key or filter); no tenant scoping in the cache, which leaks answers across clients.

---

### E6. Amazon DocumentDB vector search

**Definition.** Amazon DocumentDB (with MongoDB compatibility) is a managed JSON document database. Its vector search lets you store embeddings in documents and run HNSW or IVFFlat similarity queries alongside normal document queries.

**Drill-down**: create a vector index on a field (`vectorOptions`: type, dimensions, similarity), query with `$search` + `vectorSearch`. Good when the app is already on DocumentDB/MongoDB APIs. Fewer search features than OpenSearch (no BM25 hybrid of the same quality).

**Example**: a CRM-like app storing client meeting notes as JSON documents adds "find similar notes" without a new datastore.

**Analogy**: adding a "related documents" button to the filing system you already use.

**Traps**: choosing DocumentDB just for vectors (pick OpenSearch or pgvector instead); assuming full MongoDB Atlas Vector Search feature parity.

---

### E7. Amazon Kendra

**Definition.** Amazon Kendra is a managed **enterprise search** service that indexes content from many repositories through built-in connectors, respects source access controls, and returns relevant passages and documents using ML-based semantic ranking. Its GenAI index can serve as a retriever for RAG and Bedrock Knowledge Bases **(verify)**.

**Drill-down**: indexes (Developer / Enterprise / GenAI editions), 40+ connectors (SharePoint, Confluence, S3, Salesforce, ServiceNow…), **ACL-aware** results (user context filtering), the **Retrieve API** (passages of up to ~200 tokens for RAG) vs the Query API, FAQs, relevance tuning, incremental sync.

| | Kendra | OpenSearch | Knowledge Bases |
|---|---|---|---|
| Setup | Connectors, minimal ML work | You design the index | Managed RAG pipeline |
| Permission-aware out of the box | **Yes** | Build it | Metadata filters |
| Cost | High fixed index cost | Instance/OCU | Store + embedding |
| Fit | Intranet search over many SaaS sources | Custom search products | RAG apps |

**Example**: employees searching policy documents across SharePoint and Confluence with their own permissions. Kendra is fast to stand up. For FactSet's client-facing product search, a custom OpenSearch design gives more control.

**Analogy**: a corporate search engine that already knows who's allowed to open which folder.

**Traps**: its high baseline cost for small corpora; expecting fine control of ranking; using it as a general vector database.

---

### E8. Comparison: which vector store?

| Store | Index types | Hybrid | Latency | Scale | Cost profile | Pick when |
|---|---|---|---|---|---|---|
| **OpenSearch Service** (managed) | HNSW/IVF (Faiss, Lucene), quantization, disk mode | **Yes** (normalization / RRF) | ~10 ms | Billions | Instances + storage | High-QPS hybrid RAG at scale, fine control |
| **OpenSearch Serverless** | HNSW (Faiss/Lucene) | Yes **(verify feature parity)** | ~10s ms | Large | OCU-hours with idle floor | Fast start, spiky load, KB quick-create |
| **Aurora/RDS pgvector** | HNSW, IVFFlat | Via Postgres FTS + RRF | ~10s ms | Tens of millions | DB instance/ACUs | Data already in Postgres, need joins, RLS |
| **S3 Vectors** | Managed | **No** | Sub-second | Billions (2B/index) | Lowest | Huge, cold or archival corpora, cheap agent memory |
| **MemoryDB / ElastiCache Valkey** | HNSW, FLAT | Tags/numeric filters | **~ms** | RAM-bound | Highest per GB | Semantic cache, real-time similarity |
| **DocumentDB** | HNSW, IVFFlat | Limited | ~10s ms | Moderate | Cluster | Already on DocumentDB |
| **Kendra** | Managed semantic ranking | Built-in keyword + semantic | ~100s ms | Enterprise corpora | High fixed | Permission-aware enterprise search with connectors |
| **Neptune Analytics** | Graph + vectors | Graph traversal | ~10s ms | Graph-sized | Memory-optimized | GraphRAG (entities and relationships) via KB |

---

### E — Q&A

#### Basic

**Q75. What is a vector database and why do RAG systems need one?**
"A store that indexes embeddings and answers nearest-neighbour queries: find the chunks whose meaning is closest to the question. RAG needs it because keyword search misses paraphrases, and you can't compare a query against millions of chunks one by one at interactive latency. ANN indexes like HNSW make that fast."

**Q76. What is HNSW?**
"Hierarchical Navigable Small World, a graph-based ANN index. Vectors are nodes in layered graphs. Upper layers have a few long-range links, lower layers have many local links. A search starts at the top, greedily moves toward closer nodes, and drops down layer by layer. `M` controls links per node, `ef_construction` build quality, `ef_search` the recall/latency trade-off at query time. It has high recall and low latency but uses a lot of memory."

**Q77. HNSW vs IVF?**
"HNSW is a graph: high recall, fast queries, incremental inserts, but memory-heavy. IVF clusters vectors into centroids and searches only the nearest few clusters. It uses less memory and builds fast at huge scale, but needs a training step on representative data, and recall depends on how many clusters you probe. Combined with product quantization, IVF is the go-to for billions of vectors on a budget."

**Q78. What is hybrid search and why does it matter for financial data?**
"Combining BM25 keyword scores with vector similarity. Financial questions are full of exact tokens like tickers, CUSIPs, metric names and fiscal periods, which embeddings blur, while vectors catch paraphrases like 'profitability outlook' for 'margin guidance'. Fusing both, with score normalization or Reciprocal Rank Fusion, measurably improves recall on these queries."

#### Intermediate

**Q79. OpenSearch Serverless vs managed OpenSearch for vectors?**
"Serverless scales indexing and search capacity automatically and needs almost no ops, which is great for getting started or spiky load, and it's what Bedrock KB quick-create uses. But it has a minimum OCU charge even when idle and fewer tuning options. Managed clusters give full control over engines, shards, quantization and instance types, and are cheaper per query at large steady scale, but I own sizing and upgrades."

**Q80. pgvector vs OpenSearch?**
"pgvector when the data and entitlements already live in Postgres. I get SQL joins, transactions and row-level security in one database, and it works well up to tens of millions of vectors. OpenSearch when I need first-class hybrid search, BM25 quality, scale-out to billions, and search features like analyzers and highlighting. Many systems start on pgvector and move retrieval to OpenSearch as scale and search requirements grow."

**Q81. When is S3 Vectors the right choice?**
"When the corpus is huge and queries are relatively infrequent or latency-tolerant: archives, long-tail history, agent long-term memory. Storage and query costs are far below in-memory stores, and it scales to billions per index. It isn't for hybrid search or very low-latency interactive search. Then I'd tier: hot data in OpenSearch, everything in S3 Vectors."

**Q82. Pre-filtering vs post-filtering in vector search?**
"Post-filtering retrieves top-k by similarity and then removes items that fail the filter, so with a selective filter you can end up with too few results. Pre-filtering, or efficient in-index filtering, restricts the candidate set first, so every result satisfies the filter. For entitlements I always use pre- or in-index filtering driven by server-side identity, never 'retrieve and hope'."

#### Advanced

**Q83. How do you size an OpenSearch cluster for 50M 1,024-dim vectors?**
"Raw fp32 vectors: 50M × 1,024 × 4 bytes is about 205 GB, plus the HNSW graph at roughly N × M × 8 bytes, about 6 GB at M=16, so about 210 GB of memory for one copy. With a replica that doubles. That pushes me to Faiss with fp16 or byte quantization, which brings it down to about 100 or 50 GB, or disk-based mode with binary quantization and re-scoring. Then I'd load-test recall against exact search and p95 latency at target QPS before fixing instance counts."

**Q84. How do you change the embedding model without downtime?**
"Embeddings from different models aren't comparable, so it's a full re-index. Build a new index, `v4`, alongside the old one, backfill with Bedrock batch inference or a throttled pipeline, dual-write new documents to both, run the eval set against v4, then switch the index alias atomically. Keep v3 for rollback for a while, then delete it. Store the embedding model ID in each document's metadata so mixed states are detectable."

#### Scenario

**Q85. "Retrieval misses obvious documents when users search by ticker."**
"Classic pure-vector failure. Tickers are short and rare tokens that embeddings handle poorly. Fixes: add BM25 with a keyword subfield on ticker and fuse with RRF; extract the ticker from the query with an entity step and apply it as a metadata filter; enrich chunks with company name and ticker in a header line before embedding; then measure recall@k on a labelled set before and after."

---

## F. Data on AWS

### F1. S3 data lake and open table formats

**Definition.** A data lake is a central repository, on AWS almost always S3, that stores raw and processed data of any structure in open formats, with a shared catalogue so many engines (Athena, EMR, Redshift, SageMaker, Glue) can query the same data without copying it. A **lakehouse** adds a transactional table format such as **Apache Iceberg** on top.

**Drill-down.**
- **Zones / medallion layers**: `raw/` (bronze: as received, immutable), `clean/` (silver: parsed, validated, deduplicated), `curated/` (gold: business-ready aggregates, features, chunks for RAG).
- **File formats**: CSV/JSON (easy, slow, big) vs **Parquet/ORC** (columnar, compressed, predicate pushdown).
- **Partitioning**: path keys like `dt=2026-11-23/ticker=ACME/` so engines prune files.
- **Small-files problem**: thousands of tiny files slow queries. Compact to roughly 128 MB–1 GB files.
- **Table formats**: **Iceberg** (ACID transactions, schema and partition evolution, time travel, hidden partitioning, row-level deletes), Delta Lake, Hudi. **S3 Tables** = managed Iceberg tables in table buckets with automatic compaction **(verify features)**.
- **Catalogue**: Glue Data Catalog (or SageMaker lakehouse catalog) stores table schemas and locations.
- **Governance**: Lake Formation permissions on catalogue tables.

| | Data lake (S3) | Data warehouse (Redshift) | Lakehouse (S3 + Iceberg) |
|---|---|---|---|
| Data types | Anything | Structured | Structured/semi + raw alongside |
| Schema | On read | On write | Managed table schemas, evolvable |
| Cost | Cheapest storage | Compute + managed storage | Cheap storage + engine of choice |
| Transactions | No | Yes | **Yes** |

**Theoretical example: why GenAI needs the lake.** Raw broker PDFs land in `raw/`. A Glue job writes extracted text + tables to `clean/` as Parquet, with lineage (`source_uri`, `extracted_at`, `parser_version`). Chunks + metadata go to `curated/chunks/` as an Iceberg table. The vector index is built **from** that table, so a re-index is a reproducible job, and time travel answers "what did the index contain on 1 Oct?" for audit.

**Analogy**: the lake is a central reservoir. Raw water comes in, treatment plants clean it, and different neighbourhoods (engines) tap the same supply.

**Traps**: dumping JSON without partitions (Athena bills you to scan everything); no catalogue (a "data swamp"); small files; no lineage from vector chunks back to source documents.

---

### F2. AWS Glue

**Definition.** AWS Glue is a serverless data-integration service that discovers data (crawlers), stores its metadata (Data Catalog), and runs extract-transform-load jobs (Spark, Python shell, Ray) without managing clusters.

**Drill-down.**
- **Data Catalog**: databases → tables (schema, location, format, partitions). Used by Athena, EMR, Redshift Spectrum and Lake Formation. Hive-metastore compatible.
- **Crawler**: scans S3/JDBC sources, infers schema and partitions, creates or updates catalog tables. Run on a schedule or event.
- **ETL jobs**: Spark (PySpark, `DynamicFrame` or DataFrame), Python shell (small jobs), Ray; billed in **DPUs** per second; **job bookmarks** process only new data; Glue Studio visual editor.
- **Glue Data Quality**: rules (DQDL) such as completeness or uniqueness on tables and jobs.
- **Triggers / workflows** for orchestration (or use Step Functions / MWAA).

| | Glue ETL | EMR / EMR Serverless | Lambda | Athena CTAS |
|---|---|---|---|---|
| Scale | Large Spark | Very large, custom tuning | Small files | SQL transforms |
| Ops | Serverless | Cluster or serverless | Serverless | Serverless |
| Fit | Standard ETL into the lake | Heavy or custom Spark, ML preprocessing | Per-file event processing | Quick reshaping to Parquet |

**Theoretical example**: nightly, 500K new JSON news records land in `raw/news/dt=…`. The crawler updates partitions. A Glue Spark job with bookmarks reads only tonight's partition, dedupes by `article_id`, cleans HTML, detects language, writes Parquet partitioned by `dt` and `ticker` to `clean/news/`. Data Quality checks `article_id` uniqueness ≥ 99.9%, and a failure stops downstream embedding.

**Analogy**: Glue is a factory with an inventory clerk (crawler), a parts catalogue (Data Catalog) and assembly lines (jobs) that only switch on when there's work.

**Traps**: crawlers creating messy tables from inconsistent schemas (define tables explicitly for critical data); over-provisioned DPUs; Spark for tiny datasets; forgetting bookmarks and reprocessing everything.

---

### F3. Amazon Athena

**Definition.** Amazon Athena is a serverless, interactive query service that runs SQL (Trino/Presto engine, plus Apache Spark notebooks) directly against data in S3 using the Glue Data Catalog, billed by data scanned or by provisioned capacity.

**Drill-down**: pricing per TB scanned (around $5/TB **(verify)**), so **columnar formats + partitioning + compression** cut cost and time; partition projection (no crawler needed for predictable partitions); CTAS / `INSERT INTO` to write Parquet or Iceberg; Iceberg support (MERGE, time travel); **federated queries** to RDS, DynamoDB and others via connectors; workgroups with per-query data-scan limits and result encryption.

**Theoretical example: cost of one query.** A 2 TB JSON table queried for one ticker and one month scans all 2 TB ≈ $10 per query. Converted to Parquet (about 5× smaller, 400 GB), partitioned by `dt` and `ticker`, the same query reads one month × one ticker ≈ 0.3 GB, about **$0.0015**. That's a 6,000× difference from data layout alone.

**Use in GenAI**: analyze invocation logs (tokens, latency, cost per tenant) from S3; build eval datasets; text-to-SQL agents over curated tables.

**Analogy**: a reading room where you pay per page you read, so well-organized books (partitioned Parquet) make research cheap.

**Traps**: `SELECT *` on raw JSON; no workgroup scan limits; too many tiny files; letting an LLM text-to-SQL agent run unbounded queries (cap with workgroups, use read-only roles).

---

### F4. Amazon EMR and EMR Serverless

**Definition.** Amazon EMR is a managed big-data platform for running open-source frameworks such as Apache Spark, Hive, Trino and Flink on clusters (EC2 or EKS). **EMR Serverless** runs Spark and Hive jobs without provisioning clusters, scaling workers automatically per job.

**Drill-down**: EMR on EC2 (primary/core/task nodes, Spot task nodes, full control), EMR on EKS (Spark on your Kubernetes), EMR Serverless (application → job runs, pre-initialized capacity for fast starts, billed per vCPU/GB-second). It works with the Glue catalog, Iceberg, and Lake Formation.

| | EMR on EC2 | EMR Serverless | Glue ETL |
|---|---|---|---|
| Control | Maximum | Medium | Lower |
| Ops | Cluster mgmt | None | None |
| Fit | Long-running, custom libs, GPUs for Spark ML | Bursty Spark jobs | Standard ETL |

**Theoretical example**: re-chunking and re-embedding prep for 30M documents. An EMR Serverless Spark job reads `clean/` Parquet, applies the new chunker (a Python UDF), writes 400M chunk rows to `curated/chunks_v4/` Iceberg. Then Bedrock batch jobs embed them in shards. Spark handles the heavy text work in parallel, and Bedrock does the model calls.

**Analogy**: renting a team of temporary workers for a big move. EMR on EC2 is hiring and managing them yourself. Serverless is a moving company that sends exactly as many as needed.

**Traps**: long-running idle clusters; calling Bedrock from thousands of Spark tasks with no rate limiting (quota storm, so use batch inference or a token bucket); skew in partitions.

---

### F5. Amazon Redshift

**Definition.** Amazon Redshift is AWS's fully managed, columnar, massively parallel (MPP) cloud data warehouse for fast SQL analytics on structured and semi-structured data, available as provisioned clusters (RA3 nodes) or **Redshift Serverless** (billed in RPU-hours).

**Drill-down**: leader + compute nodes; columnar storage with compression; distribution styles (KEY/EVEN/ALL/AUTO) and sort keys; **Spectrum** to query S3 directly; **zero-ETL integrations** from Aurora/RDS/DynamoDB **(verify sources)**; data sharing across clusters/accounts; materialized views; **Redshift ML** and LLM integration via Bedrock **(verify)**; concurrency scaling.

| | Redshift | Athena |
|---|---|---|
| Pricing | Cluster/RPU time | Per data scanned |
| Performance | Consistent, high-concurrency BI | Ad hoc, variable |
| Fit | Dashboards, heavy joins, many users | Exploration, occasional queries over the lake |

**GenAI angle**: Bedrock Knowledge Bases **structured data retrieval** can turn natural-language questions into SQL on Redshift, so an assistant can answer "average gross margin of the top 10 semis over 5 years" from governed tables instead of from text.

**Theoretical example**: an analyst asks a numeric question. The router classifies it as structured, so text-to-SQL runs against a curated Redshift schema with a read-only role and row limits. The SQL and result are shown to the user for transparency, and the LLM only writes the narrative around the returned numbers. No hallucinated figures.

**Analogy**: a warehouse that's organized for fast picking: everything shelved by column, many pickers working in parallel.

**Traps**: bad distribution keys causing data shuffles; letting LLM-generated SQL run with write permissions; using Redshift for unstructured document search.

---

### F6. AWS Lake Formation

**Definition.** AWS Lake Formation is a service for centrally governing and securing a data lake. It provides fine-grained permissions (database, table, **column, row and cell level**) on Glue Data Catalog resources, enforced across Athena, Redshift Spectrum, EMR and Glue, plus tag-based access control and cross-account sharing.

**Drill-down**: register S3 locations; grant `SELECT`/`DESCRIBE` on tables or columns to IAM principals; **data filters** for row/cell-level security; **LF-Tags** (e.g. `sensitivity=restricted`, `domain=equities`) with tag-based grants that scale; cross-account sharing via RAM; audit in CloudTrail. It replaces sprawling S3 bucket policies with table-level grants.

**Theoretical example**: the `curated.client_holdings` table has columns `client_id, ticker, quantity, advisor_email`. The research-assistant role gets an LF grant on `ticker, quantity` only (no `advisor_email`), with a row filter `client_id IN (entitled clients)`. When the text-to-SQL agent queries via Athena, Lake Formation strips the column and rows automatically. Even a prompt-injected "SELECT advisor_email" returns an access error.

**Analogy**: a librarian who doesn't just control which room you enter, but which pages, and which lines on a page, you're allowed to read.

**Traps**: mixing IAM-only S3 access and Lake Formation (people bypass LF by reading S3 directly, so lock down the S3 paths); forgetting that LF governs catalogue-based access, not arbitrary S3 reads.

---

### F7. Amazon DynamoDB

**Definition.** Amazon DynamoDB is a fully managed, serverless NoSQL key-value and document database that delivers single-digit-millisecond performance at virtually any scale, with automatic partitioning, multi-AZ replication and pay-per-request or provisioned capacity.

**Drill-down.**

*1. Data model*: **table** → **items** (≤ 400 KB) → attributes. **Primary key** = **partition key** (hashed to choose a physical partition) or partition key + **sort key** (items with the same partition key are stored sorted, so you can do range queries).

*2. Throughput internals*: each physical partition serves up to about **3,000 RCU and 1,000 WCU** per second and about 10 GB. DynamoDB splits partitions as data or traffic grows. **Adaptive capacity** shifts throughput to busy partitions, but a single **hot key** can still throttle. RCU = one strongly consistent read/s of ≤ 4 KB (eventually consistent = half). WCU = one write/s of ≤ 1 KB.

*3. Capacity modes*: **on-demand** (pay per request, instant scaling, good default for spiky AI traffic) vs **provisioned** (+ autoscaling, cheaper when steady, reserved capacity).

*4. Indexes*: **GSI** (different partition/sort key, own throughput, **eventually consistent**, can be added anytime) vs **LSI** (same partition key, different sort key, strongly consistent option, **must be created with the table**, imposes a 10 GB per-partition-key limit).

*5. Other features*: **TTL** (auto-expire items: sessions, caches, idempotency keys), **Streams** (change feed to Lambda), transactions (`TransactWriteItems`), conditional writes (optimistic locking, idempotency), PITR backups, global tables (multi-region active-active), `dynamodb:LeadingKeys` IAM condition for tenant isolation.

*6. Single-table design*: put multiple entity types in one table with generic keys (`PK`, `SK`) designed **from access patterns**, so related items are fetched with one Query.

| | DynamoDB | Aurora/RDS |
|---|---|---|
| Model | Key-value / document | Relational SQL |
| Scaling | Horizontal, automatic | Vertical + read replicas |
| Queries | By key/index only, known access patterns | Ad hoc SQL, joins |
| Latency | Consistent single-digit ms | ms, varies with query |
| Fit in AI apps | Chat history, sessions, job status, idempotency, LangGraph checkpoints, rate limits | Entitlements, relational metadata, pgvector |

**Theoretical example: chat-history table and a hot partition.**

```
PK                     SK                              attributes
TENANT#acme#USER#ana   SESSION#s-91#MSG#2026-11-23T09:00:01Z   role, content, tokens
TENANT#acme#USER#ana   SESSION#s-91#META                       title, model, created
JOB#j-551              STATUS                                  state=RUNNING, ttl
```

- "Load the last 20 messages of session s-91" = `Query PK=TENANT#acme#USER#ana AND begins_with(SK, "SESSION#s-91#MSG#")`, `ScanIndexForward=false`, `Limit=20`. One request.
- GSI1 on `(tenant, last_active_at)` gives "most recently active sessions for tenant acme".
- **Hot-partition trap**: if PK were just `TENANT#acme`, every user of a big tenant writes to one partition key, and at 1,000+ writes/s (about 1,000 WCU per partition) it throttles. Including the user in the PK spreads load. For truly hot keys, use **write sharding** (`TENANT#acme#shard-7`).

**Analogy**: DynamoDB is a giant wall of numbered lockers. If you know the locker number (key), you get your stuff instantly, no matter how big the wall is. But you can't ask "show me all lockers with red bags" unless you built an index for it.

**Code / config.**

```python
from boto3.dynamodb.conditions import Key
table = boto3.resource("dynamodb").Table("chat")
resp = table.query(KeyConditionExpression=Key("PK").eq("TENANT#acme#USER#ana")
                   & Key("SK").begins_with("SESSION#s-91#MSG#"),
                   ScanIndexForward=False, Limit=20)
# idempotency: only first writer wins
table.put_item(Item={"PK": "IDEMP#docA#v3#12", "SK": "X", "ttl": 1767225600},
               ConditionExpression="attribute_not_exists(PK)")
```

**Traps**: `Scan` in request paths; designing tables like SQL without listing access patterns; low-cardinality partition keys (hot partitions); storing huge LLM transcripts in one item (400 KB limit, so split or use S3); forgetting GSIs are eventually consistent.

---

### F8. Amazon RDS and Amazon Aurora

**Definition.** **Amazon RDS** is a managed relational database service for engines like PostgreSQL, MySQL, MariaDB, Oracle and SQL Server, handling provisioning, patching, backups and failover. **Amazon Aurora** is AWS's cloud-native MySQL- and PostgreSQL-compatible engine with a distributed, self-healing storage layer replicated six ways across three AZs.

**Drill-down**: Multi-AZ (standby for failover) vs **read replicas** (read scaling); Aurora storage auto-grows, up to 15 low-lag replicas, fast failover, **Aurora Serverless v2** (ACU-based autoscaling, can scale to zero **(verify)**), Global Database (cross-region DR), backtrack (MySQL), I/O-Optimized pricing; **RDS Proxy** (connection pooling, essential with Lambda); IAM database authentication; KMS encryption; Performance Insights; **pgvector** (E3).

| | RDS PostgreSQL | Aurora PostgreSQL |
|---|---|---|
| Storage | EBS volumes | Distributed, 6 copies / 3 AZs |
| Replicas | Up to 15 (async, more lag) **(verify)** | Up to 15, low lag, shared storage |
| Failover | ~1–2 min (Multi-AZ) | Typically < 30 s **(verify)** |
| Cost | Lower | Higher, better at scale/HA |

**Theoretical example (your PTBuddy work)**: RDS PostgreSQL holds users, programs and pain history. The AI assistant reads user context with a read-only DB role. Writes go through the API. Connection pooling and Multi-AZ keep it available. `[your example: instance class, backup/retention choices]`.

**Analogy**: RDS is renting a well-maintained apartment. Aurora is the same apartment in a building with a self-repairing foundation and lifts that switch over instantly.

**Traps**: Lambda without RDS Proxy (connection storms); read-after-write on replicas (lag); storing large documents as BLOBs instead of S3 pointers.

---

### F9. ElastiCache (Redis/Valkey) as an LLM cache, including semantic caching

**Definition.** Amazon ElastiCache is a managed in-memory data store (Valkey, Redis OSS, Memcached) used for sub-millisecond caching, sessions, rate limiting and queues. In LLM systems it powers **exact-match caching**, **semantic caching** (return a stored answer when a new question is semantically near-identical), and token-bucket rate limiting.

**Drill-down.**
- **Exact cache**: key = hash(model + system prompt version + normalized question + filters/entitlement scope) → answer. Safe and simple.
- **Semantic cache**: embed the question → vector KNN in the cache (Valkey/MemoryDB vector search, or a small index) → if similarity ≥ threshold **and** scope matches (tenant, ticker, period, entitlement, prompt version) → return the cached answer.
- **Invalidation**: TTL + event-based (when a document for ACME updates, purge ACME entries).
- **Other uses**: rate limiting per tenant (token bucket in Redis), session state, deduplicating in-flight identical requests ("single-flight").
- Deployment: ElastiCache **Serverless** or node-based clusters, cluster mode, Multi-AZ, encryption in transit and at rest, IAM/RBAC auth.

| | Exact cache | Semantic cache | Bedrock prompt caching |
|---|---|---|---|
| Hit when | Identical request | Similar meaning | Identical **prefix** |
| Saves | Whole call | Whole call | Part of input cost + TTFT |
| Risk | None | Wrong answer if threshold or scope is loose | None |

**Theoretical example: cache economics (assumptions).** 1M questions/month, 30% are near-duplicates ("What's ACME's dividend yield?" asked by 500 analysts). An average RAG answer costs $0.01 (**assumption**). A semantic cache hit rate of 25% saves 250K × $0.01 = **$2,500/month**, and those users get answers in ~10 ms instead of ~3 s. The ElastiCache cost is a fraction of that. But the cache key **must** include ticker + period + entitlement scope, or "ACME Q3 revenue" could return the cached Q2 answer, because the vectors are very close.

**Analogy**: a call-centre FAQ sheet. If someone asks a question that's on the sheet, read the answer. You don't need to research again. But make sure it's the same question, not just one that sounds similar.

**Traps**: caching across tenants or entitlement scopes; no invalidation when source data updates (stale financials); thresholds tuned by feel instead of on labelled pairs; caching answers to time-sensitive questions ("today's price").

---

### F — Q&A

#### Basic

**Q86. What is a data lake on AWS?**
"Usually S3 as the storage layer, with data organized into raw, clean and curated zones in open formats like Parquet, registered in the Glue Data Catalog, governed by Lake Formation, and queried by Athena, EMR, Redshift Spectrum or SageMaker without copying it. Adding Iceberg tables makes it a lakehouse with ACID transactions and time travel."

**Q87. What is AWS Glue?**
"A serverless data-integration service with three parts: the Data Catalog, which is the metadata store for the lake; crawlers that infer schemas and partitions; and ETL jobs in Spark, Python shell or Ray, billed per DPU-second, with bookmarks for incremental processing and Data Quality rules."

**Q88. What is Athena and how do you make it cheap?**
"Serverless SQL directly over S3, billed by data scanned. Make it cheap by converting to columnar Parquet with compression, partitioning by the columns you filter on, like date and ticker, avoiding tiny files, selecting only needed columns, and setting workgroup scan limits."

**Q89. What is DynamoDB's partition key and why does it matter?**
"It's the attribute DynamoDB hashes to decide which physical partition stores the item. Each partition has throughput limits, roughly 3,000 reads and 1,000 writes per second, so a low-cardinality or skewed key creates hot partitions and throttling. A good key spreads traffic evenly and matches the main access pattern."

#### Intermediate

**Q90. GSI vs LSI?**
"A GSI has a different partition key and optionally a sort key, its own throughput, can be added anytime, and is eventually consistent. An LSI keeps the same partition key with a different sort key, supports strongly consistent reads, must be defined when the table is created, and limits each partition key's item collection to 10 GB. I use GSIs almost always."

**Q91. DynamoDB vs Aurora for an AI app's data?**
"DynamoDB for known key-based access patterns at any scale with consistent millisecond latency: chat history, sessions, job status, idempotency keys, agent checkpoints. Aurora for relational data with joins and ad hoc queries: users, entitlements, documents metadata, and pgvector when embeddings should sit next to that data. Many AI apps use both."

**Q92. Redshift vs Athena?**
"Athena is serverless, pay per scan, great for ad hoc exploration over the lake. Redshift is a provisioned or serverless MPP warehouse with consistent performance for BI dashboards, heavy joins and many concurrent users. If queries are frequent and predictable, Redshift is cheaper and faster. If they're occasional, Athena."

**Q93. What does Lake Formation add beyond IAM and S3 policies?**
"Table-, column-, row- and cell-level permissions on catalogue tables, enforced across Athena, Redshift Spectrum, EMR and Glue, plus tag-based access control and cross-account sharing. With IAM alone I can only grant whole S3 prefixes. For an LLM text-to-SQL agent, Lake Formation means the agent physically can't read restricted columns, whatever SQL it generates."

#### Advanced

**Q94. Explain single-table design in DynamoDB and when you'd avoid it.**
"You list access patterns first, then model several entity types in one table with generic `PK`/`SK` keys and overloaded GSIs so each pattern is a single Query. For example, a user's sessions and messages share a partition key and are distinguished by sort-key prefixes. It's fast and cheap at scale. I'd avoid it when access patterns are still unknown or analytics-heavy. Then multiple tables, or Aurora, are easier to evolve."

**Q95. How do you fix a hot partition in DynamoDB?**
"Find it with CloudWatch Contributor Insights for the table. Then change the key design: include a higher-cardinality attribute like user ID in the key, or write-shard by appending a suffix such as `#0..9` and querying all shards in parallel for reads. Cache hot reads in ElastiCache or DAX. On-demand mode and adaptive capacity help with uneven load, but they can't exceed per-partition limits for one key."

**Q96. How would you design a semantic cache safely for financial Q&A?**
"Scope first, similarity second. The cache key or filter includes tenant, entitlement scope, prompt and model version, and extracted entities like ticker and fiscal period. Only within that scope do I compare question embeddings, with a threshold tuned on labelled duplicate and non-duplicate pairs. TTLs are short for time-sensitive data, and entries are invalidated by events when underlying documents change. I'd monitor hit rate and spot-check hits for wrong answers."

#### Scenario

**Q97. "Athena costs exploded after the team started analyzing Bedrock invocation logs."**
"Invocation logs land as JSON, so every query scans everything. I'd add a Firehose or Glue job that converts them to Parquet partitioned by date and model, with only the needed fields such as tenant tag, tokens, latency and status, keeping prompt text separate. Use partition projection, add a workgroup per-query scan limit, and build a small daily aggregate table for dashboards so people stop querying raw logs."

---

## G. Observability

### G1. Amazon CloudWatch (logs, metrics, alarms, dashboards, Logs Insights)

**Definition.** Amazon CloudWatch is AWS's monitoring and observability service. It collects **metrics** (numeric time series), **logs** (log groups and streams), and **events**, lets you query logs with **Logs Insights**, visualize with **dashboards**, and act with **alarms** that notify or trigger automation.

**Drill-down.**
- **Metrics**: namespace (`AWS/Lambda`, `AWS/Bedrock`, `RAG/App`) + metric name + **dimensions** (e.g. `Model`, `Tenant`). Standard resolution 1 min, high resolution 1 s. Statistics: Average, Sum, p50/p90/p99 percentiles. Custom metrics via `PutMetricData` or **EMF**.
  - **EMF (Embedded Metric Format)**: you write a JSON log line with a `_aws` block, and CloudWatch extracts metrics asynchronously. No extra API calls, and the log line keeps full context. Powertools for AWS Lambda (Python) makes this one decorator.
  - **High-cardinality warning**: each unique dimension combination is a separate billed metric. Never use `request_id` or `user_id` as a dimension. Put those in logs.
- **Logs**: log group (retention policy, KMS encryption, **data protection policies** that mask PII) → log streams. Subscription filters stream to Lambda/Firehose/OpenSearch. Live Tail. Infrequent Access log class (cheaper ingestion, fewer features).
- **Logs Insights**: a query language (`fields`, `filter`, `stats`, `sort`, `parse`, `pct()`, `bin()`) over one or more log groups. Billed per GB scanned.
- **Alarms**: metric (or metric-math) vs threshold over N of M datapoints. Missing-data handling. **Composite alarms** (AND/OR) to cut noise. **Anomaly detection** bands. Actions: SNS, Auto Scaling, EC2, Systems Manager incident.
- **Dashboards**: shared views of metrics, logs widgets and alarms.
- **Application Signals / Synthetics / RUM**: SLOs and service maps, scripted canaries, real-user monitoring.
- **Generative AI observability** in CloudWatch (curated views for Bedrock and AgentCore traces, tokens, latency) **(verify current name and GA)**.

**What to measure in an LLM system (the "golden signals" + AI-specific)**

| Category | Metrics |
|---|---|
| Traffic | requests/min by route, tenant |
| Latency | **time-to-first-token**, total latency p50/p95/p99, retrieval latency, tool latency |
| Errors | 4xx/5xx, Bedrock `InvocationThrottles`, guardrail interventions, tool failures, JSON-parse failures |
| Saturation | concurrency, queue depth/age, GPU util, OCU usage |
| Cost | input/output/cached tokens per request, $ per request, $ per tenant per day |
| Quality | thumbs up/down rate, grounding-check failure rate, "no answer" rate, citation coverage, eval-score trend |

**Theoretical example: an alarm design for the chat API.**
- Alarm A: `p95 TotalLatency > 8 s` for 3 of 5 minutes.
- Alarm B: `InvocationThrottles / Invocations > 2%` for 5 minutes.
- Alarm C: `5xx rate > 1%` for 5 minutes.
- **Composite alarm** "ChatDegraded" = A AND (B OR C) → pages on-call. A alone (slow but no errors) only posts to Slack.
Why: latency spikes alone are often benign (a long answer), but latency **plus** throttling or errors is a real incident. Composite alarms cut alert fatigue.

**Analogy**: CloudWatch is a car dashboard (metrics), a black-box flight recorder (logs), and warning lights (alarms), plus a mechanic who can search the recorder (Logs Insights).

**Code / config.**

```python
# EMF via Powertools: one log line becomes metrics with low-cardinality dimensions
from aws_lambda_powertools import Metrics, Logger
from aws_lambda_powertools.metrics import MetricUnit
metrics, logger = Metrics(namespace="RAG/App"), Logger()

def record_llm_call(model: str, usage: dict, latency_ms: int, tenant: str, request_id: str):
    metrics.add_dimension(name="Model", value=model)
    metrics.add_metric(name="InputTokens", unit=MetricUnit.Count, value=usage["inputTokens"])
    metrics.add_metric(name="OutputTokens", unit=MetricUnit.Count, value=usage["outputTokens"])
    metrics.add_metric(name="LLMLatency", unit=MetricUnit.Milliseconds, value=latency_ms)
    logger.info("llm_call", extra={"tenant": tenant, "request_id": request_id, **usage})  # high-cardinality in logs
```

```text
# Logs Insights: Lambda cold-start rate and p95 duration per 5 minutes
filter @type = "REPORT"
| stats count(*) as invocations, sum(ispresent(@initDuration)) as cold_starts,
        avg(@initDuration) as avg_init_ms, pct(@duration, 95) as p95_ms by bin(5m)

# Logs Insights: token spend by tenant (structured app logs)
filter message = "llm_call"
| stats sum(inputTokens) as tin, sum(outputTokens) as tout, count(*) as calls by tenant
| sort tout desc | limit 20
```

**Traps**: high-cardinality dimensions (a surprise bill); no log retention (logs kept forever by default and you pay); logging full prompts containing PII without data protection policies; alarms on averages instead of percentiles; Logs Insights over huge groups with no time range.

---

### G2. AWS X-Ray and ADOT (AWS Distro for OpenTelemetry)

**Definition.** **AWS X-Ray** is a distributed tracing service that records how a request travels through services (API Gateway → Lambda → Bedrock → OpenSearch) as a **trace** made of timed **segments/spans**. **ADOT** is AWS's supported distribution of **OpenTelemetry**, the vendor-neutral standard for traces, metrics and logs, which can export to X-Ray/CloudWatch or to other backends.

**Drill-down.**
- **Trace** = one request end to end. **Span / segment** = one unit of work (an HTTP call, a DB query, an LLM call) with start, duration, attributes, status. **Context propagation** passes the trace ID across services (W3C `traceparent` or the X-Ray header).
- **Sampling**: keep a percentage of traces (rules per route) to control cost. Always keep errors.
- **Service map**: a graph of services with latency and error rates.
- **Instrumentation**: auto-instrumentation for boto3/requests/FastAPI via OTel, plus manual spans for the LLM pipeline steps, with **GenAI semantic conventions** (`gen_ai.request.model`, `gen_ai.usage.input_tokens`…). LangChain/LangGraph can emit OTel spans (directly or via OpenLLMetry/OpenInference).
- **Where it runs**: the ADOT Lambda layer, an ADOT collector sidecar in ECS tasks, the EKS add-on. CloudWatch **Transaction Search** / Application Signals for spans **(verify)**.

| | X-Ray SDK | ADOT / OpenTelemetry | Vendor tools (LangSmith, Langfuse, Datadog) |
|---|---|---|---|
| Standard | AWS-specific | Open standard | Proprietary/open mix |
| Portability | AWS only | Any backend | Their platform |
| LLM-specific views | Basic | Via GenAI conventions | Rich (prompts, evals) |
| Recommendation | Legacy | **Default for new work** | Add for prompt/eval-level detail |

**Theoretical example: finding where 9 seconds went.**

```
Trace 1-6740... total 9.2 s   POST /ask  tenant=acme
├─ authorizer (Lambda)                         0.15 s
├─ retrieve  (OpenSearch hybrid query)         0.40 s
├─ rerank    (Bedrock rerank model)            0.35 s
├─ llm.generate (Converse, claude, in=14,200 tok, out=650 tok)
│     time_to_first_token                      6.10 s   <-- here
│     generation                               2.00 s
└─ guardrail (ApplyGuardrail)                  0.20 s
Diagnosis: TTFT 6 s for a 14K-token prompt with no cache hit -> enable prompt caching on the
static prefix, trim retrieved chunks from 12 to 6, check for throttling retries hidden inside the span.
```

**Analogy**: a trace is a parcel-tracking history: picked up, sorting hub, truck, delivered, with timestamps. You can see exactly which hop delayed the parcel.

**Traps**: not propagating context into background workers (broken traces); 100% sampling at high volume; putting raw prompts with PII in span attributes; no span around retries (throttling hidden inside "LLM latency").

---

### G3. Bedrock-specific observability: metrics and invocation logging

**Definition.** Bedrock publishes runtime **CloudWatch metrics** (in the `AWS/Bedrock` namespace) per model, and offers **model invocation logging**, an opt-in setting that records the full request and response of each call (prompts, outputs, token counts, identity) to CloudWatch Logs and/or S3 in your account.

**Drill-down.**
- **Metrics** (by `ModelId`): `Invocations`, `InvocationLatency`, `InvocationClientErrors`, `InvocationServerErrors`, `InvocationThrottles`, `InputTokenCount`, `OutputTokenCount`, plus newer ones like time-to-first-token or cache tokens for some models **(verify)**. Guardrails, Knowledge Bases and AgentCore have their own metrics.
- **Invocation logging**: account/region-level setting. Destinations: CloudWatch Logs group and/or S3 bucket (large payloads go to S3). Options to include text, image and embedding data. Fields include timestamp, `modelId`, `identity.arn`, input/output bodies, token counts, request ID. **Off by default.**
- **Governance of logs**: KMS-encrypt, restrict access tightly (logs contain prompts, i.e. client data), set retention, mask with CloudWatch data protection policies, and query with Athena (after Parquet conversion).
- **CloudTrail** records Bedrock **management** API calls (create guardrail, KB, etc.). Runtime invocations as data events **(verify)**. CloudTrail is not a prompt log.

**Theoretical example**: compliance asks "who asked the assistant about Company X last month and what was answered?" With invocation logging to an Object-Lock S3 bucket, Athena queries `identity.arn`, timestamp and the request ID, joined with the app's own audit table that maps request ID → end user (because the IAM identity is the service role, not the analyst). Lesson: **log your own user ID ↔ request ID mapping**, because Bedrock only sees the workload's role.

**Analogy**: Bedrock metrics are the electricity meter (how much, how fast). Invocation logs are the CCTV recording (exactly what happened), so you lock the CCTV room.

**Traps**: assuming Bedrock logs prompts by default (it doesn't); enabling logging without access controls (a new sensitive-data store); expecting end-user identity in Bedrock logs.

---

### G4. Tracking cost per request and per tenant

**Definition.** Cost attribution for GenAI means measuring the token usage and dollar cost of each request and rolling it up by feature, tenant and model, using the usage data returned by each call plus AWS cost-allocation mechanisms (**tags**, **application inference profiles**, Cost Explorer, CUR).

**Drill-down.**
1. **Per request (application level)**: from each Converse response take `inputTokens`, `outputTokens`, `cacheReadInputTokens`, `cacheWriteInputTokens` → multiply by the model's price (kept in config) → emit as an EMF metric (`CostUSD` by `Model`, `Feature`) and a log field (`tenant`, `request_id`).
2. **Per tenant/app (billing level)**: create **application inference profiles** per tenant or app, tagged `tenant=acme`, `app=research-assistant`. Call Bedrock with the profile ARN. Activate those tags as **cost allocation tags**, and Cost Explorer/CUR then split Bedrock spend by tag.
3. **Infrastructure**: tag everything (`app`, `env`, `team`, `cost-center`) via IaC default tags. Enforce with Tag Policies/SCPs.
4. **Reconcile**: compare app-computed cost with CUR monthly. Differences reveal untracked paths (batch jobs, evals, retries).

**Theoretical example: cost per request (prices are illustrative assumptions).**
Request: 6,000 input tokens of which 4,000 are cache reads, 500 output tokens. Prices (illustrative): input $3.00/M, cached read $0.30/M, output $15.00/M.
- Fresh input: 2,000 × $3.00/M = $0.0060
- Cached input: 4,000 × $0.30/M = $0.0012
- Output: 500 × $15/M = $0.0075
- Embedding the query + rerank (assume) ≈ $0.0003
- **≈ $0.015 per request.** At 400K requests/month ≈ $6,000. Output is half the bill, so capping verbosity matters.

**Analogy**: like an itemized phone bill. You don't just want the monthly total, you want to know which line (tenant) made which calls.

**Code / config.**

```python
bedrock = boto3.client("bedrock")
prof = bedrock.create_inference_profile(
    inferenceProfileName="research-assistant-acme",
    modelSource={"copyFrom": "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.anthropic.claude-sonnet-4-5-20250929-v1:0"},
    tags=[{"key": "tenant", "value": "acme"}, {"key": "app", "value": "research-assistant"}])
# then: brt.converse(modelId=prof["inferenceProfileArn"], ...)
```

**Traps**: tags not activated as cost allocation tags (they won't show up); computing cost from `maxTokens` instead of actual usage; forgetting embedding, rerank, guardrail and vector-store costs; per-tenant profiles explode in number (use them for large tenants, app-level attribution for the long tail).

---

### G — Q&A

#### Basic

**Q98. What is CloudWatch?**
"AWS's observability service: metrics as time series with dimensions, logs in log groups, Logs Insights to query them, dashboards, and alarms that notify or trigger scaling. Most AWS services publish metrics automatically, and I add custom application metrics, often through Embedded Metric Format log lines."

**Q99. What's the difference between metrics, logs and traces?**
"Metrics are cheap numeric aggregates over time, like p95 latency or token count per minute. They're great for alarms and trends. Logs are detailed event records, like each request's tenant, tokens and errors, for investigation. Traces follow a single request across services, with timed spans, to show where latency or errors come from. I use all three, linked by a request ID."

**Q100. What's EMF and why use it?**
"Embedded Metric Format: I write a structured JSON log line with a metric definition, and CloudWatch extracts metrics from it asynchronously. No synchronous PutMetricData calls, no added latency, and the log line keeps high-cardinality context like request ID and tenant, while only low-cardinality dimensions become metrics."

#### Intermediate

**Q101. What would you monitor for an LLM application?**
"Golden signals plus AI-specific ones. Traffic by route and tenant. Latency including time-to-first-token, retrieval and tool latency at p95/p99. Errors, including Bedrock throttles, guardrail interventions and JSON-parse failures. Saturation: concurrency, queue age, quota headroom. Cost: tokens and dollars per request and per tenant. Quality: feedback rate, grounding failures, no-answer rate, and offline eval scores over time."

**Q102. X-Ray vs OpenTelemetry?**
"X-Ray is AWS's tracing backend and original SDK. OpenTelemetry is the vendor-neutral standard for instrumentation. I instrument with OTel through ADOT, auto-instrumenting FastAPI and boto3 and adding manual spans for retrieval, LLM calls and tools with GenAI attributes. Then I export to CloudWatch/X-Ray, or to another backend later without re-instrumenting."

**Q103. How do you enable and govern Bedrock invocation logging?**
"It's an account- and region-level setting, off by default, that sends full prompts and responses with token counts to CloudWatch Logs and/or S3. Because it contains client data, I encrypt with a CMK, restrict access to a small audit role, set retention per policy, consider Object Lock for audit, and mask PII. Since Bedrock only sees our service role, I also log our own mapping from end user to request ID."

#### Scenario

**Q104. "The AWS bill doubled this month." Find the cause.**
"Cost Explorer grouped by service, then by usage type and tag, compared to last month, to find which line moved. If it's Bedrock: break down by model and by application inference profile or app tag. Typical causes are a new feature with long prompts, a retry storm, a batch backfill run on-demand instead of batch, or a model switch. My app's per-request token metrics show which route changed. If it's infrastructure: NAT data processing, CloudWatch Logs ingestion from verbose prompt logging, OpenSearch Serverless OCUs scaling up, or idle GPU endpoints. Then fix, add a Budget and Cost Anomaly Detection alert per service and tag, and add a cost-per-request metric to the dashboard."

---

## H. CI/CD and Infrastructure as Code

### H1. CI/CD pipelines: CodePipeline/CodeBuild vs GitHub Actions with OIDC

**Definition.** **CI/CD** is the practice of automatically building and testing every change (Continuous Integration) and automatically releasing it to environments (Continuous Delivery/Deployment). On AWS this is done with **CodePipeline** (orchestration), **CodeBuild** (build/test runners) and **CodeDeploy** (deployment strategies), or with external CI like **GitHub Actions**, which authenticates to AWS through **OIDC federation** instead of stored keys.

**Drill-down.**
- **Pipeline stages for an AI service**: source → lint/type-check → unit tests → **prompt/LLM eval tests** (golden set, thresholds) → build Docker image → scan (ECR / Inspector, SCA) → push to ECR → deploy to dev (IaC) → integration tests → deploy staging → manual approval (prod) → canary in prod with alarms → full rollout.
- **CodePipeline**: stages + actions, triggers, manual approval, cross-account deploy roles. **CodeBuild**: `buildspec.yml`, managed images, VPC access, caching. **CodeDeploy**: blue/green and canary for ECS, Lambda, EC2.
- **GitHub Actions + OIDC, step by step**:
  1. One-time: create an IAM **OIDC identity provider** for `token.actions.githubusercontent.com`.
  2. Create a deploy role whose **trust policy** allows `sts:AssumeRoleWithWebIdentity` only when `aud = sts.amazonaws.com` and `sub` matches `repo:org/repo:environment:prod` (or a branch).
  3. In the workflow, `permissions: id-token: write`, and `aws-actions/configure-aws-credentials` requests a GitHub-signed JWT.
  4. STS validates the JWT signature and claims against the trust policy, then returns **temporary credentials** (about 1 h).
  5. Nothing long-lived is stored in GitHub.

| | CodePipeline + CodeBuild | GitHub Actions (OIDC) |
|---|---|---|
| Where it runs | Inside AWS (VPC access easy) | GitHub runners (or self-hosted in VPC) |
| Auth to AWS | IAM roles natively | OIDC → role |
| Ecosystem | AWS-native | Huge marketplace, PR checks |
| Fit | AWS-centric orgs, private networks | Teams on GitHub, faster developer feedback |

**Theoretical example: why OIDC beats access keys.** With access keys in GitHub secrets, anyone who can edit any workflow in the repo, or a compromised third-party action, can exfiltrate a key that works forever from anywhere. With OIDC, the role trusts **only** tokens whose `sub` is `repo:fds/rag-api:environment:prod`. A fork, another repo, or a different branch gets a token with a different `sub`, and STS refuses. Credentials last an hour, and environment protection rules in GitHub add required reviewers before prod.

**Analogy**: access keys are a copied master key left under the doormat. OIDC is a guard who checks a fresh, signed ID card from GitHub each time and hands out a one-hour visitor badge.

**Code / config.**

```json
{ "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
    "StringLike":   { "token.actions.githubusercontent.com:sub": "repo:fds/rag-api:environment:prod" } } }
```

```yaml
# .github/workflows/deploy.yml (excerpt)
permissions: { id-token: write, contents: read }
jobs:
  deploy:
    environment: prod
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: arn:aws:iam::111122223333:role/gha-deploy-prod, aws-region: us-east-1 }
      - run: pytest -q && python evals/run_golden_set.py --min-faithfulness 0.9
      - uses: aws-actions/amazon-ecr-login@v2
      - run: |
          docker build -t $ECR/rag-api:${{ github.sha }} .
          docker push $ECR/rag-api:${{ github.sha }}
      - run: cdk deploy RagApiStack --require-approval never -c imageTag=${{ github.sha }}
```

**Traps**: trust policy `sub` with a wildcard like `repo:org/*` (any repo can deploy); deploy roles with `AdministratorAccess`; no eval gate for prompt changes; `latest` image tags (not reproducible, so use the commit SHA).

---

### H2. Containers and Amazon ECR

**Definition.** Amazon ECR (Elastic Container Registry) is a managed private registry for Docker/OCI container images, integrated with IAM, image scanning, lifecycle policies and cross-region/account replication.

**Drill-down**: repositories; image tags vs immutable digests (`sha256:`); **tag immutability** setting; **image scanning** (basic, or enhanced via Amazon Inspector for OS and language packages); **lifecycle policies** (expire untagged images older than N days, keep the last N); pull-through cache for public registries (Docker Hub, ECR Public, Hugging Face? **verify**); replication; VPC endpoints (`ecr.api`, `ecr.dkr` + S3 gateway) for private pulls.
**Python AI image best practices**: multi-stage builds, slim base, pin versions (`uv`/`pip-tools` lock), non-root user, no model weights baked into big images unless needed (pull from S3 at start, or use a separate layer), `.dockerignore`, health check endpoint.

**Theoretical example**: an image with `torch` + CUDA is 8 GB. Every Fargate task start pulls 8 GB, so scale-out takes minutes. The RAG API only calls Bedrock, so removing `torch` gives a 300 MB image and tasks start in seconds. Lesson: image size directly affects autoscaling speed.

**Analogy**: ECR is a secure warehouse of sealed shipping containers. Each has a unique serial number (digest) so you always ship exactly what you tested.

**Traps**: mutable tags in prod; no lifecycle policy (storage creep); private subnets without ECR endpoints or NAT (tasks fail to pull with `CannotPullContainerError`); secrets baked into image layers.

---

### H3. Deployment strategies: rolling, blue/green, canary, linear

**Definition.** A deployment strategy defines how traffic moves from the old version of a service to the new one. **Rolling** replaces instances gradually. **Blue/green** runs the new version (green) beside the old (blue) and switches traffic over. **Canary** sends a small percentage first. **Linear** shifts in equal steps. Automatic rollback is triggered by alarms.

**Drill-down.**

| Strategy | How | Rollback speed | Cost | Use |
|---|---|---|---|---|
| Rolling | Replace tasks in batches | Slow (roll back again) | Low | Low-risk changes |
| Blue/green | Full green fleet, switch listener | **Instant** (switch back) | 2× during deploy | Risky changes, schema-compatible releases |
| Canary | X% for N min, then 100% | Fast | Small extra | Prompt/model changes, LLM behavior changes |
| Linear | +X% every N min | Fast | Small extra | Gradual confidence |
| Shadow (dark launch) | Copy traffic to new version, discard responses | N/A | Extra compute/tokens | Compare new model/prompt offline |

- **ECS**: native **blue/green** (introduced 2025, plus linear/canary **(verify)**) or CodeDeploy blue/green with two target groups and test listener; deployment circuit breaker for rolling.
- **Lambda**: publish a version and shift the **alias** weights (`prod: v7 90%, v8 10%`). CodeDeploy configs like `Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`. Pre/post traffic hooks run tests. SAM's `DeploymentPreference` wires this.
- **API Gateway**: stage canary settings.
- **LLM-specific**: prompts and model IDs are **config**. Roll them out with **AppConfig** feature flags (percentage rollout, validators, auto-rollback on alarm), separate from code deploys.

**Theoretical example: canary for a new prompt version.**
1. Deploy v8 (new retrieval prompt) with a Lambda alias at 10% for 15 minutes.
2. Alarms watched: 5xx rate, p95 latency, **grounding-failure rate**, **thumbs-down rate**, cost per request.
3. At minute 9, the grounding-failure rate for v8 is 4% vs 1% baseline, so the alarm fires, CodeDeploy shifts the alias back to 100% v7 automatically, and the team is notified.
4. Only 10% of 9 minutes of traffic saw the regression.
Insight: for AI services, **quality metrics must be rollback alarms**, not just errors and latency.

**Analogy**: canary is a taste test with a few diners before changing the whole menu. Blue/green is a second kitchen fully set up, so you can switch which one serves customers in a second.

**Code / config** (SAM):

```yaml
ChatFunction:
  Type: AWS::Serverless::Function
  Properties:
    AutoPublishAlias: prod
    DeploymentPreference:
      Type: Canary10Percent5Minutes
      Alarms: [!Ref Chat5xxAlarm, !Ref GroundingFailureAlarm]
```

**Traps**: DB schema changes that aren't backward compatible (blue and green both run against one DB, so use expand/contract migrations); canary windows too short to collect quality signals; only alarming on 5xx; sticky sessions keeping users on the old version.

---

### H4. Infrastructure as Code: CloudFormation, SAM, CDK, Terraform

**Definition.** Infrastructure as Code (IaC) means defining cloud resources in version-controlled code that a tool applies to create, update and delete infrastructure repeatably. On AWS the main options are **CloudFormation** (AWS's native declarative engine), **SAM** (serverless shorthand on CloudFormation), **CDK** (write Python/TypeScript that synthesizes CloudFormation), and **Terraform** (HashiCorp's multi-cloud tool with its own state).

**Drill-down.**
- **CloudFormation**: templates (YAML/JSON) → **stacks**. **Change sets** preview changes. **Drift detection**. Rollback on failure. StackSets across accounts. Nested stacks. AWS stores the state for you.
- **SAM**: `AWS::Serverless::Function/Api/HttpApi/StateMachine` transforms. `sam local invoke`, `sam sync` for fast iteration.
- **CDK**: **constructs** at three levels: **L1** (raw `Cfn*`), **L2** (opinionated resources with sensible defaults and grant methods like `bucket.grant_read(role)`), **L3 patterns** (e.g. `ApplicationLoadBalancedFargateService`). `cdk synth` → CloudFormation, `cdk diff`, `cdk deploy`. Bootstrapping per account/region. Unit-test infrastructure with `assertions`.
- **Terraform**: HCL; **providers** (aws, others); **state** file (remote in S3 with locking; Terraform 1.10+ supports **S3-native lock files**, `use_lockfile = true`, with DynamoDB locking deprecated **(verify)**); `plan` / `apply`; **modules**; workspaces or separate state per environment; `import` blocks; drift shows up in `plan`.

| | CloudFormation | SAM | CDK (Python) | Terraform |
|---|---|---|---|---|
| Language | YAML/JSON | YAML | Python/TS/Java… | HCL |
| State | Managed by AWS | Managed by AWS | Managed by AWS (via CFN) | **Your** state file |
| Multi-cloud / SaaS | No | No | Limited (CDKTF exists) | **Yes** (Datadog, GitHub, Pinecone…) |
| Abstractions | None | Serverless shortcuts | **High (L2/L3, loops, types)** | Modules |
| Preview | Change sets | Change sets | `cdk diff` | `terraform plan` |
| New AWS features | Usually day 1 | Via CFN | Via CFN (L1 day 1, L2 later) | Provider release (often fast) |
| Fit | Simple, AWS-only | Lambda-heavy apps | Python teams on AWS | Multi-cloud, platform teams, existing TF shops |

Your portfolio says **Terraform**, so lead with it, and show you can read CDK.

**Theoretical example: what `terraform plan` protects you from.**
A teammate changes the OpenSearch domain's `instance_type`. `plan` shows `~ update in-place`, fine. But changing `engine_version` across a major version on some resources shows `-/+ destroy and then create replacement`, which for a stateful vector store means **data loss**. The plan is reviewed in the PR (posted as a comment by CI), and `lifecycle { prevent_destroy = true }` on stateful resources makes Terraform refuse. In CDK the same protection is `removal_policy=RemovalPolicy.RETAIN` and reviewing `cdk diff`.

**Analogy**: IaC is an architect's blueprint under version control. Instead of telling builders "add a wall" by phone, you change the blueprint, review the diff, and the builders (CloudFormation/Terraform) make reality match it.

**Code / config: CDK (Python) FastAPI on Fargate behind an ALB.**

```python
from aws_cdk import (Stack, Duration, RemovalPolicy, aws_ec2 as ec2, aws_ecs as ecs,
                     aws_ecs_patterns as patterns, aws_iam as iam, aws_secretsmanager as sm)
from constructs import Construct

class RagApiStack(Stack):
    def __init__(self, scope: Construct, cid: str, *, image_tag: str, **kw):
        super().__init__(scope, cid, **kw)
        vpc = ec2.Vpc(self, "Vpc", max_azs=2, nat_gateways=1)
        vpc.add_gateway_endpoint("S3", service=ec2.GatewayVpcEndpointAwsService.S3)
        vpc.add_interface_endpoint("BedrockRt",
            service=ec2.InterfaceVpcEndpointAwsService.BEDROCK_RUNTIME, private_dns_enabled=True)

        cluster = ecs.Cluster(self, "Cluster", vpc=vpc, container_insights_v2=ecs.ContainerInsights.ENABLED)
        api_key = sm.Secret.from_secret_name_v2(self, "VendorKey", "prod/rag/vendor")

        svc = patterns.ApplicationLoadBalancedFargateService(self, "Api",
            cluster=cluster, cpu=1024, memory_limit_mib=2048, desired_count=2,
            public_load_balancer=True, idle_timeout=Duration.seconds(300),   # long SSE streams
            circuit_breaker=ecs.DeploymentCircuitBreaker(rollback=True),
            task_image_options=patterns.ApplicationLoadBalancedTaskImageOptions(
                image=ecs.ContainerImage.from_registry(f"111122223333.dkr.ecr.us-east-1.amazonaws.com/rag-api:{image_tag}"),
                container_port=8000,
                environment={"MODEL_ID": "us.anthropic.claude-sonnet-4-5-20250929-v1:0"},
                secrets={"VENDOR_KEY": ecs.Secret.from_secrets_manager(api_key)}))
        svc.target_group.configure_health_check(path="/healthz", healthy_http_codes="200")

        svc.task_definition.task_role.add_to_policy(iam.PolicyStatement(
            actions=["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
            resources=["arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
                       f"arn:aws:bedrock:{self.region}:{self.account}:inference-profile/us.anthropic.claude-*"]))

        scaling = svc.service.auto_scale_task_count(min_capacity=2, max_capacity=20)
        scaling.scale_on_request_count("Rps", requests_per_target=50,
                                       target_group=svc.target_group)
```

**Code / config: Terraform (state, environments, an SQS queue + DLQ).**

```hcl
terraform {
  required_providers { aws = { source = "hashicorp/aws", version = "~> 6.0" } }   # verify current major
  backend "s3" {
    bucket       = "fds-tf-state-prod"
    key          = "rag/ingest.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true            # S3-native locking (Terraform >= 1.10)
  }
}

provider "aws" {
  region = var.region
  default_tags { tags = { app = "rag-ingest", env = var.env, cost_center = "research-ai" } }
}

resource "aws_sqs_queue" "ingest_dlq" {
  name                      = "ingest-dlq-${var.env}"
  message_retention_seconds = 1209600                       # 14 days
  kms_master_key_id         = aws_kms_key.data.arn
}

resource "aws_sqs_queue" "ingest" {
  name                       = "ingest-${var.env}"
  visibility_timeout_seconds = 900                          # > worker max processing time
  kms_master_key_id          = aws_kms_key.data.arn
  redrive_policy = jsonencode({ deadLetterTargetArn = aws_sqs_queue.ingest_dlq.arn, maxReceiveCount = 5 })
}

resource "aws_cloudwatch_metric_alarm" "dlq_not_empty" {
  alarm_name          = "ingest-dlq-not-empty-${var.env}"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  dimensions          = { QueueName = aws_sqs_queue.ingest_dlq.name }
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [aws_sns_topic.oncall.arn]
}
```

**Traps**: ClickOps changes in the console (drift); local Terraform state; one giant state for everything (slow, big blast radius, so split by domain/environment); no `prevent_destroy`/`RETAIN` on stateful stores; CDK apps with hard-coded account IDs and no environment context; secrets as plain Terraform variables (they end up in state).

---

### H5. Environments and secrets in pipelines

**Definition.** Environment management is how the same code and IaC are promoted through isolated stages (dev, staging, prod) with different configuration and credentials, while secrets are injected at deploy or run time from a secret store rather than kept in code, images or CI variables.

**Drill-down**: **account-per-environment** (AWS Organizations: dev, staging, prod, plus shared security/log-archive accounts) is the strongest isolation; config per environment via CDK context or Terraform `tfvars` / separate state; promotion of the **same image digest** through stages; secrets in Secrets Manager/Parameter Store, referenced by ARN in task definitions or fetched at runtime with IAM; CI gets an OIDC role **per environment** with least privilege; prod requires manual approval / GitHub environment reviewers; **prod data never in dev** (synthetic or masked datasets for evals); model/prompt config in AppConfig per environment.

**Theoretical example**: a commit builds image `sha-ab12`. It's deployed to the dev account (role `gha-deploy-dev`), integration and eval tests pass, then promoted to staging with the **same digest**, load-tested, approved, and deployed to prod (role `gha-deploy-prod`, only from the `main` branch, environment `prod`). Each account has its own `/env/rag/*` parameters and secrets. The image contains no environment-specific values.

**Analogy**: the same recipe (image) cooked in the test kitchen, then the rehearsal kitchen, then the restaurant, each with its own pantry (secrets) behind its own locked door.

**Traps**: rebuilding images per environment (what you tested isn't what you ship); sharing one AWS account for all environments; secrets in GitHub variables that are printed in logs; copying prod client documents into dev for testing.

---

### H — Q&A

#### Basic

**Q105. What is CI/CD?**
"Continuous Integration means every change is automatically built and tested, including linting, unit tests and, for AI, evaluation tests on a golden set. Continuous Delivery or Deployment means passing changes are automatically released through environments, with approvals and progressive rollout to production."

**Q106. What is Infrastructure as Code and why use it?**
"Defining infrastructure in version-controlled code that a tool applies, like CloudFormation, CDK or Terraform. It gives repeatable environments, peer review of infrastructure changes through diffs and plans, easy rollback, no snowflake resources, and an audit trail. I've used Terraform in my infrastructure automation work."

**Q107. CDK vs Terraform vs CloudFormation?**
"CloudFormation is AWS's native declarative engine, and AWS manages the state. CDK lets me write infrastructure in Python with high-level constructs and synthesizes to CloudFormation, which is great for Python teams on AWS. Terraform is multi-cloud with its own state file and a huge provider ecosystem, so it's good for platform teams and anything beyond AWS, like Datadog or Pinecone. If the company already has one, I use that one."

**Q108. What is blue/green vs canary deployment?**
"Blue/green runs the new version as a full parallel environment and switches all traffic at once, with instant rollback by switching back. Canary sends a small percentage of traffic to the new version for a period, watches alarms, then shifts the rest or rolls back automatically. For LLM changes I prefer canary, because behavior regressions only show under real traffic."

#### Intermediate

**Q109. How does GitHub Actions authenticate to AWS without stored keys?**
"OIDC federation. AWS trusts GitHub's OIDC provider. The workflow requests a signed JWT with claims like repo, branch and environment. The deploy role's trust policy only allows `AssumeRoleWithWebIdentity` when the audience is STS and the subject matches our repo and environment. STS returns one-hour credentials. Nothing long-lived lives in GitHub, and forks or other repos can't assume the role."

**Q110. How do you do canary deployments for Lambda and ECS?**
"Lambda: publish a version and shift the alias weights with CodeDeploy, using configs like 10% for 5 minutes or linear increments, with CloudWatch alarms for automatic rollback and pre/post-traffic test hooks. SAM's DeploymentPreference sets it up. ECS: blue/green with two target groups and a test listener, via ECS's native blue/green or CodeDeploy, or weighted target groups for canary, plus the deployment circuit breaker for rolling deploys."

**Q111. How do you manage Terraform state safely?**
"Remote state in an encrypted, versioned S3 bucket with locking. Newer Terraform supports S3-native lock files, and before that a DynamoDB lock table. Separate state per environment and per domain to limit blast radius. Restrict access to state, since it may contain sensitive values. Never apply from laptops to prod, only from CI with a reviewed plan. `prevent_destroy` on stateful resources."

#### Advanced

**Q112. How do you put LLM evaluation into a CI/CD pipeline?**
"On every PR that touches prompts, retrieval or model config, CI runs a golden set: a few hundred questions with references, scored for faithfulness, correctness, citation validity and format, using deterministic checks plus an LLM judge. The build fails if scores drop below thresholds or regress versus main. Results are posted to the PR. In prod, a canary with quality alarms like grounding-failure rate and feedback is the second gate. Prompts and model IDs are versioned config rolled out with AppConfig."

**Q113. How do you handle database migrations with blue/green?**
"Both versions hit the same database during the switch, so migrations must be backward compatible: expand and contract. First deploy additive changes like a new nullable column that old code ignores, then deploy code that writes both, backfill, switch reads, and only later remove the old column. Never a destructive migration in the same release as the code that needs it."

#### Scenario

**Q114. "Someone changed a security group in the console and prod broke."**
"Restore from IaC: re-apply the last known-good Terraform or CDK, and `plan` will show the drift. Then prevent recurrence: remove console write access in prod through SCPs or permission sets so changes go through pipelines only, add AWS Config rules and drift detection alerts, and require PR review for infrastructure. Break-glass access stays available for emergencies, with alerts whenever it's used."

---

## I. Security and compliance for financial data

FactSet sells licensed financial data and analytics to institutions, so expect questions on three things: **data never leaving the perimeter**, **who can see what (entitlements)**, and **auditability**. Ask in the interview which frameworks apply (e.g. SOC 2, ISO 27001, client contractual terms), and don't guess.

### I1. Encryption at rest and in transit

**Definition.** Encryption at rest protects stored data (S3, EBS, RDS, OpenSearch, DynamoDB, logs, backups) using keys typically managed in KMS. Encryption in transit protects data moving across networks using TLS (and optionally mutual TLS), so it can't be read or altered in flight.

**Drill-down.**
- **At rest**: every major AWS data service supports KMS encryption. Use **customer-managed keys** for regulated data (S3 SSE-KMS + Bucket Keys, RDS/Aurora, OpenSearch, DynamoDB, SQS, CloudWatch Logs, Bedrock KB/agent/customization resources, invocation-log buckets). Encrypt **derived data** too: vector indexes, caches, eval datasets, logs.
- **In transit**: TLS 1.2+ everywhere (AWS APIs enforce it, TLS 1.3 supported widely); ACM certificates on ALB/CloudFront/API Gateway; enforce with `aws:SecureTransport` bucket policy denies; TLS to Redis (`transit_encryption_enabled`) and Postgres (`rds.force_ssl`); mTLS on API Gateway/ALB for B2B APIs.
- **Key separation**: separate keys per data domain or tenant, separate keys for logs, key policies granting decrypt only to the right roles.

**Theoretical example**: an attacker gets read access to an EBS snapshot or a stolen S3 object. With SSE-KMS under a CMK, the bytes are useless without `kms:Decrypt`, which is granted only to two roles, logged in CloudTrail, and restricted by `kms:ViaService`. The audit trail shows exactly who decrypted what and when.

**Analogy**: at rest is a locked safe. In transit is an armoured van. KMS is the key office that logs every time a key is signed out.

**Traps**: forgetting derived stores (vector index, Redis semantic cache, eval CSVs in a notebook bucket, prompt logs); TLS terminated at the ALB and plain HTTP inside without a conscious decision; one key for everything.

### I2. Network isolation for Bedrock ("data never leaves the network")

**Definition.** Network isolation for GenAI means applications reach Bedrock and other AWS services only through **VPC interface endpoints (PrivateLink)** from private subnets, with endpoint policies, IAM conditions and SCPs ensuring no data path goes over the public internet or to unapproved services or regions.

**Drill-down**: endpoints for `bedrock-runtime` (inference), `bedrock` (control plane), `bedrock-agent` / `bedrock-agent-runtime` (KBs, agents), AgentCore endpoints **(verify names)**, `sts`, `kms`, `logs`, `secretsmanager`, `s3` (gateway), `ecr.*`; endpoint policies limiting principals and actions; IAM `aws:SourceVpce` conditions; SCPs denying Bedrock calls not via approved endpoints, from unapproved regions, or using **global** cross-region profiles if residency requires; KB and batch jobs with **VPC configuration** so Bedrock reads your S3 through your network; no NAT on data subnets; egress via Network Firewall with domain allow-lists if any internet calls are needed.

**Bedrock data-use assurances to quote**: prompts and outputs aren't used to train base models, aren't shared with model providers, and providers can't access deployment accounts. Fine-tuned models are private to your account. You control logging.

**Theoretical example: the full path of a prompt.**

```
Analyst ─TLS─► CloudFront+WAF ─TLS─► ALB (public subnet)
   ─► ECS task (private subnet, no NAT)
        ├─► OpenSearch (VPC domain, SG allows only the task SG)
        ├─► bedrock-runtime interface endpoint ─(AWS backbone)─► Bedrock (geo inference profile, e.g. us.)
        ├─► KMS / Secrets / Logs interface endpoints
        └─► S3 gateway endpoint
SCP: deny bedrock:* unless aws:SourceVpce in [vpce-...]; deny regions outside approved list
Result: no hop over the public internet after the ALB; the model provider never sees the data.
```

**Analogy**: a sealed pneumatic-tube system inside the building. Documents travel between departments without ever going out onto the street.

**Traps**: endpoints exist but the app still uses a NAT path for some calls (no `aws:SourceVpce` enforcement); calling a third-party LLM API directly from a "private" app; forgetting KB ingestion and batch-job network config; global inference profiles when contracts require a geography.

### I3. Audit and threat detection: CloudTrail, GuardDuty, Security Hub, Config, Macie

**Definition.** **CloudTrail** records API activity across AWS accounts for audit. **GuardDuty** continuously analyzes logs and runtime signals to detect threats. **Security Hub** aggregates findings and checks posture against standards. **AWS Config** records configuration history and evaluates compliance rules. **Macie** discovers sensitive data in S3.

**Drill-down.**

| Service | Answers the question | Key features |
|---|---|---|
| **CloudTrail** | "Who did what, when, from where?" | Management events (default), **data events** (S3 object reads, Lambda invokes, some Bedrock runtime calls; extra cost), organization trail to a log-archive account, log file validation, CloudTrail Lake for SQL queries |
| **GuardDuty** | "Is something malicious happening?" | Anomalous API calls, credential exfiltration, crypto-mining, S3 protection, EKS/ECS/EC2 runtime monitoring, Lambda network activity, RDS login anomalies |
| **Security Hub** | "What's our overall posture?" | Aggregates GuardDuty/Inspector/Macie/Config findings, CIS / AWS Foundational Best Practices checks |
| **AWS Config** | "Was this resource compliant last Tuesday?" | Configuration timeline, managed rules (e.g. S3 public access blocked, encryption on), conformance packs, auto-remediation |
| **Inspector** | "Are our images and Lambdas vulnerable?" | CVE scanning for ECR, EC2, Lambda |
| **Macie** | "Where is PII in our buckets?" | ML/pattern sensitive-data discovery, automated sampling |

**Theoretical example: an incident timeline.** GuardDuty raises `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`: the ECS task role's credentials were used from an external IP. CloudTrail shows `ListBuckets`, then `GetObject` on the research bucket (data events). The response: revoke active sessions of the role (deny with `aws:TokenIssueTime` condition), rotate, find the root cause (an SSRF in a tool-calling endpoint that reached the metadata endpoint), patch, and enforce the `aws:SourceVpce` condition so stolen credentials fail outside the VPC next time.

**Analogy**: CloudTrail is the building's visitor log. GuardDuty is the security guard watching the cameras. Config is the inspector with a clipboard. Security Hub is the head of security's dashboard. Macie is the auditor who finds sensitive files left on desks.

**Traps**: CloudTrail only in one account or region; no data events on the sensitive buckets; findings with no owner; treating CloudTrail as a prompt log (it isn't).

### I4. AWS WAF and Shield

**Definition.** **AWS WAF** is a web application firewall that filters HTTP(S) requests to CloudFront, ALB, API Gateway, AppSync and Cognito using rules (managed rule groups, rate limits, IP sets, geo, bot control). **AWS Shield** provides DDoS protection: Standard is automatic and free, Advanced is paid with response support and cost protection.

**Drill-down**: web ACLs → rules (priority order) → actions (allow, block, count, CAPTCHA/challenge); **AWS Managed Rules** (Core rule set, Known bad inputs, SQLi, IP reputation, **Bot Control**, Account Takeover Prevention); **rate-based rules** per IP or per custom key (header, e.g. API key, which works as an LLM cost guard); body inspection size limits; logging to S3/CloudWatch/Firehose. LLM-specific: WAF can't understand prompt injection semantically (use Guardrails prompt-attack filters), but it stops abuse, scraping and cost-exhaustion attacks.

**Theoretical example**: a bot hits `/ask` 50 times/second with long prompts, so the bill climbs. A rate-based rule (e.g. 300 requests per 5 min per API key **(assumption)**) blocks it at the edge before it reaches Lambda or Bedrock. A per-tenant token budget in the app is the second layer.

**Analogy**: WAF is the doorman checking IDs and turning away troublemakers. Shield is the riot barrier when a crowd tries to storm the door.

**Traps**: WAF in count mode forever; no rate limits on expensive LLM endpoints; assuming WAF stops prompt injection.

### I5. Tenant isolation and entitlements

**Definition.** Tenant isolation is the set of controls that guarantee one customer's data, and data a user isn't licensed to see, can never be accessed or inferred by another. In GenAI systems this has to hold across storage, retrieval, caches, prompts, logs and model customization.

**Drill-down.**
- **Models**: **silo** (separate resources or accounts per tenant: strongest, costliest), **pool** (shared resources, isolation by tenant ID in data + policy: cheapest, needs rigor), **bridge** (mix, e.g. shared compute, separate indexes or keys for big tenants).
- **Enforcement layers**: identity (JWT → tenant + entitlements, resolved server-side) → IAM ABAC session tags → data stores (DynamoDB `LeadingKeys`, Postgres **RLS**, OpenSearch document-level security or mandatory filters, per-tenant index/alias, S3 prefix + KMS context) → retrieval (filters **always** applied by the server) → caches (scoped keys) → logs (tenant-tagged, access-controlled) → fine-tuning (never mix tenants' confidential data into a shared model).
- **FactSet-style twist**: entitlements are often **content licenses** (a client may license some datasets or broker research but not others). The retrieval filter must reflect the **user's** licenses, not just the tenant.

**Theoretical example: the leak you must prevent.**
User U1 (licensed for dataset A only) asks "What did Broker X say about ACME?" Broker X research is dataset B.
- Wrong design: retrieve top-k from all data, let the LLM "only use what the user can see". The model sees B, may quote it, and the content has leaked.
- Right design: an entitlement service returns `{datasets:[A], tenant:t1}`. The OpenSearch query has a mandatory filter `dataset IN [A] AND tenant IN [t1, public]` added by the server. B chunks are never retrieved, so they can't appear in the prompt or the answer. The semantic cache key includes the entitlement hash. Audit logs record the filter used.
Principle: **authorization happens before the model sees anything.**

**Analogy**: a hotel where each key card only opens your own room, and the room-service menu itself only shows what your booking includes. The waiter (LLM) never even carries other guests' food.

**Traps**: client-supplied tenant IDs; post-filtering the LLM's answer instead of pre-filtering retrieval; a shared semantic cache; prompt logs readable by all engineers; fine-tuning a shared model on one client's confidential data.

### I6. PII protection: Macie, Comprehend, Guardrails, CloudWatch data protection

**Definition.** PII protection in AI pipelines means discovering where personal data lives (**Macie** on S3), detecting and redacting it before indexing or logging (**Comprehend** `DetectPiiEntities`, custom regex), masking it in model inputs and outputs (**Bedrock Guardrails** sensitive information filters), and masking it in logs (**CloudWatch Logs data protection policies**).

| Stage | Tool | Action |
|---|---|---|
| Discover at rest | Macie | Find buckets/objects with PII, then fix or segregate |
| Before indexing | Comprehend PII / regex / Textract + rules | Redact or tokenize before embedding |
| In the LLM path | Guardrails sensitive info filters | Block or mask on input/output |
| In logs | CloudWatch data protection policies | Mask on ingestion, audit unmasking |
| Access | IAM / Lake Formation column grants | Restrict who can see raw PII |

**Theoretical example**: a support transcript contains an account number and a phone number. Ingestion: regex catches the account format, and Comprehend catches the phone and name. Both are replaced with tokens, with the mapping in a KMS-encrypted vault table. Query time: the Guardrail masks any PII the model still produces. Logs: data protection masks emails. Only the compliance role can unmask.

**Analogy**: a black marker applied at every desk the document passes, not just at the final printer.

**Traps**: redacting after embedding; relying on one detector (combine ML + regex); forgetting OCR text from images; logs and traces as PII leaks.

---

### I — Q&A

#### Basic

**Q115. How do you encrypt data at rest and in transit on AWS?**
"At rest: KMS customer-managed keys on every store, including S3 SSE-KMS with Bucket Keys, RDS/Aurora, OpenSearch, DynamoDB, SQS and CloudWatch Logs, and on derived data like vector indexes and caches. In transit: TLS 1.2+ everywhere, ACM certificates on ALB, CloudFront and API Gateway, bucket policies denying non-TLS, TLS to Redis and Postgres, and mTLS for B2B APIs."

**Q116. What's the difference between CloudTrail and CloudWatch?**
"CloudTrail is the audit log of API calls: who did what to which resource, when and from where. CloudWatch is operational monitoring: metrics, application logs, alarms and dashboards. Security investigations start in CloudTrail, performance investigations in CloudWatch."

**Q117. What does GuardDuty do?**
"Managed threat detection. It continuously analyzes CloudTrail, VPC flow logs, DNS logs and runtime signals from EKS, ECS and EC2 to detect things like credential exfiltration, unusual API calls from new locations, crypto-mining, malware and suspicious S3 access, and raises findings I route to Security Hub and on-call."

#### Intermediate

**Q118. How do you guarantee prompts with client data never leave the AWS network?**
"Workloads in private subnets without NAT on the data path. Bedrock Runtime, KMS, STS, Logs and Secrets through interface endpoints with private DNS, S3 through a gateway endpoint. IAM conditions and SCPs denying Bedrock calls not coming through our endpoint, and restricting regions and inference profiles to approved geographies. KB ingestion and batch jobs configured with our VPC. Plus Bedrock's guarantee that inputs aren't used for training or shared with providers."

**Q119. Silo vs pool vs bridge tenancy?**
"Silo gives each tenant dedicated resources or even accounts: strongest isolation and easy per-tenant cost, but expensive and harder to operate at scale. Pool shares everything and isolates by tenant ID enforced in policies and queries: efficient but it needs rigorous enforcement. Bridge mixes them, for example shared compute with per-tenant indexes or KMS keys for large or regulated clients. For financial data I'd use pool for small tenants with strict ABAC and RLS, and silo-like separation for clients who contractually require it."

**Q120. What is AWS WAF used for in front of an LLM API?**
"Blocking common web attacks with managed rule groups, bad IPs and bots, and especially rate-based rules per IP or API key to stop scraping and cost-exhaustion attacks on expensive endpoints. It doesn't understand prompt injection. That's handled by Guardrails prompt-attack filters and by design, like least-privilege tools."

#### Advanced

**Q121. How do you enforce document-level entitlements in RAG?**
"Resolve the user's entitlements server-side from the identity token, like tenant, licensed datasets and groups, then apply them as mandatory filters inside the retrieval query, using OpenSearch document-level security or Postgres RLS where possible, so unauthorized chunks are never retrieved and never reach the prompt. Cache keys include an entitlement hash, logs record the applied filter, and tests assert that a user without access gets zero results for restricted documents."

**Q122. How do you defend tool-using agents against prompt injection from retrieved documents?**
"Treat retrieved content as untrusted data. Least-privilege tools, so the agent's role can't do damage. Read-only tools by default, and human approval for side effects. AgentCore Policy or my own allow-lists on tool parameters. Guardrails prompt-attack filters on inputs and retrieved text. Separating instructions from data in the prompt, and never letting retrieved text choose tools or URLs freely. Plus egress controls so a hijacked agent can't exfiltrate to arbitrary domains."

#### Scenario

**Q123. "Compliance asks: prove who saw what data through the assistant last quarter."**
"Our app logs an audit record per request: end user, tenant, entitlement filter applied, retrieved document IDs, model and request ID. It's written to an Object Lock S3 bucket, encrypted with a CMK. Bedrock invocation logs carry the full prompt and response keyed by request ID, and CloudTrail data events cover S3 reads. Athena joins them by request ID to produce the report. If any link were missing, I'd say so honestly and add it, because the app-level mapping from user to request is the piece teams most often forget."

---

## J. Cost optimization

### J1. Pricing models: On-Demand, Savings Plans, Reserved, Spot

**Definition.** AWS compute can be bought **On-Demand** (pay per second or hour, no commitment), with **Savings Plans** (a 1- or 3-year $/hour spend commitment for discounts), **Reserved Instances / reserved capacity** (commitments for specific services like RDS, ElastiCache, OpenSearch, Redshift), or as **Spot** (spare capacity at deep discounts that AWS can reclaim with 2 minutes' notice).

**Drill-down.**

| Option | Discount (approx., **verify**) | Flexibility | Use for |
|---|---|---|---|
| On-Demand | 0% | Total | Spiky, new, unknown |
| **Compute Savings Plans** | up to ~66% | Any EC2 family/region, **Fargate, Lambda** | Steady baseline across services |
| EC2 Instance Savings Plans | up to ~72% | One family in one region | Stable fleet |
| **SageMaker Savings Plans** | up to ~64% | SageMaker instance usage | Steady endpoints/training |
| Reserved (RDS, ElastiCache, OpenSearch, Redshift) | ~30–60% | Specific engine/size | Always-on databases |
| **Spot** / Fargate Spot | up to ~90% / ~70% | Interruptible | Batch, training with checkpoints, stateless workers |
| Bedrock Provisioned / Reserved tier | Commit-based | Model-specific | Predictable high-volume inference |

**Theoretical example**: a baseline of 20 Fargate tasks 24/7 + spikes to 60. Cover the 20 with a Compute Savings Plan (cheaper and still flexible across Lambda and Fargate) and the spikes on demand. Embedding backfill workers run on Fargate Spot (interruptions are fine because SQS redelivers). GPU training on Spot with checkpoints every 15 minutes.

**Analogy**: On-Demand is a taxi, Savings Plans a monthly transit pass, Reserved a car lease, Spot a standby airline ticket: cheap, but you might get bumped.

**Traps**: committing before right-sizing; Spot for stateful or latency-critical serving without fallback; forgetting Savings Plans don't cover Bedrock tokens.

### J2. Right-sizing and Lambda memory tuning

**Definition.** Right-sizing means matching resource size (instance type, vCPU/memory, Lambda memory, GPU type, endpoint count) to actual measured utilization, so you don't pay for idle headroom or suffer from under-provisioning.

**Drill-down**: **Compute Optimizer** recommendations (EC2, EBS, Lambda, ECS on Fargate, Auto Scaling groups); CloudWatch utilization (CPU, memory, GPU util and memory); Graviton (ARM) for typically ~20% better price-performance on CPU workloads; **Lambda Power Tuning** (a Step Functions tool that runs your function at several memory sizes and plots cost vs time); scheduled scale-down for dev/test and GPU endpoints at night; instance generation upgrades.

**Theoretical example: Lambda memory paradox.** Lambda price is roughly proportional to memory × duration. At 512 MB a CPU-bound parsing function takes 4.0 s, so cost ∝ 0.5 GB × 4.0 s = 2.0 GB-s. At 1,536 MB (3× CPU) it takes 1.2 s, cost ∝ 1.5 × 1.2 = 1.8 GB-s. **Faster and cheaper.** For an I/O-bound Bedrock call that waits 3 s regardless, more memory just costs more, so keep it small. Measure, don't guess.

**Analogy**: hiring the right number of staff per shift. Too many and you pay people to stand around. Too few and customers wait.

**Traps**: sizing GPU endpoints for peak 24/7; over-sized RDS "just in case"; tuning Lambda memory for I/O-bound functions.

### J3. Storage and network costs

**Definition.** Storage and network cost optimization means placing data in the cheapest storage class that meets access needs and avoiding unnecessary paid data transfer paths (NAT processing, cross-AZ, cross-region, internet egress).

**Drill-down**: S3 Intelligent-Tiering and lifecycle rules; delete incomplete multipart uploads and old versions; compress and convert to Parquet; CloudWatch Logs retention and the Infrequent Access class; EBS gp3 instead of gp2; snapshots lifecycle. Network: **S3/DynamoDB gateway endpoints (free)** instead of NAT; interface endpoints cheaper per GB than NAT for heavy AWS-service traffic; keep chatty services in the same AZ where HA allows; CloudFront to cut origin egress; avoid cross-region replication you don't need.

**Theoretical example: the NAT surprise (prices illustrative).** An ingestion fleet pulls 50 TB/month from S3 through a NAT Gateway. NAT data processing at ~$0.045/GB (**illustrative**) ≈ 50,000 GB × $0.045 ≈ **$2,250/month** for nothing. Adding the free S3 gateway endpoint takes that to $0. This is one of the most common "why did the bill jump" causes.

**Analogy**: paying a toll road (NAT) to drive to a building next door that has a free private tunnel (gateway endpoint).

**Traps**: verbose prompt logging into CloudWatch (ingestion cost per GB); infinite log retention; cross-AZ chatter between microservices.

### J4. Bedrock cost levers + a worked cost example

**Definition.** Bedrock cost is driven by **tokens × price per token × model**, plus capacity choices (on-demand, priority, flex, batch, provisioned) and supporting services (embeddings, rerank, guardrails, KB storage, vector store). Optimization means fewer tokens, cheaper models where quality allows, cheaper capacity for tolerant work, and caching.

**Drill-down: levers in order of impact (usually).**
1. **Right model per task**: small or cheap models (e.g. Nova Micro/Lite, Claude Haiku-class) for classification, routing, extraction; big models only for hard reasoning. Use **intelligent prompt routing** or your own router.
2. **Fewer input tokens**: retrieve fewer, better chunks (rerank to the top 5 instead of stuffing 20), compress conversation history (rolling summarization, which you implemented in PTBuddy), shorter system prompts.
3. **Prompt caching** for repeated static prefixes.
4. **Fewer output tokens**: concise formats, sensible `maxTokens`, structured JSON instead of prose for machine consumers.
5. **Semantic / exact caching** of whole answers for repeated questions.
6. **Batch inference / Flex tier** for offline or tolerant work.
7. **Distillation / fine-tuned small model** for very high-volume narrow tasks.
8. **Provisioned / Reserved** only when utilization is high and steady.
9. **Stop waste**: retry storms, runaway agent loops (cap iterations and tokens per request), duplicate calls.

**Theoretical example: costing 1M chat requests per month, step by step (ALL prices are illustrative assumptions, check the Bedrock pricing page).**

Assumptions per request: 8,000 input tokens (system 1,500 + retrieved chunks 5,500 + question/history 1,000), 600 output tokens. Large model: $3.00 / 1M input, $15.00 / 1M output. Small model: $0.25 / 1M input, $1.25 / 1M output. Cache reads at 10% of input price.

| Step | Change | Input cost | Output cost | Total / month |
|---|---|---|---|---|
| 0 | Baseline: large model for everything | 8,000 × 1M × $3/M = $24,000 | 600 × 1M × $15/M = $9,000 | **$33,000** |
| 1 | Rerank → 5 chunks instead of 12: input 5,500 → 2,500, so 5,000 total | $15,000 | $9,000 | **$24,000** |
| 2 | Cache the 1,500-token system prefix (assume 80% hit) | fresh 3,500 + 1,500×(0.2 + 0.8×0.1) ≈ 3,920 → $11,760 | $9,000 | **$20,760** |
| 3 | Concise answers: output 600 → 400 | $11,760 | $6,000 | **$17,760** |
| 4 | Route 60% of simple questions to the small model | 0.4×$11,760 + 0.6×(3,920×1M×$0.25/M=$980) ≈ $4,704 + $588 = $5,292 | 0.4×$6,000 + 0.6×(400×1M×$1.25/M=$500) = $2,400 + $300 = $2,700 | **≈ $7,990** |
| 5 | Semantic cache hit rate 15% (skip the call entirely) | ×0.85 | ×0.85 | **≈ $6,790** |

From $33K to about $6.8K (**~80% lower**) with no capacity commitment. **Every step must be validated on the eval set**, because cutting chunks or routing to a smaller model can hurt quality. Add embeddings, rerank, guardrails and the vector store separately.

**Analogy**: a restaurant cutting food cost by right-sizing portions (tokens), using house wine for casual diners (small model), pre-prepping common sauces (caching), and catering big orders at night (batch).

**Traps**: optimizing cost without a quality gate; ignoring output price (often 4–5× input); runaway agents; counting `maxTokens` as cost; forgetting the cost of retries after throttling.

### J5. Cost visibility: Cost Explorer, Budgets, Anomaly Detection, CUR

**Definition.** **Cost Explorer** analyzes and forecasts spend by service, account, usage type and tag. **AWS Budgets** alerts (or acts) when cost or usage crosses thresholds. **Cost Anomaly Detection** uses ML to flag unusual spend. The **Cost and Usage Report (CUR 2.0 / Data Exports)** delivers line-item billing data to S3 for Athena/QuickSight analysis.

**Drill-down**: activate **cost allocation tags** (`app`, `env`, `tenant`, `team`), use application inference profiles for Bedrock attribution, per-account budgets with SNS/Slack alerts at 50/80/100%, budget actions (apply an SCP or stop instances in dev), anomaly monitors per service and per tag, a weekly cost review, unit metrics (**$ per 1K requests**, **$ per answered question**, **$ per tenant**).

**Theoretical example**: an anomaly monitor on `service=Bedrock` flags +240% on Tuesday. Cost Explorer by usage type shows output tokens of one model. The app metric "OutputTokens by Feature" shows the new "detailed report" feature producing 4,000-token answers. Fix: tighter `maxTokens`, streaming summaries, or batch generation overnight.

**Analogy**: a household budget app with category limits and a text alert when the grocery spend suddenly triples.

**Traps**: tags not activated; budgets only at the account level; no unit-cost metrics (total spend rising may be fine if traffic rose more).

---

### J — Q&A

#### Basic

**Q124. What are Savings Plans and how are they different from Reserved Instances?**
"Savings Plans are a commitment to spend a fixed dollar amount per hour for one or three years in exchange for a discount. Compute Savings Plans apply flexibly across EC2 families, regions, Fargate and Lambda. Reserved Instances commit to a specific instance type or engine, like RDS or ElastiCache nodes. Savings Plans are the usual choice for compute because of the flexibility. Neither covers Bedrock tokens."

**Q125. What is Spot and when do you use it?**
"Spare EC2 capacity at up to about 90% off that AWS can reclaim with a two-minute warning. I use it for interruptible work: batch embedding, training with frequent checkpoints, stateless queue workers, CI runners. Never for the only copy of latency-critical serving."

#### Intermediate

**Q126. How do you reduce Bedrock costs without hurting quality?**
"Measure first: tokens and cost per request by feature. Then: right model per task, with small models for classification and extraction and routing for mixed traffic. Fewer input tokens through reranking and fewer chunks, plus history summarization. Prompt caching for static prefixes. Concise outputs and sensible `maxTokens`. Answer caching for repeated questions. Batch or Flex for offline work. Every change goes through the eval set before rollout, so quality is checked, not assumed."

**Q127. Bedrock on-demand vs provisioned vs batch — when does each pay off?**
"On-demand by default, because I only pay for tokens used. Batch for anything offline, at a large discount, in hours. Provisioned Throughput or the Reserved tier only when traffic is high and steady enough to keep the model units busy most of the time, when I need guaranteed capacity, or when a custom model requires it. I'd compute break-even utilization from real traffic, not peak."

**Q128. How does Lambda memory affect cost?**
"Lambda charges memory times duration, and CPU scales with memory. For CPU-bound functions, more memory often finishes so much faster that the cost goes down. For I/O-bound functions waiting on Bedrock, extra memory just costs more. I use Lambda Power Tuning to find the sweet spot per function."

#### Advanced

**Q129. Walk me through estimating the monthly cost of a RAG chatbot.**
"Start with volume: requests per month and their distribution. Per request, tokens in (system, retrieved chunks, history, question) and out. Multiply by model prices, adjusted for cache hit rate and routing share. Add embedding cost for queries and ingestion, reranker, guardrail text units, the vector store (OCUs or instances), compute (Fargate tasks or Lambda GB-seconds), API Gateway or ALB, logs and NAT/endpoints. Then compute unit cost per request and run sensitivity on the biggest drivers, usually output tokens and chunk count. I'd show it as a table with assumptions labelled, and validate against the first month's CUR."

**Q130. How do you stop runaway agent costs?**
"Hard limits in code: max iterations, max tool calls, max total tokens per request, per user and per tenant per day, enforced in a token-bucket service such as Redis or DynamoDB. Timeouts on every tool. Alarms on cost per request and an anomaly monitor on Bedrock spend. Cheaper models for planning steps, the big model only for final synthesis. And traces to see which loops burn tokens."

#### Scenario

**Q131. "Our AWS bill doubled this month." Walk through it.**
"Cost Explorer: group by service, then usage type and tags, versus last month. If it's Bedrock, break down by model and application inference profile, and check app metrics for which feature's tokens rose: new long prompts, a retry storm, an agent loop, or a backfill done on-demand instead of batch. If it's infrastructure: NAT processing without S3 endpoints, CloudWatch Logs from verbose prompt logging, OpenSearch Serverless OCU scale-up, idle GPU endpoints, forgotten dev resources. Fix the cause, then add Budgets and Anomaly Detection per service and tag, and a cost-per-request metric on the main dashboard."

---

## K. Well-Architected Framework + GenAI Lens

**Definition.** The AWS Well-Architected Framework is AWS's set of design principles and best-practice questions for building secure, reliable, efficient, cost-effective and sustainable systems, organized into **six pillars** and extended by **lenses** for specific workloads, including the **Generative AI Lens**.

**Drill-down: the six pillars, what they mean for an LLM system.**

| Pillar | Core idea | GenAI application |
|---|---|---|
| **Operational Excellence** | Run and improve systems with IaC, observability, runbooks, small reversible changes | Prompt/model versioning, eval gates in CI, canary with quality alarms, traces of agent steps |
| **Security** | Identity, detection, infrastructure and data protection, incident response | Least-privilege IAM, PrivateLink to Bedrock, KMS, entitlement-aware retrieval, Guardrails, prompt-injection defences, audit logs |
| **Reliability** | Recover from failure, scale to demand, manage change | Retries with jitter, cross-region inference, fallback models, queues for bursts, quota headroom, multi-AZ |
| **Performance Efficiency** | Use the right resources efficiently | Right model per task, streaming, prompt caching, tuned retrieval (k, rerank), GPU sizing |
| **Cost Optimization** | Deliver value at lowest cost | Token budgets, routing, batch/flex, caching, Savings Plans, unit-cost metrics |
| **Sustainability** | Minimize environmental impact | Smaller/distilled models, high utilization, avoid idle GPUs, efficient instances (Graviton, Inferentia) |

**Generative AI Lens (2025)** adds GenAI-specific best practices across the lifecycle: scoping the use case, model selection, customization (prompting → RAG → fine-tuning), data and prompt management, **responsible AI** (fairness, explainability, transparency, hallucination controls), evaluation and monitoring of output quality, and agent-specific risks **(verify the lens structure)**.

**Theoretical example: a Well-Architected review of a RAG chatbot, in one breath.**
- *Ops*: Is the prompt versioned and evaluated in CI? → yes, golden set gate.
- *Security*: Can a user retrieve a document they aren't licensed for? → test proves not.
- *Reliability*: What happens when Bedrock throttles? → queue + adaptive retries + cross-region + fallback model.
- *Performance*: What's TTFT at p95? → 1.2 s with caching (**target, assumption**).
- *Cost*: What's the cost per answered question, and is it trending? → dashboard.
- *Sustainability*: Are GPU endpoints idle at night? → scale-down schedule.

**Analogy**: a building inspection with six checklists: structure, fire safety, plumbing, energy efficiency, budget, environmental footprint.

**Traps**: reciting pillar names without examples; forgetting sustainability is the sixth pillar (added 2021); treating Well-Architected as a one-time audit rather than a recurring review.

### K — Q&A

**Q132. (Basic) What are the six pillars of the Well-Architected Framework?**
"Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. Each has design principles and review questions, and there are lenses, like the Generative AI Lens, that apply them to specific workloads."

**Q133. (Intermediate) Apply the Reliability pillar to an LLM application.**
"Expect the model API to fail or throttle. Adaptive retries with jitter, cross-region inference profiles, a fallback model, and a circuit breaker so we degrade gracefully. Queues absorb bursts and offline work moves to batch. Monitor quota headroom and request increases ahead of launches. Run multi-AZ for stateful parts like OpenSearch and Aurora. Timeouts on every external call, idempotent processing, and chaos-style tests that simulate Bedrock throttling."

**Q134. (Advanced) What does the Generative AI Lens add beyond the six pillars?**
"GenAI-specific practices: choosing between prompting, RAG and fine-tuning; model selection and evaluation; prompt and data management; responsible AI concerns like hallucination, bias, transparency and safety controls; ongoing quality monitoring; and the risks of agents with tools. In practice it means treating output quality as a first-class operational metric, with eval sets, gates and alarms, not just latency and errors."

**Q135. (Scenario) "Leadership wants the new assistant reviewed before go-live — what would you check?"**
"A pillar-by-pillar checklist with evidence. Security: entitlement tests, PrivateLink, KMS, Guardrails, pen test. Reliability: load test at expected peak plus 2×, throttling simulation, fallback. Performance: p95 TTFT and total latency targets met. Cost: unit cost estimate and budgets in place. Ops: dashboards, alarms, runbooks, on-call, canary plan, rollback. Quality: eval-set results signed off by domain experts. And a list of known risks with owners."

---

## L. Two architecture walk-throughs

How to present either one in an interview: **requirements → diagram → request/data flow → security → failure handling → scaling → cost → what I'd measure**. Draw the box diagram first, then walk one request through it.

### L1. Serverless RAG chatbot over financial documents

**Definition (what you're building).** A secure, streaming question-answering assistant that lets authenticated analysts ask questions over licensed financial documents (filings, transcripts, research), answers only from entitled sources with citations, and runs mostly on serverless and managed AWS services.

**Requirements to state up front (assumptions to confirm)**: SSO users from client firms; per-user content entitlements; answers with citations; first token in under about 2 s; no data over the public internet; full audit; around 100K questions/day at peak hours (**assumption**).

```
                                     ┌───────────────────────────── AWS account: prod ─────────────────────────────┐
 Analyst browser                     │                                                                              │
   │ SSO (OIDC) -> JWT               │   Public subnets                Private subnets (no NAT on data path)       │
   ▼                                 │  ┌──────────┐                                                                │
 CloudFront + WAF (rate limits, ─────┼─►│   ALB    │──► ECS Fargate "chat-api" (FastAPI, SSE)                       │
  bot control)                       │  └──────────┘      │  1 authN (JWT) + entitlement lookup (DynamoDB/Aurora)  │
                                     │                    │  2 semantic/exact cache check (ElastiCache Valkey)     │
                                     │                    │  3 query rewrite (small model, Bedrock)                │
                                     │                    │  4 hybrid retrieve w/ mandatory filters ──► OpenSearch │
                                     │                    │  5 rerank (Bedrock rerank model)          (VPC domain) │
                                     │                    │  6 converse_stream (Claude/Nova, geo profile,          │
                                     │                    │    prompt cache, Guardrail) ──► bedrock-runtime VPCE   │
                                     │                    │  7 post-check: numbers ⊂ context, citations valid      │
                                     │                    │  8 stream tokens (SSE) + citations                     │
                                     │                    │  9 audit record + metrics (EMF) + trace (ADOT)         │
                                     │                    ▼                                                        │
                                     │   DynamoDB: sessions, chat history (TTL), feedback, audit index             │
                                     │   S3 (KMS, Object Lock): audit logs, Bedrock invocation logs               │
                                     │   VPC endpoints: bedrock-runtime, sts, kms, logs, secretsmanager, ecr, s3 (gw)
                                     └──────────────────────────────────────────────────────────────────────────────┘
```

**Why each choice (say these out loud)**
- **Fargate instead of Lambda for the chat API**: long SSE streams, steady traffic, async Python handles many concurrent I/O-bound requests per task, no cold starts. (Lambda + Function URL / REST streaming is a valid alternative for lower traffic. Mention it.)
- **ALB idle timeout 300 s + SSE heartbeats** so quiet agent steps don't drop the stream.
- **OpenSearch hybrid** because tickers and metric names need BM25. Mandatory server-side entitlement filters.
- **Bedrock via PrivateLink, geo inference profile**: throughput + residency.
- **Guardrails** (PII, denied topics like personalized investment advice, grounding check) + **deterministic numeric post-check**.
- **Prompt caching** on the system prompt and tool definitions. **Small model** for query rewriting and routing.

**Theoretical example: one question traced with timings (illustrative assumptions).**

| t (ms) | Step | Detail |
|---|---|---|
| 0 | Request | "How did ACME's gross margin guidance change between Q2 and Q3 2026 calls?" |
| 40 | Auth | JWT valid, user=ana, tenant=t1, datasets=[transcripts, filings] |
| 45 | Cache | Exact miss, semantic miss (different period from the cached entry) |
| 350 | Rewrite | Small model extracts `{ticker: ACME, periods: [Q2-2026, Q3-2026], topic: gross margin guidance}` |
| 600 | Retrieve | Hybrid, filter `ticker=ACME AND period IN (...) AND dataset IN (...)`, top 30 |
| 850 | Rerank | Top 6 chunks (3 per call) |
| 1,700 | First token | Converse stream with cached prefix |
| 6,500 | Done | ~350 output tokens, 2 citations per claim |
| 6,520 | Post-check | Every % in the answer appears in the cited chunks. Pass |
| 6,540 | Audit | {user, tenant, filter hash, chunk IDs, model, tokens, cost} → DynamoDB + S3 |

**Failure handling**

| Failure | Detection | Handling |
|---|---|---|
| Bedrock throttling | `ThrottlingException`, `InvocationThrottles` alarm | Adaptive retries with jitter → fallback model in same family → friendly "busy" message; priority tier for interactive traffic |
| OpenSearch slow/down | p95 retrieval latency alarm | Timeout at 800 ms → degrade to BM25-only or cached results; multi-AZ domain with replicas |
| Guardrail intervention | `stopReason=guardrail_intervened` | Return a safe message, log the trace for review |
| Grounding/numeric check fails | Post-check | One regeneration with stricter instruction, else answer with "couldn't verify" + sources |
| Task crash mid-stream | ALB 5xx, ECS events | Client auto-retry with same request ID (idempotent); min 2 tasks across AZs |
| Bad deploy | Canary alarms (5xx, grounding failures, feedback) | Automatic rollback |

**Scaling**: ECS service scales on ALB requests per target and active streams. The OpenSearch domain is sized from the vector math (E1) with replicas for read QPS. Bedrock quota planned with the `maxTokens` math (D3). DynamoDB on-demand.

**Cost sketch (structure, not numbers)**: Bedrock tokens (usually the largest line; see the J4 levers) + OpenSearch instances + Fargate tasks + ALB/CloudFront/WAF + ElastiCache + VPC endpoints (per AZ-hour) + logs. Show **$ per answered question** on the dashboard. Fill in real numbers in the interview only if you're given volumes, and say they're estimates.

**Analogy**: a reference librarian at a members-only library. They check your membership card, only pull books from shelves you're allowed to access, read the relevant pages, answer with page references, and a supervisor double-checks every figure before you leave.

---

### L2. High-volume document ingestion and embedding pipeline

**Definition (what you're building).** An event-driven, fault-tolerant pipeline that takes documents as they land in S3 (PDF filings, transcripts, research notes), extracts and chunks them, creates embeddings with Bedrock, and indexes them into OpenSearch, scaling to bursts (e.g. earnings season) while staying within model quotas, keeping costs controlled, and making every step idempotent and auditable.

```
 Producers (vendor feeds, SFTP, internal apps)
        │ PutObject (SSE-KMS)
        ▼
 S3  raw/{source}/{yyyy}/{mm}/{dd}/{docId}.pdf ──(Object Created)──► EventBridge
                                                                      │ rules by suffix/prefix/size
                       ┌──────────────────────────────────────────────┼───────────────────────────┐
                       ▼                                              ▼                           ▼
              SQS  parse-queue (std)                         SQS  large-doc-queue          archive (replay)
              DLQ maxReceive=5                               DLQ maxReceive=3
                       │                                              │
                       ▼                                              ▼
         Lambda "parse-small" (≤ N pages)               ECS Fargate (Spot) "parse-large" workers
           - direct text extraction                       - Textract async for scanned pages
           - Comprehend/regex PII redaction               - tables → markdown, layout → sections
                       └──────────────┬───────────────────────────────┘
                                      ▼
                     S3 clean/{docId}/v{n}/chunks.jsonl  (+ metadata: ticker, period, dataset, entitlement, page)
                                      │  (event)
                                      ▼
                     SQS embed-queue  ──►  ECS Fargate "embedder" workers (fixed concurrency = quota budget)
                                              - batch chunks, Bedrock InvokeModel (embeddings)
                                              - token-bucket limiter shared via ElastiCache/DynamoDB
                                              - adaptive retries + jitter on ThrottlingException
                                      ▼
                     OpenSearch bulk upsert   _id = docId#version#chunkIdx   (idempotent)
                                      ▼
                     DynamoDB doc-status: RECEIVED → PARSED → EMBEDDED → INDEXED (version, counts, errors)
                                      ▼
                     EventBridge "DocumentIndexed" → cache invalidation for that ticker, notifications

 Backfills (millions of docs): Step Functions Distributed Map over an S3 manifest
   → Bedrock BATCH inference for embeddings → bulk index into a NEW index → alias swap
```

**Drill-down: design decisions**
- **EventBridge, not direct S3 → Lambda**: routing by type and size, multiple consumers, **archive + replay** after a parser bug.
- **SQS between every stage**: buffering for bursts, retries, DLQs, independent scaling, back-pressure.
- **Small vs large docs**: Lambda for fast, small docs (cheap, scales instantly). Fargate (Spot) for long OCR jobs beyond Lambda's 15 minutes.
- **Embedder concurrency is set from the quota**, not from the queue depth (see the worked example). The queue absorbs the rest.
- **Idempotency everywhere**: deterministic IDs (`docId#version#chunkIdx`), upserts, conditional status transitions in DynamoDB (`version` check), so redelivery is harmless.
- **Versioning**: a new version of a document deletes or overwrites old chunks by `docId` + version filter (delete-by-query of older versions after the new ones are indexed).
- **Security**: SSE-KMS everywhere, private subnets, VPC endpoints for S3/SQS/Bedrock/Textract/Comprehend/OpenSearch, least-privilege role per stage, PII redaction **before** embedding, entitlement metadata attached at parse time.

**Theoretical example: earnings-season burst, sized step by step (assumptions labelled).**
- Burst: 20,000 documents arrive in 2 hours. Average 60 chunks per doc gives **1.2M chunks**, average 400 tokens each = **480M tokens**.
- Embedding quota (**assumption**): 2,000 requests/min and 3M tokens/min for the embedding model in this account and region. Each request carries 8 chunks (if the model supports batching inputs; otherwise 1).
- Requests needed: 1.2M / 8 = 150,000. At 2,000 RPM, **75 minutes**. Tokens: 480M / 3M TPM = **160 minutes**, so **tokens/min is the binding limit**.
- So: either accept about 2.7 h of indexing lag, request a TPM increase, or route the backlog older than X minutes to **batch inference**. Fresh documents stay on-demand, so the newest filings appear first.
- Worker count: if one worker sustains about 40K tokens/min (**assumption**), 3M / 40K ≈ **75 workers**. Set the ECS max to ~70 to leave headroom for the interactive query-embedding traffic sharing the same quota.

**Failure handling walk-through**

| Failure | What happens | Recovery |
|---|---|---|
| Corrupt/encrypted PDF | Parser throws → message retried 5× → **parse DLQ** | Alarm on DLQ > 0; status=FAILED in DynamoDB with reason; fix or quarantine; **DLQ redrive** |
| Bedrock throttling | Worker gets 429 → adaptive backoff; the token bucket slows all workers | Backlog grows in SQS (by design); `ApproximateAgeOfOldestMessage` alarm if lag > SLO |
| Worker killed (Spot interruption) | Message not deleted → reappears after visibility timeout | Reprocessed; idempotent upsert means no duplicates |
| OpenSearch rejects (429 / cluster busy) | Bulk errors per item | Retry failed items only, with backoff; scale domain or reduce bulk size |
| Parser bug found after a week | Chunks are wrong for affected docs | Fix → **EventBridge replay** of archived events for the window, or re-run from `raw/` via Distributed Map → new version → old chunks removed |
| Embedding model change | Old vectors incompatible | New index v(n+1) via backfill (batch) → dual-write → eval → alias swap |
| Poison message loops | Each receive fails | `maxReceiveCount` caps attempts; DLQ isolates it |

**Observability**: per-stage throughput, error rate, queue depth and **age of oldest message** (lag SLO), DLQ depth, Bedrock tokens and throttles, cost per 1,000 documents, and the document status funnel (received → indexed) from DynamoDB.

**Cost levers**: batch inference for backfills; Fargate Spot for parsers; avoid Textract on digital PDFs; S3 gateway endpoint (no NAT charges); lifecycle `raw/` to IA/Glacier after reprocessing windows; right-size OpenSearch with quantization; compress chunk JSONL.

**Analogy**: a mail-sorting centre. Trucks arrive (S3 uploads), a sorter routes parcels by size (EventBridge), conveyor belts (SQS) feed workstations (workers) at the speed they can handle, damaged parcels go to a special desk (DLQ), every parcel has a tracking number (idempotent ID) so duplicates are caught, and the depot never takes more parcels per minute than the delivery vans (Bedrock quota) can carry.

---

### L — Q&A

**Q136. (Basic) Why put SQS between pipeline stages instead of calling the next step directly?**
"Decoupling and resilience. Each stage scales independently, bursts are buffered instead of overwhelming downstream services like Bedrock, failures are retried automatically with a DLQ for poison messages, and back-pressure is visible as queue depth and age. A direct call chain fails as a whole when any part is slow."

**Q137. (Intermediate) How do you make the ingestion pipeline idempotent?**
"Deterministic IDs for everything: chunk IDs as `docId#version#chunkIndex`, so vector-store writes are upserts. Document status transitions in DynamoDB use conditional writes on version, so an old event can't overwrite a newer state. Side effects like notifications are keyed by an idempotency record with a TTL. Then at-least-once delivery from S3 events, EventBridge and SQS is harmless."

**Q138. (Intermediate) Why Fargate for the chat API but Lambda for small-document parsing?**
"They have different shapes. The chat API holds long streaming connections under steady traffic, so a long-running async service on Fargate is efficient and has no cold starts. Small-document parsing is bursty, short and event-driven, so Lambda scales instantly from zero and costs nothing when idle. Large documents that can exceed 15 minutes go to Fargate workers off the same queue."

**Q139. (Advanced) How do you size embedding workers for a burst?**
"From the quota, not the backlog. Compute total tokens and requests: chunks times tokens per chunk, and chunks divided by inputs per request. Divide by TPM and RPM to see which limit binds and how long the burst takes. Set worker concurrency so the sum stays under the binding limit with headroom for interactive query embeddings, and let SQS hold the rest. If the lag SLO is violated, request a quota increase or send older backlog to batch inference."

**Q140. (Scenario) "A parser bug corrupted table chunks for the last 5 days."**
"Contain, fix, replay. Stop the bad version via a feature flag or a rollback. Fix the parser and add the failing documents to the test suite. Identify affected docs from DynamoDB status and parser-version metadata. Reprocess them: replay EventBridge's archived events for the window, or a Distributed Map over a manifest from `raw/`. Write new chunk versions and then delete the older versions by document ID. Because IDs are deterministic and writes idempotent, it's safe to rerun. Finally, invalidate caches for affected tickers and re-run the eval set."

**Q141. (Scenario) "Design the chatbot so a user can never see a document they're not licensed for — and prove it."**
"Enforcement happens before the model. The server resolves the user's licenses from their identity, never from the request body, and applies them as mandatory filters inside the OpenSearch query, ideally with document-level security tied to the user's role so even a code bug can't widen access. Cache keys include an entitlement hash. The proof: automated tests with synthetic users who lack access, asserting zero restricted chunks are retrieved for targeted queries; audit records of the filter applied on every request; and periodic sampling checks comparing retrieved document IDs against entitlements."

---

## Cheat sheet

**Numbers to know (verify the night before)**

| Thing | Value |
|---|---|
| Lambda max duration / memory / `/tmp` | 15 min / 10,240 MB (up to 6 vCPU) / up to 10 GB |
| Lambda sync payload | 6 MB request/response (streaming larger) |
| Lambda default concurrency | 1,000 per region (soft) |
| SnapStart for Python | 3.12+, published versions, not with provisioned concurrency |
| API Gateway REST timeout | 29 s default; raisable (Regional/private); **15 min with response streaming** (Nov 2025) |
| HTTP API timeout | 30 s hard |
| WebSocket API | 10 min idle, 2 h max connection, 128 KB message |
| ALB idle timeout | 60 s default, up to 4,000 s |
| SQS visibility timeout | default 30 s, max 12 h; ≥ 6× Lambda timeout |
| SQS retention / max message | 1 min–14 d (default 4 d) / 1 MiB (since 2025, verify) |
| SQS long polling | up to 20 s |
| FIFO throughput | 300/s per action, 3,000 batched, more with high-throughput mode |
| Step Functions | Standard ≤ 1 yr, Express ≤ 5 min, Distributed Map ≤ 10,000 parallel children, 256 KB payload |
| Kinesis shard | 1 MB/s or 1,000 rec/s in, 2 MB/s out |
| DynamoDB item / partition throughput | 400 KB / ~3,000 RCU + 1,000 WCU |
| S3 per-prefix rate | ~3,500 writes / 5,500 reads per second |
| S3 Vectors | GA Dec 2025, up to 2B vectors per index, 10K indexes per bucket, no hybrid |
| botocore default read timeout | 60 s (raise for LLMs) |
| Weights memory | ~2 bytes/param (bf16) → 7B ≈ 15 GB, 70B ≈ 140 GB |
| A10G / L4 / L40S / A100 / H100 | 24 / 24 / 48 / 40–80 / 80 GB |

**One-liners**
- **Converse for chat and tools, InvokeModel for embeddings.**
- **Timeout = network, 403 = policy.**
- **Explicit deny always wins. SCPs never grant.**
- **Gateway endpoints (S3, DynamoDB) are free. Always add them.**
- **Authorization happens before the model sees anything.**
- **Queue in front of every model call that isn't interactive.**
- **Concurrency is your throttle; size it from the quota.**
- **`maxTokens` is reserved against TPM, so keep it realistic.**
- **Static prefix first, dynamic last (prompt caching).**
- **Idempotent IDs: `docId#version#chunkIdx`.**
- **Stream to beat the 29-second wall. Use the async job pattern for minutes-long work.**
- **Eval set first, fine-tuning last.**
- **Quality metrics are rollback alarms.**
- **Tag everything; use application inference profiles for per-tenant Bedrock cost.**

**Service picker**

| Question | Answer |
|---|---|
| Managed model API inside AWS | Bedrock (Converse) |
| Own model / custom serving | SageMaker AI LMI (vLLM) or EKS/ECS GPU |
| Managed RAG fast | Bedrock Knowledge Bases |
| Production agent hosting | AgentCore Runtime + Gateway + Memory + Identity + Policy |
| Hybrid vector search at scale | OpenSearch (Faiss HNSW + BM25) |
| Vectors next to relational data | Aurora pgvector |
| Billions of cheap vectors | S3 Vectors |
| Semantic cache | ElastiCache Valkey / MemoryDB vector search |
| Document OCR + tables | Textract (async for PDFs) / Bedrock Data Automation |
| PII redaction | Comprehend + regex; Guardrails in the LLM path; Macie for discovery |
| Orchestrate a document pipeline | Step Functions (Distributed Map) + SQS |
| Event routing from S3 | EventBridge |
| Streaming feed with replay | Kinesis / MSK |
| Chat history, sessions, job status | DynamoDB |
| SQL over the lake | Athena (Parquet + partitions) |
| Fine-grained lake permissions | Lake Formation |
| CI to AWS without keys | GitHub Actions OIDC → IAM role |
| IaC | Terraform (your background) or CDK Python |

---

## Top 20 most likely questions

1. **How would you deploy a RAG chatbot over financial documents on AWS?** → L1 (draw it, trace one request, failure table).
2. **How do you keep client data inside the network when calling an LLM?** → I2 / A2 (PrivateLink, `aws:SourceVpce`, SCPs, no training on data). Q118.
3. **InvokeModel vs Converse, and how does tool use work?** → D2, Q51, Q56.
4. **Bedrock is throttling at peak — what do you do?** → D3, Q72.
5. **How do you stream LLM responses given API Gateway's 29-second limit?** → C1, Q38, Q28.
6. **Lambda vs Fargate vs SageMaker for an AI service?** → B6, Q23, Q29.
7. **Explain IAM roles, policies and least privilege.** → A1, Q2–Q4, Q10.
8. **How do you enforce entitlements so users only see licensed content?** → I5, Q121, Q141.
9. **Which vector store would you choose on AWS and why?** → E8, Q79–Q81.
10. **Explain HNSW and hybrid search.** → E1, Q76–Q78.
11. **Design a high-volume ingestion and embedding pipeline with failure handling.** → L2, Q137, Q139.
12. **SQS visibility timeout, DLQ, idempotency.** → C3, Q39, Q44, Q47.
13. **How do you monitor an LLM application (latency, cost, quality)?** → G1–G4, Q101.
14. **How do you track and reduce Bedrock cost?** → G4, J4, Q126.
15. **The AWS bill doubled — how do you investigate?** → Q104 / Q131.
16. **CI/CD for an AI service: GitHub Actions OIDC, ECR, canary, eval gates.** → H1–H3, Q109, Q112.
17. **Terraform vs CDK vs CloudFormation, and how do you manage state?** → H4, Q107, Q111.
18. **Bedrock Knowledge Bases vs a custom RAG stack?** → D7, Q65.
19. **How would you host a LangGraph agent in production on AWS (AgentCore)?** → D8, Q66–Q67.
20. **How do you prevent hallucinated numbers in financial answers?** → D6, Q73 (retrieval → tools → grounding check → numeric post-check).

**Bonus, if they probe your experience**: "Tell me about your SageMaker Qwen 2.5 7B deployment": B4 memory math + Q71 + `[your example]`. "Tell me about your AWS serverless work": Kollect AI (Lambda, Pinpoint, Twilio, load testing) + PTBuddy (S3 presigned URLs, CloudFront, RDS, CloudWatch).

---

## Things to verify before the interview

These change often. Check the AWS docs or What's New the day before, and if asked, say "last I checked…".

- Current Claude / Nova model IDs on Bedrock and which support Converse tool use, streaming tool use, prompt caching (min tokens, TTL options), batch, and intelligent prompt routing.
- Nova 2 family GA status (Lite GA Dec 2025; Pro / Sonic / Omni status) and Nova embeddings.
- Bedrock service tiers parameter shape (`serviceTier`) and which models support Priority/Flex.
- Output-token burndown multiplier for quota on newer Claude models.
- Batch inference discount and job quotas (min/max records).
- Cross-region inference: global profile pricing and data-residency wording.
- AgentCore: which services are GA (Runtime, Gateway, Memory, Identity, Code Interpreter, Browser, Observability, Policy (GA early 2026), Evaluations), max session duration.
- S3 Vectors limits (metadata sizes, write throughput, latency) and the OpenSearch integration.
- Knowledge Bases: current vector store list, hybrid support per store, GraphRAG (Neptune Analytics), structured retrieval.
- Lambda: async payload (1 MB?), streaming limits, Python streaming support, durable functions and Managed Instances regions.
- API Gateway: max raisable REST integration timeout; WebSocket WAF support.
- SQS max message size (1 MiB since 2025).
- ECS native blue/green and canary/linear deployment support.
- SageMaker Python SDK v3 API changes; LMI container latest version; real-time endpoint payload/timeout limits.
- Terraform AWS provider major version and S3-native state locking.
- Comprehend retired features; Amazon Q Business / Quick Suite naming.
- CloudWatch generative AI observability naming and features.
- Pricing figures used in worked examples are **illustrative only**. Never quote them as real prices.

*Sources used to verify late-2025/2026 items: AWS What's New and docs pages for AgentCore GA (Oct 2025) and Policy GA (Mar 2026), S3 Vectors GA (Dec 2025), API Gateway REST response streaming (Nov 2025), API Gateway integration timeout increase (Jun 2024), Lambda SnapStart for Python, Lambda durable functions and Managed Instances (re:Invent 2025), Bedrock service tiers (Nov 2025), Bedrock prompt caching and intelligent prompt routing GA (Apr 2025), Nova 2 Lite model card, Bedrock Responses API / Mantle endpoints (Dec 2025).*
