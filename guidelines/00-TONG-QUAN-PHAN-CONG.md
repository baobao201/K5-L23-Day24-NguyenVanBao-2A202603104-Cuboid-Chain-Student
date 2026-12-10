# Tổng quan phân công & Phối hợp nhóm · Day 24 (Dây chuyền Cuboid)

> Tài liệu này là **bản điều phối tổng thể** cho nhóm 4 thành viên làm bài thực hành **Lab Ngày 24 · Dây chuyền cuboid** (`K5-L23-Day24`). Mỗi thành viên có thêm một file guideline chi tiết từng bước riêng trong thư mục `guidelines/`.

---

## 1. Thông tin nhóm, bí danh chuẩn & phân vai cố định

> [!IMPORTANT]
> **Quy ước bí danh bắt buộc:** Dùng đúng 4 bí danh **viết hoa không dấu** (`BAO`, `KIEN`, `KHANH`, `DIEP`) thống nhất trong `ket-qua/schedule.csv`, `ket-qua/schedule_r2.csv`, `ket-qua/audit_log_r1.csv`, `ket-qua/audit_log_r2.csv`, `TEAM.md` và `ket-qua/TEAM.md`. Chỉ cần viết sai chính tả hoặc gõ có dấu ở một file, `scripts/audit_report.py` hoặc `labkit` sẽ báo lỗi hoặc đếm thiếu.

| STT | Họ và tên | MSSV | GitHub | Bí danh chuẩn | Phần việc làm Tác giả (`T`) | Vai phụ trách cố định ("4 mũ") | File guideline cá nhân |
|---:|---|---|---|---|---|---|---|
| 1 | **Nguyễn Văn Bảo** | `2A202603104` | `@baobao201` | `BAO` | `L1` (frame 1–6) | **Team Lead & Script Lead** (kiêm Điều phối lịch & nộp bài theo quy ước nhóm 4 người) | [01-NguyenVanBao-Lead-ScriptLead.md](01-NguyenVanBao-Lead-ScriptLead.md) |
| 2 | **Hồ Trung Kiên** | `2A202603090` | `@TrungKien0905` | `KIEN` | `L2` (frame 7–12) | **Guideline Owner** (guideline v0/v1, mã lỗi, CR form, changelog) | [02-HoTrungKien-GuidelineOwner.md](02-HoTrungKien-GuidelineOwner.md) |
| 3 | **Vũ Duy Khanh** | `2A202603142` | `@o0DzeroK0o` | `KHANH` | `L3` (frame 13–18) | **Audit Lead** (gom nhật ký R1/R2, `audit_report.py`, `member_report_v0/v1.md`) | [03-VuDuyKhanh-AuditLead.md](03-VuDuyKhanh-AuditLead.md) |
| 4 | **Nguyễn Tuấn Điệp** | `2A202603057` | `@diepnguyentuan` | `DIEP` | `L4` (frame 19–24) | **QA Lead** (rút mẫu ≥ 60 cuboid, quét E5, Phiếu QC 5, `gold_report.md`) | [04-NguyenTuanDiep-QALead.md](04-NguyenTuanDiep-QALead.md) |

---

## 2. Cấu trúc thư mục chuẩn & Quy tắc Commit (Khớp `.gitignore` & `RULES.md`)

Mỗi thành viên tạo đủ các thư mục `local/` và `ket-qua/snapshots/` trên máy mình (khi pull từ fork nhóm sẽ có sẵn cấu trúc từ `BAO`).

