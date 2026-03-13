# AWS Certified AI Practitioner (AIF-C01) Study Guide

> **Comprehensive review of key concepts, exam tips, decision trees, and important facts for the AIF-C01 exam**

---

## 📚 TABLE OF CONTENTS

1. [Key AI/ML Concepts](#1-key-ai--ml-concepts)
2. [Amazon Bedrock](#2-amazon-bedrock)
3. [Amazon Q](#3-amazon-q)
4. [Prompt Engineering](#4-prompt-engineering)
5. [AWS Managed AI Services](#5-aws-managed-ai-services)
6. [Amazon SageMaker](#6-amazon-sagemaker)
7. [AI Challenges & Responsibilities](#7-ai-challenges--responsibilities)
8. [AWS Security Services](#8-aws-security-services)
9. [Exam Tips & Decision Trees](#9-exam-tips---decision-trees)
10. [Quick Reference](#10-quick-reference)

---

## 1. KEY AI/ML CONCEPTS

### 🔷 AI/ML Hierarchy
```
AI (Artificial Intelligence)
    └── ML (Machine Learning)
            └── Deep Learning
                    └── Generative AI (GenAI)
```

### 🔷 Important Terms to Remember
| Term | Full Name | Use Case | Exam Note |
|------|-----------|----------|-----------|
| **GPT** | Generative Pre-trained Transformer | Generate human text/code | Language models |
| **BERT** | Bidirectional Encoder Representations from Transformers | Language/translation | Bidirectional = 2 directions |
| **RNN** | Recurrent Neural Network | Sequential data (time series, text) | Speech recognition |
| **ResNet** | Residual Network | Image recognition, object detection | Images |
| **SVM** | Support Vector Machine | Classification/regression | Classic ML |
| **WaveNet** | - | Raw audio generation, speech synthesis | Audio |
| **GAN** | Generative Adversarial Network | Data augmentation, synthetic data | Create fake data |
| **XGBoost** | eXtreme Gradient Boosting | Regression/classification | Gradient boosting |

> **🎯 EXAM TIP**: 
> - GAN = **data augmentation**
> - ResNet = **images**
> - WaveNet = **audio**
> - GPT/BERT = **language**
> - RNN = **sequential data** (time series, text)

### 🔷 Types of Training Data
| Type | Description | Use Case |
|------|-------------|----------|
| **Labeled Data** | Input + Output labels | Supervised Learning |
| **Unlabeled Data** | Input features ONLY | Unsupervised Learning |

### 🔷 ML Approaches
| Approach | Data Type | Labels | Use Case | Examples |
|----------|-----------|--------|----------|----------|
| **Supervised** | Labeled | Required | Classification, Regression | Spam detection, price prediction |
| **Unsupervised** | Unlabeled | Not needed | Clustering, Anomaly | Customer segmentation, fraud |
| **Semi-Supervised** | Mixed | Few needed | Large unlabeled datasets | Image classification |
| **Self-Supervised** | Unlabeled | Auto-generated | Pre-training foundation models | GPT, BERT pretraining |
| **Reinforcement** | Environment | Rewards | Decision making | Gaming, robotics |

### 🔷 Model Fit: Bias-Variance Tradeoff
```
Underfitting: High Bias, Low Variance → Poor training & test performance
Overfitting: Low Bias, High Variance → Excellent training, poor test performance
Balanced: Low Bias, Low Variance → Good training & test performance ✅
```

### 🔷 Evaluation Metrics
| Metric | Formula | Focus | Use Case |
|--------|---------|-------|----------|
| **Accuracy** | (TP+TN)/Total | Overall correctness | Balanced data |
| **Precision** | TP/(TP+FP) | False positives | Spam detection |
| **Recall** | TP/(TP+FN) | False negatives | Medical diagnosis |
| **F1 Score** | 2×P×R/(P+R) | Balance P and R | Imbalanced data |
| **ROC AUC** | Area under ROC | Classification quality | Model comparison |

> **🎯 EXAM TIP**: 
> - **Precision** = "Don't mark innocent as guilty" → Spam filter
> - **Recall** = "Don't miss the criminals" → Cancer detection, fraud

### 🔷 Reinforcement Learning from Human Feedback (RLHF)
```
Step 1: Human prompts → Ideal responses
Step 2: Supervised fine-tuning of base LLM
Step 3: Build reward model from human rankings
Step 4: Optimize LLM with RL using reward model
```

> **🎯 EXAM TIP**: RLHF is CRITICAL to make LLMs more helpful and aligned with human needs

### 🔷 When NOT to Use ML
Deterministic problems with exact solutions - write code instead of using ML!
- Example: Probability calculation from a deck of cards
- Look for: Exact mathematical solution exists, well-defined rules, deterministic answers required

---

## 2. AMAZON BEDROCK

### 🔷 Overview
- **Fully Managed**: No infrastructure management
- **Unified API**: One API for all models
- **Pay-per-use**: Only pay for what you use
- **Data Privacy**: Data never leaves your account
- **Security & Governance**: IAM, VPC, Encryption

### 🔷 Key Features
1. **Playground** - Test models with prompts
2. **Fine-tuning** - Customize models with your data
3. **RAG / Knowledge Bases** - Connect to external data
4. **Agents** - Perform multi-step tasks
5. **Guardrails** - Control content
6. **FM Evaluation** - Assess model performance

### 🔷 RAG (Retrieval Augmented Generation)
```
User Query → Search KB → Retrieve Docs → Augment Prompt → FM → Generate Response
```

### 🔷 Agents = Model + Action Groups + Knowledge Bases
- **Model**: Answers questions
- **Agent**: Thinks + Acts + Impacts systems
- **Capabilities**: Multi-step tasks, API integration, database operations, infrastructure

### 🔷 Guardrails
- **Content Filters**: Block inappropriate content
- **Topic Restrictions**: Block responses on certain topics
- **PII Protection**: Mask/remove personally identifiable information
- **Contextual Grounding**: Detect hallucinations

### 🔷 Fine-tuning Methods
| Method | Data Type | Purpose |
|--------|-----------|---------|
| **Prompt Engineering** | - | Adjust output without cost |
| **RAG** | External | Add knowledge, don't change weights |
| **Instruction Fine-tuning** | Labeled (prompt-response) | Change behavior/style |
| **Continued Pre-training** | Unlabeled | Domain adaptation |
| **Reinforcement Fine-tuning** | Rewards | Optimize specific tasks |

### 🔷 Pricing Models
| Model | Description | Use Case |
|-------|-------------|----------|
| **On-Demand** | Pay-per-token, no commitment | Unpredictable workload |
| **Batch Mode** | Async, up to 50% discount | Offline processing |
| **Provisioned Throughput** | Reserved capacity | Consistent performance, fine-tuned models |

> **🎯 EXAM TIP**: 
> - Fine-tuned models **REQUIRE** Provisioned Throughput
> - Cost optimization: Reduce tokens (shorter prompts/outputs)
> - 1 token ≈ 4 characters (English)

### 🔷 Decision Trees
#### Solution Selection Tree
```
Need AI to generate content?
│
├─ YES ↓
│
├─ Need external data connection?
│  ├─ YES → RAG / Knowledge Bases
│  │     └─ Vector DB: OpenSearch, Aurora, DocumentDB, Neptune
│  │
│  └─ NO ↓
│
├─ Need model to perform actions?
│  ├─ YES → Agents
│  │     └─ Action Groups: API / Lambda
│  │
│  └─ NO ↓
│
├─ Need content control?
│  ├─ YES → Guardrails
│  │         └─ Content filters, PII, Topics
│  │
│  └─ NO → Foundation Model (Playground)
│
└─ Need model customization?
   ├─ YES → Fine-tuning
   │        ├─ Labeled data → Instruction-based
   │        └─ Unlabeled data → Continued Pre-training
   │
   └─ NO → Use base model
```

#### Fine-tuning Selection Tree
```
Need to customize model?
│
├─ YES ↓
│
├─ Have labeled data (prompt-response)?
│  ├─ YES → Instruction-based Fine-tuning
│  │        └─ Change behavior/style, tone
│  │
│  └─ NO (unlabeled data) ↓
│     └─ Continued Pre-training
│        └─ Domain adaptation
│
└─ NO → Prompt Engineering or RAG
```

---

## 3. AMAZON Q

### 🔷 Amazon Q Versions
| Version | Purpose | Internal Data | Code Generation | Plugins | Data Connectors | Authentication |
|---------|---------|---------------|-----------------|---------|-----------------|----------------|
| **Q Business** | Enterprise assistant | ✅ Yes | ❌ | ✅ Jira, Salesforce... | ✅ 40+ sources | IAM Identity Center |
| **Q Developer** | Developer productivity | ✅ (AWS accounts) | ✅ | ❌ | ❌ | AWS IAM |
| **Q Apps** | No-code apps | ✅ Yes | ❌ | ✅ | ✅ | IAM |
| **PartyRock** | Playground (NOT real service) | ❌ No | ❌ | ❌ | ❌ | None |

### 🔷 Amazon Q Business
- Built on Amazon Bedrock (but you CAN'T select models)
- 40+ enterprise data connectors (S3, RDS, Salesforce, SharePoint, etc.)
- Plugins: Jira, ServiceNow, Salesforce (can CREATE/MODIFY/DELETE data)
- Authentication: IAM Identity Center
- Admin Controls = Guardrails (blocked topics, internal only, PII protection, content filters)

### 🔷 Amazon Q Developer
- **AWS Account Assistant**: List resources, suggest CLI, analyze costs, troubleshooting
- **AI Code Companion**: Code generation, completion, security scan, debugging, documentation, project bootstrap
- Specialized for AWS (unlike general tools like GitHub Copilot)

### 🔷 Amazon Q Apps
- No-code app builder using natural language
- Based on company data
- Integrates with enterprise apps via plugins

### 🔷 PartyRock
- GenAI app playground (NOT a real AWS service)
- Powered by Amazon Bedrock
- No AWS account required
- Similar interface to Q Apps

### 🔷 Decision Tree: Choose Amazon Q Version
```
Need GenAI assistant?
│
├─ For internal employees?
│  ├─ Create app without code?
│  │  └─ Amazon Q Apps
│  │
│  ├─ Use internal data?
│  │  └─ Amazon Q Business
│  │      └─ + Data Connectors + Plugins
│  │
│  └─ Chat interface?
│     └─ Amazon Q Business (Web App)
│
├─ For developers?
│  ├─ Code assistance?
│  │  └─ Amazon Q Developer (Code Companion)
│  │
│  └─ AWS account management?
│     └─ Amazon Q Developer (AWS Assistant)
│
├─ Experiment/practice?
│  └─ PartyRock (playground)
│
└─ In AWS services?
   ├─ QuickSight dashboards?
   │  └─ Amazon Q for QuickSight
   │
   ├─ EC2 instance selection?
   │  └─ Amazon Q for EC2
   │
   └─ Slack/Teams integration?
      └─ Amazon Q for Chatbot
```

> **🎯 EXAM TIP**: 
> - Q Business = Enterprise (Internal data, connectors)
> - Q Developer = Developers (Code + AWS management)
> - Q Apps = No-code app builder
> - PartyRock = Playground (NOT real service)
> - All use Bedrock underneath

---

## 4. PROMPT ENGINEERING

### 🔷 Prompt Structure (4 Components)
```
1. INSTRUCTIONS → What task to perform & how
2. CONTEXT → Background information
3. INPUT DATA → Data to process (question, text to summarize)
4. OUTPUT INDICATOR → Desired output format/length
```

### 🔷 Prompting Techniques
| Technique | Examples? | Use Case |
|-----------|-----------|----------|
| **Zero-shot** | ❌ | Simple tasks, strong model |
| **One-shot** | ✅ 1 | Basic format guidance |
| **Few-shot** | ✅ 2-3 | Specific format/structure |
| **Chain of Thought** | ✅/❌ | Complex reasoning ("Think step by step") |
| **Negative Prompting** | ✅/❌ | Avoid unwanted content |
| **RAG** | External | Up-to-date information |

### 🔷 Prompt Parameters
| Parameter | Range | Low Value | High Value | Affects Latency? |
|-----------|-------|-----------|------------|-----------------|
| **Temperature** | 0-1 | Focused/repetitive | Creative/diverse | ❌ No |
| **Top P** | 0-1 | Coherent (25%) | Diverse (99%) | ❌ No |
| **Top K** | Integer | Limited tokens | Diverse tokens | ❌ No |
| **Max Length** | Tokens | Short | Long | ✅ Yes |
| **Input Tokens** | - | Short | Long | ✅ Yes |

> **🎯 EXAM TIP**: Temperature, Top P, Top K do NOT affect latency! Only tokens (input/output) and model size affect latency.

### 🔷 Temperature Guidelines
- **Low (0.0-0.3)**: Factual, accurate, less hallucination
- **Medium (0.4-0.6)**: Balanced
- **High (0.7-1.0)**: Creative, diverse, interesting
- **Code/Math**: Low (0.0-0.2)

### 🔷 Prompt Templates
```
[INSTRUCTIONS]

Context: {context_placeholder}

Input: {input_placeholder}

Output Format: {output_format_placeholder}
```

> **🎯 EXAM TIP**: Protect against prompt injection by adding explicit instructions to ignore unrelated content.

---

## 5. AWS MANAGED AI SERVICES

### 🔷 Service Identification Keywords
| Keyword/Scenario | Service |
|-----------------|---------|
| Text analysis, sentiment, NER | Comprehend |
| Language translation | Translate |
| Speech to text | Transcribe |
| Text to speech | Polly |
| Image/Video analysis | Rekognition |
| Extract text from documents | Textract |
| Build chatbots | Lex |
| Enterprise search | Kendra |
| Recommendations | Personalize |
| Time-series forecasting | Forecast |
| Human review of ML | A2I |
| Crowdsourcing | Mechanical Turk |
| Learn RL | DeepRacer |
| Medical speech-to-text | Transcribe Medical |
| Medical NLP | Comprehend Medical |
| Training with custom chips | Trainium (Trn1) |
| Inference with custom chips | Inferentia (Inf1/Inf2) |

### 🔷 Key Service Facts
- **Comprehend** = NLP, sentiment, NER
- **Translate** = Language localization
- **Transcribe** = Speech-to-text, PII removal, toxicity detection
- **Polly** = Text-to-speech, SSML, lexicons
- **Rekognition** = Images, faces, labels, moderation, Face Liveness
- **Textract** = Extract text from scanned documents, PDFs, images
- **Lex** = Chatbots, intents, slots, Lambda integration
- **Kendra** = Document search, natural language queries
- **Personalize** = Recommendations (NOT forecasting)
- **Forecast** = Time-series forecasting (NOT recommendations)
- **A2I** = Human review workflow for low-confidence predictions
- **Medical services** = HIPAA compliance
- **Trainium** = Training (50% cost reduction vs GPU)
- **Inferentia** = Inference (4x throughput, 70% cost reduction vs GPU)

### 🔷 Personalize vs Forecast
| Feature | Personalize | Forecast |
|---------|-------------|----------|
| **Purpose** | Recommendations | Time-series forecasting |
| **Input** | User behavior, preferences | Historical time-series data |
| **Output** | Personalized items | Future values |
| **Use case** | Product recommendations | Demand planning |
| **Recipes** | USER_PERSONALIZATION | ARIMA, DeepAR+ |
| **NOT** | Forecasting | Recommendations |

### 🔷 Hardware for AI
| Chip | Purpose | Instance | Benefit |
|------|---------|----------|---------|
| **GPU (P/G)** | General ML | P3, P4, G4 | Versatile |
| **Trainium** | Training | Trn1 | 50% cost reduction |
| **Inferentia** | Inference | Inf1, Inf2 | 4x throughput, 70% cost reduction |

> **🎯 EXAM TIP**: Trainium = Training, Inferentia = Inference

---

## 6. AMAZON SAGEMAKER

### 🔷 Overview
- Fully managed ML service for developers & data scientists
- Build, train, deploy ML models
- One-stop platform for ML
- Built-in algorithms
- Automatic Model Tuning (AMT)
- Multiple deployment options

### 🔷 ML Workflow
```
Data Collection → Prepare Data → Build Model → Train → Tune → Deploy → Monitor
      ↓                ↓              ↓         ↓       ↓        ↓         ↓
   S3, DB       Data Wrangler    Studio    Training   AMT    Endpoints   Monitor
```

### 🔷 Key Tools
| Tool | Purpose | Key Feature |
|------|---------|-------------|
| **Data Wrangler** | Data preparation | Transformation, visualization |
| **Feature Store** | Feature storage | Reuse across models |
| **Clarify** | Model evaluation | Compare models, bias detection, explainability |
| **Ground Truth** | Data labeling | Human annotation, RLHF |
| **Model Cards** | Documentation | Model info |
| **Model Dashboard** | Overview | All models in one place |
| **Model Registry** | Versioning | Approval workflow |
| **Model Monitor** | Monitoring | Drift detection |
| **Pipelines** | Automation | CI/CD for ML |
| **Role Manager** | Access control | Permissions |

### 🔷 Deployment Types
| Type | Latency | Payload | Max Time | Use Case |
|------|---------|---------|----------|----------|
| **Real-Time** | Low | <6MB | 60s | Immediate response (chatbots) |
| **Serverless** | Low* | <6MB | 60s | No infrastructure, sporadic traffic |
| **Asynchronous** | Near real-time | <1GB | 1 hour | Large files, near real-time |
| **Batch Transform** | High | Unlimited | 1 hour | Batch predictions, offline processing |

> *Serverless may have cold start

### 🔷 Decision Tree: Deployment Selection
```
Need to deploy model?
│
├─ Need immediate response?
│  │
│  ├─ Payload < 6MB?
│  │  ├─ Don't want to manage infrastructure?
│  │  │  └─ Serverless (cold start possible)
│  │  │
│  │  └─ Want CPU/GPU control?
│  │     └─ Real-Time
│  │
│  └─ Payload > 1GB?
│     └─ Asynchronous (near real-time)
│
└─ Need multiple predictions at once?
   └─ Batch Transform
```

### 🔷 Decision Tree: Tool Selection
```
Need to do what?
│
├─ Prepare data?
│  └─ Data Wrangler
│
├─ Store features?
│  └─ Feature Store
│
├─ Evaluate models?
│  ├─ Compare models → Clarify
│  ├─ Explain predictions → Clarify
│  └─ Detect bias → Clarify
│
├─ Label data?
│  └─ Ground Truth
│
├─ Governance?
│  ├─ Document → Model Cards
│  ├─ Monitor → Model Dashboard/Monitor
│  ├─ Version → Model Registry
│  └─ Automate → Pipelines
│
└─ Tune hyperparameters?
   └─ Automatic Model Tuning (AMT)
```

> **🎯 EXAM TIP**: 
> - SageMaker Studio = Central IDE for ML
> - AMT = Automatic hyperparameter tuning
> - Data Wrangler = Data transformation
> - Feature Store = Central feature repository
> - Clarify = Model evaluation, bias, explainability
> - Ground Truth = Human labeling, RLHF
> - Model Cards = Model documentation
> - Model Registry = Model versioning, approval
> - Model Monitor = Production monitoring, drift detection
> - Pipelines = ML CI/CD
> - 4 deployment types: Real-time, Serverless, Asynchronous, Batch
> - Serverless = No infra management + cold start possible
> - Asynchronous = Large payload up to 1GB
> - Batch Transform = Multiple predictions, high latency

---

## 7. AI CHALLENGES & RESPONSIBILITIES

### 🔷 Responsible AI: 8 Dimensions
1. **Fairness** - Promote inclusion, prevent discrimination
2. **Explainability** - Understand how AI makes decisions
3. **Privacy & Security** - Individuals control their data
4. **Transparency** - Clear about how it works
5. **Veracity & Robustness** - Trustworthy in all situations
6. **Governance** - Oversight and accountability
7. **Safety** - Safe for individuals and society
8. **Controllability** - Align model with human values

### 🔷 AWS Services for Responsible AI
| Service | Function |
|---------|----------|
| **Amazon Bedrock Guardrails** | Filter content, redact PII, block unwanted topics |
| **SageMaker Clarify** | Detect bias, foundational model evaluation |
| **SageMaker Data Wrangler** | Augment data - balance datasets, fix bias |
| **SageMaker Model Monitor** | Quality analysis in production |
| **Amazon Augmented AI (A2I)** | Human review for low-confidence predictions |
| **SageMaker Role Manager** | Security at user level |
| **SageMaker Model Cards** | Documentation of models |
| **SageMaker Model Dashboard** | View all deployed models |
| **AWS AI Service Cards** | Documentation for services (Textract, Rekognition, etc.) |

### 🔷 GenAI Challenges
| Challenge | Description | Mitigation |
|-----------|-------------|------------|
| **Toxicity** | Offensive/inappropriate content | Curate training data, use guardrails |
| **Hallucinations** | Plausible but incorrect answers | User education, verification, mark as unverified |
| **Plagiarism** | AI-generated as human work | AI detection tools |
| **Poisoning** | Malicious data in training | Data validation, careful curation |
| **Prompt Injection** | Manipulate prompts for harmful output | Guardrails, input validation |
| **Jailbreaking** | Bypass safety constraints | Continuous model updates |
| **Prompt Leaking** | Expose confidential prompts | Prompt protection mechanisms |

### 🔷 Interpretability vs Explainability
| Aspect | Interpretability | Explainability |
|--------|-----------------|----------------|
| **Definition** | Human can understand cause of decision | Understand nature/behavior without full understanding |
| **Question Answered** | "Why did this happen?" | "How did the model reach this conclusion?" |
| **Examples** | Decision Tree, Linear Regression | Partial Dependence Plots, LIME, SHAP |
| **Model Complexity** | Low (simple models) | High (can apply to complex models) |
| **Trade-off** | Lower performance | Higher performance, lower transparency |

### 🔷 MLOps Principles
- **Version Control**: Data, Code, Models
- **Automation**: Data ingestion, pre-processing, training
- **Continuous Integration (CI)**: Test models consistently
- **Continuous Delivery (CD)**: Deliver models to production
- **Continuous Retraining**: New data or user feedback
- **Continuous Monitoring**: Detect bias drift, satisfaction issues

### 🔷 GenAI Security Scoping Matrix (5 Levels)
| Scope | Description | Ownership Level | Examples |
|-------|-------------|-----------------|----------|
| **Consumer App** | Using public GenAI services | Very Low | ChatGPT, Midjourney |
| **Enterprise App** | Using SaaS GenAI features | Low | Salesforce Einstein GPT, Amazon Q Developer |
| **Pre-trained Model** | Building on pre-trained models | Medium | Amazon Bedrock base models |
| **Fine-tuned Model** | Fine-tuning with own data | High | Amazon Bedrock customized models, SageMaker JumpStart |
| **Self-trained Model** | Training from scratch | Very High | Using SageMaker to train own model |

> **🎯 EXAM TIP**: Higher ownership = More security responsibilities

---

## 8. AWS SECURITY SERVICES

### 🔷 Key Security Services
| Service | Purpose | Key Feature |
|---------|---------|-------------|
| **IAM** | Identity & Access Management | Users, Roles, Policies, Roles (Free) |
| **CloudTrail** | API Auditing | Event history (~$2/100k events) |
| **Config** | Configuration Tracking | Compliance rules (~$0.003/config item) |
| **Inspector** | Vulnerability Scanning | EC2, ECR, Lambda (Pay per assessment) |
| **Macie** | PII Detection | S3 data discovery (Pay per scan) |
| **Artifact** | Compliance Documentation | Reports download (Free) |
| **Trusted Advisor** | Account Assessment | 5 categories (Varies by plan) |
| **Audit Manager** | Continuous Audit | Evidence collection, control reviews |

### 🔷 IAM Key Points
- **Global Service** (no region)
- **Least Privilege Principle**: Grant only minimum necessary permissions
- **Root User**: Only for initial setup, not daily use
- **IAM Users**: Represent individuals with username, password, access keys
- **IAM Groups**: Collection of users with same function (best practice: attach policies to groups)
- **IAM Policies**: JSON documents defining Allow/Deny permissions
- **IAM Roles**: Permissions for AWS services or cross-account access

### 🔷 EC2 vs Lambda
```
Need physical server / long-running?
├─ YES → EC2
│  ├─ Full OS control
│  ├─ Persistent storage
│  └─ Long-running processes
│
└─ NO (serverless, event-driven)?
   └─ Lambda
      ├─ Short executions (<15 min)
      ├─ Automatic scaling
      └─ Pay per use
```

### 🔷 VPC Endpoints
```
Need to access AWS services privately?
│
├─ S3 or DynamoDB?
│  └─ Gateway Endpoint (FREE)
│
└─ Other AWS services?
   └─ Interface Endpoint (PrivateLink)
      └─ E.g., Bedrock, SageMaker, Comprehend...
```

### 🔷 Common Exam Scenarios
| Scenario | Answer |
|----------|--------|
| Need to know who deleted a resource? | CloudTrail |
| Need to check if security groups have SSH open? | AWS Config (restricted-ssh rule) |
| Need to detect PII in S3 buckets? | Amazon Macie |
| Need to scan vulnerabilities in EC2? | Amazon Inspector |
| Need to access Bedrock privately from private subnet? | VPC Endpoint (PrivateLink) |
| Need to download ISO certification reports? | AWS Artifact |
| Need to prepare for audit (GDPR, HIPAA)? | AWS Audit Manager |
| Need account assessment recommendations? | AWS Trusted Advisor |

---

## 9. EXAM TIPS & DECISION TREES

### 🔷 Key Points to Remember
1. **Hierarchy**: AI → ML → Deep Learning → GenAI
2. **GAN** = data augmentation (create fake data)
3. **ResNet** = images
4. **WaveNet** = audio
5. **RNN** = sequential data (time series, text)
6. **RLHF**: Human feedback → Reward model → Optimize LLM
7. **Overfitting** = High Variance (training good, test bad)
8. **Underfitting** = High Bias (training bad)
9. **Precision** = low false positives (spam filter)
10. **Recall** = low false negatives (cancer detection)
11. **Edge** = SLMs only, low latency, offline
12. **Deterministic problems** = Write code, not ML
13. **Hyperparameters** (set before training): Learning rate, batch size, epochs
14. **ML Project** is iterative: Loop back for more data/features
15. **"Garbage in, garbage out"** = Bad data = Bad model

### 🔷 Common Exam Question Patterns
| Question Type | Answer Pattern |
|---------------|----------------|
| "When NOT to use ML" | Deterministic, exact solution exists |
| "Which metric for spam?" | Precision (low FP) |
| "Which metric for cancer?" | Recall (low FN) |
| "Overfitting solution?" | More training data (primary answer) |
| "Edge device limitation?" | SLMs only, limited compute |
| "GAN use case?" | Data augmentation |
| "RLHF purpose?" | Align model with human preferences |
| "Fine-tuned model pricing?" | Provisioned Throughput (required) |
| "Cost optimization without changing model?" | Reduce tokens (shorter prompts/outputs) |
| "Does temperature affect latency?" | No (only tokens and model size affect latency) |

### 🔷 Quick Reference: Most Important Concepts
```
💡 QUAN TRỌNG NHẤT TRONG BEDROCK:
  1. Token = Cost (Input + Output)
  2. RAG ≠ Fine-tuning
  3. Agents = Actions
  4. Guardrails = Safety
  5. Provisioned = Fine-tuned models

💡 QUAN TRỌNG NHẤT TRONG AMAZON Q:
  1. Q Business = Enterprise (Internal data, connectors)
  2. Q Developer = Developers (Code + AWS management)
  3. Q Apps = No-code app builder
  4. PartyRock = Playground (NOT real service)
  5. All use Bedrock underneath

💡 QUAN TRỌNG NHẤT TRONG PROMPT ENGINEERING:
  1. Instructions + Context + Input + Output
  2. Temperature ↑ = Creativity ↑
  3. Few-shot = Examples
  4. Chain of Thought = Step by step
  5. Latency: Tokens, NOT Temperature/Top P/Top K

💡 QUAN TRỌNG NHẤT TRONG AI CHALLENGES:
  1. Responsible AI → 8 Dimensions
  2. GenAI Challenges → 6 Main Issues
  3. MLOps Principles → 5 Continuations
  4. Governance Components → 4 Areas
  5. GenAI Security Scoping Matrix → 5 Ownership Levels
```

---

## 10. QUICK REFERENCE

### 🔷 Service Cheat Sheet
| Service | Primary Use Case | Key Fact |
|---------|-----------------|----------|
| **Bedrock** | Foundation models | Fully managed, unified API |
| **Q Business** | Enterprise AI assistant | 40+ data connectors, IAM auth |
| **Q Developer** | Developer productivity | Code generation + AWS CLI suggestions |
| **Q Apps** | No-code AI apps | Natural language app builder |
| **Comprehend** | Text analysis | Sentiment, NER, entity recognition |
| **Translate** | Language translation | Website/app localization |
| **Transcribe** | Speech-to-text | PII redaction, toxicity detection |
| **Polly** | Text-to-speech | SSML, lexicons, voice engines |
| **Rekognition** | Image/video analysis | Face detection, labels, moderation |
| **Textract** | Document text extraction | Forms, tables, handwriting |
| **Lex** | Chatbots | Intents, slots, Lambda integration |
| **Kendra** | Enterprise search | Natural language queries |
| **Personalize** | Recommendations | User behavior-based suggestions |
| **Forecast** | Time-series forecasting | Demand planning, resource planning |
| **A2I** | Human review | Low-confidence prediction review |
| **SageMaker** | ML platform | Build, train, deploy in one place |
| **Data Wrangler** | Data prep | Transformation, feature engineering |
| **Feature Store** | Feature management | Central repository for reuse |
| **Clarify** | Model evaluation | Bias detection, explainability |
| **Ground Truth** | Data labeling | Human annotation, RLHF |
| **IAM** | Access control | Users, groups, policies, roles |
| **CloudTrail** | API auditing | Tracks all API calls |
| **Config** | Compliance tracking | Configuration change history |
| **Inspector** | Vulnerability scanning | EC2, ECR, Lambda security |
| **Macie** | PII detection | Finds sensitive data in S3 |
| **Artifact** | Compliance docs | Download ISO, PCI, SOC reports |
| **Trusted Advisor** | Account recommendations | Cost, performance, security advice |
| **Audit Manager** | Continuous audit | Evidence collection for audits |

### 🔷 Exam Day Tips
1. Read questions carefully - look for keywords
2. Eliminate obviously wrong answers first
3. When in doubt, choose the most AWS-native service
4. Remember: If it's about cost optimization without changing model → reduce tokens
5. Remember: Fine-tuned models REQUIRES Provisioned Throughput
6. Remember: Temperature affects creativity, NOT latency
7. Remember: RAG adds knowledge without changing model weights
8. Remember: Agents perform actions (API calls, database ops)
9. Remember: Guardrails control content safety
10. Remember: When NOT to use ML → deterministic problems with exact answers

---

> **💪 YOU GOT THIS!** Study hard, trust your preparation, and go crush that AIF-C01 exam! 🚀
>
> *Created from comprehensive review of all provided study materials*