# LO TRINH ON TAP CHI TIET - AWS Certified AI Practitioner (AIF-C01)

> Tong hop tu 6 de thi thuc te (Full6de.md) + AWS Official Exam Guide
> Thi gom 50 cau tinh diem + 15 cau khong tinh diem | Diem dat: 700/1000

---

# SECTION 1: FUNDAMENTALS OF AI AND ML (20%)

## 1.1 Core Concepts & Keywords

| Khai niem | Mo ta ngan | Tan suat xuat hien |
|-----------|-----------|---------------------|
| **Supervised Learning** | Co du lieu gan nhan (labeled data), gom Classification va Regression | Rat cao |
| **Unsupervised Learning** | Du lieu khong gan nhan, gom Clustering (K-means), Dimensionality Reduction | Cao |
| **Reinforcement Learning** | Agent hoc tu moi truong thong qua reward/penalty | Trung binh |
| **Overfitting** | Model tot tren training data nhung kem tren production/test data | Rat cao |
| **Underfitting** | Model kem tren ca training va test data | Trung binh |
| **Classification** | Du doan nhan roi rac (VD: loai hoa, spam/not spam) | Rat cao |
| **Regression** | Du doan gia tri lien tuc (VD: gia nha, nhiet do) | Cao |
| **Clustering** | Nhom du lieu tuong tu ma khong co nhan (K-means) | Cao |
| **EDA (Exploratory Data Analysis)** | Tao correlation matrix, thong ke, visualization | Cao |
| **Feature Engineering** | Tao/bien doi dac trung tu du lieu | Trung binh |
| **Data Pre-processing** | Lam sach, chuan hoa, xu ly missing values | Trung binh |
| **Hyperparameter Tuning** | Toi uu learning rate, batch size, so layers | Cao |
| **Time-series data** | Du lieu co timestamp, dung cho forecasting (DeepAR) | Cao |
| **Labeled vs Unlabeled data** | Co nhan = Supervised; Khong nhan = Unsupervised | Cao |
| **Structured vs Unstructured** | Structured = bang bieu; Unstructured = text, anh, video | Trung binh |
| **MLOps** | Quy trinh tu dong hoa ML lifecycle (CI/CD cho ML) | Trung binh |

## 1.2 AWS Services Mapping

| Dich vu AWS | Chuc nang chinh | Khi nao chon |
|-------------|----------------|--------------|
| **SageMaker** | Platform ML toan dien: train, deploy, monitor | Can xay dung/tuy chinh ML model |
| **SageMaker Autopilot** | AutoML - tu dong chon thuat toan + tune | "Fully automated model tuning" |
| **SageMaker Canvas** | No-code ML cho business users | "No-code" + "Build model" |
| **SageMaker Feature Store** | Kho luu tru & chia se features giua cac team | "Share variables/features across teams" |
| **SageMaker Data Wrangler** | Keo-tha de chuan bi du lieu | "Data preparation", "transform data" |
| **SageMaker Model Monitor** | Giam sat model drift, data quality | "Monitor model performance in production" |
| **SageMaker Ground Truth** | Gan nhan du lieu (data labeling) | "Label data", "create training dataset" |
| **SageMaker JumpStart** | Pre-trained models san co | "Pre-built models", "quick start" |
| **SageMaker Pipelines** | CI/CD cho ML workflow | "Automate ML pipeline" |
| **Amazon Comprehend** | NLP: sentiment, entity recognition, topic modeling | "Sentiment analysis", "entity extraction" |
| **Amazon Transcribe** | Speech-to-text | "Convert audio to text" |
| **Amazon Translate** | Dich ngon ngu | "Translate languages" |
| **Amazon Polly** | Text-to-speech | "Convert text to speech" |
| **Amazon Lex** | Xay dung chatbot (NLP + voice) | "Build chatbot", "conversational interface" |
| **Amazon Rekognition** | Phan tich anh/video (face, object detection) | "Image/video analysis", "face detection" |
| **Amazon Textract** | OCR - trich xuat text tu PDF/anh | "Extract text from PDF/documents" |
| **Amazon Personalize** | He thong goi y (recommendation) | "Product recommendations", "personalization" |
| **Amazon Forecast** / **DeepAR** | Du bao chuoi thoi gian | "Predict demand", "time-series forecasting" |
| **Amazon Kendra** | Enterprise search (tim kiem tai lieu noi bo) | "Search company documents" |
| **Amazon CloudWatch** | Giam sat metrics, logs, alarms | "Monitor performance", "scalable monitoring" |
| **Amazon QuickSight + Q** | BI dashboard + hoi bang ngon ngu tu nhien | "Generate graphs", "automate visualization" |
| **Amazon A2I** | Human-in-the-loop review | "Human review", "low confidence predictions" |

## 1.3 Exam Tips & "Trap" Warnings

### Bay hay gap:

| Bay | Giai thich |
|-----|-----------|
| **K-means vs k-NN** | K-means = Clustering (unsupervised, nhom du lieu). k-NN = Classification (supervised, du doan nhan). De thi hay dat canh nhau! |
| **Comprehend vs Textract** | Comprehend = phan tich ngon ngu (sentiment, entity). Textract = OCR trich xuat text tu file. |
| **Personalize vs SageMaker** | Personalize = chi lam recommendation. SageMaker = platform ML tong quat. |
| **Transcribe vs Translate** | Transcribe = speech-to-text (am thanh -> van ban). Translate = dich ngon ngu (Anh -> Viet). |
| **CloudWatch vs CloudTrail** | CloudWatch = monitoring PERFORMANCE (metrics, logs, alarms). CloudTrail = AUDIT (ghi lai API calls, who did what). |
| **Reduce data vs Increase data** | Overfitting? -> Tang du lieu (INCREASE). Khong bao gio giam du lieu de fix overfitting! |
| **Training time vs Data volume** | Tang thoi gian train KHONG fix overfitting (con lam te hon). Chi tang du lieu moi hieu qua. |
| **SageMaker Canvas vs Autopilot** | Canvas = No-code (giao dien). Autopilot = AutoML (tu dong nhung co the dung code). |
| **ARIMA vs DeepAR** | Ca hai deu la time-series nhung ARIMA la thuat toan truyen thong, DeepAR la deep learning tren SageMaker. |

### Meo lam bai:
- Thay "share features across teams" -> **SageMaker Feature Store**
- Thay "no server/infrastructure management" -> **SageMaker Endpoint** (managed) hoac **Serverless Inference**
- Thay "correlation matrix, statistics, visualization" -> **EDA** (Exploratory Data Analysis)
- Thay "fully automated tuning" -> **SageMaker Autopilot**
- Thay "extract text from PDF/image" -> **Amazon Textract**
- Thay "classify flowers/objects" -> **k-NN** (classification algorithm)
- Thay "predict price" (gia tri lien tuc) -> **Regression** (KHONG phai classification)
- Thay "group similar items without labels" -> **K-means** (clustering)

## 1.4 Decision Tree - Chon dich vu/thuat toan