```text
K5-L23-Day24-...-Cuboid-Chain-Student/
├── data/                         <-- ❌ KHÔNG COMMIT (Data-VF giải nén từ ZIP của Coach)
├── local/                        <-- ❌ KHÔNG COMMIT (.gitignore chặn sẵn — lưu nháp cá nhân)
│   ├── frames.txt                <-- Danh sách 24 mã frame sSSfII do Coach giao (BAO tạo)
│   ├── frames_L1.txt .. L4.txt   <-- 6 frame riêng của từng người để chạy Day 14
│   ├── pp_L1.json .. pp_L4.json  <-- Output PointPillars từ repo Day 14
│   ├── pre_L1.csv .. pre_L4.csv  <-- CSV pre-label chuyển từ pp_L*.json
│   ├── rule_bao.py / kien / khanh / diep.py  <-- File code nháp hàm rule_* ở T4
│   ├── sample_qc5.py             <-- Script nháp rút mẫu QC 5 của DIEP (tùy chọn)
│   └── audit_r1_*.csv / audit_r2_*.csv       <-- Nhật ký cá nhân từng lượt trước khi KHANH gom
├── ket-qua/                      <-- ✅ COMMIT LÊN FORK PUBLIC (hồ sơ nộp nhóm)
│   ├── TEAM.md                   <-- ✅ Bản sao TEAM.md đã điền đủ (labkit yêu cầu trong ket-qua/)
│   ├── session.md                <-- ✅ Mã nhóm, SEED, SHA256 frames.txt, phân vai, nhật ký phiên
│   ├── schedule.csv              <-- ✅ Lịch chuyền Vòng 1 (session.py sinh)
│   ├── schedule_r2.csv           <-- ✅ Lịch chuyền Vòng 2 (session.py --round 2 sinh)
│   ├── guideline_v0.md           <-- ✅ Guideline v0 (≤ 1 trang, ≥ 5 Rule ID)
│   ├── guideline_v1.md           <-- ✅ Guideline v1 (kèm Changelog gắn mã ĐX đã duyệt)
│   ├── cr_form.csv               <-- ✅ Danh sách đề xuất đổi quy tắc (≥ 3 ĐX + Đơn đổi YC)
│   ├── audit_log_r1.csv          <-- ✅ Nhật ký kiểm Vòng 1 gộp cả 4 người (13 cột)
│   ├── audit_log_r2.csv          <-- ✅ Nhật ký kiểm Vòng 2 gộp cả 4 người (14 cột)
│   ├── audit_report_r1.json      <-- ✅ Output audit_report.py Vòng 1 (phụ trợ đối chiếu)
│   ├── audit_report_r2.json      <-- ✅ Output audit_report.py Vòng 2 (phụ trợ đối chiếu)
│   ├── checks.py                 <-- ✅ Script kiểm lỗi (3 luật mẫu + 4 luật nhóm = 7 luật)
│   ├── flags_eval_r1.csv         <-- ✅ Cờ chi tiết Vòng 1 từ script_eval.py
│   ├── script_eval_r1.json       <-- ✅ Số đo recall/precision Vòng 1
│   ├── flags_eval_r2.csv         <-- ✅ Cờ chi tiết Vòng 2 từ script_eval.py
│   ├── script_eval_r2.json       <-- ✅ Số đo recall/precision Vòng 2
│   ├── script_report.md          <-- ✅ Báo cáo script (tử/mẫu số, ví dụ cờ đúng & cờ nhầm)
│   ├── member_report_v0.md       <-- ✅ Báo cáo điểm yếu Vòng 1 + mục tiêu cá nhân V2
│   ├── member_report_v1.md       <-- ✅ Báo cáo kết quả cải thiện Vòng 2 + 3 kết luận có số
│   ├── qc5.csv                   <-- ✅ Bảng mẫu ≥ 60 cuboid QC 5
│   ├── qc5-frames.csv            <-- ✅ Nhật ký quét frame tìm lỗi bỏ sót E5
│   ├── decision.md               <-- ✅ Memo quyết định Release / Hold / Rework (và/hoặc qc5.pdf)
│   ├── qc5.pdf                   <-- ✅ Bản in PDF từ docs/qc5.html (tùy chọn bổ sung cho decision.md)
│   ├── gold_report.md            <-- ✅ Số liệu đối chiếu Gold Coach chiếu + 3 nhận xét có số
│   ├── present.pdf               <-- ✅ Slide trình bày đủ 5 slide (CHỈ bảng/biểu đồ/sơ đồ)
│   ├── snapshots/                <-- ✅ ĐÚNG 28 FILE CSV (7 file × 4 phần việc L1..L4)
│   │   ├── r0_L1.csv .. r0_L4.csv
│   │   ├── r1_L1_T.csv .. r1_L4_T.csv
│   │   ├── r1_L1_K1.csv .. r1_L4_K1.csv
│   │   ├── r1_L1_K2.csv .. r1_L4_K2.csv
│   │   ├── r2_L1_T.csv .. r2_L4_T.csv
│   │   ├── r2_L1_K1.csv .. r2_L4_K1.csv
│   │   └── r2_L1_K2.csv .. r2_L4_K2.csv
│   └── bev/                      <-- ❌ KHÔNG COMMIT (chứa ảnh PNG dựng từ dữ liệu VF!)
└── guidelines/                   <-- Tài liệu phân công nội bộ nhóm
```

