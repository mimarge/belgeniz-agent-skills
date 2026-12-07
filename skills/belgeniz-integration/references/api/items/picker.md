# Belge kalem seçicisi

`GET /v1/items/picker`

- İşlem kimliği: `getItemsPicker`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/items/picker/

Belge satırına eklenecek kalemleri fiyat, stok ve belge türüne uygun sütunlarla arar.

`document_type` zorunludur; `direction` satış (OUTBOUND) ya da alış (INBOUND) fiyat bağlamını seçer. Fiyatlar ana birimde ve KDV hariçtir. Etkin şube belirsizse şube fiyatı ve şubede gizleme uygulanmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `q` | query | `string` | hayır | — |
| `party_id` | query | `string` | hayır | — |
| `document_type` | query | `string` | evet | — |
| `direction` | query | `string` | hayır | — |
| `currency` | query | `string` | hayır | — |
| `include_service` | query | `string` | hayır | — |
| `ids` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Aday kalemler. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Sorgu şemaya uymuyor; gövdede `issues` hatalı alanları verir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `query` | `any` | evet | — |
| `context` | `any` | evet | — |
| `price_basis` | `object` | evet | Fiyatların tanımı (birim, KDV, kaynak, pencere). |
| `stock_scope` | `any` | evet | — |
| `price_branch_id` | `string \| null` | evet | — |
| `columns` | `any` | evet | — |
| `total` | `integer` | evet | — |
| `limit` | `integer` | evet | — |
| `offset` | `integer` | evet | — |
| `items` | `object[]` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items/picker?document_type=EFATURA" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "query": "örnek",
  "context": "örnek",
  "price_basis": {},
  "stock_scope": "örnek",
  "price_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "columns": "örnek",
  "total": 1,
  "limit": 1,
  "offset": 1,
  "items": [
    {}
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/picker/
