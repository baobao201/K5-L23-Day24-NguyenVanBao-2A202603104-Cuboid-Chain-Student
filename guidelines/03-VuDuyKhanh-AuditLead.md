# Guideline Chi Tiết Thành Viên 3 · Vũ Duy Khanh (Audit Lead)

- **Họ và tên:** Vũ Duy Khanh (`2A202603142`)
- **GitHub:** `@o0DzeroK0o`
- **Bí danh chuẩn trong toàn bộ CSV/MD:** `KHANH`
- **Phần việc làm Tác giả (`T`):** `L3` (6 frame vị trí 13–18 trong `local/frames.txt`, CVAT lưu trên **máy của KHANH**)
- **Vai phụ trách cố định:** **Audit Lead** (gom nhật ký Vòng 1 & 2, chạy `audit_report.py`, soạn `member_report_v0.md` & `member_report_v1.md`, kiểm soát đủ 28 file snapshot)
- **Các lượt làm việc trong dây chuyền:**
  - **Vòng 1 (`schedule.csv`):** Lượt 1 làm `T` của `L3` (máy `KHANH`) → Lượt 2 sang **máy `KIEN`** làm `K1` của `L2` → Lượt 3 sang **máy `BAO`** làm `K2` của `L1`
  - **Vòng 2 (`schedule_r2.csv`):** Lượt 1 làm `T` của `L3` (máy `KHANH`) → Lượt 2 sang **máy `BAO`** làm `K1` của `L1` → Lượt 3 sang **máy `KIEN`** làm `K2` của `L2`

---

## 1. Danh mục thư mục & file bạn trực tiếp tạo / sở hữu