> [!CAUTION]
> **Tuyệt đối không commit lên fork Public:**
> 1. Dữ liệu VF (`*.bin`, `*.pcd`, `*.zip`, ảnh camera `*.jpg`/`*.png` trong `data/`).
> 2. Ảnh BEV trong `ket-qua/bev/` (dùng xong giữ cục bộ, kiểm `git diff --cached --name-only` trước khi commit).
> 3. File Gold raw từ Coach (nếu thấy tệp `[Gg]old*.csv` hay `[Gg]old*.json` trong `ket-qua/`, di chuyển ra ngoài ngay; chỉ nộp `ket-qua/gold_report.md` chép số từ bảng Coach chiếu).
> 4. Ảnh chụp màn hình CVAT hoặc ảnh camera trong `present.pdf` hay `qc5.pdf`.

---

## 3. Danh mục hồ sơ theo 3 mốc kiểm tra của `labkit`

Lệnh kiểm tra chạy ở gốc repo:
- Mốc Vòng 1 (~15:30): `python -m labkit --checkpoint round-1`
- Mốc QC 5 (~17:20): `python -m labkit --checkpoint qc`
- Mốc Nộp cuối (~18:00): `python -m labkit --checkpoint submit`

| File trong `ket-qua/` | Mốc `labkit` bắt buộc | Người chịu trách nhiệm chính | Nguồn / Ghi chú |
|---|---|---|---|
| `session.md` | `round-1`, `submit` | **BAO** | Mã nhóm, SEED, SHA256 `frames.txt`, lịch & ghi chú đổi V2 |
| `schedule.csv` | `round-1`, `qc`, `submit` | **BAO** | Sinh bởi `scripts/session.py` |
| `guideline_v0.md` | `round-1`, `submit` | **KIEN** | Tối đa 1 trang, ≥ 5 Rule ID `[R-<NHÓM>-01..05]` |
| `audit_log_r1.csv` | `round-1`, `submit` | **KHANH** (gom từ 4 người) | 13 cột theo `templates/audit_log_r1.csv` |
| `snapshots/r0_L{1..4}.csv` (4 file) | `round-1`, `submit` | Từng tác giả (`L1`=`BAO`, `L2`=`KIEN`, `L3`=`KHANH`, `L4`=`DIEP`) | Xuất ngay sau push pre-label, không sửa |
| `snapshots/r1_L{1..4}_{T,K1,K2}.csv` (12 file) | `round-1`, `submit` | Người làm lượt đó xuất trên máy Tác giả | Lưu & xuất ngay trước khi rời máy |
| `schedule_r2.csv` | `qc`, `submit` | **BAO** | Sinh bởi `scripts/session.py --round 2` |
| `guideline_v1.md` | `qc`, `submit` | **KIEN** | Kèm Changelog ánh xạ mã ĐX `da_duyet` |
| `audit_log_r2.csv` | `qc`, `submit` | **KHANH** (gom từ 4 người) | 14 cột theo `templates/audit_log_r2.csv` |
| `snapshots/r2_L{1..4}_{T,K1,K2}.csv` (12 file) | `qc`, `submit` | Người làm lượt đó xuất trên máy Tác giả | Bộ `r2_L{1..4}_K2.csv` là **bản nhãn v1** |
| `qc5.csv` | `qc`, `submit` | **DIEP** | ≥ 60 cuboid, đủ cột `docs/qc5.csv` |
| `qc5-frames.csv` | `qc`, `submit` | **DIEP** (cả nhóm quét 4 frame) | ≥ 1 frame/phần việc, đủ cột `docs/qc5-frames.csv` |
| `decision.md` (hoặc `qc5.pdf`) | `qc`, `submit` | **DIEP** | Memo quyết định từ `docs/qc5.html` + chữ ký |
| `TEAM.md` (cả ở gốc repo & `ket-qua/TEAM.md`) | `submit` | **BAO** | `labkit --checkpoint submit` kiểm `ket-qua/TEAM.md` |
| `checks.py` | `submit` | **BAO** (ghép 4 luật mới từ 4 người) | Copy từ `scripts/checks_starter.py`, ≥ 6 luật |
| `script_report.md` | `submit` | **BAO** | Recall/precision V1 & V2 kèm tử/mẫu số |
| `member_report_v0.md` | `submit` | **KHANH** | Điểm yếu V1 + mục tiêu cá nhân V2 |
| `member_report_v1.md` | `submit` | **KHANH** | Kết quả V2 + tính 7 điểm cải thiện |
| `cr_form.csv` | `submit` | **KIEN** | ≥ 3 đề xuất ĐX + Đơn đổi yêu cầu |
| `gold_report.md` | `submit` | **DIEP** (cả nhóm góp ý) | Số Coach chiếu + 3 nhận xét có số |
| `present.pdf` | `submit` | **BAO** ghép từ slide của 4 người | Đủ 5 slide, không ảnh camera/CVAT/BEV |

