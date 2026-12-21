# 4. Group Boss tộc (tổ đội)

[← Daily](3-daily.md) · [Mục lục](README.md) · [Tiếp: Boss NL →](5-boss-nl.md)

Cần gói có tính năng **Boss tộc**. Chỉ người làm chủ pt cần có.

Số màu đỏ trên mỗi ảnh khớp với số của từng bước bên dưới.

## Sự kiện trong game

Bảo Vệ Vô Ưu diễn ra **Thứ 2 đến Thứ 6, 19:00–20:00**, chỉ ở **kênh 3, 4, 5**.

- 19h, mỗi map tộc ra 10 Mìn Khủng Bố. Gỡ hết mìn thì map ra 10 Binh Sĩ Tiểu Đội Tập Kích.
- Mỗi con chết thì 12 phút sau hồi sinh ở chỗ cũ.
- Cứ 10 con chết thì ra 1 **Tinh Anh**.
- Lê Dương Bắc ra **Hải Tặc** cùng giờ, có Thủ Lĩnh Hải Tặc, được tính như boss tộc.

Có 7 map: 6 map tộc (Bàn Địa, Liêu Vân, Linh Vũ, Huyền Lâm, Lưu Hỏa, Thiên Khung) và Lê Dương Bắc.

## Group làm gì

- Tới giờ, group tự mở game cho cả nhóm, vào đúng kênh, lập **một tổ đội**.
- **Chủ pt** dẫn cả nhóm đi đánh lần lượt từng map, dùng phù nhóm để kéo mọi người theo.
- Các thành viên tự đánh cùng bằng Auto attack.
- 20h hết sự kiện, 20:30 group tắt game.

## Chuẩn bị

1. Cài **Auto** (chiêu đánh, hồi máu, hồi sinh) cho **từng nhân vật**: xem [trang Auto](2-auto.md).
2. Chủ pt mang **phù nhóm cao cấp**. Chỉ trưởng nhóm dùng được phù nhóm.
3. Nên đi **3 người trở lên**: menu boss trong game ghi "đề nghị nhóm 3 người".

## Bước 1: tạo group

Màn **Group** › **+ Tạo group**. Tab **Chung**:

![Boss tộc: Chung](img/gb-boss-toc-chung.png)

1. **Kịch bản**: gõ `Boss tộc` rồi chọn **Boss tộc (tổ đội)**.
2. **Tự chạy theo lịch sự kiện**: tích sẵn. Group tự chạy mỗi tối, không cần đặt giờ.
3. Dòng **Lịch sự kiện**: giờ chạy cố định theo sự kiện (T2–T6, 18:45–20:30). Không sửa được.

Nhớ chọn đúng **Server** ở ô bên trái.

## Bước 2: tham số

Tab **Tham số**:

![Boss tộc: Tham số](img/gb-boss-toc-tham-so.png)

1. **Kênh**: kênh sẽ đánh. Chỉ kênh 3, 4, 5 có sự kiện. Mặc định Kênh 3.
2. **Lấy dữ liệu thăm dò từ Manager**: dùng thông tin boss do group Thăm dò (bước 5) gửi về. Nên để tích.
3. **Thứ tự map**: map trên cùng đi trước. Kéo thả hoặc bấm ↑ ↓ để đổi.
4. **Hết phù nhóm thì trả Kim phiếu để chuyển cả nhóm**: mặc định tắt. Tool không bao giờ dùng vàng.

Các ô khác, nên để như mặc định:

| Ô | Mặc định | Ý nghĩa |
|---|---|---|
| Chờ đủ team khi có người chết / lạc | Bật | Có người chết hoặc lạc thì chờ đưa về rồi mới đánh tiếp. Tắt thì chủ pt đánh tiếp, người đó được đưa về giữa hai trận |
| Thăm dò khi rảnh | Bật | Lượt đầu đi hết các map, sau đó đứng chờ con chưa rõ giờ sống lại |
| Đánh Tinh Anh / Thủ Lĩnh Hải Tặc | Bật | |
| Đánh Hải Tặc ở Lê Dương Bắc | Bật | |
| Đánh xong boss chờ cả nhóm bơm đầy HP/MP | Bật | Chờ tối đa 3 giây |
| Bắt buộc | Bật | Tài khoản đang online ở máy khác thì đá ra để vào |

