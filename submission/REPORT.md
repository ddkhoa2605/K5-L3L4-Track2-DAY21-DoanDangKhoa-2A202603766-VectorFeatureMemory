# Báo cáo Lab 21: Tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Doan Dang Khoa · MSSV: 2A202603766 · Mã học viên (`--team`): `hv2a202603766`

Máy đo: AMD Ryzen 7 6800H, 8 lõi vật lý và 16 CPU logic, RAM 16 GB (Windows nhận khoảng 15,2 GiB), Windows 11 Home Single Language build 26300. Dùng `compose.yaml`, ghim Postgres trên CPU logic 0–3 và Qdrant trên 4–7, theo cấu hình đọc từ hai container.

Các dẫn chiếu CSV tính dòng tiêu đề là dòng đầu tiên. Những con số về ngân sách, dự báo và thiết kế vận hành được ghi rõ là giả định hoặc mục tiêu.

## Phần A: Ngân sách SLO

**A1.** Phân bổ đề xuất cho ngân sách 100 ms của bài lab.

| Bước | Ngân sách | Cơ sở phân bổ |
|---|---:|---|
| Nhận và trả yêu cầu | 20 ms | Gateway, xác thực và độ trễ mạng |
| Đọc và dựng feature | 20 ms | Lấy ngữ cảnh và tạo vector truy vấn |
| Tra vector | 25 ms | Giới hạn p99 trong bài lab |
| Chấm điểm và quyết định | 25 ms | Model, luật nghiệp vụ và kết hợp tín hiệu hàng xóm |
| Ghi audit và dự phòng | 10 ms | Ghi quyết định và dự phòng dao động |

Đây là ngân sách thiết kế theo [đề bài A1](../docs/LAB.md). p99 cho biết độ trễ mà khoảng 99% truy vấn đáp ứng. Trung bình có thể vẫn thấp khi nhiều giao dịch ở đuôi bị chậm. Cần đo p99 đầu cuối riêng vì các percentile của từng bước không cộng trực tiếp được.

**A2.** Exact trên PaySim một client có p50 10,49 ms và p99 12,62 ms, đủ ngân sách 25 ms trong phép đo này. Giả sử chi phí quét tăng tuyến tính và mọi yếu tố khác giữ nguyên, với khoảng 70.000 vector ban đầu, giới hạn 25 ms tương ứng khoảng 139.000 vector (`70.000 × 25 / 12,62`). Con số này chỉ là ước lượng: quy mô nhánh, cache, số chiều vector và tải đồng thời đều làm ngưỡng thực tế thay đổi, nên cần đo lại trước khi chọn ANN. [fraud.csv](../results/fraud.csv), dòng 2 · [đề bài A2](../docs/LAB.md)

**A3.** Đầu gối nằm quanh 8 client. Từ 4 lên 8 client, QPS tăng 1.815,4 → 2.388,1. Ở 16 client, QPS giảm còn 2.179,0 và p99 tăng 8,54 → 23,90 ms. Ở 32 client, p99 lên 56,80 ms. Kiểm Little ở 8 client được `2.388,1 × 3,35 / 1.000 ≈ 8,00`; ở 16 client được `2.179,0 × 7,34 / 1.000 ≈ 15,99`. Nếu mỗi giao dịch có một truy vấn, công suất chỉ đọc tại đầu gối cho `ceil(2.000 / 2.388,1) = 1` replica. Phép tính chưa tính tải ghi, xoá và dự phòng khi hỏng máy. [ramp.csv](../results/ramp.csv), dòng 11–14 · [ramp.png](../results/ramp.png)

## Phần B: Index và đánh đổi

**B1.** Điểm có núm tìm kiếm thấp nhất đạt recall ≥ 0,90 trong sweep Cohere. Cả ba bản build dùng tuỳ chọn mặc định. Dung lượng Postgres là kích thước index, còn dung lượng Qdrant là toàn collection trên đĩa.

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS | Dòng |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | mặc định | 60,3 | 371,1 | 883,4 | `ef_search=20` | 0,9044 | 2.222,6 | 3 |
| pg-vchordrq | mặc định | 13,6 | 394,4 | 877,6 | `probes=10` | 0,9074 | 1.817,6 | 14 |
| qd-int8 | mặc định | 8,1 | 755,0 | 826,9 | `ef=32` | 0,9033 | 3.298,2 | 19 |

