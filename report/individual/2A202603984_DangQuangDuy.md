# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ tên: Đặng Quang Duy (theo tên thư mục repo; cần xác nhận).
- MSSV: 2A202603984 (theo tên thư mục repo; cần xác nhận).
- Lớp, URL repo bài nộp: cần học viên bổ sung.
- Commit code được kiểm tra: `a919cb6` (S1; bao gồm các commit M1–M5 trước đó). Commit nộp cuối cùng cần đối chiếu sau khi push.
- Môi trường kiểm tra: Windows, Python 3.13.17, pytest 8.4.2, NumPy 2.1.3. Đề ghim NumPy 2.0.2; pip thử build bản này từ source nhưng máy thiếu compiler, nên đã dùng 2.1.3 để kiểm tra. Đây là khác biệt môi trường cần lưu ý khi đối chiếu.

## 2. Cách làm và kết quả

Code: [template.py](../../lab/src/template.py). Log là kết quả chạy thực tế trên commit code trên; `FROZEN OK: 17/17 protected files match` trước khi kiểm tra. Core: [8 passed, 2 deselected](../../lab/results/pytest-core.txt); biên và FROZEN: [20 passed](../../lab/results/pytest-edge.txt); bonus: [2 passed, 8 deselected](../../lab/results/pytest-stretch.txt). Chương trình smoke cũng chạy thành công.

### M1 — Time travel và manifest

Nạp v1, tính hash, lưu snapshot vào [manifest](../../lab/results/run_manifest.json), sau đó thay theo `chunk_id` bằng v2. Đọc lại manifest từ đĩa và dùng snapshot đã ghim để lấy dữ liệu lịch sử. Test xác nhận chính sách cũ có 1.5%, bản mới có 2.0%, và con trỏ hiện tại vẫn ở v2. Manifest lưu snapshot 1001 cùng model, dimension, prompt và index. Commit: `ee42717`.

### M2 — Direct path và catalog

Đọc 8 dòng qua direct reader, bắt `PermissionError` khi thử ghi, rồi thêm một dòng qua catalog. Test xác nhận có 9 dòng và snapshot tăng. Commit: `9b74c5b`.

### M3 — Xóa logic và xóa vật lý

Chunk thu hồi được append thành file riêng. Sau logical delete, chunk không còn ở latest nhưng vẫn có ở snapshot cũ và file còn trên đĩa. Sau expire, API không đọc snapshot cũ nhưng file vẫn tồn tại; orphan cleanup mới xóa file không còn được tham chiếu. Hai test M3 kiểm tra từng trạng thái. Commit: `c67a6e0`.

### M4 — Re-embed tăng dần

Dùng khóa `(chunk_hash, model_id, dimension)` để nhận diện vector đã có và giữ toàn bộ vector cũ. Ba lượt gọi embedder được test xác nhận là 8, 2, 8; tổng 18 dòng, có cả dimension 64 và 128. Commit: `544efb0`.

### M5 — Partition pruning

Nhóm dữ liệu theo bưu cục để tạo 4 file, sau đó giải thích truy vấn HN-CG/HN. Smoke quan sát 3 file được bỏ qua; test xác nhận hai chunk COD khớp. Commit: `4675824`.

### S1 — Nâng cấp v2 → v3

Nạp snapshot v2, nâng format, xóa một chunk ở v3 và đọc lại hai snapshot. Test xác nhận lần lượt 8 và 7 dòng, row ID và sidecar xóa JSON. Sidecar chỉ mô phỏng deletion vector, không phải Puffin binary chuẩn. Commit: `a919cb6`.

## 3. Quyết định và giới hạn

Giữ vector cũ cho phép hai dimension cùng tồn tại khi chuyển đổi, đổi lại cần lưu thêm dữ liệu. Engine sử dụng JSON/JSONL, bucket MD5 và catalog trên filesystem cục bộ; nó không kiểm chứng hệ thống Iceberg phân tán. Embedder là test double xác định theo hash, không tải model Qwen và không đo chất lượng ngữ nghĩa.

## 4. Khó khăn và tự đánh giá

Dependency ghim NumPy 2.0.2 không cài được trong Python 3.13 trên máy do không tìm thấy compiler. Kiểm tra đã chạy với NumPy 2.1.3 như nêu trên; nên kiểm tra thêm bằng Python 3.10–3.12 với đúng requirements khi có môi trường phù hợp. Test không tự quy đổi thành điểm; TA còn đánh giá code, bằng chứng và khả năng giải thích.

## 5. Sử dụng AI và tài liệu

Codex đã hỗ trợ viết code và báo cáo, chạy test, ghi log và tạo commit theo yêu cầu của người dùng. Học viên cần tự kiểm tra, hiểu và giải thích từng phần; quy định trong đề yêu cầu công việc cá nhân và báo cáo tự viết. Kết quả test chỉ chứng minh hành vi trong môi trường ghi ở trên, không thay thế việc tuân thủ quy định lớp.

Tham khảo [hướng dẫn thực hành](../../docs/student_guide.md), [rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md) và [giới hạn mô phỏng](../../docs/references/README.md).
