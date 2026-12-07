# Şube istatistiklerini getir

`GET /v1/branches/stats`

- İşlem kimliği: `getBranchesStats`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/branches/stats/

Erişilebilen her şube için belge hacmi, taslak, etiket ve tanım sayılarını döner.

Sayaçlar anahtarın o şubedeki görme izinlerine göre süzülür (`visibility`); görülemeyen ailenin sayıları 0 gelir. Pencere son 30 gündür, tarihler `YYYY-MM-DD` biçimindedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şube istatistikleri. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `generatedAt` | `string` | evet | Hesaplama anı (ISO 8601). |
| `windowDays` | `integer` | evet | — |
| `windowStart` | `string` | evet | Pencerenin ilk günü (`YYYY-MM-DD`). |
| `monthStart` | `string` | evet | Bu takvim ayının ilk günü (`YYYY-MM-DD`). |
| `today` | `string` | evet | Bugün (`YYYY-MM-DD`). |
| `branches` | `object[]` | evet | Anahtarın erişebildiği şubeler. |
| `branches.id` | `string` | evet | — |
| `branches.visibility` | `object` | evet | Sayaçların belge ailesine göre görünürlüğü; `none` grubunun sayıları 0 gelir. |
| `branches.visibility.out` | `string` | evet | Değerler: `all`, `partial`, `none` |
| `branches.visibility.in` | `string` | evet | Değerler: `all`, `partial`, `none` |
| `branches.visibility.drafts` | `string` | evet | Değerler: `all`, `partial`, `none` |
| `branches.documents` | `object` | evet | — |
| `branches.documents.out30` | `integer` | evet | Son 30 gün (bugün dahil) giden belge sayısı. |
| `branches.documents.in30` | `integer` | evet | — |
| `branches.documents.outMonth` | `integer` | evet | Bu takvim ayı. |
| `branches.documents.inMonth` | `integer` | evet | — |
| `branches.documents.total` | `integer` | evet | — |
| `branches.documents.lastAt` | `string \| null` | evet | Son belgenin sisteme giriş anı (ISO 8601); hiç belge yoksa null. |
| `branches.documents.dailyOut` | `integer[]` | evet | Son 30 günün günlük hacmi, eskiden yeniye (uzunluk 30). |
| `branches.documents.dailyIn` | `integer[]` | evet | — |
| `branches.openDrafts` | `integer` | evet | — |
| `branches.aliases` | `integer` | evet | Silinmemiş e-belge etiketi sayısı. |
| `branches.partyLayers` | `integer` | evet | — |
| `branches.itemLayers` | `integer` | evet | — |
| `branches.users` | `object \| null` | evet | Anahtarda `user:manage` yoksa null. |
| `branches.users.access` | `integer` | hayır | — |
| `branches.users.defaults` | `integer` | hayır | — |
| `branches.routingRules` | `integer \| null` | evet | Etkin yönlendirme kuralı sayısı; anahtarda `routing:manage` yoksa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/stats" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "generatedAt": "2026-12-01T09:00:00Z",
  "windowDays": 1,
  "windowStart": "örnek",
  "monthStart": "örnek",
  "today": "örnek",
  "branches": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "visibility": {
        "out": "all",
        "in": "all",
        "drafts": "all"
      },
      "documents": {
        "out30": 1,
        "in30": 1,
        "outMonth": 1,
        "inMonth": 1,
        "total": 1,
        "lastAt": "2026-12-01T09:00:00Z",
        "dailyOut": [],
        "dailyIn": []
      },
      "openDrafts": 1,
      "aliases": 1,
      "partyLayers": 1,
      "itemLayers": 1,
      "users": {
        "access": 1,
        "defaults": 1
      },
      "routingRules": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/stats/
