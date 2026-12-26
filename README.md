# Sunbird Wallpaper & Neon Glass Theme Studio

Bộ **Plugin gắn hình nền (`.js` v3.1)** + **Theme Kính mờ Viền sáng (`.theme.css` v6.0)** + **Web Studio tự tạo hình nền riêng** dành cho **Sunbird** (mod Discord Android / Phoenix).

> **Web Tạo Hình Nền & Theme Tự Động (GitHub Pages):**  
> **[https://hoanghaohanx.github.io/sunbird-wallpaper/](https://hoanghaohanx.github.io/sunbird-wallpaper/)**  
> *(Tải bất kỳ ảnh nào từ máy lên → tự phối màu Neon Glass → xem trước trực tiếp → xuất file `.js` & `.theme.css` chỉ với 1 chạm!)*

---

## Tính năng nổi bật (v3.1 + Neon Glass v6.0)

- **Hiện hình nền thật ngay trên Sunbird Mobile**: Vượt giới hạn chỉ đổi màu của `.theme.css` trên Sunbird bằng cách gắn lớp nền qua `phoenix.ui.mount("root", ...)` không chặn cảm ứng.
- **Tự khởi động 100% khi mở lại app**: Kích hoạt đồng bộ cờ `ACTIVE` (`onNode` + `remapColors`) ngay trước frame đầu tiên kèm `watchdog` tự khôi phục khi Discord đổi `rootId`.
- **Chống đè chữ Danh sách kênh vào khung Chat**: Tự nhận diện đúng khung trang Chat full màn hình (ôm trọn cả thanh tiêu đề kênh từ mép đỉnh máy xuống đáy) và phủ lớp lót ảnh nền + kính tối dịu riêng → che sạch 100% chữ danh sách kênh bên dưới mà khung Chat vẫn trong suốt.
- **Xuyên thấu toàn diện `Profile` + `Settings` + `Sunbird` + Thanh nổi dưới đáy**: Xoá lớp phủ đen của Nitro Profile, xử lý toàn bộ biến `--blur-fallback` của Android và dùng `remapColors` biến cả trang Cài đặt lẫn thanh `Quests | Shop | Nitro | Settings` thành kính mờ nổi khối.
- **Hỗ trợ đủ cả Dark Mode & Light Mode** (219/469 ô màu semantic).

---

## Cách cài đặt nhanh trên Sunbird

### Cách 1: Cài 1 chạm qua mục Repository (Khuyên dùng — tự động nhận bản cập nhật)
1. Mở Discord → **Settings → Sunbird → Install plugin**.
2. Ở ô **From a repository**, nhập:
   ```text
   HoangHaoHanx/sunbird-wallpaper
   ```
3. Bấm cài **`anime-wallpaper`** (bản đầy đủ nhúng sẵn 3 ảnh chạy Offline) hoặc **`anime-wallpaper-lite`** (bản nhẹ ~249 KB tải ảnh online).

### Cách 2: Dán link trực tiếp (`From a URL`)
Vào **Sunbird → Install plugin → From a URL**, dán 1 trong 2 link:
- **Bản Full Offline (nhúng sẵn 3 ảnh):**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/plugins/anime-wallpaper.js
  ```
- **Bản Lite Online (~249 KB):**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/plugins/anime-wallpaper-lite.js
  ```

### Cách 3: Chỉ nạp lẻ bảng màu `.theme.css` (trong `Sunbird → Themes → Import from a link`)
- **1. Furina Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/1-Furina.theme.css
  ```
- **2. Rimuru Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/2-Rimuru.theme.css
  ```
- **3. Aqua Violet Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/3-Aqua-Violet.theme.css
  ```

---

## Tự tạo hình nền & theme bằng ảnh của riêng bạn

Truy cập **[https://hoanghaohanx.github.io/sunbird-wallpaper/](https://hoanghaohanx.github.io/sunbird-wallpaper/)**:
1. Chọn ảnh từ điện thoại/máy tính (tự động nén chuẩn màn dọc `840px` mượt 60/120fps ngay trên trình duyệt, không gửi ảnh đi đâu) hoặc dán link ảnh `https://...`.
2. Hệ thống tự trích xuất màu nhấn (`Accent`) & màu kính tối (`Glass Tint`), có thể tuỳ chỉnh theo ý thích.
3. Bấm **Tải Plugin `.js` (Offline)** rồi vào **Sunbird → Install plugin → Choose a .js or .wasm file** chọn file vừa tải là xong!

---

## Cấu trúc thư mục

```text
sunbird-wallpaper/
├── index.html                        # Web Studio tạo hình nền & theme Sunbird (GitHub Pages)
├── external.json                     # Danh mục plugin chuẩn cho Sunbird Repository
├── plugins/
│   ├── anime-wallpaper.js            # Plugin v3.1 bản Full Offline (nhúng sẵn 3 ảnh)
│   └── anime-wallpaper-lite.js       # Plugin v3.1 bản Lite Online
├── themes/
│   ├── 1-Furina.theme.css            # Theme Neon Glass v6.0 - Furina
│   ├── 2-Rimuru.theme.css            # Theme Neon Glass v6.0 - Rimuru
│   └── 3-Aqua-Violet.theme.css       # Theme Neon Glass v6.0 - Aqua Violet
└── assets/wallpapers/                # Hình nền đã tối ưu cho màn hình dọc điện thoại
```

## Giấy phép
Phát hành theo giấy phép [MIT](LICENSE).
