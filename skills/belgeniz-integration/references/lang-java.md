# Dil tarifi: Java

Projenin dili Java ise istemciyi ve webhook alıcısını yazmadan önce bu dosyayı okuyun. Kod parçaları sınanmış örnek
projeden gelir (Java 21 ve JUnit 5); kendi projenizin yapısına uyarlayın, davranışı değiştirmeyin. Uç ayrıntısı her
zaman `api/<alan>/<eylem>.md` dosyasındadır.

## Kurulum

HTTP için JDK'nın `java.net.http.HttpClient` sınıfı, imza için `javax.crypto.Mac` yeter. Çalışma zamanındaki tek ek
bağımlılık JSON için Jackson'dır (`jackson-databind`); testler JUnit 5 ister. Maven'ın kilit dosyası yoktur: `pom.xml`
içinde bütün sürümleri, eklenti sürümleri dahil, sabit yazın; sürüm aralığı kullanmayın. Kurulum ve test:

```bash
mvn -B dependency:go-offline && mvn -B -o test
```

Adresi ve anahtarı `BELGENIZ_API_URL` ve `BELGENIZ_API_KEY` ortam değişkenlerine koyun; önce test ortamı adresini
kullanın ([guide-docs-test-and-live.md](guide-docs-test-and-live.md)). Anahtarı koda, yapılandırma dosyasına ya da
depoya yazmayın ([security.md](security.md)).

## İstemci

İstemci adresi ve anahtarı ortamdan okur, her isteğe Bearer başlığını koyar, şube doluysa `X-Branch` ekler ve
her isteğe zaman aşımı koyar (aşılırsa `HttpTimeoutException`). Anahtar `toString` ve Jackson çıktısında görünmez
(`@JsonIgnore` ve geçersiz kılınmış `toString`); biçimi bozuk anahtar istekten önce, anahtarı iletiye yazmadan
reddedilir.

Her isteğe uygulamanızı tanıtan açıklayıcı bir `User-Agent` başlığı koymanız önerilir (ör. `acme-erp/1.4`); dil
kitaplığının varsayılan adını kullanmayın.

