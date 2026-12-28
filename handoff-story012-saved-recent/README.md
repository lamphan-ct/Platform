# Handoff · Tài khoản · Block Đã lưu / Xem gần đây (Story-012) · GDS · App

> **Bắt buộc với engineering (người và agent):** đọc hết design spec này trước khi gen code. Gen xong, mở bản build cạnh prototype HTML (`prototype/` hoặc link Prototype online), đối chiếu từng màn và trạng thái, sửa chỗ lệch rồi đối chiếu lại. Lặp ít nhất 1 vòng, tới khi không còn lệch mới mở PR.

## Còn thiếu (đọc trước)
- Không có ⛔ blocking.
- 🟡 8 điểm cần PM / designer chốt trước QC (số tin tối đa trong carousel, tin hết hạn, lỗi API tim, placeholder ảnh, tracking, số (n) tab Xem gần đây, "(0)" khi trống, mascot thẻ đăng nhập) — xem **Open Items** trong spec.
- Không có PRD gắn với spec: Gap check chỉ soát Design ↔ Spec.

## Gói có gì
- `designspec-story012-saved-recent.md` — spec chính.
- `prototype/AccountDS.dc.html` — màn bản chính (nguồn Claude Design canvas, cần runtime canvas để chạy). Đổi state ở Tweaks: Bình thường / Đang tải / Tải lỗi / Trống / Đã đăng xuất × tab Đã lưu / Xem gần đây.
- `prototype/Story012-Cases.dc.html` — board 5 edge case × 2 tab.
- Prototype online (bấm thử được): https://claude.ai/artifact/WBEA9M2ZDoVh6broWsHJFC — page "Save hub Re-design: Story-012".

Không có asset production mới: icon đều là DS icon; ảnh tin là dữ liệu mẫu.
