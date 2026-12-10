# Guideline Chi Tiết Thành Viên 1 · Nguyễn Văn Bảo (Team Lead & Script Lead)

- **Họ và tên:** Nguyễn Văn Bảo (`2A202603104`)
- **GitHub:** `@baobao201`
- **Bí danh chuẩn trong toàn bộ CSV/MD:** `BAO`
- **Phần việc làm Tác giả (`T`):** `L1` (6 frame đầu: vị trí 1–6 trong `local/frames.txt`, CVAT lưu trên **máy của BAO**)
- **Vai phụ trách cố định:** **Team Lead & Script Lead** (kiêm Điều phối lịch chuyền & nộp bài theo quy ước nhóm 4 người)
- **Các lượt làm việc trong dây chuyền:**
  - **Vòng 1 (`schedule.csv`):** Lượt 1 làm `T` của `L1` (máy `BAO`) → Lượt 2 sang **máy `DIEP`** làm `K1` của `L4` → Lượt 3 sang **máy `KHANH`** làm `K2` của `L3`
  - **Vòng 2 (`schedule_r2.csv`):** Lượt 1 làm `T` của `L1` (máy `BAO`) → Lượt 2 sang **máy `KHANH`** làm `K1` của `L3` → Lượt 3 sang **máy `DIEP`** làm `K2` của `L4`

---

## 1. Danh mục thư mục & file bạn trực tiếp tạo / sở hữu

| Thư mục / Đường dẫn file | Mục đích | Commit lên Git? |
|---|---|---|
| `data/` | Giải nén Data-VF của Coach (nếu đặt trong repo) | ❌ **KHÔNG COMMIT** |
| `local/frames.txt` | 24 mã frame `sSSfII` theo đúng thứ tự Coach giao | ❌ Không (`local/` bị ignore) |
| `local/frames_L1.txt` | 6 mã frame riêng của `L1` (chép sang repo Day 14) | ❌ Không |
| `local/pp_L1.json`, `local/pre_L1.csv` | Kết quả PointPillars Day 14 và CSV pre-label của `L1` | ❌ Không |
| `local/audit_r1_L4_K1.csv`, `local/audit_r1_L3_K2.csv` | Nhật ký bạn ghi ở Vòng 1 để gửi `KHANH` gom | ❌ Không |
| `local/audit_r2_L3_K1.csv`, `local/audit_r2_L4_K2.csv` | Nhật ký bạn ghi ở Vòng 2 để gửi `KHANH` gom | ❌ Không |
| `TEAM.md` & `ket-qua/TEAM.md` | Bảng phân vai T/K1/K2 và 4 vai cố định | ✅ **COMMIT** |
| `ket-qua/session.md` | Mã nhóm, SEED, SHA256 `frames.txt`, lịch & ghi chú đổi V2 | ✅ **COMMIT** |
| `ket-qua/schedule.csv`, `ket-qua/schedule_r2.csv` | Lịch chuyền Vòng 1 & Vòng 2 sinh bởi `scripts/session.py` | ✅ **COMMIT** |
| `ket-qua/snapshots/r0_L1.csv` | Snapshot pre-label gốc của `L1` | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L1_T.csv` | Snapshot sau Lượt 1 của `L1` (trên máy `BAO`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L4_K1.csv` | Snapshot sau Lượt 2 bạn kiểm `L4` (xuất trên máy `DIEP`, copy về repo) | ✅ **COMMIT** |
| `ket-qua/snapshots/r1_L3_K2.csv` | Snapshot sau Lượt 3 bạn kiểm `L3` (xuất trên máy `KHANH`, copy về repo) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L1_T.csv` | Snapshot Vòng 2 Lượt 1 của `L1` | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L3_K1.csv` | Snapshot Vòng 2 Lượt 2 bạn kiểm `L3` (xuất trên máy `KHANH`) | ✅ **COMMIT** |
| `ket-qua/snapshots/r2_L4_K2.csv` | Snapshot Vòng 2 Lượt 3 bạn kiểm `L4` (xuất trên máy `DIEP`) | ✅ **COMMIT** |
| `ket-qua/checks.py` | Script kiểm lỗi (3 luật mẫu + 4 luật mới = 7 luật) | ✅ **COMMIT** |
| `ket-qua/flags_eval_r1.csv`, `ket-qua/script_eval_r1.json` | Cờ & số đo `script_eval.py` Vòng 1 | ✅ **COMMIT** |
| `ket-qua/flags_eval_r2.csv`, `ket-qua/script_eval_r2.json` | Cờ & số đo `script_eval.py` Vòng 2 | ✅ **COMMIT** |
| `ket-qua/bev/` | Ảnh BEV + side view dựng bởi `bev_viz.py` để soi cờ nhầm | ❌ **KHÔNG COMMIT** |
| `ket-qua/script_report.md` | Báo cáo script: recall/precision, tử/mẫu số, ví dụ cờ đúng & nhầm | ✅ **COMMIT** |
| `ket-qua/present.pdf` | File trình bày cuối buổi đủ 5 slide (ghép bài của cả 4 người) | ✅ **COMMIT** |