---

## 4. Ma trận dây chuyền chuẩn (Vòng 1 & Vòng 2)

> [!NOTE]
> **Nguyên tắc bất biến (theo `RULES.md`):** Phần việc nằm cố định trên **máy của Tác giả (`T`)**. Khi chuyển sang Lượt 2 (`K1`) và Lượt 3 (`K2`), người kiểm **sang ngồi máy của Tác giả** để kiểm trên CVAT local (`http://localhost:8080`) và xuất snapshot ngay tại máy đó — **không chuyển task sang máy khác**.

### 4.1 Vòng 1 (`ket-qua/schedule.csv`, 14:45–15:30, 3 lượt × 15 phút)

Lệnh sinh: `python scripts/session.py local/frames.txt BAO KIEN KHANH DIEP --out ket-qua/schedule.csv`

| Phần việc | Máy chứa Task CVAT | Frame | Lượt 1 · Tác giả (`T`) | Lượt 2 · Kiểm 1 (`K1`) | Lượt 3 · Kiểm 2 (`K2`) |
|---|---|---|---|---|---|
| `L1` | Máy **BAO** | Frame 1–6 | **BAO** → `r1_L1_T.csv` | **KIEN** → `r1_L1_K1.csv` | **KHANH** → `r1_L1_K2.csv` |
| `L2` | Máy **KIEN** | Frame 7–12 | **KIEN** → `r1_L2_T.csv` | **KHANH** → `r1_L2_K1.csv` | **DIEP** → `r1_L2_K2.csv` |
| `L3` | Máy **KHANH** | Frame 13–18 | **KHANH** → `r1_L3_T.csv` | **DIEP** → `r1_L3_K1.csv` | **BAO** → `r1_L3_K2.csv` |
| `L4` | Máy **DIEP** | Frame 19–24 | **DIEP** → `r1_L4_T.csv` | **BAO** → `r1_L4_K1.csv` | **KIEN** → `r1_L4_K2.csv` |

**Lịch di chuyển theo từng thành viên (Vòng 1 — 4 người chạy song song):**
- **BAO:** Lượt 1 ngồi máy mình (`L1`) → Lượt 2 sang máy DIEP (`L4`) → Lượt 3 sang máy KHANH (`L3`)
- **KIEN:** Lượt 1 ngồi máy mình (`L2`) → Lượt 2 sang máy BAO (`L1`) → Lượt 3 sang máy DIEP (`L4`)
- **KHANH:** Lượt 1 ngồi máy mình (`L3`) → Lượt 2 sang máy KIEN (`L2`) → Lượt 3 sang máy BAO (`L1`)
- **DIEP:** Lượt 1 ngồi máy mình (`L4`) → Lượt 2 sang máy KHANH (`L3`) → Lượt 3 sang máy KIEN (`L2`)

### 4.2 Vòng 2 (`ket-qua/schedule_r2.csv`, 16:30–17:10, 3 lượt × ~13 phút + Cổng QC)

Lệnh sinh: `python scripts/session.py local/frames.txt BAO KIEN KHANH DIEP --round 2 --out ket-qua/schedule_r2.csv`
(Giữ nguyên `T` và `frames`, **đổi chỗ `K1 ↔ K2`** so với Vòng 1.)

