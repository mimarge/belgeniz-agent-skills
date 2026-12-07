# JSON ile belge gönderme

> Belgeyi UBL XML yerine sade bir JSON olarak gönderirsiniz; türü, kanalı ve göndericiyi sunucu çözer, XML'i kurar ve doğrular.

`POST /v1/documents` belgeyi iki biçimde alır: UBL XML (`payloadBase64`) ya da JSON (`document`). İkisini aynı istekte veremezsiniz (`400 PAYLOAD_AMBIGUOUS`). JSON gönderdiğinizde sunucu belge türünü, kanalı (e-Fatura ya da e-Arşiv gibi) ve göndericiyi çözer, XML'i katı doğrulamayla kurar; sonrası XML gönderimiyle aynıdır (seri, şablon, numaralandırma, `202`).

> [!KART] Belgenizin JSON'unu portaldan alın
> Portalda belge oluşturma ekranında belgeyi doldurun (taslak), sağ paneldeki **İndir** menüsünden **JSON İndir**'i seçin. İnen dosya `document` alanına koyacağınız sade girdinin (json2ubl-ts girdisi) ta kendisidir; kendi entegrasyonunuz için örnek olarak kullanın. Menü fatura, e-İrsaliye, e-SMM ve e-MM ekranlarında vardır.
>
> - Dosya formun o anki hâlidir; kaydetmediğiniz değişiklikler de içindedir. Faturada senaryonun kapattığı bölümler dosyaya girmez (XML'e de girmez).
> - Dosyada `uuid` vardır: her yeni belge için yeni bir UUID üretin.
> - Dosyada gönderici bloğu (`sender`; e-SMM'de `supplier`, e-MM'de `issuer`) vardır. Silebilirsiniz; sunucu göndericiyi firmanızın ve şubenizin bilgilerinden doldurur. Bırakırsanız VKN/TCKN API anahtarınızın firmasıyla aynı olmalıdır (aksi `400 SENDER_TAX_ID_MISMATCH`).

## JSON biçimi

`document`, açık kaynak [**json2ubl-ts**](https://www.npmjs.com/package/json2ubl-ts) kütüphanesinin sade girdi biçimidir (MIT lisanslı).

**Kurulum:** kütüphaneyi kurmanız zorunlu değildir; sunucu JSON'u kendisi işler. Kütüphane TypeScript tipleri ve istemci tarafı doğrulama için yararlıdır: JSON'u kendi tarafınızda üretip göndermeden önce doğrularsanız hataları istek atmadan yakalarsınız. Sunucu şu an 5.3.1 sürümünü kullanır; aynı ana sürümle (5.x) çalışın, sürümü sabitlemenizi öneririz.

```bash
# npm
npm install json2ubl-ts@5.3.1
# pnpm
pnpm add json2ubl-ts@5.3.1
# yarn
yarn add json2ubl-ts@5.3.1
```

| Tür | Girdi tipi | Taraflar | Numara |
| --- | --- | --- | --- |
| `FATURA` | `SimpleInvoiceInput` | `sender` → `customer` | `id` |
| `IRSALIYE` | `SimpleDespatchInput` | `sender` → `customer` | `id` |
| `SMM` | `SimpleSelfEmployedVoucherInput` | `supplier` → `customer` | `documentNumber` |
| `MM` | `SimpleProducerReceiptInput` | `issuer` → `producer` | `documentNumber` |

"Tür" `documentType` değeridir: `FATURA` fatura (e-Fatura ya da e-Arşiv; kanal ayrımı aşağıda, "Belge türü ve kanal" bölümünde), `IRSALIYE` e-İrsaliye, `SMM` e-SMM, `MM` e-MM. "Girdi tipi" json2ubl-ts'teki TypeScript tipidir; "Taraflar" gönderici → alıcı alanlarıdır. Alanların tam listesi ve tipleri kütüphanenin tip tanımlarındadır.

Numara alanını boş bırakın: numarayı sunucu, belgenin gideceği kanalın serisinden verir. Bkz. [Seri ve şablon](guide-docs-series-and-templates.md).

## uuid zorunlu

Her belgede `uuid` (ETTN) olmalıdır. Eksikse `400 DOCUMENT_INVALID` alırsınız. Aynı `uuid` ve aynı JSON ile yapılan tekrar yeni belge açmaz; yanıt `"replayed": true` taşır. Aşağıdaki örneklerin `uuid` değerleri yalnız örnektir: her belge için yeni bir UUID üretin (ör. `uuidgen`).

## Belge türü ve kanal

### Tür

`documentType` isteğe bağlıdır ve dört değer alır: `FATURA`, `IRSALIYE`, `SMM`, `MM`. Eski adlar (`EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM`) bu uçta kabul edilmez: `400 DOCUMENT_TYPE_INVALID`.

`documentType` vermezseniz tür `document.profile`'dan çözülür:

1. Fatura profilleri (`TEMELFATURA`, `TICARIFATURA`, `EARSIVFATURA` ve diğerleri) → `FATURA`.
2. `TEMELIRSALIYE`, `HKSIRSALIYE`, `IDISIRSALIYE` → `IRSALIYE`.
3. `EARSIVBELGE` → gövdeden: `supplier` varsa `SMM`, `issuer` (ya da `producer`) varsa `MM`. İkisi de yoksa ya da ikisi birden varsa `400 DOCUMENT_TYPE_UNDETERMINED`.
4. Profil de yoksa `FATURA`.

Tür ile profil çelişirse `400 DOCUMENT_TYPE_CONFLICT`, tanınmayan profilde `400 PROFILE_INVALID` alırsınız. `documentType` yalnız JSON gövdesinde geçerlidir; XML'le birlikte verirseniz `400 PARAM_NOT_APPLICABLE`.

### Kanal

Kanalı siz seçmezsiniz. İrsaliye e-İrsaliye'den, SMM e-SMM'den, MM e-MM'den gider. Faturada sunucu gönderim anında alıcıyı GİB e-Fatura sicilinde belge tarihiyle sorgular:

- Alıcı sicilde kayıtlı ve hesabı açıksa fatura **e-Fatura**'dan gider. `EARSIVFATURA` dışındaki her fatura profili geçerlidir (`IHRACAT`, `YOLCUBERABERFATURA`, `KAMU` dahil).
- Değilse fatura **e-Arşiv**'den gider ve profil `EARSIVFATURA` olur; gönderdiğiniz profil ne olursa olsun.

Sicil servisine ulaşılamazsa gönderim `503 GIB_USERLIST_UNAVAILABLE`, sorgu reddedilirse `400 SICIL_QUERY_REJECTED` döner.

Göndermeden önce alıcının hangi kanaldan alacağını görmek için [mükellefiyet ucunu](api/registry/lookup.md) kullanın.

> [!NOT]
> `liability` alanı kaldırıldı. Gönderirseniz `400 PARAM_REMOVED` alırsınız; alanı silin.

### e-Fatura profili

Alıcı e-Fatura'daysa ve profil vermediyseniz (ya da `EARSIVFATURA` verdiyseniz) profil şu sırayla aranır; ilk dolu e-Fatura profili kullanılır:

1. Cari: alıcının cari kartındaki varsayılan e-Fatura profili.
2. Kullanıcı tercihi.
3. Şube tercihi.
4. Firma tercihi.
5. Sistem varsayılanı: `TICARIFATURA`.

API anahtarıyla gönderimde kullanıcı katmanı yoktur; sıra cari, şube, firma, sistem olur. İrsaliyede profil vermezseniz `TEMELIRSALIYE` kullanılır.

### e-Arşiv'de fatura tipi

Fatura e-Arşiv'e düştüğünde fatura tipi (`type`) `EARSIVFATURA` profilinde geçerli olmalıdır. Değilse (ör. `SARJ`, `SARJANLIK`, `TEVKIFATIADE`, `YTBTEVKIFATIADE`) `400 INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE` döner. Sunucu tipi kendiliğinden değiştirmez.

## Gönderici

Gönderici bloğu (`sender`; e-SMM'de `supplier`, e-MM'de `issuer`) isteğe bağlıdır ve kısmi verilebilir. Sunucu göndericiyi gönderim anında firmanızın ve şubenizin güncel bilgilerinden kurar; verdiğiniz alanlar bunların üzerine yazılır. Bu bilgiler eksikse ve siz de tamamlamadıysanız `400 SENDER_INVALID` alırsınız.

Gönderici VKN/TCKN'si her zaman API anahtarının firmasından gelir. Gövdede farklı bir değer verirseniz `400 SENDER_TAX_ID_MISMATCH`.

## Posta kutusu etiketleri

e-Fatura ve e-İrsaliye'de gönderici ve alıcı etiketlerini (alias) üst düzey `senderAlias` ve `receiverAlias` alanlarıyla verirsiniz. Gövdedeki `sender.alias` / `customer.alias` de geçer; ikisini birden farklı değerlerle verirseniz `400 ALIAS_CONFLICT`.

- Belge e-Arşiv, e-SMM ya da e-MM'den gidiyorsa etiket kullanılmaz: etiket verirseniz `400 ALIAS_NOT_APPLICABLE`.
- Etiket geçersizse `400 SENDER_ALIAS_INVALID` ya da `400 RECEIVER_ALIAS_INVALID` döner.

## Yanıt: `resolved`

`202` yanıtındaki `resolved` nesnesi sunucunun kararını gösterir:

```json
{
  "ettn": "c8053edc-678f-4b73-8f20-c3faa3beb5ab",
  "resolved": {
    "documentType": "FATURA",
    "profile": "EARSIVFATURA",
    "channel": "EARSIV",
    "channelSource": "registry",
    "notes": [
      { "code": "GIVEN_PROFILE_REPLACED_NOT_REGISTERED", "message": "Alıcı e-Fatura mükellefi değil; TEMELFATURA yerine EARSIVFATURA kullanıldı." }
    ]
  }
}
```

- `channel`: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM` ya da `EMM`.
- `channelSource`: `registry` kanal sicilden ya da türden kesin çıktı; `assumed` sicil durumu bilinmediği için varsayıldı.
- `series`, `template`: kanala göre seçilen seri ve şablon (seçim yapıldıysa); `source` değeri `given` (sizin verdiğiniz) ya da `channelDefault`.
- `notes`: Kararı değiştiren ya da açıklayan notlar. `message` Türkçedir, kullanıcıya gösterilebilir.

### `resolved.notes` kodları

| Kod | Anlamı |
| --- | --- |
| `GIVEN_PROFILE_REPLACED_REGISTERED` | Alıcı e-Fatura'da; verdiğiniz `EARSIVFATURA` yerine e-Fatura profili seçildi. |
| `GIVEN_PROFILE_REPLACED_NOT_REGISTERED` | Alıcı e-Fatura'da değil; verdiğiniz profil yerine `EARSIVFATURA` kullanıldı. |
| `PROFILE_FROM_PREFERENCE` | Profil tercih sırasından alındı; ileti hangi katman olduğunu söyler. |
| `PREFERENCE_SKIPPED` | Tercih sırasındaki bir değer e-Fatura profili değildi; atlandı. |
| `PROFILE_SYSTEM_DEFAULT` | Hiçbir katmanda tercih yok; `TICARIFATURA` kullanıldı. |
| `CHANNEL_ASSUMED` | Alıcının sicil durumu bilinmiyor; kanal verilen profilden ya da tercihten varsayıldı. |
| `SERIES_REPLACED_FOR_CHANNEL` | Verdiğiniz seri başka bir kanalın serisi; çözülen kanalın varsayılan serisi kullanıldı. |
| `TEMPLATE_REPLACED_FOR_CHANNEL` | Verdiğiniz şablon başka bir kanalın şablonu; çözülen kanalın varsayılan şablonu kullanıldı. |
| `NO_DEFAULT_SERIES` | Yalnız belge araçlarında: çözülen kanalda kullanımda seri yok. Gönderimde bu durum `409` döner. |
| `SERIES_LOOKUP_REJECTED` | Yalnız belge araçlarında: seri listesi alınamadı. Gönderimde `400` döner. |
| `SERIES_UNAVAILABLE` | Yalnız belge araçlarında: seri defterine ulaşılamadı. Gönderimde `503` döner. |
| `INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE` | Yalnız taslak önizlemesinde: fatura tipi e-Arşiv'de geçersiz. Gönderimde `400` döner. |

## Seri ve şablon kanala göre

Seri ve şablon kanala bağlıdır: e-Fatura serisi e-Arşiv'de kullanılmaz. Kanal gönderimde çözüldüğü için:

- Verdiğiniz seri ya da şablon çözülen kanala uyuyorsa o kullanılır.
- Uymuyorsa çözülen kanalın varsayılanı ("Kullanıma al" ile işaretli olan) kullanılır ve `resolved.notes` bunu bildirir.
- O kanalda kullanımda seri yoksa `409 NO_DEFAULT_SERIES` döner (ör. alıcı e-Arşiv'de ama e-Arşiv için kullanıma alınmış seri yok).
- Numarası verilmiş belgede seri seçimi yapılmaz.

Ayrıntı: [Seri ve şablon](guide-docs-series-and-templates.md).

## Örnekler

Her örnek, `POST /v1/documents` gövdesinin tamamıdır. Dosyaya kaydedip gönderebilirsiniz:

```bash
curl -X POST "$BELGENIZ_API_URL/v1/documents" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d @belge.json
```

`$BELGENIZ_API_URL` ortamın taban adresidir; değeri için bkz. [Test ve canlı ortam](guide-docs-test-and-live.md). Taraf bilgilerini (VKN, ad, adres) kendi değerlerinizle değiştirin.

### Fatura

Alıcı e-Fatura'daysa `TEMELFATURA` ile e-Fatura'dan, değilse `EARSIVFATURA` ile e-Arşiv'den gider. Gönderici verilmediği için firma ve şube bilgilerinizden kurulur:

```json
{
  "documentType": "FATURA",
  "document": {
    "uuid": "c8053edc-678f-4b73-8f20-c3faa3beb5ab",
    "datetime": "2026-12-03T10:00:00",
    "profile": "TEMELFATURA",
    "type": "SATIS",
    "currencyCode": "TRY",
    "customer": { "taxNumber": "9876543210", "name": "Alıcı Ltd.", "taxOffice": "Beşiktaş", "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul" },
    "lines": [{ "name": "Palet", "quantity": 4, "unitCode": "C62", "price": 150, "kdvPercent": 20 }]
  }
}
```

`profile`'ı da silebilirsiniz: alıcı e-Fatura'daysa profil tercih sırasından gelir.

### e-İrsaliye

```json
{
  "documentType": "IRSALIYE",
  "document": {
    "uuid": "e2d4c6b8-1a3f-4e5d-9c7b-2f4e6d8c0a1b",
    "datetime": "2026-12-03T09:30:00",
    "profile": "TEMELIRSALIYE",
    "type": "SEVK",
    "customer": { "taxNumber": "9876543210", "name": "Alıcı Ltd.", "taxOffice": "Beşiktaş", "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul" },
    "shipment": {
      "actualDespatchDatetime": "2026-12-03T10:00:00",
      "deliveryAddress": { "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul", "country": "Türkiye", "zipCode": "34100" },
      "licensePlates": [{ "value": "34ABC123", "scheme": "PLAKA" }],
      "drivers": [{ "firstName": "Ali", "familyName": "Veli", "nationalityId": "11111111110" }]
    },
    "lines": [{ "name": "Çelik Profil", "quantity": 10, "unitCode": "C62" }]
  }
}
```

### e-SMM

```json
{
  "documentType": "SMM",
  "document": {
    "uuid": "7a9c1e3f-5b2d-4c8e-a6f0-1d3b5c7e9f2a",
    "datetime": "2026-12-03T09:30:00",
    "currencyCode": "TRY",
    "supplier": { "name": "Erbap Av. Ayşe" },
    "customer": { "taxNumber": "9876543210", "name": "Hizmeti Alan Ltd.", "taxOffice": "Beşiktaş", "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul" },
    "lines": [{ "name": "Danışmanlık", "quantity": 1, "unitCode": "C62", "price": 1000, "kdvPercent": 20, "incomeTaxWithholdingPercent": 20 }]
  }
}
```

Bu örnekte `supplier` yalnız adı taşır; diğer alanlar firma ve şube bilgilerinizden tamamlanır.

### e-MM

```json
{
  "documentType": "MM",
  "document": {
    "uuid": "3f5e7d9c-2b4a-4d6f-8e1c-9a7b5c3d1e0f",
    "datetime": "2026-12-03T09:30:00",
    "currencyCode": "TRY",
    "producer": { "taxNumber": "98765432101", "name": "Müstahsil Ahmet", "address": "Köy Yolu 3", "district": "Akçakoca", "city": "Düzce" },
    "lines": [{ "name": "Fındık", "quantity": 100, "unitCode": "KGM", "price": 50, "incomeTaxWithholdingPercent": 2 }]
  }
}
```

## Hata yanıtı

JSON'dan XML kurulamazsa `400 DOCUMENT_INVALID` döner. `issues[]` her sorunu ayrı verir; `field` JSON'daki alan yoludur. Örneğin fatura örneğinde alıcının `city` alanını silip kalem miktarını `-1` yaparsanız:

```json
{
  "errorCode": "DOCUMENT_INVALID",
  "reason": "belge JSON'undan UBL kurulamadı — issues listesindeki alanları düzeltin",
  "issues": [
    { "field": "lines[0].quantity", "message": "Miktar 0'dan büyük olmalı (1. kalem)" },
    { "field": "customer.city", "message": "Alıcı şehir bilgisi zorunludur." }
  ]
}
```

`uuid` eksikse bulgu `{ "field": "uuid", "message": "Belge ETTN (UUID) bilgisi zorunludur." }` olur. Her öğede yalnız `field` ve `message` bulunur; `field` bazı genel sorunlarda yoktur. `message` Türkçe, kullanıcıya gösterilebilir bir açıklamadır.

Gövde kuralı hataları da `400` döner: `EMPTY_PAYLOAD` (ne XML ne JSON), `INVALID_DOCUMENT` (`document` nesne değil), `DOCUMENT_TYPE_INVALID`, `PARAM_REMOVED` (`liability` gibi kaldırılmış alan). Ortak hata biçimi için [Hataları ele alma](guide-docs-errors.md) sayfasına, uç tanımı için [Belge gönder](api/documents/send.md) sayfasına bakın.

## Gönderimden sonra belge durumu

`202` yanıtı belgenin kabul edildiğini söyler; gönderim sonucunu söylemez. Belgenin durumu `GET /v1/documents/{ettn}` yanıtındaki `status` alanında ve `document.status_changed` olayının `from` / `to` alanlarında görünür. Belge listesinde aynı değer `status.code` alanındadır.

Durum değişikliklerini almanın ana yolu webhook'tur. Ek olarak yoklama yapacaksanız aynı belgeyi en sık 15 dakikada bir sorgulayın; liste ucuyla toplu uzlaştırmayı da 15 dakikadan sık çalıştırmayın.

Giden belgenin durumları:

| Durum | Anlamı | Geçebileceği durumlar | Son durum mu |
|---|---|---|---|
| `AWAITING_NUMBERING` | Belge numarası atanıyor | `AWAITING_SIGNATURE`, `CANCELLED`, `FAILED` | Hayır |
| `AWAITING_SIGNATURE` | Mali mühürle imzalanıyor | `PROCESSING`, `CANCELLED` | Hayır |
| `RECEIVED` | İmzalı belge alındı | `PROCESSING`, `CANCELLED` | Hayır |
| `PROCESSING` | Belge işleniyor; e-Arşiv'de imzalandı, günlük rapor bekleniyor | `SENT_TO_GIB`, `DELIVERED`, `SEND_FAILED`, `REPORTED`, `FAILED`, `CANCELLED` | Hayır |
| `SENT_TO_GIB` | Belge GİB'e gönderildi; sonuç bekleniyor | `DELIVERED`, `SEND_FAILED` | Hayır |
| `DELIVERED` | Belge alıcıya iletildi | `SEND_FAILED` (yalnız GİB teslimi geri alırsa) | Pratikte evet |
| `SEND_FAILED` | Gönderim başarısız | `PROCESSING` (belgeyi yeniden gönderdiğinizde) | Hayır |
| `REPORTED` | e-Arşiv belgesi raporla GİB'e bildirildi | — | Evet |
| `FAILED` | İşleme başarısız | — | Evet |
| `CANCELLED` | Belge iptal edildi | — | Evet |

Gelen belge `RECEIVED` ile başlar; alım GİB'de kesinleşince `DELIVERED` olur.

Geçişlerin olayları:

| Geçiş | Olay |
|---|---|
| Her durum değişikliği | `document.status_changed` (`from`, `to`) |
| Giden belge kaydedildi | `document.created` |
| Gelen belge alındı | `document.received` |
| Giden belge `DELIVERED` oldu | `document.delivered` |
| Giden belge `SEND_FAILED` ya da `FAILED` oldu | `document.send_failed` (`to`) |
| e-Arşiv belgesi `PROCESSING` oldu | `document.earsiv_issued` |

> [!NOT]
> Eski kayıtlarda tabloda olmayan bir değer görebilirsiniz. Tanımadığınız değeri son durum saymayın.

Olayların alınması ve teslim kuralları için [Webhook'lar](guide-webhooks-overview.md) sayfasına bakın.
