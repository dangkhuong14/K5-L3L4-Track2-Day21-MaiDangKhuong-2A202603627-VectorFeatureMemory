# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Mai Đăng Khương · MSSV: 2A202603627 · Mã học viên (`--team`): 2A202603627

Máy đo: Intel Core i7-9750H, 6 lõi vật lý / 12 luồng, RAM 16 GB, Windows build 26200. Docker dùng `compose.yaml`; PostgreSQL được ghim vào CPU logic 0–3.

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
| 1 (9.78%) | post-filter | 0.395 | 0.378 | 2.963 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9383 | 2.318 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.945 | 2.561 | 0 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 22.006 | 0 | btree bitmap + sort |
| 1 (9.78%) | rls | 0.395 | 0.378 | 6.894 | 0 | HNSW index scan |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9383 | 4.932 | 0 | HNSW index scan |
| 1 (9.78%) | qdrant | 1.0 | 0.9967 | 7.487 | 0 | qdrant filtered HNSW |
| 18 (1.04%) | post-filter | 0.047 | 0.0463 | 2.124 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.0 | 0.924 | 17.365 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.956 | 6.585 | 0 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 5.509 | 0 | btree bitmap + sort |
| 18 (1.04%) | rls | 0.047 | 0.0463 | 7.362 | 0 | HNSW index scan |
| 18 (1.04%) | rls-iterative | 1.0 | 0.924 | 15.231 | 0 | HNSW index scan |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 4.767 | 0 | qdrant payload-index scan (exact) |
| 95 (0.2%) | post-filter | 1.0 | 1.0 | 3.622 | 0 | btree bitmap + sort |
| 95 (0.2%) | iterative-strict | 1.0 | 1.0 | 3.013 | 0 | btree bitmap + sort |
| 95 (0.2%) | iterative-relaxed | 1.0 | 1.0 | 2.113 | 0 | btree bitmap + sort |
| 95 (0.2%) | exact-btree | 1.0 | 1.0 | 1.963 | 0 | btree bitmap + sort |
| 95 (0.2%) | rls | 1.0 | 1.0 | 8.758 | 0 | btree bitmap + sort |
| 95 (0.2%) | rls-iterative | 1.0 | 1.0 | 4.834 | 0 | btree bitmap + sort |
| 95 (0.2%) | qdrant | 1.0 | 1.0 | 3.948 | 0 | qdrant payload-index scan (exact) |

**C1.** Với k=10 và 40 ứng viên phân bố đều, fill dự kiến là 40 × tỷ lệ chi nhánh / 10. Ở nhánh 9,78% và 1,04%, kỳ vọng khoảng 0,391 và 0,041, gần với số đo post-filter và RLS trong bảng. Giao dịch viên ở nhánh 1% nhận trung bình chưa tới một kết quả dù yêu cầu mười. Ở nhánh 0,20%, dự báo 0,008 chỉ áp dụng nếu quét HNSW; planner thực tế dùng btree nên fill đạt 1. Cần kiểm cả số dòng ngoài nhánh và số kết quả trả về.

**C2–C3.** Với tập sau lọc nhỏ, btree giới hạn phạm vi trước khi tính khoảng cách chính xác; recall đạt 1. Ở nhánh lớn, exact-btree tốn 22,01 ms p99 trong khi iterative-strict đạt 2,32 ms. Chọn đường theo số bản ghi sau lọc rồi kiểm lại bằng EXPLAIN và số đo tải. Strict giữ thứ tự khoảng cách trong quá trình quét. Relaxed cho phép kết quả lệch thứ tự để tiếp tục tìm ứng viên; cần sắp xếp lại tập kết quả trước khi sử dụng thứ hạng. Ở nhánh 1%, relaxed đạt recall 0,956 và p99 6,58 ms so với 0,924 và 17,36 ms của strict (results/branch.csv, hai dòng iterative của branch=18).

**C4.** Kết quả kiểm quyền trong leak-20261207-222850.json.

| Phép thử | Số dòng thấy | Dòng ngoài nhánh | Ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

