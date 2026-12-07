# Yönlendirme kuralını önizle

`POST /v1/routing-rules/preview`

- İşlem kimliği: `postRoutingRulesPreview`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/preview-routing-rule/

Kaydedilmemiş bir kuralın son 90 günde hangi gelen belgeleri yakalayacağını gösterir; hiçbir şey yazmaz.

Kaydetmeyle aynı doğrulama ve aynı motor kullanılır; önce gelen kuralların yakaladığı belgeler ayrıca sayılır. Anahtarın erişemediği şubelerde eşleşen belgeler yalnız `matched.hidden` sayısına girer; kimlik, numara ya da gönderen dönmez. Bütün şubelere erişen anahtar her belgeyi görür.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | İsteğe bağlı; önizleme kaydetmez. |
| `priority` | `integer` | evet | 0–9999 arası tam sayı; küçük değer önce değerlendirilir. |
| `targetBranchId` | `string` | evet | Eşleşen belgenin yönlendirileceği etkin şubenin kimliği. |
| `enabled` | `boolean` | hayır | — |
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
| `ruleId` | `string \| null` | hayır | Düzenlenen kuralın kimliği: zincirde kuralın kayıtlı hâlinin yerine geçer. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Önizleme sonucu. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `name` çok uzun ya da denetim karakteri içeriyor; `priority`, `targetBranchId`, `enabled` ya da `ruleId` geçersiz. `reason` nedeni yazar.
- INVALID_CONDITION (400) — Kural koşulu geçersiz. Ne yapmalı: Koşulu `issues` listesine göre düzeltin; geçerli alanları, işleçleri ve sınırları kural alanları ucundan okuyun. Bu uçta: Gövdede `reason` yok; `issues[{path, message}]` her sorunun ağaçtaki yerini (ör. `$.all[1].field`) yazar.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin. Bu uçta: `targetBranchId` bu firmada bir şube değil (geçerli bir kimlik olmaması da dahil) ya da anahtarın erişebildiği şubeler arasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `ruleId` ile verilen kural bu firmada yok ya da anahtarın erişemediği bir şubeyi hedefliyor.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube (`targetBranchId`) pasif; pasif şubeye yönlendirme kuralı yazılamaz. İsteğin etkin şubesi bu uçta denetlenmez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `windowDays` | `integer` | evet | Geriye dönük pencere (90 gün). |
| `scanLimit` | `integer` | evet | En fazla taranan belge (2000). |
| `listLimit` | `integer` | evet | En fazla listelenen belge (200). |
| `target` | `object` | evet | — |
| `target.id` | `string` | evet | — |
| `target.name` | `string` | evet | — |
| `scanned` | `integer` | evet | — |
| `truncated` | `boolean` | evet | Pencerede tarama sınırından fazla belge var; en yeniler tarandı. |
| `unreadable` | `integer` | evet | Saklanan içeriği okunamadığı için değerlendirilemeyen belge sayısı. |
| `matched` | `object` | evet | — |
| `matched.total` | `integer` | evet | — |
| `matched.visible` | `integer` | evet | — |
| `matched.hidden` | `integer` | evet | Anahtarın erişemediği şubelerde eşleşen belge sayısı; bu belgelerin kimliği dönmez. |
| `matched.alreadyInTarget` | `integer` | evet | — |
| `matched.shadowed` | `integer` | evet | Önce gelen bir kuralın zaten yakaladığı belge sayısı. |
| `matched.shadowedSameTarget` | `integer` | evet | `shadowed` içinden, önce gelen kuralın da aynı şubeye gönderdiği belge sayısı. |
| `documents` | `object[]` | evet | Yalnız erişilebilir şubelerdeki eşleşen belgeler. |
| `documents.id` | `string` | evet | — |
| `documents.documentNumber` | `string \| null` | evet | — |
| `documents.issueDate` | `string \| null` | evet | YYYY-MM-DD. |
| `documents.type` | `string` | evet | — |
| `documents.senderTitle` | `string \| null` | evet | — |
| `documents.senderTaxId` | `string \| null` | evet | — |
| `documents.currentBranchId` | `string` | evet | — |
| `documents.currentBranchName` | `string \| null` | evet | — |
| `documents.alreadyInTarget` | `boolean` | evet | — |
| `documents.shadowedBy` | `object \| null` | evet | Belgeyi önce yakalayan kural; `null` = bu kural yakalardı. |
| `documents.shadowedBy.ruleId` | `string` | hayır | — |
| `documents.shadowedBy.ruleName` | `string` | hayır | — |
| `documents.shadowedBy.targetBranchName` | `string \| null` | hayır | — |
| `documents.shadowedBy.sameTarget` | `boolean` | hayır | — |
| `listTruncated` | `boolean` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/routing-rules/preview" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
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

`HTTP 200`

```json
{
  "windowDays": 1,
  "scanLimit": 1,
  "listLimit": 1,
  "target": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "name": "örnek"
  },
  "scanned": 1,
  "truncated": true,
  "unreadable": 1,
  "matched": {
    "total": 1,
    "visible": 1,
    "hidden": 1,
    "alreadyInTarget": 1,
    "shadowed": 1,
    "shadowedSameTarget": 1
  },
  "documents": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "documentNumber": "örnek",
      "issueDate": "örnek",
      "type": "örnek",
      "senderTitle": "örnek",
      "senderTaxId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "currentBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "currentBranchName": "örnek",
      "alreadyInTarget": true,
      "shadowedBy": {
        "ruleId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "ruleName": "örnek",
        "targetBranchName": "örnek",
        "sameTarget": true
      }
    }
  ],
  "listTruncated": true
}
```

Sayfa: https://docs.belgeniz.com/api/branches/preview-routing-rule/
