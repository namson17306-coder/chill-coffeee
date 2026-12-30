# Chill Coffee

Website giới thiệu quán cà phê **Chill Coffee** với phong cách ấm áp, tối giản (*"Một tách cà phê, một khoảng lặng"*), tích hợp thực đơn mở rộng, đánh giá khách hàng và biểu mẫu đặt bàn trực tuyến.

## Liên kết

- **Website (Deploy):** _[Cập nhật link GitHub Pages / Vercel / Netlify sau khi deploy]_
- **Thiết kế Stitch:** https://stitch.google.com/projects/5938920515862053497
- **Thiết kế Figma:** _[Bổ sung link Figma nếu có]_

> Nhớ bật quyền **Anyone with the link can view** và kiểm tra lại các link bằng cửa sổ ẩn danh trước khi nộp.

## Tính năng chính

- Thanh điều hướng cố định (sticky header) kèm menu di động (hamburger menu).
- Khu vực Hero giới thiệu thương hiệu và nút kêu gọi hành động (*Xem menu*, *Đặt bàn*).
- Phần **Về chúng tôi** kể câu chuyện thương hiệu và thông tin nổi bật.
- **Menu nổi bật** (6 món) và **Thực đơn mở rộng** (15 món chia theo 4 nhóm: *Cà phê*, *Trà*, *Thức uống khác*, *Bánh & đồ ăn nhẹ*) có nút ẩn/hiện mượt mà.
- Phần **Đánh giá khách hàng** (3 thẻ cảm nhận 5 sao).
- Phần **Liên hệ & Đặt bàn** với sơ đồ đường đi minh họa và form đặt bàn có phản hồi ngay trên trang.
- Giao diện responsive cho desktop, tablet và điện thoại.

## Công nghệ sử dụng

- **HTML5** (semantic markup, `aria-*`, accessibility)
- **CSS3** ([`assets/css/style.css`](assets/css/style.css))
- **Tailwind CSS** (Play CDN với cấu hình theme tùy chỉnh: bảng màu, font, spacing, border radius)
- **JavaScript** (xử lý menu mobile, mở/đóng thực đơn mở rộng, gửi form đặt bàn minh họa)
- **Google Fonts:** Playfair Display, Poppins & Material Symbols Outlined

## Cấu trúc thư mục

```text
Chill Coffee/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    └── images/
        └── (23 ảnh banner, không gian và sản phẩm)
```

## Cách chạy trên máy

1. Tải hoặc giải nén mã nguồn dự án.
2. Mở trực tiếp file `index.html` bằng trình duyệt (hoặc dùng tiện ích **Live Server** trong VS Code để trải nghiệm tốt hơn).
3. Không cần cài đặt `node_modules` hay chạy bước build.

## link web
1. https://namson17306-coder.github.io/chill-coffeee/

## link github
1. https://github.com/namson17306-coder/chill-coffeee

## Cách deploy miễn phí

- **GitHub Pages:** Đẩy dự án lên repository **public** trên GitHub → vào **Settings → Pages** → chọn nhánh `main` và thư mục `/ (root)` → **Save**.
- **Netlify / Vercel:** Kéo thả thư mục dự án hoặc kết nối với repo GitHub (vì `index.html` đã nằm ở thư mục gốc nên có thể deploy trực tiếp).

## Ảnh chụp màn hình

_Bổ sung ảnh chụp màn hình giao diện trước khi nộp:_

- **Desktop:** `![Desktop screenshot](path/to/desktop.png)`
- **Mobile:** `![Mobile screenshot](path/to/mobile.png)`

---

© 2026 Chill Coffee — 77 Nguyễn Huệ, TP. Huế.
