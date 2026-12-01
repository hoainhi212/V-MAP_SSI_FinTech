# V-MAP - Vietnam Market Alert & Pulse

Hệ thống giám sát trạng thái thị trường VN30 và nhận diện rủi ro thanh khoản cổ phiếu, dùng **SSI FastConnect Data API**
(REST + WebSocket). Đồ án cá nhân cuối kỳ - môn Công nghệ tài chính.

> **Công cụ phân tích học thuật, không phải khuyến nghị đầu tư.** Dự án chỉ dùng quyền *Market Data*,
> **không có bất kỳ chức năng gửi/sửa/hủy lệnh nào**.

## Luồng xử lý

```
SSI FastConnect (REST + WebSocket)
  -> ssi/        xác thực, REST có giới hạn tần suất, WebSocket + tự kết nối lại
  -> data/       chuẩn hoá, kiểm tra chất lượng (thiếu/trùng/sai kiểu/muộn/sổ lệnh lỗi), lưu SQLite
  -> finance/    MBI, OBI, WOBI, Spread, Depth, Depth Ratio (hàm thuần, có test tính tay)
  -> analytics/  gộp 1 phút, z-score cuộn, ngưỡng phân vị walk-forward, máy trạng thái cảnh báo
  -> app/        dashboard Streamlit + Plotly, báo cáo PDF
```

## Cài đặt

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                   # điền khoá SSI (xem bên dưới)
```

Đăng ký khoá FastConnect **Data** tại https://developers.ssi.com.vn/ và điền vào `.env`:
`SSI_CLIENT_ID`, `SSI_API_KEY`, `SSI_API_SECRET`, `SSI_PRIVATE_KEY`.
(Tên cũ `SSI_CONSUMER_ID` / `SSI_CONSUMER_SECRET` vẫn được chấp nhận để tương thích.)
**Không commit `.env`**; nếu khoá từng bị chia sẻ, hãy tạo lại trên cổng SSI.

## Chạy

| Mục đích | Lệnh |
|---|---|
| Thu thập dữ liệu thật (để chạy suốt phiên) | `python scripts/collect.py` |
| Lấy rổ VN30 từ REST rồi thu thập | `python scripts/collect.py --refresh-components` |
| Dashboard | `streamlit run src/vmap/app/streamlit_app.py` |
| Số liệu cho báo cáo | `python scripts/report_numbers.py --source live` (ghi `report/numbers.md`) |
| Số liệu đánh giá (chi tiết) | `python scripts/evaluate.py --source live` |
| Bảng đối chiếu công thức | `python scripts/validate_formulas.py --source live --n 5` |
| Kiểm thử | `pytest -q` (hoặc `python scripts/run_tests.py`) |
| Demo khi chưa có dữ liệu thật | `python scripts/simulate.py` (gắn `source='simulated'`) |

## Dữ liệu đã thu thập

Dữ liệu thật thu qua WebSocket SSI, **4 phiên HOSE: 25, 26, 27 và 30/11/2026**, 30 mã VN30:

- Phiên 25/11 **chỉ thu từ 10:10** (thiếu buổi sáng).
- Hiệu chỉnh ngưỡng cảnh báo dùng **2 phiên đầu** (`min_train_sessions = 2`, hạ từ 3 do mẫu ngắn);
  cảnh báo chỉ được **đánh giá trên 2 phiên còn lại** (27/11 và 30/11).
- Mẫu ngắn và có hai phiên biến động mạnh (26/11 giảm, 27/11 hồi), nên kết quả mang tính mô tả,
  không đủ cơ sở để kết luận về độ chính xác của cảnh báo.

Số liệu cụ thể (số bản ghi, độ trễ, mất kết nối, RQ1-RQ3): xem `report/numbers.md`.

## Cấu trúc dữ liệu (SQLite)

`raw_messages` (tin thô) · `index_ticks` · `trades` · `quotes` (chuẩn hoá, lưu cả `ts_exchange` và `ts_recv`,
`latency_ms`, `is_late`, `source`) · `alerts` · `events` (connect/disconnect/reconnected).
Chống trùng bằng `dedup_key UNIQUE`. Mọi mốc thời gian theo Asia/Ho_Chi_Minh (UTC+7). Từ điển: `docs/data_dictionary.md`.

Cảnh báo được tính khi chạy (walk-forward) nên bảng `alerts` trong DB thật có thể rỗng.
File DB thật (`data/vmap_live.db`) rất nặng và đã nằm trong `.gitignore`; bản nhỏ để chạy thử ở `data_sample/`.

## Tính tái lập

Chạy lại toàn bộ chỉ báo từ DB: `build_book_1m` / `build_index_1m` (analytics/aggregate.py) chỉ đọc bảng chuẩn hoá.
Dữ liệu thật và mô phỏng luôn tách bằng cột `source`; dashboard hiển thị biểu ngữ khi đang xem dữ liệu mô phỏng.

## Giao diện và báo cáo PDF

Dashboard có 6 trang: Tổng quan, Phân tích thị trường, Giám sát thanh khoản, Trung tâm cảnh báo,
Báo cáo, và **Phương pháp & giới hạn** (công thức, quy tắc cảnh báo, giới hạn diễn giải).

Trong trang **Báo cáo**, người dùng chủ động chọn:
- Báo cáo tổng hợp thị trường; hoặc
- Báo cáo phân tích cổ phiếu (chọn thêm mã).

Chọn ngày bắt đầu/kết thúc rồi bấm **Tạo báo cáo PDF**. Báo cáo tự đưa vào biểu đồ, bảng dữ liệu, cảnh báo (nếu có),
nguồn và giới hạn diễn giải. Lịch sử PDF lưu tại `data/report_history.sqlite`. Không có chức năng xuất theo lịch hoặc tự động.
Font DejaVu Sans được nhúng để hiển thị tiếng Việt.

## Giới hạn đã biết

- **Mẫu ngắn:** 4 phiên (một phiên thiếu buổi sáng), ít hơn mức nên có cho kết luận thống kê vững.
- **Cảnh báo:** ngưỡng hiệu chỉnh từ 2 phiên nên nhạy, số cảnh báo nhiều; dữ liệu thật không có nhãn
  nên không đo được độ chính xác (precision/recall). Kết quả đo độ chính xác chỉ có ý nghĩa trên dữ liệu mô phỏng có nhãn.
- **RQ1:** MBI và lợi suất VN30 đồng thuận rất cao, nhưng chủ yếu do hai phiên biến động mạnh một chiều;
  không chứng minh MBI dự báo được giá.
- **Kết nối:** phần lớn các lần ngắt (26/27) nằm ở ngày 24/11, là các lần ngắt chủ động khi thử watchdog;
  thời gian phục hồi chỉ tính được trên các lần có sự kiện `reconnected`.
- **Độ trễ:** trung vị khoảng 0,6 s nhưng đuôi dài (tối đa khoảng 617 s ngày 30/11), cần đối chiếu thêm trước khi diễn giải.
- Bộ giám sát kết nối bỏ luồng cũ và dựng luồng mới khi mất tin (SDK chạy chặn nên không hủy sạch luồng được);
  nếu thấy rò luồng khi chạy dài, chạy `collect.py` dưới supervisor (systemd/Task Scheduler) tự khởi động lại.
- Ngưỡng chưa chỉnh theo mùa vụ trong ngày; mốc thời gian sàn có độ phân giải 1 giây.
- Kết quả trên dữ liệu mô phỏng chỉ kiểm tra quy trình, **không** phải bằng chứng thị trường.
