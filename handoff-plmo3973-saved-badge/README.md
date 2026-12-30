# Handoff · Badge số tin đã lưu trên icon tim (PLMO-3973) · GDS · App

> **Bắt buộc với engineering (người và agent):** đọc hết design spec này trước khi gen code. Gen xong, mở bản build cạnh prototype HTML (`prototype/` hoặc link Prototype online), đối chiếu từng màn và trạng thái, sửa chỗ lệch rồi đối chiếu lại. Lặp ít nhất 1 vòng, tới khi không còn lệch mới mở PR.

## Còn thiếu (đọc trước)
- Không có ⛔ blocking.
- 🟡 Task BE PLMO-3991 đang ghi "loại trừ tin ẩn/hết hạn/đã bán" — designer đã chốt **đếm hết** theo PRD. Cần sửa Jira trước khi BE build.
- 🟡 Chưa có design cho header trang chủ danh mục và Web (Desktop + MSite).
- 🟡 Prototype chưa có state bấm thử cho "chưa đăng nhập" và "lỗi tải số" (luật đã ghi trong spec).

## Gói có gì
- `designspec-plmo3973-saved-badge.md` — spec chính.
- `prototype/HomeDS.dc.html` — Trang chủ, bấm tim trên thẻ tin để thấy badge đổi số + animation.
- `prototype/ListingDS.dc.html` — Adlisting Nhà ở, cùng badge.
- `prototype/BadgeNote.dc.html` — board ghi chú (trạng thái, vị trí, quy tắc).
- Prototype online: https://claude.ai/artifact/WBEA9M2ZDoVh6broWsHJFC — page "Trang chủ & Danh sách Nhà ở". File `.dc.html` cần runtime canvas để chạy.

Không có asset mới: badge dựng bằng token, icon là DS icon.
