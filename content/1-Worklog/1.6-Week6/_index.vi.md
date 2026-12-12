---
title: "Worklog Tuần 6"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Mục tiêu tuần 6:

Sau khi có summary, mình muốn người dùng hỏi lại nội dung cuộc họp thay vì chỉ đọc một bản tóm tắt. Tuần này mình xây **Ask TINA** bằng RAG trên transcript, trả lời kèm citation theo timestamp để kiểm chứng được. Mình cũng cần đo chất lượng retrieval và xử lý trường hợp không đủ dữ liệu, tránh để model bịa câu trả lời.

### Những việc mình đã làm trong tuần:

| Ngày | Việc đã làm | Bắt đầu | Xong | Ghi chú |
| --- | --- | --- | --- | --- |
| 2 | - Chunk transcript theo speaker turn, giữ metadata `speaker`, `start_ms`, `end_ms`. <br> - Chọn embedding model local (sentence-transformers) để kiểm soát chi phí và quyền riêng tư. <br> - Ghi chú cách xử lý chunk quá dài và câu bị cắt giữa lượt nói. | 19/10/2026 | 19/10/2026 | [Docs](https://www.sbert.net/) |
| 3 | - Xây index vector bằng FAISS/Chroma cho từng cuộc họp. <br> - Viết endpoint `/ask` nhận `meeting_id` và câu hỏi, trả answer kèm danh sách citation. <br> - Test với 5 câu hỏi mẫu và kiểm tra citation có trỏ đúng segment không. | 20/10/2026 | 20/10/2026 | [Docs](https://faiss.ai/) |
| 4 | - Tạo 20 câu hỏi eval từ 5 transcript, chia thành câu hỏi trực tiếp, suy luận và ngoài phạm vi. <br> - Đo recall@3 của retrieval và đánh giá thủ công độ đúng của câu trả lời. <br> - Ghi lại các trường hợp lấy sai ngữ cảnh. | 21/10/2026 | 21/10/2026 | Bộ dữ liệu eval nội bộ |
| 5 | - Thêm ngưỡng similarity và phản hồi "không đủ dữ liệu" khi bằng chứng yếu. <br> - Test câu hỏi ngoài phạm vi và câu hỏi mơ hồ. <br> - Ghi lại kết quả và đề xuất cải thiện chunking/embedding. | 22/10/2026 | 22/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |
| 6 | - Viết `docs/ask-tina.md` mô tả kiến trúc RAG, định dạng citation và kết quả eval. <br> - Commit endpoint, index và bộ eval. <br> - Phác hướng knowledge graph cho tuần 9. | 23/10/2026 | 23/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Kết quả đạt được tuần 6:

Ask TINA đã trả lời được câu hỏi dựa trên transcript của từng cuộc họp, kèm citation timestamp để người dùng mở lại đúng đoạn. Chất lượng retrieval khá hơn mình nghĩ ở câu hỏi trực tiếp, nhưng yếu hơn rõ rệt khi câu hỏi cần suy luận qua nhiều lượt nói. recall@3 giúp mình thấy những chỗ chunking làm mất ngữ cảnh.

Phần mình tâm đắc là hành vi "không đủ dữ liệu": khi similarity thấp, hệ thống trả lời thẳng là chưa tìm thấy bằng chứng thay vì đoán. Tài liệu và bộ eval cũng là nền để tuần 9 làm knowledge graph, dù hiện tại vẫn còn vài câu hỏi mơ hồ chưa xử lý tốt.

### Sản phẩm bàn giao cho TINA:

- `api/ask.py`: endpoint `/ask` với citation.
- `rag/index.py`: chunking, embedding và vector index.
- `eval/ask_cases.json`: 20 câu hỏi eval và đáp án tham chiếu.
- `docs/ask-tina.md`: kiến trúc, định dạng citation và báo cáo retrieval.

### Học thêm trong tuần:

Mình ôn Amazon FSx, Data Lake trên S3 và DynamoDB, so sánh với RDS cho dữ liệu cuộc họp. Mình cũng xem lại Savings Plans/Reserved Instances, right-sizing và cách theo dõi chi phí bằng Budgets/Cost Explorer. Ngoài ra mình làm các lab AWS Glue, Amazon Athena, migration monolith, microservices và data refactoring để hiểu thêm hướng xử lý dữ liệu lớn.
