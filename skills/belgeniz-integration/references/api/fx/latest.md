# Son TCMB kurlarını getir

`GET /v1/tcmb/latest`

- İşlem kimliği: `getTcmbLatest`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/fx/latest/

Verilen para birimlerinin kayıtlı en yeni TCMB döviz alış/satış kurunu döner.

Kurlar TCMB'nin günlük bülteninden gelir. Bülteni 14 günden eski olan para birimi yanıtta yer almaz. Tekrarlanan kodlar bir kez döner; tanınmayan parametre 400 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `currencies` | query | `string` | evet | Virgülle ayrılmış 1–21 adet 3 harfli para birimi kodu (ör. USD,EUR). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Son kurlar (para birimine göre sıralı). |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | Para birimine bağlı kararlı kimlik. |
| `items.currency` | `string` | evet | — |
| `items.forexBuying` | `string \| null` | evet | Ondalık metin (ör. "41.308600"). |
| `items.forexSelling` | `string \| null` | evet | — |
| `items.bulletinDate` | `string` | evet | Bülten tarihi (YYYY-AA-GG). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/tcmb/latest?currencies=%C3%B6rnek" \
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
      "currency": "TRY",
      "forexBuying": "örnek",
      "forexSelling": "örnek",
      "bulletinDate": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/fx/latest/
