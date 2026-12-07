# Webhook olayları

Olay adları `kaynak.olay` biçimindedir. Her teslimat aynı zarfla gelir; olaya özgü alanlar `data` içindedir.
Teslimatın imza, yeniden deneme ve sağlık durumu: [Webhook'lar](guide-webhooks-overview.md)

## Zarf

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Olay kimliği (`evt_…`); yeniden teslimde aynı kalır. |
| `type` | `string` | evet | olay türü, `kaynak.olay` |
| `version` | `integer` | evet | — |
| `createdAt` | `string` | evet | — |
| `data` | `object` | evet | — |

## Konular

| Konu | Olaylar | Dosya |
| --- | --- | --- |
| Belgeler | `document.received`, `document.created`, `document.status_changed`, `document.earsiv_issued`, `document.delivered`, `document.send_failed`, `document.reply_changed`, `document.marks_changed`, `document.folder_changed`, `document.tags_changed`, `document.linked`, `document.cancellation_changed`, `document.lock_changed`, `document.partially_paid`, `document.fully_paid` | [events/konu-belgeler.md](events/konu-belgeler.md) |
| Paylaşımlar | `share.status_changed`, `share.bounced`, `share.failed`, `share.created`, `share.subject_shared`, `share.complained` | [events/konu-paylasimlar.md](events/konu-paylasimlar.md) |
| Otomasyon | `automation.run_failed`, `automation.run_blocked`, `automation.flow_health_changed`, `automation.scan_truncated` | [events/konu-otomasyon.md](events/konu-otomasyon.md) |
| Taslaklar | `draft.created`, `draft.converted`, `draft.lock_changed`, `draft.deleted` | [events/konu-taslaklar.md](events/konu-taslaklar.md) |
| Cariler | `party.created`, `party.updated`, `party.imported`, `party.branch_linked`, `party.branch_unlinked`, `party.note_added`, `party.contact_changed`, `party.preferred_alias_set` | [events/konu-cariler.md](events/konu-cariler.md) |
| Cari hareketleri ve ödemeler | `party.transaction_recorded`, `party.transaction_deleted`, `party.payment_reversed` | [events/konu-cari-hareketleri-ve-odemeler.md](events/konu-cari-hareketleri-ve-odemeler.md) |
| GİB kayıtları (belge dışı) | `earsiv_report.failed`, `earsiv_report.reported`, `hr_account.status_changed`, `seal_consent.revoked`, `account_consent.revoked` | [events/konu-gib-kayitlari-belge-disi.md](events/konu-gib-kayitlari-belge-disi.md) |
| Kullanıcılar, şubeler ve API anahtarları | `apikey.created`, `apikey.revoked`, `user.created`, `user.role_changed`, `user.branch_access_changed`, `branch.created`, `branch.status_changed`, `tenant.access_suspended`, `tenant.access_restored` | [events/konu-kullanicilar-subeler-ve-api-anahtarlari.md](events/konu-kullanicilar-subeler-ve-api-anahtarlari.md) |
| Güvenlik | `security.account_locked`, `security.token_reuse_detected`, `security.login_failed_burst` | [events/konu-guvenlik.md](events/konu-guvenlik.md) |
| Ayarlar | `connection.unhealthy`, `template.published`, `metadata.folder_deleted`, `metadata.tag_deleted`, `routing_rule.changed`, `settings.changed` | [events/konu-ayarlar.md](events/konu-ayarlar.md) |
| Raporlar | `report_run.generated` | [events/konu-raporlar.md](events/konu-raporlar.md) |
| Kalemler ve stok | `item.created`, `item.updated`, `item.imported`, `item.price_changed`, `item.adjustment_recorded`, `item.variants_created`, `item.archived_but_used`, `item.purchase_price_changed`, `item.attributes_changed`, `item.conversions_changed` | [events/konu-kalemler-ve-stok.md](events/konu-kalemler-ve-stok.md) |
| Kontör | `credit.loaded`, `credit.balance_low`, `credit.depleted`, `credit.locked`, `credit.unlocked`, `credit.frozen`, `credit.unfrozen`, `credit.burned`, `credit.expiring`, `credit.partial_access_changed`, `credit.overage_closed`, `credit.customer_locked`, `credit.customer_low` | [events/konu-kontor.md](events/konu-kontor.md) |
| Satış ve hakediş | `commerce.card_price_floored`, `commerce.sale_completed`, `commerce.payment_failed`, `commerce.order_changed`, `commerce.reservation_expired`, `commerce.refund_requested`, `commerce.payout_due`, `commerce.payout_overdue`, `commerce.payout_paid_claimed`, `commerce.payout_confirmed`, `commerce.payout_disputed`, `commerce.netting_proposed`, `commerce.netting_decided`, `commerce.bank_account_changed`, `commerce.credit_limit_exceeded`, `commerce.credit_limit_restored`, `commerce.subscription_payment_failed`, `commerce.subscription_started`, `commerce.subscription_changed`, `commerce.subscription_renewed`, `commerce.subscription_locked`, `commerce.subscription_unlocked`, `commerce.subscription_ended`, `commerce.refund_completed`, `commerce.sale_reversed`, `commerce.chargeback_opened`, `commerce.chargeback_resolved`, `commerce.invoice_ready`, `commerce.invoice_failed`, `commerce.invoice_settings_required`, `commerce.invoice_manual_return_required`, `commerce.pos_credential_changed`, `commerce.price_review_opened`, `commerce.subscription_charge_upcoming`, `commerce.payment_method_expiring` | [events/konu-satis-ve-hakedis.md](events/konu-satis-ve-hakedis.md) |