| Phần việc | Máy chứa Task CVAT | Frame | Lượt 1 · Tác giả (`T`) | Lượt 2 · Kiểm 1 (`K1`) | Lượt 3 · Kiểm 2 (`K2`) |
|---|---|---|---|---|---|
| `L1` | Máy **BAO** | Frame 1–6 | **BAO** → `r2_L1_T.csv` | **KHANH** → `r2_L1_K1.csv` | **KIEN** → `r2_L1_K2.csv` |
| `L2` | Máy **KIEN** | Frame 7–12 | **KIEN** → `r2_L2_T.csv` | **DIEP** → `r2_L2_K1.csv` | **KHANH** → `r2_L2_K2.csv` |
| `L3` | Máy **KHANH** | Frame 13–18 | **KHANH** → `r2_L3_T.csv` | **BAO** → `r2_L3_K1.csv` | **DIEP** → `r2_L3_K2.csv` |
| `L4` | Máy **DIEP** | Frame 19–24 | **DIEP** → `r2_L4_T.csv` | **KIEN** → `r2_L4_K1.csv` | **BAO** → `r2_L4_K2.csv` |

**Lịch di chuyển theo từng thành viên (Vòng 2 — 4 người chạy song song):**
- **BAO:** Lượt 1 ngồi máy mình (`L1`) → Lượt 2 sang máy KHANH (`L3`) → Lượt 3 sang máy DIEP (`L4`)
- **KIEN:** Lượt 1 ngồi máy mình (`L2`) → Lượt 2 sang máy DIEP (`L4`) → Lượt 3 sang máy BAO (`L1`)
- **KHANH:** Lượt 1 ngồi máy mình (`L3`) → Lượt 2 sang máy BAO (`L1`) → Lượt 3 sang máy KIEN (`L2`)
- **DIEP:** Lượt 1 ngồi máy mình (`L4`) → Lượt 2 sang máy KIEN (`L2`) → Lượt 3 sang máy KHANH (`L3`)

---

## 5. Sơ đồ luồng song song & Các điểm đồng bộ (Sync Gates)

```mermaid
flowchart TD
    G0["GĐ0 · Trước giờ: Cài SDK, check_setup.py, tạo fork Public"] --> SG1["🟡 GATE 1 (14:10): BAO phát schedule.csv & frames.txt"]
    SG1 --> P1A["🟢 KIEN: Soạn guideline_v0.md (T1)"]
    SG1 --> P1B["🟢 BAO/KIEN/KHANH/DIEP: Tạo task CVAT + chạy PP + xuất r0_L1..4 (T2)"]
    P1A --> SG2["🟡 GATE 2 (14:45): Có guideline_v0.md + 4 bản r0_L*.csv"]
    P1B --> SG2
    SG2 --> T3["🟢 T3 VÒNG 1 (14:45–15:30): 4 người chạy song song 3 lượt × 15′"]
    T3 --> SG3["🟡 GATE 3 (15:30): Đủ 12 snapshot r1_* + 8 file audit nháp + labkit round-1"]
    SG3 --> P4A["🟢 KHANH: Gom audit_log_r1.csv + audit_report_r1.json (5′ đầu)"]
    SG3 --> P4B["🟢 4 người song song: Mỗi người viết 1 hàm rule_* mới"]
    P4A --> SG4A["🟡 GATE 4A (15:35): Có audit_log_r1.csv & audit_report_r1.json"]
    SG4A --> P4C["🟢 BAO: Ghép 7 luật vào checks.py + script_eval R1 + bev_viz + script_report.md"]
    P4B --> P4C
    SG4A --> P4D["🟢 KIEN: Soạn ≥3 ĐX trong cr_form.csv + trình Coach duyệt"]
    SG4A --> P4E["🟢 KHANH: Lập member_report_v0.md + thu mục tiêu V2 từ 4 người"]
    P4C --> SG5["🟡 GATE 5 (16:30): Coach duyệt CR + Đơn đổi YC + guideline_v1 + schedule_r2 + checks.py"]
    P4D --> SG5
    P4E --> SG5
    SG5 --> T6["🟢 T6 VÒNG 2 (16:30–17:10): 4 người chạy song song 3 lượt + Cổng QC"]
    T6 --> SG6["🟡 GATE 6 (17:10): Khóa 4 file r2_L1..4_K2.csv (v1) + 8 file audit R2"]
    SG6 --> P7A["🟢 DIEP: Rút mẫu ≥60 cuboid qc5.csv + điều phối quét 4 frame E5 + decision.md"]
    SG6 --> P7B["🟢 KHANH: Gom audit_log_r2.csv + member_report_v1.md + tính 7 điểm cải thiện"]
    SG6 --> P7C["🟢 BAO: Chạy script_eval R2 + cập nhật script_report.md"]
    P7A --> SG7["🟡 GATE 7 (17:20): python -m labkit --checkpoint qc PASS"]
    P7B --> SG7
    P7C --> SG7
    SG7 --> T8["T8 (17:20–17:35): Mở Gold ẩn · DIEP ghi gold_report.md"]
    T8 --> P9["🟢 T9 (17:25–17:55): 4 người soạn song song 5 slide → BAO ghép present.pdf"]
    P9 --> SG8["🟡 GATE 8 (17:55): labkit --checkpoint submit PASS + Commit/Push + Exit ticket + LMS"]
```

