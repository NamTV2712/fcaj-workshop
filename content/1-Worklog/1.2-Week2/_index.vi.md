---
title: "Worklog Tuần 2"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Mục tiêu tuần 2:

- Đánh giá khả năng nhận dạng tiếng Việt của Whisper trên dữ liệu họp thực tế.
- Chọn cấu hình chunk phù hợp cho pipeline gần thời gian thực.
- Đóng gói API `/transcribe` và lưu audio mẫu trên S3 để cả nhóm tái sử dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cài `faster-whisper` trong WSL2 và chuẩn bị 3 clip tiếng Việt ngắn (10–30 giây) từ dữ liệu tự tạo. <br> - Chạy thử model `small` và `medium`, đo thời gian xử lý trên CPU. <br> - Ghi lại dung lượng model và mức RAM tiêu thụ. | 21/09/2026 | 21/09/2026 | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| 3 | - Đánh giá WER thủ công trên 3 clip, tập trung vào dấu tiếng Việt, từ chuyên ngành và tên riêng. <br> - So sánh chunk 5s, 10s và 30s: độ trễ, độ mượt và số segment bị cắt giữa câu. <br> - Ghi chú ảnh hưởng của nhiễu và người nói chồng nhau. | 22/09/2026 | 22/09/2026 | [OpenAI Whisper](https://github.com/openai/whisper) |
| 4 | - Viết API FastAPI `/transcribe` nhận file audio, trả JSON gồm `text`, `segments`, `language`. <br> - Giới hạn dung lượng 10 MB và chỉ chấp nhận WAV/MP3. <br> - Thêm xử lý lỗi khi file không có tiếng hoặc quá ngắn. | 23/09/2026 | 23/09/2026 | [FastAPI](https://fastapi.tiangolo.com/) |
| 5 | - Tạo bucket S3 lab và IAM Role chỉ cho phép đọc/ghi prefix `audio-samples/`. <br> - Upload 3 clip mẫu, thử endpoint với file tải từ S3 và đo thời gian phản hồi. <br> - Ghi chú chi phí ước tính cho STT và lưu trữ audio. | 24/09/2026 | 24/09/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) |
| 6 | - Viết `docs/stt-benchmark.md` tổng hợp WER, latency và cấu hình chunk đề xuất. <br> - Dọn bucket/IAM Role thử nghiệm, kiểm tra Billing. <br> - Đề xuất pipeline: audio chunk → STT → segment → database. | 25/09/2026 | 25/09/2026 | [AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Kết quả đạt được tuần 2:

- Biết được chất lượng STT tiếng Việt của Whisper trên dữ liệu họp ngắn và các trường hợp dễ sai.
- Chọn được cấu hình chunk cân bằng giữa độ trễ và độ chính xác.
- Có API `/transcribe` chạy local, sẵn sàng để tích hợp vào pipeline.
- Hiểu cách dùng IAM Role thay cho access key khi đọc audio từ S3.
- Có bảng benchmark và đề xuất pipeline rõ ràng cho tuần 3.

### Sản phẩm bàn giao cho TINA:

- `docs/stt-benchmark.md`: bảng so sánh model, chunk size, WER và latency.
- `api/transcribe.py`: endpoint `/transcribe` với validation và xử lý lỗi.
- `audio-samples/`: 3 clip mẫu và transcript tham chiếu.
- Đề xuất pipeline STT kèm ước tính chi phí ban đầu.

### Học thêm trong tuần:

- Ôn IAM, VPC, EC2 và IAM Role; thực hành Cloud9.
- Hoàn thành 4 khóa NLP trên Coursera: Classification & Vector Spaces, Probabilistic Models, Sequence Models và Attention Models.
- Đọc thêm bài báo **Attention Is All You Need** và ghi chú liên hệ với STT/transcript.
