# 2. Auto: skill, đánh tự động, tìm quái

[← Bắt đầu](1-bat-dau.md) · [Mục lục](README.md) · [Tiếp: Daily →](3-daily.md)

Mở **Bảng điều khiển › Auto**. Tab có hai phần: **Tìm quái** ở trên, **Auto attack** ở dưới.

![Tab Auto](img/panel-auto.png)

Cấu hình Auto lưu **riêng cho từng nhân vật** (dòng cuối tab ghi "Lưu theo tài khoản … · nhân vật …"). Cài một lần, lần sau vào game vẫn giữ.

## Bước 1: cài skill cho nhân vật và pet

1. Vào game, đứng trên map. Bấm **↻** (Đọc skill / item) để tool đọc danh sách skill và vật phẩm.
2. Chọn **Nhân vật** để cài cho nhân vật, chọn **Pet** để cài cho pet đang xuất chiến.
   - Chưa có pet xuất chiến thì cho pet xuất chiến trong game rồi bấm ↻.
   - Mỗi pet có cấu hình riêng.
3. **Đánh con**: chọn mục tiêu. Mặc định là **Máu ít nhất**. Các lựa chọn khác: Máu nhiều nhất, % máu ít nhất, % máu nhiều nhất, Ngẫu nhiên.
4. **Xoay vòng**: thứ tự chiêu đánh mỗi lượt.
   - Mặc định có 1 lượt **Đánh thường**.
   - Bấm **+ Thêm lượt** để thêm chiêu (tối đa 5 lượt). Ví dụ: lượt 1 skill mạnh, lượt 2 skill khác, lượt 3 đánh thường.
   - Mỗi trận bắt đầu lại từ lượt 1.
   - Không đủ MP cho skill thì lượt đó tự đánh thường.
5. **Ưu tiên · khi HP/MP thấp**: hồi máu, bơm mana, hồi sinh. Bấm **+ Thêm điều kiện** (tối đa 5).
   - Mỗi điều kiện gồm: HP hoặc MP, ngưỡng %, việc làm (skill hoặc item).
   - Ví dụ: HP dưới 40% thì dùng thuốc hồi máu.
   - Đặt **0%** kèm item hoặc skill hồi sinh để tự hồi sinh khi chết.
   - Tích **Team** để xét cả đồng đội.
   - Ưu tiên luôn được xét trước Xoay vòng.
6. **Chỉ phòng thủ (thay vòng xoay)**: chỉ phòng thủ, vẫn dùng các điều kiện Ưu tiên.
7. **Hiện mọi level skill**: mặc định chỉ hiện level cao nhất của mỗi skill.

> **Lưu ý:** nếu để cả nhân vật lẫn pet chỉ phòng thủ, Daily sẽ bỏ qua các nhiệm vụ phải đánh.

## Sau trận

Cuối tab có các việc tự làm sau mỗi trận:

| Ô | Mặc định |
|---|---|
| Bơm đầy HP/MP nhân vật, pet | Tắt |
| Sửa đồ mỗi 50 trận | Bật |
| Pet uống Thủy Dược khi trung thành < 70 | Bật |
| Pet uống Thọ Mệnh Đan khi sinh mệnh < 2000 | Bật |
| Tự lên cấp tới cấp … (0: tắt) | Tắt |

Cạnh mỗi ô có nút làm ngay (**Bơm ngay**, **Sửa ngay**…).

## Bước 2: bật Auto attack

Bấm **Bật Auto attack**. Nút đổi thành **● Đang auto · Tắt**, bấm lần nữa để tắt.

- Ô **Bỏ animation** (tua siêu tốc) bỏ phần hoạt hình trận để đánh nhanh. Cần gói có tính năng Tua siêu tốc.
- Nút bị khoá kèm dòng "Chờ game vào map/trận" nghĩa là game chưa vào map.

## Bước 3: tìm quái (đánh quái tại chỗ)

1. Đi tới map muốn đánh: **Action › Move**, gõ tên map, bấm **Đi tới**. Hoặc tự đi trong game.
2. Đứng yên ở chỗ có quái, rồi bấm **Bật tìm quái** ở tab Auto. Nút đổi thành **● Đang tìm · Tắt**.
3. Tool gọi trận gặp quái liên tục ngay tại chỗ đứng.
   - Trong trận thì tạm ngưng, về map thì tìm tiếp.
   - Đang bay thì tool tự hạ cánh.

> **Quan trọng:** Tìm quái **không tự bật Auto attack**. Bật cả hai nút, nếu không các trận gặp quái phải đánh tay.

Tìm quái tự tắt khi:

- Đổi map, mất kết nối hoặc game vào lại.
- Bạn tự click di chuyển trong game.

Muốn tìm tiếp thì bấm lại.

Tìm quái không bật được khi:

- Đứng ở map an toàn.
- Đang đi theo tổ đội. Khi đó để trưởng nhóm tìm quái.