### Bảng tóm tắt 9 điểm phải đợi (Sync Gates)

| Gate | Thời điểm | Ai phải đợi ai? | Điều kiện để mở cổng đi tiếp |
|---|---|---|---|
| **Gate 1** | 14:10 | `KIEN`, `KHANH`, `DIEP` đợi **BAO** | **BAO** nhận frame từ Coach, chạy `session.py`, gửi `frames.txt` + `schedule.csv` + `session.md` |
| **Gate 2** | 14:45 | Cả 4 người đợi **KIEN** + nhau | **KIEN** xong `guideline_v0.md` và cả 4 máy đều đã nạp pre-label + xuất xong `r0_L1..L4.csv` |
| **Gate 3** | 15:30 | **KHANH** & **BAO** đợi đủ 4 người | Mỗi người hoàn tất đủ 3 lượt T3, nộp đủ snapshot `r1_*` và file audit nháp lượt 2 & 3 cho **KHANH** |
| **Gate 4A** | 15:35 | **BAO**, **KIEN** đợi **KHANH** | **KHANH** ưu tiên gom xong `ket-qua/audit_log_r1.csv` + chạy `audit_report.py` để **BAO** chạy `script_eval.py` và **KIEN** trích bằng chứng viết `cr_form.csv` |
| **Gate 4B** | 15:50 | **BAO** đợi **KIEN**, **KHANH**, **DIEP** | 3 bạn gửi 3 hàm `rule_*` cho **BAO** ghép vào `ket-qua/checks.py` |
| **Gate 5** | 16:30 | Cả 4 người đợi **KIEN** + **BAO** + **KHANH** | Có `guideline_v1.md` (từ **KIEN**), `schedule_r2.csv` & `checks.py` đã chỉnh theo Đơn đổi YC (từ **BAO**), và 4 người đã chốt mục tiêu V2 trong `member_report_v0.md` (**KHANH**) |
| **Gate 6** | 17:10 | **DIEP**, **KHANH**, **BAO** đợi đủ 4 người | Xong cả 3 lượt Vòng 2 (đã qua Cổng QC `checks.py`), đủ 12 snapshot `r2_*` và 8 file audit nháp R2 |
| **Gate 7** | 17:20 | **BAO** đợi **DIEP** & **KHANH** | Có `audit_log_r2.csv` (**KHANH**) + `qc5.csv`, `qc5-frames.csv`, `decision.md` (**DIEP**) để **BAO** chạy `python -m labkit --checkpoint qc` |
| **Gate 8** | 17:55 | **BAO** đợi **KIEN**, **KHANH**, **DIEP** | 3 bạn gửi slide phụ trách + phần đóng góp `gold_report.md` để **BAO** ghép `present.pdf`, chạy `labkit --checkpoint submit`, commit & push |

---

## 6. Phân công viết luật `checks.py` (T4) & Soạn 5 slide `present.pdf` (T9)

### 6.1 Phân công 4 hàm `rule_*` mới (cộng 3 luật mẫu = 7 luật ≥ 6)

Mỗi thành viên viết hàm độc lập theo chữ ký `def rule_<ten>(box, ctx) -> list[str]:` trong file `local/rule_<bi_danh>.py` (đừng dùng biến toàn cục ngoài `SIZES`/`math`/`np`) rồi gửi cho **BAO** ghép vào `ket-qua/checks.py`:

