# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | Chuỗi `"Đã thêm mã <MÃ> (<max_uses> lượt)"` và lưu mã vào sổ. | Bẫy 3 (`" xanh50 "`): chuẩn hóa thành `XANH50`. Bẫy 4 (trùng mã kể cả khác kiểu hoa/thường): `"Mã đã tồn tại: <MÃ>"`, không ghi đè lượt cũ. `max_uses < 1` hoặc không phải `int`: `"Số lượt không hợp lệ: <max_uses>"`. |
| `use(customer, code)` | `customer: str`, `code: str` | Chuỗi `"Áp dụng <MÃ> cho <KHÁCH> (còn <r> lượt)"`, trừ 1 lượt và ghi nhận `(KHÁCH, MÃ)`. | Mã không tồn tại: `"Mã không tồn tại: <MÃ>"`. Bẫy 1 (đã dùng cùng mã): `"<KHÁCH> đã dùng mã <MÃ>"`, không trừ lượt (dùng mã khác vẫn hợp lệ). Bẫy 2 (hết lượt): `"Mã <MÃ> đã hết lượt"`, không âm. Bẫy 3 (`"kh001"`, `" xanh50"`): chuẩn hóa thành `KH001`, `XANH50`. Bẫy 5 (100.000 lượt): dưới 2 giây. |
| `remaining(code)` | `code: str` | Số nguyên (`int >= 0`) là số lượt còn lại của mã sau chuẩn hóa. | Mã không tồn tại (hoặc bị từ chối khi thêm do `max_uses < 1`): trả `-1`. |

## 2. Chạy tay use của kịch bản

