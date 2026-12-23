# RustTrans

Ứng dụng máy tính giúp tải video từ link, tách phụ đề có sẵn trên hình, dịch, lồng tiếng và xuất video. Bước nhận dạng chữ và tạo giọng đọc chạy ngay trên máy của bạn. Có bản cho Windows và Ubuntu.

![Màn hình chỉnh sửa của RustTrans](docs/editor.webp)

*Ảnh chụp từ bản đang phát triển, có thể khác đôi chút so với bản bạn tải về. Ảnh nền: Josip Ivanković / Unsplash.*

## Tải về

| Hệ điều hành | Tệp tải |
| --- | --- |
| Windows 64-bit | [RustTransLauncher.exe](https://github.com/sowncns/RustTrans-Assets/releases/download/v0.2.5/RustTransLauncher.exe) |
| Ubuntu 26.04 x64 | [RustTransLauncher.AppImage](https://github.com/sowncns/RustTrans-Assets/releases/download/v0.2.5/RustTransLauncher.AppImage) |

Bản hiện tại là **0.2.5**. Xem các bản khác trong [Releases](https://github.com/sowncns/RustTrans-Assets/releases). Website và bảng giá: [rust.igourmet.io.vn](https://rust.igourmet.io.vn/).

## 🎥 Video hướng dẫn

Mỗi video dài 16 giây, có giọng đọc. Bấm vào hình để xem. Video quay trên bản đang phát triển nên vài nút có thể khác bản 0.2.5.

<table>
<tr>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-0.mp4"><img src="docs/anh/step-0.webp" alt="Tách phụ đề (OCR)"></a><br><b>▶ Tách phụ đề (OCR)</b></td>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-1.mp4"><img src="docs/anh/step-1.webp" alt="Dịch phụ đề"></a><br><b>▶ Dịch phụ đề</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-2.mp4"><img src="docs/anh/step-2.webp" alt="Lồng tiếng Việt"></a><br><b>▶ Lồng tiếng Việt</b></td>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-3.mp4"><img src="docs/anh/step-3.webp" alt="Kiểm tra và xuất video"></a><br><b>▶ Kiểm tra và xuất video</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-7.mp4"><img src="docs/anh/step-7.webp" alt="Tải video Bilibili"></a><br><b>▶ Tải video Bilibili</b></td>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-4.mp4"><img src="docs/anh/step-4.webp" alt="Phim bộ TikTok 🔜"></a><br><b>▶ Phim bộ TikTok 🔜</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-5.mp4"><img src="docs/anh/step-5.webp" alt="Đăng TikTok 🧪"></a><br><b>▶ Đăng TikTok 🧪</b></td>
<td width="50%" align="center"><a href="https://rust.igourmet.io.vn/demo-6.mp4"><img src="docs/anh/step-6.webp" alt="Đăng YouTube 🧪"></a><br><b>▶ Đăng YouTube 🧪</b></td>
</tr>
</table>

## Chức năng nổi bật

Các mục không ghi chú đã có trong bản 0.2.5.

> 🧪 **Thử nghiệm:** đã dùng được một phần, có thể gặp lỗi.
>
> 🔜 **Bản sau:** đã làm trong bản đang phát triển, chưa có trong bản 0.2.5.

### 🔗 Tải video từ link

Dán link là có video để làm, không cần tải bằng công cụ khác.

**Bilibili**

![Hướng dẫn: Tải video Bilibili](docs/huong-dan/bilibili.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-7.mp4)

- Nhận link `bilibili.com/video` và link rút gọn `b23.tv` của video công khai.
- Tải xong mở luôn trong trình chỉnh sửa, hoặc đưa thẳng vào hàng đợi **Tự động**.
- 🔜 Dán nhiều link một lần, mỗi dòng một link. Link trùng được tự bỏ qua.

**Phim bộ TikTok (Series Movie)** 🔜

![Hướng dẫn: Phim bộ TikTok 🔜](docs/huong-dan/phim-bo-tiktok.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-4.mp4)

- Dán link một tập bất kỳ, RustTrans lấy danh sách các tập của cả bộ.
- Chọn từng tập hoặc thêm tất cả vào hàng đợi OCR.
- Lấy bản có độ phân giải cao nhất mà tài khoản TikTok của bạn xem được.
- Vẽ vùng phụ đề trên một tập rồi áp dụng cho các tập còn lại.
- Tập nào tải lỗi thì bấm thêm lần nữa để thử lại các tập còn thiếu.
- TikTok có thể yêu cầu đăng nhập trong cửa sổ Chrome hoặc Edge riêng.

Chỉ tải nội dung bạn có quyền sử dụng.

### ⚡ Tự động xử lý hàng loạt

Thêm nhiều video, cài đặt một lần rồi bấm **Bắt đầu**. RustTrans tự chạy theo thứ tự:

**OCR → Dịch → Lồng tiếng → Xuất video**

![Màn hình Tự động với danh sách nhiều tập](docs/anh/tu-dong.webp)

*Giao diện của bản sắp tới, dùng tên video ví dụ. Bản 0.2.5 có bố cục khác.*

- Thêm video từ máy hoặc từ link Bilibili.
- Dùng chung một vùng phụ đề cho cả danh sách, hoặc vẽ vùng riêng cho từng video.
- Dùng chung logo, tiêu đề và bộ lọc màu cho mọi tập, hoặc đặt riêng cho từng tập.
- Khi một video bị lỗi, chọn bỏ qua để chạy tiếp hoặc dừng cả hàng đợi. Có nút **Thử lại mục lỗi**.
- Tạm dừng, dừng hẳn hoặc để chạy nền.
- Tự giảm số video chạy cùng lúc khi máy thiếu RAM.
- Xuất đủ các tập rồi tự nối thành một phim theo số thứ tự, vẫn giữ từng tệp riêng.
- 🔜 Bật hoặc tắt từng bước, ví dụ chỉ OCR và dịch để lấy SRT.
- 🔜 Tự tìm vùng phụ đề của từng video.
- 🔜 Lưu mẫu cài đặt để dùng lại.
- 🔜 Tạo báo cáo các câu có chữ lạ để bạn kiểm tra lại.

### 📤 Đăng YouTube và TikTok (🧪 thử nghiệm)

Đăng video ngay sau khi xuất, không cần mở trang tải lên của YouTube hay TikTok.

| | YouTube | TikTok |
| --- | --- | --- |
| Cách đăng | Tải lên kênh đã kết nối | Gửi bản nháp vào hộp thư, hoặc đăng trực tiếp nếu được cấp quyền |
| Nội dung | Tiêu đề, mô tả, hashtag, đối tượng người xem | Caption, quyền xem, bình luận, Duet, Stitch |
| Ảnh bìa | Chọn ảnh riêng | Chọn một khung hình trong video |
| Nhạc nền | Không có | Dùng nhạc trên máy và chỉnh âm lượng |
| Hẹn giờ | Tải lên trước ở chế độ riêng tư, YouTube tự công khai đúng giờ | 🔜 Phải để máy và RustTrans chạy đến giờ đăng |
| Tự đăng từ hàng đợi | 🔜 Tự tải lên hoặc hẹn giờ sau khi xuất từng video | Chưa có |

**Đăng YouTube**

![Hướng dẫn: Đăng YouTube 🧪](docs/huong-dan/dang-youtube.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-6.mp4)

**Đăng TikTok**

![Hướng dẫn: Đăng TikTok 🧪](docs/huong-dan/dang-tiktok.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-5.mp4)

Nếu mạng bị ngắt khi đang tải lên YouTube, bạn có thể tiếp tục phiên đang dở. Xem các hạn chế ở mục [Chức năng còn hoàn thiện](#chức-năng-còn-hoàn-thiện).

### 🔍 Tách phụ đề từ hình (OCR)

![Hướng dẫn: Tách phụ đề (OCR)](docs/huong-dan/ocr.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-0.mp4)

- Đọc chữ tiếng Trung, Nhật, Việt và Anh rồi ghép thành câu có mốc thời gian.
- Tự dùng GPU nếu máy hỗ trợ, nếu không thì chạy bằng CPU.
- Quét cả video hoặc chỉ một đoạn. Có thể dừng rồi quét tiếp từ chỗ cũ.
- Bỏ qua đoạn im lặng để quét nhanh hơn.
- Bổ sung phụ đề bằng nhận dạng giọng nói.
- 🔜 Lọc chữ ở mép hình như logo, tên kênh và xóa chữ lạ.

### 🌐 Dịch phụ đề

![Hướng dẫn: Dịch phụ đề](docs/huong-dan/dich.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-1.mp4)

- Dùng AI RustTrans, không cần khóa API. Hoặc dùng Google Translate và khóa riêng của Gemini, OpenAI, DeepSeek, Claude.
- Nối với Ollama để dịch bằng mô hình trên máy.
- Có văn phong riêng cho phim hiện đại, võ hiệp, tiên hiệp, anime, K-Drama, vlog, tài liệu và nhiều thể loại khác.
- **Dịch thích ứng** ưu tiên câu vừa với thời gian đọc.
- Dịch tất cả, chỉ câu chưa dịch, hoặc bỏ qua những câu bạn đã sửa.
- 🔜 Ghi sẵn tên nhân vật và cách xưng hô để bản dịch thống nhất.
- 🔜 Phân tích toàn phim trước khi dịch và nhớ các câu đã dịch.
- 🔜 Dịch Trung sang Việt trên máy bằng mô hình tải sẵn.

### 🎙️ Lồng tiếng

![Hướng dẫn: Lồng tiếng Việt](docs/huong-dan/long-tieng.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-2.mp4)

- Kho có 56 giọng, gồm 31 giọng Piper và 25 giọng VieNeu, có tiếng Việt, Anh và Trung.
- Nghe thử, chỉnh tốc độ đọc, cân bằng giọng lồng tiếng với tiếng gốc.
- Tận dụng khoảng nghỉ và tăng tốc nhẹ những câu dài để đọc đủ lời.
- Chia giọng trầm, giọng cao hoặc theo nhóm người nói, mỗi nhóm một giọng.
- 🔜 Chỉnh tông giọng.
- 🔜 Vừa dịch vừa chuẩn bị giọng để rút ngắn thời gian chờ.

### ✂️ Chỉnh sửa trên timeline

- Cắt bỏ đoạn thừa, nối nhiều video, xoay và lật hình.
- Làm mờ phụ đề cũ trong cả video hoặc chỉ khi có phụ đề mới.
- Đổi phông, màu, cỡ chữ, nền và kéo phụ đề đến vị trí mong muốn.
- Thêm tiêu đề, logo và bộ lọc màu như điện ảnh, ấm, lạnh, đen trắng, hoài cổ.
- Lọc nhanh câu chưa dịch, câu thiếu giọng hoặc câu quá ngắn.
- Hoàn tác khi sửa nhầm. Lưu thành dự án để mở lại sau.
- 🔜 Nhập phụ đề SRT, WebVTT, ASS và thêm một đường âm thanh ngoài.

| Phím tắt | Tác dụng |
| --- | --- |
| Space | Phát hoặc dừng |
| ← / → | Lùi hoặc tiến |
| Ctrl + B | Cắt video tại vị trí đang xem |
| Delete | Xóa câu hoặc đoạn đang chọn |
| Ctrl + Z | Hoàn tác |
| Ctrl + S | Lưu dự án |

### 🎬 Xuất video và âm thanh

![Hướng dẫn: Kiểm tra và xuất video](docs/huong-dan/xuat-video.webp)

[▶ Xem video có tiếng](https://rust.igourmet.io.vn/demo-3.mp4)

- Xuất MP4, MOV hoặc MKV, mã hóa H.264 hoặc HEVC.
- Chọn độ phân giải, FPS và chất lượng. Ưu tiên mã hóa bằng GPU để xuất nhanh hơn.
- Lưu riêng SRT gốc, SRT dịch, MP3 và WAV.
- 🔜 Đổi khung hình sang 16:9, 9:16, 1:1 hoặc 4:5, có nền mờ hai bên.
- 🔜 Nâng nét AI, tăng gấp đôi chiều rộng và chiều cao video bằng GPU.

## Cách sử dụng

### Cài đặt

**Windows:** tải và mở `RustTransLauncher.exe`. Bản này chưa có chữ ký số nên Windows có thể hiện cảnh báo. Chỉ tải từ trang này hoặc từ website của RustTrans.

**Ubuntu:** tải tệp AppImage, mở **Thuộc tính**, cho phép chạy như chương trình rồi nhấp đúp.

Lần đầu mở, ứng dụng cần Internet để tải bộ công cụ và mô hình. Nên để trống ít nhất 5 GB. Những lần sau, launcher sẽ kiểm tra bản mới khi bạn mở.

### Làm video đầu tiên

1. Bấm **Chọn video từ máy** hoặc dán link Bilibili.
2. Vào **Phụ đề**, chọn ngôn ngữ của chữ trên hình và khoanh vùng phụ đề. Nếu phụ đề có hai dòng, hãy khoanh đủ cả hai.
3. Bấm **Quét toàn bộ video**, sau đó đọc lại và sửa những câu nhận dạng sai.
4. Vào **Dịch**, chọn dịch vụ, ngôn ngữ đích và văn phong rồi chạy dịch.
5. Vào **Lồng tiếng**, chọn giọng cùng ngôn ngữ với bản dịch, nghe thử rồi bấm **Tạo giọng**. Bỏ qua bước này nếu chỉ cần phụ đề.
6. Bật **Làm mờ** nếu muốn che phụ đề cũ.
7. Bấm **Xuất**, chọn video, SRT hoặc MP3.

### Chạy nhiều video cùng lúc

1. Mở **Tự động**, bấm **＋ Video** hoặc **＋ Link Bilibili**.
2. Chọn vùng quét phụ đề, ngôn ngữ dịch, giọng đọc và định dạng xuất.
3. Bật **Nối sau khi xuất đủ** nếu muốn ghép các tập thành một phim.
4. Bấm **Bắt đầu**. Nên thử một tập ngắn trước khi chạy cả bộ.

### Đăng YouTube hoặc TikTok (thử nghiệm)

1. Xuất video xong, chọn **YouTube** hoặc **TikTok**.
2. Kết nối tài khoản trong trình duyệt rồi quay lại RustTrans.
3. Điền nội dung, chọn ảnh bìa và chế độ hiển thị.
4. Kiểm tra lại rồi xác nhận đăng. Với bản nháp TikTok, mở hộp thư trong ứng dụng TikTok để hoàn tất.

### Tài khoản và chi phí

Xuất tệp và dùng AI RustTrans cần đăng nhập, có gói thuê bao hoặc số dư trong ví. Nếu dùng khóa API riêng, bạn trả phí cho nhà cung cấp đó.

## Chức năng còn hoàn thiện

### Đã có nhưng còn hạn chế

| Chức năng | Tình trạng |
| --- | --- |
| Đăng YouTube | Bản Windows 0.2.5 có thể chưa kết nối được tài khoản Google. Việc đăng chưa được kiểm tra đầy đủ. Hãy xuất video rồi tải lên bằng YouTube Studio nếu gặp lỗi. |
| Đăng TikTok | Việc đăng chưa được kiểm tra đầy đủ. Phụ thuộc vào quyền TikTok cấp cho ứng dụng và tài khoản. Bài đăng trực tiếp có thể bị giới hạn ở chế độ riêng tư. |
| Phân nhóm người nói | Chỉ ước lượng theo cao độ, dễ nhầm khi có nhạc nền hoặc các giọng gần giống nhau. |
| OCR | Có thể sai khi chữ mờ hoặc trùng màu nền. Bản 0.2.5 đôi khi bỏ sót một dòng của phụ đề hai dòng. |
| Dịch và lồng tiếng | Cần đọc lại tên riêng, xưng hô và nghe lại câu dài trước khi xuất. |
| Video dài, 4K | Chưa được kiểm tra đầy đủ với video 4K hoặc dài từ 1 đến 3 giờ. |

### Chờ phát hành

Các mục ghi 🔜 ở phần [Chức năng nổi bật](#chức-năng-nổi-bật) chưa có trong bản 0.2.5. Khi chạy đủ ổn định, chúng sẽ có trong bản cập nhật sau.

Trình **Dựng phim** nhiều lớp vẫn đang thử nghiệm và chưa có ngày phát hành.

## Dữ liệu và quyền riêng tư

- OCR, nhận dạng giọng nói và tạo giọng đọc chạy trên máy.
- Khi dùng dịch vụ dịch trực tuyến, phần phụ đề cần dịch sẽ được gửi đến dịch vụ đó. AI RustTrans gửi qua máy chủ RustTrans đến nhà cung cấp AI bên thứ ba.
- Chỉ tải, chỉnh sửa và đăng nội dung bạn có quyền sử dụng.

## Báo lỗi

Tạo một [Issue](https://github.com/sowncns/RustTrans-Assets/issues), ghi phiên bản RustTrans, hệ điều hành, bước bị lỗi và nội dung thông báo. Không gửi mật khẩu, khóa API hay thông tin thanh toán, vì Issue là công khai.

## Về kho này

Kho này chứa bản cài đặt, bộ công cụ và giọng đọc mà ứng dụng tải về, không chứa mã nguồn. Các mục `runtime-v1` và `voices-v1` trong Releases được ứng dụng tự tải, bạn không cần tải thủ công.

RustTrans là phần mềm độc quyền. Các thành phần của bên thứ ba giữ giấy phép riêng.
