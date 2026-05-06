# Login & Registrasi dengan Spring Security dan JWT Token

## 📋 Daftar Isi
- [Deskripsi Proyek](#deskripsi-proyek)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Persyaratan](#persyaratan)
- [Instalasi](#instalasi)
- [Konfigurasi Database](#konfigurasi-database)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [API Endpoints](#api-endpoints)
- [Contoh Penggunaan](#contoh-penggunaan)

## 🎯 Deskripsi Proyek

Proyek ini adalah sistem autentikasi lengkap yang menggunakan Spring Security dan JWT (JSON Web Token) untuk implementasi login dan registrasi pengguna. Sistem ini menyediakan fitur keamanan terkini dengan token-based authentication.

## ✨ Fitur

- ✅ Registrasi pengguna baru
- ✅ Login dengan username dan password
- ✅ JWT Token generation dan validation
- ✅ Refresh token untuk memperpanjang session
- ✅ Role-based access control (RBAC)
- ✅ Password encryption menggunakan BCrypt
- ✅ CORS support
- ✅ Error handling yang komprehensif

## 🛠️ Tech Stack

- **Framework**: Spring Boot 3.5.11
- **Security**: Spring Security 6.x
- **Authentication**: JWT (JJWT 0.12.3)
- **Database**: MySQL 8.0
- **ORM**: Spring Data JPA + Hibernate
- **Build Tool**: Maven
- **Java Version**: 21

## ⚙️ Persyaratan

- Java 21 atau lebih tinggi
- MySQL 8.0 atau lebih tinggi
- Maven 3.6 atau lebih tinggi
- Postman atau curl untuk testing API

## 📦 Instalasi

### 1. Clone atau Extract Proyek

```bash
cd d:\login_registrasi_BE\backend-c
```

### 2. Install Dependencies

```bash
mvn clean install
```

## 🗄️ Konfigurasi Database

### 1. Buat Database

Jalankan script SQL untuk setup database:

```bash
mysql -u root -p < setup.sql
```

Atau jalankan command di MySQL client:

```sql
CREATE DATABASE login_registrasi_db;
USE login_registrasi_db;
-- Script akan membuat tabel secara otomatis ketika aplikasi berjalan
```

### 2. Update Configuration

Edit file `src/main/resources/application.properties`:

```properties
# MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/login_registrasi_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

# JWT Configuration
app.jwt.secret=your-secret-key-change-this-in-production-minimum-256-bits-long-key
app.jwt.expiration=86400000
app.jwt.refresh-expiration=604800000
```

**⚠️ PENTING**: Ganti `app.jwt.secret` dengan key yang lebih panjang dan kompleks untuk production.

## 🚀 Menjalankan Aplikasi

### Development Mode

```bash
mvn spring-boot:run
```

atau

```bash
./mvnw spring-boot:run
```

### Build dan Run

```bash
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

Aplikasi akan berjalan di: `http://localhost:8081`

## 📡 API Endpoints

### 1. Registrasi Pengguna

**Endpoint:** `POST /api/auth/signup`

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123",
  "fullName": "John Doe"
}
```

**Response (Success):**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "username": "johndoe",
  "email": "john@example.com",
  "roles": ["ROLE_USER"]
}
```

**Response (Error):**
```json
{
  "message": "Username already exists"
}
```

### 2. Login

**Endpoint:** `POST /api/auth/login`

**Request Body:**
```json
{
  "username": "johndoe",
  "password": "password123"
}
```

**Response (Success):**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "username": "johndoe",
  "email": "john@example.com",
  "roles": ["ROLE_USER"]
}
```

### 3. Refresh Token

**Endpoint:** `POST /api/auth/refresh-token`

**Query Parameter:** `?refreshToken=<token>`

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "username": "johndoe",
  "email": "john@example.com",
  "roles": ["ROLE_USER"]
}
```

### 4. Test Endpoint (Requires Authentication)

**Endpoint:** `GET /api/auth/test`

**Header:**
```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9...
```

**Response:**
```json
{
  "message": "Test successful"
}
```

## 📝 Contoh Penggunaan

### Menggunakan Postman

#### 1. Signup

1. Buka Postman
2. Buat request baru dengan method `POST`
3. URL: `http://localhost:8081/api/auth/signup`
4. Header: `Content-Type: application/json`
5. Body (raw):
```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "Test@1234",
  "fullName": "Test User"
}
```
6. Klik Send

#### 2. Login

1. Buat request baru dengan method `POST`
2. URL: `http://localhost:8081/api/auth/login`
3. Header: `Content-Type: application/json`
4. Body (raw):
```json
{
  "username": "testuser",
  "password": "Test@1234"
}
```
5. Klik Send
6. Copy token dari response

#### 3. Menggunakan Token

1. Buat request baru dengan method `GET`
2. URL: `http://localhost:8081/api/auth/test`
3. Header:
   - `Authorization: Bearer <your_token_here>`
   - `Content-Type: application/json`
4. Klik Send

### Menggunakan cURL

```bash
# Signup
curl -X POST http://localhost:8081/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username":"curlusr",
    "email":"curl@example.com",
    "password":"Curl@1234",
    "fullName":"Curl User"
  }'

# Login
curl -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username":"curlusr",
    "password":"Curl@1234"
  }'

# Test dengan Token
curl -X GET http://localhost:8081/api/auth/test \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

## 🔐 Keamanan

### Password Encryption
- Semua password di-encrypt menggunakan BCrypt
- Password tidak pernah disimpan dalam plain text

### JWT Token
- Token berisi informasi username dan diproduksi dengan secret key
- Token memiliki expiration time (default 24 jam)
- Refresh token dapat digunakan untuk mendapatkan token baru (default 7 hari)

### CORS Configuration
- CORS diaktifkan untuk semua origin
- Dapat dikonfigurasi di `SecurityConfig.java`

## 📊 Database Schema

### users table
```
id          | BIGINT (Primary Key)
username    | VARCHAR(50) - Unique
email       | VARCHAR(100) - Unique
password    | VARCHAR(255)
full_name   | VARCHAR(100)
is_enabled  | BOOLEAN
created_at  | TIMESTAMP
updated_at  | TIMESTAMP
```

### roles table
```
id   | BIGINT (Primary Key)
name | VARCHAR(20) - Enum (ROLE_USER, ROLE_ADMIN, ROLE_MODERATOR)
```

### user_roles table (Junction Table)
```
user_id | BIGINT (Foreign Key)
role_id | BIGINT (Foreign Key)
```

## 🔧 Troubleshooting

### Error: "Connection refused"
- Pastikan MySQL server berjalan
- Verifikasi database URL dan credentials di `application.properties`

### Error: "User not found"
- Username tidak terdaftar di database
- Cek ejaan username saat login

### Error: "Invalid JWT token"
- Token sudah expired
- Token tidak valid atau telah dimodifikasi
- Gunakan refresh token untuk mendapatkan token baru

### Error: "Failed to start application"
- Pastikan port 8081 tidak digunakan aplikasi lain
- Ubah port di `application.properties` jika perlu

## 📚 Struktur Proyek

```
backend-c/
├── src/
│   ├── main/
│   │   ├── java/com/backend/demo/
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   └── ... (other controllers)
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java
│   │   │   │   ├── impl/
│   │   │   │   │   └── AuthServiceImpl.java
│   │   │   │   └── ... (other services)
│   │   │   ├── model/
│   │   │   │   ├── User.java
│   │   │   │   ├── Role.java
│   │   │   │   ├── ERole.java
│   │   │   │   └── ...
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── RoleRepository.java
│   │   │   │   └── ...
│   │   │   ├── security/
│   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   ├── CustomUserDetails.java
│   │   │   │   └── CustomUserDetailsService.java
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   └── DataInitializer.java
│   │   │   ├── dto/
│   │   │   │   ├── LoginRequest.java
│   │   │   │   ├── SignUpRequest.java
│   │   │   │   └── AuthResponse.java
│   │   │   └── DemoApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/...
├── pom.xml
└── mvnw
```

## 🤝 Kontribusi

Jika Anda ingin berkontribusi, silakan buat pull request atau buka issue.

## 📄 Lisensi

Proyek ini berlisensi di bawah MIT License.

## 👨‍💻 Author

Dibuat dengan ❤️ untuk pembelajaran Spring Security dan JWT Token

---

**Catatan**: Ini adalah proyek pembelajaran. Untuk production, pastikan untuk:
- Mengubah JWT secret ke nilai yang lebih kompleks dan panjang
- Mengkonfigurasi CORS dengan lebih spesifik
- Menambahkan rate limiting
- Implementasi logging dan monitoring yang lebih baik
- Menggunakan HTTPS
