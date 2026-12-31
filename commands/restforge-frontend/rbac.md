# `npx restforge-designer rbac`

> Membuat editor RBAC (halaman Users dan Roles) untuk aplikasi frontend yang memakai layanan [`auth-service`](../restforge-backend/auth-service/README.md), lalu menambahkan grup Administration ke navigasi UDF.

## `--create`

### Sintaks

```bash
npx restforge-designer rbac --create --project=<NAME> [OPTIONS]
```

### Flag

| Flag | Tipe | Wajib | Default | Keterangan |
|------|------|:-----:|---------|-----------|
| `--create` | flag | ✓ | `false` | Trigger pembuatan editor RBAC |
| `--project <NAME>` | string | ✓ | - | Nama project frontend. Folder aplikasi adalah `<frontend-path>/<project>` dan file UDF adalah `<payload-path>/<project>.json` |
| `--frontend-path <PATH>` | string | ✗ | `frontend/apps` | Root folder frontend apps |
| `--payload-path <PATH>` | string | ✗ | `frontend/payload` | Folder UDF |
| `--config-path <PATH>` | string | ✗ | `config` | Folder `auth-manifest.json` dan `role-access.json` |
| `--overwrite` | flag | ✗ | `false` | Timpa halaman RBAC yang sudah ada. File lama diarsipkan ke `.restforge/archive/` |

### Prasyarat

- UDF `<payload-path>/<project>.json` sudah ada dan memakai plugin `template-01`. Plugin dibaca dari `appConfig.plugin`, termasuk bila nilainya berasal dari file yang dirujuk `extends`. Plugin lain ditolak dengan error dan tidak ada file yang ditulis.
- UDF dibuat dengan [`payload migrate`](../restforge-backend/payload/migrate.md) memakai `--plugin=template-01`, `--auth-app-code`, dan `--auth-api-url`.
- Layanan auth sudah disiapkan dengan perintah [`auth-service`](../restforge-backend/auth-service/README.md).
- Manifest permission `config/auth-manifest.json` sudah dibuat dengan [`auth-service manifest`](../restforge-backend/auth-service/manifest.md). Bila file ini belum ada, perintah tetap berjalan dan menampilkan peringatan.

UDF tanpa blok `auth` ditolak dengan error dan tidak ada file yang ditulis. Halaman RBAC membutuhkan `appCode` dan alamat layanan auth dari blok itu.

### Apa yang Dikerjakan

1. Memeriksa plugin, blok `auth`, bentuk `navigation`, dan isi `role-access.json` sebelum menulis file apa pun.
2. Menulis tiga halaman dan empat file JS ke `<frontend-path>/<project>/`.
3. Membuat `config/role-access.json` bila file itu belum ada.
4. Menambahkan grup Administration ke `navigation.items` di UDF.

File berikut ditulis ke folder aplikasi.

| File | Fungsi |
|------|--------|
| `rbac-users.html` | Daftar user, tampilan lihat user, serta tambah dan ubah user beserta role-nya |
| `rbac-roles.html` | Daftar role, tampilan lihat role, serta tambah, ubah, dan duplikat role beserta aksesnya |
| `rbac-role-permissions.html` | Meneruskan link lama ke form Edit role di `rbac-roles.html` |
| `js/rbac-users.js`, `js/rbac-roles.js` | Logika halaman Users dan Roles |
| `js/role-access.js` | Perhitungan level akses |
| `js/role-access-pages.js` | Daftar halaman aplikasi untuk halaman Roles |

File yang sudah ada dilewati. Dengan `--overwrite`, file lama diarsipkan lalu ditimpa. Pengecualiannya `js/role-access-pages.js`, yang dibuat ulang setiap kali perintah dijalankan dan tidak untuk diedit.

### Halaman Users

Halaman `rbac-users.html` menampilkan daftar user beserta role yang dipegang setiap user. Kolom Roles berisi nama role, bukan kode role, dengan satu badge per role yang diurutkan menurut nama. User tanpa role menampilkan `-`.

Isi satu user bisa dilihat tanpa membuka form Edit. Klik nama user di kolom User, atau pilih `View` di menu Actions. Keduanya membuka modal View User yang menampilkan setiap field sebagai pasangan label dan nilai teks, mulai dari Username sampai Last Login. Field yang kosong bertuliskan `Not provided`, sedangkan password tidak pernah ditampilkan. Modal ditutup lewat tombol `Close`, ikon silang, atau tombol Escape.

