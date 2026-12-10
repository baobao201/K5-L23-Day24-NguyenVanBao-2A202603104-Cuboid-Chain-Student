# Báo cáo đối chiếu Gold, Chi phí Pre-label & Hiệu suất · Nhóm 004

- **Nhóm:** `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`) — Vòng 1 chốt theo mốc `d119df6`, Vòng 2 + QC 5 + báo cáo cuối do `BAO` hoàn tất khi các thành viên khác offline.
- **Bộ snapshot v1 đã khóa (`QC 5 = Release`):** `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`, `r2_L4_K2.csv` (**`304`** cuboid trong `≤ 50 m`, `0` hộp ngoài phạm vi).
- **Lưu ý bảo mật (RULES.md):** Học viên không có thư mục `/gold/`; bảng đối chiếu Gold giữ sẵn cấu trúc cho phiên mở Gold lúc `phút 200`, mọi số liệu `r0 → v0 → v1` và `prelabel.py cost` dưới đây đều đo trực tiếp trên bộ tệp đã xác minh.

---

## 1. Diễn biến số lượng hộp (`r0 → v0 → v1`) và Hiệu suất (§9.3)

| Phần việc | `r0` (Pre-label) | `v0` (`r1_K2` ≤50 m) | `v1` (`r2_K2` ≤50 m) | Trong `30 m` (`r0 → v1`) | Phân bố lớp ở `v1` (`≤ 50 m`) |
|---|---:|---:|---:|---:|---|
| `L1` (`BAO`) | `0` | `74` | `74` | `0 → 66` | `62 Car, 6 Cyclist, 3 Ped, 3 Truck` |
| `L2` (`KIEN`) | `81` | `64` | `64` | `52 → 42` | `51 Car, 9 Cyclist, 3 Ped, 1 Bus` |
| `L3` (`KHANH`) | `205` | `98` | `98` | `120 → 56` | `64 Car, 14 Ped, 10 Cyclist, 8 Truck, 2 Bus` |
| `L4` (`DIEP`) | `189` | `68` | `68` | `126 → 47` | `55 Car, 9 Cyclist, 2 Truck, 1 Bus, 1 Ped` |
| **Tổng cộng** | **`475`** | **`304`** | **`304`** | **`298 → 211`** | **`232 Car, 34 Cyc, 21 Ped, 13 Truck, 4 Bus`** |

- **Hiệu suất hoàn thành (§9.3):** Công thức `cuboid(v1) × 60 / 85` phút gán & kiểm ở cả hai vòng = **`304 × 60 / 85 = 214,6 cuboid/giờ`**.
- Trong phạm vi `≤ 30 m`, số hộp giảm từ `298` xuống `211` (`-29,2%`) nhờ loại bỏ hàng loạt hộp ma `E6` bám hàng rào/bụi cây ở `L3` (`205 → 98`) và `L4` (`189 → 68`), đồng thời bổ sung `10` vật `E5` bị `PL`/`T` bỏ sót ở Vòng 1.

---

## 2. Chi phí sửa Pre-label (`scripts/prelabel.py cost`, `r0 → r2_K2`)

| Phạm vi | `prelabel` | `final` | `kept` | `edited` | `deleted` | `added` | `chi_phi_sua` | `chi_phi_ve_tu_dau` | `tiet_kiem` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `L1` (từ task trống) | `0` | `74` | `0` | `0` | `0` | `74` | `74,0` | `74` | `0,0%` |
| `L2` | `81` | `64` | `43` | `20` | `18` | `1` | `16,4` | `64` | `74,4%` |
| `L3` | `205` | `98` | `43` | `27` | `135` | `28` | `82,0` | `98` | `16,3%` |
| `L4` | `189` | `68` | `38` | `27` | `124` | `3` | `53,7` | `68` | `21,0%` |
| **Gộp 4 lô (`r0 → r2_K2`)** | **`475`** | **`304`** | **`124`** | **`74`** | **`277`** | **`106`** | **`226,1`** | **`304`** | **`25,6%`** |
| **Đánh bóng `v0 → v1` (`r1_K2 → r2_K2`)** | `304` | `304` | `283` | `21` | `0` | `0` | `10,5` | `304` | `96,5%` |

