# Báo cáo Script Kiểm Lỗi (`checks.py`) · Day 24

- **Nhóm:** `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)
- **Script:** `ket-qua/checks.py`
- **Nguồn đo Vòng 1:** Sơ bộ trên **7/8 snapshot trước kiểm hiện có** (`r1_L1_T.csv`, `r1_L2_T.csv`, `r1_L2_K1.csv`, `r1_L3_T.csv`, `r1_L3_K1.csv`, `r1_L4_T.csv`, `r1_L4_K1.csv`) so với `ket-qua/audit_log_r1.csv` *(chỉ còn thiếu `r1_L1_K1.csv` từ `KIEN`; sẽ chạy lại `scripts/script_eval.py --round 1 --out ket-qua/script_eval_r1.json` ngay khi đủ 8/8 file)*.
- **Nguồn đo Vòng 2:** `ket-qua/script_eval_r2.json` *(chạy khi hoàn tất Vòng 2)*.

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

| Chỉ số | Vòng 1 *(sơ bộ 7/8 snapshot)* | Vòng 2 (`script_eval_r2.json`) | Ghi chú |
|---|---:|---:|---|
| Snapshot đã chạy | `7/8` (thiếu `r1_L1_K1.csv`) | `_(chờ V2)_` | `r1_L1_T`, `r1_L2_T/K1`, `r1_L3_T/K1`, `r1_L4_T/K1` |
| Audit so được (`audit_so_duoc`) | `51` | `_(chờ V2)_` | `55` dòng audit R1 trừ `4` dòng `E5` chưa có `box_id` |
| Audit ngoài mẫu (`audit_ngoai_mau`) | `E5: 4` | `_(chờ V2)_` | `4` dòng `E5` (1 ở `L2`, 3 ở `L4`) không có hộp trong snapshot trước sửa |
| Tổng số cờ (`co`) | `12` | `_(chờ V2)_` | `7` cờ ở `L1_T`, `2` ở `L2_T`, `1` ở `L3_T`, `1` ở `L3_K1`, `1` ở `L4_K1` |
| Số cờ khớp audit (`khop`) | `2` | `_(chờ V2)_` | `s05f41/p8` (`E6`, `R_GHOST_GROUND`) và `s03f21/5212` (`E7`, `R_CENTER_OFFSET`) |
| **Recall** (`khop / audit_so_duoc`) | `2/51 = 0,039` | `_(chờ V2)_` | Đa số lỗi audit V1 là `E6` trên bụi cây dày (`26` ca) và `E8` che khuất (`14` ca) |
| **Precision tối thiểu** (`khop / co`) | `2/12 = 0,167` | `_(chờ V2)_` | Chưa tính `7` cờ ở `r1_L1_T.csv` vì `L1` chưa có nhật ký K1 |

### 2.1 Chi tiết theo mã lỗi (Vòng 1 · sơ bộ 7/8 snapshot)

| Mã lỗi | Audit (`audit`) | Số cờ (`co`) | Khớp (`khop`) | Recall (`khop/audit`) | Precision tối thiểu (`khop/co`) | Giải thích nếu `null` / ghi chú |
|---|---:|---:|---:|---:|---:|---|
| `E1` | `8` | `1` | `0` | `0/8 = 0,000` | `0/1 = 0,000` | `7/8` lỗi `E1` là ngược đầu `~180°` (PCA bất biến theo $\pi$); `1` ca `90°` bị che khuất (`occluded=1`) |
| `E2` | `0` | `3` | `0` | `null` (`0/0`) | `0/3 = 0,000` | Recall là `null` vì `audit_log_r1.csv` chưa ghi dòng `E2` nào trong 7 snapshot đã đo |
| `E3` | `0` | `3` | `0` | `null` (`0/0`) | `0/3 = 0,000` | Recall là `null` vì chưa có dòng `E3` trong audit R1 (`3` cờ `E3` đều ở `r1_L1_T.csv` chờ K1) |
| `E4` | `2` | `0` | `0` | `0/2 = 0,000` | `null` (`0/0`) | Precision là `null` vì script chưa có luật phân biệt lớp hình học (`Car/Truck`, `Truck/Bus`) |
| `E6` | `26` | `2` | `1` | `1/26 = 0,038` | `1/2 = 0,500` | `25` ca `E6` còn lại là hộp ma ôm bụi cây/tường rào có `>= 5` điểm và `>= 15%` điểm cao hơn nền `0,25 m` |
| `E7` | `1` | `3` | `1` | `1/1 = 1,000` | `1/3 = 0,333` | Bắt trúng `1/1` ca `E7` trong audit (`s03f21 #5212` ở cả `L3_T` và `L3_K1`) |
| `E8` | `14` | `0` | `0` | `0/14 = 0,000` | `null` (`0/0`) | Precision là `null` vì nhận biết che khuất cần camera, không nằm trong phạm vi 7 luật LiDAR |

