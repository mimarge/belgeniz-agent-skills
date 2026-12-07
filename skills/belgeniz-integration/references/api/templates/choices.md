# Şablon seçeneklerini listele

`GET /v1/view-templates/choices`

- İşlem kimliği: `getViewTemplatesChoices`
- Alan: Seriler ve şablonlar
- Kademe: Temel
- Gereken izin: `template:manage`, `template:manage_company`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/templates/choices/

Belge türü için seçilebilecek görünüm şablonlarını (şubenin ve firmanın etkin şablonları) ve varsayılanı döner.

Gönderimde şablon `templateId` ile seçilir; seçilmezse `effective_id` şablonu gömülür. Liste yalnız etkin şablonları içerir; aynı şablon iki kayıtta görünmez. Şablon defteri isteği reddederse yanıt onun kodunu taşır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `docType` | query | `string` | evet | — |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şablon seçenekleri, varsayılan şablon ve listelenen şube. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: sorgudaki `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Sorgudaki `branchId` firmada yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Bağlam denetiminden önce de dönebilir (servis bu kurulumda tanımlı değilse).

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | Şablon kimliği; gönderimde `templateId` olarak verilir. |
| `items.name` | `string` | evet | — |
| `items.docType` | `string` | evet | — |
| `items.scopeId` | `string \| null` | evet | — |
| `items.isDefault` | `boolean` | evet | Hiçbir şablon seçilmezse gönderimin gömeceği şablon bu mu (`effective_id` ile aynı). |
| `items.active` | `boolean` | evet | — |
| `items.currentVersion` | `integer` | evet | — |
| `items.sha256` | `string \| null` | evet | — |
| `items.sizeBytes` | `integer \| null` | evet | — |
| `items.versionCount` | `integer` | evet | — |
| `items.createdAt` | `string` | evet | — |
| `items.layer` | `string` | evet | Şablonun kaydı: şubenin mi, firmanın mı. Değerler: `branch`, `company` |
| `effective_id` | `string \| null` | evet | Şablon seçilmeden gönderilen belgeye gömülecek şablonun kimliği (önce şubenin, yoksa firmanın varsayılanı). Varsayılan tanımlı değilse ya da okunamazsa null; gönderim varsayılanı yine kendisi çözer. |
| `branch_id` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/view-templates/choices?docType=EFATURA" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "docType": "örnek",
      "scopeId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "isDefault": true,
      "active": true,
      "currentVersion": 1,
      "sha256": "örnek",
      "sizeBytes": 1,
      "versionCount": 1,
      "createdAt": "2026-12-01T09:00:00Z",
      "layer": "branch"
    }
  ],
  "effective_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
}
```

Sayfa: https://docs.belgeniz.com/api/templates/choices/