```java
/**
 * Adres, anahtar, isteğe bağlı şube (X-Branch, şube UUID) ve zaman aşımı (varsayılan 30 s).
 * Anahtar toString'de ve JSON çıktısında görünmez.
 */
public record ClientConfig(String baseUrl, @JsonIgnore String apiKey, String branchId, @JsonIgnore Duration timeout) {
  public ClientConfig {
    if (baseUrl == null || baseUrl.isEmpty()) throw new IllegalArgumentException("BELGENIZ_API_URL tanımlı değil");
    baseUrl = baseUrl.replaceAll("/+$", "");
    assertApiKeyFormat(apiKey);
    if (timeout == null) timeout = Duration.ofSeconds(30);
  }

  /** Adres ve anahtar ortamdan okunur; koda, depoya ve günlüğe yazılmaz. */
  public static ClientConfig fromEnv() {
    return fromEnv(System.getenv());
  }

  public static ClientConfig fromEnv(Map<String, String> env) {
    var baseUrl = env.get("BELGENIZ_API_URL");
    var apiKey = env.get("BELGENIZ_API_KEY");
    if (baseUrl == null || baseUrl.isEmpty()) throw new IllegalArgumentException("BELGENIZ_API_URL ortam değişkeni tanımlı değil");
    assertApiKeyFormat(apiKey);
    return new ClientConfig(baseUrl, apiKey, null, null);
  }

  @Override
  public String toString() {
    return "ClientConfig[baseUrl=" + baseUrl + ", branchId=" + branchId + ", timeout=" + timeout + ", apiKey=***]";
  }
}

private static final Pattern KEY_FORMAT = Pattern.compile("^[\\x21-\\x7e]+$");

/**
 * Anahtarın biçimini denetler. Boşluklu ya da kontrol karakterli anahtar başlığa yazılırsa HttpRequest'in hata iletisi
 * anahtarı içerebilir; bu yüzden istekten önce reddedilir. İleti anahtarın hiçbir parçasını taşımaz.
 */
public static void assertApiKeyFormat(String apiKey) {
  if (apiKey == null || apiKey.isEmpty()) throw new IllegalArgumentException("BELGENIZ_API_KEY ortam değişkeni tanımlı değil");
  // Yalnız görünür ASCII (0x21–0x7E): boşluk, satır sonu, sekme ve diğer kontrol karakterleri yasak.
  if (!KEY_FORMAT.matcher(apiKey).matches()) {
    throw new IllegalArgumentException(
        "BELGENIZ_API_KEY biçimi geçersiz: boşluk ya da kontrol karakteri içeriyor (değeri yeniden kopyalayın)");
  }
}

/** Ham yanıt; testte sahte taşıyıcı bunu döndürür. */
public record RawResponse(int status, HttpHeaders headers, byte[] body) {}

/** HTTP taşıyıcısı. Üretimde paylaşılan tek bir HttpClient kullanın (iş parçacığı güvenlidir, bağlantıları havuzlar). */
@FunctionalInterface
public interface Transport {
  RawResponse send(HttpRequest request) throws IOException, InterruptedException;

  static Transport of(HttpClient http) {
    return request -> {
      HttpResponse<byte[]> r = http.send(request, HttpResponse.BodyHandlers.ofByteArray());
      return new RawResponse(r.statusCode(), r.headers(), r.body());
    };
  }
}

/** `body`: JSON ise ayrıştırılmış ağaç, değilse düz metin düğümü, boşsa null. */
public record ApiResponse(int status, HttpHeaders headers, JsonNode body) {}

private final ClientConfig config;
private final Transport transport;

public BelgenizClient(ClientConfig config) {
  this(config, Transport.of(HttpClient.newBuilder().connectTimeout(config.timeout()).build()));
}

public BelgenizClient(ClientConfig config, Transport transport) {
  this.config = config;
  this.transport = transport;
}

/** İstemcinin şubesi (X-Branch); boşsa null (şubesiz). Gönderim kaydına yazılır. */
public String branchId() {
  var b = config.branchId();
  return b == null || b.isEmpty() ? null : b;
}

/** Tek istek, istemcinin şubesiyle; yeniden deneme yapmaz (bkz. withRetry). `body` önceden serileştirilmiş JSON'dur. */
public ApiResponse request(String method, String path, String body) throws IOException, InterruptedException {
  return requestWithBranch(method, path, body, branchId());
}

/**
 * Tek istek, açık şube durumuyla: `branchId` null ya da boşsa `X-Branch` GÖNDERİLMEZ; istemcinin şubesine
 * düşülmez. Gönderim kaydını yeniden gönderirken kayıttaki şube durumu bununla aynen üretilir.
 */
public ApiResponse requestWithBranch(String method, String path, String body, String branchId)
    throws IOException, InterruptedException {
  var builder = HttpRequest.newBuilder(URI.create(config.baseUrl() + path))
      .timeout(config.timeout()) // aşılırsa HttpTimeoutException
      .header("Authorization", "Bearer " + config.apiKey())
      .header("Accept", "application/json");
  if (branchId != null && !branchId.isEmpty()) builder.header("X-Branch", branchId);
  if (body != null) {
    builder.header("Content-Type", "application/json").method(method, HttpRequest.BodyPublishers.ofString(body));
  } else {
    builder.method(method, HttpRequest.BodyPublishers.noBody());
  }

  var raw = transport.send(builder.build());
  var text = raw.body() == null ? "" : new String(raw.body(), StandardCharsets.UTF_8);
  JsonNode parsed = text.isEmpty() ? null : TextNode.valueOf(text);
  if (!text.isEmpty() && raw.headers().firstValue("content-type").orElse("").contains("json")) {
    try {
      parsed = MAPPER.readTree(text);
    } catch (JsonProcessingException e) {
      parsed = TextNode.valueOf(text);
    }
  }
  return new ApiResponse(raw.status(), raw.headers(), parsed);
}

/** Günlüğe yazılabilir görünüm: anahtar yok. Jackson da bu görünümü serileştirir. */
@JsonValue
public Map<String, Object> describe() {
  var view = new LinkedHashMap<String, Object>();
  view.put("baseUrl", config.baseUrl());
  view.put("branchId", config.branchId());
  view.put("apiKey", "***");
  return view;
}

@Override
public String toString() {
  return "BelgenizClient" + describe();
}
```

`HttpClient` iş parçacığı güvenlidir ve bağlantıları havuzlar: uygulama boyunca tek bir örnek paylaşın, her istekte
yenisini açmayın. Spring kullanıyorsanız istemciyi tekil bir bean olarak kaydedin. Taşıyıcı (`Transport`) bir
arayüzdür; testte sahtesi verilir.

## Hatalar ve yeniden deneme

Hata kodunu gövdeden `errorCode ?? code ?? error` sırasıyla okuyun. Gövde ayrıştırılamadan reddedilen isteklerde
`error` alanı HTTP durum adıdır, kod değildir ([errors-index.md](errors-index.md)). `Retry-After` saniye ya da HTTP
tarihi olabilir.

