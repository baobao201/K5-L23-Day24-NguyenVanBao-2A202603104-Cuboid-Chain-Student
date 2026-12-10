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
| `BAO` | Nguyễn Văn Bảo | `2A202603104` | `@baobao201` | `L1` | Team Lead & Script Lead (kiêm Điều phối) | `29` |
| `KIEN` | Hồ Trung Kiên | `2A202603090` | `@TrungKien0905` | `L2` | Guideline Owner | `_(chờ tạo task L2)_` |
| `KHANH` | Vũ Duy Khanh | `2A202603142` | `@o0DzeroK0o` | `L3` | Audit Lead | `47` (máy KHANH, job `46`) |
| `DIEP` | Nguyễn Tuấn Điệp | `2A202603057` | `@diepnguyentuan` | `L4` | QA Lead (QC 5 & Gold) | `23` (máy DIEP, `D14-DAY24-NHOM004-L4-A`) |

## 2. Lịch chuyền tay Vòng 1 (`ket-qua/schedule.csv`)

| Phần việc | Frames (6 frame/phần) | Tác giả (`T`) | Kiểm 1 (`K1`) | Kiểm 2 (`K2`) |
|---|---|---|---|---|
| `L1` | `s03f00 s03f35 s01f52 s04f22 s05f05 s02f19` | `BAO` | `KIEN` | `KHANH` |
| `L2` | `s01f46 s01f34 s01f10 s04f25 s05f41 s03f28` | `KIEN` | `KHANH` | `DIEP` |
| `L3` | `s01f30 s02f53 s05f26 s05f34 s04f04 s03f21` | `KHANH` | `DIEP` | `BAO` |
| `L4` | `s02f28 s01f54 s03f14 s02f49 s01f13 s03f13` | `DIEP` | `BAO` | `KIEN` |

### Bàn giao vòng 1 của KHANH

- **L3 gửi DIEP kiểm K1.** Snapshot `snapshots/r1_L3_T.csv` có 100 hộp trên 6 frame, gồm 77 ID từ r0 và 23 ID mới. Ở frame `s05f34`, hộp Car `5302` có 93 điểm tạo một cạnh dài gần 4 m. Xe đỏ che đường nhìn ở cam07 và cam08. KHANH giữ cờ `occluded=1` và chuyển DIEP phân xử cạnh này thuộc thân xe hay hàng rào.
- **L2 đã lưu K1 gửi DIEP kiểm K2.** `KIEN` đã áp dụng đủ 30 phát hiện của `KHANH` từ `r1_L2_T.csv` (xóa 17 `E6`, bật `occluded=1` cho 11 `E8`, đảo hướng `E1` ở `s03f28 #p3`, thêm `Bus p8` cho `E5` ở `s03f28` tại khoảng cách ~21,7 m khớp `cam03` và đám mây điểm LiDAR), cập nhật `da_sua=co` trong `audit_log_r1.csv` và xuất `snapshots/r1_L2_K1.csv` (**65 hộp**, 0 cờ `checks.py`). Sẵn sàng cho `DIEP` kiểm K2 của `L2`.

- **Mốc so sánh đáy hộp của KHANH.** Trên `snapshots/r1_L3_T.csv`, 92/100 hộp có đủ điểm để ước lượng mặt đường bằng `ground_z`. Trong số đó, 9 hộp lệch đáy quá 0,20 m, tương đương 0,98 hộp trên 10 hộp đo được. Đây là ngưỡng của vòng 2. KHANH đề xuất mục tiêu 0/10 theo cùng cách đo và sẽ kiểm 8 hộp thiếu ước lượng nền bằng góc nhìn Side/Front.

### Bàn giao vòng 1 của DIEP

