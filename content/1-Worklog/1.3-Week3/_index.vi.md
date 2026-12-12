---
title: "Worklog Tuần 3"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
### Mục tiêu tuần 3:

Tuần này mình muốn kiểm chứng một giả định khá quan trọng: bot có thể tham gia cuộc họp bằng Playwright không, và nếu được thì giới hạn nằm ở đâu. Song song, mình cần chốt schema dữ liệu v1 để lưu meeting, người tham gia, transcript và notes. Mình cũng đặt mục tiêu chạy được stack local bằng Docker Compose và viết ADR để cả nhóm cùng hiểu hướng đi.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | Mình dựng một trang mock meeting bằng HTML rồi viết script Playwright headless để mở trang, đọc danh sách người tham gia và chat, ghi lại sự kiện join/leave. Sau khi thử, mình xác nhận Playwright không lấy trực tiếp được audio của tab; mình ghi lại ba hướng thay thế: virtual audio device, bot riêng hoặc meeting API. | 28/09/2026 | 28/09/2026 | [Playwright](https://playwright.dev/python/) |
| 3 | Mình thiết kế schema v1 gồm `meetings`, `participants`, `transcript_segments` và `notes`. Mình viết migration SQL, tạo khóa ngoại và index theo `meeting_id` + `start_ms`, rồi test với PostgreSQL local và dữ liệu transcript mẫu. | 29/09/2026 | 29/09/2026 | [PostgreSQL Documentation](https://www.postgresql.org/docs/) |
| 4 | Mình viết Dockerfile cho FastAPI và `docker-compose.yml` gồm `web` + `postgres`, thêm healthcheck, volume và biến môi trường mẫu. Sau đó mình viết script import transcript JSON vào database và chạy thử end-to-end. | 30/09/2026 | 30/09/2026 | [Docker Compose](https://docs.docker.com/compose/) |
| 5 | Mình viết ADR-001 so sánh ba hướng bot: Playwright + virtual audio, meeting bot SDK/API và thu audio riêng. Mình chọn hướng cho MVP, ghi rõ rủi ro về điều khoản sử dụng, độ ổn định và chi phí, rồi đem ADR đi review với mentor. | 01/10/2026 | 01/10/2026 | [Architecture Decision Records](https://adr.github.io/) |
| 6 | Mình review schema với nhóm và sửa lại khóa ngoại, index sau góp ý. Mình viết thêm `docs/data-model.md` mô tả quan hệ giữa các bảng và vòng đời dữ liệu, rồi commit schema, compose và ADR lên [repo TINA](https://github.com/poor-frog/TINA). | 02/10/2026 | 02/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 3:

Kết quả rõ nhất là mình hiểu Playwright chỉ giải quyết được phần điều khiển trình duyệt, không phải phần thu audio. Điều này giúp nhóm không mất thêm thời gian đi sai hướng. Schema v1 chạy được trên PostgreSQL với dữ liệu mẫu, và stack `web + postgres` đã ổn định sau vài lần sửa healthcheck.

ADR-001 là thứ mình phải viết kỹ nhất trong tuần, vì nó ảnh hưởng đến toàn bộ kiến trúc sau này. Mình vẫn chưa chắc hướng bot sẽ ổn định trong môi trường thật, nên trong ADR mình ghi rõ các rủi ro thay vì kết luận quá sớm. Việc tổ chức migration và index cũng giúp mình chuẩn bị cho dữ liệu lớn hơn ở các tuần sau.

### Sản phẩm bàn giao cho TINA:

- `db/migrations/001_init.sql`: schema v1 và index.
- `docker-compose.yml`, `Dockerfile`: môi trường local cho web API và PostgreSQL.
- `docs/adr/ADR-001-meeting-bot.md`: quyết định hướng bot và rủi ro.
- `bot/playwright_spike.py`: script thử nghiệm bot trên trang mock meeting.

### Học thêm trong tuần:

Mình làm hai lab **Hosting a Static Website with Amazon S3** và **Creating a Database with Amazon RDS**, sau đó thêm **Optimizing Compute Costs with Amazon Lightsail** và **Automating Application Scaling with Amazon EC2 Auto Scaling**. Ngoài ra mình ôn lại WSL 2 + Ubuntu, các lệnh Linux cơ bản và cách Docker quản lý image/container/volume, vì tuần này phải dùng gần như mỗi ngày.
