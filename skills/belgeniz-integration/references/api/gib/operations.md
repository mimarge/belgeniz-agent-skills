# GİB hesap işlemlerini listele

`POST /v1/account/list`

- İşlem kimliği: `postAccountList`
- Alan: GİB hesabı
- Kademe: Gelişmiş
- Gereken izin: `alias:view`
- Ortam: Test ve canlı
- Sayfa: /api/gib/operations/

Şubenin GİB etiket açma ve kapatma işlemlerini durumları, GİB yanıtları ve etkilenen etiketlerle listeler.

Varsayılan olarak yalnız etkin şubenin işlemleri döner. `branchScope: all` firmanın bütün şubelerini listeler; bu seçenek yalnız bütün şubelere erişimi olan anahtarla kullanılabilir, kısıtlı anahtar 403 alır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `branchId` | `string` | hayır | Listelenecek şube; verilmezse etkin şube (X-Branch, varsayılan ya da tek şube). |
| `branchScope` | `string` | hayır | `all`: firmanın bütün şubeleri — yalnız bütün şubelere erişimi olan anahtarla; varsayılan `active`. Değerler: `active`, `all` |
| `tenantVkn` | `string` | hayır | Firma VKN'si; verilirse anahtarın firmasıyla aynı olmalı. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Hesap işlemleri. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Anahtarın birden çok şubesi var ve şube belirtilmedi.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: `tenantVkn` ya da `branchId` anahtarın erişemediği firmaya veya şubeye ait, ya da `branchScope: all` bütün şubelere erişimi olmayan anahtarla istendi.
- CONTEXT (404) — Şube ya da etiket bulunamadı. Ne yapmalı: Şube kimliğini ya da etiketi portaldaki şube bilgilerinden alıp isteği yineleyin. Bu uçta: `branchId` geçerli bir şube kimliği değil ya da şube yok.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt deposu geçici olarak erişilemez; kısa süre sonra yeniden deneyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `operations` | `object[]` | evet | Yeniden eskiye; sayfalama yoktur. |
| `operations.id` | `string` | evet | — |
| `operations.operation` | `string` | evet | İşlem türü (açılış, kapatma…). |
| `operations.status` | `string` | evet | İşlem durumu. |
| `operations.vknTckn` | `string` | evet | — |
| `operations.userOptionCode` | `integer` | evet | GİB hizmet kodu (ör. e-Fatura 1/2, e-İrsaliye 51/52). |
| `operations.gibResponseCode` | `integer \| null` | evet | GİB yanıt kodu; yoksa null. |
| `operations.gibResponseDesc` | `string \| null` | evet | GİB yanıt açıklaması ya da ret nedeni; yoksa null. |
| `operations.registeredAt` | `string \| null` | evet | Sicile yansıma zamanı; yansımadıysa null. |
| `operations.createdAt` | `string` | evet | — |
| `operations.aliases` | `object[]` | evet | İşlemin etkilediği etiketler. |
| `operations.aliases.roleCode` | `string` | evet | GİB rol kodu (GB ya da PK). |
| `operations.aliases.alias` | `string \| null` | evet | Etiket; işlem etiketsizse null. |
| `operations.aliases.resultCode` | `integer \| null` | evet | GİB etiket düzeyi sonuç kodu; yoksa null. |
| `operations.aliases.aliasStatus` | `string \| null` | evet | Etiketin işlem durumu; yoksa null. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/account/list" \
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
  "operations": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "operation": "örnek",
      "status": "örnek",
      "vknTckn": "örnek",
      "userOptionCode": 1,
      "gibResponseCode": 1,
      "gibResponseDesc": "örnek",
      "registeredAt": "2026-12-01T09:00:00Z",
      "createdAt": "2026-12-01T09:00:00Z",
      "aliases": [
        {}
      ]
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/gib/operations/