Kiểm thử CI cho bốn đường truy cập: (1) yêu cầu mới phải thiết lập ngữ cảnh theo transaction, tái sử dụng kết nối rồi kiểm yêu cầu thiếu ngữ cảnh thấy 0 dòng; (2) view phục vụ người dùng chạy theo quyền người gọi, kiểm mọi dòng thuộc đúng nhánh; (3) hàm tra cứu dùng quyền người gọi, kiểm cả số dòng ngoài nhánh và fill; (4) tách tài khoản ETL đặc quyền, kiểm danh sách role được phép bỏ qua RLS và chặn tài khoản ứng dụng nhận các quyền đó.

**C5.** Qdrant quét exact ở hai nhánh nhỏ (358 và 1.864 điểm), và dùng HNSW có lọc ở nhánh lớn (17.605 điểm); ngưỡng ước lượng khoảng 2.560 vector (results/branch.csv, mode=qdrant). Một phương án là chỉ cho dịch vụ tra cứu kết nối Qdrant. Dịch vụ lấy chi nhánh từ danh tính đã xác thực, bắt buộc gắn filter cho mọi đường đọc và từ chối yêu cầu thiếu ngữ cảnh. Đội vận hành phải quản lý lớp dịch vụ này và kiểm thử mỗi đường đọc khi phát hành.

## Phần D: cuộc đua giờ cao điểm

Đã dùng đủ ba lượt. Cả ba có điểm 0. Lượt tốt nhất theo thứ tự leaderboard là lượt 3: VectorChord, `lists=1200`, `probes=20,epsilon=1.0`, đạt 1.988,0 QPS, recall 0,9009, 0 lỗi, 0 ghost hit, write ratio 0,996, p99 ghi trễ 0,112 s và p99 xoá trễ 0,105 s. Điều kiện duy nhất trượt là p99 đọc **26,41 ms**, cao hơn ngân sách 1,41 ms. Cùng cấu hình đạt 22,17 ms khi diễn tập. Nguồn: [leaderboard, dòng 4](../results/leaderboard.csv), [lượt chính thức](../results/race-2A202603627-pg-vchordrq-20261207-234914.json), [diễn tập](../results/churn-pg-vchordrq-20261207-234621.json).

1. Ở A3, đầu gối HNSW nằm quanh 8 client, nên dùng phép thử có ghi đồng thời ở đúng 16 client để chọn cấu hình (ramp.csv, dòng 12–13).
2. VectorChord đạt recall 0,9017 tại probes=10 với build mặc định, là cơ sở thử họ index này (sweep.csv, dòng probes=10).
3. Tăng probes từ 10 lên 20 nâng recall lên 0,9548 nhưng giảm QPS xuống 1.417,8 trên build mặc định; chia lại thành nhiều cụm hơn nhằm giảm số ứng viên mỗi cụm (sweep.csv, hai dòng tương ứng).
4. B2 đo được biên độ 95,8 QPS cùng cấu hình; cần xem kết quả chính thức của từng lượt thay vì suy điểm từ một lần diễn tập (sweep.csv, dòng 8–10).
5. Ở chi nhánh khoảng 1%, RLS thường chỉ đạt fill 0,047 trong khi RLS iterative đạt 1,0; vì thế việc chọn Postgres vẫn cần kiểm tra đường lọc riêng với tải thực (branch.csv, branch=18).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất kỹ thuật để xem xét.** Giữ bước tra cứu trong Postgres hiện có, dùng RLS và tiếp tục thử ở chế độ chạy song song, chưa để kết quả chi phối phê duyệt thẻ. Lượt VectorChord tốt nhất đạt 1.988 QPS tại recall 0,9009 nhưng p99 26,41 ms vượt ngân sách 25 ms. Trên PaySim, exact đạt catch@1% 0,8915; lab chưa đo catch của chính cấu hình VectorChord này. Trước khi kích hoạt, cần kiểm đồng thời p99 đầu cuối và catch ở cùng FPR trên dữ liệu đại diện. [Race](../results/leaderboard.csv) · [PaySim](../results/fraud.csv).

