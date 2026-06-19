# ✦ Particle Logo Showcase — Cáo Multimedia

Một hiệu ứng [three.js](https://threejs.org/): hàng chục nghìn hạt GPU lần lượt **morph thành logo** của Cáo Multimedia và các đối tác / khách hàng, với hiệu ứng **tan ra rồi tụ lại**, màu thương hiệu riêng cho từng logo, hiệu ứng bloom và tương tác chuột.

> A three.js particle showcase: ~70k GPU particles morph through the Cáo Multimedia logo and its partner/client logos, with a dissolve-and-reform transition, per-brand colours, bloom glow and mouse interaction.

## 🔗 Demo trực tiếp

GitHub Pages: **https://daydreamer13.github.io/particle-logo-showcase/**

*(Có thể mất ~1 phút để Pages build lần đầu sau khi push.)*

## ✨ Tính năng

- **Morph qua nhiều logo** — Cáo Multimedia → Viettel → Vietcombank → BIDV → VPBank → VietinBank → Techcombank → Microsoft → LG → Toshiba → Vingroup → lặp lại.
- Mỗi logo được **lấy mẫu (sampling)** từ file PNG thành hàng chục nghìn hạt và tô **màu thương hiệu** riêng.
- Hiệu ứng **dissolve** (hạt bung ra hỗn loạn rồi tụ lại thành hình kế tiếp), chuyển động trôi bằng simplex noise, **bloom** và **tương tác đẩy hạt theo chuột**.
- **Kéo-thả** bất kỳ ảnh/logo nào (PNG/JPG) vào màn hình để hạt biến thành logo đó.

## 🚀 Chạy local

Cần chạy qua HTTP server (không mở thẳng file `.html` — trình duyệt chặn đọc pixel ảnh local khi dùng `file://`, logo sẽ không hiện):

```bash
cd particle-logo-showcase
python -m http.server 8842
# mở http://localhost:8842/
```

Mẹo hiệu năng: thêm `?n=120000` để dày hơn (GPU mạnh) hoặc `?n=30000` cho máy yếu.

## 🎛️ Điều khiển

| Máy tính | Điện thoại | Tác dụng |
|---|---|---|
| Bấm / phím **Space** | **Chạm** màn hình | Chuyển sang logo kế tiếp |
| **Kéo chuột** | **Kéo** 1 ngón | Xoay góc nhìn |
| **Lăn chuột** | **Chụm** 2 ngón | Zoom |
| **Di chuột** | — | Đẩy/khuấy các hạt |
| **Thả ảnh** vào màn hình | nút **＋ Logo** | Thêm logo của bạn |

> 📱 **Đã tối ưu cho mobile**: tự giảm số hạt/độ phân giải, khung hình co theo màn dọc để logo không bị tràn, và điều khiển bằng cảm ứng.

## 🛠️ Thêm / đổi logo

Sửa mảng `LOGOS` ở đầu phần script trong [`index.html`](index.html): mỗi mục gồm `name`, `src` (đường dẫn ảnh) và `tint` (màu RGB 0–1). Đặt file logo PNG (nền trong suốt) vào thư mục `logos/`.

## 📝 Ghi chú

- three.js r160 nạp qua CDN (cần Internet ở lần tải đầu).
- Các logo đối tác thuộc về chủ sở hữu thương hiệu tương ứng; dùng cho mục đích trình diễn danh mục đối tác/khách hàng của Cáo Multimedia.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
