# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Hoàng Quốc Anh · `2A202603707` |
| Ngày thực hiện | 01/12/2026 (UTC+7) |
| Cloud và cách triển khai | AWS cá nhân · Terraform với `./aws/lab.sh deploy-tf v1` |
| Tên lab và Region | `day16-03707-tf` · `ap-southeast-1` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:3a29d2c112ca3c7980625e5a1ba32fa45b2631322889a71488d94dc87981c71b` |

## Deploy và kiểm chứng API

### Triển khai trên AWS

Em chạy `./aws/lab.sh create-secret` để tạo secret `day16/day16-03707-tf/llm-api-key/openai` trong AWS Secrets Manager. Sau khi lưu ARN của secret vào `AWS_LLM_SECRET_ARN`, em chạy `./aws/lab.sh deploy-tf v1`. Script tạo hạ tầng, build và push image lên Amazon ECR. ECS dùng image theo digest trong task definition của service `chatbot`.

Đầu ra của `./aws/lab.sh deploy-tf v1`:

```text
Deployed v1 (sha256:3a29d2c112ca3c7980625e5a1ba32fa45b2631322889a71488d94dc87981c71b). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `aws ecs describe-services` cho service `chatbot` trong cluster `day16-03707-tf` ở Region `ap-southeast-1`:

```text
------------------------------------------------
|               DescribeServices               |
+---------+--------------+----------+----------+
| Desired | LaunchType   | Running  | Status   |
+---------+--------------+----------+----------+
|  1      |  FARGATE     |  1       |  ACTIVE  |
+---------+--------------+----------+----------+
```

Service ở trạng thái `ACTIVE` và đã chạy đủ một task với `LaunchType` là `FARGATE`.

### Kiểm chứng API trên AWS

Em chạy `./aws/lab.sh verify`. Smoke test gọi `GET /healthz`, `GET /version` và `POST /chat` trên task đang chạy. Kết quả `status: ok` xác nhận health check đã đạt. Release, provider và model từ `/chat` khớp `/version`. `/chat` trả câu trả lời có nội dung và `request_id` để đối chiếu log.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "fcd7af0ffc214feb8e60b2ff50a0ce52", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính như sau:\n- Trên AWS: Đưa image vào ECR, dùng ECS để lập lịch dịch vụ, dùng Fargate để cung cấp máy tính, và gửi log về CloudWatch.\n- Trên GCP: Đưa image vào Artifact Registry, dùng Cloud Run để chạy container, và gửi log về Cloud Logging."}
```

## Đối chiếu log

Em lấy log bằng `./aws/lab.sh logs` từ CloudWatch Logs, log group `/ecs/day16-03707-tf`. Dòng dưới có cùng `request_id` và release `v1` với kết quả `DAY16_SMOKE`.

```text
2026-12-01T09:39:35.313000+00:00 ecs/chatbot/a2a9bc7df62b49c8a3bcaaca35e4c28b INFO:     chat_ok request_id=fcd7af0ffc214feb8e60b2ff50a0ce52 version=v1 latency_ms=6213 tool_calls=2
```

Ứng dụng ghi **`tool_calls=2`** cho request này. `latency_ms=6213` là thời gian xử lý ghi tại ứng dụng, tương đương khoảng 6,2 giây.

## Danh tính, đường request và secret

**Danh tính triển khai.** AWS CLI và Terraform xác thực bằng danh tính IAM của em trong tài khoản AWS cá nhân, thông qua profile AWS đã cấu hình trong terminal. Danh tính này có quyền tạo hạ tầng của lab, đăng nhập ECR để push image, tạo secret và sau đó thu hồi tài nguyên.

**Danh tính runtime.** Khi khởi động task, ECS sử dụng task execution role `day16-03707-tf-execution`. Role này có quyền kéo image từ ECR, ghi vào log group của lab và gọi `secretsmanager:GetSecretValue` trên ARN của secret đã cấu hình. Task definition tham chiếu ARN đó trong trường `secrets`. Fargate lấy giá trị khi khởi động và đưa vào biến môi trường `LLM_API_KEY` của container. Ứng dụng dùng key này để gọi API OpenAI.

**Đường request.** `verify` tìm task khỏe của service `chatbot`, lấy public IPv4 của task và gửi request HTTP đến cổng TCP `8080`. Security group chỉ cho phép truy cập cổng này từ IPv4 của máy gọi theo CIDR `/32`. FastAPI trong container nhận request. Khi xử lý `/chat`, ứng dụng gọi OpenAI qua HTTPS cổng `443` rồi trả câu trả lời cùng `request_id`. Log ứng dụng đi qua log driver `awslogs` tới CloudWatch.

## Dọn tài nguyên

Sau khi lưu kết quả deploy, verify và CloudWatch, em chạy `./aws/lab.sh destroy-tf` với `LAB_NAME=day16-03707-tf` ở Region `ap-southeast-1`. Terraform xác nhận đã thu hồi 18 tài nguyên của lượt chạy.

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-03707-tf
```

Secret được tạo riêng trước khi deploy, nên em lên lịch xóa bằng AWS CLI sau khi Terraform dọn hạ tầng.

```bash
aws secretsmanager delete-secret \
  --region "$AWS_REGION" \
  --secret-id "$AWS_LLM_SECRET_ARN" \
  --query '{Name:Name,DeletionDate:DeletionDate}' \
  --output json
```

Đầu ra của AWS xác nhận lịch xóa đúng secret của lượt `day16-03707-tf`:

```json
{
    "Name": "day16/day16-03707-tf/llm-api-key/openai",
    "DeletionDate": "2026-12-31T16:53:03.673000+07:00"
}
```
