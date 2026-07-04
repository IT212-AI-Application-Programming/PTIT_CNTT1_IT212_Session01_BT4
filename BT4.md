# BÀI 4: Phân tích & Lựa chọn — Tối ưu hóa hiệu năng

---

## Đáp án lựa chọn

**Prompt được chọn: Prompt 2**

---

## Lý do lựa chọn

Prompt 2 thể hiện rõ kỹ năng thiết kế prompt có **mục tiêu** và **định hướng**. Cụ thể:

- Chỉ định chính xác giải pháp công nghệ cần áp dụng: *"sử dụng Java Stream API"*
- Xác định rõ mục đích đầu ra: *"code ngắn gọn và dễ bảo trì hơn"*, kèm *"giải thích lý do"*

Điều này giúp AI hiểu đúng ý định và sinh ra kết quả chính xác, trúng đích.

---

## Lý do Prompt 1 chưa tốt

Prompt 1 có những vấn đề sau:

| Vấn đề | Chi tiết |
|---|---|
| Quá chung chung, mơ hồ | Yêu cầu *"chạy nhanh hơn"* không phản ánh đúng nhu cầu thực sự |
| Thiếu bối cảnh | Vòng lặp `for` truyền thống đôi khi còn chạy nhanh hơn Stream API ở tập dữ liệu nhỏ |
| Định hướng sai | Nhu cầu thực sự là *"làm code ngắn gọn và dễ bảo trì"*, không phải tốc độ thuần túy |
| Rủi ro về kết quả | AI có thể đề xuất giải pháp phức tạp không cần thiết (như xử lý đa luồng), khiến code khó đọc hơn |
