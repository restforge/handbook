# `processor create`

> Generate processor baru dari file payload JSON.

## Pattern

```
npx restforge processor create --project=<NAME> --name=<NAME> --payload=<FILE> [options]
```

## Flag Wajib

| Flag | Default | Keterangan |
|------|---------|-----------|
| `--project <NAME>` | - | Nama project target |
| `--name <NAME>` | - | Nama processor |
| `--payload <FILE>` | - | Nama file payload JSON, dengan atau tanpa `.json`. Nama diubah menjadi huruf kecil oleh CLI, sehingga `OrderValidator` dicari sebagai `ordervalidator.json`. File dicari di `payload/` lalu di root working directory. Subfolder di dalam `payload/` boleh ditulis dan menjadi bagian URL ([Subfolder Payload](#subfolder-payload)) |

## Flag Opsional

| Flag | Default | Keterangan |
|------|---------|-----------|
| `--database <TYPE>` | auto-detect | Tipe database (`postgres`, `mysql`, `oracle`, `sqlite`) |
| `--force` | `false` | Archive lalu timpa file implementasi processor existing (lihat section Perilaku Re-run) |
| `--skip-sql-validation` | `false` | Lewati validasi keyword SQL |

## Contoh

```bat
npx restforge processor create --project=my-app --name=order-validator --payload=order-validator.json
```

## Subfolder Payload

Payload processor di subfolder `payload/` menghasilkan route bersubfolder dengan aturan yang sama seperti [`endpoint create`](../endpoint/create.md#subfolder-payload). Aturan ini hanya berlaku untuk PostgreSQL.

```bat
npx restforge processor create --project=keelpax --name=asset-sync --payload=mobile/v1/asset-sync.json
```

Router endpoint ditulis ke `src/modules/keelpax/mobile/v1/asset-sync.js`, sedangkan file implementasi processor ditulis ke `src/modules/keelpax/mobile/v1/processor/asset-sync/`. File implementasi yang sudah ada tidak ditimpa, sesuai [Perilaku Re-run](#perilaku-re-run). Processor versi lama ditandai usang lewat key [`deprecated`](../../../catalogs/rdf/deprecated.md).

## Perilaku Re-run

Menjalankan ulang command pada processor yang sudah ada berperilaku sebagai berikut:

| Kondisi | Endpoint router & metadata | File implementasi processor |
|---------|---------------------------|------------------------------|
| Tanpa `--force` | Selalu di-regenerate | Di-SKIP dengan pesan `custom code preserved`; kode custom aman |
| Dengan `--force` | Selalu di-regenerate | Diarsipkan ke `.restforge/archive/` terlebih dahulu, lalu ditimpa scaffold hasil generate |

Kontrak ini menjadi kunci workflow custom processor (lihat section "Processor Tanpa SQL" di [catalogs/rdf/processor.md](../../../catalogs/rdf/processor.md)): re-run tanpa `--force` aman dilakukan untuk memperbarui routing tanpa kehilangan business logic yang ditulis manual. Sebaliknya, `--force` menimpa file implementasi sehingga kode custom hanya tersisa di folder run `.restforge/archive/` (lihat [Arsip File Lama](../conventions.md#arsip-file-lama)).

---

**Lihat juga**: [`processor/`](./) · [`commands/`](../) · [`README`](../../../README.md)
