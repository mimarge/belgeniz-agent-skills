# İzinler

- En az yetki: anahtara yalnız gereken izinleri verin; fazlası, anahtar sızarsa zararı büyütür.
- Uç dosyasındaki "`a` ya da `b`" gösterimi: biri yeter; ikisinin birden verilmesi gerekmez.

## İzin gerektiren uçlar

### `advisor:manage`

- `POST /v1/advisors/{id}/cancel` — Bağlantı talebini geri çek ([api/advisors/cancel.md](api/advisors/cancel.md))
- `POST /v1/advisors/{id}/end` — Müşavir bağlantısını sonlandır ([api/advisors/end.md](api/advisors/end.md))
- `POST /v1/advisors/{id}/reject` — Büronun bağlantı talebini reddet ([api/advisors/reject.md](api/advisors/reject.md))
- `POST /v1/advisors/lookup` — Müşavir bürosu ara ([api/advisors/lookup.md](api/advisors/lookup.md))
- `GET /v1/roles` — Rolleri listele ([api/roles/list.md](api/roles/list.md))

### `advisor:view`

- `GET /v1/advisors` — Müşavir bağlantılarını listele ([api/advisors/list.md](api/advisors/list.md))

### `alias:manage`

- `PUT /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketini kaydet ([api/branches/set-sender-default.md](api/branches/set-sender-default.md))
- `POST /v1/gib/basvuru/sorgula` — GİB e-Fatura başvurusunu sorgula ([api/gib/application-status.md](api/gib/application-status.md))

### `alias:view`

- `GET /v1/account/aliases` — Şubenin GİB etiketlerini listele ([api/gib/aliases.md](api/gib/aliases.md))
- `POST /v1/account/list` — GİB hesap işlemlerini listele ([api/gib/operations.md](api/gib/operations.md))
- `GET /v1/branches/{id}/sender-aliases` — Şubenin gönderici etiketlerini listele ([api/branches/sender-aliases.md](api/branches/sender-aliases.md))
- `GET /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketlerini getir ([api/branches/sender-defaults.md](api/branches/sender-defaults.md))
- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))

### `analytics:view`

- `GET /v1/report-runs` — Rapor kayıtlarını listele ([api/reports/runs-list.md](api/reports/runs-list.md))
- `POST /v1/report-runs` — Rapor üret ([api/reports/runs-create.md](api/reports/runs-create.md))
- `GET /v1/report-runs/{id}` — Rapor kaydını getir ([api/reports/runs-get.md](api/reports/runs-get.md))
- `DELETE /v1/report-runs/{id}` — Rapor kaydını sil ([api/reports/runs-delete.md](api/reports/runs-delete.md))
- `GET /v1/report-runs/{id}/export.pdf` — Rapor kaydını PDF indir ([api/reports/runs-export-pdf.md](api/reports/runs-export-pdf.md))
- `GET /v1/report-runs/{id}/export.xlsx` — Rapor kaydını Excel indir ([api/reports/runs-export-xlsx.md](api/reports/runs-export-xlsx.md))
- `POST /v1/report-runs/{id}/save-as-set` — Rapor kaydını sete çevir ([api/reports/runs-save-as-set.md](api/reports/runs-save-as-set.md))
- `GET /v1/report-sets` — Rapor setlerini listele ([api/reports/sets-list.md](api/reports/sets-list.md))
- `POST /v1/report-sets` — Rapor seti oluştur ([api/reports/sets-create.md](api/reports/sets-create.md))
- `GET /v1/report-sets/{id}` — Rapor setini getir ([api/reports/sets-get.md](api/reports/sets-get.md))
- `PATCH /v1/report-sets/{id}` — Rapor setini düzenle ([api/reports/sets-update.md](api/reports/sets-update.md))
- `DELETE /v1/report-sets/{id}` — Rapor setini sil ([api/reports/sets-delete.md](api/reports/sets-delete.md))
- `GET /v1/reports/catalog` — Rapor kataloğunu getir ([api/reports/catalog.md](api/reports/catalog.md))
- `GET /v1/reports/filter-values` — Süzgeç değerlerini listele ([api/reports/filter-values.md](api/reports/filter-values.md))
- `POST /v1/reports/preview` — Rapor önizlemesi al ([api/reports/preview.md](api/reports/preview.md))
- `POST /v1/reports/rows` — Rapor satırlarını dök ([api/reports/rows.md](api/reports/rows.md))

### `apikey:manage`

- `GET /v1/apikeys` — API anahtarlarını listele ([api/identity/api-keys.md](api/identity/api-keys.md))
- `GET /v1/permissions` — İzinleri listele ([api/identity/permissions.md](api/identity/permissions.md))

### `audit:view`

- `GET /v1/audit-events` — Denetim kayıtlarını listele ([api/audit/list.md](api/audit/list.md))
- `GET /v1/audit-events/facets` — Denetim süzgeç seçeneklerini getir ([api/audit/facets.md](api/audit/facets.md))
- `GET /v1/audit-events/older` — Eski denetim kayıtlarını listele ([api/audit/older.md](api/audit/older.md))

### `automation:manage`

- `GET /v1/users/directory` — Kullanıcı dizinini getir ([api/users/directory.md](api/users/directory.md))

### `billing:view`

- `GET /v1/credit/daily` — Günlük kontör özetini getir ([api/account/credit-daily.md](api/account/credit-daily.md))
- `GET /v1/credit/entries` — Kontör hareketlerini listele ([api/account/credit-entries.md](api/account/credit-entries.md))
- `GET /v1/credit/lots` — Kontör lotlarını listele ([api/account/credit-lots.md](api/account/credit-lots.md))
- `GET /v1/credit/statements` — Aşım dökümlerini listele ([api/account/credit-statements.md](api/account/credit-statements.md))
- `GET /v1/credit/usage` — Kontör kullanım kayıtlarını listele ([api/account/credit-usage.md](api/account/credit-usage.md))

### `branch:create`

- `POST /v1/branches` — Şube oluştur ([api/branches/create.md](api/branches/create.md))

### `branch:manage`

- `PATCH /v1/branches/{id}` — Şubeyi güncelle ([api/branches/update.md](api/branches/update.md))

### `branch:profile_manage`

- `PATCH /v1/branch-addresses/{id}` — Şube adresini güncelle ([api/branches/update-address.md](api/branches/update-address.md))
- `DELETE /v1/branch-addresses/{id}` — Şube adresini sil ([api/branches/delete-address.md](api/branches/delete-address.md))
- `GET /v1/branches/{id}/addresses` — Şube adreslerini listele ([api/branches/addresses.md](api/branches/addresses.md))
- `POST /v1/branches/{id}/addresses` — Şube adresi ekle ([api/branches/add-address.md](api/branches/add-address.md))
- `GET /v1/branches/{id}/company-info` — Şube firma bilgisini getir ([api/branches/company-info.md](api/branches/company-info.md))
- `PUT /v1/branches/{id}/company-info` — Şube firma bilgisini kaydet ([api/branches/set-company-info.md](api/branches/set-company-info.md))
- `GET /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcılarını getir ([api/branches/sender-identifiers.md](api/branches/sender-identifiers.md))
- `PUT /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcısını kaydet ([api/branches/set-sender-identifier.md](api/branches/set-sender-identifier.md))
- `DELETE /v1/branches/{id}/sender-identifiers/{scheme}` — Gönderici ek tanımlayıcısını sil ([api/branches/delete-sender-identifier.md](api/branches/delete-sender-identifier.md))

