# Kalemin bağını kaldır

`DELETE /v1/items/{id}/link`

- İşlem kimliği: `deleteItemsByIdLink`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:merge`
- Ortam: Test ve canlı
- Sayfa: /api/items/unlink/

Kalemin ana kaleme bağını kaldırır; kaleme ait kod ve ad karşılıkları geri verilir.

Bağ kalktıktan sonra kalemin hareketleri yeniden kendi stoğunda sayılır. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağ kaldırıldı. |

## Hatalar

- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- NOT_LINKED (409) — Kalem bağlı değil. Ne yapmalı: Kalemin bağ durumunu kalem detayından kontrol edin; bağlı değilse işlem gerekmez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `previous_master_item_id` | `string` | evet | — |
| `restored_aliases` | `any` | evet | Kaleme geri verilen kod ve ad karşılıkları. |

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/link" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "previous_master_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "restored_aliases": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/items/unlink/
