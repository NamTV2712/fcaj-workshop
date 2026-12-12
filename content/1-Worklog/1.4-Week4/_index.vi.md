---
title: "Worklog Tuần 4"
date: 2026-10-10
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
### Mục tiêu tuần 4:

Tuần này mình chuyển từ xử lý file sang luồng gần thời gian thực. Mục tiêu là có một pipeline WebSocket nhận audio chunk, trả transcript dần dần và không làm lộn thứ tự segment. Mình cũng muốn đo được độ trễ p50/p95, xử lý backpressure cơ bản và thêm logging/metrics để lúc có lỗi còn biết đường chẩn đoán.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình thiết kế giao thức WebSocket gồm `start`, `audio_chunk`, `end`, `ack` và `error`, thêm `session_id`, `sequence` và timestamp vào từng message. Mình viết một tài liệu ngắn để client và server dùng chung, tránh mỗi bên hiểu một kiểu. | 05/10/2026 | 05/10/2026 | [FastAPI WebSockets](https://fastapi.tiangolo.com/advanced/websockets/) |
| 3 | Mình cài endpoint `/ws/audio` trong FastAPI, buffer audio theo session và gọi STT stub. Server trả partial transcript trong lúc nhận chunk, final transcript khi kết thúc, và mình xử lý thêm trường hợp client ngắt kết nối giữa chừng. | 06/10/2026 | 06/10/2026 | [Starlette WebSockets](https://www.starlette.io/websockets/) |
| 4 | Mình viết client Python gửi file WAV theo chunk 100 ms và mô phỏng 2 người nói. Mình đo latency p50/p95 từ lúc gửi chunk đến khi nhận partial transcript, rồi thêm timeout, giới hạn buffer và cơ chế backpressure. | 07/10/2026 | 07/10/2026 | [Python asyncio](https://docs.python.org/3/library/asyncio.html) |
| 5 | Mình thêm structured logging dạng JSON, endpoint `/healthz` và vài metric đơn giản: số chunk, số segment, độ trễ. Mình chạy thử 3 client đồng thời, ghi lại các lỗi mất chunk/mất thứ tự rồi sửa và chạy lại bài test tải. | 08/10/2026 | 08/10/2026 | [Python logging](https://docs.python.org/3/library/logging.html) |
| 6 | Mình viết `docs/realtime.md` mô tả giao thức, kiến trúc buffer và kết quả đo latency. Sau khi commit code, test client và báo cáo, mình ghi ra vài hướng tối ưu để tuần 5 thử tiếp. | 09/10/2026 | 09/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 4:

Pipeline đã nhận audio chunk và trả transcript gần như ngay khi người dùng nói, đủ để demo nội bộ. Qua các lần đo, mình thấy latency phụ thuộc chủ yếu vào kích thước chunk và thời gian xử lý STT, còn mạng nội bộ gần như không đáng kể. Phần backpressure và timeout cơ bản đã chạy, segment vẫn giữ đúng thứ tự khi có nhiều client.

Điều mình chưa làm tốt là tối ưu tốc độ: p95 vẫn còn cao hơn kỳ vọng, nhất là khi buffer phải chờ đủ chunk. Logging và metrics giúp mình thấy rõ điểm nghẽn này. Tài liệu giao thức cũng giúp các bạn khác tích hợp thử mà không phải hỏi mình quá nhiều.

### Sản phẩm bàn giao cho TINA:

- `api/ws_audio.py`: endpoint `/ws/audio` và logic buffer.
- `tools/ws_client.py`: client gửi audio chunk để test.
- `docs/realtime.md`: giao thức, kiến trúc và báo cáo latency p50/p95.
- `docs/protocol.md`: mô tả message `start`, `audio_chunk`, `end`, `ack`, `error`.

### Học thêm trong tuần:

Mình ôn Linux/WSL, Bash, `systemd`, `journalctl`, networking và Docker Compose vì tuần này phải debug khá nhiều ở tầng tiến trình. Mình cũng làm các lab AWS CLI trên EC2, Lambda shutdown + Slack, CloudWatch/Grafana và Route 53 Resolver; thêm VM Import/Export, DMS/SCT và Tags/Resource Groups. Mấy lab này giúp mình hiểu cách theo dõi một service đang chạy thật, không chỉ chạy local.
