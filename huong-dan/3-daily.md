# 3. Daily: nhiệm vụ hằng ngày

[← Auto](2-auto.md) · [Mục lục](README.md) · [Tiếp: Boss tộc →](4-boss-toc.md)

Có hai cách chạy Daily:

- **Một account**: tab **Tools › Daily** trong Bảng điều khiển, bấm **▶ Chạy tất cả**.
- **Nhiều account theo giờ**: group **Daily cá nhân** (mỗi account tự làm Daily của mình) hoặc **Daily tổ đội** (cả nhóm vào một tổ đội làm chung).

## Chuẩn bị (làm một lần cho mỗi nhân vật)

1. **Auto**: cài skill như ở [trang Auto](2-auto.md). Daily tự bật Auto attack khi vào trận nhiệm vụ.
   - Cả nhân vật lẫn pet để Phòng thủ thì Daily bỏ qua mọi việc phải đánh.
2. **Action › Tự Mua Đồ**: danh sách thuốc HP/MP, Thủy Dược, Kẹp Bắt Thú… cần mua cho đủ.
   - Danh sách trống thì Daily không mua gì.
3. **Action › Dọn**: các bước dọn túi muốn bật.
4. **Tools › Phụ Bản**: tích các phụ bản muốn làm và cách làm (Sách tự động / Đi tay).
   - Không tích gì thì hai dòng Phụ Bản của Daily không làm gì.

## Chạy Daily cho một account

Mở **Bảng điều khiển › Tools › Daily**.

![Tab Daily](img/panel-daily.png)

1. Tích các việc muốn làm. Rê chuột lên tên việc để xem việc đó làm gì.
2. Bấm **▶ Chạy tất cả**. Tool làm lần lượt từ trên xuống. Việc nào kẹt thì ghi lý do rồi sang việc kế.
3. Muốn làm riêng một việc thì bấm **▶ Chạy** ở dòng đó.

Màu của dòng:

| Màu | Nghĩa |
|---|---|
| Xanh dương | Đang chạy |
| Xanh lá mờ, có ✓ | Hôm nay đã xong |
| Đỏ, có ! | Lần trước bị kẹt |

Các việc tích sẵn (mặc định):

| Việc | Ghi chú |
|---|---|
| Dọn túi & mua đồ cơ bản | Làm lại sau mỗi việc để luôn đủ đồ |
| Trị An, Trừ Ma | Ở map 9 |
| Phụ Bản · Sách | Bắt đầu các phụ bản Sách tự động rồi đi tiếp, server tự làm |
| Rèn Luyện Pet, Thần Tu | Cấp 50+ |
| Tu Hành | Cấp 70+ |
| Gia Tộc | 10 nhiệm vụ, kẹt thì huỷ nhận cái khác |
| Thẻ Bài Pha Lê | Cấp 80+. Dưới 80 thì dòng bị ẩn |
| Chế Mật Bảo, Không Gian Điêu Khắc, Khác (Chân Hồn · Mệnh Hồn · Quà VIP), Đổi Huy Chương Chiến Tích | |
| Năng Lượng Tự Nhiên | Cấp 70+. Dưới 70 thì dòng bị ẩn |
| Câu cá, Hái thuốc, Trồng cây | Nhiệm vụ kỹ năng sống |
| Phụ Bản · Đi tay | Chạy cuối: nhận thưởng phụ bản Sách, đi tay phụ bản, Vô Danh Động sau cùng |

Không tích sẵn:

- **Bang Hội**: cần có bang và đứng ở kênh 2.
- **Treo thưởng**.

Tuỳ chọn khác dưới danh sách:

- **Chết thì hồi sinh rồi làm tiếp, tối đa [5] lần mỗi nhiệm vụ**.
  - 0: không giới hạn.
  - Số âm: chết là dừng luôn.
- **Sau khi xong Daily**: việc làm tiếp khi Daily xong.
  - Không làm gì (mặc định).
  - Treo câu cá, Treo hái thuốc, Treo trồng cây.
  - Bắt pet.

## Group Daily cá nhân (nhiều account, mỗi account làm riêng)

Group này chạy **đúng các ô đã tích ở tab Daily của từng account**. Vì vậy hãy cài tab Daily của từng account trước.

