# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyen Tien Cuong (theo tên repo) · MSSV: 2A202603425 · Mã học viên (`--team`): hv2A202603425

Máy đo: Intel Core i5-11300H @ 3.10 GHz, 4 lõi vật lý / 8 luồng logic, RAM khoảng 16 GiB, Windows 11 Home Single Language; `compose.yaml` (container PostgreSQL ghim CPU 0–3, Qdrant ghim CPU 4–7; load generator chạy cùng máy). Thông tin môi trường đọc từ Windows CIM và Docker inspect. Khi đo, các container khác được dừng (`p091-local-demo-pg` ở trạng thái Exited); các lệnh PostgreSQL dùng `$env:PGHOSTADDR = "127.0.0.1"`.

Quy ước: mọi số đo đều có trong `results/`, kèm đường dẫn tệp và mốc dòng/thời điểm.

---

## Phần A: ngân sách SLO

**A1.** Phân bổ ngân sách 100 ms cho luồng phê duyệt thẻ (ước lượng thiết kế, cần đo kiểm lại từng thành phần trên hệ thống thực):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Vai trò và lý do |
|---|---:|---|
| Mạng và API gateway | 15 | Nhận request từ mạng thẻ, xác thực TLS/JWT và trả phản hồi |
| Rule engine | 15 | Kiểm tra hạn mức, velocity, danh sách chặn/cho phép |
| Model | 30 | Suy luận mô hình chấm điểm rủi ro theo thời gian thực |
| Tra vector | 25 | Ngân sách p99 tìm top-k hàng xóm gần nhất (theo đề bài) |
| Ghi log | 10 | Ghi nhận quyết định và audit trail phục vụ đối soát |
| Dự phòng | 5 | Đệm dao động hàng đợi và jitter giữa các bước |
| **Tổng** | **100** | Đích đầu cuối cho toàn luồng |

Sau khi trừ ~75 ms cho mạng/gateway, rule engine, model, ghi log và phần dự phòng, bước tra vector chỉ còn tối đa **25 ms**. Đặt SLO trên **p99** thay vì trung bình vì ở mức 2 000 TPS, trung bình đẹp (ví dụ 5 ms) vẫn che khuất 1% đuôi chậm (= 20 giao dịch/giây) bị quá hạn 100 ms; khi quá hạn, hệ thống buộc phải fallback sang giám sát bất đồng bộ để không chặn thẻ khách hàng, khiến gian lận lọt qua trước khi bị phát hiện. Ngoài ra, cộng các p99 thành phần chỉ là cận phân bổ khi thiết kế, không đồng nghĩa p99 đầu cuối bằng đúng tổng đó nên vẫn phải đo kiểm đầu cuối.

**A2.** Trên PaySim (~70 000 dòng ký ức × 10 chiều, 1 client), kNN chính xác không dùng index (`results/fraud.csv`, dòng `index=none`, `ts=2026-12-07 16:52:00`) cho **p50 = 17.007 ms** và **p99 = 48.824 ms**. Ngay ở quy mô 70 000 dòng này, **ANN đã bắt buộc** vì `p99 = 48.824 ms` vượt ngưỡng `25 ms` gần 2 lần. Với độ phức tạp quét tuần tự $O(N)$, nếu nhân tuyến tính theo số dòng (giữ nguyên 10 chiều và 1 CPU/truy vấn), exact search chỉ giữ được `p99 ≤ 25 ms` tới khoảng **~35 000–40 000 dòng**; ở **1 triệu dòng** (~14×) p50 ước tính lên ~240 ms và p99 ~700 ms; ở **10–100 triệu dòng** thời gian tăng lên hàng giây đến hàng chục giây trên một truy vấn, hoàn toàn phá vỡ luồng phê duyệt.

**A3.** Số đo `ramp` trên Cohere 100K với `pg-hnsw` (`ef_search=40`) sạch lỗi (`errors=0` từ `conc=1..32`, `results/ramp.csv`, các dòng `2026-12-07 23:17:16`–`23:18:37`, minh họa ở `results/ramp.png`):

| `conc` | QPS | `mean_ms` | `p99_ms` | `littles_L` (`L=X*R`) | `server_cores` | `errors` |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 357.0 | 2.8 | 10.96 | 1.0 | 0.77 | 0 |
| 2 | 784.2 | 2.55 | 6.25 | 2.0 | 1.53 | 0 |
| 4 | 982.6 | 4.07 | 15.68 | 4.0 | 2.8 | 0 |
| 8 | 1152.0 | 6.95 | 29.86 | 8.01 | 3.52 | 0 |
| 16 | 836.4 | 19.15 | 90.21 | 16.02 | 3.53 | 0 |
| 32 | 865.8 | 37.1 | 167.82 | 32.12 | 3.8 | 0 |
| 64 | 1018.7 | 57.94 | 326.68 | 59.02 | 3.87 | 64 |