- **L4 gửi BAO kiểm K1.** Đã áp sửa trên CVAT Task `23` và xuất `snapshots/r1_L4_T.csv` (**70 hộp** trên 6 frame, **0 cờ `checks.py`**; đã xóa 119 hộp ma `E6` từ `r0_L4.csv`, hạ đáy 26 hộp sát chuẩn Gold `≤ 0,20 m`, bật `occluded=1` cho 10 hộp, đổi lớp `s03f14 #1573` từ `Car` sang `Truck`). Sẵn sàng cho `BAO` kiểm K1 của `L4`.
- **L3 gửi BAO kiểm K2.** DIEP xác định 93 điểm trong hộp Car `s05f34 #5302` thuộc dải hàng rào dọc `x = -24 m` trên cam07/cam08 và BEV. KHANH đã xóa hộp này trên task 47, job 46 và ghi `da_sua=co` cho phát hiện E6. Bản lưu `snapshots/r1_L3_K1.csv` có 99 hộp trên 6 frame. Đối chiếu với bản tác giả cho thấy thay đổi duy nhất là hộp 5302. Khi chạy cùng phiên bản `checks.py`, cả bản tác giả và bản K1 đều có một cờ E7 (`R_CENTER_OFFSET`) ở `s03f21 #5212`. BAO kiểm lại tâm hộp này ở lượt K2.
- **L2 (K2 · DIEP bàn giao KIEN).** Đã kiểm lượt 3 trên `snapshots/r1_L2_K1.csv` (65 hộp) và ghi 2 phát hiện vào `ket-qua/audit_log_r1.csv` (`s01f10 #p11` `E6 chinh`, `s01f34 #p4` `E1 nang`, hiện để `da_sua=khong`). Nhờ `KIEN` áp sửa trên CVAT local, cập nhật `da_sua=co` và xuất `snapshots/r1_L2_K2.csv`.
- **Mốc cải thiện đáy hộp V1 → V2 của DIEP (chốt trước Vòng 2).** Trên `snapshots/r1_L4_T.csv`, có `62/70` hộp đo được mặt đường bằng `ground_z` (`0/62` hộp lệch `> 0,20 m`, `5/62` hộp lệch `> 0,15 m` và **`13/62` hộp lệch `> 0,10 m`**, tương đương **`2,10` hộp / 10 hộp đo được**). `DIEP` chốt mục tiêu Vòng 2 đưa số hộp lệch đáy `> 0,10 m` trên `r2_L4_T.csv` về **`0,0` / 10 hộp** theo đúng cùng định nghĩa và cơ sở đo (hạ đáy sát nền ở view Side + chạy Cổng QC `checks.py` + kiểm mắt 8 hộp thiếu `ground_z`).

### Bàn giao vòng 1 của BAO

- **L1 gửi KIEN kiểm K1.** Đã dựng Task `29`, tạo `snapshots/r0_L1.csv` (trạng thái trống 0 hộp) và xuất `snapshots/r1_L1_T.csv` (**71 hộp** trên 6 frame, chế độ Shape). Sẵn sàng cho `KIEN` kiểm K1 của `L1`.
- **Mốc cải thiện V1 → V2 của BAO (chốt trước Vòng 2).** Trên `snapshots/r1_L1_T.csv`, có `70` hộp trong `50 m` với **`7` cờ `checks.py`** (`1,00` cờ / 10 hộp: `2 E2`, `3 E3`, `1 E1`, `1 E6`) và **`7/69` hộp đo được `ground_z` lệch đáy `> 0,20 m`** (`1,01` / 10 hộp đo được). `BAO` chốt mục tiêu Vòng 2 trên `r2_L1_T.csv` giảm số cờ `checks.py` về **`0,00` cờ / 10 hộp** (và lệch đáy `> 0,20 m` về **`0,00` / 10 hộp**) theo đúng cùng định nghĩa đo: căn đáy sát nền ở view Side, nới kích thước khớp Bảng 4.3, kiểm ảnh camera trước/sau và chạy Cổng QC `checks.py` trước khi lưu `r2_L1_T.csv`.
- **L4 (K1 · BAO bàn giao DIEP).** Đã kiểm toàn bộ **70 hộp** trên 6 frame của `snapshots/r1_L4_T.csv` bằng ảnh camera (`cam01..cam09`) đối chiếu LiDAR BEV và ghi **17 phát hiện** (`da_sua=khong`) vào `ket-qua/audit_log_r1.csv`:
  - `5 × E1` (`nang`, ngược đầu ~180°): `s01f13 #1499`, `s01f54 #1512`, `s01f54 #1517`, `s02f28 #1530`, `s03f14 #1563`.
  - `5 × E6` (`chinh`, hộp ma trên cây/hàng rào): `s01f54 #1511`, `s02f49 #1542`, `s03f13 #1557`, `s03f14 #1569`, `s03f14 #1575`.
  - `1 × E4` (`chinh`, sai lớp `Car → Truck`): `s03f13 #1555`.
  - `3 × E8` (`nhe`, thiếu `occluded=1`): `s01f13 #1498`, `s01f54 #1505`, `s02f28 #1533`.
  - `3 × E5` (thiếu vật): `s01f13 Bus` (~24,1 m, `nang`), `s03f13 Car` van trắng (~27,9 m, `nang`), `s03f14 Car` van trắng (~31,9 m, `chinh`).
  - Nhờ `DIEP` áp sửa trên CVAT Task `23`, cập nhật `da_sua=co` trong `audit_log_r1.csv` và xuất `snapshots/r1_L4_K1.csv` để chuyển `KIEN` kiểm K2.