```
BAI TOAN CUA BAN LA GI?
|
|-- Co du lieu gan nhan (labeled)?
|   |-- YES -> SUPERVISED LEARNING
|   |   |-- Du doan gia tri lien tuc (gia, nhiet do)? -> REGRESSION (Linear Regression)
|   |   |-- Du doan nhan/loai (spam, loai hoa)? -> CLASSIFICATION (k-NN, XGBoost, Random Forest)
|   |   |-- Du bao theo thoi gian? -> TIME-SERIES (DeepAR, ARIMA)
|   |
|   |-- NO -> UNSUPERVISED LEARNING
|       |-- Nhom du lieu tuong tu? -> CLUSTERING (K-means)
|       |-- Giam so chieu du lieu? -> DIMENSIONALITY REDUCTION (PCA)
|       |-- Tim chu de an trong van ban? -> TOPIC MODELING (LDA)
|
|-- CHON DICH VU AWS:
    |-- Can xay model tu dau? -> SageMaker
    |-- Can AutoML (tu dong)? -> SageMaker Autopilot
    |-- Business user, no-code? -> SageMaker Canvas
    |-- Can recommendation? -> Amazon Personalize
    |-- Can sentiment/entity? -> Amazon Comprehend
    |-- Can OCR (PDF->text)? -> Amazon Textract
    |-- Can speech-to-text? -> Amazon Transcribe
    |-- Can text-to-speech? -> Amazon Polly
    |-- Can chatbot? -> Amazon Lex
    |-- Can image/video analysis? -> Amazon Rekognition
    |-- Can dich ngon ngu? -> Amazon Translate
    |-- Can bieu do/dashboard tu NL? -> Amazon Q in QuickSight
```

## 1.5 Flashcard Section 1

> **Q1:** Model cho ket qua tot tren training data nhung kem tren production. Van de gi va cach khac phuc?
> **A1:** Overfitting. Khac phuc: Tang khoi luong va do da dang cua du lieu huan luyen.

> **Q2:** Thuat toan nao de phan loai hoa dua tren do dai/rong canh hoa?
> **A2:** k-NN (k-Nearest Neighbors) - thuat toan classification.

> **Q3:** Tao correlation matrix, tinh statistics, visualization thuoc giai doan nao cua ML pipeline?
> **A3:** Exploratory Data Analysis (EDA).

> **Q4:** Dich vu AWS nao de chia se va quan ly features giua nhieu team?
> **A4:** Amazon SageMaker Feature Store.

> **Q5:** Can deploy ML model ma KHONG quan ly server. Chon gi?
> **A5:** Amazon SageMaker Endpoint (Real-Time hoac Serverless Inference).

> **Q6:** Dich vu nao giam sat performance cua ML system voi kha nang mo rong cao?
> **A6:** Amazon CloudWatch.

> **Q7:** K-means va k-NN khac nhau the nao?
> **A7:** K-means = unsupervised CLUSTERING (nhom du lieu). k-NN = supervised CLASSIFICATION (du doan nhan).

> **Q8:** ARIMA dung cho loai du lieu gi?
> **A8:** Time-series data (chuoi thoi gian). KHONG dung cho classification hay text.

> **Q9:** Can tu dong tao bieu do tu cau hoi ngon ngu tu nhien. Dich vu nao?
> **A9:** Amazon Q in Amazon QuickSight.

> **Q10:** DeepAR can loai du lieu gi?
> **A10:** Time series data (du lieu co timestamp + gia tri).

---

# SECTION 2: FUNDAMENTALS OF GENERATIVE AI (24%)

## 2.1 Core Concepts & Keywords

| Khai niem | Mo ta ngan | Tan suat |
|-----------|-----------|----------|
| **Foundation Model (FM)** | Mo hinh duoc pre-train tren du lieu lon, co the fine-tune cho nhieu tac vu | Rat cao |
| **Large Language Model (LLM)** | FM chuyen ve ngon ngu (GPT, Claude, Titan, Llama) | Rat cao |
| **Tokenization** | Chia text thanh cac token (tu/sub-word) de model xu ly | Cao |
| **Embeddings** | Bieu dien tu/cau duoi dang vector so | Cao |
| **Vectors** | Mang so dai dien cho nghia cua tu/cau trong khong gian nhieu chieu | Cao |
| **Context Window** | So token toi da model co the xu ly trong 1 lan (input + output) | Rat cao |
| **Temperature** | Kiem soat do "sang tao": cao = ngau nhien hon, thap = xac dinh hon | Rat cao |
| **Top_p (Nucleus Sampling)** | Gioi han tap hop token duoc xem xet dua tren xac suat tich luy | Cao |
| **Top_k** | Chi xem xet k token co xac suat cao nhat | Trung binh |
| **Hallucinations** | Model tao ra thong tin sai lech, khong co thuc | Rat cao |
| **Transformer Architecture** | Kien truc co ban cua LLM (self-attention mechanism) | Cao |
| **BERT** | Bidirectional Encoder - tot cho fill-in-the-blank (Masked LM) | Cao |
| **Multi-modal Models** | Xu ly nhieu loai du lieu (text + image + audio) | Trung binh |
| **Diffusion Models** | Tao anh tu noise (Stable Diffusion) | Trung binh |
| **Nondeterminism** | Cung input co the cho output khac nhau | Trung binh |
| **Token-based Pricing** | Tinh phi theo so token input + output | Cao |
| **Provisioned Throughput** | Dat truoc bang thong cho high-traffic workloads | Cao |
| **CFG Scale (Classifier-Free Guidance)** | Tang do "bam sat" prompt khi tao anh (Stable Diffusion) | Trung binh |

## 2.2 AWS Services Mapping

| Dich vu | Chuc nang | Khi nao chon |
|---------|----------|--------------|
| **Amazon Bedrock** | Truy cap FM qua API (Claude, Titan, Llama, Mistral) - fully managed | Muon dung FM ma khong quan ly infra |
| **SageMaker JumpStart** | Pre-trained models co the deploy/fine-tune tren SageMaker | Can nhieu control hon Bedrock |
| **PartyRock** | Bedrock Playground - thu nghiem FM khong can code | Demo, prototype nhanh |
| **Amazon Q** | AI assistant cua AWS (nhieu phien ban cho cac dich vu) | Ho tro developer, BI, chat |
| **Amazon Q Developer** | AI coding assistant (giong GitHub Copilot) | Viet code, debug |
| **Amazon Q in QuickSight** | Hoi bang ngon ngu tu nhien de tao dashboard | BI visualization |
| **Amazon Titan** | FM cua chinh Amazon (Text, Embedding, Image) | Muon dung model cua AWS |

## 2.3 Exam Tips & "Trap" Warnings

| Bay | Giai thich |
|-----|-----------|
| **Temperature cao vs thap** | Temperature CAO = sang tao, nhieu bien the (creative writing). Temperature THAP = chinh xac, nhat quan (factual Q&A). De thi hoi "increase randomness" = tang temperature. |
| **Hallucination vs Toxicity** | Hallucination = thong tin SAI nhung nghe hop ly. Toxicity = noi dung XUC PHAM, bao luc. |
| **Hallucination vs Plagiarism** | Hallucination = model tu "bua ra". Plagiarism = nguoi dung sao chep output cua AI khong ghi nguon. |
| **Bedrock vs SageMaker JumpStart** | Bedrock = Serverless API, don gian hon. JumpStart = Can nhieu control (tuy chinh deploy, instance type). |
| **Token-based pricing vs Provisioned** | Goi it, khong thuong xuyen -> Token-based (pay-per-use). Goi nhieu, can low latency -> Provisioned Throughput. |
| **BERT vs GPT** | BERT = Bidirectional, tot cho fill-in-blank va classification. GPT = Autoregressive, tot cho text generation. |
| **CFG Scale vs Temperature** | CFG = do bam sat prompt khi TAO ANH (Stable Diffusion). Temperature = do ngau nhien khi TAO TEXT (LLM). |
| **Few-shot prompting cost** | 10 examples trong prompt = NHIEU TOKEN = chi phi cao. Giam examples = giam chi phi. |

### Meo lam bai:
- Thay "model generates false/made-up information" -> **Hallucination**
- Thay "student copies AI content without citation" -> **Plagiarism**
- Thay "model produces offensive content" -> **Toxicity**
- Thay "increase randomness/creativity" -> **Tang Temperature**
- Thay "more specific/deterministic output" -> **Giam Temperature** hoac **Tang CFG Scale** (cho image)
- Thay "fill in missing words" -> **BERT-based models** (Masked Language Modeling)
- Thay "summarize reviews" -> **Amazon Bedrock LLM** (KHONG phai Comprehend - Comprehend chi lam sentiment)
- Thay "lower monthly cost" + few-shot -> **Giam so token trong prompt**

