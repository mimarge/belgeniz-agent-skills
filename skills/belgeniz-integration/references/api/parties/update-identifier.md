# Cari tanımlayıcısını güncelle

`PATCH /v1/party-identifiers/{id}`

- İşlem kimliği: `patchPartyIdentifiersById`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/parties/update-identifier/

Tanımlayıcının anahtarını, değerini ya da belgeye yansıma işaretini günceller.

Şube kapsamında devralınan ana satırı değiştirmek için aynı anahtarla tanımlayıcı yazın (şube ezmesi). Kapsam verilmeyen yazım ŞUBE katmanına gider (etkin şubenin kendi değerleri); carinin ana kaydına yazmak için `scope=company` ve anahtarda `company:manage` gerekir. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Tanımlayıcı kimliği (cari detayında `identifiers[].id`). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `scheme` | `string` | hayır | — |
| `value` | `string` | hayır | — |
| `apply_to_documents` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncellendi. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- IDENTIFIER_NOT_DOCUMENT_ELIGIBLE (400) — Tanımlayıcı belgeye yansıtılamaz. Ne yapmalı: Belgeye yansıma işaretini kapalı bırakın ya da belgelerin kabul ettiği bir anahtar kullanın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- LAYER_FORBIDDEN (403) — Kayıt başka bir katmana ait. Ne yapmalı: Satırı ait olduğu kapsamdan düzenleyin. Bu uçta: Satır başka bir katmana ait (ör. şube kapsamından ana listedeki satır); satırı ait olduğu kapsamdan (`scope`) düzenleyin.
- IDENTIFIER_NOT_FOUND (404) — Cari tanımlayıcısı bulunamadı. Ne yapmalı: Tanımlayıcı kimliğini carinin ayrıntısındaki tanımlayıcı listesinden alıp isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi (etkin şube) pasif; pasif şubede yalnız okuma yapılabilir.
- IDENTIFIER_SCHEME_EXISTS (409) — Bu anahtarla tanımlayıcı zaten var. Ne yapmalı: Var olan tanımlayıcıyı güncelleyin ya da farklı bir anahtar seçin.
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
| `scheme` | `string` | evet | — |
| `value` | `string` | evet | — |
| `apply_to_documents` | `boolean` | evet | — |
| `document_eligible` | `boolean` | evet | — |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/party-identifiers/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "scheme": "örnek",
  "value": "örnek",
  "apply_to_documents": true,
  "document_eligible": true
}
```

Sayfa: https://docs.belgeniz.com/api/parties/update-identifier/
