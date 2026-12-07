# Belge istatistikleri

`GET /v1/documents/stats`

- İşlem kimliği: `getDocumentsStats`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/stats/

Seçilen dönem için yön, tür, durum ve yanıt kırılımlı belge sayılarını, tutarları ve dikkat gerektiren belgeleri döner.

`type` virgülle ayrılmış tür listesidir. Karşılaştırma dönemi `prev_from` ve `prev_to` ile birlikte verilir. Etkin şube varsa yalnız o şubenin belgeleri sayılır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `direction` | query | `string` | evet | — |
| `type` | query | `string` | evet | — |
| `from` | query | `string` | evet | — |
| `to` | query | `string` | evet | — |
| `prev_from` | query | `string` | hayır | — |
| `prev_to` | query | `string` | hayır | — |
| `folder` | query | `string` | hayır | — |
| `unread` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İstatistikler. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Ayrıntı gövdedeki `issues` dizisinde ya da `reason` alanındadır. `unread=not_me` anahtarda kullanıcı olmadığı için 400 döner.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Belge okumaları firma başına dakikalık kotayla sınırlıdır; `Retry-After` başlığına uyun.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- READ_POOL_BUSY (503) — Okuma kapasitesi geçici olarak dolu. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `period` | `object` | evet | — |
| `period.from` | `string` | evet | — |
| `period.to` | `string` | evet | — |
| `previous` | `object \| null` | evet | — |
| `previous.from` | `string` | hayır | — |
| `previous.to` | `string` | hayır | — |
| `generated_at` | `string` | evet | — |
| `current` | `object` | evet | — |
| `current.count` | `integer` | evet | — |
| `current.by_direction` | `object` | evet | — |
| `current.by_direction.out` | `integer` | evet | — |
| `current.by_direction.in` | `integer` | evet | — |
| `current.by_type` | `object` | evet | — |
| `current.amounts` | `object[]` | evet | — |
| `current.amounts.direction` | `string` | evet | Değerler: `out`, `in` |
| `current.amounts.currency` | `string \| null` | evet | — |
| `current.amounts.total` | `string` | evet | — |
| `current.amounts.count` | `integer` | evet | — |
| `current.returns` | `object[]` | evet | — |
| `current.returns.direction` | `string` | evet | Değerler: `out`, `in` |
| `current.returns.currency` | `string \| null` | evet | — |
| `current.returns.total` | `string` | evet | — |
| `current.returns.count` | `integer` | evet | — |
| `current.daily` | `object[]` | evet | — |
| `current.daily.day` | `string` | evet | — |
| `current.daily.count` | `integer` | evet | — |
| `current.status` | `object` | evet | — |
| `current.status.done` | `integer` | evet | — |
| `current.status.pending` | `integer` | evet | — |
| `current.status.failed` | `integer` | evet | — |
| `current.status.cancelled` | `integer` | evet | — |
| `current.reply` | `object` | evet | — |
| `current.reply.awaiting` | `integer` | evet | — |
| `current.reply.in_progress` | `integer` | evet | — |
| `current.reply.accepted` | `integer` | evet | — |
| `current.reply.deemed` | `integer` | evet | — |
| `current.reply.rejected` | `integer` | evet | — |
| `current.reply.returned` | `integer` | evet | — |
| `current.reply.none` | `integer` | evet | — |
| `previous_period` | `object \| null` | evet | — |
| `previous_period.count` | `integer` | hayır | — |
| `previous_period.by_direction` | `object` | hayır | — |
| `previous_period.by_direction.out` | `integer` | evet | — |
| `previous_period.by_direction.in` | `integer` | evet | — |
| `previous_period.by_type` | `object` | hayır | — |
| `previous_period.amounts` | `object[]` | hayır | — |
| `previous_period.amounts.direction` | `string` | evet | Değerler: `out`, `in` |
| `previous_period.amounts.currency` | `string \| null` | evet | — |
| `previous_period.amounts.total` | `string` | evet | — |
| `previous_period.amounts.count` | `integer` | evet | — |
| `previous_period.returns` | `object[]` | hayır | — |
| `previous_period.returns.direction` | `string` | evet | Değerler: `out`, `in` |
| `previous_period.returns.currency` | `string \| null` | evet | — |
| `previous_period.returns.total` | `string` | evet | — |
| `previous_period.returns.count` | `integer` | evet | — |
| `previous_period.daily` | `object[]` | hayır | — |
| `previous_period.daily.day` | `string` | evet | — |
| `previous_period.daily.count` | `integer` | evet | — |
| `attention` | `object` | evet | — |
| `attention.as_of` | `string` | evet | — |
| `attention.failed` | `object` | evet | — |
| `attention.failed.count` | `integer` | evet | — |
| `attention.failed.oldest_day` | `string \| null` | evet | — |
| `attention.failed.newest_day` | `string \| null` | evet | — |
| `attention.rejected` | `object` | evet | — |
| `attention.rejected.count` | `integer` | evet | — |
| `attention.rejected.oldest_day` | `string \| null` | evet | — |
| `attention.rejected.newest_day` | `string \| null` | evet | — |
| `attention.partial` | `object` | evet | — |
| `attention.partial.count` | `integer` | evet | — |
| `attention.partial.oldest_day` | `string \| null` | evet | — |
| `attention.partial.newest_day` | `string \| null` | evet | — |
| `attention.report_pending` | `object` | evet | — |
| `attention.report_pending.count` | `integer` | evet | — |
| `attention.report_pending.oldest_day` | `string \| null` | evet | — |
| `attention.report_pending.newest_day` | `string \| null` | evet | — |
| `attention.report_pending.oldest_at` | `string \| null` | evet | — |
| `attention.awaiting_reply` | `object` | evet | — |
| `attention.awaiting_reply.count` | `integer` | evet | — |
| `attention.awaiting_reply.oldest_day` | `string \| null` | evet | — |
| `attention.awaiting_reply.newest_day` | `string \| null` | evet | — |
| `attention.awaiting_reply.due_soon` | `integer` | evet | — |
| `attention.unread` | `object \| null` | evet | Yalnız `unread` verildiğinde dolar. |
| `attention.unread.count` | `integer` | hayır | — |
| `attention.unread.oldest_day` | `string \| null` | hayır | — |
| `attention.unread.newest_day` | `string \| null` | hayır | — |
| `attention.unread.from` | `string` | hayır | — |
| `attention.unread.to` | `string` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/stats?direction=in&type=%C3%B6rnek&from=2026-12-01&to=2026-12-01" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "period": {
    "from": "örnek",
    "to": "örnek"
  },
  "previous": {
    "from": "örnek",
    "to": "örnek"
  },
  "generated_at": "2026-12-01T09:00:00Z",
  "current": {
    "count": 1,
    "by_direction": {
      "out": 1,
      "in": 1
    },
    "by_type": {},
    "amounts": [
      {
        "direction": "out",
        "currency": "TRY",
        "total": "100.00",
        "count": 1
      }
    ],
    "returns": [
      {
        "direction": "out",
        "currency": "TRY",
        "total": "100.00",
        "count": 1
      }
    ],
    "daily": [
      {
        "day": "örnek",
        "count": 1
      }
    ],
    "status": {
      "done": 1,
      "pending": 1,
      "failed": 1,
      "cancelled": 1
    },
    "reply": {
      "awaiting": 1,
      "in_progress": 1,
      "accepted": 1,
      "deemed": 1,
      "rejected": 1,
      "returned": 1,
      "none": 1
    }
  },
  "previous_period": {
    "count": 1,
    "by_direction": {
      "out": 1,
      "in": 1
    },
    "by_type": {},
    "amounts": [
      {
        "direction": "out",
        "currency": "TRY",
        "total": "100.00",
        "count": 1
      }
    ],
    "returns": [
      {
        "direction": "out",
        "currency": "TRY",
        "total": "100.00",
        "count": 1
      }
    ],
    "daily": [
      {
        "day": "örnek",
        "count": 1
      }
    ]
  },
  "attention": {
    "as_of": "örnek",
    "failed": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek"
    },
    "rejected": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek"
    },
    "partial": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek"
    },
    "report_pending": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek",
      "oldest_at": "2026-12-01T09:00:00Z"
    },
    "awaiting_reply": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek",
      "due_soon": 1
    },
    "unread": {
      "count": 1,
      "oldest_day": "örnek",
      "newest_day": "örnek",
      "from": "örnek",
      "to": "örnek"
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/stats/
