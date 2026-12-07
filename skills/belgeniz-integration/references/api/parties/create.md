# Cari aç

`POST /v1/parties`

- İşlem kimliği: `postParties`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/parties/create/

VKN/TCKN ve unvanla yeni cari açar; aynı kimlikli cari varsa yenisini açmaz.

Kimlik başına tek cari vardır: görebildiğiniz bir cari aynı kimliği taşıyorsa 409 `PARTY_EXISTS` ve `party_id` döner; şube bazlı ayrımda görünmeyen bir cari varsa o cari bu şubeyle ilişkilendirilir ve 200 (`linked: true`) döner. Vergi dairesi, e-posta ve telefon yazım kapsamının katmanına yazılır; verilen adres ana listeye varsayılan adres olarak eklenir. `preferred_einvoice_profile` (TEMELFATURA, TICARIFATURA, IHRACAT, YOLCUBERABERFATURA, OZELFATURA; boş ya da null = Otomatik) yalnız `scope=company` ile yazılır. Kapsam verilmeyen yazım ŞUBE katmanına gider (etkin şubenin kendi değerleri); carinin ana kaydına yazmak için `scope=company` ve anahtarda `company:manage` gerekir. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `identity` | `string` | evet | — |
| `name` | `string` | evet | — |
| `tax_office` | `string \| null` | hayır | — |
| `email` | `string \| null` | hayır | — |
| `phone` | `string \| null` | hayır | — |
| `address` | `object \| null` | hayır | — |
| `address.street_name` | `string \| null` | hayır | — |
| `address.building_name` | `string \| null` | hayır | — |
| `address.building_number` | `string \| null` | hayır | — |
| `address.room` | `string \| null` | hayır | — |
| `address.city_subdivision` | `string \| null` | hayır | — |
| `address.city` | `string \| null` | hayır | — |
| `address.postal_zone` | `string \| null` | hayır | — |
| `address.country` | `string \| null` | hayır | — |
| `preferred_einvoice_profile` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Var olan cari bu şubeyle ilişkilendirildi. |
| 201 | Cari açıldı. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- IDENTITY_INVALID (400) — Kimlik numarası geçersiz. Ne yapmalı: Kimlik numarasını denetleyip isteği yineleyin. Bu uçta: Kimlik sağlaması kapsam denetiminden önce yapılır.
- PREFERRED_PROFILE_MASTER_ONLY (400) — Varsayılan profil carinin ana kaydına aittir. Ne yapmalı: Profili firma geneli kapsamla ve firma yönetimi yetkili bir anahtarla yazın. Bu uçta: `preferred_einvoice_profile` carinin ana kaydına aittir: `scope=company` ve anahtarda `company:manage` ile yazın (kapsamsız yazım şube katmanıdır).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi (etkin şube) pasif; pasif şubede yalnız okuma yapılabilir.
- PARTY_EXISTS (409) — Bu kimlikle cari zaten var. Ne yapmalı: Yanıttaki cari kimliğiyle var olan cariyi kullanın ya da güncelleyin. Bu uçta: Gövdedeki `party_id` mevcut carinin kimliğidir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `party_id` | `string` | evet | — |
| `created` | `boolean (false)` | evet | — |
| `linked` | `boolean (true)` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/parties" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "identity": "örnek",
    "name": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "created": false,
  "linked": true
}
```

Sayfa: https://docs.belgeniz.com/api/parties/create/
