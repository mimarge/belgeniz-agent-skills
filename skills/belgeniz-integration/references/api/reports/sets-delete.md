# Rapor setini sil

`DELETE /v1/report-sets/{id}`

- İşlem kimliği: `deleteReportSetsById`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/sets-delete/

Bir rapor setini arşive alır; set listeden kalkar.

Silme kalıcı değildir: set arşive alınır, kimliğiyle okunmaya devam eder ama düzenlenemez. Zaten arşivlenmiş seti yeniden silmek de 204 döner. Ön tanımlı raporlar silinemez (409). `PRIVATE` set yalnız sahibine görünür; başka kullanıcının özel seti hiçbir uçta görünmez (404). `COMPANY` set firmadaki herkese görünür; firma seti oluşturmak, bir seti firma setine çevirmek ya da başkasının firma setini düzenlemek ve silmek anahtarda ayrıca `analytics:manage` ister (403, gövdedeki `permission` eksik izni verir).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Rapor setinin kimliği (UUID). Ön tanımlı rapor anahtarı (`preset:` önekli) verilirse istek 409 ile reddedilir. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 204 | Set arşive alındı. |

## Hatalar

- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Başkasının firma setini silmek `analytics:manage` ister; gövdedeki `permission` eksik izni verir.
- REPORT_PRESET_NOT_FOUND (404) — Ön tanımlı rapor bulunamadı. Ne yapmalı: Geçerli anahtarı rapor setleri listesindeki `presets` dizisinden alıp isteği yineleyin. Bu uçta: `preset:` önekli anahtar tanımlı ön tanımlı raporlardan hiçbirine karşılık gelmiyor.
- REPORT_SET_NOT_FOUND (404) — Rapor seti bulunamadı. Ne yapmalı: Kimliği rapor setleri listesinden alıp isteği yineleyin. Bu uçta: Set yok, kimlik UUID değil ya da set başka bir kullanıcının özel setidir (görülemez).
- REPORT_PRESET_READ_ONLY (409) — Ön tanımlı rapor değiştirilemez. Ne yapmalı: Tanımı yeni bir rapor seti olarak kaydedin (kaynağı `sourcePresetKey` alanında belirtin) ve kopyayı düzenleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/report-sets/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/reports/sets-delete/