---

## 2. Hướng dẫn chi tiết từng bước

### GĐ 0 · Chuẩn bị trước buổi lab 🟢 SONG SONG CẢ NHÓM
1. **Kiểm tra fork Public & quyền collaborator:**
   - Theo `SUBMISSION.md`, fork nộp phải để **Public** và đặt tên đúng mẫu `K5-<Level>-DAY24-<TenNhom>-CuboidChain` (ví dụ `K5-L23-DAY24-Nhom01-CuboidChain`). Nếu repo hiện tại dùng làm repo nộp, kiểm tra Settings → đổi tên / visibility **Public** nếu cần; hoặc tạo fork đúng chuẩn rồi mời 3 bạn vào làm **Collaborator**: `@TrungKien0905`, `@o0DzeroK0o`, `@diepnguyentuan`.
2. **Tạo thư mục làm việc cục bộ trên PowerShell** (chạy tại gốc repo):
   ```powershell
   New-Item -ItemType Directory -Force -Path local, ket-qua, ket-qua/snapshots, ket-qua/bev | Out-Null
   ```
3. **Bật CVAT local & kiểm tra môi trường Python (≥ 3.11):**
   - Kiểm tra phiên bản CVAT tại `http://localhost:8080/api/server/about` (cần nhánh `2.83+`), cài SDK khớp 2 số đầu và chạy `check_setup.py`:
   ```powershell
   python -m pip install -r requirements.txt "cvat-sdk==2.83.*" matplotlib
   python check_setup.py --cvat-url http://localhost:8080 --cvat-user TEN_DANG_NHAP --data-vf "DUONG_DAN_DATA_VF"
   ```
4. **Kiểm tra biến môi trường tiện lợi khi chạy lệnh SDK:** bạn có thể đặt tạm trong phiên PowerShell để không phải gõ mật khẩu nhiều lần (KHÔNG lưu vào `.env` hay commit):
   ```powershell
   $env:CVAT_PASSWORD = "MAT_KHAU_CVAT_CUA_BAN"
   ```

---

### GĐ 1 · Điểm danh, nhận frame & phát lịch chuyền (14:00–14:10) 🟡 SYNC GATE 1
> **Bạn là người mở cổng Gate 1:** Cả 3 bạn kia đang chờ `schedule.csv` và `frames.txt` từ bạn. Làm xong bước này gửi ngay cho nhóm (hoặc push Git).

1. Nhận từ Coach: **Mã nhóm**, **SEED**, và **24 mã frame** (`sSSfII`).
2. Tạo file `local/frames.txt` (mỗi dòng đúng 1 mã frame theo thứ tự Coach giao, tổng 24 dòng, UTF-8 không BOM):
   ```powershell
   @"
   s01f00
   ... (đủ 24 dòng theo thứ tự Coach cấp)
   "@ | Set-Content -Path local/frames.txt -Encoding utf8
   ```
