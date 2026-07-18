# Hành trình: Quá khứ → Hiện tại → Tương lai

🇬🇧 [English](journey.md)

Mình là kỹ sư tự học. Mình không học bảo mật từ một giáo trình — mình học bằng
cách đụng vào các cơ chế phòng thủ thật, hết lần này đến lần khác, cho tới khi
hiểu chúng. Đây là hành trình trung thực về cách mình đến được đây và mình đang
đi đâu.

---

## Giai đoạn 1 — Giai đoạn automation (quá khứ)

Mình khởi đầu bằng automation: các hệ thống điều khiển qua trình duyệt và qua
request, tương tác với dịch vụ web và mobile thật ở quy mô lớn.

Điều làm giai đoạn này giá trị không phải bản thân automation — mà là các mục
tiêu **biết phản đòn**. Để giữ hệ thống chạy được, mình phải liên tục hiểu và suy
luận về:

- cách các handshake xác thực và request có chữ ký được dựng lên,
- cách các hệ thống anti-bot (reCAPTCHA, chấm điểm hành vi, fingerprinting) quyết
  định cái gì trông giống tự động,
- cách TLS và device fingerprint "bán đứng" một client,
- cách rate limit, gating và tín hiệu tin cậy được thực thi ở edge.

**Điều mình mang theo từ giai đoạn này:** một mô hình thực tế, đúng-với-thực-địa
về cách web hiện đại phát hiện và chống lại automation. Đa số người học lý thuyết
anti-bot qua blog; mình học nó bằng cách trực tiếp hứng nó.

---

## Giai đoạn 2 — Bước rẽ (hiện tại)

Đến một lúc, câu hỏi thú vị bị lật ngược. Nó không còn là *"làm sao vượt qua phát
hiện này?"* mà thành *"nếu là mình thì xây phát hiện này thế nào — và làm sao xây
tốt hơn?"*

Sự lật lại đó chính là cả bước rẽ. Cùng một kiến thức giúp bạn né một hệ thống lại
là thứ giúp bạn thiết kế ra nó. Ngay lúc này mình đang:

- đào sâu **chặn HTTPS / MITM** trên app mobile để hiểu giao thức từ đầu đến cuối,
- học **lý thuyết** dưới lớp công cụ mình từng dùng theo kiểu thực nghiệm (bên
  trong TLS fingerprinting, mô hình hành vi, chấm điểm tin cậy),
- lấp lại **nền tảng** mình bỏ qua vì làm dự án trước: mạng máy tính, cơ bản mật
  mã học, thiết kế hệ thống an toàn.

Mình làm việc này công khai, có trách nhiệm — mục tiêu là trở thành người làm
mạnh hệ thống lên, chứ không phải người lặng lẽ phá chúng.

---

## Giai đoạn 3 — Kỹ sư bảo mật (tương lai)

Nơi mình đang hướng tới:

- **Trước mắt:** một vị trí **kỹ sư bảo mật bot / anti-bot** — những người phòng
  thủ các nền tảng lớn trước lạm dụng tự động (hệ thống cỡ Akamai, phòng thủ gian
  lận/lạm dụng, detection engineering).
- **Trung hạn:** đóng góp có trách nhiệm cho lĩnh vực — viết write-up, chơi CTF,
  báo lỗi có trách nhiệm, xây một hồ sơ công khai về công việc phòng thủ.
- **Dài hạn:** áp dụng tất cả để xây **sản phẩm an toàn từ thiết kế** của riêng
  mình, bắt đầu với [okalob.com](roadmap.vi.md#ván-cờ-dài-hạn).

Sợi chỉ nối cả ba giai đoạn vẫn là một: mình hiểu các hệ thống này hỏng ở đâu, nên
mình có thể giúp chúng không hỏng.

---

## Vì sao hành trình này là điểm mạnh, không phải điểm yếu

Rất nhiều kỹ sư bảo mật cả đời chỉ nhìn từ phía phòng thủ. Lợi thế của mình là đã
dành thời gian thật ở phía bên kia của các hệ thống anti-bot production — không
phải trên lý thuyết, mà trước những cơ chế phòng thủ đang sống và đang chủ động
ngăn mình lại. Đó đúng là trực giác đối kháng mà một đội chống bot cần, và mình
chọn hướng nó vào việc xây dựng phòng thủ.
