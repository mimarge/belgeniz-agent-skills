# Dil tarifi: C# / .NET

Projenin dili C# ise istemciyi ve webhook alıcısını yazmadan önce bu dosyayı okuyun. Kod parçaları sınanmış örnek
projeden gelir (.NET 8 ve xUnit); kendi projenizin yapısına uyarlayın, davranışı değiştirmeyin. Uç ayrıntısı her
zaman `api/<alan>/<eylem>.md` dosyasındadır.

## Kurulum

Çalışma zamanı bağımlılığı yoktur: `HttpClient`, `System.Text.Json` ve `System.Security.Cryptography` yeter. Örneğin
testleri xUnit ister; paket sürümlerini sabitleyin, `RestorePackagesWithLockFile` ile `packages.lock.json` üretin ve
kilitten kurun:

```bash
dotnet restore --locked-mode
```

Adresi ve anahtarı `BELGENIZ_API_URL` ve `BELGENIZ_API_KEY` ortam değişkenlerine koyun; önce test ortamı adresini
kullanın ([guide-docs-test-and-live.md](guide-docs-test-and-live.md)). Anahtarı koda, `appsettings.json` dosyasına
ya da depoya yazmayın ([security.md](security.md)).

## İstemci

İstemci adresi ve anahtarı ortamdan okur, her isteğe Bearer başlığını koyar, şube verildiyse `X-Branch` ekler ve
her isteğe zaman aşımı koyar. Anahtar `ToString` ve JSON çıktısında görünmez; biçimi bozuk anahtar istekten önce,
anahtarı iletiye yazmadan reddedilir.

Her isteğe uygulamanızı tanıtan açıklayıcı bir `User-Agent` başlığı koymanız önerilir (ör. `acme-erp/1.4`); dil
kitaplığının varsayılan adını kullanmayın.

