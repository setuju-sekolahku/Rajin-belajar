# Rancangan Sistem: Website "Rajin Belajar"

Dokumen ini berisi cetak biru (blueprint) teknis untuk membangun platform e-learning **Rajin Belajar** menggunakan **React (Vite)** sebagai Frontend dan **Supabase** sebagai Backend-as-a-Service (BaaS), yang dirancang agar siap di-deploy ke shared hosting berbasis **cPanel**.

---

## 1. Arsitektur Teknologi (Tech Stack)

| Layer | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Frontend Framework** | React.js + Vite | Performa build cepat, ukuran bundle ringan (SPA). |
| **Styling & UI** | Tailwind CSS + Lucide Icons | Desain responsif dan modern. |
| **State Management** | Zustand / React Context API | Manajemen sesi login dan progres belajar. |
| **Routing** | React Router DOM (v6+) | Navigasi antar halaman (wajib konfigurasi `.htaccess` di cPanel). |
| **Backend & Database** | Supabase (PostgreSQL) | Database relasional, Authentication, dan File Storage. |
| **Deployment** | cPanel (Apache Server) | Hosting statis hasil dari perintah `npm run build`. |

---

## 2. Alur Kerja Sistem (System Flow)

1. **Pengunjung (Guest):** Dapat melihat katalog kursus, detail materi (silabus), dan melakukan registrasi/login.
2. **Siswa (Student):** Dapat mendaftar ke kursus (enroll), menonton video/membaca materi, menandai materi selesai (progress tracking), dan mengerjakan kuis.
3. **Admin / Instruktur:** Dapat mengelola data kursus, mengunggah modul/materi, dan melihat statistik siswa.
4. **Komunikasi Data:** React (di browser pengguna) berkomunikasi langsung ke API Supabase melalui `@supabase/supabase-js` dengan keamanan tingkat baris (**Row Level Security / RLS**).

---

## 3. Perancangan Database (Supabase PostgreSQL)

Jalankan query SQL berikut di menu **SQL Editor** pada dashboard Supabase Anda:

```sql
-- 1. Tabel Profiles (Terhubung dengan auth.users bawaan Supabase)
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users ON DELETE CASCADE PRIMARY KEY,
  full_name TEXT NOT NULL,
  avatar_url TEXT,
  role TEXT DEFAULT 'student' CHECK (role IN ('student', 'instructor', 'admin')),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

-- 2. Tabel Courses (Daftar Kelas)
CREATE TABLE public.courses (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  thumbnail_url TEXT,
  category TEXT NOT NULL,
  level TEXT CHECK (level IN ('Pemula', 'Menengah', 'Mahir')),
  is_published BOOLEAN DEFAULT false,
  instructor_id UUID REFERENCES public.profiles(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

-- 3. Tabel Lessons (Materi dalam Kelas)
CREATE TABLE public.lessons (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  course_id UUID REFERENCES public.courses(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content_type TEXT CHECK (content_type IN ('video', 'article')),
  video_url TEXT, -- URL YouTube / Supabase Storage
  article_content TEXT, -- Format Markdown atau HTML
  order_index INTEGER NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

-- 4. Tabel Enrollments (Pendaftaran Siswa ke Kelas)
CREATE TABLE public.enrollments (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
  course_id UUID REFERENCES public.courses(id) ON DELETE CASCADE,
  enrolled_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()),
  UNIQUE(user_id, course_id)
);

-- 5. Tabel Lesson Progress (Pelacakan Progres Belajar)
CREATE TABLE public.lesson_progress (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
  lesson_id UUID REFERENCES public.lessons(id) ON DELETE CASCADE,
  is_completed BOOLEAN DEFAULT true,
  completed_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()),
  UNIQUE(user_id, lesson_id)
);
```

### Keamanan: Row Level Security (RLS)
Aktifkan RLS di semua tabel agar data aman meski API Key berada di sisi frontend:
* **`courses`:** Publik (`SELECT`) hanya jika `is_published = true`. `INSERT/UPDATE/DELETE` hanya untuk `role = 'admin'`.
* **`lessons`:** `SELECT` diizinkan jika pengguna terdaftar di tabel `enrollments` untuk `course_id` terkait.
* **`profiles`, `enrollments`, `lesson_progress`:** Pengguna hanya bisa membaca dan mengubah data milik mereka sendiri (`auth.uid() = user_id`).

