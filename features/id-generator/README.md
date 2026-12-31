# ID Generator

ID Generator berfungsi untuk membuat identifier otomatis seperti nomor sales order, OTP, license key, dan voucher melalui satu layanan terpusat di atas Redis. Uniqueness tetap terjamin meski banyak request datang bersamaan, dan retry karena gangguan jaringan tidak menghasilkan nomor ganda.

Halaman ini berisi panduan tugas untuk konfigurasi backend maupun frontend. Spec atribut UDF `defaultValue.source: "idgen"` secara lengkap tersedia di [`catalogs/udf/id-generation.md`](../../catalogs/udf/id-generation.md).

> **Prasyarat:** Redis Server harus berjalan dan dapat diakses, karena seluruh counter dan pool nilai disimpan di Redis.

---

## Mengaktifkan IDGen di Backend (Backend Configuration)

Tambahkan master toggle dan koneksi Redis di file `.env`, lalu restart RESTForge runtime.

```env
IDGEN_ENABLED=true
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
```

Verifikasi lewat endpoint health sebelum dipakai di alur bisnis.

```
GET /api/inventory/idgen/health
```

```json
{ "success": true, "data": { "enabled": true, "redisConnected": true } }
```

> **Catatan:** Bila response berstatus 503, periksa nilai `IDGEN_ENABLED`, koneksi Redis, dan password Redis.

---

## Mengisi Field Otomatis di Frontend (Frontend Configuration)

Field pada halaman CRUD hasil generate dapat terisi otomatis dari IDGen melalui deklarasi `defaultValue.source: "idgen"` di payload UDF, tanpa menulis JavaScript.

```json
{
  "name": "invoice_no",
  "type": "text",
  "label": "Nomor Invoice",
  "readonly": true,
  "defaultValue": {
    "source": "idgen",
    "mode": "number",
    "resource": "invoice",
    "format": "yyyymm",
    "numDigits": 4,
    "separator": "/"
  }
}
```

Saat halaman di-generate ulang, form memanggil endpoint IDGen secara otomatis ketika dibuka, lalu mengisi field dengan nilai hasil generate.

> **Catatan:** Deklarasi frontend ini mengonsumsi service backend yang sama, sehingga backend wajib sudah aktif (`IDGEN_ENABLED=true` dan Redis terhubung). Bila tidak, field gagal terisi dan form menampilkan notifikasi error.

Pola idgen hanya berlaku pada field bertipe `number`, `text`, atau `textarea`. Untuk pola "preview lalu konfirmasi" memakai `reserve: true`, lihat Contoh End-to-End di akhir halaman. Spec atribut UDF lengkap ada di [`catalogs/udf/id-generation.md`](../../catalogs/udf/id-generation.md).

---

## Membuat Nomor Berurutan (Sequential Numbers)

Mode `number` menghasilkan nomor dokumen berurutan dengan format tanggal.

```
POST /api/inventory/idgen/number
```

```json
{
  "resource": "sales_order",
  "format": "yyyymm",
  "prefix": "SO",
  "separator": ".",
  "numDigits": 4
}
```

```json
{ "success": true, "data": { "value": "SO.202604.0001", "counter": 1, "isReused": false } }
```

Request berikutnya menghasilkan `SO.202604.0002`, lalu `SO.202604.0003`, dan seterusnya. Parameter `resource` memisahkan counter antar entity, sehingga nomor sales order tidak pernah tercampur dengan nomor invoice.

### Mengatur Kapan Counter Di-reset (Reset Period)

Parameter `format` menentukan kapan penomoran kembali ke angka satu.

| Format | Reset terjadi | Contoh hasil |
|--------|---------------|--------------|
| `text` | Tidak pernah | `INV-0001` |
| `yyyy` | Setiap tahun | `RPT/2026/001` |
| `yyyymm` | Setiap bulan | `SO.202604.0001` |
| `yyyymmdd` | Setiap hari | `LOG_20260408_00001` |

> **Catatan:** Reset terjadi otomatis tanpa cron job. Counter periode lama dibiarkan kedaluwarsa sendiri lewat TTL Redis.

---

## Memakai Kembali Nomor yang Dihapus (Reuse Pool)

Saat sebuah dokumen dihapus, kembalikan nomornya ke reuse pool agar urutan tetap rapat tanpa lubang.