### `contract:view`

- `GET /v1/contracts` — Sözleşmeleri listele ([api/account/contracts.md](api/account/contracts.md))
- `GET /v1/contracts/{id}/pdf` — Sözleşme PDF'ini indir ([api/account/contract-pdf.md](api/account/contract-pdf.md))

### `despatch:draft`

- `GET /v1/branches/{id}/addresses` — Şube adreslerini listele ([api/branches/addresses.md](api/branches/addresses.md))
- `GET /v1/branches/{id}/carriers` — Şube taşıyıcılarını listele ([api/branches/carriers.md](api/branches/carriers.md))
- `GET /v1/branches/{id}/company-info` — Şube firma bilgisini getir ([api/branches/company-info.md](api/branches/company-info.md))
- `GET /v1/branches/{id}/drivers` — Şube şoförlerini listele ([api/branches/drivers.md](api/branches/drivers.md))
- `GET /v1/branches/{id}/plates` — Şube plakalarını listele ([api/branches/plates.md](api/branches/plates.md))
- `GET /v1/branches/{id}/sender-aliases` — Şubenin gönderici etiketlerini listele ([api/branches/sender-aliases.md](api/branches/sender-aliases.md))
- `GET /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketlerini getir ([api/branches/sender-defaults.md](api/branches/sender-defaults.md))
- `GET /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcılarını getir ([api/branches/sender-identifiers.md](api/branches/sender-identifiers.md))
- `POST /v1/documents/{id}/correction-draft` — Düzeltme taslağı aç ([api/documents/correction-draft.md](api/documents/correction-draft.md))
- `POST /v1/documents/preview` — Belgeyi doğrula ve önizle ([api/documents/preview.md](api/documents/preview.md))
- `GET /v1/edocuments/definitions/snapshot` — Tanım kataloğu ([api/drafts/definitions.md](api/drafts/definitions.md))
- `GET /v1/edocuments/drafts` — Taslakları listele ([api/drafts/list.md](api/drafts/list.md))
- `POST /v1/edocuments/drafts` — Taslak oluştur ([api/drafts/create.md](api/drafts/create.md))
- `GET /v1/edocuments/drafts/{id}` — Tek taslağı getir ([api/drafts/get.md](api/drafts/get.md))
- `PATCH /v1/edocuments/drafts/{id}` — Taslağı güncelle ([api/drafts/update.md](api/drafts/update.md))
- `DELETE /v1/edocuments/drafts/{id}` — Taslağı sil ([api/drafts/delete.md](api/drafts/delete.md))
- `PUT /v1/edocuments/drafts/{id}/assignee` — Taslağı birine ata ([api/drafts/assign.md](api/drafts/assign.md))
- `GET /v1/edocuments/drafts/{id}/changes` — Taslak değişiklik geçmişi ([api/drafts/changes.md](api/drafts/changes.md))
- `GET /v1/edocuments/drafts/{id}/preview` — Taslağı önizle ([api/drafts/preview.md](api/drafts/preview.md))
- `POST /v1/edocuments/drafts/{id}/tags` — Taslak etiketlerini güncelle ([api/drafts/tags.md](api/drafts/tags.md))
- `POST /v1/edocuments/drafts/bulk-delete` — Taslakları toplu sil ([api/drafts/bulk-delete.md](api/drafts/bulk-delete.md))
- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))
- `GET /v1/item-attributes` — Kalem özelliklerini listele ([api/items/list-attributes.md](api/items/list-attributes.md))
- `GET /v1/items/picker` — Belge kalem seçicisi ([api/items/picker.md](api/items/picker.md))
- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))
- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `despatch:reply`

- `POST /v1/documents/{id}/receipt-reply` — Gelen irsaliyeye yanıt ver ([api/documents/receipt-reply.md](api/documents/receipt-reply.md))
- `POST /v1/documents/{id}/receipt-reply-cancel` — İrsaliye yanıtını iptal et ([api/documents/receipt-reply-cancel.md](api/documents/receipt-reply-cancel.md))
- `POST /v1/documents/{id}/receipt-reply-resend` — İrsaliye yanıtını yeniden gönder ([api/documents/receipt-reply-resend.md](api/documents/receipt-reply-resend.md))

### `despatch:send`

- `POST /v1/documents` — Belge gönder ([api/documents/send.md](api/documents/send.md))
- `POST /v1/documents/{id}/cancel` — Belgeyi iptal et ([api/documents/cancel.md](api/documents/cancel.md))
- `POST /v1/edocuments/drafts/{id}/convert` — Taslağı belgeye bağla ([api/drafts/convert.md](api/drafts/convert.md))
- `POST /v1/edocuments/drafts/{id}/send` — Taslağı gönder ([api/drafts/send.md](api/drafts/send.md))

### `despatch:view_in`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `despatch:view_out`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/despatch-candidates` — Faturalanacak irsaliyeler ([api/drafts/despatch-candidates.md](api/drafts/despatch-candidates.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `despatch_definition:manage`

- `PATCH /v1/branch-carriers/{id}` — Taşıyıcı tanımını güncelle ([api/branches/update-carrier.md](api/branches/update-carrier.md))
- `DELETE /v1/branch-carriers/{id}` — Taşıyıcı tanımını sil ([api/branches/delete-carrier.md](api/branches/delete-carrier.md))
- `PATCH /v1/branch-drivers/{id}` — Şoför tanımını güncelle ([api/branches/update-driver.md](api/branches/update-driver.md))
- `DELETE /v1/branch-drivers/{id}` — Şoför tanımını sil ([api/branches/delete-driver.md](api/branches/delete-driver.md))
- `PATCH /v1/branch-plates/{id}` — Plaka tanımını güncelle ([api/branches/update-plate.md](api/branches/update-plate.md))
- `DELETE /v1/branch-plates/{id}` — Plaka tanımını sil ([api/branches/delete-plate.md](api/branches/delete-plate.md))
- `GET /v1/branches/{id}/carriers` — Şube taşıyıcılarını listele ([api/branches/carriers.md](api/branches/carriers.md))
- `POST /v1/branches/{id}/carriers` — Taşıyıcı tanımı ekle ([api/branches/add-carrier.md](api/branches/add-carrier.md))
- `GET /v1/branches/{id}/drivers` — Şube şoförlerini listele ([api/branches/drivers.md](api/branches/drivers.md))
- `POST /v1/branches/{id}/drivers` — Şoför tanımı ekle ([api/branches/add-driver.md](api/branches/add-driver.md))
- `GET /v1/branches/{id}/plates` — Şube plakalarını listele ([api/branches/plates.md](api/branches/plates.md))
- `POST /v1/branches/{id}/plates` — Plaka tanımı ekle ([api/branches/add-plate.md](api/branches/add-plate.md))

