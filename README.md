# TLG — Giải Cầu Lông Đôi Nam (Swiss • Live Real-time)

Ứng dụng web 1 file duy nhất (`index.html`), tối ưu cho **Điện thoại** & **Android Tablet**:
- **Người xem (Public):** Vào link xem ngay lịch thi đấu, tỉ số live & BXH real-time — **không cần đăng nhập**, toàn bộ nút Thêm / Sửa / Xóa tự động ẩn.
- **Ban Tổ Chức (`btc`):** Bấm nút **Đăng nhập BTC** ở góc trên → nhập tài khoản `btc` + mật khẩu để nhập tỉ số, tự động xếp lịch vòng tiếp theo và đồng bộ thẳng lên **Firebase Firestore**.
- **Bảo mật cứng:** Khóa ghi trực tiếp trên `firestore.rules` (chỉ `btc@tlg-badminton.local` mới được ghi).

---

## Hướng dẫn kích hoạt Firebase Cloud & đưa lên GitHub Pages (3 phút)

### Bước 1: Tạo Firebase Project (Miễn phí - Spark Plan)
1. Vào https://console.firebase.google.com/ → **Add project** → đặt tên (VD: `tlg-cau-long-2026`).
2. Ở menu trái, vào **Build → Authentication → Get started**:
   - Chọn **Sign-in method → Email/Password → Enable → Save**.
   - Chuyển sang tab **Users → Add user**:
     - Email: `btc@tlg-badminton.local`
     - Password: *(tự đặt mật khẩu BTC)*
3. Ở menu trái, vào **Build → Firestore Database → Create database**:
   - Chọn region gần nhất (VD: `asia-southeast1` Singapore) → chọn **Start in production mode**.
   - Chuyển sang tab **Rules**, dán toàn bộ nội dung file `firestore.rules` trong thư mục này vào → bấm **Publish**.

### Bước 2: Dán `firebaseConfig` vào `index.html`
1. Vào **Project Settings (⚙️) → General → Your apps → Web (`</>`)** → đặt tên bất kỳ → **Register app**.
2. Copy đoạn `firebaseConfig` và dán đè vào biến `FIREBASE_CONFIG` ở đầu thẻ `<script>` trong file `index.html`.

### Bước 3: Đưa lên GitHub Pages
1. Tạo 1 repository mới trên GitHub (VD: `tlg-cau-long-swiss`).
2. Upload/push file **`index.html`** (và `firestore.rules`, `README.md` nếu muốn) lên nhánh **`main`**.
3. Vào **Settings → Pages → Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` → **Save**.
4. Chờ khoảng 1 phút là có link công khai để gửi thẳng vào nhóm Zalo cho cả công ty xem trực tiếp!

---

## Chế độ chạy Offline / Local (khi chưa điền Firebase Config)
Nếu chưa dán `firebaseConfig` hoặc mở offline không có mạng, app vẫn tự động chạy bình thường ở chế độ **`localStorage`** trên chính thiết bị đó (kèm nút **Lưu Backup / Mở Backup `.json`**).