Ban đầu sau `add_code("XANH50", 2)`, `add_code("xanh50 ", 5)` (từ chối), `add_code("SANBAY", 0)` (từ chối): `_remaining = {"XANH50": 2}`, `_used = set()`.

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng (`_used`) | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` (không đổi) | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` (không đổi) | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` (không đổi) | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |
| `remaining("XANH50")`, `remaining("TET2026")` | `0` | Không đổi | `0` và `-1` |

### Kịch bản riêng: 3 khách (`KH01`, `KH02`, `KH03`) cùng dùng mã `TET50` (2 lượt), xen kẽ `KH01` dùng lại

| Lệnh | Dự đoán trước khi chạy | Kết quả chạy thật |
|---|---|---|
| `add_code('TET50', 2)` | `Đã thêm mã TET50 (2 lượt)` | `Đã thêm mã TET50 (2 lượt)` |
| `use('KH01', 'TET50')` | `Áp dụng TET50 cho KH01 (còn 1 lượt)` | `Áp dụng TET50 cho KH01 (còn 1 lượt)` |
| `use('kh01 ', 'tet50')` | `KH01 đã dùng mã TET50` | `KH01 đã dùng mã TET50` |
| `use('KH02', 'TET50')` | `Áp dụng TET50 cho KH02 (còn 0 lượt)` | `Áp dụng TET50 cho KH02 (còn 0 lượt)` |
| `use('KH03', 'TET50')` | `Mã TET50 đã hết lượt` | `Mã TET50 đã hết lượt` |
| `remaining('TET50')` | `0` | `0` |

## 3. Thiết kế dữ liệu, khóa tuple

- **Hai cấu trúc lưu trữ trong `PromoBook`:**
  - `self._remaining` (`dict`): ánh xạ `mã đã chuẩn hóa -> số lượt còn lại`. Dùng bảng băm `dict` giúp tra cứu mã tồn tại, kiểm tra còn lượt và trừ lượt trong **O(1) trung bình**.
  - `self._used` (`set`): tập hợp chứa các cặp `(khách đã chuẩn hóa, mã đã chuẩn hóa)`. Dùng bảng băm `set` giúp kiểm tra "khách đã dùng mã này chưa" và ghi nhận khi áp dụng thành công trong **O(1) trung bình**.
- **Vì sao cặp `(khách, mã)` phải là `tuple`:**
  - Phần tử nằm trong `set` bắt buộc phải **bất biến (immutable) và băm được (hashable)**. Kiểu `list` là khả biến nên không thể băm và không thể bỏ vào `set`.
  - Dùng `tuple` `(khách, mã)` vừa băm được trực tiếp, vừa tách rạch ròi hai trường dữ liệu (tránh lỗi nhập nhằng nếu nối chuỗi không có dấu phân cách chắc chắn, chẳng hạn `("KH1", "A2")` với `("KH1A", "2")`).

## 4. Thứ tự kiểm tra

- Trong `use(customer, code)`, thứ tự kiểm tra bắt buộc là:
  1. Mã có tồn tại không (`clean_code not in self._remaining`)
  2. Khách đã dùng mã này chưa (`(clean_customer, clean_code) in self._used`)
  3. Mã còn lượt không (`self._remaining[clean_code] == 0`)
- Thứ tự này quyết định **lý do từ chối** được trả về và hiển thị trên màn hình thống kê khi một yêu cầu vi phạm đồng thời nhiều điều kiện.
- **Ví dụ đổi thứ tự "đã dùng" và "hết lượt":** Tạo mã `"VIP100"` với `1` lượt. `KH1` dùng thành công lần đầu -> lượt còn `0` và `("KH1", "VIP100")` vào `_used`. Sau đó `KH1` tiếp tục gửi yêu cầu `use("KH1", "VIP100")`:
  - Theo **thứ tự đúng** ("đã dùng" trước "hết lượt"): hệ thống trả về `"KH1 đã dùng mã VIP100"` (đúng nguyên nhân khách đã dùng rồi).
  - Nếu **đổi ngược** ("hết lượt" trước "đã dùng"): hệ thống sẽ trả về `"Mã VIP100 đã hết lượt"`, sai với lý do thật sự và sai với đặc tả (test `test_khach_da_dung_bao_truoc_het_luot` sẽ thất bại).

## 5. Chi phí nếu dùng list

Nếu lưu danh sách khách đã dùng của mỗi mã bằng `list` thay cho `set` trong kịch bản đợt Tết (**100.000** yêu cầu của **80.000** khách trên mã **60.000** lượt):

- **60.000 yêu cầu thành công đầu tiên** (giả sử đều là khách mới): mỗi lần kiểm tra `customer not in used_list` phải duyệt toàn bộ danh sách đang có $0, 1, 2, \dots, 59.999$ phần tử:
  $$\frac{59.999 \times 60.000}{2} \approx 1{,}8 \times 10^9 \text{ phép so sánh.}$$
- **40.000 yêu cầu còn lại** (danh sách `used_list` giữ cố định 60.000 khách): với 20.000 khách mới chưa có trong list (mỗi lần quét đủ 60.000 phần tử) tốn $1{,}2 \times 10^9$ phép so sánh, và 20.000 lượt khách quay lại (quét trung bình ~30.000 phần tử) tốn thêm ~$0{,}6 \times 10^9$ phép so sánh.
- **Tổng chi phí:** khoảng **3,2 – 3,6 tỷ phép so sánh** (độ phức tạp **O(n²)**), chắc chắn bị treo quá giới hạn 2 giây. Dùng `set` chỉ tốn ~100.000 lần tra cứu bảng băm $O(1)$ trung bình nên chạy xong trong ~0,1 giây.

## 6. Bộ dữ liệu thử

| STT | Đầu vào (phủ đủ 5 bẫy) | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|
| 1 | `add_code('XANH50', 2)` rồi `add_code(' xanh50 ', 10)` (Bẫy 3, 4) | `'Đã thêm mã XANH50 (2 lượt)'`, `'Mã đã tồn tại: XANH50'`, `remaining('XANH50') == 2` | Đúng y hệt (`rem: 2`) |
| 2 | `add_code('BAD', 0)`, `add_code('BAD2', -3)`, `remaining('BAD')` (Bẫy 4) | `'Số lượt không hợp lệ: 0'`, `'Số lượt không hợp lệ: -3'`, `-1` | Đúng y hệt (`rem: -1`) |
| 3 | `use('KH1', 'XANH50')` rồi `use('kh1 ', ' xanh50')` (Bẫy 1, 3) | `'Áp dụng XANH50 cho KH1 (còn 1 lượt)'`, `'KH1 đã dùng mã XANH50'`, `remaining == 1` | Đúng y hệt (`rem: 1`) |
| 4 | Cùng khách `KH1` dùng thêm mã khác `VIP100` (`1` lượt) (Bẫy 1) | `'Áp dụng VIP100 cho KH1 (còn 0 lượt)'` | `'Áp dụng VIP100 cho KH1 (còn 0 lượt)'` |
| 5 | `KH1` dùng lại `VIP100` đã hết lượt (thứ tự kiểm tra) | `'KH1 đã dùng mã VIP100'` | `'KH1 đã dùng mã VIP100'` |
| 6 | `KH2` dùng `VIP100` đã hết lượt (Bẫy 2) | `'Mã VIP100 đã hết lượt'` | `'Mã VIP100 đã hết lượt'` |
| 7 | Đợt Tết: `100.000` yêu cầu, `80.000` khách, mã `TET` `60.000` lượt (Bẫy 5) | Xong dưới 2s, `60.000` lượt thành công, `remaining == 0`, lượt cuối `'KH019999 đã dùng mã TET'` | Đạt (`6 passed` tổng `0.10s`) |

## 7. Độ phức tạp

Gọi $M$ là số mã khuyến mãi đã tạo và $U$ là tổng số lượt áp dụng thành công đã lưu trong `_used`:

| Hàm / phương thức | Thời gian (trung bình) | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize(text)` | **O(L)** (hoặc **O(1)** với độ dài mã $L$ nhỏ cố định) | **O(L)** | Duyệt cắt khoảng trắng và viết hoa trên chuỗi độ dài $L$. |
| `PromoBook.__init__` | **O(1)** | **O(1)** | Chỉ khởi tạo một `dict` rỗng và một `set` rỗng. |
| `add_code(code, max_uses)` | **O(1)** trung bình | **O(1)** mỗi lần thêm | Kiểm tra tồn tại và chèn khóa vào `dict` bằng bảng băm; tổng không gian `self._remaining` là **O(M)**. |
| `use(customer, code)` | **O(1)** trung bình | **O(1)** mỗi lần dùng | Tra cứu `dict` (`_remaining`) và `set` (`_used`) đều O(1) trung bình, cộng/thêm phần tử O(1); tổng không gian `self._used` là **O(U)**. |
| `remaining(code)` | **O(1)** trung bình | **O(1)** | Tra cứu trực tiếp một khóa trong `dict` `self._remaining`. |