| Thành viên | Tên hàm & Mã luật | Mã lỗi trả về | Logic cốt lõi & lưu ý bắt buộc |
|---|---|---|---|
| **BAO** | `rule_overlap` → `R_OVERLAP` | `["E6"]` | Dùng `ctx.neighbors(box, 10.0)` + thuật toán BEV-IoU (tái sử dụng `bev_iou` của `scripts/prelabel.py`); nếu BEV-IoU > 0.30 với hộp hàng xóm thì gắn cờ `E6` (hộp trùng). |
| **KIEN** | `rule_yaw_align` → `R_YAW_ALIGN` | `["E1"]` | Chỉ áp dụng cho `Car`, `Truck`, `Bus`; lấy điểm trong hộp cao hơn `ground + 0.25` (nếu `ground is not None`); khi đủ ≥ 20 điểm và PCA 2D có `λ1 / λ2 >= 2.5`, so góc trục chính với `box["yaw"]` modulo π; lệch > 30° (`math.radians(30)`) thì trả `["E1"]`. *(Ghi chú cho `script_report.md`: PCA không phân biệt được ngược đầu 180°, chỉ bắt lệch 30°–90°).* |
| **KHANH** | `rule_ghost_ground` → `R_GHOST_GROUND` | `["E6"]` | Lấy `ground = ctx.ground_z(box)` và `pts = ctx.points_in_box(box)`; nếu `ground is not None` và `len(pts) > 0` mà số điểm có `z > ground + 0.25` < 5 (hoặc tỷ lệ điểm trên mặt đất < 15%) thì trả `["E6"]` (hộp ma chỉ ôm mặt đất/gờ đường). |
| **DIEP** | `rule_center_offset` → `R_CENTER_OFFSET` | `["E7"]` | Nếu `not box["occluded"]`, lấy các điểm trong hộp cao hơn `ground + 0.25` (hoặc toàn bộ `pts` nếu `ground is None`); khi đủ ≥ 15 điểm, tính tâm `(cx, cy)` trung bình 2D; nếu `math.hypot(cx - box["x"], cy - box["y"]) > 0.35` m thì trả `["E7"]`. |

### 6.2 Phân công 5 slide `ket-qua/present.pdf` (trình bày T9)

> [!WARNING]
> `present.pdf` nộp trên fork Public: **CHỈ dùng bảng, biểu đồ và sơ đồ; TUYỆT ĐỐI KHÔNG chèn ảnh camera, ảnh chụp CVAT hay ảnh BEV**. Khi thuyết trình nếu cần minh họa ca thực tế thì mở CVAT local trên máy. Nếu thiếu giờ Coach có thể cho trình bày 3 slide, nhưng file PDF nộp **vẫn phải đủ 5 slide**.

| Slide | Chủ đề theo khuôn mục 7 T9 | Người soạn chính | Số liệu bắt buộc phải có |
|---|---|---|---|
| **Slide 1** | Gói frame & pre-label: `accept` (`kept`) / `edit` (`edited`) / `delete` / `missed` (`added`) | **KIEN** | Chạy `scripts/prelabel.py cost` trên `r0_L*` vs `r1_L*_K2`, ghi rõ số hộp `prelabel`, `final`, `kept`, `edited`, `deleted`, `added`, `chi_phi_sua`, `tiet_kiem` |
| **Slide 2** | Dây chuyền 4 người, phân vai & sơ đồ lượt chuyền | **BAO** | Bảng 4 vai cố định, sơ đồ chuyền `T → K1 → K2` Vòng 1 và đổi chéo `K1 ↔ K2` Vòng 2, tổng 24 frame / 4 phần việc |
| **Slide 3** | Điểm yếu → Hành động → Kết quả vòng 2 | **KHANH** | Bảng 4 người: chỉ số V1, hành động, mục tiêu V2, kết quả V2, tỷ lệ đạt mục tiêu từng người và điểm cải thiện (/7) |
| **Slide 4** | Script kiểm lỗi (`checks.py`) | **BAO** | Danh sách 7 luật (3 mẫu + 4 mới), bảng recall/precision V1 & V2 kèm **tử số/mẫu số**, luật bắt tốt nhất và giải thích cờ nhầm/bỏ sót |
| **Slide 5** | Quyết định QC 5 & Bài học từ Gold | **DIEP** | Số mẫu cuboid (`≥60`), số frame quét E5, tỷ lệ lỗi chính + khoảng tin cậy Wilson 95%, quyết định lô + F1 Gold, số ca ngược đầu/sai đáy/kích thước + **1 ca cả nhóm giữ nguyên lỗi pre-label** |

