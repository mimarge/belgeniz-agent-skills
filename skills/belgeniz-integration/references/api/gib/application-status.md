# GİB e-Fatura başvurusunu sorgula

`POST /v1/gib/basvuru/sorgula`

- İşlem kimliği: `postGibBasvuruSorgula`
- Alan: GİB hesabı
- Kademe: Gelişmiş
- Gereken izin: `alias:manage`
- Ortam: Test ve canlı
- Sayfa: /api/gib/application-status/

Firmanın GİB'de e-Fatura mükellefiyet başvurusu olup olmadığını sorar.

Her zaman 200 döner. GİB başvuru servisine ulaşılamazsa sonuç `exists: true`, `reason: service_error` olur (açık kabul): sorgu hatası etiket akışını durdurmaz. `env` sorgunun test ya da üretim ortamına gittiğini gösterir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `branchId` | `string` | hayır | Bağlam şubesi; verilmezse etkin şube. Sorgu her zaman firmanın VKN/TCKN'siyle yapılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Başvuru durumu. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Anahtarın birden çok şubesi var ve şube belirtilmedi.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `branchId` şube kimliği değil ya da şube yok.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `exists` | `boolean` | evet | Başvuru var mı. GİB'e ulaşılamazsa da `true` döner (`reason: service_error`). |
| `reason` | `string` | evet | Değerler: `no_application`, `application_exists`, `service_error` |
| `message` | `string` | hayır | GİB'in iletisi; varsa. |
| `status` | `integer` | hayır | GİB başvuru durum kodu; yalnız `application_exists`te. |
| `env` | `string` | evet | Sorgunun gittiği GİB ortamı. Değerler: `test`, `production` |
| `vknTckn` | `string` | evet | Sorgulanan firma kimliği. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/gib/basvuru/sorgula" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

```json
{
  "exists": true,
  "reason": "no_application",
  "message": "örnek",
  "status": 1,
  "env": "test",
  "vknTckn": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/gib/application-status/
