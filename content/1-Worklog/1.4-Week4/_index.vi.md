---
title: "Worklog Tuần 4"
date: 2026-10-10
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
### Mục tiêu tuần 4:

- Xây pipeline transcript gần thời gian thực qua WebSocket.
- Đảm bảo thứ tự segment, xử lý backpressure và timeout.
- Đo độ trễ p50/p95 và xác định điểm nghẽn của pipeline.
- Bổ sung logging, health check và metrics để dễ chẩn đoán.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết kế giao thức WebSocket: `start`, `audio_chunk`, `end`, `ack` và `error`. <br> - Thêm `session_id`, `sequence` và timestamp vào từng message. <br> - Ghi tài liệu giao thức ngắn gọn để client và server dùng chung. | 05/10/2026 | 05/10/2026 | [FastAPI WebSockets](https://fastapi.tiangolo.com/advanced/websockets/) |
| 3 | - Cài đặt endpoint `/ws/audio` trong FastAPI, buffer audio theo session và gọi STT stub. <br> - Trả về partial transcript trong khi nhận chunk và final transcript khi kết thúc. <br> - Xử lý trường hợp client ngắt kết nối giữa chừng. | 06/10/2026 | 06/10/2026 | [Starlette WebSockets](https://www.starlette.io/websockets/) |
| 4 | - Viết client Python gửi file WAV theo chunk 100 ms, mô phỏng 2 người nói. <br> - Đo latency p50/p95 từ lúc gửi chunk đến khi nhận partial transcript. <br> - Thêm timeout, giới hạn buffer và cơ chế backpressure. | 07/10/2026 | 07/10/2026 | [Python asyncio](https://docs.python.org/3/library/asyncio.html) |
| 5 | - Thêm structured logging dạng JSON, endpoint `/healthz` và metrics đơn giản (số chunk, số segment, độ trễ). <br> - Chạy thử 3 client đồng thời và ghi lại lỗi mất chunk/thứ tự segment. <br> - Sửa lỗi và chạy lại bài test tải. | 08/10/2026 | 08/10/2026 | [Python logging](https://docs.python.org/3/library/logging.html) |
| 6 | - Viết `docs/realtime.md` mô tả giao thức, kiến trúc buffer và kết quả đo latency. <br> - Commit code, test client và báo cáo. <br> - Đề xuất hướng tối ưu cho tuần 5. | 09/10/2026 | 09/10/2026 | Repo nội bộ của nhóm |

### Kết quả đạt được tuần 4:

- Có pipeline WebSocket nhận audio chunk và trả transcript theo thời gian thực.
- Hiểu rõ latency của pipeline và các yếu tố ảnh hưởng: kích thước chunk, xử lý STT, mạng.
- Xử lý được backpressure và timeout cơ bản, không làm mất thứ tự segment.
- Có logging/metrics để chẩn đoán khi chạy nhiều client.
- Tài liệu giao thức giúp các thành viên khác tích hợp dễ hơn.

### Sản phẩm bàn giao cho TINA:

- `api/ws_audio.py`: endpoint `/ws/audio` và logic buffer.
- `tools/ws_client.py`: client gửi audio chunk để test.
- `docs/realtime.md`: giao thức, kiến trúc và báo cáo latency p50/p95.
- `docs/protocol.md`: mô tả message `start`, `audio_chunk`, `end`, `ack`, `error`.

### Học thêm trong tuần:

- Ôn Linux/WSL, Bash, `systemd`, `journalctl`, networking và Docker Compose.
- Lab AWS CLI trên EC2, Lambda shutdown + Slack, CloudWatch/Grafana và Route 53 Resolver.
- Lab VM Import/Export, DMS/SCT và Tags/Resource Groups.
