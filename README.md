# FutClub

Aplikasi komunitas olahraga berbasis Android, FutClub memungkinkan pengguna menemukan, membuat, dan bergabung dengan komunitas olahraga berdasarkan kategori minat masing-masing. 
<br>Jangan lupa FutClub backend nya di download lalu di rename ujung file menjadi futclub-backend.zip dan di ekstrak lalu copy di htdocs.

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Struktur Project](#struktur-project)
- [Alur Aplikasi](#alur-aplikasi)
- [Endpoint API](#endpoint-api)
- [Instalasi dan Setup](#instalasi-dan-setup)
- [Catatan Penting](#catatan-penting)

## Tentang Project

FutClub terdiri dari dua bagian:

1. **futclub-android** - Aplikasi mobile (Java, Android Studio) yang menjadi antarmuka utama pengguna.
2. **futclub-backend** - REST API berbasis PHP dan MySQL yang menjadi sumber data aplikasi (autentikasi, komunitas, member, galeri, dan profil pengguna).

Semua data (user, komunitas, member, galeri) disimpan dan diambil sepenuhnya dari MySQL melalui REST API. Aplikasi tidak menggunakan SQLite/Room sebagai database lokal.

## Fitur

- Login menggunakan Google (Firebase Authentication)
- Pemilihan kategori olahraga favorit (multi-select)
- Pemilihan role: Admin Komunitas atau Olahragawan
- Membuat komunitas baru beserta validasi input (khusus Admin)
- Melihat daftar komunitas dengan filter berdasarkan kategori
- Detail komunitas: galeri foto, daftar member, dan tombol join grup WhatsApp
- Edit komunitas dan tambah galeri (khusus Admin pemilik komunitas)
- Edit profil pengguna (nama dan foto)
- Logout

## Tech Stack

**Android (Frontend)**
- Java
- Android SDK (minSdk 24, targetSdk 34)
- Retrofit2 + Gson - komunikasi REST API ke backend PHP
- OkHttp Logging Interceptor - debugging request/response di Logcat
- Glide - load gambar dari URL dengan cache otomatis
- Firebase Authentication + Google Sign-In
- CircleImageView - foto profil berbentuk bulat
- View Binding

**Backend**
- PHP (REST API)
- MySQL

## Struktur Project

```
FutClub/
├── futclub-android/
│   └── app/
│       └── src/main/java/com/futclub/app/
│           ├── adapter/       # CommunityAdapter, MemberAdapter
│           ├── model/         # Community, GalleryPhoto, Member, SportCategory, User
│           ├── network/       # ApiClient, ApiService, ApiResponse, RequestModels
│           ├── ui/            # Seluruh Activity aplikasi
│           └── util/          # SessionManager
│
└── futclub-backend/
    ├── api/                   # Endpoint REST API (auth, communities, members, dll)
    ├── config/                # Konfigurasi koneksi database
    ├── database/              # Skema/struktur database
    └── uploads/
        ├── communities/       # Upload foto komunitas
        ├── gallery/           # Upload foto galeri komunitas
        └── profiles/          # Upload foto profil pengguna
```

## Alur Aplikasi

**Activity:**

1. `LoginActivity` - Login Google (Firebase Auth)
2. `CategorySelectionActivity` - Pilih kategori olahraga (multi-select, wajib minimal 1)
3. `RoleSelectionActivity` - Pilih role: Admin Komunitas atau Olahragawan
4. `CreateCommunityActivity` - Form buat komunitas baru (khusus admin), dengan validasi input lengkap
5. `MainActivity` - Home: daftar komunitas (RecyclerView) dengan filter kategori dan bottom navigation
6. `CommunityDetailActivity` - Detail komunitas: galeri, daftar member, dan join grup WhatsApp
7. `EditCommunityActivity` - Edit komunitas dan tambah galeri (khusus admin pemilik)
8. `ProfileActivity` - Edit profil (nama, foto) dan logout

**Alur perpindahan (Intent):**

- LoginActivity -> CategorySelectionActivity (setelah login berhasil)
- CategorySelectionActivity -> RoleSelectionActivity (setelah pilih kategori)
- RoleSelectionActivity -> CreateCommunityActivity (jika pilih Admin) / MainActivity (jika pilih Olahragawan)
- MainActivity -> CommunityDetailActivity (tap item komunitas, mengirim `community_id`)
- MainActivity -> ProfileActivity (tap foto profil di header atau menu bottom nav)
- MainActivity -> CreateCommunityActivity (tap FAB, khusus admin)
- CommunityDetailActivity -> EditCommunityActivity (tap tombol Edit, khusus admin pemilik, mengirim `community_id`)
- CommunityDetailActivity -> WhatsApp (implicit intent via `Intent.ACTION_VIEW`)
- ProfileActivity -> LoginActivity (setelah logout)

## Endpoint API

Endpoint berikut didefinisikan pada `ApiService.java` dan diakses melalui base URL backend PHP:

| Method | Endpoint | Keterangan |
|--------|----------|------------|
| POST | `auth.php` | Login/autentikasi user |
| GET | `categories.php` | Ambil daftar kategori olahraga |
| POST | `user_categories.php` | Simpan kategori pilihan user |
| GET | `user_categories.php` | Ambil kategori pilihan user |
| PUT | `set_role.php` | Set role user (Admin/Olahragawan) |
| GET | `communities.php` | Ambil daftar komunitas (dengan/tanpa filter kategori) |
| POST | `communities.php` | Buat komunitas baru |
| GET | `community_detail.php` | Ambil detail satu komunitas |
| PUT | `community_detail.php` | Update data komunitas |
| POST | `join_community.php` | Join komunitas |
| DELETE | `join_community.php` | Keluar dari komunitas |
| GET | `members.php` | Ambil daftar member komunitas |
| GET | `gallery.php` | Ambil daftar foto galeri komunitas |
| POST | `gallery.php` | Tambah foto galeri |
| GET | `users.php` | Ambil data profil user |
| PUT | `users.php` | Update profil user |

## Instalasi dan Setup

### 1. Buka Project

1. Buka Android Studio -> **Open** -> pilih folder `futclub-android`.
2. Tunggu proses Gradle sync selesai.

### 2. Setup Firebase (untuk Login Google)

1. Buka https://console.firebase.google.com -> **Add Project** -> beri nama, misal "FutClub".
2. Di dashboard project, klik ikon Android -> daftarkan app dengan package name:
   ```
   com.futclub.app
   ```
3. Untuk SHA-1 fingerprint (wajib diisi supaya Google Sign-In bisa jalan), jalankan di terminal Android Studio:
   ```
   ./gradlew signingReport
   ```
   Salin nilai SHA1 dari bagian `debugAndroidTest` atau `debug`, lalu tempel di form Firebase.
4. Download file `google-services.json` yang disediakan Firebase, lalu letakkan di folder `app/` (sejajar dengan `build.gradle` milik app, bukan di root project).
5. Di Firebase Console -> **Authentication** -> **Sign-in method** -> aktifkan **Google**.
6. Masih di halaman yang sama, salin **Web client ID** (diakhiri `.apps.googleusercontent.com`), lalu tempel ke:
   ```
   app/src/main/res/values/strings.xml -> default_web_client_id
   ```

### 3. Setup Backend PHP

1. Pastikan backend `futclub-backend` sudah berjalan di XAMPP/Laragon (Apache dan MySQL aktif).
2. Buat database MySQL sesuai skema pada folder `database/`.
3. Sesuaikan konfigurasi koneksi database pada folder `config/`.

### 4. Hubungkan Aplikasi ke Backend

Ubah `base_url` di `app/src/main/res/values/strings.xml` sesuai kondisi testing:

- Emulator Android Studio: `http://10.0.2.2/futclub-backend/api/`
- HP fisik (WiFi sama dengan laptop): `http://IP_LAPTOP_KAMU/futclub-backend/api/`
- Hosting online: `https://domainkamu.com/api/`

Jika menggunakan HP fisik:
1. Cari IP laptop (Windows: `cmd` -> `ipconfig`, cari "IPv4 Address" di adapter WiFi).
2. Ganti bagian IP pada `base_url` dengan IP laptop yang sebenarnya.
3. Pastikan HP dan laptop terhubung ke jaringan WiFi yang sama.
4. Pastikan XAMPP/Laragon Apache sedang berjalan.
5. Jika masih gagal, cek Windows Firewall dan izinkan Apache/port yang digunakan menerima koneksi masuk.

### 5. Jalankan Aplikasi

Klik tombol Run pada Android Studio, lalu pilih emulator atau perangkat fisik yang sudah terhubung.

## Catatan Penting

- Semua data (user, komunitas, member, galeri) 100% disimpan dan diambil dari MySQL melalui REST API, tidak ada SQLite/Room.
- `SharedPreferences` (melalui class `SessionManager`) hanya digunakan untuk menyimpan status login di perangkat, bukan sebagai database aplikasi.
- Upload foto saat ini masih berupa input URL manual (misalnya dari Google Drive/Imgur/ImgBB). Untuk upgrade ke upload file langsung dari galeri HP, perlu dibuatkan endpoint upload tambahan pada backend.
- File PHP untuk backend belum disertakan dalam struktur folder saat ini (folder `api/`, `config/`, `database/` masih kosong) dan perlu dilengkapi sebelum aplikasi dapat terhubung ke server.
