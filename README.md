# PHẦN 1. RÀ SOÁT PHÁT HIỆN LỖI

## 1.1. Phân tích các thành phần C.R.A.F.T

| Prompt | Thành phần thiếu hoặc yếu | Nguyên nhân |
|---|---|---|
| P1 | Thiếu Context, Role, Format, Tone; Action quá chung chung | Chỉ yêu cầu viết thông báo lỗi, không cung cấp bối cảnh, vai trò, giới hạn ký tự và giọng văn. |
| P2 | Context và Format chưa đầy đủ | Chưa nêu giới hạn 20 ký tự cho CTA, chưa làm rõ yêu cầu về nội dung nút bấm. |
| P3 | Context và Format còn thiếu chi tiết | Chưa cung cấp số tiền món hiện tại 64.000đ nên AI dễ tính sai số tiền cần mua thêm. |

## 1.2. Phân tích lỗi trong 3 bản nháp AI

| Bản nháp | Lỗi phát hiện | Giải thích |
|---|---|---|
| D1 | Sai lệch số liệu | AI tính 100.000đ - 64.000đ = 26.000đ, trong khi kết quả đúng là 36.000đ. |
| D2 | Vượt giới hạn ký tự | Có 40 ký tự, vượt giới hạn 20 ký tự, tức vượt 20 ký tự. |
| D3 | Vi phạm Heuristic #9 | Đổ lỗi cho khách hàng qua cụm từ "vì bạn đặt quá muộn", sử dụng mã lỗi 503 khó hiểu và không có hướng xử lý cụ thể. |

---

# PHẦN 2. NỘI DUNG CHUẨN HÓA

## 2.1. Viết lại P1 theo khung C.R.A.F.T

**[C - Context]**

Bạn đang thiết kế nội dung hiển thị trên màn hình Giỏ hàng của ứng dụng ShopeeFood. Khách hàng đặt 1 tô Phở bò tái giá 64.000đ, phí giao hàng 16.000đ, tổng thanh toán là 80.000đ. Đơn hàng được giảm 15.000đ phí giao khi tiền món đạt từ 100.000đ.

**[R - Role]**

Bạn là chuyên gia UX Writing, có kinh nghiệm viết microcopy cho ứng dụng đặt đồ ăn.

**[A - Action]**

Viết 3 nội dung gồm:
1. Nút CTA thể hiện hành động đặt hàng và tổng tiền thanh toán.
2. Câu nhắc khách hàng mua thêm để được giảm phí giao hàng.
3. Thông báo khi quán đóng cửa, không đổ lỗi cho khách hàng và gợi ý tìm quán tương tự.

Đảm bảo tính toán chính xác số tiền cần mua thêm là 36.000đ.

**[F - Format]**

Trình bày dưới dạng bảng gồm: Vị trí, Nội dung đề xuất và Số ký tự.

- CTA: Tối đa 20 ký tự.
- Nhắc ưu đãi: Tối đa 60 ký tự.
- Thông báo lỗi: Tối đa 60 ký tự.

Số ký tự tính cả khoảng trắng và dấu câu.

**[T - Tone]**

Thân thiện, tự nhiên, dễ hiểu, ngắn gọn, không sử dụng từ ngữ kỹ thuật hoặc đổ lỗi cho khách hàng.

## 2.2. Sửa lại 3 nội dung AI

| Vị trí | Nội dung viết lại | Số ký tự |
|---|---|---:|
| D1 - Nhắc ưu đãi | Thêm 36.000đ món để giảm 15.000đ phí ship nhé! | 49/60 |
| D2 - Nút CTA | Đặt hàng - 80.000đ | 18/20 |
| D3 - Báo quán đóng cửa | Quán đã đóng cửa. Bạn thử tìm quán tương tự nhé! | 49/60 |

## 2.3. Kiểm tra quy tắc nghiệp vụ

| Nội dung | Kết quả |
|---|---:|
| Tiền món hiện tại | 64.000đ |
| Phí giao hàng | 16.000đ |
| Tổng thanh toán | 80.000đ |
| Mức tiền món tối thiểu | 100.000đ |
| Số tiền món cần mua thêm | 36.000đ |
| Mức giảm phí giao hàng | 15.000đ |
