# Varsayılan gönderici etiketlerini getir

`GET /v1/branches/{id}/sender-defaults`

- İşlem kimliği: `getBranchesByIdSenderDefaults`
- Alan: Şubeler
- Kademe: Gelişmiş
- Gereken izin: `alias:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/branches/sender-defaults/

Şubenin e-Fatura ve e-İrsaliye için varsayılan gönderici posta kutusu (GB) etiketlerini döner.

Belge gönderiminde (`POST /v1/documents`, /api/documents/send/) etiket üst düzey `senderAlias` alanıyla verilir (JSON gövdede `sender.alias` de geçer; alanlar: /docs/json-documents/). Verilen etiket bu listede değilse gönderim 400 `SENDER_ALIAS_INVALID` döner ve yanıtın `validSenderAliases` alanı şubenin geçerli etiketlerini listeler. Etiket verilmezse şubenin varsayılan etiketi kullanılır. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Eksen başına varsayılan etiket (tanımlı değilse null). |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `defaults` | `object` | evet | — |
| `defaults.EFATURA` | `string \| null` | evet | e-Fatura varsayılan gönderici etiketi (GB); yoksa null. |
| `defaults.EIRSALIYE` | `string \| null` | evet | e-İrsaliye varsayılan gönderici etiketi (GB); yoksa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/sender-defaults" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "defaults": {
    "EFATURA": "örnek",
    "EIRSALIYE": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/branches/sender-defaults/
