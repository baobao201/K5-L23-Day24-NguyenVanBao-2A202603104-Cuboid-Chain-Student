# Báo cáo Script Kiểm Lỗi (`checks.py`) · Day 24

- **Nhóm:** `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)
- **Script:** `ket-qua/checks.py`
- **Nguồn đo Vòng 1 (đủ 8/8 snapshot trên mốc `d119df6`):** `ket-qua/script_eval_r1.json` (`ket-qua/flags_eval_r1.csv`), chạy qua `scripts/script_eval.py --round 1 --schedule ket-qua/schedule.csv` đối chiếu với `ket-qua/audit_log_r1.csv`.
- **Nguồn đo Vòng 2 (đủ 8/8 snapshot):** `ket-qua/script_eval_r2.json` (`ket-qua/flags_eval_r2.csv`), chạy qua `scripts/script_eval.py --round 2 --schedule ket-qua/schedule_r2.csv` đối chiếu với `ket-qua/audit_log_r2.csv`.

---

## 1. Danh mục các luật trong `ket-qua/checks.py`

| STT | Tên hàm | Mã luật | Mã lỗi | Tác giả | Mô tả tiêu chí & ngưỡng |
|---:|---|---|---|---|---|
| 1 | `rule_day` | `R_DAY` | `E2` | Starter | Đáy hộp `z - h/2` lệch mặt đất `ground_z` quá `0,30 m` |
| 2 | `rule_size` | `R_SIZE` | `E3` | Starter | Kích thước `l, w, h` ngoài dải Bảng 4.3 `± 15%` |
| 3 | `rule_pts` | `R_PTS` | `E6` | Starter | Số điểm LiDAR bên trong hộp `< 5` |
| 4 | `rule_overlap` | `R_OVERLAP` | `E6` | `BAO` | Hai hộp gần nhau (`≤ 20 m`) có `BEV-IoU > 0,30` (nghi hộp trùng / hộp ma) |
| 5 | `rule_yaw_align` | `R_YAW_ALIGN` | `E1` | `KIEN` | Xe thân dài cô lập (`Car`/`Truck`/`Bus`, `l >= 1,4w`, `>= 15` điểm trên nền) có trục chính PCA cụm điểm lệch `yaw` hộp `> 30°` |
| 6 | `rule_ghost_ground` | `R_GHOST_GROUND` | `E6` | `KHANH` | Với hộp có điểm và ước lượng được nền, gắn cờ khi `< 5` điểm hoặc `< 15%` số điểm cao hơn nền `0,25 m` |
| 7 | `rule_center_offset` | `R_CENTER_OFFSET` | `E7` | `DIEP` | Hộp `occluded=0` có `>= 15` điểm trên nền `ground + 0,25 m`: gắn cờ khi tâm cụm điểm lệch ra xa LiDAR `radial_out > 0,35 m` hoặc lệch ngang tia `cross_ray > max(0,75 m; 0,28 × l)` |

---

## 2. Kết quả tổng hợp Vòng 1 vs Vòng 2 (`script_eval.py`)

> Quy ước báo cáo: luôn ghi kèm **tử số / mẫu số**. Khi mẫu số bằng `0`, giữ giá trị `null` và giải thích rõ nguyên nhân.

| Chỉ số | Vòng 1 (`script_eval_r1.json`, 8/8) | Vòng 2 (`script_eval_r2.json`, 8/8) | Ghi chú |
|---|---:|---:|---|
| Snapshot đã chạy | `8/8` (`r1_L{1..4}_{T,K1}.csv`) | `8/8` (`r2_L{1..4}_{T,K1}.csv`) | Đủ toàn bộ snapshot trước kiểm K1/K2 của cả 4 lô |
| Audit so được (`audit_so_duoc`) | `82` | `50` | R1: `92` dòng audit trừ `10` dòng `E5` chưa có `box_id`; R2: `50/50` có `box_id` |
| Audit ngoài mẫu (`audit_ngoai_mau`) | `E5: 10` | `{}` (`0`) | R1 có `10` ca thiếu vật (`E5`: `6` ở `L1`, `1` ở `L2`, `3` ở `L4`); R2 không bỏ sót `E5` mới |
| Tổng số cờ (`co`) | `15` | `11` | Giảm từ `15` xuống `11` ở R2; đa số cờ R2 là nhiễu PCA/cây/tường tái diễn |
| Số cờ khớp audit (`khop`) | `4` | `1` | R1 khớp `s02f19/4718`, `s03f35/4732`, `s05f41/p8`, `s03f21/5212`; R2 khớp `s01f52/5350` (`E2`) |
| **Recall** (`khop / audit_so_duoc`) | `4/82 = 0,049` | `1/50 = 0,020` | R1 đa số là `E8` che khuất (`36`) & `E6` bụi cây (`28`); R2 toàn bộ là tinh chỉnh `0,08–0,15 m` & size chặt |
| **Precision tối thiểu** (`khop / co`) | `4/15 = 0,267` | `1/11 = 0,091` | R1 phát hiện đúng 2 `E3`, 1 `E6`, 1 `E7`; R2 bắt đúng `#5350` (`E2` `-0,31 m`) |