- **Đầu gối và định luật Little:** Từ `conc=1` đến `conc=4`, QPS tăng mạnh (`357.0 → 982.6`) trong khi `p99` giữ ở `15.68 ms` (`≤ 25 ms`). Từ `conc=4` sang `conc=8`, CPU server tăng từ `2.8` lên `3.52` lõi (tiệm cận trần 4 lõi vật lý trên host), `p99` vượt ngưỡng lên `29.86 ms` dù QPS đạt đỉnh `1152.0`. Sau `conc=8` (`16, 32`), QPS tụt/đi ngang (`836.4–865.8`) còn `p99` tăng vọt (`90.21–167.82 ms`). Vậy **đầu gối nằm tại `conc = 4–8`**. Kiểm định luật Little (`L = X * R`): ở toàn bộ vùng `errors=0` (`conc = 1, 2, 4, 8, 16, 32`), cột `littles_L` bằng `1.0, 2.0, 4.0, 8.01, 16.02, 32.12`, khớp `conc` sai khác < 0,4%. Ở `conc=64`, `errors=64` do một số client vào trễ cửa sổ đo nên `L=59.02 < 64`.
- **Số replica cho 2 000 TPS:** Điểm đo cuối cùng còn giữ `p99 ≤ 25 ms` là `conc=4` (`982.6 QPS`, `p99=15.68 ms`). Số replica tối thiểu cần có là $\lceil 2000 / 982.6 \rceil = \mathbf{3\ \text{replica}}$; trong thực tế nên chạy **4 replica** để dự phòng N+1, tải ghi đồng thời và hiện tượng đuôi open-loop.

---

## Phần B: index và đánh đổi

