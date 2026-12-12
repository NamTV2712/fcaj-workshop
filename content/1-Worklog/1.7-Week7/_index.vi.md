---
title: "Worklog Tuần 7"
date: 2026-10-31
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
### Mục tiêu tuần 7:

Tuần này mình gác lại phần code tính năng để nhìn TINA ở mức hệ thống. Mình muốn chốt kiến trúc AWS, viết ra các luồng chính và ước tính chi phí cho hai kịch bản sử dụng. Mình cũng cần dựng skeleton CloudFormation, một CI tối thiểu và chuẩn bị baseline cho U4 – Retained Meeting Experience.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình vẽ kiến trúc AWS: CloudFront + WAF → ALB → ECS Fargate cho `web`, `bot`, `agent`; phía sau là RDS PostgreSQL, ElastiCache Valkey, S3, Bedrock và SES. Mình bổ sung VPC endpoint cho S3/ECR, ghi chú luồng REST/WebSocket/audio rồi review sơ đồ với nhóm để chốt các thành phần MVP. | 26/10/2026 | 26/10/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 3 | Mình ước tính chi phí bằng AWS Pricing Calculator cho 2 kịch bản: demo 2 giờ/ngày và 8 giờ/ngày. Kết quả cho thấy Fargate, NAT Gateway, Bedrock và lưu trữ là các cost driver chính; mình ghi rõ giả định về số cuộc họp, thời lượng và số người dùng. | 27/10/2026 | 27/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 4 | Mình viết CloudFormation skeleton `infra/lab/foundation.yaml` gồm S3, ECR và IAM Role cho các task. Mình tạo GitHub Actions CI chạy lint, pytest và docker build (không deploy production), sau đó validate template và dọn tài nguyên lab. | 28/10/2026 | 28/10/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/) |
| 5 | Mình tạo workspace U4 với branch `feature/u4-retained-meeting`, đồng bộ `main` và ghi baseline commit. Mình cài dependencies, chạy backend/extension checks, ghi lại các lỗi baseline và đọc acceptance criteria của U4 để xác định phụ thuộc vào U1/U2/U3/U5. | 29/10/2026 | 29/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |
| 6 | Mình thiết kế luồng history/detail/export/delete/receipt/navigation và các trạng thái loading/error. Mình định nghĩa NFR gồm access control, pagination, retention, reliability, accessibility và performance, viết `docs/u4-design.md` rồi review với mentor trước khi chốt kế hoạch triển khai. | 30/10/2026 | 30/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 7:

Nhóm đã có kiến trúc AWS v1.0 thống nhất, bám sát proposal và đủ rõ để bắt đầu triển khai. Mình cũng có cost model cho hai kịch bản, biết thành phần nào chiếm chi phí lớn nhất để sau này tối ưu. Skeleton CloudFormation và CI cơ bản giúp cả nhóm dùng chung thay vì mỗi người dựng một kiểu.

Phần U4 mất khá nhiều thời gian vì phải đọc lại code cũ và xác định baseline. Mình đã ghi lại commit, môi trường và các lỗi hiện có, đồng thời viết design document với acceptance criteria, luồng và NFR. Kế hoạch triển khai thì đã chốt, nhưng mình biết vẫn sẽ phải điều chỉnh khi bắt tay vào code.

### Sản phẩm bàn giao cho TINA:

- `docs/architecture.md` và sơ đồ kiến trúc v1.0.
- `docs/cost-model.md`: ước tính chi phí và các giả định.
- `infra/lab/foundation.yaml`, `.github/workflows/ci.yml`.
- `docs/u4-baseline.md`, `docs/u4-design.md`.

### Học thêm trong tuần:

Mình ôn SQS, SNS, EventBridge, retry và DLQ cho xử lý sự kiện. Mình cũng xem lại CloudFormation, ECS/Fargate, RDS/ElastiCache, CloudFront/WAF, SES và Route 53 vì tuần này phải dùng đến chúng trong sơ đồ kiến trúc. Cuối tuần mình dành thời gian đọc thêm về thiết kế kiến trúc, NFR và quy trình review tài liệu kỹ thuật.
