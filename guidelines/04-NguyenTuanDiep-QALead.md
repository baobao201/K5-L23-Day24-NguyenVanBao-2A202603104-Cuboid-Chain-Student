# Guideline Chi Tiết Thành Viên 4 · Nguyễn Tuấn Điệp (QA Lead · QC 5 & Gold)

- **Họ và tên:** Nguyễn Tuấn Điệp (`2A202603057`)
- **GitHub:** `@diepnguyentuan`
- **Bí danh chuẩn trong toàn bộ CSV/MD:** `DIEP`
- **Phần việc làm Tác giả (`T`):** `L4` (6 frame cuối: vị trí 19–24 trong `local/frames.txt`, CVAT lưu trên **máy của DIEP**)
- **Vai phụ trách cố định:** **QA Lead** (lập mẫu ≥ 60 cuboid `qc5.csv`, điều phối quét E5 `qc5-frames.csv`, tính & ký `decision.md`/`qc5.pdf`, tổng hợp `gold_report.md`)
- **Các lượt làm việc trong dây chuyền:**
  - **Vòng 1 (`schedule.csv`):** Lượt 1 làm `T` của `L4` (máy `DIEP`) → Lượt 2 sang **máy `KHANH`** làm `K1` của `L3` → Lượt 3 sang **máy `KIEN`** làm `K2` của `L2`
  - **Vòng 2 (`schedule_r2.csv`):** Lượt 1 làm `T` của `L4` (máy `DIEP`) → Lượt 2 sang **máy `KIEN`** làm `K1` của `L2` → Lượt 3 sang **máy `KHANH`** làm `K2` của `L3`

---

## 1. Danh mục thư mục & file bạn trực tiếp tạo / sở hữu