3. Chạy `scripts/session.py` để sinh lịch chuyền Vòng 1 và **ghi lại dòng SHA256** in ra trên terminal:
   ```powershell
   python scripts/session.py local/frames.txt BAO KIEN KHANH DIEP --out ket-qua/schedule.csv
   ```
4. Tạo file `ket-qua/session.md` với nội dung:
   - Mã nhóm, lớp, ngày thực hành, SEED của Coach.
   - Chuỗi `SHA256 danh sách frame` vừa in trên terminal.
   - Bảng 4 thành viên (Họ tên, MSSV, GitHub, Bí danh `BAO/KIEN/KHANH/DIEP`, Phần việc, Vai cố định).
   - Bảng lịch chuyền Vòng 1 copy từ `ket-qua/schedule.csv`.
5. Điền bảng Vòng 1 và 4 vai cố định vào `TEAM.md` ở gốc repo, rồi copy sang `ket-qua/TEAM.md` (vì `labkit --checkpoint submit` kiểm `ket-qua/TEAM.md`):
   ```powershell
   Copy-Item TEAM.md ket-qua/TEAM.md -Force
   ```
6. **Gửi ngay cho cả nhóm** (qua chat/Git): `local/frames.txt`, `ket-qua/schedule.csv`, `ket-qua/session.md` và thông báo **"Đã mở Gate 1"**.

---

### GĐ 2 · T1 (Góp ý Guideline) & T2 (Tạo task CVAT `L1`, nạp Pre-label) (14:10–14:45) 🟢 SONG SONG
> Song song khi `KIEN` viết `guideline_v0.md`, bạn vừa góp ý quy tắc vừa chạy Day 14 cho `L1` và chọn `best_config.json` chung cho nhóm.

1. **Chốt `best_config.json` chung của nhóm (5 phút):** hỏi 3 bạn xem ai có `best_config.json` tốt nhất từ Day 14; nếu có nhiều bản, chọn bản có `chi_phi_sua` thấp nhất (hoặc dùng mặc định nếu không ai mang) rồi chia sẻ chung cho cả 4 máy.
2. **Tạo file 6 frame của `L1`:** lấy 6 mã ở cột `frames` dòng `L1` của `ket-qua/schedule.csv`, lưu vào `local/frames_L1.txt` (mỗi mã 1 dòng) và copy sang thư mục gốc repo Day 14 (`K5-L23-Day14-PointPillars-Prelabel`).
3. **Tạo task CVAT 3D trên máy của bạn** (từ gốc repo Day 14, thay `NHOMXX` bằng mã nhóm thật):
   ```powershell
   python scripts/vf_cvat.py prelabel --student DAY24-NHOMXX-L1 --task A --data "DUONG_DAN_DATA_VF" --frames frames_L1.txt --host http://localhost:8080 --user TEN_DANG_NHAP
   ```
   - Ghi lại **Task ID** (số nguyên trong URL) vào `ket-qua/session.md`.
   - Mở job trên `http://localhost:8080`, kiểm đủ 6 frame và có ảnh camera đi kèm. *(Nếu Coach đã tạo sẵn task cho máy bạn, bỏ qua lệnh `vf_cvat.py`, chỉ mở kiểm đủ 6 frame.)*
4. **Chạy PointPillars (từ gốc repo Day 14)** tạo pre-label cho `L1`:
   ```powershell
   python scripts/pp_prelabel.py --data "DUONG_DAN_DATA_VF" --frames frames_L1.txt --out local/pp_L1.json --config best_config.json
   ```
   *(Bỏ `--config best_config.json` nếu dùng mặc định.)*