## 2.4 Decision Tree - GenAI Concepts

```
VAN DE VE GENAI CUA BAN LA GI?
|
|-- Muon DUNG Foundation Model?
|   |-- Don gian, serverless, khong quan ly? -> Amazon Bedrock
|   |-- Can control instance, tuy chinh deploy? -> SageMaker JumpStart
|   |-- Chi muon thu nghiem nhanh? -> PartyRock
|
|-- Muon DIEU CHINH output cua model?
|   |-- Tang sang tao/ngau nhien? -> Tang Temperature / Tang Top_p
|   |-- Tang chinh xac/nhat quan? -> Giam Temperature / Giam Top_p
|   |-- Anh bam sat prompt hon? -> Tang CFG Scale (Stable Diffusion)
|
|-- Muon GIAM CHI PHI?
|   |-- Goi it, khong thuong xuyen? -> On-demand (token-based pricing)
|   |-- Goi nhieu, can low latency? -> Provisioned Throughput
|   |-- Prompt qua dai (nhieu examples)? -> Giam so token/examples trong prompt
|
|-- Gap VAN DE voi output?
    |-- Thong tin sai, khong co thuc? -> Hallucination -> Dung RAG hoac Guardrails
    |-- Noi dung xuc pham/bao luc? -> Toxicity -> Bedrock Guardrails
    |-- Nguoi dung copy khong ghi nguon? -> Plagiarism -> Chinh sach su dung
```

## 2.5 Flashcard Section 2

> **Q1:** Hien tuong model AI tao ra thong tin sai nhung nghe hop ly goi la gi?
> **A1:** Hallucinations.

> **Q2:** Temperature = 0.9 co nghia gi? Temperature = 0.1 co nghia gi?
> **A2:** 0.9 = output rat ngau nhien, sang tao. 0.1 = output rat xac dinh, nhat quan.

> **Q3:** Sinh vien sao chep noi dung AI de viet bai luan -> thach thuc gi cua Responsible AI?
> **A3:** Plagiarism (dao van).

> **Q4:** Model nao tot nhat de dien tu con thieu vao cau van?
> **A4:** BERT-based models (Masked Language Modeling - hoc tu context 2 phia).

> **Q5:** Muon dung LLM de tom tat reviews thuoc. Dich vu AWS nao?
> **A5:** Amazon Bedrock (dung LLM de summarization). KHONG phai Comprehend, Personalize, hay Rekognition.

> **Q6:** Cong ty dung few-shot voi 10 examples, goi 1 lan/ngay, muon giam chi phi. Lam gi?
> **A6:** Giam so token trong prompt (giam so examples).

> **Q7:** CFG Scale trong Stable Diffusion lam gi?
> **A7:** Tang CFG = anh tao ra bam sat prompt hon, it ngau nhien hon. Giam CFG = ngau nhien hon.

> **Q8:** Provisioned Throughput phu hop khi nao?
> **A8:** Khi workload cao, can low latency, goi thuong xuyen. KHONG phu hop khi chi goi 1 lan/ngay.

---

# SECTION 3: APPLICATIONS OF FOUNDATION MODELS (28%)

## 3.1 Core Concepts & Keywords

| Khai niem | Mo ta ngan | Tan suat |
|-----------|-----------|----------|
| **Prompt Engineering** | Ky thuat thiet ke prompt de co output tot nhat | Rat cao |
| **Zero-shot** | Khong cho vi du, chi mo ta task | Cao |
| **Few-shot** | Cho 1-vai vi du mau trong prompt | Rat cao |
| **Chain-of-thought (CoT)** | Yeu cau model "giai thich tung buoc" -> tang do chinh xac cho bai toan logic/toan | Rat cao |
| **Prompt Template** | Khuon mau co bien (VD: {question}, {context}) de tai su dung | Trung binh |
| **Prompt Injection** | Tan cong chen lenh doc hai vao prompt | Cao |
| **RAG (Retrieval Augmented Generation)** | Ket hop tim kiem tai lieu + LLM de tra loi co ngu canh | Rat cao |
| **Fine-tuning** | Dieu chinh model tren du lieu chuyen biet | Rat cao |
| **Instruction Tuning** | Fine-tune de model lam theo chi dan tot hon | Trung binh |
| **Continued Pre-training** | Tiep tuc pre-train tren du lieu chuyen nganh (khong gan nhan) | Cao |
| **Transfer Learning** | Dung kien thuc tu model da huan luyen ap dung cho task moi | Trung binh |
| **Knowledge Bases (Bedrock)** | Luu tru tai lieu doanh nghiep cho RAG | Rat cao |
| **Bedrock Agents** | Tu dong hoa multi-step tasks (goi API, truy van DB) | Cao |
| **Vector Database** | Luu tru embeddings de tim kiem semantic | Cao |
| **ROUGE** | Metric danh gia SUMMARIZATION (do trung khop n-gram voi ban chuan) | Rat cao |
| **BLEU** | Metric danh gia TRANSLATION (do chinh xac dich tu dong) | Rat cao |
| **BERTScore** | Metric dung embedding de danh gia do tuong dong ngu nghia | Trung binh |
| **Human Evaluation** | Nguoi danh gia chat luong output | Trung binh |
| **RLHF** | Reinforcement Learning from Human Feedback - cai thien model tu phan hoi nguoi | Trung binh |

## 3.2 AWS Services Mapping

| Dich vu | Chuc nang | Khi nao chon |
|---------|----------|--------------|
| **Bedrock Knowledge Bases** | Luu tru tai lieu, tao embeddings, phuc vu RAG | "Company policies as knowledge base" |
| **Bedrock Agents** | Orchestrate multi-step tasks (goi API, query DB, thuc hien action) | "Agent needs to perform actions", "multi-step" |
| **Bedrock Guardrails** | Loc noi dung doc hai, chan prompt injection | "Block harmful content", "content filter" |
| **Bedrock Fine-tuning** | Dieu chinh FM tren Bedrock | "Change style/tone", "domain-specific task" |
| **Bedrock Continued Pre-training** | Pre-train them tren du lieu chuyen nganh | "Domain terminology", "unlabeled industry data" |
| **Amazon OpenSearch Service** | Vector DB cho RAG (k-NN search) | "Store embeddings", "vector search" |
| **Amazon Aurora** | RDBMS co ho tro pgvector (PostgreSQL) | "Vector DB" + "relational data" |
| **Amazon Neptune** | Graph database | "Knowledge graph", "relationships" |
| **Amazon DocumentDB** | MongoDB-compatible, ho tro vector search | "Document store" + "vector" |
| **Amazon RDS PostgreSQL** | RDS voi pgvector extension | "PostgreSQL" + "embeddings" |
| **Amazon Kendra** | Enterprise search, tich hop tot voi RAG | "Search internal documents" |

## 3.3 Exam Tips & "Trap" Warnings

### QUAN TRONG NHAT: Fine-tuning vs RAG vs Continued Pre-training

| Tinh huong | Chon |
|-----------|------|
| Muon them kien thuc moi tu tai lieu cong ty + TIET KIEM NHAT | **RAG** (Knowledge Bases) |
| Muon thay doi PHONG CACH/GIONG DIEU (style/tone) cua model | **Fine-tuning** |
| Muon model hoc THUAT NGU CHUYEN NGANH sau (y te, luat) tu du lieu KHONG GAN NHAN | **Continued Pre-training** |
| Muon model lam theo CHI DAN tot hon | **Instruction Tuning** (1 dang fine-tuning) |
| Du lieu nho, can nhanh, khong muon thay doi model | **RAG** (chi can upload tai lieu) |
| Du lieu lon, can thay doi cach model "suy nghi" | **Fine-tuning** hoac **Continued Pre-training** |

