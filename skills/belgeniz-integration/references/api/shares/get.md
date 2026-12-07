# Paylaşımı getir

`GET /v1/shares/{id}`

- İşlem kimliği: `getSharesById`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/get/

Bir paylaşımın kanalını, durumunu, konularını ve durum olaylarını döner.

Tam alıcı adresi yalnız görme yetkisi olana döner; diğerlerinde maskeli adres gelir. Konu özeti yalnız çağıranın görebildiği konuda doludur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Paylaşımın kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Paylaşım ayrıntısı. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- SHARE_NOT_FOUND (404) — Paylaşım bulunamadı. Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `channel` | `string` | evet | Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `status` | `string` | evet | — |
| `recipientMasked` | `string` | evet | — |
| `recipient` | `string` | hayır | Tam alıcı adresi; yalnız görme yetkisi olana döner. |
| `recipientUserId` | `string \| null` | evet | — |
| `branchId` | `string \| null` | evet | — |
| `connectionId` | `string \| null` | evet | — |
| `connectionOwner` | `string` | evet | — |
| `provider` | `string \| null` | evet | — |
| `providerRef` | `string \| null` | evet | — |
| `templateKey` | `string \| null` | evet | — |
| `templateVersionId` | `string \| null` | evet | — |
| `subjectLine` | `string \| null` | evet | — |
| `templateOverrides` | `any` | hayır | — |
| `variables` | `any` | hayır | — |
| `note` | `string \| null` | evet | — |
| `attachments` | `any` | evet | — |
| `origin` | `object` | evet | — |
| `responsibility` | `string` | evet | — |
| `requestedBy` | `string \| null` | evet | Paylaşımı isteyen kullanıcı; API anahtarıyla oluşturulanda null. |
| `resendOf` | `string \| null` | evet | — |
| `subjects` | `object[]` | evet | Paylaşımın konuları (tür, kimlik, etiket, özet). |
| `createdAt` | `string` | evet | — |
| `updatedAt` | `string` | evet | — |
| `link` | `object` | hayır | Yalnız bağlantı kanalında: durum, sayaçlar ve çağıranın yetkileri. |
| `suppressed` | `boolean` | evet | E-posta alıcısı firmanın engelleme listesinde mi. |
| `events` | `object[]` | evet | Durum olayları (bağlantıda son 100 erişim). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/shares/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "channel": "email",
  "status": "örnek",
  "recipientMasked": "örnek",
  "recipient": "örnek",
  "recipientUserId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "connectionId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "connectionOwner": "örnek",
  "provider": "örnek",
  "providerRef": "örnek",
  "templateKey": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/shares/get/