### 2.1 Chi tiết theo mã lỗi (Vòng 1 vs Vòng 2)

| Mã lỗi | R1 Audit | R1 Cờ | R1 Khớp | R1 Recall | R1 Prec.TT | R2 Audit | R2 Cờ | R2 Khớp | R2 Recall | R2 Prec.TT | Giải thích nếu `null` / nhận xét |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `E1` | `12` | `2` | `0` | `0/12 = 0,000` | `0/2 = 0,000` | `0` | `4` | `0` | `null` (`0/0`) | `0/4 = 0,000` | R1: `11/12` lỗi `E1` là ngược `~180°` (PCA bất biến theo $\pi$); R2 hết `E1` thật, `4` cờ là nhiễu PCA (`#5350`, `#5238`) |
| `E2` | `0` | `4` | `0` | `null` (`0/0`) | `0/4 = 0,000` | `36` | `5` | `1` | `1/36 = 0,028` | `1/5 = 0,200` | R1: `R_DAY` bắt nhầm tán cây (`#4690`) và tường (`#1581`); R2 `35/36` ca `E2` lệch `< 0,30 m`, bắt trúng `#5350` (`-0,31 m`) |
| `E3` | `2` | `3` | `2` | `2/2 = 1,000` | `2/3 = 0,667` | `14` | `0` | `0` | `0/14 = 0,000` | `null` (`0/0`) | R1 bắt đúng `2/2` ca (`#4718`, `#4732`), ca thứ 3 là `#4719` xóa dạng `E6`; R2 các ca `E3` đều nằm trong dải slack `±15%` |
| `E4` | `3` | `0` | `0` | `0/3 = 0,000` | `null` (`0/0`) | `0` | `0` | `0` | `null` (`0/0`) | `null` (`0/0`) | Script không có luật phân lớp hình học; R2 không còn lỗi `E4` |
| `E6` | `28` | `3` | `1` | `1/28 = 0,036` | `1/3 = 0,333` | `0` | `2` | `0` | `null` (`0/0`) | `0/2 = 0,000` | R1 bắt đúng `s05f41/p8`, `2` cờ còn lại là `#4690`; R2 còn `2` cờ `#5357` (nhiễu tán cây) |
| `E7` | `1` | `3` | `1` | `1/1 = 1,000` | `1/3 = 0,333` | `0` | `0` | `0` | `null` (`0/0`) | `null` (`0/0`) | R1 bắt đúng `s03f21 #5212`; R2 không còn cờ `R_CENTER_OFFSET` |
| `E8` | `36` | `0` | `0` | `0/36 = 0,000` | `null` (`0/0`) | `0` | `0` | `0` | `null` (`0/0`) | `null` (`0/0`) | Che khuất cần kiểm đa camera; không xuất hiện cờ LiDAR |

