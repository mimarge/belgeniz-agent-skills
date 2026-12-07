# Bağlantıları toplu iptal et

`POST /v1/share-links/revoke`

- İşlem kimliği: `postShareLinksRevoke`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/link-bulk-revoke/

En çok 100 paylaşım bağlantısını tek istekte iptal eder; karar her bağlantı için ayrı verilir.

Yinelenen kimlikler birleştirilir. Bulunamayan ya da yönetilemeyen bağlantılar isteği düşürmez, `refused` listesinde döner. Etkin şube pasif olsa da iptal yapılır. Anahtarda `share:manage` izni varsa anahtar, görebildiği bütün bağlantıları (kullanıcıların açtıkları dahil) yönetir; anahtarın açtığı bağlantıda `requestedBy` null döner. Anahtarın göremediği bağlantı 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlantı başına sonuç. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `revoked` | `string[]` | evet | Bu istekle iptal edilen bağlantılar. |
| `alreadyRevoked` | `string[]` | evet | Zaten iptal edilmiş bağlantılar. |
| `refused` | `object[]` | evet | İptal edilemeyenler ve nedeni: bulunamadı (ya da görülemiyor) veya yönetme yetkisi yok. |
| `refused.id` | `string` | evet | — |
| `refused.error` | `string` | evet | Değerler: `SHARE_NOT_FOUND`, `SHARE_LINK_MANAGE_DENIED` |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/share-links/revoke" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "revoked": [
    "örnek"
  ],
  "alreadyRevoked": [
    "örnek"
  ],
  "refused": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "error": "SHARE_NOT_FOUND"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/shares/link-bulk-revoke/