VectorChord build nhanh hơn khoảng 4,43 lần. Ở hai điểm sát ngưỡng đã đo, QPS của VectorChord thấp hơn HNSW khoảng 18,2% và index lớn hơn 23,3 MB. Tăng `probes` quét thêm cụm, đổi thông lượng lấy recall. Chưa có số đo `halfvec` trong phiên này. Mỗi phần tử float16 nhỏ hơn float32 nên index có thể giảm băng thông bộ nhớ, còn mức tiết kiệm của cả index phụ thuộc phần đồ thị và overhead. [sweep.csv](../results/sweep.csv), dòng 3, 14–15, 19 · [pareto.png](../results/pareto.png)

**B2.** Ba lần lặp `pg-hnsw ef_search=40` cho 2.011,8 / 2.106,6 / 2.064,5 QPS, cùng recall 0,9541 ở độ chính xác lưu. Lần cao nhất và thấp nhất chênh 94,8 QPS, khoảng 4,6% so với trung bình, nên hai cấu hình chênh nhau cỡ này phải đo lặp mới kết luận được. Recall không đổi vì cả ba lần chạy trên cùng một tập tĩnh; với cấu hình sát ngưỡng, recall vẫn phải đo lại trên tập sống sau khi ghi và xoá. [sweep.csv](../results/sweep.csv), dòng 8–10, 19

**B3.** So sánh exact với hai lần build HNSW mỗi cấu hình và IVFFlat trên PaySim. Cột cuối là số dòng trong [fraud.csv](../results/fraud.csv).

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) | Dòng |
|---|---|---:|---:|---:|---:|---:|---:|
| Exact | không index | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 12,620 | 2 |
| HNSW | m=16, ef=5, build 1 | 0,4909 | 0,5006 | 0,8864 | 0,9671 | 1,341 | 3 |
| HNSW | m=16, ef=5, build 2 | 0,4726 | 0,5006 | 0,8659 | 0,9610 | 1,440 | 8 |
| HNSW | m=16, ef=40, build 1 | 0,9849 | 1,0000 | 0,8897 | 0,9793 | 2,764 | 6 |
| HNSW | m=16, ef=40, build 2 | 0,9543 | 1,0000 | 0,8772 | 0,9764 | 1,710 | 11 |
| HNSW | m=4, ef=5, build 1 | 0,4311 | 0,5009 | 0,8332 | 0,9448 | 1,226 | 13 |
| HNSW | m=4, ef=5, build 2 | 0,4365 | 0,5006 | 0,8548 | 0,9533 | 1,245 | 17 |
| HNSW | m=4, ef=40, build 1 | 0,8101 | 1,0000 | 0,8707 | 0,9688 | 1,688 | 16 |
| HNSW | m=4, ef=40, build 2 | 0,8451 | 1,0000 | 0,8679 | 0,9765 | 1,334 | 20 |
| IVFFlat | lists=265, probes=1 | 0,8772 | 0,9994 | 0,8906 | 0,9783 | 2,171 | 21 |
| IVFFlat | lists=265, probes=2 | 0,9783 | 1,0000 | 0,8922 | 0,9793 | 1,941 | 22 |

