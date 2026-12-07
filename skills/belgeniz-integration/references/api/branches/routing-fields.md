# Kural alanlarını listele

`GET /v1/routing-rules/fields`

- İşlem kimliği: `getRoutingRulesFields`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/routing-fields/

Yönlendirme kuralında kullanılabilen alanları, her alanın işleçlerini, etiketleri ve koşul ağacı sınırlarını döner.

Koşul yazmadan önce geçerli alan–işleç çiftlerini ve sınırları buradan okuyun. Yanıt firmaya göre değişmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Alan kataloğu. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `fields` | `object[]` | evet | — |
| `fields.field` | `string` | evet | Değerler: `senderVkn`, `senderName`, `documentType`, `profileId`, `currency`, `customerCity`, `customerDistrict`, `totalAmount`, `partyIdentification`, `documentRef`, `note` |
| `fields.operators` | `string[]` | evet | Değerler: `eq`, `ne`, `contains`, `between` |
| `fields.selector` | `object \| null` | evet | `part`: belge referansının hangi parçası (`part` alanı); `scheme`: taraf kimlik şeması (`scheme` alanı); `null`: ek seçici yok. |
| `fields.selector.kind` | `string ("scheme")` | hayır | — |
| `fields.selector.options` | `string[]` | hayır | Değerler: `id`, `documentType`, `documentTypeCode` |
| `fields.label` | `string` | evet | — |
| `fields.group` | `string` | evet | — |
| `fields.hint` | `string` | evet | — |
| `fields.example` | `string` | evet | — |
| `operatorLabels` | `object` | evet | — |
| `docRefPartLabels` | `object` | evet | — |
| `limits` | `object` | evet | — |
| `limits.maxDepth` | `integer` | evet | — |
| `limits.maxNodes` | `integer` | evet | — |
| `limits.maxValueLength` | `integer` | evet | — |
| `limits.maxGroupChildren` | `integer` | evet | — |
| `limits.maxNameLength` | `integer` | evet | — |
| `limits.maxPriority` | `integer` | evet | — |
| `notes` | `string[]` | evet | Motorun davranış kuralları (eksik alan, harf katlama, sayısal eşitlik) — okunabilir cümleler. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/routing-rules/fields" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "fields": [
    {
      "field": "senderVkn",
      "operators": [
        "eq"
      ],
      "selector": {
        "kind": "part",
        "options": []
      },
      "label": "örnek",
      "group": "örnek",
      "hint": "örnek",
      "example": "örnek"
    }
  ],
  "operatorLabels": {},
  "docRefPartLabels": {},
  "limits": {
    "maxDepth": 1,
    "maxNodes": 1,
    "maxValueLength": 1,
    "maxGroupChildren": 1,
    "maxNameLength": 1,
    "maxPriority": 1
  },
  "notes": [
    "örnek"
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/routing-fields/
