# Portfolio — Nguyễn Linh Yến Nhi (Business Analyst Intern)

Website portfolio cá nhân dạng **static (HTML/CSS/JS thuần, không cần cài đặt hay build)**, đã nhúng sẵn font tiếng Việt (`Inter Tight`, `Anton`, `Caveat Brush`), icon Lucide SVG, song ngữ **VI / EN**, trình xem CV PDF trực tiếp và mô phỏng Power BI What-If DSS.

---

## 1. Cách mở & chạy trên máy

### Cách 1: Chạy bằng Python (Khuyên dùng — xem CV PDF mượt nhất)
1. Mở **PowerShell** hoặc **Command Prompt (CMD)** (hoặc Terminal trong VS Code).
2. Chạy 2 dòng lệnh sau:

```powershell
cd C:\CV\portfolio
python -m http.server 8765
```

3. Mở trình duyệt và truy cập: **http://localhost:8765**
4. Khi muốn tắt server: quay lại cửa sổ Terminal và bấm **`Ctrl + C`**.

> **Mẹo:** Nếu cổng `8765` đang bận, chỉ cần đổi sang số khác, ví dụ `python -m http.server 8080` rồi mở `http://localhost:8080`.

---

### Cách 2: Mở bằng VS Code (Live Server)
1. Mở thư mục `C:\CV\portfolio` trong **VS Code**.
2. Cài extension **Live Server** (của Ritwick Dey) nếu chưa có.
3. Click chuột phải vào file `index.html` → chọn **Open with Live Server**.

---

### Cách 3: Mở bằng Node.js (nếu máy có Node)
```powershell
cd C:\CV\portfolio
npx serve -l 8765
```
Sau đó mở **http://localhost:8765**.

---

### Cách 4: Mở nhanh không cần lệnh
- Nhấp đúp trực tiếp vào file `C:\CV\portfolio\index.html` để mở bằng Chrome/Edge.
- *(Lưu ý: dùng Cách 1/2/3 qua `localhost` sẽ hiển thị trình xem CV PDF và các tính năng ổn định hơn cách mở trực tiếp `file:///`.)*

---

## 2. Cấu trúc thư mục

```text
C:\CV\portfolio
├── index.html                           # File chính chứa toàn bộ giao diện, font & logic
├── README.md                            # File hướng dẫn này
└── assets/
    ├── hero-cut.webp                    # Ảnh chân dung tách nền (Trang chủ)
    ├── about-cut.webp                   # Ảnh chân dung gốc tách nền (Giới thiệu)
    ├── cv/
    │   ├── CV_NguyenLinhYenNhi_VI.pdf   # CV bản Tiếng Việt (nút XEM CV khi ở VI)
    │   └── CV_NguyenLinhYenNhi_EN.pdf   # CV bản Tiếng Anh (nút VIEW CV khi ở EN)
    └── projects/
        ├── dcor-home.webp               # DCor — Trang chủ Store
        ├── dcor-uc-admin.webp           # DCor — Use Case Admin
        ├── dcor-uc-client.webp          # DCor — Use Case Client
        ├── dcor-bpmn.webp               # DCor — BPMN Mua hàng
        ├── bi-overview.webp             # BI & DSS — Working Capital Overview
        ├── bi-cashflow.webp             # BI & DSS — Forecast & Cash Flow What-If
        ├── bi-model.webp                # BI & DSS — Model View Star Schema
        ├── viepos-pos.webp              # ViePOS — Figma POS Mobile
        └── viepos-kho.webp              # ViePOS — Figma Quản lý Kho Desktop
```

---

## 3. Cách cập nhật CV PDF sau này

Khi có bản CV mới, bạn chỉ cần **ghi đè đúng tên file** trong thư mục `assets/cv/` (không cần sửa code):
- Bản Tiếng Việt: `assets/cv/CV_NguyenLinhYenNhi_VI.pdf`
- Bản Tiếng Anh: `assets/cv/CV_NguyenLinhYenNhi_EN.pdf`

Sau đó bấm **`Ctrl + F5`** trên trình duyệt để nạp bản mới.

---

## 4. Cách đưa online miễn phí để gửi link cho HR

### Đưa lên Vercel (nhanh nhất, chưa tới 1 phút)
1. Tạo tài khoản miễn phí tại https://vercel.com (đăng nhập bằng GitHub).
2. Đẩy thư mục `C:\CV\portfolio` lên một repo GitHub mới (hoặc kéo thả vào Vercel/Netlify Drop tại https://app.netlify.com/drop).
3. Trong Vercel chọn **Add New → Project → Import repo** → giữ nguyên cấu hình mặc định (Framework Preset: `Other`, không cần Build Command) → bấm **Deploy**.
4. Nhận link `https://<ten-cua-ban>.vercel.app` để gắn trực tiếp vào CV & hồ sơ ứng tuyển.

### Kích hoạt Form gửi email thật (FormSubmit — chỉ làm 1 lần sau khi deploy)
1. Mở link web đã deploy trên Vercel/Netlify, kéo xuống mục **Liên hệ** và tự gửi thử 1 tin nhắn.
2. Mở hộp thư `nguyenlinhyennhi1205@gmail.com` (kiểm tra cả mục Spam/Quảng cáo nếu chưa thấy), tìm mail từ **FormSubmit** và bấm nút **Activate Form**.
3. Từ đó về sau, mọi tin nhắn từ form sẽ tự động gửi thẳng về Gmail của bạn.

