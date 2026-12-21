# 1. Bắt đầu

[← Mục lục](README.md) · [Tiếp: Auto →](2-auto.md)

Trang này hướng dẫn từ lúc cài xong tới lúc nhân vật vào game và bạn mở được Bảng điều khiển của nó.

Số màu đỏ trên mỗi ảnh khớp với số của từng bước bên dưới.

## Bước 1: mở VPT và đăng nhập

1. Mở app **VPT** (biểu tượng trên Desktop hoặc menu Start).
2. Đăng nhập bằng **tài khoản tool** admin cấp cho bạn. Đây không phải tài khoản game.
3. Đăng nhập xong sẽ thấy màn **Account**, như ảnh ở bước 2.

Thanh trên cùng có 5 màn:

| Màn | Dùng để |
|---|---|
| **Account** | Danh sách tài khoản game. Vào game, dừng game, mở Bảng điều khiển |
| **Group** | Cho nhiều tài khoản cùng chạy một việc (Daily, Boss tộc, Boss NL…), có thể hẹn giờ |
| **Proxy** | Proxy cho tài khoản. Không bắt buộc, người mới bỏ qua |
| **Data** | Dữ liệu game tool đã đọc. Người mới bỏ qua |
| **Log** | Cảnh báo và lỗi. Mở màn này khi có gì không chạy |

## Bước 2: màn Account

![Màn Account](img/b1-accounts.png)

| Số | Là gì | Dùng khi nào |
|---|---|---|
| **1** | **+ Thêm account** | Thêm tài khoản game mới (bước 3) |
| **2** | **▶ Chơi** | Mở game của tài khoản đó. Tool tự chọn kênh và nhân vật |
| **3** | Cột **Đang làm gì** | Xem tài khoản đang làm gì: đang vào game, trên map, đang chạy Daily… |
| **4** | **■ Dừng game** | Tắt game của tài khoản. Nút này thay chỗ nút ▶ Chơi khi game đang mở |
| **5** | **Bảng điều khiển** | Mở phần cài đặt và điều khiển của tài khoản (bước 5). Chỉ bấm được khi game đang mở |

## Bước 3: thêm tài khoản game

Bấm **+ Thêm account** (số 1 ở ảnh trên). Hộp thoại sau hiện ra:

![Thêm account](img/b2-add-account.png)

1. **Tên**: đặt tên gì cũng được, để bạn dễ nhận ra tài khoản. Ví dụ `acc chính`, `clone 1`.
2. **Link đăng nhập**: dán link vào game của tài khoản.
   - Link có dạng `https://…/s/<server>/GameLoaders.swf?user=…`.
   - Tool đọc server và tài khoản từ link này.
   - Chưa biết lấy link ở đâu thì hỏi admin.
3. **Kênh**: kênh sẽ vào.
   - Mặc định **Ít người nhất**, nên để nguyên.
   - Có thể chọn **Kênh lần trước** hoặc một kênh cố định.
4. **Nhân vật**: nhân vật sẽ vào.
   - Lần đầu chỉ có **Nhân vật đầu tiên**.
   - Sau lần chơi đầu, danh sách có đủ các nhân vật để chọn.
5. Bấm **Lưu**.

Mục **Tuỳ chọn khác** (mã PIN, proxy) có thể bỏ qua.

- **Mã PIN** mặc định là `123456`. Nếu PIN game của bạn khác thì sửa ở đây.
- Tool chỉ dùng PIN khi lên cấp và khi phải trả bằng bạc.
- Tool không bao giờ tự tiêu vàng.

## Bước 4: vào game

1. Bấm **▶ Chơi** (số 2 ở ảnh bước 2). Một cửa sổ game mở ra, tool tự đăng nhập, chọn kênh và nhân vật.
2. Chờ tới khi cột **Đang làm gì** không còn ghi "Đang vào game" (khoảng 30 giây tới 1 phút).
3. Cửa sổ game có thể thu nhỏ, tool vẫn chạy bình thường.

> Nút ▶ Chơi bị mờ?
>
> - Ghi "Account chưa có link đăng nhập": sửa tài khoản để thêm link.
> - Ghi "Đang chạy trong group…": tài khoản đang được một group dùng, dừng group đó trước.

## Bước 5: Bảng điều khiển

Bấm **Bảng điều khiển** (số 5 ở ảnh bước 2). Mọi cài đặt cho nhân vật nằm ở đây.

![Các tab của Bảng điều khiển](img/b3-panel-tabs.png)

| Số | Tab | Có gì |
|---|---|---|
| **1** | **Phiên** | Tự vào game: chọn kênh, chọn nhân vật |
| **2** | **Action** | Di chuyển (Move), Tự Mua Đồ, Dọn túi, Tổ đội, Cài đặt |
| **3** | **Auto** | Cài skill, Auto attack, Tìm quái. Xem [trang Auto](2-auto.md) |
| **4** | **Nhiệm vụ** | Auto nhiệm vụ, Trừ Ma, Tu Hành… |
| **5** | **Tools** | **Daily**, Phụ Bản, TBD, Bắt pet, Đổi NL… |
| **6** | **Events** | Boss tộc, Boss NL, Đố vui, Võ Đài… Chỉ hiện các tab gói của bạn có |

- Tab nào đang chạy việc gì có dấu **●** xanh trước tên (ví dụ **● Loop** trong ảnh).
- Đóng Bảng điều khiển **không** dừng việc đang chạy. Bảng chỉ để xem và bấm, tool vẫn chạy nền.

Tiếp theo: [cài Auto để nhân vật tự đánh →](2-auto.md)
