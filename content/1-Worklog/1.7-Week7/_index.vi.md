---
title: "Worklog Tuần 7"
date: 2026-10-31
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
### Mục tiêu tuần 7:

- Chốt kiến trúc AWS cho TINA và tài liệu hóa các luồng chính.
- Ước tính chi phí cho hai kịch bản sử dụng.
- Tạo skeleton CloudFormation và CI cho hạ tầng lab.
- Chuẩn bị baseline và thiết kế cho U4 – Retained Meeting Experience.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Vẽ kiến trúc AWS: CloudFront + WAF → ALB → ECS Fargate cho `web`, `bot`, `agent`; RDS PostgreSQL, ElastiCache Valkey, S3, Bedrock và SES. <br> - Bổ sung VPC endpoint cho S3/ECR và ghi chú luồng REST/WebSocket/audio. <br> - Review sơ đồ với nhóm và chốt các thành phần cho MVP. | 26/10/2026 | 26/10/2026 | [Docs](https://aws.amazon.com/architecture/) |
| 3 | - Ước tính chi phí bằng AWS Pricing Calculator cho 2 kịch bản: demo 2 giờ/ngày và 8 giờ/ngày. <br> - Xác định cost driver chính: Fargate, NAT Gateway, Bedrock và lưu trữ. <br> - Ghi rõ giả định về số cuộc họp, thời lượng và số người dùng. | 27/10/2026 | 27/10/2026 | [Docs](https://calculator.aws/) |
| 4 | - Viết CloudFormation skeleton `infra/lab/foundation.yaml` gồm S3, ECR và IAM Role cho các task. <br> - Tạo GitHub Actions CI chạy lint, pytest và docker build; không deploy production. <br> - Kiểm tra stack bằng `validate-template` và dọn tài nguyên lab. | 28/10/2026 | 28/10/2026 | [Docs](https://docs.aws.amazon.com/cloudformation/) |
| 5 | - Tạo workspace U4 với branch `feature/u4-retained-meeting`, đồng bộ `main` và ghi baseline commit. <br> - Cài dependencies, chạy backend/extension checks và ghi lại các lỗi baseline. <br> - Đọc acceptance criteria của U4 và xác định phụ thuộc vào U1/U2/U3/U5. | 29/10/2026 | 29/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |
| 6 | - Thiết kế luồng history/detail/export/delete/receipt/navigation và các trạng thái loading/error. <br> - Định nghĩa NFR: access control, pagination, retention, reliability, accessibility và performance. <br> - Viết `docs/u4-design.md`, review với mentor và chốt kế hoạch triển khai. | 30/10/2026 | 30/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 7:

- Có kiến trúc AWS v1.0 thống nhất cho TINA, bám sát proposal.
- Có cost model cho hai kịch bản và biết thành phần nào chiếm chi phí lớn.
- Có skeleton CloudFormation và CI cơ bản để cả nhóm dùng chung.
- Có baseline U4 rõ ràng, gồm commit, môi trường và các lỗi hiện có.
- Có tài liệu thiết kế U4 với acceptance criteria, luồng và NFR.

### Sản phẩm bàn giao cho TINA:

- `docs/architecture.md` và sơ đồ kiến trúc v1.0.
- `docs/cost-model.md`: ước tính chi phí và các giả định.
- `infra/lab/foundation.yaml`, `.github/workflows/ci.yml`.
- `docs/u4-baseline.md`, `docs/u4-design.md`.

### Học thêm trong tuần:

- Ôn SQS, SNS, EventBridge, retry và DLQ cho xử lý sự kiện.
- Ôn CloudFormation, ECS/Fargate, RDS/ElastiCache, CloudFront/WAF, SES và Route 53.
- Ôn thiết kế kiến trúc, NFR và quy trình review tài liệu kỹ thuật.
