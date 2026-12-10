# Báo cáo điểm yếu vòng 1 · Nhóm 004

**Trạng thái trước vòng 2.** Nhật ký hiện có 55 dòng từ 5/8 lượt kiểm. L1 chờ K1 và K2, L4 chờ K2. L2 K2 đã có nhật ký của DIEP, đang chờ KIEN lưu sửa. L3 đã có đủ ba snapshot và L4 đã có bản K1. Hai đề xuất ở L3 được giữ lại trong nhật ký để BAO đối chiếu với kết quả kiểm ảnh của KHANH.

## Lỗi theo tác giả

Bảng ghi số quan sát đến thời điểm xuất L3 K2, lấy từ `scripts/audit_report.py` với `schedule.csv`. Script tính các dòng nguồn `T` và vẫn đếm các đề xuất đang chờ phân xử. Dấu “—” biểu thị chưa nhận lượt kiểm của lô đó.

| Tác giả | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng theo nhật ký |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BAO (L1) | — | — | — | — | — | — | — | — | — |
| KIEN (L2) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| KHANH (L3) | 0 | 0 | 0 | 1* | 0 | 2* | 0 | 0 | 3* |
| DIEP (L4, mới có K1) | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 3 |

\* Trong 3 dòng của KHANH, một lỗi đã xác nhận là hộp hàng rào `s05f34 #5302` (E6). Hai dòng còn lại là `s03f21 #5320` (E6) và `s05f34 #5339` (E4). Đối chiếu cam06 cho thấy người đứng cạnh cọc đỏ. Cam05/cam09 cho thấy xe tải có cabin và thùng hàng. KHANH đã giữ hai hộp khi xuất L3 K2. Cần chốt hai dòng này với BAO trước khi dùng số tổng để tính điểm.

## Lỗi còn lại sau lượt K1

Bảng dùng tên K1 theo lịch của lô. Cột “Gây thêm” đếm riêng các dòng K2 có nguồn `K1`. Với lô chưa có lượt K2, số bỏ lọt và số gây thêm đều chưa đo được.

| K1 | Lô | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt theo nhật ký | Gây thêm |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BAO | L4 | — | — | — | — | — | — | — | — | — | — |
| KIEN | L1 | — | — | — | — | — | — | — | — | — | — |
| KHANH | L2 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 |
| DIEP | L3 | 1 | 0 | 0 | 1* | 0 | 2* | 1 | 0 | 5* | 0 |

\* Ba lỗi đã sửa trên task 47 là E1 (#5238), E6 (#5213) và E7 (#5212). Hai đề xuất còn lại là hai dòng đang phân xử ở bảng trên.

## Mục tiêu trước vòng 2

Đo trên sáu frame của chính tác giả, dùng snapshot `r1_L*_T.csv` cho V1 và `r2_L*_T.csv` cho V2. Với chỉ số đáy, mẫu số là số hộp có ước lượng nền `ground_z`. Mỗi người giữ cùng ngưỡng và cách đo ở hai vòng.

| Thành viên | V1 | Mục tiêu V2 | Hành động |
| --- | --- | --- | --- |
| KHANH | 9/92 hộp đo được lệch đáy trên 0,20 m ở L3, tương đương 0,98/10 | 0/10 hộp đo được lệch trên 0,20 m | Đối chiếu Side/Front tại các vị trí còn hộp sau K2, rà riêng 8 hộp thiếu ước lượng nền ở bản tác giả. |
| DIEP | 13/62 hộp đo được lệch đáy trên 0,10 m ở L4, tương đương 2,10/10 | 0/10 hộp đo được lệch trên 0,10 m | Căn đáy ở Side, chạy QC, rà riêng 8 hộp thiếu ước lượng nền ở bản tác giả. |
| BAO | Chờ xác nhận chỉ số và mẫu số | Chờ BAO | Chờ bàn giao cá nhân |
| KIEN | Chờ xác nhận chỉ số và mẫu số | Chờ KIEN | Chờ bàn giao cá nhân |

## Lỗi lặp lại và đề xuất đổi quy tắc

| Dòng audit làm căn cứ | Đề xuất | Trạng thái |
| --- | --- | --- |
| L2 K1 có 17/30 dòng E6 | DX-01, đối chiếu camera và luật hộp ma trên nền | Đã duyệt |
| L2 K1 có 11/30 dòng E8 | DX-02, rà che khuất qua các camera tiền cảnh | Đã duyệt |
| L3 tác giả có 9/92 hộp đo được lệch đáy trên 0,20 m | DX-03, siết dung sai đáy | Chờ duyệt. Guideline v1 vẫn dùng 0,30 m. |
| L2 K1 có 1 E1 và 1 E5 ở s03f28 | DX-04, kiểm hướng xe và quét phương tiện lớn cạnh nhà chờ | Đã duyệt |

Nguồn đối chiếu của nhóm nằm trong [nhật ký vòng 1](audit_log_r1.csv), [bàn giao CVAT](session.md) và [đơn đổi quy tắc](cr_form.csv).

Báo cáo này là phản hồi nghề nghiệp, không dùng để xếp hạng.
