# 🌟 AMAZON BEDROCK - ÔN TẬP AIF-C01

> **Tổng hợp kiến thức từ bài giảng + Tài liệu AWS**

---

## 📋 MỤC LỤC

1. [Tổng quan Generative AI & Foundation Models](#1-tổng-quan-generative-ai--foundation-models)
2. [Amazon Bedrock Overview](#2-amazon-bedrock-overview)
3. [RAG & Knowledge Bases](#3-rag--knowledge-bases)
4. [Agents](#4-agents)
5. [Guardrails](#5-guardrails)
6. [Fine-tuning & Model Customization](#6-fine-tuning--model-customization)
7. [FM Evaluation](#7-fm-evaluation)
8. [Pricing & Cost Optimization](#8-pricing--cost-optimization)
9. [Cây Quyết Định](#9-cây-quyết-định)
10. [Bảng Tổng Hợp](#10-bảng-tổng-hợp)
11. [Exam Tips](#11-exam-tips)

---

## 1. TỔNG QUAN GENERATIVE AI & FOUNDATION MODELS

### 🔰 Khái niệm cơ bản

```
AI > Machine Learning > Deep Learning > Generative AI
```

| Khái niệm | Định nghĩa |
|-----------|------------|
| **Generative AI (GenAI)** | Tạo ra dữ liệu mới tương tự dữ liệu huấn luyện (text, images, audio, code, video) |
| **Foundation Model (FM)** | Model lớn, được train trên dữ liệu lớn, có thể adapt nhiều tasks |
| **Large Language Model (LLM)** | Loại AI dựa trên FM, tạo text giống con người |
| **Non-deterministic** | Output không cố định - cùng prompt cho kết quả khác nhau |

### 🔄 Cách LLM hoạt động

```
Prompt → Model (tính xác suất từ tiếp theo) → Output
```

**Ví dụ:** "After the rain, the streets were..."
- wet: 40%
- flooded: 25%
- slippery: 15%
- ...

→ Model chọn từ dựa trên probability → **Non-deterministic**

### 🖼️ GenAI cho Images (Diffusion Model)

```
Forward Diffusion: Image → Add noise → Noise
Reverse Diffusion: Noise + Prompt → De-noise → Image
```

### 📊 Các Foundation Model Providers

| Provider | Models nổi bật |
|----------|-----------------|
| **OpenAI** | GPT-4o, GPT-4 |
| **Meta** | Llama 2, Llama 3 |
| **Anthropic** | Claude 3 (Haiku, Sonnet, Opus) |
| **AI21 Labs** | Jurassic-2 |
| **Cohere** | Command, Embed |
| **Stability AI** | Stable Diffusion |
| **Amazon** | Titan Text, Titan Embeddings, Titan Image |

---

## 2. AMAZON BEDROCK OVERVIEW

### 🌟 Đặc điểm chính

| Đặc điểm | Mô tả |
|----------|-------|
| **Fully Managed** | Không cần quản lý infrastructure |
| **Unified API** | Một API cho tất cả models |
| **Pay-per-use** | Chỉ trả tiền cho what you use |
| **Data Privacy** | Data không rời account của bạn |
| **Security & Governance** | IAM, VPC, Encryption |

### 🏗️ Kiến trúc Amazon Bedrock

```
┌─────────────────────────────────────────────────────────┐
│                    Amazon Bedrock                        │
├─────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Playground │  │ Knowledge    │  │   Agents     │  │
│  │   (Chat)     │  │   Bases      │  │              │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
├─────────────────────────────────────────────────────────┤
│  Foundation Models (FMs)                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐        │
│  │Claude│ │Llama │ │Titan │ │Jurassic│ │...   │        │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘        │
├─────────────────────────────────────────────────────────┤
│  Unified API                                            │
└─────────────────────────────────────────────────────────┘
```

### 🔑 Key Features

1. **Playground** - Thử nghiệm models với prompts
2. **Fine-tuning** - Customize models với data của bạn
3. **RAG / Knowledge Bases** - Kết nối với external data
4. **Agents** - Thực hiện multi-step tasks
5. **Guardrails** - Kiểm soát content
6. **FM Evaluation** - Đánh giá model performance

---

## 3. RAG & KNOWLEDGE BASES

### 📚 RAG là gì?

> **R**etrieval **A**ugmented **G**eneration

```
User Query → Search in Knowledge Base → Retrieve Relevant Docs 
→ Augment Prompt → Foundation Model → Generate Response
```

### 🎯 Tại sao cần RAG?

| Vấn đề | Giải pháp RAG |
|--------|----------------|
| FM chỉ biết đến cutoff date | Lấy data mới nhất từ KB |
| FM không biết company data | Kết nối với S3, Confluence... |
| Cần citations/sources | Trả lời kèm reference |
| Tránh hallucination | Grounded responses |

### 🗄️ Vector Database Options

| Database | Loại | Use Case |
|----------|------|----------|
| **Amazon OpenSearch Serverless** | Search/Analytics | Default, high performance KNN |
| **Amazon DocumentDB** | NoSQL (MongoDB compat) | Real-time similarity queries |
| **Amazon Aurora (PostgreSQL/MySQL)** | Relational | Existing infrastructure |
| **Amazon Neptune** | Graph | Graph-based retrieval |
| **Pinecone** | Vector | Third-party managed |
| **Redis** | In-memory | Low latency |

### 📝 Embeddings Model

- **Amazon Titan Embeddings**
- **Cohere Embed**

> Embeddings model ≠ Foundation model (có thể khác nhau)

### 📦 Data Sources cho Knowledge Base

- **Amazon S3** (files, documents)
- **Confluence**
- **Microsoft SharePoint**
- **Salesforce**
- **Web Crawler**

### 🔄 RAG Workflow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  S3 Files   │───▶│  Chunking   │───▶│ Embeddings  │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ User Query  │───▶│   Search    │───▶│  Retrieve   │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              ▼
                   ┌─────────────┐    ┌─────────────┐
                   │   Generate  │◀───│ Augment     │
                   │   Response  │    │   Prompt    │
                   └─────────────┘    └─────────────┘
```

---

## 4. AGENTS

### 🤖 Agent là gì?

> Agent = Model + Action Groups + Knowledge Bases

**Điểm khác biệt:**
- **Model**: Chỉ trả lời câu hỏi
- **Agent**: Nghĩ + Hành động + Tác động đến hệ thống

### ⚡ Agent Capabilities

| Chức năng | Mô tả |
|-----------|-------|
| **Multi-step tasks** | Thực hiện nhiều bước phức tạp |
| **API Integration** | Gọi external APIs |
| **Database operations** | Đọc/ghi database |
| **Infrastructure** | Deploy applications, create resources |

### 🏗️ Agent Architecture

```
User Request
      │
      ▼
┌─────────────────────────────────────────┐
│           Bedrock Agent                 │
├─────────────────────────────────────────┤
│  1. Analyze Request                    │
│  2. Determine Action Groups needed      │
│  3. Use Knowledge Bases (if needed)    │
│  4. Create Execution Plan (CoT)        │
│  5. Execute Actions                     │
│  6. Synthesize Response                 │
└─────────────────────────────────────────┘
```

### 🔧 Action Groups

| Component | Mô tả |
|-----------|-------|
| **OpenAPI Schema** | Định nghĩa available APIs |
| **Lambda Functions** | Code xử lý action |
| **Knowledge Bases** | Context augmentation |

### 🔄 Chain of Thought (CoT)

```
Task: "Order laptop for John and email him"

Step 1: Get product details (API call)
Step 2: Check inventory (API call)
Step 3: Create order (API call)
Step 4: Get John email (API call)
Step 5: Send confirmation email (API call)
Step 6: Synthesize response
```

### 🔍 Tracing

- Xem được từng bước agent thực hiện
- Debug dễ dàng
- Theo dõi execution flow

---

## 5. GUARDRAILS

### 🛡️ Guardrails là gì?

> Kiểm soát interaction giữa users và Foundation Models

### 🎯 Chức năng chính

| Chức năng | Mô tả |
|-----------|-------|
| **Content Filters** | Block inappropriate content |
| **Topic Restrictions** | Ngăn chặn responses về certain topics |
| **PII Protection** | Mask/remove personally identifiable information |
| **Contextual Grounding** | Detect hallucinations |

### 📋 Content Filters

```
┌────────────────────────────────────────┐
│         Guardrails                     │
├────────────────────────────────────────┤
│  ✓ Hate speech                         │
│  ✓ Violence                            │
│  ✓ Sexually explicit                   │
│  ✓ Insults                             │
│  ✓ ...                                 │
└────────────────────────────────────────┘
```

### 🔐 PII Examples

- Names
- Email addresses
- Phone numbers
- Social Security Numbers
- Credit card numbers

### 📊 Monitoring

- Theo dõi inputs vi phạm
- Điều chỉnh rules
- Analytics dashboard

---

## 6. FINE-TUNING & MODEL CUSTOMIZATION

### 🎛️ Các phương pháp Customization

| Phương pháp | Data type | Mục đích |
|-------------|-----------|----------|
| **Prompt Engineering** | - | Không tốn cost, điều chỉnh output |
| **RAG** | External | Thêm knowledge, không thay weights |
| **Instruction Fine-tuning** | Labeled (prompt-response) | Thay đổi behavior/style |
| **Continued Pre-training** | Unlabeled | Domain adaptation |
| **Reinforcement Fine-tuning** | Rewards | Optimize specific tasks |

### 📝 Instruction-based Fine-tuning

```
Data format: Prompt-Completion pairs (labeled)

Prompt: "Who is Stephane Maarek?"
Completion: "Stephane Maarek is an AWS instructor..."
```

**Use cases:**
- Chatbot với specific persona/tone
- Domain-specific responses
- Specific task improvement

### 📚 Continued Pre-training (Domain Adaptation)

```
Data format: Unlabeled text (chỉ có input)

Input: "Financial data... Q1 revenue... EPS..."
```

**Use cases:**
- Teach acronyms/terminology
- Industry-specific knowledge
- Expert in specific domain

### 💰 Pricing khi Fine-tune

| Loại | Pricing Model | Required |
|------|---------------|----------|
| Base Models (On-Demand) | Token-based | ✗ |
| Base Models (Provisioned) | Commitment | ✓ |
| **Fine-tuned Models** | **Provisioned Throughput** | **BẮT BUỘC** |

### 📊 Transfer Learning

> **Broad concept:** Sử dụng pre-trained model cho new related task

- Fine-tuning = một loại của Transfer Learning
- Concept quan trọng trong exam

---

## 7. FM EVALUATION

### 📈 Evaluation Methods

| Method | Mô tả |
|--------|-------|
| **Automatic Evaluation** | AI judge model đánh giá |
| **Human Evaluation** | Humans đánh giá |

### 📊 Metrics

| Metric | Use Case |
|--------|----------|
| **ROUGE** | Summarization, Translation |
| **BLEU** | Machine Translation |
| **BERTScore** | Semantic similarity |
| **Perplexity** | Prediction confidence (lower = better) |

### 📋 Built-in Task Types

- Text Summarization
- Question Answering
- Text Classification
- Open-ended Text Generation

### 📚 Benchmark Datasets

> Curated collections để evaluate model performance

**Use cases:**
- Accuracy measurement
- Speed/efficiency testing
- Bias detection
- Scalability testing

### 👥 Human Evaluation

- Thumbs up/down
- Ranking
- Subject matter expert review

---

## 8. PRICING & COST OPTIMIZATION

### 💵 Pricing Models

| Model | Mô tả | Use Case |
|-------|-------|----------|
| **On-Demand** | Pay-per-token, no commitment | Unpredictable workload |
| **Batch Mode** | Async, up to 50% discount | Offline processing |
| **Provisioned Throughput** | Reserved capacity | Consistent performance, fine-tuned models |

### 🔢 Token Pricing

| Type | Mô tả |
|------|-------|
| **Input Tokens** | Prompt + RAG context |
| **Output Tokens** | Generated response |
| **1 token ≈ 4 characters** | (English) |

### 💰 Cost Drivers chính

```
Total Cost = (Input Tokens × Input Rate) + (Output Tokens × Output Rate)
```

**Main drivers:**
1. **Số lượng tokens** (input + output) ⭐ QUAN TRỌNG NHẤT
2. Model size
3. Model provider

### 💡 Cost Optimization Tips

| Strategy | Effect |
|----------|--------|
| **Viết prompt ngắn gọn** | Giảm input tokens |
| **Yêu cầu output ngắn** | Giảm output tokens |
| **Dùng model nhỏ hơn** | Giảm cost per token |
| **Batch mode** | Giảm đến 50% |
| **On-demand** | Cho workload không predictable |

### ⚡ Pricing Comparison

| Method | Cost | Commitment | Best for |
|--------|------|------------|----------|
| Prompt Engineering | Free | ✗ | All cases |
| RAG | Variable (vector DB) | ✗ | Up-to-date data |
| Instruction Fine-tuning | Medium | ✓ | Behavior change |
| Continued Pre-training | High | ✓ | Domain expert |

---

## 9. CÂY QUYẾT ĐỊNH

### 🌳 Decision Tree: Chọn Solution

```
Cần AI generate content?
│
├─ YES ↓
│
├─ Cần kết nối external data?
│  ├─ YES → RAG / Knowledge Bases
│  │         └─ Vector DB: OpenSearch, Aurora, DocumentDB, Neptune
│  │
│  └─ NO ↓
│
├─ Cần model THỰC HIỆN actions?
│  ├─ YES → Agents
│  │         └─ Action Groups: API / Lambda
│  │
│  └─ NO ↓
│
├─ Cần kiểm soát content?
│  ├─ YES → Guardrails
│  │         └─ Content filters, PII, Topics
│  │
│  └─ NO → Foundation Model (Playground)
│
└─ Cần customize model?
   ├─ YES → Fine-tuning
   │        ├─ Labeled data → Instruction-based
   │        └─ Unlabeled data → Continued Pre-training
   │
   └─ NO → Use base model
```

### 🌳 Decision Tree: Chọn Fine-tuning

```
Cần customize model?
│
├─ YES ↓
│
├─ Có labeled data (prompt-response)?
│  ├─ YES → Instruction-based Fine-tuning
│  │        └─ Đổi behavior/style, tone
│  │
│  └─ NO (unlabeled data) ↓
│     └─ Continued Pre-training
│        └─ Domain adaptation
│
└─ NO → Prompt Engineering hoặc RAG
```

### 🌳 Decision Tree: Chọn Pricing

```
Workload type?
│
├─ Unpredictable / Variable
│  └─ On-Demand
│
├─ Predictable / High-volume
│  ├─ Need commitment savings?
│  │  ├─ YES → Reserved (Provisioned)
│  │  └─ NO → On-Demand
│  │
│  └─ Batch processing?
│     └─ Batch Mode (up to 50% off)
│
└─ Fine-tuned model
   └─ Provisioned Throughput (BẮT BUỘC)
```

### 🌳 Decision Tree: Chọn Vector Database

```
Cần Vector Database?
│
├─ High performance, real-time KNN?
│  ├─ YES → OpenSearch Serverless
│  │        └─ DocumentDB (MongoDB compat)
│  │
│  └─ NO ↓
│
├─ Có existing relational DB?
│  ├─ YES → Aurora PostgreSQL/MySQL
│  │        └─ RDS PostgreSQL
│  │
│  └─ NO ↓
│
├─ Graph-based retrieval?
│  └─ YES → Neptune
│
└─ Third-party managed?
   └─ Pinecone / Redis
```

### 🌳 Decision Tree: Chọn Evaluation Method

```
Cần evaluate model?
│
├─ Cần quick, automated?
│  ├─ YES → Automatic Evaluation
│  │        └─ Use Judge model
│  │
│  └─ NO ↓
│     └─ Human Evaluation
│        └─ Subject matter experts
```

---

## 10. BẢNG TỔNG HỢP

### 📊 So sánh RAG vs Fine-tuning

| Aspect | RAG | Fine-tuning |
|--------|-----|-------------|
| **Data requirement** | External documents | Training data |
| **Changes model weights** | ❌ No | ✅ Yes |
| **Cost** | Lower | Higher |
| **Latency** | Higher (retrieval) | Lower |
| **Data updates** | Easy (update KB) | Need retrain |
| **Use when** | Recent data, citations | Behavior change |
| **Hallucination** | Reduced | Can still occur |

### 📊 So sánh Model vs Agent

| Aspect | Model | Agent |
|--------|-------|-------|
| **Action** | Answer questions | Do tasks |
| **API calls** | ❌ | ✅ |
| **Database ops** | ❌ | ✅ |
| **Multi-step** | ❌ | ✅ |
| **Think + Act** | ❌ | ✅ |

### 📊 So sánh Pricing Models

| Model | Commitment | Discount | Use Case |
|-------|------------|----------|----------|
| On-Demand | ❌ | - | Variable workload |
| Batch | ❌ | Up to 50% | Offline processing |
| Provisioned | ✅ | - | Consistent throughput |

### 📊 Embeddings vs Foundation Models

| Aspect | Embeddings | Foundation Models |
|--------|------------|-------------------|
| **Purpose** | Convert text → vectors | Generate text/content |
| **Output** | Vectors (numbers) | Text, images |
| **Example** | Titan Embeddings | Claude, Llama, Titan |

### 📊 Evaluation Metrics Summary

| Metric | What it measures | Best for |
|--------|-----------------|----------|
| **ROUGE** | N-gram overlap | Summarization |
| **BLEU** | Translation quality | Machine translation |
| **BERTScore** | Semantic similarity | Context understanding |
| **Perplexity** | Prediction confidence | Language modeling |

### 📊 Guardrails Features

| Feature | Purpose |
|---------|---------|
| Content Filters | Block harmful content |
| Topic Control | Restrict specific topics |
| PII Removal | Protect sensitive info |
| Grounding Check | Detect hallucinations |

---

## 11. EXAM TIPS

### 🎯 Key Points cần nhớ

1. **RAG = Knowledge Bases + Vector Database**
   - Không thay đổi model weights
   - Cần citations/sources → Dùng RAG

2. **Fine-tuning = Thay đổi model weights**
   - Labeled data → Instruction-based
   - Unlabeled data → Continued pre-training

3. **Agents = Think + Act**
   - Multi-step tasks
   - Call APIs, Lambda
   - Chain of Thought

4. **Guardrails = Safety**
   - Content filtering
   - PII protection
   - Topic restrictions

5. **Pricing = Tokens**
   - Input + Output tokens
   - Prompt optimization = Cost optimization

### ⚡ Quick Tips

| Scenario | Solution |
|----------|----------|
| Cần data thay đổi thường xuyên | **RAG** |
| Cần đổi tone/behavior | **Fine-tuning** |
| Cần call APIs | **Agents** |
| Cần kiểm soát content | **Guardrails** |
| Workload không predictable | **On-Demand** |
| Cần guaranteed performance | **Provisioned** |
| Fine-tuned model | **BẮT BUỘC Provisioned** |
| Giảm hallucination | **RAG + Guardrails** |
| Cần citations | **RAG** |

### 📝 Câu hỏi mẫu & Đáp án

#### Câu 1: RAG Use Case
**Q:** Cần AI trả lời về company policy thay đổi mỗi tuần?
**A:** RAG (vì data thay đổi thường xuyên)

#### Câu 2: Fine-tuning Use Case  
**Q:** Cần chatbot trả lời với tone friendly, informal?
**A:** Instruction-based Fine-tuning (đổi behavior)

#### Câu 3: Agent Use Case
**Q:** Cần AI đặt hàng và gửi email xác nhận?
**A:** Agent (multi-step + actions)

#### Câu 4: Guardrails Use Case
**Q:** Cần ngăn AI trả lời về medical advice?
**A:** Guardrails - Topic restrictions

#### Câu 5: Pricing
**Q:** Có fine-tuned model, dùng pricing nào?
**A:** Provisioned Throughput (bắt buộc)

#### Câu 6: Cost Optimization
**Q:** Giảm cost mà không đổi model?
**A:** Giảm số tokens (prompt/output ngắn hơn)

### 🔢记住 - Nhớ điều này!

```
┌─────────────────────────────────────────────────────┐
│  💡 QUAN TRỌNG NHẤT TRONG BEDROCK:                  │
│                                                     │
│  1. Token = Cost (Input + Output)                  │
│  2. RAG ≠ Fine-tuning                              │
│  3. Agents = Actions                               │
│  4. Guardrails = Safety                            │
│  5. Provisioned = Fine-tuned models                │
└─────────────────────────────────────────────────────┘
```

---

## 📚 Nguồn tham khảo

- AWS Bedrock Documentation: https://aws.amazon.com/bedrock/
- AWS Bedrock Knowledge Bases: https://aws.amazon.com/bedrock/knowledge-bases/
- AWS Bedrock Agents: https://aws.amazon.com/bedrock/agents/
- AWS Bedrock Guardrails: https://aws.amazon.com/bedrock/guardrails/
- ExamTopics AIF-C01: https://www.examtopics.com/exams/amazon/aws-certified-ai-practitioner-aif-c01/

---

> **Chúc bạn đạt kết quả cao trong kỳ thi AWS Certified AI Practitioner (AIF-C01)!** 🎉

---

*File được tạo dựa trên nội dung bài giảng Amazon Bedrock & Generative AI*
