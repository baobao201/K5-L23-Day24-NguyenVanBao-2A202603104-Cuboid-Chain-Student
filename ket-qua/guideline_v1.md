# Guideline gán nhãn Cuboid 3D v1 · Nhóm `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)

> **Phiên bản:** v1 (Khóa sau T5 · Áp dụng cho Vòng 2, Cổng QC và Nghiệm thu QC 5). Chỉ áp dụng các đề xuất có `trang_thai=da_duyet` trong `ket-qua/cr_form.csv` (`DX-01`, `DX-02`, `DX-04`). Đề xuất `DX-03` (`cho_duyet`) **không áp dụng** — giữ nguyên quy tắc `R-004-06` của v0.

## Changelog v0 $\rightarrow$ v1
| Mã đề xuất | Rule ID | Trạng thái | Thay đổi áp dụng trong v1 |
| --- | --- | --- | --- |
| `DX-01` | `R-004-02` | `da_duyet` | `[DX-01 \| da_duyet]` Siết sai số đáy hộp từ $\le 0{,}30\text{ m}$ xuống $\le 0{,}20\text{ m}$ khớp chuẩn Gold |
| `DX-02` | `R-004-03` | `da_duyet` | `[DX-02 \| da_duyet]` Bắt buộc chạy cổng QC `checks.py` trước khi chuyền lượt và rà biên lề đường khi chỉnh `E7` |
| `DX-03` | `R-004-06` | `cho_duyet` | **Chưa áp dụng** — giữ nguyên `R-004-06` của v0 (hộp vướng ca biên gắn `ambiguous_pending=yes` khi QC) |
| `DX-04` | `R-004-03` | `da_duyet` | `[DX-04 \| da_duyet]` Áp dụng Đơn A: siết phạm vi kiểm soát $\le 30\text{ m}$ với sai số kích thước $\pm 5\%$ (`Car`/`Truck`/`Bus`) và $\pm 10\%$ (`Pedestrian`/`Cyclist`) |

## 1. Phạm vi, hệ tọa độ & kích thước chuẩn (v1)
- **5 lớp cố định:** `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian` (gán **Shape** độc lập từng frame).
- **Phạm vi nghiệm thu lô:** $\le 50\text{ m}$ theo QC 5; **phạm vi siết chặt Đơn A (`DX-04`):** $\le 30\text{ m}$.
- **Hệ trục LiDAR:** $+x$ sang trái, $+y$ ra sau, $+z$ hướng lên; `yaw` tính từ $+x$ ngược chiều kim đồng hồ (radian).

| Lớp | Dài $l$ (m) | Rộng $w$ (m) | Cao $h$ (m) | Sai số Đơn A ($\le 30\text{ m}$) |
| --- | --- | --- | --- | --- |
| `Car` | 3,8 – 5,3 | 1,7 – 2,1 | 1,4 – 2,1 | $\pm 5\%$ |
| `Truck` | 2,0 – 16,0 | 1,5 – 2,6 | 0,8 – 4,1 | $\pm 5\%$ |
| `Bus` | 10,0 – 18,5 | 2,5 – 3,1 | 3,0 – 3,5 | $\pm 5\%$ |
| `Cyclist` | 1,6 – 3,5 | 0,5 – 1,5 | 1,4 – 2,0 | $\pm 10\%$ |
| `Pedestrian` | 0,3 – 0,9 | 0,3 – 0,9 | 0,9 – 1,95 | $\pm 10\%$ |

## 2. Quy tắc đo được (v1)
1. **`[R-004-01]` Hướng đầu xe (`E1`):** Xác định đầu/đuôi qua ảnh camera (đèn pha = đầu, đèn hậu = đuôi). Độ lệch `yaw` $\le 30^\circ$; lệch $30^\circ\text{–}90^\circ$ là `E1` `chinh`, $> 90^\circ$ là `E1` `nang`.
2. **`[R-004-02]` Đáy chạm mặt đường (`E2` · `DX-01`):** Hạ/nâng **cả hộp** ở view Side sao cho $|z_{\text{đáy}} - z_{\text{nền}}| \le 0{,}20\text{ m}$ (không kéo riêng cạnh đáy).
3. **`[R-004-03]` Kích thước, Tâm & Cổng QC (`E3`, `E7` · `DX-02`, `DX-04`):** Trong $\le 30\text{ m}$, sai số $(l, w, h) \le 5\%$ (`Car`/`Truck`/`Bus`) và $\le 10\%$ (`Pedestrian`/`Cyclist`) so với cụm điểm thật và nằm trong Bảng 4.3. Tâm hộp lệch tâm cụm điểm $\le 0{,}30\text{ m}$ (kiểm biên lề đường). **Bắt buộc chạy `ket-qua/checks.py` làm cổng QC trước khi chuyền**; cờ còn lại phải sửa hoặc ghi rõ lý do.
4. **`[R-004-04]` Thưa điểm & Vật bị thiếu (`E5`, `E6`):** Vật trong $\le 50\text{ m}$ có $\ge 5$ điểm LiDAR hoặc thấy rõ trên camera phải có hộp (`E5` $\le 30\text{ m}$ = `nang`; $> 30\text{–}50\text{ m}$ = `chinh`). Xóa hộp $< 5$ điểm, chỉ ôm nền/tường/cây hoặc trùng `BEV-IoU > 0,30` (`E6`).
5. **`[R-004-05]` Ranh giới `Car`/`Truck` & Che khuất (`E4`, `E8`):** SUV, MPV, bán tải dân dụng thuộc dải xe con $\rightarrow$ `Car`; xe tải/van ($l > 5{,}3\text{ m}$ hoặc $h > 2{,}1\text{ m}$) $\rightarrow$ `Truck`; xe buýt ($l \in [10{,}0;\ 18{,}5]\text{ m}$) $\rightarrow$ `Bus`. Bật `occluded=1` khi bị che $\ge 15\text{–}20\%$ (`E8` `nhe`).
6. **`[R-004-06]` Ranh giới `Pedestrian`/`Cyclist` & Ca mơ hồ (`E4`):** Giữ nguyên v0 (`DX-03` đang `cho_duyet`). Người đang ngồi/lái xe hai bánh $\rightarrow$ `Cyclist`; người đi bộ hoặc dắt xe bằng chân trên mặt đường $\rightarrow$ `Pedestrian`. Ca thiếu bằng chứng chuyển phân xử, không sửa bằng miệng.
