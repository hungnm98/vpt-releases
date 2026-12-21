# 4. Group Boss tộc (tổ đội)

[← Daily](3-daily.md) · [Mục lục](README.md) · [Tiếp: Boss NL →](5-boss-nl.md)

Cần gói có tính năng **Boss tộc**. Chỉ người dẫn đội cần có tính năng này.

## Sự kiện trong game

Bảo Vệ Vô Ưu diễn ra từ **Thứ 2 đến Thứ 6, 19:00–20:00**, chỉ ở **kênh 3, 4, 5**.

- 19h, mỗi map tộc ra 10 Mìn Khủng Bố. Gỡ hết mìn thì map ra 10 Binh Sĩ Tiểu Đội Tập Kích.
- Mỗi con chết thì 12 phút sau hồi sinh ở chỗ cũ.
- Cứ 10 con chết thì ra 1 Tinh Anh.
- Lê Dương Bắc ra Hải Tặc cùng giờ (có Thủ Lĩnh Hải Tặc), được tính như boss tộc.

Có 6 map tộc: Bàn Địa, Liêu Vân, Linh Vũ, Huyền Lâm, Lưu Hỏa, Thiên Khung. Thêm Lê Dương Bắc là 7 map.

## Cách group chạy

- Cả group vào **một tổ đội** trên một kênh.
- **Chủ pt** cầm key và đi đánh theo thứ tự map. Các thành viên đi theo bằng phù nhóm và đánh cùng bằng Auto attack.
- Group dùng lịch sự kiện cố định: **T2–T6, 18:45–20:30**. Tới giờ tự vào game, lập tổ đội, đánh tới 20h, rồi tắt game lúc 20:30.

## Chuẩn bị

1. Cài **Auto** (skill) cho từng nhân vật: xem [trang Auto](2-auto.md).
2. Chủ pt có **phù nhóm cao cấp**. Chỉ trưởng nhóm dùng được phù nhóm.
   - Hết phù mà không bật tham số trả Kim phiếu thì không chuyển được cả nhóm.
   - Tool không bao giờ dùng vàng.
3. Menu boss trong game ghi "đề nghị nhóm 3 người". Nên chạy 3 người trở lên.

## Tạo group

1. Màn **Group**, bấm **+ Tạo group**, Kịch bản **Boss tộc (tổ đội)**.
   - Ô **Tự chạy theo lịch sự kiện** tích sẵn. Giờ chạy cố định theo sự kiện, không cần đặt giờ.

   ![Tạo group Boss tộc](img/group-boss-toc-chung.png)

2. Tab **Tham số**:

   ![Tham số Boss tộc](img/group-boss-toc-tham-so.png)

   | Tham số | Mặc định | Ý nghĩa |
   |---|---|---|
   | Chờ đủ team khi có người chết / lạc | Bật | Tắt thì chủ pt đánh tiếp, người đó được đưa về giữa hai trận |
   | Kênh (sự kiện ở kênh 3, 4, 5) | Kênh 3 | |
   | Lấy dữ liệu thăm dò từ Manager | Bật | Dùng dữ liệu của group Thăm dò boss tộc cùng kênh (bên dưới) |
   | Thứ tự map | 6 map tộc, Lê Dương Bắc cuối | Bấm ↑ ↓ hoặc kéo thả |
   | Thăm dò khi rảnh | Bật | Lượt đầu đi hết các map, sau đó đứng chờ con chưa rõ giờ |
   | Đánh Tinh Anh / Thủ Lĩnh Hải Tặc | Bật | |
   | Đánh Hải Tặc ở Lê Dương Bắc | Bật | |
   | Hết phù nhóm thì trả Kim phiếu để chuyển cả nhóm | Tắt | |
   | Đánh xong boss chờ cả nhóm bơm đầy HP/MP | Bật | Chờ tối đa 3 giây |

3. Tab **Nhân vật**: thêm các nhân vật, tích **Chủ pt (cầm key)** cho một người. Không tích thì người đầu tiên làm chủ pt.

   ![Nhân vật Boss tộc](img/group-boss-toc-nhan-vat.png)

4. Bấm **Lưu**. Group tự chạy theo lịch. Muốn chạy ngay thì bấm **▶ Chạy tất cả**.
   - Nút **⋯ › ⚡ Bật flash** mở sẵn game cho cả nhóm (đúng nhân vật, đúng kênh) trước giờ, để lúc bắt đầu nhanh hơn.

## Trong lúc chạy

- Tool kiểm cả nhóm mỗi 3 giây: rớt mạng, sai kênh, chết, lạc map, ra khỏi tổ đội… Ai bị thì được hồi sinh, đưa về và mời lại vào nhóm.
- Chủ pt không vào được game thì người khác cầm key thay ("★ Cầm key thay chủ pt"). Chủ pt về thì lấy lại key.
- 20h tool báo "Hết giờ sự kiện (20h).", cả nhóm đứng chờ tới 20:30 rồi group tắt game.
- Kết quả ghi ở thẻ group và màn Log ("Boss tộc: kết quả · …"): số trận, boss tộc, Hải Tặc, Tinh Anh, mìn, EXP từng người.

## Group Thăm dò boss tộc (không bắt buộc)

Dùng thêm vài account khác đứng sẵn ở các map tộc để báo cho group Boss tộc biết boss nào đang sống, chết lúc nào. Nhờ vậy chủ pt không phải tự đi dò.

- Kịch bản **Thăm dò boss tộc**. Mỗi nhân vật đứng yên ở một map.
- Tab **Nhân vật**: chọn **Map thăm dò** và **Kênh** (mặc định "Tự chia") cho từng nhân vật.
- Tham số:
  - **Kênh thăm dò**: các kênh được chia.
  - **Dừng lúc 20h**.
  - **Gỡ mìn lúc 19h, để lại 1 quả**.
- Phải **cùng server, cùng kênh** với group Boss tộc thì dữ liệu mới dùng được.
- Group này không có lịch sự kiện: bấm chạy trước 19h, hoặc đặt lịch tay ở tab Chung.

![Tham số Thăm dò boss tộc](img/group-tham-do-boss-toc-tham-so.png)

## Tab Events › Boss tộc của account

![Tab Boss tộc](img/panel-boss-toc.png)

- Dùng để chạy tay một account, hoặc xem dữ liệu boss từng map (biết bao nhiêu con, còn sống bao nhiêu).
- Khi chạy qua group, các tham số group được dùng thay cho các ô ở tab này.
- Nút **Xóa dữ liệu hôm nay** xoá dữ liệu boss đã ghi.