1. Màn **Group**, bấm **+ Tạo group**.
2. Tab **Chung**:
   - Chọn **Server** (chỉ account cùng server mới vào chung group).
   - **Kịch bản**: gõ "Daily", chọn **Daily cá nhân**.
   - Đặt **Tên**.

   ![Tạo group Daily cá nhân](img/group-daily-ca-nhan-chung.png)

3. **Cách chạy**: tích **Theo lịch: tự chạy**, chọn khung giờ Từ–Đến (mặc định 01:00–04:00) và các thứ trong tuần.
   - Không tích thứ nào là chạy hằng ngày.
   - Giờ luôn tính theo giờ Việt Nam.
4. Tab **Tham số**:

   ![Tham số Daily cá nhân](img/group-daily-ca-nhan-tham-so.png)

   | Tham số | Mặc định |
   |---|---|
   | Xong Daily thì tắt game account đó, xong hết thì group dừng | Bật |
   | Kênh vào game | Kênh 2 |
   | Qua ngày mới thì làm lại Daily (chỉ khi không tắt game) | Bật |
   | Bị văng / không vào được game: chờ … phút rồi vào lại | 5 |
   | Bắt buộc: đá phiên đang online nơi khác | Bật |

5. Tab **Nhân vật**: bấm **+ Thêm nhân vật**, tìm và tích các nhân vật.
6. Bấm **Lưu**.
7. Trên thẻ group:
   - **▶ Chạy tất cả** để chạy ngay. Bấm tay thì tự dừng sau 3 tiếng.
   - Hoặc bật **⏰ Lịch** để tới giờ tự chạy.

Lưu ý:

- Trong lúc chạy, Trang viên & Đấu pet luôn bật.
- Hậu Daily để "Số phút" là -1 (treo không giới hạn) thì account treo tới hết khung giờ, không nhường máy cho group khác.

## Group Daily tổ đội (cả nhóm đánh chung)

Cả group vào **một tổ đội trên một kênh** (tối đa 5 người, tập trung ở map 9). Chủ pt nhận, làm và trả nhiệm vụ, các thành viên đi theo đánh cùng.

Daily tổ đội chỉ làm các việc sau:

- Thần Tu.
- Trừ Ma.
- Sổ Tay Ma Thú.
- Các phụ bản tổ đội (Mê Huyễn Động, Kho Báu Đại Mạc, Lục Tiên Cảnh: mặc định tắt, tốn bạc mỗi người).

Muốn làm cả các việc khác thì tích **Xong Daily tổ đội: mỗi account chạy Daily hằng ngày**. Mỗi account sẽ chạy tiếp tab Daily của nó; việc đã làm trong tổ đội được tính là xong.

1. **+ Tạo group**, Kịch bản **Daily tổ đội**. Lịch mặc định 04:00, xong việc thì tự kết thúc.

   ![Tạo group Daily tổ đội](img/group-daily-to-doi-chung.png)

2. Tab **Tham số**: thứ tự việc (kéo thả), bật / tắt từng việc, đưa bạc cho thành viên, dọn túi, mua đồ, gom đồ, kênh.

   ![Tham số Daily tổ đội](img/group-daily-to-doi-tham-so.png)

3. Tab **Nhân vật**: thêm các nhân vật. Tích **Chủ pt (cầm key)** cho một người; không tích thì người đầu tiên làm chủ pt.
   - Có thể tích **Acc gom đồ** cho người nhận đồ gom.

   ![Nhân vật Daily tổ đội](img/group-daily-to-doi-nhan-vat.png)

4. **Lưu**, rồi **▶ Chạy tất cả** hoặc bật **⏰ Lịch**.

Trong lúc chạy:

- Ai rớt mạng, chết hoặc lạc thì tool tự đưa về nhóm.
- Một việc lỗi 3 lần thì bỏ qua.
- Việc đã làm hôm nay không làm lại.
- Xong thì log ghi "Daily tổ đội: kết quả …" (EXP từng người, Kết Tinh…) và tool đóng game.

## Xem tiến độ

- Thẻ group hiện mỗi account đang làm gì.
- Bấm tên group để mở panel group (thành viên, lịch sử). Nút **⋯ › Lịch sử chạy** cũng mở lịch sử.
- Màn **Log**: lọc theo account để xem lỗi.
- Mở Bảng điều khiển của account để xem trực tiếp tab Daily.

Một account chỉ chạy trong một group tại một lúc. Khi account đang chạy group, các nút bấm tay của nó bị khoá.
