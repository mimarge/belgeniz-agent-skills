# Seri ve şablon

> Belge numarasının hangi seriden verileceğini ve belgeye hangi görünüm şablonunun gömüleceğini seçersiniz.

Gönderdiğiniz belgenin numarasını siz yazmazsınız; sunucu, seçtiğiniz serinin sıradaki numarasını verir. Belgenin görünümü de (PDF ve HTML'de nasıl göründüğü) belgeye gömülen bir şablondan gelir. Bu sayfa ikisini nasıl seçeceğinizi anlatır.

## Serileri listeleyin

Seriler portalda Ayarlar ekranında tanımlanır. API ile listesini alırsınız:

```bash
curl "$BELGENIZ_API_URL/v1/series?docType=EFATURA&active=true" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Yanıt (kısaltılmış):

```json
{
  "items": [
    {
      "id": "ser-agt",
      "prefix": "ABC",
      "prefixLength": 3,
      "docType": "EFATURA",
      "isDefault": true,
      "active": true,
      "chains": { "used": 0, "capacity": 999 }
    }
  ],
  "branch_id": "7d1c0e52-3f4a-4b8e-9a61-2c5d8e9f0a13"
}
```

- `prefix`: Seri öneki, 1–3 karakter (büyük harf ve rakam). Belge numarası bu önekle başlar.
- `isDefault`: Bu şubede bu belge türü için varsayılan seri.
- `active`: Pasif seri numara vermez.

Sorgu süzgeçleri: `docType` (`EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` ve diğerleri), `active` (`true` / `false`) ve `branchId`. Bu uç için anahtarın taslak izinlerinden biri ya da seri görüntüleme izni olması yeterlidir.

## Seriyi gönderimde seçin

`POST /v1/documents` gövdesinde `seriesPrefix` alanına öneki yazarsınız:

```json
{
  "seriesPrefix": "ABC",
  "document": { "uuid": "…", "profile": "TEMELFATURA", "…": "…" }
}
```

Kurallar:

- `seriesPrefix` yalnız numarasız belgede geçerlidir. Belgede numara varsa (JSON'da `id`, makbuzlarda `documentNumber`; XML'de `cbc:ID`) ve önek de verirseniz `400 SERIES_PREFIX_NOT_APPLICABLE` alırsınız. Sunucu numaralı belgeyi yeniden numaralamaz ve alanı sessizce yok saymaz.
- `seriesPrefix` vermezseniz şubenin, belgenin gideceği kanal için varsayılan serisi kullanılır.
- Önek doğrulanır: çözülemeyen ya da pasif seri isteği reddeder.

### Seri kanala bağlıdır

e-Fatura serisi e-Arşiv'de, e-Arşiv serisi e-Fatura'da kullanılmaz. JSON ile gönderilen faturada kanalı sunucu alıcının sicilinden çözer (bkz. [Belge türü ve kanal](guide-docs-json-documents.md)); bu yüzden verdiğiniz seri çözülen kanala uymayabilir:

- Seri çözülen kanalın serisiyse o kullanılır.
- Başka bir kanalın serisiyse çözülen kanalın varsayılan serisi ("Kullanıma al" ile işaretli olan) kullanılır; yanıttaki `resolved.notes` `SERIES_REPLACED_FOR_CHANNEL` notunu, `resolved.series` seçilen seriyi taşır.
- Çözülen kanalda kullanımda seri yoksa `409 NO_DEFAULT_SERIES` döner. Ayarlar › Seriler'den o kanal için bir seriyi kullanıma alın.

Şablon da aynı kurala uyar: verdiğiniz şablon başka bir kanalın şablonuysa kanalın varsayılan şablonu gömülür ve `TEMPLATE_REPLACED_FOR_CHANNEL` notu döner.

> [!NOT]
> Numarayı kendiniz veriyorsanız (başka bir programdan geçiş gibi) `id` alanını doldurun ve `seriesPrefix` göndermeyin.

## Şablonları listeleyin

Bir belge türü için seçebileceğiniz şablonları `choices` ucu verir:

```bash
curl "$BELGENIZ_API_URL/v1/view-templates/choices?docType=EFATURA" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Yanıt (kısaltılmış):

```json
{
  "items": [
    { "id": "tpl-kurumsal", "name": "Kurumsal", "docType": "EFATURA", "layer": "branch", "isDefault": false, "active": true },
    { "id": "tpl-standart", "name": "Standart", "docType": "EFATURA", "layer": "company", "isDefault": true, "active": true }
  ],
  "effective_id": "tpl-standart",
  "branch_id": "7d1c0e52-3f4a-4b8e-9a61-2c5d8e9f0a13"
}
```

- `items`: Şubenin ve firmanın etkin şablonları. `layer` şablonun nereden geldiğini söyler (`branch` ya da `company`).
- `effective_id`: Hiçbir şey seçmezseniz gömülecek şablon. Varsayılan tanımlı değilse `null` döner.
- `docType` zorunludur.

## Şablonu gönderimde seçin

Gövdeye `templateId` ekleyin:

```json
{
  "templateId": "tpl-kurumsal",
  "document": { "uuid": "…", "…": "…" }
}
```

- `templateId` harf, rakam, `_` ve `-` içerebilir, en çok 100 karakterdir. Aksi `400 INVALID_TEMPLATE_ID`.
- Seçilen şablon bu şubede ya da firmada yoksa ya da etkin değilse belge kabul edilmez.
- `templateId` yalnız imzasız ve içinde görünüm şablonu olmayan belgede geçerlidir. Kendi imzaladığınız ya da şablonu zaten gömülü XML'de `400` alırsınız.

## Varsayılan şablon sırası

`templateId` vermezseniz şablon şu sırayla aranır:

1. Şubenin varsayılan şablonu.
2. Firmanın varsayılan şablonu.

İkisi de yoksa belge kabul edilmez ve `400 TEMPLATE_NOT_CONFIGURED` döner. Bu durumda portalda bir şablonu varsayılan yapın ya da gönderimde `templateId` verin.

```json
{
  "errorCode": "TEMPLATE_NOT_CONFIGURED",
  "reason": "…"
}
```

## Özet

| Alan | Verilmezse | Hata durumu |
| --- | --- | --- |
| `seriesPrefix` | Şubenin varsayılan serisi | Numaralı belgede `SERIES_PREFIX_NOT_APPLICABLE` |
| `templateId` | Şube, sonra firma varsayılanı | Varsayılan yoksa `TEMPLATE_NOT_CONFIGURED` |

Taslakta seri ve şablon taslağın kendi alanlarıdır (`seriePrefix`, `templateId`); bkz. [Taslaklarla çalışma](guide-docs-drafts.md).