```java
/**
 * Hata kodu gövdeden okunur: `errorCode ?? code ?? error`.
 * Gövde ayrıştırılamadan reddedilen isteklerde biçim `{ statusCode, code, error, message, errorCode }` olur;
 * orada `error` HTTP durum adıdır ("Payload Too Large"), kod değildir.
 */
public static String errorCodeOf(JsonNode body) {
  if (body == null || !body.isObject()) return null;
  var code = str(body.get("errorCode"));
  if (code == null) code = str(body.get("code"));
  if (code != null || (body.get("statusCode") != null && body.get("statusCode").isNumber())) return code;
  return str(body.get("error"));
}

private static String str(JsonNode v) {
  return v != null && v.isTextual() && !v.asText().isEmpty() ? v.asText() : null;
}

private static final Pattern DIGITS = Pattern.compile("^[0-9]{1,9}$");

/** `Retry-After`: saniye ya da HTTP tarihi → süre. Okunamazsa null. */
public static Duration parseRetryAfter(String value, Instant now) {
  if (value == null) return null;
  var v = value.strip();
  if (DIGITS.matcher(v).matches()) return Duration.ofSeconds(Long.parseLong(v));
  try {
    var at = ZonedDateTime.parse(v, DateTimeFormatter.RFC_1123_DATE_TIME).toInstant();
    var d = Duration.between(now, at);
    return d.isNegative() ? Duration.ZERO : d;
  } catch (DateTimeParseException e) {
    return null;
  }
}

/** 4xx/5xx yanıtı. İleti yalnız durum, kod ve sunucunun `message` alanını taşır; anahtar ya da başlık taşımaz. */
public static final class ApiException extends RuntimeException {
  private final int status;
  private final String code;
  private final Duration retryAfter;
  private final transient JsonNode body;

  public ApiException(int status, String code, Duration retryAfter, JsonNode body) {
    super(message(status, code, body));
    this.status = status;
    this.code = code;
    this.retryAfter = retryAfter;
    this.body = body;
  }

  private static String message(int status, String code, JsonNode body) {
    var detail = body != null && body.isObject() && body.path("message").isTextual() ? ": " + body.get("message").asText() : "";
    return "HTTP " + status + (code != null ? " " + code : "") + detail;
  }

  public int status() { return status; }
  public String code() { return code; }
  public Duration retryAfter() { return retryAfter; }
  public JsonNode body() { return body; }
}

public static ApiException toApiError(ApiResponse res, Instant now) {
  return new ApiException(res.status(), errorCodeOf(res.body()),
      parseRetryAfter(res.headers().firstValue("retry-after").orElse(null), now), res.body());
}
```

Sınıflandırıcı varsayılan olarak yalnız 429, 502, 503 ve 504'ü yeniden dener. Kod başına gerçek sınıf (`yes`,
`after-fix`, `no`) hata kodunun `errors/<kategori>.md` dosyasındadır; entegrasyonun karşılaşacağı kodları örnekteki
kod-sınıf sözlüğüne ekleyin. `yes` üstel beklenir (taban 1 s, en çok 5 deneme, `Retry-After` önce gelir, sarsıntı
eklenir); `after-fix` ve `no` hemen durur. Bekleme işlevi (`RetryOptions` içindeki `sleep`) enjekte edilir; testte
gerçek bekleme olmaz.

