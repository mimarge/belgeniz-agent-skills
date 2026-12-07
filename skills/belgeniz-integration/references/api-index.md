# API uç dizini

Her satır bir uç; ayrıntı (parametreler, gövde ve yanıt alanları, hatalar, örnek istek) "Dosya" sütunundaki başvuruda.
Kademe: önce Temel uçlarla başlayın; İleri ve Gelişmiş uçlar yalnız ihtiyaç olduğunda gerekir.
Ortam: ucun hangi ortamın OpenAPI belgesinde bulunduğu. "Yalnız testte" olan uç canlıda henüz yoktur.

## Belge araçları

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `POST /v1/document-tools/json/transform` | JSON belgeyi dönüştür | Temel | `document:tools` | Test ve canlı | [api/tools/json-transform.md](api/tools/json-transform.md) |
| `POST /v1/document-tools/json/validate` | JSON belgeyi doğrula | Temel | `document:tools` | Test ve canlı | [api/tools/json-validate.md](api/tools/json-validate.md) |
| `POST /v1/document-tools/xml/transform` | XML belgeyi HTML'e dönüştür | Temel | `document:tools` | Test ve canlı | [api/tools/xml-transform.md](api/tools/xml-transform.md) |
| `POST /v1/document-tools/xml/validate` | XML belgeyi doğrula | Temel | `document:tools` | Test ve canlı | [api/tools/xml-validate.md](api/tools/xml-validate.md) |

## Mükellefiyet

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/gib/registry/{identifier}` | Mükellefiyet sorgula | Temel | `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft`, `alias:view` ya da `party:manage` | Test ve canlı | [api/registry/lookup.md](api/registry/lookup.md) |
| `POST /v1/gib/user-check` | Tek sicilde mükellefiyet sorgula | İleri | `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft`, `alias:view` ya da `party:manage` | Test ve canlı | [api/registry/user-check.md](api/registry/user-check.md) |

## e-Belgeler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/documents` | Belgeleri listele | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/list.md](api/documents/list.md) |
| `POST /v1/documents` | Belge gönder | Temel | `invoice:send`, `despatch:send`, `smm:send` ya da `mm:send` | Test ve canlı | [api/documents/send.md](api/documents/send.md) |
| `GET /v1/documents/{ettn}` | Tek belgeyi getir | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/get.md](api/documents/get.md) |
| `POST /v1/documents/{id}/accept` | Gelen faturayı kabul et | Temel | `invoice:reply` | Test ve canlı | [api/documents/accept.md](api/documents/accept.md) |
| `GET /v1/documents/{id}/archive-access` | Arşiv erişim özeti | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/archive-access.md](api/documents/archive-access.md) |
| `GET /v1/documents/{id}/branch-history` | Belgenin şube geçmişi | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/branch-history.md](api/documents/branch-history.md) |
| `POST /v1/documents/{id}/cancel` | Belgeyi iptal et | Temel | `invoice:cancel`, `smm:cancel`, `mm:cancel` ya da `despatch:send` | Test ve canlı | [api/documents/cancel.md](api/documents/cancel.md) |
| `POST /v1/documents/{id}/correction-draft` | Düzeltme taslağı aç | Temel | `invoice:draft` ya da `despatch:draft` | Test ve canlı | [api/documents/correction-draft.md](api/documents/correction-draft.md) |
| `GET /v1/documents/{id}/despatch-links` | İrsaliye–fatura bağları | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/despatch-links.md](api/documents/despatch-links.md) |
| `POST /v1/documents/{id}/despatch-links` | İrsaliye–fatura bağı kur | İleri | `document:link` | Test ve canlı | [api/documents/link-despatch.md](api/documents/link-despatch.md) |
| `DELETE /v1/documents/{id}/despatch-links/{otherId}` | İrsaliye–fatura bağını kaldır | İleri | `document:link` | Test ve canlı | [api/documents/unlink-despatch.md](api/documents/unlink-despatch.md) |
| `GET /v1/documents/{id}/detail` | Belge ayrıntısı | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/detail.md](api/documents/detail.md) |
| `GET /v1/documents/{id}/email-recipients` | Belge e-posta alıcı önerileri | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/email-recipients.md](api/documents/email-recipients.md) |
| `GET /v1/documents/{id}/envelope-aliases` | Belgenin zarf etiketleri | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/envelope-aliases.md](api/documents/envelope-aliases.md) |
| `GET /v1/documents/{id}/export` | Belgeyi dışa aktar | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/export.md](api/documents/export.md) |
| `GET /v1/documents/{id}/gib-cancellation` | GİB iptal taleplerini listele | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/gib-cancellations.md](api/documents/gib-cancellations.md) |
| `GET /v1/documents/{id}/legal-delivery` | Yasal iletim özeti | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/legal-delivery.md](api/documents/legal-delivery.md) |
| `POST /v1/documents/{id}/lock` | Belgeyi kilitle | İleri | `document:lock` | Test ve canlı | [api/documents/lock.md](api/documents/lock.md) |
| `DELETE /v1/documents/{id}/lock` | Belge kilidini kaldır | İleri | `document:lock` | Test ve canlı | [api/documents/unlock.md](api/documents/unlock.md) |
| `POST /v1/documents/{id}/receipt-reply` | Gelen irsaliyeye yanıt ver | Temel | `despatch:reply` | Test ve canlı | [api/documents/receipt-reply.md](api/documents/receipt-reply.md) |
| `POST /v1/documents/{id}/receipt-reply-cancel` | İrsaliye yanıtını iptal et | Temel | `despatch:reply` | Test ve canlı | [api/documents/receipt-reply-cancel.md](api/documents/receipt-reply-cancel.md) |
| `POST /v1/documents/{id}/receipt-reply-resend` | İrsaliye yanıtını yeniden gönder | Temel | `despatch:reply` | Test ve canlı | [api/documents/receipt-reply-resend.md](api/documents/receipt-reply-resend.md) |
| `POST /v1/documents/{id}/reject` | Gelen faturayı reddet | Temel | `invoice:reply` | Test ve canlı | [api/documents/reject.md](api/documents/reject.md) |
| `GET /v1/documents/{id}/replies` | Belgenin yanıtlarını listele | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/replies.md](api/documents/replies.md) |
| `GET /v1/documents/{id}/replies/{uuid}/export` | Yanıt belgesini dışa aktar | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/reply-export.md](api/documents/reply-export.md) |
| `POST /v1/documents/{id}/reply-cancel` | Ticari yanıtı iptal et | Temel | `invoice:reply` | Test ve canlı | [api/documents/reply-cancel.md](api/documents/reply-cancel.md) |
| `POST /v1/documents/{id}/reply-resend` | Ticari yanıtı yeniden gönder | Temel | `invoice:reply` | Test ve canlı | [api/documents/reply-resend.md](api/documents/reply-resend.md) |
| `GET /v1/documents/{id}/report` | Belgenin raporlarını getir | Temel | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/report.md](api/documents/report.md) |
| `POST /v1/documents/{id}/resend` | Belgeyi yeniden gönder | Temel | `document:send` | Test ve canlı | [api/documents/resend.md](api/documents/resend.md) |
| `GET /v1/documents/{id}/return-links` | İade bağları | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/return-links.md](api/documents/return-links.md) |
| `POST /v1/documents/{id}/return-links` | İade bağı kur | İleri | `document:link` | Test ve canlı | [api/documents/link-return.md](api/documents/link-return.md) |
| `DELETE /v1/documents/{id}/return-links/{referencedId}` | İade bağını kaldır | İleri | `document:link` | Test ve canlı | [api/documents/unlink-return.md](api/documents/unlink-return.md) |
| `GET /v1/documents/{id}/taxes` | Belgenin vergi dökümü | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/taxes.md](api/documents/taxes.md) |
| `POST /v1/documents/branch` | Belgeleri başka şubeye taşı | İleri | `document:move_branch` | Test ve canlı | [api/documents/move-branch.md](api/documents/move-branch.md) |
| `POST /v1/documents/bulk-lock` | Belgeleri toplu kilitle | İleri | `document:lock` | Test ve canlı | [api/documents/bulk-lock.md](api/documents/bulk-lock.md) |
| `POST /v1/documents/export` | Belgeleri toplu dışa aktar | Temel | `document:export` | Test ve canlı | [api/documents/bulk-export.md](api/documents/bulk-export.md) |
| `POST /v1/documents/mark` | Belgeleri toplu işaretle | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/mark.md](api/documents/mark.md) |
| `POST /v1/documents/preview` | Belgeyi doğrula ve önizle | Temel | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/documents/preview.md](api/documents/preview.md) |
| `GET /v1/documents/stats` | Belge istatistikleri | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/documents/stats.md](api/documents/stats.md) |
| `GET /v1/earsiv/report-batches` | e-Arşiv rapor paketlerini listele | İleri | `gib_report:manage` | Test ve canlı | [api/documents/earsiv-batches.md](api/documents/earsiv-batches.md) |
| `GET /v1/earsiv/report-batches/{id}/export` | e-Arşiv rapor paketini indir | İleri | `gib_report:manage` | Test ve canlı | [api/documents/earsiv-batch-export.md](api/documents/earsiv-batch-export.md) |
| `POST /v1/earsiv/report-runs` | e-Arşiv rapor koşumu başlat | İleri | `gib_report:manage` | Test ve canlı | [api/documents/earsiv-report-run.md](api/documents/earsiv-report-run.md) |