5. **Nạp pre-label vào task CVAT `L1` & xuất `r0_L1.csv`** (chạy tại gốc repo Day 24, thay `TASK_L1` bằng Task ID thật):
   ```powershell
   Copy-Item "DUONG_DAN_REPO_DAY14\local\pp_L1.json" "local\pp_L1.json" -Force
   python scripts/prelabel.py to-csv local/pp_L1.json --out local/pre_L1.csv
   python scripts/prelabel.py push local/pre_L1.csv --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L1
   python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L1 --out ket-qua/snapshots/r0_L1.csv
   ```
6. **Phối hợp với `KIEN` (T1):** đọc và duyệt nhanh `ket-qua/guideline_v0.md` trước 14:45 (đảm bảo có ≥ 5 Rule ID đo được, tối đa 1 trang).

🟡 **SYNC GATE 2 (14:45):** Chỉ bắt đầu Vòng 1 khi đã có `ket-qua/guideline_v0.md` từ `KIEN` và cả 4 người đều đã xuất xong `r0_L1..L4.csv`.

---

### GĐ 3 · T3 Dây chuyền Vòng 1 (14:45–15:30 · 3 lượt × 15 phút) 🟢 SONG SONG 3 LƯỢT
> **Lưu ý:** Dùng cuboid chế độ **Shape** (không tạo Track). Luôn bấm **Save** trên CVAT trước khi xuất snapshot. Xuất snapshot xong mới chuyền máy! Nếu lỡ cần xuất lại, phải xóa hoặc dời file CSV cũ đi vì `export_snapshot.py` mở file chế độ `x` (không ghi đè).