### `document:export`

- `POST /v1/documents/export` — Belgeleri toplu dışa aktar ([api/documents/bulk-export.md](api/documents/bulk-export.md))

### `document:link`

- `POST /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağı kur ([api/documents/link-despatch.md](api/documents/link-despatch.md))
- `DELETE /v1/documents/{id}/despatch-links/{otherId}` — İrsaliye–fatura bağını kaldır ([api/documents/unlink-despatch.md](api/documents/unlink-despatch.md))
- `POST /v1/documents/{id}/return-links` — İade bağı kur ([api/documents/link-return.md](api/documents/link-return.md))
- `DELETE /v1/documents/{id}/return-links/{referencedId}` — İade bağını kaldır ([api/documents/unlink-return.md](api/documents/unlink-return.md))

### `document:lock`

- `POST /v1/documents/{id}/lock` — Belgeyi kilitle ([api/documents/lock.md](api/documents/lock.md))
- `DELETE /v1/documents/{id}/lock` — Belge kilidini kaldır ([api/documents/unlock.md](api/documents/unlock.md))
- `POST /v1/documents/bulk-lock` — Belgeleri toplu kilitle ([api/documents/bulk-lock.md](api/documents/bulk-lock.md))

### `document:move_branch`

- `POST /v1/documents/branch` — Belgeleri başka şubeye taşı ([api/documents/move-branch.md](api/documents/move-branch.md))

### `document:organize`

- `POST /v1/documents/assign-folder` — Belgeleri klasöre taşı ([api/folders/assign.md](api/folders/assign.md))
- `POST /v1/documents/tags` — Belge etiketlerini değiştir ([api/tags/assign.md](api/tags/assign.md))

### `document:send`

- `POST /v1/documents/{id}/resend` — Belgeyi yeniden gönder ([api/documents/resend.md](api/documents/resend.md))

### `document:tools`

- `POST /v1/document-tools/json/transform` — JSON belgeyi dönüştür ([api/tools/json-transform.md](api/tools/json-transform.md))
- `POST /v1/document-tools/json/validate` — JSON belgeyi doğrula ([api/tools/json-validate.md](api/tools/json-validate.md))
- `POST /v1/document-tools/xml/transform` — XML belgeyi HTML'e dönüştür ([api/tools/xml-transform.md](api/tools/xml-transform.md))
- `POST /v1/document-tools/xml/validate` — XML belgeyi doğrula ([api/tools/xml-validate.md](api/tools/xml-validate.md))

### `draft:lock`

- `POST /v1/edocuments/drafts/{id}/lock` — Taslağı kilitle ([api/drafts/lock.md](api/drafts/lock.md))
- `DELETE /v1/edocuments/drafts/{id}/lock` — Taslak kilidini kaldır ([api/drafts/unlock.md](api/drafts/unlock.md))
- `POST /v1/edocuments/drafts/bulk-lock` — Taslakları toplu kilitle ([api/drafts/bulk-lock.md](api/drafts/bulk-lock.md))

### `draft:view`

- `GET /v1/edocuments/drafts` — Taslakları listele ([api/drafts/list.md](api/drafts/list.md))
- `GET /v1/edocuments/drafts/{id}` — Tek taslağı getir ([api/drafts/get.md](api/drafts/get.md))
- `GET /v1/edocuments/drafts/{id}/changes` — Taslak değişiklik geçmişi ([api/drafts/changes.md](api/drafts/changes.md))
- `GET /v1/edocuments/drafts/{id}/preview` — Taslağı önizle ([api/drafts/preview.md](api/drafts/preview.md))

### `gib_report:manage`

- `GET /v1/earsiv/report-batches` — e-Arşiv rapor paketlerini listele ([api/documents/earsiv-batches.md](api/documents/earsiv-batches.md))
- `GET /v1/earsiv/report-batches/{id}/export` — e-Arşiv rapor paketini indir ([api/documents/earsiv-batch-export.md](api/documents/earsiv-batch-export.md))
- `POST /v1/earsiv/report-runs` — e-Arşiv rapor koşumu başlat ([api/documents/earsiv-report-run.md](api/documents/earsiv-report-run.md))

### `invoice:cancel`

- `POST /v1/documents/{id}/cancel` — Belgeyi iptal et ([api/documents/cancel.md](api/documents/cancel.md))

### `invoice:draft`

- `GET /v1/branches/{id}/addresses` — Şube adreslerini listele ([api/branches/addresses.md](api/branches/addresses.md))
- `GET /v1/branches/{id}/company-info` — Şube firma bilgisini getir ([api/branches/company-info.md](api/branches/company-info.md))
- `GET /v1/branches/{id}/sender-aliases` — Şubenin gönderici etiketlerini listele ([api/branches/sender-aliases.md](api/branches/sender-aliases.md))
- `GET /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketlerini getir ([api/branches/sender-defaults.md](api/branches/sender-defaults.md))
- `GET /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcılarını getir ([api/branches/sender-identifiers.md](api/branches/sender-identifiers.md))
- `GET /v1/documents/{id}/copy-source` — Belgenin kaynak taslağı ([api/drafts/copy-source.md](api/drafts/copy-source.md))
- `POST /v1/documents/{id}/correction-draft` — Düzeltme taslağı aç ([api/documents/correction-draft.md](api/documents/correction-draft.md))
- `POST /v1/documents/preview` — Belgeyi doğrula ve önizle ([api/documents/preview.md](api/documents/preview.md))
- `GET /v1/edocuments/definitions/snapshot` — Tanım kataloğu ([api/drafts/definitions.md](api/drafts/definitions.md))
- `GET /v1/edocuments/drafts` — Taslakları listele ([api/drafts/list.md](api/drafts/list.md))
- `POST /v1/edocuments/drafts` — Taslak oluştur ([api/drafts/create.md](api/drafts/create.md))
- `GET /v1/edocuments/drafts/{id}` — Tek taslağı getir ([api/drafts/get.md](api/drafts/get.md))
- `PATCH /v1/edocuments/drafts/{id}` — Taslağı güncelle ([api/drafts/update.md](api/drafts/update.md))
- `DELETE /v1/edocuments/drafts/{id}` — Taslağı sil ([api/drafts/delete.md](api/drafts/delete.md))
- `PUT /v1/edocuments/drafts/{id}/assignee` — Taslağı birine ata ([api/drafts/assign.md](api/drafts/assign.md))
- `GET /v1/edocuments/drafts/{id}/changes` — Taslak değişiklik geçmişi ([api/drafts/changes.md](api/drafts/changes.md))
- `GET /v1/edocuments/drafts/{id}/preview` — Taslağı önizle ([api/drafts/preview.md](api/drafts/preview.md))
- `POST /v1/edocuments/drafts/{id}/tags` — Taslak etiketlerini güncelle ([api/drafts/tags.md](api/drafts/tags.md))
- `POST /v1/edocuments/drafts/bulk-delete` — Taslakları toplu sil ([api/drafts/bulk-delete.md](api/drafts/bulk-delete.md))
- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))
- `GET /v1/item-attributes` — Kalem özelliklerini listele ([api/items/list-attributes.md](api/items/list-attributes.md))
- `GET /v1/items/picker` — Belge kalem seçicisi ([api/items/picker.md](api/items/picker.md))
- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `GET /v1/return-candidates` — İade edilebilecek belgeler ([api/drafts/return-candidates.md](api/drafts/return-candidates.md))
- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))
- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `invoice:reply`

- `POST /v1/documents/{id}/accept` — Gelen faturayı kabul et ([api/documents/accept.md](api/documents/accept.md))
- `POST /v1/documents/{id}/reject` — Gelen faturayı reddet ([api/documents/reject.md](api/documents/reject.md))
- `POST /v1/documents/{id}/reply-cancel` — Ticari yanıtı iptal et ([api/documents/reply-cancel.md](api/documents/reply-cancel.md))
- `POST /v1/documents/{id}/reply-resend` — Ticari yanıtı yeniden gönder ([api/documents/reply-resend.md](api/documents/reply-resend.md))

### `invoice:send`

- `POST /v1/documents` — Belge gönder ([api/documents/send.md](api/documents/send.md))
- `POST /v1/edocuments/drafts/{id}/convert` — Taslağı belgeye bağla ([api/drafts/convert.md](api/drafts/convert.md))
- `POST /v1/edocuments/drafts/{id}/send` — Taslağı gönder ([api/drafts/send.md](api/drafts/send.md))

### `invoice:view_in`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `invoice:view_out`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `item:attribute_manage`

- `POST /v1/item-attributes` — Kalem özelliği tanımla ([api/items/create-attribute.md](api/items/create-attribute.md))
- `PATCH /v1/item-attributes/{id}` — Kalem özelliğini güncelle ([api/items/update-attribute.md](api/items/update-attribute.md))
- `DELETE /v1/item-attributes/{id}` — Kalem özelliğini sil ([api/items/delete-attribute.md](api/items/delete-attribute.md))
- `PUT /v1/item-attributes/order` — Kalem özelliklerini sırala ([api/items/order-attributes.md](api/items/order-attributes.md))

### `item:import`

- `POST /v1/items/import` — Kalemleri içe aktar ([api/items/import.md](api/items/import.md))

### `item:manage`

- `PATCH /v1/item-conversions/{id}` — Birim çevrimini güncelle ([api/items/update-conversion.md](api/items/update-conversion.md))
- `DELETE /v1/item-conversions/{id}` — Birim çevrimini sil ([api/items/delete-conversion.md](api/items/delete-conversion.md))
- `POST /v1/items` — Kalem aç ([api/items/create.md](api/items/create.md))
- `PATCH /v1/items/{id}` — Kalemi güncelle ([api/items/update.md](api/items/update.md))
- `DELETE /v1/items/{id}` — Kalemi sil ([api/items/delete.md](api/items/delete.md))
- `PUT /v1/items/{id}/attributes/{definitionId}` — Kalem özellik değerini yaz ([api/items/set-attribute-value.md](api/items/set-attribute-value.md))
- `DELETE /v1/items/{id}/attributes/{definitionId}` — Kalem özellik değerini sil ([api/items/delete-attribute-value.md](api/items/delete-attribute-value.md))
- `PUT /v1/items/{id}/branches/{branchId}` — Kalemin şube ayarını yaz ([api/items/set-branch.md](api/items/set-branch.md))
- `PUT /v1/items/{id}/branches/{branchId}/min-stock` — Şube minimum stoğunu yaz ([api/items/set-min-stock.md](api/items/set-min-stock.md))
- `POST /v1/items/{id}/conversions` — Birim çevrimi ekle ([api/items/add-conversion.md](api/items/add-conversion.md))
- `PUT /v1/items/{id}/flag` — Kalem bayrağını yaz ([api/items/set-flag.md](api/items/set-flag.md))
- `POST /v1/items/{id}/tags` — Kalem etiketlerini değiştir ([api/items/set-tags.md](api/items/set-tags.md))
- `POST /v1/items/{id}/variants` — Varyant üret ([api/items/create-variants.md](api/items/create-variants.md))

### `item:merge`

- `GET /v1/item-reports/double-count` — İki kez sayılan hareket önerileri ([api/items/double-count.md](api/items/double-count.md))
- `GET /v1/item-reports/similar-items` — Benzer kalem çiftleri ([api/items/similar-pairs.md](api/items/similar-pairs.md))
- `POST /v1/items/{id}/link` — Kalemi başka kaleme bağla ([api/items/link.md](api/items/link.md))
- `DELETE /v1/items/{id}/link` — Kalemin bağını kaldır ([api/items/unlink.md](api/items/unlink.md))

### `item:stock_adjust`

- `PATCH /v1/item-adjustments/{id}` — Stok düzeltmesini güncelle ([api/items/update-adjustment.md](api/items/update-adjustment.md))
- `DELETE /v1/item-adjustments/{id}` — Stok düzeltmesini sil ([api/items/delete-adjustment.md](api/items/delete-adjustment.md))
- `POST /v1/item-adjustments/bulk` — Toplu stok düzeltmesi ([api/items/bulk-adjustments.md](api/items/bulk-adjustments.md))
- `POST /v1/items/{id}/adjustments` — Stok düzeltmesi ekle ([api/items/add-adjustment.md](api/items/add-adjustment.md))

### `item:view`

- `GET /v1/item-attributes` — Kalem özelliklerini listele ([api/items/list-attributes.md](api/items/list-attributes.md))
- `GET /v1/item-reports/movements` — Stok hareket raporu ([api/items/movement-report.md](api/items/movement-report.md))
- `GET /v1/item-reports/stock` — Dönemsel stok raporu ([api/items/stock-report.md](api/items/stock-report.md))
- `GET /v1/items` — Kalemleri listele ([api/items/list.md](api/items/list.md))
- `GET /v1/items/{id}` — Kalem getir ([api/items/get.md](api/items/get.md))
- `GET /v1/items/{id}/movements` — Kalem hareketleri ([api/items/movements.md](api/items/movements.md))
- `GET /v1/items/{id}/parties` — Kalemin carileri ([api/items/parties.md](api/items/parties.md))
- `GET /v1/items/{id}/price-history` — Kalem fiyat geçmişi ([api/items/price-history.md](api/items/price-history.md))
- `GET /v1/items/{id}/similar` — Benzer kalemler ([api/items/similar.md](api/items/similar.md))
- `GET /v1/items/picker` — Belge kalem seçicisi ([api/items/picker.md](api/items/picker.md))

### `item:view_cost`

- `GET /v1/item-reports/profit` — Brüt kâr raporu ([api/items/profit-report.md](api/items/profit-report.md))

### `metadata:manage`

- `POST /v1/folders` — Klasör aç ([api/folders/create.md](api/folders/create.md))
- `PATCH /v1/folders/{id}` — Klasörü güncelle ([api/folders/update.md](api/folders/update.md))
- `DELETE /v1/folders/{id}` — Klasörü sil ([api/folders/delete.md](api/folders/delete.md))
- `POST /v1/folders/ensure` — Klasörü bul ya da aç ([api/folders/ensure.md](api/folders/ensure.md))
- `POST /v1/tags` — Etiket aç ([api/tags/create.md](api/tags/create.md))
- `PATCH /v1/tags/{id}` — Etiketi güncelle ([api/tags/update.md](api/tags/update.md))
- `DELETE /v1/tags/{id}` — Etiketi sil ([api/tags/delete.md](api/tags/delete.md))

### `metadata:manage_company`

- `POST /v1/folders` — Klasör aç ([api/folders/create.md](api/folders/create.md))
- `PATCH /v1/folders/{id}` — Klasörü güncelle ([api/folders/update.md](api/folders/update.md))
- `DELETE /v1/folders/{id}` — Klasörü sil ([api/folders/delete.md](api/folders/delete.md))
- `POST /v1/folders/ensure` — Klasörü bul ya da aç ([api/folders/ensure.md](api/folders/ensure.md))
- `POST /v1/tags` — Etiket aç ([api/tags/create.md](api/tags/create.md))
- `PATCH /v1/tags/{id}` — Etiketi güncelle ([api/tags/update.md](api/tags/update.md))
- `DELETE /v1/tags/{id}` — Etiketi sil ([api/tags/delete.md](api/tags/delete.md))

### `mm:cancel`

- `POST /v1/documents/{id}/cancel` — Belgeyi iptal et ([api/documents/cancel.md](api/documents/cancel.md))

### `mm:draft`

- `GET /v1/branches/{id}/addresses` — Şube adreslerini listele ([api/branches/addresses.md](api/branches/addresses.md))
- `GET /v1/branches/{id}/company-info` — Şube firma bilgisini getir ([api/branches/company-info.md](api/branches/company-info.md))
- `GET /v1/branches/{id}/sender-aliases` — Şubenin gönderici etiketlerini listele ([api/branches/sender-aliases.md](api/branches/sender-aliases.md))
- `GET /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketlerini getir ([api/branches/sender-defaults.md](api/branches/sender-defaults.md))
- `GET /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcılarını getir ([api/branches/sender-identifiers.md](api/branches/sender-identifiers.md))
- `POST /v1/documents/preview` — Belgeyi doğrula ve önizle ([api/documents/preview.md](api/documents/preview.md))
- `GET /v1/edocuments/definitions/snapshot` — Tanım kataloğu ([api/drafts/definitions.md](api/drafts/definitions.md))
- `GET /v1/edocuments/drafts` — Taslakları listele ([api/drafts/list.md](api/drafts/list.md))
- `POST /v1/edocuments/drafts` — Taslak oluştur ([api/drafts/create.md](api/drafts/create.md))
- `GET /v1/edocuments/drafts/{id}` — Tek taslağı getir ([api/drafts/get.md](api/drafts/get.md))
- `PATCH /v1/edocuments/drafts/{id}` — Taslağı güncelle ([api/drafts/update.md](api/drafts/update.md))
- `DELETE /v1/edocuments/drafts/{id}` — Taslağı sil ([api/drafts/delete.md](api/drafts/delete.md))
- `PUT /v1/edocuments/drafts/{id}/assignee` — Taslağı birine ata ([api/drafts/assign.md](api/drafts/assign.md))
- `GET /v1/edocuments/drafts/{id}/changes` — Taslak değişiklik geçmişi ([api/drafts/changes.md](api/drafts/changes.md))
- `GET /v1/edocuments/drafts/{id}/preview` — Taslağı önizle ([api/drafts/preview.md](api/drafts/preview.md))
- `POST /v1/edocuments/drafts/{id}/tags` — Taslak etiketlerini güncelle ([api/drafts/tags.md](api/drafts/tags.md))
- `POST /v1/edocuments/drafts/bulk-delete` — Taslakları toplu sil ([api/drafts/bulk-delete.md](api/drafts/bulk-delete.md))
- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))
- `GET /v1/item-attributes` — Kalem özelliklerini listele ([api/items/list-attributes.md](api/items/list-attributes.md))
- `GET /v1/items/picker` — Belge kalem seçicisi ([api/items/picker.md](api/items/picker.md))
- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))
- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `mm:send`

- `POST /v1/documents` — Belge gönder ([api/documents/send.md](api/documents/send.md))
- `POST /v1/edocuments/drafts/{id}/convert` — Taslağı belgeye bağla ([api/drafts/convert.md](api/drafts/convert.md))
- `POST /v1/edocuments/drafts/{id}/send` — Taslağı gönder ([api/drafts/send.md](api/drafts/send.md))

### `mm:view`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `party:branch_link`

- `POST /v1/parties/{id}/branch-links` — Cariyi şubeye aç ([api/parties/link-branch.md](api/parties/link-branch.md))
- `DELETE /v1/parties/{id}/branch-links/{branchId}` — Cari şube ilişkisini kaldır ([api/parties/unlink-branch.md](api/parties/unlink-branch.md))

### `party:import`

- `POST /v1/parties/import` — Carileri içe aktar ([api/parties/import.md](api/parties/import.md))

### `party:manage`

- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))
- `POST /v1/parties` — Cari aç ([api/parties/create.md](api/parties/create.md))
- `PATCH /v1/parties/{id}` — Cariyi güncelle ([api/parties/update.md](api/parties/update.md))
- `POST /v1/parties/{id}/addresses` — Cariye adres ekle ([api/parties/add-address.md](api/parties/add-address.md))
- `POST /v1/parties/{id}/branch-lists/{list}` — Şube listesini oluştur ([api/parties/own-branch-list.md](api/parties/own-branch-list.md))
- `DELETE /v1/parties/{id}/branch-lists/{list}` — Firma listesine dön ([api/parties/drop-branch-list.md](api/parties/drop-branch-list.md))
- `POST /v1/parties/{id}/contacts` — Cariye kişi ekle ([api/parties/add-contact.md](api/parties/add-contact.md))
- `POST /v1/parties/{id}/identifiers` — Cari tanımlayıcısı yaz ([api/parties/set-identifier.md](api/parties/set-identifier.md))
- `POST /v1/parties/{id}/notes` — Cariye not ekle ([api/parties/add-note.md](api/parties/add-note.md))
- `POST /v1/parties/{id}/tags` — Cari etiketlerini değiştir ([api/parties/set-tags.md](api/parties/set-tags.md))
- `PATCH /v1/party-addresses/{id}` — Cari adresini güncelle ([api/parties/update-address.md](api/parties/update-address.md))
- `DELETE /v1/party-addresses/{id}` — Cari adresini sil ([api/parties/delete-address.md](api/parties/delete-address.md))
- `PATCH /v1/party-contacts/{id}` — Cari kişisini güncelle ([api/parties/update-contact.md](api/parties/update-contact.md))
- `DELETE /v1/party-contacts/{id}` — Cari kişisini sil ([api/parties/delete-contact.md](api/parties/delete-contact.md))
- `PATCH /v1/party-identifiers/{id}` — Cari tanımlayıcısını güncelle ([api/parties/update-identifier.md](api/parties/update-identifier.md))
- `DELETE /v1/party-identifiers/{id}` — Cari tanımlayıcısını sil ([api/parties/delete-identifier.md](api/parties/delete-identifier.md))
- `DELETE /v1/party-notes/{id}` — Cari notunu sil ([api/parties/delete-note.md](api/parties/delete-note.md))

### `party:view`

- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `GET /v1/parties/{id}/timeline` — Cari zaman akışını getir ([api/parties/timeline.md](api/parties/timeline.md))

### `party:view_financials`

- `GET /v1/parties/{id}/balance` — Cari bakiyesini getir ([api/parties/balance.md](api/parties/balance.md))
- `GET /v1/parties/{id}/ledger` — Cari ekstresini getir ([api/parties/ledger.md](api/parties/ledger.md))
- `GET /v1/parties/{id}/statement.pdf` — Cari ekstresini PDF indir ([api/parties/statement-pdf.md](api/parties/statement-pdf.md))
- `GET /v1/parties/{id}/transactions` — Cari tahsilat ve tediyelerini listele ([api/parties/list-transactions.md](api/parties/list-transactions.md))
- `GET /v1/parties/balances` — Cari bakiyelerini listele ([api/parties/balances.md](api/parties/balances.md))
- `GET /v1/parties/credit-status` — Kredi limiti durumunu listele ([api/parties/credit-status.md](api/parties/credit-status.md))
- `GET /v1/party-transactions/{id}` — Tahsilat ya da tediyeyi getir ([api/parties/get-transaction.md](api/parties/get-transaction.md))

### `payment:record`

- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `POST /v1/parties/{id}/transactions` — Tahsilat ya da tediye kaydet ([api/parties/record-transaction.md](api/parties/record-transaction.md))
- `DELETE /v1/party-transactions/{id}` — Tahsilat ya da tediyeyi sil ([api/parties/delete-transaction.md](api/parties/delete-transaction.md))

### `role:manage`

- `GET /v1/permissions` — İzinleri listele ([api/identity/permissions.md](api/identity/permissions.md))
- `GET /v1/roles` — Rolleri listele ([api/roles/list.md](api/roles/list.md))

### `routing:manage`

- `GET /v1/routing-rules` — Yönlendirme kurallarını listele ([api/branches/routing-rules.md](api/branches/routing-rules.md))
- `POST /v1/routing-rules` — Yönlendirme kuralı oluştur ([api/branches/create-routing-rule.md](api/branches/create-routing-rule.md))
- `PATCH /v1/routing-rules/{id}` — Yönlendirme kuralını güncelle ([api/branches/update-routing-rule.md](api/branches/update-routing-rule.md))
- `DELETE /v1/routing-rules/{id}` — Yönlendirme kuralını sil ([api/branches/delete-routing-rule.md](api/branches/delete-routing-rule.md))
- `GET /v1/routing-rules/fields` — Kural alanlarını listele ([api/branches/routing-fields.md](api/branches/routing-fields.md))
- `POST /v1/routing-rules/preview` — Yönlendirme kuralını önizle ([api/branches/preview-routing-rule.md](api/branches/preview-routing-rule.md))
- `GET /v1/routing-rules/suggestions` — Kural önerilerini al ([api/branches/routing-suggestions.md](api/branches/routing-suggestions.md))

### `series:manage`

- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `POST /v1/series` — Seri tanımla ([api/series/create.md](api/series/create.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))
- `PATCH /v1/series/{id}` — Seriyi etkinleştir ya da durdur ([api/series/update.md](api/series/update.md))
- `DELETE /v1/series/{id}` — Seriyi sil ([api/series/delete.md](api/series/delete.md))
- `POST /v1/series/{id}/default` — Varsayılan seri yap ([api/series/set-default.md](api/series/set-default.md))
- `POST /v1/series/{id}/seed` — Kaldığınız numarayı beyan et ([api/series/seed.md](api/series/seed.md))

### `series:view`

- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))

### `share:manage`

- `GET /v1/shares/channels` — Paylaşım kanallarını listele ([api/shares/channels.md](api/shares/channels.md))

### `share:record`

- `POST /v1/shares` — Paylaşım oluştur ([api/shares/create.md](api/shares/create.md))
- `GET /v1/shares/channels` — Paylaşım kanallarını listele ([api/shares/channels.md](api/shares/channels.md))

### `share:send_email`

- `POST /v1/shares` — Paylaşım oluştur ([api/shares/create.md](api/shares/create.md))
- `GET /v1/shares/channels` — Paylaşım kanallarını listele ([api/shares/channels.md](api/shares/channels.md))
- `POST /v1/shares/resend` — Paylaşımları yeniden gönder ([api/shares/resend.md](api/shares/resend.md))

### `share:send_in_app`

- `POST /v1/shares` — Paylaşım oluştur ([api/shares/create.md](api/shares/create.md))
- `GET /v1/shares/channels` — Paylaşım kanallarını listele ([api/shares/channels.md](api/shares/channels.md))
- `POST /v1/shares/resend` — Paylaşımları yeniden gönder ([api/shares/resend.md](api/shares/resend.md))

### `share:send_link`

- `POST /v1/share-links` — Paylaşım bağlantısı oluştur ([api/shares/link-create.md](api/shares/link-create.md))
- `GET /v1/shares/channels` — Paylaşım kanallarını listele ([api/shares/channels.md](api/shares/channels.md))

### `smm:cancel`

- `POST /v1/documents/{id}/cancel` — Belgeyi iptal et ([api/documents/cancel.md](api/documents/cancel.md))

### `smm:draft`

- `GET /v1/branches/{id}/addresses` — Şube adreslerini listele ([api/branches/addresses.md](api/branches/addresses.md))
- `GET /v1/branches/{id}/company-info` — Şube firma bilgisini getir ([api/branches/company-info.md](api/branches/company-info.md))
- `GET /v1/branches/{id}/sender-aliases` — Şubenin gönderici etiketlerini listele ([api/branches/sender-aliases.md](api/branches/sender-aliases.md))
- `GET /v1/branches/{id}/sender-defaults` — Varsayılan gönderici etiketlerini getir ([api/branches/sender-defaults.md](api/branches/sender-defaults.md))
- `GET /v1/branches/{id}/sender-identifiers` — Gönderici ek tanımlayıcılarını getir ([api/branches/sender-identifiers.md](api/branches/sender-identifiers.md))
- `POST /v1/documents/preview` — Belgeyi doğrula ve önizle ([api/documents/preview.md](api/documents/preview.md))
- `GET /v1/edocuments/definitions/snapshot` — Tanım kataloğu ([api/drafts/definitions.md](api/drafts/definitions.md))
- `GET /v1/edocuments/drafts` — Taslakları listele ([api/drafts/list.md](api/drafts/list.md))
- `POST /v1/edocuments/drafts` — Taslak oluştur ([api/drafts/create.md](api/drafts/create.md))
- `GET /v1/edocuments/drafts/{id}` — Tek taslağı getir ([api/drafts/get.md](api/drafts/get.md))
- `PATCH /v1/edocuments/drafts/{id}` — Taslağı güncelle ([api/drafts/update.md](api/drafts/update.md))
- `DELETE /v1/edocuments/drafts/{id}` — Taslağı sil ([api/drafts/delete.md](api/drafts/delete.md))
- `PUT /v1/edocuments/drafts/{id}/assignee` — Taslağı birine ata ([api/drafts/assign.md](api/drafts/assign.md))
- `GET /v1/edocuments/drafts/{id}/changes` — Taslak değişiklik geçmişi ([api/drafts/changes.md](api/drafts/changes.md))
- `GET /v1/edocuments/drafts/{id}/preview` — Taslağı önizle ([api/drafts/preview.md](api/drafts/preview.md))
- `POST /v1/edocuments/drafts/{id}/tags` — Taslak etiketlerini güncelle ([api/drafts/tags.md](api/drafts/tags.md))
- `POST /v1/edocuments/drafts/bulk-delete` — Taslakları toplu sil ([api/drafts/bulk-delete.md](api/drafts/bulk-delete.md))
- `GET /v1/gib/registry/{identifier}` — Mükellefiyet sorgula ([api/registry/lookup.md](api/registry/lookup.md))
- `POST /v1/gib/user-check` — Tek sicilde mükellefiyet sorgula ([api/registry/user-check.md](api/registry/user-check.md))
- `GET /v1/item-attributes` — Kalem özelliklerini listele ([api/items/list-attributes.md](api/items/list-attributes.md))
- `GET /v1/items/picker` — Belge kalem seçicisi ([api/items/picker.md](api/items/picker.md))
- `GET /v1/parties` — Carileri listele ([api/parties/list.md](api/parties/list.md))
- `GET /v1/parties/{id}` — Cariyi getir ([api/parties/get.md](api/parties/get.md))
- `GET /v1/parties/{id}/email-recipients` — Cari e-posta önerilerini getir ([api/parties/email-recipients.md](api/parties/email-recipients.md))
- `GET /v1/series` — Serileri listele ([api/series/list.md](api/series/list.md))
- `GET /v1/series/{id}` — Seriyi getir ([api/series/get.md](api/series/get.md))
- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `smm:send`

- `POST /v1/documents` — Belge gönder ([api/documents/send.md](api/documents/send.md))
- `POST /v1/edocuments/drafts/{id}/convert` — Taslağı belgeye bağla ([api/drafts/convert.md](api/drafts/convert.md))
- `POST /v1/edocuments/drafts/{id}/send` — Taslağı gönder ([api/drafts/send.md](api/drafts/send.md))

### `smm:view`

- `GET /v1/branches/stats` — Şube istatistiklerini getir ([api/branches/stats.md](api/branches/stats.md))
- `GET /v1/documents` — Belgeleri listele ([api/documents/list.md](api/documents/list.md))
- `GET /v1/documents/{ettn}` — Tek belgeyi getir ([api/documents/get.md](api/documents/get.md))
- `GET /v1/documents/{id}/archive-access` — Arşiv erişim özeti ([api/documents/archive-access.md](api/documents/archive-access.md))
- `GET /v1/documents/{id}/branch-history` — Belgenin şube geçmişi ([api/documents/branch-history.md](api/documents/branch-history.md))
- `GET /v1/documents/{id}/despatch-links` — İrsaliye–fatura bağları ([api/documents/despatch-links.md](api/documents/despatch-links.md))
- `GET /v1/documents/{id}/detail` — Belge ayrıntısı ([api/documents/detail.md](api/documents/detail.md))
- `GET /v1/documents/{id}/email-recipients` — Belge e-posta alıcı önerileri ([api/documents/email-recipients.md](api/documents/email-recipients.md))
- `GET /v1/documents/{id}/envelope-aliases` — Belgenin zarf etiketleri ([api/documents/envelope-aliases.md](api/documents/envelope-aliases.md))
- `GET /v1/documents/{id}/export` — Belgeyi dışa aktar ([api/documents/export.md](api/documents/export.md))
- `GET /v1/documents/{id}/gib-cancellation` — GİB iptal taleplerini listele ([api/documents/gib-cancellations.md](api/documents/gib-cancellations.md))
- `GET /v1/documents/{id}/legal-delivery` — Yasal iletim özeti ([api/documents/legal-delivery.md](api/documents/legal-delivery.md))
- `GET /v1/documents/{id}/payments` — Belgenin ödemelerini getir ([api/parties/document-payments.md](api/parties/document-payments.md))
- `GET /v1/documents/{id}/replies` — Belgenin yanıtlarını listele ([api/documents/replies.md](api/documents/replies.md))
- `GET /v1/documents/{id}/replies/{uuid}/export` — Yanıt belgesini dışa aktar ([api/documents/reply-export.md](api/documents/reply-export.md))
- `GET /v1/documents/{id}/report` — Belgenin raporlarını getir ([api/documents/report.md](api/documents/report.md))
- `GET /v1/documents/{id}/return-links` — İade bağları ([api/documents/return-links.md](api/documents/return-links.md))
- `GET /v1/documents/{id}/taxes` — Belgenin vergi dökümü ([api/documents/taxes.md](api/documents/taxes.md))
- `POST /v1/documents/mark` — Belgeleri toplu işaretle ([api/documents/mark.md](api/documents/mark.md))
- `GET /v1/documents/stats` — Belge istatistikleri ([api/documents/stats.md](api/documents/stats.md))

### `template:manage`

- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `template:manage_company`

- `GET /v1/view-templates/choices` — Şablon seçeneklerini listele ([api/templates/choices.md](api/templates/choices.md))

### `user:manage`

- `GET /v1/permissions` — İzinleri listele ([api/identity/permissions.md](api/identity/permissions.md))
- `GET /v1/roles` — Rolleri listele ([api/roles/list.md](api/roles/list.md))
- `GET /v1/users` — Kullanıcıları listele ([api/users/list.md](api/users/list.md))
- `GET /v1/users/lookup` — Kullanıcıyı kullanıcı adıyla bul ([api/users/lookup.md](api/users/lookup.md))

### `user:manage_branch`

- `GET /v1/permissions` — İzinleri listele ([api/identity/permissions.md](api/identity/permissions.md))
- `GET /v1/roles` — Rolleri listele ([api/roles/list.md](api/roles/list.md))
- `GET /v1/users` — Kullanıcıları listele ([api/users/list.md](api/users/list.md))
- `GET /v1/users/lookup` — Kullanıcıyı kullanıcı adıyla bul ([api/users/lookup.md](api/users/lookup.md))

### `webhook:manage`

- `GET /v1/webhooks` — Webhook aboneliklerini listele ([api/webhooks/list.md](api/webhooks/list.md))
- `POST /v1/webhooks` — Webhook aboneliği oluştur ([api/webhooks/create.md](api/webhooks/create.md))
- `GET /v1/webhooks/{id}` — Webhook aboneliğini getir ([api/webhooks/get.md](api/webhooks/get.md))
- `DELETE /v1/webhooks/{id}` — Webhook aboneliğini sil ([api/webhooks/delete.md](api/webhooks/delete.md))
- `GET /v1/webhooks/{id}/deliveries` — Teslimleri listele ([api/webhooks/deliveries.md](api/webhooks/deliveries.md))
- `POST /v1/webhooks/{id}/deliveries/{runId}/redeliver` — Teslimi yeniden gönder ([api/webhooks/redeliver.md](api/webhooks/redeliver.md))
- `POST /v1/webhooks/{id}/disable` — Webhook aboneliğini kapat ([api/webhooks/disable.md](api/webhooks/disable.md))
- `POST /v1/webhooks/{id}/enable` — Webhook aboneliğini aç ([api/webhooks/enable.md](api/webhooks/enable.md))
- `POST /v1/webhooks/{id}/rotate-secret` — İmza sırrını yenile ([api/webhooks/rotate-secret.md](api/webhooks/rotate-secret.md))
- `POST /v1/webhooks/{id}/test` — Deneme olayı gönder ([api/webhooks/test.md](api/webhooks/test.md))
- `GET /v1/webhooks/events` — Webhook olaylarını listele ([api/webhooks/events.md](api/webhooks/events.md))

## İzin gerektirmeyen uçlar

Geçerli bir API anahtarı yeter.

- `GET /v1/access-status` — Erişim durumunu getir ([api/account/access-status.md](api/account/access-status.md))
- `GET /v1/auth/whoami` — Kim olduğumu getir ([api/identity/whoami.md](api/identity/whoami.md))
- `GET /v1/branches` — Şubeleri listele ([api/branches/list.md](api/branches/list.md))
- `GET /v1/branding/logo` — Logoyu getir ([api/branding/logo.md](api/branding/logo.md))
- `PUT /v1/branding/logo` — Logo yükle ([api/branding/logo-upload.md](api/branding/logo-upload.md))
- `DELETE /v1/branding/logo` — Logoyu kaldır ([api/branding/logo-delete.md](api/branding/logo-delete.md))
- `GET /v1/branding/logo/{id}/content` — Logo dosyasını indir ([api/branding/logo-content.md](api/branding/logo-content.md))
- `PATCH /v1/branding/logo/placement` — Logo yerleşimini güncelle ([api/branding/logo-placement.md](api/branding/logo-placement.md))
- `GET /v1/capabilities` — Yetenekleri getir ([api/account/capabilities.md](api/account/capabilities.md))
- `GET /v1/credit/summary` — Kontör özetini getir ([api/account/credit-summary.md](api/account/credit-summary.md))
- `GET /v1/folders` — Klasörleri listele ([api/folders/list.md](api/folders/list.md))
- `GET /v1/geo/countries` — Ülkeleri listele ([api/geo/countries.md](api/geo/countries.md))
- `GET /v1/geo/districts` — Tüm ilçeleri listele ([api/geo/districts.md](api/geo/districts.md))
- `GET /v1/geo/districts/{districtId}/neighborhoods` — İlçenin mahallelerini listele ([api/geo/neighborhoods.md](api/geo/neighborhoods.md))
- `GET /v1/geo/neighborhoods/search` — Mahalle ara ([api/geo/search-neighborhoods.md](api/geo/search-neighborhoods.md))
- `GET /v1/geo/province-code` — İl plaka kodunu bul ([api/geo/province-code.md](api/geo/province-code.md))
- `GET /v1/geo/provinces` — İlleri listele ([api/geo/provinces.md](api/geo/provinces.md))
- `GET /v1/geo/provinces/{plateCode}/districts` — İlin ilçelerini listele ([api/geo/province-districts.md](api/geo/province-districts.md))
- `GET /v1/geo/provinces/{plateCode}/tax-offices` — İlin vergi dairelerini listele ([api/geo/tax-offices.md](api/geo/tax-offices.md))
- `GET /v1/geo/tax-offices/search` — Vergi dairesi ara ([api/geo/search-tax-offices.md](api/geo/search-tax-offices.md))
- `GET /v1/pricing/email` — E-posta ücretini getir ([api/account/price-email.md](api/account/price-email.md))
- `GET /v1/pricing/quote` — Kontör teklifi al ([api/account/price-quote.md](api/account/price-quote.md))
- `PATCH /v1/share-links/{id}` — Bağlantının süresini değiştir ([api/shares/link-update.md](api/shares/link-update.md))
- `POST /v1/share-links/{id}/reactivate` — Bağlantıyı yeniden aktifleştir ([api/shares/link-reactivate.md](api/shares/link-reactivate.md))
- `POST /v1/share-links/{id}/revoke` — Bağlantıyı iptal et ([api/shares/link-revoke.md](api/shares/link-revoke.md))
- `GET /v1/share-links/{id}/url` — Bağlantı adresini getir ([api/shares/link-url.md](api/shares/link-url.md))
- `POST /v1/share-links/revoke` — Bağlantıları toplu iptal et ([api/shares/link-bulk-revoke.md](api/shares/link-bulk-revoke.md))
- `GET /v1/shares` — Paylaşımları listele ([api/shares/list.md](api/shares/list.md))
- `GET /v1/shares/{id}` — Paylaşımı getir ([api/shares/get.md](api/shares/get.md))
- `GET /v1/tags` — Etiketleri listele ([api/tags/list.md](api/tags/list.md))
- `GET /v1/tcmb/latest` — Son TCMB kurlarını getir ([api/fx/latest.md](api/fx/latest.md))
- `GET /v1/tcmb/rates` — Günlük TCMB kurunu getir ([api/fx/rate.md](api/fx/rate.md))