---

## 3. Khung đối chiếu Gold công khai tại T8 (`phút 200`)

*(Chờ Coach mở Gold tại phút 200; không tự bịa số F1.)*

| Chỉ số so với Gold | `r0` (Pre-label) | `v0` (`r1_K2`) | `v1` (`r2_K2`) | Ghi chú đối chiếu |
|---|---:|---:|---:|---|
| Weighted F1 (`Car/Truck/Bus/Cyclist/Pedestrian`) | `_(Chờ T8)_` | `_(Chờ T8)_` | `_(Chờ T8)_` | So 5 lớp trên `24` frame (`≤ 50 m`) |
| Sai số ngược đầu (`E1`, >90°) | `_(Chờ T8)_` | `_(Chờ T8)_` | `_(Chờ T8)_` | Mục tiêu = `0` ca sau Vòng 1 & Vòng 2 |
| Lệch đáy (`E2`) & sai kích thước (`E3`) | `_(Chờ T8)_` | `_(Chờ T8)_` | `_(Chờ T8)_` | Tham chiếu `0/280` lệch thật `> 0,10 m` ở `v1` |
| Bắt thật / Gây thêm / Bỏ lọt theo lượt | `—` | `_(Chờ T8)_` | `_(Chờ T8)_` | Đối chiếu `audit_log_r1.csv` & `audit_log_r2.csv` |

---

## 4. Ba nhận xét rút ra từ dữ liệu thật của dây chuyền

1. **Hiệu quả pre-label phụ thuộc trực tiếp vào tỷ lệ hộp ma:** Lô `L2` giữ nguyên `43/64` hộp nên tiết kiệm **`74,4%`** (`16,4` vs `64`), trong khi `L3` và `L4` phải xóa `135` và `124` hộp ma khiến tiết kiệm chỉ còn **`16,3%`** và **`21,0%`**. Tính cả `L1` dựng tay `74` hộp, tổng tiết kiệm `r0 → v1` là **`25,6%`** (`226,1` vs `304`); còn riêng Vòng 2 (`r1_K2 → r2_K2`) chỉ tốn chi phí `10,5` (tiết kiệm **`96,5%`**) để kéo lỗi lệch đáy thực `> 0,10 m` về **`0/280`**.
2. **Ca gây thêm lỗi ở K1 và bị bắt lại ở K2 (`audit_log_r2.csv`):** Ở Vòng 2 `L1 K1`, `KHANH` mở rộng kích thước hộp bị che khuất `s01f52 #5350` từ `3,42 × 1,59 × 1,68 m` lên `3,95 × 1,75 × 1,58 m` mà không điều chỉnh `z`, khiến đáy tụt xuống `-1,83 m` (`-0,31 m` dưới mặt đường dốc `-1,52 m`). Ở lượt tiếp theo, luật `R_DAY` bắt trúng cờ trên `r2_L1_K1.csv` (`co_bi_script_co=co`) để `KIEN` nâng `z = -0,73 m` trên `r2_L1_K2.csv`.
3. **Bằng chứng về bẫy đồng thuận (`T = K1 != đúng`):** Ở Vòng 1 `L4`, `4` xe ngược đầu `~180°` trên góc nhìn camera sau (`s02f28 #1533`, `s02f49 #1541`, `s03f14 #1564`, `s03f14 #1568`) đi qua cả bản `PL → DIEP (T) → BAO (K1)` mà không bị phát hiện vì hình chữ nhật BEV vẫn song song trục làn; chỉ đến lượt K2 đối chiếu lưới đầu/đuôi trên `cam01/cam03/cam09` mới xoay đúng hướng. Điều này cho thấy độ đồng thuận cao giữa các lượt chưa đồng nghĩa đúng với Gold.
