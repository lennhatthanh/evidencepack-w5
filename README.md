# W5 Evidence Pack - Network Fortress

> Screenshot được lưu trong `docs/evidence/w5/`. Evidence pack này dùng stack Terraform tại `W5/terraform/free-tier-hardening` để chứng minh các yêu cầu W5: network quan sát được, security hardening, EFS + backup, API Gateway, và S3 event Lambda.

## 1. Cover

- Thành viên: Lê Nguyễn Nhật Thành
- AWS Region: `us-east-1`
- Tên ứng dụng / business domain: W5 demo hardening stack
- Terraform folder: `W5/terraform/free-tier-hardening`

Ghi chú:

> Stack evidence dựng một demo app tối giản: API Gateway -> Lambda -> EFS, và S3 event -> Lambda -> DynamoDB. Sau khi chụp evidence, xoá bằng `terraform destroy`.

## 2. MH1 - Multi-VPC Connectivity / Single-VPC Rationale

- Path đã chọn: Path C - Justified Single-VPC
- Lý do chọn path này: demo stack nhỏ, không có nhu cầu tách domain/network thành nhiều VPC; vẫn dùng subnet multi-AZ và Flow Logs để quan sát traffic.
- CIDR VPC: `10.50.0.0/16`
- Public subnets: `10.50.0.0/24`, `10.50.1.0/24`
- Private app subnets: `10.50.10.0/24`, `10.50.11.0/24`
- Khi nào cần thêm VPC thứ hai: khi tách prod/dev, tách data domain, hoặc cần network boundary riêng cho workload nhạy cảm.

![Route table public/private](evidence/w5/02-mh1-route-table.png)

Ghi chú:

> Route table private không có đường ra NAT Gateway. App tier nằm trong private subnet multi-AZ.

![VPC Flow Logs đã bật](evidence/w5/03-mh1-flow-logs-enabled.png)

Ghi chú:

> VPC Flow Logs được bật cho VPC và publish về CloudWatch Logs.

![Sample Flow Log ACCEPT hoặc REJECT](evidence/w5/04-mh1-flow-log-sample.png)

Ghi chú:

> Log sample cho thấy traffic thực tế được ghi nhận. Dòng log có action `ACCEPT` hoặc `REJECT`.

## 3. MH2 - Firewall / Hardened SG + NACL

- Path đã chọn: Path B - Hardened SG + NACL
- Lý do không dùng Network Firewall: stack demo không tạo NAT Gateway và không có EC2/Lambda egress internet qua NAT; do đó dùng SG + NACL hardening path.
- Thiết kế internet egress: private route table không có default route ra NAT Gateway.
- Security Group: không mở `0.0.0.0/0` cho port `22`/`3389`; app SG chỉ mở SSH theo `admin_cidr`, mặc định `127.0.0.1/32`.
- NACL deny rule: private subnet NACL deny TCP `22` từ `0.0.0.0/0`.

![App Security Group inbound rules](evidence/w5/05-mh2-app-sg-inbound.png)

Ghi chú:

> App Security Group không mở SSH/RDP public.

![EFS Security Group port 2049](evidence/w5/06-mh2-efs-sg.png)

Ghi chú:

> EFS chỉ allow NFS port `2049` từ App Security Group, không allow từ `0.0.0.0/0`.

![Private subnet NACL DENY rule](evidence/w5/07-mh2-nacl-deny.png)

Ghi chú:

> NACL có deny rule rõ ràng để chứng minh hardening ở network boundary.

## 4. MH3 - File Storage Layer + Backup Plan

- File storage service: EFS
- File system ID: lấy từ `terraform output efs_file_system_id`
- Mount target subnets: private app subnets trong 2 AZ
- App Security Group: lấy từ `terraform output app_security_group_id`
- Mount target Security Group: `${project_name}-efs-sg`
- Nội dung thật lưu trên shared file system: Lambda sau API Gateway ghi/đọc file `/mnt/xbrain-w5/w5-evidence.txt` qua EFS access point.

![EFS file system](evidence/w5/09-mh3-file-system.png)

Ghi chú:

> File system đã bật encryption at rest và nằm đúng VPC của app.

![Mount targets trong private subnets](evidence/w5/10-mh3-mount-targets.png)

Ghi chú:

> Mount target nằm trong private app subnets.

![Ghi file lên mount path](evidence/w5/11-mh3-write-file.png)

Ghi chú:

> Response `200` có field `efs_file` là `/mnt/xbrain-w5/w5-evidence.txt`, chứng minh Lambda ghi vào EFS.

![Đọc lại file từ mount path](evidence/w5/12-mh3-read-file.png)

Ghi chú:

> Response có field `efs_last_lines`, chứng minh Lambda đọc lại được nội dung từ EFS.