### Bay thuong gap:

| Bay | Giai thich |
|-----|-----------|
| **RAG vs Fine-tuning** | Cau hoi noi "most cost-effective" + "knowledge base" = RAG. Cau hoi noi "change style/tone" = Fine-tuning. |
| **Bedrock Agents vs Guardrails** | Agents = THUC HIEN HANH DONG (goi API, query DB). Guardrails = CHAN NOI DUNG (filter, block). |
| **Chain-of-thought vs Few-shot** | CoT = "explain step by step" / "show reasoning". Few-shot = cho VI DU MAU (examples). |
| **Prompt Injection vs Jailbreaking** | Injection = chen lenh doc hai. Jailbreaking = vuot qua rao can an toan cua model. |
| **ROUGE vs BLEU** | ROUGE = SUMMARIZATION. BLEU = TRANSLATION. De thi hay hoi ca hai! |
| **ROUGE vs Recall** | ROUGE tinh recall cua n-gram (chuyen cho text). Recall thuong la metric cho classification. |
| **Re-train vs Fine-tune** | Re-train = huan luyen LAI TU DAU (cuc dat). Fine-tune = dieu chinh tren model da co (re hon). |
| **Pre-training cost** | Pre-training/Re-training = HANG TRAM NGHIN USD. Fine-tuning = re hon nhieu. RAG = re nhat. |
| **Benchmark dataset** | Danh gia accuracy cua FM = do tren benchmark dataset da gan nhan. KHONG phai dem layers hay tinh chi phi. |

### Meo lam bai:
- Thay "step by step" / "show reasoning" / "explain work" -> **Chain-of-thought prompting**
- Thay "provide examples in prompt" -> **Few-shot prompting**
- Thay "no examples" -> **Zero-shot prompting**
- Thay "most cost-effective" + "company knowledge/documents" -> **RAG**
- Thay "change tone/style" -> **Fine-tuning**
- Thay "unlabeled domain data" + "industry terminology" -> **Continued Pre-training**
- Thay "evaluate summarization" -> **ROUGE**
- Thay "evaluate translation" -> **BLEU**
- Thay "multi-step tasks" + "call APIs" -> **Bedrock Agents**
- Thay "block harmful content" -> **Bedrock Guardrails**
- Thay "least implementation effort" + "prompt injection" -> **Bedrock Guardrails**

## 3.4 Decision Tree - Customization & Prompt Engineering

```
MUON TUY CHINH FOUNDATION MODEL?
|
|-- Them kien thuc tu tai lieu?
|   |-- Tai lieu cong ty, FAQ, policy -> RAG (Bedrock Knowledge Bases)
|   |-- Tiet kiem nhat -> RAG
|   |-- Can cap nhat kien thuc thuong xuyen -> RAG (chi update tai lieu)
|
|-- Thay doi cach model "noi"?
|   |-- Thay doi style/tone -> Fine-tuning
|   |-- Lam theo chi dan tot hon -> Instruction Tuning
|   |-- Hieu thuat ngu chuyen nganh (y te, luat) -> Continued Pre-training
|
|-- KHONG muon thay doi model?
    |-- Them context trong prompt -> In-context Learning (Zero/Few-shot)
    |-- Can suy luan logic/toan -> Chain-of-thought prompting
    |-- Tai su dung cau truc prompt -> Prompt Template

---

CHON INFERENCE MODE:
|
|-- Du lieu cuc lon (>1GB) + Khong can ngay? -> Batch Transform
|-- Du lieu lon + Xu ly lau (den 1h) + Gan real-time? -> Asynchronous Inference
|-- Workload khong on dinh + Toi uu chi phi? -> Serverless Inference
|-- Can tra loi ngay lap tuc + Low latency? -> Real-time Inference
|-- Chatbot can hieu intent? -> Real-time Inference

---

DANH GIA MODEL:
|
|-- Summarization? -> ROUGE
|-- Translation? -> BLEU
|-- Semantic similarity? -> BERTScore
|-- Classification? -> Accuracy, Precision, Recall, F1, AUC
|-- Regression? -> RMSE, MAE, MSE
|-- Toxicity? -> Automatic model evaluation (it overhead nhat)
|-- Business fit? -> Human evaluation + business metrics (ROI, engagement)
```

## 3.5 Flashcard Section 3

> **Q1:** Prompt co cau "explain step by step" -> ky thuat gi?
> **A1:** Chain-of-thought (CoT) prompting.

> **Q2:** Cong ty muon chatbot tra loi dua tren chinh sach cong ty, TIET KIEM NHAT. Chon gi?
> **A2:** RAG (Retrieval Augmented Generation) voi Bedrock Knowledge Bases.

> **Q3:** Muon thay doi giong dieu cua LLM (tu formal sang casual). Chon gi?
> **A3:** Fine-tuning.

> **Q4:** Du lieu y te khong gan nhan, muon model hieu thuat ngu y khoa. Chon gi?
> **A4:** Continued Pre-training.

> **Q5:** Metric nao danh gia chat luong TOM TAT van ban?
> **A5:** ROUGE (Recall-Oriented Understudy for Gisting Evaluation).

> **Q6:** Metric nao danh gia chat luong DICH tu dong?
> **A6:** BLEU (Bilingual Evaluation Understudy).

> **Q7:** Bedrock Agents khac Bedrock Guardrails the nao?
> **A7:** Agents = orchestrate multi-step tasks (goi API, query DB). Guardrails = loc va chan noi dung doc hai.

> **Q8:** Chatbot bi prompt injection. Cach bao ve voi IT CONG SUC NHAT?
> **A8:** Amazon Bedrock Guardrails (content filters + denied topics). Khong can fine-tune hay doi model.

> **Q9:** Cong ty goi Bedrock 1 lan/ngay voi 10 few-shot examples. Muon giam chi phi. Lam gi?
> **A9:** Giam so token trong prompt (giam so examples). KHONG dung Provisioned Throughput (chi phu hop cho high-traffic).

> **Q10:** Du lieu >1GB, xu ly vao cuoi tuan, khong can ngay. Inference mode nao?
> **A10:** Batch Transform.

---

# SECTION 4: GUIDELINES FOR RESPONSIBLE AI (14%)

## 4.1 Core Concepts & Keywords

| Khai niem | Mo ta ngan | Tan suat |
|-----------|-----------|----------|
| **Bias** | Thien lech trong du lieu hoac model dan den ket qua khong cong bang | Rat cao |
| **Sampling Bias** | Du lieu thu thap khong dai dien cho toan bo dan so | Cao |
| **Measurement Bias** | Cach do luong/thu thap du lieu khong chinh xac | Trung binh |
| **Confirmation Bias** | Chi tim thong tin ung ho gia thuyet da co | Trung binh |
| **Automation Bias** | Tin tuong qua muc vao he thong tu dong | Trung binh |
| **Class Imbalance** | Mat can bang giua cac lop trong du lieu (VD: 95% vs 5%) | Rat cao |
| **Fairness** | Model doi xu cong bang voi moi nhom dan so | Cao |
| **Inclusivity** | Du lieu bao gom da dang (gioi tinh, tuoi, dan toc) | Cao |
| **Transparency** | Quy trinh ra quyet dinh cua model co the nhin thay duoc | Cao |
| **Explainability** | Co the GIAI THICH TAI SAO model ra quyet dinh do | Rat cao |
| **Model Complexity** | Do phuc tap cua model ANH HUONG TRUC TIEP den explainability | Cao |
| **SHAP Values** | Phuong phap giai thich muc dong gop cua tung feature | Trung binh |
| **Robustness** | Model van hoat dong tot khi gap du lieu nhieu/moi | Trung binh |
| **Toxicity** | Noi dung xuc pham, bao luc, thu dich do model tao ra | Cao |
| **Hallucination** | Thong tin sai do model "bua ra" | Cao |
| **Plagiarism** | Dao van - sao chep noi dung AI ma khong ghi nguon | Cao |
| **Privacy** | Bao ve thong tin ca nhan, du lieu nhay cam | Trung binh |
| **Disparate Impact** | Tac dong bat binh dang len cac nhom dan so khac nhau | Trung binh |
| **Human-in-the-loop** | Con nguoi tham gia kiem tra/duyet ket qua cua AI | Cao |

