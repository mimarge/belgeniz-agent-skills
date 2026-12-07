# Günlük TCMB kurunu getir

`GET /v1/tcmb/rates`

- İşlem kimliği: `getTcmbRates`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/fx/rate/

Bir para biriminin verilen gündeki TCMB döviz ve efektif alış/satış kurunu döner.

Hafta sonu ve resmî tatilde bir önceki yayımlanmış bülten kullanılır; `date` kullanılan bültenin gerçek tarihidir. 100 birim üzerinden yayımlanan kurlar (ör. JPY) 1 birime çevrilir. Tanınmayan parametre 400 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `date` | query | `string` | evet | Kur günü (YYYY-AA-GG, geçerli takvim günü). |
| `currencyCode` | query | `string` | evet | 3 harfli büyük harf para birimi kodu (ör. USD). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kur. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- CURRENCY_NOT_FOUND (404) — Para birimi kur bülteninde yok. Ne yapmalı: Para birimi kodunu denetleyin; TCMB'nin yayımladığı bir kodla isteği yineleyin. Bu uçta: Para birimi kullanılan bültende yayımlanmıyor.
- TCMB_UNAVAILABLE (502) — TCMB kur bülteni alınamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse daha yakın bir tarihle deneyin. Bu uçta: TCMB kur bülteni geçici olarak alınamadı ya da istenen günden geriye doğru sınırlı aramada yayımlanmış bülten bulunamadı.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `data` | `object` | evet | — |
| `data.forexBuying` | `number \| null` | evet | — |
| `data.forexSelling` | `number \| null` | evet | — |
| `data.banknoteBuying` | `number \| null` | evet | — |
| `data.banknoteSelling` | `number \| null` | evet | — |
| `data.date` | `string` | evet | Kullanılan bültenin gerçek yayın tarihi (YYYY-AA-GG); hafta sonu ve tatilde istenen tarihten eskidir. |
| `data.currencyCode` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/tcmb/rates?date=2026-12-01&currencyCode=TRY" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "data": {
    "forexBuying": 1,
    "forexSelling": 1,
    "banknoteBuying": 1,
    "banknoteSelling": 1,
    "date": "örnek",
    "currencyCode": "TRY"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/fx/rate/
