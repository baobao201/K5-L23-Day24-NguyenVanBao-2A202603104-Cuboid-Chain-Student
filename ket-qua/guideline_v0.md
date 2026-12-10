# Guideline gán nhãn Cuboid 3D v0 · Nhóm `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)

> **Phiên bản:** v0 (T1 · Khóa trước Vòng 1). Tài liệu tối đa 1 trang, áp dụng thống nhất trên cả 4 phần việc `L1–L4`.

## 1. Phạm vi, hệ tọa độ & kích thước chuẩn (Bảng 4.3)
- **5 lớp cố định:** `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`. Gán dạng **Shape** độc lập từng frame (không gán Track, không nội suy).
- **Phạm vi:** Tâm cuboid nằm trong bán kính ngang $\le 50\text{ m}$ quanh tâm LiDAR.
- **Hệ trục LiDAR:** $+x$ sang trái, $+y$ ra sau, $+z$ hướng lên; `yaw` tính từ $+x$ ngược chiều kim đồng hồ (radian).

| Lớp | Dài $l$ (m) | Rộng $w$ (m) | Cao $h$ (m) | Dung sai V0 |
| --- | --- | --- | --- | --- |
| `Car` | 3,8 – 5,3 | 1,7 – 2,1 | 1,4 – 2,1 | $\pm 15\%$ |
| `Truck` | 2,0 – 16,0 | 1,5 – 2,6 | 0,8 – 4,1 | $\pm 15\%$ |
| `Bus` | 10,0 – 18,5 | 2,5 – 3,1 | 3,0 – 3,5 | $\pm 15\%$ |
| `Cyclist` | 1,6 – 3,5 | 0,5 – 1,5 | 1,4 – 2,0 | $\pm 15\%$ |
| `Pedestrian` | 0,3 – 0,9 | 0,3 – 0,9 | 0,9 – 1,95 | $\pm 15\%$ |

## 2. Quy tắc đo được (v0)
1. **`[R-004-01]` Hướng đầu xe (`E1`):** Xác định đầu/đuôi bằng ảnh camera (đèn pha = đầu, đèn hậu đỏ = đuôi; xe đỗ cùng chiều làn đường). Độ lệch `yaw` $\le 30^\circ$; lệch $30^\circ\text{–}90^\circ$ ghi `E1` mức `chinh`, lệch $> 90^\circ$ (ngược đầu) ghi `E1` mức `nang`.
2. **`[R-004-02]` Đáy chạm mặt đường (`E2`):** Căn ở góc nhìn Side/Front bằng cách **hạ/nâng cả hộp** sao cho đáy $z - h/2$ sát hàng điểm mặt đất; khoảng hở hoặc chìm $\le 0{,}30\text{ m}$. Vượt ngưỡng ghi `E2` mức `chinh`.
3. **`[R-004-03]` Kích thước & Tâm (`E3`, `E7`):** Ba chiều $(l, w, h)$ nằm trong Bảng 4.3 ($\pm 15\%$ ở V0); tâm cụm điểm trùng tâm hộp ở view Top, lệch $\le 0{,}30\text{ m}$. Vượt ngưỡng ghi `E3` / `E7` mức `chinh`.
4. **`[R-004-04]` Thưa điểm & Vật bị thiếu (`E5`, `E6`):** Vật trong $\le 50\text{ m}$ có $\ge 5$ điểm LiDAR hoặc thấy rõ trên camera phải có hộp (thiếu $\le 30\text{ m}$ = `E5` `nang`; $> 30\text{–}50\text{ m}$ = `E5` `chinh`). Hộp $< 5$ điểm, chỉ ôm nền đất/tường/cây hoặc trùng lặp `IoU > 0,30` là hộp ma (`E6` `chinh`).
5. **`[R-004-05]` Ranh giới `Car`/`Truck` & Che khuất (`E4`, `E8`):** SUV, MPV, bán tải dân dụng thuộc dải xe con $\rightarrow$ `Car`; xe tải thùng, xe chuyên dụng hoặc van chở hàng ($l > 5{,}3\text{ m}$ hoặc $h > 2{,}1\text{ m}$) $\rightarrow$ `Truck`; xe buýt thân liền ($l \in [10{,}0;\ 18{,}5]\text{ m}$) $\rightarrow$ `Bus`. Bật `occluded=1` khi bị che mất $\ge 15\text{–}20\%$ thân vật trên camera/LiDAR (`E8` `nhe`).
6. **`[R-004-06]` Ranh giới `Pedestrian`/`Cyclist` & Ca mơ hồ (`E4`):** Người đang ngồi/lái xe hai bánh $\rightarrow$ `Cyclist` (1 hộp bao cả người và xe); người đi bộ hoặc dắt xe bằng chân trên mặt đường $\rightarrow$ `Pedestrian` (nhầm giữa hai lớp này ghi `E4` `nang`). Ca thiếu bằng chứng phải ghi mã frame, dấu hiệu và chuyển phân xử, không sửa quy tắc bằng miệng.

## 3. Bảng mã lỗi chuẩn (`E1`–`E8`)
| Mã | Tên lỗi | Tiêu chí nhận ra nhanh | Mức mặc định |
| --- | --- | --- | --- |
| `E1` | Sai hướng | Lệch $> 90^\circ$ (`nang` - ngược đầu); lệch $30^\circ\text{–}90^\circ$ (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy $z$ | Đáy lơ lửng hoặc chìm $> 0{,}30\text{ m}$ so với mặt đường | `chinh` |
| `E3` | Sai kích thước | Dài, rộng, cao lệch $> 15\%$ hoặc ngoài Bảng 4.3 $\pm 15\%$ | `chinh` |
| `E4` | Sai lớp | Nhầm `Car`/`Truck`/`Bus` (`chinh`); nhầm `Pedestrian` $\leftrightarrow$ `Cyclist` (`nang`) | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điều kiện trong $50\text{ m}$ chưa có hộp ($\le 30\text{ m}$ = `nang`; $> 30\text{ m}$ = `chinh`) | `nang` / `chinh` |
| `E6` | Hộp ma / trùng | Không có vật thật ($< 5$ điểm, ôm nền/tường/cây) hoặc `BEV-IoU > 0,30` | `chinh` |
| `E7` | Lệch tâm | Tâm hộp lệch rõ cụm điểm $> 0{,}30\text{ m}$ (chấm Gold: `BEV-IoU` $\in [0{,}5;\ 0{,}7)$) | `chinh` |
| `E8` | Sai `occluded` | Cờ `occluded` (`0`/`1`) bật/tắt sai ngưỡng che khuất $15\text{–}20\%$ | `nhe` |
