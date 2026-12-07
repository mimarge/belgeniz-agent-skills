# Taslaklarla çalışma

> Belgeyi taslak olarak açar, adım adım tamamlar ve hazır olduğunda tek çağrıyla gönderirsiniz.

Taslak, gönderilmemiş bir belgedir. İçeriği parça parça doldurabilir, portalda ve API'de aynı anda görebilir, hazır olduğunda gönderebilirsiniz. Örneklerdeki `$BELGENIZ_API_URL` ortamın taban adresidir; değeri için bkz. [Test ve canlı ortam](guide-docs-test-and-live.md). Belge tek seferde hazırsa taslağa gerek yoktur; doğrudan [JSON ile gönderin](guide-docs-json-documents.md).

## 1. Taslak oluşturun

```bash
curl -X POST "$BELGENIZ_API_URL/v1/edocuments/drafts" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "documentType": "FATURA",
    "seriePrefix": "ABC",
    "document": { "profile": "TEMELFATURA", "type": "SATIS", "currencyCode": "TRY" }
  }'
```

- `documentType`: `FATURA`, `IRSALIYE`, `SMM` ya da `MM`; isteğe bağlı. Vermezseniz tür doğrudan gönderimdeki kuralla profilden çözülür. Eski adlar (`einvoice`, `EFATURA` gibi) taslak uçlarında geçiş süresince kabul edilir.
- `document`: [JSON ile belge gönderme](guide-docs-json-documents.md) sayfasındaki biçim. Taslak kaydedilirken eksik alan hata sayılmaz. Gönderici bloğuna yalnız değiştirmek istediğiniz alanları yazın; gerisi gönderimde firma ve şube bilgilerinizden kurulur.
- `seriePrefix`: Numaranın verileceği serinin öneki. Taslakta alanın adı `seriePrefix`'tir (doğrudan gönderimdeki `seriesPrefix` değil).
- `senderAlias`, `receiverAlias` (posta kutusu etiketleri), `templateId`, `label` (listede görünen ad) da verilebilir.
- `liability` kaldırıldı: gönderirseniz `400 PARAM_REMOVED`.

Taslak kaydedilirken alıcının sicili sorgulanmaz; taslak yalnız sizin verdiğiniz türü, profili ve alanları saklar. Kanal (e-Fatura ya da e-Arşiv) ve son profil taslak gönderilirken çözülür. Kural ve `resolved.notes` kodları için bkz. [Belge türü ve kanal](guide-docs-json-documents.md).

Yanıt `201` döner ve taslağın `id`, `uuid` (ETTN) ve `version` değerlerini taşır. `uuid` vermezseniz sunucu üretir. Uç tanımı: [Taslak oluştur](api/drafts/create.md).

## 2. Taslağı güncelleyin

`PATCH /v1/edocuments/drafts/{id}` ile içeriği, seriyi ya da şablonu değiştirirsiniz:

```bash
curl -X PATCH "$BELGENIZ_API_URL/v1/edocuments/drafts/$TASLAK_ID" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "version": 1,
    "document": {
      "profile": "TEMELFATURA", "type": "SATIS", "currencyCode": "TRY",
      "datetime": "2026-12-03T10:00:00",
      "sender": { "taxNumber": "1234567890", "name": "Satıcı A.Ş.", "taxOffice": "Kadıköy", "address": "Cad. 1", "district": "Kadıköy", "city": "İstanbul" },
      "customer": { "taxNumber": "9876543210", "name": "Alıcı Ltd.", "taxOffice": "Beşiktaş", "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul" },
      "lines": [{ "name": "Palet", "quantity": 4, "unitCode": "C62", "price": 150, "kdvPercent": 20 }]
    }
  }'
```

- `document` verirseniz taslağın içeriği bütünüyle bununla değişir; alan alan birleştirilmez. `uuid` değişmez.
- Her başarılı güncelleme `version`'ı bir artırır. Yanıttaki yeni değeri saklayın.

### İyimser kilit

`version` verirseniz sunucu onu kayıttakiyle karşılaştırır. Arada başkası (ör. portaldan bir kullanıcı) taslağı değiştirdiyse üzerine yazmaz:

