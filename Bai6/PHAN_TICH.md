# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bưu gửi trong kho | Chọn `1` (`str`) | Mỗi dòng `<vị trí>. <số hiệu>`, bắt đầu từ `0` | Kho rỗng: không in dòng nào (không lỗi chỉ số) |
| 2. Nhận bưu gửi | Chọn `2`, sau đó chuỗi số hiệu (`str`, không phân biệt hoa thường) | `Đã nhận <số hiệu> ở vị trí <i>` | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`; Trùng số hiệu (Bẫy 1, 3): `Lỗi: Số hiệu đã có: <số hiệu>`; Nhỏ hơn/lớn hơn mọi số hiệu (Bẫy 2): chèn vào vị trí `0` hoặc `len(codes)` |
| 3. Phát xong bưu gửi | Chọn `3`, sau đó chuỗi số hiệu (`str`) | `Đã phát <số hiệu>` (xóa khỏi cả `codes` và `code_set`) | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`; Không tồn tại (kể cả nhỏ hơn/lớn hơn mọi số hiệu — Bẫy 1, 2): `Lỗi: Không có số hiệu: <số hiệu>`; Hai cấu trúc luôn khớp (Bẫy 3) |
| 4. Kiểm tra hàng loạt | Chọn `4`, sau đó chuỗi nhiều số hiệu cách nhau bởi khoảng trắng hoặc dấu phẩy (`str`) | `Có <k>/<n> số hiệu trong kho`; nếu thiếu in thêm `Không có: <các số hiệu>` | Rỗng / chỉ dấu phẩy, khoảng trắng (Bẫy 4): `Lỗi: Chưa nhập số hiệu nào`; Có ít nhất 1 số hiệu sai (Bẫy 4): cả lượt báo `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`; Dùng `has_list` (Bẫy 5) |
| 5. Đo so sánh list và set | Chọn `5` (`str`) | Bảng gồm header và 3 dòng ứng với `n = 100000, 200000, 400000`, `20000` truy vấn: `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` | Luôn chạy ổn định, bộ nhớ `list` nhỏ hơn `set` |
| 6. Thoát | Chọn `6` (`str`) | `Kho còn <số lượng> bưu gửi. Tạm biệt!` và kết thúc | Nhập sai menu (ngoài `1`–`6`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` và lặp lại |

## 2. Luồng chương trình

```text
1. Khởi tạo tracker = Tracker(make_codes())
   - tracker.codes = sorted(codes)     (list luôn tăng dần)
   - tracker.code_set = set(codes)     (set cùng nội dung)
2. Lặp vô hạn:
   a. In menu chính (show_menu()).
   b. Đọc choice từ người dùng (bỏ khoảng trắng hai đầu). Nếu gặp EOF thì thoát.
   c. Rẽ nhánh:
      - "1": Duyệt enumerate(tracker.codes), in "<index>. <code>".
      - "2": Đọc raw_code -> gọi tracker.add(raw_code) -> in "Đã nhận <code> ở vị trí <index>".
             Nếu ValueError -> in "Lỗi: <thông báo>".
      - "3": Đọc raw_code -> gọi tracker.deliver(raw_code) -> in "Đã phát <code>".
             Nếu ValueError -> in "Lỗi: <thông báo>".
      - "4": Đọc raw_batch -> gọi tracker.batch(raw_batch) -> in "Có <k>/<n> số hiệu trong kho"
             và "Không có: ..." nếu danh sách thiếu khác rỗng.
             Nếu ValueError -> in "Lỗi: <thông báo>".
      - "5": In tiêu đề bảng, gọi benchmark(), in từng dòng kết quả.
      - "6": In "Kho còn <len> bưu gửi. Tạm biệt!" và thoát vòng lặp.
      - Khác: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.".
```

## 3. `has_list` và `deliver`: giải thuật, chạy tay

### Giải thuật `has_list(code)`
1. Tìm vị trí chèn bằng tìm kiếm nhị phân: `index = bisect_left(self.codes, code)`.
2. Trả về `True` khi và chỉ khi `index < len(self.codes)` **và** `self.codes[index] == code`.
   - Không dùng toán tử `in` hay vòng lặp trên list.
   - Tránh `IndexError` khi `code` lớn hơn mọi phần tử (`index == len(self.codes)`).

### Giải thuật `deliver(text)`
1. Chuẩn hóa và kiểm tra định dạng: `code = check_code(text)`. Nếu sai, ném `ValueError("Số hiệu phải có dạng EE, 9 chữ số, VN")`.
2. Tìm vị trí bằng `index = bisect_left(self.codes, code)`.
3. Nếu `index == len(self.codes)` hoặc `self.codes[index] != code`, ném `ValueError(f"Không có số hiệu: {code}")` (chưa sửa dữ liệu nên `codes` và `code_set` vẫn khớp).
4. Xóa khỏi list bằng `self.codes.pop(index)` và xóa khỏi set bằng `self.code_set.remove(code)`.
5. Trả về `code`.

### Chạy tay trên kho mẫu (`len = 8`)
`codes = ["EE100200301VN", "EE100200315VN", "EE100200342VN", "EE100200388VN", "EE100200410VN", "EE100200457VN", "EE100200493VN", "EE100200520VN"]`

- **Trường hợp 1 — số hiệu có trong kho: `EE100200388VN`**
  - `has_list("EE100200388VN")`:
    - `bisect_left(codes, "EE100200388VN")` thu hẹp `[0, 8]` → `[0, 4]` → `[2, 4]` → `[3, 4]` → trả về `index = 3`.
    - Kiểm tra `3 < 8` (`True`) và `codes[3] == "EE100200388VN"` (`True`) → trả về `True`.
  - `deliver("EE100200388VN")`:
    - `check_code` trả về `"EE100200388VN"`.
    - `index = 3`, phần tử tại `3` khớp nên không ném lỗi.
    - `codes.pop(3)` xóa phần tử thứ 3 (`len` còn 7), `code_set.remove("EE100200388VN")` (`len` còn 7).
    - Hai cấu trúc khớp nhau (`codes == sorted(code_set)`), trả về `"EE100200388VN"`.

- **Trường hợp 2 — số hiệu lớn hơn mọi số hiệu: `EE999999999VN`**
  - `has_list("EE999999999VN")`:
    - `bisect_left(codes, "EE999999999VN")` thu hẹp `[0, 8]` → `[4, 8]` → `[6, 8]` → `[7, 8]` → `[8, 8]` → trả về `index = 8`.
    - Kiểm tra `8 < 8` (`False`) → ngắn mạch, **không** truy cập `codes[8]`, trả về `False` (không lỗi chỉ số).
  - `deliver("EE999999999VN")`:
    - `check_code` trả về `"EE999999999VN"`.
    - `index = 8 == len(codes)` → ném `ValueError("Không có số hiệu: EE999999999VN")`.
    - Cả `codes` và `code_set` giữ nguyên, vẫn khớp nhau.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: **Python 3.12.2, Windows 11** (`queries = 20000`, `seed = 20`).

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---:|---:|---:|---:|---:|
| 100000 | 10.7 | 5.9 | 781 | 4096 |
| 200000 | 15.1 | 3.6 | 1563 | 8192 |
| 400000 | 24.2 | 3.6 | 3125 | 16384 |

Nhận xét số liệu:
- Khi `n` tăng gấp đôi (`100k → 200k → 400k`), thời gian tra `set` gần như không đổi (~3.6 ms, đặc trưng O(1)), trong khi `list` nhị phân tăng chậm (~10.7 → 15.1 → 24.2 ms, phù hợp O(log n)).
- Ngược lại, `set` tốn bộ nhớ gấp khoảng **5,2 lần** `list` (với `n = 400000`, `set` dùng `16384 KB` còn `list` chỉ `3125 KB`).

| Thao tác | `list` xếp sẵn + `bisect_left` | `set` |
|---|---|---|
| Tra cứu (`has`) | O(log n) | O(1) trung bình (O(n) xấu nhất) |
| Nhận (`add`) | O(n) (dời phần tử khi `insert`, tìm vị trí O(log n)) | O(1) trung bình |
| Phát xong (`deliver`) | O(n) (dời phần tử khi `pop`, tìm vị trí O(log n)) | O(1) trung bình |
| Bộ nhớ | O(n) (nhỏ gọn hơn ~5×) | O(n) (bảng băm thừa chỗ) |

## 5. Chọn list hay set

Nên chọn **list xếp sẵn** dù tra chậm hơn `set` khi:
- Cần **in danh sách theo thứ tự tăng dần** thường xuyên (không phải gọi `sorted()` lại tốn O(n log n)).
- Cần **tìm số hiệu kế tiếp / trước đó** hoặc truy vấn theo khoảng (ví dụ tất cả mã từ `EE100200300VN` đến `EE100200400VN`).
- Hệ thống **giới hạn bộ nhớ** (thiết bị cầm tay, nhúng) với dữ liệu lớn nhưng ít thao tác chèn/xóa ở giữa.

**Đề xuất cho bưu cục VNPost:**
- Với kho có hàng trăm nghìn bưu gửi và nghiệp vụ quét nhận/phát/tra cứu liên tục như kho tổng, **`set`** là lựa chọn chính tối ưu nhất vì tra cứu, nhận và phát đều đạt O(1) trung bình.
- Nếu bưu cục cần đồng thời **xuất danh sách đã sắp xếp** theo ca hoặc tra theo dải số hiệu, có thể giữ cấu trúc kết hợp như `Tracker` (hoặc dùng `set` làm cấu trúc chính và chỉ `sorted()` khi cần in báo cáo cuối ca) để cân bằng tốc độ và bộ nhớ.
