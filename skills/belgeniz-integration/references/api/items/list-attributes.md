# Kalem özelliklerini listele

`GET /v1/item-attributes`

- İşlem kimliği: `getItemAttributes`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/items/list-attributes/

Firmanın kalem özellik tanımlarını sırasıyla ve kullanılmış değerleriyle listeler.

Özellikler (renk, beden gibi) firma geneli tanımlardır; kalemlere değer olarak yazılır. Belge taslağı yazabilen anahtar da listeyi okuyabilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Özellik tanımları. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `attributes` | `object[]` | evet | — |
| `attributes.id` | `string` | evet | — |
| `attributes.key` | `string` | evet | Özelliğin firmada tekil anahtarı (küçük harf, rakam, alt çizgi). |
| `attributes.label` | `string` | evet | — |
| `attributes.data_type` | `string` | evet | Değer türü; `LIST` türünde değer `options` içinden seçilir. |
| `attributes.options` | `string[]` | evet | — |
| `attributes.creates_variant` | `boolean` | evet | Bu özellik varyant ayırt eder mi. |
| `attributes.document_target` | `string` | evet | Kalem belgeye eklenince değerin yazılacağı satır alanı; `NONE` = belgeye yansımaz. |
| `attributes.filterable` | `boolean` | evet | — |
| `attributes.sort_order` | `integer` | evet | — |
| `attributes.used_values` | `any[]` | evet | Kalemlerde bu özellik için kullanılmış değerler. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/item-attributes" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "attributes": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "key": "örnek",
      "label": "örnek",
      "data_type": "örnek",
      "options": [
        "örnek"
      ],
      "creates_variant": true,
      "document_target": "örnek",
      "filterable": true,
      "sort_order": 1,
      "used_values": [
        "örnek"
      ]
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/list-attributes/
