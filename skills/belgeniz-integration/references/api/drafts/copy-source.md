# Belgenin kaynak taslağı

`GET /v1/documents/{id}/copy-source`

- İşlem kimliği: `getDocumentsByIdCopySource`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `invoice:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/copy-source/

Belgenin doğduğu taslağın gövdesini kopyalamak için döner; belge taslaktan doğmadıysa `source: null`.

Gövdede ekler ve gönderici bilgisi yer almaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kaynak taslak ya da null. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge yok, kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `source` | `object \| null` | evet | Belge bir taslaktan doğmadıysa null. |
| `source.document` | `object` | hayır | Belge gövdesi; ekler ve gönderici bilgisi çıkarılmış. |
| `source.document_type` | `string` | hayır | Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/copy-source" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "source": {
    "document": {},
    "document_type": "FATURA"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/copy-source/
