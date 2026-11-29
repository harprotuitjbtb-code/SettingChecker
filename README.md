# Relay Setting Checker / PROTEKSI PT. PLN UIT JBM — UI v124

UI v124 menggunakan UI v123 sebagai baseline dan mempertahankan seluruh fitur lama. Perubahan utamanya adalah penyederhanaan Isi Otomatis Uji Coba: Nilai Acuan kategori Nilai Perhitungan mengikuti Nilai Setting dan gambar Logic Terimplementasi mengikuti Logic Acuan agar hasilnya Sesuai/Sesuai Persis. Build: 30 November 2026.

## File utama

- `index.html`: file utama UI v124 untuk GitHub Pages.
- `README.md`: dokumentasi versi terbaru untuk GitHub.
- `relay-setting-checker-ui-v120-lengkap.html`: salinan HTML historis v120, tidak diubah.
- `APPS_SCRIPT_DATABASE_SETTING.gs`: Apps Script v120 untuk migrasi strict GI + Bay + Redundansi, tidak diubah.
- `supabase-setup.sql`: SQL lengkap Supabase, tidak berubah dan tidak perlu dijalankan ulang untuk v124.
- `AUDIT_LENGKAP_UI_V120.md`: hasil audit historis v120, tidak diubah.

## Perubahan v124

1. Tombol **Isi Otomatis Uji Coba Setting** menyamakan **Nilai Acuan** dengan **Nilai Setting** pada kategori **Nilai Perhitungan** yang memiliki nilai aktual, sehingga statusnya **Sesuai** tanpa rekomendasi atau justifikasi.
2. Untuk baris Setting lainnya yang masih memerlukan evaluasi, pengisian variasi rekomendasi dan justifikasi tetap dipertahankan. Baris yang sudah **Sesuai** tidak diubah.
3. Tombol **Isi Otomatis Uji Coba Logic** menyalin gambar **Logic Acuan** ke **Logic Terimplementasi** dan memberi evaluasi **Sesuai Persis**, tanpa rekomendasi atau justifikasi.
4. Jika Nilai Setting atau gambar Logic Acuan belum tersedia, sistem tidak membuat nilai/gambar pengganti dan menampilkan pemberitahuan bahwa pengisian belum lengkap.
5. Fitur uji coba tetap memakai sakelar Pengaturan Menu; tidak otomatis menyimpan hasil simulasi ke database server. Perbandingan Setting, validasi Logic, layout BA PDF, autentikasi, dan Supabase tidak berubah.
6. Pemeriksaan sintaks JavaScript, ID HTML, dan pengujian browser terisolasi untuk pengisian Setting/Logic lulus. Generate PDF aktual dan penyimpanan Supabase produksi belum diuji.

## Deployment

### GitHub Pages

Ganti `index.html` dan `README.md` di root branch `main` (atau branch aktif GitHub Pages), kemudian commit kedua file. Periksa deployment pada **Settings → Pages**, buka URL dengan `?v=124`, lalu lakukan `Ctrl + F5`. Verifikasi statistik dan hasil Generate BA. Jika bermasalah, pulihkan kedua file dari commit v123.

### Google Apps Script

**Tidak perlu perubahan.** Jangan mengganti file `.gs` atau melakukan redeploy Web App karena pembaruan ini hanya pada HTML. URL `/exec` tetap digunakan.

### Supabase

**Tidak perlu perubahan.** Jangan menjalankan ulang `supabase-setup.sql` atau mengubah schema, RLS, Auth, dan data server. Verifikasi penyimpanan server hanya dengan user Supabase Admin asli; bypass admin bukan bukti keberhasilan simpan.
