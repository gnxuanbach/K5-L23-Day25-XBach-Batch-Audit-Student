# Báo cáo cá nhân · Day 25 · P3 · Ngọ Đức Trinh

**MSSV:** 2202603088 (cũng là 2A202603088) · **Mã nhóm:** XBach · **Vai:** P3
**Phần việc:** `audit_log.csv`, `fix_log.csv`, giữ ngân sách `opened=Y`, `model_defect_report.md`, các phiếu `TK-01..04`.

**Dùng AI (Coach cho phép):** tôi nhờ Claude chạy script đo số liệu, vẽ ảnh Side view và Top view từ dữ liệu LiDAR, và soạn nháp các tệp trên. Tôi tự xem trên CVAT 14 box lo3 (3 box đầu, 3 box script nghi ngờ, 8 box mẫu ngẫu nhiên) và nói cho Claude biết là xe hay bụi. Các dòng nhật ký xem qua ảnh vẽ từ LiDAR ghi rõ trong cột `note` "không phải CVAT".

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Tôi không phụ trách bước này nên không có số liệu của riêng tôi | | Dùng kết quả T1 của nhóm |
| Lô của tôi ở vòng 1 (lo4) | L-SIZE: Car bị co nhỏ cả lô | Car trung vị 3,54×1,49×1,27 m, 0% nằm trong Bảng 4.3; các lô khác 51–69% | Quyết định cuối do P1 chốt |
| Lô của tôi ở vòng 2 (lo3) | Hold: có nhiều box ma (L-OTHER, E6) | 7/14 box tôi mở là ma; mẫu ngẫu nhiên 4/8 | Cần danh sách đầy đủ box ma nếu muốn sửa |
| Lô của tôi ở vòng 3 (lo1, lo2) | lo1 nghi L-XY; lo2 chưa thấy lỗi cả lô | lo1: cụm điểm xe lệch 0,3–0,5 m theo ngang hộp ở 3 xe thật; lo2: 2/3 xe khớp hộp | lo1 mẫu nhỏ, cần thêm box |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo L-Z ở lo3 và lo4 | Mẫu nhỏ, đáy lệch trung vị gần 0 (lo3 +0,05 m, lo4 +0,09 m) | Chưa kiểm bằng mắt |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo3 `s03f14` p14, `s03f45` p9 và p27 | Lúc đầu ảnh nhỏ nên tôi ghi OK; xem lại trên màn hình lớn thì là bụi | Đổi thành E6 |

Một điều tôi đổi: ban đầu tôi nghiêng về Release lo3 vì số đo đáy và kích thước đều bình thường. Sau khi mở box, tôi đổi sang Hold vì script không bắt được box ma.

## Exit ticket

1. Lỗi cả lô là một mã `L-*` lặp lại đồng đều trên cả một class và lệch rõ so với các lô khác, còn lỗi một box chỉ là trường hợp lẻ. Ví dụ `L-SIZE` ở lo4: Car trung vị 3,54×1,49×1,27 m (n=135), 0% nằm trong Bảng 4.3, tỉ lệ so với tham chiếu 0,80/0,83/0,82 ở cả ba chiều, trong khi các lô khác 0,90–0,99. Người khác kiểm lại bằng cách chạy `src/batch_checks.py` và so bảng class × lô.
2. Sau khi scale Car ×1,15 giữ đáy ở lo4, số Car nằm trong Bảng 4.3 tăng từ 87/135 lên 134/135 và kích thước trung vị lên 4,07×1,71×1,47 m. Tôi giữ phép sửa vì vẽ lại Top view 3 xe thật khác (`s03f52` p15, `s05f09` p5 và p9) thì hộp khớp cụm điểm xe, trước sửa thì hộp nhỏ hơn xe 5–20%. Tương tự ở lo6, `dz` −0,52 đưa lỗi E2 từ 76% xuống 44% và hộp khớp nóc xe, nhưng bản sửa cuối của lo6 là bản P1 sửa tay trong CVAT.
3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC (dưới 8 box/lô), nhóm chọn Hold cho lô đó vì không đủ mẫu để chứng minh Release. Quyết định ghi trong `decision.md` cùng `root_cause`, và nếu đổi sau phản biện thì ghi trong `verdict_revised.json`.
