# Gelen belgeye yanıt

> Gelen ticari faturayı kabul edin ya da reddedin.

Bu sayfa, size gelen ticari faturaya API ile nasıl yanıt vereceğinizi anlatır: kabul, ret ve yanıt iptali. Örneklerdeki `$BELGENIZ_API_URL` ortamın taban adresidir; değeri için bkz. [Test ve canlı ortam](guide-docs-test-and-live.md).

## Kabul edin

```bash
curl -X POST "$BELGENIZ_API_URL/v1/documents/$BELGE_ID/accept" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

```json
{ "workflowId": "…", "attempt": 1 }
```

Yanıt `202` döner. Bu, yanıtın **kuyruğa alındığını** gösterir; GİB'e iletim arka planda sürer. Sonucu belgenin yanıt durumundan ya da `document.reply_changed` webhook olayından izleyin.

## Reddedin

```bash
curl -X POST "$BELGENIZ_API_URL/v1/documents/$BELGE_ID/reject" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "reason": "Fiyatlar sipariş ile uyuşmuyor" }'
```

Ret için `reason` zorunludur. Boş gerekçe `400 EMPTY_REJECT_REASON` döner.

## Yanıtı iptal edin

```bash
curl -X POST "$BELGENIZ_API_URL/v1/documents/$BELGE_ID/reply-cancel" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

```json
{ "workflowId": "…", "cancelRequested": true }
```

İptal yalnız yanıt henüz gönderilmemişken işe yarar. `202` "iptal istendi" anlamına gelir, garanti değildir. Yanıt o sırada gönderilmişse iptal uygulanmaz. Açık bir yanıt yoksa `409 REPLY_NOT_IN_PROGRESS` alırsınız.

## Hangi belgeye yanıt verebilirsiniz

Kabul ve ret aynı kurallara bağlıdır:

1. Belge size **gelen** bir **TICARIFATURA** olmalı. Değilse `409 NOT_COMMERCIAL`.
2. Belge iade grubundan (IADE, TEVKIFATIADE, YTBIADE, YTBTEVKIFATIADE) olmamalı. Bu faturalara yanıt verilmez: `409 RETURN_INVOICE_NOT_REPLYABLE`.
3. Belge GİB'de tamamlanmış olmalı (`DELIVERED`). Değilse `409 DOCUMENT_NOT_SETTLED`; biraz sonra yeniden deneyin.
4. Belgeye daha önce yanıt verilmemiş olmalı. İlk yanıt geçerlidir: `409 ALREADY_REPLIED`. İşlemdeki bir yanıt varsa `409 REPLY_IN_PROGRESS`.
5. Süre dolmamış olmalı (aşağıda).

## Süre sınırı

Yanıt süresi **8 gündür** (TTK md. 21). Süre, zarfın servisimize ulaştığı gün başlar. Sekizinci günün sonunda, İstanbul saatiyle 23:59:59'da biter. Süre dolduysa `409 REPLY_WINDOW_EXPIRED` alırsınız.

## Gerekçe kuralları

| İşlem | `reason` |
|---|---|
| Kabul | Gönderilmez |
| Ret | Zorunlu, boş olamaz |

`reason` metin olmalıdır. Başka türde değer `400 INVALID_REASON` döner.

## İzin

Üç uç da `invoice:reply` iznini ister. Bu izin şube kapsamlıdır ve `invoice:view_in` (gelen faturaları görme) iznini gerektirir.

> [!NOT]
> Yanıt sonucunu webhook ile almak için `document.reply_changed` olayına abone olun. Bkz. [Webhook'lar](guide-webhooks-overview.md).

## Test ortamında deneyin

Test ortamında size fatura gönderen hazır bir tedarikçi yoktur. Gelen fatura akışını (liste, kabul, ret, `document.received` olayı) denemek için aynı test ortamında kayıtlı ikinci bir test firmasından kendi firmanıza **TICARIFATURA** profilinde e-Fatura gönderin. İkinci firma da kendi mali mührüyle kaydolur ve e-belge aktivasyonunu yapar; bkz. [Test ortamına başlangıç](guide-docs-onboarding.md).
