# Aşım dökümlerini listele

`GET /v1/credit/statements`

- İşlem kimliği: `getCreditStatements`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `billing:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-statements/

Abonelik kipinde dönem sonu kapanan aşım dökümlerini (miktar, durum, dönem) listeler.

Paket hakkı aşıldığında dönem sonunda aşım dökümü oluşur; ödendiğinde `settledAt` dolar. Toptan kipte liste genellikle boştur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Döküm listesi. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Bu uç sorgu almaz; herhangi bir sorgu alanı reddedilir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | En çok 500 döküm, yeniden eskiye; toptan kipte genellikle boş. |
| `items.id` | `string` | evet | — |
| `items.kind` | `string` | evet | Döküm türü. |
| `items.quantity` | `string` | evet | Dökümdeki aşım miktarı. Ondalık metin (ör. "125.0000"). |
| `items.status` | `string` | evet | Döküm durumu (açık, ödendi…). |
| `items.settledAt` | `string \| null` | evet | Ödenme zamanı (ISO 8601); ödenmediyse null. |
| `items.createdAt` | `string` | evet | Oluşma zamanı (ISO 8601). |
| `items.term` | `object` | evet | Dökümün ait olduğu abonelik dönemi. |
| `items.term.periodRef` | `string` | evet | — |
| `items.term.periodStart` | `string` | evet | — |
| `items.term.periodEnd` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/statements" \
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
      "kind": "örnek",
      "quantity": "örnek",
      "status": "örnek",
      "settledAt": "2026-12-01T09:00:00Z",
      "createdAt": "2026-12-01T09:00:00Z",
      "term": {
        "periodRef": "örnek",
        "periodStart": "örnek",
        "periodEnd": "örnek"
      }
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-statements/
