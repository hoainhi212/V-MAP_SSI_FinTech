# Số liệu cho báo cáo (nguồn: live)

## 7.2 Hoạt động thực tế

- Số phiên có chỉ báo: **4** (2026-11-25, 2026-11-26, 2026-11-27, 2026-11-30). Ghi rõ phiên nào chỉ thu một phần (xem khoảng trống bên dưới).
- Bản ghi chuẩn hóa: sổ lệnh 841.205, giao dịch 459.031, chỉ số 11.927; tin thô lưu: 1.441.038.
- Tin đến muộn (is_late): sổ lệnh 0, giao dịch 0, chỉ số 0.
- Trạng thái sổ lệnh: incomplete 1.151, ok 840.054.
- Độ trễ nhận (giây, phân giải 1 giây): trung vị 0,57, P95 1,08, lớn nhất 616,83; 0,0% giá trị âm (đồng hồ máy và sàn lệch dưới 1 giây).
- Mất kết nối: 27 lần; thời gian phục hồi trung vị 12,60 giây, lớn nhất 61,20 giây (đã tính các lần ngắt chủ động để thử).
- Tỷ lệ thông điệp hợp lệ, trùng, không hợp lệ: chép từ dòng 'Chất lượng dữ liệu' in ra khi dừng collect.py (số đếm không lưu trong DB).

Số bản ghi sổ lệnh theo ngày:

| Ngày | Số bản ghi |
| --- | --- |
| 2026-11-25 | 132269 |
| 2026-11-26 | 275575 |
| 2026-11-27 | 213407 |
| 2026-11-30 | 219954 |

Khoảng trống dữ liệu trong phiên (quá 3 phút không có tin chỉ số), cần nêu ở mục 8:

| Phiên | Từ | Đến | Khoảng trống (phút) |
| --- | --- | --- | --- |
| 2026-11-25 | 10:14 | 10:20 | 6 |
| 2026-11-25 | 10:50 | 10:55 | 5 |

## RQ1: lợi suất VN30 và MBI

- Số phút phân tích: 837; hệ số tương quan hạng Spearman giữa lợi suất và MBI: **0,982**.
- Tỷ lệ phút đồng thuận về dấu (ε = 0,1%, ngưỡng MBI 0,2): **100,0%**; số phút phân kỳ: 0.
- Phân bố trạng thái (số phút): Giảm đồng thuận: 315, Tăng đồng thuận: 310, Trung tính / giằng co: 212.

Độ nhạy theo ngưỡng (tỷ lệ phút phân kỳ trên số phút có tín hiệu rõ / tỷ lệ đồng thuận về dấu):

| ε | Ngưỡng MBI | Phút phân kỳ | Đồng thuận về dấu |
| --- | --- | --- | --- |
| 0,05% | 0,1 | 0,8% | 99,0% |
| 0,05% | 0,2 | 0,0% | 100,0% |
| 0,05% | 0,3 | 0,0% | 100,0% |
| 0,10% | 0,1 | 0,2% | 99,7% |
| 0,10% | 0,2 | 0,0% | 100,0% |
| 0,10% | 0,3 | 0,0% | 100,0% |
| 0,20% | 0,1 | 0,0% | 100,0% |
| 0,20% | 0,2 | 0,0% | 100,0% |
| 0,20% | 0,3 | 0,0% | 100,0% |

## RQ2: tương quan hạng giữa OBI, WOBI, spread và độ sâu (toàn bộ mã, theo phút)

|  | obi | wobi | spread_bps | depth_total |
| --- | --- | --- | --- | --- |
| obi | 1,000 | 0,959 | 0,062 | 0,211 |
| wobi | 0,959 | 1,000 | 0,070 | 0,201 |
| spread_bps | 0,062 | 0,070 | 1,000 | 0,326 |
| depth_total | 0,211 | 0,201 | 0,326 | 1,000 |

- Tương quan spread và độ sâu theo từng mã: trung vị -0,029, từ -0,553 đến 0,459.

Tương quan hạng TRONG TỪNG MÃ (mỗi chỉ báo được xếp hạng phần trăm trong riêng mã đó, rồi gộp), tách hiệu ứng khác biệt giữa các mã:

|  | obi | wobi | spread_bps | depth_total |
| --- | --- | --- | --- | --- |
| obi | 1,000 | 0,951 | 0,091 | 0,130 |
| wobi | 0,951 | 1,000 | 0,091 | 0,128 |
| spread_bps | 0,091 | 0,091 | 1,000 | -0,019 |
| depth_total | 0,130 | 0,128 | -0,019 | 1,000 |

## RQ3: cảnh báo

