# Hồ sơ phiên làm việc · Day 24

- **Mã nhóm:** `004` *(cập nhật nếu Coach cấp mã nhóm riêng)*
- **Lớp:** `K5-L23`
- **SEED:** `004`
- **CVAT local:** `http://localhost:8080` (server `2.82.1`, giữ nguyên)
- **Nguồn dữ liệu VF:** cục bộ trên máy (`E:\VinUni\Labs\Data-VF`, 300 frame `s01f00`..`s05f59`, không commit lên fork)
- **Quy tắc rút mẫu frame:** `random.Random(4).sample(all_frames, 24)` (`SEED = 004`)
- **SHA256 danh sách frame (`local/frames.txt`):** `a8454f9268b7f36d17d7205d1442c3f941ce5a709e2d51ba2716991a1f0ff095`

## 1. Thành viên, vai phụ trách và Task ID

| Bí danh | Họ và tên | MSSV | GitHub | Phần việc (`T`) | Vai phụ trách cố định | Task ID CVAT |
|---|---|---|---|---|---|---|
| `BAO` | Nguyễn Văn Bảo | `2A202603104` | `@baobao201` | `L1` | Team Lead & Script Lead (kiêm Điều phối) | `_(chờ tạo task L1)_` |
| `KIEN` | Hồ Trung Kiên | `2A202603090` | `@TrungKien0905` | `L2` | Guideline Owner | `_(chờ tạo task L2)_` |
| `KHANH` | Vũ Duy Khanh | `2A202603142` | `@o0DzeroK0o` | `L3` | Audit Lead | `47` (máy KHANH, job `46`) |
| `DIEP` | Nguyễn Tuấn Điệp | `2A202603057` | `@diepnguyentuan` | `L4` | QA Lead (QC 5 & Gold) | `_(chờ tạo task L4)_` |

## 2. Lịch chuyền tay Vòng 1 (`ket-qua/schedule.csv`)

| Phần việc | Frames (6 frame/phần) | Tác giả (`T`) | Kiểm 1 (`K1`) | Kiểm 2 (`K2`) |
|---|---|---|---|---|
| `L1` | `s03f00 s03f35 s01f52 s04f22 s05f05 s02f19` | `BAO` | `KIEN` | `KHANH` |
| `L2` | `s01f46 s01f34 s01f10 s04f25 s05f41 s03f28` | `KIEN` | `KHANH` | `DIEP` |
| `L3` | `s01f30 s02f53 s05f26 s05f34 s04f04 s03f21` | `KHANH` | `DIEP` | `BAO` |
| `L4` | `s02f28 s01f54 s03f14 s02f49 s01f13 s03f13` | `DIEP` | `BAO` | `KIEN` |

### Bàn giao vòng 1 của KHANH

- **L3 gửi DIEP kiểm K1.** Snapshot `snapshots/r1_L3_T.csv` có 100 hộp trên 6 frame, gồm 77 ID từ r0 và 23 ID mới. Ở frame `s05f34`, hộp Car `5302` có 93 điểm tạo một cạnh dài gần 4 m. Xe đỏ che đường nhìn ở cam07 và cam08. KHANH giữ cờ `occluded=1` và chuyển DIEP phân xử cạnh này thuộc thân xe hay hàng rào.
- **L2 chờ lưu trên CVAT của KIEN.** KHANH đã rà 81 hộp trong `snapshots/r1_L2_T.csv` ở commit `3b26958`. Nhật ký `audit_log_r1.csv` ghi 30 phát hiện ở lượt K1, gồm 17 E6, 11 E8, một E1 và một E5. Cả 30 dòng đang ghi `da_sua=khong`. Ở `s03f28`, cam01, cam03 và cam07 đều thấy xe buýt đỏ sát nhà chờ, cách LiDAR khoảng 21,6 m. Dòng E5 để trống `box_id` vì xe chưa có hộp trong bản nhận. Khi truy cập được task L2 của KIEN, KHANH sẽ đối chiếu các ID, cập nhật từng dòng đã sửa và xuất `r1_L2_K1.csv`.

- **Mốc so sánh đáy hộp của KHANH.** Trên `snapshots/r1_L3_T.csv`, 92/100 hộp có đủ điểm để ước lượng mặt đường bằng `ground_z`. Trong số đó, 9 hộp lệch đáy quá 0,20 m, tương đương 0,98 hộp trên 10 hộp đo được. Đây là ngưỡng của vòng 2. KHANH đề xuất mục tiêu 0/10 theo cùng cách đo và sẽ kiểm 8 hộp thiếu ước lượng nền bằng góc nhìn Side/Front.

## 3. Lịch chuyền tay Vòng 2 (`ket-qua/schedule_r2.csv`)

| Phần việc | Frames (giữ nguyên Vòng 1) | Tác giả (`T`) | Kiểm 1 (`K1`) | Kiểm 2 (`K2`) |
|---|---|---|---|---|
| `L1` | `s03f00 s03f35 s01f52 s04f22 s05f05 s02f19` | `BAO` | `KHANH` | `KIEN` |
| `L2` | `s01f46 s01f34 s01f10 s04f25 s05f41 s03f28` | `KIEN` | `DIEP` | `KHANH` |
| `L3` | `s01f30 s02f53 s05f26 s05f34 s04f04 s03f21` | `KHANH` | `BAO` | `DIEP` |
| `L4` | `s02f28 s01f54 s03f14 s02f49 s01f13 s03f13` | `DIEP` | `KIEN` | `BAO` |

## 4. Ghi chú Đơn đổi yêu cầu & đổi lịch Vòng 2 (16:25)

- **Đơn đổi yêu cầu từ Coach:** `_(điền khi Coach công bố lúc 16:25)_`
- **Thay đổi áp dụng ở Vòng 2:** giữ nguyên `T` và `frames`, đổi chỗ `K1 ↔ K2` qua `scripts/session.py --round 2`.
