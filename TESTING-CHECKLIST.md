# ✅ CHECKLIST TESTING - Ikuti STEP BY STEP

## ▶️ PRE-FLIGHT CHECK

### Before Testing - Verifikasi Dulu!

- [ ] **Server Java Running**
  - Buka terminal tempat Java berjalan
  - Cari text: "Tomcat started on port 8081"
  - Cari text: "Started DemoApplication in X seconds"
  - Status: 🟢 JIKA ADA KEDUANYA

- [ ] **Port 8081 Tidak Error**
  - Di terminal Java TIDAK ada error message
  - TIDAK ada "Address already in use"
  - TIDAK ada "Connection refused"

- [ ] **Postman Installed**
  - Sudah download dari postman.com
  - Sudah install dan bisa dibuka
  - Versi terbaru (recommended)

- [ ] **Internet Connection**
  - Bisa akses localhost
  - Pastikan VPN/proxy tidak menggangu

---

## 1️⃣ IMPORT POSTMAN COLLECTION

### Langkah:
- [ ] Buka Postman
- [ ] Klik tombol **"Import"** (top-left)
- [ ] Klik **"Upload Files"**
- [ ] Cari & pilih: `d:\login_registrasi_BE\Authentication-API.postman_collection.json`
- [ ] Klik **"Import"**

### Verifikasi:
- [ ] Di sidebar kiri, ada folder "🔐 Login & Registrasi API - Spring Security JWT"
- [ ] Di dalam folder ada 6 requests:
  - [ ] 1️⃣ SIGNUP - Daftar User Baru
  - [ ] 2️⃣ LOGIN - Login dengan Username & Password
  - [ ] 3️⃣ TEST PROTECTED - Pakai Token
  - [ ] 4️⃣ REFRESH TOKEN - Dapatkan Token Baru
  - [ ] ❌ ERROR TEST - Duplicate Username
  - [ ] ❌ ERROR TEST - Wrong Password

---

## 2️⃣ CREATE ENVIRONMENT (OPSIONAL)

### Langkah:
- [ ] Klik icon **Settings** (gear icon, top-right)
- [ ] Klik **"Environments"**
- [ ] Klik **"Create"**
- [ ] Nama: **"Localhost"**
- [ ] Tambah Variables:
  - [ ] Var 1: Name = `base_url` | Value = `http://localhost:8081`
  - [ ] Var 2: Name = `auth_token` | Value = (kosong, akan auto-fill)
  - [ ] Var 3: Name = `refresh_token` | Value = (kosong, akan auto-fill)
- [ ] Klik **"Save"**
- [ ] Di top-right, pilih environment: **"Localhost"**

### Verifikasi:
- [ ] Environment sudah dipilih (dropdown di top-right)
- [ ] Status jaadi "Localhost" bukan "No Environment"

---

## 3️⃣ TEST SIGNUP

### Request Details:
- [ ] Klik request: **"1️⃣ SIGNUP - Daftar User Baru"**
- [ ] Verifikasi:
  - [ ] Method: **POST** ✅
  - [ ] URL: `http://localhost:8081/api/auth/signup` ✅
  - [ ] Header: `Content-Type: application/json` ✅
  - [ ] Body ada & valid JSON ✅

### Send Request:
- [ ] Klik tombol **"Send"**
- [ ] Tunggu response muncul

### Verifikasi Response:

#### Status Code:
- [ ] Status: **201 Created** ✅ (BENAR!)
- [ ] Jika 400/500: ERROR - cek console log server

#### Response Body:
- [ ] Response ada `token` field
- [ ] Response ada `refreshToken` field  
- [ ] Response ada `username` field
- [ ] Response ada `email` field
- [ ] Response ada `roles` field = `["ROLE_USER"]`

#### Token Saved:
- [ ] Di bottom (Test Results), lihat message: "✅ Token Saved! Use it in next requests"
- [ ] Di environment, `auth_token` sudah terisi

### If Error:

**Status 400 - Duplicate Username:**
- [ ] Username sudah pernah digunakan
- [ ] **FIX:** Ubah username di Body ke yang unik (tambah angka/timestamp)

**Status 500 - Server Error:**
- [ ] Cek log server di terminal
- [ ] Restart server jika perlu

**Connection refused:**
- [ ] Server tidak running
- [ ] **FIX:** Start server di terminal baru

---

## 2️⃣ TEST LOGIN

### Request Details:
- [ ] Klik request: **"2️⃣ LOGIN - Login dengan Username & Password"**
- [ ] **PENTING:** Ubah body terlebih dulu!
  - [ ] Ubah `username` sesuai dengan yang di SIGNUP
  - [ ] Ubah `password` sesuai dengan yang di SIGNUP

### Verifikasi Sebelum Send:

- [ ] URL: `http://localhost:8081/api/auth/login` ✅
- [ ] Method: **POST** ✅
- [ ] Body JSON valid:
  ```json
  {
    "username": "postman_user_xxxxx",  // username dari signup
    "password": "PostmanPass123"        // password dari signup
  }
  ```

### Send Request:
- [ ] Klik **"Send"**

### Verifikasi Response:

#### Status Code:
- [ ] Status: **200 OK** ✅ (BENAR!)

