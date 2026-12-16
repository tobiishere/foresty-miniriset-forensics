# Mini Riset Digital Forensics: Verifikasi Integritas Bukti Digital Berbasis Read-Only & SHA-256

Repositori ini berisi sampel file uji (*dummy*) dan *hash manifest*
## Deskripsi Singkat
Eksperimen ini membandingkan ketahanan integritas barang bukti digital antara folder tanpa proteksi (`tanpa_kunci`) dan folder yang diamankan menggunakan pembatasan izin akses *read-only* (`chmod 444`) serta pencatatan sidik jari digital awal (`manifest.txt`) berbasis algoritma **SHA-256** (`sha256sum`).

## Struktur Repositori
- `tanpa_kunci/` : Folder *baseline* berisi 3 file *dummy* (`kenangan_kita.txt`, `pertemuanterakhirkami.jpeg`, dan `pesan_terakhir_untukmu.docx`) dengan izin akses bawaan (*read-write*).
- `read_only/` : Folder pengujian berisi 3 file *dummy* identik yang dikunci menggunakan atribut hanya-baca (`chmod 444`).
- `manifest.txt` : Berkas catatan nilai *hash* SHA-256 awal (*baseline*) dari seluruh file di dalam folder `read_only/` sebagai patokan verifikasi keutuhan data.

## Cara Reproduksi Pengujian (Linux / WSL)
> **Catatan:** GitHub tidak menyimpan atribut izin file lokal Linux (`chmod 444`), sehingga setelah mengunduh atau melakukan *clone* repositori ini, terapkan kembali perintah penguncian di bawah ini.

1. **Mencatat *hash* awal dan mengunci file bukti menjadi *read-only*:**
   ```bash
   sha256sum read_only/* > manifest.txt
   chmod 444 read_only/*
   chmod 444 manifest.txt
