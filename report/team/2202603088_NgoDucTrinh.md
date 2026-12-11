# Báo cáo cá nhân · Day 25 · P3 · Ngọ Đức Trinh

MSSV: 2202603088 (cũng là 2A202603088)

**Mã nhóm:** XBach · **Vai:** P3 · **Phần việc:** `audit_log.csv`, `fix_log.csv`, ngân sách mở box, `model_defect_report.md`, các phiếu `TK-01..04`.

**Dùng AI (Coach cho phép):** tôi nhờ Claude đo số liệu bằng script, vẽ ảnh Side/Top view từ LiDAR, và soạn nháp các tệp trên. Tôi là người xem bằng mắt trên CVAT 8 box lo3 ngẫu nhiên và 3 box lo3 đầu tiên, cho Claude biết xe hay bụi. Ảnh vẽ từ LiDAR do Claude đọc; các dòng đó ghi rõ trong `note` của `audit_log.csv`.

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Chưa làm | | Cần làm với nhóm |
| Lô của tôi ở vòng 1 (lo4) | L-SIZE: Car co nhỏ cả lô | Car trung vị 3,54×1,49×1,27 m, 0% trong Bảng 4.3; các lô khác 51–69% | Quyết định cuối do P1 |
| Lô của tôi ở vòng 2 (lo3) | Hold: box ma cả lô (L-OTHER, E6) | 7/14 box mở là ma; mẫu ngẫu nhiên 4/8 | Cần danh sách đầy đủ box ma nếu muốn sửa |
| Lô của tôi ở vòng 3 (lo1, lo2) | lo1: L-XY ứng viên; lo2: không thấy lỗi cả lô | lo1 cụm điểm lệch ~0,3–0,5 m theo ngang hộp ở 3 xe thật; lo2 2/3 xe khớp hộp | lo1 mẫu nhỏ, cần thêm box |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo L-Z ở lo3 và lo4 | Mẫu nhỏ, đáy lệch trung vị gần 0 (lo3 +0,05, lo4 +0,09) | Chưa kiểm bằng mắt |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo3 s03f14 p14, s03f45 p9, p27 | Lúc đầu ảnh nhỏ nên tôi ghi OK; xem lại trên màn hình lớn thì là bụi | Đổi thành E6 |

Một điều tôi đổi: ban đầu nghiêng về Release lo3 vì số đo đáy và kích thước bình thường; sau khi mở box thì đổi sang Hold vì script không bắt được box ma.

## Exit ticket

1. Lỗi cả lô khác lỗi một box ở chỗ lỗi xuất hiện đồng đều ở nhiều box của cùng một lô, nên đo bằng thống kê cả lô. Ví dụ `L-Z` ở lo6: đáy Car cao hơn mặt đường trung vị +0,52 m (n=117), E2 ở 135/178 box (76%) so với 14% ở lo2. Người khác kiểm lại bằng cách vẽ Side view của 5 xe thật trong lo6: cả 5 đều bị nâng ~0,5 m.
2. Sau `--dz -0,52` ở lo6: E2 giảm 76% → 44% và đáy Car +0,52 → 0,00 m. Tôi giữ phép sửa vì vẽ lại Side view 5 xe thật (box khác với số đo) thì hộp khớp nóc xe và mặt đường (gap −0,17 đến +0,11 m). Phần E2 còn lại là box lệch riêng lẻ hoặc box ma.
3. Nếu chỉ còn 7 box đủ điều kiện QC (ít hơn 8 box/lô), nhóm chọn Hold cho lô đó và ghi trong `decision.md` kèm `root_cause` (và `verdict_revised.json` nếu đổi sau), vì không đủ mẫu để chứng minh Release.
