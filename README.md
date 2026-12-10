# Rapor & Leger Digital — SMAIT Al-Ittihad Pekanbaru

Tampilan aplikasi rapor Kurikulum Merdeka (satu file `index.html`) yang di-hosting di GitHub Pages.
Seluruh data tersimpan di Google Sheets + Google Drive melalui backend Google Apps Script (`Code.gs`).

## Cara memasang

1. **Backend**: tempel `Code.gs` dan file HTML `index` (isi `index.html`) di proyek Apps Script →
   *Terapkan → Kelola deployment → Edit → Versi baru*, dengan *Jalankan sebagai: Saya* dan *Akses: Siapa saja*.
2. **GitHub Pages**: unggah `index.html`, `README.md`, dan `.nojekyll` ke repositori ini →
   *Settings → Pages → Deploy from a branch → main / (root)*.
3. Buka `https://<username>.github.io/<nama-repo>/`. Lencana kanan atas harus bertuliskan **Server Google Sheets**.

URL Apps Script sudah tertanam di `index.html` (konstanta `RAPOR_API_URL`). Bila URL berubah, klik lencana server
di aplikasi dan tempel URL baru, atau ubah konstanta tersebut.

## Keamanan

- Password akun bawaan **tidak** ada di file ini; hanya di `Code.gs` (server). Segera ganti password setelah masuk pertama kali.
- File ini aman dipublikasikan: semua aksi divalidasi ulang di server (token sesi, peran, kunci leger).

## Format impor nilai guru mapel

Excel **INPUT NILAI AKADEMIK** (sheet per kelas: No. · Nama · UH 1 · NILAI HARIAN 1 · … · PTS · R-PTS · PAT · R-PAT ·
% KEHADIRAN · NILAI RAPORT PENGETAHUAN · Capaian Pembelajaran · DESKRIPSI) atau JSON berbentuk sama
(`"format": "INPUT_NILAI_AKADEMIK"`). Contoh terbaik: unduh dari aplikasi lewat **Unduh Excel kelas ini** / **Unduh JSON**.
