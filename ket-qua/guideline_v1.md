# Guideline gán nhãn Cuboid 3D v1 · Nhóm `004` (`BAO`, `KIEN`, `KHANH`, `DIEP`)

> **Phiên bản:** v1 (Khóa sau T5 · Áp dụng cho Vòng 2, Cổng QC và Nghiệm thu QC 5). Chỉ áp dụng các đề xuất có `trang_thai=da_duyet` trong `ket-qua/cr_form.csv` (`DX-01`, `DX-02`, `DX-04`). Đề xuất `DX-03` (`cho_duyet`) **không áp dụng** — giữ nguyên quy tắc `R-004-02` ($\le 0{,}30\text{ m}$) của v0.

## Changelog v0 $\rightarrow$ v1
| Mã đề xuất | Rule ID | Trạng thái | Thay đổi áp dụng trong v1 |
| --- | --- | --- | --- |
| `DX-01` | `R-004-04` | `da_duyet` | `[DX-01 \| da_duyet]` Bắt buộc đối chiếu camera + chạy `rule_ghost_ground` (loại hộp ma cây/bụi/dải phân cách có $< 15\%$ điểm cao hơn nền $0{,}25\text{ m}$) |
| `DX-02` | `R-004-05` | `da_duyet` | `[DX-02 \| da_duyet]` Bắt buộc rà `occluded=1` qua các góc camera tiền cảnh (`cam01`/`cam03`/`cam09`) cho xe bị che $\ge 15\text{–}20\%$ |
| `DX-03` | `R-004-02` | `cho_duyet` | **Chưa áp dụng** — giữ nguyên ngưỡng đáy $\le 0{,}30\text{ m}$ của v0 (hộp vướng ca biên gắn `ambiguous_pending=yes` khi QC) |
| `DX-04` | `R-004-01` | `da_duyet` | `[DX-04 \| da_duyet]` Bắt buộc đối chiếu đèn hậu/chiều làn trên camera (`E1`) và quét nhà chờ/xe lớn trong $50\text{ m}$ (`E5`) trước khi qua cổng QC `checks.py` |

## 1. Phạm vi, hệ tọa độ & kích thước chuẩn (v1)
- **5 lớp cố định:** `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian` (gán **Shape** độc lập từng frame).
- **Phạm vi nghiệm thu lô:** $\le 50\text{ m}$ quanh tâm LiDAR.
- **Hệ trục LiDAR:** $+x$ sang trái, $+y$ ra sau, $+z$ hướng lên; `yaw` tính từ $+x$ ngược chiều kim đồng hồ (radian).

| Lớp | Dài $l$ (m) | Rộng $w$ (m) | Cao $h$ (m) | Dung sai (v1) |
| --- | --- | --- | --- | --- |
| `Car` | 3,8 – 5,3 | 1,7 – 2,1 | 1,4 – 2,1 | $\pm 15\%$ |
| `Truck` | 2,0 – 16,0 | 1,5 – 2,6 | 0,8 – 4,1 | $\pm 15\%$ |
| `Bus` | 10,0 – 18,5 | 2,5 – 3,1 | 3,0 – 3,5 | $\pm 15\%$ |
| `Cyclist` | 1,6 – 3,5 | 0,5 – 1,5 | 1,4 – 2,0 | $\pm 15\%$ |
| `Pedestrian` | 0,3 – 0,9 | 0,3 – 0,9 | 0,9 – 1,95 | $\pm 15\%$ |

## 2. Quy tắc đo được (v1)
1. **`[R-004-01]` Hướng đầu xe & Quét `E5` (`E1`, `E5` · `DX-04`):** Xác định đầu/đuôi bằng đèn hậu/chiều làn trên camera (`cam01`/`cam03`/`cam07`); độ lệch `yaw` $\le 30^\circ$ (lệch $> 90^\circ$ = `E1` `nang`, $30^\circ\text{–}90^\circ$ = `E1` `chinh`). Đồng thời quét đủ phương tiện lớn (`Bus`/`Truck`) ở nhà chờ/làn bên trong $50\text{ m}$ để không sót `E5` ($\le 30\text{ m}$ = `nang`).
2. **`[R-004-02]` Đáy chạm mặt đường (`E2`):** Giữ nguyên v0 (`DX-03` đang `cho_duyet`). Căn ở view Side/Front bằng cách hạ/nâng **cả hộp** sao cho $|z_{\text{đáy}} - z_{\text{nền}}| \le 0{,}30\text{ m}$.
3. **`[R-004-03]` Kích thước & Tâm (`E3`, `E7`):** Ba chiều $(l, w, h)$ nằm trong Bảng 4.3 $\pm 15\%$; tâm hộp trùng tâm cụm điểm ở view Top, lệch $\le 0{,}30\text{ m}$.
4. **`[R-004-04]` Hộp ma, Thực vật & Cổng QC (`E6` · `DX-01`):** Chạy `ket-qua/checks.py` làm cổng QC trước khi chuyền lượt. Xóa hộp $< 5$ điểm, hộp trùng `BEV-IoU > 0,30`, hoặc hộp cây/bụi/dải phân cách có $< 5$ điểm hoặc $< 15\%$ điểm cao hơn nền $0{,}25\text{ m}$ (`rule_ghost_ground`) sau khi xác nhận trên camera.
5. **`[R-004-05]` Ranh giới `Car`/`Truck` & Che khuất (`E4`, `E8` · `DX-02`):** SUV, MPV, bán tải dân dụng thuộc `Car`; xe tải/van ($l > 5{,}3\text{ m}$ hoặc $h > 2{,}1\text{ m}$) $\rightarrow$ `Truck`; xe buýt ($l \in [10{,}0;\ 18{,}5]\text{ m}$) $\rightarrow$ `Bus`. Bắt buộc kiểm tra các góc camera tiền cảnh để bật `occluded=1` cho mọi vật bị che $\ge 15\text{–}20\%$ (`E8` `nhe`).
6. **`[R-004-06]` Ranh giới `Pedestrian`/`Cyclist` & Ca mơ hồ (`E4`):** Người ngồi/lái xe hai bánh $\rightarrow$ `Cyclist` (1 hộp); người đi bộ hoặc dắt xe trên mặt đường $\rightarrow$ `Pedestrian`. Ca thiếu bằng chứng chuyển phân xử, không sửa bằng miệng.