## Seriler ve şablonlar

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/series` | Serileri listele | Temel | `series:view`, `series:manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/series/list.md](api/series/list.md) |
| `POST /v1/series` | Seri tanımla | İleri | `series:manage` | Test ve canlı | [api/series/create.md](api/series/create.md) |
| `GET /v1/series/{id}` | Seriyi getir | İleri | `series:view`, `series:manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/series/get.md](api/series/get.md) |
| `PATCH /v1/series/{id}` | Seriyi etkinleştir ya da durdur | İleri | `series:manage` | Test ve canlı | [api/series/update.md](api/series/update.md) |
| `DELETE /v1/series/{id}` | Seriyi sil | İleri | `series:manage` | Test ve canlı | [api/series/delete.md](api/series/delete.md) |
| `POST /v1/series/{id}/default` | Varsayılan seri yap | İleri | `series:manage` | Test ve canlı | [api/series/set-default.md](api/series/set-default.md) |
| `POST /v1/series/{id}/seed` | Kaldığınız numarayı beyan et | İleri | `series:manage` | Test ve canlı | [api/series/seed.md](api/series/seed.md) |
| `GET /v1/view-templates/choices` | Şablon seçeneklerini listele | Temel | `template:manage`, `template:manage_company`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/templates/choices.md](api/templates/choices.md) |

## Şubeler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `PATCH /v1/branch-addresses/{id}` | Şube adresini güncelle | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/update-address.md](api/branches/update-address.md) |
| `DELETE /v1/branch-addresses/{id}` | Şube adresini sil | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/delete-address.md](api/branches/delete-address.md) |
| `PATCH /v1/branch-carriers/{id}` | Taşıyıcı tanımını güncelle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/update-carrier.md](api/branches/update-carrier.md) |
| `DELETE /v1/branch-carriers/{id}` | Taşıyıcı tanımını sil | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/delete-carrier.md](api/branches/delete-carrier.md) |
| `PATCH /v1/branch-drivers/{id}` | Şoför tanımını güncelle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/update-driver.md](api/branches/update-driver.md) |
| `DELETE /v1/branch-drivers/{id}` | Şoför tanımını sil | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/delete-driver.md](api/branches/delete-driver.md) |
| `PATCH /v1/branch-plates/{id}` | Plaka tanımını güncelle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/update-plate.md](api/branches/update-plate.md) |
| `DELETE /v1/branch-plates/{id}` | Plaka tanımını sil | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/delete-plate.md](api/branches/delete-plate.md) |
| `GET /v1/branches` | Şubeleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branches/list.md](api/branches/list.md) |
| `POST /v1/branches` | Şube oluştur | İleri | `branch:create` | Test ve canlı | [api/branches/create.md](api/branches/create.md) |
| `PATCH /v1/branches/{id}` | Şubeyi güncelle | İleri | `branch:manage` | Test ve canlı | [api/branches/update.md](api/branches/update.md) |
| `GET /v1/branches/{id}/addresses` | Şube adreslerini listele | İleri | `branch:profile_manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/branches/addresses.md](api/branches/addresses.md) |
| `POST /v1/branches/{id}/addresses` | Şube adresi ekle | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/add-address.md](api/branches/add-address.md) |
| `GET /v1/branches/{id}/carriers` | Şube taşıyıcılarını listele | İleri | `despatch_definition:manage` ya da `despatch:draft` | Test ve canlı | [api/branches/carriers.md](api/branches/carriers.md) |
| `POST /v1/branches/{id}/carriers` | Taşıyıcı tanımı ekle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/add-carrier.md](api/branches/add-carrier.md) |
| `GET /v1/branches/{id}/company-info` | Şube firma bilgisini getir | İleri | `branch:profile_manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/branches/company-info.md](api/branches/company-info.md) |
| `PUT /v1/branches/{id}/company-info` | Şube firma bilgisini kaydet | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/set-company-info.md](api/branches/set-company-info.md) |
| `GET /v1/branches/{id}/drivers` | Şube şoförlerini listele | İleri | `despatch_definition:manage` ya da `despatch:draft` | Test ve canlı | [api/branches/drivers.md](api/branches/drivers.md) |
| `POST /v1/branches/{id}/drivers` | Şoför tanımı ekle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/add-driver.md](api/branches/add-driver.md) |
| `GET /v1/branches/{id}/plates` | Şube plakalarını listele | İleri | `despatch_definition:manage` ya da `despatch:draft` | Test ve canlı | [api/branches/plates.md](api/branches/plates.md) |
| `POST /v1/branches/{id}/plates` | Plaka tanımı ekle | İleri | `despatch_definition:manage` | Test ve canlı | [api/branches/add-plate.md](api/branches/add-plate.md) |
| `GET /v1/branches/{id}/sender-aliases` | Şubenin gönderici etiketlerini listele | Gelişmiş | `alias:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/branches/sender-aliases.md](api/branches/sender-aliases.md) |
| `GET /v1/branches/{id}/sender-defaults` | Varsayılan gönderici etiketlerini getir | Gelişmiş | `alias:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/branches/sender-defaults.md](api/branches/sender-defaults.md) |
| `PUT /v1/branches/{id}/sender-defaults` | Varsayılan gönderici etiketini kaydet | Gelişmiş | `alias:manage` | Test ve canlı | [api/branches/set-sender-default.md](api/branches/set-sender-default.md) |
| `GET /v1/branches/{id}/sender-identifiers` | Gönderici ek tanımlayıcılarını getir | İleri | `branch:profile_manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/branches/sender-identifiers.md](api/branches/sender-identifiers.md) |
| `PUT /v1/branches/{id}/sender-identifiers` | Gönderici ek tanımlayıcısını kaydet | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/set-sender-identifier.md](api/branches/set-sender-identifier.md) |
| `DELETE /v1/branches/{id}/sender-identifiers/{scheme}` | Gönderici ek tanımlayıcısını sil | İleri | `branch:profile_manage` | Test ve canlı | [api/branches/delete-sender-identifier.md](api/branches/delete-sender-identifier.md) |
| `GET /v1/branches/stats` | Şube istatistiklerini getir | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/branches/stats.md](api/branches/stats.md) |
| `GET /v1/routing-rules` | Yönlendirme kurallarını listele | İleri | `routing:manage` | Test ve canlı | [api/branches/routing-rules.md](api/branches/routing-rules.md) |
| `POST /v1/routing-rules` | Yönlendirme kuralı oluştur | İleri | `routing:manage` | Test ve canlı | [api/branches/create-routing-rule.md](api/branches/create-routing-rule.md) |
| `PATCH /v1/routing-rules/{id}` | Yönlendirme kuralını güncelle | İleri | `routing:manage` | Test ve canlı | [api/branches/update-routing-rule.md](api/branches/update-routing-rule.md) |
| `DELETE /v1/routing-rules/{id}` | Yönlendirme kuralını sil | İleri | `routing:manage` | Test ve canlı | [api/branches/delete-routing-rule.md](api/branches/delete-routing-rule.md) |
| `GET /v1/routing-rules/fields` | Kural alanlarını listele | İleri | `routing:manage` | Test ve canlı | [api/branches/routing-fields.md](api/branches/routing-fields.md) |
| `POST /v1/routing-rules/preview` | Yönlendirme kuralını önizle | İleri | `routing:manage` | Test ve canlı | [api/branches/preview-routing-rule.md](api/branches/preview-routing-rule.md) |
| `GET /v1/routing-rules/suggestions` | Kural önerilerini al | İleri | `routing:manage` | Test ve canlı | [api/branches/routing-suggestions.md](api/branches/routing-suggestions.md) |