```csharp
/// <summary>İstemci ayarları. Anahtar ToString ve JSON çıktısında görünmez.</summary>
public sealed class ClientConfig
{
    // Yalnız görünür ASCII (0x21–0x7E): boşluk, satır sonu, sekme ve diğer kontrol karakterleri yasak.
    private static readonly Regex KeyFormat = new(@"^[\x21-\x7e]+\z", RegexOptions.CultureInvariant);

    public required string BaseUrl { get; init; } // ör. test ortamı: https://api-sandbox.belgeniz.com
    // `required` yok: System.Text.Json, `required` + [JsonIgnore] birleşiminde istisna atar. Zorunluluk çalışma
    // zamanında denetlenir (BelgenizClient kurucusu AssertApiKeyFormat çağırır); anahtar JSON'a hiç girmez.
    [JsonIgnore] public string ApiKey { get; init; } = "";
    public string? BranchId { get; init; } // isteğe bağlı: X-Branch başlığı (şube UUID)
    public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(30);

    public override string ToString() => $"ClientConfig {{ BaseUrl = {BaseUrl}, BranchId = {BranchId}, ApiKey = *** }}";

    /// <summary>
    /// Anahtarın biçimini denetler. Boşluklu ya da kontrol karakterli anahtar başlığa yazılırsa HTTP katmanının hata
    /// iletisi anahtarı içerebilir; bu yüzden istekten önce reddedilir. İleti anahtarın hiçbir parçasını taşımaz.
    /// </summary>
    public static void AssertApiKeyFormat(string? apiKey)
    {
        if (string.IsNullOrEmpty(apiKey)) throw new ArgumentException("BELGENIZ_API_KEY ortam değişkeni tanımlı değil");
        if (!KeyFormat.IsMatch(apiKey))
        {
            throw new ArgumentException(
                "BELGENIZ_API_KEY biçimi geçersiz: boşluk ya da kontrol karakteri içeriyor (değeri yeniden kopyalayın)");
        }
    }

    /// <summary>Adres ve anahtar ortamdan okunur; koda, depoya ve günlüğe yazılmaz. `env` yalnız test içindir.</summary>
    public static ClientConfig FromEnvironment(IReadOnlyDictionary<string, string?>? env = null)
    {
        string? Get(string name) => env is null ? Environment.GetEnvironmentVariable(name) : env.GetValueOrDefault(name);
        var baseUrl = Get("BELGENIZ_API_URL");
        var apiKey = Get("BELGENIZ_API_KEY");
        if (string.IsNullOrEmpty(baseUrl)) throw new ArgumentException("BELGENIZ_API_URL ortam değişkeni tanımlı değil");
        AssertApiKeyFormat(apiKey);
        return new ClientConfig { BaseUrl = baseUrl.TrimEnd('/'), ApiKey = apiKey! };
    }
}

public sealed class ApiResponse(int status, IReadOnlyDictionary<string, string>? headers = null, JsonNode? body = null, string? text = null)
{
    public int Status { get; } = status;
    public IReadOnlyDictionary<string, string> Headers { get; } =
        new Dictionary<string, string>(headers ?? new Dictionary<string, string>(), StringComparer.OrdinalIgnoreCase);
    public JsonNode? Body { get; } = body; // JSON ise ayrıştırılmış gövde
    public string? Text { get; } = text; // ham yanıt metni

    public string? Header(string name) => Headers.TryGetValue(name, out var value) ? value : null;
}

/// <summary>
/// HttpClient dışarıdan verilir. ASP.NET Core'da IHttpClientFactory ile kaydedin (tipli istemci):
///   builder.Services.AddSingleton(ClientConfig.FromEnvironment());
///   builder.Services.AddHttpClient&lt;BelgenizClient&gt;();
/// Her istekte yeni HttpClient açmayın; bağlantı havuzunu fabrika yönetir.
/// </summary>
public sealed class BelgenizClient
{
    private readonly HttpClient _http;
    private readonly ClientConfig _config;

    public BelgenizClient(HttpClient http, ClientConfig config)
    {
        ClientConfig.AssertApiKeyFormat(config.ApiKey);
        _http = http;
        _config = config;
    }

    /// <summary>İstemcinin şubesi (X-Branch); boşsa null (şubesiz). Gönderim kaydına bu durum yazılır.</summary>
    public string? BranchId => string.IsNullOrEmpty(_config.BranchId) ? null : _config.BranchId;

    /// <summary>Tek istek, istemcinin şubesiyle; yeniden deneme yapmaz (bkz. Retry). `body` serileştirilmiş JSON'dur.</summary>
    public Task<ApiResponse> RequestAsync(
        HttpMethod method, string path, string? body = null, CancellationToken ct = default) =>
        RequestWithBranchAsync(method, path, body, BranchId, ct);

    /// <summary>
    /// Tek istek, açık şube durumuyla: `branchId` null ya da boşsa `X-Branch` GÖNDERİLMEZ; istemcinin şubesine düşülmez.
    /// Gönderim kaydının yeniden gönderiminde kayıttaki şube durumunu aynen üretmek için kullanılır.
    /// </summary>
    public async Task<ApiResponse> RequestWithBranchAsync(
        HttpMethod method, string path, string? body, string? branchId, CancellationToken ct = default)
    {
        using var request = new HttpRequestMessage(method, _config.BaseUrl + path);
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", _config.ApiKey);
        request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        if (!string.IsNullOrEmpty(branchId)) request.Headers.Add("X-Branch", branchId);
        if (body is not null) request.Content = new StringContent(body, Encoding.UTF8, "application/json");

        using var timeout = CancellationTokenSource.CreateLinkedTokenSource(ct);
        timeout.CancelAfter(_config.Timeout);
        try
        {
            using var response = await _http.SendAsync(request, timeout.Token).ConfigureAwait(false);
            var text = await response.Content.ReadAsStringAsync(timeout.Token).ConfigureAwait(false);
            var headers = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
            foreach (var h in response.Headers.Concat(response.Content.Headers)) headers[h.Key] = string.Join(", ", h.Value);
            JsonNode? parsed = null;
            if (text.Length > 0 && (response.Content.Headers.ContentType?.MediaType ?? "").Contains("json"))
            {
                try { parsed = JsonNode.Parse(text); } catch (JsonException) { parsed = null; }
            }
            return new ApiResponse((int)response.StatusCode, headers, parsed, text.Length > 0 ? text : null);
        }
        catch (OperationCanceledException) when (!ct.IsCancellationRequested)
        {
            // Süre doldu (çağıranın iptali değil): yeniden denenebilir zaman aşımı.
            throw new TimeoutException($"istek {(int)_config.Timeout.TotalMilliseconds} ms içinde yanıtlanmadı");
        }
    }

    /// <summary>Günlüğe yazılabilir görünüm: anahtar yok.</summary>
    public override string ToString() => $"BelgenizClient {{ BaseUrl = {_config.BaseUrl}, BranchId = {_config.BranchId}, ApiKey = *** }}";
}
```

`HttpClient` dışarıdan verilir. ASP.NET Core'da istemciyi `IHttpClientFactory` ile tipli istemci olarak kaydedin
(`AddHttpClient<BelgenizClient>()`); her istekte yeni `HttpClient` açmayın, bağlantı havuzunu fabrika yönetir.
Fabrikanın kendi yeniden deneme katmanını (ör. Polly) eklerseniz aşağıdaki kurallarla çakışmamasına dikkat edin:
iki katman üst üste deneme sayısını katlar.

## Hatalar ve yeniden deneme

