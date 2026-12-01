# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Hồ Xuân Vũ · 2A202603406 |
| Cloud và cách triển khai | Google Cloud Run · CLI (`./gcp/lab.sh`) |
| Tên lab và Region | `day16-2a202603406` · `us-central1` (project `project-451586af-b667-4113-8d0`) |
| Release, provider và model | `v1` · `openai` · `gpt-4o-mini` |
| Image digest | `sha256:ae0515109894f5e32c4b0e826b238159ea12b3ed62ab32ebaeb4ccffa7c5e9a2` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```
Deployed v1 (sha256:ae0515109894f5e32c4b0e826b238159ea12b3ed62ab32ebaeb4ccffa7c5e9a2)
```

Service `day16-2a202603406`, revision `day16-2a202603406-00002-tvt`, URL `https://day16-2a202603406-577193206477.us-central1.run.app`.

Kết quả `DAY16_SMOKE` (`./gcp/lab.sh verify`, exit 0):

```
DAY16_SMOKE {"status":"ok","version":"v1","model":"gpt-4o-mini","provider":"openai","request_id":"3dff498bfe484d5f95a26eb8fcd652ce", ...}
```

## Đối chiếu log

```
chat_ok request_id=3dff498bfe484d5f95a26eb8fcd652ce version=v1 latency_ms=7953 tool_calls=4
```

`request_id` khớp với dòng `DAY16_SMOKE`. Release là `v1`, `tool_calls=4`.

## Danh tính, đường request và secret

- **Người deploy:** tài khoản gcloud của người chạy lab, dùng `./gcp/lab.sh deploy v1` từ máy cá nhân.
- **Danh tính runtime:** service account riêng `day16-2a202603406@project-451586af-b667-4113-8d0.iam.gserviceaccount.com`, không dùng quyền của người deploy.
- **Đường request:** client gọi HTTPS tới URL của Cloud Run. Cloud Run định tuyến tới container lắng nghe cổng 8080. Startup probe gọi `/ready`, và `/chat` xử lý câu hỏi.
- **Nguồn key:** API key nằm trong Secret Manager (`day16-2a202603406-llm-api-key`), được mount vào container dưới biến môi trường `LLM_API_KEY`. Key không được ghi vào image hay mã nguồn.

## Dọn tài nguyên

Lệnh: `MSYS_NO_PATHCONV=1 ./gcp/lab.sh destroy` (chạy sau khi đã lưu bằng chứng ở trên).

Đã xóa: Cloud Run service `day16-2a202603406`, secret `day16-2a202603406-llm-api-key`, service account `day16-2a202603406@...`, Artifact Registry repo `day16-2a202603406`.

Bằng chứng hoàn tất: `cleanup_ok lab=day16-2a202603406` (exit 0).

## Phần tự chọn hoặc lỗi còn gặp

- Phần tự chọn L4 (`v1 → v2 → v1`): không thực hiện.
- Lỗi đã gặp và xử lý trong quá trình làm lab:
  1. `python3` trỏ tới stub Microsoft Store. Đã dùng shim trỏ tới Python 3.12 (`C:\Users\vuqt1\bin\python3`, ngoài repo).
  2. Startup probe trả 404 vì Git Bash đổi `/ready` thành đường dẫn Windows. Khắc phục bằng `MSYS_NO_PATHCONV=1`.
  3. Shim lỗi với đường dẫn `/c/...` khi bật `MSYS_NO_PATHCONV=1`. Đã sửa bằng `cygpath -w`.
  4. `resource_state` trong `gcp/lab.sh` gộp stderr của gcloud vào giá trị so sánh owner, gây lỗi "belongs to another lab run". Đã sửa để chỉ so sánh stdout.