## Taslaklar

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/despatch-candidates` | Faturalanacak irsaliyeler | İleri | `despatch:view_out` | Test ve canlı | [api/drafts/despatch-candidates.md](api/drafts/despatch-candidates.md) |
| `GET /v1/documents/{id}/copy-source` | Belgenin kaynak taslağı | İleri | `invoice:draft` | Test ve canlı | [api/drafts/copy-source.md](api/drafts/copy-source.md) |
| `GET /v1/edocuments/definitions/snapshot` | Tanım kataloğu | İleri | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/definitions.md](api/drafts/definitions.md) |
| `GET /v1/edocuments/drafts` | Taslakları listele | Temel | `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/list.md](api/drafts/list.md) |
| `POST /v1/edocuments/drafts` | Taslak oluştur | Temel | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/create.md](api/drafts/create.md) |
| `GET /v1/edocuments/drafts/{id}` | Tek taslağı getir | Temel | `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/get.md](api/drafts/get.md) |
| `PATCH /v1/edocuments/drafts/{id}` | Taslağı güncelle | Temel | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/update.md](api/drafts/update.md) |
| `DELETE /v1/edocuments/drafts/{id}` | Taslağı sil | Temel | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/delete.md](api/drafts/delete.md) |
| `PUT /v1/edocuments/drafts/{id}/assignee` | Taslağı birine ata | İleri | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/assign.md](api/drafts/assign.md) |
| `GET /v1/edocuments/drafts/{id}/changes` | Taslak değişiklik geçmişi | İleri | `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/changes.md](api/drafts/changes.md) |
| `POST /v1/edocuments/drafts/{id}/convert` | Taslağı belgeye bağla | Temel | `invoice:send`, `despatch:send`, `smm:send` ya da `mm:send` | Test ve canlı | [api/drafts/convert.md](api/drafts/convert.md) |
| `POST /v1/edocuments/drafts/{id}/lock` | Taslağı kilitle | İleri | `draft:lock` | Test ve canlı | [api/drafts/lock.md](api/drafts/lock.md) |
| `DELETE /v1/edocuments/drafts/{id}/lock` | Taslak kilidini kaldır | İleri | `draft:lock` | Test ve canlı | [api/drafts/unlock.md](api/drafts/unlock.md) |
| `GET /v1/edocuments/drafts/{id}/preview` | Taslağı önizle | Temel | `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/preview.md](api/drafts/preview.md) |
| `POST /v1/edocuments/drafts/{id}/send` | Taslağı gönder | Temel | `invoice:send`, `despatch:send`, `smm:send` ya da `mm:send` | Test ve canlı | [api/drafts/send.md](api/drafts/send.md) |
| `POST /v1/edocuments/drafts/{id}/tags` | Taslak etiketlerini güncelle | İleri | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/tags.md](api/drafts/tags.md) |
| `POST /v1/edocuments/drafts/bulk-delete` | Taslakları toplu sil | Temel | `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/drafts/bulk-delete.md](api/drafts/bulk-delete.md) |
| `POST /v1/edocuments/drafts/bulk-lock` | Taslakları toplu kilitle | İleri | `draft:lock` | Test ve canlı | [api/drafts/bulk-lock.md](api/drafts/bulk-lock.md) |
| `GET /v1/return-candidates` | İade edilebilecek belgeler | İleri | `invoice:draft` | Test ve canlı | [api/drafts/return-candidates.md](api/drafts/return-candidates.md) |

