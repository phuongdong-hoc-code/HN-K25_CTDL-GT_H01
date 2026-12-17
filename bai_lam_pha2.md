# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Hồ Phương Đông
- **Lớp:** CNTT2
- **Link repository:** https://github.com/phuongdong-hoc-code/HN-K25_CTDL-GT_H01.git
- **Công cụ AI đã dùng:** ChatGPT
- **Link trò chuyện:** https://chatgpt.com/g/g-p-6b2392f21b1081919e3708b4e1f315ba-ung-dung-dat-lich-bao-hanh-cham-soc-khach-hang/project

## 4.6. Máy rời hàng chờ

- [x] `roi_hang`: duyệt danh sách liên kết đơn để tìm node đầu tiên có giá trị cần xoá; cập nhật liên kết và `head`/`tail` tương ứng; giảm `_size` đúng một đơn vị. Không tìm thấy thì trả `False`, không thay đổi hàng.

## 4.7. Kiểm thử `roi_hang` với pytest

Hai kiểm thử trong `test_roi_hang.py` xác nhận:
- Xoá máy cuối hàng: `tail` được lùi về node trước đó và vẫn enqueue được phần tử mới.
- Xoá máy đầu hàng: `head` được cập nhật; khi hàng còn một node thì `head` và `tail` cùng trỏ tới node đó.

**Kết quả chạy thực tế** (`python -m pytest -q test_roi_hang.py`):

```text
..                                                                       [100%]
2 passed, 1 warning in 0.04s
```

Cảnh báo duy nhất là pytest không ghi được cache vào `.pytest_cache` do quyền ghi thư mục trong môi trường chạy; hai bài test vẫn thực thi và đều đạt.

## 4.8. Kiểm chứng và phân tích

### a) Bốn trường hợp biên

| Trường hợp | Kết quả đúng theo yêu cầu | Giải thích |
|---|---|---|
| TH1. Hàng rỗng | Đúng | Chạy thực tế: trả `False`; `head`, `tail` là `None`; size bằng 0. |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | Đúng | Chạy thực tế: trả `True`; cả `head` và `tail` trở thành `None`; size bằng 0. |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Đúng | Chạy thực tế: còn BH-111, BH-222; size 2; thêm BH-444 thành công, size 3. |
| TH4. Mã bảo hành không có trong hàng | Đúng | Chạy thực tế: trả `False`; danh sách vẫn BH-111, BH-222; size vẫn 2. |

Kết quả `tu_kiem_tra.py`: 8 mục kiểm tra đều in `ĐẠT` (7 mục Pha 1 và 1 mục Pha 2).

### b) Độ phức tạp của `roi_hang`

| Bước | Độ phức tạp (xấu nhất) | Lý do |
|---|---:|---|
| Tìm node có giá trị `value` | O(n) | Có thể phải duyệt từ `head` đến hết danh sách mới tìm thấy hoặc kết luận không có. |
| Gỡ node khỏi hàng khi đã biết node và node đứng trước | O(1) | Chỉ cập nhật một vài con trỏ; cập nhật `head` hoặc `tail` nếu cần. |

**Đổi sang danh sách liên kết đôi có làm giảm độ phức tạp toàn bộ `roi_hang` không?**

Không. Nếu vẫn phải tìm theo `value`, bước tìm kiếm vẫn là O(n). Danh sách liên kết đôi giúp thao tác gỡ node thuận tiện hơn khi đã có tham chiếu node, nhưng không làm giảm độ phức tạp tổng thể trong bài toán này; bước gỡ node vốn đã O(1) với danh sách liên kết đơn khi có node trước đó.