## 4.2 AWS Services Mapping

| Dich vu | Chuc nang | Khi nao chon |
|---------|----------|--------------|
| **SageMaker Clarify** | Phat hien BIAS + EXPLAINABILITY (SHAP values, feature importance) | "Why did the model decide?", "detect bias", "fairness" |
| **SageMaker Model Cards** | Tai lieu mo ta model (intended use, metrics, limitations) | "Audit models", "model documentation", "transparency" |
| **SageMaker Model Monitor** | Giam sat model drift va chat luong du doan trong production | "Monitor predictions", "detect drift" |
| **Amazon A2I (Augmented AI)** | Human-in-the-loop review cho du doan do tin cay thap | "Human review", "low confidence", "manual review" |
| **Bedrock Guardrails** | Loc noi dung doc hai (toxicity, PII, denied topics) | "Block harmful content", "content filter" |
| **AWS AI Service Cards** | Tai lieu mo ta cac dich vu AI CUA AWS (Rekognition, Comprehend...) | Chi cho dich vu CUA AWS, KHONG phai custom model |

## 4.3 Exam Tips & "Trap" Warnings

### Bay CRIT:

| Bay | Giai thich |
|-----|-----------|
| **SageMaker Clarify vs Bedrock Guardrails** | Clarify = phat hien BIAS + GIAI THICH model (dung cho ML models). Guardrails = CHAN NOI DUNG DOC HAI (dung cho GenAI/Bedrock). |
| **Model Cards vs AI Service Cards** | Model Cards = cho model TU XAY (custom). AI Service Cards = cho dich vu CUA AWS (Rekognition, Comprehend). |
| **Reduce data vs Measure imbalance** | De fix bias: DO class imbalance + dieu chinh training. KHONG BAO GIO giam du lieu! |
| **Historical results vs Fairness** | "Ensure predictions match historical results" = SAI vi lich su co the chua bias. Can danh gia FAIRNESS doc lap. |
| **Separate models per demographic** | SAI - tao model rieng cho tung nhom dan so = disparate treatment = mot dang bias phap ly. |
| **Fix bias: Re-train vs Fine-tune** | Them du lieu da dang + Fine-tune lai = cost-effective nhat. Pre-train lai = qua dat. RAG khong fix bias. |
| **Model complexity vs Explainability** | Model PHUC TAP (nhieu layers, nhieu params) = KHO giai thich. Model DON GIAN (decision tree) = DE giai thich. |
| **Automatic vs Human evaluation** | Can danh gia toxicity voi LEAST overhead = Automatic model evaluation. Human = overhead cao. |
| **Trusted Advisor vs Clarify** | Trusted Advisor = kiem tra INFRA (chi phi, bao mat). KHONG lien quan den AI bias! |

### Meo lam bai:
- Thay "explain why model decided" -> **SageMaker Clarify** (Explainability)
- Thay "detect bias in data/model" -> **SageMaker Clarify** (Bias detection)
- Thay "audit custom model" / "model documentation" -> **SageMaker Model Cards**
- Thay "human review for low confidence" -> **Amazon A2I**
- Thay "block harmful/toxic content in GenAI" -> **Bedrock Guardrails**
- Thay "unbiased model" + "class imbalance" -> Do imbalance + oversampling/SMOTE + dieu chinh training
- Thay "fix bias most cost-effectively" -> Them du lieu da dang + Fine-tune lai
- Thay "model complexity" + "explainability" -> Complexity CAO = Explainability THAP
- Thay "evaluate toxicity with least overhead" -> **Automatic model evaluation**

## 4.4 Decision Tree - Responsible AI

```
VAN DE RESPONSIBLE AI CUA BAN?
|
|-- Can GIAI THICH quyet dinh cua model?
|   |-- Model ML truyen thong -> SageMaker Clarify (SHAP values)
|   |-- Can tai lieu mo ta model -> SageMaker Model Cards
|   |-- Yeu to nao anh huong explainability? -> Model Complexity
|
|-- Phat hien BIAS?
|   |-- Truoc khi train (pre-training bias) -> SageMaker Clarify
|   |-- Sau khi train (post-training bias) -> SageMaker Clarify
|   |-- Trong production -> SageMaker Model Monitor
|   |-- Cach fix bias cost-effective? -> Them du lieu da dang + Fine-tune lai
|
|-- CHAN NOI DUNG doc hai?
|   |-- GenAI/LLM tao noi dung xuc pham -> Bedrock Guardrails
|   |-- Block prompt injection -> Bedrock Guardrails
|   |-- Filter PII -> Bedrock Guardrails (hoac Amazon Macie cho S3)
|
|-- HUMAN REVIEW?
|   |-- Du doan do tin cay thap -> Amazon A2I
|   |-- Danh gia toxicity voi least overhead -> Automatic evaluation (KHONG dung human)
|
|-- RISK cua GenAI?
    |-- Thong tin sai -> Hallucination
    |-- Noi dung xuc pham -> Toxicity
    |-- Sao chep khong ghi nguon -> Plagiarism
    |-- Lo thong tin ca nhan -> Privacy
```

## 4.5 Flashcard Section 4

> **Q1:** Cong cu AWS nao giai thich tai sao model du doan nhu vay?
> **A1:** Amazon SageMaker Clarify (tinh SHAP values, feature importance).

> **Q2:** Yeu to nao quyet dinh kha nang giai thich (explainability) cua model?
> **A2:** Model Complexity. Model cang phuc tap -> cang kho giai thich.

> **Q3:** Ngan hang phat hien LLM duyet khoan vay nhanh hon cho 1 nhom dan so. Fix the nao TIET KIEM NHAT?
> **A3:** Them du lieu da dang (diverse training data) + Fine-tune lai model.

> **Q4:** De xay dung model ML khong thien lech cho quyet dinh cho vay, can lam gi?
> **A4:** Do class imbalance tren training dataset + Dieu chinh quy trinh training (oversampling, SMOTE, cost-sensitive learning).

> **Q5:** SageMaker Clarify khac Bedrock Guardrails the nao?
> **A5:** Clarify = PHAT HIEN bias + GIAI THICH model. Guardrails = CHAN noi dung doc hai trong GenAI output.

> **Q6:** Model Cards dung de lam gi? Khac AI Service Cards the nao?
> **A6:** Model Cards = tai lieu cho MODEL TU XAY (intended use, metrics, limitations). AI Service Cards = tai lieu cho DICH VU CUA AWS.

> **Q7:** Can danh gia toxicity cua LLM voi IT OVERHEAD NHAT. Chon gi?
> **A7:** Automatic model evaluation (dung SageMaker Clarify hoac script tu dong). KHONG dung crowd-sourced hay human workers.

> **Q8:** "Ensure predictions match historical results" co dung de giam bias khong?
> **A8:** KHONG! Lich su co the chua bias. Phai danh gia FAIRNESS doc lap (dung SageMaker Clarify).

