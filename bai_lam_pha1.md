# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Hồ Phương Đông
- **Lớp:** CNTT2
- **Link repository:** https://github.com/phuongdong-hoc-code/HN-K25_CTDL-GT_H01.git
- **Hệ điều hành:** Windows (theo thông tin bài làm)
- **Phiên bản Python:** Chưa xác định trong tài liệu đầu vào

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do |
|---|---:|---|
| `tim_may` | O(n) | Có thể phải duyệt toàn bộ danh sách để tìm mã bảo hành hoặc kết luận không tồn tại. |
| `loc_trung` | O(n²) | Với mỗi máy, phép `in` trên list kết quả có thể duyệt tối đa O(n) phần tử; thực hiện tối đa n lần. |
| `goi_het` | O(n²) | Vòng lặp chạy n lần; `pop(0)` trên list phải dịch chuyển các phần tử còn lại, tổng chi phí là O(n²). |

## 4.2. Hàng máy chờ kiểm tra

- [x] `enqueue`: thêm node cuối hàng trong O(1), cập nhật `head`, `tail`, `_size`.
- [x] `dequeue`: lấy node đầu hàng trong O(1), báo `IndexError("hàng đợi rỗng")` khi rỗng và đặt `tail = None` khi lấy phần tử cuối.
- [x] `size`: trả về `_size` trong O(1).

## 4.3. Lịch bảo hành có nút Hoàn tác

- [x] `huy_bao_hanh`: tìm và huỷ lần xuất hiện đầu tiên; lưu vị trí để hoàn tác; mã không tồn tại thì trả `False` và không ghi lịch sử.
- [x] `hoan_tac`: đảo thao tác đặt hoặc huỷ gần nhất, chuyển thao tác sang ngăn làm lại.

## 4.4. Nút Làm lại

- [x] `hoan_tac` đẩy thao tác vừa hoàn tác vào `_lam_lai`.
- [x] `lam_lai` thực hiện trực tiếp thao tác đã hoàn tác, sau đó chuyển thao tác về `_lich_su`.
- [x] `dat_bao_hanh` và `huy_bao_hanh` khi thành công xoá các thao tác đang chờ làm lại.

## 4.5. Đệ quy

- **a) `tong_phi`:** trường hợp cơ sở là danh sách rỗng, trả về `0`; trường hợp đệ quy lấy phần tử đầu cộng với tổng của phần còn lại. Không sử dụng vòng lặp hoặc `sum()`.
- **b) `la_doi_xung`:** trường hợp cơ sở có độ dài 0 hoặc 1 trả `True`; nếu ký tự đầu và cuối khác nhau trả `False`; nếu giống nhau tiếp tục kiểm tra chuỗi ở giữa.
- **Ví dụ lỗi của phiên bản ban đầu:** `la_doi_xung("TNT")` trả `True` nhưng `la_doi_xung("HPD")` cũng trả `True` do điều kiện dừng `len(ma) != 1` trả `True` quá sớm. Phiên bản hoàn thiện dùng `len(ma) <= 1` làm điều kiện dừng.