- **L4 đã lưu K1 gửi KIEN kiểm K2.** `DIEP` đã áp đủ 17/17 phát hiện của `BAO` trên CVAT Task `23` (xoay 180° 5 `E1`, xóa 5 `E6`, đổi lớp `s03f13 #1555 → Truck`, bật `occluded=1` cho 3 `E8`, thêm 3 hộp `E5` mới đã kiểm ảnh chiếu 3D→2D: `s01f13 #1580 Bus`, `s03f13 #1581 Car`, `s03f14 #1582 Car`), cập nhật `da_sua=co` trong `audit_log_r1.csv` và xuất `snapshots/r1_L4_K1.csv` (**68 hộp** trên 6 frame). Khi chạy `checks.py`, 67/68 hộp có 0 cờ; riêng hộp mới `s03f13 #1581` có 1 cờ nhầm `E2/R_DAY` do tường rào dọc `x = 5,5 m` kéo ước lượng `ground_z` ảo lên `-0,37 m` trong khi mặt đường thật đo ở `-1,61 m` (khớp `s03f14 #1582` và ảnh `cam09`) — giữ nguyên đáy sát nền thật `-1,61 m` và ghi nhận làm ví dụ cờ nhầm cho `script_report.md`. Sẵn sàng cho `KIEN` kiểm K2 của `L4`.
- **L3 (K2 · BAO bàn giao KHANH).** Đã kiểm toàn bộ **99 hộp** trong [snapshots/r1_L3_K1.csv](snapshots/r1_L3_K1.csv) bằng ảnh camera (`cam01..cam09`), LiDAR BEV 50 m và `checks.py` (cờ duy nhất `s03f21 #5212` `R_CENTER_OFFSET` là lệch tâm thật), ghi **5 phát hiện** (`da_sua=khong`) vào `ket-qua/audit_log_r1.csv`:
  - `2 × E6` (`chinh`, hộp ma): `s03f21 #5213` (`Car` trên bồn cây/vỉa hè sau `#5318`, nguồn `PL`) và `s03f21 #5320` (`Pedestrian` trên cột đèn/cọc đảo giao thông, nguồn `T`).
  - `1 × E1` (`nang`, sai hướng ~90°): `s04f04 #5238` (`Car` đang đi thẳng `-y` ~270° nhưng `yaw=2°`, nguồn `PL`).
  - `1 × E4` (`chinh`, sai lớp `Truck → Bus`): `s05f34 #5339` (xe buýt thân liền `10,55 × 2,55 × 3,15 m`, nguồn `T`).
  - `1 × E7` (`chinh`, lệch tâm — khớp cờ `R_CENTER_OFFSET`): `s03f21 #5212` (`Car` lệch lên trước ~0,5 m so với thân xe, nguồn `PL`).
  - Nhờ `KHANH` áp sửa trên CVAT Task `47`, cập nhật `da_sua=co` trong `audit_log_r1.csv` và xuất `snapshots/r1_L3_K2.csv` (bản nhãn v0 của `L3`).

### L3 sau lượt K2 của BAO trên máy KHANH

KHANH đã đối chiếu 5 ca trên bản K1, lưu 3 sửa đổi trên task 47 và xuất [r1_L3_K2.csv](snapshots/r1_L3_K2.csv) từ phản hồi GET sau khi lưu. Sáu frame theo thứ tự trong job 46 có 8, 10, 25, 19, 26 và 10 hộp, tổng cộng 98 hộp.

| Frame và ID | Kết quả đối chiếu |
| --- | --- |
| `s03f21 #5213` | Đã xóa hộp Car. Trên cam07/cam08, điểm của #5213 chiếu lên bồn cây và cọc sau đầu SUV. Cụm điểm của #5318 bao thân SUV. |
| `s03f21 #5212` | Đã dịch tâm 0,50 m về sau theo trục dọc xe. Tâm XY mới là (−25,3496 m, −13,2275 m). Hộp bao 57 điểm so với 49 trước sửa. QC hết cờ E7. |
| `s04f04 #5238` | Đã xoay hướng từ 0,0333 lên 4,7124 rad. Trên cam01/cam03, đuôi xe phía trước cùng chiều làn −y. Sau sửa, QC còn một cờ E1 ở đây. Luật PCA lấy 15 điểm trong bán kính 2,43 m và đo trục 170,6°. Ảnh chiếu cho thấy xe bị che sau #5221, điểm chỉ phủ một dải hẹp. Giữ hướng 270° theo camera. |
| `s03f21 #5320` | Giữ Pedestrian. Cam06 cho thấy đầu, thân, hai chân của người đứng cạnh cọc đỏ. Hộp chứa 47 điểm. |
| `s05f34 #5339` | Giữ Truck. Cam05/cam09 cho thấy cabin và thùng hàng có gân, phủ bạt. Hộp chứa 688 điểm. |