Hata kodunu gövdeden `errorCode ?? code ?? error` sırasıyla okuyun. Gövde ayrıştırılamadan reddedilen isteklerde
`error` alanı HTTP durum adıdır, kod değildir ([errors-index.md](errors-index.md)). `Retry-After` saniye ya da HTTP
tarihi olabilir.

```csharp
public static class ApiErrors
{
    /// <summary>
    /// Hata kodu gövdeden okunur: `errorCode ?? code ?? error`. Gövde ayrıştırılamadan reddedilen isteklerde biçim
    /// `{ statusCode, code, error, message, errorCode }` olur; orada `error` HTTP durum adıdır ("Payload Too Large").
    /// </summary>
    public static string? ErrorCodeOf(JsonNode? body)
    {
        if (body is not JsonObject b) return null;
        static string? Str(JsonNode? v) => v is JsonValue jv && jv.TryGetValue<string>(out var s) && s.Length > 0 ? s : null;
        var code = Str(b["errorCode"]) ?? Str(b["code"]);
        if (code is not null || b["statusCode"]?.GetValueKind() == JsonValueKind.Number) return code;
        return Str(b["error"]);
    }

    /// <summary>`Retry-After`: saniye ya da HTTP tarihi → süre. Okunamazsa null.</summary>
    public static TimeSpan? ParseRetryAfter(string? value, DateTimeOffset now)
    {
        if (value is null) return null;
        var v = value.Trim();
        if (v.Length is > 0 and <= 9 && v.All(char.IsAsciiDigit)) return TimeSpan.FromSeconds(int.Parse(v, CultureInfo.InvariantCulture));
        if (!DateTimeOffset.TryParseExact(v, "r", CultureInfo.InvariantCulture, DateTimeStyles.AssumeUniversal, out var at)) return null;
        var wait = at - now;
        return wait > TimeSpan.Zero ? wait : TimeSpan.Zero;
    }
}

public sealed class ApiException(int status, string? code, TimeSpan? retryAfter, JsonNode? body)
    : Exception(BuildMessage(status, code, body))
{
    public int Status { get; } = status;
    public string? Code { get; } = code;
    public TimeSpan? RetryAfter { get; } = retryAfter;
    public JsonNode? Body { get; } = body;

    private static string BuildMessage(int status, string? code, JsonNode? body)
    {
        var detail = (body as JsonObject)?["message"] is JsonValue m && m.TryGetValue<string>(out var s) ? $": {s}" : "";
        return $"HTTP {status}{(code is null ? "" : " " + code)}{detail}";
    }

    public static ApiException FromResponse(ApiResponse res, DateTimeOffset? now = null) =>
        new(res.Status, ApiErrors.ErrorCodeOf(res.Body), ApiErrors.ParseRetryAfter(res.Header("Retry-After"), now ?? DateTimeOffset.UtcNow), res.Body);
}
```

Sınıflandırıcı varsayılan olarak yalnız 429, 502, 503 ve 504'ü yeniden dener. Kod başına gerçek sınıf (`yes`,
`after-fix`, `no`) hata kodunun `errors/<kategori>.md` dosyasındadır; entegrasyonun karşılaşacağı kodları örnekteki
kod-sınıf sözlüğüne ekleyin. `yes` üstel beklenir (taban 1 s, en çok 5 deneme, `Retry-After` önce gelir, sarsıntı
eklenir); `after-fix` ve `no` hemen durur. Bekleme işlevi (`RetryOptions` içindeki `Sleep`) enjekte edilir; testte
gerçek bekleme olmaz.

