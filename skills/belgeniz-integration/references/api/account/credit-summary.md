# Kontör özetini getir

`GET /v1/credit/summary`

- İşlem kimliği: `getCreditSummary`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/account/credit-summary/

Firmanın kontör bakiyesini, kilit durumunu, kipini ve yaklaşan süre sonlarını döner.

Hesap kilitliyken de yanıt verir. Toptan kipte bakiye sıfırın altına inebilir: bu bir kredi ya da kullanılabilir hak değildir. Gönderimden önce alınmış (kuyruktaki) belgelerin kontörü düşmeye devam eder; bakiye kilit eşiğinin (`floor`, varsayılan -10) altına inince hesap kilitlenir ve eksi tutar sonraki kontör yüklemesinden mahsup edilir. `reasons` kilit nedenleri (sıra enum ile aynıdır): toptan kipte bakiye kilit eşiği `floor` altına indi (kontör yüklenince kendiliğinden açılır); abonelikte aşım, aşım sınırına ulaştı (aşım ödenince ya da paket yükseltilince açılır); abonelik ödemesi gecikti (ödeme yapılınca açılır); hesap bayi ya da destek tarafından durduruldu (bayinizle ya da destek ekibiyle iletişime geçin).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kontör özeti. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.

Ortak hatalar (8): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `balance` | `string` | evet | Bakiye; toptan kipte eksi olabilir. Ondalık metin (ör. "125.0000"). |
| `deficit` | `string` | evet | Abonelikte ödenmemiş aşım; toptan kipte sıfır. Ondalık metin (ör. "125.0000"). |
| `frozen` | `string` | evet | Dondurulmuş kontör. Ondalık metin (ör. "125.0000"). |
| `held` | `string` | evet | Tutulmuş (bekletilen) kontör. Ondalık metin (ör. "125.0000"). |
| `reserved` | `string` | evet | Rezerve kontör. Ondalık metin (ör. "125.0000"). |
| `transferable` | `string` | evet | Aktarılabilir kontör (rezerv ve açık hariç). Ondalık metin (ör. "125.0000"). |
| `locked` | `boolean` | evet | Hesap kilitli mi (kilitte API anahtarı istekleri 423 CREDIT_LOCKED alır). |
| `reasons` | `string[]` | evet | Kilit nedenleri; kilit yoksa boş. Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `partialAccess` | `boolean` | evet | Kilitte portal kullanıcısına kısmi erişim açık mı (API anahtarına uygulanmaz). |
| `lowState` | `string` | evet | Düşük bakiye durumu. Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `mode` | `string` | evet | Kontör kipi: toptan (yüklemeli) ya da abonelik. Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `floor` | `string` | evet | Toptan kipte kilit eşiği; bakiye bunun altına inince hesap kilitlenir. Ondalık metin (ör. "125.0000"). |
| `term` | `object \| null` | evet | Abonelik dönemi; toptan kipte null. |
| `term.periodRef` | `string` | hayır | — |
| `term.periodStart` | `string` | hayır | — |
| `term.periodEnd` | `string` | hayır | — |
| `term.allowanceRemaining` | `string` | hayır | Dönemde kalan paket hakkı. Ondalık metin (ör. "125.0000"). |
| `term.overage` | `string` | hayır | Dönemde paket üstü kullanım (aşım). Ondalık metin (ör. "125.0000"). |
| `term.overageCap` | `string \| null` | hayır | Aşım üst sınırı; null = sınırsız. |
| `nextExpiries` | `object[]` | evet | Yaklaşan süre sonları (gün, miktar, devreder mi). |
| `nextExpiries.expiresOn` | `string` | evet | — |
| `nextExpiries.quantity` | `string` | evet | — |
| `nextExpiries.rollover` | `boolean` | evet | — |
| `distributionBlocked` | `object \| null` | evet | Yalnız dağıtım yapan firmada dolu; diğerlerinde null. |
| `distributionBlocked.blocked` | `boolean` | hayır | — |
| `distributionBlocked.reason` | `string \| null` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/credit/summary" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "balance": "örnek",
  "deficit": "örnek",
  "frozen": "örnek",
  "held": "örnek",
  "reserved": "örnek",
  "transferable": "örnek",
  "locked": true,
  "reasons": [
    "NEGATIVE_BALANCE"
  ],
  "partialAccess": true,
  "lowState": "NORMAL",
  "mode": "WHOLESALE",
  "floor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/account/credit-summary/