```
POST /api/inventory/idgen/number/release
```

```json
{
  "resource": "sales_order",
  "formatKey": "SO_yyyymm_202604",
  "counterInt": 3
}
```

Sertakan `reuseDelete: true` pada request `number` berikutnya agar nomor terkecil di pool diambil lebih dulu sebelum counter dinaikkan.

```
POST /api/inventory/idgen/number
```

```json
{ "resource": "sales_order", "format": "yyyymm", "prefix": "SO", "numDigits": 4, "reuseDelete": true }
```

> **Catatan:** Tanpa `reuseDelete: true`, counter selalu naik dan pool diabaikan.

---

## Menampilkan Nomor Preview di Form (Reservation)

Reservation mendukung pola "preview lalu konfirmasi" pada form yang mungkin dibatalkan, misalnya form sales order. Nomor ditahan sementara saat form dibuka, dan baru menjadi final saat form disubmit.

Saat form dibuka, lakukan reserve untuk mendapat nomor preview beserta token.

```
POST /api/inventory/idgen/reserve
```

```json
{ "resource": "sales_order", "format": "yyyymm", "prefix": "SO", "numDigits": 4, "ttl": 1800 }
```

```json
{ "success": true, "data": { "token": "550e8400-...", "value": "SO.202604.0012", "counter": 12 } }
```

Saat form disubmit, kunci nomor sebagai final dengan token tersebut.

```
POST /api/inventory/idgen/reserve/confirm
```

```json
{ "token": "550e8400-..." }
```

Operasi lain yang tersedia dengan token yang sama:

| Operasi | Endpoint | Kapan dipakai |
|---------|----------|---------------|
| Cancel | `POST /idgen/reserve/cancel` | User menekan tombol "Batal", nomor langsung dilepas ke reuse pool |
| Extend | `POST /idgen/reserve/extend` | Form panjang, batas waktu perlu diperpanjang |
| Lookup | `GET /idgen/reserve/:token` | Memeriksa status reservation tanpa mengubahnya |

> **Catatan:** Bila form ditinggalkan tanpa konfirmasi, nomor dilepas otomatis setelah batas waktu (`ttl`) habis. Memanggil cancel hanya mempercepat pelepasan tersebut.

---

## Membuat OTP atau PIN (OTP and PIN)

Mode `pin` menghasilkan kode numerik acak seperti OTP. Parameter `ttl` menetapkan masa berlaku dalam detik, dan `ensureUnique` mencegah nilai sama dikeluarkan dua kali selama masih berlaku.

```
POST /api/inventory/idgen/pin
```

```json
{ "resource": "user_otp", "digits": 6, "ensureUnique": true, "ttl": 300 }
```

```json
{ "success": true, "data": { "value": "938749", "expiresAt": "2026-04-08T12:39:56.789Z" } }
```

> **Catatan:** Keacakan diambil dari `crypto.randomInt()` yang crypto-secure, bukan `Math.random()`, sehingga layak untuk kebutuhan keamanan.

---

## Membuat License Key (Serial Key)

Mode `serial` menghasilkan license key atau activation code. Pattern menentukan bentuk hasilnya, dengan `X` mewakili huruf besar dan angka acak.

```
POST /api/inventory/idgen/serial
```

```json
{ "resource": "license", "pattern": "XXXX-XXXX-XXXX-XXXX" }
```

```json
{ "success": true, "data": { "value": "A383-KL7E-XO09-N73N" } }
```

Placeholder pattern yang umum dipakai:

| Placeholder | Digantikan oleh |
|-------------|-----------------|
| `9` atau `N` | Angka `0-9` |
| `A` | Huruf besar `A-Z` |
| `X` | Huruf besar dan angka |
| `H` | Hex huruf besar `0-9 A-F` |

> **Catatan:** Pada mode `serial`, `ensureUnique` aktif secara default karena license key wajib unik.

---

## Membuat Voucher Code (Voucher Code)

Mode `code` menghasilkan voucher atau kupon promo, biasanya dengan pattern numerik pendek dan `ttl` sesuai durasi promo.

```
POST /api/inventory/idgen/code
```

```json
{ "resource": "voucher", "pattern": "9999-9999", "ttl": 86400 }
```

