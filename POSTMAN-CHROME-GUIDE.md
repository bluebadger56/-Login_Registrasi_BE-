# 📖 Panduan Lengkap - Postman & Chrome Testing

## 🔴 PENTING: Server Harus Running

Server Spring Boot harus tetap berjalan di terminal. Pastikan:
```
✅ Terminal Java masih berjalan
✅ Status: "Started DemoApplication in 4.296 seconds"
✅ Port: 8081
```

---

## 🚀 CARA TEST DI POSTMAN (LENGKAP)

### LANGKAH 1: Download & Install Postman
- Kunjungi: https://www.postman.com/downloads/
- Download untuk Windows
- Install dan buka Postman

### LANGKAH 2: Buat Workspace Baru
1. Buka Postman
2. Klik "+" atau "New Request"
3. Buat folder bernama "Auth API"

---

## 📝 TEST 1: SIGNUP (Daftar User Baru)

### Caranya:
1. **Klik** "New Request"
2. **Nama Request:** Signup User
3. **Method:** Pilih `POST` (dropdown di kiri)
4. **URL:** Copy-paste ini:
```
http://localhost:8081/api/auth/signup
```

5. **Tab "Headers"** - Tambah:
   - Key: `Content-Type`
   - Value: `application/json`

6. **Tab "Body"** - Pilih "raw", tipe "JSON", paste ini:
```json
{
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "password": "Password123",
  "fullName": "Test User"
}
```

7. **Klik "Send"** 

### ✅ Expected Response (201):
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "roles": ["ROLE_USER"]
}
```

---

## 📝 TEST 2: LOGIN (Login User)

### Caranya:
1. **Klik** "New Request"
2. **Nama Request:** Login User
3. **Method:** `POST`
4. **URL:**
```
http://localhost:8081/api/auth/login
```

5. **Tab "Headers":**
   - Key: `Content-Type`
   - Value: `application/json`

6. **Tab "Body"** - paste ini:
```json
{
  "username": "testuser123",
  "password": "Password123"
}
```

7. **Klik "Send"**

### ✅ Expected Response (200):
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIs...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "roles": ["ROLE_USER"]
}
```

⚠️ **SIMPAN TOKEN INI** - Kita pakai untuk test berikutnya!

---

## 📝 TEST 3: TEST PROTECTED ENDPOINT (Pakai Token)

### Caranya:
1. **Klik** "New Request"
2. **Nama Request:** Test Protected
3. **Method:** `GET`
4. **URL:**
```
http://localhost:8081/api/auth/test
```

5. **Tab "Headers":**
   - Key: `Authorization`
   - Value: `Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIs...`
   
   ⚠️ **Ganti** `eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIs...` dengan token dari login response!

6. **Klik "Send"**

### ✅ Expected Response (200):
```json
{
  "message": "Test successful"
}
```

---

## 📝 TEST 4: REFRESH TOKEN

### Caranya:
1. **Klik** "New Request"
2. **Nama Request:** Refresh Token
3. **Method:** `POST`
4. **URL:** (Ganti REFRESH_TOKEN dengan token dari response)
```
http://localhost:8081/api/auth/refresh-token?refreshToken=eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIs...
```

5. **Tab "Headers":**
   - Key: `Content-Type`
   - Value: `application/json`

6. **Klik "Send"** (Tidak perlu Body)

