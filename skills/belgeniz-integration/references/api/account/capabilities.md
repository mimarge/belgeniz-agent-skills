# Yetenekleri getir

`GET /v1/capabilities`

- İşlem kimliği: `getCapabilities`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/account/capabilities/

Anahtarın erişebildiği şubeleri, şube başına açık belge türlerini, özellikleri ve izinleri döner.

Etkin şube `X-Branch` başlığı, anahtarın varsayılan şubesi ya da tek şubesidir. Kontör kilidinde bu uç da 423 `CREDIT_LOCKED` döner; kilit nedenleri için erişim durumu ucunu kullanın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Yetenek özeti. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `tenant` | `object` | evet | — |
| `tenant.entitlements` | `any` | evet | — |
| `tenant.suspended` | `boolean` | evet | — |
| `branch` | `object \| null` | evet | Etkin şube (X-Branch, varsayılan ya da tek şube): belge türleri, özellikler, geçmiş; yoksa null. |
| `union` | `object` | evet | Erişilen şubelerin birleşik belge türleri ve özellikleri. |
| `branches` | `object[]` | evet | Erişilen şubeler ve ana şube. |
| `user` | `object \| null` | evet | İzin özeti (ana anahtar mı, etkin izinler). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/capabilities" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "tenant": {
    "entitlements": "örnek",
    "suspended": true
  },
  "branch": {},
  "union": {},
  "branches": [
    {}
  ],
  "user": {}
}
```

Sayfa: https://docs.belgeniz.com/api/account/capabilities/