---

# SECTION 5: SECURITY, COMPLIANCE, AND GOVERNANCE (14%)

## 5.1 Core Concepts & Keywords

| Khai niem | Mo ta ngan | Tan suat |
|-----------|-----------|----------|
| **Shared Responsibility Model** | AWS bao ve "Security OF the Cloud" (infra). Khach hang bao ve "Security IN the Cloud" (data, access) | Rat cao |
| **Security of the Cloud (AWS)** | AWS: patching, infrastructure, hardware, network | Cao |
| **Security in the Cloud (Customer)** | Khach hang: data encryption, IAM, VPC config | Rat cao |
| **Encryption at Rest** | Ma hoa du lieu khi luu tru (dung KMS) | Cao |
| **Encryption in Transit** | Ma hoa du lieu khi truyen (TLS/SSL) | Cao |
| **IAM Roles & Policies** | Kiem soat quyen truy cap tai nguyen AWS | Cao |
| **VPC Isolation** | Cach ly mang rieng ao | Cao |
| **PrivateLink** | Ket noi den dich vu AWS ma KHONG qua internet cong cong | Rat cao |
| **VPC Endpoint** | Diem truy cap dich vu AWS tu trong VPC | Cao |
| **Data Lineage** | Theo doi nguon goc va lich su bien doi cua du lieu | Trung binh |
| **Data Governance** | Quan ly vong doi, quyen truy cap, chat luong du lieu | Cao |
| **Prompt Injection** | Tan cong chen lenh vao prompt cua LLM | Cao |
| **Generative AI Security Scoping Matrix** | Khung danh gia pham vi bao mat cho GenAI | Trung binh |
| **Compliance Standards** | ISO, SOC, HIPAA, GDPR, PCI-DSS | Trung binh |
| **Audit Trail** | Ghi lai moi hoat dong de kiem toan | Cao |

## 5.2 AWS Services Mapping

| Dich vu | Chuc nang | Khi nao chon |
|---------|----------|--------------|
| **AWS CloudTrail** | Ghi lai moi API call (audit: ai lam gi, khi nao) | "Log API requests", "audit", "who did what" |
| **Amazon CloudWatch** | Giam sat metrics, logs, tao alarms | "Monitor performance", "metrics" |
| **AWS IAM** | Quan ly quyen truy cap (roles, policies, permissions) | "Control access", "permissions" |
| **AWS KMS** | Quan ly khoa ma hoa | "Encryption keys", "encrypt data" |
| **AWS PrivateLink** | Truy cap dich vu AWS tu VPC khong qua internet | "No internet access", "VPC isolation", "regulatory" |
| **Amazon VPC** | Mang rieng ao, cach ly tai nguyen | "Network isolation" |
| **VPC Endpoint (S3 Gateway)** | Truy cap S3 tu trong VPC khong qua internet | "Manage data flow S3 to SageMaker" |
| **Amazon Macie** | Phat hien PII/du lieu nhay cam trong S3 | "Find PII in S3", "sensitive data discovery" |
| **Amazon Inspector** | Quet lo hong bao mat cho EC2, containers, Lambda | "Vulnerability scanning" |
| **AWS Config** | Theo doi thay doi cau hinh tai nguyen | "Configuration compliance", "track changes" |
| **AWS Audit Manager** | Tu dong hoa kiem toan tuan thu | "Compliance audit", "ISO/SOC reports" |
| **AWS Artifact** | Tai bao cao tuan thu cua AWS (SOC, ISO, PCI) | "Download compliance reports" |
| **AWS Trusted Advisor** | Khuyen nghi best practices (chi phi, bao mat, hieu nang) | "Cost optimization", "security recommendations" |
| **Bedrock Guardrails** | Loc noi dung, chan prompt injection, filter PII trong GenAI | "Content filtering for Bedrock" |
| **S3 Intelligent-Tiering** | Luu tru dai han, tu dong chuyen tier theo tan suat truy cap | "Long-term log storage", "lowest cost" |
| **S3 Glacier** | Luu tru lanh, chi phi rat thap, truy cap cham | "Archive data", "rarely accessed" |

## 5.3 Exam Tips & "Trap" Warnings

### Bay thuong gap:

| Bay | Giai thich |
|-----|-----------|
| **CloudTrail vs CloudWatch** | CloudTrail = AUDIT (ghi API calls). CloudWatch = MONITORING (metrics, logs, alarms). De thi thuong hoi ca 2! |
| **Macie vs Inspector** | Macie = phat hien PII/du lieu nhay cam trong S3. Inspector = quet lo hong bao mat cho EC2/container/Lambda. |
| **Config vs CloudTrail** | Config = theo doi THAY DOI CAU HINH tai nguyen. CloudTrail = ghi lai API CALLS. |
| **PrivateLink vs VPC Endpoint** | PrivateLink = cong nghe nen tang. VPC Endpoint = interface/gateway de ket noi. Thuc te thuong dung thay the nhau. |
| **Customer responsibility vs AWS** | Khach hang: data encryption, IAM, VPC config. AWS: patching Bedrock, protecting infrastructure, hardware. |
| **Trusted Advisor vs bias** | Trusted Advisor = INFRA recommendations. KHONG lien quan den AI bias! |
| **S3 Standard vs Intelligent-Tiering** | Luu tru 5 nam + chi phi thap -> Intelligent-Tiering (tu dong toi uu). Standard = dat hon cho du lieu it truy cap. |
| **Log Bedrock API + 5 years** | CloudTrail (thu thap log) + S3 Intelligent-Tiering (luu tru re). |
| **VPC + S3 access** | Quan ly luong du lieu S3 <-> SageMaker = Cau hinh VPC voi S3 Gateway Endpoint. KHONG dung Inspector hay Macie. |

### Shared Responsibility cho Bedrock:

| AWS chiu trach nhiem | Khach hang chiu trach nhiem |
|---------------------|---------------------------|
| Patching/updating Bedrock | Ma hoa du lieu (in transit + at rest) |
| Bao ve infrastructure (hardware, network) | Quan ly IAM roles/policies |
| Van hanh data centers | Cau hinh VPC/PrivateLink |
| | Giam sat (CloudTrail, CloudWatch) |
| | Tuan thu (GDPR, HIPAA config) |

### Meo lam bai:
- Thay "log API requests" + "audit" -> **AWS CloudTrail**
- Thay "retain logs 5 years" + "lowest cost" -> **S3 Intelligent-Tiering** (hoac Glacier)
- Thay "VPC not allowed internet" + "access Bedrock" -> **AWS PrivateLink**
- Thay "manage data flow S3 to SageMaker" -> **VPC + S3 Gateway Endpoint**
- Thay "find PII in S3" -> **Amazon Macie**
- Thay "vulnerability scanning" -> **Amazon Inspector**
- Thay "track config changes" -> **AWS Config**
- Thay "compliance reports" -> **AWS Artifact** (download) + **AWS Audit Manager** (automate)
- Thay "customer responsibility when using Bedrock" -> **Securing data in transit and at rest**
- Thay "Scoping Matrix" -> **Generative AI Security Scoping Matrix** (khung AWS)

## 5.4 Decision Tree - Security & Compliance

