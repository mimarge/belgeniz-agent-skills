# Yönlendirme kuralını güncelle

`PATCH /v1/routing-rules/{id}`

- İşlem kimliği: `patchRoutingRulesById`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/update-routing-rule/

Kuralın adını, önceliğini, hedef şubesini, etkinliğini ya da koşulunu değiştirir.

Yalnız gönderilen alanlar değişir; `condition` gönderilirse ağacın tamamı değişir. Boş gövde de geçerlidir: kural değişmeden 200 döner ve denetim izine değişikliksiz bir güncelleme satırı yazılır. Gövde hatası kimlik hatasından önce bildirilir: hem gövdesi hem kimliği hatalı istek gövde hatası alır. Anahtar bütün şubelere erişmiyorsa yalnız erişebildiği şubeleri hedefleyen kuralları oluşturabilir, değiştirebilir ve silebilir; erişemediği şube olmayan şube gibi 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kuralın kimliği (kural listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | Kural adı; baştaki ve sondaki boşluk kırpılır, en fazla 120 karakter, tek satır (denetim karakteri içeremez), firma içinde büyük/küçük harfe duyarsız tekil. |
| `priority` | `integer` | hayır | 0–9999 arası tam sayı; küçük değer önce değerlendirilir. |
| `targetBranchId` | `string` | hayır | Eşleşen belgenin yönlendirileceği etkin şubenin kimliği. |
| `enabled` | `boolean` | hayır | — |
| `condition` | `object` | hayır | Gönderilirse koşul ağacı TAMAMEN değişir (kısmi ağaç güncellemesi yok). |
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
| 200 | Güncel kural. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: Gönderilen `name` boş, çok uzun ya da denetim karakteri içeriyor; `priority`, `enabled` ya da `targetBranchId` geçersiz.
- INVALID_CONDITION (400) — Kural koşulu geçersiz. Ne yapmalı: Koşulu `issues` listesine göre düzeltin; geçerli alanları, işleçleri ve sınırları kural alanları ucundan okuyun. Bu uçta: Gövdede `reason` yok; `issues[{path, message}]` her sorunun ağaçtaki yerini (ör. `$.all[1].field`) yazar.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin. Bu uçta: `targetBranchId` bu firmada bir şube değil (geçerli bir kimlik olmaması da dahil) ya da anahtarın erişebildiği şubeler arasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir kural yok, kimlik geçerli değil ya da kural anahtarın erişemediği bir şubeyi hedefliyor.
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
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/routing-rules/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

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

Sayfa: https://docs.belgeniz.com/api/branches/update-routing-rule/
