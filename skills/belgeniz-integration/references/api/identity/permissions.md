# İzinleri listele

`GET /v1/permissions`

- İşlem kimliği: `getPermissions`
- Alan: Kimlik ve API anahtarı
- Kademe: Temel
- Gereken izin: `user:manage`, `user:manage_branch`, `role:manage` ya da `apikey:manage`
- Ortam: Test ve canlı
- Sayfa: /api/identity/permissions/

Atanabilir izin kataloğunu (ad, grup, kapsam, önkoşullar) ve grup adlarını döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İzin kataloğu. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `permissions` | `object[]` | evet | — |
| `permissions.key` | `string` | evet | — |
| `permissions.label` | `string` | evet | — |
| `permissions.group` | `string` | evet | `groups[].key` değerlerinden biri. |
| `permissions.scope` | `string` | evet | Değerler: `branch`, `company` |
| `permissions.requires` | `string[]` | evet | Birlikte verilmesi gereken izinler (hepsi). |
| `permissions.requiresAny` | `string[]` | evet | Birlikte verilmesi gereken izinler (en az biri). |
| `permissions.summary` | `string \| null` | evet | — |
| `permissions.details` | `string \| null` | evet | — |
| `permissions.examples` | `string[]` | evet | — |
| `permissions.excludes` | `string[]` | evet | — |
| `groups` | `object[]` | evet | — |
| `groups.key` | `string` | evet | — |
| `groups.label` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/permissions" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "permissions": [
    {
      "key": "örnek",
      "label": "örnek",
      "group": "örnek",
      "scope": "branch",
      "requires": [
        "örnek"
      ],
      "requiresAny": [
        "örnek"
      ],
      "summary": "örnek",
      "details": "örnek",
      "examples": [
        "örnek"
      ],
      "excludes": [
        "örnek"
      ]
    }
  ],
  "groups": [
    {
      "key": "örnek",
      "label": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/identity/permissions/
