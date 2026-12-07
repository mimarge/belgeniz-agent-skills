# Cariye adres ekle

`POST /v1/parties/{id}/addresses`

- İşlem kimliği: `postPartiesByIdAddresses`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/parties/add-address/

Carinin adres listesine adres ekler; aynı adres varsa eklemez.

En az sokak, il ya da ilçe gerekir. Kapsamsız istek şube listesine yazar; yeni açılan carinin şube listesi olmadığından bu 409 `LIST_NOT_OWNED` verir — ana listeye `scope=company` ile ekleyin. `origin=document` (belgeden gelen adres) şube listesi yoksa adresi ana listeye ekler; aynı adres varsa 200 ile var olanı döner. Kapsam verilmeyen yazım ŞUBE katmanına gider (etkin şubenin kendi değerleri); carinin ana kaydına yazmak için `scope=company` ve anahtarda `company:manage` gerekir. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (listede `id`, UUID). |
| `scope` | query | `string` | hayır | — |
| `origin` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `street_name` | `string \| null` | hayır | — |
| `building_name` | `string \| null` | hayır | — |
| `building_number` | `string \| null` | hayır | — |
| `room` | `string \| null` | hayır | — |
| `city_subdivision` | `string \| null` | hayır | — |
| `city` | `string \| null` | hayır | — |
| `postal_zone` | `string \| null` | hayır | — |
| `country` | `string \| null` | hayır | — |
| `is_default` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | `origin=document`: aynı adres ana listede zaten var. |
| 201 | Adres eklendi (`list: master` = ana listeye eklendi). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- ADDRESS_EXISTS (409) — Aynı adres zaten kayıtlı. Ne yapmalı: Var olan adresi kullanın ya da adresin en az bir alanını farklılaştırıp isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi (etkin şube) pasif; pasif şubede yalnız okuma yapılabilir.
- BRANCH_LIST_ACTIVE (409) — Liste şubenin kendi listesi. Ne yapmalı: Satırı şube kapsamından yazın ya da şubeyi portalda yeniden firma listesine bağlayın. Bu uçta: Tek etkin şubeli firmada şube kendi adres listesini kurmuşsa ana listeye yazım o şubede görünmez; şube kapsamından yazın.
- LIST_NOT_OWNED (409) — Şubenin kendi listesi yok. Ne yapmalı: Satırı firma geneli kapsamla ana listeye yazın ya da önce portalda şubenin kendi listesini oluşturun. Bu uçta: Şube kapsamındaki (kapsamsız) yazım şubenin kendi adres listesine gider; şube listeyi firma kaydından devralıyorsa liste yoktur. Yeni açılan carinin şube listesi yoktur: adresi `scope=company` ile ana listeye ekleyin ya da belgeden geliyorsanız `origin=document` verin.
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
| `created` | `boolean (false)` | evet | — |
| `list` | `string ("master")` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/addresses" \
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
  "created": false,
  "list": "master"
}
```

Sayfa: https://docs.belgeniz.com/api/parties/add-address/
