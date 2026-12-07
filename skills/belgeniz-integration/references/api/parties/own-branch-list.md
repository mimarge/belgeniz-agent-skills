# Şube listesini oluştur

`POST /v1/parties/{id}/branch-lists/{list}`

- İşlem kimliği: `postPartiesByIdBranchListsByList`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/parties/own-branch-list/

Şubenin carinin adres ya da kişi listesini firma listesinden kopyalayarak kendi listesini kurar.

Yalnız şube kapsamından (kapsamsız ya da `scope=branch`) çağrılır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `list` | path | `string` | evet | Liste: `addresses` (adresler) ya da `contacts` (kişiler). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Liste kuruldu (`copied` = kopyalanan satır). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- BRANCH_SCOPE_REQUIRED (400) — İşlem şube kapsamı istiyor. Ne yapmalı: `scope` parametresini kaldırın ya da `scope=branch` verin; birden çok şubeli anahtarda şubeyi `X-Branch` başlığıyla seçin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi pasif; pasif şubede yalnız okuma yapılabilir.
- LIST_ALREADY_OWNED (409) — Şube listesi zaten var. Ne yapmalı: Satırları şube kapsamından doğrudan düzenleyin; firma listesine dönmek için listeyi silin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ok` | `boolean (true)` | evet | — |
| `copied` | `integer` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/branch-lists/addresses" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 201`

```json
{
  "ok": true,
  "copied": 1
}
```

Sayfa: https://docs.belgeniz.com/api/parties/own-branch-list/
