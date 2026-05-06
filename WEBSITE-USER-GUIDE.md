# 🌐 PANDUAN LENGKAP - WEBSITE LOGIN & REGISTRASI

## 📋 Daftar Isi
1. [Cara Membuka Website](#cara-membuka)
2. [Fitur-Fitur Utama](#fitur-utama)
3. [Panduan Registrasi](#panduan-registrasi)
4. [Panduan Login](#panduan-login)
5. [Dashboard Pengguna](#dashboard)
6. [Troubleshooting](#troubleshooting)

---

## 🖥️ Cara Membuka Website {#cara-membuka}

### Desktop / Laptop
1. **Buka Chrome Browser** (atau Edge, Firefox)
2. **Ketik URL** di address bar: `http://localhost:8081`
3. **Tekan Enter** atau klik tombol Go
4. Halaman akan tampil dengan otomatis

### Akses Langsung
- **Home Page:** http://localhost:8081
- **Login Page:** http://localhost:8081/login.html
- **Registrasi Page:** http://localhost:8081/register.html
- **Dashboard:** http://localhost:8081/dashboard.html (setelah login)

---

## ✨ Fitur-Fitur Utama {#fitur-utama}

### 🏠 Home Page
Halaman awal yang menampilkan:
- ✅ Pilihan tombol LOGIN atau REGISTRASI
- ✅ Informasi fitur keamanan sistem
- ✅ Persyaratan teknis yang diperlukan

### ✏️ Halaman Registrasi
Untuk membuat akun baru dengan:
- ✅ Nama Lengkap
- ✅ Username (unik, min 3 karakter)
- ✅ Email (unik, format valid)
- ✅ Password (min 6 karakter)
- ✅ Konfirmasi Password

### 📝 Halaman Login
Untuk masuk ke akun dengan:
- ✅ Username
- ✅ Password
- ✅ Validasi input real-time

### 📊 Dashboard
Setelah login, Anda bisa:
- ✅ Melihat informasi profile Anda
- ✅ Lihat Access Token
- ✅ Refresh Token jika diperlukan
- ✅ Test protected endpoint
- ✅ Logout dari akun

---

## 🆕 Panduan Registrasi {#panduan-registrasi}

### Langkah-Langkah:

#### 1. **Buka Halaman Registrasi**
   - Dari home page, klik tombol **"✏️ REGISTRASI"**
   - Atau buka: `http://localhost:8081/register.html`

#### 2. **Isi Form Registrasi**

   **Nama Lengkap:**
   - Ketik nama lengkap Anda
   - Minimal 3 karakter
   - Contoh: "Ahmad Suryanto"

   **Username:**
   - Ketik username unik (belum pernah dipakai)
   - Minimal 3 karakter, maksimal 20 karakter
   - Hanya huruf, angka, underscore, dash
   - Contoh: "ahmad_dev", "user123"

   **Email:**
   - Ketik email yang valid
   - Format: nama@domain.com
   - Harus unik (belum terdaftar sebelumnya)
   - Contoh: "ahmad@example.com"

   **Password:**
   - Ketik password minimal 6 karakter
   - Sebaiknya kombinasi huruf, angka, symbol
   - Contoh: "Password123!"

   **Konfirmasi Password:**
   - Ulangi password yang sama persis
   - Harus cocok dengan password di atas

#### 3. **Review Data**
   - Pastikan semua field sudah diisi
   - Periksa kembali username dan email

#### 4. **Klik Tombol "DAFTAR AKUN"**
   - Form akan divalidasi
   - Jika ada error, pesan akan muncul
   - Jika berhasil, Anda akan otomatis login

#### 5. **Redirect ke Dashboard**
   - Setelah registrasi berhasil
   - Anda akan diarahkan ke Dashboard dalam 2 detik
   - Token sudah tersimpan otomatis

### ⚠️ Pesan Error & Solusi:

| Error | Penyebab | Solusi |
|-------|---------|--------|
| "Semua field harus diisi!" | Ada field kosong | Isi semua field |
| "Username sudah terdaftar" | Username sudah ada | Gunakan username lain |
| "Format email tidak valid" | Email format salah | Gunakan format: abc@def.com |
| "Password tidak cocok!" | Password berbeda | Pastikan password sama |
| "Username minimal 3 karakter" | Username terlalu pendek | Username minimal 3 karakter |
| "Email sudah terdaftar" | Email sudah ada | Gunakan email lain |

---

## 🔐 Panduan Login {#panduan-login}

### Langkah-Langkah:

#### 1. **Buka Halaman Login**
   - Dari home page, klik tombol **"📝 LOGIN"**
   - Atau buka: `http://localhost:8081/login.html`

#### 2. **Isi Username & Password**

   **Username:**
   - Ketik username akun Anda
   - Username yang digunakan saat registrasi

   **Password:**
   - Ketik password akun Anda
   - Sesuai dengan password saat registrasi

#### 3. **Klik Tombol "LOGIN"**
   - Form akan divalidasi
   - Pesan loading "⏳ Loading... Mohon tunggu" akan muncul
   - Tunggu proses autentikasi selesai

#### 4. **Tunggu Proses**
   - Server akan verifikasi credentials
   - Token JWT akan digenerate
   - Pesan success akan muncul

#### 5. **Redirect ke Dashboard**
   - Setelah login berhasil
   - Anda akan diarahkan ke Dashboard dalam 2 detik

### ⚠️ Pesan Error & Solusi:

| Error | Penyebab | Solusi |
|-------|---------|--------|
| "Username dan password harus diisi!" | Field kosong | Isi username dan password |
| "Bad credentials" | Username/password salah | Cek kembali username/password |
| "User not found" | Username tidak terdaftar | Registrasi akun baru |
| "Login gagal!" | Ada error di server | Coba lagi beberapa saat |
| "Password minimal 3 karakter" | Password terlalu pendek | Gunakan password yang benar |

---

## 📊 Dashboard Pengguna {#dashboard}

### Halaman Dashboard
Setelah login, Anda akan melihat dashboard dengan informasi:

#### 👤 **Informasi Pengguna**
```
Username:    ahmad_dev
Email:       ahmad@example.com
Nama:        Ahmad Suryanto
Role:        ROLE_USER
Status:      ✅ Aktif
```

#### 🔑 **Token Information**
- **Access Token:** JWT token untuk akses API
- **Token Validity:** Valid 24 jam dari login
- **Action:** Bisa di-refresh atau disalin

#### 🧪 **Test Protected Endpoint**
- Tombol untuk test apakah JWT token berfungsi
- Klik tombol "🔒 Test Protected Endpoint"
- Jika berhasil: ✅ Token authentication working
- Jika gagal: ❌ Token sudah expired

#### ⚙️ **Aksi-Aksi:**

**1. Copy Token**
```
1. Klik tombol "📋 Copy" di Token Information
2. Token akan disalin ke clipboard
3. Bisa digunakan untuk API testing
```

**2. Refresh Token**
```
1. Klik tombol "🔄 Refresh Token"
2. Token baru akan digenerate
3. Session diperpanjang 7 hari ke depan
```

**3. Test Protected Endpoint**
```
1. Klik tombol "🔒 Test Protected Endpoint"
2. Tunggu response dari server
3. Hasil test akan ditampilkan di bawah
```

**4. Logout**
```
1. Klik tombol "Logout" di navbar
2. Konfirmasi dengan klik "OK"
3. Anda akan kembali ke halaman login
4. Token dihapus dari browser
```

---

## 🔧 Troubleshooting {#troubleshooting}

### ❌ Website Tidak Bisa Diakses

**Error: "Connection refused" atau "Server tidak merespon"**

**Penyebab:** Server Java tidak running

**Solusi:**
1. Buka terminal / PowerShell
2. Jalankan command:
   ```bash
   cd d:\login_registrasi_BE\backend-c
   java -jar target/demo-0.0.1-SNAPSHOT.jar
   ```
3. Tunggu sampai muncul text: "Tomcat started on port 8081"
4. Refresh browser (F5)

---

### ❌ Halaman Kosong / Tidak Ada Konten

**Penyebab:** CSS/JS tidak ter-load

**Solusi:**
1. Buka Developer Tools (F12 / Ctrl+Shift+I)
2. Pergi ke tab "Console"
3. Cek apakah ada error merah
4. Jika file tidak ter-load:
   - Refresh: Ctrl+F5 (hard refresh)
   - Clear cache: Ctrl+Shift+Delete
   - Jalankan lagi

---

### ❌ Registrasi Gagal "Username sudah ada"

**Penyebab:** Username sudah terdaftar sebelumnya

**Solusi:**
- Gunakan username yang berbeda
- Contoh: tambahkan angka/timestamp di belakang
- Misal: "ahmad_dev_123" atau "ahmad_2026"

---

### ❌ Login Gagal "Bad credentials"

**Penyebab:** Username atau password salah

**Solusi:**
1. Periksa Username & Password yang diketik
2. Perhatikan CAPS LOCK (case-sensitive)
3. Jika lupa password:
   - Registrasi akun baru dengan email/username berbeda
   - Data lama tidak bisa direcovery

---

### ❌ Token Test Gagal

**Error: "401 Unauthorized" atau "Invalid token"**

**Penyebab:** 
- Token sudah expired (> 24 jam)
- Session browser sudah di-clear

**Solusi:**
1. Klik tombol "🔄 Refresh Token" untuk generate token baru
2. Atau:
   - Logout (klik tombol "Logout")
   - Login lagi
   - Token baru akan digenerate otomatis

---

### ❌ Browser Crash / Hang

**Penyebab:** Terlalu banyak tab/data berat

**Solusi:**
1. Tutup tab lain yang tidak perlu
2. Restart browser
3. Buka hanya satu tab untuk aplikasi
4. Jika masih hang, clear cache browser

---

### ❌ Email Sudah Terdaftar

**Error: "Email sudah terdaftar"**

**Penyebab:** Email dipakai di akun lain

**Solusi:**
1. Gunakan email yang berbeda
2. Contoh: tambahkan angka di email
   - ahmad@example.com → ahmad123@example.com
   - atau gunakan email provider lain (gmail, yahoo, dll)

---

## 📱 Tips & Tricks

### ✅ Keamanan

1. **Jangan share token Anda** dengan orang lain
2. **Clear browser cache** setelah logout
3. **Gunakan password yang kuat:**
   - Min 8 karakter
   - Ada huruf besar, kecil, angka, symbol
   - Contoh: "Ahmad@2026Pass123"

### ✅ Efisiensi

1. **Bookmark halaman:**
   - Bookmark: http://localhost:8081
   - Akses lebih cepat

2. **Gunakan Private/Incognito Mode** untuk test multiple users:
   - Ctrl+Shift+N (Chrome)
   - Setiap window = user berbeda

3. **Copy Token untuk API Testing:**
   - Di dashboard, klik "📋 Copy" token
   - Gunakan di Postman/curl untuk API testing

### ✅ Maintenance

1. **Refresh page jika ada perubahan:**
   - Ctrl+F5 (hard refresh)

2. **Clear console errors:**
   - F12 → Console tab
   - Ignore CORS/HTTPS warnings jika localhost

3. **Restart server jika perlu:**
   - taskkill /F /IM java.exe
   - java -jar target/demo-0.0.1-SNAPSHOT.jar

---

## 📞 Support & Bantuan

### Jika Ada Error:

1. **Catat pesan error yang muncul**
2. **Lihat tab Console (F12)**
3. **Cek log server di terminal**
4. **Coba restart server**

### Informasi Sistem:

- **Server:** http://localhost:8081
- **Database:** H2 (in-memory)
- **Framework:** Spring Boot 3.5.11
- **Security:** JWT HS512
- **Password Hashing:** BCrypt

---

## 🎯 Quick Links

| Link | Deskripsi |
|------|-----------|
| http://localhost:8081 | Home page |
| http://localhost:8081/login.html | Login page |
| http://localhost:8081/register.html | Registrasi page |
| http://localhost:8081/dashboard.html | Dashboard (after login) |
| http://localhost:8081/api/auth/login | Login API endpoint |
| http://localhost:8081/api/auth/signup | Signup API endpoint |

---

## 🎉 Selamat!

Anda sudah memiliki sistem Login & Registrasi yang **fully functional** dengan:
- ✅ User authentication
- ✅ JWT security
- ✅ Beautiful UI
- ✅ Form validation
- ✅ Error handling
- ✅ Token management

**Silakan gunakan website ini untuk testing atau development! 🚀**

---

**Last Updated:** April 7, 2026  
**Version:** 1.0  
**Status:** ✅ Production Ready
