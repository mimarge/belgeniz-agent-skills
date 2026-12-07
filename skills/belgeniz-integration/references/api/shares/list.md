# Paylaşımları listele

`GET /v1/shares`

- İşlem kimliği: `getShares`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/list/

Anahtarın görebildiği paylaşımları süzgeçlerle listeler.

İmleçle (`cursor`) ya da sayfa numarasıyla (`page`) sayfalanır; ikisi birlikte verilmez. `total=estimate` kapaklı toplamı, `counts=channel` kanal sayılarını ekler. Konu özeti (`subjects[].summary`) yalnız görülebilen konuda doludur; bağlantı satırlarında `link` bağlantının durumunu ve çağıranın yetkilerini taşır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `subject` | query | `string` | hayır | — |
| `channel` | query | `string` | hayır | — |
| `status` | query | `string` | hayır | — |
| `origin` | query | `string` | hayır | — |
| `requestedBy` | query | `string` | hayır | — |
| `subjectType` | query | `string` | hayır | — |
| `flowId` | query | `string` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `page` | query | `integer` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `total` | query | `string` | hayır | — |
| `counts` | query | `string` | hayır | — |
| `linkState` | query | `string` | hayır | — |
| `linkSource` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Paylaşım sayfası. |

## Hatalar

- PAGE_TOO_DEEP (400) — Sayfa çok derin. Ne yapmalı: Derin sayfalar için imleçle sayfalamayı kullanın. Bu uçta: Sayfa kipi en çok 10000 satır derinliğe iner; süzgeci daraltın ya da imleçle ilerleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Geçersiz süzgeç, bozuk imleç ya da `cursor` ile `page` birlikte verildi.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.channel` | `string` | evet | Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `items.status` | `string` | evet | — |
| `items.recipientMasked` | `string` | evet | — |
| `items.recipient` | `string` | hayır | Tam alıcı adresi; yalnız görme yetkisi olana döner. |
| `items.recipientUserId` | `string \| null` | evet | — |
| `items.branchId` | `string \| null` | evet | — |
| `items.connectionId` | `string \| null` | evet | — |
| `items.connectionOwner` | `string` | evet | — |
| `items.provider` | `string \| null` | evet | — |
| `items.providerRef` | `string \| null` | evet | — |
| `items.templateKey` | `string \| null` | evet | — |
| `items.templateVersionId` | `string \| null` | evet | — |
| `items.subjectLine` | `string \| null` | evet | — |
| `items.note` | `string \| null` | evet | — |
| `items.attachments` | `any` | evet | — |
| `items.origin` | `object` | evet | — |
| `items.responsibility` | `string` | evet | — |
| `items.requestedBy` | `string \| null` | evet | Paylaşımı isteyen kullanıcı; API anahtarıyla oluşturulanda null. |
| `items.resendOf` | `string \| null` | evet | — |
| `items.subjects` | `object[]` | evet | Paylaşımın konuları (tür, kimlik, etiket, özet). |
| `items.createdAt` | `string` | evet | — |
| `items.updatedAt` | `string` | evet | — |
| `items.link` | `object` | hayır | Yalnız bağlantı kanalında: `state`, `expiresAt`, `revokedAt`, `mode`, `formats`, `paymentView`, sayaçlar (`views`, `downloads`, `lastAccess`), `agent` ve çağıranın yetkileri (`canManage`, `canReopen`, `sharerAuthorized`). |
| `items.actor` | `object \| null` | evet | Paylaşımı isteyen kullanıcının adı; API anahtarıyla oluşturulanda null. |
| `items.actor.name` | `string` | hayır | — |
| `items.charge` | `object` | hayır | Anahtarda `billing:view` izni varsa e-postanın gerçekleşen ücreti (`class`, `reason`, `amount`). |
| `nextCursor` | `string \| null` | evet | Sonraki sayfanın imleci; son sayfada null. |
| `hasMore` | `boolean` | evet | — |
| `total` | `object` | hayır | `total=estimate` ile: 10000 satıra kadar kesin, üstü tahmini toplam. |
| `total.kind` | `string` | evet | Değerler: `exact`, `estimate` |
| `total.value` | `integer` | evet | — |
| `channelCounts` | `object` | hayır | `counts=channel` ile: aynı süzgeçlerle (kanal hariç) kanal başına sayılar. |
| `channelCounts.email` | `object` | evet | — |
| `channelCounts.email.kind` | `string` | evet | Değerler: `exact`, `estimate` |
| `channelCounts.email.value` | `integer` | evet | — |
| `channelCounts.in_app` | `object` | evet | — |
| `channelCounts.in_app.kind` | `string` | evet | Değerler: `exact`, `estimate` |
| `channelCounts.in_app.value` | `integer` | evet | — |
| `channelCounts.manual` | `object` | evet | — |
| `channelCounts.manual.kind` | `string` | evet | Değerler: `exact`, `estimate` |
| `channelCounts.manual.value` | `integer` | evet | — |
| `channelCounts.link` | `object` | evet | — |
| `channelCounts.link.kind` | `string` | evet | Değerler: `exact`, `estimate` |
| `channelCounts.link.value` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/shares" \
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
  ],
  "nextCursor": "örnek",
  "hasMore": true,
  "total": {
    "kind": "exact",
    "value": 1
  },
  "channelCounts": {
    "email": {
      "kind": "exact",
      "value": 1
    },
    "in_app": {
      "kind": "exact",
      "value": 1
    },
    "manual": {
      "kind": "exact",
      "value": 1
    },
    "link": {
      "kind": "exact",
      "value": 1
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/shares/list/