1. **Lượt 1 (14:45–15:00) · Bạn làm `T` của `L1` trên máy `BAO`:**
   - Sửa pre-label cả 6 frame của `L1` theo `guideline_v0.md` (xóa hộp ma, thêm hộp thiếu, sửa hướng đầu dựa vào camera, hạ đáy chạm mặt đường ở view Side, chỉnh kích thước & tâm, bật/tắt `occluded`).
   - Lưu job trên CVAT, xuất snapshot ngay:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L1 --out ket-qua/snapshots/r1_L1_T.csv
     ```
2. **Lượt 2 (15:01–15:15) · Bạn sang máy `DIEP` làm `K1` của `L4`:**
   - Mở CVAT ngay trên **máy của `DIEP`**, dùng 4 góc nhìn + ảnh camera để kiểm từng hộp của `L4`, sửa trực tiếp các hộp sai.
   - Mở file `local/audit_r1_L4_K1.csv` (13 cột theo `templates/audit_log_r1.csv`), ghi **mỗi lỗi tìm được** thành 1 dòng:
     - `round=1`, `lat=L4`, `tac_gia=DIEP`, `nguoi_kiem=BAO`, `luot=2`
     - `box_id` lấy đúng ID trong `r1_L4_T.csv` (để trống nếu là `E5` thiếu vật)
     - `nguon_loi` là `T` hoặc `PL`, ghi rõ bằng chứng vào `ghi_chu`.
   - Lưu CVAT trên máy `DIEP`, xuất `r1_L4_K1.csv` và copy cả `r1_L4_K1.csv` + `local/audit_r1_L4_K1.csv` về máy bạn / folder chung.
3. **Lượt 3 (15:16–15:30) · Bạn sang máy `KHANH` làm `K2` của `L3`:**
   - Kiểm lại bản đã qua `KHANH` (`T`) và `DIEP` (`K1`) ngay trên **máy của `KHANH`**.
   - **Bắt buộc tìm cả lỗi do `K1` sửa hỏng** (ghi `nguon_loi=K1`), lỗi của `KHANH` (`nguon_loi=T`) hoặc lỗi từ pre-label mà cả hai người trước giữ nguyên (`nguon_loi=PL`).
   - Ghi vào `local/audit_r1_L3_K2.csv` (`round=1`, `lat=L3`, `tac_gia=KHANH`, `nguoi_kiem=BAO`, `luot=3`, `box_id` lấy từ `r1_L3_K1.csv`).
   - Lưu CVAT, xuất `r1_L3_K2.csv` và copy cùng `local/audit_r1_L3_K2.csv` về.
4. **Kiểm soát Gate 3 (15:30) 🟡 SYNC GATE 3:**
   - Gửi `local/audit_r1_L4_K1.csv` và `local/audit_r1_L3_K2.csv` cho **`KHANH`** ngay lập tức.
   - Gom đủ 16 file snapshot Vòng 1 (`r0_L1..4.csv`, `r1_L1..4_{T,K1,K2}.csv`) vào `ket-qua/snapshots/`.
   - **ĐỢI `KHANH` gửi `ket-qua/audit_log_r1.csv` và `KIEN` gửi `ket-qua/guideline_v0.md`**, sau đó chạy:
     ```powershell
     python -m labkit --checkpoint round-1
     ```
   - Chạy thêm lệnh đo chi phí sửa pre-label cho `L1` (gửi kết quả cho `KIEN` làm Slide 1):
     ```powershell
     python scripts/prelabel.py cost ket-qua/snapshots/r0_L1.csv ket-qua/snapshots/r1_L1_K2.csv
     ```

---

### GĐ 4 · T4 (Sprint Script) & T5 (Đóng góp mục tiêu V2) (15:30–16:25)
1. **🟢 SONG SONG NGAY LÚC 15:30 (không cần đợi `KHANH` gom audit xong):**
   - Chép starter thành `ket-qua/checks.py`:
     ```powershell
     Copy-Item scripts/checks_starter.py ket-qua/checks.py
     ```
   - Bạn viết hàm `rule_overlap(box, ctx)` (mã `R_OVERLAP`, trả về `["E6"]` khi có hộp hàng xóm trong `ctx.neighbors(box, 10.0)` có BEV-IoU > 0.30). Có thể chép các hàm `corners`, `area`, `clip`, `cross`, `bev_iou` từ `scripts/prelabel.py` vào `ket-qua/checks.py` để tính chính xác BEV-IoU cho hộp xoay theo `yaw`.
   - Đốc thúc `KIEN`, `KHANH`, `DIEP` hoàn thành 3 hàm `rule_yaw_align`, `rule_ghost_ground`, `rule_center_offset` và gửi bạn trước **15:50** (`🟡 SYNC GATE 4B`).
2. **🔴 ĐỢI Gate 4A (`KHANH` xong `audit_log_r1.csv`) & Gate 4B (nhận đủ 3 hàm `rule_*`):**
   - Ghép đủ **7 hàm `rule_*`** vào `ket-qua/checks.py` (`rule_day`, `rule_size`, `rule_pts`, `rule_overlap`, `rule_yaw_align`, `rule_ghost_ground`, `rule_center_offset`).
   - Chạy thử nghiệm một snapshot để chắc chắn không lỗi cú pháp:
     ```powershell
     python ket-qua/checks.py ket-qua/snapshots/r1_L1_T.csv --data-vf "DUONG_DAN_DATA_VF" --out ket-qua/flags.csv
     ```
   - Chạy đánh giá toàn bộ Vòng 1 (lưu ý `script_eval.py` chạy tự động trên `_T` và `_K1`, không chạy trên `_K2`):
     ```powershell
     python scripts/script_eval.py ket-qua/checks.py ket-qua/audit_log_r1.csv --snapshots ket-qua/snapshots --schedule ket-qua/schedule.csv --data-vf "DUONG_DAN_DATA_VF" --round 1 --flags-out ket-qua/flags_eval_r1.csv --out ket-qua/script_eval_r1.json
     ```
   - Mở các cờ `khop_audit=0` bằng `bev_viz.py` (cùng `DIEP` xem ảnh trong `ket-qua/bev/` để phân biệt đâu là **cờ nhầm** thật sự và đâu là **lỗi thật bị người kiểm bỏ sót**):
     ```powershell
     python scripts/bev_viz.py ket-qua/flags_eval_r1.csv --snapshot ket-qua/snapshots/r1_L1_T.csv --data-vf "DUONG_DAN_DATA_VF" --checks ket-qua/checks.py --out ket-qua/bev/r1_L1_T
     ```
     *(Chạy tương tự cho các snapshot `_T`, `_K1` khác có cờ `khop_audit=0`.)*
3. **Viết phần Vòng 1 của `ket-qua/script_report.md`:**
   - Bảng mô tả 7 luật (tên hàm, mã `R_*`, mã lỗi trả về, ngưỡng sử dụng).
   - Bảng Recall và Precision tối thiểu theo từng mã lỗi & từng luật lấy từ `ket-qua/script_eval_r1.json` — **BẮT BUỘC ghi cả tử số và mẫu số** (ví dụ `4/7 = 0.571`). Nếu mẫu số bằng 0 (`null`), giữ nguyên `null` và giải thích rõ lý do.
   - Ghi tối đa **3 ví dụ cờ đúng** và **2 ví dụ cờ nhầm** (kèm `snapshot`, `frame`, `box_id`, nguyên nhân). Nếu thiếu ca thật trong dữ liệu cho một luật mới, tạo ca tổng hợp nhỏ (synthetic) để minh họa và ghi chú rõ ngoài số đo chính thức.
4. **🟢 Gửi chỉ số & mục tiêu cá nhân Vòng 2 cho `KHANH` (trước 16:25):** đọc dòng của `BAO` trong `audit_report_r1.json`, chốt 1 chỉ số có số đo cụ thể và mục tiêu khác Vòng 1 (ví dụ: *"E2 của BAO: V1 = 4 lỗi / 25 hộp (1.6 lỗi / 10 hộp) → Mục tiêu V2 ≤ 0.8 lỗi / 10 hộp"*).

---

### GĐ 5 · Đổi yêu cầu & Lập lịch Vòng 2 (16:25–16:30) 🟡 SYNC GATE 5
1. Nghe Coach công bố **Đơn đổi yêu cầu** (Đơn A: phạm vi 30 m, siết kích thước ±5% cho `Car/Truck/Bus` và ±10% cho `Pedestrian/Cyclist`; hoặc Đơn B: tách `Cyclist` thành 2 hộp nếu CVAT hỗ trợ).
2. **Cập nhật `ket-qua/checks.py` theo Đơn đổi yêu cầu & `guideline_v1.md`:**
   - Ví dụ nếu là Đơn A: cập nhật `rule_size` để kiểm đúng ngưỡng `±5%` (`0.95..1.05`) cho `Car/Truck/Bus` và `±10%` (`0.90..1.10`) cho `Pedestrian/Cyclist`, đồng thời lọc/cảnh báo trong phạm vi `30 m`. (Giữ note rõ trong `script_report.md`.)
3. **Sinh lịch Vòng 2 & cập nhật hồ sơ lịch:**
   ```powershell
   python scripts/session.py local/frames.txt BAO KIEN KHANH DIEP --round 2 --out ket-qua/schedule_r2.csv
   ```
   - Cập nhật bảng Vòng 2 vào `ket-qua/session.md`, `TEAM.md` và `ket-qua/TEAM.md`.
4. **Thông báo mở Gate 5** khi đã có đủ: `guideline_v1.md` (`KIEN`), `schedule_r2.csv` + `checks.py` (`BAO`), và `member_report_v0.md` (`KHANH`).

---

### GĐ 6 · T6 Dây chuyền Vòng 2 có Cổng QC (16:30–17:10 · 3 lượt × ~13 phút) 🟢 SONG SONG
> **Luật Cổng QC ở Vòng 2:** Trước khi bàn giao máy cho người kế tiếp, **BẮT BUỘC** xuất snapshot tạm và chạy `python ket-qua/checks.py ...` trên snapshot đó. Nếu còn cờ, phải sửa hết trên CVAT rồi xuất lại bản cuối (nhớ xóa file tạm trước khi xuất tên chính thức) — hoặc ghi rõ lý do bỏ qua vào `ghi_chu` (ví dụ `"vật thưa điểm, ngoài phạm vi"`).

1. **Lượt 1 (16:30–16:43) · Bạn làm `T` của `L1` trên máy `BAO` (tiếp tục sửa từ bản V1 `K2` đang mở trên CVAT theo `guideline_v1.md`):**
   - Chạy Cổng QC trước khi chốt `r2_L1_T.csv`:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L1 --out local/tmp_r2_L1_T.csv
     python ket-qua/checks.py local/tmp_r2_L1_T.csv --data-vf "DUONG_DAN_DATA_VF"
     ```
   - Xử lý cờ xong, lưu CVAT và xuất snapshot chính thức:
     ```powershell
     python scripts/export_snapshot.py --host http://localhost:8080 --user TEN_DANG_NHAP --task TASK_L1 --out ket-qua/snapshots/r2_L1_T.csv
     ```
