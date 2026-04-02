# 🎯 AWS MANAGED AI SERVICES - AIF-C01 EXAM REVIEW

> **File tham khảo cấu trúc từ aws-saa-c03: L-quyet-dinh-nhanh.md & Q-service-comparisons.md**

---

## 📋 MỤC LỤC

1. [Tổng Quan AWS Managed AI Services](#1-tổng-quan-aws-managed-ai-services)
2. [Các Service Chính](#2-các-service-chính)
3. [Lý Thuyết Trọng Tâm](#3-lý-thuyết-trọng-tâm)
4. [Exam Tips Tổng Hợp](#4-exam-tips-tổng-hợp)
5. [Cây Quyết Định Nhanh](#5-cây-quyết-định-nhanh)
6. [Bảng So Sánh Services](#6-bảng-so-sánh-services)
7. [Tóm Tắt Nhanh](#7-tóm-tắt-nhanh)

---

## 1. TỔNG QUAN AWS MANAGED AI SERVICES

### 1.1 Tại Sao Sử Dụng AWS Managed AI Services?

```
┌─────────────────────────────────────────────────────────────┐
│            WHY AWS MANAGED AI SERVICES                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Pre-trained ML services                                 │
│  ✅ Specialized cho từng use case cụ thể                   │
│  ✅ Available in many regions                                │
│  ✅ Always available (redundancy, multi-AZ)                 │
│  ✅ Specialized CPU/GPU for best performance                │
│  ✅ Token-based pricing (pay only for what you use)         │
│  ✅ Provision throughput for predictable workloads           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Các Dịch Vụ Chính

| Service | Chức Năng | Type |
|---------|-----------|------|
| **Amazon Comprehend** | NLP - phân tích text | NLP |
| **Amazon Translate** | Dịch ngôn ngữ | NLP |
| **Amazon Transcribe** | Speech → Text | Speech |
| **Amazon Polly** | Text → Speech | Speech |
| **Amazon Rekognition** | Image/Video analysis | Vision |
| **Amazon Textract** | Extract text từ documents | Document |
| **Amazon Lex** | Build chatbots | Chatbot |
| **Amazon Kendra** | Document search | Search |
| **Amazon Personalize** | Recommendations | Recommendations |
| **Amazon Forecast** | Time-series forecasting | Forecasting |
| **Amazon Comprehend Medical** | Medical NLP | Healthcare |
| **Amazon Transcribe Medical** | Medical speech-to-text | Healthcare |
| **Amazon Augmented AI (A2I)** | Human review | ML Operations |
| **AWS DeepRacer** | Learn RL | Learning |
| **Amazon Mechanical Turk** | Crowdsourcing | Data Labeling |

---

## 2. CÁC SERVICE CHÍNH

### 2.1 NLP Services

#### Amazon Comprehend
- **Chức năng**: Natural Language Processing (NLP)
- **Loại**: Fully managed, serverless
- **Tính năng**:
  - Extract key phrases, places, people, brands, events
  - Sentiment analysis (positive/negative)
  - Tokenization và part of speech
  - Organize documents by topics
  - **Named Entity Recognition (NER)**: Extract person, place, organization, date
  - **Custom Classification**: Define categories riêng
  - **Custom Entity Recognition**: Extract business-specific entities

> **🎯 EXAM TIP**: Comprehend = NLP for text analysis, sentiment, NER

#### Amazon Translate
- **Chức năng**: Natural language translation
- **Use case**: Localize websites và applications cho international users

> **🎯 EXAM TIP**: Translate = Language localization

### 2.2 Speech Services

#### Amazon Transcribe
- **Chức năng**: Automatic Speech Recognition (ASR) - Speech → Text
- **Tính năng**:
  - **PII Redaction**: Remove personally identifiable information
  - **Automatic Language Identification**: Multilingual audio
  - **Custom Vocabularies**: Domain-specific terms, acronyms
  - **Custom Language Models**: Context understanding
  - **Toxicity Detection**: Detect harassment, hate speech, threats

> **🎯 EXAM TIP**: Transcribe = Speech to Text, PII removal, toxicity detection

#### Amazon Polly
- **Chức năng**: Text-to-Speech (TTS)
- **Tính năng**:
  - **Lexicons**: Define how to pronounce (AWS → "Amazon Web Services")
  - **SSML**: Speech Synthesis Markup Language - control pronunciation, emphasis
  - **Voice Engines**: Neural, Standard, Long-form, Generative
  - **Speech Marks**: Word/sentence timing information

> **🎯 EXAM TIP**: Polly = Text to Speech, SSML, lexicons

### 2.3 Vision Services

#### Amazon Rekognition
- **Chức năng**: Image và Video analysis
- **Use cases**:
  - Object, scene, text detection
  - Facial analysis và search
  - Celebrity recognition
  - Content moderation
  - Pathing (sports analysis)
  - **Face Liveness**: Detect real vs fake face

- **Advanced Features**:
  - **Custom Labels**: Identify custom products/logos (few hundred images)
  - **Content Moderation**: Detect inappropriate content
  - **Custom Moderation Adapter**: Custom moderation rules

> **🎯 EXAM TIP**: Rekognition = Image/Video analysis, faces, labels, moderation

### 2.4 Document Services

#### Amazon Textract
- **Chức năng**: Extract text, handwriting, data từ scanned documents
- **Use cases**:
  - Financial services (invoices, reports)
  - Healthcare (medical records, insurance claims)
  - Public sector (tax forms, ID documents)
- **Extract**: Text, forms (key-value), tables

> **🎯 EXAM TIP**: Textract = Extract text from scanned documents, PDFs, images

### 2.5 Chatbot & Conversation

#### Amazon Lex
- **Chức năng**: Build chatbots (voice/text)
- **Tính năng**:
  - Conversational AI
  - Multiple languages
  - **Intents**: User intentions
  - **Slots**: Input parameters (city, date, etc.)
  - **Lambda Integration**: Fulfill intents
  - **Amazon Connect Integration**: Call center
  - **Kendra Integration**: Search

> **🎯 EXAM TIP**: Lex = Chatbots, intents, slots, Lambda integration

### 2.6 Search

#### Amazon Kendra
- **Chức năng**: Enterprise document search service
- **Tính năng**:
  - Natural language search (like Google)
  - Extract answers from documents
  - **Data Sources**: Text, PDF, HTML, Word, PowerPoint, FAQs
  - **Incremental Learning**: Learn from user feedback
  - **Fine-tune Search**: By importance, freshness, custom filters

> **🎯 EXAM TIP**: Kendra = Document search, natural language queries

### 2.7 Recommendations & Forecasting

#### Amazon Personalize
- **Chức năng**: Real-time personalized recommendations
- **Use case**: Same technology as Amazon.com
- **Recipes** (algorithms):
  - USER_PERSONALIZATION: Item recommendations
  - PERSONALIZED_RANKING: Rank items for user
  - TRENDING_NOW / POPULARITY_COUNT: Trending items
  - RELATED_ITEMS: Similar items
  - NEXT_BEST_ACTION: Recommend actions
  - ITEM_AFFINITY: User segments

> **🎯 EXAM TIP**: Personalize = Recommendations, personalization (NOT forecasting)

#### Amazon Forecast
- **Chức năng**: Time-series forecasting
- **Use case**: Demand planning, financial planning, resource planning
- **Benefit**: 50% more accurate than looking at data alone
- **Input**: Historical time-series data + features (prices, traffic, location)

> **🎯 EXAM TIP**: Forecast = Time-series forecasting (NOT Personalize)

### 2.8 Healthcare AI

#### Amazon Comprehend Medical
- **Chức năng**: NLP for medical text
- **Tính năng**:
  - Detect medical conditions, medications, procedures
  - Protected Health Information (PHI) detection
  - Extract relationships (dosage, frequency)
  - HIPAA compliant

#### Amazon Transcribe Medical
- **Chức năng**: Speech-to-text for medical
- **Tính năng**:
  - Medical terminology recognition
  - HIPAA compliant
  - Real-time or batch

> **🎯 EXAM TIP**: Medical versions = HIPAA compliance, medical terminology

### 2.9 ML Operations

#### Amazon Augmented AI (A2I)
- **Chức năng**: Human review of ML predictions
- **Workflow**:
  ```
  Input → ML Model → Confidence Check
                              │
              ┌───────────────┴───────────────┐
              ↓                               ↓
        High Confidence                  Low Confidence
        (Return immediately)           (Send to Human Review)
                                              ↓
                                    Human Review
                                              ↓
                                    Feedback to Model
  ```
- **Human Workforce Options**:
  - Your own employees
  - AWS contractors (500,000+)
  - Amazon Mechanical Turk
  - Pre-screened vendors
- **Use cases**: Content moderation, document review, AI model validation

> **🎯 EXAM TIP**: A2I = Human review of ML predictions, low confidence cases

### 2.10 Learning & Data Labeling

#### AWS DeepRacer
- **Chức năng**: Learn Reinforcement Learning
- **Components**:
  - 1/18 scale autonomous vehicles
  - DeepRacer Console (train/evaluate)
  - 3D simulated environment
  - DeepRacer League (global racing)
- **Use case**: Learn RL through racing

> **🎯 EXAM TIP**: DeepRacer = Learn RL through racing

#### Amazon Mechanical Turk (MTurk)
- **Chức năng**: Crowdsourcing marketplace
- **Use case**: Human tasks (image labeling, data collection)
- **Integration**: Amazon A2I, SageMaker Ground Truth
- **Pricing**: Set reward per task

> **🎯 EXAM TIP**: MTurk = Human labeling, crowdsourcing

### 2.11 AI Hardware

#### AWS Trainium
- **Purpose**: ML chips for training deep learning models
- **Instance**: Trn1
- **Benefit**: 50% cost reduction vs GPU instances
- **Use**: Training models with 100B+ parameters

#### AWS Inferentia
- **Purpose**: ML chips for inference
- **Instance**: Inf1, Inf2
- **Benefit**: 
  - 4x throughput vs GPU
  - 70% cost reduction
- **Use**: Low-cost, high-performance inference

> **🎯 EXAM TIP**: Trainium = Training, Inferentia = Inference

---

## 3. LÝ THUYẾT TRỌNG TÂM

### 3.1 Key Concepts

| Concept | Service | Description |
|---------|---------|-------------|
| **NER** | Comprehend | Named Entity Recognition - extract person, place, org |
| **Sentiment** | Comprehend | Positive/negative text analysis |
| **Custom Classification** | Comprehend | Define own categories |
| **PII Redaction** | Transcribe | Remove personal info |
| **Toxicity Detection** | Transcribe | Detect harmful content |
| **SSML** | Polly | Control speech output |
| **Lexicons** | Polly | Custom pronunciation |
| **Custom Labels** | Rekognition | Identify custom objects |
| **Content Moderation** | Rekognition | Filter inappropriate content |
| **Intents** | Lex | User intentions |
| **Slots** | Lex | Input parameters |
| **Recipes** | Personalize | Recommendation algorithms |
| **A2I** | Augmented AI | Human review workflow |

### 3.2 Service Relationships

```
┌─────────────────────────────────────────────────────────────┐
│                  SERVICE RELATIONSHIPS                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Transcribe (Audio) → Text                                  │
│       ↓                                                     │
│  Comprehend Medical (Medical Text) → Structured Data        │
│                                                             │
│  Lex (Chatbot) → Lambda (Backend)                          │
│       ↓                                                     │
│  Kendra (Search)                                            │
│                                                             │
│  Rekognition (Image) → A2I (Human Review)                   │
│       ↓                                                     │
│  Textract (Document) → Comprehend (Analysis)                │
│                                                             │
│  Mechanical Turk (Labeling) → Ground Truth                  │
│       ↓                                                     │
│  A2I (Human Review) → Model Improvement                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. EXAM TIPS TỔNG HỢP

### 4.1 Quick Service Identification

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

### 4.2 Common Exam Patterns

| Question Pattern | Answer |
|-----------------|--------|
| "Analyze text for sentiment" | Comprehend |
| "Convert speech to text" | Transcribe |
| "Build conversational bot" | Lex |
| "Search documents naturally" | Kendra |
| "Product recommendations" | Personalize |
| "Predict future sales" | Forecast |
| "Extract from PDF" | Textract |
| "Detect faces in images" | Rekognition |
| "Human review of predictions" | A2I |
| "Label images at scale" | Mechanical Turk |

### 4.3 Key Differences

| Similar Services | Difference |
|-----------------|-----------|
| Comprehend vs Comprehend Medical | Medical has HIPAA, medical terminology |
| Transcribe vs Transcribe Medical | Medical has HIPAA, medical terms |
| Personalize vs Forecast | Personalize = recommendations, Forecast = time-series |
| Lex vs Kendra | Lex = chatbots, Kendra = search |
| Rekognition vs Textract | Rekognition = images/video, Textract = documents |

---

## 5. CÂY QUYẾT ĐỊNH NHANH

### 5.1 Service Selection Decision Tree

```
Cần giải quyết vấn đề gì?
│
├─ Xử lý text (phân tích, sentiment)?
│  └─ Comprehend
│
├─ Dịch ngôn ngữ?
│  └─ Translate
│
├─ Speech ↔ Text?
│  ├─ Speech → Text → Transcribe
│  └─ Text → Speech → Polly
│
├─ Image/Video?
│  ├─ Analyze objects/faces → Rekognition
│  └─ Extract text from image → Textract
│
├─ Chatbot?
│  └─ Lex
│
├─ Search documents?
│  └─ Kendra
│
├─ Recommendations?
│  └─ Personalize
│
├─ Forecasting?
│  └─ Forecast
│
├─ Human review?
│  └─ A2I
│
└─ Label data?
   └─ Mechanical Turk
```

### 5.2 Feature Selection Decision Tree

```
Transcribe - Cần tính năng gì?
│
├─ Remove PII?
│  └─ PII Redaction
│
├─ Multiple languages?
│  └─ Automatic Language ID
│
├─ Special terms?
│  ├─ Domain-specific → Custom Vocabulary
│  └─ Context → Custom Language Model
│
└─ Detect harmful content?
   └─ Toxicity Detection
```

```
Comprehend - Cần tính năng gì?
│
├─ Extract entities?
│  └─ Named Entity Recognition (NER)
│
├─ Categorize documents?
│  ├─ Pre-defined → Topic Modeling
│  └─ Custom → Custom Classification
│
└─ Extract specific terms?
   └─ Custom Entity Recognition
```

```
Rekognition - Cần tính năng gì?
│
├─ Find custom objects?
│  └─ Custom Labels
│
├─ Filter inappropriate content?
│  ├─ Pre-defined → Content Moderation
│  └─ Custom → Custom Moderation Adapter
│
├─ Face verification?
│  └─ Face Search/Verification
│
└─ Real face detection?
   └─ Face Liveness
```

### 5.3 Healthcare Decision Tree

```
Cần HIPAA compliance?
│
├─ Speech → Text (Medical)?
│  └─ Transcribe Medical
│
└─ Text analysis (Medical)?
   └─ Comprehend Medical
```

---

## 6. BẢNG SO SÁNH SERVICES

### 6.1 NLP Services Comparison

| Service | Input | Output | Use Case |
|---------|-------|--------|----------|
| **Comprehend** | Text | Insights, entities, sentiment | Text analysis |
| **Translate** | Text (any language) | Text (target language) | Translation |
| **Transcribe** | Audio | Text | Speech-to-text |
| **Polly** | Text | Audio (speech) | Text-to-speech |
| **Textract** | Images/PDFs | Text, tables, forms | Document extraction |

### 6.2 Personalize vs Forecast

| Feature | Personalize | Forecast |
|---------|-------------|----------|
| **Purpose** | Recommendations | Time-series forecasting |
| **Input** | User behavior, preferences | Historical time-series data |
| **Output** | Personalized items | Future values |
| **Use case** | Product recommendations | Demand planning |
| **Recipes** | USER_PERSONALIZATION | ARIMA, DeepAR+ |
| **NOT** | Forecasting | Recommendations |

### 6.3 Lex Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Intent** | User intention | BookHotel, OrderPizza |
| **Slot** | Required parameter | City, Date, RoomType |
| **Fulfillment** | Action to take | Lambda function |
| **Prompt** | Question to user | "Which city?" |

### 6.4 Hardware for AI

| Chip | Purpose | Instance | Benefit |
|------|---------|----------|---------|
| **GPU (P/G)** | General ML | P3, P4, G4 | Versatile |
| **Trainium** | Training | Trn1 | 50% cost reduction |
| **Inferentia** | Inference | Inf1, Inf2 | 4x throughput, 70% cost reduction |

### 6.5 Human Review Integration

| Service | Human Review Option |
|---------|-------------------|
| **A2I** | Built-in human review workflow |
| **Mechanical Turk** | Crowdsourcing marketplace |
| **Rekognition** | Content moderation → A2I |
| **Ground Truth** | Data labeling |

---

## 7. TÓM TẮT NHANH

### 7.1 Service by Category

```
📝 TEXT/NLP
   • Comprehend - Text analysis, sentiment, NER
   • Translate - Language translation

🎤 SPEECH
   • Transcribe - Speech to text
   • Polly - Text to speech

🖼️ VISION
   • Rekognition - Image/video analysis
   • Textract - Document text extraction

💬 CONVERSATION
   • Lex - Chatbots

🔍 SEARCH
   • Kendra - Enterprise search

📊 DATA
   • Personalize - Recommendations
   • Forecast - Time-series forecasting

🏥 HEALTHCARE
   • Comprehend Medical - Medical NLP
   • Transcribe Medical - Medical STT

⚙️ ML OPS
   • A2I - Human review
   • Mechanical Turk - Data labeling
   • DeepRacer - Learn RL

💻 HARDWARE
   • Trainium - Training (Trn1)
   • Inferentia - Inference (Inf1/Inf2)
```

### 7.2 Key Exam Points

1. ✅ **Comprehend** = NLP, sentiment, NER
2. ✅ **Transcribe** = Speech-to-text, PII removal
3. ✅ **Polly** = Text-to-speech, SSML, lexicons
4. ✅ **Rekognition** = Images, faces, labels, moderation
5. ✅ **Lex** = Chatbots, intents, slots
6. ✅ **Kendra** = Document search
7. ✅ **Personalize** = Recommendations (NOT forecasting)
8. ✅ **Forecast** = Time-series (NOT recommendations)
9. ✅ **A2I** = Human review workflow
10. ✅ **Medical services** = HIPAA compliance
11. ✅ **Trainium** = Training, **Inferentia** = Inference

---

**Created for AWS Certified AI Practitioner (AIF-C01) Exam**