```csharp
public enum RetryClass { Yes, AfterFix, No }

public sealed record RetryOptions
{
    public int MaxAttempts { get; init; } = 5; // toplam deneme
    public TimeSpan BaseDelay { get; init; } = TimeSpan.FromSeconds(1);
    public TimeSpan MaxDelay { get; init; } = TimeSpan.FromSeconds(30);
    // Ağ hatası ve zaman aşımı; yalnız mükerrer korumalı isteklerde (aynı ETTN + aynı gövde) açın.
    public bool RetryOnNetworkError { get; init; }
    public Func<TimeSpan, Task> Sleep { get; init; } = d => Task.Delay(d); // testte enjekte edilir
    public Func<double> Random { get; init; } = System.Random.Shared.NextDouble; // sarsıntı (jitter) kaynağı
}

public static class Retry
{
    /// <summary>
    /// Kod başına gerçek sınıf `references/errors/&lt;kategori&gt;.md` dosyasında, her kodun "Yeniden deneme" satırındadır.
    /// Entegrasyonun karşılaşacağı kodları buraya ekleyin; listede olmayan kod HTTP durumuna göre sınıflanır.
    /// </summary>
    public static readonly Dictionary<string, RetryClass> RetryClassByCode = new()
    {
        ["SERVICE_BUSY"] = RetryClass.Yes,
        ["BRANCH_INACTIVE"] = RetryClass.AfterFix,
        ["NO_DEFAULT_SERIES"] = RetryClass.AfterFix,
        ["DUPLICATE_UUID"] = RetryClass.No,
        ["ETTN_RETIRED"] = RetryClass.No,
        ["ETTN_TYPE_CHANGED"] = RetryClass.AfterFix,
    };

    /// <summary>ETTN çakışması: yalnız bu kodlar `Conflict` sayılır; diğer 409'lar sınıflandırıcıdan geçer.</summary>
    public static readonly IReadOnlySet<string> EttnConflictCodes = new HashSet<string> { "DUPLICATE_UUID", "ETTN_RETIRED", "ETTN_TYPE_CHANGED" };

    public static RetryClass Classify(int status, string? code)
    {
        if (code is not null && RetryClassByCode.TryGetValue(code, out var known)) return known;
        return status is 429 or 502 or 503 or 504 ? RetryClass.Yes : RetryClass.No;
    }

    /// <summary>
    /// Yeniden denenebilir istisna: yalnız ağ hatası (durum kodu olmayan HttpRequestException) ve zaman aşımı.
    /// Diğerleri (geçersiz başlık, çağıranın iptali) programlama ya da akış hatasıdır; hemen fırlatılır.
    /// </summary>
    public static bool IsTransientError(Exception e) => e switch
    {
        HttpRequestException { StatusCode: null } => true,
        TimeoutException => true,
        TaskCanceledException { InnerException: TimeoutException } => true, // HttpClient.Timeout
        _ => false,
    };

    private static TimeSpan DelayFor(int attempt, TimeSpan? retryAfter, RetryOptions o)
    {
        // Retry-After önce gelir: en az o kadar beklenir; üstüne küçük bir sarsıntı eklenir.
        if (retryAfter is { } ra) return ra + TimeSpan.FromMilliseconds(Math.Floor(o.Random() * 250));
        var exp = Math.Min(o.BaseDelay.TotalMilliseconds * Math.Pow(2, attempt - 1), o.MaxDelay.TotalMilliseconds);
        return TimeSpan.FromMilliseconds(exp + Math.Floor(o.Random() * exp * 0.2));
    }

    /// <summary>`Yes` sınıfı üstel bekleme ile yeniden denenir; `AfterFix` ve `No` hemen ApiException olarak fırlatılır.</summary>
    public static async Task<ApiResponse> WithRetryAsync(Func<Task<ApiResponse>> call, RetryOptions? options = null)
    {
        var o = options ?? new RetryOptions();
        for (var attempt = 1; ; attempt++)
        {
            ApiResponse res;
            try
            {
                res = await call().ConfigureAwait(false);
            }
            catch (Exception e) when (o.RetryOnNetworkError && IsTransientError(e) && attempt < o.MaxAttempts)
            {
                // Ağ hatası ya da zaman aşımı: sunucu isteği almış olabilir.
                await o.Sleep(DelayFor(attempt, null, o)).ConfigureAwait(false);
                continue;
            }
            if (res.Status < 400) return res;
            var error = ApiException.FromResponse(res);
            if (Classify(res.Status, error.Code) != RetryClass.Yes || attempt >= o.MaxAttempts) throw error;
            await o.Sleep(DelayFor(attempt, error.RetryAfter, o)).ConfigureAwait(false);
        }
    }
}
```

İstisnalardan yalnız ağ hatası ve zaman aşımı yeniden denenir: durum kodu taşımayan `HttpRequestException`,
`TimeoutException` ve iç istisnası `TimeoutException` olan `TaskCanceledException`. Çağıranın kendi iptali
(`CancellationToken`) yeniden denenmez. Diğer istisnalar programlama hatasıdır ve hemen fırlatılır.

## Belge gönderme ve mükerrer koruması

Akış: ETTN'i istemcide üretin (`Guid.NewGuid()`) → gövdeyle birlikte kalıcı olarak kaydedin → `POST /v1/documents`.
Yeniden denemede kayıttaki gövdeyi aynen gönderin. Aynı ETTN ve aynı gövde 202 ve `replayed: true` döner; bunu
başarı sayın. `Idempotency-Key` başlığı yok sayılır. 409 yanıtları yeniden denenmez. Yalnız ETTN çakışma kodları
(ör. `DUPLICATE_UUID`: aynı ETTN farklı gövdeyle) bir çakışmadır; geliştiriciye bildirin. Ayrıntı:
[api/documents/send.md](api/documents/send.md), [integration-patterns.md](integration-patterns.md).