2. **Lượt 2 (16:44–16:56) · Bạn sang máy `KHANH` làm `K1` của `L3`:**
   - Kiểm bản `r2_L3_T.csv` trên máy `KHANH`, đối chiếu `guideline_v1.md`.
   - Ghi lỗi vào `local/audit_r2_L3_K1.csv` (14 cột theo `templates/audit_log_r2.csv`, thêm cột `co_bi_script_co` = `co` hoặc `khong`).
   - Chạy Cổng QC `checks.py` trên máy `KHANH`, xử lý xong thì xuất `r2_L3_K1.csv` và copy cùng `local/audit_r2_L3_K1.csv` về.
3. **Lượt 3 (16:57–17:10) · Bạn sang máy `DIEP` làm `K2` của `L4`:**
   - Kiểm bản `r2_L4_K1.csv` trên máy `DIEP`, bắt cả lỗi `nguon_loi=K1` nếu `KIEN` làm hỏng.
   - Ghi vào `local/audit_r2_L4_K2.csv` (`round=2`, `lat=L4`, `tac_gia=DIEP`, `nguoi_kiem=BAO`, `luot=3`, đủ cột `co_bi_script_co`).
   - Chạy Cổng QC `checks.py` trên máy `DIEP`, xử lý xong thì xuất `r2_L4_K2.csv` (đây là **bản nhãn v1** của `L4`!).