![AWS Backup vault](evidence/w5/13-mh3-backup-vault.png)

Ghi chú:

> Backup vault dùng cho các tài nguyên stateful của app.

![Backup plan daily retention 7 ngày](evidence/w5/14-mh3-backup-plan.png)

Ghi chú:

> Backup plan có schedule daily và retention 7 ngày.

![Backup selection gồm EFS, DynamoDB, EBS](evidence/w5/15-mh3-backup-selection.png)

Ghi chú:

> Backup selection bao trùm EFS, DynamoDB demo table và EBS demo volume.

![Recovery point Completed](evidence/w5/16-mh3-recovery-point.png)

Ghi chú:

> Ít nhất một recovery point đã ở trạng thái `Completed`.

![Restore job Completed](evidence/w5/17-mh3-restore-job.png)

Ghi chú:

> Restore job đã hoàn tất, chứng minh backup đã được test khôi phục.

![Resource đã restore](evidence/w5/18-mh3-restored-data.png)

Ghi chú:

> Resource restored hiển thị trong AWS Console và khớp với restore job.

## 5. MH4 - API Gateway + Auth + Throttling

- API type: REST API
- API URL: lấy từ `terraform output -raw api_url`
- Lambda function phía sau API: `${project_name}-api-handler`
- Auth method: API Key
- Throttling: rate limit `2 req/s`, burst `5`, quota `1000/day`
- Entry point: API Gateway route `/query`

![API Gateway resource hoặc route](evidence/w5/19-mh4-api-route.png)

Ghi chú:

> Route `/query` trỏ tới Lambda API handler.

![Lambda proxy integration](evidence/w5/20-mh4-lambda-proxy.png)

Ghi chú:

> Integration dùng Lambda proxy; Lambda trả về object có `statusCode`, `headers`, và `body`.

![Usage plan throttling](evidence/w5/21-mh4-usage-plan.png)

Ghi chú:

> Usage plan có rate limit, burst limit và quota.

![API key hoặc authorizer config](evidence/w5/22-mh4-auth-config.png)

Ghi chú:

> API key được gắn với usage plan. Request thiếu `x-api-key` trả `403`.

![Request có auth trả 200](evidence/w5/23-mh4-curl-200.png)

Ghi chú:

> Request có API key hợp lệ trả `200`.

![Request không auth trả 403](evidence/w5/24-mh4-curl-403.png)

Ghi chú:

> Request thiếu API key trả `403`.

![API Gateway invoke URL](evidence/w5/25-mh4-app-code-api-url.png)

Ghi chú:

> Với demo stack, API Gateway là entrypoint duy nhất để gọi Lambda API handler.

## 6. MH5 - Serverless Scaling Pattern

- Pattern đã chọn: S3 Event Lambda + DynamoDB
- Lambda function: `${project_name}-s3-event-processor`
- Lý do chọn pattern: mô phỏng pipeline near-real-time; khi file mới xuất hiện trong S3 prefix `incoming/`, Lambda xử lý và ghi metadata vào DynamoDB.
- Cấu hình: S3 bucket notification prefix `incoming/` trigger Lambda, Lambda `PutItem` vào DynamoDB table `${project_name}-events`.

![Cấu hình scaling pattern trên Lambda](evidence/w5/26-mh5-lambda-scaling-config.png)

Ghi chú:

> S3 bucket notification gọi Lambda `${project_name}-s3-event-processor`.

![CloudWatch log của event processor](evidence/w5/27-mh5-cloudwatch-evidence.png)

Ghi chú:

> CloudWatch log cho thấy Lambda được trigger sau khi upload file vào `s3://<bucket>/incoming/...`.

![Kết quả pattern trong DynamoDB](evidence/w5/28-mh5-pattern-result.png)

Ghi chú:

> DynamoDB có row mới sau khi upload file vào S3 prefix `incoming/`.

## 7. Application Carry-Forward Verification

- Action end-to-end đã test: API Gateway có API key -> Lambda -> EFS write/read.
- Downstream operation đã test: S3 upload -> Lambda event processor -> DynamoDB row.

![Ứng dụng chạy live end-to-end](evidence/w5/29-app-live-result.png)

Ghi chú:

> API call trả `200` và có `efs_last_lines`, chứng minh đường API Gateway -> Lambda -> EFS chạy end-to-end.

![Downstream operation](evidence/w5/30-app-downstream-operation.png)

Ghi chú:

> DynamoDB có row mới sau khi upload file vào S3 prefix `incoming/`.

![CloudWatch log liên quan](evidence/w5/31-app-cloudwatch-log.png)

Ghi chú:

> Log xác nhận request thật đi qua hệ thống.
