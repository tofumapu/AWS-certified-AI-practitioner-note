# 🎯 AMAZON SAGEMAKER - DEEP DIVE - AIF-C01 EXAM REVIEW

> **File tham khảo cấu trúc từ aws-saa-c03: L-quyet-dinh-nhanh.md & Q-service-comparisons.md**

---

## 📋 MỤC LỤC

1. [Tổng Quan Amazon SageMaker](#1-tổng-quan-amazon-sagemaker)
2. [Các Tính Năng Chính](#2-các-tính-năng-chính)
3. [Data Tools](#3-data-tools)
4. [Models and Humans](#4-models-and-humans)
5. [Governance](#5-governance)
6. [Deployment Types](#6-deployment-types)
7. [Cây Quyết Định Nhanh](#7-cây-quyết-định-nhanh)
8. [Bảng So Sánh](#8-bảng-so-sánh)
9. [Exam Tips Tổng Hợp](#9-exam-tips-tổng-hợp)

---

## 1. TỔNG QUAN AMAZON SAGEMAKER

### 1.1 SageMaker là gì?

```
┌─────────────────────────────────────────────────────────────┐
│                    AMAZON SAGEMAKER                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Fully managed ML service                                │
│  ✅ For developers & data scientists                        │
│  ✅ Build, train, deploy ML models                         │
│  ✅ One-stop platform for ML                               │
│  ✅ Built-in algorithms                                   │
│  ✅ Automatic Model Tuning (AMT)                          │
│  ✅ Multiple deployment options                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 ML Workflow trên SageMaker

```
Data Collection → Prepare Data → Build Model → Train → Tune → Deploy → Monitor
     ↓                ↓              ↓         ↓       ↓        ↓         ↓
  S3, DB       Data Wrangler    Studio    Training   AMT    Endpoints   Monitor
```

### 1.3 Built-in Algorithms

| Category | Algorithms |
|----------|-----------|
| **Supervised** | Linear Regression, Classification, KNN |
| **Unsupervised** | PCA, K-Means, Anomaly Detection |
| **NLP** | Text Classification, Summarization |
| **Image** | Classification, Object Detection |

---

## 2. CÁC TÍNH NĂNG CHÍNH

### 2.1 SageMaker Studio

- **Chức năng**: IDE cho ML development
- **Features**:
  - Team collaboration
  - Tune và debug models
  - Deploy models
  - Automate workflows

### 2.2 Automatic Model Tuning (AMT)

```
┌─────────────────────────────────────────────────────────────┐
│              AUTOMATIC MODEL TUNING (AMT)                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                    │
│    • Model                                                 │
│    • Objective metric (accuracy, precision, recall)       │
│    • Hyperparameter ranges                                 │
│                                                             │
│  Process:                                                  │
│    • Automatic search strategy                             │
│    • Early stop conditions                                 │
│                                                             │
│  Output:                                                   │
│    • Best hyperparameters                                  │
│    • Optimized model                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

- **Benefit**: Tự động tìm best hyperparameters
- **Tiết kiệm**: Time và cost với early stopping

---

## 3. DATA TOOLS

### 3.1 SageMaker Data Wrangler

- **Chức năng**: Prepare, transform, feature engineering cho tabular và image data
- **Features**:
  - Data selection
  - Data cleansing
  - Data exploration & visualization
  - Data transformation
  - SQL Support
  - Data quality checks
  - Export data flow to pipeline

> **🎯 EXAM TIP**: Data Wrangler = Data preparation, transformation, feature engineering

### 3.2 SageMaker Feature Store

- **Chức năng**: Central repository cho ML features
- **Features**:
  - Store và reuse features across models
  - Feature discovery trong Studio
  - Collaboration improvement
  - Publish từ Data Wrangler

> **🎯 EXAM TIP**: Feature Store = Store, share, reuse features across company

---

## 4. MODELS AND HUMANS

### 4.1 SageMaker Clarify

```
┌─────────────────────────────────────────────────────────────┐
│                  SAGEMAKER CLARIFY                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. FOUNDATION MODEL EVALUATION                            │
│     • Compare models (A vs B)                               │
│     • Human evaluation (friendliness, humor)              │
│     • Built-in metrics & datasets                          │
│                                                             │
│  2. MODEL EXPLAINABILITY                                  │
│     • Understand how model makes predictions               │
│     • Why predictions are made                             │
│     • Debug incorrect predictions                          │
│                                                             │
│  3. BIAS DETECTION                                         │
│     • Detect bias in data & models                         │
│     • Class imbalance                                      │
│     • Statistical metrics                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 SageMaker Ground Truth

- **Chức năng**: Data labeling với human workforce
- **Use cases**:
  - Model review & evaluation
  - Customization
  - Align model to human preferences (RLHF)
  - Data annotation/labeling
- **Workforce options**:
  - Your own employees
  - Third-party workers
  - Amazon Mechanical Turk
- **Ground Truth Plus**: Managed workforce for data labeling

> **🎯 EXAM TIP**: Ground Truth = Human labeling, RLHF, data annotation

---

## 5. GOVERNANCE

### 5.1 SageMaker Model Cards

- **Chức năng**: Document model information
- **Content**:
  - Intended uses
  - Risk rating
  - Training details

### 5.2 SageMaker Model Dashboard

- **Chức năng**: Centralized portal for all models
- **Features**:
  - View, search, explore models
  - Track deployed models
  - Monitor quality, bias, explainability
  - Alert when thresholds violated

### 5.3 SageMaker Role Manager

- **Chức năng**: Define permissions và roles cho personas
- **Examples**: Data scientists, MLOps engineers, Data engineers

### 5.4 SageMaker Model Monitor

- **Chức năng**: Monitor model quality in production
- **Features**:
  - Continuous or scheduled monitoring
  - Detect model drift
  - Alerts when quality degrades
  - Data quality, model quality, bias monitoring

> **🎯 EXAM TIP**: Model Monitor = Detect drift, quality monitoring, alerts

### 5.5 SageMaker Model Registry

- **Chức năng**: Centralized model catalog
- **Features**:
  - Track, manage, version models
  - Model metadata
  - **Approval status**: Governance before deployment
  - Share models in company

### 5.6 SageMaker Pipelines

```
┌─────────────────────────────────────────────────────────────┐
│                  SAGEMAKER PIPELINES                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CI/CD for ML                                              │
│                                                             │
│  Pipeline Steps:                                            │
│    1. Processing - Data processing/feature engineering    │
│    2. Training - Model training                            │
│    3. Tuning - Hyperparameter tuning                       │
│    4. AutoML - Automatic training                          │
│    5. Model - Create/register model                       │
│    6. ClarifyCheck - Bias/explainability checks           │
│    7. QualityCheck - Data/model quality checks            │
│                                                             │
│  Benefits:                                                 │
│    • Automate build/train/deploy                          │
│    • Fast iteration                                        │
│    • Reduce errors                                         │
│    • No manual steps                                      │
│    • Repeatable                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. DEPLOYMENT TYPES

### 6.1 Overview

| Deployment Type | Latency | Payload | Use Case |
|---------------|---------|---------|----------|
| **Real-Time** | Low | <6MB | Immediate response |
| **Serverless** | Low (cold start) | <6MB | No infrastructure |
| **Asynchronous** | Near real-time | <1GB | Large payloads |
| **Batch Transform** | High | Large datasets | Multiple predictions |

### 6.2 Real-Time Inference

- **Đặc điểm**:
  - One prediction at a time
  - Low latency
  - Configure CPU/GPU
  - Auto scaling
  - Payload: max 6MB
  - Processing time: max 60 seconds

### 6.3 Serverless Inference

- **Đặc điểm**:
  - No infrastructure to manage
  - Select memory (not CPU/GPU)
  - Auto scaling built-in
  - **Cold start**: First call có thể chậm hơn
  - Zero traffic = no cost

### 6.4 Asynchronous Inference

- **Đặc điểm**:
  - Near real-time
  - Large payload: up to 1GB
  - Processing time: up to 1 hour
  - Input/Output: Amazon S3

### 6.5 Batch Transform

- **Đặc điểm**:
  - Multiple predictions
  - High latency
  - Concurrent processing
  - Batch size: 100MB per mini batch
  - Processing time: up to 1 hour

---

## 7. CÂY QUYẾT ĐỊNH NHANH

### 7.1 Deployment Selection

```
Cần deploy model?
│
├─ Cần response NGAY LẬP TỨC?
│  │
│  ├─ Payload < 6MB?
│  │  ├─ Không muốn manage infra?
│  │  │  └─ Serverless (cold start possible)
│  │  │
│  │  └─ Muốn control CPU/GPU?
│  │     └─ Real-Time
│  │
│  └─ Payload > 1GB?
│     └─ Asynchronous (near real-time)
│
└─ Cần nhiều predictions cùng lúc?
   └─ Batch Transform
```

### 7.2 Tool Selection

```
Cần làm gì?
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

### 7.3 When to use what?

```
┌─────────────────────────────────────────────────────────────┐
│                    DECISION GUIDE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DATA PREPARATION                                           │
│  • Need to transform data → Data Wrangler                  │
│  • Need to store features → Feature Store                    │
│                                                             │
│  MODEL DEVELOPMENT                                          │
│  • Need to tune hyperparameters → AMT                       │
│  • Need to label data → Ground Truth                       │
│  • Need to evaluate models → Clarify                        │
│                                                             │
│  DEPLOYMENT                                                │
│  • Real-time API → Real-Time Endpoint                       │
│  • No infra management → Serverless                         │
│  • Large files → Asynchronous                               │
│  • Batch predictions → Batch Transform                      │
│                                                             │
│  GOVERNANCE                                                 │
│  • Document model → Model Cards                             │
│  • Track models → Model Registry                            │
│  • Monitor quality → Model Monitor                          │
│  • CI/CD → Pipelines                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. BẢNG SO SÁNH

### 8.1 Deployment Options Comparison

| Feature | Real-Time | Serverless | Asynchronous | Batch |
|---------|-----------|------------|--------------|-------|
| **Latency** | Low | Low* | Near real-time | High |
| **Payload** | <6MB | <6MB | <1GB | Unlimited |
| **Max Time** | 60s | 60s | 1 hour | 1 hour |
| **Infra Mgmt** | You | AWS | You | You |
| **Auto Scaling** | Yes | Yes | No | No |
| **Cold Start** | No | Yes | No | No |
| **Use Case** | Chatbots | Sporadic traffic | Large files | Offline processing |

*Serverless có thể có cold start

### 8.2 Data Tools Comparison

| Tool | Purpose | Key Feature |
|------|---------|-------------|
| **Data Wrangler** | Data preparation | Transformation, visualization |
| **Feature Store** | Feature storage | Reuse across models |

### 8.3 Governance Tools Comparison

| Tool | Purpose | Key Feature |
|------|---------|-------------|
| **Model Cards** | Documentation | Model info |
| **Model Dashboard** | Overview | All models in one place |
| **Model Registry** | Versioning | Approval workflow |
| **Model Monitor** | Monitoring | Drift detection |
| **Pipelines** | Automation | CI/CD for ML |
| **Role Manager** | Access control | Permissions |

### 8.4 Evaluation Tools Comparison

| Tool | Purpose | Use Case |
|------|---------|----------|
| **Clarify** | Model evaluation | Compare models, bias detection, explainability |
| **Ground Truth** | Data labeling | Human annotation, RLHF |

---

## 9. EXAM TIPS TỔNG HỢP

### 9.1 Quick Service Identification

| Keyword/Scenario | Service/Tool |
|-----------------|--------------|
| Data preparation, transformation | Data Wrangler |
| Store and reuse features | Feature Store |
| Tune hyperparameters automatically | Automatic Model Tuning (AMT) |
| Compare foundation models | SageMaker Clarify |
| Explain model predictions | SageMaker Clarify |
| Detect bias in data | SageMaker Clarify |
| Human data labeling | Ground Truth |
| RLHF for model alignment | Ground Truth |
| Document model info | Model Cards |
| Track all models | Model Dashboard |
| Version and approve models | Model Registry |
| Monitor production quality | Model Monitor |
| CI/CD for ML | Pipelines |
| Define roles/permissions | Role Manager |
| Build/train/deploy in one place | SageMaker Studio |

### 9.2 Deployment Patterns

| Scenario | Answer |
|---------|--------|
| "Real-time API" | Real-Time Endpoint |
| "No infrastructure to manage" | Serverless |
| "Large files up to 1GB" | Asynchronous |
| "Batch predictions on dataset" | Batch Transform |
| "Cold start acceptable" | Serverless |
| "Predictable traffic" | Real-Time |

### 9.3 Key Differences

| Similar | Difference |
|---------|-----------|
| Data Wrangler vs Feature Store | Wrangler = prepare, Feature Store = store |
| Model Cards vs Model Registry | Cards = document, Registry = version |
| Model Monitor vs Model Dashboard | Monitor = continuous, Dashboard = overview |
| Real-Time vs Serverless | Serverless = no infra, cold start possible |

### 9.4 Important Points

1. ✅ **SageMaker Studio** = Central IDE for ML
2. ✅ **AMT** = Automatic hyperparameter tuning
3. ✅ **Data Wrangler** = Data transformation
4. ✅ **Feature Store** = Central feature repository
5. ✅ **Clarify** = Model evaluation, bias, explainability
6. ✅ **Ground Truth** = Human labeling, RLHF
7. ✅ **Model Cards** = Model documentation
8. ✅ **Model Registry** = Model versioning, approval
9. ✅ **Model Monitor** = Production monitoring, drift detection
10. ✅ **Pipelines** = ML CI/CD
11. ✅ **4 deployment types**: Real-time, Serverless, Asynchronous, Batch
12. ✅ **Serverless** = Cold start possible, no infra management
13. ✅ **Asynchronous** = Large payload up to 1GB
14. ✅ **Batch Transform** = Multiple predictions, high latency

### 9.5 Common Exam Questions

| Question Pattern | Answer |
|-----------------|--------|
| "Automate ML workflow" | SageMaker Pipelines |
| "Detect model drift in production" | Model Monitor |
| "Compare foundation models" | Clarify |
| "Human data labeling" | Ground Truth |
| "Store features for reuse" | Feature Store |
| "No infra, occasional traffic" | Serverless |
| "Large payload, near real-time" | Asynchronous |

---

## 📝 SUMMARY

> **Key Takeaways:**
> 1. SageMaker = One-stop platform for ML (Build, Train, Deploy)
> 2. Data Tools: Data Wrangler (prepare) + Feature Store (store)
> 3. Model Evaluation: Clarify (compare, explain, detect bias)
> 4. Human-in-the-loop: Ground Truth (labeling, RLHF)
> 5. Governance: Model Cards, Dashboard, Registry, Monitor, Pipelines
> 6. Deployment: Real-time, Serverless, Asynchronous, Batch
> 7. Serverless = No infra management + cold start possible

---

**Created for AWS Certified AI Practitioner (AIF-C01) Exam**