🟡 **SYNC GATE 6 (17:10):** Gửi `local/audit_r2_L3_K1.csv` & `local/audit_r2_L4_K2.csv` cho **`KHANH`**, gom đủ 12 snapshot Vòng 2 vào `ket-qua/snapshots/` và thông báo **`DIEP`** khóa bộ `r2_L1..L4_K2.csv`!

---

### GĐ 7 · T7 Hỗ trợ Nghiệm thu QC 5 & Đo lại Script V2 (17:10–17:20) 🟢 SONG SONG
1. **Khóa bộ v1 cùng `DIEP`:** xác nhận cả 4 file `r2_L1_K2.csv`..`r2_L4_K2.csv` đã nằm trong `ket-qua/snapshots/`, ghi mã commit/hash hoặc timestamp khóa cho `DIEP` điền vào Phiếu QC 5.
2. **Hỗ trợ quét 1 frame E5 cho `DIEP` (3 phút):** nhận 1 mã frame được `DIEP` giao (không thuộc `L1`), mở trên CVAT hoặc ảnh/BEV để kiểm kỹ xem có vật nào trong 50 m bị bỏ sót không rồi gửi kết quả cho `DIEP` điền `qc5-frames.csv`.
3. **🔴 ĐỢI `KHANH` hoàn tất `ket-qua/audit_log_r2.csv`**, sau đó chạy `script_eval.py` cho Vòng 2:
   ```powershell
   python scripts/script_eval.py ket-qua/checks.py ket-qua/audit_log_r2.csv --snapshots ket-qua/snapshots --schedule ket-qua/schedule_r2.csv --data-vf "DUONG_DAN_DATA_VF" --round 2 --flags-out ket-qua/flags_eval_r2.csv --out ket-qua/script_eval_r2.json
   ```
   - Cập nhật bảng số liệu Vòng 2 vào `ket-qua/script_report.md` (so sánh Recall/Precision V1 vs V2 và ghi số cờ còn lại sau Cổng QC).