## Kalemler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `PATCH /v1/item-adjustments/{id}` | Stok düzeltmesini güncelle | İleri | `item:stock_adjust` | Test ve canlı | [api/items/update-adjustment.md](api/items/update-adjustment.md) |
| `DELETE /v1/item-adjustments/{id}` | Stok düzeltmesini sil | İleri | `item:stock_adjust` | Test ve canlı | [api/items/delete-adjustment.md](api/items/delete-adjustment.md) |
| `POST /v1/item-adjustments/bulk` | Toplu stok düzeltmesi | İleri | `item:stock_adjust` | Test ve canlı | [api/items/bulk-adjustments.md](api/items/bulk-adjustments.md) |
| `GET /v1/item-attributes` | Kalem özelliklerini listele | İleri | `item:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/items/list-attributes.md](api/items/list-attributes.md) |
| `POST /v1/item-attributes` | Kalem özelliği tanımla | İleri | `item:attribute_manage` | Test ve canlı | [api/items/create-attribute.md](api/items/create-attribute.md) |
| `PATCH /v1/item-attributes/{id}` | Kalem özelliğini güncelle | İleri | `item:attribute_manage` | Test ve canlı | [api/items/update-attribute.md](api/items/update-attribute.md) |
| `DELETE /v1/item-attributes/{id}` | Kalem özelliğini sil | İleri | `item:attribute_manage` | Test ve canlı | [api/items/delete-attribute.md](api/items/delete-attribute.md) |
| `PUT /v1/item-attributes/order` | Kalem özelliklerini sırala | İleri | `item:attribute_manage` | Test ve canlı | [api/items/order-attributes.md](api/items/order-attributes.md) |
| `PATCH /v1/item-conversions/{id}` | Birim çevrimini güncelle | İleri | `item:manage` | Test ve canlı | [api/items/update-conversion.md](api/items/update-conversion.md) |
| `DELETE /v1/item-conversions/{id}` | Birim çevrimini sil | İleri | `item:manage` | Test ve canlı | [api/items/delete-conversion.md](api/items/delete-conversion.md) |
| `GET /v1/item-reports/double-count` | İki kez sayılan hareket önerileri | İleri | `item:merge` | Test ve canlı | [api/items/double-count.md](api/items/double-count.md) |
| `GET /v1/item-reports/movements` | Stok hareket raporu | İleri | `item:view` | Test ve canlı | [api/items/movement-report.md](api/items/movement-report.md) |
| `GET /v1/item-reports/profit` | Brüt kâr raporu | İleri | `item:view_cost` | Test ve canlı | [api/items/profit-report.md](api/items/profit-report.md) |
| `GET /v1/item-reports/similar-items` | Benzer kalem çiftleri | İleri | `item:merge` | Test ve canlı | [api/items/similar-pairs.md](api/items/similar-pairs.md) |
| `GET /v1/item-reports/stock` | Dönemsel stok raporu | İleri | `item:view` | Test ve canlı | [api/items/stock-report.md](api/items/stock-report.md) |
| `GET /v1/items` | Kalemleri listele | İleri | `item:view` | Test ve canlı | [api/items/list.md](api/items/list.md) |
| `POST /v1/items` | Kalem aç | İleri | `item:manage` | Test ve canlı | [api/items/create.md](api/items/create.md) |
| `GET /v1/items/{id}` | Kalem getir | İleri | `item:view` | Test ve canlı | [api/items/get.md](api/items/get.md) |
| `PATCH /v1/items/{id}` | Kalemi güncelle | İleri | `item:manage` | Test ve canlı | [api/items/update.md](api/items/update.md) |
| `DELETE /v1/items/{id}` | Kalemi sil | İleri | `item:manage` | Test ve canlı | [api/items/delete.md](api/items/delete.md) |
| `POST /v1/items/{id}/adjustments` | Stok düzeltmesi ekle | İleri | `item:stock_adjust` | Test ve canlı | [api/items/add-adjustment.md](api/items/add-adjustment.md) |
| `PUT /v1/items/{id}/attributes/{definitionId}` | Kalem özellik değerini yaz | İleri | `item:manage` | Test ve canlı | [api/items/set-attribute-value.md](api/items/set-attribute-value.md) |
| `DELETE /v1/items/{id}/attributes/{definitionId}` | Kalem özellik değerini sil | İleri | `item:manage` | Test ve canlı | [api/items/delete-attribute-value.md](api/items/delete-attribute-value.md) |
| `PUT /v1/items/{id}/branches/{branchId}` | Kalemin şube ayarını yaz | İleri | `item:manage` | Test ve canlı | [api/items/set-branch.md](api/items/set-branch.md) |
| `PUT /v1/items/{id}/branches/{branchId}/min-stock` | Şube minimum stoğunu yaz | İleri | `item:manage` | Test ve canlı | [api/items/set-min-stock.md](api/items/set-min-stock.md) |
| `POST /v1/items/{id}/conversions` | Birim çevrimi ekle | İleri | `item:manage` | Test ve canlı | [api/items/add-conversion.md](api/items/add-conversion.md) |
| `PUT /v1/items/{id}/flag` | Kalem bayrağını yaz | İleri | `item:manage` | Test ve canlı | [api/items/set-flag.md](api/items/set-flag.md) |
| `POST /v1/items/{id}/link` | Kalemi başka kaleme bağla | İleri | `item:merge` | Test ve canlı | [api/items/link.md](api/items/link.md) |
| `DELETE /v1/items/{id}/link` | Kalemin bağını kaldır | İleri | `item:merge` | Test ve canlı | [api/items/unlink.md](api/items/unlink.md) |
| `GET /v1/items/{id}/movements` | Kalem hareketleri | İleri | `item:view` | Test ve canlı | [api/items/movements.md](api/items/movements.md) |
| `GET /v1/items/{id}/parties` | Kalemin carileri | İleri | `item:view` | Test ve canlı | [api/items/parties.md](api/items/parties.md) |
| `GET /v1/items/{id}/price-history` | Kalem fiyat geçmişi | İleri | `item:view` | Test ve canlı | [api/items/price-history.md](api/items/price-history.md) |
| `GET /v1/items/{id}/similar` | Benzer kalemler | İleri | `item:view` | Test ve canlı | [api/items/similar.md](api/items/similar.md) |
| `POST /v1/items/{id}/tags` | Kalem etiketlerini değiştir | İleri | `item:manage` | Test ve canlı | [api/items/set-tags.md](api/items/set-tags.md) |
| `POST /v1/items/{id}/variants` | Varyant üret | İleri | `item:manage` | Test ve canlı | [api/items/create-variants.md](api/items/create-variants.md) |
| `POST /v1/items/import` | Kalemleri içe aktar | İleri | `item:import` | Test ve canlı | [api/items/import.md](api/items/import.md) |
| `GET /v1/items/picker` | Belge kalem seçicisi | İleri | `item:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft` | Test ve canlı | [api/items/picker.md](api/items/picker.md) |

## Cariler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/documents/{id}/payments` | Belgenin ödemelerini getir | İleri | `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view` | Test ve canlı | [api/parties/document-payments.md](api/parties/document-payments.md) |
| `GET /v1/parties` | Carileri listele | İleri | `party:view`, `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft` ya da `payment:record` | Test ve canlı | [api/parties/list.md](api/parties/list.md) |
| `POST /v1/parties` | Cari aç | İleri | `party:manage` | Test ve canlı | [api/parties/create.md](api/parties/create.md) |
| `GET /v1/parties/{id}` | Cariyi getir | İleri | `party:view`, `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft` ya da `payment:record` | Test ve canlı | [api/parties/get.md](api/parties/get.md) |
| `PATCH /v1/parties/{id}` | Cariyi güncelle | İleri | `party:manage` | Test ve canlı | [api/parties/update.md](api/parties/update.md) |
| `POST /v1/parties/{id}/addresses` | Cariye adres ekle | İleri | `party:manage` | Test ve canlı | [api/parties/add-address.md](api/parties/add-address.md) |
| `GET /v1/parties/{id}/balance` | Cari bakiyesini getir | İleri | `party:view_financials` | Test ve canlı | [api/parties/balance.md](api/parties/balance.md) |
| `POST /v1/parties/{id}/branch-links` | Cariyi şubeye aç | İleri | `party:branch_link` | Test ve canlı | [api/parties/link-branch.md](api/parties/link-branch.md) |
| `DELETE /v1/parties/{id}/branch-links/{branchId}` | Cari şube ilişkisini kaldır | İleri | `party:branch_link` | Test ve canlı | [api/parties/unlink-branch.md](api/parties/unlink-branch.md) |
| `POST /v1/parties/{id}/branch-lists/{list}` | Şube listesini oluştur | İleri | `party:manage` | Test ve canlı | [api/parties/own-branch-list.md](api/parties/own-branch-list.md) |
| `DELETE /v1/parties/{id}/branch-lists/{list}` | Firma listesine dön | İleri | `party:manage` | Test ve canlı | [api/parties/drop-branch-list.md](api/parties/drop-branch-list.md) |
| `POST /v1/parties/{id}/contacts` | Cariye kişi ekle | İleri | `party:manage` | Test ve canlı | [api/parties/add-contact.md](api/parties/add-contact.md) |
| `GET /v1/parties/{id}/email-recipients` | Cari e-posta önerilerini getir | İleri | `party:view`, `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft` ya da `payment:record` | Test ve canlı | [api/parties/email-recipients.md](api/parties/email-recipients.md) |
| `POST /v1/parties/{id}/identifiers` | Cari tanımlayıcısı yaz | İleri | `party:manage` | Test ve canlı | [api/parties/set-identifier.md](api/parties/set-identifier.md) |
| `GET /v1/parties/{id}/ledger` | Cari ekstresini getir | İleri | `party:view_financials` | Test ve canlı | [api/parties/ledger.md](api/parties/ledger.md) |
| `POST /v1/parties/{id}/notes` | Cariye not ekle | İleri | `party:manage` | Test ve canlı | [api/parties/add-note.md](api/parties/add-note.md) |
| `GET /v1/parties/{id}/statement.pdf` | Cari ekstresini PDF indir | İleri | `party:view_financials` | Test ve canlı | [api/parties/statement-pdf.md](api/parties/statement-pdf.md) |
| `POST /v1/parties/{id}/tags` | Cari etiketlerini değiştir | İleri | `party:manage` | Test ve canlı | [api/parties/set-tags.md](api/parties/set-tags.md) |
| `GET /v1/parties/{id}/timeline` | Cari zaman akışını getir | İleri | `party:view` | Test ve canlı | [api/parties/timeline.md](api/parties/timeline.md) |
| `GET /v1/parties/{id}/transactions` | Cari tahsilat ve tediyelerini listele | İleri | `party:view_financials` | Test ve canlı | [api/parties/list-transactions.md](api/parties/list-transactions.md) |
| `POST /v1/parties/{id}/transactions` | Tahsilat ya da tediye kaydet | İleri | `payment:record` | Test ve canlı | [api/parties/record-transaction.md](api/parties/record-transaction.md) |
| `GET /v1/parties/balances` | Cari bakiyelerini listele | İleri | `party:view_financials` | Test ve canlı | [api/parties/balances.md](api/parties/balances.md) |
| `GET /v1/parties/credit-status` | Kredi limiti durumunu listele | İleri | `party:view_financials` | Test ve canlı | [api/parties/credit-status.md](api/parties/credit-status.md) |
| `POST /v1/parties/import` | Carileri içe aktar | İleri | `party:import` | Test ve canlı | [api/parties/import.md](api/parties/import.md) |
| `PATCH /v1/party-addresses/{id}` | Cari adresini güncelle | İleri | `party:manage` | Test ve canlı | [api/parties/update-address.md](api/parties/update-address.md) |
| `DELETE /v1/party-addresses/{id}` | Cari adresini sil | İleri | `party:manage` | Test ve canlı | [api/parties/delete-address.md](api/parties/delete-address.md) |
| `PATCH /v1/party-contacts/{id}` | Cari kişisini güncelle | İleri | `party:manage` | Test ve canlı | [api/parties/update-contact.md](api/parties/update-contact.md) |
| `DELETE /v1/party-contacts/{id}` | Cari kişisini sil | İleri | `party:manage` | Test ve canlı | [api/parties/delete-contact.md](api/parties/delete-contact.md) |
| `PATCH /v1/party-identifiers/{id}` | Cari tanımlayıcısını güncelle | İleri | `party:manage` | Test ve canlı | [api/parties/update-identifier.md](api/parties/update-identifier.md) |
| `DELETE /v1/party-identifiers/{id}` | Cari tanımlayıcısını sil | İleri | `party:manage` | Test ve canlı | [api/parties/delete-identifier.md](api/parties/delete-identifier.md) |
| `DELETE /v1/party-notes/{id}` | Cari notunu sil | İleri | `party:manage` | Test ve canlı | [api/parties/delete-note.md](api/parties/delete-note.md) |
| `GET /v1/party-transactions/{id}` | Tahsilat ya da tediyeyi getir | İleri | `party:view_financials` | Test ve canlı | [api/parties/get-transaction.md](api/parties/get-transaction.md) |
| `DELETE /v1/party-transactions/{id}` | Tahsilat ya da tediyeyi sil | İleri | `payment:record` | Test ve canlı | [api/parties/delete-transaction.md](api/parties/delete-transaction.md) |

