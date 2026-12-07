# Müşavir bürosu ara

`POST /v1/advisors/lookup`

- İşlem kimliği: `postAdvisorsLookup`
- Alan: Müşavirler
- Kademe: Gelişmiş
- Gereken izin: `advisor:manage`
- Ortam: Test ve canlı
- Sayfa: /api/advisors/lookup/

Bir müşavir bürosunu VKN/TCKN değeriyle ya da büronun davet koduyla bulur.

VKN/TCKN ile yalnız aramaya açık etkin bürolar bulunur; davet koduyla etkin her büro bulunur. Bulunan büroyla bağlantı talebi portaldan açılır. Müşavir bağlantıları firma düzeyindedir; şube kapsamı yoktur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `vknTckn` | `string` | hayır | — |
| `inviteCode` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bulunan büro. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: Gövdede ya `vknTckn` (10–11 hane) ya da `inviteCode` (4–20 karakter) bulunmalı; ikisi birlikte ya da başka alan kabul edilmez.
- OFFICE_NOT_FOUND (404) — Müşavir bürosu bulunamadı. Ne yapmalı: Değeri ya da davet kodunu büronuzdan doğrulayıp isteği yineleyin. Bu uçta: Büro yok, aramaya kapalı, etkin değil ya da firmanın kendi bürosu; bu durumlar birbirinden ayırt edilmez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Firma başına dakikada 30 arama; sınır gövde denetiminden önce uygulanır. Bu uçta yanıt `Retry-After` başlığı taşımaz; bir dakika bekleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `office` | `object` | evet | — |
| `office.id` | `string` | evet | Büronun kimliği. |
| `office.title` | `string` | evet | — |
| `office.licenseKind` | `string` | evet | Büronun ruhsat türü. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/advisors/lookup" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "vknTckn": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "office": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "title": "örnek",
    "licenseKind": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/advisors/lookup/
