# Báo cáo lỗi model · Nhóm XBach

## 1. Tóm tắt
Ba lô có dấu hiệu lỗi cả lô, mỗi lô một kiểu: **lo6 L-Z** (đáy hộp cao hơn mặt đường trung vị +0,52 m Car, +0,55 m Cyclist, +0,87 m Pedestrian; 76% box lệch >0,3 m), **lo4 L-SIZE** (Car co còn 0,80–0,83 lần tham chiếu ở cả ba chiều; 0% Car trong Bảng 4.3) và **lo1 L-XY** (cụm điểm lệch có hệ thống (−0,28; +0,26) m so với tâm hộp, khoảng 0,38 m, trong khi 5 lô còn lại lệch gần 0). lo2, lo3, lo5 chưa thấy lỗi cả lô; lỗi còn lại là lỗi lẻ. Phép sửa dự kiến: lo6 `--dz -0.5`, lo4 `--class Car --scale-l/w/h 1.15`, lo1 `--dx/--dy` ngược dấu lệch; chỉ số trước/sau ghi ở fix_log.csv.

## 2. Lỗi theo class × khoảng cách × lô
E2 = số box lệch đáy >0,3 m / số box đo được; E3 = số box ngoài Bảng 4.3 ±15% / tổng. Đo bằng điểm LiDAR quanh box (chưa mở box). Nền nhiễu của phép đo mặt đường: lô không có L-Z vẫn có E2 khoảng 15–45% do dốc đường và xa.

| Lô | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | E2 9/29; E3 0/29 | E2 18/52; E3 1/55 | E2 23/50; E3 0/57 | local/boxes_measured.json (script, chưa mở box) |
| lo1 | Cyclist | E2 7/9; E3 0/9 | E2 21/35; E3 0/35 | E2 7/23; E3 0/25 | local/boxes_measured.json (script, chưa mở box) |
| lo1 | Pedestrian | – | E2 2/3; E3 1/3 | E2 3/5; E3 0/5 | local/boxes_measured.json (script, chưa mở box) |
| lo2 | Car | E2 1/17; E3 0/17 | E2 3/17; E3 0/17 | E2 3/21; E3 1/27 | local/boxes_measured.json (script, chưa mở box) |
| lo2 | Cyclist | E2 0/3; E3 0/3 | E2 4/16; E3 4/16 | E2 1/9; E3 4/11 | local/boxes_measured.json (script, chưa mở box) |
| lo2 | Pedestrian | E2 1/3; E3 0/3 | E2 0/5; E3 0/5 | E2 1/5; E3 0/5 | local/boxes_measured.json (script, chưa mở box) |
| lo3 | Car | E2 3/31; E3 1/31 | E2 5/42; E3 0/43 | E2 22/57; E3 0/64 | local/boxes_measured.json (script, chưa mở box) |
| lo3 | Cyclist | E2 4/9; E3 0/9 | E2 5/15; E3 0/15 | E2 6/13; E3 0/14 | local/boxes_measured.json (script, chưa mở box) |
| lo3 | Pedestrian | – | E2 1/3; E3 0/3 | E2 1/4; E3 1/4 | local/boxes_measured.json (script, chưa mở box) |
| lo4 | Car | E2 10/28; E3 15/28 | E2 14/51; E3 18/51 | E2 12/49; E3 15/56 | local/boxes_measured.json (script, chưa mở box) |
| lo4 | Cyclist | E2 3/4; E3 0/4 | E2 10/16; E3 0/16 | E2 1/10; E3 0/10 | local/boxes_measured.json (script, chưa mở box) |
| lo4 | Pedestrian | – | – | E2 2/3; E3 1/3 | local/boxes_measured.json (script, chưa mở box) |
| lo5 | Car | E2 8/29; E3 0/29 | E2 13/35; E3 0/36 | E2 15/50; E3 0/58 | local/boxes_measured.json (script, chưa mở box) |
| lo5 | Cyclist | E2 3/4; E3 0/4 | E2 9/24; E3 0/24 | E2 6/21; E3 0/21 | local/boxes_measured.json (script, chưa mở box) |
| lo5 | Pedestrian | – | E2 3/6; E3 1/6 | – | local/boxes_measured.json (script, chưa mở box) |
| lo6 | Car | E2 29/31; E3 0/32 | E2 32/48; E3 0/51 | E2 30/38; E3 0/45 | local/boxes_measured.json (script, chưa mở box) |
| lo6 | Cyclist | E2 9/9; E3 0/9 | E2 25/31; E3 0/31 | E2 6/16; E3 0/19 | local/boxes_measured.json (script, chưa mở box) |
| lo6 | Pedestrian | – | E2 2/3; E3 0/3 | – | local/boxes_measured.json (script, chưa mở box) |

