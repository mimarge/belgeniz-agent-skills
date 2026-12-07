# Etiketleri listele

`GET /v1/tags`

- İşlem kimliği: `getTags`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/tags/list/

Görünür etiketleri kullanım sayılarıyla döner.

Görünür küme firma geneli tanımlar ile etkin şubenin tanımlarıdır. Etkin şube belirsizse (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi) firma geneli tanımlar ile anahtarın yetkili olduğu bütün şubelerin tanımları görünür. Kullanım sayısı anahtarın görebildiği belgeleri sayar.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Etiketler. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `tags` | `object[]` | evet | Firma etiketleri önce, sonra ada göre. |
| `tags.id` | `string` | evet | — |
| `tags.name` | `string` | evet | — |
| `tags.color` | `string` | evet | `#RRGGBB`. |
| `tags.branch_id` | `string \| null` | evet | — |
| `tags.level` | `string` | evet | `company` = firma geneli tanım (bütün şubelerde görünür), `branch` = şubeye özel. Değerler: `company`, `branch` |
| `tags.editable` | `boolean` | evet | Anahtarın bu tanımı değiştirme ya da silme yetkisi var mı. |
| `tags.document_count` | `integer` | evet | Etiketin, anahtarın görebildiği belgelerdeki kullanım sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/tags" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "tags": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "color": "örnek",
      "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "level": "company",
      "editable": true,
      "document_count": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/tags/list/