```java
public enum RetryClass { YES, AFTER_FIX, NO }

/**
 * Kod başına gerçek sınıf `references/errors/<kategori>.md` dosyasında, her kodun "Yeniden deneme" satırındadır.
 * Entegrasyonun karşılaşacağı kodları buraya ekleyin; listede olmayan kod HTTP durumuna göre sınıflanır.
 */
public static final Map<String, RetryClass> RETRY_CLASS_BY_CODE = new ConcurrentHashMap<>(Map.of(
    "SERVICE_BUSY", RetryClass.YES,
    "BRANCH_INACTIVE", RetryClass.AFTER_FIX,
    "NO_DEFAULT_SERIES", RetryClass.AFTER_FIX,
    "DUPLICATE_UUID", RetryClass.NO,
    "ETTN_RETIRED", RetryClass.NO,
    "ETTN_TYPE_CHANGED", RetryClass.AFTER_FIX));

/**
 * ETTN çakışması: bu ETTN ile belge gönderilemez, yeni belge yeni ETTN ister. Yalnız bu kodlar `CONFLICT` sayılır;
 * diğer 409'lar (ör. BRANCH_INACTIVE, NO_DEFAULT_SERIES) sınıflandırıcıdan geçer.
 */
public static final Set<String> ETTN_CONFLICT_CODES = Set.of("DUPLICATE_UUID", "ETTN_RETIRED", "ETTN_TYPE_CHANGED");

public static RetryClass retryClass(int status, String code) {
  var known = code == null ? null : RETRY_CLASS_BY_CODE.get(code);
  if (known != null) return known;
  return status == 429 || status == 502 || status == 503 || status == 504 ? RetryClass.YES : RetryClass.NO;
}

@FunctionalInterface
public interface Sleeper {
  void sleep(Duration d) throws InterruptedException;
}

@FunctionalInterface
public interface Call {
  ApiResponse call() throws IOException, InterruptedException;
}

/** Deneme ayarları. `sleep` ve `random` testte enjekte edilir. */
public static final class RetryOptions {
  private int maxAttempts = 5; // toplam deneme
  private Duration baseDelay = Duration.ofSeconds(1);
  private Duration maxDelay = Duration.ofSeconds(30);
  // Ağ hatası ve zaman aşımı; yalnız mükerrer korumalı isteklerde (aynı ETTN + aynı gövde) açın.
  private boolean retryOnNetworkError = false;
  private Sleeper sleep = Thread::sleep;
  private DoubleSupplier random = Math::random; // sarsıntı (jitter) kaynağı

  public RetryOptions maxAttempts(int v) { maxAttempts = v; return this; }
  public RetryOptions baseDelay(Duration v) { baseDelay = v; return this; }
  public RetryOptions maxDelay(Duration v) { maxDelay = v; return this; }
  public RetryOptions retryOnNetworkError(boolean v) { retryOnNetworkError = v; return this; }
  public RetryOptions sleep(Sleeper v) { sleep = v; return this; }
  public RetryOptions random(DoubleSupplier v) { random = v; return this; }

  public RetryOptions copy() {
    return new RetryOptions().maxAttempts(maxAttempts).baseDelay(baseDelay).maxDelay(maxDelay)
        .retryOnNetworkError(retryOnNetworkError).sleep(sleep).random(random);
  }
}

private static Duration delay(int attempt, Duration retryAfter, RetryOptions o) {
  // Retry-After önce gelir: en az o kadar beklenir; üstüne küçük bir sarsıntı eklenir.
  if (retryAfter != null) return retryAfter.plusMillis((long) (o.random.getAsDouble() * 250));
  long exp = Math.min(o.baseDelay.toMillis() << Math.min(attempt - 1, 20), o.maxDelay.toMillis());
  return Duration.ofMillis(exp + (long) (o.random.getAsDouble() * exp * 0.2));
}

/**
 * Yeniden denenebilir istisna: yalnız ağ hatası ve zaman aşımı, yani HttpClient.send'in attığı IOException
 * (ConnectException, HttpTimeoutException, bağlantı kopması). JSON hatası IOException'dan türese de ağ hatası
 * değildir. Diğerleri (ör. geçersiz başlık: IllegalArgumentException, kesinti: InterruptedException) hemen fırlatılır.
 */
public static boolean isTransientError(Throwable err) {
  return err instanceof IOException && !(err instanceof JsonProcessingException);
}

/** `YES` sınıfı üstel bekleme ile yeniden denenir; `AFTER_FIX` ve `NO` hemen ApiException olarak fırlatılır. */
public static ApiResponse withRetry(Call call, RetryOptions opts) throws IOException, InterruptedException {
  for (int attempt = 1; ; attempt++) {
    ApiResponse res;
    try {
      res = call.call();
    } catch (IOException e) {
      // Ağ hatası ya da zaman aşımı: sunucu isteği almış olabilir.
      if (!opts.retryOnNetworkError || !isTransientError(e) || attempt >= opts.maxAttempts) throw e;
      opts.sleep.sleep(delay(attempt, null, opts));
      continue;
    }
    if (res.status() < 400) return res;
    var error = toApiError(res, Instant.now());
    if (retryClass(res.status(), error.code()) != RetryClass.YES || attempt >= opts.maxAttempts) throw error;
    opts.sleep.sleep(delay(attempt, error.retryAfter(), opts));
  }
}
```

İstisnalardan yalnız ağ hatası ve zaman aşımı yeniden denenir: `HttpClient` gönderiminin attığı `IOException`
(`ConnectException`, `HttpTimeoutException`, bağlantı kopması). Jackson'ın JSON hataları `IOException`'dan türese de
ağ hatası değildir ve yeniden denenmez. `InterruptedException` ve diğer istisnalar (ör. geçersiz başlık için
`IllegalArgumentException`) hemen fırlatılır.

## Belge gönderme ve mükerrer koruması

Akış: ETTN'i istemcide üretin (`UUID.randomUUID()`) → gövdeyle birlikte kalıcı olarak kaydedin → `POST /v1/documents`.
Yeniden denemede kayıttaki gövdeyi aynen gönderin. Aynı ETTN ve aynı gövde 202 ve `replayed: true` döner; bunu
başarı sayın. `Idempotency-Key` başlığı yok sayılır. 409 yanıtları yeniden denenmez. Yalnız ETTN çakışma kodları
(ör. `DUPLICATE_UUID`: aynı ETTN farklı gövdeyle) bir çakışmadır; geliştiriciye bildirin. Ayrıntı:
[api/documents/send.md](api/documents/send.md), [integration-patterns.md](integration-patterns.md).

