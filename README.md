# Info versi Rapikola

Berkas `versi.json` dibaca aplikasi admin setiap sekolah untuk memberi tahu bila ada versi stabil baru.
Isi `VITE_ALAMAT_INFO_VERSI` di Vercel dengan:

```
https://raw.githubusercontent.com/rapikola/versi/main/versi.json
```

Repo ini publik karena browser sekolah membacanya tanpa login. Kode aplikasi ada di repo privat organisasi.

## Memperbarui saat rilis

Setelah versi baru digabung ke cabang `stabil`, ubah `versi.json`:

| Kolom | Isi |
|---|---|
| `stabil` | Nomor versi, sama dengan `package.json` (`MAYOR.MINOR.PATCH`) |
| `tanggal` | Tanggal rilis, `YYYY-MM-DD` |
| `ringkasan` | Satu kalimat isi versi ini (paling banyak 300 huruf) |
| `perluDeployRules` | `true` bila CHANGELOG menulis "Perlu Deploy rules: ya" |
| `perluMigrasi` | Daftar langkah pembaruan data yang harus dijalankan admin, atau `[]` |
| `penting` | `true` untuk perbaikan keamanan yang harus segera dipasang |
| `panduan` | Alamat https panduan pembaruan |

Jangan menulis nama sekolah atau data apa pun di repo ini.
