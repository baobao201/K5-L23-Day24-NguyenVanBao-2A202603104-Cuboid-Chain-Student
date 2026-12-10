# Guideline Chi Tiết Thành Viên 2 · Hồ Trung Kiên (Guideline Owner)

- **Họ và tên:** Hồ Trung Kiên (`2A202603090`)
- **GitHub:** `@TrungKien0905`
- **Bí danh chuẩn trong toàn bộ CSV/MD:** `KIEN`
- **Phần việc làm Tác giả (`T`):** `L2` (6 frame vị trí 7–12 trong `local/frames.txt`, CVAT lưu trên **máy của KIEN**)
- **Vai phụ trách cố định:** **Guideline Owner** (soạn & giữ `guideline_v0.md`, `guideline_v1.md`, bảng mã lỗi, `cr_form.csv`, changelog)
- **Các lượt làm việc trong dây chuyền:**
  - **Vòng 1 (`schedule.csv`):** Lượt 1 làm `T` của `L2` (máy `KIEN`) → Lượt 2 sang **máy `BAO`** làm `K1` của `L1` → Lượt 3 sang **máy `DIEP`** làm `K2` của `L4`
  - **Vòng 2 (`schedule_r2.csv`):** Lượt 1 làm `T` của `L2` (máy `KIEN`) → Lượt 2 sang **máy `DIEP`** làm `K1` của `L4` → Lượt 3 sang **máy `BAO`** làm `K2` của `L1`

---

## 1. Danh mục thư mục & file bạn trực tiếp tạo / sở hữu

