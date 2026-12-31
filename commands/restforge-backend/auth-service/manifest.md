# `auth-service manifest`

> Menyusun manifest permission dari RDF project aplikasi yang `authGuard`-nya aktif.

Manifest adalah file JSON berisi app code dan daftar resource beserta aksinya. [`provision`](./provision.md) membaca file ini untuk mendaftarkan permission ke layanan auth.

Pada project yang sudah dihubungkan dengan [`link`](./link.md), [`endpoint create`](../endpoint/create.md) memperbarui `config/auth-manifest.json` setiap kali endpoint ditulis, dengan aturan penggabungan yang sama seperti perintah ini. `manifest` dipakai untuk menyusun ulang file secara manual, misalnya setelah matriks `action` RDF diedit tanpa menjalankan `endpoint create`, atau untuk menulis manifest ke lokasi lain.

## Pattern

```
npx restforge auth-service manifest --project=<NAME> [OPTIONS]
```

## Flag

| Flag | Wajib | Default | Keterangan |
|------|-------|---------|-----------|
| `--project <NAME>` | Ya | - | Nama project aplikasi |
| `--output <FILE>` | Tidak | `config/auth-manifest.json` | Lokasi file manifest |

## Prasyarat

- [`auth-service link`](./link.md) sudah dijalankan dan endpoint project sudah dibuat, sehingga RDF project memiliki `authGuard` aktif.

## Apa yang Dikerjakan

