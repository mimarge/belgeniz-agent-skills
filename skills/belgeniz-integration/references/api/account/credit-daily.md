# Günlük kontör özetini getir

`GET /v1/credit/daily`

- İşlem kimliği: `getCreditDaily`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `billing:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-daily/

Gün gün düşüm, belge ve e-posta sayısı, alınan/verilen/yanan kontör ve gün sonu bakiyesini döner.

Verilmezse pencere son 30 gündür (İstanbul); en çok 366 gün. Toptan kipte bakiye sıfırın altına inebilir: bu bir kredi ya da kullanılabilir hak değildir. Gönderimden önce alınmış (kuyruktaki) belgelerin kontörü düşmeye devam eder; bakiye kilit eşiğinin (`floor`, varsayılan -10) altına inince hesap kilitlenir ve eksi tutar sonraki kontör yüklemesinden mahsup edilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Günlük özet. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Bilinmeyen sorgu alanı, `from`/`to` YYYY-AA-GG değil, `from` `to`dan sonra ya da aralık 366 günü aşıyor.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `from` | `string` | evet | Pencere başı (YYYY-AA-GG). |
| `to` | `string` | evet | Pencere sonu (YYYY-AA-GG, dahil). |
| `items` | `object[]` | evet | Hareket olan günler (artan sırada); hareketsiz gün listede yer almaz. |
| `items.day` | `string` | evet | Gün (YYYY-AA-GG, İstanbul). |
| `items.consumed` | `string` | evet | Günde düşülen kontör. Ondalık metin (ör. "125.0000"). |
| `items.docsOut` | `integer` | evet | Giden belge sayısı. |
| `items.docsIn` | `integer` | evet | Gelen belge sayısı. |
| `items.emails` | `integer` | evet | Gönderilen e-posta sayısı. |
| `items.received` | `string` | evet | Günde alınan (yüklenen ya da aktarılan) kontör. Ondalık metin (ör. "125.0000"). |
| `items.given` | `string` | evet | Günde başka firmaya aktarılan kontör. Ondalık metin (ör. "125.0000"). |
| `items.burned` | `string` | evet | Süre sonuyla yanan kontör. Ondalık metin (ör. "125.0000"). |
| `items.balanceEnd` | `string` | evet | Gün sonu bakiyesi; toptan kipte eksi olabilir. Ondalık metin (ör. "125.0000"). |
| `items.lockedEnd` | `boolean` | evet | Gün sonunda hesap kilitli miydi. |
| `emails` | `object` | evet | Pencerede ücretli ve ücretsiz e-posta sayısı (kullanım kayıtlarından). |
| `emails.paid` | `integer` | evet | — |
| `emails.free` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/daily" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "from": "örnek",
  "to": "örnek",
  "items": [
    {
      "day": "örnek",
      "consumed": "örnek",
      "docsOut": 1,
      "docsIn": 1,
      "emails": 1,
      "received": "örnek",
      "given": "örnek",
      "burned": "örnek",
      "balanceEnd": "örnek",
      "lockedEnd": true
    }
  ],
  "emails": {
    "paid": 1,
    "free": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-daily/
