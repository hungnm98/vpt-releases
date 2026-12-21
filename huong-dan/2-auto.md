# 2. Auto: cài skill, đánh tự động, tìm quái

[← Bắt đầu](1-bat-dau.md) · [Mục lục](README.md) · [Tiếp: Daily →](3-daily.md)

Auto quyết định nhân vật và pet dùng chiêu gì trong trận. **Mọi tính năng đánh của tool (Daily, Boss tộc, Boss NL, tìm quái…) đều dùng cài đặt này**, nên hãy cài Auto trước tiên.

- Cài đặt lưu **riêng cho từng nhân vật**.
- Chỉ cần cài một lần. Lần sau vào game vẫn giữ nguyên.

Trước khi làm: vào game (▶ Chơi), đứng trên map, mở **Bảng điều khiển › Auto**.

Số màu đỏ trên mỗi ảnh khớp với số của từng bước bên dưới.

## Bước 1: mở tab Auto, đọc skill

![Tab Auto](img/a1-auto.png)

1. Bấm **↻** (Đọc skill / item). Tool đọc các skill và vật phẩm của nhân vật để hiện trong danh sách chọn.
   - Học skill mới hoặc mua thuốc mới thì bấm ↻ lại.
2. **Nhân vật**: đang sửa cài đặt cho nhân vật.
3. **Pet**: bấm để sửa cài đặt cho pet đang xuất chiến.
   - Chưa có pet xuất chiến thì cho pet ra trận trong game rồi bấm ↻.
   - Mỗi pet có cài đặt riêng.
4. **Đánh con**: chọn quái để đánh. Mặc định **Máu ít nhất** (đánh con sắp chết trước), nên để nguyên.
5. **Bật Auto attack**: bật đánh tự động (bước 5).
6. **Bật tìm quái**: tự gọi trận đánh quái tại chỗ (bước 7).

## Bước 2: chọn chiêu đánh (Xoay vòng)

Kéo xuống mục **Xoay vòng**:

![Xoay vòng](img/a2-xoay-vong.png)

Xoay vòng là thứ tự chiêu đánh mỗi lượt trong trận.

1. Mục **Xoay vòng**.
2. Mỗi dòng là một lượt. Bấm vào ô để chọn chiêu: skill, **Đánh thường** hoặc **Phòng thủ**.
3. **+ Thêm lượt**: thêm lượt (tối đa 5). Bấm **✕** ở cuối dòng để bỏ lượt.

Cách xoay:

- Lượt 1 dùng chiêu dòng 1, lượt 2 dùng dòng 2… hết thì quay lại dòng 1.
- Mỗi trận bắt đầu lại từ dòng 1.
- Không đủ MP cho skill thì lượt đó tự **Đánh thường**.

Ví dụ cho người mới:

- Dòng 1: skill đánh mạnh nhất.
- Dòng 2: skill đánh thứ hai.
- Dòng 3: Đánh thường.

> Đừng để toàn **Phòng thủ** cho cả nhân vật lẫn pet: Daily sẽ bỏ qua các nhiệm vụ phải đánh.

## Bước 3: hồi máu, hồi sinh (Ưu tiên)

Mục **Ưu tiên · khi HP/MP nhân vật thấp**. Ưu tiên luôn được xét **trước** Xoay vòng: khi máu hoặc mana thấp, tool dùng chiêu ở đây thay vì đánh.

![Ưu tiên](img/a3-uu-tien.png)

Mỗi dòng là một điều kiện:

1. **HP** hoặc **MP**: xét máu hay mana.
2. **Ngưỡng %**: dưới mức này thì dùng.
   - Ví dụ 70: máu dưới 70% thì hồi.
   - Đặt **0** nghĩa là "đã chết": dùng kèm skill hoặc vật phẩm hồi sinh để tự hồi sinh.
3. **Team**: tích thì xét cả đồng đội, cứu ai thấp máu nhất.
4. **Dùng gì**: skill hồi máu, hoặc vật phẩm (ghi `Item · tên`, ví dụ thuốc HP, Pháp Lực Đơn).
5. **+ Thêm điều kiện**: thêm dòng (tối đa 5). Bấm **✕** để bỏ dòng.

Mục **Ưu tiên · khi HP/MP pet thấp** ở ngay dưới, cài giống vậy: nhân vật dùng skill hoặc vật phẩm lên pet.

Ví dụ cho người mới:

- HP · 0 · tích Team · skill hồi sinh: tự hồi sinh mình và đồng đội.
- HP · 50 · Item thuốc HP: máu dưới 50% thì uống thuốc.
- MP · 30 · Item Pháp Lực Đơn: mana dưới 30% thì hồi mana.

## Bước 4: việc làm sau mỗi trận

Cuối tab là mục **Sau trận**:

![Sau trận](img/a4-sau-tran.png)

1. **Bơm đầy**: sau trận bơm đầy HP/MP cho nhân vật và pet. Tích các ô HP, MP muốn bơm.
2. **Sửa đồ mỗi 50 trận**: tự sửa trang bị.
3. **Pet uống Thủy Dược khi trung thành < 70**: giữ pet không bỏ đi.
4. **Pet uống Thọ Mệnh Đan khi sinh mệnh < 2000**.
5. **Tự lên cấp tới cấp …**: tự bấm lên cấp. 0 là tắt.

Mỗi dòng có nút làm ngay (**Bơm ngay**, **Sửa ngay**, **Uống ngay**, **Lên ngay**).

## Bước 5: bật Auto attack

Bấm **Bật Auto attack** (số 5 ở ảnh bước 1).

- Nút đổi thành **● Đang auto · Tắt**. Bấm lần nữa để tắt.
- Ô **Bỏ animation** bỏ phần hoạt hình trận để đánh nhanh hơn. Cần gói có Tua siêu tốc; nếu ô bị mờ là gói chưa có.

Daily, Boss tộc, Boss NL tự bật Auto attack khi cần. Bạn chỉ phải tự bật khi tự đi đánh quái.

## Bước 6: đi tới map muốn đánh

Mở **Action › Move**:

![Di chuyển](img/a5-move.png)

1. Tab **Action**.
2. Tab con **Move**.
3. Gõ tên map (hoặc số map) vào ô **Map**, chọn trong danh sách hiện ra.
4. Bấm **Đi tới**. Tool tự dùng phù truyền tống nếu có, không có thì đi cổng hoặc NPC.

Bạn cũng có thể tự đi trong game.

## Bước 7: tìm quái (đánh quái tại chỗ)

1. Đứng yên ở chỗ có quái.
2. Bấm **Bật tìm quái** (số 6 ở ảnh bước 1). Nút đổi thành **● Đang tìm · Tắt**.
3. Tool gọi trận gặp quái liên tục ngay tại chỗ đứng.
   - Trong trận thì tạm ngưng, về map thì tìm tiếp.
   - Đang bay thì tool tự hạ cánh.

> **Nhớ bật cả Auto attack.** Tìm quái không tự bật Auto attack, nếu quên thì các trận gặp quái phải đánh tay.

Tìm quái tự tắt khi:

- Đổi map, mất kết nối hoặc game vào lại.
- Bạn tự click di chuyển trong game.

Muốn tìm tiếp thì bấm lại.

Tìm quái không bật được khi:

- Đứng ở map an toàn (thành).
- Đang đi theo tổ đội. Khi đó để trưởng nhóm bật.

Tiếp theo: [chạy Daily →](3-daily.md)