```java
public enum OutboxStatus { PENDING, ACCEPTED, CONFLICT, FAILED }

/**
 * `payload`: gönderilecek gövdenin kendisi; yeniden denemede bayt bayt aynısı gider.
 * `branch`: gönderimde fiilen kullanılan şube durumu: şube kodu ya da null (şubesiz, X-Branch gönderilmedi).
 * Yeniden denemede tam bu durum gider; null ise başlıksız.
 */
public record OutboxRecord(String ettn, String payload, String branch, OutboxStatus status) {
  public OutboxRecord withStatus(OutboxStatus s) {
    return new OutboxRecord(ettn, payload, branch, s);
  }
}

/** Kalıcı gönderim kaydı (ör. veritabanı tablosu). Uygulama sizin altyapınızdadır. */
public interface OutboxStore {
  void save(OutboxRecord record);

  void update(String ettn, OutboxStatus status);
}

/** `replayed`: true ise aynı ETTN ve aynı gövde daha önce kabul edilmiş; başarıdır. */
public record SendResult(String ettn, boolean replayed, JsonNode response) {}

/** JSON belgeyi gönderir: ETTN üret → gövdeyi kaydet → POST /v1/documents. Çağıranın nesnesi değişmez. */
public static SendResult sendDocument(BelgenizClient client, OutboxStore outbox, ObjectNode document, RetryOptions opts)
    throws IOException, InterruptedException {
  var ettn = UUID.randomUUID().toString(); // UUID v4; belgenin ETTN'i olur
  var doc = document.deepCopy().put("uuid", ettn);
  var payload = MAPPER.writeValueAsString(MAPPER.createObjectNode().set("document", doc));
  // branchId(): boş şube null olur; kayıt gönderimde kullanılacak şube durumunu saklar.
  var record = new OutboxRecord(ettn, payload, client.branchId(), OutboxStatus.PENDING);
  outbox.save(record); // gönderimden ÖNCE
  return submitOutboxRecord(client, outbox, record, opts);
}

/**
 * Kayıttaki gövdeyi kayıttaki şube durumuyla gönderir (şubesizse başlıksız). Süreç yarıda kalırsa `PENDING`
 * kayıtları bu yöntemle yeniden gönderin: aynı şubede aynı ETTN ve aynı gövde çift belge üretmez, yanıt 202 ve
 * `replayed: true` olur. İstemcinin o anki şubesi kullanılmaz: başka şubede aynı ETTN 409 alır.
 */
public static SendResult submitOutboxRecord(BelgenizClient client, OutboxStore outbox, OutboxRecord record, RetryOptions opts)
    throws IOException, InterruptedException {
  try {
    var res = withRetry(
        () -> client.requestWithBranch("POST", "/v1/documents", record.payload(), record.branch()),
        opts.copy().retryOnNetworkError(true)); // güvenli: aynı şube + aynı ETTN + aynı gövde
    outbox.update(record.ettn(), OutboxStatus.ACCEPTED);
    var replayed = res.body() != null && res.body().path("replayed").asBoolean(false);
    return new SendResult(record.ettn(), replayed, res.body());
  } catch (ApiException err) {
    if (err.status() == 409 && err.code() != null && ETTN_CONFLICT_CODES.contains(err.code())) {
      // ETTN çakışması: aynı ETTN farklı gövdeyle ya da başka şubede kayıtlı (DUPLICATE_UUID) veya ETTN kullanılamaz.
      // Otomatik yeniden denemeyin; geliştiriciye bildirin. Yeni belge için yeni ETTN gerekir.
      outbox.update(record.ettn(), OutboxStatus.CONFLICT);
    } else if (retryClass(err.status(), err.code()) != RetryClass.YES) {
      // Diğer 409'lar dahil: yeniden denenmez. `AFTER_FIX`: düzeltip gönderin; `NO`: hata kodunun belgesine bakın.
      outbox.update(record.ettn(), OutboxStatus.FAILED);
    }
    // Denemesi tükenen `YES` hatalarında kayıt `PENDING` kalır; sonra aynı kayıtla yeniden gönderin.
    throw err;
  }
  // Ağ hatası (IOException) yukarı geçer; kayıt `PENDING` kalır.
}
```