Đối chiếu toàn bộ bản ghi trên máy chủ với K1 cho thấy chỉ ba ID đầu trong bảng thay đổi. Hai đề xuất cuối vẫn có ghi chú phản hồi trong nhật ký để BAO đối chiếu. Khi chốt báo cáo, cần phân xử hai dòng này vì `audit_report.py` đếm cả các dòng có `da_sua=khong`.
- **Phân xử của BAO cho 2 ca giữ lại ở `L3 K2`:** đồng ý kết luận đối chiếu ảnh camera của `KHANH` (`cam06` xác nhận người đứng ở `s03f21 #5320` và `cam05/cam09` xác nhận xe tải phủ bạt `s05f34 #5339`), giữ nguyên cả hai hộp trong `r1_L3_K2.csv` và đánh dấu hai đề xuất này đã chốt phương án giữ nguyên (đề nghị `KHANH` loại khỏi bảng lỗi xác nhận khi cập nhật `member_report`).

### Bản lưu L1, L2 và L4 trên máy KHANH

Theo yêu cầu của KHANH, Codex đã dựng ba task CVAT 2.83.0 trên máy KHANH từ các snapshot bàn giao. Task 29 của BAO và task 23 của DIEP là task gốc trên máy của từng người. Các liên kết localhost dưới đây mở trên máy KHANH. Mỗi task mới có 6 frame và 7 ảnh camera cho mỗi frame. CSV dùng ID do CVAT cấp khi ghi lên task mới. Tổng cộng 206 cuboid xuất từ phản hồi GET sau lưu đã khớp theo frame, lớp, tọa độ, kích thước, yaw và thuộc tính che khuất. Tra cặp frame và ID ở [bảng đối chiếu](doi_chieu_id_cvat_r1.csv).

