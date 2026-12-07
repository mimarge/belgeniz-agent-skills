# Rapor kayıtlarını listele

`GET /v1/report-runs`

- İşlem kimliği: `getReportRuns`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/runs-list/

Görülebilen rapor kayıtlarını en yeniden eskiye, imleçli sayfalarla döner.

Sayfa boyu `limit` (en çok 100); sonraki sayfa için `nextCursor` değeri `cursor` parametresine yazılır. `from` ve `to` üretimin başladığı İstanbul gününe göre süzer (iki uç dahil). Liste öğesinde tanım ve sonuç yer almaz. Kayıt yalnız onu üreten anahtara ve `analytics:manage` sahibine görünür; kaydın veri ailelerinin görme izinleri de gerekir. Görülemeyen kayıt 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `cursor` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `querySetId` | query | `string` | hayır | — |
| `presetKey` | query | `string` | hayır | — |
| `status` | query | `string` | hayır | — |
| `originKind` | query | `string` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rapor kayıtları. |

## Hatalar

- REPORT_CURSOR_INVALID (400) — Sayfa imleci geçersiz. Ne yapmalı: İmleci göndermeden ilk sayfayı yeniden isteyin ve sonraki sayfalar için yanıttaki imleci kullanın. Bu uçta: `cursor` bu listenin bir önceki yanıtından alınmamış ya da bozuk; listeyi baştan alın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir (sorgu parametreleri).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | Görülebilen kayıtlar; en yeni önce. |
| `items.id` | `string` | evet | Rapor kaydının kimliği (UUID). |
| `items.title` | `string` | evet | — |
| `items.status` | `string` | evet | `RUNNING`: üretiliyor; `SUCCEEDED`: hazır; `FAILED`: üretilemedi (`errorCode`). Değerler: `RUNNING`, `SUCCEEDED`, `FAILED` |
| `items.errorCode` | `string \| null` | evet | Başarısız kaydın hata kodu; değilse null. |
| `items.originKind` | `string` | evet | Değerler: `USER`, `AUTOMATION`, `AGENT` |
| `items.isAdhoc` | `boolean` | evet | Kayıt geçici bir tariften (set ya da ön tanımlı rapor olmadan) üretildiyse true. |
| `items.querySetId` | `string \| null` | evet | — |
| `items.querySetVersion` | `integer \| null` | evet | — |
| `items.presetKey` | `string \| null` | evet | — |
| `items.branchId` | `string \| null` | evet | — |
| `items.requestedBy` | `string \| null` | evet | — |
| `items.startedAt` | `string` | evet | — |
| `items.finishedAt` | `string \| null` | evet | — |
| `items.expiresAt` | `string` | evet | Kaydın saklama süresinin dolacağı an; sonra kayıt silinir. |
| `items.hasXlsx` | `boolean` | evet | Excel çıktısı daha önce üretilip saklandıysa true. |
| `items.hasPdf` | `boolean` | evet | PDF çıktısı daha önce üretilip saklandıysa true. |
| `nextCursor` | `string \| null` | evet | Sonraki sayfanın imleci; son sayfada null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/report-runs" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "title": "örnek",
      "status": "RUNNING",
      "errorCode": "örnek",
      "originKind": "USER",
      "isAdhoc": true,
      "querySetId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "querySetVersion": 1,
      "presetKey": "örnek",
      "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "requestedBy": "örnek",
      "startedAt": "2026-12-01T09:00:00Z"
    }
  ],
  "nextCursor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/reports/runs-list/
