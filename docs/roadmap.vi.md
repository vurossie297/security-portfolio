# Lộ trình

🇬🇧 [English](roadmap.md)

Nơi mình đang đi, gần và xa. Đây là một kế hoạch, không phải lời hứa — nhưng là
hướng đi thật mình đang lái tới.

---

## Tương lai gần (~6–12 tháng tới)

**Chủ đề: biến trực giác thực chiến thành kỹ năng chặt chẽ, có thể bảo vệ được.**

- [ ] **Thành thạo chặn HTTPS trên mobile** — mitmproxy từ đầu đến cuối, hiểu cert
  pinning và cách vượt qua, sửa response, trên các app mình sở hữu hoặc được phép
  kiểm thử.
- [ ] **Học lý thuyết dưới lớp công cụ** — bên trong TLS fingerprinting
  (JA3/JA4), mô hình phát hiện hành vi, cách các hãng anti-bot chấm điểm tin cậy.
- [ ] **Lấp lỗ hổng nền tảng** — mạng máy tính (TCP/IP, TLS handshake), cơ bản mật
  mã học, thiết kế hệ thống an toàn.
- [ ] **Xây hồ sơ công khai** — write-up CTF, một blog, vài báo lỗi có trách
  nhiệm. Làm việc *một cách công khai*.
- [ ] **Diễn giải mọi kỹ năng cũ theo hướng phòng thủ** — với mỗi kỹ thuật mình
  biết ở vai tấn công, ghi lại cách mình sẽ *phát hiện* hoặc *ngăn chặn* nó.

## Tương lai trung hạn (~1–2 năm)

**Chủ đề: trở thành kỹ sư bảo mật bot / anti-bot.**

- [ ] Có được một vị trí (hoặc đóng góp nghiêm túc) trong **phòng thủ bot / phát
  hiện lạm dụng / detection engineering**.
- [ ] Đào sâu **hệ thống cỡ Akamai** — cách bot management doanh nghiệp vận hành
  từ bên trong.
- [ ] Đóng góp cho công cụ bảo mật mã nguồn mở.
- [ ] Dựng một lab được phép: stack phát hiện của riêng mình để vừa tấn công vừa
  phòng thủ.

## Ván cờ dài hạn

**Chủ đề: nhà sáng lập một sản phẩm "bảo mật từ gốc".**

Dự án đích đến của mình là **okalob.com** — một marketplace du lịch cho cộng đồng
người Việt tại Nhật (homestay, di chuyển, dịch vụ chụp ảnh). Stack: Next.js,
Supabase, thanh toán, bản đồ, đa ngôn ngữ.

Vì sao nó thuộc về một hồ sơ *bảo mật*:

- Một marketplace thật xử lý **người dùng, tiền và niềm tin** — nó là mục tiêu
  gian lận và automation ngay từ ngày đầu.
- Kinh nghiệm phía "tấn công" chính là thứ cho phép mình thiết kế **chống gian
  lận, chống bot và chống lạm dụng** từ nền móng, thay vì chắp vá sau khi có sự
  cố.
- Tầm nhìn dài hạn là vận hành nó như một doanh nghiệp nghiêm túc *và* chứng minh
  rằng bảo mật-từ-thiết-kế là một lợi thế cạnh tranh, không phải khoản chi phí.

Giấc mơ ở cuối con đường: xây okalob.com thành một nền tảng đáng tin, và trở thành
kiểu kỹ sư-nhà sáng lập hiểu bảo mật sản phẩm của chính mình hơn bất kỳ ai tấn
công nó.

---

> Ba tầm nhìn này chung một xương sống: **hiểu thật sâu phía tấn công, rồi dồn toàn
> bộ sự hiểu đó vào phòng thủ và vào việc xây những thứ đáng để bảo vệ.**
