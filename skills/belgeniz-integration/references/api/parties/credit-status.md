# Kredi limiti durumunu listele

`GET /v1/parties/credit-status`

- İşlem kimliği: `getPartiesCreditStatus`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view_financials`
- Ortam: Test ve canlı
- Sayfa: /api/parties/credit-status/

Kredi limiti tanımlı cari-şube satırlarını limit, bakiye ve kullanılabilir tutarla döner.

`state=exceeded` limiti aşanları, `within` aşmayanları döner. Sayfalama `cursor` ile yapılır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `state` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kredi durumu. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.partyId` | `string` | evet | — |
| `items.branchId` | `string` | evet | — |
| `next_cursor` | `string \| null` | evet | Sonraki sayfa için `cursor`; son sayfada null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/credit-status" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "partyId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    }
  ],
  "next_cursor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/parties/credit-status/
