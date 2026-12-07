# Denetim kayıtlarını listele

`GET /v1/audit-events`

- İşlem kimliği: `getAuditEvents`
- Alan: Denetim kayıtları
- Kademe: Gelişmiş
- Gereken izin: `audit:view`
- Ortam: Test ve canlı
- Sayfa: /api/audit/list/

Firmanın son 90 günlük denetim kayıtlarını süzgeç ve sayfalamayla döner.

Kayıtlar firma geneldir. 90 günden eski kayıtlar bu uçta görünmez; onlar için `GET /v1/audit-events/older` kullanın. Kayıtlar kişisel veri içerir (yapanın adı, kaynak IP); yalnız gereken süre saklayın ve erişimi sınırlayın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `from` | query | `string` | hayır | Başlangıç günü (YYYY-AA-GG, İstanbul günü). |
| `to` | query | `string` | hayır | Bitiş günü (dahil) (YYYY-AA-GG, İstanbul günü). |
| `actor` | query | `string` | hayır | Yapan kimliği (tam eşleşme; `facets` yanıtındaki `actors[].id`). |
| `category` | query | `string` | hayır | Olay kategorisi (ör. `documents`, `users`); tanınmayan değer 400. |
| `action` | query | `string` | hayır | Olay türü (tam eşleşme; `facets` yanıtındaki `actions[].action`). |
| `entity` | query | `string` | hayır | Etkilenen varlık başvurusunda geçen metin (parça eşleşme). |
| `reads` | query | `string` | hayır | `exclude`: okuma izlerini dışla. Varsayılan `include`. |
| `origin` | query | `string` | hayır | Yapanın kökeni. |
| `office` | query | `string` | hayır | Müşavir bürosu kimliği: yalnız o büronun koltuklarının kayıtları. |
| `q` | query | `string` | hayır | Açıklama ve varlık adlarında metin araması. |
| `branch` | query | `string` | hayır | Şube kimliği: o şubenin belge ve taslaklarına ilişkin kayıtlar. |
| `page` | query | `integer` | hayır | Sayfa (1–1000). Varsayılan 1. |
| `limit` | query | `integer` | hayır | Sayfa boyu (1–200). Varsayılan 50. |
| `total` | query | `string` | hayır | `none`: toplam sayılmaz, `page.total` null. Varsayılan `exact`. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kayıt sayfası, başvuru sözlüğü ve toplam. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Tanınmayan sorgu parametresi, bozuk tarih, sınır dışı sayfa/limit ya da tanınmayan `category`.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | En yeni önce. |
| `items.id` | `string` | evet | — |
| `items.at` | `string` | evet | Olay zamanı (ISO 8601, UTC). |
| `items.actor` | `object` | evet | — |
| `items.actor.id` | `string` | evet | Yapan kimliği: kullanıcı kimliği, `apikey:<kimlik>`, `system` ya da kurum aktörü. |
| `items.actor.name` | `string \| null` | evet | Görünen ad (ör. "Ayşe Demir"); çözülemezse null. |
| `items.actor.kind` | `string` | evet | `robot`: otomasyon; `advisor`: müşavir koltuğu; `advisor_office`/`client_tenant`: karşı firmanın kurum aktörü. Değerler: `user`, `apikey`, `robot`, `advisor`, `advisor_office`, `client_tenant`, `system` |
| `items.actor.avatar` | `string \| null` | evet | Profil fotoğrafının özeti; yoksa null. |
| `items.actor.systemRobot` | `boolean (true)` | hayır | Firmanın sistem robotuysa true; değilse alan yok. |
| `items.actor.office` | `object` | hayır | Müşavir koltuğunun bürosu. |
| `items.actor.office.id` | `string` | evet | — |
| `items.actor.office.title` | `string` | evet | — |
| `items.application` | `string` | evet | Olayı yazan uygulama (ör. `api`). |
| `items.action` | `string` | evet | Makine-okunur olay türü (ör. `PARTY_CREATED`). |
| `items.description` | `string` | evet | İnsan-okunur açıklama. |
| `items.outcome` | `string` | evet | Sonuç (`OK` ya da `FAIL`). |
| `items.entity` | `string \| null` | evet | Etkilenen varlığın ham başvurusu (ör. `party:<kimlik>`). |
| `items.entityRef` | `object \| null` | evet | `entity` ayrıştırılmış hali; tanınmazsa null. |
| `items.entityRef.kind` | `string` | hayır | Varlık türü (ör. `document`, `party`, `user`, `branch`, `other`). |
| `items.entityRef.id` | `string` | hayır | — |
| `items.entityRef.level` | `string` | hayır | Logo başvurularında düzey. Değerler: `company`, `branch` |
| `items.sourceIp` | `string \| null` | evet | Kaynak IP (ör. `203.0.113.24`); kurum aktörlü satırda her zaman null. |
| `refs` | `object` | evet | Sayfadaki varlık başvuruları ve açıklamada geçen kimlikler → görünen ad sözlüğü (anahtar: kimlik). |
| `page` | `object` | evet | — |
| `page.page` | `integer` | evet | — |
| `page.limit` | `integer` | evet | — |
| `page.total` | `object \| null` | evet | Toplam; `gte` sayımın 10 000 tavanında kesildiğini, null `total=none` ile sayılmadığını belirtir. |
| `page.total.value` | `integer` | hayır | — |
| `page.total.relation` | `string` | hayır | Değerler: `eq`, `gte` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/audit-events" \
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
      "at": "örnek",
      "actor": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek",
        "kind": "user",
        "avatar": "örnek",
        "systemRobot": true,
        "office": {}
      },
      "application": "örnek",
      "action": "örnek",
      "description": "örnek",
      "outcome": "örnek",
      "entity": "örnek",
      "entityRef": {
        "kind": "örnek",
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "level": "company"
      },
      "sourceIp": "örnek"
    }
  ],
  "refs": {},
  "page": {
    "page": 1,
    "limit": 1,
    "total": {
      "value": 1,
      "relation": "eq"
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/audit/list/