---

## 7. Tài liệu tra cứu nhanh: Mã lỗi & Cấu trúc cột CSV

### 7.1 Bảng mã lỗi chuẩn (`E1`–`E8`)

| Mã | Tên lỗi | Tiêu chí nhận ra nhanh | Mức mặc định |
|---|---|---|---|
| `E1` | Sai hướng | Lệch > 90° = **ngược đầu** (`nang`); lệch 30°–90° = **lệch hướng** (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy z | Đáy hộp lơ lửng hoặc chìm > 0,3 m so với mặt đường | `chinh` |
| `E3` | Sai kích thước | Dài, rộng hoặc cao lệch > 15% (hoặc sai khoảng Bảng 4.3; chú ý Đơn A siết còn ±5% và ±10%!) | `chinh` |
| `E4` | Sai lớp | Car/Truck, Bus/Truck, Pedestrian/Cyclist sai (Pedestrian ↔ Cyclist là `nang`) | `nang` hoặc `chinh` |
| `E5` | Thiếu vật | Vật đủ điểm / thấy rõ trên camera trong 50 m chưa có hộp (`≤ 30 m` là `nang`, `> 30–50 m` là `chinh`) | `nang` / `chinh` |
| `E6` | Hộp ma / trùng | Hộp không có vật thật (ít điểm, chỉ ôm đất/tường/cây) hoặc 2 hộp chồng nhau | `chinh` |
| `E7` | Lệch tâm | Mắt thường: lệch rõ > 0,3 m. Chấm Gold: BEV-IoU trong `[0.5, 0.7)` | `chinh` |
| `E8` | Sai `occluded` | Cờ `occluded` (`0`/`1`) sai so với ngưỡng che khuất 15–20% | `nhe` |

### 7.2 Quy chuẩn điền các cột CSV để không bị tool từ chối

- **`audit_log_r1.csv`** (13 cột): `round,lat,frame,box_id,class,tac_gia,nguoi_kiem,luot,ma_loi,muc,da_sua,nguon_loi,ghi_chu`
- **`audit_log_r2.csv`** (14 cột): thêm `,co_bi_script_co` ở cuối (`co` hoặc `khong`).
  - `round`: `1` hoặc `2`; `lat`: `L1`..`L4`; `frame`: dạng `s03f17`; `luot`: `2` (K1) hoặc `3` (K2) — **không ghi lượt 1 vào audit** vì `script_eval.py` chỉ chấp nhận `luot` là `2` hoặc `3`!
  - `box_id`: lấy **chính xác ID trong snapshot của lượt trước** (`T` cho lượt 2; `K1` cho lượt 3). Nếu là `E5` chưa có hộp trong snapshot trước, để trống `""`.
  - `muc`: `nang`, `chinh`, hoặc `nhe` (không dấu).
  - `da_sua`: `co` hoặc `khong` (không dấu).
  - `nguon_loi`: `T` (tác giả làm sai), `K1` (người kiểm 1 sửa hỏng), hoặc `PL` (lỗi từ pre-label chưa ai sửa).
- **Quy tắc chống trừ điểm theo `RUBRIC.md`:**
  - Kết luận thiếu số liệu: **−5 điểm/câu** (tối đa −10).
  - Đổi quy tắc ngoài quy trình CR: **−5 điểm** (chỉ áp dụng CR có `trang_thai=da_duyet`).
  - Viết nhận xét kiểu xếp hạng người ("ai tệ nhất"): **−5 điểm** (dùng câu phản hồi nghề nghiệp kèm số liệu và hành động).
  - Chỉ số cải thiện (7 điểm): mỗi thành viên **phải chốt 1 chỉ số và mục tiêu khác số V1 trước khi chạy Vòng 2**, đo cùng định nghĩa, đơn vị và cơ sở so sánh (ví dụ: `số lỗi E2 trên 10 hộp`).