```
VAN DE SECURITY/COMPLIANCE CUA BAN?
|
|-- AUDIT & LOGGING?
|   |-- Ghi lai moi API call -> AWS CloudTrail
|   |-- Luu log dai han (5+ nam) chi phi thap -> S3 Intelligent-Tiering
|   |-- Giam sat performance real-time -> Amazon CloudWatch
|   |-- Theo doi thay doi cau hinh -> AWS Config
|
|-- NETWORK SECURITY?
|   |-- Truy cap Bedrock khong qua internet -> AWS PrivateLink
|   |-- Quan ly data flow S3 <-> SageMaker -> VPC + S3 Gateway Endpoint
|   |-- Cach ly tai nguyen -> Amazon VPC + Security Groups
|
|-- DATA PROTECTION?
|   |-- Ma hoa du lieu luu tru -> AWS KMS (at rest)
|   |-- Ma hoa du lieu truyen -> TLS/SSL (in transit)
|   |-- Phat hien PII trong S3 -> Amazon Macie
|   |-- Kiem soat quyen truy cap -> IAM Roles & Policies
|
|-- CONTENT SAFETY (GenAI)?
|   |-- Chan noi dung doc hai -> Bedrock Guardrails
|   |-- Chan prompt injection -> Bedrock Guardrails
|   |-- Filter PII trong output -> Bedrock Guardrails
|
|-- COMPLIANCE?
|   |-- Can bao cao tuan thu (ISO, SOC) -> AWS Artifact
|   |-- Tu dong hoa kiem toan -> AWS Audit Manager
|   |-- Quet lo hong bao mat -> Amazon Inspector
|   |-- Khuyen nghi best practices -> AWS Trusted Advisor
|
|-- SHARED RESPONSIBILITY (BEDROCK)?
    |-- AWS: Patching, infrastructure, hardware
    |-- Customer: Data encryption, IAM, VPC config, monitoring
```

## 5.5 Flashcard Section 5

> **Q1:** Cong ty dung Bedrock. Trach nhiem bao mat NAO thuoc ve cong ty?
> **A1:** Bao mat du lieu khi truyen (in transit) va khi luu tru (at rest). AWS lo infra + patching.

> **Q2:** VPC khong duoc phep truy cap internet. Lam sao ket noi Bedrock?
> **A2:** AWS PrivateLink (tao VPC Endpoint de truy cap Bedrock qua mang noi bo AWS).

> **Q3:** Can ghi lai moi request den Bedrock API va luu 5 nam voi chi phi thap nhat. Chon 2 dich vu?
> **A3:** AWS CloudTrail (ghi API calls) + Amazon S3 Intelligent-Tiering (luu tru re, tu dong chuyen tier).

> **Q4:** Quan ly luong du lieu tu S3 den SageMaker Studio. Chon gi?
> **A4:** Cau hinh SageMaker chay trong VPC voi S3 Gateway Endpoint. KHONG chon Inspector hay Macie.

> **Q5:** CloudTrail khac CloudWatch khac Config the nao?
> **A5:** CloudTrail = ghi API calls (audit). CloudWatch = monitor metrics/logs (performance). Config = theo doi thay doi cau hinh (compliance).

> **Q6:** Macie khac Inspector the nao?
> **A6:** Macie = tim PII/du lieu nhay cam trong S3. Inspector = quet lo hong bao mat cho EC2/container/Lambda.

> **Q7:** Can bao cao tuan thu ISO/SOC. Dich vu nao?
> **A7:** AWS Artifact (tai bao cao). AWS Audit Manager (tu dong hoa kiem toan).

> **Q8:** Bedrock Guardrails bao ve khoi nhung gi?
> **A8:** Noi dung doc hai (toxicity), prompt injection, PII leakage, denied topics.

---

# TONG HOP: MASTER DECISION TREES

## Decision Tree 1: CHON DICH VU AWS PHU HOP

```
YEU CAU CUA BAN LA GI?
|
|-- XAY DUNG ML MODEL?
|   |-- Tu code -> SageMaker (Training + Endpoint)
|   |-- No-code -> SageMaker Canvas
|   |-- AutoML tu dong -> SageMaker Autopilot
|   |-- Pre-trained model -> SageMaker JumpStart
|
|-- DUNG FOUNDATION MODEL (GenAI)?
|   |-- Serverless API, khong quan ly infra -> Amazon Bedrock
|   |-- Can control instance -> SageMaker JumpStart
|   |-- Thu nghiem nhanh -> PartyRock
|
|-- XU LY NGON NGU?
|   |-- Sentiment, entity -> Amazon Comprehend
|   |-- Dich ngon ngu -> Amazon Translate
|   |-- Speech-to-text -> Amazon Transcribe
|   |-- Text-to-speech -> Amazon Polly
|   |-- Chatbot -> Amazon Lex
|   |-- Tom tat/sinh van ban -> Amazon Bedrock (LLM)
|
|-- XU LY ANH/VIDEO?
|   |-- Nhan dien khuon mat, doi tuong -> Amazon Rekognition
|   |-- Trich xuat text tu anh/PDF -> Amazon Textract
|
|-- TIM KIEM?
|   |-- Tim kiem tai lieu noi bo -> Amazon Kendra
|   |-- Vector search cho RAG -> Amazon OpenSearch
|
|-- GOI Y/DE XUAT?
|   |-- Recommendation san pham -> Amazon Personalize
|
|-- GIAM SAT?
|   |-- Performance metrics -> Amazon CloudWatch
|   |-- Model drift -> SageMaker Model Monitor
|   |-- API audit -> AWS CloudTrail
|
|-- BAO MAT?
|   |-- VPC isolation -> PrivateLink
|   |-- Data encryption -> AWS KMS
|   |-- PII detection -> Amazon Macie
|   |-- Content filtering -> Bedrock Guardrails
```

## Decision Tree 2: INFERENCE MODE

```
CHON INFERENCE MODE:
|
|-- Du lieu >1GB + Khong can ngay + Xu ly hang loat?
|   -> BATCH TRANSFORM
|
|-- Du lieu lon + Can xu ly lau (den 60 phut/request)?
|   -> ASYNCHRONOUS INFERENCE
|
|-- Workload bat on dinh + Muon pay-as-you-go + Auto-scale tu 0?
|   -> SERVERLESS INFERENCE
|
|-- Can tra loi ngay (< vai giay) + Chatbot/API?
|   -> REAL-TIME INFERENCE
```

## Decision Tree 3: CUSTOMIZATION

```
MUON TUY CHINH MODEL THE NAO?
|
|-- Them kien thuc tu tai lieu (FAQ, policy)?
|   -> RAG (Bedrock Knowledge Bases)
|   Chi phi: THAP NHAT | Cap nhat: De dang | Khong doi model
|
|-- Thay doi style/tone hoac day task chuyen biet?
|   -> FINE-TUNING
|   Chi phi: TRUNG BINH | Can labeled data | Doi model
|
|-- Hieu thuat ngu chuyen nganh + Du lieu KHONG gan nhan?
|   -> CONTINUED PRE-TRAINING
|   Chi phi: CAO | Can nhieu du lieu | Doi model sau
|
|-- Huan luyen lai tu dau?
|   -> RE-TRAINING / PRE-TRAINING
|   Chi phi: RAT CAO | Chi dung khi that su can thiet
```

## Decision Tree 4: RESPONSIBLE AI

```
VAN DE RESPONSIBLE AI?
|
|-- Giai thich quyet dinh cua ML model?
|   -> SageMaker Clarify (SHAP, feature importance)
|
|-- Phat hien bias trong du lieu/model?
|   -> SageMaker Clarify (pre-training & post-training bias metrics)
|
|-- Fix bias cost-effective?
|   -> Them du lieu da dang + Fine-tune lai
|
|-- Chan noi dung doc hai trong GenAI?
|   -> Bedrock Guardrails
|
|-- Tai lieu hoa model de audit?
|   -> SageMaker Model Cards (custom model)
|   -> AWS AI Service Cards (dich vu cua AWS)
|
|-- Human review cho du doan khong chac chan?
|   -> Amazon A2I (Augmented AI)
```

---

# BANG TONG HOP: DICH VU DE NHAM LAN

