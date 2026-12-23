# RustTrans

Ứng dụng máy tính giúp tách phụ đề có sẵn trên hình, dịch, lồng tiếng và xuất video. Bước nhận dạng chữ và tạo giọng đọc chạy ngay trên máy của bạn. Có bản cho Windows và Ubuntu.

![Màn hình chỉnh sửa của RustTrans](docs/editor.webp)

*Ảnh chụp từ bản đang phát triển, có thể khác đôi chút so với bản bạn tải về. Ảnh nền: Josip Ivanković / Unsplash.*

## Tải về

| Hệ điều hành | Tệp tải |
| --- | --- |
| Windows 64-bit | [RustTransLauncher.exe](https://github.com/sowncns/RustTrans-Assets/releases/download/v0.2.5/RustTransLauncher.exe) |
| Ubuntu 26.04 x64 | [RustTransLauncher.AppImage](https://github.com/sowncns/RustTrans-Assets/releases/download/v0.2.5/RustTransLauncher.AppImage) |

Bản hiện tại là **0.2.5**. Xem các bản khác trong [Releases](https://github.com/sowncns/RustTrans-Assets/releases). Website và bảng giá: [rust.igourmet.io.vn](https://rust.igourmet.io.vn/).

## Chức năng nổi bật

**Tách phụ đề từ hình (OCR)**
- Đọc chữ tiếng Trung, Nhật, Việt và Anh rồi ghép thành câu có mốc thời gian.
- Tự dùng GPU nếu máy hỗ trợ, nếu không thì chạy bằng CPU.
- Có thể bổ sung phụ đề bằng nhận dạng giọng nói.

**Dịch phụ đề**
- Dùng AI RustTrans, Google Translate, hoặc khóa API riêng của Gemini, OpenAI, DeepSeek, Claude. Có thể nối với Ollama trên máy.
- Chọn văn phong. **Dịch thích ứng** ưu tiên câu vừa với thời gian đọc.

**Lồng tiếng**
- Kho có 56 giọng, gồm 31 giọng Piper và 25 giọng VieNeu.
- Chỉnh tốc độ đọc, âm lượng giọng và âm lượng tiếng gốc.
- Chia giọng theo nhóm người nói, dựa trên cao độ.

**Chỉnh sửa và xuất**
- Cắt và nối video, làm mờ phụ đề cũ, thêm tiêu đề, logo và bộ lọc màu.
- Xuất MP4, MOV hoặc MKV. Có thể lưu riêng SRT gốc, SRT dịch, MP3 và WAV.

**Xử lý nhiều video**
- Xếp video vào hàng đợi **Tự động** để chạy lần lượt, sau đó nối các tập thành một phim.
- Tải video công khai từ link Bilibili.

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

Nếu làm nhiều tập, mở **Tự động**, thêm video, chọn các bước cần chạy rồi bấm **Bắt đầu**. Nên thử một tập ngắn trước khi chạy cả bộ.

Xuất tệp và dùng AI RustTrans cần đăng nhập, có gói thuê bao hoặc số dư trong ví. Nếu dùng khóa API riêng, bạn trả phí cho nhà cung cấp đó.

## Chức năng còn hoàn thiện

### Đã có nhưng còn hạn chế

| Chức năng | Tình trạng |
| --- | --- |
| Đăng YouTube | Bản Windows 0.2.5 có thể chưa kết nối được tài khoản Google. Việc đăng chưa được kiểm tra đầy đủ. Hãy xuất video rồi tải lên bằng YouTube Studio nếu gặp lỗi. |
| Đăng TikTok | Phụ thuộc vào quyền TikTok cấp cho ứng dụng và tài khoản. Bài đăng trực tiếp có thể bị giới hạn ở chế độ riêng tư. |
| Phân nhóm người nói | Chỉ ước lượng theo cao độ, dễ nhầm khi có nhạc nền hoặc các giọng gần giống nhau. |
| OCR | Có thể sai khi chữ mờ hoặc trùng màu nền. Bản 0.2.5 đôi khi bỏ sót một dòng của phụ đề hai dòng. |
| Dịch và lồng tiếng | Cần đọc lại tên riêng, xưng hô và nghe lại câu dài trước khi xuất. |
| Video dài, 4K | Chưa được kiểm tra đầy đủ với video 4K hoặc dài từ 1 đến 3 giờ. |

### Đang phát triển, chưa có trong bản 0.2.5

- Lấy danh sách phim bộ TikTok từ link một tập.
- Nâng nét video 2× bằng GPU.
- Tự tìm vùng phụ đề và sửa lỗi bỏ sót dòng.
- Nhập phụ đề SRT, WebVTT, ASS và thêm âm thanh ngoài.
- Đổi tỷ lệ khung hình 16:9, 9:16, 1:1 và 4:5.
- Lưu mẫu cài đặt để dùng lại cho nhiều video.
- Vừa dịch vừa chuẩn bị giọng đọc.
- Hẹn giờ đăng TikTok và đăng YouTube từ hàng đợi.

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
