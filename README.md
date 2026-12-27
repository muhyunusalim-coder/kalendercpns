# Kalender Belajar CPNS 2026: Khusus Pekerja

Aplikasi web statis mobile-first untuk membantu pejuang CPNS 2026 yang belajar di sela kesibukan kerja, berdasarkan **Surat Kepala BKN No. 9002/B-KS.04.01/SD/K/2026**.

- **Live App (Vercel):** https://kalendercpns.vercel.app/
- **Mirror (GitHub Pages):** https://muhyunusalim-coder.github.io/kalendercpns/

## Fitur Utama

- **Kalender & Target Harian (Desember 2026 sampai Mei 2027):** Checklist sesi belajar harian, progress bar, streak konsistensi, fokus materi per fase, dan catatan pribadi yang tersimpan otomatis.
- **Pola Kerja & Timer Fokus:** Tiga pola belajar pekerja (*Seimbang*, *Fokus Malam*, *Subuh Warrior*) dengan jam sesi yang dapat diubah, serta timer *Pomodoro* (25 mnt), *Micro-Drill* (20 mnt), dan *Simulasi CAT* (100 mnt).
- **Timeline Resmi BKN:** Seluruh 18 tahapan seleksi CPNS 2026 lengkap dengan status berjalan dan tombol ekspor `.ics` untuk Google Calendar / Apple Calendar.
- **Progres & Tryout SKD:** Pencatatan skor TWK, TIU, TKP dengan indikator otomatis *Lulus Passing Grade* (TWK 65, TIU 80, TKP 166) dan grafik perkembangan.
- **Login Akun Google (Opsional):**
  - Backup dan sinkronisasi progres otomatis secara privat di **Google Drive (`appDataFolder`)**.
  - Sinkronisasi langsung 18 tahapan resmi BKN dan jadwal belajar harian (30 hari ke depan) ke **Google Calendar** lengkap dengan notifikasi HP.
- **Traktir Kopi Pembuat (QRIS):** Tersedia menu donasi sukarela di bagian bawah halaman.

## Cara Mengaktifkan Login Google

1. Buka Google Cloud Console dan buat project baru.
2. Di **APIs & Services -> Library**, aktifkan **Google Drive API** dan **Google Calendar API**.
3. Atur **OAuth consent screen** (pilih *External*, tambahkan email Anda sebagai *Test user* selama status *Testing*).
4. Di **Credentials -> Create Credentials -> OAuth client ID -> Web application**, tambahkan origin berikut pada **Authorized JavaScript origins**:
   - `https://kalendercpns.vercel.app`
   - `https://muhyunusalim-coder.github.io`
5. Tempelkan **Client ID** (`*.apps.googleusercontent.com`) melalui menu **Masuk -> Pengaturan Google OAuth Client ID** di dalam aplikasi (atau isi konstanta `DEFAULT_GOOGLE_CLIENT_ID` di `index.html`).

## Pengembangan Lokal

Cukup sajikan folder ini menggunakan HTTP server lokal mana pun (mis. `npx serve .`), lalu buka di browser. Tidak memerlukan proses build.
