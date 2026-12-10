# Báo cáo Script Kiểm Lỗi (`checks.py`) · Day 24

- **Nhóm:** `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)
- **Script:** `ket-qua/checks.py`
- **Nguồn đo Vòng 1:** `ket-qua/script_eval_r1.json` (chạy trên `r1_L*_T.csv` & `r1_L*_K1.csv` so với `ket-qua/audit_log_r1.csv`)
- **Nguồn đo Vòng 2:** `ket-qua/script_eval_r2.json` (chạy trên `r2_L*_T.csv` & `r2_L*_K1.csv` so với `ket-qua/audit_log_r2.csv`)

---

## 1. Danh mục các luật trong `ket-qua/checks.py`

| STT | Tên hàm | Mã luật | Mã lỗi | Tác giả | Mô tả tiêu chí & ngưỡng |
|---:|---|---|---|---|---|
| 1 | `rule_day` | `R_DAY` | `E2` | Starter | Đáy hộp `z - h/2` lệch mặt đất `ground_z` quá `0,30 m` |
| 2 | `rule_size` | `R_SIZE` | `E3` | Starter | Kích thước `l, w, h` ngoài dải Bảng 4.3 `± 15%` *(cập nhật ở V2 theo Đơn đổi YC)* |
| 3 | `rule_pts` | `R_PTS` | `E6` | Starter | Số điểm LiDAR bên trong hộp `< 5` |
| 4 | `rule_overlap` | `R_OVERLAP` | `E6` | `BAO` | Hai hộp gần nhau (`≤ 20 m`) có `BEV-IoU > 0,30` (nghi hộp trùng / hộp ma) |
| 5 | `rule_yaw_align` | `R_YAW_ALIGN` | `E1` | `KIEN` | Xe thân dài cô lập (`Car`/`Truck`/`Bus`, `l >= 1,4w`, `>= 15` điểm trên nền) có trục chính PCA cụm điểm lệch `yaw` hộp `> 30°` |
| 6 | `rule_ghost_ground` | `R_GHOST_GROUND` | `E6` | `KHANH` | Với hộp có điểm và ước lượng được nền, gắn cờ khi dưới 5 điểm hoặc dưới 15% số điểm cao hơn nền 0,25 m. Kiểm lại vật thật trên camera trước khi xóa. |
| 7 | `rule_center_offset` | `R_CENTER_OFFSET` | `E7` | `DIEP` | Với hộp không che khuất (`occluded=0`) có `>= 15` điểm cao hơn nền `ground + 0,25 m`, tách độ lệch tâm cụm điểm theo tia LiDAR để tránh cờ nhầm do tự che khuất một mặt (`radial < 0`): gắn cờ `E7` khi tâm cụm điểm lệch ra xa LiDAR `radial_out > 0,35 m` hoặc lệch ngang tia `cross_ray > max(0,75 m; 0,28 × l)`. |

---

## 2. Kết quả tổng hợp Vòng 1 vs Vòng 2 (`script_eval.py`)

> Quy ước báo cáo: luôn ghi kèm **tử số / mẫu số**. Nếu mẫu số bằng 0 thì ghi `null` và giải thích rõ lý do (ví dụ: không có dòng audit khớp mã lỗi đó trong snapshot trước sửa, hoặc luật chưa kích hoạt cờ nào).

| Chỉ số | Vòng 1 (`script_eval_r1.json`) | Vòng 2 (`script_eval_r2.json`) | Ghi chú |
|---|---:|---:|---|
| Snapshot đã chạy | `_(8 file T & K1)_` | `_(8 file T & K1)_` | |
| Audit so được (`audit_so_duoc`) | `_(số)_` | `_(số)_` | |
| Audit ngoài mẫu (`audit_ngoai_mau`) | `_(chi tiết mã)_` | `_(chi tiết mã)_` | Thường là `E5` (chưa có `box_id`) |
| Tổng số cờ (`co`) | `_(số)_` | `_(số)_` | |
| Số cờ khớp audit (`khop`) | `_(số)_` | `_(số)_` | |
| **Recall** (`khop / audit_so_duoc`) | `_(tử/mẫu = giá trị)_` | `_(tử/mẫu = giá trị)_` | |
| **Precision tối thiểu** (`khop / co`) | `_(tử/mẫu = giá trị)_` | `_(tử/mẫu = giá trị)_` | Cận dưới vì người kiểm cũng có thể bỏ sót |

### 2.1 Chi tiết theo mã lỗi (Vòng 1)

| Mã lỗi | Audit (`audit`) | Số cờ (`co`) | Khớp (`khop`) | Recall (`khop/audit`) | Precision tối thiểu (`khop/co`) | Giải thích nếu `null` |
|---|---:|---:|---:|---:|---:|---|
| `E1` | | | | | | |
| `E2` | | | | | | |
| `E3` | | | | | | |
| `E6` | | | | | | |
| `E7` | | | | | | |

### 2.2 Chi tiết theo từng luật (Vòng 1)

| Mã luật | Số cờ (`co`) | Khớp (`khop`) | Precision tối thiểu (`khop/co`) | Nhận xét hiệu quả |
|---|---:|---:|---:|---|
| `R_DAY` | | | | |
| `R_SIZE` | | | | |
| `R_PTS` | | | | |
| `R_OVERLAP` | | | | |
| `R_YAW_ALIGN` | | | | |
| `R_GHOST_GROUND` | | | | |
| `R_CENTER_OFFSET` | | | | |

---

## 3. Minh họa ví dụ cờ đúng & cờ nhầm (đối chiếu `bev_viz.py`)

### 3.1 Cờ bắt đúng (tối đa 3 ví dụ)
1. `r1_L2_T.csv` · `s05f41/p8` · `R_GHOST_GROUND` · `E6`. Trong hộp Car chỉ có 1/49 điểm (2,0%) cao hơn nền 0,25 m. Góc nhìn ngang cho thấy các điểm tập trung sát nền ở z ≈ −1,18 m. Cam07 thấy dải cây thấp. KHANH đã đối chiếu BEV và camera trên bản nhận của Kiên. Kết quả đối sánh audit sẽ tính sau khi chốt nhật ký.
2. `_(VD2)_`
3. `_(VD3)_`
*(Nếu luật mới nào chưa kích hoạt được ca thật trong Vòng 1, ghi thêm 1 ca tự tạo ở đây và chú thích rõ nằm ngoài số đo chính thức.)*

### 3.2 Cờ nhầm / khác biệt với audit (tối đa 2 ví dụ)
1. `_(VD1: snapshot, frame, box_id, luật, lý do sau khi mở ảnh trong ket-qua/bev/)_`
2. `_(VD2)_`

---

## 4. Cổng QC Vòng 2 & Điều chỉnh theo Đơn đổi yêu cầu

- **Điều chỉnh ngưỡng theo Đơn đổi yêu cầu (16:25):** `_(ghi rõ cập nhật trong checks.py)_`
- **Tổng hợp Cổng QC Vòng 2:** số cờ phát hiện ở Cổng QC, số cờ đã xử lý trước khi chuyền và lý do giữ lại (nếu có).
