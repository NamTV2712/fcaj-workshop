---
aliases: ["/vi/5-workshop/5.1-workshop-overview/"]
title: "Tổng quan và tiêu chí đánh giá"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Bạn sẽ tạo gì?

Trên tài khoản AWS mới, CloudFormation tạo VPC hai Availability Zone, ECS Fargate cluster (ARM64), S3 bucket riêng, NAT Gateway/VPC Endpoints, RDS PostgreSQL, Valkey, CloudFront + WAF, ALB nội bộ và toàn bộ các ECS service (Terminal, Gateway, Meeting/Admin API, Runtime, Bot, **VieGem ASR**, Agent/MCP/Flows và tùy chọn Voice LiveKit/VieNeu). Bạn có thể **copy nhanh bộ image `linux/arm64` dựng sẵn từ GHCR (`workshop-arm64`)** vào ECR bằng CloudShell (xem [5.4A](../5.4-full-cloudformation/)) hoặc tự build từ source. Dùng tên có `staging` vì một số template và quyền ECR yêu cầu tiền tố này; toàn bộ tài nguyên vẫn thuộc tài khoản của bạn.

![Sơ đồ kiến trúc TINA trên AWS](/images/5-Workshop/tina/tina-aws-architecture.jpg)

```text
Trình duyệt → CloudFront/WAF → ALB nội bộ → Terminal (ECS Fargate)
                                              ↓
                                  Gateway + meeting/admin API
                                    ↓           ↓        ↓
                             Runtime/ECS bot   RDS    Valkey
                                    ↓           ↓        ↓
                                  S3         VieGem   Agent/MCP/Flows
```

Để đánh giá bài thực hành, cần xem stack của chính người học tạo thành công, service đạt trạng thái mong muốn và thử luồng đăng nhập/meeting. Stack `CREATE_COMPLETE` chỉ xác nhận AWS đã tạo tài nguyên, chưa chứng minh toàn bộ chức năng TINA hoạt động.

Sau khi hoàn thành các phần bên dưới, ảnh này thể hiện danh sách stack của **tài khoản thực hành**:

{{< workshop-screenshot file="01-cloudformation-staging.png" description="Các stack TINA do bạn tạo và trạng thái trong CloudFormation." >}}

Ảnh kế tiếp thể hiện trạng thái service trong cluster của bạn:

{{< workshop-screenshot file="02-ecs-services.png" description="ECS service của tài khoản thực hành, gồm desired và running tasks." >}}

## Lựa chọn dịch vụ & AWS Well-Architected Framework

| Dịch vụ AWS | Vai trò trong TINA | Lý do lựa chọn |
| --- | --- | --- |
| **Amazon CloudFront + AWS WAF** | Lớp biên toàn cầu, HTTPS/TLS, chặn tấn công web | Giấu hoàn toàn ALB nội bộ (VPC Origin), không mở trực tiếp port ứng dụng ra Internet và tận dụng Free Tier. |
| **Amazon ECS trên AWS Fargate (ARM64)** | Chạy 15 microservice container (Web, Core, Bot, VieGem, Voice, Agent, Flows) | Serverless container không cần quản trị EC2; chip ARM64 (Graviton) tiết kiệm ~20% chi phí và tự tách task Bot theo từng cuộc họp. |
| **Amazon RDS PostgreSQL (`db.t4g.micro`)** | Lưu cuộc họp, transcript đã chốt, ghi chú, người dùng | Managed RDBMS hỗ trợ full-text search và giao dịch ACID; dễ dừng/bật và tạo snapshot khôi phục. |
| **Amazon ElastiCache Valkey (`cache.t4g.micro`)** | Stream transcript realtime & pub/sub WebSocket | Độ trễ dưới 1 ms cho luồng phụ đề trực tiếp; Valkey rẻ hơn ~20% so với Redis OSS trên cùng cấu hình. |
| **Amazon S3 + VPC Gateway Endpoint** | Lưu bản ghi âm, cache VieNeu TTS (`voice-replies/`) & artifact | Bền vững cao, chi phí thấp (`$0.023/GB`), kết hợp Lifecycle Policy và S3 Gateway Endpoint miễn phí (không tốn phí NAT). |
| **Amazon Bedrock (`amazon.nova-lite-v1:0` / Claude)** | Ghi chú trực tiếp, tóm tắt, dịch song ngữ & Ask TINA | Serverless GenAI trả theo token, không cần thuê GPU 24/7, tích hợp IAM Role không dùng API key cứng. |
| **Amazon SES + Route 53 (mở rộng)** | Gửi email tổng kết sau họp & DNS tên miền riêng (`meettina.site`, DKIM/SPF/DMARC, ACM) | Chi phí siêu thấp (SES ≈$0.02/200 email, Route 53 $0.50/Hosted Zone), có sẵn CloudWatch Alarm theo dõi bounce/complaint. |
| **IAM, Secrets Manager, KMS, CloudWatch** | Bảo mật, mã hóa, log, metric và cảnh báo | Không hard-code secret trong code/Git; toàn bộ log và cảnh báo tập trung một nơi. |

**Đối chiếu 5 trụ cột AWS Well-Architected Framework:**
- **Security (Bảo mật):** Nguyên tắc **Least Privilege** cho từng IAM Task Role; RDS, Valkey và toàn bộ ECS task nằm trong **Private Subnet**; không hard-code credentials (dùng Secrets Manager + KMS); CloudFront + WAF đứng trước Internal ALB.
- **Operational Excellence (Vận hành xuất sắc):** 100% hạ tầng định nghĩa bằng **Infrastructure as Code (CloudFormation)** tái lập được; tập trung log/metric/alarm trên **CloudWatch**; có script `staging-power.sh` hỗ trợ tắt/bật nhanh ngoài giờ.
- **Reliability (Độ tin cậy):** VPC trải rộng **2 Availability Zone**, ECS tự thay thế container lỗi qua ALB/Container health check, RDS giữ final snapshot và S3 bật cơ chế bảo vệ dữ liệu.
- **Performance Efficiency (Hiệu năng):** Kiến trúc ARM64 (Graviton), stream transcript qua Valkey nội bộ trong VPC để giảm độ trễ, tách riêng dịch vụ nặng (VieGem ASR, Voice) khỏi Web/Core.
- **Cost Optimization (Tối ưu chi phí):** Dự toán bằng [AWS Pricing Calculator](https://calculator.aws/), dùng ARM64 + Valkey + Bedrock pay-per-token, chạy Bot theo nhu cầu, đặt **AWS Budgets** (50%/80%/100%) và dọn dẹp triệt để sau lab.

## Tiêu chí cuối bài

- URL CloudFront của bạn mở được trang TINA và đăng nhập bằng tài khoản Google thử nghiệm.
- ECS core, runtime và terminal chạy ổn định; target group terminal healthy.
- Tạo cuộc họp thử được phép, quan sát bot; nếu bật ASR, kiểm tra transcript và ghi rõ lỗi nếu có.
- Biết nguồn chi phí và xóa đúng tài nguyên khi kết thúc.
