# Belgeyi kilitle

`POST /v1/documents/{id}/lock`

- İşlem kimliği: `postDocumentsByIdLock`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `document:lock`
- Ortam: Test ve canlı
- Sayfa: /api/documents/lock/

Belgeyi kilitler. Kilitli belgede yanıt, iptal ve yeniden gönderim işlemleri yapılamaz.

İşlem idempotenttir: belge zaten istenen durumdaysa 200 ve `changed: false` döner. Kilit sürümü ve güncellenme zamanını ilerletmez; etkin şubeden bağımsızdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belgenin kilit durumu. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge yok, kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Belgenin kendi şubesi ya da isteğin etkin şubesi pasif.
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
| `id` | `string` | evet | — |
| `changed` | `boolean` | evet | Kayıt bu çağrıyla değiştiyse true; zaten istenen durumdaysa false. |
| `lock` | `object \| null` | evet | Kilit bilgisi; kilitsizse null. Anahtarla kilitlenmişse `lockedBy.id` `apikey:<anahtar kimliği>`, `name` null. |
| `lock.lockedAt` | `string` | hayır | — |
| `lock.lockedBy` | `object` | hayır | — |
| `lock.lockedBy.id` | `string` | evet | — |
| `lock.lockedBy.name` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/lock" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "changed": true,
  "lock": {
    "lockedAt": "2026-12-01T09:00:00Z",
    "lockedBy": {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek"
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/lock/