### 2.2 Chi tiết theo từng luật (Vòng 1 vs Vòng 2)

| Mã luật | R1 Cờ | R1 Khớp | R1 Prec.TT | R2 Cờ | R2 Khớp | R2 Prec.TT | Nhận xét hiệu quả |
|---|---:|---:|---:|---:|---:|---:|---|
| `R_DAY` | `4` | `0` | `0/4 = 0,000` | `5` | `1` | `1/5 = 0,200` | Khi siết ngưỡng dưới `0,30 m` vẫn bỏ lọt lệch `0,10–0,15 m`, nhưng nhạy khi kéo `#5350` lên `-1,52 m`; dễ bị hàng rào/cây kéo `ground_z` ảo |
| `R_SIZE` | `3` | `2` | `2/3 = 0,667` | `0` | `0` | `null` (`0/0`) | Chính xác cao nhất trong 7 luật: phát hiện `2` `Cyclist` ngắn (`#4718`, `#4732`) và `1` xe đậu không người lái (`#4719`) ở R1 |
| `R_PTS` | `0` | `0` | `null` (`0/0`) | `0` | `0` | `null` (`0/0`) | Không có hộp `< 5` điểm trong `50 m` ở cả hai vòng |
| `R_OVERLAP` | `0` | `0` | `null` (`0/0`) | `0` | `0` | `null` (`0/0`) | Nhóm đã lọc sạch hộp trùng ngay từ `T` (xem ca tự tạo `IoU = 0,650` bên dưới) |
| `R_YAW_ALIGN` | `2` | `0` | `0/2 = 0,000` | `4` | `0` | `0/4 = 0,000` | `2` cờ R1 và `4` cờ R2 đều rơi vào 2 xe bị che góc (`s01f52/4682→5350`, `s04f04/5238`) |
| `R_GHOST_GROUND` | `3` | `1` | `1/3 = 0,333` | `2` | `0` | `0/2 = 0,000` | Bắt trúng hộp ma sát đất (`s05f41/p8`); các cờ còn lại ở `#4690→#5357` do tán cây làm `ground_z` ảo `+1,83 m` |
| `R_CENTER_OFFSET` | `3` | `1` | `1/3 = 0,333` | `0` | `0` | `null` (`0/0`) | Bắt trúng `s03f21/5212` ở R1; R2 giảm về `0` cờ |

---

## 3. Minh họa ví dụ cờ đúng & cờ nhầm (đối chiếu `bev_viz.py`)

### 3.1 Cờ bắt đúng (3 ví dụ thực tế + 1 minh họa tự tạo cho `R_OVERLAP`)
1. **`r1_L2_T.csv` · `s05f41/p8` · `R_GHOST_GROUND` (`E6`, khớp audit):** Trong hộp `Car` (`4,42 × 1,74 × 1,48 m`, `49` điểm), chỉ có `1/49` điểm (`2,0% < 15%`) cao hơn mặt đất `ground_z ≈ -1,18 m` trên `0,25 m`. Ảnh `bev_viz.py` nhìn ngang xác nhận các điểm nằm bẹp sát nền, `cam07` thấy dải cây thấp không có xe.
2. **`r1_L3_K1.csv` · `s03f21/5212` · `R_CENTER_OFFSET` (`E7`, khớp audit):** Trong hộp `Car` (`3,95 × 1,72 × 1,53 m`, `49` điểm), ảnh `bev_viz.py` cho thấy toàn bộ cụm điểm dồn về nửa sau (`u ∈ [-2,0; 0,0]`) phía trên mặt đất `-1,30 m`, chứng tỏ hộp lệch lên trước ~`0,5 m`. Sau khi `KHANH` kéo lùi `0,50 m` về `(-25,35; -13,23)` ở `r1_L3_K2.csv` (`57` điểm), cờ `E7` hết hoàn toàn.
3. **`r1_L1_T.csv` · `s02f19/4718` · `R_SIZE` (`E3`, ca lỗi thật chưa có K1 audit):** Hộp `Cyclist` (`1,28 × 1,00 × 1,52 m`, `178` điểm) có chiều dài `1,28 m` nhỏ hơn ngưỡng dưới `1,60 × 0,85 = 1,36 m` của Bảng 4.3; ảnh nhìn ngang `bev_viz.py` (`ground_z ≈ -1,74 m`) cũng cho thấy hộp co ngắn sát thân người/xe đạp và đáy hơi hở nhẹ so với mặt đường.
- **Minh họa tổng hợp (ngoài số đo chính thức) cho `R_OVERLAP`:** Trên frame `s01f00`, đặt 2 hộp `Car` `syn1` `(x=10,0; y=0,0; 4,4×1,8×1,5)` và `syn2` `(x=10,5; y=0,2; 4,4×1,8×1,5)` cho `BEV-IoU = 0,650 > 0,30` — hàm `rule_overlap` trả về `['E6']` cho cả 2 hộp. *(Tách riêng khỏi số liệu V1/V2.)*

