# Yönlendirme kuralı oluştur

`POST /v1/routing-rules`

- İşlem kimliği: `postRoutingRules`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/create-routing-rule/

Gelen belgeleri koşula göre bir şubeye yönlendiren kural oluşturur.

Kural yalnız bundan sonra gelen belgelere uygulanır. Gövde hatası hedef şube hatasından önce bildirilir. Kural kümesi firma düzlemindedir: `X-Branch` başlığı listeyi ya da kuralı daraltmaz. Anahtar bütün şubelere erişmiyorsa yalnız erişebildiği şubeleri hedefleyen kuralları oluşturabilir, değiştirebilir ve silebilir; erişemediği şube olmayan şube gibi 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | evet | Kural adı; baştaki ve sondaki boşluk kırpılır, en fazla 120 karakter, tek satır (denetim karakteri içeremez), firma içinde büyük/küçük harfe duyarsız tekil. |
| `priority` | `integer` | evet | 0–9999 arası tam sayı; küçük değer önce değerlendirilir. |
| `targetBranchId` | `string` | evet | Eşleşen belgenin yönlendirileceği etkin şubenin kimliği. |
| `enabled` | `boolean` | hayır | Verilmezse `true`. |
| `condition` | `object` | evet | Koşul ağacı: `{all:[…]}`, `{any:[…]}` grupları ya da tek karşılaştırma. Derinlik, düğüm, grup genişliği ve değer uzunluğu sınırları kural alanları ucunun `limits` alanındadır. |
| `condition.all` | `any[]` | hayır | Bütün alt koşullar sağlanmalı (VE). |
| `condition.any` | `any[]` | hayır | En az bir alt koşul sağlanmalı (VEYA). |
| `condition.field` | `string ("note")` | hayır | — |
| `condition.op` | `string ("contains")` | hayır | — |
| `condition.value` | `string` | hayır | Karşılaştırılan değer (en fazla 256 karakter; büyük/küçük harf ve Türkçe I/ı/İ/i ayrımı önemsenmez). |
| `condition.min` | `string \| null` | hayır | Alt sınır (dahil); `null` = sınırsız. |
| `condition.max` | `string \| null` | hayır | Üst sınır (dahil); `null` = sınırsız. İki uçtan en az biri verilmelidir. |
| `condition.scheme` | `string` | hayır | Taraf kimlik şeması (ör. `MUSTERINO`). |
| `condition.part` | `string` | hayır | Değerler: `id`, `documentType`, `documentTypeCode` |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Oluşturulan kural. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `name` boş, çok uzun ya da denetim karakteri içeriyor; `priority`, `targetBranchId` ya da `enabled` geçersiz. `reason` nedeni yazar.
- INVALID_CONDITION (400) — Kural koşulu geçersiz. Ne yapmalı: Koşulu `issues` listesine göre düzeltin; geçerli alanları, işleçleri ve sınırları kural alanları ucundan okuyun. Bu uçta: Gövdede `reason` yok; `issues[{path, message}]` her sorunun ağaçtaki yerini (ör. `$.all[1].field`) yazar.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin. Bu uçta: `targetBranchId` bu firmada bir şube değil (geçerli bir kimlik olmaması da dahil) ya da anahtarın erişebildiği şubeler arasında değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube (`targetBranchId`) pasif; pasif şubeye yönlendirme kuralı yazılamaz. İsteğin etkin şubesi bu uçta denetlenmez.
- RULE_NAME_TAKEN (409) — Kural adı kullanımda. Ne yapmalı: Kurala başka bir ad verin ya da var olan kuralı güncelleyin. Bu uçta: Firmada aynı adda bir kural var. Karşılaştırma kırpılmış adla ve büyük/küçük harfe DUYARSIZ yapılır: "Kural" ile "kural" aynı ad sayılır ve 409 döner. Güncellemede kuralın kendi adının yalnız harf düzeltmesi ("Kural" → "KURAL") çakışma sayılmaz.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Kuralın kimliği. |
| `name` | `string` | evet | — |
| `priority` | `integer` | evet | Küçük değer önce değerlendirilir; eşitlikte önce oluşturulan kural önce gelir. |
| `condition` | `object` | evet | Koşul ağacı: `{all:[…]}`, `{any:[…]}` grupları ya da tek karşılaştırma. Derinlik, düğüm, grup genişliği ve değer uzunluğu sınırları kural alanları ucunun `limits` alanındadır. |
| `condition.all` | `any[]` | hayır | Bütün alt koşullar sağlanmalı (VE). |
| `condition.any` | `any[]` | hayır | En az bir alt koşul sağlanmalı (VEYA). |
| `condition.field` | `string ("note")` | hayır | — |
| `condition.op` | `string ("contains")` | hayır | — |
| `condition.value` | `string` | hayır | Karşılaştırılan değer (en fazla 256 karakter; büyük/küçük harf ve Türkçe I/ı/İ/i ayrımı önemsenmez). |
| `condition.min` | `string \| null` | hayır | Alt sınır (dahil); `null` = sınırsız. |
| `condition.max` | `string \| null` | hayır | Üst sınır (dahil); `null` = sınırsız. İki uçtan en az biri verilmelidir. |
| `condition.scheme` | `string` | hayır | Taraf kimlik şeması (ör. `MUSTERINO`). |
| `condition.part` | `string` | hayır | Değerler: `id`, `documentType`, `documentTypeCode` |
| `targetBranchId` | `string` | evet | — |
| `targetBranchName` | `string \| null` | evet | — |
| `enabled` | `boolean` | evet | — |
| `createdAt` | `string` | evet | ISO 8601 zaman damgası. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/routing-rules" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "örnek",
    "priority": 1,
    "targetBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "condition": {
      "all": [
        "örnek"
      ]
    }
  }'
```

## Örnek yanıt

`HTTP 201`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "name": "örnek",
  "priority": 1,
  "condition": {
    "all": [
      "örnek"
    ]
  },
  "targetBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "targetBranchName": "örnek",
  "enabled": true,
  "createdAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/create-routing-rule/
