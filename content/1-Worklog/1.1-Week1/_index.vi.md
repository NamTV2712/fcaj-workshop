---
title: "Worklog Tuần 1"
date: 2026-09-19
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
### Mục tiêu tuần 1:

- Xác định rõ vấn đề ghi chú cuộc họp và phạm vi khảo sát ban đầu cho TINA.
- Chuẩn hóa định dạng transcript đầu vào để cả nhóm dùng chung.
- Xây dựng công cụ phân tích transcript đầu tiên và đo các chỉ số cơ bản.
- Thiết lập repo, quy ước làm việc và kế hoạch 11 tuần.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phỏng vấn nhanh 5 người (sinh viên, giảng viên, thành viên nhóm) về thói quen ghi chú cuộc họp. <br> - Tổng hợp 3 pain point chính: bỏ sót action item, khó tìm lại nội dung đã trao đổi, mất thời gian viết biên bản. <br> - Viết problem statement và persona ban đầu cho TINA. | 14/09/2026 | 14/09/2026 | Ghi chú phỏng vấn nội bộ |
| 3 | - Khảo sát định dạng transcript của Google Meet, Zoom và Jitsi. <br> - Tạo 3 file JSON mẫu với các trường `speaker`, `start`, `end`, `text`. <br> - Viết JSON Schema `schema/transcript.schema.json` để thống nhất dữ liệu đầu vào. | 15/09/2026 | 15/09/2026 | [JSON Schema](https://json-schema.org/) |
| 4 | - Viết `tools/parse_transcript.py`: đọc JSON, tính thời lượng nói theo người, đếm từ và phát hiện câu hỏi/action item bằng regex. <br> - Thêm unit test cho các trường hợp thiếu timestamp và câu tiếng Việt có dấu. | 16/09/2026 | 16/09/2026 | [Python Documentation](https://docs.python.org/3/) |
| 5 | - Chạy parser trên 3 transcript mẫu, vẽ biểu đồ speaking time và phân bố lượt nói. <br> - Ghi lại các false positive/false negative của regex khi phát hiện action item. <br> - Đề xuất hướng thay regex bằng mô hình phân loại ở giai đoạn sau. | 17/09/2026 | 17/09/2026 | [Matplotlib Documentation](https://matplotlib.org/) |
| 6 | - Khởi tạo repo `tina-spike`, viết README, tạo issue board và quy ước commit. <br> - Viết `docs/discovery.md` tổng hợp problem statement, persona, phạm vi và kế hoạch 11 tuần. <br> - Review với mentor và chốt mục tiêu kỹ thuật cho tuần 2. | 18/09/2026 | 18/09/2026 | Repo nội bộ của nhóm |

### Kết quả đạt được tuần 1:

- Có problem statement và persona rõ ràng, bám sát nhu cầu ghi chú cuộc họp.
- Thống nhất được JSON Schema transcript để các thành viên dùng chung.
- Parser đầu tiên chạy được trên 3 transcript mẫu và tạo ra báo cáo speaking time.
- Nhận diện được giới hạn của regex trong việc hiểu ngữ nghĩa câu họp.
- Repo, issue board và kế hoạch 11 tuần đã sẵn sàng.

### Sản phẩm bàn giao cho TINA:

- `docs/discovery.md`: problem statement, persona, pain point và phạm vi MVP.
- `schema/transcript.schema.json`: chuẩn dữ liệu transcript đầu vào.
- `tools/parse_transcript.py`: công cụ phân tích speaking time và action item.
- `reports/speaking_time.png`: biểu đồ minh họa kết quả trên dữ liệu mẫu.

### Học thêm trong tuần:

- Hoàn thành các module AWS cơ bản: Introduction to AWS, Management Console, Generative AI với Kiro và AWS Optimization.
- Ôn Transformer/GPT/BERT, các thuật toán ML cổ điển, SHAP, A/B Testing, RAG và FastAPI.
- Ghi chú các khái niệm có thể áp dụng cho TINA: attention cho ngữ cảnh hội thoại, RAG cho hỏi đáp và FastAPI cho backend.
