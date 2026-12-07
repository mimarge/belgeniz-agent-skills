# Erişim durumunu getir

`GET /v1/access-status`

- İşlem kimliği: `getAccessStatus`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/account/access-status/

Gönderimin neden durduğunu söyler: firma askısı ve kontör kilidi (nedenleriyle).

Diğer uçlar 423 (firma askısı ya da kontör kilidi) döndüğünde bu ucu sorun: askıda ve kilitliyken de 200 döner. `reasons` kilit nedenleri (sıra enum ile aynıdır): toptan kipte bakiye kilit eşiği `floor` altına indi (kontör yüklenince kendiliğinden açılır); abonelikte aşım, aşım sınırına ulaştı (aşım ödenince ya da paket yükseltilince açılır); abonelik ödemesi gecikti (ödeme yapılınca açılır); hesap bayi ya da destek tarafından durduruldu (bayinizle ya da destek ekibiyle iletişime geçin). Toptan kipte bakiye sıfırın altına inebilir: bu bir kredi ya da kullanılabilir hak değildir. Gönderimden önce alınmış (kuyruktaki) belgelerin kontörü düşmeye devam eder; bakiye kilit eşiğinin (`floor`, varsayılan -10) altına inince hesap kilitlenir ve eksi tutar sonraki kontör yüklemesinden mahsup edilir. Kontör durumu okunamazsa `credit` null ve `creditUnavailable: true` döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Askı ve kontör kilidi durumu. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.

Ortak hatalar (6): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `suspended` | `boolean` | evet | Firma erişimi askıda mı (askıda diğer uçlar 423 ACCESS_SUSPENDED döner). |
| `message` | `string \| null` | evet | Askı mesajı; askı yoksa null. |
| `credit` | `object \| null` | evet | Kontör kilidi durumu; okunamadıysa null. |
| `credit.locked` | `boolean` | hayır | — |
| `credit.reasons` | `string[]` | hayır | Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `credit.partialAccess` | `boolean` | hayır | — |
| `credit.mode` | `string` | hayır | Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `credit.balance` | `string` | hayır | — |
| `credit.floor` | `string` | hayır | — |
| `credit.overage` | `string \| null` | hayır | Abonelikte aşım; toptan kipte null. |
| `credit.overageCap` | `string \| null` | hayır | — |
| `credit.selfService` | `object` | hayır | Kilit ekranı düğme ipuçları: aşımı öde, paketi yükselt, kontör satın al. |
| `credit.selfService.payOverage` | `boolean` | evet | — |
| `credit.selfService.upgrade` | `boolean` | evet | — |
| `credit.selfService.buyPackage` | `boolean` | evet | — |
| `creditUnavailable` | `boolean (true)` | hayır | Kontör durumu okunamadıysa `true` (askı bilgisi yine döner). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/access-status" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "suspended": true,
  "message": "örnek",
  "credit": {
    "locked": true,
    "reasons": [
      "NEGATIVE_BALANCE"
    ],
    "partialAccess": true,
    "mode": "WHOLESALE",
    "balance": "örnek",
    "floor": "örnek",
    "overage": "örnek",
    "overageCap": "örnek",
    "selfService": {
      "payOverage": true,
      "upgrade": true,
      "buyPackage": true
    }
  },
  "creditUnavailable": true
}
```

Sayfa: https://docs.belgeniz.com/api/account/access-status/
