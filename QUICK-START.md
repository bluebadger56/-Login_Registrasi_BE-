# 🚀 Quick Start Guide - Login & Registrasi API

## ⚡ Quick Setup (5 Menit)

### Step 1: Setup Database

**Option A - MySQL Command Line:**
```bash
mysql -u root -p < setup.sql
```

**Option B - Manual:**
```sql
CREATE DATABASE login_registrasi_db;
```

### Step 2: Update Configuration

Edit `backend-c/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/login_registrasi_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

### Step 3: Build & Run

```bash
cd backend-c
mvn clean install
mvn spring-boot:run
```

Server berjalan di: **http://localhost:8081**

## 📝 API Testing (Gunakan Postman)

### 1️⃣ Signup

```
POST http://localhost:8081/api/auth/signup
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com",
  "password": "Password123",
  "fullName": "John Doe"
}
```

**Response:**
```json
{
  "token": "eyJh...",
  "refreshToken": "eyJh...",
  "type": "Bearer",
  "id": 1,
  "username": "john",
  "email": "john@example.com",
  "roles": ["ROLE_USER"]
}
```

### 2️⃣ Login

```
POST http://localhost:8081/api/auth/login
Content-Type: application/json

{
  "username": "john",
  "password": "Password123"
}
```

### 3️⃣ Use Token

Copy token dari response, kemudian gunakan di header:

```
GET http://localhost:8081/api/auth/test
Authorization: Bearer eyJh...
```

## 🔑 Default Roles

| Role | Deskripsi |
|------|-----------|
| ROLE_USER | User biasa (default saat signup) |
| ROLE_ADMIN | Administrator |
| ROLE_MODERATOR | Moderator |

## ❌ Common Errors & Solutions

| Error | Solusi |
|-------|--------|
| Connection refused | Pastikan MySQL running |
| Database not found | Jalankan `setup.sql` |
| Invalid credentials | Cek username & password |
| Expired token | Gunakan refresh token |
| Port 8081 in use | Ubah port di `application.properties` |

## 📊 Database Tables

**users** - Menyimpan data pengguna
**roles** - Menyimpan daftar roles (ROLE_USER, ROLE_ADMIN, ROLE_MODERATOR)
**user_roles** - Relationship antara user dan roles

## 🎯 Next Steps

1. ✅ Daftar user baru
2. ✅ Login dengan credentials
3. ✅ Copy token ke Authorization header
4. ✅ Test API endpoints
5. ✅ Gunakan refresh token untuk mendapatkan token baru

## 💡 Tips

- **Token Expiration**: 24 jam (dapat diubah di `application.properties`)
- **Refresh Token**: 7 hari
- **Password**: Minimal 8 karakter (direkomendasikan)
- **Username**: Harus unik, tidak ada space
- **Email**: Harus format email valid dan unik

## 🆘 Bantuan

Jika ada error:

1. Cek logs di console
2. Verifikasi database connection
3. Pastikan semua dependencies terinstall: `mvn clean install`
4. Restart aplikasi

---

**Selamat! Sistem Login & Registrasi Anda sudah siap digunakan! 🎉**