### 2.2 Chi tiết theo từng luật (Vòng 1 · sơ bộ 7/8 snapshot)

| Mã luật | Số cờ (`co`) | Khớp (`khop`) | Precision tối thiểu (`khop/co`) | Nhận xét hiệu quả |
|---|---:|---:|---:|---|
| `R_DAY` | `3` | `0` | `0/3 = 0,000` | Dễ bị kéo `ground_z` ảo khi cạnh hộp có hàng rào/bụi cây cao (`s03f13/1581`, `s02f19/4690`) |
| `R_SIZE` | `3` | `0` | `0/3 = 0,000` | Nhạy ở ngưỡng dưới cho xe cỡ nhỏ / `Cyclist` (`3` cờ trên `r1_L1_T.csv`, chờ K1 kiểm) |
| `R_PTS` | `0` | `0` | `null` (`0/0`) | Precision `null` (`0` cờ): cả 4 phần việc không có hộp `< 5` điểm trong `50 m` |
| `R_OVERLAP` | `0` | `0` | `null` (`0/0`) | Precision `null` (`0` cờ): pre-label & tác giả đã lọc hết cặp trùng `BEV-IoU > 0,30` (xem ca tự tạo ở Mục 3.1) |
| `R_YAW_ALIGN` | `1` | `0` | `0/1 = 0,000` | Chỉ hiệu quả khi cụm điểm đủ rộng 2 cạnh; dễ cờ nhầm khi xe bị che chỉ còn `15–28` điểm 1 góc |
| `R_GHOST_GROUND` | `2` | `1` | `1/2 = 0,500` | Bắt đúng hộp ma sát mặt đất (`s05f41/p8`); các hộp ma ôm bụi cây cao cần kiểm camera |
| `R_CENTER_OFFSET` | `3` | `1` | `1/3 = 0,333` | Bắt được ca lệch tâm thật (`s03f21/5212`, `khop=1` ở `L3_K1`, trùng ở `L3_T` nên chỉ khớp 1 dòng audit K2) |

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
  - Nếu Coach công bố **Đơn đổi yêu cầu** ở mốc chuyển Vòng 2 (ví dụ Đơn A siết `30 m`, `±5%`/`±10%`), `BAO` sẽ cập nhật trực tiếp ngưỡng trong `ket-qua/checks.py` và chạy lại `script_eval.py --round 2`.
- **Quy trình Cổng QC Vòng 2:** trước khi chuyền từng lượt (`T → K1 → K2`), người kiểm chạy `python ket-qua/checks.py <snapshot_tam.csv> --data-vf "DUONG_DAN_DATA_VF"`, xử lý toàn bộ cờ thật (hoặc ghi rõ lý do giữ lại vào cột `co_bi_script_co` và `ghi_chu` trong `audit_log_r2.csv` đối với cờ nhầm như `s03f13/1581` hoặc `s04f04/5238`).
