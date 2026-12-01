# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trương Đức Phát - 2A202603757|
| Cloud và cách triển khai | AWS · CLI (CloudFormation, ECS Fargate) — `./aws/lab.sh deploy v1` |
| Tên lab và Region | `day16-2a202603757-cli` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:905ac83de723b096678c065f4d29141034af1a2f8547f07b73356be5f12c71df` |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

```text
Deployed v1 (sha256:905ac83de723b096678c065f4d29141034af1a2f8547f07b73356be5f12c71df)
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "a972bcfcacb241f5ae21ee070af98781", "reply": "Theo ghi chú Day 16 về triển khai chatbot trên AWS, các bước chính gồm: \n- Sử dụng ECR để lưu trữ image của chatbot,\n- Dùng ECS để lên lịch dịch vụ chạy chatbot,\n- Fargate cung cấp tài nguyên tính toán để chạy dịch vụ,\n- CloudWatch nhận và quản lý logs từ chatbot."}
```

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

```text
2026-12-01T06:08:25.192000+00:00 ecs/chatbot/62a64f44683e43a289830b92c07df5d2 INFO:     chat_ok request_id=a972bcfcacb241f5ae21ee070af98781 version=v1 latency_ms=4280 tool_calls=1
```

Nguồn: CloudWatch Logs, log group `/ecs/day16-2a202603757-cli` (lệnh `./aws/lab.sh logs`).

- `request_id`: `a972bcfcacb241f5ae21ee070af98781` (khớp với `DAY16_SMOKE`)
- Release: `v1` 
- `tool_calls`: `1`
- `latency_ms`: `4280`

## Danh tính, đường request và secret


**Danh tính deploy.** Em chạy `./aws/lab.sh` trên máy cá nhân bằng AWS CLI profile `day16`, đăng nhập qua `aws login`. `aws sts get-caller-identity` trả về `arn:aws:sts::<ACCOUNT>:assumed-role/AccountFullAccessRole/...`. Danh tính này tạo và cập nhật stack CloudFormation (VPC, security group, ECR, ECS, IAM role, log group), push image lên ECR và tạo secret trong Secrets Manager. Account chỉ cho dùng dịch vụ trong home region `ap-southeast-2`, nên toàn bộ lab chạy ở region này.

**Danh tính runtime.** Container không dùng quyền của em. ECS dùng **task execution role** do stack tạo (`TaskExecutionRole` trong `aws/infra.yaml`). Chỉ service `ecs-tasks.amazonaws.com` của chính account được assume role này, và role chỉ có các quyền sau:
- `ecr:GetAuthorizationToken` và kéo image từ đúng repository của lab.
- `logs:CreateLogStream` và `logs:PutLogEvents` vào đúng log group `/ecs/day16-2a202603757-cli`.
- `secretsmanager:GetSecretValue` trên **đúng ARN** secret của lab.

Task definition không có task role, nên code chatbot trong container không có quyền gọi API AWS. Container chỉ gọi provider LLM qua HTTPS.

**Đường request.** Máy local → Internet → public IPv4 của task Fargate, cổng 8080. Task chạy trong public subnet (`AssignPublicIp: ENABLED`), route table có đường ra Internet Gateway. Security group chỉ cho TCP 8080 từ IPv4 `/32` của em (`STUDENT_CIDR`), và chỉ cho đi ra TCP 443 để kéo image và gọi OpenAI API. `verify` gọi lần lượt `/healthz`, `/version` và `/chat`. Container ghi log ra stdout, driver `awslogs` gửi log sang CloudWatch Logs, và em đọc lại bằng `./aws/lab.sh logs`.

**Secret và cách runtime nhận key.** Key OpenAI nằm trong `.env` trên máy em, không được đưa vào image hay git. Em tạo secret riêng bằng `./aws/lab.sh create-secret`, tên `day16/day16-2a202603757-cli/llm-api-key/openai`. Script đọc key từ `.env` qua file tạm rồi gửi lên Secrets Manager mà không in key ra terminal. ARN của secret được truyền vào stack (`KeyArn`). Task definition khai báo `Secrets: LLM_API_KEY ← KeyArn`. Khi task khởi động, ECS dùng execution role để đọc secret và đưa key vào container dưới dạng biến môi trường `LLM_API_KEY`. Khi đổi key, em cập nhật giá trị secret bằng `put-secret-value` rồi chạy `update-service --force-new-deployment` để task mới đọc phiên bản mới.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất. Với AWS, thêm kết quả xóa secret bạn đã tạo.

Tên lab `day16-2a202603757-cli`, region `ap-southeast-2`. Dọn từ cùng checkout, cùng profile `day16`, và giữ nguyên `aws/.states/`.

**1. Xóa stack:**

```bash
./aws/lab.sh destroy
```

```text
cleanup_ok lab=day16-2a202603757-cli
```

**2. Xóa secret tự tạo.** `destroy` không xóa secret, nên tôi lên lịch xóa riêng:

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "day16/$LAB_NAME/llm-api-key/openai"
```

```text
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<ACCOUNT>:secret:day16/day16-2a202603757-cli/llm-api-key/openai-FO3FRi",
    "Name": "day16/day16-2a202603757-cli/llm-api-key/openai",
    "DeletionDate": "2026-12-31T13:17:51.744000+07:00"
}
```

**3. Kiểm tra lại sau khi dọn:**
- Stack CloudFormation: `Stack with id day16-2a202603757-cli does not exist`.
- ECS cluster: `INACTIVE`.
- ECR repository: `RepositoryNotFoundException`.
- Log group `/ecs/day16-2a202603757-cli`: không còn (0 kết quả).
- Security group của lab, kể cả rule IP thêm tay: `InvalidGroup.NotFound`.
- VPC gắn tag stack: 0.

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.

Không làm phần L4 (`v1 → v2 → v1`). Các lỗi đã gặp và cách xử lý:

| # | Bước | Lỗi | Nguyên nhân | Cách xử lý và xác minh |
| --- | --- | --- | --- | --- |
| 1 | Đăng nhập, deploy lần đầu | `AccessDenied ... explicit deny in a service control policy` khi gọi CloudFormation, ECS, ECR, Secrets Manager | Account chỉ cho phép dịch vụ ở home region `ap-southeast-2`, trong khi tôi dùng `us-east-1` | `aws login` báo home region. Tôi chuyển `AWS_REGION=ap-southeast-2`, sau đó `create-secret` và `deploy` chạy được |
| 2 | `verify` | `API verification failed (URLError)`, `curl` tới cổng 8080 bị timeout | IP public của tôi thay đổi giữa các lần chạy, nên không còn khớp `STUDENT_CIDR` trong security group | Kiểm tra bằng `checkip.amazonaws.com`, rồi thêm IP `/32` hiện tại vào security group bằng `authorize-security-group-ingress`. `/healthz` trả 200 và `verify` thành công |
