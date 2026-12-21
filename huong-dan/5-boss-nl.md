# 5. Group Boss NL (tổ đội)

[← Boss tộc](4-boss-toc.md) · [Mục lục](README.md)

Cần gói có tính năng **Boss NL**. Chỉ người dẫn đội cần có tính năng này.

## Sự kiện trong game: Ác Linh Hiện Thế

Diễn ra **Thứ 7 15:00–16:00**, và **Thứ 7 + Chủ nhật 19:00–20:00**, chỉ ở **kênh 3–5**. Thưởng EXP và nguyên liệu.

| Map | Boss | Điều kiện |
|---|---|---|
| **Cổ Đạo** (map 42) | Thiên Niên Nữ Yêu, Thiên Niên Hung Linh, Lão Quái Bạch Cốt, Chướng Thi Vương | Tổ đội từ 2 người, **cả đội cấp 70+** |
| **Hư Không Mạc** (map 14) | Hung Linh, Nữ Yêu, Ma Đói, Tham Tài Quỷ | Tổ đội từ 2 người, cấp 50+. Một số boss đòi **nộp vật phẩm** |

Mỗi map có 12 con. Mỗi con hồi sinh 7 phút sau khi chết.

Vật phẩm boss Hư Không Mạc đòi:

| Boss | Đòi nộp |
|---|---|
| Nữ Yêu | 1–3 cái: Lệnh Bài Treo Thưởng, Ngũ Sắc Thần Thạch, Tiên Hoa hoặc Nội Đơn Phi Điểu |
| Ma Đói | 2–6 món ăn: Khoai Tây Chiên, Hamburger, Sushi, Nem… |
| Tham Tài Quỷ | 1–3 đồng tiền cổ |

Vật phẩm lấy từ túi của người cầm **Key**. Thiếu thì tool bỏ qua con đó.

Cổ Đạo và Hư Không Mạc là **map PK**.

- Tool đứng chờ ở chỗ người khác không click PK được.
- Ai bị kẹt trong trận PK quá 3 phút thì cả nhóm tắt game, vào lại, tập trung rồi đánh tiếp.

## Cách group chạy

- Cả group vào một tổ đội. Người cầm **Key** chạy Boss NL và nộp vật phẩm, các thành viên đánh cùng bằng Auto attack.
- Cần **ít nhất 2 account**.
- Lịch sự kiện cố định: **T7 14:50–16:05**, và **T7 + CN 18:50–20:05**.

## Chuẩn bị

1. Cài **Auto** (skill) cho từng nhân vật: xem [trang Auto](2-auto.md).
2. Người cầm Key có **phù nhóm cao cấp** để kéo cả nhóm đi.
3. Đánh Hư Không Mạc thì cho Key mang sẵn vật phẩm.
   - Tab **Events › Boss NL** của Key có bảng "boss nào cần gì · số đang có trong túi".
   - Xanh: đủ cả khi bị đòi nhiều nhất. Vàng: chỉ đủ khi bị đòi ít. Đỏ: không đủ.

![Tab Boss NL](img/panel-boss-nl.png)

## Tạo group

1. Màn **Group**, bấm **+ Tạo group**, Kịch bản **Boss NL (tổ đội)**.
   - Ô **Tự chạy theo lịch sự kiện** tích sẵn.

   ![Tạo group Boss NL](img/group-boss-nl-chung.png)

2. Tab **Tham số**:

   ![Tham số Boss NL](img/group-boss-nl-tham-so.png)

   | Tham số | Mặc định | Ý nghĩa |
   |---|---|---|
   | Kênh (boss chỉ ra ở kênh 3–5) | Kênh 3 | |
   | Chờ đủ team khi có người chết / lạc | Bật | |
   | Map | Cổ Đạo · cả đội cấp 70+ | Hoặc: Hư Không Mạc · cấp 50+ · nộp vật phẩm; Cả 2 map · ưu tiên Cổ Đạo · phù nhóm |
   | Dùng phù nhóm | Bật | "Cả 2 map" luôn dùng phù nhóm |
   | Hết phù nhóm thì trả Kim phiếu để chuyển cả nhóm | Tắt | Không bao giờ dùng vàng |
   | Chạy bộ (không dùng phù) | Tắt | |
   | Cả 2 map: Key chưa có phù nhóm theo giờ thì mua Tiêu Diêu Phù Cao Cấp (1 giờ), 120 Kim phiếu | Tắt | |
   | Dùng Sách Tăng 3 Lần EXP / 1.5 Lần EXP | Tắt | Chỉ dùng trong giờ sự kiện, ưu tiên x3 |

3. Tab **Nhân vật**: thêm ít nhất 2 nhân vật, tích **Key** cho một người. Không tích thì người đầu tiên cầm Key.

   ![Nhân vật Boss NL](img/group-boss-nl-nhan-vat.png)

4. Bấm **Lưu**. Group tự chạy theo lịch. Muốn chạy ngay thì bấm **▶ Chạy tất cả**.

## Trong lúc chạy

- Như Boss tộc: tool tự đưa người chết, lạc hoặc rớt mạng về nhóm.
- Có người dưới cấp 70 thì log cảnh báo, vì boss Cổ Đạo không cho cả nhóm đánh.
- Hết giờ sự kiện thì lượt kết thúc. Kết quả ghi ở thẻ group và màn Log ("Boss NL: kết quả · …"): số trận, boss hạ, số lần bị PK, EXP từng người.
