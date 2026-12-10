# Quyết định Nghiệm thu QC 5 · Nhóm 004

- **Kết quả quyết định:** **`Release`**
- **Lô đã khóa:** `DAY24-NHOM04-V1` (4 phần việc `L1..L4`, `24` frame, **`304`** cuboid, tất cả đều nằm trong phạm vi `≤ 50 m`).
- **Phiên bản guideline:** `ket-qua/guideline_v1.md` (áp dụng `DX-01`, `DX-02`, `DX-04`; `DX-03` ở trạng thái `cho_duyet` không áp dụng theo mục 8.4).
- **Seed lấy mẫu cuboid:** `random.Random(404)` trên bộ snapshot v1 `r2_L{1..4}_K2.csv` dựng kế tiếp từ mốc Vòng 1 `d119df6`.
- **Người ký & đối chiếu:** `BAO` (`@baobao201`, trưởng nhóm), hoàn tất nghiệm thu QC 5 thay mặt nhóm khi các thành viên khác offline.

## 1. Dấu vân tay SHA256 bộ snapshot v1 đã khóa (`r2_L{1..4}_K2.csv`)

| Phần việc | Tệp chốt v1 | Cuboid (`≤ 50 m`) | SHA256 |
|---|---|---:|---|
| `L1` | `ket-qua/snapshots/r2_L1_K2.csv` | `74` | `46a6bf16df9da059f7b4f3b5ff9851ef90830469e59d3e49817ea66897e49b58` |
| `L2` | `ket-qua/snapshots/r2_L2_K2.csv` | `64` | `47b3d4491c9b440d37690d51da85d0076e8f4de78448ab6183d230cf17a52d81` |
| `L3` | `ket-qua/snapshots/r2_L3_K2.csv` | `98` | `e1abf985f73e9e9aa7de6e60dd784989d579640d41c43a079b889e068fa43b43` |
| `L4` | `ket-qua/snapshots/r2_L4_K2.csv` | `68` | `94d4ed32bd08f08033c6c1c56320655ab0547cc07bba4edb8da8a2df20b9a23a` |

## 2. Kết quả kiểm tra theo phiếu `docs/qc5.html`

| Trường đầu vào (`decide(d)`) | Giá trị đo | Ngưỡng yêu cầu | Trạng thái |
|---|---:|---:|---|
| `scope` | `yes` | `yes` | Đạt |
| `boxes` (cuboid duy nhất `≤ 50 m`) | `64` | `≥ 60` | Đạt (`ket-qua/qc5.csv`) |
| `minPart` (mẫu ít nhất ở 1 phần việc) | `16` (`16/lô × 4`) | `≥ 10` | Đạt |
| `traps` (cuboid thuộc frame đông/khó) | `33` | `≥ 6` | Đạt |
| `coverage` (`Truck`/`Bus` + dải `30–50 m`) | `yes` (`6` `Truck`/`Bus`, `27` hộp `30–50 m`) | `yes` | Đạt |
| `severeBoxes` / `majorBoxes` / `minorBoxes` | `0` / `0` / `0` | `0` nặng; chính `≤ 5%` | Đạt (`0/64 = 0,0%`) |
| `pendingBoxes` (`ambiguous_pending=yes`) | `0` | `0` | Đạt |
| `planned` / `scanned` (quét frame chéo) | `4` / `4` (`≥ 1` frame/lô) | `≥ 4`, đủ `4/4` phần việc | Đạt (`ket-qua/qc5-frames.csv`) |
| `e5Frames` / `severeE5` / `majorE5` / `pendingE5` | `0` / `0` / `0` / `0` | `0` nặng, `0` chờ phân xử | Đạt |
| `logs` | `yes` | `yes` | Đạt |

## 3. Khoảng tin cậy Wilson 95% & diễn giải thống kê

- Tỷ lệ lỗi chính quan sát trong mẫu cuboid: `majorBoxes / boxes = 0 / 64 = 0,0%`.
- Khoảng tin cậy **Wilson 95%**: **`0,0–5,7%`** (`z = 1,96`, $\hat{p} = 0$, giới hạn trên $\frac{z^2}{n + z^2} = \frac{3,8416}{67,8416} \approx 5,66\% \approx 5,7\%$).
- Kết quả quét frame bỏ lọt (`E5`): **`0 / 4`** frame đã quét có `E5` xác minh (`s03f35`, `s01f34`, `s01f30`, `s02f49` đối chiếu đủ 6 camera + BEV `50 m`).
- Các cờ `checks.py` còn lại trên 4 tệp chốt (`s01f52 #5350`, `s02f19 #5357`, `s04f04 #5238`, `s03f13 #5530`): đều là cờ nhầm do PCA góc che khuất (`≤ 28` điểm) hoặc tán cây/tường rào kéo `ground_z` ảo; toàn bộ hình hộp khớp camera và mặt đường thật.

## 4. Kết luận chuyển bước

Áp dụng hàm `decide(d)` của `docs/qc5.html`: **Đủ mẫu và độ phủ, không có lỗi nặng hoặc ca chờ, tỷ lệ lỗi chính trong mẫu `≤ 5%`** → **`Release`** bộ snapshot v1 `r2_L{1..4}_K2.csv`.
