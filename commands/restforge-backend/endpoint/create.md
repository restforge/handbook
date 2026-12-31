# `endpoint create`

> Generate endpoint REST baru dari file payload JSON. Jika project belum ada, project akan dibuat sebagai bagian dari proses.

## Pattern

```
npx restforge endpoint create --project=<NAME> --name=<NAME> --payload=<FILE> --config=<ENV> [options]
```

## Flag Wajib

| Flag | Default | Keterangan |
|------|---------|-----------|
| `--project <NAME>` | - | Nama project target |
| `--name <NAME>` | - | Nama endpoint yang akan dibuat |
| `--payload <FILE>` | - | Nama file payload JSON, dengan atau tanpa `.json`. Nama diubah menjadi huruf kecil oleh CLI, sehingga `Users` dicari sebagai `users.json`. File dicari di `payload/` lalu di root working directory. Subfolder di dalam `payload/` boleh ditulis, misalnya `mobile/v1/asset-type.json`, dan menjadi bagian URL endpoint ([Subfolder Payload](#subfolder-payload)) |
| `--config <ENV>` | - | File config database (.env) untuk validasi schema payload-vs-database |

## Flag Opsional

| Flag | Default | Keterangan |
|------|---------|-----------|
| `--database <TYPE>` | auto-detect | Tipe database (`postgres`, `mysql`, `oracle`, `sqlite`) |
| `--skip-schema-check` | `false` | Lewati validasi schema database. Escape hatch untuk kondisi database offline atau maintenance. Shape RDF tetap divalidasi |
| `--force` | `false` | Timpa file yang sudah ada di output directory. Versi lama diarsipkan ke `.restforge/archive/` ([Arsip File Lama](../conventions.md#arsip-file-lama)) |
| `--create-examples` | `true` | Generate example files (curl, Postman, Insomnia) |
| `--skip-sql-validation` | `false` | Lewati validasi keyword SQL |
| `--no-audit-migration` | `false` | Lewati eksekusi audit table migration saat payload pakai `fieldPolicy` strategy `"audit"` (file SQL tetap ditulis ke `migrations/audit/`). Berguna untuk CI/CD pipeline atau production deployment yang ingin review DDL dulu sebelum eksekusi |
| `--verbose` | `false` | Tampilkan output verbose untuk debugging |

## Mekanisme Alternatif

Pada kondisi default, `--config` wajib disediakan setiap kali command
dijalankan. Tersedia dua mekanisme **opt-in** untuk mengubah behavior
tersebut:

### Pre-setup via `config set-default`

User dapat menyetel file config default per working directory sehingga
tidak perlu mengetik `--config` berulang kali:

```
npx restforge config set-default --config=db.env
```

Setelah perintah ini, command `endpoint create` akan fallback ke
`.restforge/defaults.json` bila `--config` tidak disediakan eksplisit.
Warning di-print ke stderr: `[restforge] Using default config: db.env`.

### Bypass Schema Validation via `--skip-schema-check`

Untuk kondisi khusus seperti database offline, maintenance, atau
tooling tanpa akses DB, validasi schema dapat di-bypass:

```
npx restforge endpoint create ... --skip-schema-check
```

Saat flag ini aktif, validasi schema database dilewati sepenuhnya. Flag
`--config` boleh kosong dalam mode ini karena file config tidak
dibaca sama sekali.

Flag ini tidak melewati validasi shape RDF. Payload dibaca dan diperiksa
strukturnya lebih dulu, sehingga error struktur seperti entri
`datatablesWhere` yang tidak valid tetap menghentikan command walau
`--skip-schema-check` dipakai.

## Validasi Schema Database

Command `endpoint create` melakukan cross-check antara
payload JSON dan struktur tabel database aktual sebelum codegen dimulai.
Validasi mencakup:

- Setiap kolom di `fieldName` harus ada di tabel database
- Kolom audit (`created_at`, `created_by`, `updated_at`, `updated_by`) harus
  ada di database bila `auditColumns` aktif (default behavior)
- Kolom database yang tidak ada di payload dilaporkan sebagai diff, kecuali
  kolom yang sengaja dihapus dari `fieldName` (lihat
  [Kolom yang Dihapus dari `fieldName`](../payload/generate.md#kolom-yang-dihapus-dari-fieldname))
- Query pada `viewQuery`, `datatablesQuery`, dan `exportQuery` harus berhasil
  dijalankan ke database, termasuk query di file SQL yang dirujuk lewat `file:`

Bila ditemukan drift, command exit dengan kode `1` dan tidak menulis file
output apa pun. File yang sudah ada tidak diarsipkan dan tidak ada folder run baru di `.restforge/archive/`.
Query yang gagal ditampilkan di bawah laporan drift beserta pesan database.

Query yang gagal tanpa drift yang menjelaskannya juga menghentikan command
dengan exit code `1`:

```
Schema Validation:
  [ERROR] Query check failed for datatablesQuery
  Query check failed against the database:
    [!] datatablesQuery: 42P01: relation "userz" does not exist
  Endpoint generation blocked.

  Resolution:
    1. Fix the query in payload/users.json or the SQL file it references
    2. Re-run endpoint create after resolving
```

Aturan status untuk query yang gagal sama dengan
[`payload validate`](../payload/validate.md#query-sql-yang-gagal).

Sebelum cross-check ini dijalankan, payload dibaca dan divalidasi strukturnya.
Kegagalan di tahap tersebut menghentikan command sebelum satu file pun ditulis,
dan tidak dapat dilewati dengan `--skip-schema-check` karena flag itu hanya
menyasar validasi schema database.

> **Peringatan upgrade:** Payload lapangan yang menulis `datatablesWhere` dengan
> prefiks alias tabel (misalnya `a.supplier_code`) sebelumnya lolos generate walau
> entri itu tidak pernah berfungsi saat pencarian. Payload semacam itu sekarang
> menghentikan `endpoint create` di tahap validasi struktur. Langkah pembersihannya:
> jalankan [`payload validate`](../payload/validate.md#logika-validasi) untuk melihat
> file yang bermasalah, lalu ganti entri beralias dengan nama kolom hasil SELECT yang
> disebutkan pesan error. Aturan lengkapnya ada di
> [Aturan `datatablesWhere`](../../../catalogs/rdf/validation-rules.md#aturan-datatableswhere).

Detail aturan validasi lihat [`catalogs/rdf/validation-rules.md`](../../../catalogs/rdf/validation-rules.md).

## Auth Guard

Bila payload memuat blok [`authGuard`](../../../catalogs/rdf/auth-guard.md)
dengan `enabled: true`, command turut men-generate middleware proteksi
`src/plugins/<project>-auth-guard.js` dan module loader memuatnya secara
otomatis sebelum plugin custom. Tanpa blok tersebut, output generate tidak
berubah sama sekali.

Pada project yang sudah dihubungkan dengan [`auth-service link`](../auth-service/link.md), env aplikasi berisi `AUTH_APP_CODE`. Bila RDF belum punya key `authGuard`, command memasang blok `authGuard` dengan `enabled: true`, `appCode` dari env, dan `publicPaths` kosong ke file RDF sebelum endpoint ditulis. Setelah endpoint ditulis, resource-nya ditambahkan ke `config/auth-manifest.json` dengan aturan penggabungan [`auth-service manifest`](../auth-service/manifest.md), dan output menampilkan bagian `Auth Service` beserta pengingat menjalankan [`auth-service provision`](../auth-service/provision.md). Aksi yang dilepas dari manifest karena tidak lagi dibuka RDF ditampilkan sebagai catatan di bagian yang sama. Manifest yang gagal diperbarui hanya menjadi peringatan dan tidak membatalkan endpoint.

Pada project dengan `TENANT_MODE=multi`, pemeriksaan scope tenant berjalan lebih dulu. RDF yang ditolak karena belum memiliki scope tenant tidak dipasangi `authGuard`, dan manifest tidak berubah.

## Subfolder Payload

Subfolder di dalam `payload/` menjadi segmen URL endpoint. Dengan aturan ini, satu resource bisa punya beberapa versi API yang berjalan berdampingan, misalnya versi baru untuk aplikasi web dan versi khusus untuk aplikasi mobile. Tidak ada flag tambahan, karena letak file payload sudah menentukan URL-nya.

| Payload | Route |
|---|---|
| `payload/asset-type.json` | `/api/keelpax/asset-type` |
| `payload/v2/asset-type.json` | `/api/keelpax/v2/asset-type` |
| `payload/mobile/v1/asset-type.json` | `/api/keelpax/mobile/v1/asset-type` |

Perintah berikut membuat endpoint mobile versi 1.

```bat
npx restforge endpoint create --project=keelpax --name=asset-type --payload=mobile/v1/asset-type.json --config=db.env
```

Module, model, dan file contoh ditulis ke subfolder yang sama dengan payload-nya, misalnya `src/modules/keelpax/mobile/v1/asset-type.js`. Endpoint ini tercatat terpisah dari endpoint root bernama sama, sehingga `endpoint list` menampilkan keduanya.

Endpoint dengan nama sama di subfolder berbeda boleh memakai SQL dan bentuk response yang berbeda, tetapi tetap mewakili resource yang sama. Karena itu, aturan berikut berlaku.

- Permission disatukan per nama endpoint. `asset-type`, `v2/asset-type`, dan `mobile/v1/asset-type` sama-sama memakai resource `ASSET_TYPE`, dan [`auth-service manifest`](../auth-service/manifest.md) mencatat satu resource dengan gabungan action dari semua versi.
- File SQL yang dirujuk lewat `file:` dicari dari folder payload masing-masing. `file:query/asset-type-mobile.sql` di `payload/mobile/v1/asset-type.json` dibaca dari `payload/mobile/v1/query/asset-type-mobile.sql`.
- Response cache dipisah per subfolder, sehingga response satu versi tidak pernah dikirim sebagai response versi lain.
- Event Kafka dikirim ke topic yang sama dengan endpoint root bernama sama, karena event mewakili perubahan data, bukan kontrak API.

Command menolak payload bersubfolder pada kondisi berikut.

- Subfolder bernama `query` atau `processor`, karena kedua nama itu sudah dipakai untuk file SQL dan handler processor.
- Subfolder pertama yang namanya sama dengan endpoint root, misalnya `payload/mobile/...` saat project sudah punya endpoint `mobile`. Endpoint root baru yang namanya sama dengan subfolder yang sudah dipakai juga ditolak.
- Dialect selain PostgreSQL. Untuk MySQL, Oracle, dan SQLite, payload tetap harus berada langsung di folder `payload/`.

Project yang dibuat dengan versi platform lama tetap bisa memakai subfolder. Saat endpoint bersubfolder pertama dibuat, command menulis ulang `src/modules/<project>.js` agar endpoint di subfolder ikut terpasang. Bila project punya file auth guard, file itu juga ditulis ulang walaupun payload tidak punya blok `authGuard`, sehingga endpoint bersubfolder tetap diperiksa permission-nya. Endpoint root tetap terpasang di route yang sama.

Endpoint versi lama ditandai usang lewat key [`deprecated`](../../../catalogs/rdf/deprecated.md) di payload-nya.

## Exit Code

| Code | Arti |
|------|------|
| `0` | Sukses |
| `1` | Schema drift terdeteksi atau query SQL gagal |
| `2` | Usage error (mis. flag `--config` tidak disediakan) |
| `3` | Connection error ke database |

## Contoh

```bat
:: Generate endpoint dengan validasi schema (mode default)
npx restforge endpoint create --project=my-app --name=users --payload=users.json --config=db.env

:: Generate dengan force overwrite (example files dibuat by default)
npx restforge endpoint create --project=my-app --name=orders --payload=orders.json --config=db.env --force

:: Generate endpoint versi 2 dari payload/v2/orders.json
npx restforge endpoint create --project=my-app --name=orders --payload=v2/orders.json --config=db.env

:: Generate tanpa example files
npx restforge endpoint create --project=my-app --name=orders --payload=orders.json --config=db.env --create-examples=false

:: Generate endpoint saat database offline (escape hatch)
npx restforge endpoint create --project=my-app --name=visitors --payload=visitors.json --skip-schema-check

:: Generate endpoint dengan fieldPolicy audit, tulis DDL audit table ke file (skip eksekusi)
npx restforge endpoint create --project=my-app --name=protected_item --payload=protected_item.json --config=db.env --no-audit-migration
```

## Resolusi Drift

Bila command exit dengan kode `1` karena drift, opsi resolusi:

1. Re-sync payload dari database aktual (resolver kanonik untuk drift,
   termasuk audit columns):
   ```
   npx restforge payload sync --table=<table> --config=<ENV>
   ```
2. Tambah kolom missing ke schema database (terutama kolom audit) bila
   memang seharusnya ada
3. Tetapkan `"auditColumns": false` di payload secara manual bila ingin override
   tanpa menjalankan sync

`payload sync` resolve `auditColumns` secara otomatis:
bila tabel tidak punya kolom audit standar, command akan menetapkan
`"auditColumns": false` di payload setelah sync. Detail lihat
[`commands/restforge-backend/payload/sync.md`](../payload/sync.md#resolusi-audit-columns-audit-columns-resolution).

---

**Lihat juga**: [`endpoint/`](./) · [`commands/`](../) · [`README`](../../../README.md)