| Dich vu A | Dich vu B | Cach phan biet |
|-----------|-----------|---------------|
| CloudTrail | CloudWatch | Trail = AUDIT (API calls). Watch = MONITOR (metrics). |
| CloudWatch | Config | Watch = performance metrics. Config = configuration changes. |
| Macie | Inspector | Macie = PII in S3. Inspector = vulnerabilities in EC2/Lambda. |
| Comprehend | Textract | Comprehend = NLP analysis. Textract = OCR (PDF->text). |
| Transcribe | Translate | Transcribe = speech->text. Translate = language->language. |
| Personalize | SageMaker | Personalize = recommendation ONLY. SageMaker = full ML platform. |
| Clarify | Guardrails | Clarify = bias/explainability. Guardrails = content filtering. |
| Model Cards | AI Service Cards | Model Cards = YOUR custom model. AI Service Cards = AWS services. |
| Bedrock | JumpStart | Bedrock = serverless FM API. JumpStart = deploy on SageMaker. |
| Agents | Guardrails | Agents = DO actions. Guardrails = BLOCK content. |
| K-means | k-NN | K-means = clustering (unsupervised). k-NN = classification (supervised). |
| RAG | Fine-tuning | RAG = add knowledge (cheap). Fine-tune = change behavior (more $). |
| ROUGE | BLEU | ROUGE = summarization. BLEU = translation. |
| Artifact | Audit Manager | Artifact = download reports. Audit Manager = automate audits. |
| PrivateLink | VPC Endpoint | PrivateLink = technology. VPC Endpoint = the actual connection point. |
| Temperature | CFG Scale | Temperature = text randomness. CFG = image adherence to prompt. |

---

# KE HOACH ON TAP GAN NGAY THI

| Giai doan | Thoi gian | Noi dung |
|-----------|-----------|---------|
| **Tuan 1** | Section 1 + 2 | Nam vung ML fundamentals + GenAI concepts. Hoc thuoc Decision Trees. |
| **Tuan 2** | Section 3 | Tap trung RAG vs Fine-tuning, Prompt Engineering, Metrics (ROUGE/BLEU). Day la section NHIEU CAU NHAT (28%). |
| **Tuan 3** | Section 4 + 5 | Responsible AI + Security. Hoc thuoc bang "Dich vu de nham lan". |
| **Tuan 4** | Lam de thi | Lam lai 6 de trong Full6de.md. Review sai. Doc lai Flashcards. |

---

> **LUU Y QUAN TRONG:** Section 3 (28%) + Section 2 (24%) = 52% de thi. Tap trung on 2 section nay nhieu nhat!

---

# PHU LUC: CAC PATTERN BO SUNG TU DE THI

## A. Bedrock Guardrails - Phan biet 4 loai filter

| Loai filter | Chuc nang | Vi du |
|-------------|----------|-------|
| **Content filters** | Phan loai va chan noi dung theo CATEGORY (politics, hate, violence, adult) | "Politically influenced ideas in newsletter" -> Content filters |
| **Denied topics** | Chan cac CHU DE cu the duoc dinh nghia truoc | Chan "investment advice" trong chatbot |
| **Word filters** | Chan theo TU KHOA cu the (regex) | Chan tu "bomb", "kill" |
| **Sensitive information filters** | Phat hien va che PII/PHI (ten, SDT, so CMND) | Chan thong tin ca nhan trong output |

**Meo:** Content filters = phan loai NGHIA. Word filters = chi khop TU. Denied topics = chan CHU DE. Sensitive = chan PII.

## B. Metrics cho tung loai bai toan

| Bai toan | Metric phu hop | Metric SAI |
|----------|---------------|------------|
| **Summarization** | ROUGE | BLEU, RMSE, AUC |
| **Translation** | BLEU | ROUGE, MSE, F1 |
| **Classification** | Accuracy, Precision, Recall, F1, AUC | RMSE, ROUGE |
| **Regression** | RMSE, MAE, MSE | AUC, ROUGE, BLEU |
| **Fraud detection** (giam false positives) | **Precision** | Recall (Recall giam false negatives) |
| **Medical diagnosis** (khong bo sot) | **Recall** | Precision |
| **Semantic similarity** | BERTScore | ROUGE, BLEU |

**Meo:** Precision = "trong so flag la fraud, bao nhieu THAT SU la fraud?" (giam review vo ich). Recall = "trong so fraud that, bao nhieu da DUOC PHAT HIEN?" (khong bo sot).

## C. ML Pipeline Stages (Thu tu)

```
1. Data Collection -> 2. EDA (Exploratory Data Analysis) -> 3. Data Pre-processing
-> 4. Feature Engineering -> 5. Model Training -> 6. Hyperparameter Tuning
-> 7. Model Evaluation -> 8. Deployment -> 9. Monitoring
```

| Hoat dong | Giai doan |
|-----------|-----------|
| Tao correlation matrix, statistics, visualization | **EDA** |
| Lam sach, scaling, encoding, xu ly missing values | **Data Pre-processing** |
| Tao bien moi, PCA, one-hot encoding | **Feature Engineering** |
| Chon learning rate, batch size, so layers | **Hyperparameter Tuning** |
| Do accuracy, ROUGE, BLEU tren test set | **Model Evaluation** |
| SageMaker Model Monitor phat hien drift | **Monitoring** |

## D. Foundation Model Lifecycle

```
1. Data Selection -> 2. Model Selection -> 3. Pre-training
-> 4. Fine-tuning -> 5. Evaluation -> 6. Deployment -> 7. Feedback
```

**Luu y:** Giai doan EVALUATION la luc thuc hien cac test danh gia do chinh xac. KHONG phai Deployment hay Fine-tuning.

## E. Inference Parameters Summary

| Parameter | Tang len | Giam xuong | Ap dung cho |
|-----------|---------|------------|-------------|
| **Temperature** | Ngau nhien, sang tao hon | Xac dinh, nhat quan hon | Text generation (LLM) |
| **Top_p** | Xem xet nhieu token hon | Gioi han token duoc chon | Text generation (LLM) |
| **Top_k** | Xem xet k token nhieu hon | Chi chon tu top-k it hon | Text generation (LLM) |
| **CFG Scale** | Bam sat prompt hon | Ngau nhien hon | Image generation (Stable Diffusion) |
| **Max tokens** | Output dai hon | Output ngan hon | Text generation (LLM) |
| **Steps** | Anh chat luong hon (cham) | Nhanh hon (kem chat luong) | Image generation |

## F. IaC (Infrastructure as Code) cho ML

- IaC (CloudFormation, CDK, Terraform) giup: **Deploy scalable & consistent ML workloads**
- IaC KHONG: Train model, Lam feature engineering, Toi uu hyperparameters
- Bay: "IaC helps train ML models" = SAI

## G. Clustering Use Cases

| Tinh huong | Ky thuat |
|-----------|---------|
| Nhom khach hang theo lich su mua hang | **Clustering** (K-means) |
| Phan loai email spam/not spam | **Classification** |
| Du doan gia nha | **Regression** |
| Du bao doanh thu theo thang | **Time-series forecasting** |
| Goi y san pham | **Amazon Personalize** (recommendation) |

## H. "Explainability" vs "Transparency" vs "Interpretability"

| Khai niem | Nghia | AWS Tool |
|-----------|-------|----------|
| **Explainability** | TAI SAO model ra quyet dinh do (feature importance, SHAP) | SageMaker Clarify |
| **Transparency** | MO TA model (intended use, data, limitations) | SageMaker Model Cards |
| **Interpretability** | KHA NANG HIEU cach model hoat dong (don gian = de hieu) | Model Complexity quyet dinh |

**Bay:** Cau hoi hoi "transparency and explainability" -> Co the la Model Cards (vi no cung co the chua Clarify insights).