## Coğrafya ve kur

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/geo/countries` | Ülkeleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/countries.md](api/geo/countries.md) |
| `GET /v1/geo/districts` | Tüm ilçeleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/districts.md](api/geo/districts.md) |
| `GET /v1/geo/districts/{districtId}/neighborhoods` | İlçenin mahallelerini listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/neighborhoods.md](api/geo/neighborhoods.md) |
| `GET /v1/geo/neighborhoods/search` | Mahalle ara | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/search-neighborhoods.md](api/geo/search-neighborhoods.md) |
| `GET /v1/geo/province-code` | İl plaka kodunu bul | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/province-code.md](api/geo/province-code.md) |
| `GET /v1/geo/provinces` | İlleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/provinces.md](api/geo/provinces.md) |
| `GET /v1/geo/provinces/{plateCode}/districts` | İlin ilçelerini listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/province-districts.md](api/geo/province-districts.md) |
| `GET /v1/geo/provinces/{plateCode}/tax-offices` | İlin vergi dairelerini listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/tax-offices.md](api/geo/tax-offices.md) |
| `GET /v1/geo/tax-offices/search` | Vergi dairesi ara | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/geo/search-tax-offices.md](api/geo/search-tax-offices.md) |
| `GET /v1/tcmb/latest` | Son TCMB kurlarını getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/fx/latest.md](api/fx/latest.md) |
| `GET /v1/tcmb/rates` | Günlük TCMB kurunu getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/fx/rate.md](api/fx/rate.md) |

## Webhook abonelikleri

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/webhooks` | Webhook aboneliklerini listele | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/list.md](api/webhooks/list.md) |
| `POST /v1/webhooks` | Webhook aboneliği oluştur | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/create.md](api/webhooks/create.md) |
| `GET /v1/webhooks/{id}` | Webhook aboneliğini getir | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/get.md](api/webhooks/get.md) |
| `DELETE /v1/webhooks/{id}` | Webhook aboneliğini sil | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/delete.md](api/webhooks/delete.md) |
| `GET /v1/webhooks/{id}/deliveries` | Teslimleri listele | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/deliveries.md](api/webhooks/deliveries.md) |
| `POST /v1/webhooks/{id}/deliveries/{runId}/redeliver` | Teslimi yeniden gönder | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/redeliver.md](api/webhooks/redeliver.md) |
| `POST /v1/webhooks/{id}/disable` | Webhook aboneliğini kapat | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/disable.md](api/webhooks/disable.md) |
| `POST /v1/webhooks/{id}/enable` | Webhook aboneliğini aç | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/enable.md](api/webhooks/enable.md) |
| `POST /v1/webhooks/{id}/rotate-secret` | İmza sırrını yenile | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/rotate-secret.md](api/webhooks/rotate-secret.md) |
| `POST /v1/webhooks/{id}/test` | Deneme olayı gönder | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/test.md](api/webhooks/test.md) |
| `GET /v1/webhooks/events` | Webhook olaylarını listele | Temel | `webhook:manage` | Test ve canlı | [api/webhooks/events.md](api/webhooks/events.md) |

