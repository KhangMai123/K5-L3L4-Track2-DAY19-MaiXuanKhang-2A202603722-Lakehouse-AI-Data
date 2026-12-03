# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Mai Xuân Khang
- MSSV: 2A202603722
- Lớp: K5-L3B
- Repo bài nộp: [K5-L3L4-Track2-DAY19-MaiXuanKhang-2A202603722-Lakehouse-AI-Data](https://github.com/KhangMai123/K5-L3L4-Track2-DAY19-MaiXuanKhang-2A202603722-Lakehouse-AI-Data).
- Commit được nộp: `1bcbb5e7dc1f6252149842cd4be1f01dc63d6e68` (mốc mã nguồn CP1–CP5 và Stretch S1 dùng để tạo các minh chứng).
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.11.18, Windows x64 (NT 10.0.26300), NumPy 2.0.2, pytest 8.4.2.

## 2. Tóm tắt cách làm

Bài lab hoàn thành CP0–CP5 và Stretch S1 trên bộ dữ liệu tổng hợp LogiX-VN. Ở CP1, chương trình nạp corpus v1, tính SHA-256 cho nội dung từng đoạn và ghi run manifest để ghim snapshot cùng cấu hình truy hồi. Sau khi cập nhật corpus v2 theo `chunk_id`, chương trình đọc lại manifest từ đĩa để truy xuất snapshot lịch sử. Ở CP2, cùng bảng được đọc trực tiếp theo đường dẫn metadata và được cập nhật qua Catalog để quan sát cách công bố snapshot mới.

CP3 theo dõi riêng tệp chứa đoạn văn bản thu hồi qua ba bước xóa logic, hết hạn snapshot và dọn tệp mồ côi. CP4 dùng khóa gồm hash nội dung, model và số chiều để tái sử dụng vector đã tính. CP5 chia dữ liệu thành tệp theo bưu cục, rồi dùng thông tin phân vùng để bỏ qua các tệp không khớp từ trước khi đọc. S1 nâng định dạng bảng từ v2 lên v3, xóa logic một đoạn và đọc lại cả hai snapshot.

Engine lưu metadata bằng JSON và dữ liệu bằng JSONL. Embedder xác định tạo vector từ hash để kiểm logic tái sử dụng, đếm số lần nhúng và đo chuẩn L2. Bài lab kiểm được các thao tác trên dữ liệu và snapshot cục bộ. Chất lượng truy hồi ngữ nghĩa và hành vi của hệ thống Iceberg phân tán nằm ngoài phép đo.

## 3. Kết quả và bằng chứng

[Mã nguồn](../../lab/src/template.py) · [Log Core](../../lab/results/pytest-core.txt) · [Log Edge Cases và FROZEN](../../lab/results/pytest-edge.txt) · [Log Stretch](../../lab/results/pytest-stretch.txt) · [Run Manifest](../../lab/results/run_manifest.json)

| Lượt kiểm tra | Passed | Failed | Skipped | Deselected |
| --- | ---: | ---: | ---: | ---: |
| Core | 8 | 0 | 0 | 2 |
| Edge Cases và FROZEN | 20 | 0 | 0 | 0 |
| Stretch | 2 | 0 | 0 | 8 |
| Toàn bộ `lab/tests` trong một lượt | 35 | 0 | 0 | 0 |

Smoke test kết thúc với mã thoát `0`. Checker FROZEN xác nhận 17/17 tệp được bảo vệ khớp bản phát hành. Các lệnh tái lập bên dưới chạy từ thư mục gốc của repo với PowerShell.

```powershell
$pyLab = '.\.venv\Scripts\python.exe'
& $pyLab lab/tools/check_frozen.py
& $pyLab lab/src/template.py
& $pyLab lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
& $pyLab lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
& $pyLab lab/tools/test_lab.py lab/tests/autograder -q -m stretch
& $pyLab lab/tools/test_lab.py lab/tests -q
```

Các lượt kiểm riêng M1–M5 dùng `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` trong môi trường `.venv`, thay `m1` bằng mốc tương ứng.

### M1 — Time Travel và Run Manifest

- 2/2 test đạt. Phí COD trong `CHUNK-COD-01A` là 1.5% ở snapshot `1001` và 2.0% ở snapshot `1002`. Sau khi đọc lịch sử, Catalog vẫn trỏ đến `1002`.
- Manifest của lượt `run-573419607c6c4cfdbc163e2856eb89fe` ghim snapshot `1001` của bảng `logix.policy_chunks`. Bản JSON lưu để nộp khớp từng byte với tệp drill sinh trên đĩa. Tám hash lịch sử được đối chiếu với nội dung của các dòng đọc từ snapshot đã ghim.

### M2 — Direct Path và Catalog

- 1/1 test đạt. Đọc theo đường dẫn trả 8 dòng. Lần thử ghi theo đường dẫn nhận `PermissionError`.
- Ghi một dòng hợp lệ qua Catalog nâng tổng số lên 9 và chuyển snapshot từ `1001` sang `1002` trong warehouse riêng của M2.

### M3 — Delete-But-Still-There

| Sau thao tác | Chunk thu hồi trong snapshot hiện hành | Truy cập snapshot cũ qua Catalog | Tệp thu hồi còn trên đĩa |
| --- | --- | --- | --- |
| Xóa logic | Vắng mặt | Đọc được `CHUNK-RECALL-01` | Có |
| Làm hết hạn snapshot | Vắng mặt | Báo `KeyError` | Có |
| Dọn tệp mồ côi | Vắng mặt | Snapshot cũ đã hết hạn | Hết |

2/2 test đạt. Cleanup loại bỏ một tệp. Kiểm tra bổ sung xác nhận các tệp còn được tham chiếu vẫn đọc được, với đủ 8 dòng của corpus v1.

### M4 — Hash-Keyed Incremental Re-Embed

- 2/2 test đạt. Nhúng corpus v1 ở 64 chiều gọi embedder 8 lần. Cập nhật v2 ở cùng số chiều gọi 2 lần, giảm 75% so với nhúng lại đủ 8 đoạn. Chuyển v2 sang 128 chiều gọi thêm 8 lần.
- Kết quả có 18 hàng, gồm vector 64 chiều và 128 chiều. Batch rỗng, nội dung không đổi và nội dung trùng không sinh vector dư. Đổi model hoặc số chiều vẫn giữ các hàng cũ. Khi có dữ liệu cần nhúng, số chiều ngoài khoảng 32–1024 bị engine từ chối và vector hợp lệ có chuẩn L2 xấp xỉ 1.

### M5 — Partition Pruning

1/1 test đạt. Điều kiện `region_prefix="HN"` và `depot_id="HN-CG"` khiến kế hoạch đọc 1 trong 4 tệp và bỏ qua 3 tệp, tương ứng 75%. Kết quả là `CHUNK-COD-01A` và `CHUNK-COD-01B`.

### Stretch S1: v2→v3 (tùy chọn, +5)

2/2 test đạt. Trong warehouse S1, snapshot `1001` được tạo ở định dạng v2 và vẫn đọc được đủ 8 dòng. Sau khi nâng bảng lên v3 và xóa logic `CHUNK-SLA-04B`, snapshot `1002` còn 7 dòng. Bảy dòng còn lại giữ nguyên `_row_id`. Trên đĩa có một tệp `puffin/dv-*.json` do engine sinh, tham chiếu đến tệp dữ liệu gốc và đánh dấu đúng ID dòng thu hồi.

## 4. Quyết định kỹ thuật

- **Ghim snapshot trong manifest.** Mỗi lượt cần biết chính xác đầu vào dùng khi tạo chỉ mục. Sau khi chính sách được cập nhật, `snapshot_id` vẫn xác định đúng tập đoạn và hash cần truy lại. Lab chứng minh khả năng tái lập đầu vào đã ghim. Việc tái lập nguyên văn câu trả lời LLM cần thêm điều kiện ở bước suy luận.
- **Để Catalog điều phối ghi.** Reader theo đường dẫn đọc từ phiên bản metadata đã chọn. Khi ghi qua Catalog, engine kiểm tra phiên bản kỳ vọng rồi cập nhật con trỏ metadata nguyên tử. Các phép thử writer đồng thời kiểm tra việc lần ghi cũ bị từ chối và kết quả của writer thắng được bảo toàn.
- **Dùng khóa tổng hợp cho embedding.** `chunk_hash` đại diện cho nội dung. `model_id` và `dimension` phân biệt cấu hình vector. Vì vậy, một đoạn không đổi có thể dùng lại vector cùng cấu hình và có thể tạo thêm vector khi đổi model hoặc số chiều.
- **Xóa theo vòng đời tham chiếu.** Logical DELETE đổi kết quả đọc ở snapshot mới. Khi snapshot cũ còn tham chiếu tệp, tệp gốc vẫn phục vụ được Time Travel. Hết hạn snapshot làm mất đường truy lại phiên bản đó qua Catalog. Cleanup chỉ loại bỏ tệp không còn tham chiếu. Thời gian giữ snapshot dài giúp tái lập lịch sử, còn thu hồi tệp sớm đòi hỏi chấm dứt các tham chiếu lịch sử sớm hơn.
- **Dùng phân vùng để giảm lượng đọc.** Bucket và tiền tố vùng giúp loại tệp từ thông tin trong manifest. Engine vẫn kiểm tra từng dòng ở các tệp được giữ lại. Bucket mô phỏng dùng MD5, còn đặc tả Iceberg dùng Murmur3. Tệp sidecar của S1 là JSON mô phỏng. Đặc tả Puffin lưu deletion vector nhị phân theo vị trí dòng. [Đặc tả Iceberg](https://iceberg.apache.org/spec/#bucket-transform-details) · [Đặc tả Puffin](https://iceberg.apache.org/puffin-spec/#deletion-vector-v1-blob-type)

## 5. Khó khăn và cách xử lý

- Khi truyền đường dẫn tương đối cho warehouse, đổi thư mục làm việc rồi mở lại Catalog làm lần đọc metadata gặp `FileNotFoundError`. Chuẩn hóa đường dẫn warehouse thành tuyệt đối trước khi tạo Catalog giúp lượt kiểm lại mở được snapshot và manifest từ thư mục khác.
- Khi model ID đầu vào là số còn hàng embedding cũ lưu dưới dạng chuỗi, phép tra khóa bỏ lỡ hàng cũ và nhúng trùng. Sau khi chuẩn hóa model ID ở hai phía thành chuỗi, ca tái hiện dùng lại hàng cũ với 0 lần gọi embedder mới.

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Tự đánh giá kỹ thuật | Bằng chứng chính |
| --- | ---: | --- |
| M1 | 25/25 | Manifest, hai snapshot và con trỏ hiện tại |
| M2 | 10/10 | Reader bị từ chối ghi, Catalog ghi thành công |
| M3 | 25/25 | Trạng thái snapshot và tệp qua ba giai đoạn |
| M4 | 25/25 | Số lần nhúng, lịch sử vector và kiểm tra trường hợp biên |
| M5 | 15/15 | Kế hoạch đọc 1 tệp, bỏ qua 3 tệp |
| **Tổng Core** | **100/100** | **M1, M3 và M4 đáp ứng các điều kiện bắt buộc** |
| **Stretch S1** | **5/5** | **Hai test Stretch, hai snapshot, row ID và tệp sidecar** |

Điểm trên là tự đánh giá kỹ thuật theo [rubric](../../docs/RUBRIC.md). AI hỗ trợ phân tích đề, rà soát mã, chạy test và bản thân tự soạn báo cáo từ kết quả thực tế. Log và manifest được tạo bằng cách chạy chương trình trên máy local. Có thể kiểm chứng lại bằng các lệnh ở mục 3 và đối chiếu kết quả với từng tệp bằng chứng.

## 7. Tài liệu tham khảo

- Slide VinUni AI20K Track 2, *Ngày 19: Lakehouse and AI Data Management*, trang 22–29 về các mốc thực hành và nghiệm thu.
- [Hướng dẫn Lab 19](../../docs/student_guide.md), [checkpoint](../../docs/CHECKPOINTS.md) và [rubric](../../docs/RUBRIC.md) về contract, lệnh chạy và điều kiện chấm.
- [SQL DuckDB của lab](../../docs/references/duckdb/iceberg_duckdb_reference.sql), [DuckDB Iceberg](https://duckdb.org/docs/1.5/core_extensions/iceberg/overview.html), [ghi qua Catalog và MERGE INTO](https://duckdb.org/docs/1.5/core_extensions/iceberg/writing_to_iceberg.html) và [EXPLAIN](https://duckdb.org/docs/lts/guides/meta/explain) để đối chiếu mẫu SQL với các thao tác tương ứng trong mô phỏng.
- [Apache Iceberg Table Spec](https://iceberg.apache.org/spec/) và [Puffin Spec](https://iceberg.apache.org/puffin-spec/) để đối chiếu cách chia bucket, định danh dòng và deletion vector.
