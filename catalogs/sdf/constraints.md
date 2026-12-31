# Sistem Constraint

Constraint mengikuti type, dipisah spasi, urutan bebas.

| Shorthand | Format | Deskripsi |
|-----------|--------|-----------|
| `pk` | standalone | Menandai field sebagai primary key |
| `notnull` | standalone | Field wajib diisi (tidak boleh NULL) |
| `unique` | standalone | Nilai harus unik di seluruh tabel |
| `default:VALUE` | dengan value | Nilai default saat insert tanpa nilai |
| `index` | standalone | Auto-create single column index |

> **Catatan**: Foreign key tidak ditulis sebagai constraint di field. Field foreign key cukup dideklarasikan sebagai kolom biasa, lalu relasinya ditulis di property `relations` (lihat [Foreign Key](#foreign-key) di bawah).

> **Catatan**: Constraint `autoUpdate` **DEPRECATED** dan tidak termasuk di tabel di atas. RESTForge masih menerima token ini untuk backward compatibility, namun token tersebut tidak memiliki efek fungsional apa pun (output DDL identik dengan `'timestamp'` biasa). Auto-update untuk field `updated_at` ditangani sepenuhnya oleh runtime melalui konvensi `auditColumns` di RDF. Dokumentasi lama dapat dibaca di bagian [Constraint `autoUpdate` (DEPRECATED)](#constraint-autoupdate-deprecated) di bawah, namun **tidak boleh digunakan di template baru**.

## Constraint `pk`

Menandai field sebagai primary key. Hanya satu field per model yang boleh punya constraint `pk`.

```javascript
category_id: 'string:36 pk'
```

Untuk composite primary key, gunakan property `primaryKey` di level options (lihat halaman [`composite-primary-key.md`](./composite-primary-key.md)).

### Konvensi Primary Key

Primary key tabel baru dinamai `<table>_id` dan bertipe `string:36`. Nilai bisnis seperti kode atau nama disimpan di kolom `unique` tersendiri, karena halaman hasil generate menyembunyikan kolom primary key.

```javascript
module.exports = ({ defineModel }) => defineModel('buku', {
  fields: {
    buku_id: 'string:36 pk',
    kode:    'string:20 notnull unique',
    judul:   'string:200 notnull'
  }
});
```

[`schema validate`](../../commands/restforge-backend/schema/validate.md#peringatan-konvensi-primary-key) menampilkan peringatan `primary-key-convention` untuk primary key di luar konvensi ini. Primary key composite tidak diperiksa.

Tabel dari database yang sudah ada boleh mempertahankan key aslinya. Tulis `primaryKeyConvention: false` untuk mematikan peringatan pada tabel tersebut. Opsi ini tidak mengubah DDL.

```javascript
module.exports = ({ defineModel }) => defineModel('gudang', {
  primaryKeyConvention: false,
  fields: {
    id:   'bigint pk',
    nama: 'string:100 notnull'
  }
});
```

## Constraint `notnull`

Field wajib diisi.

```javascript
category_name: 'string:100 notnull'
```

Jika field punya `pk`, otomatis `notnull` (tidak perlu ditulis eksplisit). Aturan auto-`notnull` ini juga berlaku untuk semua field yang tercantum di property `primaryKey` (composite primary key).

## Constraint `unique`

Nilai harus unik. Untuk composite unique, gunakan property `uniques` di level options.

```javascript
category_code: 'string:20 unique'
```

## Constraint `default:VALUE`

Nilai default saat insert. Format value:

| Tipe value | Sintaks shorthand | Hasil |
|------------|-------------------|-------|
| Boolean | `default:true` atau `default:false` | Boolean literal |
| Integer | `default:0`, `default:100` | Integer literal |
| Decimal | `default:0.01`, `default:-1.5` | Numeric literal |
| String | `default:'INDONESIA'` | String literal (gunakan single quote) |
| Function | `default:now()` | Pemanggilan function (di-translate ke native function per dialect) |
| Constant | `default:current_date` | SQL constant |

Angka pecahan ditulis tanpa kutip dan wajib punya digit di kedua sisi titik, sehingga `.5` dan `1.` ditolak. Default pecahan hanya berlaku untuk kolom `decimal`, sedangkan `integer default:1.5` atau `bigint default:1.5` ditolak saat schema dimuat.

### Translasi `default:now()` per Dialect

Function `now()` diterjemahkan oleh DDL generator ke native function per dialect:

| Dialect | Native function |
|---------|-----------------|
| PostgreSQL | `CURRENT_TIMESTAMP` |
| MySQL | `CURRENT_TIMESTAMP(3)`, presisinya sama dengan kolom `DATETIME(3)` |
| Oracle | `SYSTIMESTAMP` |
| SQLite | `CURRENT_TIMESTAMP` |

**Contoh:**

```javascript
fields: {
  is_active:      'boolean default:true',
  amount_payable: 'decimal:15,2 default:0',
  country:        'string:100 notnull default:\'INDONESIA\'',
  inbound_date:   'date notnull default:current_date',
  created_at:     'timestamp default:now()',
  clockin:        'timestamptz default:now()'
}
```

## Foreign Key

Field foreign key ditulis sebagai kolom biasa dengan tipe yang sama seperti kolom yang dirujuk. Kolom UUID, baik primary key maupun foreign key yang merujuknya, memakai `string:36`. Relasinya dideklarasikan di property `relations` dengan tipe `belongsTo`.

```javascript
fields: {
  category_id: 'string:36 notnull'
},
relations: {
  category: {
    type: 'belongsTo',
    localKey: 'category_id',
    references: 'category_id',
    onDelete: 'restrict'
  }
}
```

Properti `relations` selengkapnya ada di halaman [`foreign-keys.md`](./foreign-keys.md). Parser masih menerima shorthand `fk:TABLE.COLUMN` di field agar schema lama tetap terbaca, tetapi shorthand ini tidak dipakai untuk tabel baru.

## Constraint `index`

Auto-create single column index pada field tersebut. Alternatif lebih singkat daripada mendaftarkan field di array `indexes`.

```javascript
fields: {
  inbound_date: 'date notnull index'
}
```

Setara dengan:

```javascript
fields: {
  inbound_date: 'date notnull'
},
indexes: ['inbound_date']
```

## Constraint `autoUpdate` (DEPRECATED)

> **STATUS: DEPRECATED.** Constraint ini tidak boleh digunakan di template baru. RESTForge masih menerima token ini untuk backward compatibility, namun token tersebut tidak memiliki efek fungsional apa pun.

### Konvensi Baru (Yang Harus Digunakan)

Untuk field `updated_at`, gunakan deklarasi plain:

```javascript
fields: {
  updated_at: 'timestamp'
}
```

Auto-update untuk field `updated_at` ditangani sepenuhnya oleh runtime melalui konvensi `auditColumns` di **RDF** (Resource Definition File). Mekanisme ini bekerja berdasarkan **konvensi nama field**, bukan berdasarkan marker SDF. Detail penanganan dapat dibaca di [`rdf/audit-columns.md`](../rdf/audit-columns.md).

### Keterbatasan Modifier `autoUpdate`

Modifier ini tidak memberikan efek apa pun pada database maupun runtime:

- **Output DDL identik** dengan `'timestamp'` biasa. Tidak ada `ON UPDATE` clause, tidak ada trigger, tidak ada DEFAULT.
- **Tidak terdeteksi oleh `schema diff`** sehingga penambahan atau penghapusan marker tidak menghasilkan migration script.
- **Tidak dapat dipulihkan** dari introspeksi database (roundtrip SDF → DB → SDF akan kehilangan marker).
- **Tidak memengaruhi runtime.** Runtime mengisi `updated_at` dengan waktu saat ini menurut `TIMEZONE` berdasarkan nama kolom audit standar, bukan berdasarkan marker.

### Migrasi dari Pemakaian Lama

| Sebelum | Sesudah |
|---------|---------|
| `updated_at: 'timestamp autoUpdate'` | `updated_at: 'timestamp'` |

Tidak ada fungsionalitas yang hilang karena auto-update tetap bekerja di runtime tanpa marker tersebut.

### Aturan Validasi yang Masih Berlaku

Untuk template lama yang masih menggunakan modifier ini, validator masih memberlakukan aturan berikut:

- Hanya valid untuk type `timestamp`, `timestamptz`, atau `date`. Type lain akan
  melempar error: `field '<field>' constraint 'autoUpdate' only valid for type
  'timestamp', 'timestamptz', or 'date', got '<type>'`.
- Tidak boleh dikombinasikan dengan `default:` shorthand (misal `'timestamp default:now() autoUpdate'` akan melempar error).

## Auto-Index untuk `pk` dan `fk`

Generator akan otomatis menghasilkan index untuk:

| Sumber | Behavior |
|--------|----------|
| Field dengan `pk` | Index dibuat secara implisit oleh DDL constraint primary key (semua dialect) |
| Field di `relations[*].localKey` (belongsTo) | Index eksplisit dibuat dengan nama `idx_<table>_<column>` |
| Field dengan shorthand `fk:` (schema lama) | Index eksplisit dibuat dengan nama `idx_<table>_<column>` |

PostgreSQL dan Oracle tidak otomatis menghasilkan index untuk foreign key column, sehingga index eksplisit dari generator dibutuhkan. MySQL otomatis menghasilkan index untuk FK, namun generator tetap menulis DDL eksplisit untuk konsistensi lintas dialect.

Index FK tidak dibuat bila kolom `localKey` sudah unique sendirian, baik lewat constraint `unique` di field maupun lewat entri `uniques` yang hanya berisi kolom itu. Pola ini muncul pada relasi 1:1. Constraint unique sudah membuat index untuk kolom tersebut, dan Oracle menolak index kedua pada kolom yang sama dengan error `ORA-01408`.

```javascript
relations: {
  business_partner: { type: 'belongsTo', localKey: 'business_partner_id', references: 'business_partner_id' }
},
uniques: [
  ['company_id', 'customer_code'],
  ['business_partner_id']                       // relasi 1:1, index FK tidak dibuat
]
```

## Aturan Skip Emit untuk Index Redundan

Bila user mendeklarasikan field di `indexes` array tetapi kolom tersebut sudah punya implicit index dari sumber lain, generator tidak akan menulis `CREATE INDEX` untuk menghindari duplikasi. Sumber implicit index:

| Sumber implicit | Penjelasan |
|-----------------|------------|
| Field dengan constraint `unique` (single column) | UNIQUE constraint sudah menghasilkan index di semua dialect |
| Field dengan constraint `pk` | PRIMARY KEY constraint sudah menghasilkan index di semua dialect |
| Field di `uniques` (single column) | UNIQUE constraint sudah menghasilkan index di semua dialect, termasuk untuk kolom FK |
| Field di `uniques` (composite) | Composite UNIQUE constraint sudah menghasilkan index di semua dialect |
| Field di `relations[*].localKey` atau dengan shorthand `fk:` (schema lama) | Auto-emit dari aturan FK auto-index di atas |

**Contoh:**

```javascript
fields: {
  po_number:   'string:50 unique notnull',     // unique → implicit index
  supplier_id: 'string:36 notnull',
  status:      "string:20 default:'draft'"
},
indexes: [
  'po_number',                                  // skip (sudah implicit dari unique)
  'supplier_id',                                // skip (sudah implicit dari FK relations)
  'status'                                      // emit
],
relations: {
  supplier: {
    type: 'belongsTo',
    localKey: 'supplier_id',
    references: 'supplier_id'
  }
}
```

Hasil: hanya 1 `CREATE INDEX` untuk `status` di output DDL.

Penulisan `index` eksplisit di field shorthand atau di array `indexes` tetap diperbolehkan dan tidak akan menyebabkan error (parser tidak melempar error). Generator akan melakukan deduplikasi berdasarkan kolom dan melewati yang redundan.

---

**Lihat juga**: [`sdf/`](./) · [`catalogs/`](../) · [`README`](../../README.md)
