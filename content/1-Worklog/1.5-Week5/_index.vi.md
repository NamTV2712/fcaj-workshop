---
title: "Worklog Tuần 5"
date: 2026-10-17
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Mục tiêu tuần 5:

- Tích hợp Amazon Bedrock để tạo summary, decisions và action items từ transcript.
- Thiết kế prompt và schema JSON ổn định cho output.
- Xây bộ eval nhỏ và so sánh prompt/temperature.
- Thêm guardrail PII và fallback khi model trả JSON lỗi.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc API Amazon Bedrock, chọn model Claude phù hợp và tạo IAM Role chỉ cho phép `bedrock:InvokeModel`. <br> - Viết prompt template tiếng Việt với output JSON gồm `summary`, `decisions`, `action_items`, `owners`, `deadlines`. <br> - Ghi rõ giới hạn độ dài transcript và cách xử lý khi transcript quá dài. | 12/10/2026 | 12/10/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| 3 | - Cài đặt service `summarize`, gọi Bedrock với retry/timeout và validate JSON trả về. <br> - Log token usage và thời gian phản hồi cho từng request. <br> - Test với 3 transcript mẫu, ghi lại lỗi parse JSON và cách khắc phục. | 13/10/2026 | 13/10/2026 | [Bedrock InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| 4 | - Tạo bộ eval 10 cuộc họp giả lập với transcript ngắn. <br> - Định nghĩa rubric 4 tiêu chí: độ phủ nội dung, decisions, action items và hallucination. <br> - So sánh 2 prompt và 2 mức temperature, ghi kết quả vào bảng. | 14/10/2026 | 14/10/2026 | Bộ dữ liệu eval nội bộ |
| 5 | - Phân tích kết quả eval, xác định prompt tốt nhất và các trường hợp model bịa thông tin. <br> - Thêm bước redact email/số điện thoại trước khi gửi transcript lên Bedrock. <br> - Viết fallback prompt và xử lý khi JSON không hợp lệ. | 15/10/2026 | 15/10/2026 | [Amazon Comprehend PII](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) |
| 6 | - Viết `docs/summary-eval.md` tổng hợp rubric, kết quả và quyết định chọn prompt. <br> - Commit service, prompt và bộ eval. <br> - Đề xuất hướng cải thiện cho tuần 6. | 16/10/2026 | 16/10/2026 | Repo nội bộ của nhóm |

### Kết quả đạt được tuần 5:

- Có service tóm tắt cuộc họp chạy được với Amazon Bedrock.
- Hiểu chi phí token và các yếu tố ảnh hưởng đến chất lượng summary.
- Chọn được prompt/temperature tốt hơn dựa trên rubric thay vì cảm tính.
- Có guardrail redact PII và fallback khi model trả JSON lỗi.
- Có báo cáo eval làm cơ sở để cải thiện prompt ở các tuần sau.

### Sản phẩm bàn giao cho TINA:

- `api/summarize.py`: service gọi Bedrock và validate JSON.
- `prompts/summary_vi_v1.txt`, `prompts/summary_vi_v2.txt`: hai phiên bản prompt.
- `eval/summary_cases.json`: 10 cuộc họp giả lập và tiêu chí đánh giá.
- `docs/summary-eval.md`: bảng so sánh prompt, temperature và failure cases.

### Học thêm trong tuần:

- Ôn IAM + Tags, AWS Systems Manager và Session Manager; thực hành CloudFormation cơ bản.
- Ôn IAM Identity Center, Permissions Boundaries và điều kiện chuyển giao IAM Role.
- Lab Security Hub, WAF, AWS Backup; VPC Peering, Transit Gateway; CodePipeline và Storage Gateway.
