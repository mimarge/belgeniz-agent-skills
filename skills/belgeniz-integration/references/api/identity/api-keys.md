# API anahtarlarını listele

`GET /v1/apikeys`

- İşlem kimliği: `getApikeys`
- Alan: Kimlik ve API anahtarı
- Kademe: Temel
- Gereken izin: `apikey:manage`
- Ortam: Test ve canlı
- Sayfa: /api/identity/api-keys/

Firmanın API anahtarlarını (yeniden eskiye; gizli değer olmadan) listeler; isteğe bağlı tarama süzgeçleri.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `expiring_within_days` | query | `string` | hayır | 1–90: iptal edilmemiş ve N gün içinde süresi dolacak anahtarlar. |
| `unused_since` | query | `string` | hayır | Geçmişte bir ISO 8601 zaman: o andan beri kullanılmamış etkin anahtarlar. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Firmanın bütün anahtarları (çağıran anahtarın şube kapsamından bağımsız; iptal edilmişler dahil). |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `apikeys` | `object[]` | evet | — |
| `apikeys.id` | `string` | evet | — |
| `apikeys.name` | `string` | evet | — |
| `apikeys.keyPrefix` | `string` | evet | Anahtarın görünen ön eki (gizli kısım dönmez). |
| `apikeys.allowedBranches` | `string[]` | evet | — |
| `apikeys.allBranches` | `boolean` | evet | — |
| `apikeys.permissionKeys` | `string[]` | evet | — |
| `apikeys.defaultBranchId` | `string \| null` | evet | — |
| `apikeys.expiresAt` | `string \| null` | evet | — |
| `apikeys.revokedAt` | `string \| null` | evet | — |
| `apikeys.revokedReason` | `string \| null` | evet | İptal gerekçesi (ör. uzun süre kullanılmadığı için otomatik iptal); etkin anahtarda null. |
| `apikeys.lastUsedAt` | `string \| null` | evet | — |
| `apikeys.createdAt` | `string` | evet | — |
| `apikeys.createdBy` | `object \| null` | evet | Anahtarı oluşturan kişi (ad yoksa kullanıcı adı); eski anahtarda ya da kullanıcı silinmişse null. |
| `apikeys.createdBy.id` | `string` | hayır | — |
| `apikeys.createdBy.name` | `string` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/apikeys" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "apikeys": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "keyPrefix": "örnek",
      "allowedBranches": [
        "örnek"
      ],
      "allBranches": true,
      "permissionKeys": [
        "örnek"
      ],
      "defaultBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "expiresAt": "2026-12-01T09:00:00Z",
      "revokedAt": "2026-12-01T09:00:00Z",
      "revokedReason": "örnek",
      "lastUsedAt": "2026-12-01T09:00:00Z",
      "createdAt": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/identity/api-keys/
