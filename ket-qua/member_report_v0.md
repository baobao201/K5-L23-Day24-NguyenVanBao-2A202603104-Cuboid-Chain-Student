# Báo cáo điểm yếu vòng 1 · Nhóm 004

Nhóm có đủ 12 snapshot vòng 1. Nhật ký có 92 dòng, gồm 90 lỗi đã sửa và 2 đề xuất mà BAO đã phân xử giữ nguyên. Ở L1, Codex kiểm lần hai trên bản K1 đã lưu và sửa thêm 3 lỗi E8. K1 và K2 của lô này do cùng một bên thực hiện cho KHANH. Điều kiện hai người kiểm độc lập trong TEAM.md vẫn còn mở.

## Lỗi theo tác giả

Chỉ đếm lỗi có nguồn `T`. Lỗi có sẵn trong pre-label mang nguồn `PL`, kể cả khi tác giả và K1 đều bỏ sót.

| Tác giả | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BAO (L1, gồm lượt tự kiểm bổ sung) | 0 | 0 | 2 | 1 | 6 | 2 | 0 | 18 | 29 |
| KIEN (L2) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| KHANH (L3) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| DIEP (L4) | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 3 |

Ở L3, hộp trên hàng rào `s05f34 #5302` là lỗi E6 đã xác nhận. BAO và KHANH đã đối chiếu người đứng cạnh cọc `s03f21 #5320` và xe tải phủ bạt `s05f34 #5339`. Hai đề xuất E6 và E4 này vẫn có trong nhật ký để tra cứu. Khi tạo [báo cáo JSON](audit_report_r1.json) bằng `scripts/audit_report.py` với `schedule.csv`, đầu vào gồm 90 dòng sau khi loại đúng hai đề xuất đó.

## Lỗi còn lại sau lượt K1

Các dòng K2 có nguồn `T` hoặc `PL` là lỗi đã có trước K1. Cột cuối đếm riêng lỗi K1 gây thêm. Tên trong bảng là vai K1 theo lịch. Codex thực hiện L1 K1 và L4 K2 cho KHANH ở lượt phân công KIEN. Ba lỗi L1 do Codex phát hiện khi tự kiểm lại bản đã lưu. Ở L2 K2, DIEP kiểm và bàn giao hai sửa đổi để Codex lưu trên máy KHANH.

| K1 theo lịch | Lô | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BAO | L4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 8 | 0 |
| KIEN (Codex làm thay) | L1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 0 |
| KHANH | L2 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 |
| DIEP | L3 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 3 | 0 |

## Mục tiêu trước vòng 2

Đo cùng sáu frame trên snapshot tác giả của hai vòng. Với chỉ số đáy, mẫu số chỉ gồm hộp có ước lượng mặt đường `ground_z`. Các ngưỡng cá nhân 0,10 m và 0,20 m dùng để đo cải thiện. Quy tắc R-004-02 trong guideline v1 dùng 0,30 m.

| Thành viên | Mốc vòng 1 | Mục tiêu vòng 2 | Cách thực hiện |
| --- | --- | --- | --- |
| BAO | L1 có 7 cờ QC/70 hộp trong 50 m (1,00/10). Có 7/69 hộp đo được lệch đáy > 0,20 m (1,01/10). | 0/10 cho cả hai chỉ số, BAO đã chốt. | Căn đáy ở Side, rà kích thước theo Bảng 4.3, đối chiếu camera rồi chạy QC trước khi lưu. |
| KIEN | 18 hộp ma nguồn PL trong 81 hộp tác giả L2 (2,22/10). K1 phát hiện 17, K2 phát hiện 1. | Mục tiêu làm thay do Codex chọn theo yêu cầu của KHANH là 0 hộp ma/10 hộp. Chưa có xác nhận cá nhân của KIEN. | Rà cây, bụi và dải phân cách qua camera. Đếm E6 nguồn PL còn trên bản tác giả sau khi hai lượt kiểm kết thúc, chia cho số hộp của chính bản tác giả. |
| KHANH | L3 có 9/92 hộp đo được lệch đáy > 0,20 m (0,98/10). | 0/10 hộp đo được vượt 0,20 m. | Đối chiếu Side/Front tại các vị trí còn hộp sau K2 và rà riêng 8 hộp thiếu ước lượng nền ở bản tác giả. |
| DIEP | L4 có 13/62 hộp đo được lệch đáy > 0,10 m (2,10/10). | 0/10 hộp đo được vượt 0,10 m. | Căn đáy ở Side, chạy QC và rà riêng 8 hộp thiếu ước lượng nền ở bản tác giả. |

## Lỗi lặp lại và đề xuất đổi quy tắc

| Căn cứ | Đề xuất | Trạng thái |
| --- | --- | --- |
| L2 K1 có 17/30 dòng E6 | DX-01, đối chiếu camera và kiểm hộp ma trên nền | Đã duyệt |
| L2 K1 có 11/30 dòng E8 | DX-02, rà che khuất qua các camera tiền cảnh | Đã duyệt |
| L3 tác giả có 9/92 hộp đo được lệch đáy trên 0,20 m | DX-03, siết dung sai đáy | Chờ duyệt |
| L2 K1 có 1 E1 và 1 E5 ở s03f28 | DX-04, kiểm hướng xe và quét phương tiện lớn cạnh nhà chờ | Đã duyệt |

Xem [nhật ký vòng 1](audit_log_r1.csv), [bàn giao CVAT](session.md) và [đơn đổi quy tắc](cr_form.csv).

Báo cáo này là phản hồi nghề nghiệp, không dùng để xếp hạng.
