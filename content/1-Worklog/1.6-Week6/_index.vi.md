---
title: "Worklog Tuần 6"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Mục tiêu tuần 6:

- Xây **Ask TINA** với RAG trên dữ liệu transcript.
- Trả lời kèm citation theo timestamp để người dùng kiểm chứng.
- Đánh giá retrieval và hành vi khi không đủ bằng chứng.
- Đề xuất hướng knowledge graph cho giai đoạn sau.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chunk transcript theo speaker turn, giữ metadata `speaker`, `start_ms`, `end_ms`. <br> - Chọn embedding model local (sentence-transformers) để kiểm soát chi phí và quyền riêng tư. <br> - Ghi chú cách xử lý chunk quá dài và câu bị cắt giữa lượt nói. | 19/10/2026 | 19/10/2026 | [Docs](https://www.sbert.net/) |
| 3 | - Xây index vector bằng FAISS/Chroma cho từng cuộc họp. <br> - Viết endpoint `/ask` nhận `meeting_id` và câu hỏi, trả answer kèm danh sách citation. <br> - Test với 5 câu hỏi mẫu và kiểm tra citation có trỏ đúng segment không. | 20/10/2026 | 20/10/2026 | [Docs](https://faiss.ai/) |
| 4 | - Tạo 20 câu hỏi eval từ 5 transcript, chia thành câu hỏi trực tiếp, suy luận và ngoài phạm vi. <br> - Đo recall@3 của retrieval và đánh giá độ đúng của câu trả lời thủ công. <br> - Ghi lại các trường hợp retrieval lấy sai ngữ cảnh. | 21/10/2026 | 21/10/2026 | Bộ dữ liệu eval nội bộ |
| 5 | - Thêm ngưỡng similarity và phản hồi "không đủ dữ liệu" khi bằng chứng yếu. <br> - Test câu hỏi ngoài phạm vi và câu hỏi mơ hồ. <br> - Ghi lại kết quả và đề xuất cải thiện chunking/embedding. | 22/10/2026 | 22/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |
| 6 | - Viết `docs/ask-tina.md` mô tả kiến trúc RAG, định dạng citation và kết quả eval. <br> - Commit endpoint, index và bộ eval. <br> - Đề xuất hướng knowledge graph cho tuần 9. | 23/10/2026 | 23/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 6:

- Có prototype Ask TINA trả lời câu hỏi dựa trên transcript của từng cuộc họp.
- Câu trả lời có citation timestamp, giúp người dùng kiểm chứng nguồn.
- Biết chất lượng retrieval qua recall@3 và các trường hợp lấy sai ngữ cảnh.
- Có hành vi an toàn khi không đủ bằng chứng thay vì bịa câu trả lời.
- Có tài liệu và bộ eval làm nền cho knowledge graph ở tuần 9.

### Sản phẩm bàn giao cho TINA:

- `api/ask.py`: endpoint `/ask` với citation.
- `rag/index.py`: chunking, embedding và vector index.
- `eval/ask_cases.json`: 20 câu hỏi eval và đáp án tham chiếu.
- `docs/ask-tina.md`: kiến trúc, định dạng citation và báo cáo retrieval.

### Học thêm trong tuần:

- Ôn Amazon FSx, Data Lake trên S3 và DynamoDB; so sánh với RDS cho dữ liệu cuộc họp.
- Ôn Savings Plans/Reserved Instances, right-sizing và theo dõi chi phí bằng Budgets/Cost Explorer.
- Lab AWS Glue, Amazon Athena, migration monolith, microservices và data refactoring.
