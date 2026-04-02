# AWS Certified AI Practitioner (AIF-C01) - Course Content Summary

> Comprehensive knowledge summary from video course, focused on exam success. Skip hands-on details, focus on concepts, use cases, decision trees, and exam tips.

---

## Table of Contents

1. [Exam Overview & Structure](#1-exam-overview--structure)
2. [Domain 1: Fundamentals of AI & ML](#2-domain-1-fundamentals-of-ai--ml)
3. [Domain 2: Fundamentals of Generative AI](#3-domain-2-fundamentals-of-generative-ai)
4. [Domain 3: Applications of Foundation Models](#4-domain-3-applications-of-foundation-models)
5. [Domain 4: Guidelines of Responsible AI](#5-domain-4-guidelines-of-responsible-ai)
6. [Domain 5: Security, Compliance & Governance](#6-domain-5-security-compliance--governance)
7. [Decision Trees (Quick Selection Guides)](#7-decision-trees-quick-selection-guides)
8. [Exam Tips & Common Patterns](#8-exam-tips--common-patterns)
9. [Quick Reference Cheat Sheet](#9-quick-reference-cheat-sheet)

---

## 1. Exam Overview & Structure

### Exam Information

| Aspect | Detail |
|--------|--------|
| **Exam Code** | AIF-C01 |
| **Duration** | 2.5 hours (150 minutes seat time) |
| **Questions** | 65 total (50 scored + 15 unscored) |
| **Passing Score** | ~700/1000 (around 70%) |
| **Validity** | 3 years |
| **Format** | Online via Pearson VUE |

### Question Types

- Multiple Choice (single answer)
- Multiple Response (multiple correct answers)
- **NEW**: Ordering - arrange items in correct sequence
- **NEW**: Matching - match items to categories
- **NEW**: Case Studies - scenario-based questions

### Domain Weighting

| Domain | Weight | Focus Areas |
|--------|--------|-------------|
| **Domain 1** | ~20% | Fundamentals of AI & ML |
| **Domain 2** | ~20% | Fundamentals of Generative AI |
| **Domain 3** | ~30% | Applications of Foundation Models |
| **Domain 4** | ~15% | Responsible AI Guidelines |
| **Domain 5** | ~15% | Security, Compliance & Governance |

### Study Recommendation

- **Beginner**: 20 hours
- **Experienced**: 5-10 hours
- Split: 50% lecture/labs, 50% practice exams
- Recommend taking Cloud Practitioner before this exam

---

## 2. Domain 1: Fundamentals of AI & ML

### 2.1 AI/ML Hierarchy

```
AI (Artificial Intelligence)
    └── ML (Machine Learning)
            └── Deep Learning
                    └── Generative AI (GenAI)
```

### 2.2 Key Terminology

| Term | Full Name | Use Case | Exam Note |
|------|-----------|----------|-----------|
| **GPT** | Generative Pre-trained Transformer | Text/code generation | Language models |
| **BERT** | Bidirectional Encoder Representations from Transformers | Language/translation | Two directions |
| **RNN** | Recurrent Neural Network | Sequential data | Time series, text |
| **ResNet** | Residual Network | Image recognition | Images |
| **SVM** | Support Vector Machine | Classification/regression | Classic ML |
| **WaveNet** | - | Audio generation | Audio |
| **GAN** | Generative Adversarial Network | Data augmentation | Create fake data |
| **XGBoost** | eXtreme Gradient Boosting | Regression/classification | Gradient boosting |

> **🎯 EXAM TIP**: Remember associations: GAN→data augmentation, ResNet→images, WaveNet→audio, RNN→sequential data

### 2.3 Types of Training Data

| Type | Description | Learning Method |
|------|-------------|-----------------|
| **Labeled Data** | Input + Output labels | Supervised Learning |
| **Unlabeled Data** | Input features ONLY | Unsupervised Learning |
| **Structured Data** | Tabular (rows/columns) | SQL, Excel |
| **Unstructured Data** | Text, images, audio, video | ML models |

### 2.4 Machine Learning Approaches

| Approach | Data Type | Labels | Use Case | Examples |
|----------|-----------|--------|----------|----------|
| **Supervised** | Labeled | Required | Classification, Regression | Spam detection, price prediction |
| **Unsupervised** | Unlabeled | Not needed | Clustering, Anomaly | Customer segmentation, fraud detection |
| **Semi-Supervised** | Mixed | Few needed | Large unlabeled datasets | Image classification |
| **Self-Supervised** | Unlabeled | Auto-generated | Pre-training foundation models | GPT, BERT pretraining |
| **Reinforcement** | Environment | Rewards | Decision making | Gaming, robotics |

### 2.5 Model Evaluation Metrics

```
                    PREDICTED
                  ┌──────────────┬──────────────┐
           Pos   │     TP       │      FP      │
    ACTUAL        │(True Positive)│(False Positive)│
                  ├──────────────┼──────────────┤
           Neg   │     FN       │      TN      │
                  │(False Negative)│(True Negative)│
                  └──────────────┴──────────────┘
```

| Metric | Formula | Focus | Use Case |
|--------|---------|-------|----------|
| **Accuracy** | (TP+TN)/Total | Overall correctness | Balanced data |
| **Precision** | TP/(TP+FP) | False positives | Spam detection |
| **Recall** | TP/(TP+FN) | False negatives | Medical diagnosis, fraud |
| **F1 Score** | 2×P×R/(P+R) | Balance P and R | Imbalanced data |
| **ROC AUC** | Area under ROC | Classification quality | Model comparison |

> **🎯 EXAM TIP**: 
> - Precision = "Don't mark innocent as guilty" → Spam filter
> - Recall = "Don't miss the criminals" → Cancer detection, fraud

### 2.6 Bias-Variance Tradeoff

| State | Training | Test | Problem | Solution |
|-------|----------|------|---------|----------|
| **Underfitting** | Poor | Poor | High Bias | More complex model, add features |
| **Overfitting** | Excellent | Poor | High Variance | More data, regularization |
| **Balanced** | Good | Good | ✅ Ideal | Maintain |

```
High Bias + Low Variance  ──→ UNDERFITTING
Low Bias + High Variance  ──→ OVERFITTING  
Low Bias + Low Variance  ──→ BALANCED (IDEAL) ✅
```

### 2.7 Reinforcement Learning from Human Feedback (RLHF)

```
Step 1: Human prompts → Ideal responses
Step 2: Supervised fine-tuning of base LLM
Step 3: Build reward model from human rankings
Step 4: Optimize LLM with RL using reward model
```

> **🎯 EXAM TIP**: RLHF is CRITICAL to make LLMs more helpful and aligned with human needs

### 2.8 When NOT to Use ML

- **Deterministic problems** with exact mathematical solutions
- **Well-defined rules** that can be coded directly
- Example: Probability calculation from a deck of cards - just write code, don't use ML!

> **🎯 EXAM TIP**: Look for keywords like "exact," "deterministic," "mathematical formula" - these indicate NO ML needed

---

## 3. Domain 2: Fundamentals of Generative AI

### 3.1 GenAI Basics

- **Non-deterministic**: Same prompt → Different outputs
- **Foundation Models (FM)**: Large pre-trained models
- **LLMs**: Large Language Models - text generation
- **Tokens**: Basic units (≈4 characters for English)

### 3.2 Embeddings & Retrieval

| Concept | Description |
|---------|-------------|
| **Embeddings** | Convert text to numerical vectors |
| **Vector Database** | Store embeddings for similarity search |
| **RAG** | Retrieval-Augmented Generation |

### 3.3 RAG Workflow

```
User Query → Search Knowledge Base → Retrieve Relevant Docs → Augment Prompt → FM → Generate Response
```

### 3.4 Knowledge Base Options (Vector Databases)

- **Amazon OpenSearch Serverless**: Default, high-performance KNN
- **Amazon DocumentDB**: MongoDB compatible
- **Amazon Aurora**: PostgreSQL/MySQL
- **Amazon Neptune**: Graph-based retrieval
- **Pinecone**: Third-party managed
- **Redis**: Low-latency

### 3.5 Data Sources for Knowledge Bases

- Amazon S3 (files, documents)
- Confluence
- Microsoft SharePoint
- Salesforce
- Web Crawler

---

## 4. Domain 3: Applications of Foundation Models

### 4.1 Amazon Bedrock

#### Overview

| Feature | Description |
|---------|-------------|
| **Fully Managed** | No infrastructure management |
| **Unified API** | One API for all models |
| **Pay-per-use** | Only pay for what you use |
| **Data Privacy** | Data never leaves your account |
| **Security** | IAM, VPC, Encryption |

#### Key Features

1. **Playground** - Test models with prompts
2. **Fine-tuning** - Customize models with your data
3. **RAG / Knowledge Bases** - Connect to external data
4. **Agents** - Perform multi-step tasks
5. **Guardrails** - Control content safety
6. **FM Evaluation** - Assess model performance

#### Fine-tuning Methods

| Method | Data Type | Purpose |
|--------|-----------|---------|
| **Prompt Engineering** | - | Adjust output without cost |
| **RAG** | External | Add knowledge, don't change weights |
| **Instruction Fine-tuning** | Labeled (prompt-response) | Change behavior/style |
| **Continued Pre-training** | Unlabeled | Domain adaptation |
| **Reinforcement Fine-tuning** | Rewards | Optimize specific tasks |

#### Pricing Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **On-Demand** | Pay-per-token, no commitment | Unpredictable workload |
| **Batch Mode** | Async, up to 50% discount | Offline processing |
| **Provisioned Throughput** | Reserved capacity | Consistent performance, **fine-tuned models REQUIRED** |

> **🎯 EXAM TIP**: Fine-tuned models REQUIRE Provisioned Throughput!

### 4.2 Amazon Q Family

| Version | Purpose | Internal Data | Code Generation | Plugins | Data Connectors | Authentication |
|---------|---------|---------------|-----------------|---------|-----------------|----------------|
| **Q Business** | Enterprise assistant | ✅ Yes | ❌ | ✅ Jira, Salesforce... | ✅ 40+ sources | IAM Identity Center |
| **Q Developer** | Developer productivity | ✅ (AWS accounts) | ✅ | ❌ | ❌ | AWS IAM |
| **Q Apps** | No-code apps | ✅ Yes | ❌ | ✅ | ✅ | IAM |
| **PartyRock** | Playground (NOT real AWS service) | ❌ No | ❌ | ❌ | ❌ | None |

#### Amazon Q Business
- Built on Amazon Bedrock (can't select models)
- 40+ enterprise data connectors (S3, RDS, Salesforce, SharePoint, etc.)
- Plugins: Jira, ServiceNow, Salesforce (can CREATE/MODIFY/DELETE data)
- Admin Controls = Guardrails

#### Amazon Q Developer
- **AWS Account Assistant**: List resources, suggest CLI, analyze costs
- **AI Code Companion**: Code generation, completion, security scan
- Specialized for AWS (unlike GitHub Copilot)

#### PartyRock
- GenAI app playground
- Powered by Amazon Bedrock
- No AWS account required
- **NOT a real AWS service** - just for learning/practice

### 4.3 Prompt Engineering

#### Prompt Structure (4 Components)

```
1. INSTRUCTIONS → What task to perform & how
2. CONTEXT → Background information
3. INPUT DATA → Data to process
4. OUTPUT INDICATOR → Desired output format/length
```

#### Prompting Techniques

| Technique | Examples? | Use Case |
|-----------|-----------|----------|
| **Zero-shot** | ❌ | Simple tasks, strong model |
| **One-shot** | ✅ 1 | Basic format guidance |
| **Few-shot** | ✅ 2-3 | Specific format/structure |
| **Chain of Thought** | ✅/❌ | Complex reasoning ("Think step by step") |
| **Negative Prompting** | ✅/❌ | Avoid unwanted content |
| **RAG** | External | Up-to-date information |

#### Prompt Parameters

| Parameter | Range | Low Value | High Value | Affects Latency? |
|-----------|-------|-----------|------------|-----------------|
| **Temperature** | 0-1 | Focused/repetitive | Creative/diverse | ❌ No |
| **Top P** | 0-1 | Coherent (25%) | Diverse (99%) | ❌ No |
| **Top K** | Integer | Limited tokens | Diverse tokens | ❌ No |
| **Max Length** | Tokens | Short | Long | ✅ Yes |

> **🎯 EXAM TIP**: Temperature, Top P, Top K do NOT affect latency! Only tokens and model size affect latency.

#### Temperature Guidelines

- **Low (0.0-0.3)**: Factual, accurate, less hallucination
- **Medium (0.4-0.6)**: Balanced
- **High (0.7-1.0)**: Creative, diverse
- **Code/Math**: Low (0.0-0.2)

### 4.4 AWS Managed AI Services

| Keyword/Scenario | Service | Key Fact |
|-----------------|---------|----------|
| Text analysis, sentiment, NER | Comprehend | NLP, entity recognition |
| Language translation | Translate | Website/app localization |
| Speech to text | Transcribe | PII removal, toxicity detection |
| Text to speech | Polly | SSML, lexicons, voice engines |
| Image/Video analysis | Rekognition | Face detection, labels, moderation |
| Extract text from documents | Textract | Forms, tables, handwriting |
| Build chatbots | Lex | Intents, slots, Lambda integration |
| Enterprise search | Kendra | Natural language queries |
| Recommendations | Personalize | User behavior-based (NOT forecasting) |
| Time-series forecasting | Forecast | Demand planning (NOT recommendations) |
| Human review of ML | A2I | Low-confidence prediction review |
| Crowdsourcing | Mechanical Turk | Data labeling |
| Medical speech-to-text | Transcribe Medical | HIPAA compliance |
| Medical NLP | Comprehend Medical | HIPAA compliance |
| Training chips | Trainium (Trn1) | 50% cost reduction vs GPU |
| Inference chips | Inferentia (Inf1/Inf2) | 4x throughput, 70% cost reduction |

### 4.5 Amazon SageMaker

#### Overview
- Fully managed ML service
- Build, train, deploy ML models
- One-stop platform for ML

#### Key Tools

| Tool | Purpose | Key Feature |
|------|---------|-------------|
| **Data Wrangler** | Data preparation | Transformation, visualization |
| **Feature Store** | Feature storage | Reuse across models |
| **Clarify** | Model evaluation | Bias detection, explainability |
| **Ground Truth** | Data labeling | Human annotation, RLHF |
| **Model Cards** | Documentation | Model info |
| **Model Dashboard** | Overview | All models in one place |
| **Model Registry** | Versioning | Approval workflow |
| **Model Monitor** | Monitoring | Drift detection |
| **Pipelines** | Automation | CI/CD for ML |
| **AMT** | Hyperparameter tuning | Automatic Model Tuning |

#### Deployment Types

| Type | Latency | Payload | Max Time | Use Case |
|------|---------|---------|----------|----------|
| **Real-Time** | Low | <6MB | 60s | Chatbots, immediate response |
| **Serverless** | Low* | <6MB | 60s | No infra, sporadic traffic |
| **Asynchronous** | Near real-time | <1GB | 1 hour | Large files |
| **Batch Transform** | High | Unlimited | 1 hour | Offline processing |

> *Serverless may have cold start

---

## 5. Domain 4: Guidelines of Responsible AI

### 5.1 Responsible AI: 8 Dimensions

1. **Fairness** - Promote inclusion, prevent discrimination
2. **Explainability** - Understand how AI makes decisions
3. **Privacy & Security** - Individuals control their data
4. **Transparency** - Clear about how it works
5. **Veracity & Robustness** - Trustworthy in all situations
6. **Governance** - Oversight and accountability
7. **Safety** - Safe for individuals and society
8. **Controllability** - Align model with human values

### 5.2 AWS Services for Responsible AI

| Service | Function |
|---------|----------|
| **Bedrock Guardrails** | Filter content, redact PII, block topics |
| **SageMaker Clarify** | Detect bias, model evaluation |
| **SageMaker Data Wrangler** | Balance datasets, fix bias |
| **SageMaker Model Monitor** | Quality in production |
| **Amazon A2I** | Human review for low-confidence |
| **SageMaker Model Cards** | Documentation |

### 5.3 GenAI Challenges

| Challenge | Description | Mitigation |
|-----------|-------------|------------|
| **Toxicity** | Offensive/inappropriate content | Curate data, use guardrails |
| **Hallucinations** | Plausible but incorrect answers | User education, verification |
| **Plagiarism** | AI-generated as human work | AI detection tools |
| **Poisoning** | Malicious data in training | Data validation |
| **Prompt Injection** | Manipulate prompts for harm | Guardrails, input validation |
| **Jailbreaking** | Bypass safety constraints | Continuous updates |
| **Prompt Leaking** | Expose confidential prompts | Prompt protection |

### 5.4 Interpretability vs Explainability

| Aspect | Interpretability | Explainability |
|--------|-----------------|----------------|
| **Definition** | Understand cause of decision | Understand behavior without full understanding |
| **Question** | "Why did this happen?" | "How did model reach conclusion?" |
| **Examples** | Decision Tree, Linear Regression | PDP, LIME, SHAP |
| **Model Complexity** | Low (simple models) | High (complex models) |

### 5.5 MLOps Principles

- **Version Control**: Data, Code, Models
- **Automation**: Data ingestion, pre-processing
- **CI**: Test models consistently
- **CD**: Deliver models to production
- **Continuous Retraining**: New data or feedback
- **Continuous Monitoring**: Detect drift

### 5.6 GenAI Security Scoping Matrix

| Scope | Description | Ownership Level | Examples |
|-------|-------------|-----------------|----------|
| **Consumer App** | Using public GenAI | Very Low | ChatGPT, Midjourney |
| **Enterprise App** | Using SaaS GenAI | Low | Q Developer, Einstein GPT |
| **Pre-trained Model** | Building on pre-trained | Medium | Bedrock base models |
| **Fine-tuned Model** | Fine-tuning with own data | High | Custom Bedrock models |
| **Self-trained Model** | Training from scratch | Very High | SageMaker custom training |

> **🎯 EXAM TIP**: Higher ownership = More security responsibilities

---

## 6. Domain 5: Security, Compliance & Governance

### 6.1 AWS Shared Responsibility

```
Security IN the Cloud (AWS):
- Hardware, Software, Facilities
- Services: Bedrock, SageMaker, S3

Security OF the Cloud (Customer):
- Data Management
- Access Controls
- Guardrails Configuration

Shared Controls:
- Patch Management
- Configuration Management
- Awareness & Training
```

### 6.2 Key Security Services

| Service | Purpose | Key Feature |
|---------|---------|-------------|
| **IAM** | Identity & Access | Users, Roles, Policies |
| **CloudTrail** | API Auditing | Event history |
| **Config** | Compliance Tracking | Configuration changes |
| **Inspector** | Vulnerability Scanning | EC2, ECR, Lambda |
| **Macie** | PII Detection | S3 data discovery |
| **Artifact** | Compliance Docs | Download reports |
| **Trusted Advisor** | Recommendations | 5 categories |
| **Audit Manager** | Continuous Audit | Evidence collection |

### 6.3 IAM Key Points

- **Global Service** (no region)
- **Least Privilege**: Grant minimum necessary permissions
- **Root User**: Only for initial setup
- **IAM Users**: Individuals with credentials
- **IAM Groups**: Collections of users
- **IAM Policies**: JSON permission documents
- **IAM Roles**: For services or cross-account

### 6.4 EC2 vs Lambda

```
Need physical server / long-running?
├─ YES → EC2
│  ├─ Full OS control
│  └─ Long-running processes
│
└─ NO (serverless, event-driven)?
   └─ Lambda
      ├─ Short executions (<15 min)
      ├─ Automatic scaling
      └─ Pay per use
```

### 6.5 VPC Endpoints

```
Need to access AWS privately?
│
├─ S3 or DynamoDB?
│  └─ Gateway Endpoint (FREE)
│
└─ Other services (Bedrock, SageMaker)?
   └─ Interface Endpoint (PrivateLink)
```

---

## 7. Decision Trees (Quick Selection Guides)

### 7.1 Bedrock Solution Selection

```
Need AI to generate content?
│
├─ Need external data?
│  ├─ YES → RAG / Knowledge Bases
│  │     └─ Vector DB: OpenSearch, Aurora, DocumentDB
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
│  │
│  └─ NO → Foundation Model
│
└─ Need model customization?
   ├─ YES → Fine-tuning
   │        ├─ Labeled data → Instruction-based
   │        └─ Unlabeled data → Continued Pre-training
   │
   └─ NO → Use base model
```

### 7.2 Amazon Q Version Selection

```
Need GenAI assistant?
│
├─ For employees?
│  ├─ Create app without code? → Q Apps
│  ├─ Use internal data? → Q Business
│  └─ Chat interface? → Q Business (Web App)
│
├─ For developers?
│  ├─ Code assistance? → Q Developer (Code Companion)
│  └─ AWS management? → Q Developer (AWS Assistant)
│
├─ Experiment/practice? → PartyRock (NOT real service)
│
└─ In AWS services?
   ├─ QuickSight dashboards? → Q for QuickSight
   ├─ EC2 selection? → Q for EC2
   └─ Slack/Teams? → Q for Chatbot
```

### 7.3 SageMaker Deployment Selection

```
Need to deploy model?
│
├─ Immediate response?
│  ├─ Payload < 6MB?
│  │  ├─ No infra management? → Serverless
│  │  └─ Control CPU/GPU? → Real-Time
│  │
│  └─ Payload > 1GB? → Asynchronous
│
└─ Multiple predictions? → Batch Transform
```

### 7.4 Security Service Selection

```
Need security for AI/ML?
│
├─ Access management? → IAM
├─ Who did what? → CloudTrail
├─ Config changes? → AWS Config
├─ Vulnerabilities? → Inspector
├─ PII in S3? → Macie
├─ Private access? → VPC Endpoints
├─ Compliance reports? → Artifact
├─ Audit preparation? → Audit Manager
└─ Account recommendations? → Trusted Advisor
```

### 7.5 ML Approach Selection

```
Problem type?
│
├─ Have labeled data?
│  ├─ Classification → SVM, Neural Networks
│  └─ Regression → XGBoost, Linear Regression
│
├─ No labels?
│  ├─ Grouping → K-Means Clustering
│  ├─ Associations → Apriori
│  └─ Anomalies → Isolation Forest
│
├─ Some labeled + much unlabeled?
│  └─ Semi-Supervised / Self-Supervised
│
└─ Optimize via rewards?
   └─ Reinforcement Learning
```

---

## 8. Exam Tips & Common Patterns

### 8.1 Top Exam Tips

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
13. **Temperature** affects creativity, NOT latency
14. **Fine-tuned models** REQUIRE Provisioned Throughput
15. **RAG** adds knowledge without changing model weights
16. **Agents** perform actions (API calls, database ops)
17. **Guardrails** control content safety

### 8.2 Common Exam Question Patterns

| Question Type | Answer Pattern |
|---------------|----------------|
| "When NOT to use ML" | Deterministic, exact solution exists |
| "Which metric for spam?" | Precision (low FP) |
| "Which metric for cancer?" | Recall (low FN) |
| "Overfitting solution?" | More training data (primary) |
| "Edge device limitation?" | SLMs only, limited compute |
| "GAN use case?" | Data augmentation |
| "RLHF purpose?" | Align model with human preferences |
| "Fine-tuned model pricing?" | Provisioned Throughput (required) |
| "Cost optimization?" | Reduce tokens (shorter prompts/outputs) |
| "Temperature affect latency?" | No (only tokens and model size) |

### 8.3 Service Quick Mapping

| Need | Service |
|------|---------|
| Text analysis | Comprehend |
| Translation | Translate |
| Speech→Text | Transcribe |
| Text→Speech | Polly |
| Image analysis | Rekognition |
| Document extraction | Textract |
| Chatbot | Lex |
| Search | Kendra |
| Recommendations | Personalize |
| Forecasting | Forecast |
| Human review | A2I |
| Data labeling | Mechanical Turk |
| ML platform | SageMaker |
| Foundation models | Bedrock |
| Enterprise AI | Q Business |
| Developer AI | Q Developer |

---

## 9. Quick Reference Cheat Sheet

### 9.1 Key Formulas

```
Total Cost = (Input Tokens × Input Rate) + (Output Tokens × Output Rate)
Accuracy = (TP + TN) / Total
Precision = TP / (TP + FP)
Recall = TP / (TP + FN)
F1 = 2 × (P × R) / (P + R)
```

### 9.2 Important Numbers

- **Token ≈ 4 characters** (English)
- **1 token ≈ 0.75 words**
- **Passing score**: ~700/1000
- **Questions**: 50 scored + 15 unscored
- **Time**: 2.5 hours
- **Valid for**: 3 years

### 9.3 Temperature Reference

| Value | Output Style |
|-------|-------------|
| 0.0-0.3 | Factual, accurate |
| 0.4-0.6 | Balanced |
| 0.7-1.0 | Creative, diverse |
| 0.0-0.2 | Code, math |

### 9.4 Deployment Payload Limits

| Type | Payload Limit |
|------|---------------|
| Real-Time | 6MB |
| Serverless | 6MB |
| Asynchronous | 1GB |
| Batch | Unlimited |

### 9.5 Final Checklist

- [ ] Understand AI/ML hierarchy
- [ ] Know when to use ML vs deterministic code
- [ ] Remember key terms (GAN, ResNet, RNN, etc.)
- [ ] Master evaluation metrics
- [ ] Know Bedrock features and pricing
- [ ] Distinguish Q versions
- [ ] Understand prompt engineering parameters
- [ ] Know when to use which SageMaker deployment
- [ ] Remember Responsible AI dimensions
- [ ] Know security services and their purposes
- [ ] Practice decision trees
- [ ] Review common exam patterns

---

> **💪 GOOD LUCK! You got this!**
> 
> Remember: Focus on understanding concepts, not memorization. Use decision trees to eliminate wrong answers. Aim for thorough understanding over rote memorization.

---

*This content is compiled from the video course subtitles for exam preparation purposes.*