| Thư mục / Đường dẫn file | Mục đích | Commit lên Git? |
|---|---|---|
| `data/` | Giải nén Data-VF của Coach (hoặc để ngoài repo) | ❌ **KHÔNG COMMIT** |
| `local/frames_L2.txt` | 6 mã frame riêng của `L2` (chép sang repo Day 14) | ❌ Không |
| `local/pp_L2.json`, `local/pre_L2.csv` | Output PointPillars Day 14 và CSV pre-label của `L2` | ❌ Không |
| `local/rule_kien.py` | File nháp hàm `rule_yaw_align(box, ctx)` ở T4 gửi `BAO` | ❌ Không |
| `local/audit_r1_L1_K1.csv`, `local/audit_r1_L4_K2.csv` | Nhật ký bạn ghi ở Vòng 1 để gửi `KHANH` gom | ❌ Không |
| `local/audit_r2_L4_K1.csv`, `local/audit_r2_L1_K2.csv` | Nhật ký bạn ghi ở Vòng 2 để gửi `KHANH` gom | ❌ Không |
| `ket-qua/guideline_v0.md` | Guideline v0 (tối đa 1 trang, ≥ 5 Rule ID đo được + bảng mã lỗi) | ✅ **COMMIT** |
| `ket-qua/cr_form.csv` | Đề xuất đổi quy tắc (≥ 3 ĐX + Đơn đổi YC của Coach) | ✅ **COMMIT** |
| `ket-qua/guideline_v1.md` | Guideline v1 cập nhật + Changelog gắn mã ĐX `da_duyet` | ✅ **COMMIT** |
| `ket-qua/snapshots/r0_L2.csv` | Snapshot pre-label gốc của `L2` | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L2_T.csv` | Snapshot sau Lượt 1 của `L2` (máy `KIEN`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L1_K1.csv` | Snapshot sau Lượt 2 bạn kiểm `L1` (xuất trên máy `BAO`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L4_K2.csv` | Snapshot sau Lượt 3 bạn kiểm `L4` (xuất trên máy `DIEP`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L2_T.csv` | Snapshot Vòng 2 Lượt 1 của `L2` | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L4_K1.csv` | Snapshot Vòng 2 Lượt 2 bạn kiểm `L4` (xuất trên máy `DIEP`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L1_K2.csv` | Snapshot Vòng 2 Lượt 3 bạn kiểm `L1` (xuất trên máy `BAO`) — **bản v1 của L1** | ✅ **COMMIT** |
| `local/slide1_prelabel.pdf` (hoặc PPTX/PDF) | Slide 1 trình bày gửi `BAO` ghép `present.pdf` | ❌ Gửi `BAO` |

---

## 2. Hướng dẫn chi tiết từng bước

### GĐ 0 · Chuẩn bị trước buổi lab 🟢 SONG SONG CẢ NHÓM
1. Accept lời mời collaborator từ `BAO` trên GitHub fork Public của nhóm, clone repo về máy:
   ```powershell
   git clone <URL_FORK_NHOM>
   cd <TEN_THU_MUC_REPO>
   New-Item -ItemType Directory -Force -Path local, ket-qua, ket-qua/snapshots | Out-Null
   ```
2. Kiểm tra CVAT local (`http://localhost:8080/api/server/about`), cài SDK khớp 2 số đầu và chạy `check_setup.py`:
   ```powershell
   python -m pip install -r requirements.txt "cvat-sdk==2.83.*"
   python check_setup.py --cvat-url http://localhost:8080 --cvat-user TEN_DANG_NHAP --data-vf "DUONG_DAN_DATA_VF"
   ```
3. **Chuẩn bị sẵn khung mẫu (tiết kiệm thời gian T1 & T5):**
   - Xem trước Bảng 4.3 kích thước (trong `scripts/checks_starter.py` có sẵn dải `SIZES` của `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`).
   - Chuẩn bị sẵn header cho `ket-qua/cr_form.csv` từ `templates/cr_form.csv`:
     ```powershell
     Copy-Item templates/cr_form.csv ket-qua/cr_form.csv
     ```

---

### GĐ 1 · Điểm danh & Nhận phần việc (14:00–14:10) 🔴 ĐỢI GATE 1 TỪ BAO
- **🔴 ĐỢI `BAO`** chạy `session.py` và gửi `local/frames.txt`, `ket-qua/schedule.csv`, `ket-qua/session.md`.
- Ngay khi nhận được, kiểm tra dòng `L2` trong `ket-qua/schedule.csv`: xác nhận `T = KIEN`, `K1 = KHANH`, `K2 = DIEP` và lấy đúng **6 mã frame của `L2`**.

---

### GĐ 2 · T1 (Viết `guideline_v0.md`) & T2 (Tạo task CVAT `L2`, nạp Pre-label) (14:10–14:45) 🟢 SONG SONG
> Đây là chặng bận rộn nhất của bạn: vừa chốt `guideline_v0.md` cho cả nhóm dùng lúc 14:45, vừa tạo task CVAT `L2` + nạp pre-label. Nên tạo task `L2` & cho máy chạy `pp_prelabel.py` trước trong 5 phút đầu, trong lúc chờ máy chạy thì viết `guideline_v0.md`.

1. **Tạo task CVAT 3D `L2` & chạy PointPillars (T2):**
   - Lưu 6 mã frame của `L2` vào `local/frames_L2.txt` (mỗi mã 1 dòng) và copy sang repo Day 14.
   - Chạy tạo task từ gốc repo Day 14 (thay `NHOMXX` theo mã nhóm thật):
     ```powershell
     python scripts/vf_cvat.py prelabel --student DAY24-NHOMXX-L2 --task A --data "DUONG_DAN_DATA_VF" --frames frames_L2.txt --host http://localhost:8080 --user TEN_DANG_NHAP
     ```
   - Chạy PointPillars bằng `best_config.json` chung của nhóm (từ gốc repo Day 14):
     ```powershell
     python scripts/pp_prelabel.py --data "DUONG_DAN_DATA_VF" --frames frames_L2.txt --out local/pp_L2.json --config best_config.json
     ```
   - Nạp pre-label vào task `L2` và xuất `r0_L2.csv` (từ gốc repo Day 24, thay `TASK_L2`):
     ```powershell
     Copy-Item "DUONG_DAN_REPO_DAY14\local\pp_L2.json" "local\pp_L2.json" -Force
     python scripts/prelabel.py to-csv local/pp_L2.json --out local/pre_L2.csv
     python scripts/prelabel.py push local/pre_L2.csv --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L2
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L2 --out ket-qua/snapshots/r0_L2.csv
     ```
   - Gửi `TASK_L2` ID cho `BAO` ghi vào `session.md`.
2. **Soạn `ket-qua/guideline_v0.md` (T1 · 20 phút, BẮT BUỘC ≤ 1 trang & có ≥ 5 Rule ID đo được):**
   - Gắn thử 2 frame pre-label để xem chỗ mơ hồ cùng 3 bạn, rồi viết ngắn gọn theo mẫu chuẩn sau (thay `<NHOM>` bằng mã nhóm, ví dụ `N01`):
     - **Phạm vi & 5 lớp cố định:** `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`; bán kính ngang `≤ 50 m` quanh tâm lidar; cuboid dạng **Shape** (không tạo Track).
     - **5 quy tắc bắt buộc có Rule ID đo được:**
       1. `[R-<NHOM>-01] Hướng đầu xe (E1)`: Xác định đầu/đuôi bằng ảnh camera (đèn hậu = đuôi; xe đỗ cùng chiều làn đường). Độ lệch yaw phải `≤ 30°`; lệch `30°–90°` là `E1` mức `chinh`, lệch `> 90°` là ngược đầu (`E1` mức `nang`).
       2. `[R-<NHOM>-02] Đáy chạm mặt đường (E2)`: Căn ở góc nhìn Side/Front sao cho đáy hộp `z - h/2` sát hàng điểm mặt đất; khoảng hở hoặc chìm `≤ 0,30 m`. Vượt ngưỡng ghi `E2` mức `chinh`.
       3. `[R-<NHOM>-03] Kích thước & Tâm (E3, E7)`: Chiều dài `l`, rộng `w`, cao `h` nằm trong khoảng Bảng 4.3 (±15% ở V0); tâm cụm điểm trùng tâm hộp, lệch `≤ 0,30 m`.
       4. `[R-<NHOM>-04] Thưa điểm & Vật bị thiếu (E5, E6)`: Vật trong `50 m` có `≥ 5` điểm LiDAR hoặc thấy rõ trên camera phải có hộp (thiếu `≤ 30 m` = `E5` `nang`; `> 30–50 m` = `E5` `chinh`). Hộp `< 5` điểm chỉ ôm nền đất/tường/cây là hộp ma (`E6` `chinh`).
       5. `[R-<NHOM>-05] Ranh giới Car/Truck & Che khuất (E4, E8)`: Xe bán tải có thùng rời hoặc xe tải nhẹ/van chở hàng có chiều cao/thân khác `Car` phân loại theo quy ước thống nhất (ví dụ bán tải 4 chỗ thùng ngắn = `Car` hay `Truck` ghi rõ 1 dòng để cả nhóm theo); `occluded=1` khi bị vật khác che mất `≥ 15–20%` thân xe trên camera/LiDAR.
     - **Bảng mã lỗi E1–E8:** tóm tắt ngắn gọn `E1`..`E8` và mức mặc định (`nang`, `chinh`, `nhe`).

🟡 **SYNC GATE 2 (14:45):** Gửi ngay `ket-qua/guideline_v0.md` và `ket-qua/snapshots/r0_L2.csv` cho cả nhóm / `BAO` trước 14:45 để bắt đầu Vòng 1.

---

### GĐ 3 · T3 Dây chuyền Vòng 1 (14:45–15:30 · 3 lượt × 15 phút) 🟢 SONG SONG 3 LƯỢT
1. **Lượt 1 (14:45–15:00) · Bạn làm `T` của `L2` trên máy `KIEN`:**
   - Sửa pre-label 6 frame của `L2` bám sát `[R-<NHOM>-01..05]` trong `guideline_v0.md`.
   - Save trên CVAT và xuất:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L2 --out ket-qua/snapshots/r1_L2_T.csv
     ```
2. **Lượt 2 (15:01–15:15) · Bạn sang máy `BAO` làm `K1` của `L1`:**
   - Kiểm tra 6 frame `L1` trên CVAT local tại **máy `BAO`**, đối chiếu 4 góc nhìn + ảnh camera.
   - Ghi mọi lỗi tìm được vào `local/audit_r1_L1_K1.csv` (13 cột: `round=1`, `lat=L1`, `tac_gia=BAO`, `nguoi_kiem=KIEN`, `luot=2`, `box_id` theo `r1_L1_T.csv`, kèm `ma_loi`, `muc`, `da_sua`, `nguon_loi`, `ghi_chu` có bằng chứng + Rule ID).
   - Save CVAT trên máy `BAO`, xuất `r1_L1_K1.csv` và chuyển file về repo.
3. **Lượt 3 (15:16–15:30) · Bạn sang máy `DIEP` làm `K2` của `L4`:**
   - Kiểm bản đã qua `DIEP` (`T`) và `BAO` (`K1`) tại **máy `DIEP`**. Phải soi kỹ để bắt cả lỗi do `BAO` sửa hỏng (`nguon_loi=K1`), lỗi của `DIEP` (`T`), và lỗi `PL` còn sót.
   - Ghi vào `local/audit_r1_L4_K2.csv` (`round=1`, `lat=L4`, `tac_gia=DIEP`, `nguoi_kiem=KIEN`, `luot=3`, `box_id` theo `r1_L4_K1.csv`).
   - Save CVAT trên máy `DIEP`, xuất `r1_L4_K2.csv`.

🟡 **SYNC GATE 3 (15:30):** Gửi ngay `local/audit_r1_L1_K1.csv` & `local/audit_r1_L4_K2.csv` cho **`KHANH`**, gửi các snapshot cho `BAO`.

---

### GĐ 4 · T4 (Viết 1 hàm `rule_*`) & T5 (Lập `cr_form.csv`) (15:30–16:25)
1. **🟢 SONG SONG NGAY LÚC 15:30 (không cần đợi `KHANH` gom audit):**
   - Tạo file nháp `local/rule_kien.py` và viết hàm **`rule_yaw_align(box, ctx)`** (trả về `["E1"]`, tự động thành `R_YAW_ALIGN` khi `BAO` ghép vào `checks.py`).
   - Logic gợi ý chuẩn xác, không bị lỗi khi hộp ít điểm:
     ```python
     def rule_yaw_align(box, ctx):
         if box["cls"] not in {"Car", "Truck", "Bus"}:
             return []
         pts = ctx.points_in_box(box)
         ground = ctx.ground_z(box)
         if ground is not None:
             pts = pts[pts[:, 2] > ground + 0.25]
         if len(pts) < 20:
             return []
         cov = np.cov(pts[:, :2].T)
         eigvals, eigvecs = np.linalg.eigh(cov)
         if eigvals[0] <= 1e-6 or eigvals[1] / eigvals[0] < 2.5:
             return []
         axis = eigvecs[:, 1]
         pc_yaw = math.atan2(axis[1], axis[0])
         diff = abs((box["yaw"] - pc_yaw + math.pi / 2) % math.pi - math.pi / 2)
         return ["E1"] if diff > math.radians(30) else []
     ```
   - Chép sang test thử hoặc gửi ngay đoạn code cho **`BAO`** trước **15:50** (`🟡 SYNC GATE 4B`).
2. **🔴 ĐỢI Gate 4A (`KHANH` gửi `ket-qua/audit_log_r1.csv` & `ket-qua/audit_report_r1.json` lúc ~15:35):**
   - Đọc ngay bảng lỗi lặp lại trong `audit_log_r1.csv` và `audit_report_r1.json`.
   - Mở `ket-qua/cr_form.csv`, soạn **ít nhất 3 đề xuất đổi quy tắc** (`ĐX-01`, `ĐX-02`, `ĐX-03`) nhắm vào các lỗi xuất hiện nhiều nhất ở Vòng 1.
   - **BẮT BUỘC điền đúng 8 cột của `templates/cr_form.csv`:**
     `de_xuat_id,rule_id,clip_frame,quy_tac_hien_tai,de_nghi,bang_chung,trang_thai,nguoi_duyet`
     - `de_nghi` phải viết đúng khuôn: *"Khi <kịch bản>, thì <lớp/thuộc tính/hình học> phải <hành vi>, đạt <tiêu chí đo được>"*.
     - `bang_chung` phải có số liệu trích từ `audit_log_r1.csv` (ví dụ: `"E2 xuất hiện 5/14 dòng audit, 4 ca ở xe > 30 m"`).
     - Ban đầu đặt `trang_thai=cho_duyet`, gửi/trình **Coach duyệt** (mục tiêu Coach duyệt ≥ 1 ĐX trong 5 phút), rồi cập nhật thành `da_duyet` hoặc `tu_choi` kèm tên Coach ở cột `nguoi_duyet`.
3. **🟢 Gửi chỉ số & mục tiêu cá nhân Vòng 2 cho `KHANH` (trước 16:25):** đọc dòng của `KIEN` trong `audit_report_r1.json`, chốt 1 chỉ số + mục tiêu V2 khác V1 (ví dụ: *"E1 của KIEN: V1 = 3/18 hộp (1.67/10 hộp) → Mục tiêu V2 ≤ 0.5/10 hộp"*).

---

### GĐ 5 · Đổi yêu cầu & Phát hành `guideline_v1.md` (16:25–16:30) 🟡 SYNC GATE 5
1. Ghi thêm **Đơn đổi yêu cầu** (Đơn A hoặc Đơn B) do Coach công bố vào `ket-qua/cr_form.csv` với `trang_thai=da_duyet`, `nguoi_duyet=Coach`.
2. Tạo `ket-qua/guideline_v1.md` từ `guideline_v0.md`:
   - **CHỈ áp dụng các đề xuất có `trang_thai=da_duyet`** và Đơn đổi yêu cầu của Coach (tuyệt đối KHÔNG áp dụng đề xuất `cho_duyet` hay `tu_choi` — bị trừ 5 điểm theo Rubric!).
   - Thêm mục **## Changelog v0 → v1** ở cuối file, ghi rõ từng thay đổi gắn với mã `ĐX-01`, `ĐX-02`... đã duyệt (ví dụ: `[ĐX-01 | da_duyet] Cập nhật [R-N01-02]: ...`).
3. **Gửi ngay `ket-qua/guideline_v1.md` cho cả nhóm** lúc 16:30 để mở Gate 5.

---

### GĐ 6 · T6 Dây chuyền Vòng 2 có Cổng QC (16:30–17:10 · 3 lượt × ~13 phút) 🟢 SONG SONG
> **Nhớ:** Trước khi xuất snapshot chính thức của mỗi lượt, chạy `python ket-qua/checks.py ...` làm Cổng QC. Nhật ký Vòng 2 dùng **14 cột** (thêm cột `co_bi_script_co` = `co`/`khong`).

1. **Lượt 1 (16:30–16:43) · Bạn làm `T` của `L2` trên máy `KIEN` (theo `guideline_v1.md`):**
   - Sửa trên CVAT, chạy Cổng QC `checks.py` qua file tạm, xử lý hết cờ (hoặc ghi lý do), rồi xuất:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L2 --out ket-qua/snapshots/r2_L2_T.csv
     ```
2. **Lượt 2 (16:44–16:56) · Bạn sang máy `DIEP` làm `K1` của `L4`:**
   - Kiểm bản `r2_L4_T.csv` trên **máy `DIEP`**, ghi lỗi vào `local/audit_r2_L4_K1.csv` (14 cột, `round=2`, `lat=L4`, `tac_gia=DIEP`, `nguoi_kiem=KIEN`, `luot=2`).
   - Chạy Cổng QC `checks.py`, Save và xuất `r2_L4_K1.csv`.
3. **Lượt 3 (16:57–17:10) · Bạn sang máy `BAO` làm `K2` của `L1`:**
   - Kiểm bản `r2_L1_K1.csv` trên **máy `BAO`**, bắt cả lỗi `K1` (`KHANH`) gây ra nếu có.
   - Ghi vào `local/audit_r2_L1_K2.csv` (`round=2`, `lat=L1`, `tac_gia=BAO`, `nguoi_kiem=KIEN`, `luot=3`).
   - Chạy Cổng QC `checks.py`, Save và xuất `r2_L1_K2.csv` (đây là **bản nhãn v1** của `L1`!).

🟡 **SYNC GATE 6 (17:10):** Gửi ngay `local/audit_r2_L4_K1.csv` & `local/audit_r2_L1_K2.csv` cho **`KHANH`**, gửi các snapshot về repo chung cho `BAO` & `DIEP`.

---

### GĐ 7–9 · Hỗ trợ QC 5, Soạn Slide 1 & Exit ticket (17:10–18:00) 🟢 SONG SONG
1. **T7 (17:10–17:15):** nhận 1 frame từ `DIEP` (không thuộc `L2`) để quét nhanh tìm `E5` (vật bị bỏ sót trong 50 m) và báo kết quả lại cho `DIEP` ghi `qc5-frames.csv`. Nếu có ca bị vướng CR `cho_duyet`, nhắc `DIEP` đánh dấu `ambiguous_pending=yes` trong `qc5.csv`.
2. **T9 (17:25–17:50) · Soạn Slide 1 gửi `BAO`:**
   - Chạy lệnh đo chi phí sửa pre-label trên các phần việc (hoặc tổng hợp cả 4 phần từ `r0_L1..4.csv` vs `r1_L1..4_K2.csv`):
     ```powershell
     python scripts/prelabel.py cost ket-qua/snapshots/r0_L2.csv ket-qua/snapshots/r1_L2_K2.csv
     ```
   - Trình bày **Slide 1 (Gói frame & Pre-label)** gồm bảng số: `prelabel`, `final`, `kept` (accept), `edited`, `deleted`, `added` (missed), `chi_phi_sua`, `tiet_kiem`. **KHÔNG chèn ảnh camera/CVAT/BEV.**
   - Gửi Slide 1 cho `BAO` trước **17:50** (`🟡 SYNC GATE 8`).
3. **T8 & Kết buổi (17:55–18:00):** góp ý cho `DIEP` phần nhận xét từ Gold; mở `docs/lab-day24.html#exit` làm 3 câu Exit ticket nộp Coach; mở link fork Public (sau khi `BAO` push) và tự nộp URL fork lên LMS trước hạn.
