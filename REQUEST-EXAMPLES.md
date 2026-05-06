# 🎯 COPY-PASTE READY: Semua Request untuk Postman

**⚠️ PENTING:** Sebelum mulai, pastikan server Java masih berjalan!

---

## 1️⃣ SIGNUP - Daftar User Baru

**Method:** POST
**URL:**
```
http://localhost:8081/api/auth/signup
```

**Header:**
```
Content-Type: application/json
```

**Body (Raw JSON):**
```json
{
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "password": "Password123",
  "fullName": "Test User"
}
```

**Expected Response:**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM2OH0.xxx",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM2OCwiZXhwIjoxNzEzMTMzMTY4fQ.xxx",
  "type": "Bearer",
  "id": 1,
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "roles": ["ROLE_USER"]
}
```

✅ Status: **201 Created**

---

## 2️⃣ LOGIN - Masuk dengan Username & Password

**Method:** POST
**URL:**
```
http://localhost:8081/api/auth/login
```

**Header:**
```
Content-Type: application/json
```

**Body (Raw JSON):**
```json
{
  "username": "testuser123",
  "password": "Password123"
}
```

**Expected Response:**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3MH0.xxx",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3MCwiZXhwIjoxNzEzMTMzMTcwfQ.xxx",
  "type": "Bearer",
  "id": 1,
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "roles": ["ROLE_USER"]
}
```

✅ Status: **200 OK**

---

## 3️⃣ TEST PROTECTED ENDPOINT - Pakai Token

**Method:** GET
**URL:**
```
http://localhost:8081/api/auth/test
```

**Header:**
```
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3MH0.xxx
```

⚠️ **GANTI NILAI TOKEN** dengan token dari response Login di atas!

**Body:** (kosong)

**Expected Response:**
```json
{
  "message": "Test successful"
}
```

✅ Status: **200 OK**

---

## 4️⃣ REFRESH TOKEN - Dapatkan Token Baru

**Method:** POST
**URL:**
```
http://localhost:8081/api/auth/refresh-token?refreshToken=eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3MCwiZXhwIjoxNzEzMTMzMTcwfQ.xxx
```

⚠️ **GANTI NILAI refreshToken** dengan refresh token dari response Login!

**Header:**
```
Content-Type: application/json
```

**Body:** (kosong)

**Expected Response:**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3Mn0.xxx",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dXNlcjEyMyIsImlhdCI6MTcxMjUyODM3MiwiZXhwIjoxNzEzMTMzMTcyfQ.xxx",
  "type": "Bearer",
  "id": 1,
  "username": "testuser123",
  "email": "testuser@gmail.com",
  "roles": ["ROLE_USER"]
}
```

✅ Status: **200 OK**

---

## 5️⃣ TEST ERROR - Duplicate Username

**Method:** POST
**URL:**
```
http://localhost:8081/api/auth/signup
```

**Header:**
```
Content-Type: application/json
```

**Body (Raw JSON):**
```json
{
  "username": "testuser123",
  "email": "different@gmail.com",
  "password": "Password123",
  "fullName": "Different User"
}
```

**Expected Response:**
```json
{
  "message": "Username already exists"
}
```

❌ Status: **400 Bad Request**

---

## 6️⃣ TEST ERROR - Wrong Password

**Method:** POST
**URL:**
```
http://localhost:8081/api/auth/login
```

**Header:**
```
Content-Type: application/json
```

**Body (Raw JSON):**
```json
{
  "username": "testuser123",
  "password": "WrongPassword"
}
```

**Expected Response:**
```json
{
  "message": "Login failed: Bad credentials"
}
```

❌ Status: **401 Unauthorized**

---

## 7️⃣ TEST MULTIPLE USERS

### User 1:
```json
{
  "username": "alice_smith",
  "email": "alice@example.com",
  "password": "AlicePass123",
  "fullName": "Alice Smith"
}
```

### User 2:
```json
{
  "username": "bob_jones",
  "email": "bob@example.com",
  "password": "BobPass123",
  "fullName": "Bob Jones"
}
```

### User 3:
```json
{
  "username": "charlie_brown",
  "email": "charlie@example.com",
  "password": "CharliePass123",
  "fullName": "Charlie Brown"
}
```

---

## 🔄 POSTMAN WORKFLOW (STEP BY STEP)

### Step 1: Buat Workspace
- Buka Postman
- Klik "+" untuk request baru
- Set method POST

### Step 2: Signup
- Copy URL signup dari di atas
- Paste ke URL bar
- Tab "Body" > Raw > JSON
- Copy-paste body signup
- Klik "Send"
- **LIHAT response - copy token yang panjang**

### Step 3: Login
- Buat request POST baru
- Copy URL login
- Copy-paste body login
- Klik "Send"
- **SIMPAN token dari response**

### Step 4: Test Protected
- Buat request GET baru
- Copy URL test
- Tab "Headers"
- Add: Key=Authorization, Value=Bearer {paste-token-dari-login}
- Klik "Send"
- ✅ Harus response "Test successful"

### Step 5: Refresh Token
- Buat request POST baru
- Copy URL refresh, **ganti refreshToken parameter** dengan token dari login
- Klik "Send"
- ✅ Harus dapat token baru

---

## 💻 ALTERNATIVE: Command Line Testing (Windows PowerShell)

### Test Signup:
```powershell
$body = @{
    username="testuser456"
    email="testuser456@gmail.com"
    password="Password123"
    fullName="Test User 456"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:8081/api/auth/signup" `
    -Method POST `
    -Body $body `
    -ContentType "application/json" `
    -UseBasicParsing | Select-Object *
```

### Test Login:
```powershell
$body = @{
    username="testuser456"
    password="Password123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri "http://localhost:8081/api/auth/login" `
    -Method POST `
    -Body $body `
    -ContentType "application/json" `
    -UseBasicParsing

$response.Content | ConvertFrom-Json
```

---

## 🔗 POSTMAN COLLECTION (AUTO IMPORT)

File sudah tersedia di:
```
d:\login_registrasi_BE\Authentication-API.postman_collection.json
```

**Cara import:**
1. Buka Postman
2. Klik "Import"
3. Klik "Upload Files"
4. Pilih file di atas
5. Klik "Import"
6. Semua requests sudah siap! ✅

---

## 🆘 TROUBLESHOOTING

### Server tidak nge-respond:
```bash
# Checkstatus port 8081
netstat -ano | findstr :8081

# Kill process jika perlu
taskkill /PID {PID} /F

# Restart server
cd d:\login_registrasi_BE\backend-c
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

### Postman timeout:
- Settings > General > Request timeout > Ubah ke 30000 (30 detik)

### CORS Error di Browser:
- CORS sudah di-configure
- Pastikan URL benar: http://localhost:8081 (bukan https://)

---

## 📝 NOTES

- Token valid selama 24 jam
- Refresh token valid selama 7 hari  
- Password akan di-hash menggunakan BCrypt
- Setiap user mendapat default role ROLE_USER

---

**Coba sekarang dan report hasilnya! 🚀**
