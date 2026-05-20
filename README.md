# InventarisPro Deployment Guide

Panduan lengkap instalasi dan deployment aplikasi Laravel **InventarisPro** menggunakan:

- VirtualBox
- Proxmox VE
- LXC Ubuntu 24.04
- aaPanel
- Apache
- MariaDB/MySQL
- Laravel

---

# FASE 1 — Fondasi Infrastruktur (VirtualBox & Proxmox)

## 1. Pengaturan Jaringan pada Komputer Host

Pastikan laptop (Host) sudah terkoneksi ke internet menggunakan salah satu metode berikut:

- Hotspot Wi-Fi dari HP
- USB Tethering

### Tujuan

- Memberikan akses internet ke VirtualBox
- Memungkinkan VM mendapatkan IP dari jaringan HP

---

## 2. Pembuatan Virtual Machine di VirtualBox

Buat VM baru dengan konfigurasi berikut:

| Parameter | Nilai |
|---|---|
| Name | Proxmox-Server |
| Type | Linux |
| Version | Debian (64-bit) |
| RAM | 2048 MB |
| Storage | 20 GB |
| Disk Type | VDI |

---

## 3. Konfigurasi Network VirtualBox

Masuk ke:

```bash
Settings → Network
```

Konfigurasi:

| Parameter | Nilai |
|---|---|
| Attached to | Bridged Adapter |
| Name | Adapter aktif (Wi-Fi / USB Tethering) |
| Promiscuous Mode | Allow All |

### Tujuan

Agar VM Proxmox mendapatkan IP dalam satu segmen dengan Host.

---

## 4. Instalasi Proxmox

Mount file ISO Proxmox melalui:

```bash
Settings → Storage
```

Lanjutkan instalasi hingga tahap konfigurasi network.

### Konfigurasi Network

| Parameter | Nilai |
|---|---|
| Hostname | proxmox.local |
| IP Address | 192.168.42.226 |
| Gateway | 192.168.42.129 |
| DNS | 192.168.42.129 |

Selesaikan instalasi hingga muncul login terminal.

---

# FASE 2 — Membangun Web Server (LXC Ubuntu)

## 1. Akses Dashboard Proxmox

Buka browser:

```bash
https://192.168.42.226:8006
```

Login menggunakan:

| Parameter | Nilai |
|---|---|
| Username | root |
| Password | password saat instalasi |

---

## 2. Download Template Ubuntu

Navigasi:

```bash
local (proxmox) → CT Templates
```

Download template:

```bash
ubuntu-24.04-standard
```

---

## 3. Pembuatan Container Ubuntu

Klik:

```bash
Create CT
```

### General

| Parameter | Nilai |
|---|---|
| Hostname | server-atk |
| Password | ubuntu123 |

### Template

Pilih template Ubuntu 24.04.

### Disk, CPU, Memory

| Parameter | Nilai |
|---|---|
| Disk | 8 GB |
| CPU | 2 Core |
| Memory | 1048 MB |

### Network

| Parameter | Nilai |
|---|---|
| Bridge | vmbr0 |
| IPv4 | DHCP |

Klik `Finish`.

---

## 4. Menjalankan Container

Start container lalu buka menu Console.

Cek IP Address:

```bash
ip a
```

Contoh IP:

```bash
192.168.42.97
```

IP tersebut akan digunakan sebagai alamat web server.

---

# FASE 3 — Instalasi aaPanel

## 1. Install aaPanel

Jalankan:

```bash
wget -O install.sh http://www.aapanel.com/script/install-ubuntu_6.0_en.sh && sudo bash install.sh aapanel
```

Catat:

- URL Login
- Username
- Password

---

## 2. Konfigurasi Awal aaPanel

Login ke aaPanel lalu pilih:

```bash
Single Webserver Model
```

### Quick Install

| Software | Versi |
|---|---|
| Apache | 2.4 |
| MariaDB/MySQL | 10.5 |
| PHP | 8.3 |
| phpMyAdmin | 5.2 |

Klik:

```bash
One-click Install
```

---