## 3. Nguyên nhân gốc (giả thuyết, chưa kiểm chứng; cần bằng chứng từ audit_log.csv)
| Lô | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo6 | Model/cảm biến: bù độ cao z sai đồng đều (~+0,5 m, cùng mức ở cả ba class, nên không phải lỗi riêng một class) | trung vị lệch đáy +0,52/+0,55/+0,87 m; 135/178 box E2 |
| lo4 | Model: hệ số co đầu ra kích thước ~0,86 lần ở Car (đồng đều l, w, h); đáy hộp vẫn đúng (+0,09 m) | 3,54×1,49×1,27 m so với 4,0×1,73×1,5 m ở lô khác; 0% trong Bảng 4.3 |
| lo1 | Cảm biến/hiệu chỉnh: lệch tịnh tiến XY đồng đều khoảng 0,38 m | dx −0,28 m, dy +0,26 m, các lô khác ≈0 |

## 4. So với Day 24
- Day 24 (người gán, DAY24): lệch đáy E2 là điểm yếu nổi nhất ở L4 vòng 2 (7 cờ R_DAY, 5 hộp lệch 0,36–0,67 m, ví dụ Truck #26614 lệch +0,67 m) và Car lớn nghi Truck/Bus (E4: #2485 Car 5,2×2,6×2,3 m, #3651 Car 6,5 m).
- Day 25 (model): L-Z ở lo6 chính là E2 lặp trên cả lô (76% box thay vì vài box lẻ); L-SIZE ở lo4 là E3 lặp trên mọi Car. Khác biệt: lỗi người Day 24 rải rác từng hộp, sửa được khi mở hộp; lỗi model Day 25 lặp cùng một tham số nên sửa bằng một phép biến đổi cho cả lô.
- Giống nhau: cùng kiểu E2 (đáy) và E3 (kích thước), nên script R_DAY và R_SIZE của Day 24 tái sử dụng được để đo lô.

## 5. Chưa xem
- Ngược đầu 180° (E1) chưa đo bằng script và chưa kiểm bằng mắt; 3 box lo3 đã mở (s03f14 p14, s03f45 p9, p27) đều là box ma (E6), xem mục lo3.
- Chưa mở box ở lo1, lo4, lo6 để xác minh bằng view bên/Top; các con số trên là chẩn đoán từ script.
- Truck/Bus (chỉ lo2 có Truck và Bus, 8 và 2 box), Pedestrian (mỗi lô 5–13 box) quá ít mẫu để kết luận.
- Khoảng cách 30–50 m: nền nhiễu của phép đo mặt đường cao hơn, E2 ở đây có thể do đo, không do model.

## 7. lo3: box ma (cập nhật sau khi mở box)

Mở 14 box lo3 bằng mắt (P3 xem, mở qua Claude): 7 box ma (E6), 7 box đúng. Mẫu ngẫu nhiên 8 box: 4 ma. Gồm box đặt lên xe thu của ego và box trên điểm nhiễu ở 35–40 m. Script không bắt được vì đáy và kích thước bình thường. Chi tiết ở TK-04. Giới hạn: n=8 nên khoảng tin cậy rộng; chưa lấy mẫu như vậy ở các lô khác, nên chưa biết lo3 có tệ hơn lô khác không.

## 8. lo6: xác nhận bằng ảnh LiDAR

Vẽ Side view từ LiDAR cho 7 box lo6 (ngẫu nhiên Car trong 20 m + 1 box script cảnh báo): 5 xe thật đều bị nâng ~+0,5 m (đỉnh hộp cao hơn nóc xe, đáy cao hơn mặt đường), 2 box là ma (E6). Sau --dz -0,52 hộp khớp xe. Ảnh vẽ bằng script, không phải mở trong CVAT; vẫn tính vào ngân sách 40 lượt để an toàn. n=5 xe, chưa kiểm tra Cyclist/Pedestrian bằng mắt.

## 6. Ghi chú dùng AI (theo RULES.md: Coach cho phép dùng AI)
- Chỉ đưa cho AI số liệu nhãn (tọa độ, kích thước, mã lỗi) và văn bản; không đưa ảnh camera, LiDAR thô hay ảnh BEV ra ngoài máy.
- AI viết các script đo (lệch đáy so với mặt đường, tỷ lệ kích thước so với tham chiếu, lệch tâm XY, trục hộp so với trục cụm điểm) và soạn nháp báo cáo, phiếu lỗi, fix_log.
- Cách nhóm kiểm lại: chẩn đoán từ script chỉ được coi là giả thuyết; mỗi kết luận phải có box được người mở trong CVAT (ghi ở audit_log.csv), đối chiếu view Top/Side với số đo của script, và đo lại sau sửa bằng batch_checks.py.
