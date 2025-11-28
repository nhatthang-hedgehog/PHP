# Electro - Webshop PHP

Dự án **Electro** là một ứng dụng web bán hàng được xây dựng bằng **PHP** với quản lý sản phẩm, giỏ hàng và dữ liệu người dùng.

---

## 🔹 Công nghệ sử dụng

* PHP ≥ 7.4
* MySQL / MariaDB
* Composer (Quản lý thư viện PHP)
* Node.js & npm (Quản lý Frontend Assets)
* HTML, CSS, JS, SASS

---

## 🔹 Hướng dẫn Cài đặt & Khởi chạy (Setup Guide)

### 1. Chuẩn bị Môi trường

Đảm bảo bạn đã cài đặt:

* PHP (phiên bản 7.4 trở lên)
* MySQL hoặc MariaDB
* Composer
* Node.js và npm

---

### 2. Tải về và Cài đặt Dependencies

Clone repository:

```bash
git clone https://github.com/ElectroDev6/Electro.git
cd Electro
```

Cài đặt dependencies Frontend:

```bash
npm install
```

Cài đặt dependencies Backend (Vendor):

```bash
composer install
```

---

### 3. Cấu hình Database

Tạo file `.env`:

```bash
cp config/.env.example config/.env
```

Chỉnh sửa `.env` để cập nhật thông tin kết nối Database:

```
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=electro_db  # Đặt tên DB của bạn
DB_USERNAME=root
DB_PASSWORD=@Khanhduy23803  # Thay bằng mật khẩu MySQL của bạn
```

Khởi tạo Database và Data mẫu (Seeding):

```bash
cd database
php db-cli.php
cd ..
```

---

### 4. Khởi động Dự án

**Chạy Frontend Tooling:** Biên dịch SASS và theo dõi thay đổi:

```bash
npm run dev
```

**Khởi động Server Localhost:**
Cấu hình Document Root trỏ tới thư mục `/public`.

Nếu dùng PHP built-in server (chỉ để test):

```bash
php -S localhost:8080 -t public
```

Truy cập ứng dụng: [http://localhost:8080](http://localhost:8080)

---

## 🔹 Cấu trúc thư mục chính

```
Electro/
├── public/             # Thư mục gốc server
├── src/                # Source code PHP
├── config/             # File cấu hình .env, config DB
├── database/           # Migration và seeder
├── node_modules/       # Frontend packages (ignored)
├── vendor/             # PHP packages (ignored)
├── dist/               # Build output (ignored)
├── .gitignore
└── README.md
```

---

## 🔹 Quy tắc Git

* Không commit các thư mục: `node_modules`, `vendor`, `dist`, `cache`, `logs` hoặc file `.env`.
* Sử dụng `.gitignore` để tránh commit file lớn và nhạy cảm.

---

## 🔹 Liên hệ

* GitHub: [nhatthang-hedgehog](https://github.com/nhatthang-hedgehog)