## 3. Install PHP Extension fileinfo

Masuk ke:

```bash
App Store → PHP 8.3 → Settings
```

Install extension:

```bash
fileinfo
```

---

## 4. Membuat Database

Masuk ke:

```bash
Databases → Add Database
```

Konfigurasi:

| Parameter | Nilai |
|---|---|
| Database Name | db_inventory |
| Username | db_inventory |
| Password | rahasia123 |

---

# FASE 4 — Deployment Laravel (InventarisPro)

## 1. Clone Repository

```bash
cd /www/wwwroot

mkdir 192.168.42.97

cd 192.168.42.97

git clone https://github.com/IamImam7/project_management.git .
```

---

## 2. Install Composer & Dependency

```bash
apt install php8.3-xml

apt install composer -y

composer install

composer -V

composer install --optimize-autoloader --ignore-platform-req=ext-fileinfo

apt update
```

Jika muncul konfirmasi superuser:

```bash
yes
```

---

## 3. Konfigurasi File Environment

```bash
cp .env.example .env
```

---

## 4. Konfigurasi Database Laravel

Edit file:

```bash
/www/wwwroot/192.168.42.97/.env
```

Sesuaikan:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_inventory
DB_USERNAME=db_inventory
DB_PASSWORD=rahasia123
```

---

## 5. Generate Key & Migrasi Database

```bash
php artisan key:generate

apt install php8.3-mysql

php artisan migrate:fresh --seed

php artisan storage:link
```

---

## 6. Permission Folder

```bash
chown -R www:www /www/wwwroot/192.168.42.97

chmod -R 755 /www/wwwroot/192.168.42.97

chmod -R 775 /www/wwwroot/192.168.42.97/storage

chmod -R 775 /www/wwwroot/192.168.42.97/bootstrap/cache
```

---

# FASE 5 — Konfigurasi Apache

Masuk ke:

```bash
aaPanel → Website → Add Site
```

Isi Domain/IP:

```bash
192.168.42.97
```

### Konfigurasi Website

| Parameter | Nilai |
|---|---|
| Site Directory | /www/wwwroot/192.168.42.97 |
| Running Directory | /public |
| URL Rewrite | laravel / current |

Klik:

```bash
Save
```

---

# FASE 6 — Build Frontend

Install Node.js dan build frontend:

```bash
apt install npm

npm install

npm run build
```

Jika diminta konfirmasi:

```bash
Y
```

---

# FASE 7 — Import Data Inventaris

Masuk ke:

```bash
aaPanel → Databases → Manager
```

Buka phpMyAdmin lalu pilih database:

```bash
db_inventory
```

Masuk ke tab:

```bash
SQL
```

Paste seluruh script SQL lalu klik:

```bash
Go
```

---

# FASE 8 — Pemberian Role Administrator

Buka aplikasi:

```bash
http://192.168.42.97
```

Register akun baru.

Masuk terminal Ubuntu:

```bash
cd /www/wwwroot/192.168.42.97

php artisan tinker
```

Jalankan:

```php
$user = \App\Models\User::find(3);

$user->assignRole('Admin');

exit;
```

Sesuaikan ID user sesuai akun yang dibuat.

---

# Final Checklist

Pastikan seluruh komponen berikut berjalan dengan baik:

- [x] Virtual Machine Proxmox berjalan normal
- [x] Container Ubuntu dapat diakses
- [x] aaPanel berhasil terinstal
- [x] Apache aktif
- [x] Database MariaDB/MySQL terkoneksi
- [x] Laravel migrate berhasil
- [x] Storage link berhasil dibuat
- [x] Permission folder telah dikonfigurasi
- [x] Frontend berhasil dibuild
- [x] Data ATK berhasil diimport
- [x] Role Administrator berhasil diberikan

---

# Teknologi yang Digunakan

- Proxmox VE
- Ubuntu 24.04 LXC
- Apache 2.4
- MariaDB 10.5
- PHP 8.3
- Laravel
- aaPanel
- VirtualBox

---

# Repository

Source code:

```bash
https://github.com/IamImam7/project_management
```