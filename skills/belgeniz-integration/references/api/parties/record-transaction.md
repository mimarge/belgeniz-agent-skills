# Tahsilat ya da tediye kaydet

`POST /v1/parties/{id}/transactions`

- İşlem kimliği: `postPartiesByIdTransactions`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `payment:record`
- Ortam: Test ve canlı
- Sayfa: /api/parties/record-transaction/

Cariye tahsilat (`COLLECTION`) ya da tediye (`PAYMENT`) kaydeder; isteğe bağlı olarak belgelere bağlar.

Tutar en çok 16 tam basamak ve 2 ondalıktır. TRY dışı işlemde `exchange_rate` zorunlu, TRY işlemde yasaktır. Belgelere bağlanan tutarların toplamı işlem tutarını aşamaz. Bakiye eksiye düşebilir; bu bilinçlidir. `idempotency_key` ile aynı istek yinelenirse yeni kayıt açılmaz, önceki kayıt 200 ve `replayed: true` ile döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `type` | `string` | evet | Değerler: `COLLECTION`, `PAYMENT` |
| `method` | `string` | evet | Değerler: `CASH`, `CHECK`, `BILL` |
| `amount` | `string` | evet | — |
| `currency` | `string` | hayır | — |
| `exchange_rate` | `string` | hayır | — |
| `due_date` | `string` | hayır | — |
| `transaction_date` | `string` | hayır | — |
| `description` | `string` | hayır | — |
| `documents` | `object[]` | hayır | — |
| `documents.id` | `string` | evet | — |
| `documents.amount` | `string` | evet | — |
| `idempotency_key` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Aynı `idempotency_key` ile önceki kayıt (`replayed: true`). |
| 201 | Kaydedildi (`replayed: false`). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- DOCUMENT_RATE_MISSING (400) — Belgenin kuru yok. Ne yapmalı: Gövdedeki `document_id` belgesini istekten çıkarın ya da işlemi belgenin biriminde kaydedin.
- EXCHANGE_RATE_NOT_ALLOWED (400) — TRY işlemde kur verilemez. Ne yapmalı: `exchange_rate` alanını kaldırıp isteği yineleyin.
- EXCHANGE_RATE_REQUIRED (400) — Döviz işlemde kur zorunlu. Ne yapmalı: İşlem tarihindeki kuru `exchange_rate` alanında gönderin.
- LINK_EXCEEDS_AMOUNT (400) — Belge bağları işlem tutarını aşıyor. Ne yapmalı: Bağ tutarlarını işlem tutarını aşmayacak biçimde düzeltip yineleyin.
- NO_ACTIVE_BRANCH (400) — Etkin şube yok. Ne yapmalı: `X-Branch` başlığıyla şubeyi seçin ya da anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde ya da sorgu şemaya uymazsa (`issues[]`), `transaction_date` takvimde yoksa (`reason`) ya da bağ tutarı belge birimine çevrilince 16 tam basamağı aşarsa (`reason` + `document_id`) döner.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Bağlanmak istenen belgelerden biri yok ya da görünmüyor.
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- DOCUMENT_NOT_PAYABLE (409) — Belgeye ödeme bağlanamaz. Ne yapmalı: Gövdedeki `blocked[]` listesindeki belgeleri istekten çıkarın ya da belgenin durumunu düzeltip yineleyin. Bu uçta: Gövdedeki `blocked[]` her engelli belgeyi ve nedenini listeler (ör. reddedilmiş, iptal edilmiş belge).
- IDEMPOTENCY_KEY_REUSED (409) — Tekrar anahtarı başka bir istekle kullanılmış. Ne yapmalı: Yeni bir istek için yeni bir tekrar anahtarı üretin; aynı isteği yinelemek için gövdeyi ilk istekle aynı gönderin. Bu uçta: Anahtar farklı içerikle, başka şubeden (`X-Branch`) ya da göremediğiniz bir kayıtta kullanılmış.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `party_id` | `string` | evet | — |
| `branch_id` | `string` | evet | — |
| `type` | `string` | evet | `COLLECTION` tahsilat (bakiyeyi azaltır), `PAYMENT` tediye (bakiyeyi artırır). Değerler: `COLLECTION`, `PAYMENT` |
| `method` | `string` | evet | Değerler: `CASH`, `CHECK`, `BILL` |
| `amount` | `string` | evet | Tutar, kendi biriminde, 2 ondalık. |
| `currency` | `string` | evet | — |
| `exchange_rate` | `string \| null` | evet | TRY dışı işlemde kur (en çok 6 ondalık). |
| `due_date` | `string \| null` | evet | — |
| `transaction_date` | `string` | evet | İşlem tarihi (YYYY-MM-DD). |
| `description` | `string \| null` | evet | — |
| `created_by` | `string \| null` | evet | — |
| `created_at` | `string` | evet | — |
| `documents` | `object[]` | evet | İşlemin bağlandığı belgeler. |
| `documents.document_id` | `string` | evet | — |
| `documents.amount` | `string` | evet | Belgeye bağlanan tutar, 2 ondalık. |
| `replayed` | `boolean` | evet | `true`: aynı `idempotency_key` ile önceki kayıt döndü, yeni kayıt açılmadı. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/transactions" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "COLLECTION",
    "method": "CASH",
    "amount": "100.00"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "type": "COLLECTION",
  "method": "CASH",
  "amount": "100.00",
  "currency": "TRY",
  "exchange_rate": "örnek",
  "due_date": "örnek",
  "transaction_date": "örnek",
  "description": "örnek",
  "created_by": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/parties/record-transaction/