- **B3a.** HNSW `ef_search=5` với `k=10` trả trung bình khoảng nửa top-k. IVFFlat `probes=1` cũng có truy vấn thiếu ứng viên do chỉ mở một list. Các truy vấn vẫn trả kết quả. Theo dõi tỷ lệ truy vấn có `returned_count < k` và phân phối fill theo chi nhánh. [fraud.csv](../results/fraud.csv), dòng 3, 8, 13, 17, 21
- **B3b.** So với exact, ở `m=16, ef=5` recall giảm 50,91–52,74 điểm phần trăm, catch giảm 0,51–2,56 điểm. Ở `m=4, ef=40`, dù đã trả đủ top-k, recall vẫn giảm 15,49–18,99 điểm và catch giảm 2,08–2,36 điểm. Hạ `ef` làm thiếu ứng viên, còn hạ `m` làm đồ thị thưa và có thể bỏ qua một nhóm hàng xóm có ảnh hưởng đến điểm gian lận. HNSW build lại cũng làm số đo đổi, nên theo dõi cả recall kỹ thuật và catch@FPR trên tập theo thời gian. [fraud.csv](../results/fraud.csv), dòng 2–3, 8, 16, 20
- **B3c.** IVFFlat `probes=2` đạt p99 1,941 ms so với 12,62 ms của exact và tạo thêm khoảng trống độ trễ tại quy mô thử. Ngoại suy tuyến tính tới 100 triệu giao dịch cho khoảng 18 giây nếu quét toàn bộ với cùng chi phí mỗi vector. Ở quy mô đó cần thu hẹp tập bằng phân vùng hoặc dùng ANN rồi đo lại p99 và catch. [fraud.csv](../results/fraud.csv), dòng 2, 22 · [đề bài B3c](../docs/LAB.md)
- **B3d.** Khi hành vi gian lận trôi theo tuần, các mẫu cũ kém đại diện cho truy vấn mới. Dữ liệu mới phải xuất hiện nhanh trong index và catch cần được theo dõi trên các cửa sổ thời gian mới. Mốc tươi 2 giây trong race đo khả năng đưa mẫu mới vào hệ thống. CSV hiện tại gộp truy vấn, nên chưa định lượng catch theo tuần. [fraud.csv](../results/fraud.csv) · [đề bài B3d và Phần D](../docs/LAB.md)

## Phần C: Lọc theo chi nhánh và RLS

Mỗi ô là fill / recall / p99 ms. Mọi dòng có `foreign_rows=0`; cột `plan` nằm trong tệp gốc. [branch.csv](../results/branch.csv), dòng 2–22

| Chế độ | 9,78% (dòng 2–8) | 1,04% (dòng 9–15) | 0,20% (dòng 16–22) |
|---|---|---|---|
| post-filter | 0,384 / 0,368 / 1,752 | 0,046 / 0,0457 / 1,671 | 1 / 1 / 1,698 |
| iterative-strict | 1 / 0,915 / 2,349 | 1 / 0,9017 / 12,443 | 1 / 1 / 1,860 |
| iterative-relaxed | 1 / 0,9207 / 2,100 | 1 / 0,945 / 6,848 | 1 / 1 / 1,798 |
| exact-btree | 1 / 1 / 9,361 | 1 / 1 / 3,497 | 1 / 1 / 1,854 |
| rls | 0,384 / 0,368 / 5,097 | 0,046 / 0,0457 / 6,498 | 1 / 1 / 5,566 |
| rls-iterative | 1 / 0,915 / 6,115 | 1 / 0,9017 / 18,107 | 1 / 1 / 5,014 |
| qdrant | 1 / 1 / 5,423 | 1 / 1 / 4,319 | 1 / 1 / 3,700 |

