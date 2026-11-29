# Relay Setting Checker / PROTEKSI PT. PLN UIT JBM — UI v125

UI v125 menggunakan UI v124 sebagai baseline dan mempertahankan seluruh fitur lama. Perubahan utamanya adalah perbaikan filter tabel hasil Setting dan Logic agar pilihan benar-benar membatasi baris yang tampil, penambahan jumlah pada tiap pilihan filter, dan penjagaan pilihan checkbox saat melakukan pencarian. Build: 30 November 2026.

## File utama

- `index.html`: file utama UI v125 untuk GitHub Pages.
- `README.md`: dokumentasi versi terbaru untuk GitHub.
- `relay-setting-checker-ui-v120-lengkap.html`: salinan HTML historis v120, tidak diubah.
- `APPS_SCRIPT_DATABASE_SETTING.gs`: Apps Script v120 untuk migrasi strict GI + Bay + Redundansi, tidak diubah.
- `supabase-setup.sql`: SQL lengkap Supabase, tidak berubah dan tidak perlu dijalankan ulang untuk v125.
- `AUDIT_LENGKAP_UI_V120.md`: hasil audit historis v120, tidak diubah.

## Perubahan v125

1. Filter hasil Pengecekan Setting sekarang hanya menampilkan baris yang sesuai pilihan; penanda sementara hasil Isi Otomatis Uji Coba tidak lagi melewati filter yang aktif.
2. Pilihan pada setiap popup filter kolom Setting (Group Setting, Setting Title, Kategori, Status) menampilkan jumlah baris, misalnya `Sesuai (130)`.
3. Pilihan pada popup filter kolom Logic (Logic Acuan, Evaluasi Logic, Rekomendasi) juga menampilkan jumlah baris masing-masing.
4. Jumlah pilihan dihitung dari data hasil pengecekan setelah filter kolom lain diterapkan, tetapi mengabaikan filter pada kolom yang sedang dibuka. Nilai kosong ditampilkan sebagai `(Kosong)` beserta jumlahnya.
5. Pencarian dalam popup tetap mempertahankan centang yang tidak sedang terlihat. **Pilih Semua** berlaku pada pilihan yang tampil dalam pencarian. Pilihan dalam satu kolom bersifat ATAU; antar kolom bersifat DAN.
6. Filter/sort di kedua tabel tetap dapat digunakan; tidak ada perubahan pada rumus evaluasi, Isi Otomatis Uji Coba, penyimpanan, autentikasi Admin/Level 1, struktur tabel, atau BA PDF.
7. Sintaks JavaScript, ID HTML, dan pengujian filter di Chromium dengan data simulasi lulus. Pengujian browser melalui GitHub Pages, Generate BA PDF aktual, serta login/simpan Supabase produksi belum dilakukan.

## Deployment

### GitHub Pages

Ganti `index.html` dan `README.md` di root branch `main` (atau branch aktif GitHub Pages), lalu commit kedua file. Pastikan deployment berhasil melalui **Settings → Pages**, buka URL aplikasi dengan `?v=125`, dan lakukan `Ctrl + F5`. Uji filter Setting dan Logic serta opsi dengan jumlah baris. Jika ada masalah, pulihkan kedua file dari commit v124.

### Google Apps Script

**Tidak perlu perubahan.** File `.gs` dan deployment Web App lama tidak perlu diperbarui; URL `/exec` tetap digunakan.

### Supabase

**Tidak perlu perubahan.** Jangan menjalankan ulang `supabase-setup.sql` atau mengubah schema, RLS, Auth, dan data server. Jika kelak menguji penyimpanan, gunakan user Supabase Admin asli; bypass admin bukan bukti keberhasilan simpan.
