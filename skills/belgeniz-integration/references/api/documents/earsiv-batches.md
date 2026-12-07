# e-Arşiv rapor paketlerini listele

`GET /v1/earsiv/report-batches`

- İşlem kimliği: `getEarsivReportBatches`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `gib_report:manage`
- Ortam: Test ve canlı
- Sayfa: /api/documents/earsiv-batches/

Firmanın e-Arşiv rapor paketlerini belge ve iptal sayılarıyla, GİB iletim durumuyla birlikte listeler.

e-Arşiv raporu firma geneli bir işlemdir: bu uç yalnız bütün şubelere erişimi olan anahtarla çağrılabilir; tek ya da birkaç şubeyle sınırlı anahtar 403 alır. İlerleme `batchState` alanından izlenir: null ya da 0 oluşturuldu, 10 kuyrukta, 15 işleniyor, 30 raporlandı, 150 ve üstü GİB reddi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rapor paketleri. |

## Hatalar

- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtar bütün şubelere erişemiyor; e-Arşiv raporu firma geneli işlemdir.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `batches` | `object[]` | evet | En yeni 100 paket, yeniden eskiye; sayfalama yoktur. |
| `batches.id` | `string` | evet | — |
| `batches.type` | `string` | evet | Rapor türü. Değerler: `EARSIV`, `EMM`, `ESMM` |
| `batches.reportNo` | `string` | evet | Rapor numarası. |
| `batches.sectionNo` | `integer \| null` | evet | Rapor bölüm numarası; yoksa null. |
| `batches.periodDate` | `string` | evet | Raporun dönem günü (YYYY-AA-GG). |
| `batches.batchState` | `integer \| null` | evet | GİB iletim durumu (açıklamaya bakın); henüz yoksa null. |
| `batches.signedAt` | `string \| null` | evet | Raporun imzalandığı zaman (ISO 8601); imzalanmadıysa null. |
| `batches.createdAt` | `string` | evet | Paketin oluşma zamanı (ISO 8601). |
| `batches.documentCount` | `integer` | evet | Pakete bağlı belge sayısı (gönderim ve iptal bağları dahil). |
| `batches.cancelCount` | `integer` | evet | Pakette bildirilen iptal sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/earsiv/report-batches" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "batches": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "type": "EARSIV",
      "reportNo": "örnek",
      "sectionNo": 1,
      "periodDate": "örnek",
      "batchState": 1,
      "signedAt": "2026-12-01T09:00:00Z",
      "createdAt": "2026-12-01T09:00:00Z",
      "documentCount": 1,
      "cancelCount": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/earsiv-batches/
