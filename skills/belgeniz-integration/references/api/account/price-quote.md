# Kontör teklifi al

`GET /v1/pricing/quote`

- İşlem kimliği: `getPricingQuote`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/account/price-quote/

Bir eylemin kaç kontör tutacağını, ücretin dayanağıyla birlikte bilgi amaçlı döner.

Yalnız bilgi amaçlıdır: hiçbir kayıt yazmaz ve hiçbir işi engellemez; teklif sıfır çıksa da bakiye yetersiz olsa da gönderim yapılabilir. E-posta birimli ücretli eylemde firmanın gerçek birim ücreti (firmaya özel ücret, yoksa tarife) miktarla çarpılır; firma SMTP'si ile gönderim her zaman ücretsizdir. E-posta dışındaki ücretli eylemler bu uçta `unpriced` döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `action` | query | `string` | evet | Ücretlendirilebilir eylem anahtarı: noktayla ayrılmış küçük harfli bölümler, en çok 128 karakter (ör. `mimforge.email.send.system`). |
| `context` | query | `string` | hayır | Fiyat koşulları ve miktar, JSON nesnesi olarak (en çok 2048 karakter): `quantity` (1..1000000 tam sayı, varsayılan 1) ve `documentType` gibi koşul alanları. Tanınmayan koşul alanı reddedilmez, yok sayılır. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kontör teklifi. |

## Hatalar

- INVALID_QUERY (400) — Sorgu geçersiz. Ne yapmalı: Sorgu alanlarını uç belgesindeki kurallara göre düzeltip isteği yineleyin. Bu uçta: `action` biçimsiz ya da 128 karakteri aşıyor; `context` JSON nesnesi değil ya da 2048 karakteri aşıyor; `quantity` 1..1000000 dışında.
- UNKNOWN_ACTION (404) — Eylem bilinmiyor. Ne yapmalı: Eylem anahtarını kontör kullanım kayıtlarındaki `action` değerlerinden birini kullanarak yineleyin. Bu uçta: Eylem biçimce doğru ama ücretlendirilebilir eylem kataloğunda yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `charged` | `boolean` | evet | Bu eylem için kontör düşülür mü. |
| `amount` | `string` | evet | Toplam tutar, ondalık metin (ücretsizse "0"). |
| `unit` | `string ("kontör")` | evet | — |
| `basis` | `object` | evet | Teklifin dayanağı. Bağlam alanları yanıtta yansıtılmaz. |
| `basis.reason` | `string` | evet | `free` ücretsiz eylem ya da sıfır ücret, `tariff` tarife ücreti, `override` firmaya özel ücret, `unpriced` bu uçta fiyatlanmayan ücretli eylem. Değerler: `free`, `tariff`, `override`, `unpriced` |
| `basis.layer` | `string ("default")` | evet | — |
| `basis.action` | `string` | evet | Sorulan eylem anahtarı. |
| `basis.quantity` | `integer` | evet | Hesaba katılan birim sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/pricing/quote?action=%C3%B6rnek" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "charged": true,
  "amount": "100.00",
  "unit": "kontör",
  "basis": {
    "reason": "free",
    "layer": "default",
    "action": "örnek",
    "quantity": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/account/price-quote/