```csharp
public enum OutboxStatus { Pending, Accepted, Conflict, Failed }

/// <param name="Payload">Gönderilecek gövdenin kendisi; yeniden denemede bayt bayt aynısı gider.</param>
/// <param name="Branch">Gönderimde fiilen kullanılan şube durumu: şube kodu ya da null (şubesiz, X-Branch gönderilmedi).
/// Yeniden denemede aynı durum gider; null ise başlık gönderilmez.</param>
public sealed record OutboxRecord(string Ettn, string Payload, string? Branch, OutboxStatus Status);

/// <summary>Kalıcı gönderim kaydı (ör. veritabanı tablosu). Uygulama sizin altyapınızdadır.</summary>
public interface IOutboxStore
{
    Task SaveAsync(OutboxRecord record);
    Task UpdateAsync(string ettn, OutboxStatus status);
}

/// <param name="Replayed">true: aynı ETTN ve aynı gövde daha önce kabul edilmiş; başarıdır.</param>
public sealed record SendResult(string Ettn, bool Replayed, JsonNode? Response);

public static class DocumentSender
{
    /// <summary>JSON belgeyi gönderir: ETTN üret → gövdeyi kaydet → POST /v1/documents.</summary>
    public static async Task<SendResult> SendDocumentAsync(
        BelgenizClient client, IOutboxStore outbox, JsonObject document, RetryOptions? options = null)
    {
        var ettn = Guid.NewGuid().ToString(); // UUID v4; belgenin ETTN'i olur
        var doc = (JsonObject)document.DeepClone();
        doc["uuid"] = ettn;
        var payload = new JsonObject { ["document"] = doc }.ToJsonString();
        var record = new OutboxRecord(ettn, payload, client.BranchId, OutboxStatus.Pending);
        await outbox.SaveAsync(record).ConfigureAwait(false); // gönderimden ÖNCE
        return await SubmitOutboxRecordAsync(client, outbox, record, options).ConfigureAwait(false);
    }

    /// <summary>
    /// Kayıttaki gövdeyi kayıttaki şube durumuyla (şubesizse başlıksız) gönderir. Süreç yarıda kalırsa `Pending`
    /// kayıtları bununla yeniden gönderin: aynı şubede aynı ETTN ve aynı gövde çift belge üretmez, yanıt 202 ve
    /// `replayed: true` olur. İstemcinin o anki şubesi kullanılmaz: başka şubede aynı ETTN 409 alır.
    /// </summary>
    public static async Task<SendResult> SubmitOutboxRecordAsync(
        BelgenizClient client, IOutboxStore outbox, OutboxRecord record, RetryOptions? options = null)
    {
        // Güvenli: aynı şube + aynı ETTN + aynı gövde.
        var o = (options ?? new RetryOptions()) with { RetryOnNetworkError = true };
        try
        {
            var res = await Retry.WithRetryAsync(
                () => client.RequestWithBranchAsync(HttpMethod.Post, "/v1/documents", record.Payload, record.Branch), o).ConfigureAwait(false);
            await outbox.UpdateAsync(record.Ettn, OutboxStatus.Accepted).ConfigureAwait(false);
            var replayed = res.Body is JsonObject b && b["replayed"] is JsonValue v && v.TryGetValue<bool>(out var r) && r;
            return new SendResult(record.Ettn, replayed, res.Body);
        }
        catch (ApiException e) when (e.Status == 409 && e.Code is not null && Retry.EttnConflictCodes.Contains(e.Code))
        {
            // ETTN çakışması: aynı ETTN farklı gövdeyle ya da başka şubede kayıtlı veya ETTN kullanılamaz.
            // Otomatik yeniden denemeyin; geliştiriciye bildirin. Yeni belge için yeni ETTN gerekir.
            await outbox.UpdateAsync(record.Ettn, OutboxStatus.Conflict).ConfigureAwait(false);
            throw;
        }
        catch (ApiException e) when (Retry.Classify(e.Status, e.Code) != RetryClass.Yes)
        {
            // `AfterFix`: düzeltip gönderin; hata kodunun belgesine bakın.
            await outbox.UpdateAsync(record.Ettn, OutboxStatus.Failed).ConfigureAwait(false);
            throw;
        }
        // Ağ hatası ve denemesi tükenen `Yes` hatalarında kayıt `Pending` kalır; sonra aynı kayıtla yeniden gönderin.
    }
}
```

