---
aliases: ["/vi/5-workshop/5.5-policy/"]
title: "Bảo mật, giám sát và chi phí"
date: 2026-11-25
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## 1. Kiểm tra quyền và secret

Vào **IAM → Roles**, xem execution role và task role do stack tạo. Kiểm tra ECR repository, S3 bucket, Secrets Manager và ECS task được cấp quyền phù hợp với môi trường của bạn. Không chụp policy chứa account ID nếu chưa che. EC2 builder chỉ nên tồn tại trong thời gian build.

{{< workshop-screenshot file="19-role-policy.png" description="Role và phạm vi policy của môi trường thực hành; che định danh tài khoản." >}}

RDS, Valkey và service chạy trong subnet riêng; secret được tham chiếu bằng ARN. CloudFront sử dụng WAF và VPC origin tới ALB nội bộ. Cấu hình hiện tại dành cho lab: xem lại mã hóa kết nối nội bộ, backup, IAM và rule WAF trước khi phục vụ người dùng thật.

## 2. Xem CloudWatch Logs, Metrics và Cảnh báo

Trong **ECS → Clusters → service → Tasks → task → Logs**, hoặc **CloudWatch → Log groups**, xem log khi task khởi động và lúc thử meeting (template `tina-full.yml` tự tạo sẵn 13 Log Group cho toàn bộ ECS service và bật `CloudWatchMetricsEnabled` cho AWS WAF). Trong CloudFormation, tab **Events** cho biết lỗi khởi tạo stack. Không đưa access token, URL meeting, nội dung transcript hoặc thông tin cá nhân vào ảnh.

{{< workshop-screenshot file="20-logs.png" description="CloudWatch log của task đã che token, thông tin người dùng và nội dung meeting." >}}

Để theo dõi sức khỏe hệ thống, mở **CloudWatch → Metrics → All metrics** kiểm tra `AWS/ECS` (`CPUUtilization`, `MemoryUtilization`), `AWS/ApplicationELB` (`HTTPCode_Target_5XX_Count`, `HealthyHostCount`) và `AWS/RDS` (`CPUUtilization`, `FreeStorageSpace`, `DatabaseConnections`). Khi cần bộ giám sát hoàn chỉnh (10 Metric Filter, 20 Alarm và 1 Dashboard tổng hợp), bạn có thể triển khai thêm template `deploy/aws/staging-workspace-s3-monitoring.yml` từ nhánh `main` (xem [Mục 5.4.3.5](../5.4-data-compute/5.4.3-ecs-load-balancer/5.4.3.5-extensions/)).

Nếu ECS `CannotPullContainerError`, kiểm tra đúng digest ARM64, execution role ECR và đường ra NAT. Nếu hết quota, kiểm tra Service Quotas. Nếu target unhealthy, kiểm tra log Terminal, port 3000 và health path `/api/auth/providers`.

## 3. Ước tính chi phí và tối ưu chi phí

Xem **Billing → Budgets** và **Cost Explorer**; chi phí có thể cập nhật chậm. Budget chỉ gửi cảnh báo, không tự xóa tài nguyên.

### Ước tính chi phí tham khảo (`us-east-1`, 1 môi trường thí điểm)

Bảng dưới được dự toán trực tiếp bằng công cụ **[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=04b53757440e9ad133a92817dd4c845f609a5c2f)** ([xem link dự toán công khai](https://calculator.aws/#/estimate?id=04b53757440e9ad133a92817dd4c845f609a5c2f)) theo đơn giá on-demand chính thức của AWS tại `us-east-1` cho **1 môi trường thí điểm** (≈10 người dùng, ≈5 cuộc họp/tuần, ≈20 giờ họp/tháng):

{{< workshop-screenshot file="27-pricing-calculator.png" description="Bảng tổng kết dự toán chi phí TINA trên AWS Pricing Calculator tại us-east-1 ($133,66/tháng, $1.603,92/12 tháng)." >}}

| Nhóm dịch vụ | Cấu hình chính | Chi phí/tháng (USD) |
| --- | --- | ---: |
| **ECS Fargate (ARM64)** | Web/Agent chạy 24/7 ($28,84) + Bot/VieGem/VieNeu chạy theo cuộc họp ≈20 giờ/tháng ($3,16) | 32,00 |
| **Mạng** | 1 ALB ($16,66) + 1 NAT Gateway ($33,30) + 3 Public IPv4 ($10,95) + CloudFront ($0,95) + Route 53 1 Hosted Zone ($0,50) | 62,36 |
| **Dữ liệu** | RDS PostgreSQL `db.t4g.micro` + 20 GB gp3 ($13,98) + ElastiCache Valkey `cache.t4g.micro` ($9,34) + S3 ($0,26) | 23,58 |
| **AI & Gửi thư** | Amazon Bedrock `amazon.nova-lite-v1:0` ($0,54) + Amazon SES tùy chọn ($0,02) | 0,56 |
| **Bảo mật & Giám sát** | AWS WAF ($8,06) + Secrets Manager ($2,05) + KMS ($1,03) + CloudWatch ($3,02) + ECR ($1,00) | 15,16 |
| **Tổng cộng (chạy 24/7)** | **1 môi trường thí điểm (1.603,92 USD / 12 tháng)** | **133,66** |
| **Chi phí làm lab (2–3 giờ)** | Triển khai thực hành xong xóa ngay theo Mục 5.6 | **≈1–2 USD / buổi lab** |

> **Lưu ý:** Nếu bạn triển khai template gộp `tina-full.yml` (5.4A) và giữ nguyên toàn bộ service mở rộng (Voice, Agent, MCP, Flows, 4 VPC Interface Endpoints) chạy 24/7 không xóa, chi phí sẽ cao hơn bảng tối giản trên. Hãy luôn chạy bước dọn dẹp ở [Mục 5.6](../5.6-cleanup-evidence/) ngay sau khi hoàn tất thực hành.

### Các biện pháp tối ưu chi phí

1. **Dùng kiến trúc ARM64 (Graviton) trên Fargate & RDS `t4g`**: giảm ≈20% chi phí compute so với x86_64 cùng cấu hình.
2. **Dùng VPC Endpoints (S3 Gateway miễn phí, ECR/Logs/Secrets Manager)**: giảm lưu lượng đi qua NAT Gateway (tránh phí $0.045/GB xử lý qua NAT).
3. **Tắt/scale về 0 ngoài giờ làm việc**: đưa các ECS service không cần trực về `desiredCount=0` và tạm dừng RDS ngoài giờ (≈10 giờ/ngày, 5 ngày/tuần) giúp giảm chi phí thực tế xuống còn **≈70–80 USD/tháng**.
4. **Chạy Bot & VieGem theo nhu cầu (on-demand)**: task Bot chỉ spawn khi có cuộc họp và tự dừng khi kết thúc, không tốn tiền chạy nhàn rỗi 24/7.
5. **S3 Lifecycle & Budget Alerts**: cấu hình rule tự xóa file tạm `runtime-invocations/` sau 1 ngày, chuyển bản ghi âm cũ sang lớp lưu trữ rẻ hơn và đặt **AWS Budgets** cảnh báo ở các mốc **50%, 80%, 100%**.

{{< workshop-screenshot file="21-budget.png" description="Budget tài khoản thực hành và trạng thái cảnh báo; che email và account ID." >}}

Khi ngừng thực hành, chuyển sang [dọn dẹp](../5.6-cleanup-evidence/) để tránh tiếp tục tính phí.
