# Taslak değişiklik geçmişi

`GET /v1/edocuments/drafts/{id}/changes`

- İşlem kimliği: `getEdocumentsDraftsByIdChanges`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/changes/

Taslağın alan düzeyindeki değişiklik geçmişini sıra numarasıyla, imleçle sayfalayarak döner (varsayılan 100, en çok 500).

Sonraki sayfa için yanıttaki `nextCursor` değerini `cursor` sorgusuyla verin; son sayfada `nextCursor` null.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Taslağın kimliği (UUID). |
| `limit` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Değişiklik sayfası. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- DRAFT_NOT_FOUND (404) — Taslak bulunamadı. Ne yapmalı: Taslak kimliğini taslak listesinden alın ve doğru şubeyi seçin. Bu uçta: Taslak anahtarın erişebildiği başka bir şubedeyse 409 döner.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Taslak var, ancak anahtarın bu belge türünü görme izni yok.
- DRAFT_OTHER_BRANCH (409) — Taslak başka bir şubede. Ne yapmalı: İsteği yanıttaki şube kimliğiyle (`X-Branch` başlığı ya da `branchId`) yineleyin. Bu uçta: Taslağın şubesi yanıt gövdesindeki `branchId` alanında yazar.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `data` | `object` | evet | — |
| `data.changes` | `object[]` | evet | — |
| `data.changes.seq` | `integer` | evet | — |
| `data.changes.at` | `string` | evet | — |
| `data.changes.actorId` | `string` | evet | — |
| `data.changes.source` | `string` | evet | Değerler: `PORTAL`, `API`, `IMPORT` |
| `data.changes.path` | `string` | evet | Değişen alanın yolu (ör. `lines[2].price`). |
| `data.changes.oldValue` | `any` | evet | Önceki değer (JSON ya da null). |
| `data.changes.newValue` | `any` | evet | Yeni değer (JSON ya da null). |
| `data.changes.batchId` | `string` | evet | Aynı kayıtta birlikte yazılan değişikliklerin ortak kimliği. |
| `data.nextCursor` | `integer \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/edocuments/drafts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/changes" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "data": {
    "changes": [
      {
        "seq": 1,
        "at": "örnek",
        "actorId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "source": "PORTAL",
        "path": "örnek",
        "oldValue": "örnek",
        "newValue": "örnek",
        "batchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
      }
    ],
    "nextCursor": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/changes/