1. Memilih RDF project yang `authGuard`-nya aktif.
2. Menurunkan satu resource per endpoint. Nama resource berasal dari nama endpoint dalam huruf besar, dengan `-` menjadi `_`. Endpoint dengan [`authGuard.resource`](../../../catalogs/rdf/auth-guard.md#endpoint-pembantu-halaman-induk) tidak menjadi resource sendiri dan action-nya digabung ke resource halaman induk. Endpoint dengan `authGuard.manifest: false` atau `authGuard.externalResource: true` dilewati.
3. Menyelaraskan aksi dengan matriks `action` RDF saat ini.
4. Mengisi `description` resource yang belum punya description.
5. Menulis manifest ke `--output`.

Aksi yang diturunkan dari RDF mengikuti tabel berikut.

| Aksi | Action RDF |
|------|-----------|
| `CREATE` | `create`, `createComposite` |
| `READ` | `read`, `readComposite`, `datatables`, `first`, `lookup`, `aggregate` |
| `UPDATE` | `update`, `updateComposite`, `adjust`, `restore`, `upload` |
| `DELETE` | `delete` |
| `EXPORT` | `export` |
| `IMPORT` | `import` |
| `CHANGE_STATUS` | `workflow` |

Bila aksi dimatikan di RDF, aksi itu dilepas dari manifest dan output menampilkan catatan. Permission yang sudah terdaftar lewat `provision` tidak dihapus. Aksi bertanda `manual` dikecualikan dari aturan ini, seperti dijelaskan di [Aksi Turunan yang Ditulis Manual](#aksi-turunan-yang-ditulis-manual).

## Description Resource

Resource yang belum punya `description` mendapat nilai awal berbahasa Inggris. Nilainya diambil dari key `description` di RDF resource tersebut. Bila RDF tidak punya `description`, `manifest` menyusun kalimat dari nama resource, misalnya `Manage item records.` untuk resource `ITEM`.

```json
{
  "appCode": "MYAPP",
  "resources": [
    {
      "resource": "ITEM",
      "description": "Manage item records.",
      "actions": ["CREATE", "READ", "UPDATE", "DELETE"]
    }
  ]
}
```

Description resource tampil di baris resource pada halaman Assign Permissions editor [RBAC](../../restforge-frontend/rbac.md#matriks-assign-permissions). Ganti nilainya dengan keterangan yang lebih jelas, lalu jalankan `provision`.

## Menambah Isi Manifest Sendiri

Manifest boleh diedit setelah dibuat. Isi berikut dipertahankan saat `manifest` atau `endpoint create` menyusun ulang file ini.

- aksi yang tidak diturunkan dari RDF, misalnya `PRINT` atau `APPROVE`
- `categories`, `category`, dan `sortOrder`
- description resource dan description aksi

Description aksi ditulis sebagai object `{ "action": "...", "description": "..." }` di dalam `actions`. `manifest` tidak pernah membuat description aksi.

```json
{
  "appCode": "MYAPP",
  "categories": [{ "name": "Master Data", "sortOrder": 10 }],
  "resources": [
    {
      "resource": "ITEM",
      "description": "Product catalog with price per item.",
      "actions": [
        "CREATE",
        "READ",
        "UPDATE",
        "DELETE",
        { "action": "PRINT", "description": "Print item price labels." }
      ],
      "category": "Master Data"
    }
  ]
}
```

`PRINT` tidak dijaga endpoint mana pun. Permission ini dipakai kode frontend untuk menampilkan atau menyembunyikan tombol cetak.

Resource yang endpoint atau RDF-nya sudah dihapus tetap ada di manifest dan output menampilkan peringatan.

### Aksi Turunan yang Ditulis Manual

Sebagian permission diperiksa oleh kode tulisan tangan, bukan oleh guard endpoint. Contohnya processor yang menyimpan perubahan dan memeriksa permission `UPDATE`, sementara RDF endpoint-nya hanya membuka action baca. Karena nama aksinya termasuk tabel aksi turunan, `UPDATE` yang ditulis biasa ikut dilepas setiap kali manifest disusun ulang.

Tulis aksi seperti ini sebagai object dengan `"manual": true` agar tetap dipertahankan walaupun RDF tidak membukanya.

```json
{
  "resource": "ASSET_CLASS_MAPPING",
  "description": "View the asset classification tree and set the asset class of each node.",
  "actions": [
    "READ",
    { "action": "UPDATE", "manual": true, "description": "Set the asset class of a classification node." }
  ]
}
```

`provision` mendaftarkan aksi bertanda `manual` sebagai permission biasa, dalam contoh ini `ASSET_CLASS_MAPPING_UPDATE`. Key `manual` hanya dibaca saat manifest digabung dan nilainya harus `true` atau `false`. Aksi turunan tanpa tanda ini tetap mengikuti matriks `action` RDF.

## Contoh

```bat
cd /d D:\projects\myapp
npx restforge auth-service manifest --project=myapp
npx restforge auth-service manifest --project=myapp --output=config/auth-manifest.json
```

## Output

```
Permission manifest (config/auth-manifest.json), appCode MYAPP:
  ITEM (endpoint item): CREATE, READ, UPDATE, DELETE
  added: ITEM

Manifest written: config/auth-manifest.json
Manual actions (e.g. PRINT, APPROVE), categories, category, sortOrder, and description can be added to the file; they are kept on the next run.
A derived action (e.g. UPDATE) checked only by hand-written code is kept when written as {"action": "UPDATE", "manual": true}.
Next: npx restforge auth-service provision --manifest=config/auth-manifest.json --owner-email=<owner email>
```

Bila isi manifest tidak berubah, output menampilkan `Manifest unchanged`.

## Error Umum

| Pesan | Penyebab |
|-------|----------|
| `No RDF of project ... has an enabled authGuard` | `link` belum dijalankan untuk project |
| `RDF files of project ... declare different authGuard.appCode values` | RDF memakai app code berbeda. Jalankan `link` lagi agar seragam |
| `authGuard.resource '...' of endpoint '...' does not match any endpoint of project ...` | Resource induk tidak dimiliki endpoint lain di project. Buat endpoint induknya, atau pasang `externalResource: true` bila resource itu milik project lain |
| `Existing manifest ... is not valid JSON` | File manifest rusak. Perbaiki atau hapus file tersebut |

---

**Lihat juga**: [`auth-service/`](./README.md) · [`link`](./link.md) · [`provision`](./provision.md) · [`commands/`](../../README.md) · [`README`](../../../README.md)
