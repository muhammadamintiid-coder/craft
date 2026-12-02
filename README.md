# CRAFT — Facility Layout Optimization System

Aplikasi Android profesional untuk **Perancangan Tata Letak Fasilitas (Facility Layout Planning)** menggunakan algoritma **CRAFT** (*Computerized Relative Allocation of Facilities Technique*) berbasis metode *Steepest-Descent 2-Way Pairwise Exchange*.

**Licensed by Muhammad Amin**

---

## Fitur Utama
1. **Splash Screen & Identitas Lokal:** Animasi logo grid tata letak dengan inisialisasi SQLite offline-first dan pendaftaran identitas satu kali (`Nama`, `Institusi`, `NIM`).
2. **Studi Kasus Bawaan (Contoh 2, Hal. 241):** Otomatis memuat konfigurasi 4 departemen (`A`, `B`, `C`, `D`), grid `4×8` (`cw = 10`, `ch = 10`), matriks aliran, dan matriks biaya dengan biaya awal `1.020,00`.
3. **Manajemen Proyek CRUD:** Buat proyek baru, duplikasi proyek, ubah nama, dan hapus proyek secara terisolasi.
4. **Input Data & Matriks Interaktif:** Manajemen departemen (`Fixed`/`Movable`, luas sel), serta editor matriks *Flow* dan *Cost* dengan fitur *Paste* langsung dari Excel.
5. **Layout Designer 2D:** Kanvas tata letak diskrit interaktif dengan validasi luas sel dan kontrol zoom.
6. **Simulation Engine Real-Time:** Menjalankan algoritma CRAFT dengan dukungan *Start*, *Pause*, *Resume*, *Cancel*, serta log evaluasi iterasi lengkap.
7. **Sistem Laporan Akademik PDF (A4):**
   - **Quick Report:** Ringkasan eksekutif untuk presentasi.
   - **Full Technical Report:** Laporan audit lengkap berisi matriks aliran, matriks biaya, koordinat *centroid*, matriks jarak *rectilinear*, matriks total biaya per iterasi, dan tabel ringkasan total biaya.
   - Mendukung **Preview**, **Export**, **Share**, dan **Print (Android Print Service)**.
8. **Settings & Profile:** Pengubahan identitas (tidak mengubah identitas pada laporan PDF terdahulu), mode **Terang / Gelap**, dan fitur **Report Bug** langsung ke `muhammadamin.ti.id@gmail.com`.

---

## Cara Build APK di Android Studio / GitHub
1. Unggah seluruh isi folder proyek ini ke repositori GitHub Anda.
2. Buka di **Android Studio (Jellyfish / Koala atau terbaru)** dengan **JDK 17**, lalu klik **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Atau jalankan workflow **GitHub Actions (`Build Android APK (CRAFT)`)** yang sudah tersedia di `.github/workflows/android-build.yml` untuk mengunduh file `.apk` langsung dari tab **Actions**.
