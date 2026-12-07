# E-posta ücretini getir

`GET /v1/pricing/email`

- İşlem kimliği: `getPricingEmail`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/account/price-email/

Bir e-postanın ücret sınıfını ve firmanın gerçek birim ücretini, istenirse belge başına ve toplam olarak döner.

Yalnız bilgi amaçlıdır: hiçbir kayıt yazmaz ve hiçbir işi engellemez. Firma SMTP'si ile gönderim ücretsizdir. Belgeyle ilişkili e-postada belgenin ilk e-posta hakkı kullanılmadıysa sınıf `first_free`, kullanıldıysa `paid` olur; belgesiz sistem e-postası ücretsiz, belgesiz elle ya da otomasyonla gönderim ücretlidir. Birim ücret belgenin türüne göre okunur. Çok belgeli soruda özet en yüksek sınıftır (`paid` > `first_free` > `free`); toplam için `recipients` verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `origin` | query | `string` | hayır | E-postanın kökeni; varsayılan `manual`. |
| `connection` | query | `string` | hayır | Gönderim bağlantısı: platformun e-posta servisi ya da firmanın SMTP'si; varsayılan `system`. |
| `documentId` | query | `string` | hayır | E-postanın konusu olan belge. `documentIds` ile birlikte verilmez. |
| `documentIds` | query | `string` | hayır | Virgülle ayrılmış en çok 20 ayrı belge kimliği (toplu gönderim). `documentId` ile birlikte verilmez. |
| `recipients` | query | `string` | hayır | Alıcı sayısı, 1..200. Verilirse yanıt `items` ve `total` taşır. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | E-posta ücret sınıfı ve birim ücret. |

## Hatalar

- INVALID_QUERY (400) — Sorgu geçersiz. Ne yapmalı: Sorgu alanlarını uç belgesindeki kurallara göre düzeltip isteği yineleyin. Bu uçta: `origin` ya da `connection` izinli değerlerin dışında; `documentId` belge kimliği değil; `documentId` ile `documentIds` birlikte; `documentIds` 20'den çok, yinelenen ya da bozuk kimlik içeriyor; `recipients` 1..200 dışında.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belgelerden biri yok ya da anahtar onu göremiyor; hangisi olduğu yanıtta belirtilmez.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `class` | `string` | evet | Ücret sınıfı: ücretsiz, belgenin ilk e-postası olarak ücretsiz ya da ücretli. Değerler: `free`, `first_free`, `paid` |
| `reason` | `string` | evet | Sınıfın nedeni; sıra enum ile aynıdır: dışarı teslim edilmeyen deneme bağlantısı, firma SMTP'si, belgenin ilk e-posta hakkı, hak kullanılmış, belgesiz sistem e-postası, belgesiz ücretli e-posta, birim ücret sıfır, uygulama içi bildirim, belgenin ilk e-postası gönderimde. Değerler: `SINK`, `TENANT_SMTP`, `DOCUMENT_ALLOWANCE`, `DOCUMENT_REPEAT`, `SYSTEM`, `BILLABLE`, `FREE_RATE`, `IN_APP`, `FIRST_SEND_PENDING` |
| `unitPrice` | `string` | evet | Firmanın e-posta başına (alıcı başına) gerçek birim ücreti, ondalık metin. |
| `amount` | `string` | evet | Bu e-postanın alıcı başına tutarı: ücretli sınıfta birim ücret, değilse "0.0000". |
| `unit` | `string ("kontör")` | evet | — |
| `priceSource` | `string` | evet | Birim ücretin kaynağı: firmaya özel ücret, tarife ya da tanımsız. Değerler: `OVERRIDE`, `TARIFF`, `NONE` |
| `freeEmailsPerDocument` | `integer` | evet | Tarifenin belge başına ücretsiz e-posta sayısı (1 ve üstü: belgenin ilk e-postası ücretsiz). |
| `items` | `object[]` | hayır | Yalnız `documentIds` ya da `recipients` verildiğinde: belge başına sınıf (belgesiz soruda tek öğe, `documentId: null`). |
| `items.documentId` | `string \| null` | evet | — |
| `items.class` | `string` | evet | Ücret sınıfı: ücretsiz, belgenin ilk e-postası olarak ücretsiz ya da ücretli. Değerler: `free`, `first_free`, `paid` |
| `items.reason` | `string` | evet | Sınıfın nedeni; sıra enum ile aynıdır: dışarı teslim edilmeyen deneme bağlantısı, firma SMTP'si, belgenin ilk e-posta hakkı, hak kullanılmış, belgesiz sistem e-postası, belgesiz ücretli e-posta, birim ücret sıfır, uygulama içi bildirim, belgenin ilk e-postası gönderimde. Değerler: `SINK`, `TENANT_SMTP`, `DOCUMENT_ALLOWANCE`, `DOCUMENT_REPEAT`, `SYSTEM`, `BILLABLE`, `FREE_RATE`, `IN_APP`, `FIRST_SEND_PENDING` |
| `items.unitPrice` | `string` | evet | — |
| `items.amount` | `string` | evet | — |
| `total` | `object` | hayır | Yalnız `documentIds` ya da `recipients` verildiğinde: gönderimin toplamı (belgenin ilk e-posta hakkı en çok 10 alıcıyı kapsar). |
| `total.amount` | `string` | evet | Gönderimin toplam kontörü, ondalık metin. |
| `total.emails` | `integer` | evet | — |
| `total.freeEmails` | `integer` | evet | — |
| `total.paidEmails` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/pricing/email" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "class": "free",
  "reason": "SINK",
  "unitPrice": "örnek",
  "amount": "100.00",
  "unit": "kontör",
  "priceSource": "OVERRIDE",
  "freeEmailsPerDocument": 1,
  "items": [
    {
      "documentId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "class": "free",
      "reason": "SINK",
      "unitPrice": "örnek",
      "amount": "100.00"
    }
  ],
  "total": {
    "amount": "100.00",
    "emails": 1,
    "freeEmails": 1,
    "paidEmails": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/account/price-email/