## Kimlik ve API anahtarı

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/apikeys` | API anahtarlarını listele | Temel | `apikey:manage` | Test ve canlı | [api/identity/api-keys.md](api/identity/api-keys.md) |
| `GET /v1/auth/whoami` | Kim olduğumu getir | Temel | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/identity/whoami.md](api/identity/whoami.md) |
| `GET /v1/permissions` | İzinleri listele | Temel | `user:manage`, `user:manage_branch`, `role:manage` ya da `apikey:manage` | Test ve canlı | [api/identity/permissions.md](api/identity/permissions.md) |

## Klasör ve etiketler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `POST /v1/documents/assign-folder` | Belgeleri klasöre taşı | İleri | `document:organize` | Test ve canlı | [api/folders/assign.md](api/folders/assign.md) |
| `POST /v1/documents/tags` | Belge etiketlerini değiştir | İleri | `document:organize` | Test ve canlı | [api/tags/assign.md](api/tags/assign.md) |
| `GET /v1/folders` | Klasörleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/folders/list.md](api/folders/list.md) |
| `POST /v1/folders` | Klasör aç | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/folders/create.md](api/folders/create.md) |
| `PATCH /v1/folders/{id}` | Klasörü güncelle | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/folders/update.md](api/folders/update.md) |
| `DELETE /v1/folders/{id}` | Klasörü sil | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/folders/delete.md](api/folders/delete.md) |
| `POST /v1/folders/ensure` | Klasörü bul ya da aç | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/folders/ensure.md](api/folders/ensure.md) |
| `GET /v1/tags` | Etiketleri listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/tags/list.md](api/tags/list.md) |
| `POST /v1/tags` | Etiket aç | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/tags/create.md](api/tags/create.md) |
| `PATCH /v1/tags/{id}` | Etiketi güncelle | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/tags/update.md](api/tags/update.md) |
| `DELETE /v1/tags/{id}` | Etiketi sil | İleri | `metadata:manage` ya da `metadata:manage_company` | Test ve canlı | [api/tags/delete.md](api/tags/delete.md) |

## Paylaşım

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `POST /v1/share-links` | Paylaşım bağlantısı oluştur | İleri | `share:send_link` | Test ve canlı | [api/shares/link-create.md](api/shares/link-create.md) |
| `PATCH /v1/share-links/{id}` | Bağlantının süresini değiştir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/link-update.md](api/shares/link-update.md) |
| `POST /v1/share-links/{id}/reactivate` | Bağlantıyı yeniden aktifleştir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/link-reactivate.md](api/shares/link-reactivate.md) |
| `POST /v1/share-links/{id}/revoke` | Bağlantıyı iptal et | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/link-revoke.md](api/shares/link-revoke.md) |
| `GET /v1/share-links/{id}/url` | Bağlantı adresini getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/link-url.md](api/shares/link-url.md) |
| `POST /v1/share-links/revoke` | Bağlantıları toplu iptal et | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/link-bulk-revoke.md](api/shares/link-bulk-revoke.md) |
| `GET /v1/shares` | Paylaşımları listele | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/list.md](api/shares/list.md) |
| `POST /v1/shares` | Paylaşım oluştur | İleri | `share:send_email`, `share:send_in_app` ya da `share:record` | Test ve canlı | [api/shares/create.md](api/shares/create.md) |
| `GET /v1/shares/{id}` | Paylaşımı getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/shares/get.md](api/shares/get.md) |
| `GET /v1/shares/channels` | Paylaşım kanallarını listele | İleri | `share:send_email`, `share:send_in_app`, `share:record`, `share:send_link` ya da `share:manage` | Test ve canlı | [api/shares/channels.md](api/shares/channels.md) |
| `POST /v1/shares/resend` | Paylaşımları yeniden gönder | İleri | `share:send_email` ya da `share:send_in_app` | Test ve canlı | [api/shares/resend.md](api/shares/resend.md) |

## Marka

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/branding/logo` | Logoyu getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branding/logo.md](api/branding/logo.md) |
| `PUT /v1/branding/logo` | Logo yükle | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branding/logo-upload.md](api/branding/logo-upload.md) |
| `DELETE /v1/branding/logo` | Logoyu kaldır | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branding/logo-delete.md](api/branding/logo-delete.md) |
| `GET /v1/branding/logo/{id}/content` | Logo dosyasını indir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branding/logo-content.md](api/branding/logo-content.md) |
| `PATCH /v1/branding/logo/placement` | Logo yerleşimini güncelle | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/branding/logo-placement.md](api/branding/logo-placement.md) |