- Phiên được đánh giá: 2026-11-27, 2026-11-30; số cảnh báo: **214** (WATCH: 195, WARNING: 18, CRITICAL: 1).
- Số mã có ít nhất một cảnh báo: 29 / 30.

Ví dụ cảnh báo (chọn 2 đến 3 để đưa vào báo cáo, kèm nguyên nhân):

- VRE, CRITICAL, 27/11 13:01–13:18: Spread 33.1 bps (≥ P95 của mã = 32.7; z = 4.8); Độ sâu 3,043 triệu đ (≤ P5 = 3,115; z = -2.1); WOBI = -0.61: bên bán dày hơn bên mua
- VPB, WARNING, 27/11 10:05–10:28: Spread 48.8 bps (≥ P95 của mã = 47.8; z = 6.4); WOBI = -0.41: bên bán dày hơn bên mua
- HPG, WARNING, 27/11 10:19–10:22: Độ sâu 19,248 triệu đ (≤ P5 = 25,961; z = -2.8); WOBI = -0.57: bên bán dày hơn bên mua

Độ nhạy: số cảnh báo khi đổi ngưỡng z và sàn WOBI (các tham số khác giữ nguyên):

| Ngưỡng z | Sàn WOBI | Số cảnh báo |
| --- | --- | --- |
| 1,5 | -0,10 | 243 |
| 1,5 | -0,20 | 234 |
| 1,5 | -0,30 | 223 |
| 2,0 | -0,10 | 223 |
| 2,0 | -0,20 | 214 |
| 2,0 | -0,30 | 203 |
| 2,5 | -0,10 | 214 |
| 2,5 | -0,20 | 205 |
| 2,5 | -0,30 | 194 |

## 7.2 Đối chiếu công thức (5 bản ghi chọn ngẫu nhiên, seed cố định)

| Bản ghi | Chỉ báo | Python | Tính độc lập | Biểu thức để tự tính tay |
| --- | --- | --- | --- | --- |
| VIC 11-30 09:59:05 | OBI | -0,5315 | -0,5315 | (2,600 - 8,500) / (2,600 + 8,500) |
| VIC 11-30 09:59:05 | Spread (bps) | 8,5690 | 8,5690 | (233,500 - 233,300) / ((233,500 + 233,300)/2) * 10000 |
| VIC 11-30 09:59:05 | Độ sâu (đ) | 2.591.940.000 | 2.591.940.000 |  |
| VHM 11-25 14:25:32 | OBI | -0,8802 | -0,8802 | (9,000 - 141,200) / (9,000 + 141,200) |
| VHM 11-25 14:25:32 | Spread (bps) | 16,2734 | 16,2734 | (61,500 - 61,400) / ((61,500 + 61,400)/2) * 10000 |
| VHM 11-25 14:25:32 | Độ sâu (đ) | 9.250.450.000 | 9.250.450.000 |  |
| TCB 11-25 11:06:13 | OBI | -0,0311 | -0,0311 | (1,340,200 - 1,426,100) / (1,340,200 + 1,426,100) |
| TCB 11-25 11:06:13 | Spread (bps) | 24,1255 | 24,1255 | (20,750 - 20,700) / ((20,750 + 20,700)/2) * 10000 |
| TCB 11-25 11:06:13 | Độ sâu (đ) | 57.363.015.000 | 57.363.015.000 |  |
| VHM 11-30 13:35:22 | OBI | 0,1519 | 0,1519 | (124,000 - 91,300) / (124,000 + 91,300) |
| VHM 11-30 13:35:22 | Spread (bps) | 34,3643 | 34,3643 | (58,300 - 58,100) / ((58,300 + 58,100)/2) * 10000 |
| VHM 11-30 13:35:22 | Độ sâu (đ) | 12.522.590.000 | 12.522.590.000 |  |
| FPT 11-26 13:06:14 | OBI | -0,5722 | -0,5722 | (49,900 - 183,400) / (49,900 + 183,400) |
| FPT 11-26 13:06:14 | Spread (bps) | 10,8519 | 10,8519 | (46,100 - 46,050) / ((46,100 + 46,050)/2) * 10000 |
| FPT 11-26 13:06:14 | Độ sâu (đ) | 10.764.550.000 | 10.764.550.000 |  |

Sai lệch tương đối lớn nhất: 0.0e+00. LƯU Ý: bạn phải tự tính tay (Excel) vài dòng bằng biểu thức ở cột cuối rồi ghi vào cột 'Tính tay' của báo cáo; cột 'Tính độc lập' chỉ là cài đặt thứ hai bằng code, không thay thế tính tay.
