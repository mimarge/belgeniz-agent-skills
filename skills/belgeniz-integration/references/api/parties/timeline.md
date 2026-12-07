# Cari zaman akışını getir

`GET /v1/parties/{id}/timeline`

- İşlem kimliği: `getPartiesByIdTimeline`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view`
- Ortam: Test ve canlı
- Sayfa: /api/parties/timeline/

Carinin belge, teslim, tahsilat/tediye ve not hareketlerini yeniden eskiye son 50 satır olarak döner.

Yalnız görebildiğiniz belgeler ve mali görme izniniz olan şubelerin tahsilat/tediyeleri listelenir. Notlar ana liste ile etkin şubenin notlarıdır. Kimliği geçerli ama hareketi olmayan cari boş liste döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Zaman akışı. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.kind` | `string` | evet | Değerler: `document`, `delivered`, `transaction`, `note` |
| `items.ts` | `string` | evet | — |
| `items.ref_id` | `string` | evet | Belge, tahsilat/tediye ya da not kimliği. |
| `items.title` | `string \| null` | evet | Belge numarası, işlem açıklaması ya da not metni. |
| `items.amount` | `string \| null` | evet | — |
| `items.extra` | `string \| null` | evet | Belgede `tür\|yön\|durum`, işlemde `tür\|yöntem`, notta yazan kullanıcı. |
| `items.branch_id` | `string \| null` | evet | Satırın şubesi; notta null = ana liste. |
| `items.currency` | `string \| null` | evet | Tutar birimi; notta null. |
| `items.exchange_rate` | `string \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/timeline" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "kind": "document",
      "ts": "örnek",
      "ref_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "title": "örnek",
      "amount": "100.00",
      "extra": "örnek",
      "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "currency": "TRY",
      "exchange_rate": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/timeline/
