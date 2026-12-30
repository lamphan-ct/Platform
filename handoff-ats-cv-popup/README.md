# Handoff — ATS popup "Hồ sơ ứng viên" (Revamp Xem CV)

> **Bắt buộc với engineering (người và agent):** đọc hết design spec này trước khi gen code. Gen xong, mở bản build cạnh prototype HTML (link Prototype online bên dưới), đối chiếu từng màn và trạng thái, sửa chỗ lệch rồi đối chiếu lại. Lặp ít nhất 1 vòng, tới khi không còn lệch mới mở PR.

## Còn thiếu / chờ xác nhận
- Không có mục blocking.
- 5 mục non-blocking chờ PM / designer (xem `## Open Items` trong spec): nút "N câu chưa trả lời" chưa có trong PRD v93, email không che, thông báo khi đổi trạng thái, copy toast lỗi, màu chấm timeline.

## Gói có gì
- `designspec-ats-cv-popup.md` — spec chính.
- Prototype: không kèm HTML offline vì prototype chạy trên runtime của artifact (file `.dc.html`). Mở online: https://claude.ai/artifact/Fdaj3VZ6xUXzZbPMV1SuGs → page "Revamp - CV detail" → board "Flow · Xem CV từ Quản lý ứng viên" (case A, B1–B2, C1–C4, D1–D5).
- Không có asset ảnh: mọi icon là icon DS (tên trong spec), badge "CV tốt" dựng bằng CSS.