#### Response Body:
- [ ] Response ada `token` field (panjang ~180 karakter)
- [ ] Response ada `refreshToken` field
- [ ] Response ada `username` = username yang di-login
- [ ] Response ada `email`
- [ ] Response ada `roles`

#### Token Auto-Saved:
- [ ] Di Test Results: "✅ Login berhasil! Token sudah tersimpan"
- [ ] Di Environment, `auth_token` & `refresh_token` update

### If Error:

**Status 401 - Bad Credentials:**
- [ ] Username/password salah
- [ ] **FIX:** Verifikasi username & password di Body
- [ ] **FIX:** Bisa retry signup untuk user baru

**Status 400 - User not found:**
- [ ] Username tidak ada di database
- [ ] **FIX:** Do signup dulu

---

## 3️⃣ TEST PROTECTED ENDPOINT

### Request Details:
- [ ] Klik request: **"3️⃣ TEST PROTECTED - Pakai Token"**
- [ ] JANGAN ubah apapun - token otomatis terisi

### Verifikasi:

- [ ] Method: **GET** ✅
- [ ] URL: `http://localhost:8081/api/auth/test` ✅
- [ ] Header: `Authorization: Bearer {{auth_token}}`
  - Verifikasi: environment variable auto-replaced
- [ ] TIDAK ada Body ✅

### Send Request:
- [ ] Klik **"Send"**

### Expected Response:

#### Status Code:
- [ ] Status: **200 OK** ✅

#### Response Body:
- [ ] Response: 
  ```json
  {
    "message": "Test successful"
  }
  ```

### If Error:

**Status 401 - Unauthorized:**
- [ ] Token tidak valid atau sudah expired
- [ ] **FIX:** Login lagi untuk dapat token baru

**Status 403 - Forbidden:**
- [ ] Tidak ada Authorization header
- [ ] **FIX:** Pastikan header ad: `Authorization: Bearer {token}`

---

## 4️⃣ TEST REFRESH TOKEN

### Request Details:
- [ ] Klik request: **"4️⃣ REFRESH TOKEN - Dapatkan Token Baru"**
- [ ] Refresh token otomatis diambil dari environment

### Verifikasi:

- [ ] Method: **POST** ✅
- [ ] URL: `http://localhost:8081/api/auth/refresh-token?refreshToken={{refresh_token}}`
- [ ] Header: `Content-Type: application/json` ✅
- [ ] TIDAK ada Body ✅

### Send Request:
- [ ] Klik **"Send"**

### Expected Response:

#### Status Code:
- [ ] Status: **200 OK** ✅

#### Response Body:
- [ ] Response ada `token` field (NEW token)
- [ ] Response ada `refreshToken` field
- [ ] Response ada `username`
- [ ] Token berbeda dari yang sebelumnya ✅

#### Token Updated:
- [ ] Di Test Results: "✅ Token berhasil di-refresh!"
- [ ] Environment `auth_token` update dengan token baru

### If Error:

**Status 401 - Invalid token:**
- [ ] Refresh token sudah expired (> 7 hari)
- [ ] **FIX:** Login lagi

---

## 5️⃣ TEST ERROR SCENARIOS (OPSIONAL)

### Error Test 1: Duplicate Username

- [ ] Klik request: **"❌ ERROR TEST - Duplicate Username"**
- [ ] Klik **"Send"**

### Verifikasi:

- [ ] Status: **400 Bad Request** ✅
- [ ] Response message: "Username already exists" ✅

### Error Test 2: Wrong Password

- [ ] Klik request: **"❌ ERROR TEST - Wrong Password"**
- [ ] Ubah `username` ke user yang ada
- [ ] Klik **"Send"**

### Verifikasi:

- [ ] Status: **401 Unauthorized** ✅
- [ ] Response message berisi: "Bad credentials" atau "Login failed" ✅

---

## ✨ FINAL VERIFICATION

### All Tests Passed? Check:

- [ ] ✅ Signup - Status 201
- [ ] ✅ Login - Status 200 + token
- [ ] ✅ Protected Endpoint - Status 200 + "Test successful"
- [ ] ✅ Refresh Token - Status 200 + new token
- [ ] ✅ Error handling - Status 400/401 appropriately

### Result:
- [ ] 🎉 **SEMUA BERJALAN SEMPURNA!**
- [ ] API siap untuk production/deployment
- [ ] Security features working correctly
- [ ] Documentation complete

---

## 🎬 NEXT STEPS

- [ ] Simpan Postman workspace untuk reuse
- [ ] Export environment untuk sharing
- [ ] Setup dalam aplikasi frontend (React/Vue/etc)
- [ ] Deploy ke production server
- [ ] Configure MySQL (opsional, saat ini pakai H2)

---

## 📞 TROUBLESHOOTING

| Problem | Solution |
|---------|----------|
| Connection refused | Restart server (java -jar ...) |
| Duplicate username | Change username ke unique |
| Invalid token | Do login lagi |
| Token expired | Use refresh token atau login baru |
| CORS error | CORS sudah configured, check URL |
| Postman timeout | Settings > increase timeout to 30s |
| 500 server error | Check server logs/console |

---

**Selamat! Jika semua checklist ✅, berarti API sudah FULLY WORKING!** 🚀
