# Vô Danh V63 FULL 16:9

Nâng cấp từ V62 (file V62 giữ nguyên làm bản lưu). Đủ 6 tab: Chạm, Xiên, Xí ngầu, 12 Giáp, Bacarat, Ông Đồ Lắc. Tab Chun Lắc giữ nguyên trạng thái ẩn như cũ.

## Thay đổi

- **Bacarat — một bộ nhập duy nhất phía dưới:** bỏ bộ phím Player/Banker trùng phía trên (khối đồng hồ + hai cột phím lớn) và hai cột nhập trùng ở dưới; phía trên chỉ còn hàng trạng thái gọn PLAYER/BANKER hiện bài + điểm + chỉ dấu phiên sau. Bộ nhập giữ lại là bộ phía dưới anh Thomas thấy ok: nút PLAYER/BANKER lớn, bàn phím A-2-…-10-J-Q-K-⌫, nút "ÔNG THẦN TÀI · PHIÊN MỚI". Thêm hàng tiện ích gọn: Xóa lùi Player/Banker, Xóa lịch sử, Xóa hết pin.
- **Dòng nhập tay bằng bàn phím:** ô gõ như ô chat ở đầu bộ nhập, ví dụ `A9K / 78` (Player / Banker), cũng nhận `P A9 B 78`, `10JQ/345`, dấu cách/dấu phẩy giữa các lá. Bấm "Nhập bài" hoặc Enter để áp dụng; gõ một bên thì áp vào bên đang chọn (PLAYER/BANKER). Đồng bộ hai chiều: gõ tay cập nhật bài đã chọn, bấm phím thì ô nhập tự cập nhật. Nhập sai hiện lỗi nhẹ, giữ nguyên bài cũ. Mỗi bên 2-3 lá, tối đa 3 lá.
- **Sửa lỗi click bộ nhập dưới:** ở V62 bộ phím phía dưới gọi logic Bacarat nằm trong scope đóng nên bấm không ăn; V63 nối chung logic nên nhập bài/Phiên mới chạy thật.
- **Ông Đồ Lắc — linh vật to rõ:** phóng to 6 con linh vật, thêm nhãn chữ lớn dưới mỗi con (Cua, Cá, Bầu, Cọp, Gà, Tôm), thu gọn cột Ông Đồ và ẩn hàng pin phụ ở chế độ ngang để vẫn trọn một màn hình.
- **Nhập xong không mất tiêu:** Bacarat bấm Phiên mới vẫn giữ hiển thị bài vừa nhập ở hàng trạng thái và ô nhập tay (kèm chữ "phiên vừa rồi"). Ông Đồ chọn đủ 3 con, bảng phán/bảng phần trăm/kết quả ván bị khóa chiều cao và xếp hàng cố định nên không nở cao đẩy linh vật + nút ra khỏi màn hình.
- **Cầm dọc không bị cắt:** khung FULL xoay ngang tính theo vùng nhìn thấy thật (visualViewport) + lề an toàn, hiện trọn khung trong màn hình dọc; cầm dọc thường có banner đỏ "Xoay ngang điện thoại để xem đầy đủ, linh vật to rõ hơn", nội dung chính vẫn cuộn xem được, không mất.
- Giữ nguyên chuẩn V62: khung 1280x720 (16:9 HD) tự scale một màn hình, không cuộn/không xuống hàng ở chế độ ngang, nút FULL/THOÁT, chế độ máy Mạnh/Vừa/Nhẹ, fallback iOS Safari, cơ chế mật khẩu gốc không đổi.

## Kiểm chứng (render WebKitGTK, đo + chụp, thư mục `anh-kiem-tra/`)

- 1280x720 và 844x390, đủ 6 tab: panel vừa một màn hình (scroll = client), click test tại tâm nút tab + nút FULL + phần tử đầu mỗi panel đều OK, không lớp phủ chặn.
- Bacarat: bấm phím nhập Player A-9-K (lá thứ 4 bị chặn, tối đa 3), Banker 7-8, Phiên mới chốt phiên, chuỗi/lịch sử cập nhật. Nhập tay `10JQ / 345` và Enter với `P A9 B 78` đều áp đúng; nhập sai báo lỗi và giữ bài cũ; bấm phím sau đó ô nhập tự đồng bộ `A9K / 78`.
- Ông Đồ 844x390: linh vật + nhãn rõ, vừa một màn hình, click OK; chọn thử Cua-Cá-Bầu xong vẫn vừa một màn hình, kết quả "Ván vừa rồi" + phán ván sau giữ hiển thị.
- Dọc 390x844: thường có banner gợi ý xoay ngang, không tràn ngang; bấm FULL khi cầm dọc, khung xoay hiện trọn trong màn hình (đo khung nằm trong 390x844), không cắt phần chính.

Chưa đăng GitHub/Blogger/Apps Script, chưa gửi ai — chờ đồng bộ theo phân công.
