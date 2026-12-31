# Field Endpoint Usang (`deprecated`)

> Penanda bahwa endpoint, dashboard, atau processor sudah usang dan dijadwalkan untuk dipensiunkan.

## Ikhtisar

Key `deprecated` dipakai saat versi baru endpoint sudah tersedia, tetapi versi lama masih dipanggil aplikasi yang belum di-update, misalnya aplikasi mobile versi lama. Endpoint yang ditandai usang tetap melayani request seperti biasa. Setiap response membawa header yang memberi tahu aplikasi bahwa endpoint ini usang, dan server mencatat warning di log setiap kali endpoint itu dipanggil.

Key ini berlaku untuk payload endpoint CRUD, payload [dashboard](../../features/dashboard/payload.md), dan payload [processor](./processor.md). Versi endpoint biasanya dipisah lewat subfolder payload, seperti dijelaskan di [Subfolder Payload](../../commands/restforge-backend/endpoint/create.md#subfolder-payload).

## Struktur

Contoh berikut menandai endpoint `mobile/v1/asset-type` di `payload/mobile/v1/asset-type.json`.

```json
{
    "tableName": "asset_type",
    "deprecated": {
        "since": "2027-01-01",
        "sunset": "2027-06-30",
        "replacement": "mobile/v2/asset-type"
    }
}
```

| Key | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `since` | string | ya | Tanggal endpoint mulai dianggap usang, format `YYYY-MM-DD` |
| `sunset` | string | tidak | Tanggal rencana endpoint dihapus, format `YYYY-MM-DD`. Tidak boleh lebih awal dari `since` |
| `replacement` | string | tidak | Path endpoint pengganti relatif terhadap `/api/<project>`, misalnya `v2/asset-type` atau `mobile/v2/asset-type` |

Key lain di dalam blok `deprecated` ditolak saat generate.

## Header Response

Setelah payload di-generate ulang, setiap response endpoint membawa header berikut.

```
Deprecation: @1798761600
Sunset: Wed, 30 Jun 2027 00:00:00 GMT
Link: </api/keelpax/mobile/v2/asset-type/read>; rel="successor-version"
```

| Header | Isi |
|---|---|
| `Deprecation` | Tanggal `since` dalam detik Unix dengan awalan `@`, mengikuti RFC 9745 |
| `Sunset` | Tanggal `sunset` dalam format tanggal HTTP, mengikuti RFC 8594. Tidak dikirim bila `sunset` kosong |
| `Link` | URL endpoint pengganti untuk action yang sama, dengan `rel="successor-version"`. Tidak dikirim bila `replacement` kosong |

Ketiga header ini masuk daftar header CORS yang boleh dibaca browser, sehingga aplikasi web bisa membacanya.

## Setelah Tanggal Sunset

Endpoint tetap melayani request setelah tanggal `sunset` lewat. Perubahan tanggal di server tidak pernah mematikan aplikasi yang masih memakai endpoint lama. Warning di log menyebut bahwa tanggal sunset sudah lewat, sehingga terlihat kapan endpoint itu benar-benar tidak dipanggil lagi dan aman dihapus. Endpoint baru berhenti melayani setelah payload dan file hasil generate-nya dihapus.

Payload tanpa key `deprecated` tidak mendapat header atau log tambahan.

---

**Lihat juga**: [`README`](./README.md) · [`endpoint create`](../../commands/restforge-backend/endpoint/create.md) · [`auth-guard.md`](./auth-guard.md)
