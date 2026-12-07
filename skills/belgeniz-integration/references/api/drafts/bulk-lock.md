# Taslakları toplu kilitle

`POST /v1/edocuments/drafts/bulk-lock`

- İşlem kimliği: `postEdocumentsDraftsBulkLock`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `draft:lock`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/bulk-lock/

Taslakları toplu kilitler ya da kilidini kaldırır (`lock: true | false`, en çok 500 kimlik).

Kısmi başarı: yanıt her zaman 200; değişen, zaten istenen durumda olan ve atlanan kimlikler ayrı listelerde döner. Kapsam `X-Branch` başlığından bağımsızdır: anahtarın bütün şubelerindeki kayıtlar işlenir. Bulunamayan (bozuk kimlik dahil) ya da şubesi pasif kayıt atlanır; nedeni `skipped[].code` alanındadır. Anahtarda taslağın belge ailesi için taslak izni yoksa kayıt yine atlanır (izin reddi kodu).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |
| `lock` | `boolean` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Değişen, değişmeyen ve atlanan taslaklar. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi pasif; pasif şubedeki kayıtlar ise `skipped` içinde döner.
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
| `changed` | `string[]` | evet | — |
| `unchanged` | `string[]` | evet | — |
| `skipped` | `object[]` | evet | — |
| `skipped.id` | `string` | evet | — |
| `skipped.code` | `string` | evet | Atlanma kodu; sıra enum ile aynıdır: kayıt bulunamadı (bozuk kimlik dahil), anahtarda taslağın belge ailesi için taslak izni yok, kaydın şubesi pasif. Değerler: `NOT_FOUND`, `PERMISSION_DENIED`, `BRANCH_INACTIVE` |
| `skipped.reason` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/edocuments/drafts/bulk-lock" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "örnek"
    ],
    "lock": true
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "changed": [
    "örnek"
  ],
  "unchanged": [
    "örnek"
  ],
  "skipped": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "code": "NOT_FOUND",
      "reason": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/bulk-lock/