**B1.** Bảng tổng hợp các cấu hình đã đo trên Cohere 100K (`results/sweep.csv`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` nhỏ nhất đạt recall ≥ 0,90 | recall | QPS (`c=8`) | `p99` (ms) | `errors` |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| `pg-hnsw` | mặc định | 181.6 | 371.1 | — | `ef_search=20` | 0.9013 | 1353.0 | 20.39 | 0 |
| `pg-hnsw` (lượt 2) | mặc định | 231.2 | 371.1 | 976.7 | `ef_search=20` | 0.9131 | 1794.5 | 16.82 | 0 |
| `pg-halfvec` | mặc định | 166.3 | 185.6 | 1050.6 | `ef_search=20` | 0.9057 | 979.0 | 22.02 | 6 |
| `pg-vchordrq` | mặc định | 19.2 | 394.4 | 904.4 | `probes=10` | 0.9085 | 457.5 | 38.07 | 8 |
| `qd-int8` | mặc định | 15.3 | 755.0 | 494.9 | `ef=32` | 0.9007 | 568.9 | 37.54 | 8 |

Nguồn trong `results/sweep.csv`: `pg-hnsw` dòng `2026-12-07 17:29:25` và `23:15:51`; `pg-halfvec` dòng `2026-12-08 00:37:04` (ở `ef_search=25` đạt `recall=0.9237`, `p99_1c=11.87 ms`, `qps=301.9` khi host bị nhiễu CPU); `pg-vchordrq` dòng `2026-12-07 17:32:11`; `qd-int8` dòng `17:34:57`. Các lượt `pg-vchordrq`, `qd-int8` và `pg-halfvec` có `errors=6..8` (`client ready after the measurement window started` trên Windows khi nạp tiến trình trong cửa sổ warm 3 s).

- **VectorChord so với HNSW:** `pg-vchordrq` build nhanh hơn `pg-hnsw` **~9,5 lần** (`19.2 s` so với `181.6 s`) nhờ phân cụm k-means song song và lượng tử hoá RaBitQ thay vì dựng đồ thị nhiều tầng từng nút một. Đổi lại, tại `recall ≥ 0,90`, `pg-vchordrq` tốn hơn **~2–3× QPS** (`457.5` so với `1353.0–1794.5 QPS`) và `p99` cao hơn (`38.07 ms` so với `16.82–20.39 ms`) vì mỗi truy vấn phải quét `probes=10` cụm đảo ngược trên mã RaBitQ rồi tính lại khoảng cách chính xác.
- **`pg-halfvec` so với `pg-hnsw`:** Lưu mỗi chiều bằng float16 (2 byte thay vì 4 byte) giúp dung lượng index giảm **đúng 50%** (`185.6 MB` so với `371.1 MB`). Khi kích thước index giảm một nửa, băng thông đọc trang nhớ và tỉ lệ trúng cache CPU cải thiện rõ rệt, đặc biệt dưới tải hỗn hợp đọc/ghi đồng thời (trong dượt `churn`, `pg-halfvec` `ef_search=20` đạt `2057.2 QPS`, `insert_lag_p99_s=1.14 s` so với `1351.5 QPS`, `36.143 s` của `pg-hnsw`).

**B2.** Ba lần đo liên tiếp sạch lỗi (`errors=0`) của `pg-hnsw` mặc định tại `ef_search=20`, 8 clients (`results/sweep.csv`, các dòng `2026-12-07 23:15:51`, `23:18:52`, `23:19:07`):

| Thời điểm | QPS | recall | p99 (ms) | errors |
|---|---:|---:|---:|---:|
| 2026-12-07 23:15:51 | 1794.5 | 0.9131 | 16.82 | 0 |
| 2026-12-07 23:18:52 | 1728.2 | 0.9131 | 18.88 | 0 |
| 2026-12-07 23:19:07 | 891.4 | 0.9131 | 41.82 | 0 |

(Ở lượt lặp trước đó với `ef_search=40` tại `23:04:45–23:07:03`, QPS là `783.1 / 609.5 / 720.5` nhưng 2/3 lượt có `errors=8`.) Trên cùng một index đã build, `recall` hoàn toàn tất định (dao động **0**), còn QPS/p99 dao động mạnh theo tải nền trên laptop 4 lõi: giữa 2 lượt ổn định (`23:15:51` và `23:18:52`) chênh QPS khoảng **3,7%** (`1794.5` vs `1728.2`), nhưng khi CPU host bị tranh chấp (`23:19:07`) QPS sụt tới **~50%** (`891.4`) và `p99` tăng gấp đôi (`41.82 ms`). Vì vậy, chênh lệch QPS nhỏ hơn **~15–20%** (hoặc nằm trong biên độ dao động đo được) không đáng tin để kết luận cấu hình này nhanh hơn cấu hình kia; cần lặp lại nhiều lần với `errors=0` và quan sát `server_cores`.

**B3.** Bảng PaySim (`results/fraud.csv`, ngày `2026-12-07`; chọn các dòng đại diện):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | mặc định; exact; 16:52:00 | 1.0 | 1.0 | 0.8915 | 0.9796 | 48.824 |
| hnsw | m=16,ef_construction=64; ef_search=5; 21:58:23 | 0.4907 | 0.5005 | 0.8774 | 0.9679 | 2.924 |
| hnsw | m=16,ef_construction=64; ef_search=40; 21:59:01 | 0.9843 | 1.0 | 0.8871 | 0.9792 | 3.156 |
| hnsw | m=4,ef_construction=16; ef_search=5; 22:01:00 | 0.4509 | 0.5004 | 0.8471 | 0.9601 | 9.688 |
| hnsw | m=4,ef_construction=16; ef_search=5; 22:02:33 | 0.4262 | 0.5003 | 0.8615 | 0.9523 | 7.084 |
| ivfflat | lists=265; ivfflat.probes=1; 22:03:47 | 0.8716 | 0.9998 | 0.8884 | 0.9777 | 9.732 |
| ivfflat | lists=265; ivfflat.probes=4; 22:04:26 | 0.9985 | 1.0 | 0.8913 | 0.9796 | 8.604 |

- **B3a.** Cấu hình có `fill < 1` là mọi lượt `hnsw` với `hnsw.ef_search=5` (`fill = 0.5003–0.5006` trên cả `m=16` và `m=4`, tức trung bình chỉ trả ~5 trên `k=10` hàng xóm) và `ivfflat` với `lists=265, probes=1` (`fill = 0.9998`). Nguyên nhân: `hnsw.ef_search` giới hạn kích thước hàng đợi ứng viên động khi duyệt đồ thị HNSW (`5 < k=10` nên không thể nhả đủ 10 kết quả); với `ivfflat probes=1`, một số cụm chỉ có dưới 10 bản ghi. Truy vấn SQL **không hề phát sinh exception**. Trên production phải theo dõi metric **`fill_rate = số_hàng_trả_về / k`** (và tỉ lệ truy vấn thiếu hàng xóm `returned_rows < k`) thay vì chỉ bắt lỗi HTTP/SQL.
- **B3b.** Trong `results/fraud.csv`: `m=16,ef_construction=64` tại `ef_search=5` (3 lần build: `17:51:47, 21:56:23, 21:58:23`) cho `recall = 0.4762–0.4907`, `catch@1% = 0.8758–0.8860` (chỉ giảm `0.0055–0.0157` so với exact `0.8915`). Trong khi đó, `m=4,ef_construction=16` tại `ef_search=5` (2 lần build: `22:01:00, 22:02:33`) cho `recall = 0.4262–0.4509` và `catch@1% = 0.8471–0.8615` (giảm `0.0300–0.0444`, lớn hơn độ lệch ngẫu nhiên giữa các lần build là `~0.0144`), và ngay cả khi nâng `ef_search=10..40` ở lần build 2 (`22:02:47–22:03:11`) thì `catch@1%` vẫn chỉ ở `0.8599–0.8752`. Lý do: hàm chấm điểm gian lận gán trọng số $1 / (\text{distance} + 0.001)$, nên 1–2 hàng xóm thật gần nhất quyết định hầu hết điểm số. `m=16, ef_search=5` tuy cắt bớt danh sách còn 5 nút nhưng đồ thị đủ dày nên vẫn tìm đúng các hàng xóm sát nhất; ngược lại `m=4, ef_construction=16` tạo đồ thị thưa, dễ kẹt ở cực tiểu cục bộ và bỏ sót chính các hàng xóm gần nhất. **Kết luận:** Cần đặt SLO cho **cả hai** (`recall@k` bảo vệ chất lượng tìm kiếm kỹ thuật và `catch@1% FPR` bảo vệ hiệu quả bắt gian lận nghiệp vụ dưới trần báo nhầm).
- **B3c.** Tại 70K dòng, exact có `p99 = 48.824 ms` (vượt ngân sách 25 ms), còn `hnsw` (`m=16, ef_search=40`) đạt `p99 = 3.156 ms` (~15× nhanh hơn) với `catch@1% = 0.8871` (gần như tương đương `0.8915`). Ở quy mô **100 triệu giao dịch** (~1 400×), exact scan tuần tự phải đọc hàng chục GB vector mỗi truy vấn khiến độ trễ tăng lên hàng chục giây; ANN thu hẹp không gian tìm kiếm xuống logarit nên mới giữ được ngưỡng mili-giây.
- **B3d.** Gian lận PaySim trôi mạnh theo tuần (tỉ lệ và mẫu gian lận tăng ở các tuần sau). Nếu hồ sơ gian lận trong bộ nhớ bị "già" không cập nhật ca mới nhất, các hàng xóm gần nhất chỉ phản ánh mẫu cũ nên `catch@1%` tụt âm thầm dù `recall@k` vẫn cao. Điều này dẫn thẳng tới ràng buộc độ tươi `insert_lag_p99_s ≤ 2 s` ở Phần D (và yêu cầu train lại tâm cụm định kỳ nếu dùng IVF).

---

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, lượt `2026-12-07 22:07:59–22:08:42`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | post-filter | 0.392 | 0.3777 | 5.235 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9423 | 4.567 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.948 | 3.644 | 0 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 22.205 | 0 | btree bitmap + sort |
| 1 (9.78%) | rls | 0.392 | 0.3777 | 8.048 | 0 | HNSW index scan |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9423 | 17.53 | 0 | HNSW index scan |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 8.544 | 0 | filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors |
| 18 (1.04%) | post-filter | 0.046 | 0.045 | 2.948 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.0 | 0.929 | 17.318 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.9617 | 21.858 | 0 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 39.23 | 0 | btree bitmap + sort |
| 18 (1.04%) | rls | 0.046 | 0.045 | 41.218 | 0 | HNSW index scan |
| 18 (1.04%) | rls-iterative | 1.0 | 0.929 | 213.149 | 0 | HNSW index scan |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 106.431 | 0 | payload exact: 1864 points match, full_scan_threshold ~2560 vectors |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 3.875 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 3.579 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 3.059 | 0 | btree bitmap + sort |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 2.449 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls | 1.0 | 1.0 | 7.991 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 25.651 | 0 | btree bitmap + sort |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 7.21 | 0 | payload exact: 358 points match, full_scan_threshold ~2560 vectors |

- **C1.** Số ứng viên cùng chi nhánh kỳ vọng sau lọc là `ef_search × share`, suy ra fill kỳ vọng = `min(ef_search × share / k, 1)`. Với `ef=40, k=10` và `share` lần lượt `0.0978 / 0.0104 / 0.002`, fill kỳ vọng là **0.3912 / 0.0416 / 0.008**, khớp sát `post-filter` và `rls` đo được ở hai nhánh đầu (**0.392 / 0.046**). Riêng nhánh 95 (`0.20%`, ~358 dòng), planner đổi sang `btree bitmap + sort` (quét exact theo `branch_id`) nên `fill = 1.0`. Tại chi nhánh 1% (`fill = 0.046`), giao dịch viên trung bình chỉ thấy **0,46 kết quả/truy vấn** (hầu hết truy vấn trả danh sách rỗng hoặc 1–2 dòng dù dữ liệu chi nhánh có 1 864 dòng). Vì vậy một kiểm thử chỉ đếm `foreign_rows = 0` sẽ vẫn báo "đạt" ngay cả khi hệ thống hỏng hoàn toàn (trả về 0 dòng luôn cho `foreign_rows = 0`).
- **C2.** Ở chi nhánh 95 (`share=0.002`), planner ước lượng chi phí đọc ~358 dòng qua btree rẻ hơn duyệt đồ thị HNSW và chuyển sang `btree bitmap + sort` (`recall=1.0`, `p99=3.875 ms` ở `post-filter`; `2.449 ms` ở `exact-btree`). Ở chi nhánh 1 (`share=0.0978`, ~17 605 dòng), `exact-btree` tốn `22.205 ms` (sát trần 25 ms), còn `iterative-strict` đạt `4.567 ms` với `recall=0.9423`. **Luật chọn đường đề xuất:** dưới ngưỡng ~2 000–3 000 vector khớp bộ lọc (hoặc `share ≲ 1,5%` ở quy mô 180K) dùng exact qua B-tree; trên ngưỡng đó dùng HNSW iterative scan.
- **C3.** `iterative-strict` giữ đúng thứ tự khoảng cách khi mở rộng quét đồ thị nên không cần bước sắp xếp lại, nhưng tốn công kiểm soát thứ tự chặt; `iterative-relaxed` nới lỏng ràng buộc thứ tự trong lúc duyệt để mở rộng nhanh hơn và lấy nhiều ứng viên hơn (`branch.csv`: ở nhánh 1 đạt `p99=3.644 ms`, `recall=0.948` so với `4.567 ms`, `0.9423` của `strict`; ở nhánh 18 đạt `recall=0.9617` so với `0.929`, dù `p99` mẫu 1 client cao hơn nhẹ `21.858 ms` vs `17.318 ms`). Vì `relaxed_order` có thể trả các hàng hơi lệch thứ tự khoảng cách, truy vấn bắt buộc phải bọc kết quả trong `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0` (`+ 0` để tránh planner Postgres 17+ bỏ qua `SORT`); nếu quên sắp xếp lại, kết quả top-k và trọng số theo thứ hạng/khoảng cách sẽ bị sai.
- **C4.** Kết quả `leak` (`results/leak-20261207-220848.json`; cả 8 phép thử đều `pass=true`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  **Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):**
  1. *Connection pool:* chỉ dùng `SET LOCAL` (hoặc `set_config(..., true)`) bên trong transaction và cấu hình pool `DISCARD ALL`/`RESET` khi trả kết nối; **CI test:** dùng 1 kết nối qua pool, tx1 `SET` chi nhánh A, tx2 không `SET` và truy vấn dưới role `analyst`, assert `count(*) = 0`.
  2. *View thường:* luôn tạo view với `WITH (security_invoker = true)`; **CI test:** kiểm tra mọi view trên bảng nhạy cảm trong `pg_class.reloptions` đều có `security_invoker=true` và chạy `SELECT` dưới `analyst` assert `foreign_rows = 0`.
  3. *Hàm `SECURITY DEFINER`:* đổi sang `SECURITY INVOKER` (mặc định) hoặc bắt buộc lọc theo `app.branch_id` bên trong hàm nếu phải nâng quyền; **CI test:** kiểm tra `pg_proc.prosecdef = false` với các hàm truy vấn bảng giao dịch và gọi thử dưới `analyst` ở 2 chi nhánh assert `foreign_rows = 0`.
  4. *Role `BYPASSRLS` / superuser:* ứng dụng tuyệt đối dùng role `NOBYPASSRLS` (`analyst`), chỉ cấp `BYPASSRLS` cho role ETL riêng được audit; **CI test:** truy vấn `pg_roles WHERE rolbypassrls OR rolsuper`, assert tập kết quả khớp đúng allowlist đã phê duyệt.
- **C5.** Trong `results/branch.csv`, Qdrant chạy `filtered HNSW` ở nhánh 1 (`17 605` điểm > ngưỡng `full_scan_threshold ~2 560` vector, tương ứng `QD_FULL_SCAN_KB = 100` trong `vlab/txstore.py`), và chuyển sang `payload-index exact` ở nhánh 18 (`1 864` điểm) và nhánh 95 (`358` điểm) — khớp hoàn toàn với luật chọn đường theo kích thước tập con ở C2. Vì Qdrant không có RLS, bắt buộc phải đặt **API gateway / dịch vụ trung gian** trích `branch_id` từ danh tính đã xác thực (JWT/OAuth claim) và tự động gắn `Filter(branch_id)` vào mọi truy vấn, chặn truy cập mạng trực tiếp vào cổng Qdrant; cái giá là tăng thêm một lớp dịch vụ phải vận hành, duy trì và kiểm thử bảo mật.

---

## Phần D: cuộc đua giờ cao điểm

- **Lượt leaderboard tốt nhất:** `results/leaderboard.csv` dòng `2026-12-08 00:41:22` (`results/race-hv2A202603425-pg-halfvec-20261208-004122.json`), cấu hình `engine=pg-halfvec`, `build=""` (mặc định `m=16,ef_construction=64`), `params="ef_search=25"` (`team=hv2A202603425`, đã dùng 2/3 lượt trong `results/race-attempts.csv`, giữ lại 1 lượt dự phòng):
  - `qps = 735.3`, `p99_ms = 72.8`, `recall = 0.921`, `ghosts = 0`, `slo_met = False` (`failed = "p99,no_errors,fresh"`, `score = 0.0` trên laptop 4 lõi đang chạy các tác vụ nền).
- **`insert_lag_p99_s`: `8.651` s · `erasure_lag_p99_s`: `8.441` s · `write_ratio`: `0.979`** (trước đó trong lượt dượt `results/churn-pg-halfvec-20261208-001026.json` cùng index `pg-halfvec` mặc định ở `ef_search=20`, máy đạt `2057.2 QPS`, `p99=26.19 ms`, `errors=0`, `insert_lag_p99_s=1.14 s`, `erasure_lag_p99_s=1.084 s`, `write_ratio=0.996`).

**Năm câu giải thích cấu hình chọn (`pg-halfvec`, mặc định `m=16, ef_construction=64`, `ef_search=25`):**
1. Phần A3 chỉ ra máy 4 lõi bão hoà sau đầu gối `conc=4–8` (ở `16` client, `pg-hnsw ef_search=40` trong `results/ramp.csv` tụt còn `836.4 QPS` và `p99=90.21 ms`), nên cuộc đua 16 client bắt buộc phải dùng cấu hình nhẹ hơn nhiều trên mỗi truy vấn và mỗi thao tác ghi.
2. Phần B1 và các lượt dượt `churn` chứng minh `pg-halfvec` nén float16 giảm đúng 50% dung lượng index (`185.6 MB` so với `371.1 MB` của `pg-hnsw`), nhờ đó ở `churn` `pg-halfvec` (`ef_search=20`) đạt `2057.2 QPS`, `insert_lag_p99=1.14 s` và `write_ratio=0.996` — vượt xa `pg-hnsw` (`1351.5 QPS`, `insert_lag_p99=36.143 s`, `write_ratio=0.785`).
3. Theo `results/sweep.csv`, `ef_search=25` trên `pg-halfvec` nâng `recall@10` lên `0.9237` (đạt `0.921` sau `churn` trong `race`), tạo biên an toàn ~2,1–2,4 điểm phần trăm trên ngưỡng `0.90` để tránh trượt ngẫu nhiên khi giảng viên build và race lại, đồng thời trong `fraud.csv` vùng `recall > 0.92` giữ `catch@1%` sát trần exact `0.8915`.
4. So với tăng `m` và `ef_construction` (`pg-halfvec` `m=24, ef_construction=80` làm `insert_lag_p99` tăng vọt lên `47.481 s` và `write_ratio` tụt còn `0.586` trong `churn-pg-halfvec-20261208-002813.json`), giữ `m=16, ef_construction=64` cân bằng chi phí chèn đồ thị dưới tải `+50 insert/s` và `4 khách xoá/s`.
5. So với `pg-vchordrq` (`p99=109.06 ms`, `insert_lag_p99=2.067 s` ở `churn`) và các cấu hình Qdrant (`qd-int8`, `qd-turbo` bị `errors=8..16` với thông báo `"client ready after the measurement window started"` trên Windows và vẫn có `p99=106.55–109.71 ms`), `pg-halfvec` có tiềm năng cao nhất đạt đủ 6 điều kiện SLO trên máy chấm sạch 8 lõi đồng thời giữ cô lập RLS gốc của PostgreSQL ở Phần C.

---

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Kính gửi:** Hội đồng Rủi ro · **Đề xuất:** **PostgreSQL + pgvector (`halfvec`)** trên Postgres sẵn có (không tách hệ thống vector thứ hai ở giai đoạn hiện tại; xem xét bổ sung Qdrant/DiskANN chỉ khi quy mô vượt RAM).

1. **Số đo (trên máy 4 lõi):** Với `pg-halfvec` (`m=16, ef_construction=64`, `ef_search=25`), `sweep.csv` ghi nhận `recall@10 = 0.9237`, `p99(1c) = 11.87 ms`, dung lượng index `185.6 MB` (giảm 50% so với `pg-hnsw` `371.1 MB`); trong `churn` (`ef_search=20`) đạt `2057.2 QPS`, `p99 = 26.19 ms`, `insert_lag_p99 = 1.14 s`; trong `race` (`ef_search=25`, bị nghẽn CPU host) đạt `735.3 QPS`, `p99 = 72.8 ms`, `recall = 0.921`, `ghosts = 0`. Tỉ lệ bắt gian lận `catch@1%` ở ngưỡng `recall > 0.94` của `pgvector HNSW` (`fraud.csv`, `ef_search=40`) đạt `0.8871` so với exact `0.8915`. Khi lọc chi nhánh 1% (`branch.csv`), `post-filter`/`rls` tụt còn `fill = 0.046` nên bắt buộc bật `iterative_scan` (`fill = 1.0`, `recall = 0.929–0.9617`) hoặc định tuyến B-tree exact với chi nhánh nhỏ.
2. **Cô lập chi nhánh:** Áp dụng Postgres **RLS + `FORCE ROW LEVEL SECURITY`** với policy fail-closed theo `app.branch_id`, kết nối ứng dụng dùng role `NOBYPASSRLS` (`analyst`) và `SET LOCAL` trong từng transaction. Đã kiểm thử 8 kịch bản (`leak-20261207-220848.json`), chặn được rò rỉ qua connection pool, view owner và hàm `SECURITY DEFINER`. Rủi ro còn lại là lỗi cấu hình pool ở tầng ứng dụng, cấp nhầm quyền `BYPASSRLS`/superuser, hoặc quên đặt `security_invoker=true` ở migration sau — kiểm soát bằng checklist CI ở Phần C4.
3. **Dữ liệu nhạy cảm và quyền xoá:** Lưu ý **Nghị định 13/2023/NĐ-CP đã hết hiệu lực từ 01/01/2026** (Nghị định 356/2025/NĐ-CP, Điều 42); hệ thống tuân thủ **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** (Điều 38) và **Nghị định 356/2025/NĐ-CP**. Dữ liệu giao dịch và thông tin tài chính thuộc **dữ liệu nhạy cảm** (NĐ 356, Điều 4 khoản 1 điểm k và khoản 2; Luật 91, Điều 27 khoản 1), phải phân loại rủi ro AI, xác thực đa yếu tố, ghi log xử lý và báo sự cố lộ lọt trong 72 giờ (Luật 91 Điều 23 khoản 1, Điều 30; NĐ 356 Điều 8, Điều 9). Không mặc định embedding đã khử nhận dạng (Luật 91, Điều 2 khoản 1 và Điều 12 khoản 1), nên vẫn xử lý là dữ liệu cá nhân và thực thi quyền xoá (Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1) bằng `DELETE` theo `customer_id` qua bảng lineage (`ghost_hits = 0`, `erasure_lag_p99 = 1.084 s` khi không nghẽn và `8.441 s` khi nghẽn — rất nhỏ so với hạn phản hồi 02 ngày làm việc và thực hiện 20 ngày ở **NĐ 356 Điều 5 khoản 4**, nên nút thắt nằm ở quy trình chứ không phải kỹ thuật). `DELETE` chỉ ẩn bản ghi khỏi truy vấn; dữ liệu chỉ mất khỏi page đĩa sau `VACUUM` (`maintenance_s ≈ 0.62–62 s`) và vẫn nằm trong bản sao lưu, do đó để đáp ứng xoá an toàn chống khôi phục trái phép (**Luật 91 Điều 14 khoản 3**) cần mã hoá lưu trữ kết hợp vòng đời huỷ khoá/xoay vòng backup. Khi áp dụng ngoại lệ phòng, chống tội phạm hoặc lưu giữ theo luật chuyên ngành (**Luật 91 Điều 14 khoản 2, Điều 19 khoản 1 điểm b**), hệ thống vẫn **xoá vector khỏi bộ nhớ tra cứu nóng theo `customer_id`**, tách hồ sơ giao dịch cần giữ sang kho lưu trữ riêng hạn chế truy cập và thông báo cho khách hàng (**Điều 14 khoản 5**).
4. **Vận hành theo Thông tư 09/2020/TT-NHNN** *(cần xác minh thêm các thông tư sửa đổi sau năm 2020 trên văn bản chính thức)*: Bộ nhớ phê duyệt thẻ vận hành 24/7, không chấp nhận ngừng ngoài kế hoạch nên xếp tối thiểu **Cấp độ 3** (Điều 5 khoản 4 điểm c, khoản 7; nâng lên Cấp độ 4 nếu đạt từ 10 triệu khách hàng theo khoản 5 điểm b). Vector giao dịch chứa **thông tin cá nhân** (Điều 4 khoản 3) và xếp vào **thông tin bí mật** hạn chế tiếp cận của ngân hàng (Điều 4 khoản 4), nên bắt buộc **mã hoá khi tạo lập, trao đổi, lưu trữ** (Điều 8 khoản 3) và có phương án chống thất thoát dữ liệu (Điều 8 khoản 4). Vận hành tách môi trường prod/dev-test và kiểm soát hai lớp (Điều 20); sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục mỗi năm (Điều 22) và hệ thống dự phòng thay thế trong 4 giờ (Điều 49–52). Log hiệu năng và truy cập lưu tập trung 3 tháng trực tuyến, 1 năm sao lưu, đồng bộ thời gian, cấm quản trị viên sửa log của mình (Điều 26). Phân quyền tối thiểu theo từng chức năng (Điều 30 khoản 3), định danh tài khoản dịch vụ và giám sát tài khoản quản trị qua máy trung gian (Điều 28), có hồ sơ thiết kế, kiểm thử an toàn và phương án khôi phục trước thay đổi (Điều 37, 41, 42). Dùng chung Postgres tận dụng lại được toàn bộ hạ tầng backup, log và phân quyền này; nếu thêm Qdrant sau này phải nhân đôi toàn bộ các kiểm soát Cấp độ 3 cho cả Qdrant và kênh đồng bộ.
5. **Rollback:** Tích hợp tra vector sau feature flag và duy trì song song index cũ/mới (hoặc shadow mode trước khi bật điểm). Nếu `catch@1%` hoặc độ trễ suy giảm sau triển khai, tắt feature flag hoặc chuyển alias/tên index về bản cũ trong **dưới 1–5 phút** (đáp ứng Điều 41 TT 09/2020), luồng phê duyệt tiếp tục chạy rule engine + model hiện hữu.
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng, không phải giao dịch thật; (ii) Cohere 100K là vector văn bản 768 chiều chỉ làm proxy độ khó; (iii) phép đo dùng closed-loop nên đánh giá thấp đuôi độ trễ so với luồng open-loop thực tế (coordinated omission); (iv) 100K vector nằm gọn trong RAM (~1 GB) khác xa quy mô hàng trăm triệu bản ghi cần phân mảnh/ổ đĩa; (v) luồng ghi thử nghiệm cùng phân phối với tập gốc nên chưa đo được hiện tượng trôi tâm cụm dài hạn.

---

## Ghi chú dùng AI

- **Công cụ sử dụng:** Codex và Antigravity (trợ lý lập trình trong IDE).
- **Phạm vi hỗ trợ:** kiểm tra môi trường, chạy các lệnh `lab.py` (`build`, `sweep`, `churn`, `race`, `leaderboard`, `plot`, `labkit`), tổng hợp bảng số liệu từ `results/` và hỗ trợ biên tập trình bày báo cáo.
- **Quyết định do học viên tự chọn và tự kiểm chứng:** lựa chọn kiến trúc (`pg-halfvec` trên PostgreSQL), lựa chọn phân loại dữ liệu/cấp độ hệ thống/cơ chế ngoại lệ xoá trong Phần E theo `docs/LEGAL_NOTES.md`, và đối chiếu lại toàn bộ từng con số trong báo cáo với các tệp CSV/JSON trong `results/` cùng kết quả kiểm tra của `python -m labkit`.
