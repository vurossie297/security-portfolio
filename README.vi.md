# Kỹ thuật Bảo mật & Automation — Hồ sơ năng lực

> Kỹ sư tự học đến từ Việt Nam. Mình đi lên theo con đường thực chiến: xây dựng
> các hệ thống automation phải sống sót trước những cơ chế chống bot thật ngoài
> đời. Chính công việc đó cho mình hiểu sâu, tận tay, cách các hệ thống phát
> hiện bot, phân tích traffic và fingerprinting vận hành — và nó đang đẩy mình
> tới lĩnh vực mình muốn theo đuổi: **kỹ sư bảo mật bot / anti-bot**.

🇬🇧 English: **[README.md](README.md)**

---

## Tổng quan nhanh

| | |
|---|---|
| **Trọng tâm** | Automation web & mobile → bảo mật bot / anti-bot |
| **Mạnh nhất** | Reverse-engineer traffic web/mobile, forge request, phân tích anti-bot |
| **Đang học** | Chặn & đọc HTTPS (MITM) trên app Android, sửa response web/app |
| **Mục tiêu dài hạn** | Kỹ sư bảo mật → nhà sáng lập một nền tảng du lịch "bảo mật từ gốc" |
| **Cách học** | Tự học 100%, làm dự án trước, hiểu sâu sau |

---

## Giới thiệu

Mình không đi lên từ bằng cấp CS hay bootcamp. Mình học bằng cách xây những thứ
*phải chạy được trước các hệ thống được thiết kế để ngăn nó lại* — hoá ra đó là
cách học nhanh và khắc nghiệt để hiểu web hiện đại thật sự tự phòng thủ ra sao.

Trên đường đi mình liên tục đụng cùng một bức tường: Akamai, reCAPTCHA, TLS
fingerprinting, device fingerprinting, rate limit, tín hiệu hành vi. Để vượt qua
bức tường đó nhiều lần, mình buộc phải hiểu nó thật sâu. Chính sự hiểu đó — *cơ
chế phát hiện hoạt động thế nào, vì sao hiệu quả, và chỗ nào nó giòn* — lại đúng
là thứ một người phòng thủ cần. Mục tiêu của mình bây giờ là chuyển từ phía "tấn
công" sang phía "phòng thủ" của bức tường ấy, và xa hơn là xây những sản phẩm an
toàn ngay từ thiết kế.

> **Về cách trình bày:** hồ sơ này tập trung vào **kỹ năng và sự hiểu biết bảo
> mật có thể chuyển giao**, không đi vào chi tiết vận hành hay mục tiêu cụ thể.
> Mình mô tả *năng lực và cách nó phục vụ phòng thủ*, không phải hướng dẫn từng
> bước.

---

## Những gì mình đã xây (các nhóm năng lực)

Thay vì liệt kê từng dự án, đây là các **nhóm năng lực** mình đã phát triển qua
hệ thống thật — và vì sao mỗi thứ có ý nghĩa với công việc bảo mật.

- **Reverse-engineer traffic** — đọc và tái dựng luồng request của app web và
  mobile (handshake đăng nhập, token, request có chữ ký). → *Cốt lõi để hiểu bề
  mặt tấn công thật sự của một API.*
- **Hệ thống anti-bot, thực chiến** — quen tay với cách reCAPTCHA, chấm điểm hành
  vi, TLS/JA3 fingerprinting, device/network fingerprinting hành xử ngoài đời.
  → *Không thể phòng thủ trước loại bot mà bạn không hiểu.*
- **Forge & replay request** — tái tạo các luồng đã xác thực bên ngoài trình
  duyệt (ký kiểu SRP/SigV4, thứ tự header, xử lý cookie/session). → *Đây chính là
  thứ các đội chống gian lận/bot phải mô hình hoá để đối phó.*
- **Automation trình duyệt & thiết bị** — Chrome DevTools Protocol (raw CDP),
  Android qua ADB, điều phối headless. → *Hiểu automation là một nửa của việc
  phát hiện nó.*
- **Chặn & đọc HTTPS (MITM)** — bắt và phân tích traffic app ↔ server để hiểu
  giao thức và luồng dữ liệu (đang đào sâu). → *Kỹ năng nền cho cả phân tích tấn
  công lẫn giám sát phòng thủ.*
- **Cloud & hạ tầng** — Cloudflare Workers, D1, auth/gating ở edge, quản lý
  thiết bị đa người dùng. → *Nơi rate-limit, gating và chống lạm dụng thực sự
  sống.*

Xem **[docs/skills.vi.md](docs/skills.vi.md)** cho ma trận kỹ năng chi tiết, và
**[docs/projects.vi.md](docs/projects.vi.md)** cho các mô tả dự án đã lược bớt.

---

## Câu chuyện: quá khứ → hiện tại → tương lai

Mình chia hành trình thành ba giai đoạn. Bản đầy đủ ở
**[docs/journey.vi.md](docs/journey.vi.md)**.

1. **Quá khứ — giai đoạn automation.** Học cách xây, ở quy mô lớn, trước các hệ
   thống biết phản đòn. Kỹ năng gốc đến từ đây.
2. **Hiện tại — bước rẽ.** Biến câu hỏi "làm sao vượt qua phát hiện này?" thành
   "nếu là mình thì *xây* phát hiện này thế nào?" Đào sâu MITM, phân tích giao
   thức, và lý thuyết đằng sau các hệ thống anti-bot.
3. **Tương lai — kỹ sư bảo mật.** Chuyên sâu phòng thủ bot / anti-bot (cỡ
   Akamai), đóng góp có trách nhiệm, và áp dụng tất cả để xây sản phẩm an toàn.

---

## Mình đang học gì ngay lúc này

- **Chặn HTTPS trên app Android** — mitmproxy, cert pinning, sửa response, hiểu
  giao thức mobile từ đầu đến cuối.
- **Lý thuyết dưới lớp công cụ** — bên trong TLS fingerprinting, vì sao tín hiệu
  hành vi hiệu quả, cách các hãng anti-bot mô hình hoá độ tin cậy.
- **Nền tảng mình bỏ qua vì làm dự án trước** — mạng máy tính, cơ bản mật mã học,
  thiết kế hệ thống an toàn.

Lộ trình đầy đủ: **[docs/roadmap.vi.md](docs/roadmap.vi.md)**.

---

## Ván cờ dài hạn

Trước mắt mình muốn trở thành **kỹ sư bảo mật chuyên phòng thủ bot / anti-bot** —
các hệ thống bảo vệ những nền tảng lớn khỏi lạm dụng tự động.

Xa hơn, mình đang hướng tới **[okalob.com](docs/roadmap.vi.md#ván-cờ-dài-hạn)**,
một marketplace du lịch cho cộng đồng người Việt tại Nhật. Đó là một tầm nhìn sản
phẩm thật — và cũng là *lý do* bảo mật quan trọng với mình một cách cá nhân: bất
kỳ nền tảng nào xử lý người dùng, thanh toán và niềm tin đều phải tự phòng thủ
trước gian lận và automation ngay từ ngày đầu. Kinh nghiệm phía "tấn công" là thứ
cho phép mình thiết kế phòng thủ đó một cách nghiêm túc.

---

## Liên hệ

- **Tên:** vurossie
- **GitHub:** [@vurossie297](https://github.com/vurossie297)
- **Email:** v.t.phong0001@gmail.com

> _Đây là hồ sơ "sống" — mình cập nhật liên tục khi học thêm và trưởng thành._