4. **🔴 ĐỢI Gate 7 (`DIEP` xong `qc5.csv`, `qc5-frames.csv`, `decision.md`):** chạy kiểm tra checkpoint QC:
   ```powershell
   python -m labkit --checkpoint qc
   ```

---

### GĐ 8 & 9 · T8 (Mở Gold), T9 (Ghép Slide) & Nộp bài cuối buổi (17:20–18:00)
1. **T8 (17:20–17:35):** cùng cả nhóm xem bảng Gold Coach chiếu, hỗ trợ `DIEP` nhận diện 1 ca bị K1 gây thêm lỗi và 1 ca cả 3 người giữ nguyên lỗi pre-label cho `ket-qua/gold_report.md`.
2. **🟢 T9 (17:25–17:50) Soạn Slide 2 & Slide 4:**
   - **Slide 2:** sơ đồ dây chuyền 4 người (`BAO, KIEN, KHANH, DIEP`), phân vai cố định, lịch chuyền Vòng 1 và đổi `K1 ↔ K2` Vòng 2 (dùng bảng/sơ đồ thuần túy).
   - **Slide 4:** tổng hợp 7 luật trong `checks.py`, bảng Recall/Precision V1 & V2 kèm tử/mẫu số, luật bắt tốt nhất, giải thích cờ nhầm/lỗi sót (KHÔNG chèn ảnh BEV/CVAT/camera).
3. **🟡 GATE 8 (17:50–17:58) Ghép Slide, Kiểm tra cuối & Push Fork Public:**
   - Nhận Slide 1 (`KIEN`), Slide 3 (`KHANH`), Slide 5 (`DIEP`) và ghép đủ **5 slide** thành `ket-qua/present.pdf`.
   - Đảm bảo `ket-qua/TEAM.md` khớp `TEAM.md` ở gốc repo:
     ```powershell
     Copy-Item TEAM.md ket-qua/TEAM.md -Force
     ```
   - Chạy kiểm tra cấu trúc cuối cùng:
     ```powershell
     python -m labkit --checkpoint submit
     ```
   - **Soát kỹ danh sách tệp trước khi commit** (tuyệt đối không để lọt `ket-qua/bev/`, `data/`, hay file Gold raw!):
     ```powershell
     git add -- ket-qua/ TEAM.md
     git diff --cached --name-only
     ```
     *(Nếu thấy file thừa như ảnh BEV hoặc file Gold, gỡ ra bằng lệnh `git restore --staged -- "duong_dan_tep"` và kiểm lại `git diff --cached --name-only`.)*
   - Commit và push lên fork Public:
     ```powershell
     git commit -m "Complete Day 24 cuboid chain submission"
     git push origin main
     ```
   - Mở URL fork Public bằng **cửa sổ ẩn danh** để chắc chắn Coach truy cập được thư mục `ket-qua/`.
4. **Exit ticket (17:55–18:00) & Nộp LMS:** mở `docs/lab-day24.html#exit` làm 3 câu trắc nghiệm cá nhân nộp Coach, rồi nộp link fork Public lên LMS (nhắc 3 bạn cũng phải tự nộp link lên LMS trước hạn 23:59).
