# 5. Group Boss NL (tổ đội)

[← Boss tộc](4-boss-toc.md) · [Mục lục](README.md)

Cần gói có tính năng **Boss NL**. Chỉ người cầm Key cần có.

Số màu đỏ trên mỗi ảnh khớp với số của từng bước bên dưới.

## Sự kiện trong game: Ác Linh Hiện Thế

Diễn ra **Thứ 7 15:00–16:00** và **Thứ 7 + Chủ nhật 19:00–20:00**, chỉ ở **kênh 3–5**. Thưởng EXP và nguyên liệu.

| Map | Boss | Điều kiện |
|---|---|---|
| **Cổ Đạo** (map 42) | Thiên Niên Nữ Yêu, Thiên Niên Hung Linh, Lão Quái Bạch Cốt, Chướng Thi Vương | Tổ đội từ 2 người, **cả đội cấp 70+** |
| **Hư Không Mạc** (map 14) | Hung Linh, Nữ Yêu, Ma Đói, Tham Tài Quỷ | Tổ đội từ 2 người, cấp 50+. Một số boss đòi **nộp vật phẩm** |

- Mỗi map có 12 con. Mỗi con sống lại 7 phút sau khi chết.
- Cổ Đạo và Hư Không Mạc là **map PK**. Tool đứng chờ ở chỗ người khác không click PK được.
  - Ai bị kẹt trong trận PK quá 3 phút thì cả nhóm vào lại game rồi đánh tiếp.

## Group làm gì

- Tới giờ, group tự mở game cho cả nhóm, vào đúng kênh, lập **một tổ đội**.
- Người cầm **Key** dẫn nhóm đi đánh và nộp vật phẩm cho boss Hư Không Mạc.
- Các thành viên tự đánh cùng bằng Auto attack.
- Cần **ít nhất 2 tài khoản**.

## Chuẩn bị

1. Cài **Auto** cho **từng nhân vật**: xem [trang Auto](2-auto.md).
2. Người cầm Key mang **phù nhóm cao cấp**.
3. Đánh Hư Không Mạc thì người cầm Key mang sẵn vật phẩm để nộp.
   - Kiểm tra ở tab **Events › Boss NL** của người đó (cuối trang này).

## Bước 1: tạo group

Màn **Group** › **+ Tạo group**. Tab **Chung**:

![Boss NL: Chung](img/gn-boss-nl-chung.png)

1. **Kịch bản**: gõ `Boss NL` rồi chọn **Boss NL (tổ đội)**.
2. **Tự chạy theo lịch sự kiện**: tích sẵn.
3. Dòng **Lịch sự kiện**: T7 14:50–16:05, T7 + CN 18:50–20:05. Cố định, không cần đặt giờ.

## Bước 2: tham số

Tab **Tham số**:

![Boss NL: Tham số](img/gn-boss-nl-tham-so.png)

1. **Map** đánh:
   - **Cổ Đạo · cả đội cấp 70+** (mặc định): không cần vật phẩm.
   - **Hư Không Mạc · cấp 50+ · nộp vật phẩm**: cho đội cấp thấp hơn.
   - **Cả 2 map · ưu tiên Cổ Đạo · phù nhóm**: Cổ Đạo hết boss thì sang Hư Không Mạc.
2. **Kênh**: kênh 3, 4 hoặc 5. Mặc định Kênh 3.
3. **Dùng phù nhóm**: người cầm Key kéo cả nhóm đi. Nên để tích.
4. **Dùng Sách Tăng 3 Lần EXP**: tích nếu muốn dùng sách EXP trong giờ sự kiện. Có ô Sách 1.5 lần bên cạnh; tích cả hai thì dùng x3 trước.

Các ô khác:

| Ô | Mặc định | Ý nghĩa |
|---|---|---|
| Chờ đủ team khi có người chết / lạc | Bật | |
| Hết phù nhóm thì trả Kim phiếu để chuyển cả nhóm | Tắt | Không bao giờ dùng vàng |
| Chạy bộ | Tắt | Không dùng phù |
| Cả 2 map: mua Tiêu Diêu Phù Cao Cấp (1 giờ), 120 Kim phiếu | Tắt | Chỉ khi chọn Cả 2 map mà Key chưa có phù |

## Bước 3: chọn nhân vật, chọn người cầm Key

Tab **Nhân vật**: **+ Thêm nhân vật**, tích ít nhất 2 nhân vật.

![Boss NL: Nhân vật](img/gn-boss-nl-nhan-vat.png)

1. Cột **Key**.
2. Tích ô của **một** người cầm Key: người có phù nhóm và vật phẩm để nộp.
   - Không tích ai thì người đầu tiên cầm Key.

Bấm **Lưu**.

## Bước 4: chạy

- Để **⏰ Lịch: bật**: tới giờ group tự chạy. Manager phải đang mở.
- Hoặc bấm **▶ Chạy tất cả** trong giờ sự kiện.
- Có người dưới cấp 70 thì log cảnh báo, vì boss Cổ Đạo không cho cả nhóm đánh.
- Hết giờ thì group dừng. Kết quả ở thẻ group và màn **Log** ("Boss NL: kết quả · …"): số trận, boss hạ, số lần bị PK, EXP từng người.

## Tab Events › Boss NL của tài khoản

![Tab Boss NL](img/p2-boss-nl.png)

1. Tab **Events › Boss NL**.
2. Mỗi dòng là một cách chạy (Cổ Đạo, Hư Không Mạc, Cả 2 map). Nút **▶ Chạy** để chạy tay.
   - Chạy tay phải đang ở trong tổ đội 2 người trở lên và bấm ở **trưởng nhóm**.
3. **Hư Không Mạc: boss nào cần gì · số đang có trong túi**: xem người cầm Key có đủ đồ nộp không.
   - Số **xanh**: đủ kể cả khi bị đòi nhiều nhất.
   - Số **vàng**: chỉ đủ khi bị đòi ít.
   - Số **đỏ**: không đủ. Thiếu đồ thì tool bỏ qua con đó.

Khi chạy qua group, **tham số của group** (map, phù nhóm…) được dùng thay cho các ô ở tab này.