## Bước 3: chọn nhân vật, chọn chủ pt

Tab **Nhân vật**: **+ Thêm nhân vật**, tích các nhân vật đi đánh (tối đa 5).

![Boss tộc: Nhân vật](img/gb-boss-toc-nhan-vat.png)

1. Cột **Chủ pt (cầm key)**.
2. Tích ô của **một** người làm chủ pt: người mạnh nhất, có phù nhóm.
   - Không tích ai thì người đầu tiên làm chủ pt.

Bấm **Lưu**.

## Bước 4: chạy

- Để **⏰ Lịch: bật** trên thẻ group: tối T2–T6 group tự chạy. Manager phải đang mở.
- Muốn chạy ngay thì bấm **▶ Chạy tất cả** (chỉ có boss khi đang trong giờ sự kiện).
- **⋯ › ⚡ Bật flash**: mở sẵn game cho cả nhóm trước giờ, để 19h vào đánh nhanh hơn.

Trong lúc chạy:

- Tool kiểm cả nhóm mỗi 3 giây: ai rớt mạng, sai kênh, chết, lạc map hay ra khỏi tổ đội thì được hồi sinh, đưa về, mời lại.
- Chủ pt không vào được game thì người khác cầm key thay ("★ Cầm key thay chủ pt"). Chủ pt về thì lấy lại key.
- 20h tool báo "Hết giờ sự kiện (20h).". Cả nhóm đứng chờ tới 20:30 rồi group tắt game.
- Kết quả xem ở thẻ group và màn **Log** ("Boss tộc: kết quả · …"): số trận, boss tộc, Hải Tặc, Tinh Anh, mìn, EXP từng người.

## Bước 5 (không bắt buộc): group Thăm dò boss tộc

Dùng thêm vài tài khoản phụ đứng sẵn ở các map tộc để báo boss nào đang sống, chết lúc nào. Chủ pt không phải tự đi dò nên đánh được nhiều hơn.

Tạo group mới, kịch bản **Thăm dò boss tộc**.

- Group này **không** có lịch sự kiện: bấm chạy trước 19h, hoặc đặt khung giờ ở tab Chung.
- Phải **cùng server, cùng kênh** với group Boss tộc thì dữ liệu mới dùng được.

![Thăm dò: Tham số](img/gd-tham-do-tham-so.png)

1. **Kênh thăm dò**: các kênh sẽ đứng dò. Các nhân vật cùng map được chia lần lượt vào các kênh đã tích.
   - Muốn dò đúng kênh đang đánh thì chỉ tích kênh đó (ví dụ Kênh 3).
2. **Dừng lúc 20h (hết sự kiện)**.
3. **Gỡ mìn lúc 19h, để lại 1 quả**: map chưa ra boss thì gỡ bớt mìn, để lại một quả.

![Thăm dò: Nhân vật](img/gd-tham-do-nhan-vat.png)

1. Cột **Map thăm dò**: chọn map mỗi nhân vật đứng. Nên chia mỗi người một map khác nhau.
   - Cột **Kênh** để **Tự chia** là được.

## Tab Events › Boss tộc của tài khoản

![Tab Boss tộc](img/p1-boss-toc.png)

Dùng để chạy tay một tài khoản, hoặc xem tình hình boss từng map (biết bao nhiêu con, còn sống bao nhiêu).

1. Tab **Events › Boss tộc**.
2. **Cách đi**: phù nhóm, trả Kim phiếu khi hết phù, chạy bộ.
3. **Lấy từ Manager**: dùng dữ liệu của group Thăm dò.
4. **Xóa dữ liệu hôm nay**: xoá dữ liệu boss đã ghi.

Khi chạy qua group, **tham số của group** được dùng thay cho các ô ở tab này.