### ✅ Expected Response (200):
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "...",
  "username": "testuser123"
}
```

---

## 🤔 JIKA ERROR DI POSTMAN

### ❌ "Connection refused" atau "Couldn't connect to server"

**Solusi:**
1. Buka terminal tempat Java berjalan
2. Verifikasi ada log seperti ini:
   ```
   Tomcat started on port 8081 (http) with context path '/'
   Started DemoApplication in 4.296 seconds
   ```
3. Jika tidak ada, jalankan lagi:
   ```bash
   cd d:\login_registrasi_BE\backend-c
   java -jar target/demo-0.0.1-SNAPSHOT.jar
   ```

### ❌ "Invalid token" atau 401 Error

**Solusi:**
1. Pastikan Authorization header benar: `Bearer {token}`
2. Pastikan token belum expired (lebih dari 24 jam)
3. Login lagi dan ambil token baru

### ❌ "Duplicate username" atau 400 Error

**Solusi:**
- Ubah username ke yang berbeda (misal: `testuser456`, `john_doe2`, dll)

---

## 🌐 CARA TEST DI CHROME BROWSER

### ✅ Dropdown Menu di Chrome:
1. Buka Chrome
2. Buka DevTools: Tekan `F12` atau `Ctrl+Shift+I`
3. Tab "Console"
4. Copy-paste code ini untuk Signup:

```javascript
fetch('http://localhost:8081/api/auth/signup', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    username: 'chromeuser',
    email: 'chromeuser@gmail.com',
    password: 'Password123',
    fullName: 'Chrome User'
  })
})
.then(response => response.json())
.then(data => console.log('Response:', data))
.catch(error => console.error('Error:', error));
```

5. Tekan Enter
6. Tunggu response di Console

### Login di Chrome:
```javascript
fetch('http://localhost:8081/api/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    username: 'chromeuser',
    password: 'Password123'
  })
})
.then(response => response.json())
.then(data => {
  console.log('Response:', data);
  console.log('Token:', data.token);
  // Simpan token untuk dipakai nanti
  localStorage.setItem('authToken', data.token);
})
.catch(error => console.error('Error:', error));
```

### Test Protected Endpoint di Chrome:
```javascript
const token = localStorage.getItem('authToken');

fetch('http://localhost:8081/api/auth/test', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer ' + token,
    'Content-Type': 'application/json'
  }
})
.then(response => response.json())
.then(data => console.log('Response:', data))
.catch(error => console.error('Error:', error));
```

---

## 📦 IMPORT POSTMAN COLLECTION (LEBIH MUDAH)

### Quick Import:
1. Buka Postman
2. Klik "Import" (tombol di top-left)
3. Pilih "Upload Files"
4. Pilih file: `d:\login_registrasi_BE\Authentication-API.postman_collection.json`
5. Klik "Import"
6. Semua endpoints sudah tersedia ready-to-use!

---

## 🔗 QUICK LINKS

| Endpoint | Method | URL |
|----------|--------|-----|
| Signup | POST | http://localhost:8081/api/auth/signup |
| Login | POST | http://localhost:8081/api/auth/login |
| Test | GET | http://localhost:8081/api/auth/test |
| Refresh | POST | http://localhost:8081/api/auth/refresh-token |
| H2 Console | GET | http://localhost:8081/h2-console |

---

## ✅ CHECKLIST SEBELUM TESTING

- [ ] Server Java masih running di terminal
- [ ] Terminal tidak menunjukkan error
- [ ] Port 8081 tidak digunakan aplikasi lain
- [ ] Postman sudah terinstall
- [ ] Username & Email untuk signup berbeda setiap kali

---

## 💡 TIPS

1. **Simpan Environment di Postman:**
   - Klik "Environments" > "Create"
   - Tambah variable: `base_url` = `http://localhost:8081`
   - Gunakan di URL: `{{base_url}}/api/auth/login`

2. **Reuse Token:**
   - Di Postman, bisa setting pre-request script untuk auto login
   - Atau manual copy-paste token dari login response

3. **Test Multiple Users:**
   - Buat request signup berkali-kali dengan username berbeda
   - Test login dengan masing-masing user

4. **Monitoring Server:**
   - Buka terminal, lihat log setiap API call
   - Berguna untuk debugging

---

## 🆘 MASIH TIDAK JALAN?

### Cek Server Port:
```bash
netstat -ano | findstr :8081
```

### Restart Server:
```bash
# Stop terminal Java dengan Ctrl+C
# Kemudian jalankan:
cd d:\login_registrasi_BE\backend-c
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

### Clear Postman Cache:
- Postman > Settings (gear icon) > General > Scroll down > "Clear all cookies"

### Disable Firewall Temporary:
- Windows Defender > Firewall > Allow app through firewall

---

## 🎯 URUTAN TESTING YANG BENAR

1. **Test Signup dulu** → Dapat token
2. **Test Login** → Dapat token baru
3. **Test Protected Endpoint** dengan token
4. **Test Token Refresh** dengan refresh token
5. **Test Error Cases** (duplicate username, wrong password, dll)

---

**Sekarang coba dulu di Postman! Jika ada error, report disini dan saya bantu!** 🚀
