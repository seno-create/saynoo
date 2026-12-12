# Saynoo Tools AI Generator

Laman kumpulan alat AI untuk membuat prompt gambar, slide, suara, dan video.
Dikembangkan oleh Muhammad Senoaji Wibowo.

## Isi folder

| Berkas | Fungsi |
|---|---|
| `index.html` | Halaman utama. Semua teks, menu, dan tautan diedit di sini. |
| `foto-seno.jpg` | Foto profil. |
| `README.md` | Panduan ini. |

## Cara mengedit menu, tautan, dan informasi

1. Buka `index.html` di GitHub, lalu klik ikon pensil untuk mengedit.
2. Cari bagian bertanda **BAGIAN YANG BISA ANDA EDIT** di bagian atas berkas.
3. Ubah teks di antara tanda kutip `"..."`. Jangan menghapus tanda kutip, titik dua, atau koma.
4. Simpan perubahan (Commit changes). Laman akan diperbarui dalam 1–2 menit.

### Menambah menu alat

Salin satu blok seperti ini, tempel di bawah blok terakhir dalam `alat: [ ... ]`, lalu ubah isinya:

```js
    {
      nama: "Prompt Kuis",
      deskripsi: "Soal pilihan ganda lengkap dengan kunci jawaban.",
      link: "https://alamat-alat-anda",
      warna: "ungu",
      ikon: "kuis"
    },
```

- Setiap blok `{ ... }` dipisahkan dengan koma.
- Pilihan **warna**: `biru`, `hijau`, `oranye`, `merah`, `ungu`, `teal`
- Pilihan **ikon**: `gambar`, `slide`, `suara`, `video`, `buku`, `kuis`, `dokumen`, `data`, `chat`, `bintang`

### Menghapus menu alat

Hapus satu blok `{ ... }` beserta koma setelahnya.

### Menambah atau menghapus kontak

Edit daftar `kontak: [ ... ]`. Pilihan **jenis**: `whatsapp`, `email`, `instagram`, `tiktok`, `youtube`, `web`.

### Mengganti foto

Unggah foto baru ke repositori (Add file → Upload files), lalu ubah `foto: "foto-seno.jpg"` sesuai nama berkasnya.
Selama berkas foto belum diunggah, laman memakai foto cadangan yang sudah tersimpan di bagian bawah `index.html`.

### Menyembunyikan bagian "Lihat bedanya"

Isi `contohBiasa: ""` (kosong).

## Jika laman tampil kosong setelah diedit

Biasanya ada tanda kutip, koma, atau kurung yang terhapus. Bandingkan dengan contoh di atas,
atau buka riwayat berkas (History) di GitHub untuk mengembalikan versi sebelumnya.
