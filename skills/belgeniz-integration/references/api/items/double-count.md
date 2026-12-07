# İki kez sayılan hareket önerileri

`GET /v1/item-reports/double-count`

- İşlem kimliği: `getItemReportsDoubleCount`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:merge`
- Ortam: Test ve canlı
- Sayfa: /api/items/double-count/

Stokta hem irsaliyesi hem faturası sayılıyor olabilecek belge çiftlerini öneri olarak listeler.

Her öneri puan, seviye ve bağlanırsa kalem başına stok etkisini verir. `item_id`, `party_id` ve `level` ile süzülür. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | hayır | — |
| `item_id` | query | `string` | hayır | — |
| `party_id` | query | `string` | hayır | — |
| `level` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Öneriler. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` (firma geneli) için anahtarda firma yönetimi izni gerekir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ledger_scope` | `object` | evet | Önizlemenin kapsamı: şube, firma geneli ya da (`scope` verilmedi ve etkin şube belirsiz) anahtarın erişebildiği şubeler. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `criteria` | `object` | evet | Öneri ölçütleri (gün penceresi, en düşük puan, ağırlıklar). |
| `total` | `integer` | evet | — |
| `suggestions` | `object[]` | evet | İrsaliye–fatura eşleşme önerileri ve kalem başına stok etkisi. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/item-reports/double-count" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  },
  "criteria": {},
  "total": 1,
  "suggestions": [
    {}
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/double-count/
