# Ma trận kỹ năng

🇬🇧 [English](skills.md)

Tự đánh giá trung thực. Mức độ: **Đã dùng** (dùng trong dự án thật), **Vững**
(thoải mái, có thể dạy lại), **Đang học** (đang chủ động nghiên cứu).

---

## Hiểu biết bảo mật & anti-bot

| Kỹ năng | Mức | Học từ đâu |
|---|---|---|
| Khái niệm phát hiện bot (hành vi, fingerprint, theo tần suất) | Vững | Liên tục suy luận trước phát hiện đang sống |
| TLS / JA3 fingerprinting | Đã dùng | Tác động phía client, đang học phần bên trong |
| Device & network fingerprinting | Đã dùng | Thực tế, trên client mobile/web thật |
| reCAPTCHA / hệ thống thử thách (mô hình hành vi) | Đã dùng | Thực nghiệm, ngoài đời |
| Chặn HTTPS / MITM (mobile) | Đang học | mitmproxy, cert pinning, sửa response |
| Báo lỗi có trách nhiệm / tư duy phòng thủ | Đang học | Đang cố ý xây dựng ngay lúc này |

## Reverse engineering & phân tích giao thức

| Kỹ năng | Mức | Học từ đâu |
|---|---|---|
| Reverse-engineer traffic web | Vững | Tái dựng luồng auth, token, request có chữ ký |
| Phân tích traffic app mobile | Đã dùng | ADB + chặn traffic trên Android |
| Forge & replay request (ký kiểu SRP, SigV4) | Đã dùng | Tái tạo luồng đã xác thực ngoài trình duyệt |
| Ngữ nghĩa header/cookie/session | Vững | Làm request giả gần như không phân biệt được |

## Automation & công cụ

| Kỹ năng | Mức | Học từ đâu |
|---|---|---|
| Chrome DevTools Protocol (raw CDP) | Vững | Tự viết driver, không chỉ bọc Selenium/Playwright |
| Automation Android (ADB) | Đã dùng | Điều phối ở tầng thiết bị |
| Python | Vững | Ngôn ngữ chính cho mọi công cụ |
| Điều phối headless / đa thiết bị | Đã dùng | Quản lý nhiều client cùng lúc |

## Cloud, hạ tầng & sản phẩm

| Kỹ năng | Mức | Học từ đâu |
|---|---|---|
| Cloudflare Workers + D1 | Đã dùng | Auth ở edge, gating, quản lý thiết bị đa người dùng |
| Rate-limit / gating / chống lạm dụng ở edge | Đã dùng | Cũng đã xây phía phòng thủ ở đây |
| Sản phẩm full-stack (Next.js, Supabase, thanh toán) | Đã dùng | Đang xây okalob.com |
| JavaScript / TypeScript | Đã dùng | Web + Workers |

---

## Những gì mình thành thật là *chưa* biết

- Nền tảng mạng & mật mã học bài bản (đang học).
- Detection engineering quy mô lớn / phát hiện lạm dụng bằng ML.
- Công cụ và quy trình SOC / blue-team cấp doanh nghiệp.
- Phương pháp secure-code-review và threat-modeling bài bản.

Nêu tên các lỗ hổng kiến thức cũng là chủ đích — mình biết chính xác mình cần lớn
lên ở đâu, và [lộ trình](roadmap.vi.md) là cách mình lấp chúng.