`IOutboxStore` bir arayüzdür ve sizin veritabanınızda durur. Kayıt gövdeyle birlikte gönderimde fiilen kullanılan
şube durumunu da saklar: şube kodu ya da `null` (şubesiz, `X-Branch` gönderilmedi). Aynı şubede aynı ETTN ve aynı
gövde `replayed` alır, başka şubede aynı ETTN 409 alır. Süreç yarıda kalırsa `Pending` kayıtları
`SubmitOutboxRecordAsync` ile yeniden gönderin; istek istemcinin o anki şubesiyle değil, kayıttaki şube durumuyla
(şubesizse başlıksız) gider (`RequestWithBranchAsync`). Yalnız ETTN çakışma kodları (`DUPLICATE_UUID`,
`ETTN_RETIRED`, `ETTN_TYPE_CHANGED`) kaydı `Conflict` yapar. Diğer 409'lar da yeniden denenmez ve kayıt `Failed`
olur; sınıfları hata kataloğundaki gibidir (`after-fix` ya da `no`; ör. `NO_DEFAULT_SERIES` ve `BRANCH_INACTIVE`
`after-fix`'tir).

## Webhook alıcısı

İmzayı ham gövde baytları (`byte[]`) üzerinde doğrulayın: `x-webhook-signature` başlığındaki `t` ve bir ya da iki
`v1` değeri, iki yönlü zaman toleransı (varsayılan 300 s) ve `CryptographicOperations.FixedTimeEquals` ile sabit
zamanlı karşılaştırma. Bozuk başlık ya da gövde istisna atmaz, `false` döner. Sır boş ya da `null` ise doğrulama
`false` döner; işleyici boş sırla kurulmaz, sırrı içermeyen bir yapılandırma hatası (`ArgumentException`) atar.
Sırrı `BELGENIZ_WEBHOOK_SECRET` gibi bir ortam değişkeninde tutun
([guide-webhooks-overview.md](guide-webhooks-overview.md)).

```csharp
public static class WebhookSignature
{
    private static readonly Regex TimestampFormat = new(@"^[0-9]{1,15}\z", RegexOptions.CultureInvariant); // yalnız ASCII rakam
    private static readonly Regex HexFormat = new(@"^(?:[0-9a-fA-F]{2})+\z", RegexOptions.CultureInvariant);

    /// <summary>`x-webhook-signature: t=&lt;unix saniye&gt;,v1=&lt;hex&gt;[,v1=&lt;hex&gt;]` başlığını ayrıştırır.</summary>
    public static (long? T, IReadOnlyList<string> V1) ParseHeader(string header)
    {
        long? t = null;
        var v1 = new List<string>();
        foreach (var part in header.Split(','))
        {
            var i = part.IndexOf('=');
            if (i < 0) continue;
            var key = part[..i].Trim();
            var value = part[(i + 1)..].Trim();
            if (key == "t" && TimestampFormat.IsMatch(value)) t = long.Parse(value, CultureInfo.InvariantCulture);
            else if (key == "v1" && value.Length > 0) v1.Add(value);
        }
        return (t, v1);
    }

    /// <summary>
    /// İmzayı HAM gövde baytları üzerinde doğrular: HMAC-SHA256(`&lt;t&gt;.&lt;ham gövde&gt;`), onaltılık. Sır döndürmede
    /// başlıkta iki `v1` gelir; biri tutarsa geçerlidir. Tolerans iki yönlüdür. Bozuk girdide istisna atmaz, false döner.
    /// Sır boş ya da null ise false döner: boş sırla üretilmiş imza geçerli sayılmaz.
    /// </summary>
    public static bool Verify(
        byte[]? rawBody, string? signatureHeader, string? secret, int toleranceSec = 300, Func<DateTimeOffset>? now = null)
    {
        if (rawBody is null || string.IsNullOrEmpty(signatureHeader) || string.IsNullOrEmpty(secret)) return false;
        var (t, v1) = ParseHeader(signatureHeader);
        if (t is null || v1.Count == 0) return false;

        var nowSec = (now ?? (() => DateTimeOffset.UtcNow))().ToUnixTimeSeconds();
        if (Math.Abs(nowSec - t.Value) > toleranceSec) return false;

        using var hmac = IncrementalHash.CreateHMAC(HashAlgorithmName.SHA256, Encoding.UTF8.GetBytes(secret));
        hmac.AppendData(Encoding.ASCII.GetBytes(t.Value.ToString(CultureInfo.InvariantCulture) + "."));
        hmac.AppendData(rawBody);
        var expected = hmac.GetHashAndReset();
        // Biçimi bozuk imza önce elenir; FixedTimeEquals uzunluk farkında false döner, karşılaştırma sabit zamanlıdır.
        return v1.Any(sig => HexFormat.IsMatch(sig) && CryptographicOperations.FixedTimeEquals(Convert.FromHexString(sig), expected));
    }
}
```

İşleyici çatıdan bağımsızdır ve ASP.NET bağımlılığı getirmez: önce ham gövdeyi alır, imzayı doğrular, sonra JSON'u
ayrıştırır. Yinelenen olayları zarftaki `id` ile ayıklar, olayı kuyruğa koyar ve hemen 2xx döner; asıl iş kuyrukta
yapılır. ASP.NET Core'da ham gövdeyi model bağlamadan önce alın:

- Minimal API: uç işlevine gövdeyi tipli parametre olarak almayın, yoksa imza ham baytlar yerine yeniden
  serileştirilmiş veriyle hesaplanır. `HttpRequest` alın, `Request.Body` akışını `HandleStreamAsync` işlevine verin
  ve dönen durum kodunu `Results.StatusCode` ile yazın.
- Ara katman ya da denetleyici gövdeyi daha önce okuyorsa `Request.EnableBuffering()` çağırın, baytları okuyun ve
  akışın konumunu başa alın; ardından baytları `HandleAsync` işlevine verin.

```csharp
/// <param name="Id">Olay kimliği: yeniden denemede ve yeniden göndermede aynı kalır.</param>
public sealed record WebhookEnvelope(string Id, string Type, int Version, string CreatedAt, JsonElement Data);

/// <summary>
/// İşlenmiş olay kimlikleri. `ClaimAsync` atomik benzersiz eklemedir: aynı `id` için yalnız ilk çağıran true alır.
/// Gerçek uygulama DB benzersiz kısıtıyla yapılır: `INSERT … ON CONFLICT DO NOTHING` ve etkilenen satır 1 ise true.
/// `ReleaseAsync`, kuyruğa koyma başarısız olunca kaydı siler; gönderenin yeniden denemesi olayı yeniden işler.
/// </summary>
public interface ISeenStore
{
    Task<bool> ClaimAsync(string eventId);
    Task ReleaseAsync(string eventId);
}

/// <summary>Bellek içi örnek (tek süreç, test için). Üretimde paylaşılan bir veritabanı kullanın.</summary>
public sealed class MemorySeenStore : ISeenStore
{
    private readonly ConcurrentDictionary<string, byte> _ids = new();

    public Task<bool> ClaimAsync(string eventId) => Task.FromResult(_ids.TryAdd(eventId, 0)); // TryAdd atomiktir

    public Task ReleaseAsync(string eventId)
    {
        _ids.TryRemove(eventId, out _);
        return Task.CompletedTask;
    }
}

/// <summary>
/// Çatıdan bağımsız alıcı: ham gövde → imza → `id` ile tekrar ayıklama → kuyruk → hızlı 2xx. Dönen durum kodunu
/// çatınızın yanıtına yazın. ASP.NET Core Minimal API bağlaması (gövde JSON bağlayıcısından geçmez, ham akıştan okunur):
///   app.MapPost("/belgeniz/webhook", async (HttpRequest req, WebhookHandler h) =>
///       Results.StatusCode(await h.HandleStreamAsync(req.Body, req.Headers["x-webhook-signature"], req.HttpContext.RequestAborted)));
/// MVC denetleyicisinde gövdeyi [FromBody] ile almayın. Gövdeyi başka bir ara katman da okuyorsa önce
/// Request.EnableBuffering() çağırın, baytları okuyun ve Request.Body.Position = 0 yapın.
/// Sır boş ya da null ise işleyici kurulmaz: istek sırasında değil, kurulumda yapılandırma hatası atılır.
/// </summary>
public sealed class WebhookHandler(
    string? secret, // whsec_… sırrı; ortamdan okuyun (ör. BELGENIZ_WEBHOOK_SECRET)
    ISeenStore seen,
    Func<WebhookEnvelope, Task> enqueue, // iş kuyrukta yapılır; burada yalnız sıraya koyun
    // Gövde üst sınırı alıcının kendi korumasıdır; belge olay yükü için bir üst sınır vermez. 413 kalıcı bir 4xx'tir ve
    // teslimi düşürür; bu yüzden sınırı geniş tutun (varsayılan 10 MB).
    long maxBodyBytes = 10 * 1024 * 1024,
    int toleranceSec = 300,
    Func<DateTimeOffset>? now = null)
{
    private static readonly JsonSerializerOptions JsonOptions = new(JsonSerializerDefaults.Web);

    // Kurulum denetimi: ileti sırrın hiçbir parçasını taşımaz.
    private readonly string _secret = string.IsNullOrEmpty(secret)
        ? throw new ArgumentException("BELGENIZ_WEBHOOK_SECRET tanımlı değil: webhook sırrı boş olamaz")
        : secret;

    public long MaxBodyBytes { get; } = maxBodyBytes;

    public async Task<int> HandleAsync(byte[] rawBody, string? signatureHeader)
    {
        if (rawBody.LongLength > MaxBodyBytes) return 413;
        if (!WebhookSignature.Verify(rawBody, signatureHeader, _secret, toleranceSec, now)) return 401;

        // JSON yalnız imza doğrulandıktan SONRA ayrıştırılır.
        WebhookEnvelope? evt;
        try
        {
            evt = JsonSerializer.Deserialize<WebhookEnvelope>(rawBody, JsonOptions);
        }
        catch (JsonException)
        {
            return 400;
        }
        if (evt is null || string.IsNullOrEmpty(evt.Id)) return 400;

        var claimed = false;
        try
        {
            claimed = await seen.ClaimAsync(evt.Id).ConfigureAwait(false); // false: bu olay zaten alındı, yalnız 2xx dön
            if (claimed) await enqueue(evt).ConfigureAwait(false);
        }
        catch (Exception)
        {
            // Kuyruk hatası: kaydı geri al ki gönderenin yeniden denemesi olayı işlesin. 5xx yeniden denenir.
            if (claimed)
            {
                try { await seen.ReleaseAsync(evt.Id).ConfigureAwait(false); } catch (Exception) { /* yut: yanıt zaten 5xx */ }
            }
            return 500;
        }
        return 200;
    }

    /// <summary>Gövdeyi akıştan sınırı aşmadan bayt olarak okur; sınır aşılınca 413 döner ve kalanı okumaz.</summary>
    public async Task<int> HandleStreamAsync(Stream body, string? signatureHeader, CancellationToken ct = default)
    {
        using var buffer = new MemoryStream();
        var chunk = new byte[81920];
        int n;
        while ((n = await body.ReadAsync(chunk, ct).ConfigureAwait(false)) > 0)
        {
            if (buffer.Length + n > MaxBodyBytes) return 413;
            buffer.Write(chunk, 0, n);
        }
        return await HandleAsync(buffer.ToArray(), signatureHeader).ConfigureAwait(false);
    }
}
```

Tekrar ayıklama atomik olmalı: `ISeenStore` içindeki `ClaimAsync` benzersiz eklemedir ve aynı `id` için yalnız ilk
çağıran `true` alır. Örnekteki bellek içi uygulama (`ConcurrentDictionary`) tek süreç içindir. Gerçek uygulamada
olay kimliğine DB benzersiz kısıtı koyun ya da `INSERT … ON CONFLICT DO NOTHING` kullanın; etkilenen satır 1 ise
`true` dönün. Kuyruğa koyma başarısız olursa `ReleaseAsync` kaydı siler. Tüketici yine de idempotent olmalıdır.

İmza doğrulanamazsa 401 dönün. 401 dahil 4xx kalıcıdır: teslim yeniden denenmez. Yalnız 5xx, 408, 429, ağ hatası ve
zaman aşımı yeniden denenir ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Kaçan bir teslimi
[api/webhooks/deliveries.md](api/webhooks/deliveries.md) ile bulun ve
[api/webhooks/redeliver.md](api/webhooks/redeliver.md) ile yeniden gönderin. Sunucu saatini NTP ile eşitli tutun:
saat kayması imzayı tolerans dışına iter, teslim 401 alır ve kalıcı olarak düşer.

İmza kodunuzu [assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) dosyasındaki her
durumla sınayın: `expectValid` ile aynı sonucu vermeli.

Örnek alıcı gövde boyutunu `maxBodyBytes` ile sınırlar (varsayılan 10 MB) ve aşılınca 413 döner; sınırı aşan akışın
kalanını okumaz. Kestrel'in kendi `MaxRequestBodySize` sınırı (varsayılan yaklaşık 28,6 MB) bundan bağımsızdır;
ikisini uyumlu tutun. Belge olay yükü için bir üst sınır verilmez; 413 kalıcı olduğundan sınırı dar tutmayın.

## Sayfalama

Liste uçları imleç (`cursor`) modelini kullanır. İlk istekte `limit` verin; yanıttaki `page` nesnesinin `next_cursor`
alanı doluysa sonraki isteğe `cursor` olarak aynen koyun; `has_more` alanı `false` olunca durun. İmleci kendiniz
üretmeyin. Alanlar uç dosyasında: [api/documents/list.md](api/documents/list.md). Ayrı örnek kod gerekmez;
istemcinin `RequestAsync` yöntemi ve `WithRetryAsync` yeter.

## OpenAPI'den kod üretimi (isteğe bağlı)

Tip tanımı isterseniz şemayı https://docs.belgeniz.com/openapi/test.json adresinden alıp NSwag ya da Kiota ile
model sınıfları üretebilirsiniz. Bu isteğe bağlıdır; yukarıdaki istemci tip üretimi olmadan çalışır. Üretilen
modeller alan adları için yardımcıdır, davranış (hata, yeniden deneme, mükerrer koruması) için bu dosyayı izleyin.
