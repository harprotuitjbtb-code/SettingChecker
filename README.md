# Relay Setting Checker / PROTEKSI PT. PLN UIT JBM — UI v126

UI v126 menggunakan UI v125 sebagai baseline dan mempertahankan seluruh fitur lama. Perubahan utamanya adalah perbaikan pengisian Nilai Acuan pada tabel hasil Pengecekan Setting agar evaluasi tidak berjalan pada setiap ketikan, posisi tabel tidak meloncat ke atas, dan perpindahan isian melalui Enter/Tab menjadi lebih mudah. Build: 30 November 2026.

## File utama

- `index.html`: file utama UI v126 untuk GitHub Pages.
- `README.md`: dokumentasi versi terbaru untuk GitHub.
- `relay-setting-checker-ui-v120-lengkap.html`: salinan HTML historis v120, tidak diubah.
- `APPS_SCRIPT_DATABASE_SETTING.gs`: Apps Script v120 untuk migrasi strict GI + Bay + Redundansi, tidak diubah.
- `supabase-setup.sql`: SQL lengkap Supabase, tidak berubah dan tidak perlu dijalankan ulang untuk v126.
- `AUDIT_LENGKAP_UI_V120.md`: hasil audit historis v120, tidak diubah.

## Perubahan v126

1. Pengisian Nilai Acuan pada kategori **Nilai Perhitungan** di tabel hasil Setting tidak lagi memproses evaluasi atau menulis ke localStorage pada setiap angka yang diketik.
2. Menekan **Enter** atau **Tab** menyelesaikan pengisian, menghitung hasil, lalu mengaktifkan kotak Nilai Acuan berikutnya yang tampil pada tabel. Fokus tidak memaksa tabel bergulir ke atas; **Shift+Tab** tetap mengikuti navigasi browser.
3. Klik di luar kotak Nilai Acuan juga menyelesaikan pengisian. Status, Selisih, rekomendasi, justifikasi, warna baris, dan ringkasan statistik diperbarui setelah pengisian selesai.
4. Pembaruan biasa dilakukan pada baris terkait tanpa membuat ulang seluruh tabel. Jika status baru tidak lagi cocok dengan filter aktif atau memengaruhi urutan sort Status, tabel disegarkan dengan menjaga posisi gulir selama masih memungkinkan.
5. Filter Setting dan Logic dari v125, rumus evaluasi, Isi Otomatis Uji Coba, penyimpanan database, autentikasi Admin/Level 1, serta BA PDF tetap dipertahankan.
6. Sintaks JavaScript, keunikan ID HTML, pengujian interaksi Enter/Tab/klik di luar di Chromium terisolasi, dan regresi filter Setting/Logic lulus. Pengujian melalui server lokal terhalang pembatasan lingkungan; Generate BA PDF aktual, login/simpan Supabase produksi, dan GitHub Pages belum diuji.

## Deployment

### GitHub Pages

Ganti `index.html` dan `README.md` di root branch `main` (atau branch aktif GitHub Pages), lalu commit kedua file. Pastikan deployment berhasil melalui **Settings → Pages**, buka URL aplikasi dengan `?v=126`, dan lakukan `Ctrl + F5`. Uji input Nilai Acuan pada baris tengah tabel: ketik beberapa digit, tekan Enter/Tab, lalu coba klik di luar input; pastikan scroll tidak meloncat. Jika ada masalah, pulihkan kedua file dari commit v125.

### Google Apps Script

**Tidak perlu perubahan.** File `.gs` dan deployment Web App lama tidak perlu diperbarui; URL `/exec` tetap digunakan.

### Supabase

**Tidak perlu perubahan.** Jangan menjalankan ulang `supabase-setup.sql` atau mengubah schema, RLS, Auth, dan data server. Jika menguji penyimpanan, gunakan user Supabase Admin asli; bypass admin bukan bukti keberhasilan simpan.
