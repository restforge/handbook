# `auth-service init`

> Memasang file layanan auth ke folder project aplikasi dan membuat file env layanan. Perintah ini tidak menyentuh database.

## Pattern

```
npx restforge auth-service init [OPTIONS]
```

## Flag

| Flag | Wajib | Default | Keterangan |
|------|-------|---------|-----------|
| `--app-config <FILE>` | Tidak | `db-connection.env` | File env aplikasi, sumber nilai `DB_*`, `LICENSE`, `TIMEZONE`, `DATEFORMAT`, dan `DATETIMEFORMAT` |
| `--config <FILE>` | Tidak | `auth.env` | File env layanan auth yang dibuat di folder `config/` |
| `--port <N>` | Tidak | `3100` | `SERVER_PORT` layanan auth |
| `--jwt-algorithm <ALG>` | Tidak | `HS256` | `HS256` atau `RS256`. `RS256` membuat keypair di `config/keys/` |
| `--force` | Tidak | `false` | Timpa file layanan auth yang sudah ada. File lama diarsipkan lebih dulu |

`--config` harus berbeda dari `--app-config`, karena layanan auth memakai file env sendiri.

## Prasyarat

- File env aplikasi ada di folder kerja atau di `config/`.
- Database pada file env aplikasi berupa PostgreSQL.

## Apa yang Dikerjakan

1. Memeriksa dialect database dari `--app-config`. Dialect selain PostgreSQL ditolak sebelum file apa pun ditulis.
2. Menyalin definisi schema, definisi endpoint, query, data awal, komponen, plugin, view, dan handler processor layanan auth ke folder project. File yang sudah ada dilewati.
3. Membuat `config/<--config>` berisi `DB_*`, `LICENSE`, dan pengaturan tanggal/waktu dari env aplikasi, lalu `SERVER_PORT`, kunci JWT, `APP_BASE_URL`, dan nilai contoh SMTP.
4. Mencatat `nodemailer`, `ejs`, dan `qrcode` sebagai dependency di `package.json` project. Dependency yang sudah tercatat tidak diubah, kecuali `nodemailer` versi lama seperti dijelaskan di [Versi `nodemailer`](#versi-nodemailer).

Kunci JWT bergantung pada `--jwt-algorithm`. Mode `HS256` membuat `JWT_SECRET` acak. Mode `RS256` membuat keypair RSA di `config/keys/` dan mengisi path private dan public key di file env.

Pengaturan tanggal/waktu terdiri dari `TIMEZONE`, `DATEFORMAT`, dan `DATETIMEFORMAT`, dan nilainya disalin apa adanya dari env aplikasi. Layanan auth harus memakai zona waktu yang sama dengan aplikasi agar masa berlaku link reset password, verifikasi email, dan undangan dihitung dengan benar. Key yang tidak ada di env aplikasi ditulis kosong, sehingga layanan auth memakai default yang sama dengan aplikasi. Bila `TIMEZONE` aplikasi diubah kemudian, ubah juga nilai di file env layanan auth.

Daftar file yang disalin ada di [Struktur Folder](./README.md#struktur-folder).

## Menjalankan Ulang dengan `--force`

Tanpa `--force`, `init` kedua melewati semua file yang sudah ada. Dengan `--force`, file yang sudah ada diarsipkan ke `.restforge/archive/` lalu ditimpa, sehingga perubahan lokal pada file layanan auth tetap bisa dipulihkan dari arsip.

Kunci JWT yang sudah ada dipertahankan. `JWT_SECRET` (atau keypair RS256) tidak dibuat ulang, sehingga token yang sudah terbit dan aplikasi yang sudah di-`link` tetap valid. Output menampilkan baris `Existing JWT key preserved`.

## Versi `nodemailer`

`init` mencatat `nodemailer` dengan rentang `^10.6.11`, karena semua versi sampai 10.1.3 terkena advisory keamanan. Bila `package.json` project mencatat rentang yang dimulai di bawah 10.1.4, misalnya `^9.0.3`, `init` menaikkannya ke `^10.6.11` dan menampilkan baris berikut.

```
  package.json updated, versions raised because of a security advisory: nodemailer
```

Jalankan `npm install` setelahnya agar versi baru terpasang. Nilai lain, misalnya `latest` atau URL git, tidak diubah.

## Pengiriman Email

Layanan auth mengirim email reset password, verifikasi email, dan notifikasi owner dari [`provision`](./provision.md#email-notifikasi-owner) lewat SMTP. Pengaturannya ada di file env layanan auth.

| Key | Keterangan |
|-----|-----------|
| `APP_BASE_URL` | Alamat folder frontend yang berisi `login.html`, tanpa garis miring di akhir. Link di email dimulai dengan nilai ini, misalnya `http://localhost:8000/reset-password.html?token=...`. Default `http://localhost:8000` |
| `SMTP_HOST`, `SMTP_PORT` | Server SMTP dan port-nya. Port 465 memakai SSL |
| `SMTP_USER`, `SMTP_PASSWORD` | Akun login ke server SMTP |
| `SMTP_FROM` | Alamat pengirim, misalnya `MYAPP <noreply@myapp.com>` |

`init` menulis key SMTP dengan nilai contoh seperti `smtp.example.com`. Selama nilai contoh itu belum diganti, email tidak terkirim. Halaman forgot password tetap menampilkan pesan yang sama, sedangkan `provision` menampilkan peringatan. Perubahan file env baru berlaku setelah layanan auth dijalankan ulang.

## Contoh

```bat
cd /d D:\projects\myapp
npx restforge auth-service init
npx restforge auth-service init --app-config=db-connection.env --port=3110
npx restforge auth-service init --jwt-algorithm=RS256
npx restforge auth-service init --force
```

Setelah `init`, jalankan `npm install` agar `nodemailer`, `ejs`, dan `qrcode` terpasang.

## Output

```
auth-service files:
  written: 75

auth-service environment (config/auth.env):
  written: DB_*, LICENSE, TIMEZONE, DATEFORMAT, and DATETIMEFORMAT copied from config/db-connection.env, SERVER_PORT=3100, JWT_ALGORITHM=HS256
  JWT_SECRET: generated (64 random bytes)

Runtime dependencies (nodemailer, ejs, qrcode):
  package.json updated, dependencies added: nodemailer, ejs, qrcode

auth-service initialized. The database was not touched.
Next steps:
  1. npm install
  2. npx restforge auth-service bootstrap
```

## Error Umum

| Pesan | Penyebab |
|-------|----------|
| `Application config file not found` | File env aplikasi tidak ada. Berikan lewat `--app-config` |
| `auth-service currently supports PostgreSQL only` | Database aplikasi bukan PostgreSQL |
| `--config must differ from --app-config` | Kedua flag menunjuk file yang sama |

Ketiga error muncul sebelum file apa pun ditulis.

---

**Lihat juga**: [`auth-service/`](./README.md) · [`bootstrap`](./bootstrap.md) · [`commands/`](../../README.md) · [`README`](../../../README.md)
