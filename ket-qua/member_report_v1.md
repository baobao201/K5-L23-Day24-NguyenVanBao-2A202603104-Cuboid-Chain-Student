# Báo cáo điểm yếu vòng 2 & so sánh V1 → V2 · Nhóm 004

- **Nguồn dữ liệu:** `ket-qua/audit_log_r2.csv` (`50` dòng trên `8/8` lượt Vòng 2 theo [schedule_r2.csv](schedule_r2.csv), nối tiếp mốc Vòng 1 `d119df6`), [audit_report_r2.json](audit_report_r2.json), [script_eval_r2.json](script_eval_r2.json) và 12 snapshot `r2_L{1..4}_{T,K1,K2}.csv`.

## 1. Lỗi theo tác giả ở Vòng 2

Bảng trích trực tiếp từ `scripts/audit_report.py` (`audit_report_r2.json`) đếm dòng nguồn `T` trong [audit_log_r2.csv](audit_log_r2.csv). Vòng 2 chỉ còn tinh chỉnh độ sát đáy (`E2`) và kích thước (`E3`), không phát sinh lỗi `E1`, `E4`, `E5`, `E6`, `E7`, `E8`.

| Tác giả | Lô | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng theo nhật ký |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BAO | L1 | 0 | 3 | 7 | 0 | 0 | 0 | 0 | 0 | 10 |
| KIEN | L2 | 0 | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 11 |
| KHANH | L3 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 16 |
| DIEP | L4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |

## 2. Lỗi còn lại sau lượt K1 ở Vòng 2

Bảng theo lịch `schedule_r2.csv` (`L1: KHANH→KIEN`, `L2: DIEP→KHANH`, `L3: BAO→DIEP`, `L4: KIEN→BAO`), đếm dòng lượt 3 nguồn `T`/`PL` ở cột bỏ lọt và nguồn `K1` ở cột gây thêm.

| K1 | Lô | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt theo nhật ký | Gây thêm (`K1`) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| KHANH | L1 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 5 | 1 (`#5350` `E2`) |
| DIEP | L2 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 4 | 0 |
| BAO | L3 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 0 |
| KIEN | L4 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 3 | 0 |

## 3. So sánh V1 → V2 và điểm đạt mục tiêu 7 điểm

Công thức theo rubric: `improvement = clip((v2 - v1) / (target - v1), 0, 1)`, đo theo đúng định nghĩa đã chốt ở `member_report_v0.md` cho từng thành viên trên `r1_L*_T` (V1) và `r2_L*_T` (V2). Với hai ca nhiễu `ground_z` nhân tạo (`s02f19 #5357` tán cây và `s03f13 #5530` tường chắn), bảng nêu rõ cả hai số liệu (loại nhiễu đã đối chiếu camera vs thô).

| Thành viên (Lô) | Chỉ số đo (theo `member_report_v0.md`) | V1 (`r1_L*_T`) | Mục tiêu V2 | V2 (`r2_L*_T`) | Bản chốt K2 (`r2_L*_K2`) | Điểm đạt mục tiêu |
|---|---|---:|---:|---:|---:|---:|
| **BAO** (`L1`) | Cờ `checks.py` / 10 hộp `≤50 m` & lệch đáy `>0,20 m` / 10 hộp | `7/70 = 1,00` (`5/70` thật) & `7/69 = 1,01` | `0/10` | `0/74` thật (`3/74 = 0,41` thô) & `0/72` thật (`1/73 = 0,14` thô) | `0/74` thật (`3` cờ nhiễu) & `0/73` thật | **`1,00`** thật (`0,86` thô) |
| **KIEN** (`L2`) | Hộp ma `E6` nguồn `PL` / 10 hộp & lệch đáy `>0,20 m` | `18/81 = 2,22` (`11/72 >0,20 m`) | `0/10` | `0/64 = 0,00` (`0/57 >0,20 m`) | `0/64 = 0,00` (`>0,10 m: 0/57`) | **`1,00`** |
| **KHANH** (`L3`) | Hộp đo được lệch đáy `> 0,20 m` / 10 hộp | `9/92 = 0,98` | `0/10` | `0/91 = 0,00` | `0/91 = 0,00` (`>0,10 m: 0/91`) | **`1,00`** |
| **DIEP** (`L4`) | Hộp đo được lệch đáy `> 0,10 m` / 10 hộp | `13/62 = 2,10` | `0/10` | `0/59 = 0,00` thật (`1/60 = 0,17` thô do `#5530`) | `0/59 = 0,00` thật (`1/60` thô) | **`1,00`** thật (`0,92` thô) |

## 4. Ba kết luận định lượng từ Vòng 1 → Vòng 2

1. **Triệt tiêu hoàn toàn các nhóm lỗi nghiêm trọng (`E1`, `E4`, `E5`, `E6`, `E7`, `E8`):** Từ **90 lỗi xác nhận** ở `audit_log_r1.csv` (`12 E1`, `2 E3`, `3 E4`, `10 E5`, `28 E6`, `1 E7`, `36 E8` tổng dòng audit R1 trừ 2 đề xuất giữ nguyên `#5320/#5339` → `90` dòng xác nhận), Vòng 2 giảm về `0` ca `E1/E4/E5/E6/E7/E8`; toàn bộ `50` dòng của `audit_log_r2.csv` chỉ là tinh chỉnh đáy `E2` (`36` ca) và kích thước `E3` (`14` ca).
2. **Lỗi lệch đáy thực trên toàn đội đạt `0/280` ở `r2_L{1..4}_K2.csv`:** Tỷ lệ hộp lệch đáy thật `> 0,20 m` giảm từ `26/295` (`8,8%`, hoặc `27/295` thô gồm `#4690`) ở bản tác giả V1 xuống **`0/280` (`0,0%`)**; ngay cả ở ngưỡng chặt `> 0,10 m` cũng giảm từ `87/295` (`29,5%`) xuống **`0/280` (`0,0%`)** ở bản chốt K2 (chỉ giữ `#5357` tán cây và `#5530` tường chắn).
3. **Cổng QC `checks.py` đưa cờ thực từ `6` về `0` ở bản chốt v1:** `4/4` phần việc đạt `0` cờ thật trên `r2_L{1..4}_K2.csv` (tổng cộng `304` cuboid trong `≤ 50 m`), chỉ giữ `5` cờ nhiễu có căn cứ camera (`#5350`, `#5357`, `#5238`, `#5530`).