**Phạm vi từng chi nhánh.** Ở nhánh khoảng 1%, fill tăng từ 0,047 lên 1 khi bật iterative scan dưới RLS. Ràng buộc quyền theo giao dịch và chạy view, hàm bằng quyền người gọi; kiểm tra lại bốn đường rò ở C4 mỗi lần phát hành. Nếu thêm Qdrant, cần một lớp bắt buộc lọc theo danh tính cùng quy trình sao lưu, phục hồi, audit và kiểm thử độc lập. [Đo lọc theo nhánh](../results/branch.csv).

**Xoá dữ liệu.** Lịch sử giao dịch thuộc nhóm nhạy cảm theo NĐ 356, Điều 4 khoản 1 điểm k và khoản 2. Tra bảng liên kết theo customer_id, xoá toàn bộ vector liên quan rồi xác nhận truy vấn mới không trả ID đã xoá. Lượt chọn có 0 ghost hit và p99 trễ xoá 0,105 s. Đây chỉ là thời gian kỹ thuật sau khi đến lượt xử lý; quy trình còn phải xác minh yêu cầu, xác định phạm vi, xử lý bản sao và phản hồi. NĐ 356, Điều 5 khoản 4 nêu các mốc 2 ngày làm việc để phản hồi và thông thường 20 ngày để thực hiện. VACUUM hoặc optimizer thu hồi dung lượng theo thời gian; cần kiểm soát cả bản sao lưu và phát lại danh sách xoá khi phục hồi. Nếu bộ phận có thẩm quyền xác nhận căn cứ giữ hồ sơ theo Luật 91, Điều 14 và 19, phương án kỹ thuật là cách ly hồ sơ cần giữ và loại vector khỏi luồng tra cứu thông thường. [Số đo xoá](../results/race-2A202603627-pg-vchordrq-20261207-234914.json) · [Phạm vi pháp lý của lab](../docs/LEGAL_NOTES.md).

**Vận hành.** Em giả định dịch vụ phê duyệt thẻ phải chạy 24/7 và ngân hàng không chấp nhận gián đoạn ngoài kế hoạch. Theo giả định đó, em đề xuất cấp độ 3 theo Điều 5 khoản 4 điểm c của TT 09/2020. Nếu hệ thống có dữ liệu của từ 10 triệu khách hàng trở lên, em sẽ đối chiếu tiêu chí cấp độ 4 tại Điều 5 khoản 5 điểm b.

Mỗi vector vẫn liên kết được với khách hàng qua `customer_id` để xử lý yêu cầu xoá. Vì vậy, em coi vector là thông tin cá nhân và đề xuất ngân hàng xếp vector vào nhóm hạn chế tiếp cận, mã hoá khi lưu và chỉ cho phép tra cứu trong đúng chi nhánh (Điều 4 và Điều 8). Với phương án cấp độ 3, em đề xuất lập lịch sao lưu và thử khôi phục theo Điều 22, tập trung log hiệu năng và truy cập theo Điều 26, đồng thời giao người chịu trách nhiệm cho từng tài khoản dịch vụ và giới hạn quyền quản trị theo Điều 28. Các viện dẫn dùng bản năm 2020 trong tài liệu lab. Các sửa đổi sau đó chưa được xác minh. [Ghi chú và nguồn văn bản](../docs/LEGAL_NOTES.md).

**Rollback và giới hạn.** Giữ đường phê duyệt cũ sẵn sàng và dùng cờ cấu hình để tắt tín hiệu vector khi p99 vượt ngân sách hoặc catch giảm. Kiểm tra giao dịch đầu tiên quay về đường cũ và đo thời gian từ khi phát lệnh đến lúc chuyển hết lưu lượng; lab chưa đo thời gian này. PaySim mô phỏng gian lận, Cohere chỉ đại diện độ khó tìm kiếm, và tập 100K nằm trong RAM. Tải closed-loop chờ phản hồi trước khi gửi tiếp nên có thể đánh giá thấp đuôi độ trễ lúc giao dịch đến dồn dập.

## Ghi chú dùng AI

Đã dùng OpenAI Codex để chạy các lệnh benchmark trên máy lab, đối chiếu CSV và soạn phần diễn giải. Codex cũng hỗ trợ xử lý lỗi vẽ đồ thị khi thiếu số liệu CPU. Phần học viên đã tự kiểm lại: _(học viên bổ sung sau khi đối chiếu)_.