- **C1.** Với `ef=40` và `k=10`, giả định ứng viên phân bố đều cho fill dự kiến `40 × share / 10` là 0,3912 và 0,0416 cho hai nhánh đầu. Post-filter và RLS thực tế cùng đạt 0,384 và 0,046. Ở nhánh nhỏ nhất, công thức HNSW cho 0,008, nhưng planner chọn btree + sort nên fill đo được 1. Người dùng nhánh khoảng 1% thấy trung bình chưa tới nửa kết quả dù không thấy dòng nhánh khác. Kiểm thử cần khẳng định cả fill và cô lập. [branch.csv](../results/branch.csv), dòng 2, 6, 9, 13, 16, 20
- **C2.** Ở nhánh nhỏ nhất, btree bitmap + sort duyệt chính xác tập nhỏ và đạt recall 1. Exact-btree ở nhánh gần 10% tốn 9,361 ms p99, so với 3,497 ms ở nhánh gần 1%. Dùng exact cho nhánh đủ nhỏ, chọn ANN có quét tiếp cho nhánh lớn khi phép đo p99 và recall ủng hộ. [branch.csv](../results/branch.csv), dòng 5, 12, 16–21
- **C3.** Ở nhánh gần 1%, strict và relaxed cùng fill 1. p99 lần lượt 12,443 ms và 6,848 ms, recall 0,9017 và 0,945 trong lượt này. Relaxed cho phép thứ tự khoảng cách lệch. Lab giữ tập top-k lấy được trong CTE `MATERIALIZED` rồi sắp xếp tập đó ở ngoài bằng `ORDER BY d + 0` để trả đúng thứ tự khoảng cách. [branch.csv](../results/branch.csv), dòng 10–11 · [GUIDE §2.3](../docs/GUIDE.md#23-tìm-kiếm-có-lọc-chỗ-hay-sai-nhất)
- **C4.** `pass=true` nghĩa là phép thử quan sát đúng kỳ vọng, kể cả những phép thử chủ đích phát hiện rò. [leak-20261207-203005.json](../results/leak-20261207-203005.json)

| Phép thử | Dòng thấy | Dòng nhánh khác | Ý nghĩa | Dòng JSON |
|---|---:|---:|---|---|
| Analyst + SET LOCAL | 1.864 | 0 | Có ngữ cảnh đúng | 3–8 |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail closed | 11–16 |
| Pool còn ngữ cảnh session | 17.605 | 17.605 | Dùng nhầm ngữ cảnh cũ | 19–24 |
| View theo quyền owner | 180.000 | 178.136 | Owner bỏ qua RLS | 27–32 |
| View theo quyền caller | 1.864 | 0 | Áp policy của role gọi | 35–40 |
| Hàm SECURITY DEFINER | 10 | 8 | Quyền owner chi phối top-k | 43–48 |
| Hàm SECURITY INVOKER | 2 | 0 | Kết quả bị giới hạn theo nhánh | 51–56 |
| Role ETL BYPASSRLS | 180.000 | 178.136 | Quyền rộng dành riêng cho ETL | 59–64 |

  **Kiểm thử hồi quy cho CI.** Với pool, đặt ngữ cảnh theo transaction và kiểm tra request kế tiếp trên cùng connection thiếu ngữ cảnh trả rỗng. Với view, dùng `security_invoker=true` và kiểm tra role ứng dụng chỉ thấy fixture đúng nhánh. Với hàm truy vấn, dùng `SECURITY INVOKER` và kiểm tra top-k của role ứng dụng không chứa ID fixture nhánh khác. Với ETL, cô lập role có `BYPASSRLS`, kiểm tra role ứng dụng không có quyền này và không thể chuyển sang role ETL. [GUIDE §2.4](../docs/GUIDE.md#24-rls-cách-cô-lập-chi-nhánh-và-các-đường-lách)

- **C5.** Qdrant dùng filtered HNSW ở nhánh có 17.605 vector khớp. Hai nhánh có 1.864 và 358 vector được quét exact qua payload index vì dưới ngưỡng khoảng 2.560. Dịch vụ tra cứu xác minh danh tính và lấy `branch_id` từ claim đã xác thực. Dịch vụ tự gắn filter bắt buộc, từ chối yêu cầu thiếu ngữ cảnh và là đầu mối duy nhất được truy cập Qdrant. Chi phí là vận hành thêm dịch vụ, payload index và kiểm thử phân quyền ở lớp ứng dụng. [branch.csv](../results/branch.csv), dòng 8, 15, 22

## Phần D: Cuộc đua giờ cao điểm

`hv2a202603766` chạy `qd-int8`, build mặc định, `ef=64`. Lượt đầu đạt 2.346,8 QPS, p99 16,31 ms, recall@10 trên tập sống 0,9512, 0 lỗi và 0 ghost hit. p99 insert lag 0,124 s, p99 erasure lag 0,128 s, `write_ratio=0,996`. Cả sáu điều kiện đều đạt. [leaderboard.csv](../results/leaderboard.csv), dòng 2 · [race-attempts.csv](../results/race-attempts.csv), dòng 2 · [JSON race](../results/race-hv2a202603766-qd-int8-20261207-205716.json), `load`, `writes`, `ghost_hits`, `recall_after_churn_exact`, `checks`, `score`

1. Ramp của `pg-hnsw ef_search=40` đã đạt p99 23,90 ms ở 16 client chỉ đọc, chỉ còn 1,10 ms dưới trần, nên ưu tiên thử một engine còn biên độ trễ trong sweep. [ramp.csv](../results/ramp.csv), dòng 13
2. Trong sweep tám client, tăng từ `ef=32` lên `ef=64` nâng recall Qdrant từ 0,9033 lên 0,9490 với p99 tăng từ 4,48 lên 4,71 ms, tạo thêm biên recall với chi phí nhỏ trong phép đo. [sweep.csv](../results/sweep.csv), dòng 19–20
3. Trong churn, `ef=64` đạt 2.906,3 QPS ở 11,42 ms p99, còn `ef=128` đạt 2.255,2 QPS ở 16,02 ms p99, và recall trên tập sống của cả hai đều vượt ngưỡng ở mức 0,9513 và 0,9709. [Churn ef=64](../results/churn-qd-int8-20261207-204124.json) · [Churn ef=128](../results/churn-qd-int8-20261207-204257.json), `load`, `recall_after_churn_exact`

   - **Tải giống nhau.** Với `qd-int8 ef=64`, cả hai gọi `churn_run` với cùng các tham số của `RACE`, gồm 16 client, 60 giây, 50 insert/s và 4 lượt xoá khách/s. [lab.py:45](../lab.py#L45) · [lab.py:225–255](../lab.py#L225-L255)
   - **Dao động trong lượt.** Theo `timeline_p99` từng cửa sổ 5 giây, churn đạt 2.293,8–3.686,0 QPS và p99 8,47–21,60 ms, còn race đạt 1.717,8–3.040,8 QPS và p99 9,96–24,48 ms. [JSON churn](../results/churn-qd-int8-20261207-204124.json#L59) · [JSON race](../results/race-hv2a202603766-qd-int8-20261207-205716.json#L59)
   - **Kết luận.** QPS toàn lượt của race thấp hơn 19,3% dù tải giống nhau. Cả hai bắt đầu với `live_rows=95000`, nhưng `indexed` báo 95.000 ở churn và 97.083 ở race. Hai lượt đo chưa đủ để xác định bộ đếm này liên quan thế nào đến chênh lệch QPS. [JSON churn](../results/churn-qd-int8-20261207-204124.json#L43) · [JSON race](../results/race-hv2a202603766-qd-int8-20261207-205716.json#L43)
4. Cả hai lượt churn có p99 insert lag khoảng 0,101 s và 0 ghost hit, nên chọn `ef=64` dựa trên lợi thế QPS và độ trễ đã đo dưới tải hỗn hợp. [Churn ef=64](../results/churn-qd-int8-20261207-204124.json) · [Churn ef=128](../results/churn-qd-int8-20261207-204257.json), `writes.insert_lag`, `ghost_hits`
5. Thử nghiệm chi nhánh giữ fill 1 và 0 dòng lạ cho Qdrant ở nhánh khoảng 1%, nên xem xét engine này cho pilot có filter bắt buộc và đo riêng luồng có lọc dưới tải. [branch.csv](../results/branch.csv), dòng 15

## Phần E: Memo kiến trúc cho hội đồng rủi ro

**Đề xuất.** Giữ Postgres làm nguồn hồ sơ chuẩn và dùng Qdrant làm chỉ mục tra cứu phục vụ pilot.

1. **Số đo.** Race tại `ef=64` đạt 16,31 ms p99, 2.346,8 QPS, recall 0,9512. Qdrant có fill 1 ở nhánh 1,04%. PaySim cho catch@1% 0,8915 với exact. Đây là mốc đối chiếu để đo catch của Qdrant trên tập giao dịch theo thời gian trước khi đưa vào quyết định. [leaderboard.csv](../results/leaderboard.csv), dòng 2 · [branch.csv](../results/branch.csv), dòng 15 · [fraud.csv](../results/fraud.csv), dòng 2
2. **Cô lập chi nhánh.** Dịch vụ tra cứu tự gắn filter từ danh tính đã xác thực. Postgres dùng RLS và role theo đặc quyền tối thiểu. Lab đã kiểm tra pool, view, hàm và role ETL. Kiểm thử thêm đường gọi thiếu claim và quyền truy cập thẳng Qdrant. [Kết quả leak](../results/leak-20261207-203005.json)
3. **Dữ liệu và quyền xoá.** Lịch sử giao dịch là dữ liệu nhạy cảm theo NĐ 356/2025, Điều 4 khoản 1 điểm k và khoản 2. Quyền yêu cầu xoá theo Luật 91/2025, Điều 4 khoản 1 điểm d và Điều 14. Dùng lineage từ `customer_id` để xoá các vector liên quan. Race đo p99 0,128 s cho bước xoá kỹ thuật. NĐ 356 Điều 5 khoản 4 quy định phản hồi trong 2 ngày làm việc và thực hiện thông thường trong 20 ngày. VACUUM hoặc optimizer thu hồi vùng lưu trữ. Quy trình vẫn cần kiểm soát khôi phục trái phép, kể cả qua bản sao lưu, theo Điều 14 khoản 3. Khi có căn cứ lưu giữ theo Điều 14 khoản 2 và Điều 19, hồ sơ được lưu trong kho tách quyền và gỡ khỏi chỉ mục phục vụ nếu không còn mục đích tra cứu hợp lệ. [JSON race](../results/race-hv2a202603766-qd-int8-20261207-205716.json), `writes.erasure_lag` · [Ghi chú pháp lý](../docs/LEGAL_NOTES.md)
4. **Vận hành.** Theo bản TT 09/2020 được tóm tắt trong lab, luồng thẻ 24/7 không chấp nhận ngừng ngoài kế hoạch có căn cứ xếp tối thiểu cấp 3 theo Điều 5 khoản 4 điểm c. Đánh giá cấp cao hơn theo tiêu chí khách hàng và thành phần. Xử lý vector giao dịch còn liên kết được với khách hàng như thông tin cá nhân, xếp hạn chế tiếp cận nội bộ và mã hoá bản lưu theo Điều 4, 8. Với Qdrant, bổ sung sao lưu tự động, thử khôi phục, log tập trung và tài khoản dịch vụ riêng có người chịu trách nhiệm, quyền tối thiểu, theo Điều 20, 22, 26, 28, 30. Phạm vi ghi chú chưa xác minh các sửa đổi sau năm 2020. [Ghi chú pháp lý](../docs/LEGAL_NOTES.md)
5. **Rollback.** Nếu lỗi SLO hoặc cô lập, tắt tín hiệu Qdrant qua cờ cấu hình, trở về luồng chấm điểm đã kiểm thử và tiếp tục xử lý yêu cầu xoá. Mục tiêu chuyển luồng trong 15 phút, cần xác nhận bằng diễn tập.
6. **Giới hạn của bằng chứng.** Đã gặp lỗi `localhost`/IPv6 ở PostgreSQL và dùng `PGHOSTADDR=127.0.0.1`. Máy từng thiếu RAM. CPU ghim là luồng logic SMT và load generator dùng chung máy. Cohere là proxy ANN. Closed loop tự giảm tốc khi hệ thống chậm, nên cần đo open loop trước khi suy ra công suất vận hành. [ramp.csv](../results/ramp.csv), dòng 2–8 · [GUIDE §2.6](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

## Ghi chú dùng AI

Sử dụng Claude code để hỗ trợ giải thích số liệu, gợi ý đề xuất ứng viên hợp lí, và hỗ trợ đọc kết luận đúng và hiệu quả hơn.