```json
{ "success": true, "data": { "value": "3874-9098", "expiresAt": "2026-04-09T12:34:56.789Z" } }
```

---

## Membuat Kode Singkatan dari Teks

Mode `abbr` membentuk kode singkatan dari teks, misalnya `SJA` dari "PT Sinar Jaya Abadi". Algoritmanya sama dengan blok [`abbreviations`](../../catalogs/sdf/abbreviations.md#cara-kode-dibentuk) di SDF. Mode ini tidak membaca tabel dan tidak menyimpan state di Redis, sehingga hasilnya hanya kode dasar dan belum dijamin unik.

```
POST /api/inventory/idgen/abbr
```

```json
{ "text": "PT Sinar Jaya Abadi", "maxLength": 3, "ignoreWords": ["PT", "CV"] }
```

```json
{ "success": true, "statusCode": 200, "data": { "value": "SJA" } }
```

| Parameter | Tipe | Wajib | Aturan |
|-----------|------|:-----:|--------|
| `text` | string | ✓ | Minimal berisi satu huruf atau angka. Bila tidak, request ditolak `IDGEN_INVALID_TEXT` |
| `maxLength` | integer | ✓ | Antara 1 dan 32. Bila tidak, request ditolak `IDGEN_INVALID_MAX_LENGTH` |
| `ignoreWords` | array of string | ✗ | Setiap kata hanya berisi huruf dan angka. Bila tidak, request ditolak `IDGEN_INVALID_IGNORE_WORDS` |

Endpoint ini membalas 200 karena tidak ada nilai yang dibuat atau disimpan. Seperti mode lain, endpoint hanya tersedia saat `IDGEN_ENABLED=true`. Di processor dan handler, mode yang sama dipanggil lewat `services.idgen.abbr({ text, maxLength, ignoreWords })`, misalnya untuk dijadikan `prefix` nomor urut.

Kode master yang disimpan ke tabel, seperti kode kategori, lebih tepat dideklarasikan lewat blok `abbreviations` di SDF. Jalur itu memeriksa bentrok ke tabel dan tidak bergantung pada Redis. `defaultValue.source: "idgen"` di UDF tidak menyediakan mode `abbr`, karena nilainya diminta saat form dibuka, sebelum nama diisi.

---

## Mencegah Nomor Ganda saat Retry (Idempotency)

Sertakan header `Idempotency-Key` agar retry dengan key yang sama mengembalikan hasil identik tanpa membuat nomor baru. Fitur ini berguna ketika response pertama hilang karena gangguan jaringan dan request dikirim ulang.

```
POST /api/inventory/idgen/number
Idempotency-Key: user-123:create-so:order-2026-04-08-001
```

```json
{ "resource": "sales_order", "format": "yyyymm", "prefix": "SO", "numDigits": 4 }
```

> **Catatan:** Idempotency bersifat opt-in. Tanpa header tersebut, setiap request menghasilkan nilai baru. Pola key yang disarankan menggabungkan identitas client, nama operasi, dan kunci bisnis.

---

## Penggunaan IDGen dalam Processor (Service Injection)

Di dalam processor dan handler [component engine](../component-engine/README.md), ID Generator tersedia sebagai `services.idgen` tanpa perlu memanggil HTTP. Contoh berikut mengisi nomor sales order di handler `onBeforeInsert`, sehingga nomor tersebut ikut tersimpan bersama data sales order.

```js
async function isiNomorSalesOrder(request_data, services) {
  const { db, idgen } = services;
  if (!idgen || !idgen.isEnabled()) {
    return { success: false, message: 'ID Generator service unavailable' };
  }

  const result = await idgen.number({
    resource: 'sales_order',
    format: 'yyyymm',
    prefix: 'SO',
    separator: '.',
    numDigits: 4,
    reuseDelete: true,
    db
  });

  return { success: true, data: { so_number: result.value } };
}

module.exports = { isiNomorSalesOrder };
```

Parameter `db` dibutuhkan bila resource-nya punya [sumber nomor](#melanjutkan-nomor-dari-database-saat-data-redis-hilang), karena handler ini berjalan di dalam transaksi.

Handler didaftarkan di `components` payload sales order, dan field `so_number` diberi `"filledByHook": true` agar client tidak perlu mengirimnya.

```json
{
  "fieldValidation": [
    { "name": "so_number", "type": "string", "constraints": { "required": true, "filledByHook": true, "maxLength": 20 } }
  ],
  "components": [
    {
      "properties": {
        "filename": "components/handlers/sales-order-handler.js",
        "methods": [
          { "name": "isiNomorSalesOrder", "events": "onBeforeInsert", "params": [{ "value": "{requestData}" }] }
        ]
      }
    }
  ]
}
```

> **Catatan:** Saat dokumen dihapus, lepas nomornya dengan `idgen.releaseNumber()` di handler `onAfterCommitDelete`. Event ini baru berjalan setelah delete tersimpan, dan kegagalan pelepasan tidak menggagalkan proses delete.

---

## Melanjutkan Nomor dari Database saat Data Redis Hilang

Nomor urut disimpan di Redis, sedangkan dokumen yang memakainya ada di database. Bila data Redis hilang atau di-restore dari backup lama, ID Generator bisa menerbitkan nomor yang sudah terpakai. Untuk mencegahnya, aplikasi mendaftarkan sumber nomor, yaitu query ke tabel yang menyimpan nomor tersebut.

Setelah sumber nomor terdaftar, `number` dan `reserveNumber` melanjutkan dari nomor tertinggi di database saat nomor urut di Redis tidak ada. Nomor yang ternyata sudah terpakai dilewati. Endpoint `/idgen/number` dan `/idgen/reserve` ikut terlindungi, sehingga form tidak perlu diubah.

### Mendaftarkan sumber nomor

Developer menulis pendaftaran di `src/plugins/<project>-plugin.js`. File ini dimuat server saat menyala. Contoh berikut memakai PostgreSQL dan nomor sales order seperti `SO.202604.0012`.

```js
const idgen = require('@restforgejs/platform/src/utils/id-generator');

idgen.registerSource('sales_order', {
  findHighest: async ({ db, prefix, datePrefix, numDigits }) => {
    const pattern = `^${prefix}[.]${datePrefix}[.][0-9]{${numDigits}}$`;
    const rows = await db.executeQuery(
      'SELECT MAX(so_number) AS highest FROM sales_order WHERE so_number ~ $1',
      [pattern]
    );
    return rows[0].highest ? Number(rows[0].highest.slice(-numDigits)) : 0;
  },

  isTaken: async ({ db, value }) => {
    const rows = await db.executeQuery('SELECT 1 FROM sales_order WHERE so_number = $1', [value]);
    return rows.length > 0;
  },

  listSequences: async () => [
    { format: 'yyyymm', prefix: 'SO', separator: '.', numDigits: 4 }
  ]
});

module.exports = {};
```

Panggil `registerSource` di level atas file seperti contoh, bukan di dalam `onBeforeEndpointsLoad`, agar pendaftarannya terbaca oleh perintah `idgen sync`.

| Fungsi | Wajib | Nilai yang dikembalikan |
|--------|:-----:|-------------------------|
| `findHighest` | ✓ | Nomor urut tertinggi di database, atau 0 bila belum ada data. Hitung hanya nomor yang sesuai format |
| `isTaken` | ✓ | `true` bila nomor sudah dipakai, atau `false` bila belum. Nilai selain boolean dianggap error |
| `listSequences` | ✗ | Daftar format dan prefix yang diperiksa saat server menyala dan oleh `idgen sync` |

`findHighest` dan `isTaken` menerima `db`, `resource`, `format`, `formatKey`, `prefix`, `separator`, `numDigits`, dan `datePrefix`. Khusus `isTaken`, tersedia juga `value` dan `counter`. Gunakan `counter` bila aplikasi menyusun sendiri nomor akhirnya.

Kolom nomor perlu punya index, karena `isTaken` dijalankan setiap kali nomor diambil.

### Mengambil nomor di dalam transaksi

Handler seperti `onBeforeInsert` berjalan di dalam transaksi. Kirim `db: services.db` ke `number` atau `reserveNumber` agar sumber nomor memakai koneksi transaksi yang sama. Tanpa parameter itu, sumber nomor meminta koneksi lain dari pool. Saat banyak transaksi berjalan bersamaan, pool bisa habis dan request gagal dengan `IDGEN_SOURCE_UNAVAILABLE`.

Setiap pemanggilan fungsi sumber nomor dibatasi 10 detik. Batas ini diubah lewat `IDGEN_SOURCE_TIMEOUT_MS` di file `.env`, dalam milidetik.

### Memeriksa nomor urut setelah restore

Server memeriksa nomor dari `listSequences` setiap kali menyala, lalu menaikkan nomor urut yang tertinggal. Pemeriksaan yang sama bisa dijalankan tanpa server, misalnya setelah database atau Redis di-restore.

```bash
npx restforge idgen sync --project=inventory --config=db-connection.env
```

Perintah ini hanya menampilkan perbandingan. Status `behind` berarti nomor urut di Redis tertinggal dari database.

```
Resource     Sequence          Redis    Database  Status
sales_order  SO_yyyymm_202604  missing  12        behind
```

Tambahkan `--apply` untuk menaikkan nomor yang tertinggal. Nomor urut tidak pernah diturunkan.

```bash
npx restforge idgen sync --project=inventory --config=db-connection.env --apply
```

Tambahkan `--json` bila hasilnya dibaca script. Exit code 0 berarti tidak ada nomor yang tertinggal, sedangkan exit code 1 berarti masih ada nomor yang tertinggal atau sumber nomor gagal dibaca.

> **Catatan:** Nomor tertinggi yang dokumennya sudah dihapus bisa terbit lagi setelah data Redis hilang, karena database tidak lagi mencatatnya.

---

## Berbagi Redis dengan Project Lain

Setiap project punya nomor urut, reuse pool, dan daftar kode sendiri, walaupun beberapa project memakai database Redis yang sama. Pemisahan ini mengikuti nama project, karena semua key ID Generator diawali `rf:{project}:idgen:`.

Server dan consumer Kafka yang mengambil nomor untuk resource yang sama harus dijalankan dengan nilai `--project` yang sama. Script yang memanggil ID Generator tanpa `restforge` perlu mengisi `RESTFORGE_PROJECT_NAME`. Bila kosong, nomor diambil dari project `default`.

> **Catatan:** Jangan menghapus key dengan pola `rf:{project}:*`, misalnya untuk membersihkan cache, karena nomor urut ikut terhapus.

### Upgrade dari versi 5.9.7 atau sebelumnya

Versi 5.9.7 dan sebelumnya memakai prefix `rf:idgen:` untuk semua project. Setelah upgrade, nomor urut berlanjut dari key lama. Reservasi dan OTP yang masih aktif tetap bisa dipakai, sedangkan nomor di reuse pool lama tidak dibawa.

1. Hentikan semua proses versi lama dari project tersebut, termasuk consumer Kafka. Bila versi lama dan baru berjalan bersamaan, nomor yang sama bisa terbit dua kali.
2. Sesuaikan kode yang membaca `rf:idgen:*` secara langsung ke prefix baru.
3. Upgrade package, lalu jalankan kembali server dan consumer.

Key lama tidak dihapus, karena project lain mungkin masih memakainya. Project baru di Redis yang sama melanjutkan nomor dari key lama bila resource dan prefix-nya sama, sehingga nomornya tidak mulai dari 1.

---

## Menangani Error Umum (Handling Common Errors)

Validasi parameter dilakukan lebih awal, sehingga nilai yang keliru langsung ditolak. Error berikut yang paling sering ditemui:

| Kode error | Status | Penyebab dan penanganan |
|------------|--------|-------------------------|
| `IDGEN_COUNTER_OVERFLOW` | 422 | Counter melebihi batas digit. Tetapkan `numDigits` dengan cadangan sejak awal |
| `IDGEN_UNIQUE_RETRY_EXHAUSTED` | 409 | Pattern terlalu pendek untuk volume nilai. Perpanjang pattern |
| `IDGEN_RESERVATION_NOT_FOUND` | 404 | Token reservation tidak ada, sudah dikonfirmasi, atau kedaluwarsa |
| `IDGEN_INVALID_TEXT` | 400 | Teks mode `abbr` tidak berisi huruf atau angka |
| `IDGEN_INVALID_MAX_LENGTH` | 400 | `maxLength` mode `abbr` di luar 1 sampai 32 |
| `IDGEN_INVALID_IGNORE_WORDS` | 400 | `ignoreWords` mode `abbr` bukan array kata berisi huruf dan angka |
| `IDGEN_SOURCE_UNAVAILABLE` | 503 | Sumber nomor gagal membaca database atau melewati batas waktu, sehingga nomor tidak diterbitkan. Periksa log server untuk pesan aslinya |
| `IDGEN_NUMBER_TAKEN` | 409 | Dua puluh percobaan berturut-turut mendapat nomor yang sudah terpakai. Pastikan `findHighest` mencakup semua nomor yang dilaporkan `isTaken` |
| `IDGEN_DISABLED` | 503 | Fitur belum aktif atau Redis tidak terhubung |

> **Catatan:** Counter overflow tidak dapat dipulihkan otomatis, sehingga pemilihan `numDigits` perlu mempertimbangkan estimasi volume per periode ditambah satu atau dua digit cadangan.

---

## Contoh End-to-End: Nomor Invoice dengan Reservasi (End-to-End Example)

Bagian ini menyatukan konfigurasi backend dan frontend untuk satu kasus nyata, yaitu form invoice yang menampilkan nomor preview saat dibuka dan memfinalkannya saat disimpan.

### Langkah 1 — Aktifkan IDGen di Backend

Tambahkan toggle dan koneksi Redis di file `.env`, lalu restart runtime.

```env
IDGEN_ENABLED=true
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Langkah 2 — Deklarasikan Field di Payload UDF

Tambahkan field `invoice_no` dengan `reserve: true` pada payload halaman, lalu generate ulang halaman tersebut.

```json
{
  "name": "invoice_no",
  "type": "text",
  "label": "Nomor Invoice",
  "readonly": true,
  "defaultValue": {
    "source": "idgen",
    "mode": "number",
    "resource": "invoice",
    "format": "yyyymm",
    "numDigits": 4,
    "separator": "/",
    "reserve": true,
    "ttl": 120
  }
}
```

> **Catatan:** Hanya satu field per halaman yang boleh memakai `reserve: true`. Nilai `ttl` (detik) tidak boleh melebihi batas TTL reservasi di backend.

### Langkah 3 — Alur yang Terjadi di Runtime

Form hasil generate menjalankan tiga panggilan ke endpoint backend mengikuti siklus hidup form.

| Aksi user | Panggilan frontend | Endpoint backend | Hasil |
|-----------|--------------------|------------------|-------|
| Membuka form | reserve | `POST /idgen/reserve` | Field terisi preview `202606/0001` beserta token |
| Submit form | confirm | `POST /idgen/reserve/confirm` | Nomor dikunci sebagai final |
| Menutup atau batal | cancel | `POST /idgen/reserve/cancel` | Nomor dilepas ke reuse pool |

Token reservation dikelola otomatis oleh form. Preview yang ditinggalkan tanpa submit akan dilepas, baik melalui cancel maupun setelah `ttl` habis.

> **Catatan:** Ketiga endpoint tersebut dilayani oleh service backend yang sama dengan HTTP API di bagian sebelumnya. Deklarasi UDF hanya memindahkan pemicunya dari kode manual ke form hasil generate.

---

## Referensi Cepat (Quick Reference)

| Properti | Nilai |
|----------|-------|
| Aktivasi backend | `IDGEN_ENABLED=true` di file `.env` |
| Aktivasi frontend | UDF `defaultValue.source: "idgen"` pada field |
| Dependency | Redis Server |
| Mode tersedia | `number`, `pin`, `serial`, `code`, `random`, `abbr` |
| Sumber keacakan | `crypto.randomInt()` (crypto-secure) |
| Idempotency | Opt-in lewat header `Idempotency-Key` |
| Reuse pool dan reservation | Hanya untuk mode `number` |
| Pemakaian di processor | `services.idgen` |
| Sumber nomor dari database | `idgen.registerSource()` di `src/plugins/<project>-plugin.js` |
| Pemeriksaan nomor urut | `npx restforge idgen sync` |
| Prefix key Redis | `rf:{project}:idgen:` |
| Base URL HTTP API | `/api/{project}/idgen/...` |
| Database | PostgreSQL, MySQL, Oracle, SQLite |

**Lihat juga**: [Referensi UDF id-generation](../../catalogs/udf/id-generation.md) · [`catalogs/`](../../catalogs/) · [`features/`](../)
