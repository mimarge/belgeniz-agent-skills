# Şubenin GİB etiketlerini listele

`GET /v1/account/aliases`

- İşlem kimliği: `getAccountAliases`
- Alan: GİB hesabı
- Kademe: Gelişmiş
- Gereken izin: `alias:view`
- Ortam: Test ve canlı
- Sayfa: /api/gib/aliases/

Bir şubenin GİB posta kutusu ve gönderici birim etiketlerini hizmet kodu ve GİB durumuyla listeler.

Hizmeti (e-Fatura, e-İrsaliye) `roleCode` değil `userOptionCode` belirler.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `branchId` | query | `string` | evet | Etiketleri listelenecek şube (zorunlu). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şubenin etiketleri. |

## Hatalar

- MISSING_BRANCH_ID (400) — Şube kimliği eksik. Ne yapmalı: Şube kimliğini `branchId` sorgu parametresiyle gönderin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: `branchId` anahtarın erişemediği bir şubeye ait.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin. Bu uçta: Şube yok ya da başka bir firmaya ait.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `aliases` | `object[]` | evet | Yeniden eskiye (zamanı bilinmeyen sonda). Aynı etiket farklı hizmetlerde ayrı satır olarak dönebilir. |
| `aliases.id` | `string` | evet | — |
| `aliases.alias` | `string` | evet | Etiket. |
| `aliases.roleCode` | `string` | evet | GİB rol kodu: gönderici birim ya da posta kutusu (hizmet değildir). Değerler: `GB`, `PK` |
| `aliases.userOptionCode` | `integer \| null` | evet | Etiketin hizmet kodu (ör. e-Fatura 1/2, e-İrsaliye 51/52); hizmeti ayırt eden alan budur. Eski kayıtlarda null olabilir. |
| `aliases.gibStatus` | `string \| null` | evet | Etiketin GİB durumu; bilinmiyorsa null. |
| `aliases.creationTime` | `string \| null` | evet | Etiketin sicildeki kayıt zamanı; bilinmiyorsa null. |
| `aliases.branchId` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/account/aliases?branchId=5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "aliases": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "alias": "örnek",
      "roleCode": "GB",
      "userOptionCode": 1,
      "gibStatus": "örnek",
      "creationTime": "örnek",
      "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/gib/aliases/
