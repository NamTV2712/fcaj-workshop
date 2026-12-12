---
title: "Worklog Tuần 1"
date: 2026-09-19
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
### Mục tiêu tuần 1:

Tuần đầu tiên mình dành để hiểu vấn đề ghi chú cuộc họp thật sự nằm ở đâu, thay vì vội chọn công nghệ. Mình muốn cả nhóm thống nhất một format transcript chung, rồi dựng một công cụ nhỏ đủ để kiểm chứng dữ liệu đầu vào. Cuối tuần, mình đặt mục tiêu chốt được phạm vi MVP, repo làm việc và kế hoạch 11 tuần.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình phỏng vấn nhanh 5 người quen (sinh viên, giảng viên, thành viên nhóm) về cách họ ghi chú khi họp. Ai cũng than phiền ít nhất một trong ba chuyện: quên action item, không tìm lại được đoạn đã trao đổi, hoặc mất quá nhiều thời gian viết biên bản. Từ đó mình viết problem statement và vài persona đầu tiên cho TINA. | 14/09/2026 | 14/09/2026 | Ghi chú phỏng vấn nội bộ |
| 3 | Mình xem cách Google Meet, Zoom và Jitsi xuất transcript, rồi tạo 3 file JSON mẫu với các trường `speaker`, `start`, `end`, `text`. Sau khi đối chiếu, mình viết `schema/transcript.schema.json` để cả nhóm dùng chung một chuẩn dữ liệu. | 15/09/2026 | 15/09/2026 | [JSON Schema](https://json-schema.org/) |
| 4 | Mình viết `tools/parse_transcript.py` để đọc JSON, tính thời lượng nói theo từng người, đếm từ và thử phát hiện câu hỏi/action item bằng regex. Phần test mình bổ sung các case thiếu timestamp và câu tiếng Việt có dấu. | 16/09/2026 | 16/09/2026 | [Python Documentation](https://docs.python.org/3/) |
| 5 | Mình chạy parser trên 3 transcript mẫu và vẽ biểu đồ speaking time. Regex bắt được khá nhiều câu hỏi nhưng cũng có false positive, nhất là khi người nói dùng từ "không" hoặc câu đùa. Mình ghi lại các case sai để tính hướng thay bằng model phân loại sau này. | 17/09/2026 | 17/09/2026 | [Matplotlib Documentation](https://matplotlib.org/) |
| 6 | Mình dựng [repo TINA](https://github.com/poor-frog/TINA), viết README, tạo issue board và thống nhất quy ước commit. Cuối ngày mình tổng hợp `docs/discovery.md` gồm problem statement, persona, phạm vi và kế hoạch 11 tuần, rồi review lại với mentor trước khi chốt việc tuần 2. | 18/09/2026 | 18/09/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 1:

Điều mình hài lòng nhất là có được problem statement và persona bám sát nhu cầu thật, không phải suy đoán. Cả nhóm cũng đã thống nhất JSON Schema transcript, nên các tuần sau không phải sửa định dạng dữ liệu nữa. Parser đầu tiên chạy được trên cả 3 file mẫu và xuất ra báo cáo speaking time.

Phần chưa ổn là regex nhận diện action item còn sai khá nhiều. Mình chưa giải quyết được trong tuần này, chỉ ghi lại các trường hợp sai và đề xuất chuyển sang model phân loại ở giai đoạn sau. Repo, issue board và kế hoạch 11 tuần thì đã sẵn sàng để cả nhóm bắt đầu.

### Sản phẩm bàn giao cho TINA:

- `docs/discovery.md`: problem statement, persona, pain point và phạm vi MVP.
- `schema/transcript.schema.json`: chuẩn dữ liệu transcript đầu vào.
- `tools/parse_transcript.py`: công cụ phân tích speaking time và action item.
- `reports/speaking_time.png`: biểu đồ minh họa kết quả trên dữ liệu mẫu.

### Học thêm trong tuần:

Mình tranh thủ hoàn thành các module AWS cơ bản: Introduction to AWS, Management Console, Generative AI với Kiro và AWS Optimization. Song song đó mình ôn lại Transformer/GPT/BERT, các thuật toán ML cổ điển, SHAP, A/B Testing, RAG và FastAPI. Phần attention mình thấy liên quan trực tiếp đến việc giữ ngữ cảnh hội thoại, còn RAG và FastAPI thì chắc chắn sẽ dùng cho TINA sau này.