## Hesap ve kontör

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/access-status` | Erişim durumunu getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/account/access-status.md](api/account/access-status.md) |
| `GET /v1/capabilities` | Yetenekleri getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/account/capabilities.md](api/account/capabilities.md) |
| `GET /v1/contracts` | Sözleşmeleri listele | İleri | `contract:view` | Test ve canlı | [api/account/contracts.md](api/account/contracts.md) |
| `GET /v1/contracts/{id}/pdf` | Sözleşme PDF'ini indir | İleri | `contract:view` | Test ve canlı | [api/account/contract-pdf.md](api/account/contract-pdf.md) |
| `GET /v1/credit/daily` | Günlük kontör özetini getir | İleri | `billing:view` | Test ve canlı | [api/account/credit-daily.md](api/account/credit-daily.md) |
| `GET /v1/credit/entries` | Kontör hareketlerini listele | İleri | `billing:view` | Test ve canlı | [api/account/credit-entries.md](api/account/credit-entries.md) |
| `GET /v1/credit/lots` | Kontör lotlarını listele | İleri | `billing:view` | Test ve canlı | [api/account/credit-lots.md](api/account/credit-lots.md) |
| `GET /v1/credit/statements` | Aşım dökümlerini listele | İleri | `billing:view` | Test ve canlı | [api/account/credit-statements.md](api/account/credit-statements.md) |
| `GET /v1/credit/summary` | Kontör özetini getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/account/credit-summary.md](api/account/credit-summary.md) |
| `GET /v1/credit/usage` | Kontör kullanım kayıtlarını listele | İleri | `billing:view` | Test ve canlı | [api/account/credit-usage.md](api/account/credit-usage.md) |
| `GET /v1/pricing/email` | E-posta ücretini getir | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/account/price-email.md](api/account/price-email.md) |
| `GET /v1/pricing/quote` | Kontör teklifi al | İleri | İzin gerekmez (geçerli anahtar yeter) | Test ve canlı | [api/account/price-quote.md](api/account/price-quote.md) |

## Raporlar

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/report-runs` | Rapor kayıtlarını listele | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-list.md](api/reports/runs-list.md) |
| `POST /v1/report-runs` | Rapor üret | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-create.md](api/reports/runs-create.md) |
| `GET /v1/report-runs/{id}` | Rapor kaydını getir | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-get.md](api/reports/runs-get.md) |
| `DELETE /v1/report-runs/{id}` | Rapor kaydını sil | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-delete.md](api/reports/runs-delete.md) |
| `GET /v1/report-runs/{id}/export.pdf` | Rapor kaydını PDF indir | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-export-pdf.md](api/reports/runs-export-pdf.md) |
| `GET /v1/report-runs/{id}/export.xlsx` | Rapor kaydını Excel indir | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-export-xlsx.md](api/reports/runs-export-xlsx.md) |
| `POST /v1/report-runs/{id}/save-as-set` | Rapor kaydını sete çevir | İleri | `analytics:view` | Test ve canlı | [api/reports/runs-save-as-set.md](api/reports/runs-save-as-set.md) |
| `GET /v1/report-sets` | Rapor setlerini listele | İleri | `analytics:view` | Test ve canlı | [api/reports/sets-list.md](api/reports/sets-list.md) |
| `POST /v1/report-sets` | Rapor seti oluştur | İleri | `analytics:view` | Test ve canlı | [api/reports/sets-create.md](api/reports/sets-create.md) |
| `GET /v1/report-sets/{id}` | Rapor setini getir | İleri | `analytics:view` | Test ve canlı | [api/reports/sets-get.md](api/reports/sets-get.md) |
| `PATCH /v1/report-sets/{id}` | Rapor setini düzenle | İleri | `analytics:view` | Test ve canlı | [api/reports/sets-update.md](api/reports/sets-update.md) |
| `DELETE /v1/report-sets/{id}` | Rapor setini sil | İleri | `analytics:view` | Test ve canlı | [api/reports/sets-delete.md](api/reports/sets-delete.md) |
| `GET /v1/reports/catalog` | Rapor kataloğunu getir | İleri | `analytics:view` | Test ve canlı | [api/reports/catalog.md](api/reports/catalog.md) |
| `GET /v1/reports/filter-values` | Süzgeç değerlerini listele | İleri | `analytics:view` | Test ve canlı | [api/reports/filter-values.md](api/reports/filter-values.md) |
| `POST /v1/reports/preview` | Rapor önizlemesi al | İleri | `analytics:view` | Test ve canlı | [api/reports/preview.md](api/reports/preview.md) |
| `POST /v1/reports/rows` | Rapor satırlarını dök | İleri | `analytics:view` | Test ve canlı | [api/reports/rows.md](api/reports/rows.md) |

