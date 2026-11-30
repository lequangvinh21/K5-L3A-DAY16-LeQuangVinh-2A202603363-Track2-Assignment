# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Lê Quang Vinh · 2A202603363 |
| Cloud và cách triển khai | AWS · CLI (CloudFormation) |
| Tên lab và Region | day16-2a202603363 · ap-southeast-2 |
| Release, provider và model | v1 · openai · gpt-4.1-mini |
| Image digest | sha256:41a8ff2fc02fdc40f0ab7d6b353ee3c8eed172839f36aa9482c3fff48b7dd55b |

## Deploy và kiểm chứng API

Đã tạo secret của lab trong AWS Secrets Manager trước khi deploy. ECS dùng ARN của secret để inject LLM_API_KEY khi task khởi động.

~~~~text
Deployed v1 (sha256:41a8ff2fc02fdc40f0ab7d6b353ee3c8eed172839f36aa9482c3fff48b7dd55b). Run aws/lab.sh endpoint to get the task URL.
~~~~

Trạng thái ghi nhận lúc 2026-11-30 10:26 UTC bằng CloudFormation, ECS và ECR:

| Thành phần | Kết quả |
| --- | --- |
| Stack | UPDATE_COMPLETE |
| ECS service chatbot | ACTIVE · desired 1 · running 1 · pending 0 · rollout COMPLETED |
| ECS task | FARGATE · RUNNING · HEALTHY |
| Digest container đang chạy | sha256:41a8ff2fc02fdc40f0ab7d6b353ee3c8eed172839f36aa9482c3fff48b7dd55b |
| ECR tag v1 | sha256:41a8ff2fc02fdc40f0ab7d6b353ee3c8eed172839f36aa9482c3fff48b7dd55b |

Lệnh `./aws/lab.sh verify` gọi lần lượt `GET /healthz`, `GET /version` và `POST /chat`. Health trả `ok`. Smoke test xác nhận release, provider và model trong phản hồi chat khớp với `/version`. Câu trả lời của chatbot trên ECS được lưu nguyên văn trong đầu ra JSON dưới đây.

~~~~text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "5aa1e845471e443094122dd9c416e7bf", "reply": "Triển khai chatbot trên cloud trong Day 16 gồm các bước chính: \n1. Dùng ECR để lưu trữ image của chatbot.\n2. Dùng ECS để lên lịch cho service chatbot.\n3. Dùng Fargate để cung cấp tài nguyên máy tính.\n4. Dùng CloudWatch để nhận log từ chatbot."}
~~~~

## Đối chiếu log

Lệnh `./aws/lab.sh logs` đọc CloudWatch Logs từ nhóm `/ecs/day16-2a202603363` ở `ap-southeast-2`.

~~~~text
2026-11-30T10:30:44.358000+00:00 ecs/chatbot/394df20052124ea1bf113f9717b09785 INFO:     chat_ok request_id=5aa1e845471e443094122dd9c416e7bf version=v1 latency_ms=3801 tool_calls=1
~~~~

`request_id` và release `v1` khớp với phản hồi CP2. Ứng dụng đo được 3.801 ms (3,801 giây) trong lần xử lý chat này; log ghi nhận một lượt gọi tool.

## Danh tính, đường request và secret

- **Triển khai.** Trên laptop, AWS CLI dùng profile `day16` với credential tạm thời của `AccountFullAccessRole`. Script điều khiển CloudFormation và đẩy image lên ECR. ECS service giữ một task Fargate chạy image theo digest đã ghi ở CP1.
- **Đường request.** Script tìm public IPv4 của network interface gắn với task healthy. Laptop gửi HTTP đến cổng 8080 qua Internet Gateway của VPC; security group chỉ cho phép IPv4 của học viên (/32) vào cổng này. FastAPI nhận `/chat`, tạo `request_id` và gọi agent LangChain. Agent gọi OpenAI qua HTTPS cổng 443 và dùng tool `lookup_lab_topic` để tra ghi chú Day 16. API trả lời kèm cùng ID; driver `awslogs` chuyển log ứng dụng sang CloudWatch.
- **Quyền runtime và key.** Khi task khởi động, ECS dùng task execution role do CloudFormation tạo để kéo image từ ECR, ghi CloudWatch Logs và gọi `secretsmanager:GetSecretValue` trên đúng ARN secret của học viên. Task definition tham chiếu ARN bằng `Secrets.ValueFrom`; ECS cấp giá trị cho container qua biến `LLM_API_KEY`. Ứng dụng dùng key để gọi OpenAI và không cần một ECS task role riêng.

## Dọn tài nguyên

Trước khi dọn, tôi đã đối chiếu digest của image đang chạy với ECR và đối chiếu `request_id` cùng release giữa `DAY16_SMOKE` và CloudWatch. Tôi dùng checkout gốc, profile `day16` và Region `ap-southeast-2` để thu hồi lab.

**Đầu ra từ script AWS CLI** (exit code 0):

```text
$ ./aws/lab.sh destroy
cleanup_ok lab=day16-2a202603363
```

**Đầu ra từ Secrets Manager.** Tôi dùng ARN đã đối chiếu với tham số `KeyArn` của stack. Dưới đây là lệnh ở dạng dùng biến; phần kết quả chỉ giữ tên và thời điểm:

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN" --query '{Name:Name,DeletionDate:DeletionDate}'
```

```json
{"Name": "day16/day16-2a202603363/llm-api-key/openai", "DeletionDate": "2026-12-30T17:37:14.211000+07:00"}
```

Truy vấn `describe-secret` sau đó trả `DeletedDate=2026-11-30T17:37:14.215000+07:00`, thời điểm secret được đánh dấu chờ xóa. Ngày 30/12/2026 là mốc xóa theo lịch; secret vẫn đang trong thời gian khôi phục.

| Kiểm tra sau cleanup tại ap-southeast-2 | Trạng thái quan sát được |
| --- | --- |
| CloudFormation | Stack và cả 16 tài nguyên trong lịch sử stack đều có trạng thái `DELETE_COMPLETE`. |
| ECS Fargate | Cluster đã thu hồi; không còn task của lab đang chạy. |
| ECR và CloudWatch Logs | Repository của lab và log group `/ecs/day16-2a202603363` đã được thu hồi. |
| Mạng | VPC của stack đã được xóa. Không còn network interface trong VPC gắn với public IPv4 của task. |
| IAM và SSM | Execution role đã được xóa. Prefix SSM của lượt chạy còn 0 parameter. |

## Phần tự chọn hoặc lỗi còn gặp

Lần verify đầu trả `API verification failed (URLError)`. Task vẫn chạy ổn định. IPv4 công cộng của laptop đã thay đổi so với tham số `StudentCidr`. Sau khi đối chiếu receipt với tag chủ sở hữu, tôi cập nhật tham số này trên stack hiện tại thành IPv4 mới với prefix /32, giữ nguyên template và các tham số khác. Stack cập nhật thành công; lần verify tiếp theo và đối chiếu CloudWatch đạt.
