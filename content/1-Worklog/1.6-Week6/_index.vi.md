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
| 2 | Mình chunk transcript theo speaker turn, giữ metadata `speaker`, `start_ms`, `end_ms`. Mình chọn embedding model local (sentence-transformers) để kiểm soát chi phí và quyền riêng tư, đồng thời ghi chú cách xử lý chunk quá dài và câu bị cắt giữa lượt nói. | 19/10/2026 | 19/10/2026 | [Sentence Transformers](https://www.sbert.net/) |
| 3 | Mình xây index vector bằng FAISS/Chroma cho từng cuộc họp và viết endpoint `/ask` nhận `meeting_id` cùng câu hỏi, trả answer kèm danh sách citation. Mình test với 5 câu hỏi mẫu và kiểm tra citation có trỏ đúng segment không. | 20/10/2026 | 20/10/2026 | [FAISS](https://faiss.ai/) |
| 4 | Mình tạo 20 câu hỏi eval từ 5 transcript, chia thành câu hỏi trực tiếp, suy luận và ngoài phạm vi. Mình đo recall@3 của retrieval và đánh giá thủ công độ đúng của câu trả lời, ghi lại các trường hợp lấy sai ngữ cảnh. | 21/10/2026 | 21/10/2026 | Bộ dữ liệu eval nội bộ |
| 5 | Mình thêm ngưỡng similarity và phản hồi "không đủ dữ liệu" khi bằng chứng yếu. Mình test câu hỏi ngoài phạm vi và câu hỏi mơ hồ, ghi lại kết quả rồi đề xuất cải thiện chunking/embedding. | 22/10/2026 | 22/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |
| 6 | Mình viết `docs/ask-tina.md` mô tả kiến trúc RAG, định dạng citation và kết quả eval. Sau khi commit endpoint, index và bộ eval, mình phác hướng knowledge graph cho tuần 9. | 23/10/2026 | 23/10/2026 | [Repo TINA](https://github.com/poor-frog/TINA) |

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
