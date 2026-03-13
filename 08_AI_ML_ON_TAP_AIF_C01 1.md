# 🎯 AI & MACHINE LEARNING (AI/ML) - AIF-C01 EXAM REVIEW

> **File tham khảo cấu trúc từ aws-saa-c03: L-quyet-dinh-nhanh.md & Q-service-comparisons.md**

---

## 📋 MỤC LỤC

1. [Phân Biệt Khái Niệm](#1-phân-biệt-khái-niệm)
2. [Các Thuật Ngữ ML Quan Trọng](#2-các-thuật-ngữ-ml-quan-trọng)
3. [Loại Dữ Liệu Huấn Luyện](#3-loại-dữ-liệu-huấn-luyện)
4. [Các Phương Pháp ML](#4-các-phương-pháp-ml)
5. [Reinforcement Learning](#5-reinforcement-learning)
6. [RLHF - Reinforcement Learning from Human Feedback](#6-rlhf---reinforcement-learning-from-human-feedback)
7. [Model Fit, Bias, Variance](#7-model-fit-bias-variance)
8. [Đánh Giá Model](#8-đánh-giá-model)
9. [Inferencing](#9-inferencing)
10. [Các Giai Đoạn ML Project](#10-các-giai-đoạn-ml-project)
11. [Hyperparameters](#11-hyperparameters)
12. [Khi Nào KHÔNG NÊN dùng ML](#12-khi-nào-không-nên-dùng-ml)
13. [Cây Quyết Định Nhanh](#13-cây-quyết-định-nhanh)
14. [Bảng So Sánh](#14-bảng-so-sánh)
15. [Exam Tips Tổng Hợp](#15-exam-tips-tổng-hợp)

---

## 1. PHÂN BIỆT KHÁI NIỆM

### 1.1 Hierarchy
```
AI (Artificial Intelligence)
    └── ML (Machine Learning)
            └── Deep Learning
                    └── Generative AI (GenAI)
```

| Khái niệm | Định nghĩa | Ví dụ |
|-----------|------------|-------|
| **AI** | Any technique that enables computers to mimic human intelligence | Chatbots, robotics |
| **ML** | Subset of AI - systems learn from data without explicit programming | Spam detection, recommendations |
| **Deep Learning** | ML using neural networks with multiple layers | Image recognition, NLP |
| **GenAI** | AI that creates new content (text, images, audio, code) | ChatGPT, image generators |

---

## 2. CÁC THUẬT NGỮ ML QUAN TRỌNG

### 2.1 Từ Viết Tắt Cần Nhớ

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

---

## 3. LOẠI DỮ LIỆU HUẤN LUYỆN

### 3.1 Labeled vs Unlabeled Data

```
┌─────────────────────────────────────────────────────────────┐
│                    TRAINING DATA                            │
├─────────────────────────┬───────────────────────────────────┤
│   LABELED DATA          │      UNLABELED DATA              │
├─────────────────────────┼───────────────────────────────────┤
│ • Input + Output labels │ • Input features ONLY           │
│ • For: Supervised      │ • For: Unsupervised Learning     │
│   Learning             │ • Algorithm finds patterns       │
│ • Example:             │ • Example:                       │
│   Image + "dog"/"cat"  │   Images without labels          │
└─────────────────────────┴───────────────────────────────────┘
```

| Loại | Mô tả | Ứng dụng |
|------|-------|----------|
| **Labeled Data** | Có cả input features VÀ output labels | Supervised Learning |
| **Unlabeled Data** | Chỉ có input features | Unsupervised Learning |

### 3.2 Structured vs Unstructured Data

| Loại | Đặc điểm | Ví dụ |
|------|----------|-------|
| **Structured Data** | Tổ chức theo rows/columns (tabular) | Excel, SQL database, time series |
| **Unstructured Data** | Không có format cụ thể | Text, images, audio, video |

> **🎯 EXAM TIP**: "Garbage in, garbage out" - Bad training data = Bad model

---

## 4. CÁC PHƯƠNG PHÁP ML

### 4.1 Supervised Learning
- **Dữ liệu**: Có nhãn (labeled)
- **Mục tiêu**: Map input → output đã biết
- **Types**:
  - **Classification**: Phân loại categories (spam/not spam)
  - **Regression**: Dự đoán giá trị liên tục (price prediction)

### 4.2 Unsupervised Learning
- **Dữ liệu**: Không có nhãn (unlabeled)
- **Mục tiêu**: Tìm patterns, structures

| Kỹ thuật | Mô tả | Ví dụ |
|----------|-------|-------|
| **Clustering** | Nhóm data points tương tự | Customer segmentation |
| **Association Rule Learning** | Tìm relationships | Market basket (bread + butter) |
| **Anomaly Detection** | Tìm outliers | Fraud detection |

### 4.3 Semi-Supervised Learning
- **Dữ liệu**: Ít labeled + Nhiều unlabeled
- **Kỹ thuật**: **Pseudo-labeling** - Model tự label dữ liệu unlabeled

### 4.4 Self-Supervised Learning
- Model tự tạo pseudo-labels từ unlabeled data
- **Pre-text tasks**: Predict next word, fill in the blank
- **Downstream tasks**: Các task cụ thể sau khi train
- **Nền tảng của**: GPT và LLMs

> **🎯 EXAM TIP**: Self-supervised = Model tự label chính nó mà KHÔNG cần human labeling

---

## 5. REINFORCEMENT LEARNING

### 5.1 Core Concepts

```
┌─────────────────────────────────────────────────────────────┐
│              REINFORCEMENT LEARNING                         │
│                                                             │
│    ┌─────────┐      Action      ┌─────────────┐           │
│    │  AGENT  │ ──────────────→ │ ENVIRONMENT │           │
│    │ (Robot) │ ←────────────── │   (Maze)    │           │
│    └─────────┘    Reward        └─────────────┘           │
│         ↑                                      │           │
│         └────────── Policy ───────────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

| Concept | Định nghĩa | Ví dụ |
|---------|------------|-------|
| **Agent** | Learner/decision maker | Robot trong maze |
| **Environment** | External system | Maze |
| **Action** | Choices made by agent | Up, Down, Left, Right |
| **Reward** | Feedback from environment | +100 (success), -10 (wall), -1 (step) |
| **Policy** | Strategy to determine action | Shortest path |
| **State** | Current situation | Robot's position |

### 5.2 Process
1. Agent observes environment
2. Agent selects action based on policy
3. Environment → new state + reward
4. Agent updates policy
5. Repeat (thousands/millions iterations)

### 5.3 Use Cases
- Gaming (Chess, Go)
- Robotics
- Finance (portfolio management)
- Autonomous vehicles

---

## 6. RLHF - REINFORCEMENT LEARNING FROM HUMAN FEEDBACK

### 6.1 Purpose
- Align AI models với human preferences
- Improve model responses beyond technical correctness

### 6.2 Process (4 Steps)

```
┌────────────────────────────────────────────────────────────────────┐
│                       RLHF PROCESS                                 │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  Step 1: Data Collection                                          │
│  ┌──────────────────┐                                            │
│  │ Human Prompts    │ → Human Responses (Ideal answers)          │
│  └──────────────────┘                                            │
│         ↓                                                         │
│  Step 2: Supervised Fine-Tuning                                   │
│  ┌──────────────────┐     Fine-tune base LLM                     │
│  │ Base LLM         │ ──────────────────────────────────┐        │
│  └──────────────────┘                                      ↓        │
│                                                            │        │
│  Step 3: Build Reward Model                                │        │
│  ┌──────────────────┐     Human Ranking                    │        │
│  │ Model outputs   │ ──────────────────────────────────→  │        │
│  └──────────────────┘                                      │        │
│                                                            ↓        │
│  Step 4: Optimize with RL                                    │        │
│  ┌──────────────────┐ ← Reward Model                       │        │
│  │ Fine-tuned LLM   │ ────────────────────────────────────┘        │
│  └──────────────────┘                                            │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

> **🎯 EXAM TIP**: RLHF is CRITICAL để make LLMs more helpful and aligned with human needs

---

## 7. MODEL FIT, BIAS, VARIANCE

### 7.1 Model Fit States

```
                    Training Performance
                        Good          Poor
                    ┌──────────┬──────────┐
           Good    │ BALANCED │OVERFITTING│
 Test              │  (Good)  │          │
Performance        ├──────────┼──────────┤
           Poor   │UNDERFIT  │  WORST   │
                    │  (High  │  (High   │
                    │  Bias)  │  Bias +  │
                    │         │  High    │
                    │         │  Variance│
                    └──────────┴──────────┘
```

| State | Training | Test | Giải pháp |
|-------|----------|------|----------|
| **Underfitting** | Poor | Poor | More complex model, add features |
| **Balanced** | Good | Good | ✅ Ideal |
| **Overfitting** | Excellent | Poor | More data, regularization, early stopping |

### 7.2 Bias
- Error between predicted và actual value
- **High Bias** = Underfitting (model too simple)
- Caused by: linear model on non-linear data

### 7.3 Variance
- How much model performance changes với different training data
- **High Variance** = Overfitting (model too complex)
- Model sensitive to training data changes

### 7.4 Bias-Variance Tradeoff

```
┌─────────────────────────────────────────────────────────────┐
│              BIAS-VARIANCE TRADE-OFF                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   High Bias + Low Variance  ──→ UNDERFITTING               │
│   - Model too simple                                      │
│   - Always wrong (far from center)                        │
│                                                             │
│   Low Bias + High Variance  ──→ OVERFITTING               │
│   - Model too complex                                     │
│   - Inconsistent (spread out)                             │
│                                                             │
│   Low Bias + Low Variance  ──→ BALANCED (IDEAL) ✅        │
│   - Just right                                             │
│   - Consistent + accurate                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. ĐÁNH GIÁ MODEL

### 8.1 Metrics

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

| Metric | Công thức | Khi nào dùng |
|--------|----------|--------------|
| **Accuracy** | (TP + TN) / Total | General performance |
| **Precision** | TP / (TP + FP) | Low false positives quan trọng (spam filter) |
| **Recall** | TP / (TP + FN) | Low false negatives quan trọng (cancer detection) |
| **F1 Score** | 2 × (P × R) / (P + R) | Balance precision và recall |
| **ROC AUC** | Area Under Curve | Classification ability, 1.0 = perfect |

> **🎯 EXAM TIP**: 
> - **Precision** = "Don't mark innocent as guilty" → Spam filter
> - **Recall** = "Don't miss the criminals" → Cancer detection, fraud

---

## 9. INFERENCING

### 9.1 Types of Inferencing

```
┌─────────────────────────────────────────────────────────────┐
│                    INFERENCING TYPES                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │ REAL-TIME       │  │ BATCH            │                │
│  │                  │  │                  │                │
│  │ • Immediate      │  │ • Large dataset  │                │
│  │ • Chatbots      │  │ • Data analysis  │                │
│  │ • Speed > Acc   │  │ • Accuracy > Speed│                │
│  └──────────────────┘  └──────────────────┘                │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │ EDGE             │  │ CLOUD            │                │
│  │                  │  │                  │                │
│  │ • Low latency    │  │ • Powerful model │                │
│  │ • Offline        │  │ • Higher latency │                │
│  │ • SLMs only      │  │ • Internet req   │                │
│  └──────────────────┘  └──────────────────┘                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

| Type | Ưu điểm | Nhược điểm | Use Case |
|------|---------|-----------|----------|
| **Real-Time** | Immediate response | Limited accuracy | Chatbots |
| **Batch** | Maximum accuracy | Slow (min/days) | Data analysis |
| **Edge** | Low latency, offline, low compute | Limited model (SLM only) | IoT, mobile |
| **Cloud** | Powerful models | Higher latency, internet required | Complex tasks |

### 9.2 Edge vs Cloud Decision
```
Cần offline capability?
├─ YES → Edge (SLM)
└─ NO ↓
    Cần low latency?
    ├─ YES → Edge
    └─ NO → Cloud
```

---

## 10. CÁC GIAI ĐOẠN ML PROJECT

### 10.1 Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ML PROJECT PHASES                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. BUSINESS GOALS                                                 │
│     Define value, budget, KPIs, success criteria                   │
│                                                                     │
│  2. FRAME AS ML PROBLEM                                           │
│     Determine if ML is appropriate                                 │
│                                                                     │
│  3. DATA PROCESSING                                               │
│     Collect → Convert → Centralize → Visualize                     │
│                                                                     │
│  4. FEATURE ENGINEERING                                            │
│     Create, transform, extract variables                            │
│     Correlation matrix analysis                                    │
│                                                                     │
│  5. MODEL DEVELOPMENT                                             │
│     Train → Tune hyperparameters → Evaluate                       │
│                                                                     │
│  6. DEPLOYMENT                                                     │
│     Real-time / Batch / Serverless / On-premises                   │
│                                                                     │
│  7. MONITORING & DEBUGGING                                         │
│     Detect drift, ensure performance                               │
│                                                                     │
│  8. CONTINUOUS IMPROVEMENT                                         │
│     Add new data → Retrain → Iterate                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 11. HYPERPARAMETERS

### 11.1 What are Hyperparameters?
- Settings define model structure và learning process
- Set **BEFORE** training begins

### 11.2 Key Hyperparameters

| Hyperparameter | Định nghĩa | High Value | Low Value |
|----------------|-----------|------------|-----------|
| **Learning Rate** | How fast model incorporates new data | Fast convergence, risk overshoot | Precise but slow |
| **Batch Size** | Data points processed at once | Faster but less stable | More stable but slower |
| **Number of Epochs** | Times to iterate over dataset | Overfitting | Underfitting |
| **Regularization** | Model flexibility control | Prevents overfitting | May underfit |

### 11.3 Preventing Overfitting
- Increase training data size ✅ PRIMARY ANSWER
- Early stopping
- Data augmentation
- Adjust hyperparameters

### 11.4 Tuning Methods
- Grid Search
- Random Search
- **SageMaker Automatic Model Tuning (AMT)**

---

## 12. KHI NÀO KHÔNG NÊN DÙNG ML

### 12.1 Deterministic Problems

```
┌─────────────────────────────────────────────────────────────┐
│              WHEN NOT TO USE ML                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Use ML when:                                           │
│     • Patterns are complex/hard to define                   │
│     • Large amount of data available                        │
│     • Need to generalize                                   │
│     • Probabilistic solutions OK                           │
│                                                             │
│  ❌ DON'T use ML when:                                     │
│     • Exact mathematical solution exists                   │
│     • Well-defined problem with clear rules                │
│     • Deterministic answers required                       │
│                                                             │
│  Example - DON'T use ML:                                   │
│  "A deck has 5 red, 3 blue, 2 yellow cards."              │
│  "What is probability of drawing a blue card?"             │
│  → Answer: 3/10 = 0.3 (EXACT, write code instead)         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> **🎯 EXAM TIP**: Look for problems với exact answers required - Write code, not ML

---

## 13. CÂY QUYẾT ĐỊNH NHANH

### 13.1 Problem Type Decision Tree
```
Cần giải quyết problem?
│
├─ Deterministic (exact solution)?
│  ├─ YES → Viết code, KHÔNG dùng ML
│  │
│  └─ NO (complex patterns) ↓
│
├─ Có labeled data?
│  ├─ YES → Supervised Learning
│  │  ├─ Classification (categories) → SVM, Neural Networks
│  │  └─ Regression (continuous) → XGBoost, Linear Regression
│  │
│  ├─ NO ↓
│  │  ├─ Clustering → K-Means
│  │  ├─ Association → Apriori
│  │  └─ Anomaly Detection → Isolation Forest
│  │
│  └─ Một ít labeled + nhiều unlabeled?
│     └─ Semi-Supervised / Self-Supervised
│
└─ Cần tối ưu hóa qua rewards?
   └─ Reinforcement Learning
```

### 13.2 Model Fit Decision Tree
```
Model performance?
│
├─ Training: Poor, Test: Poor
│  └─ UNDERFITTING (High Bias)
│     ├─ Solution: Use more complex model
│     ├─ Add more features
│     └─ Reduce regularization
│
├─ Training: Excellent, Test: Poor
│  └─ OVERFITTING (High Variance)
│     ├─ Solution: More training data
│     ├─ Early stopping
│     └─ Regularization
│
└─ Training: Good, Test: Good
   └─ BALANCED ✅
```

### 13.3 Evaluation Metrics Decision Tree
```
Cần optimize?
│
├─ Low False Positives (spam = don't block good email)
│  └─ High Precision
│
├─ Low False Negatives (cancer = don't miss sick patients)
│  └─ High Recall
│
├─ Balance Precision & Recall?
│  └─ F1 Score
│
└─ Compare classification models?
   └─ ROC AUC
```

### 13.4 Inferencing Decision Tree
```
Inference type?
│
├─ Immediate response needed?
│  ├─ YES → Real-Time
│  │  └─ Speed > Accuracy
│  │
│  └─ NO (process large dataset) ↓
│     ├─ Batch Processing
│     │  └─ Accuracy > Speed
│     │
│     └─ Offline/Low latency needed?
│        ├─ YES → Edge (SLM)
│        └─ NO → Cloud
```

---

## 14. BẢNG SO SÁNH

### 14.1 ML Approaches Comparison

| Approach | Data Type | Labels | Use Case | Examples |
|----------|-----------|--------|----------|---------|
| **Supervised** | Labeled | Required | Classification, Regression | Spam detection, price prediction |
| **Unsupervised** | Unlabeled | Not needed | Clustering, Anomaly | Customer segmentation, fraud |
| **Semi-Supervised** | Mixed | Few needed | Large unlabeled datasets | Image classification |
| **Self-Supervised** | Unlabeled | Auto-generated | Pre-training foundation models | GPT, BERT pretraining |
| **Reinforcement** | Environment | Rewards | Decision making | Gaming, robotics |

### 14.2 Key Terms Summary

| Term | What it is | When to remember |
|------|-----------|-----------------|
| GPT | Generative Pre-trained Transformer | Language generation |
| BERT | Bidirectional Encoder | Translation |
| RNN | Recurrent Neural Network | Sequential data |
| ResNet | Residual Network | Image recognition |
| SVM | Support Vector Machine | Classification |
| GAN | Generative Adversarial Network | Data augmentation |
| XGBoost | Extreme Gradient Boosting | Regression/Classification |
| WaveNet | - | Audio/speech synthesis |

### 14.3 RLHF Process Summary

| Step | Action | Output |
|------|--------|--------|
| 1 | Data Collection | Human prompts + responses |
| 2 | Supervised Fine-Tuning | Fine-tuned LLM |
| 3 | Build Reward Model | Reward model from human ranking |
| 4 | Optimize with RL | Final aligned LLM |

### 14.4 Bias vs Variance Summary

| Scenario | Bias | Variance | Problem | Solution |
|----------|------|----------|---------|----------|
| Underfitting | High | Low | Model too simple | More features, complex model |
| Overfitting | Low | High | Model too complex | More data, regularization |
| Balanced | Low | Low | ✅ Ideal | Maintain |

### 14.5 Metrics Comparison

| Metric | Formula | Focus | Use Case |
|--------|---------|-------|----------|
| Accuracy | (TP+TN)/Total | Overall correctness | Balanced data |
| Precision | TP/(TP+FP) | False positives | Spam detection |
| Recall | TP/(TP+FN) | False negatives | Medical diagnosis |
| F1 Score | 2×P×R/(P+R) | Balance P and R | Imbalanced data |
| ROC AUC | Area under ROC | Classification quality | Model comparison |

---

## 15. EXAM TIPS TỔNG HỢP

### 15.1 Quick Reminders

1. ✅ **Hierarchy**: AI → ML → Deep Learning → GenAI
2. ✅ **GAN = data augmentation** (create fake data)
3. ✅ **ResNet = images** 
4. ✅ **WaveNet = audio**
5. ✅ **RNN = sequential data** (time series, text)
6. ✅ **RLHF**: Human feedback → Reward model → Optimize LLM
7. ✅ **Overfitting = High Variance** (training good, test bad)
8. ✅ **Underfitting = High Bias** (training bad)
9. ✅ **Precision = low FP** (spam filter)
10. ✅ **Recall = low FN** (cancer detection)
11. ✅ **Edge = SLMs only, low latency, offline**
12. ✅ **Deterministic problems = Write code, not ML**
13. ✅ **Hyperparameters set before training**: Learning rate, batch size, epochs
14. ✅ **ML Project is iterative**: Loop back for more data/features
15. ✅ **"Garbage in, garbage out"** = Bad data = Bad model

### 15.2 Common Exam Questions Pattern

| Question Type | Answer Pattern |
|---------------|----------------|
| "When NOT to use ML" | Deterministic, exact solution exists |
| "Which metric for spam?" | Precision (low FP) |
| "Which metric for cancer?" | Recall (low FN) |
| "Overfitting solution?" | More training data (primary) |
| "Edge device limitation?" | SLMs only, limited compute |
| "GAN use case?" | Data augmentation |
| "RLHF purpose?" | Align model với human preferences |

---

## 📝 SUMMARY

> **Key Takeaways:**
> 1. Hiểu sự khác biệt giữa AI, ML, Deep Learning, GenAI
> 2. Nhớ các thuật ngữ quan trọng: GPT, BERT, RNN, ResNet, GAN
> 3. Biết khi nào dùng ML và khi nào KHÔNG dùng ML
> 4. Hiểu Bias-Variance tradeoff và overfitting/underfitting
> 5. Chọn đúng metrics: Precision vs Recall
> 6. Nắm vững RLHF process
> 7. Biết Edge vs Cloud trade-offs

---

**Created for AWS Certified AI Practitioner (AIF-C01) Exam**
