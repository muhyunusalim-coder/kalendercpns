# Kalender Belajar CPNS 2026: Khusus Pekerja

Aplikasi web statis mobile-first untuk membantu pejuang CPNS 2026 yang belajar di sela kesibukan kerja, berdasarkan **Surat Kepala BKN No. 9002/B-KS.04.01/SD/K/2026**.

- **Live App (Vercel):** https://kalendercpns.vercel.app/
- **Mirror (GitHub Pages):** https://muhyunusalim-coder.github.io/kalendercpns/

## Fitur Utama

- **Kalender & Target Harian (Desember 2026 sampai Mei 2027):** Checklist sesi belajar harian, progress bar, streak konsistensi, fokus materi per fase, dan catatan pribadi yang tersimpan otomatis.
- **Akun Simpel & Sinkronisasi Cloud (Supabase):** Daftar/Masuk hanya memakai Email + Password (tanpa popup peringatan Google). Semua centang, catatan, kutipan favorit, pola belajar, dan skor tryout tersimpan aman di cloud (dilindungi Row Level Security / RLS) dan otomatis tersinkron lintas HP.
- **Pola Kerja & Timer Fokus:** Tiga pola belajar pekerja (*Seimbang*, *Fokus Malam*, *Subuh Warrior*) dengan jam sesi yang dapat diubah, serta timer *Pomodoro* (25 mnt), *Micro-Drill* (20 mnt), dan *Simulasi CAT* (100 mnt).
- **Timeline Resmi BKN & Ekspor Kalender HP (`.ics`):** Seluruh 18 tahapan seleksi CPNS 2026 + jadwal belajar harian 30 hari ke depan lengkap dengan alarm pengingat HP (1 hari sebelumnya & 10 menit sebelum sesi) untuk Google Calendar atau Apple Calendar.
- **Progres & Tryout SKD:** Pencatatan skor TWK, TIU, TKP dengan indikator otomatis *Lulus Passing Grade* (TWK 65, TIU 80, TKP 166) dan grafik perkembangan.
- **Traktir Kopi Pembuat (QRIS):** Menu donasi sukarela di bagian bawah halaman.

## Pengembangan Lokal

Cukup sajikan folder ini menggunakan HTTP server lokal mana pun (mis. `npx serve .`), lalu buka di browser. Tidak memerlukan proses build.
