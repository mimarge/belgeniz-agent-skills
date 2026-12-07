# Sözleşmeleri listele

`GET /v1/contracts`

- İşlem kimliği: `getContracts`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `contract:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/contracts/

Firmanın karşılıklı imzalı sözleşmelerini şablon kimliği, taraflar, imza zamanları ve PDF özetiyle listeler.

Liste ve ayrıntı aynı yanıttadır. `sha256` indirilen PDF'in özetidir; indirdiğiniz dosyayı bu değerle doğrulayabilirsiniz. PDF'i almak için `GET /v1/contracts/{id}/pdf` ucunu kullanın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Sözleşme listesi. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `contracts` | `object[]` | evet | Firmanın karşılıklı imzalı sözleşmeleri, yeniden eskiye. |
| `contracts.id` | `string` | evet | — |
| `contracts.title` | `string` | evet | Sözleşme başlığı. |
| `contracts.templateKey` | `string` | evet | Sözleşme şablonunun anahtarı. |
| `contracts.templateVersion` | `integer` | evet | Şablon sürümü. |
| `contracts.templateHash` | `string` | evet | İmzalanan şablon metninin özeti. |
| `contracts.status` | `string` | evet | Sözleşme durumu (ör. `ACTIVE`). |
| `contracts.customerTitle` | `string` | evet | Müşteri unvanı. |
| `contracts.customerVkn` | `string` | evet | Müşterinin VKN ya da TCKN'si. |
| `contracts.oeTitle` | `string` | evet | Özel entegratörün unvanı. |
| `contracts.oeVkn` | `string` | evet | Özel entegratörün VKN'si. |
| `contracts.customerSignedAt` | `string` | evet | Müşteri imza zamanı (ISO 8601). |
| `contracts.oeSignedAt` | `string` | evet | Özel entegratör imza zamanı (ISO 8601). |
| `contracts.tsaType` | `string \| null` | evet | Zaman damgası türü; damga yoksa null. |
| `contracts.tsaAt` | `string \| null` | evet | Zaman damgası zamanı (ISO 8601); damga yoksa null. |
| `contracts.verifiedAt` | `string` | evet | İmzaların doğrulandığı zaman (ISO 8601). |
| `contracts.createdAt` | `string` | evet | Kayıt zamanı (ISO 8601). |
| `contracts.sha256` | `string` | evet | Son imzalı PDF'in SHA-256 özeti, küçük harf onaltılık. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/contracts" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "contracts": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "title": "örnek",
      "templateKey": "örnek",
      "templateVersion": 1,
      "templateHash": "örnek",
      "status": "örnek",
      "customerTitle": "örnek",
      "customerVkn": "örnek",
      "oeTitle": "örnek",
      "oeVkn": "örnek",
      "customerSignedAt": "2026-12-01T09:00:00Z",
      "oeSignedAt": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/account/contracts/