## Kullanıcılar ve roller

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/roles` | Rolleri listele | Gelişmiş | `user:manage`, `user:manage_branch`, `role:manage` ya da `advisor:manage` | Test ve canlı | [api/roles/list.md](api/roles/list.md) |
| `GET /v1/users` | Kullanıcıları listele | Gelişmiş | `user:manage` ya da `user:manage_branch` | Test ve canlı | [api/users/list.md](api/users/list.md) |
| `GET /v1/users/directory` | Kullanıcı dizinini getir | Gelişmiş | `automation:manage` | Test ve canlı | [api/users/directory.md](api/users/directory.md) |
| `GET /v1/users/lookup` | Kullanıcıyı kullanıcı adıyla bul | Gelişmiş | `user:manage` ya da `user:manage_branch` | Test ve canlı | [api/users/lookup.md](api/users/lookup.md) |

## Denetim kayıtları

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/audit-events` | Denetim kayıtlarını listele | Gelişmiş | `audit:view` | Test ve canlı | [api/audit/list.md](api/audit/list.md) |
| `GET /v1/audit-events/facets` | Denetim süzgeç seçeneklerini getir | Gelişmiş | `audit:view` | Test ve canlı | [api/audit/facets.md](api/audit/facets.md) |
| `GET /v1/audit-events/older` | Eski denetim kayıtlarını listele | Gelişmiş | `audit:view` | Test ve canlı | [api/audit/older.md](api/audit/older.md) |

## Müşavirler

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/advisors` | Müşavir bağlantılarını listele | Gelişmiş | `advisor:view` | Test ve canlı | [api/advisors/list.md](api/advisors/list.md) |
| `POST /v1/advisors/{id}/cancel` | Bağlantı talebini geri çek | Gelişmiş | `advisor:manage` | Test ve canlı | [api/advisors/cancel.md](api/advisors/cancel.md) |
| `POST /v1/advisors/{id}/end` | Müşavir bağlantısını sonlandır | Gelişmiş | `advisor:manage` | Test ve canlı | [api/advisors/end.md](api/advisors/end.md) |
| `POST /v1/advisors/{id}/reject` | Büronun bağlantı talebini reddet | Gelişmiş | `advisor:manage` | Test ve canlı | [api/advisors/reject.md](api/advisors/reject.md) |
| `POST /v1/advisors/lookup` | Müşavir bürosu ara | Gelişmiş | `advisor:manage` | Test ve canlı | [api/advisors/lookup.md](api/advisors/lookup.md) |

## GİB hesabı

| Yöntem ve yol | Başlık | Kademe | İzin | Ortam | Dosya |
| --- | --- | --- | --- | --- | --- |
| `GET /v1/account/aliases` | Şubenin GİB etiketlerini listele | Gelişmiş | `alias:view` | Test ve canlı | [api/gib/aliases.md](api/gib/aliases.md) |
| `POST /v1/account/list` | GİB hesap işlemlerini listele | Gelişmiş | `alias:view` | Test ve canlı | [api/gib/operations.md](api/gib/operations.md) |
| `POST /v1/gib/basvuru/sorgula` | GİB e-Fatura başvurusunu sorgula | Gelişmiş | `alias:manage` | Test ve canlı | [api/gib/application-status.md](api/gib/application-status.md) |