| Thư mục / Đường dẫn file | Mục đích | Commit lên Git? |
|---|---|---|
| `data/` | Giải nén Data-VF của Coach (hoặc để ngoài repo) | ❌ **KHÔNG COMMIT** |
| `local/frames_L3.txt` | 6 mã frame riêng của `L3` (chép sang repo Day 14) | ❌ Không |
| `local/pp_L3.json`, `local/pre_L3.csv` | Output PointPillars Day 14 và CSV pre-label của `L3` | ❌ Không |
| `local/rule_khanh.py` | File nháp hàm `rule_ghost_ground(box, ctx)` ở T4 gửi `BAO` | ❌ Không |
| `local/audit_r1_L2_K1.csv`, `local/audit_r1_L1_K2.csv` | Nhật ký bạn ghi ở Vòng 1 | ❌ Không |
| `local/audit_r2_L1_K1.csv`, `local/audit_r2_L2_K2.csv` | Nhật ký bạn ghi ở Vòng 2 | ❌ Không |
| `ket-qua/audit_log_r1.csv` | Nhật ký Vòng 1 tổng hợp từ cả 4 người (13 cột) | ✅ **COMMIT** |
| `ket-qua/audit_report_r1.json` | Báo cáo JSON chạy từ `scripts/audit_report.py` Vòng 1 | ✅ **COMMIT** |
| `ket-qua/member_report_v0.md` | Báo cáo điểm yếu Vòng 1 + hành động & mục tiêu V2 | ✅ **COMMIT** |
| `ket-qua/audit_log_r2.csv` | Nhật ký Vòng 2 tổng hợp từ cả 4 người (14 cột) | ✅ **COMMIT** |
| `ket-qua/audit_report_r2.json` | Báo cáo JSON chạy từ `scripts/audit_report.py` Vòng 2 | ✅ **COMMIT** |
| `ket-qua/member_report_v1.md` | Báo cáo kết quả cải thiện V2 + tính 7 điểm + 3 kết luận | ✅ **COMMIT** |
| `ket-qua/snapshots/r0_L3.csv` | Snapshot pre-label gốc của `L3` | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L3_T.csv` | Snapshot sau Lượt 1 của `L3` (máy `KHANH`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L2_K1.csv` | Snapshot sau Lượt 2 bạn kiểm `L2` (xuất trên máy `KIEN`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L1_K2.csv` | Snapshot sau Lượt 3 bạn kiểm `L1` (xuất trên máy `BAO`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L3_T.csv` | Snapshot Vòng 2 Lượt 1 của `L3` | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L1_K1.csv` | Snapshot Vòng 2 Lượt 2 bạn kiểm `L1` (xuất trên máy `BAO`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L2_K2.csv` | Snapshot Vòng 2 Lượt 3 bạn kiểm `L2` (xuất trên máy `KIEN`) — **bản v1 của L2** | ✅ **COMMIT** |
| `local/slide3_caithien.pdf` (hoặc PPTX/PDF) | Slide 3 trình bày gửi `BAO` ghép `present.pdf` | ❌ Gửi `BAO` |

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
3. **Chuẩn bị sẵn file mẫu audit cho cả 4 người dùng luôn từ đầu buổi:**
   - Copy sẵn `templates/audit_log_r1.csv` → `ket-qua/audit_log_r1.csv` và `templates/audit_log_r2.csv` → `ket-qua/audit_log_r2.csv` để giữ nguyên đúng chính tả 13 cột (V1) và 14 cột (V2).
   - Nhắc cả nhóm quy ước điền CSV ngay từ đầu:
     - Bí danh chỉ dùng: `BAO`, `KIEN`, `KHANH`, `DIEP` (không dấu, viết hoa).
     - `luot` chỉ điền `2` (K1) hoặc `3` (K2).
     - `muc`: `nang`, `chinh`, `nhe`; `da_sua`: `co`, `khong`; `nguon_loi`: `T`, `K1`, `PL`.
     - **Tuyệt đối không để trống `ma_loi`** và phải ghi bằng chứng ngắn vào `ghi_chu` (ví dụ: `"E2: đáy hở 0.45m ở side view, R-N01-02"`).

---

### GĐ 1 · Điểm danh & Nhận phần việc (14:00–14:10) 🔴 ĐỢI GATE 1 TỪ BAO
- **🔴 ĐỢI `BAO`** gửi `local/frames.txt`, `ket-qua/schedule.csv`, `ket-qua/session.md`.
- Xác nhận dòng `L3` trong `ket-qua/schedule.csv`: `T = KHANH`, `K1 = DIEP`, `K2 = BAO`, lấy đúng **6 mã frame của `L3`**.

---

### GĐ 2 · T1 (Góp ý Guideline) & T2 (Tạo task CVAT `L3`, nạp Pre-label) (14:10–14:45) 🟢 SONG SONG
1. Lưu 6 mã frame của `L3` vào `local/frames_L3.txt` (mỗi mã 1 dòng) và copy sang repo Day 14.
2. Tạo task CVAT 3D `L3` trên máy bạn (từ gốc repo Day 14, thay `NHOMXX` theo mã nhóm thật):
   ```powershell
   python scripts/vf_cvat.py prelabel --student DAY24-NHOMXX-L3 --task A --data "DUONG_DAN_DATA_VF" --frames frames_L3.txt --host http://localhost:8080 --user TEN_DANG_NHAP
   ```
3. Chạy PointPillars bằng `best_config.json` chung của nhóm (từ gốc repo Day 14):
   ```powershell
   python scripts/pp_prelabel.py --data "DUONG_DAN_DATA_VF" --frames frames_L3.txt --out local/pp_L3.json --config best_config.json
   ```
4. Nạp pre-label vào task `L3` và xuất `r0_L3.csv` (từ gốc repo Day 24, thay `TASK_L3`):
   ```powershell
   Copy-Item "DUONG_DAN_REPO_DAY14\local\pp_L3.json" "local\pp_L3.json" -Force
   python scripts/prelabel.py to-csv local/pp_L3.json --out local/pre_L3.csv
   python scripts/prelabel.py push local/pre_L3.csv --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L3
   python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L3 --out ket-qua/snapshots/r0_L3.csv
   ```
5. Gửi `TASK_L3` ID cho `BAO`, đọc góp ý nhanh bản nháp `guideline_v0.md` cho `KIEN` (nhất là phần định nghĩa bằng chứng để lát nữa bạn gom audit không bị thiếu cột).

🟡 **SYNC GATE 2 (14:45):** Đợi `KIEN` chốt `guideline_v0.md` và cả 4 máy xuất xong `r0_L1..L4.csv`.

---

### GĐ 3 · T3 Dây chuyền Vòng 1 (14:45–15:30 · 3 lượt × 15 phút) 🟢 SONG SONG 3 LƯỢT
1. **Lượt 1 (14:45–15:00) · Bạn làm `T` của `L3` trên máy `KHANH`:**
   - Sửa pre-label 6 frame `L3` theo `guideline_v0.md`.
   - Save trên CVAT và xuất:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L3 --out ket-qua/snapshots/r1_L3_T.csv
     ```
2. **Lượt 2 (15:01–15:15) · Bạn sang máy `KIEN` làm `K1` của `L2`:**
   - Kiểm tra 6 frame `L2` trên **máy `KIEN`**, sửa lỗi tìm được.
   - Ghi nhật ký vào `local/audit_r1_L2_K1.csv` (13 cột: `round=1`, `lat=L2`, `tac_gia=KIEN`, `nguoi_kiem=KHANH`, `luot=2`, `box_id` lấy từ `r1_L2_T.csv`).
   - Save CVAT trên máy `KIEN`, xuất `r1_L2_K1.csv`.
3. **Lượt 3 (15:16–15:30) · Bạn sang máy `BAO` làm `K2` của `L1`:**
   - Kiểm tra bản đã qua `BAO` (`T`) và `KIEN` (`K1`) tại **máy `BAO`**. Soi kỹ ít nhất 3–5 hộp dễ sót (xe xa, xe đỗ ngược đầu, đáy lơ lửng) và bắt cả lỗi do `K1` sửa hỏng (`nguon_loi=K1`).
   - Ghi vào `local/audit_r1_L1_K2.csv` (`round=1`, `lat=L1`, `tac_gia=BAO`, `nguoi_kiem=KHANH`, `luot=3`, `box_id` lấy từ `r1_L1_K1.csv`).
   - Save CVAT trên máy `BAO`, xuất `r1_L1_K2.csv`.

---

### GĐ 4 · T4 (Ưu tiên gom Audit mở Gate 4A + Viết 1 hàm `rule_*`) & T5 (`member_report_v0.md`) (15:30–16:25)
> [!IMPORTANT]
> **Nhiệm vụ mở khóa cả nhóm trong 5 phút đầu (15:30–15:35):** `BAO` (chạy `script_eval.py`) và `KIEN` (làm `cr_form.csv`) đều đang **ĐỢI** `ket-qua/audit_log_r1.csv` & `ket-qua/audit_report_r1.json` từ bạn! Hãy thu và gom audit trước, rồi mới viết hàm `rule_*`.

1. **🔴 ĐỢI Gate 3 (15:30) thu 8 file audit nháp từ 4 người** (`BAO`, `KIEN`, `KHANH`, `DIEP` mỗi người 2 file lượt 2 & lượt 3) → **Gom thành `ket-qua/audit_log_r1.csv`:**
   - Rà nhanh:
     - Đủ đúng 13 cột header của `templates/audit_log_r1.csv`.
     - **≥ 90% số dòng** có đủ `ma_loi`, `muc`, `nguon_loi`, và bằng chứng ở `ghi_chu` (tốt nhất là 100%).
     - Không có dòng nào trống `ma_loi`, sai bí danh (`BAO/KIEN/KHANH/DIEP`), hoặc `luot` khác `2`/`3`.
   - Chạy ngay lệnh tổng hợp:
     ```powershell
     python scripts/audit_report.py ket-qua/audit_log_r1.csv --schedule ket-qua/schedule.csv --out ket-qua/audit_report_r1.json
     ```
   - **Gửi ngay `ket-qua/audit_log_r1.csv` và `ket-qua/audit_report_r1.json` cho `BAO` và `KIEN`** → **Mở Gate 4A (~15:35)!**
2. **🟢 SONG SONG (15:35–15:50): Viết hàm `rule_ghost_ground(box, ctx)` trong `local/rule_khanh.py` gửi `BAO`:**
   - Logic bắt lỗi `E6` (hộp ma chỉ ôm mặt đất/vỉa hè, ít điểm nhô lên khỏi nền):
     ```python
     def rule_ghost_ground(box, ctx):
         pts = ctx.points_in_box(box)
         ground = ctx.ground_z(box)
         if ground is None or len(pts) == 0:
             return []
         above = int(np.count_nonzero(pts[:, 2] > ground + 0.25))
         if above < 5 or (above / len(pts)) < 0.15:
             return ["E6"]
         return []
     ```
   - Gửi ngay cho **`BAO`** trước **15:50** (`🟡 SYNC GATE 4B`).
3. **🟢 T5 (15:50–16:25): Soạn `ket-qua/member_report_v0.md` theo đúng khuôn mục 8.3:**
   - Đọc 2 mảng trong `ket-qua/audit_report_r1.json`: `loi_tac_gia` (Bảng 1) và `loi_con_ton_sau_k1` (Bảng 2).
   - Điền **Bảng 1 · Mã lỗi × tác giả** (`BAO`, `KIEN`, `KHANH`, `DIEP` × `E1..E8`, `Tổng`).
   - Điền **Bảng 2 · Lỗi bị bỏ lọt × người kiểm** (K1 bỏ, K2 mới bắt, thêm cột `Gây thêm` đếm các dòng có `nguon_loi=K1`).
   - Thu **1 điểm yếu (có số)** + **1 hành động đo được** + **chỉ số V1 & mục tiêu V2 (khác số V1)** từ từng thành viên (`BAO`, `KIEN`, `KHANH`, `DIEP`).
     - *Gợi ý đơn vị chuẩn để so sánh 2 vòng:* **"số lỗi [mã E?] của [người] trên 10 hộp"** (hoặc tỷ lệ % lỗi trên tổng hộp làm), đo cùng cách ở V1 và V2!
   - Điền bảng **Lỗi lặp lại cả nhóm → mã đề xuất đổi quy tắc (`ĐX-01..03`)** (khớp với `cr_form.csv` của `KIEN`).
   - **BẮT BUỘC giữ dòng lưu ý cuối file:** `"Báo cáo này là phản hồi nghề nghiệp, không dùng để xếp hạng."` (Tránh bị trừ 5 điểm Rubric).

---

### GĐ 5 & 6 · T6 Dây chuyền Vòng 2 có Cổng QC (16:25–17:10)
1. **🔴 ĐỢI Gate 5 (16:30):** nhận `guideline_v1.md` (`KIEN`), `schedule_r2.csv` + `checks.py` (`BAO`). Xác nhận lịch Vòng 2 của bạn: `T` = `L3`, `K1` = `L1`, `K2` = `L2`.
2. **🟢 T6 Vòng 2 (16:30–17:10 · 3 lượt × ~13 phút + Cổng QC):**
   - **Lượt 1 (16:30–16:43) · Bạn làm `T` của `L3` trên máy `KHANH` (theo `guideline_v1.md`):**
     - Chạy Cổng QC `checks.py` qua file tạm, xử lý hết cờ (hoặc ghi lý do), rồi xuất:
       ```powershell
       python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L3 --out ket-qua/snapshots/r2_L3_T.csv
       ```
   - **Lượt 2 (16:44–16:56) · Bạn sang máy `BAO` làm `K1` của `L1`:**
     - Kiểm bản `r2_L1_T.csv` trên **máy `BAO`**, ghi vào `local/audit_r2_L1_K1.csv` (**14 cột** theo `templates/audit_log_r2.csv`, điền thêm `co_bi_script_co` = `co` nếu hộp đó bị `checks.py` gắn cờ ở Cổng QC, `khong` nếu script không cờ).
     - Chạy Cổng QC `checks.py`, Save và xuất `r2_L1_K1.csv`.
   - **Lượt 3 (16:57–17:10) · Bạn sang máy `KIEN` làm `K2` của `L2`:**
     - Kiểm bản `r2_L2_K1.csv` trên **máy `KIEN`**, bắt cả lỗi `K1` (`DIEP`) làm hỏng nếu có.
     - Ghi vào `local/audit_r2_L2_K2.csv` (14 cột, `round=2`, `lat=L2`, `tac_gia=KIEN`, `nguoi_kiem=KHANH`, `luot=3`).
     - Chạy Cổng QC `checks.py`, Save và xuất `r2_L2_K2.csv` (đây là **bản nhãn v1** của `L2`!).

🟡 **SYNC GATE 6 (17:10):** Thu ngay 8 file audit nháp R2 từ 4 người và kiểm tra đủ đúng **28 file** trong `ket-qua/snapshots/` (`4 × r0` + `12 × r1` + `12 × r2`).

---

### GĐ 7–9 · Gom Audit R2, `member_report_v1.md` (Tính 7 điểm), Slide 3 & Kết buổi (17:10–18:00) 🟢 SONG SONG
1. **T7 (17:10–17:18) · Gom `ket-qua/audit_log_r2.csv` & chạy `audit_report.py`:**
   - Gộp 8 file audit R2 thành `ket-qua/audit_log_r2.csv` (đủ 14 cột, ≥ 90% có mã lỗi, mức và bằng chứng), rồi chạy:
     ```powershell
     python scripts/audit_report.py ket-qua/audit_log_r2.csv --schedule ket-qua/schedule_r2.csv --out ket-qua/audit_report_r2.json
     ```
   - **Gửi ngay `ket-qua/audit_log_r2.csv` cho `BAO`** (để chạy `script_eval.py` R2 & `labkit --checkpoint qc`) và cho **`DIEP`** đối chiếu QC 5!
   - Phụ `DIEP` quét nhanh **1 frame E5** (không thuộc `L3`) trong 3 phút và báo kết quả lại cho `DIEP`.
2. **T7–T8 (17:18–17:35) · Hoàn tất `ket-qua/member_report_v1.md`:**
   - Dựa trên `audit_report_r2.json` và số hộp trong các snapshot V1 vs V2, đo lại **đúng chỉ số cá nhân của cả 4 người** trên **cùng định nghĩa, đơn vị và cơ sở so sánh** với `member_report_v0.md`.
   - Tính chính xác **Tỷ lệ đạt mục tiêu** cho từng người theo đúng công thức Rubric:
     $$\text{Tỷ lệ} = \text{clip}\left(\frac{\text{số vòng 2} - \text{số vòng 1}}{\text{mục tiêu} - \text{số vòng 1}},\ 0,\ 1\right)$$
     *(Ví dụ: V1 = `2.0` lỗi/10 hộp, Mục tiêu = `1.0`, V2 = `1.5` → `(1.5 - 2.0)/(1.0 - 2.0) = 0.50` = 50%. Giữ nguyên hoặc xấu đi → `0`.)*
   - Tính **Điểm cải thiện dự kiến của nhóm** = `7 × trung bình tỷ lệ của 4 thành viên`.
   - Thêm bảng kết quả V2, ghi rõ việc đã đổi vai `K1 ↔ K2`, giải thích biến động số hộp / phần việc / Đơn đổi YC, và viết **3 dòng kết luận có số** (không nhận xét cảm tính, không xếp hạng người).
3. **T9 (17:35–17:50) · Soạn Slide 3 gửi `BAO`:**
   - Slide 3 tóm tắt: Bảng Điểm yếu V1 → Hành động → Kết quả V2 của cả 4 người + tỷ lệ đạt mục tiêu & điểm cải thiện (`/7`). Không chèn ảnh camera/CVAT/BEV. Gửi `BAO` trước **17:50** (`🟡 SYNC GATE 8`).
4. **Kết buổi (17:55–18:00):** góp ý cho `DIEP` hoàn thiện `gold_report.md`; mở `docs/lab-day24.html#exit` làm 3 câu Exit ticket nộp Coach; đợi `BAO` push xong thì tự mở link fork kiểm tra và nộp URL lên LMS trước hạn.
