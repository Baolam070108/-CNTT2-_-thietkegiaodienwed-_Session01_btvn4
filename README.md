# PHẦN 1. RÀ SOÁT PHÁT HIỆN LỖI

## 1.1. Lỗi trong các Prompt

| Prompt | Thành phần C.R.A.F.T thiếu hoặc yếu |
|---|---|
| P1 | Thiếu Context, Role, Format, Tone. Action quá chung chung. |
| P2 | Thiếu giới hạn ký tự cụ thể trong Format. |
| P3 | Thiếu số tiền món hiện tại trong Context. |

## 1.2. Lỗi trong bản nháp AI

| Bản nháp | Lỗi phát hiện |
|---|---|
| D1 | Tính sai: phải mua thêm 36.000đ, không phải 26.000đ. |
| D2 | Có 40 ký tự, vượt giới hạn 20 ký tự (vượt 20 ký tự). |
| D3 | Đổ lỗi khách hàng, dùng mã lỗi 503 khó hiểu, thiếu hướng xử lý. Vi phạm Heuristic #9. |

# PHẦN 2. NỘI DUNG CHUẨN HÓA

## 2.1. Prompt P1 theo C.R.A.F.T

- **Context:** Màn hình giỏ hàng ShopeeFood, tiền món 64.000đ, phí ship 16.000đ.
- **Role:** Bạn là chuyên gia UX Writing.
- **Action:** Viết CTA, câu nhắc ưu đãi và thông báo quán đóng cửa.
- **Format:** CTA tối đa 20 ký tự, hai thông báo còn lại tối đa 60 ký tự.
- **Tone:** Thân thiện, dễ hiểu, không đổ lỗi khách hàng.

## 2.2. Viết lại 3 nội dung

| Vị trí | Nội dung mới | Số ký tự |
|---|---|---:|
| D1 - Nhắc ưu đãi | Thêm 36.000đ món để giảm 15.000đ phí ship nhé! | 49/60 |
| D2 - Nút CTA | Đặt hàng - 80.000đ | 18/20 |
| D3 - Báo lỗi | Quán đã đóng cửa. Bạn thử tìm quán tương tự nhé! | 49/60 |

## 2.3. Kiểm tra số liệu

- Tiền món: 64.000đ.
- Phí giao hàng: 16.000đ.
- Tổng thanh toán: 80.000đ.
- Cần mua thêm: 100.000 - 64.000 = 36.000đ.
- Ưu đãi: Giảm 15.000đ phí ship.
