# Kim olduğumu getir

`GET /v1/auth/whoami`

- İşlem kimliği: `getAuthWhoami`
- Alan: Kimlik ve API anahtarı
- Kademe: Temel
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/identity/whoami/

Kimliği doğrulanan API anahtarının özetini (firma, şubeler, izinler) döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Anahtar özeti. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (6): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `sub` | `string` | evet | API anahtarının kimliği. |
| `tenantId` | `string` | evet | — |
| `isMain` | `boolean` | evet | — |
| `allowedBranches` | `string[]` | evet | Anahtarın şubeleri; `allBranches: true` ise boş olabilir. |
| `allBranches` | `boolean` | evet | "Bütün şubeler" anahtarı (sonradan açılan şubeler dahil). |
| `defaultBranch` | `string \| null` | evet | Şube belirtilmeyen isteğin varsayılan şubesi. |
| `permissions` | `string[]` | evet | Anahtarın etkin izinleri. |
| `kind` | `string ("apikey")` | evet | — |
| `tenantVkn` | `string` | hayır | Firmanın VKN/TCKN'si (sicilde yoksa alan yazılmaz). |
| `tenantTitle` | `string` | hayır | Firmanın unvanı (sicilde yoksa alan yazılmaz). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/auth/whoami" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "sub": "örnek",
  "tenantId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "isMain": true,
  "allowedBranches": [
    "örnek"
  ],
  "allBranches": true,
  "defaultBranch": "örnek",
  "permissions": [
    "örnek"
  ],
  "kind": "apikey",
  "tenantVkn": "örnek",
  "tenantTitle": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/identity/whoami/