Checkbox Roles pada modal Add User dan Edit User juga hanya memuat nama role, misalnya `Staff Gudang`.

Kolom Roles membaca nama role dari endpoint `user` layanan auth. Layanan auth yang dipasang sebelum fitur ini menampilkan `-` di kolom tersebut sampai definisi endpoint `user` diperbarui. Jalankan [`init --force`](../restforge-backend/auth-service/init.md#menjalankan-ulang-dengan---force) dengan flag yang sama seperti pemasangan awal, lalu buat ulang endpoint tersebut.

```bat
npx restforge endpoint create --project=auth-service --name=user --payload=auth_user.json --config=auth.env --database=postgres --force
```

Halaman Users yang dibuat sebelum fitur ini belum punya modal View User. Jalankan `rbac --create --overwrite` agar halaman memakai versi baru.

### Role Sistem dan Role Tenant

Setiap owner memegang satu tenant, yaitu kelompok user dan role yang terpisah dari kelompok lain di aplikasi yang sama. Pendaftar dari [registrasi publik](../restforge-backend/auth-service/README.md#registrasi-publik) otomatis menjadi owner tenant barunya, dan editor RBAC menyesuaikan tampilan dengan tenant itu.

- Role bawaan sistem seperti `OWNER` tampil berbadge Built-in di halaman Roles. Bagi owner, role ini read-only: tidak bisa diubah, tidak bisa dihapus, dan permission-nya tidak bisa diubah. Menu di barisnya hanya berisi View dan Duplicate.
- Role yang dibuat owner, misalnya `STAFF`, bertipe Custom dan hanya terlihat di tenant pembuatnya.
- Halaman Users hanya menampilkan user dari tenant owner yang login.
- Pilihan role di modal Add User dan Edit User memuat `OWNER` dan role milik tenant itu.

`SUPER_ADMIN` tetap bisa mengubah role sistem.

Halaman RBAC yang dibuat sebelum fitur ini perlu dibuat ulang dengan `rbac --create --overwrite`, lalu `generate`, agar memakai versi baru.

<a id="matriks-assign-permissions"></a>

### Halaman Roles

Halaman `rbac-roles.html` mengatur akses per halaman menu, sehingga admin tidak perlu memahami kode permission. Setiap grup menu di navigasi UDF menjadi satu modul, dan setiap halaman di dalamnya menjadi satu baris dengan pilihan level akses. Aplikasi yang hanya punya satu grup menu menampilkan halamannya langsung tanpa lapisan modul.

| Level | Permission yang diberikan |
|-------|---------------------------|
| No access | Tidak ada |
| View only | `READ` |
| Draft only | `READ`, `CREATE`, `UPDATE`, dan `DELETE` |
| Full access | Semua permission halaman itu |
| Custom | Kombinasi yang tidak cocok dengan level lain |

Draft only hanya tersedia di halaman dokumen, yaitu halaman yang punya permission `READ`, `CREATE`, dan aksi penyelesaian seperti `CONFIRM`, `APPROVE`, `POST`, atau `CHANGE_STATUS`. Custom tidak bisa dipilih langsung. Level ini muncul setelah satu per satu akses diubah lewat `Show details`.

Permission yang tidak terhubung ke halaman mana pun tampil di kelompok Other dengan kode aslinya. Setelah `rbac --create` dijalankan, kode tersebut juga dicetak di baris `In Other`.

Role dan seluruh permission-nya disimpan dalam satu transaksi. Bila penyimpanan gagal, tidak ada data yang berubah.

Daftar halaman dibuat dari navigasi UDF dan `config/auth-manifest.json` saat `rbac --create` berjalan. Setelah menu atau manifest berubah, jalankan `rbac --create` lagi agar halaman Roles memuat perubahan itu.

### File `role-access.json`

Nama dan penjelasan yang dibaca admin di halaman Roles ditulis di `config/role-access.json`. File ini dibuat sekali dengan daftar halaman yang ada, lalu tidak pernah ditimpa, termasuk dengan `--overwrite`.

```json
{
  "modules": {
    "Master Data": { "name": "Master Data", "desc": "Data used by every transaction." }
  },
  "pages": {
    "category": { "desc": "Groups of items." },
    "item": { "name": "Items", "desc": "Items that can be sold.", "needs": ["category"] }
  },
  "permissions": {
    "ITEM_EXPORT": { "name": "Export items", "desc": "Download the item list." }
  },
  "internal": ["SYNC_JOB_RUN"]
}
```

Semua key boleh dikosongkan atau dihapus.

| Key | Isi |
|-----|-----|
| `modules` | `name` dan `desc` per modul. Key-nya label grup menu di UDF, sedangkan halaman tanpa grup berada di modul `General` |
| `pages` | `name`, `desc`, `resources`, dan `needs` per halaman. Key-nya `pageId`, atau nama file tanpa `.html` untuk item `link` |
| `pages.<id>.resources` | Resource tambahan yang diatur lewat halaman itu, misalnya resource milik processor yang tidak punya menu sendiri |
| `pages.<id>.needs` | Halaman lain yang dibutuhkan halaman itu |
| `permissions` | `name` dan `desc` per kode permission |
| `internal` | Kode permission atau resource yang tidak ditampilkan. Role yang sudah memegang permission itu tidak kehilangannya saat disimpan |

Pada contoh di atas, memberi akses ke halaman `item` ikut memberi View only untuk `category`. Mencabut akses `category` ikut mencabut akses `item`. Halaman Roles menampilkan pemberitahuan setiap kali akses halaman lain ikut berubah.

Halaman tanpa `desc` memakai description resource dari manifest, kecuali kalimat bawaan `Manage ... records.` yang tidak ditampilkan. Description dan nama yang ditulis di `role-access.json` didahulukan.

Setelah file ini diubah, jalankan `rbac --create` tanpa `--overwrite` untuk memperbarui halaman Roles.

### Memperbarui Halaman Roles Versi Lama

Halaman Roles versi lama menampilkan matriks permission di halaman Assign Permissions yang terpisah. Versi baru membutuhkan endpoint `role` layanan auth yang menyimpan role dan permission sekaligus, sehingga layanan auth diperbarui lebih dulu.

1. Jalankan `npx restforge auth-service upgrade` untuk melihat rencana perubahan, lalu tambahkan `--apply` untuk menerapkannya. File yang pernah diedit tidak ditimpa. Gabungkan isinya dengan file `.new` di sebelahnya, hapus file `.new` itu, lalu jalankan `--apply` lagi.
2. Mulai ulang layanan auth setelah `upgrade --apply` menampilkan `auth-service is up to date.`
3. Jalankan `rbac --create --overwrite`, lalu `generate`.

File `js/rbac-role-permissions.js` dan `js/permission-grouping.js` dari versi lama tidak dipakai lagi dan boleh dihapus.

### Grup Administration

Grup yang ditambahkan ke UDF memuat dua item `link` dengan key `roles`.

```json
{
  "type": "group",
  "label": "Administration",
  "icon": "shield-tick",
  "children": [
    { "type": "link", "label": "Users", "href": "rbac-users.html", "roles": ["OWNER", "SUPER_ADMIN"] },
    { "type": "link", "label": "Roles", "href": "rbac-roles.html", "roles": ["OWNER", "SUPER_ADMIN"] }
  ]
}
```

Menu Users dan Roles hanya tampil untuk user yang memegang salah satu role di `roles`. Kedua role itu adalah role bawaan sistem. Role yang dibuat sendiri di halaman Roles tidak membuka menu ini, termasuk role yang diberi kode `ADMIN`. Hal yang sama berlaku di backend, sehingga hanya OWNER dan SUPER_ADMIN yang bisa mengelola user, role, dan permission. Grup yang seluruh isinya tersembunyi ikut tersembunyi. Detail key `roles` ada di [`catalogs/udf/navigation.md`](../../catalogs/udf/navigation.md#properti-roles-pada-item-link).

Bila navigasi sudah memuat item dengan `href` `rbac-users.html` di tingkat mana pun, grup tidak ditambahkan lagi. Item Users dan Roles yang masih memakai `roles` bawaan versi lama, yaitu `["OWNER", "ADMIN", "SUPER_ADMIN"]`, diganti menjadi `["OWNER", "SUPER_ADMIN"]`. Nilai `roles` lain dianggap pilihan pengguna dan tidak diubah. Bagian lain UDF, termasuk indentasi dan akhir baris, tetap seperti semula.

### Posisi di Urutan

`rbac --create` dijalankan sesudah `payload migrate` dan sebelum `generate`. Halaman RBAC ikut tampil di sidebar karena grup Administration sudah ada di UDF saat `generate` berjalan.

`generate --overwrite` tidak menghapus halaman RBAC. Ketujuh file di folder aplikasi tetap ada dengan isi yang sama, sedangkan `sidebar.html` dibuat ulang dengan grup Administration.

### Contoh

```bat
cd /d D:\projects\myapp
npx restforge-designer rbac --create --project=myapp
npx restforge-designer rbac --create --project=myapp --frontend-path=frontend/apps
npx restforge-designer rbac --create --project=myapp --overwrite
```

### Output

```
╭── RestForge Designer RBAC ───────────────────╮
│ RBAC editor created                          │
│ Project    : myapp                           │
│ Target dir : frontend/apps/myapp             │
│ UDF        : frontend/payload/myapp.json     │
│ Written    : rbac-users.html                 │
│              rbac-roles.html                 │
│              rbac-role-permissions.html      │
│              js/rbac-users.js                │
│              js/rbac-roles.js                │
│              js/role-access.js               │
│              js/role-access-pages.js         │
│ Skipped    : (none)                          │
│ Archived   : (none)                          │
│ Navigation : Administration group added      │
│ Role pages : config/role-access.json created │
│ In Other   : (none)                          │
╰──────────────────────────────────────────────╯

Next: npx restforge-designer generate --payload=frontend/payload/myapp.json --project=myapp --frontend-path=frontend/apps --overwrite
```

Setiap file ditulis satu per baris. Perintah lanjutan dicetak di bawah kotak sebagai satu baris utuh, sehingga dapat langsung di-copy.

Saat perintah yang sama dijalankan lagi, `js/role-access-pages.js` tetap tercantum di `Written` dan enam file lainnya pindah ke `Skipped`. Baris `Navigation` berisi `unchanged ('rbac-users.html' is already in the menu)`, sedangkan `Role pages` berisi `config/role-access.json kept`. Dengan `--overwrite`, baris pertama `Archived` berisi folder arsip, lalu diikuti nama file yang diarsipkan.

### Error Umum

| Pesan | Penyebab |
|-------|----------|
| `--create is required.` | Flag `--create` tidak diberikan |
| `UDF not found` | File `<payload-path>/<project>.json` tidak ada. Jalankan `payload migrate` lebih dulu |
| `the RBAC editor requires the 'template-01' plugin` | UDF memakai plugin lain. Jalankan `payload migrate` dengan `--plugin=template-01` |
| `the UDF has no 'auth' block` | UDF tidak memuat blok `auth`. Jalankan `payload migrate` dengan `--auth-app-code` dan `--auth-api-url` |
| `cannot update navigation` | Bentuk `navigation` di UDF tidak valid |
| `cannot use 'config/role-access.json'` | File memuat key yang tidak dikenal atau nilai dengan tipe yang salah. Pesan menyebut key tersebut |
| `is not valid JSON` | `role-access.json` atau `auth-manifest.json` bukan JSON yang valid |

Peringatan berikut tidak menghentikan perintah.

| Pesan | Penyebab |
|-------|----------|
| `auth-manifest.json not found` | Manifest belum dibuat. Jalankan `auth-service manifest`, lalu jalankan `rbac --create` lagi |
| `page '...' is not a menu page with permissions` | Key di `pages` tidak cocok dengan halaman mana pun di menu |
| `page '...' needs unknown page '...'` | Halaman di `needs` tidak ada di menu |
| `... is not in auth-manifest.json` | Kode di `permissions` atau `internal` tidak ada di manifest |

---

## Catatan

Halaman RBAC memanggil layanan auth langsung dari browser memakai token login. Hak akses tetap ditegakkan layanan auth, sedangkan penyembunyian menu hanya mengatur tampilan.

---

**Lihat juga**: [`restforge-frontend/`](./) · [`auth-service`](../restforge-backend/auth-service/README.md) · [`generate.md`](./generate.md) · [`commands/`](../) · [`README`](../../README.md)
