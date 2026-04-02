# 🛡️ AWS SECURITY SERVICES - ON TAP AIF-C01

> **Tổng hợp kiến thức AWS Security Services cho kỳ thi AWS Certified AI Practitioner (AIF-C01)**

---

## 📋 Mục Lục

1. [IAM - Identity and Access Management](#1-iam---identity-and-access-management)
2. [Amazon EC2](#2-amazon-ec2)
3. [AWS Lambda](#3-aws-lambda)
4. [VPC & Network Security](#4-vpc--network-security)
5. [Amazon Macie](#5-amazon-macie)
6. [AWS Config](#6-aws-config)
7. [Amazon Inspector](#7-amazon-inspector)
8. [AWS CloudTrail](#8-aws-cloudtrail)
9. [AWS Artifact](#9-aws-artifact)
10. [AWS Audit Manager](#10-aws-audit-manager)
11. [AWS Trusted Advisor](#11-aws-trusted-advisor)
12. [Decision Tree](#12-decision-tree)
13. [Comparison Tables](#13-comparison-tables)
14. [Exam Tips](#14-exam-tips)

---

## 1. IAM - Identity and Access Management

### 1.1 Tổng Quan IAM

**IAM (Identity and Access Management)** là dịch vụ toàn cầu của AWS, dùng để quản lý quyền truy cập vào các tài nguyên AWS một cách bảo mật.

### Các Thành Phần Chính

| Thành phần | Mô tả |
|------------|-------|
| **IAM Users** | Đại diện cho một người dùng cụ thể trong tổ chức |
| **IAM Groups** | Tập hợp các users, chỉ chứa users (không chứa groups khác) |
| **IAM Policies** | JSON document xác định quyền (Allow/Deny) |
| **IAM Roles** | Quyền được gán cho AWS services hoặc cross-account access |

### 1.2 IAM Users

- **Root User**: Tài khoản gốc được tạo khi đăng ký AWS - chỉ nên dùng để setup ban đầu
- **IAM Users**: Tài khoản cho từng người trong tổ chức
- Mỗi user có:
  - Tên đăng nhập (username)
  - Password cho console
  - Access keys cho API/CLI

### 1.3 IAM Groups

- Dùng để nhóm các users có cùng chức năng
- **Best practice**: Gán permissions cho group thay vì từng user
- User có thể thuộc nhiều groups

### 1.4 IAM Policies

**Cấu trúc Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "Statement ID",
    "Effect": "Allow" | "Deny",
    "Principal": "AWS account/role/user",
    "Action": ["s3:GetObject", ...],
    "Resource": "arn:aws:s3:::bucket-name/*",
    "Condition": {...}
  }]
}
```

**Các loại Policies:**
- **Managed Policies**: AWS-managed và Customer-managed
- **Inline Policies**: Gắn trực tiếp vào user/role/group

**Nguyên tắc Least Privilege**: Chỉ cấp quyền tối thiểu cần thiết cho user

### 1.5 IAM Roles

- Dùng cho **AWS Services** (EC2, Lambda, Bedrock...)
- Dùng cho **Cross-account access**
- Dùng cho **Federation** (SSO)
- Role có thể được assume bởi services/users

---

## 2. Amazon EC2

### 2.1 Tổng Quan

**EC2 (Elastic Compute Cloud)** là dịch vụ IaaS cho phép thuê virtual machines (instances) trên AWS.

### Các Thành Phần Chính

| Thành phần | Mô tả |
|------------|-------|
| **AMI** | Amazon Machine Image - template cho OS |
| **Instance Types** | T2, M5, C5, R5, G4dn... (CPU, RAM, GPU) |
| **EBS Volumes** | Block storage gắn vào instance |
| **Security Groups** | Firewall cho EC2 |
| **User Data** | Bootstrap script chạy khi khởi động |

### Instance Types

```
Family      | Use Case
------------|------------------------------------------
T2/T3       | Burstable - dev/test, web servers
M5          | General Purpose - balanced workloads
C5          | Compute Optimized - batch processing
R5          | Memory Optimized - in-memory DB
G4dn        | GPU - ML inference, graphics
P3/P4       | Deep Learning - training
```

### Security Groups

- **Stateful**: Response traffic tự động được cho phép
- Chỉ có **Allow rules** (không có Deny)
- Mặc định: Deny all inbound, Allow all outbound

---

## 3. AWS Lambda

### 3.1 Tổng Quan

**Lambda** là FaaS (Function as a Service) - serverless compute service cho phép chạy code mà không cần provisioning servers.

### Đặc Điểm

| Đặc điểm | Chi tiết |
|----------|----------|
| **Pricing** | Pay per request + compute time |
| **Max Runtime** | 15 phút |
| **Languages** | Node.js, Python, Java, C#, Go, Ruby... |
| **Memory** | 128 MB - 10 GB |
| **Scaling** | Tự động |
| **Free Tier** | 1M requests + 400K GB-seconds/tháng |

### Use Cases

- **Event-driven**: S3 trigger, API Gateway, EventBridge
- **Serverless APIs**: Kết hợp với API Gateway
- **Background tasks**: Xử lý async
- **Real-time file processing**: Image thumbnail generation

---

## 4. VPC & Network Security

### 4.1 VPC Concepts

**VPC (Virtual Private Cloud)** là virtual network riêng trong AWS cloud.

### Các Thành Phần

| Thành phần | Mô tả |
|------------|-------|
| **VPC** | Virtual network với CIDR range |
| **Subnet** | Phân vùng trong VPC (Public/Private) |
| **Internet Gateway (IGW)** | Kết nối VPC với internet |
| **NAT Gateway** | Cho phép private subnet truy cập internet |
| **VPC Endpoints** | Truy cập AWS services privately |
| **PrivateLink** | Công nghệ đằng sau VPC Endpoints |

### 4.2 Public vs Private Subnets

```
Public Subnet:
  → Có IGW
  → Instances có public IP
  → Accessible từ internet

Private Subnet:
  → Không có IGW trực tiếp
  → Access internet qua NAT Gateway
  → Không accessible từ internet
```

### 4.3 VPC Endpoints & PrivateLink

**Khi nào cần VPC Endpoints?**
- Khi cần truy cập AWS services **privately** (không qua internet)
- Khi deploy AI/ML models trong private subnet
- Khi cần compliance - traffic không ra internet

**Các loại:**
- **Gateway Endpoints**: S3, DynamoDB (free)
- **Interface Endpoints**: Other AWS services (PrivateLink)

---

## 5. Amazon Macie

### Tổng Quan

**Macie** là fully managed data security và data privacy service sử dụng ML để discover và protect sensitive data.

### Chức Năng Chính

- Phát hiện **PII (Personally Identifiable Information)** trong S3 buckets
- Gửi alerts qua **EventBridge**
- Tích hợp với SNS, Lambda để automation

### Use Case
```
Kiểm tra dữ liệu trước khi train AI model
→ Đảm bảo không có PII trong training data
→ Compliance với GDPR, HIPAA...
```

---

## 6. AWS Config

### Tổng Quan

**Config** giúp audit và record compliance của resources bằng cách ghi lại configuration changes over time.

### Chức Năng

- **Configuration Recorder**: Ghi lại thay đổi config
- **Config Rules**: Kiểm tra compliance (vd: restricted-ssh, s3-bucket-public-access)
- **Config Timeline**: Xem lịch sử thay đổi
- **CloudTrail Integration**: Xem ai đã thay đổi

### Use Cases
```
✓ Kiểm tra Security Groups có SSH mở không?
✓ Kiểm tra S3 buckets có public access không?
✓ Track thay đổi ALB configuration
✓ Compliance auditing
```

---

## 7. Amazon Inspector

### Tổng Quan

**Inspector** là automated security assessment service cho EC2, ECR images, và Lambda functions.

### Đánh Giá

| Loại | Mô tả |
|------|-------|
| **EC2** | Network reachability + OS vulnerabilities |
| **ECR** | Container image vulnerabilities |
| **Lambda** | Code + package dependencies vulnerabilities |

### Features
- **Continuous scanning**: Tự động scan khi có CVE updates
- **Risk scoring**: Đánh giá mức độ nghiêm trọng
- **Integration**: Gửi findings to Security Hub, EventBridge

---

## 8. AWS CloudTrail

### Tổng Quan

**CloudTrail** cung cấp governance, compliance, audit cho AWS accounts.

### Chức Năng

- **Event History**: Ghi lại tất cả API calls (90 days default)
- **Trail**: Lưu logs lâu dài vào S3
- **Insights**: Phát hiện bất thường

### Loại Events
- **Management Events**: CRUD operations
- **Data Events**: S3 object operations
- **CloudTrail Insights**: Anomaly detection

### Use Case
```
Ai đã xóa EC2 instance?
→ Kiểm tra CloudTrail event
→ Xem: ai, cái gì, khi nào
```

---

## 9. AWS Artifact

### Tổng Quan

**Artifact** là portal cung cấp on-demand access to AWS compliance documentation và agreements.

### Hai Loại Chính

| Loại | Mô tả |
|------|-------|
| **Artifact Reports** | Download compliance reports (ISO, PCI, SOC...) |
| **Artifact Agreements** | Review, accept, track AWS agreements (BAA, HIPAA) |

### Use Cases
```
✓ Download SOC compliance reports
✓ Download ISO certifications  
✓ Accept Business Associate Addendum (BAA)
✓ HIPAA agreements
✓ Third-party ISV reports (Marketplace Vendor Insights)
```

---

## 10. AWS Audit Manager

### Tổng Quan

**Audit Manager** giúp continuously assess risk và compliance của AWS workloads, chuẩn bị cho audits.

### Quy Trình

1. **Select Frameworks**: GDPR, HIPAA, PCI, SOC 2...
2. **Define Scope**: Accounts, regions, services
3. **Automated Evidence Collection**: Tự động thu thập bằng chứng
4. **Control Reviews**: Đánh giá controls
5. **Generate Reports**: Tạo reports sẵn sàng cho audit

### Use Cases
```
✓ Continuous compliance monitoring
✓ Chuẩn bị cho external audits
✓ Gather evidence tự động
✓ Identify root causes of non-compliance
```

---

## 11. AWS Trusted Advisor

### Tổng Quan

**Trusted Advisor** cung cấp real-time guidance về AWS account assessment.

### Các Category Checks

| Category | Mô tả |
|---------|-------|
| **Cost Optimization** | Phát hiện cơ hội tiết kiệm cost |
| **Performance** | Cải thiện performance |
| **Security** | Security groups, S3 permissions... |
| **Fault Tolerance** | High availability recommendations |
| **Service Limits** | Kiểm tra service limits |
| **Operational Excellence** | Best practices |

### Hai Tập Checks

| Tập | Yêu cầu |
|------|---------|
| **Core Checks** | Basic (free) |
| **Full Checks** | Business/Enterprise support plan |

### Use Cases
```
✓ Kiểm tra EBS Public Snapshots
✓ Kiểm tra RDS Public Snapshots  
✓ Kiểm tra Root Account usage
✓ Kiểm tra Security Group ports
✓ Cost optimization recommendations
```

---

## 12. Decision Tree

### 🔐 Security Service Selection

```
Cần bảo mật cho AI/ML workload?
│
├─ Quản lý quyền truy cập?
│  └─ IAM (Users, Groups, Policies, Roles)
│
├─ Kiểm tra ai đã làm gì?
│  └─ CloudTrail (API audit)
│
├─ Theo dõi thay đổi cấu hình?
│  └─ AWS Config (compliance tracking)
│
├─ Phát hiện vulnerabilities?
│  └─ Inspector (EC2, ECR, Lambda)
│
├─ Tìm PII trong S3?
│  └─ Macie (PII detection)
│
├─ Truy cập AWS services privately?
│  └─ VPC Endpoints / PrivateLink
│
├─ Download compliance reports?
│  └─ Artifact (ISO, PCI, SOC)
│
├─ Chuẩn bị audit?
│  └─ Audit Manager (continuous audit)
│
└─ Account assessment?
   └─ Trusted Advisor (recommendations)
```

### 🎯 EC2 vs Lambda Selection

```
Cần server vật lý / long-running?
├─ YES → EC2
│  └─ Full OS control
│  └─ Persistent storage
│  └─ Long-running processes
│
└─ NO (serverless, event-driven)?
   └─ Lambda
      └─ Short executions (<15 min)
      └─ Automatic scaling
      └─ Pay per use
```

### 🌐 VPC Endpoint Selection

```
Cần truy cập AWS services privately?
│
├─ S3 hoặc DynamoDB?
│  └─ Gateway Endpoint (FREE)
│
└─ Other AWS services?
   └─ Interface Endpoint (PrivateLink)
      └─ E.g., Bedrock, SageMaker, Comprehend...
```

---

## 13. Comparison Tables

### 📊 IAM vs VPC Security

| Feature | IAM | VPC Security |
|---------|-----|---------------|
| **Type** | Identity-based | Network-based |
| **Scope** | AWS resources | Network traffic |
| **Use Case** | Who can do what | How to connect |
| **Components** | Users, Roles, Policies | SG, NACL, VPC |

### 📊 Security Services Comparison

| Service | Purpose | Key Feature | Pricing |
|---------|---------|-------------|---------|
| **IAM** | Identity & Access | Users, Roles, Policies | Free |
| **CloudTrail** | API Auditing | Event history | ~$2/100k events |
| **Config** | Config Tracking | Compliance rules | ~$0.003/config item |
| **Inspector** | Vulnerability Scanning | EC2, ECR, Lambda | Pay per assessment |
| **Macie** | PII Detection | S3 data discovery | Pay per scan |
| **Artifact** | Compliance Docs | Reports download | Free |
| **Trusted Advisor** | Recommendations | 5 categories | Varies by plan |

### 📊 CloudWatch vs CloudTrail vs Config

| Feature | CloudWatch | CloudTrail | Config |
|---------|------------|------------|--------|
| **Purpose** | Monitoring | API Audit | Config Tracking |
| **Tracks** | Metrics, Logs | API calls | Resource configs |
| **Retention** | Configurable | 90 days (default) | Configurable |
| **Use Case** | Performance | Security audit | Compliance |

---

## 14. Exam Tips

### 💡 Key Points to Remember

1. **IAM là Global Service** - Không có region
2. **Least Privilege Principle** - Chỉ cấp quyền tối thiểu cần thiết
3. **Root Account** - Chỉ dùng để setup, không dùng hàng ngày
4. **Security Groups là Stateful** - Response tự động được allow
5. **CloudTrail enabled by default** - Ghi lại tất cả API calls
6. **VPC Endpoints** - Truy cập AWS services không qua internet
7. **Inspector** - Scanning vulnerabilities cho EC2, ECR, Lambda
8. **Macie** - Phát hiện PII trong S3
9. **Artifact** - Download compliance reports (ISO, PCI, SOC)

### 🎯 Common Exam Scenarios

**Scenario 1: "Cần biết ai đã xóa resource?"**
→ **CloudTrail**

**Scenario 2: "Cần kiểm tra security groups có SSH mở không?"**
→ **AWS Config** (với restricted-ssh rule)

**Scenario 3: "Cần phát hiện PII trong S3 buckets?"**
→ **Amazon Macie**

**Scenario 4: "Cần scan vulnerabilities trong EC2?"**
→ **Amazon Inspector**

**Scenario 5: "Cần truy cập Bedrock privately từ private subnet?"**
→ **VPC Endpoint (PrivateLink)**

**Scenario 6: "Cần download ISO certification reports?"**
→ **AWS Artifact**

**Scenario 7: "Cần chuẩn bị cho audit (GDPR, HIPAA)?"**
→ **AWS Audit Manager**

**Scenario 8: "Cần account assessment recommendations?"**
→ **AWS Trusted Advisor**

---

## 📝 Quick Reference

### IAM Policy Elements
```
Effect     → Allow hoặc Deny
Action     → API calls (vd: s3:GetObject)
Resource   → ARN của resource
Principal  → Ai được áp dụng (vd: arn:aws:iam::123456789012:user/Alice)
Condition  → Điều kiện áp dụng (vd: IP address, time...)
```

### EC2 User Data
- Chỉ chạy **1 lần** khi instance khởi động
- Chạy với **root user** permissions
- Dùng để bootstrap - install software, configure...

### Lambda Limits
- **Max runtime**: 15 phút
- **Memory**: 128 MB - 10 GB
- **Payload**: 6 MB (API Gateway), 128 KB (direct invocation)
- **Free tier**: 1M requests + 400K GB-seconds/month

### VPC Endpoint Types
- **Gateway**: S3, DynamoDB (FREE)
- **Interface**: Other services (PrivateLink - $$$

---

## ✅ Exam Tips Summary

| Nhớ | Không nhớ |
|-----|-----------|
| IAM = Identity & Access | CloudTrail = API Audit |
| CloudTrail = Ai làm gì | Config = Thay đổi gì |
| Inspector = Vulnerabilities | Macie = PII detection |
| Artifact = Download reports | Audit Manager = Continuous audit |
| VPC Endpoint = Private access | Trusted Advisor = Recommendations |

---

*Chúc các bạn thi đậu AWS Certified AI Practitioner (AIF-C01)! 🎉*

---

**Nguồn**: 23 bài giảng từ Folder 12 - AWS Security Services
