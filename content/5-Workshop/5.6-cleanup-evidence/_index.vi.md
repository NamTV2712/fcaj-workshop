---
aliases: ["/vi/5-workshop/5.6-cleanup/"]
title: "Dọn dẹp tài nguyên và bằng chứng"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Xác nhận tài nguyên thuộc bài thực hành

Các thao tác xóa dưới đây xóa môi trường và dữ liệu thử của bạn. Chỉ thực hiện khi bạn đã lưu những gì cần giữ và đã xác định đúng tài khoản, Region, tên stack. Không xóa tài nguyên của môi trường khác. Trước khi xóa, kết thúc meeting và chờ bot task ngừng; terminate EC2 builder đã tạo ở bài.

## 2. Xóa theo thứ tự phụ thuộc

Trong CloudShell, xóa từng stack và đợi hoàn tất trước stack tiếp theo. Bỏ `tina-ws-viegem` nếu bạn không tạo:

```bash
for s in tina-ws-terminal tina-ws-core tina-ws-viegem tina-ws-runtime tina-ws-bot tina-ws-edge tina-ws-data tina-ws-egress; do
  aws cloudformation delete-stack --region "$AWS_REGION" --stack-name "$s"
  aws cloudformation wait stack-delete-complete --region "$AWS_REGION" --stack-name "$s"
done
```

Nếu có lỗi, dừng lại đọc **CloudFormation → Events** và xử lý dependency; không tiếp tục xóa mù. CloudFront có thể mất thời gian để xóa. Không xóa foundation ngay nếu các repository do foundation quản lý còn image: ECR có thể từ chối xóa repository không rỗng.

## 3. Kiểm tra ECR, bucket, snapshot và role

1. **ECR:** với ba repository `tina-staging/bot`, `tina-staging/runtime`, `tina-staging/meeting-api`, chọn toàn bộ image của bài và **Delete**. Sau đó xóa stack foundation:

   ```bash
   aws cloudformation delete-stack --region "$AWS_REGION" --stack-name tina-staging
   aws cloudformation wait stack-delete-complete --region "$AWS_REGION" --stack-name tina-staging
   ```

2. Bốn ECR repository còn lại đã tạo thủ công bằng CLI nên không tự bị xóa; dùng Console chọn từng repository `tina-staging/terminal`, `gateway`, `admin-api`, `viegem` và xóa khi chắc chắn không cần image.
3. **S3:** foundation có `DeletionPolicy: Retain`; bucket recordings và object vẫn tồn tại. Trong S3, xác định đúng bucket từ output đã lưu, tải dữ liệu cần giữ, rồi **Empty → Delete** nếu bạn muốn xóa toàn bộ dữ liệu thử. Không xóa bucket chỉ vì tên giống.
4. **RDS → Snapshots:** stack data giữ lại snapshot khi xóa database. Giữ snapshot nếu cần khôi phục, hoặc xóa snapshot thử sau khi kiểm tra. Snapshot và bucket còn tồn tại có thể tiếp tục tính phí.
5. **WAF:** xóa Web ACL `tina-workshop-acl` sau khi edge đã xóa. **Secrets Manager:** secret Google tạo thủ công vẫn còn; xóa theo quy trình của bạn nếu không dùng. Tùy chọn xóa log group còn lại khi chắc chắn không cần bằng chứng.
6. Sau khi builder đã terminate, gỡ role khỏi instance profile và xóa đúng IAM resources được tạo trong bài. Ví dụ:

   ```bash
   aws iam remove-role-from-instance-profile --instance-profile-name tina-workshop-builder-profile --role-name tina-workshop-builder-role
   aws iam delete-instance-profile --instance-profile-name tina-workshop-builder-profile
   aws iam delete-role-policy --role-name tina-workshop-builder-role --policy-name TinaEcrPush
   aws iam detach-role-policy --role-name tina-workshop-builder-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
   aws iam delete-role --role-name tina-workshop-builder-role
   ```

7. Kiểm tra lại **EC2/EBS, NAT/EIP, ECS, RDS, ElastiCache, CloudFront, WAF, S3, ECR và Billing** để xác nhận không còn tài nguyên thử ngoài ý muốn.

{{< workshop-screenshot file="22-cleanup-lab.png" description="Trạng thái xóa tài nguyên của môi trường thực hành sau khi đã kiểm tra; che account ID." >}}

## 4. Xử lý sự cố & Bài học kinh nghiệm (Troubleshooting & Reflection)

Trong quá trình triển khai và kiểm thử thực tế trên nhiều tài khoản AWS độc lập, nhóm đã gặp và xử lý các sự cố điển hình sau:

| Sự cố thực tế đã gặp | Nguyên nhân | Cách khắc phục & Bài học rút ra |
| --- | --- | --- |
| **EC2 builder hết RAM (OOM) / SSM chuyển `Offline` khi build `tina-bot`** | Image Playwright/Chromium và model AI tiêu tốn nhiều RAM khi build trên máy `t4g.small`/`t4g.medium`. | Bổ sung 8 GiB swap cho EC2 builder; đồng thời dựng sẵn bộ **15 image `linux/arm64` trên GHCR (`workshop-arm64`)** để người học `crane copy` thẳng trên CloudShell trong 2–3 phút. |
| **CloudShell mất biến môi trường sau khi tự ngắt kết nối** | Phiên CloudShell hết timeout làm mất `$AWS_REGION`, `$TINA_ACCOUNT`, hàm `stackout()`. | Lưu tập trung toàn bộ biến và hàm helper vào `env.sh` và tự động nạp trong `~/.bashrc` ngay từ Mục 5.2. |
| **RDS báo `ServiceLimitExceeded` khi dựng thêm stack** | Tài khoản AWS Free Plan giới hạn số lượng RDS instance song song. | Kiểm tra trước hạn mức RDS / xóa stack cũ không dùng trước khi triển khai `tina-workshop-full`. |
| **ECS `CannotPullContainerError` hoặc lỗi `exec format error`** | Image đẩy lên ECR bị build cho `amd64` thay vì `linux/arm64`, hoặc thiếu quyền ECR trên Execution Role. | Ép `--platform linux/arm64` khi `crane copy`/build và đối chiếu digest SHA-256 trước khi truyền vào CloudFormation. |
| **Chrome Extension gặp lỗi CORS / 404 khi gọi API qua CloudFront** | CloudFront chưa chuyển tiếp origin của `chrome-extension://...` và chưa mở danh sách origin hợp lệ ở Gateway. | Bổ sung CloudFront Function rewrite route cho Extension và cấu hình `TINA_GATEWAY_EXTENSION_ORIGINS` trên ECS. |

**Bài học & định hướng mở rộng:** Tách hạ tầng bằng CloudFormation giúp tái lập nhanh và dọn dẹp sạch; kết hợp script tắt/bật ngoài giờ (`staging-power.sh`) giúp giảm 70–85% chi phí compute. Ở giai đoạn tiếp theo, hệ thống có thể nâng cấp Multi-AZ cho RDS/ElastiCache, tích hợp Auto-Scaling ECS và mở rộng thêm adapter cho Zoom/Microsoft Teams.

## 5. Bằng chứng để đánh giá

Ghi ngày, commit `ccfc3a5f5a824b49a77edeb4c6b2e1868cb812ef`, trạng thái từng bước, lỗi và cách khắc phục. Ảnh phải là ảnh thật, đặt tại từng bước của trang; không đưa secret, transcript thật hoặc thông tin cá nhân vào tài liệu công khai.
