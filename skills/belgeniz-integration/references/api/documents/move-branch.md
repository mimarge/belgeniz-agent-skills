# Belgeleri başka şubeye taşı

`POST /v1/documents/branch`

- İşlem kimliği: `postDocumentsBranch`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `document:move_branch`
- Ortam: Test ve canlı
- Sayfa: /api/documents/move-branch/

Belgeleri hedef şubeye ya da `target: "POOL"` ile ana şubeye (havuza) taşır (en çok 200 kimlik). Bağlı tahsilat ve tediyeler mümkünse belgelerle birlikte taşınır.

Taşıma hepsi-ya-hiçtir: kimliklerden biri bulunamazsa hiçbir belge taşınmaz. İzin her belgenin bulunduğu şubede denetlenir. Ana şubeye erişimi olmayan anahtar da belgeleri havuza bırakabilir. Zaten hedef şubedeki belgeler `unchanged` içinde döner; hiç belge taşınmadıysa (`moved: 0`) `transactions_moved` ve `transactions_kept` alanları yanıtta yer almaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |
| `target` | `string` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taşıma sonucu. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin. Bu uçta: Hedef şube firmada yok.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimliklerden biri bile bulunamazsa hiçbir belge taşınmaz.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yalnız hedef şube denetlenir; kaynak şubesi pasif belge taşınabilir.
- NO_MAIN_BRANCH (409) — Firmada ana şube yok. Ne yapmalı: Portalda bir şubeyi ana şube olarak işaretleyin ya da taşıma hedefi olarak belirli bir şube kimliği verin.
- TARGET_BRANCH_CAPABILITY_MISSING (409) — Hedef şubenin belge türü için yeteneği yok. Ne yapmalı: Portalda hedef şubenin belge türü yetkilerini düzenleyin ya da engellenen belgeleri listeden çıkarıp isteği yineleyin. Bu uçta: Gövdedeki `blocked` dizisi engellenen belgeleri tür ve yönüyle listeler.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `moved` | `integer` | evet | — |
| `unchanged` | `string[]` | evet | — |
| `target` | `object` | evet | — |
| `target.id` | `string` | evet | — |
| `target.name` | `string` | evet | — |
| `pool` | `boolean` | evet | Hedef ana şube ise (`target: "POOL"` ya da ana şubenin kimliği) true. |
| `transactions_moved` | `string[]` | hayır | Belgelerle birlikte taşınan tahsilat/tediye kimlikleri; hiç belge taşınmadıysa yok. |
| `transactions_kept` | `object[]` | hayır | Yerinde bırakılan tahsilat/tediyeler ve gerekçesi; hiç belge taşınmadıysa yok. |
| `transactions_kept.id` | `string` | evet | — |
| `transactions_kept.reason` | `string` | evet | Değerler: `SPLIT_LINKS`, `OTHER_BRANCH` |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/branch" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ],
    "target": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "moved": 1,
  "unchanged": [
    "örnek"
  ],
  "target": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "name": "örnek"
  },
  "pool": true,
  "transactions_moved": [
    "örnek"
  ],
  "transactions_kept": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "reason": "SPLIT_LINKS"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/move-branch/
