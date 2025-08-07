# 🚀 Hướng dẫn Deploy LuxeAura Website

## 📋 Chuẩn bị

### 1. File đã sẵn sàng
- ✅ `LuxeAura-Website.zip` - File nén chứa toàn bộ dự án
- ✅ Database SQL file: `database/shop_quanao.sql`

## 🌐 Phương pháp 1: Shared Hosting (Khuyến nghị)

### Bước 1: Đăng ký hosting
**Các nhà cung cấp hosting phổ biến:**
- **Hostinger**: https://www.hostinger.com/ (Từ $2.99/tháng)
- **000webhost**: https://000webhost.com/ (Miễn phí)
- **InfinityFree**: https://infinityfree.net/ (Miễn phí)

### Bước 2: Upload files
1. Đăng nhập vào cPanel
2. Mở **File Manager**
3. Upload file `LuxeAura-Website.zip` vào thư mục `public_html`
4. Extract file ZIP
5. Xóa file ZIP sau khi extract

### Bước 3: Tạo database
1. Vào **phpMyAdmin** trong cPanel
2. Tạo database mới (ví dụ: `luxeaura_db`)
3. Import file `database/shop_quanao.sql`

### Bước 4: Cấu hình kết nối database
Chỉnh sửa file `database/config.php`:

```php
<?php
define('HOST', 'localhost'); // Thường là localhost
define('USERNAME', 'your_db_username'); // Tên user database
define('PASSWORD', 'your_db_password'); // Mật khẩu database
define('DATABASE', 'luxeaura_db'); // Tên database đã tạo
```

### Bước 5: Cấu hình domain
- Nếu có domain riêng: Trỏ domain về hosting
- Nếu dùng subdomain: Truy cập qua subdomain được cung cấp

## ☁️ Phương pháp 2: VPS (Nâng cao)

### Bước 1: Thuê VPS
- **DigitalOcean**: https://www.digitalocean.com/
- **Vultr**: https://www.vultr.com/
- **Linode**: https://www.linode.com/

### Bước 2: Cài đặt LAMP Stack
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install apache2 mysql-server php php-mysql php-curl php-gd php-mbstring

# CentOS/RHEL
sudo yum install httpd mysql-server php php-mysql php-curl php-gd php-mbstring
```

### Bước 3: Upload files
```bash
# Sử dụng SCP hoặc SFTP
scp -r LuxeAura-Website.zip user@your-server-ip:/var/www/html/
```

### Bước 4: Cấu hình Apache
```apache
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot /var/www/html
    <Directory /var/www/html>
        AllowOverride All
    </Directory>
</VirtualHost>
```

## 🔧 Cấu hình quan trọng

### 1. File permissions
```bash
chmod 755 /path/to/website
chmod 644 /path/to/website/*.php
chmod 755 /path/to/website/admin/product/uploads/
```

### 2. PHP settings
Đảm bảo các extension PHP được bật:
- `php-mysql`
- `php-curl`
- `php-gd`
- `php-mbstring`

### 3. Security
- Thay đổi mật khẩu admin mặc định
- Cấu hình SSL certificate
- Bật firewall

## 🐛 Troubleshooting

### Lỗi thường gặp:
1. **Database connection failed**
   - Kiểm tra thông tin kết nối database
   - Đảm bảo database đã được tạo

2. **500 Internal Server Error**
   - Kiểm tra file permissions
   - Xem error log trong cPanel

3. **404 Not Found**
   - Kiểm tra đường dẫn files
   - Cấu hình .htaccess (nếu cần)

## 📞 Hỗ trợ
- **Hostinger Support**: https://www.hostinger.com/contact
- **000webhost Forum**: https://community.000webhost.com/

## 🔗 Links hữu ích
- **GitHub Repository**: https://github.com/phubeoi/luxeaurea-web-ban-quan-ao-nam
- **PHP Documentation**: https://www.php.net/docs.php
- **MySQL Documentation**: https://dev.mysql.com/doc/ 