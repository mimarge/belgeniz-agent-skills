# Kontör kullanım kayıtlarını listele

`GET /v1/credit/usage`

- İşlem kimliği: `getCreditUsage`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `billing:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-usage/

Ücretlendirilen her olayın kaydını (ücretsizler dahil) yeniden eskiye, imleçle sayfalı listeler.

`from`/`to` İstanbul saatine göre gündür (`to` dahil). `status` virgülle ayrılmış ücret sonuçlarıdır. Hareket listesinden farkı: ücretsiz geçen olaylar da burada görünür. Belge bağlantısı yalnız anahtarın görebildiği belgelerde döner. Sonraki sayfa için `nextCursor` değerini `cursor` olarak gönderin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `action` | query | `string` | hayır | — |
| `documentType` | query | `string` | hayır | — |
| `status` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kullanım kaydı sayfası. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Bilinmeyen sorgu alanı, `from`/`to` YYYY-AA-GG değil, `action` biçimsiz, `documentType` ya da `status` bilinmeyen değer, `limit` 1..200 dışında ya da `cursor` bozuk.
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
| `items.id` | `string` | evet | Kayıt kimliği (özet değer; sayfalar arasında kararlı). |
| `items.action` | `string` | evet | Ücretlendirilen eylem anahtarı (ör. belge gönderimi, e-posta). |
| `items.documentType` | `string \| null` | evet | Belge türü; belgeyle ilgisizse null. |
| `items.direction` | `string \| null` | evet | Belge yönü (giden/gelen); belgeyle ilgisizse null. |
| `items.occurredAt` | `string` | evet | Olay zamanı (ISO 8601). |
| `items.status` | `string` | evet | Ücret sonucu: düşüldü, ücretsiz (tarife, paket hakkı, muafiyet, ücrete tabi değil), iade ya da ret. Değerler: `CHARGED`, `FREE_RATE`, `FREE_ALLOWANCE`, `FREE_EXEMPT`, `FREE_NOT_BILLABLE`, `REVERSED`, `REJECTED` |
| `items.credits` | `string \| null` | evet | Düşülen kontör (ondalık metin); ücretsizse null olabilir. |
| `items.sizeBytes` | `integer \| null` | evet | Olayın kayıtlı bayt boyutu; yoksa null. |
| `items.document` | `object \| null` | evet | İlgili belge; belge yoksa ya da anahtar bu belgeyi göremiyorsa null. |
| `items.document.id` | `string` | hayır | — |
| `items.document.ettn` | `string \| null` | hayır | — |
| `items.originKind` | `string` | evet | Olayın kökeni (elle, akış, sistem bildirimi…). |
| `items.charge` | `object \| null` | evet | E-posta ücret sınıfı ve nedeni; e-posta dışı eylemde null. |
| `items.charge.class` | `string` | hayır | Değerler: `free`, `first_free`, `paid` |
| `items.charge.reason` | `string` | hayır | — |
| `nextCursor` | `string \| null` | evet | Sonraki sayfa imleci; son sayfada null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/usage" \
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
      "action": "örnek",
      "documentType": "örnek",
      "direction": "örnek",
      "occurredAt": "2026-12-01T09:00:00Z",
      "status": "CHARGED",
      "credits": "örnek",
      "sizeBytes": 1,
      "document": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
      },
      "originKind": "örnek",
      "charge": {
        "class": "free",
        "reason": "örnek"
      }
    }
  ],
  "nextCursor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-usage/