```json
{
  "errorCode": "DRAFT_VERSION_CONFLICT",
  "reason": "taslak bu arada başka biri tarafından güncellendi",
  "currentVersion": 3
}
```

Taslağı yeniden okuyun, değişiklikleri birleştirin ve `currentVersion` ile tekrar deneyin. Gönderilmiş taslak düzenlenemez (`409 DRAFT_NOT_OPEN`). Uç tanımı: [Taslak güncelle](api/drafts/update.md).

## 3. Taslağı gönderin

```bash
curl -X POST "$BELGENIZ_API_URL/v1/edocuments/drafts/$TASLAK_ID/send" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "version": 2 }'
```

Gövdede yalnız isteğe bağlı `version` bulunur; başka alan `400 VALIDATION_ERROR` verir. Seri ve şablon taslaktan gelir; değiştirmek için önce `PATCH` yapın. Bu uç belge gönderme izni ister.

Gönderilebilmesi için taslakta kalem olmalı, alıcının VKN/TCKN'si 10 ya da 11 hane olmalı, bir seri seçilmiş (ya da numara elle yazılmış) olmalı ve içerik katı doğrulamadan geçmelidir.

> [!NOT]
> Taslağın "gönderilebilir" durumu alıcının siciline bakmaz. Kanal gönderimde çözülür; seri ya da şablon çözülen kanala uymazsa kanalın varsayılanı kullanılır, o kanalda kullanımda seri yoksa `409 NO_DEFAULT_SERIES` döner.

### Yanıtlar

| Durum | Gövde | Anlamı |
| --- | --- | --- |
| `202` | `{ ettn, draftId, converted: true, resolved }` | Belge gönderildi, taslak belgeye dönüştü. `resolved` çözülen tür, profil ve kanaldır. |
| `202` | `{ ettn, draftId, converted: false }` | Belge alındı ama taslak henüz bağlanmadı. Aynı çağrıyı tekrarlayın; ikinci belge oluşmaz. |
| `200` | `{ ettn, draftId, converted: true, alreadySent: true }` | Taslak daha önce gönderilmiş. |
| `409` | `DRAFT_CHANGED` | Verdiğiniz `version` güncel değil. |
| `409` | `LOCKED` | Taslak kilitli. Kilitli taslak düzenlenemez, gönderilemez ve silinemez. |
| `422` | `DRAFT_NOT_SENDABLE` | Taslak gönderilebilir değil; `reason` ve `issues[]` nedeni söyler. |
| `422` | `DRAFT_BODY_UNBUILDABLE` | İçerikten belge kurulamadı; `issues[]` alanları gösterir. |

Örnek `422`:

```json
{
  "error": "DRAFT_NOT_SENDABLE",
  "errorCode": "DRAFT_NOT_SENDABLE",
  "reason": "Kalem eklenmemiş",
  "issues": [{ "code": "…", "message": "…" }]
}
```

Gönderim aşamasındaki diğer hatalar doğrudan gönderimdekiyle aynı durum ve gövdeyle döner; örneğin şablon tanımlı değilse `400 TEMPLATE_NOT_CONFIGURED`, kontör kilidinde `423`. Hata `202`'den önce oluştuysa taslak açık kalır, düzeltip tekrar gönderebilirsiniz.

Kilidi taslak kilitleme izni (`draft:lock`) olan bir kullanıcı ya da anahtar koyar: portaldan veya `POST /v1/edocuments/drafts/{id}/lock` ile. Bu izne sahip herkes kilidi `DELETE /v1/edocuments/drafts/{id}/lock` ile açabilir; kilidi koyanın açması gerekmez. Kilit açıldıktan sonra gönderimi tekrarlayın.

> [!NOT]
> Bu ucun API Dokümanları sayfası henüz yayında değil; adı "Taslağı gönder".

## Gelişmiş: taslağı belgeye bağlamak

Taslağı kendiniz `POST /v1/documents` ile gönderdiyseniz, `POST /v1/edocuments/drafts/{id}/convert` ucuna `{ "ettn": "…" }` vererek taslağı o belgeye bağlayabilirsiniz. Bu yalnız gönderimi kendi akışınızla yönetiyorsanız gerekir; "Taslağı gönder" iki adımı birlikte yapar.