### 3.2 Cờ nhầm / khác biệt với audit (2 ví dụ đã soi `bev_viz.py`)
1. **`r1_L4_K1.csv` · `s03f13/1581` · `R_DAY` (`E2`, cờ nhầm):** Hộp `Car` (`4,68 × 2,04 × 2,08 m`, `236` điểm) đặt đáy ở `z ≈ -1,61 m` khớp mặt đường thực tế và `cam09`. Tuy nhiên dải tường/hàng rào chạy sát bên cạnh tại `x ≈ 5,5 m` có mật độ điểm cao, kéo phân vị thứ 5 `ground_z(box)` lên `-0,37 m` (lệch `1,24 m`), gây cờ nhầm `E2`.
2. **`r1_L3_K2.csv` · `s04f04/5238` · `R_YAW_ALIGN` (`E1`, cờ nhầm):** Sau khi `KHANH` xoay đúng hướng `yaw = 270°` theo đuôi xe trên `cam01/cam03`, xe bị `#5221` che khuất một phần nên chỉ còn `13` điểm trong hộp (`15` điểm trong bán kính `2,43 m`) tạo một vệt hẹp; PCA đo ra `170,6°` lệch `> 30°` nên báo nhầm `E1`. *(Tương tự, trên `r1_L1_T.csv · s01f52/4682`, `28` điểm chỉ bám một góc chữ L ở `27 m` cũng khiến PCA lệch dù hướng `273°` khớp làn xe.)*

---

## 4. Cổng QC Vòng 2 & Điều chỉnh theo Đơn đổi yêu cầu

- **Đồng bộ với `ket-qua/guideline_v1.md` & `ket-qua/cr_form.csv`:**
  - `DX-01` (`da_duyet`), `DX-02` (`da_duyet`), `DX-04` (`da_duyet`) không đổi ngưỡng hình học Bảng 4.3 (`±15%`) và giữ nguyên ngưỡng `R_DAY` (`0,30 m`) vì `DX-03` đang `cho_duyet`.
  - Coach không công bố thay đổi bắt buộc thêm ngưỡng cứng ngoài `guideline_v1.md`, nên `BAO` giữ nguyên `checks.py` làm **Cổng QC Vòng 2** và bổ sung hậu kiểm cho 2 nhóm cờ nhầm đã xác minh trên camera (`s03f13/1581→5530`, `s04f04/5238`, `s01f52/4682→5350` PCA và `s02f19/4690→5357` tán cây).
- **Quy trình Cổng QC Vòng 2:** Trước mỗi lượt xuất (`T → K1 → K2`), chạy `python ket-qua/checks.py <snapshot.csv> --data-vf "DUONG_DAN_DATA_VF"`. Trên toàn bộ bản chốt `r2_L{1..4}_K2.csv`, số cờ thật giảm còn **`0`**, chỉ giữ lại `5` cờ nhầm đã đối chiếu camera và giải trình rõ trong `audit_log_r2.csv` (`co_bi_script_co=co/khong`).