| Lượt | Người kiểm và người lưu | Snapshot nhận → bản lưu | Kết quả QC trên bản lưu |
| --- | --- | --- | --- |
| [L1 K1 · task 48, job 47](http://localhost:8080/tasks/48/jobs/47) | Codex làm cho KHANH ở lượt phân công KIEN | L1 T của BAO (71) → [L1 K1 (74)](snapshots/r1_L1_K1.csv) | 3 cờ trên 2 hộp |
| [L2 K2 · task 49, job 48](http://localhost:8080/tasks/49/jobs/48) | DIEP kiểm K2. Codex đối chiếu và lưu cho KHANH ở phần bàn giao KIEN | L2 K1 (65) → [L2 K2 (64)](snapshots/r1_L2_K2.csv) | 0 cờ |
| [L4 K2 · task 50, job 49](http://localhost:8080/tasks/50/jobs/49) | Codex làm cho KHANH ở lượt phân công KIEN | L4 K1 do DIEP lưu (68) → [L4 K2 (68)](snapshots/r1_L4_K2.csv) | 1 cờ E2 đã có ở bản K1 |

**L1.** Lượt K1 thêm 6 vật, bỏ 2 hộp E6 và 1 hộp ngoài 50 m (ID cũ 4647, cách 51,2 m). Các sửa đổi còn lại gồm nới chiều dài 2 hộp Cyclist, đổi 1 van chở hàng thành Truck và bật che khuất cho 15 hộp. Hộp ngoài phạm vi chỉ xuất hiện trong bảng đối chiếu. Ở `s05f05 #5413`, mặt trước xe tải xanh rõ trên cam09, chiều dài ước lượng vì cabin che đuôi. Trên bản K1, `s01f52 #5350` có 28 điểm, cam03 cho thấy phần đuôi xe bị che giữa các xe cùng làn (cờ E1). Ở `s02f19 #5357`, cam05/cam09 cho thấy xe sau dải phân cách. Đáy −2,16 m, nền ước lượng +1,83 m gây cờ E2 và E6. Không dùng giá trị nền đó để nâng hộp.

**L2.** Codex đối chiếu 15 điểm của hộp `s01f10/p11` với bụi cây trên cam05/cam09 rồi xóa. Ở `s01f34/p4`, cam07 cho thấy tay người lái và ghi đông phía trái ảnh. Đã xoay yaw từ 1,8996 lên 5,0412 rad. ID mới là 5425. Cả hai dòng DIEP bàn giao đều đã ghi `da_sua=co`.

**L4.** Đã đảo hướng các ID cũ 1533, 1541, 1564 và 1568. Đã bật che khuất cho 1549, 1559, 1563 và 1568. ID mới 5530 ở `s03f13` là 1581 trên task của DIEP. Cờ đáy ở đây đã được đối chiếu với mặt đường thật khoảng −1,61 m ở K1.

### L1 K2 · lượt tự kiểm bổ sung theo yêu cầu KHANH

Codex đã chiếu lại toàn bộ 74 hộp K1 lên ảnh camera của sáu frame, đối chiếu bảy ca ở nhiều góc và chạy lại QC trên dữ liệu VF. Ba xe còn thiếu thuộc tính che khuất theo R-004-05. Codex bật `occluded=1` trên task 48, job 47. Sau khi lưu, GET trả đủ 74 hộp. So với GET trước sửa, đúng ba thuộc tính này thay đổi. Hai lượt L1 cùng do Codex làm cho KHANH. Nhóm vẫn cần người thứ hai kiểm độc lập theo [TEAM](TEAM.md).

| Frame | ID task 48 | Dấu hiệu trên camera |
| --- | ---: | --- |
| s03f00 | 5370 | Ở cam01/cam03 và cam06, xe gần che góc dưới bên trái và sườn xe có mảng đỏ ở đuôi. |
| s04f22 | 5379 | Ở cam01/cam03/cam06, xe bạc gần che phần bên phải và phần dưới thân xe phía sau. |
| s04f22 | 5401 | Cam07 cho thấy xe bạc gần che hầu hết sườn xe xa. Cam08 thấy phần đuôi xe xa. |

[CSV L1 sau tự kiểm](snapshots/r1_L1_K2.csv) vẫn có ba cờ QC ở #5350 và #5357, với căn cứ camera và nền đã nêu trên. Ở `s03f35 #5378`, cam08 thấy người mặc áo cam đứng bên lề. Ở `s05f05 #5413`, cam09 thấy mặt trước xe tải. Giữ hình học của hai hộp này.

## 3. Lịch chuyền tay Vòng 2 (`ket-qua/schedule_r2.csv`)

| Phần việc | Frames (giữ nguyên Vòng 1) | Tác giả (`T`) | Kiểm 1 (`K1`) | Kiểm 2 (`K2`) |
|---|---|---|---|---|
| `L1` | `s03f00 s03f35 s01f52 s04f22 s05f05 s02f19` | `BAO` | `KHANH` | `KIEN` |
| `L2` | `s01f46 s01f34 s01f10 s04f25 s05f41 s03f28` | `KIEN` | `DIEP` | `KHANH` |
| `L3` | `s01f30 s02f53 s05f26 s05f34 s04f04 s03f21` | `KHANH` | `BAO` | `DIEP` |
| `L4` | `s02f28 s01f54 s03f14 s02f49 s01f13 s03f13` | `DIEP` | `KIEN` | `BAO` |

## 4. Ghi chú Đơn đổi yêu cầu, Vòng 2, QC 5 & Bàn giao cuối (`BAO` hoàn tất khi nhóm offline)

- **Ghi nhận minh bạch về đóng góp & chuyển giao:** Khanh và Codex đã hoàn tất Vòng 1 tại mốc `d119df6` (`r1_L1_K1/K2`, `r1_L2_K2`, `r1_L4_K2`, `doi_chieu_id_cvat_r1.csv`, `member_report_v0.md`). Sau đó các thành viên offline, nên `BAO` (`@baobao201`) trực tiếp hoàn tất toàn bộ Vòng 2 (`r2_L{1..4}_{T,K1,K2}` nối tiếp giữ nguyên hệ ID từ `d119df6`), nghiệm thu QC 5, các báo cáo và `present.pdf`.
- **Đơn đổi yêu cầu từ Coach:** Không công bố thay đổi ngưỡng bắt buộc ngoài `guideline_v1.md` (`DX-01`, `DX-02`, `DX-04` đã duyệt; `DX-03` ở trạng thái `cho_duyet`).
- **Thay đổi áp dụng ở Vòng 2:** giữ nguyên `T` và `frames`, đổi chỗ `K1 ↔ K2` qua `scripts/session.py --round 2` (`schedule_r2.csv`). Hoàn thành 12 snapshot Vòng 2 qua Cổng QC `checks.py` (`0` cờ thật trên cả 4 bản chốt `r2_L{1..4}_K2.csv`, kèm `audit_log_r2.csv` `50` dòng có cột `co_bi_script_co`).
- **Nghiệm thu QC 5:** Khóa SHA256 bộ `r2_L{1..4}_K2.csv` (`304` hộp `≤ 50 m`); lấy mẫu `64` hộp (`seed=404`, `16/lô`, `33` hộp frame khó, `6` `Truck/Bus`, `27` hộp `30–50 m`) trong `qc5.csv` và quét `4` frame chéo (`s03f35`, `s01f34`, `s01f30`, `s02f49`) trong `qc5-frames.csv`. Kết quả `0/64` lỗi (`Wilson 95% CI: 0,0–5,7%`), `0/4` frame có `E5` -> **`Release`** (`ket-qua/decision.md`).
- **Mở Gold (`T8`):** Bộ `gold_report.md` và Slide 5 của `present.pdf` giữ đúng số liệu thật `r0 → v0 → v1` (`214,6 cuboid/giờ`, tiết kiệm `25,6%`) và chừa sẵn bảng đối chiếu Gold chờ Coach mở tại phút `200`.

### Đối chiếu CVAT trên máy KHANH sau bàn giao vòng 2

BAO đã thực hiện các lượt vòng 2 và bàn giao đủ 12 snapshot tại commit `7838b3d`. Codex đã đồng bộ các nhãn đó lên bốn task của KHANH. Trước khi ghi, cả 304 hộp trên máy KHANH khớp với bốn bản K2 vòng 1 ở `d119df6`. Với mỗi lô, Codex áp các thay đổi theo thứ tự T → K1 → K2, đọc lại toàn bộ nhãn trên CVAT và xuất CSV ngay sau từng lượt.

| Lô | Task / job trên máy KHANH | Lượt phân công cho KHANH, KIEN | Hộp đổi ở T / K1 / K2¹ | Hộp khớp ở K2 | Cờ QC ở K2 |
| --- | --- | --- | ---: | ---: | ---: |
| L1 | [48 / 47](http://localhost:8080/tasks/48/jobs/47) | KHANH K1, KIEN K2 | 8 / 5 / 6 | 74/74 | 3 |
| L2 | [49 / 48](http://localhost:8080/tasks/49/jobs/48) | KIEN T, KHANH K2 | 17 / 12 / 4 | 64/64 | 0 |
| L3 | [47 / 46](http://localhost:8080/tasks/47/jobs/46) | KHANH T | 16 / 12 / 5 | 98/98 | 1 |
| L4 | [50 / 49](http://localhost:8080/tasks/50/jobs/49) | KIEN K1 | 12 / 3 / 3 | 68/68 | 1 |

¹ T so với K2 vòng 1, K1 so với T, K2 so với K1. Các ô đếm số ID có ít nhất một trường thay đổi. Cả 50 dòng K1/K2 trong [nhật ký vòng 2](audit_log_r2.csv) khớp với tập ID đã đổi theo từng lượt. Tên thành viên ở cột vai thể hiện lịch phân công. Lần đồng bộ này sử dụng các quyết định nhãn của BAO.

Cả 12 CSV xuất từ phản hồi GET khớp dữ liệu nhãn của bản bàn giao ở từng frame, ID, lớp, tọa độ tâm, kích thước, yaw và cờ che khuất. Bốn bản K2 có tổng cộng 304 hộp trên 24 frame. Khi chạy `ket-qua/checks.py` trên các bản xuất K2 với Data-VF, năm cờ còn lại nằm ở các ID 5350, 5357, 5238 và 5530 đã được BAO giải thích trong [quyết định QC5](decision.md).

[Bảng đối chiếu 12 lần xuất](doi_chieu_cvat_r2.csv) ghi SHA-256 của CSV xuất trực tiếp và của CSV nhóm bàn giao trên Windows (CRLF). Một số giá trị trong bản bàn giao được viết đủ sáu chữ số thập phân, ví dụ `3.950000` so với `3.95` trong CSV xuất trực tiếp. Bốn SHA-256 của tệp bàn giao K2 khớp với quyết định Release.
