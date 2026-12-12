---
title: "Worklog Tuần 3"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
### Mục tiêu tuần 3:

- Kiểm chứng khả năng bot tham gia cuộc họp và xác định giới hạn kỹ thuật của Playwright.
- Thiết kế schema dữ liệu v1 cho meeting, participant, transcript và notes.
- Chạy được stack local gồm web API và PostgreSQL bằng Docker Compose.
- Viết ADR cho hướng bot để cả nhóm cùng thống nhất.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Dựng trang mock meeting bằng HTML để thử nghiệm bot. <br> - Viết script Playwright headless mở trang, đọc danh sách người tham gia và chat, ghi lại sự kiện join/leave. <br> - Xác định Playwright không lấy trực tiếp audio của tab; ghi lại các phương án: virtual audio device, bot riêng hoặc meeting API. | 28/09/2026 | 28/09/2026 | [Playwright](https://playwright.dev/python/) |
| 3 | - Thiết kế schema v1: `meetings`, `participants`, `transcript_segments`, `notes`. <br> - Viết migration SQL, tạo khóa ngoại và index theo `meeting_id` + `start_ms`. <br> - Test schema với PostgreSQL local và dữ liệu transcript mẫu. | 29/09/2026 | 29/09/2026 | [PostgreSQL Documentation](https://www.postgresql.org/docs/) |
| 4 | - Viết Dockerfile cho FastAPI và `docker-compose.yml` gồm `web` + `postgres`. <br> - Thêm healthcheck, volume và biến môi trường mẫu. <br> - Viết script import transcript JSON vào database và chạy thử end-to-end. | 30/09/2026 | 30/09/2026 | [Docker Compose](https://docs.docker.com/compose/) |
| 5 | - Viết ADR-001: so sánh Playwright + virtual audio, meeting bot SDK/API và hướng thu audio riêng. <br> - Chọn hướng MVP, ghi rõ rủi ro về điều khoản sử dụng, độ ổn định và chi phí. <br> - Review ADR với mentor. | 01/10/2026 | 01/10/2026 | [Architecture Decision Records](https://adr.github.io/) |
| 6 | - Review schema với nhóm, sửa khóa ngoại và index sau góp ý. <br> - Viết `docs/data-model.md` mô tả quan hệ giữa các bảng và vòng đời dữ liệu. <br> - Commit schema, compose và ADR lên repo. | 02/10/2026 | 02/10/2026 | Repo nội bộ của nhóm |

### Kết quả đạt được tuần 3:

- Hiểu rõ giới hạn của Playwright khi thu audio và các hướng thay thế.
- Có schema v1 chạy được trên PostgreSQL với dữ liệu mẫu.
- Stack local `web + postgres` chạy ổn định và import được transcript.
- ADR-001 giúp nhóm thống nhất hướng bot cho MVP.
- Biết cách tổ chức migration và index để chuẩn bị cho dữ liệu lớn hơn.

### Sản phẩm bàn giao cho TINA:

- `db/migrations/001_init.sql`: schema v1 và index.
- `docker-compose.yml`, `Dockerfile`: môi trường local cho web API và PostgreSQL.
- `docs/adr/ADR-001-meeting-bot.md`: quyết định hướng bot và rủi ro.
- `bot/playwright_spike.py`: script thử nghiệm bot trên trang mock meeting.

### Học thêm trong tuần:

- Lab **Hosting a Static Website with Amazon S3** và **Creating a Database with Amazon RDS**.
- Lab **Optimizing Compute Costs with Amazon Lightsail** và **Automating Application Scaling with Amazon EC2 Auto Scaling**.
- Ôn WSL 2 + Ubuntu, lệnh Linux cơ bản và Docker image/container/volume.