---

## 4. Struktur Folder Proyek (React + Vite)

```text
rajin-belajar/
├── public/
│   ├── .htaccess          <-- WAJIB untuk routing SPA di cPanel
│   └── favicon.ico
├── src/
│   ├── components/        <-- Komponen UI reusable (Navbar, CourseCard, VideoPlayer)
│   ├── context/           <-- AuthContext.jsx (Menyimpan state user Supabase)
│   ├── lib/
│   │   └── supabase.js    <-- Inisialisasi client Supabase
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── CourseDetail.jsx
│   │   ├── Learn.jsx      <-- Halaman belajar & tracking progres
│   │   ├── Login.jsx
│   │   └── Dashboard.jsx  <-- Dashboard siswa/admin
│   ├── App.jsx            <-- Konfigurasi React Router
│   └── main.jsx
├── .env.local             <-- Kredensial lokal (Jangan di-commit ke Git)
├── .env.production        <-- Kredensial produksi saat build
├── package.json
└── vite.config.js
```

---

## 5. Konfigurasi Khusus untuk cPanel Deployment

Karena shared hosting cPanel menggunakan server web Apache dan aplikasi React-Vite adalah *Single Page Application (SPA)*, Anda wajib melakukan konfigurasi berikut agar halaman tidak menampilkan error **404 Not Found** saat di-refresh.

### A. File `public/.htaccess`
Buat file bernama `.htaccess` di dalam folder `public/` proyek Vite Anda. Saat perintah `npm run build` dijalankan, file ini akan otomatis tersalin ke dalam folder `dist/`.

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```
*(Catatan: Jika website di-upload di dalam subfolder, misalnya `domain.com/belajar/`, ubah `RewriteBase /` menjadi `RewriteBase /belajar/` dan atur `base: '/belajar/'` di `vite.config.js`)*

### B. Environment Variables (`.env`)
Pastikan semua variabel di Vite menggunakan awalan `VITE_`.
```env
VITE_SUPABASE_URL=https://kode-proyek-anda.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6...
```

### C. Langkah-langkah Upload ke cPanel
1. **Build Proyek di Komputer Lokal:**
   Buka terminal di direktori proyek, lalu jalankan:
   ```bash
   npm install
   npm run build
   ```
   Perintah ini akan menghasilkan folder baru bernama `dist/`.
2. **Kompres Hasil Build:**
   Masuk ke dalam folder `dist/`, pilih **semua file dan folder di dalamnya** (termasuk file tersembunyi `.htaccess`), lalu kompres menjadi satu file `build.zip`.
3. **Upload ke cPanel:**
   * Login ke **cPanel** > buka **File Manager**.
   * Masuk ke folder `public_html` (atau folder subdomain Anda).
   * Klik **Upload** dan unggah file `build.zip`.
4. **Extract:**
   * Klik kanan pada `build.zip` di File Manager > pilih **Extract**.
   * Hapus file `build.zip` setelah selesai diekstrak.
5. **Konfigurasi URL di Supabase:**
   * Buka Dashboard Supabase > **Authentication** > **URL Configuration**.
   * Masukkan domain cPanel Anda (contoh: `https://rajinbelajar.com`) ke dalam **Site URL** dan **Redirect URLs** agar fitur login/reset password berfungsi dengan benar.

---

## 6. Rekomendasi Pengembangan Lanjutan
* **Sertifikat Otomatis:** Gunakan library `jspdf` atau `html2canvas` di sisi frontend untuk mencetak sertifikat PDF saat progres siswa mencapai 100%.
* **Optimasi Media:** Jangan simpan file video berukuran besar langsung di Supabase Storage (karena batasan bandwidth paket gratis). Gunakan embed YouTube Unlisted, Vimeo, atau Cloudflare Stream, lalu simpan URL-nya saja di tabel `lessons`.