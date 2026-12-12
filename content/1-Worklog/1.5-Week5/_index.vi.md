---
title: "Worklog Tuần 5"
date: 2026-10-17
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Mục tiêu tuần 5:

Tuần này mình bắt đầu dùng Amazon Bedrock để biến transcript thành summary, decisions và action items. Mình muốn prompt trả về JSON ổn định để backend đọc được, thay vì mỗi lần model viết một kiểu. Ngoài ra mình cần một bộ eval nhỏ để so sánh prompt/temperature, và guardrail để tránh đưa PII lên model.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình đọc API Amazon Bedrock, chọn một model Claude phù hợp và tạo IAM Role chỉ cho phép `bedrock:InvokeModel`. Mình viết prompt template tiếng Việt với output JSON gồm `summary`, `decisions`, `action_items`, `owners`, `deadlines`, đồng thời ghi rõ giới hạn độ dài transcript và cách xử lý khi transcript quá dài. | 12/10/2026 | 12/10/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| 3 | Mình cài service `summarize`, gọi Bedrock với retry/timeout và validate JSON trả về. Mỗi request mình log token usage và thời gian phản hồi, rồi test với 3 transcript mẫu để ghi lại các lỗi parse JSON và cách khắc phục. | 13/10/2026 | 13/10/2026 | [Bedrock InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| 4 | Mình tạo bộ eval gồm 10 cuộc họp giả lập với transcript ngắn, định nghĩa rubric 4 tiêu chí: độ phủ nội dung, decisions, action items và hallucination. Sau đó mình so sánh 2 prompt và 2 mức temperature, ghi kết quả vào bảng. | 14/10/2026 | 14/10/2026 | Bộ dữ liệu eval nội bộ |
| 5 | Mình phân tích kết quả eval, chọn prompt tốt nhất và ghi lại các trường hợp model bịa thông tin. Mình thêm bước redact email/số điện thoại trước khi gửi transcript lên Bedrock, đồng thời viết fallback prompt và xử lý JSON không hợp lệ. | 15/10/2026 | 15/10/2026 | [Amazon Comprehend PII](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) |
| 6 | Mình viết `docs/summary-eval.md` tổng hợp rubric, kết quả và quyết định chọn prompt. Sau khi commit service, prompt và bộ eval, mình ghi ra vài hướng cải thiện cho tuần 6. | 16/10/2026 | 16/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 5:

Service tóm tắt đã chạy được với Bedrock và trả JSON đúng schema trong phần lớn trường hợp. Mình hiểu rõ hơn chi phí token: transcript càng dài thì chi phí tăng nhanh, nên phải cắt bớt hoặc chia nhỏ trước khi gửi. Chất lượng summary phụ thuộc khá nhiều vào prompt, và temperature thấp cho kết quả ổn định hơn dù đôi lúc hơi khô.

Điều đáng lo là model vẫn bịa action item khi transcript không nói rõ. Mình đã thêm bước redact PII và fallback khi JSON lỗi, nhưng chưa thể đảm bảo tuyệt đối. Bộ eval 10 cuộc họp tuy nhỏ nhưng giúp mình chọn prompt dựa trên tiêu chí thay vì cảm tính.

### Sản phẩm bàn giao cho TINA:

- `api/summarize.py`: service gọi Bedrock và validate JSON.
- `prompts/summary_vi_v1.txt`, `prompts/summary_vi_v2.txt`: hai phiên bản prompt.
- `eval/summary_cases.json`: 10 cuộc họp giả lập và tiêu chí đánh giá.
- `docs/summary-eval.md`: bảng so sánh prompt, temperature và failure cases.

### Học thêm trong tuần:

Mình ôn IAM + Tags, AWS Systems Manager và Session Manager; thực hành CloudFormation cơ bản. Mình cũng xem lại IAM Identity Center, Permissions Boundaries và điều kiện chuyển giao IAM Role, vì tuần này phải tạo role cho Bedrock. Ngoài ra mình làm các lab Security Hub, WAF, AWS Backup, VPC Peering, Transit Gateway, CodePipeline và Storage Gateway để có thêm bối cảnh khi thiết kế hạ tầng.
