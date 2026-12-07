# Şubeleri listele

`GET /v1/branches`

- İşlem kimliği: `getBranches`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branches/list/

Anahtarın erişebildiği şubeleri, varsayılan şube işaretini ve firmanın aktif şube sayısını döner.

Pasif şubeler de listelenir (`status`); pasif şubede yalnız okuma yapılabilir. Başka bir şubede çalışmak için isteğe `X-Branch` başlığıyla şube kimliğini verin. Hiçbir şubeye bağlı olmayan anahtar bu uca başlıksız istekte 200 ve boş `branches` listesi alır; `X-Branch` başlığı gönderirse 403 `APIKEY_NO_BRANCH` döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şube listesi. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `tenantActiveBranchCount` | `integer` | evet | Firmanın aktif şube sayısı (anahtarın göremediği şubeler dahil). |
| `branches` | `object[]` | evet | Anahtarın erişebildiği şubeler; ana şube önce, sonra ada göre. |
| `branches.id` | `string` | evet | Şube kimliği; `X-Branch` başlığında ve yol parametrelerinde kullanılır. |
| `branches.name` | `string` | evet | — |
| `branches.isMain` | `boolean` | evet | Firmanın ana şubesi mi. |
| `branches.isDefault` | `boolean` | evet | Anahtarın varsayılan şubesi mi (şube belirtilmeyen istek bu şubede çalışır). |
| `branches.status` | `string` | evet | Pasif şubede yalnız okuma yapılabilir. Değerler: `active`, `inactive` |
| `branches.titleSuffix` | `string \| null` | evet | Şube ünvan eki; belgede gönderen adı "<ünvan> - <ek>" olur. Yoksa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "tenantActiveBranchCount": 1,
  "branches": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "isMain": true,
      "isDefault": true,
      "status": "active",
      "titleSuffix": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/list/