`OutboxStore` bir arayüzdür ve sizin veritabanınızda durur. Kayıt gövdeyle birlikte gönderimde fiilen kullanılan şube
durumunu da saklar: şube kodu ya da `null` (şubesiz, `X-Branch` gönderilmedi). Aynı şubede aynı ETTN ve aynı gövde
`replayed` alır, başka şubede aynı ETTN 409 alır. Süreç yarıda kalırsa bekleyen kayıtları `submitOutboxRecord` ile
yeniden gönderin; istek istemcinin o anki şubesiyle değil, kayıttaki şube durumuyla (şubesizse başlıksız) gider.
Bunun için `requestWithBranch` kullanılır: `null` şube başlıksız demektir, istemcinin şubesine düşülmez. Yalnız ETTN
çakışma kodları (`DUPLICATE_UUID`, `ETTN_RETIRED`, `ETTN_TYPE_CHANGED`) kaydı `CONFLICT` yapar. Diğer 409'lar da
yeniden denenmez ve kayıt `FAILED` olur; sınıfları hata kataloğundaki gibidir (`after-fix` ya da `no`; ör.
`NO_DEFAULT_SERIES` ve `BRANCH_INACTIVE` `after-fix`'tir). Ağ hatasında denemeler tükenirse kayıt `PENDING` kalır.

## Webhook alıcısı

İmzayı ham gövde baytları (`byte[]`) üzerinde doğrulayın: `x-webhook-signature` başlığındaki `t` ve bir ya da iki
`v1` değeri, iki yönlü zaman toleransı (varsayılan 300 s) ve `MessageDigest.isEqual` ile sabit zamanlı
karşılaştırma. Bozuk başlık ya da gövde istisna atmaz, `false` döner. Sır boş ya da `null` ise doğrulama `false`
döner; işleyici boş sırla kurulmaz, sırrı içermeyen bir yapılandırma hatası (`IllegalArgumentException`) atar. Sırrı
`BELGENIZ_WEBHOOK_SECRET` gibi bir ortam değişkeninde tutun ([guide-webhooks-overview.md](guide-webhooks-overview.md)).

```java
public final class WebhookVerifier {
  private static final Pattern TIMESTAMP = Pattern.compile("^[0-9]{1,15}$"); // yalnız ASCII rakam
  private static final Pattern HEX = Pattern.compile("^(?:[0-9a-fA-F]{2})+$");

  private WebhookVerifier() {}

  /** `t`: unix saniye (yoksa null); `v1`: bir ya da birden çok onaltılık imza. */
  public record SignatureHeader(Long t, List<String> v1) {}

  /** `x-webhook-signature: t=<unix saniye>,v1=<hex>[,v1=<hex>]` başlığını ayrıştırır. */
  public static SignatureHeader parseHeader(String header) {
    Long t = null;
    var v1 = new ArrayList<String>();
    for (var part : header.split(",")) {
      int i = part.indexOf('=');
      if (i < 0) continue;
      var key = part.substring(0, i).strip();
      var value = part.substring(i + 1).strip();
      if (key.equals("t") && TIMESTAMP.matcher(value).matches()) t = Long.parseLong(value);
      else if (key.equals("v1") && !value.isEmpty()) v1.add(value);
    }
    return new SignatureHeader(t, List.copyOf(v1));
  }

  /** Varsayılanlar: tolerans 300 s, sistem saati. */
  public static boolean verify(byte[] rawBody, String signatureHeader, String secret) {
    return verify(rawBody, signatureHeader, secret, 300, Clock.systemUTC());
  }

  /**
   * İmzayı HAM gövde baytları üzerinde doğrular: HMAC-SHA256(`<t>.<ham gövde>`), onaltılık. Sır döndürmede başlıkta
   * iki `v1` gelir; biri tutarsa geçerlidir. Tolerans iki yönlüdür. Bozuk girdide istisna atmaz, false döner.
   */
  public static boolean verify(byte[] rawBody, String signatureHeader, String secret, int toleranceSec, Clock clock) {
    if (rawBody == null || signatureHeader == null || signatureHeader.isEmpty() || secret == null || secret.isEmpty()) {
      return false;
    }
    var h = parseHeader(signatureHeader);
    if (h.t() == null || h.v1().isEmpty()) return false;
    if (Math.abs(clock.instant().getEpochSecond() - h.t()) > toleranceSec) return false;

    byte[] expected;
    try {
      var mac = Mac.getInstance("HmacSHA256");
      mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
      mac.update((h.t() + ".").getBytes(StandardCharsets.US_ASCII));
      expected = mac.doFinal(rawBody);
    } catch (GeneralSecurityException e) {
      return false;
    }
    // Biçimi bozuk imza önce elenir; MessageDigest.isEqual sabit zamanlıdır ve uzunluk farkında false döner.
    for (var sig : h.v1()) {
      if (HEX.matcher(sig).matches() && MessageDigest.isEqual(HexFormat.of().parseHex(sig), expected)) return true;
    }
    return false;
  }
}
```

İşleyici çatıdan bağımsızdır ve Spring bağımlılığı getirmez: önce ham gövdeyi alır, imzayı doğrular, sonra JSON'u
ayrıştırır. Yinelenen olayları zarftaki `id` ile ayıklar, olayı kuyruğa koyar ve hemen 2xx döner; asıl iş kuyrukta
yapılır. Gövdeyi JSON dönüştürücüsünden geçirmeden alın:

- Spring: uç yönteminde gövdeyi `@RequestBody byte[]` olarak alın; tipli bir nesne ya da `Map` almayın, yoksa imza
  ham baytlar yerine yeniden serileştirilmiş veriyle hesaplanır. Dönen durum kodunu `ResponseEntity` ile yazın.
- Servlet: `getInputStream()` akışını `handleStream` yöntemine verin; gövdeyi daha önce bir filtre okuduysa ham
  baytlara artık ulaşılamaz.
- Çatı yoksa JDK `com.sun.net.httpserver` sunucusuna `httpHandler()` bağlamasını verin.

```java
/**
 * Çatıdan bağımsız alıcı: ham gövde → imza → `id` ile tekrar ayıklama → kuyruk → hızlı 2xx. Dönen durum kodunu
 * çatınızın yanıtına yazın. Gövde JSON dönüştürücüsünden geçmez, bayt olarak alınır. Spring bağlaması:
 *   @PostMapping("/belgeniz/webhook")
 *   ResponseEntity<Void> hook(@RequestBody byte[] raw,
 *       @RequestHeader(value = "x-webhook-signature", required = false) String sig) {
 *     return ResponseEntity.status(handler.handle(raw, sig)).build();
 *   }
 * Servlet: handler.handleStream(request.getInputStream(), request.getHeader("x-webhook-signature")).
 */
public final class WebhookHandler {
  private static final ObjectMapper MAPPER = new ObjectMapper();

  /** `id`: olay kimliği; yeniden denemede ve yeniden göndermede aynı kalır. */
  @JsonIgnoreProperties(ignoreUnknown = true)
  public record WebhookEnvelope(String id, String type, int version, String createdAt, JsonNode data) {}

  /**
   * İşlenmiş olay kimlikleri. `claim` atomik benzersiz eklemedir: aynı `id` için yalnız ilk çağıran true alır.
   * Gerçek uygulama DB benzersiz kısıtıyla yapılır: `INSERT … ON CONFLICT DO NOTHING` ve etkilenen satır 1 ise true.
   * `release`, kuyruğa koyma başarısız olunca kaydı siler; gönderenin yeniden denemesi olayı yeniden işler.
   */
  public interface SeenStore {
    boolean claim(String eventId) throws Exception;

    void release(String eventId) throws Exception;
  }

  /** Bellek içi örnek (tek süreç, test için). Üretimde paylaşılan bir veritabanı kullanın. */
  public static final class MemorySeenStore implements SeenStore {
    private final Set<String> ids = ConcurrentHashMap.newKeySet();

    @Override public boolean claim(String eventId) { return ids.add(eventId); } // add atomiktir

    @Override public void release(String eventId) { ids.remove(eventId); }
  }

  /** İş kuyrukta yapılır; burada yalnız sıraya koyun. */
  @FunctionalInterface
  public interface EventQueue {
    void enqueue(WebhookEnvelope event) throws Exception;
  }

  private final String secret; // whsec_… sırrı; ortamdan okuyun (ör. BELGENIZ_WEBHOOK_SECRET)
  private final SeenStore seen;
  private final EventQueue queue;
  // Gövde üst sınırı alıcının kendi korumasıdır; belge olay yükü için bir üst sınır vermez. 413 kalıcı bir 4xx'tir ve
  // teslimi düşürür; bu yüzden sınırı geniş tutun (varsayılan 10 MB).
  private final long maxBodyBytes;
  private final int toleranceSec;
  private final Clock clock;

  public WebhookHandler(String secret, SeenStore seen, EventQueue queue) {
    this(secret, seen, queue, 10L * 1024 * 1024, 300, Clock.systemUTC());
  }

  /** Sır boş ya da null ise kurulumda hata atar (istek sırasında değil); ileti sırrı içermez. */
  public WebhookHandler(String secret, SeenStore seen, EventQueue queue, long maxBodyBytes, int toleranceSec, Clock clock) {
    if (secret == null || secret.isEmpty()) {
      throw new IllegalArgumentException("BELGENIZ_WEBHOOK_SECRET tanımlı değil: webhook sırrı boş olamaz");
    }
    this.secret = secret;
    this.seen = seen;
    this.queue = queue;
    this.maxBodyBytes = maxBodyBytes;
    this.toleranceSec = toleranceSec;
    this.clock = clock;
  }

  public long maxBodyBytes() {
    return maxBodyBytes;
  }

  /** Ham gövdeyi işler ve yanıtlanacak HTTP durum kodunu döndürür. */
  public int handle(byte[] rawBody, String signatureHeader) {
    if (rawBody != null && rawBody.length > maxBodyBytes) return 413;
    if (!WebhookVerifier.verify(rawBody, signatureHeader, secret, toleranceSec, clock)) return 401;

    // JSON yalnız imza doğrulandıktan SONRA ayrıştırılır.
    WebhookEnvelope event;
    try {
      event = MAPPER.readValue(rawBody, WebhookEnvelope.class);
    } catch (IOException e) {
      return 400;
    }
    if (event == null || event.id() == null || event.id().isEmpty()) return 400;

    boolean claimed = false;
    try {
      claimed = seen.claim(event.id()); // false: bu olay zaten alındı, yalnız 2xx dön
      if (claimed) queue.enqueue(event);
    } catch (Exception e) {
      if (e instanceof InterruptedException) Thread.currentThread().interrupt();
      // Kuyruk hatası: kaydı geri al ki gönderenin yeniden denemesi olayı işlesin. 5xx yeniden denenir.
      if (claimed) {
        try {
          seen.release(event.id());
        } catch (Exception ignored) {
          // yut: yanıt zaten 5xx
        }
      }
      return 500;
    }
    return 200;
  }

  /** Gövdeyi akıştan sınırı aşmadan bayt olarak okur; sınır aşılınca 413 döner ve kalanı okumaz. */
  public int handleStream(InputStream body, String signatureHeader) throws IOException {
    var buffer = new ByteArrayOutputStream();
    var chunk = new byte[8192];
    int n;
    while ((n = body.read(chunk)) > 0) {
      if (buffer.size() + (long) n > maxBodyBytes) return 413;
      buffer.write(chunk, 0, n);
    }
    return handle(buffer.toByteArray(), signatureHeader);
  }

  /** JDK `com.sun.net.httpserver` bağlaması: `server.createContext("/belgeniz/webhook", handler.httpHandler())`. */
  public HttpHandler httpHandler() {
    return exchange -> {
      try (exchange) {
        int status = "POST".equals(exchange.getRequestMethod())
            ? handleStream(exchange.getRequestBody(), exchange.getRequestHeaders().getFirst("x-webhook-signature"))
            : 405;
        exchange.sendResponseHeaders(status, -1);
      }
    };
  }
}
```

Tekrar ayıklama atomik olmalı: `SeenStore` içindeki `claim` benzersiz eklemedir ve aynı `id` için yalnız ilk
çağıran `true` alır. Örnekteki bellek içi uygulama (`ConcurrentHashMap` kümesi) tek süreç içindir. Gerçek
uygulamada olay kimliğine DB benzersiz kısıtı koyun ya da `INSERT … ON CONFLICT DO NOTHING` kullanın; etkilenen satır
1 ise `true` dönün. Kuyruğa koyma başarısız olursa `release` kaydı siler. Tüketici yine de idempotent olmalıdır.

İmza doğrulanamazsa 401 dönün. 401 dahil 4xx kalıcıdır: teslim yeniden denenmez. Yalnız 5xx, 408, 429, ağ hatası ve
zaman aşımı yeniden denenir ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Kaçan bir teslimi
[api/webhooks/deliveries.md](api/webhooks/deliveries.md) ile bulun ve
[api/webhooks/redeliver.md](api/webhooks/redeliver.md) ile yeniden gönderin. Sunucu saatini NTP ile eşitli tutun:
saat kayması imzayı tolerans dışına iter, teslim 401 alır ve kalıcı olarak düşer.

İmza kodunuzu [assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) dosyasındaki her
durumla sınayın: `expectValid` ile aynı sonucu vermeli.

Örnek alıcı gövde boyutunu `maxBodyBytes` ile sınırlar (varsayılan 10 MB) ve aşılınca 413 döner; akıştan okurken
sınırı aşan gövdenin kalanını okumaz. Spring Boot ve sunucunuzun kendi istek boyutu sınırları bundan bağımsızdır;
ikisini uyumlu tutun. Belge olay yükü için bir üst sınır verilmez; 413 kalıcı olduğundan sınırı dar tutmayın.

## Sayfalama

Liste uçları imleç (`cursor`) modelini kullanır. İlk istekte `limit` verin; yanıttaki `page` nesnesinin `next_cursor`
alanı doluysa sonraki isteğe `cursor` olarak aynen koyun; `has_more` alanı `false` olunca durun. İmleci kendiniz
üretmeyin. Alanlar uç dosyasında: [api/documents/list.md](api/documents/list.md). Ayrı örnek kod gerekmez;
istemcinin `request` yöntemi ve `withRetry` yeter.

## OpenAPI'den kod üretimi (isteğe bağlı)

Tip tanımı isterseniz şemayı https://docs.belgeniz.com/openapi/test.json adresinden alıp OpenAPI Generator ile
model sınıfları üretebilirsiniz. Bu isteğe bağlıdır; yukarıdaki istemci tip üretimi olmadan çalışır. Üretilen
modeller alan adları için yardımcıdır, davranış (hata, yeniden deneme, mükerrer koruması) için bu dosyayı izleyin.