| Thư mục / Đường dẫn file | Mục đích | Commit lên Git? |
|---|---|---|
| `data/` | Giải nén Data-VF của Coach (hoặc để ngoài repo) | ❌ **KHÔNG COMMIT** |
| `local/frames_L4.txt` | 6 mã frame riêng của `L4` (chép sang repo Day 14) | ❌ Không |
| `local/pp_L4.json`, `local/pre_L4.csv` | Output PointPillars Day 14 và CSV pre-label của `L4` | ❌ Không |
| `local/rule_diep.py` | File nháp hàm `rule_center_offset(box, ctx)` ở T4 gửi `BAO` | ❌ Không |
| `local/sample_qc5.py` | Script nháp giúp rút ngẫu nhiên có `seed` ≥ 60 cuboid ở T7 | ❌ Không |
| `local/audit_r1_L3_K1.csv`, `local/audit_r1_L2_K2.csv` | Nhật ký bạn ghi ở Vòng 1 để gửi `KHANH` gom | ❌ Không |
| `local/audit_r2_L2_K1.csv`, `local/audit_r2_L3_K2.csv` | Nhật ký bạn ghi ở Vòng 2 để gửi `KHANH` gom | ❌ Không |
| `ket-qua/qc5.csv` | Bảng kiểm mẫu ≥ 60 cuboid duy nhất trong 50 m | ✅ **COMMIT** |
| `ket-qua/qc5-frames.csv` | Nhật ký quét frame tìm vật thiếu (`E5`) toàn lô | ✅ **COMMIT** |
| `ket-qua/decision.md` | Memo quyết định lô (`Release` / `Hold` / `Rework`) + căn cứ | ✅ **COMMIT** |
| `ket-qua/qc5.pdf` | Bản in PDF từ `docs/qc5.html` (khuyên lưu thêm cạnh `decision.md`) | ✅ **COMMIT** |
| `ket-qua/gold_report.md` | Bảng số liệu đối chiếu Gold Coach chiếu + 3 nhận xét có số | ✅ **COMMIT** |
| `ket-qua/snapshots/r0_L4.csv` | Snapshot pre-label gốc của `L4` | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L4_T.csv` | Snapshot sau Lượt 1 của `L4` (máy `DIEP`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L3_K1.csv` | Snapshot sau Lượt 2 bạn kiểm `L3` (xuất trên máy `KHANH`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L2_K2.csv` | Snapshot sau Lượt 3 bạn kiểm `L2` (xuất trên máy `KIEN`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L4_T.csv` | Snapshot Vòng 2 Lượt 1 của `L4` | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L2_K1.csv` | Snapshot Vòng 2 Lượt 2 bạn kiểm `L2` (xuất trên máy `KIEN`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L3_K2.csv` | Snapshot Vòng 2 Lượt 3 bạn kiểm `L3` (xuất trên máy `KHANH`) — **bản v1 của L3** | ✅ **COMMIT** |
| `local/slide5_qc5_gold.pdf` (hoặc PPTX/PDF) | Slide 5 trình bày gửi `BAO` ghép `present.pdf` | ❌ Gửi `BAO` |

---

## 2. Hướng dẫn chi tiết từng bước

### GĐ 0 · Chuẩn bị trước buổi lab 🟢 SONG SONG CẢ NHÓM
1. Accept lời mời collaborator từ `BAO` trên GitHub fork Public của nhóm, clone repo về máy:
   ```powershell
   git clone <URL_FORK_NHOM>
   cd <TEN_THU_MUC_REPO>
   New-Item -ItemType Directory -Force -Path local, ket-qua, ket-qua/snapshots | Out-Null
   ```
2. Kiểm tra CVAT local & SDK (`check_setup.py`):
   ```powershell
   python -m pip install -r requirements.txt "cvat-sdk==2.83.*"
   python check_setup.py --cvat-url http://localhost:8080 --cvat-user TEN_DANG_NHAP --data-vf "DUONG_DAN_DATA_VF"
   ```
3. **Chuẩn bị sẵn file mẫu QC 5 & script bốc mẫu (để phút 190 chỉ mất 10 phút hoàn tất T7):**
   - Copy sẵn 2 file mẫu vào `ket-qua/`:
     ```powershell
     Copy-Item docs/qc5.csv ket-qua/qc5.csv
     Copy-Item docs/qc5-frames.csv ket-qua/qc5-frames.csv
     ```
   - Mở thử `docs/qc5.html` trong trình duyệt để nắm trước toàn bộ 18 ô cần nhập và luật tự động `decide()` (đặc biệt lưu ý: **1 ca E5 nặng ≤ 30 m đã xác minh = `Rework`**, và `majorBoxes / boxes > 5%` tức từ `4/60` trở lên = `Rework`).
   - Có thể viết sẵn `local/sample_qc5.py` đọc 4 file `ket-qua/snapshots/r2_L{1..4}_K2.csv`, lọc `hypot(x, y) <= 50` (hoặc `<= 30` nếu Đơn A có hiệu lực ở V2), ưu tiên chọn trước các hộp trong frame bẫy, các hộp `Truck`/`Bus`, hộp ở dải `30–50 m`, rồi bốc ngẫu nhiên phần còn lại bằng `random.Random(SEED)` sao cho tổng `≥ 64` hộp và mỗi phần `L1..L4` có `≥ 16` hộp (`≥ 10` bắt buộc).

---

### GĐ 1 · Điểm danh & Nhận phần việc (14:00–14:10) 🔴 ĐỢI GATE 1 TỪ BAO
- **🔴 ĐỢI `BAO`** gửi `local/frames.txt`, `ket-qua/schedule.csv`, `ket-qua/session.md`.
- Xác nhận dòng `L4` trong `ket-qua/schedule.csv`: `T = DIEP`, `K1 = BAO`, `K2 = KIEN`, lấy đúng **6 mã frame của `L4`**.
- **Ghi chú ngay lúc Coach giao đề:** hỏi/ghi lại xem Coach có chỉ định **frame bẫy (trap frames)** nào không để dùng khi rút mẫu QC 5 ở T7.

---

### GĐ 2 · T1 (Góp ý Guideline) & T2 (Tạo task CVAT `L4`, nạp Pre-label) (14:10–14:45) 🟢 SONG SONG
1. Lưu 6 mã frame của `L4` vào `local/frames_L4.txt` (mỗi mã 1 dòng) và copy sang repo Day 14.
2. Tạo task CVAT 3D `L4` trên máy bạn (từ gốc repo Day 14, thay `NHOMXX` theo mã nhóm thật):
   ```powershell
   python scripts/vf_cvat.py prelabel --student DAY24-NHOMXX-L4 --task A --data "DUONG_DAN_DATA_VF" --frames frames_L4.txt --host http://localhost:8080 --user TEN_DANG_NHAP
   ```
3. Chạy PointPillars bằng `best_config.json` chung của nhóm (từ gốc repo Day 14):
   ```powershell
   python scripts/pp_prelabel.py --data "DUONG_DAN_DATA_VF" --frames frames_L4.txt --out local/pp_L4.json --config best_config.json
   ```
4. Nạp pre-label vào task `L4` và xuất `r0_L4.csv` (từ gốc repo Day 24, thay `TASK_L4`):
   ```powershell
   Copy-Item "DUONG_DAN_REPO_DAY14\local\pp_L4.json" "local\pp_L4.json" -Force
   python scripts/prelabel.py to-csv local/pp_L4.json --out local/pre_L4.csv
   python scripts/prelabel.py push local/pre_L4.csv --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L4
   python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L4 --out ket-qua/snapshots/r0_L4.csv
   ```
5. Gửi `TASK_L4` ID cho `BAO`, góp ý nhanh `guideline_v0.md` cho `KIEN` (nhất là tiêu chí ranh giới 50 m và lỗi `E5` thiếu vật).

🟡 **SYNC GATE 2 (14:45):** Đợi `KIEN` chốt `guideline_v0.md` và cả 4 máy xuất xong `r0_L1..L4.csv`.

---

### GĐ 3 · T3 Dây chuyền Vòng 1 (14:45–15:30 · 3 lượt × 15 phút) 🟢 SONG SONG 3 LƯỢT
1. **Lượt 1 (14:45–15:00) · Bạn làm `T` của `L4` trên máy `DIEP`:**
   - Sửa pre-label 6 frame `L4` theo `guideline_v0.md`.
   - Save trên CVAT và xuất:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L4 --out ket-qua/snapshots/r1_L4_T.csv
     ```
2. **Lượt 2 (15:01–15:15) · Bạn sang máy `KHANH` làm `K1` của `L3`:**
   - Kiểm tra 6 frame `L3` trên **máy `KHANH`**, sửa lỗi tìm được.
   - Ghi nhật ký vào `local/audit_r1_L3_K1.csv` (13 cột: `round=1`, `lat=L3`, `tac_gia=KHANH`, `nguoi_kiem=DIEP`, `luot=2`, `box_id` lấy từ `r1_L3_T.csv`).
   - Save CVAT trên máy `KHANH`, xuất `r1_L3_K1.csv`.
3. **Lượt 3 (15:16–15:30) · Bạn sang máy `KIEN` làm `K2` của `L2`:**
   - Kiểm tra bản đã qua `KIEN` (`T`) và `KHANH` (`K1`) tại **máy `KIEN`**. Phải bắt cả lỗi do `K1` sửa hỏng (`nguon_loi=K1`), lỗi của `KIEN` (`T`), và lỗi `PL`.
   - Ghi vào `local/audit_r1_L2_K2.csv` (`round=1`, `lat=L2`, `tac_gia=KIEN`, `nguoi_kiem=DIEP`, `luot=3`, `box_id` lấy từ `r1_L2_K1.csv`).
   - Save CVAT trên máy `KIEN`, xuất `r1_L2_K2.csv`.

🟡 **SYNC GATE 3 (15:30):** Gửi ngay `local/audit_r1_L3_K1.csv` & `local/audit_r1_L2_K2.csv` cho **`KHANH`**, gửi các snapshot cho `BAO`.

---

### GĐ 4 · T4 (Viết 1 hàm `rule_*` & soi BEV) & T5 (Chuẩn bị danh sách quét QC 5) (15:30–16:25)
1. **🟢 SONG SONG NGAY LÚC 15:30:**
   - Tạo file nháp `local/rule_diep.py` và viết hàm **`rule_center_offset(box, ctx)`** (trả về `["E7"]`, thành `R_CENTER_OFFSET` trong `checks.py`).
   - Logic gợi ý:
     ```python
     def rule_center_offset(box, ctx):
         if box["occluded"]:
             return []
         pts = ctx.points_in_box(box)
         ground = ctx.ground_z(box)
         if ground is not None:
             pts = pts[pts[:, 2] > ground + 0.25]
         if len(pts) < 15:
             return []
         cx = float(np.mean(pts[:, 0]))
         cy = float(np.mean(pts[:, 1]))
         return ["E7"] if math.hypot(cx - box["x"], cy - box["y"]) > 0.35 else []
     ```
   - Gửi ngay cho **`BAO`** trước **15:50** (`🟡 SYNC GATE 4B`).
2. **🟢 SONG SONG (15:50–16:25):**
   - Hỗ trợ `BAO` mở các ảnh trong `ket-qua/bev/` (do `bev_viz.py` sinh) để xác nhận xem các cờ `khop_audit=0` là cờ nhầm hay lỗi sót của Vòng 1.
   - Chốt sẵn **danh sách 4 frame sẽ quét E5 ở T7** (chọn 1 frame mỗi phần `L1..L4`, ưu tiên frame thưa hoặc ít hộp) và ghi nhớ quy ước phân công quét chéo: mỗi người sẽ quét 1 frame **không thuộc phần việc mình làm Tác giả**.
   - **Gửi chỉ số & mục tiêu cá nhân Vòng 2 cho `KHANH` (trước 16:25):** đọc dòng của `DIEP` trong `audit_report_r1.json`, chốt 1 chỉ số cụ thể + mục tiêu khác V1 (ví dụ: *"E7 của DIEP: V1 = 4/20 hộp (2.0/10 hộp) → Mục tiêu V2 ≤ 1.0/10 hộp"*).

---

### GĐ 5 & 6 · T6 Dây chuyền Vòng 2 có Cổng QC (16:25–17:10)
1. **🔴 ĐỢI Gate 5 (16:30):** nhận `guideline_v1.md` (`KIEN`), `schedule_r2.csv` + `checks.py` (`BAO`). Xác nhận lịch Vòng 2 của bạn: `T` = `L4`, `K1` = `L2`, `K2` = `L3`.
2. **🟢 T6 Vòng 2 (16:30–17:10 · 3 lượt × ~13 phút + Cổng QC):**
   - **Lượt 1 (16:30–16:43) · Bạn làm `T` của `L4` trên máy `DIEP` (theo `guideline_v1.md`):**
     - Chạy Cổng QC `checks.py` qua file tạm, xử lý hết cờ (hoặc ghi lý do), rồi xuất:
       ```powershell
       python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L4 --out ket-qua/snapshots/r2_L4_T.csv
       ```
   - **Lượt 2 (16:44–16:56) · Bạn sang máy `KIEN` làm `K1` của `L2`:**
     - Kiểm bản `r2_L2_T.csv` trên **máy `KIEN`**, ghi vào `local/audit_r2_L2_K1.csv` (**14 cột**, nhớ cột `co_bi_script_co` = `co`/`khong`).
     - Chạy Cổng QC `checks.py`, Save và xuất `r2_L2_K1.csv`.
   - **Lượt 3 (16:57–17:10) · Bạn sang máy `KHANH` làm `K2` của `L3`:**
     - Kiểm bản `r2_L3_K1.csv` trên **máy `KHANH`**, bắt cả lỗi `K1` (`BAO`) làm hỏng nếu có.
     - Ghi vào `local/audit_r2_L3_K2.csv` (14 cột, `round=2`, `lat=L3`, `tac_gia=KHANH`, `nguoi_kiem=DIEP`, `luot=3`).
     - Chạy Cổng QC `checks.py`, Save và xuất `r2_L3_K2.csv` (đây là **bản nhãn v1** của `L3`!).

🟡 **SYNC GATE 6 (17:10):** Gửi ngay `local/audit_r2_L2_K1.csv` & `local/audit_r2_L3_K2.csv` cho **`KHANH`**. Xác nhận với `BAO` đã có đủ **4 file `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv`** trong `ket-qua/snapshots/` → **Khóa bộ v1** trước khi chấm QC 5!

---

### GĐ 7 · T7 Nghiệm thu QC 5 (17:10–17:20 · 10 phút tốc độ cao)
> **ĐỢI Gate 6** có đủ 4 file `r2_L1..L4_K2.csv` và đối chiếu với `ket-qua/audit_log_r2.csv` (từ `KHANH`) + `ket-qua/cr_form.csv` (từ `KIEN`).

1. **Rút mẫu ≥ 60 cuboid duy nhất trong 50 m (`ket-qua/qc5.csv`):**
   - Đủ hạn ngạch bắt buộc:
     - Tổng **≥ 60 cuboid** (khuyên rút **64 hộp**, mỗi phần `L1..L4` lấy **16 hộp** ≥ 10).
     - Lấy **≥ 6 cuboid** trong các **frame bẫy** Coach chỉ định (nếu có).
     - Lấy **≥ 1 `Truck` hoặc `Bus`** (nếu có trong 50 m) và lấy cả dải **trên 30 đến 50 m** (nếu có trong phạm vi lô).
     - Bốc ngẫu nhiên trong từng nhóm mẫu và **ghi lại `seed`** (dùng `local/sample_qc5.py` nếu đã chuẩn bị sẵn).
   - Điền đủ 12 cột của `ket-qua/qc5.csv`:
     `qc_id,lat,frame,box_id,class,dist_m,dung_sai,ma_loi,muc,rule_id,ambiguous_pending,ghi_chu`
     - Mỗi hộp chỉ tính **1 lần theo mức lỗi cao nhất** (`nang` > `chinh` > `nhe`; nếu đạt thì `ma_loi` để trống hoặc `OK`, `muc` để trống).
     - Nếu hộp vướng quy tắc thuộc CR đang `cho_duyet`, đặt `ambiguous_pending=yes`.
2. **Điều phối quét 4 frame tìm E5 (`ket-qua/qc5-frames.csv`) — chạy song song 3 phút:**
   - Giao ngay 4 frame (≥ 1 frame/phần việc, ưu tiên frame thưa/trống) cho 4 người quét chéo:
     - `BAO` quét 1 frame của `L2` (hoặc `L4`)
     - `KIEN` quét 1 frame của `L3` (hoặc `L1`)
     - `KHANH` quét 1 frame của `L4` (hoặc `L2`)
     - `DIEP` quét 1 frame của `L1` (hoặc `L3`)
   - Gom kết quả vào đủ 13 cột của `ket-qua/qc5-frames.csv`:
     `lat,frame,finding_id,trang_thai,class,dist_m,ma_loi,muc,rule_id,bang_chung,nguoi_kiem,nguoi_phan_xu,ghi_chu`
     - `E5` ở `≤ 30 m` là `nang` → **Rework** dù mẫu 60 cuboid đạt!
     - `E5` ở `> 30–50 m` là `chinh`, ghi vào nhật ký frame để giao xử lý.
3. **Tính & ký quyết định (`docs/qc5.html` → `ket-qua/decision.md` & `ket-qua/qc5.pdf`):**
   - Mở `docs/qc5.html` trên trình duyệt, nhập toàn bộ số liệu tổng hợp từ `qc5.csv` & `qc5-frames.csv` (lưu ý `coverage=yes`, `scope=yes`, `frameCoverage=yes`, `logs=yes` khi đã đủ).
   - Bấm **"Tính quyết định"** → ghi nguyên văn kết quả (`Release` / `Hold` / `Rework`), tỷ lệ lỗi chính kèm **khoảng tin cậy Wilson 95%**, số frame có E5, phân bổ mẫu theo phần việc, `seed` rút mẫu, người ký (`DIEP`) và thời điểm vào `ket-qua/decision.md`.
   - Khuyên bấm **"In hoặc lưu PDF"** ngay trên `docs/qc5.html` để lưu thêm `ket-qua/qc5.pdf` (không chèn ảnh).
   - **Báo ngay cho `BAO`** chạy `python -m labkit --checkpoint qc` để qua **Gate 7** lúc 17:20!

---

### GĐ 8 & 9 · T8 (Mở Gold), T9 (Slide 5) & Kết buổi (17:20–18:00)
1. **T8 (17:20–17:35) · Lập `ket-qua/gold_report.md` (TUYỆT ĐỐI KHÔNG đưa file Gold raw vào `ket-qua/`):**
   - Ghi lại đầy đủ bảng số liệu Coach chiếu trên màn hình từ chính bộ `r2_L1..L4_K2.csv`:
     - F1 theo từng lớp (`Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`) và F1 có trọng số theo số hộp Gold.
     - Số ca ngược đầu (> 90°), sai số đáy trung bình (m), sai số kích thước trung bình (%).
     - Thống kê chuyển tiếp `T → K1` và `K1 → K2`: **bắt thật** (`sai → đúng`), **gây thêm** (`đúng → sai`), **bỏ lọt** (`sai → sai`).
     - Tính thêm chỉ số **hiệu suất** (theo mục 9.3):
       $$\text{Cuboid/giờ} = \frac{\text{Tổng cuboid trong } r2\_L1..4\_K2 \times 60}{\text{Tổng số phút gán và kiểm của cả 2 vòng (45 + 40 = 85 phút)}}$$
       và ghi riêng số hộp trong 30 m trước và sau.
   - Thảo luận cùng cả nhóm để viết **3 nhận xét có số** bắt buộc trong `gold_report.md`:
     1. Lỗi nào còn sót sau bản v1 (dẫn số F1 / số ca từ bảng Coach).
     2. Một thao tác kiểm cụ thể của K1/K2 đã **gây thêm lỗi** (dẫn số ca `gây thêm`) và cách phòng tránh.
     3. **Một ca cụ thể mà cả 3 người cùng giữ nguyên lỗi của pre-label** (không có dòng audit nào nhưng Gold cho thấy sai — dẫn `frame`, `box_id`, loại lỗi).
2. **🟢 T9 (17:35–17:50) · Soạn Slide 5 gửi `BAO` (`🟡 SYNC GATE 8`):**
   - Trình bày: tóm tắt QC 5 (số mẫu `≥ 60`, quét E5, tỷ lệ lỗi chính + khoảng tin cậy Wilson 95%, quyết định lô) + số liệu Gold + 1 bài học sâu sắc nhất từ Gold (đồng thuận ≠ đúng). **Không chèn ảnh camera/CVAT/BEV.**
   - Gửi Slide 5 và `ket-qua/gold_report.md` cho `BAO` trước **17:50**.
3. **Kết buổi (17:55–18:00):** mở `docs/lab-day24.html#exit` làm 3 câu Exit ticket nộp Coach; kiểm tra link fork Public sau khi `BAO` push xong và tự nộp URL lên LMS trước hạn.
