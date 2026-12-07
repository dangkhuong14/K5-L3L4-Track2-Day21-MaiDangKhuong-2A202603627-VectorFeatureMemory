# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Mai Đăng Khương · MSSV: 2A202603627 · Mã học viên (`--team`): 2A202603627

Máy đo: CPU _(điền)_, số lõi 12, RAM 16GB, hệ điều hành _(điền)_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _(điền)_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Tra vector | ≤ 25 (p99) | Theo SLO của đề bài. |
| Mạng và cổng thanh toán | 20 | Dành cho truyền yêu cầu và trả quyết định. |
| Kiểm tra yêu cầu và chuẩn bị đặc trưng | 10 | Đọc các trường giao dịch và tạo đầu vào cho mô hình. |
| Áp dụng quy tắc phê duyệt | 10 | Kiểm tra hạn mức và các điều kiện chặn. |
| Chấm điểm mô hình | 20 | Kết hợp đặc trưng giao dịch với kết quả tra cứu để tính điểm. |
| Ghi nhận quyết định | 5 | Ghi sự kiện phục vụ đối soát. |
| Dự phòng | 10 | Hấp thụ dao động thời gian xử lý và chờ hàng đợi. |

Đây là phương án phân bổ ước lượng theo yêu cầu A1. Các bước ngoài tra cứu dùng 65 ms, dự phòng 10 ms, nên còn 25 ms cho tra vector trong tổng ngân sách 100 ms.

p99 cho biết ngưỡng thời gian mà khoảng 99% yêu cầu hoàn thành trong đó. Một số giao dịch chậm có thể vượt ngân sách dù độ trễ trung bình vẫn thấp. Cần đo p99 đầu cuối để kiểm tra ngân sách toàn luồng.

**A2.** Exact search trên PaySim có p50 **14,757 ms** và p99 **23,895 ms** (`results/fraud.csv`, dòng 2, `index=none, setting=exact`). Trong lần đo này, p99 thấp hơn ngân sách tra vector 25 ms đúng 1,105 ms. Exact đáp ứng tiêu chí độ trễ ở điều kiện đã đo. Nếu p99 tăng tuyến tính theo số dòng và các điều kiện khác giữ nguyên, ngưỡng 25 ms tương ứng khoảng 70.000 × 25 / 23,895 ≈ 73.200 dòng (quy mô gần đúng theo docs/LAB.md, mục A2). Đây là mốc ước lượng để thử ANN; cần đo lại ở nhiều kích thước để xác nhận.

**A3.** Điểm gối quan sát được ở khoảng 8 client. Từ 4 lên 8 client, thông lượng tăng từ 1.573,0 lên 2.126,7 QPS, p99 ở mức 8 client là 8,60 ms. Tăng lên 16, 32 và 64 client, thông lượng quanh 2.000–2.100 QPS trong khi p99 tăng lần lượt lên 20,62, 31,96 và 79,31 ms. Mức 32 client là điểm đầu tiên sau đầu gối vượt SLO (results/ramp.csv, dòng 11–15; xem [đồ thị](../results/ramp.png)).

Kiểm tra định luật Little trước đầu gối, ở 4 client: L = 1.573,0 × 2,54 / 1.000 ≈ 4,00. Ở 8 client: L = 2.126,7 × 3,76 / 1.000 ≈ 8,00. Cả hai khớp với conc (results/ramp.csv, dòng 11–12).

Với một lượt tra cứu mỗi giao dịch, số replica tối thiểu theo lượt đo là ⌈2.000 / 2.126,7⌉ = **1** tại điểm 8 client. Con số này chỉ ước tính công suất của bước tra cứu trong phép thử closed-loop, chưa tính dự phòng khi một máy hỏng. Lượt đo lại có 0 lỗi ở cả bảy mức tải; riêng điểm 1 client có p99 cao bất thường (389,96 ms), chưa xác định nguyên nhân. Lượt trước có 0 QPS ở mọi mức tải (results/ramp.csv, dòng 2–8 và 9–15).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
