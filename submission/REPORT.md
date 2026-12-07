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
| pg-hnsw | mặc định | 73,7 | 371,1 | 884,3 | ef_search=20 | 0,9008 | 2.574,9 |
| pg-vchordrq | mặc định | 18,3 | 394,3 | 876,9 | probes=10 | 0,9017 | 1.699,0 |
| qd-int8 | mặc định | 10,1 | 754,0 | 740,4 | ef=32 | 0,9060 | 1.924,9 |

Nguồn: `results/sweep.csv`, các dòng theo engine và tham số trong bảng. “Rẻ nhất” là giá trị tham số tìm kiếm nhỏ nhất đã thử đạt recall 0,90. Cột dung lượng đo index cho Postgres và dung lượng trên đĩa cho Qdrant. VectorChord build nhanh gấp 4,03 lần HNSW (73,7 / 18,3). Ở hai điểm vừa đạt ngưỡng, index VectorChord lớn hơn 23,2 MB và có QPS thấp hơn; lượt probes=10 ghi nhận một lỗi nên QPS ở điểm này cần được đọc thận trọng. Chưa đo halfvec. Kiểu float16 giảm một nửa số byte của phần tọa độ, giúp nhiều vector nằm trong cache hơn; mức giảm của toàn index còn phụ thuộc chi phí đồ thị. [Đường recall–QPS](../results/pareto.png).

**B2.** Với `pg-hnsw`, `ef_search=40` và 8 client, ba lần chạy lại đạt 2.044,1 / 2.139,9 / 2.126,2 QPS. Recall@10 đều bằng 0,9535 (`results/sweep.csv`, dòng 8–10). Biên độ giữa lần nhanh nhất và chậm nhất là 95,8 QPS, khoảng 4,6% trung bình ba lượt. Chênh lệch cỡ này có thể do dao động giữa lượt đo. Muốn kết luận hai cấu hình khác nhau về QPS, cần lặp cả hai và kiểm tra chênh lệch có nhất quán hay không.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none |  exact | 1.0 | 1.0 | 0.8915 | 0.9796 | 23.895 |
| hnsw | m=16,ef_construction=64 hnsw.ef_search=5 | 0.4807 | 0.5006 | 0.8665 | 0.9668 | 1.541 |
| hnsw | m=16,ef_construction=64 hnsw.ef_search=100 | 0.967 | 1.0 | 0.89 | 0.9795 | 2.534 |
| hnsw | m=4,ef_construction=16 hnsw.ef_search=40 | 0.7197 | 1.0 | 0.781 | 0.9583 | 1.791 |
| hnsw | m=16,ef_construction=64 hnsw.ef_search=5 | 0.4826 | 0.5002 | 0.8809 | 0.9687 | 1.54 |
| hnsw | m=4,ef_construction=16 hnsw.ef_search=40 | 0.7667 | 1.0 | 0.8608 | 0.9673 | 2.309 |
| ivfflat | lists=265 ivfflat.probes=1 | 0.8763 | 1.0 | 0.8915 | 0.9782 | 1.362 |
| ivfflat | lists=265 ivfflat.probes=2 | 0.9763 | 1.0 | 0.8915 | 0.979 | 2.429 |

- **B3a.** Khi yêu cầu 10 hàng xóm nhưng chỉ giữ khoảng 5 ứng viên (`ef_search=5`), HNSW cho fill khoảng 0,50. Truy vấn vẫn trả kết quả. Theo dõi tỷ lệ truy vấn trả dưới k dòng và phân bố fill theo chi nhánh (`results/fraud.csv`, các dòng `ef_search=5`).
- **B3b.** Exact có recall 1 và catch 0,8915. Với m=16, ef=5, recall chỉ còn 0,4807–0,4826 nhưng catch đạt 0,8665–0,8809 qua hai lần build. Với m=4, ef=40, fill đầy và recall cao hơn (0,7197–0,7667), song catch chỉ đạt 0,7810–0,8608. Hàng xóm bị mất ảnh hưởng khác nhau đến điểm gian lận tùy nhãn và khoảng cách. Mức dao động catch giữa hai build m=4 là 0,0798, nên hai lượt chưa đủ để dự báo chính xác độ giảm. Theo dõi cả recall và catch tại FPR cố định (`results/fraud.csv`, dòng 2–3, 11–12, 20).
- **B3c.** Exact còn dưới 25 ms ở A2, nhưng chỉ còn 1,105 ms dư địa. Nếu chi phí quét tỷ lệ thuận với kích thước tập nhớ, từ khoảng 70 nghìn lên 100 triệu dòng sẽ đưa p99 từ 23,895 ms lên khoảng 34 giây. Đây là ngoại suy để thiết kế phép thử tải. ANN giảm số ứng viên phải xét, đổi lại cần kiểm tra chất lượng nghiệp vụ ở quy mô mới.
- **B3d.** Nếu kiểu gian lận thay đổi theo tuần, hàng xóm từ tuần cũ có thể kém đại diện dù recall so với exact vẫn cao. Cần đo catch@1% theo tuần và độ trễ từ khi xác nhận gian lận đến khi tra được hồ sơ mới. Ngưỡng insert lag 2 giây ở phần D chỉ kiểm tra đoạn ghi vào bộ nhớ.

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

Đã dùng OpenAI Codex để chạy các lệnh benchmark trên máy lab, đối chiếu CSV và soạn phần diễn giải. Codex cũng hỗ trợ xử lý lỗi vẽ đồ thị khi thiếu số liệu CPU. Phần học viên đã tự kiểm lại: _(học viên bổ sung sau khi đối chiếu)_.
