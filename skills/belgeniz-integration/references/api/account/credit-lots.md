# Kontör lotlarını listele

`GET /v1/credit/lots`

- İşlem kimliği: `getCreditLots`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `billing:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-lots/

Kontörün hangi lotlarda durduğunu (kalan miktar, süre sonu, devir ve aktarım hakkı) listeler.

`status` virgülle ayrılmış lot durumlarıdır (`ACTIVE`, `FROZEN`, `HELD`); verilmezse üçü de döner. Liste süre sonu en yakın lottan başlar; süresiz lotlar sondadır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `status` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Lot listesi. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: `status` ACTIVE, FROZEN ya da HELD dışında bir değer içeriyor ya da bilinmeyen sorgu alanı gönderildi.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | En çok 500 lot; süre sonu yakın olan önce, süresizler sonda. |
| `items.id` | `string` | evet | — |
| `items.kind` | `string` | evet | Lot türü (yükleme, aktarım, paket hakkı…). |
| `items.status` | `string` | evet | Lot durumu: kullanılabilir, dondurulmuş ya da tutulmuş. Değerler: `ACTIVE`, `FROZEN`, `HELD` |
| `items.quantity` | `string` | evet | Lotun ilk miktarı. Ondalık metin (ör. "125.0000"). |
| `items.remaining` | `string` | evet | Lotta kalan kontör. Ondalık metin (ör. "125.0000"). |
| `items.expiresOn` | `string \| null` | evet | Süre sonu günü (YYYY-AA-GG, İstanbul); süresizse null. |
| `items.rollover` | `boolean` | evet | Süre sonunda kalan kontör sonraki döneme devreder mi. |
| `items.transferable` | `boolean` | evet | Lot başka firmaya aktarılabilir mi. |
| `items.createdAt` | `string` | evet | Oluşma zamanı (ISO 8601). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/lots" \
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
      "status": "ACTIVE",
      "quantity": "örnek",
      "remaining": "örnek",
      "expiresOn": "örnek",
      "rollover": true,
      "transferable": true,
      "createdAt": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-lots/
