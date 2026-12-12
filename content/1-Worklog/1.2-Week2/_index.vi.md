---
title: "Worklog Tuần 2"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Mục tiêu tuần 2:

Sau tuần 1, mình biết dữ liệu transcript trông như thế nào nhưng chưa biết chất lượng STT tiếng Việt có đủ dùng cho TINA hay không. Tuần này mình muốn tự chạy Whisper trên vài clip họp ngắn, đo WER và chọn kích thước chunk phù hợp. Mình cũng đặt mục tiêu đóng gói API `/transcribe` và lưu audio mẫu trên S3 để cả nhóm dùng lại.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình cài `faster-whisper` trong WSL2 và chuẩn bị 3 clip tiếng Việt ngắn (10–30 giây) từ dữ liệu tự tạo. Mình chạy thử model `small` và `medium`, đo thời gian xử lý trên CPU rồi ghi lại dung lượng model và RAM tiêu thụ. | 21/09/2026 | 21/09/2026 | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| 3 | Mình nghe lại từng clip và đánh giá WER thủ công, chú ý nhất đến dấu tiếng Việt, từ chuyên ngành và tên riêng. Sau đó mình so sánh chunk 5s, 10s và 30s về độ trễ, độ mượt và số segment bị cắt giữa câu; phần nhiễu và người nói chồng nhau mình ghi riêng vì chưa xử lý được. | 22/09/2026 | 22/09/2026 | [OpenAI Whisper](https://github.com/openai/whisper) |
| 4 | Mình viết endpoint FastAPI `/transcribe` nhận file audio và trả về `text`, `segments`, `language`. Endpoint giới hạn upload 10 MB, chỉ nhận WAV/MP3, và mình thêm các nhánh lỗi cho file im lặng hoặc quá ngắn. | 23/09/2026 | 23/09/2026 | [FastAPI](https://fastapi.tiangolo.com/) |
| 5 | Mình tạo bucket S3 lab và một IAM Role chỉ được đọc/ghi trong prefix `audio-samples/`. Mình upload 3 clip, gọi endpoint với file tải từ S3 và đo thời gian phản hồi; cuối ngày ghi lại chi phí ước tính cho STT và lưu trữ audio. | 24/09/2026 | 24/09/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) |
| 6 | Mình tổng hợp `docs/stt-benchmark.md` gồm WER, latency và cấu hình chunk đề xuất. Sau khi dọn bucket/IAM Role thử nghiệm và kiểm tra Billing, mình phác ra pipeline audio chunk → STT → segment → database để chuẩn bị cho tuần 3. | 25/09/2026 | 25/09/2026 | [AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Kết quả đạt được tuần 2:

Mình đã biết Whisper tiếng Việt mạnh ở đâu và yếu ở đâu. Câu ngắn, ít nhiễu thì kết quả khá tốt, nhưng tên riêng và từ chuyên ngành thường bị viết sai, còn lúc có người nói chồng thì gần như mất chữ. Từ bảng so sánh, mình chọn chunk 10 giây vì cân bằng được độ trễ và độ chính xác; chunk 5 giây nhanh hơn nhưng cắt câu nhiều, còn 30 giây thì chờ lâu.

API `/transcribe` đã chạy local và sẵn sàng để tích hợp. Mình cũng hiểu rõ hơn cách dùng IAM Role thay cho access key khi đọc audio từ S3. Kết quả benchmark và đề xuất pipeline được ghi lại đầy đủ để tuần 3 khỏi phải làm lại từ đầu.

### Sản phẩm bàn giao cho TINA:

- `docs/stt-benchmark.md`: bảng so sánh model, chunk size, WER và latency.
- `api/transcribe.py`: endpoint `/transcribe` với validation và xử lý lỗi.
- `audio-samples/`: 3 clip mẫu và transcript tham chiếu.
- Đề xuất pipeline STT kèm ước tính chi phí ban đầu.

### Học thêm trong tuần:

Mình ôn lại IAM, VPC, EC2 và IAM Role, thực hành thêm trên Cloud9. Bên NLP, mình hoàn thành 4 khóa Coursera: Classification & Vector Spaces, Probabilistic Models, Sequence Models và Attention Models. Mình cũng đọc lại bài **Attention Is All You Need** và ghi chú những điểm có thể áp dụng cho STT/transcript, đặc biệt là cách model giữ ngữ cảnh giữa các segment.
