# Klasörleri listele

`GET /v1/folders`

- İşlem kimliği: `getFolders`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/folders/list/

Görünür klasörleri belge sayılarıyla düz liste olarak döner.

Görünür küme firma geneli tanımlar ile etkin şubenin tanımlarıdır. Etkin şube belirsizse (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi) firma geneli tanımlar ile anahtarın yetkili olduğu bütün şubelerin tanımları görünür. Belge sayısı anahtarın görebildiği belgeleri sayar.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Klasörler. |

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
| `folders` | `object[]` | evet | Düz liste; ağacı `parent_id` ile kurun. Firma klasörleri önce gelir. |
| `folders.id` | `string` | evet | — |
| `folders.name` | `string` | evet | — |
| `folders.parent_id` | `string \| null` | evet | Üst klasör; kökte null. |
| `folders.display_order` | `integer` | evet | — |
| `folders.branch_id` | `string \| null` | evet | Şube klasöründe şube kimliği; firma klasöründe null. |
| `folders.level` | `string` | evet | `company` = firma geneli tanım (bütün şubelerde görünür), `branch` = şubeye özel. Değerler: `company`, `branch` |
| `folders.editable` | `boolean` | evet | Anahtarın bu tanımı değiştirme ya da silme yetkisi var mı. |
| `folders.document_count` | `integer` | evet | Klasördeki, anahtarın görebildiği belge sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/folders" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "folders": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "parent_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "display_order": 1,
      "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "level": "company",
      "editable": true,
      "document_count": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/folders/list/
