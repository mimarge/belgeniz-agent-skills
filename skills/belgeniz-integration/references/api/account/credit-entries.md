# Kontör hareketlerini listele

`GET /v1/credit/entries`

- İşlem kimliği: `getCreditEntries`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `billing:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-entries/

Kontör hareketlerini (yükleme, düşüm, iade, aktarım, süre sonu…) yeniden eskiye, imleçle sayfalı listeler.

`from`/`to` İstanbul saatine göre gündür (`to` dahil). `kind` virgülle ayrılmış hareket türleridir. Bir aktarımın bayi üzerinden geçişi tek `TRANSIT` satırıdır: miktar geçen kontördür, bakiyeyi değiştirmez. Sonraki sayfa için `nextCursor` değerini `cursor` olarak gönderin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `kind` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Hareket sayfası. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Bilinmeyen sorgu alanı, `from`/`to` YYYY-AA-GG değil, `kind` bilinmeyen tür, `limit` 1..200 dışında ya da `cursor` bozuk.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.seq` | `string` | evet | Hareket sıra numarası (metin). |
| `items.kind` | `string` | evet | Hareket türü. Değerler: `ROOT_LOAD`, `TRANSFER_OUT`, `TRANSFER_IN`, `TRANSIT`, `USAGE`, `USAGE_REVERSAL`, `ADJUSTMENT`, `EXPIRY_BURN`, `FREEZE`, `UNFREEZE`, `HOLD`, `RELEASE`, `ALLOWANCE_GRANT`, `OVERAGE_CLOSE`, `OVERAGE_SETTLE`, `REVERSE_OUT`, `REVERSE_IN`, `ROOT_LOAD_REVERSAL`, `BURN_ALL`, `MIGRATION_OPENING`, `RESERVE`, `RESERVE_RELEASE`, `RESERVED_TRANSFER_OUT` |
| `items.quantity` | `string` | evet | Hareket miktarı; düşümde eksi. Ondalık metin (ör. "125.0000"). |
| `items.balanceAfter` | `string` | evet | Hareketten sonraki bakiye. Ondalık metin (ör. "125.0000"). |
| `items.occurredAt` | `string` | evet | Hareket zamanı (ISO 8601). |
| `items.counterparty` | `object \| null` | evet | Karşı taraf: yükleme (`{kind:"load"}`), bayi ya da müşteri etiketi; yoksa null. |
| `items.counterparty.kind` | `string` | hayır | — |
| `items.documentType` | `string \| null` | evet | Belge düşümünde belge türü; değilse null. |
| `items.purpose` | `string \| null` | evet | Aktarım amacı; değilse null. |
| `items.note` | `string \| null` | evet | Yalnız aktarım, geçiş ve düzeltme hareketlerinde not; diğerlerinde null. |
| `nextCursor` | `string \| null` | evet | Sonraki sayfa imleci; son sayfada null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/entries" \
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
      "seq": "örnek",
      "kind": "ROOT_LOAD",
      "quantity": "örnek",
      "balanceAfter": "örnek",
      "occurredAt": "2026-12-01T09:00:00Z",
      "counterparty": {
        "kind": "örnek"
      },
      "documentType": "örnek",
      "purpose": "örnek",
      "note": "örnek"
    }
  ],
  "nextCursor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-entries/
