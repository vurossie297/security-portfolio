# Dự án tiêu biểu (đã lược bớt)

🇬🇧 [English](projects.md)

Các dự án dưới đây được mô tả ở mức **kỹ năng thể hiện được và giá trị phòng thủ**,
không có chi tiết vận hành hay mục tiêu cụ thể. Mỗi mục trả lời: *mình đã xây gì,
nó dạy mình điều gì, và nó chuyển sang công việc bảo mật thế nào?*

---

## Driver automation CDP tự viết

- **Là gì:** Một lớp automation trình duyệt xây trực tiếp trên raw Chrome DevTools
  Protocol, thay vì bọc trên Selenium/Playwright.
- **Kỹ năng:** Điều khiển trình duyệt ở tầng thấp, scripting ở mức giao thức, hiểu
  chính xác trình duyệt phơi ra gì và automation khác một phiên người thật ra sao.
- **Chuyển sang phòng thủ:** Biết automation điều khiển trình duyệt ở tầng giao
  thức thế nào chính là cách bạn *phát hiện* nó.

## Automation & phân tích traffic mobile (Android)

- **Là gì:** Automation Android qua ADB kết hợp soi traffic để hiểu giao thức app
  mobile ↔ server.
- **Kỹ năng:** Điều phối ở tầng thiết bị, phân tích giao thức mobile, tái dựng
  request.
- **Chuyển sang phòng thủ:** Rất nhiều lạm dụng đang dịch sang mobile; hiểu client
  mobile là cốt lõi của phòng thủ lạm dụng trên mobile.

## Forge request đã xác thực

- **Là gì:** Tái tạo các luồng request đã xác thực bên ngoài trình duyệt, gồm cả
  các cơ chế request có chữ ký (ký kiểu SRP / SigV4, thứ tự header, xử lý session).
- **Kỹ năng:** Ký request bằng mật mã, reverse-engineer luồng auth, làm cho một
  client tổng hợp hành xử đúng.
- **Chuyển sang phòng thủ:** Đây đúng là mô hình mối đe doạ mà các đội chống gian
  lận/lạm dụng phải dựng để đối phó — mình đã sống trong đó.

## Auth ở edge & gating đa người dùng (Cloudflare Workers + D1)

- **Là gì:** Backend Cloudflare Workers + D1 làm gating thiết bị, cấp phép, và quản
  lý đa người dùng ở edge.
- **Kỹ năng:** Điện toán edge, logic auth/gating, rate-limit, các khối chống lạm
  dụng — bộ công cụ của **người phòng thủ**.
- **Chuyển sang phòng thủ:** Đây vốn đã là kỹ thuật phòng thủ; là nơi gating và
  chống lạm dụng thật sự chạy.

## okalob.com (đang làm)

- **Là gì:** Một marketplace du lịch full-stack (Next.js, Supabase, thanh toán,
  bản đồ, đa ngôn ngữ) — xem [lộ trình](roadmap.vi.md#ván-cờ-dài-hạn).
- **Kỹ năng:** Kỹ thuật sản phẩm, và ngày càng nhiều **bảo mật-từ-thiết-kế**: chống
  gian lận và chống lạm dụng ngay từ nền móng.
- **Chuyển sang phòng thủ:** Chính là cốt lõi — xây một thứ mà rồi mình phải phòng
  thủ cho nó.

---

> Nếu người review muốn xem trực tiếp bất kỳ năng lực nào ở trên, mình sẵn sàng
> trình bày trên một môi trường lab do mình kiểm soát.
