# Dil tarifi: PHP

Projenin dili PHP ise istemciyi ve webhook alıcısını yazmadan önce bu dosyayı okuyun. Kod parçaları sınanmış örnek
projeden gelir (PHP 8.3 ve PHPUnit); kendi projenizin yapısına uyarlayın, davranışı değiştirmeyin. Uç ayrıntısı her
zaman `api/<alan>/<eylem>.md` dosyasındadır.

## Kurulum

Çalışma zamanı bağımlılığı yoktur: `ext-curl`, `ext-json` ve yerleşik `hash_hmac`, `hash_equals`, `random_bytes`
yeter. Örneğin testleri PHPUnit ister; sürümü `composer.json` içinde sabitleyin, `composer.lock` dosyasını depoya
koyun ve kilitten kurun:

```bash
composer install --no-interaction --prefer-dist
```

Adresi ve anahtarı `BELGENIZ_API_URL` ve `BELGENIZ_API_KEY` ortam değişkenlerine koyun; önce test ortamı adresini
kullanın ([guide-docs-test-and-live.md](guide-docs-test-and-live.md)). Anahtarı koda yazmayın
([security.md](security.md)). Örnekte yardımcı türler iki dosyada toplanmıştır; kendi projenizde her sınıfı ayrı
dosyaya koyun (PSR-4). Projeniz Guzzle ya da Symfony HttpClient kullanıyorsa taşıyıcıyı (`Transport`) onunla
yazabilirsiniz; davranış aynı kalmalı.

## İstemci

İstemci adresi ve anahtarı ortamdan okur, her isteğe Bearer başlığını koyar, şube verildiyse `X-Branch` ekler ve
her isteğe zaman aşımı koyar. HTTP çağrısı `Transport` arayüzünün arkasındadır; testte sahte taşıyıcı verilir. Anahtar
özel alandadır: `__debugInfo` ve `JsonSerializable` sayesinde `var_dump`, `print_r` ve `json_encode` çıktısında
görünmez. Biçimi bozuk anahtar istekten önce, anahtarı iletiye yazmadan reddedilir. `#[\SensitiveParameter]` yalnız
işaretli parametrenin değerini istisna izinde (`getTrace()`, `print_r`, `json_encode`) gizler: örnekte anahtar
parametresi ve `Transport::send` içindeki `$headers` işaretlidir. İşaret kalıtılmaz; kendi taşıyıcınızda `$headers`
parametresini de işaretleyin. `var_export` `__debugInfo`'yu atlar ve istemcinin özel alanını, dolayısıyla anahtarı
yazabilir; istemciyi ya da izi `var_export` ile günlüğe yazmayın.

Her isteğe uygulamanızı tanıtan açıklayıcı bir `User-Agent` başlığı koymanız önerilir (ör. `acme-erp/1.4`); dil
kitaplığının varsayılan adını kullanmayın.

```php
/** Ağ hatası: bağlantı kurulamadı, kesildi ya da yanıt gelmedi. Sunucu isteği almış olabilir. */
class NetworkException extends \RuntimeException
{
}

/** İstek zaman aşımına uğradı. */
final class TimeoutException extends NetworkException
{
}

/** Taşıyıcının ham yanıtı. Başlık adları küçük harflidir. */
final class HttpResponse
{
    /** @param array<string, string> $headers */
    public function __construct(
        public readonly int $status,
        public readonly array $headers,
        public readonly string $body,
    ) {
    }
}

/**
 * HTTP çağrısı bu arayüzün arkasındadır: üretimde CurlTransport, testte sahte taşıyıcı. `$headers` anahtarı
 * (Authorization) taşır; her uygulama parametreyi #[\SensitiveParameter] ile işaretlemelidir: işaret kalıtılmaz.
 */
interface Transport
{
    /** @param array<string, string> $headers */
    public function send(string $method, string $url, #[\SensitiveParameter] array $headers, ?string $body, float $timeoutSec): HttpResponse;
}

final class CurlTransport implements Transport
{
    private const TIMEOUT = 28; // CURLE_OPERATION_TIMEDOUT
    // Çözümleme, bağlantı, TLS el sıkışması, boş yanıt, gönderme ve alma hataları.
    private const NETWORK = [6, 7, 35, 52, 55, 56];

    public function send(string $method, string $url, #[\SensitiveParameter] array $headers, ?string $body, float $timeoutSec): HttpResponse
    {
        $lines = ['Expect:']; // büyük gövdede "100-continue" beklemesini kapatır
        foreach ($headers as $name => $value) {
            $lines[] = $name . ': ' . $value;
        }
        $responseHeaders = [];
        $ch = curl_init();
        curl_setopt_array($ch, [
            CURLOPT_URL => $url,
            CURLOPT_CUSTOMREQUEST => $method,
            CURLOPT_HTTPHEADER => $lines,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT_MS => (int) round($timeoutSec * 1000),
            CURLOPT_HEADERFUNCTION => static function ($ch, string $line) use (&$responseHeaders): int {
                if (str_starts_with($line, 'HTTP/')) {
                    $responseHeaders = []; // yönlendirme ya da ara yanıt: yalnız son yanıtın başlıkları kalır
                } elseif (($i = strpos($line, ':')) !== false) {
                    $responseHeaders[strtolower(trim(substr($line, 0, $i)))] = trim(substr($line, $i + 1));
                }
                return strlen($line);
            },
        ]);
        if ($body !== null) {
            curl_setopt($ch, CURLOPT_POSTFIELDS, $body);
        }
        $text = curl_exec($ch);
        if (!is_string($text)) {
            // İleti curl'ün hata metnidir; istek başlıklarını (anahtarı) içermez.
            $errno = curl_errno($ch);
            $error = curl_error($ch);
            if ($errno === self::TIMEOUT) {
                throw new TimeoutException('zaman aşımı: ' . $error);
            }
            if (in_array($errno, self::NETWORK, true)) {
                throw new NetworkException('ağ hatası: ' . $error);
            }
            throw new \RuntimeException('curl hatası ' . $errno . ': ' . $error);
        }
        return new HttpResponse((int) curl_getinfo($ch, CURLINFO_RESPONSE_CODE), $responseHeaders, $text);
    }
}

final class ApiResponse
{
    /**
     * @param array<string, string> $headers küçük harfli başlık adı → değer
     * @param mixed $body JSON ise ayrıştırılmış dizi, değilse düz metin, boşsa null
     */
    public function __construct(
        public readonly int $status,
        public readonly array $headers,
        public readonly mixed $body,
    ) {
    }

    public function header(string $name): ?string
    {
        return $this->headers[strtolower($name)] ?? null;
    }
}

final class Client implements \JsonSerializable
{
    public readonly string $baseUrl;
    private readonly Transport $transport;

    /** Anahtar özel alandadır; var_dump, print_r ve json_encode onu göstermez (bkz. __debugInfo, jsonSerialize). */
    public function __construct(
        string $baseUrl, // ör. test ortamı: https://api-sandbox.belgeniz.com
        #[\SensitiveParameter] private readonly string $apiKey,
        public readonly ?string $branchId = null, // isteğe bağlı: X-Branch başlığı (şube UUID)
        public readonly float $timeoutSec = 30.0,
        ?Transport $transport = null,
    ) {
        self::assertApiKeyFormat($apiKey);
        $this->baseUrl = rtrim($baseUrl, '/');
        $this->transport = $transport ?? new CurlTransport();
    }

    /** Adres ve anahtar ortamdan okunur; koda, depoya ve günlüğe yazılmaz. */
    public static function fromEnv(?array $env = null, ?Transport $transport = null): self
    {
        $env ??= getenv();
        $baseUrl = $env['BELGENIZ_API_URL'] ?? '';
        if ($baseUrl === '') {
            throw new \InvalidArgumentException('BELGENIZ_API_URL ortam değişkeni tanımlı değil');
        }
        return new self($baseUrl, $env['BELGENIZ_API_KEY'] ?? '', transport: $transport);
    }

    /**
     * Anahtarın biçimini denetler. Boşluklu ya da kontrol karakterli anahtar başlığa yazılmadan reddedilir. İleti
     * anahtarın hiçbir parçasını taşımaz. #[\SensitiveParameter] işaretli parametrenin değeri istisna izinde
     * (getTrace, print_r, json_encode) SensitiveParameterValue olarak görünür; işaretsiz parametreler korunmaz.
     */
    public static function assertApiKeyFormat(#[\SensitiveParameter] string $apiKey): void
    {
        if ($apiKey === '') {
            throw new \InvalidArgumentException('BELGENIZ_API_KEY ortam değişkeni tanımlı değil');
        }
        // Yalnız görünür ASCII (0x21–0x7E): boşluk, satır sonu, sekme ve diğer kontrol karakterleri yasak.
        if (preg_match('/\A[\x21-\x7e]+\z/', $apiKey) !== 1) {
            throw new \InvalidArgumentException(
                'BELGENIZ_API_KEY biçimi geçersiz: boşluk ya da kontrol karakteri içeriyor (değeri yeniden kopyalayın)',
            );
        }
    }

    /**
     * Tek istek; yeniden deneme yapmaz (bkz. Retry::run). `$body` önceden serileştirilmiş JSON'dur. İstemcinin şubesi
     * varsa X-Branch olarak gider.
     */
    public function request(string $method, string $path, ?string $body = null): ApiResponse
    {
        return $this->requestWithBranch($method, $path, $body, $this->branchId);
    }

    /**
     * `request` gibidir, ama şube durumu açıkça verilir: `$branchId` null ya da boşsa X-Branch GÖNDERİLMEZ (istemcinin
     * şubesine düşülmez). Gönderim kaydını kayıttaki şube durumuyla yeniden göndermek için kullanılır.
     */
    public function requestWithBranch(string $method, string $path, ?string $body, ?string $branchId): ApiResponse
    {
        $headers = ['Authorization' => 'Bearer ' . $this->apiKey, 'Accept' => 'application/json'];
        if ($branchId !== null && $branchId !== '') {
            $headers['X-Branch'] = $branchId;
        }
        if ($body !== null) {
            $headers['Content-Type'] = 'application/json';
        }
        $res = $this->transport->send($method, $this->baseUrl . $path, $headers, $body, $this->timeoutSec);

        $parsed = $res->body === '' ? null : $res->body;
        if ($res->body !== '' && str_contains($res->headers['content-type'] ?? '', 'json')) {
            $decoded = json_decode($res->body, true);
            if (json_last_error() === JSON_ERROR_NONE) {
                $parsed = $decoded;
            }
        }
        return new ApiResponse($res->status, $res->headers, $parsed);
    }

    /** Günlüğe yazılabilir görünüm: anahtar yok. */
    public function jsonSerialize(): array
    {
        return ['baseUrl' => $this->baseUrl, 'branchId' => $this->branchId, 'apiKey' => '***'];
    }

    public function __debugInfo(): array
    {
        return $this->jsonSerialize();
    }
}
```

## Hatalar ve yeniden deneme

Hata kodunu gövdeden `errorCode ?? code ?? error` sırasıyla okuyun. Gövde ayrıştırılamadan reddedilen isteklerde
`error` alanı HTTP durum adıdır, kod değildir ([errors-index.md](errors-index.md)). `Retry-After` saniye ya da HTTP
tarihi olabilir. PHP'nin yerleşik istisnasında `code` alanı tamsayı olduğundan örnek kodu `errorCode` özelliğinde
taşır.

```php
final class Errors
{
    /**
     * Hata kodu gövdeden okunur: `errorCode ?? code ?? error`.
     * Gövde ayrıştırılamadan reddedilen isteklerde biçim `{ statusCode, code, error, message, errorCode }` olur;
     * orada `error` HTTP durum adıdır ("Payload Too Large"), kod değildir.
     */
    public static function codeOf(mixed $body): ?string
    {
        if (!is_array($body)) {
            return null;
        }
        $str = static fn (mixed $v): ?string => is_string($v) && $v !== '' ? $v : null;
        $code = $str($body['errorCode'] ?? null) ?? $str($body['code'] ?? null);
        if ($code !== null || is_int($body['statusCode'] ?? null)) {
            return $code;
        }
        return $str($body['error'] ?? null);
    }

    /** `Retry-After`: saniye ya da HTTP tarihi → milisaniye. Okunamazsa null. */
    public static function parseRetryAfter(?string $value, ?int $nowMs = null): ?int
    {
        if ($value === null) {
            return null;
        }
        $v = trim($value);
        if (preg_match('/\A\d+\z/', $v) === 1) {
            return (int) $v * 1000;
        }
        $at = \DateTimeImmutable::createFromFormat('!D, d M Y H:i:s \G\M\T', $v, new \DateTimeZone('UTC'));
        if ($at === false) {
            return null;
        }
        $nowMs ??= (int) floor(microtime(true) * 1000);
        return max(0, $at->getTimestamp() * 1000 - $nowMs);
    }
}

final class ApiException extends \RuntimeException
{
    public function __construct(
        public readonly int $status,
        public readonly ?string $errorCode,
        public readonly ?int $retryAfterMs,
        public readonly mixed $body,
    ) {
        $detail = is_array($body) && is_string($body['message'] ?? null) ? ': ' . $body['message'] : '';
        parent::__construct('HTTP ' . $status . ($errorCode !== null ? ' ' . $errorCode : '') . $detail);
    }

    public static function fromResponse(ApiResponse $res, ?int $nowMs = null): self
    {
        return new self($res->status, Errors::codeOf($res->body), Errors::parseRetryAfter($res->header('retry-after'), $nowMs), $res->body);
    }
}
```

Sınıflandırıcı varsayılan olarak yalnız 429, 502, 503 ve 504'ü yeniden dener. Kod başına gerçek sınıf (`yes`,
`after-fix`, `no`) hata kodunun `errors/<kategori>.md` dosyasındadır; entegrasyonun karşılaşacağı kodları örnekteki
kod-sınıf dizisine ekleyin. `yes` üstel beklenir (taban 1 s, en çok 5 deneme, `Retry-After` önce gelir, sarsıntı
eklenir); `after-fix` ve `no` hemen durur. Bekleme işlevi (`sleep`) enjekte edilir; testte gerçek uyku olmaz.

```php
final class RetryOptions
{
    /**
     * @param bool $retryOnNetworkError ağ hatası ve zaman aşımı; yalnız mükerrer korumalı isteklerde (aynı ETTN + aynı
     *   gövde) açın
     * @param ?\Closure(int): void $sleep milisaniye bekler; testte enjekte edilir
     * @param ?\Closure(): float $random [0, 1) sarsıntı (jitter) kaynağı
     */
    public function __construct(
        public int $maxAttempts = 5, // toplam deneme
        public int $baseDelayMs = 1000,
        public int $maxDelayMs = 30000,
        public bool $retryOnNetworkError = false,
        public ?\Closure $sleep = null,
        public ?\Closure $random = null,
    ) {
    }
}

final class Retry
{
    /**
     * Kod başına gerçek sınıf `references/errors/<kategori>.md` dosyasında, her kodun "Yeniden deneme" satırındadır.
     * Entegrasyonun karşılaşacağı kodları buraya ekleyin; listede olmayan kod HTTP durumuna göre sınıflanır.
     */
    public const CLASS_BY_CODE = [
        'SERVICE_BUSY' => 'yes',
        'BRANCH_INACTIVE' => 'after-fix',
        'NO_DEFAULT_SERIES' => 'after-fix',
        'DUPLICATE_UUID' => 'no',
        'ETTN_RETIRED' => 'no',
        'ETTN_TYPE_CHANGED' => 'after-fix',
    ];

    /**
     * ETTN çakışması: bu ETTN ile belge gönderilemez, yeni belge yeni ETTN ister. Yalnız bu kodlar `conflict` sayılır;
     * diğer 409'lar (ör. BRANCH_INACTIVE, NO_DEFAULT_SERIES) sınıflandırıcıdan geçer.
     */
    public const ETTN_CONFLICT_CODES = ['DUPLICATE_UUID', 'ETTN_RETIRED', 'ETTN_TYPE_CHANGED'];

    /** @return 'yes'|'after-fix'|'no' */
    public static function classify(int $status, ?string $code): string
    {
        if ($code !== null && isset(self::CLASS_BY_CODE[$code])) {
            return self::CLASS_BY_CODE[$code];
        }
        return in_array($status, [429, 502, 503, 504], true) ? 'yes' : 'no';
    }

    /**
     * Yeniden denenebilir istisna: yalnız ağ hatası ve zaman aşımı (NetworkException, TimeoutException). Diğer
     * istisnalar programlama hatasıdır; hemen fırlatılır.
     */
    public static function isTransient(\Throwable $e): bool
    {
        return $e instanceof NetworkException;
    }

    /**
     * `yes` sınıfı üstel bekleme ile yeniden denenir; `after-fix` ve `no` hemen ApiException olarak fırlatılır.
     * @param callable(): ApiResponse $call
     */
    public static function run(callable $call, ?RetryOptions $opts = null): ApiResponse
    {
        $opts ??= new RetryOptions();
        $sleep = $opts->sleep ?? static function (int $ms): void {
            usleep($ms * 1000);
        };
        for ($attempt = 1; ; $attempt++) {
            try {
                $res = $call();
            } catch (\Throwable $e) {
                // Ağ hatası ya da zaman aşımı: sunucu isteği almış olabilir.
                if (!$opts->retryOnNetworkError || !self::isTransient($e) || $attempt >= $opts->maxAttempts) {
                    throw $e;
                }
                $sleep(self::delayMs($attempt, null, $opts));
                continue;
            }
            if ($res->status < 400) {
                return $res;
            }
            $error = ApiException::fromResponse($res);
            if (self::classify($res->status, $error->errorCode) !== 'yes' || $attempt >= $opts->maxAttempts) {
                throw $error;
            }
            $sleep(self::delayMs($attempt, $error->retryAfterMs, $opts));
        }
    }

    private static function delayMs(int $attempt, ?int $retryAfterMs, RetryOptions $opts): int
    {
        $random = $opts->random ?? static fn (): float => mt_rand() / (mt_getrandmax() + 1);
        // Retry-After önce gelir: en az o kadar beklenir; üstüne küçük bir sarsıntı eklenir.
        if ($retryAfterMs !== null) {
            return $retryAfterMs + (int) floor($random() * 250);
        }
        $exp = min($opts->baseDelayMs * 2 ** ($attempt - 1), $opts->maxDelayMs);
        return $exp + (int) floor($random() * $exp * 0.2);
    }
}
```

İstisnalardan yalnız ağ hatası ve zaman aşımı yeniden denenir: taşıyıcı bunları `NetworkException` ve
`TimeoutException` olarak fırlatır (curl'ün çözümleme, bağlantı, TLS, gönderme, alma ve zaman aşımı hataları). Diğer
istisnalar programlama hatasıdır ve hemen fırlatılır.

## Belge gönderme ve mükerrer koruması

Akış: ETTN'i istemcide üretin (UUID v4: `random_bytes(16)` ve RFC 4122 sürüm/varyant bitleri) → gövdeyle birlikte
kalıcı olarak kaydedin → `POST /v1/documents`. Yeniden denemede kayıttaki gövdeyi aynen gönderin. Aynı ETTN ve aynı
gövde 202 ve `replayed: true` döner; bunu başarı sayın. `Idempotency-Key` başlığı yok sayılır. 409 yanıtları yeniden
denenmez. Yalnız ETTN çakışma kodları (ör. `DUPLICATE_UUID`: aynı ETTN farklı gövdeyle) bir çakışmadır; geliştiriciye
bildirin. Ayrıntı:
[api/documents/send.md](api/documents/send.md), [integration-patterns.md](integration-patterns.md).

```php
final class OutboxRecord
{
    /** @param 'pending'|'accepted'|'conflict'|'failed' $status */
    public function __construct(
        public readonly string $ettn,
        public readonly string $payload, // gönderilecek gövdenin kendisi; yeniden denemede bayt bayt aynısı gider
        // Gönderimde FİİLEN kullanılan şube durumu: şube kodu (X-Branch) ya da null = şubesiz (başlık gönderilmedi).
        // Yeniden denemede tam bu durum gider; istemcinin o anki şubesi kullanılmaz.
        public readonly ?string $branch,
        public string $status = 'pending',
    ) {
    }
}

/** Kalıcı gönderim kaydı (ör. veritabanı tablosu). Uygulama sizin altyapınızdadır. */
interface OutboxStore
{
    public function save(OutboxRecord $record): void;

    public function update(string $ettn, string $status): void;
}

final class SendResult
{
    public function __construct(
        public readonly string $ettn,
        public readonly bool $replayed, // true: aynı ETTN ve aynı gövde daha önce kabul edilmiş; başarıdır
        public readonly mixed $response,
    ) {
    }
}

final class Sender
{
    /** UUID v4 (RFC 4122): rastgele 16 bayt, sürüm ve varyant bitleri ayarlanır. */
    public static function uuidV4(): string
    {
        $b = random_bytes(16);
        $b[6] = chr((ord($b[6]) & 0x0f) | 0x40); // sürüm 4
        $b[8] = chr((ord($b[8]) & 0x3f) | 0x80); // varyant 10xx
        return vsprintf('%s%s-%s-%s-%s-%s%s%s', str_split(bin2hex($b), 4));
    }

    /** JSON belgeyi gönderir: ETTN üret → gövdeyi kaydet → POST /v1/documents. */
    public static function send(Client $client, OutboxStore $outbox, array $document, ?RetryOptions $opts = null): SendResult
    {
        $ettn = self::uuidV4(); // belgenin ETTN'i olur
        $payload = json_encode(
            ['document' => ['uuid' => $ettn] + $document],
            JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES,
        );
        $branch = $client->branchId === '' ? null : $client->branchId; // boş şube başlık üretmez: şubesiz
        $record = new OutboxRecord($ettn, $payload, $branch);
        $outbox->save($record); // gönderimden ÖNCE
        return self::submit($client, $outbox, $record, $opts);
    }

    /**
     * Kayıttaki gövdeyi kayıttaki şube durumuyla (şubesizse başlıksız) gönderir. Süreç yarıda kalırsa `pending`
     * kayıtları bu yöntemle yeniden gönderin: aynı şubede aynı ETTN ve aynı gövde çift belge üretmez, yanıt 202 ve
     * `replayed: true` olur. İstemcinin o anki şubesi kullanılmaz: başka şubede aynı ETTN 409 alır.
     */
    public static function submit(Client $client, OutboxStore $outbox, OutboxRecord $record, ?RetryOptions $opts = null): SendResult
    {
        $retry = clone ($opts ?? new RetryOptions());
        $retry->retryOnNetworkError = true; // güvenli: aynı şube + aynı ETTN + aynı gövde
        try {
            $res = Retry::run(
                static fn (): ApiResponse => $client->requestWithBranch('POST', '/v1/documents', $record->payload, $record->branch),
                $retry,
            );
        } catch (ApiException $e) {
            if ($e->status === 409 && in_array($e->errorCode, Retry::ETTN_CONFLICT_CODES, true)) {
                // ETTN çakışması: aynı ETTN farklı gövdeyle ya da başka şubede kayıtlı (DUPLICATE_UUID) veya ETTN
                // kullanılamaz. Otomatik yeniden denemeyin; geliştiriciye bildirin. Yeni belge için yeni ETTN gerekir.
                $outbox->update($record->ettn, 'conflict');
            } elseif (Retry::classify($e->status, $e->errorCode) !== 'yes') {
                $outbox->update($record->ettn, 'failed'); // `after-fix`: düzeltip gönderin; hata kodunun belgesine bakın
            }
            // Denemesi tükenen `yes` hatalarında kayıt `pending` kalır; sonra aynı kayıtla yeniden gönderin.
            throw $e;
        }
        // Ağ hatası (NetworkException) yukarı çıkar ve kayıt `pending` kalır.
        $outbox->update($record->ettn, 'accepted');
        $replayed = is_array($res->body) && ($res->body['replayed'] ?? false) === true;
        return new SendResult($record->ettn, $replayed, $res->body);
    }
}
```

`OutboxStore` bir arayüzdür ve sizin veritabanınızda durur. Kayıt gövdeyle birlikte gönderimde fiilen kullanılan şube
durumunu da saklar: şube kodu ya da `null` (şubesiz, `X-Branch` gönderilmedi). Aynı şubede aynı ETTN ve aynı gövde
`replayed` alır, başka şubede aynı ETTN 409 alır. Süreç yarıda kalırsa `pending` kayıtları `Sender::submit` ile yeniden
gönderin; istek istemcinin o anki şubesiyle değil, kayıttaki şube durumuyla (şubesizse başlıksız) gider. Yalnız ETTN
çakışma kodları (`DUPLICATE_UUID`, `ETTN_RETIRED`, `ETTN_TYPE_CHANGED`) kaydı `conflict` yapar. Diğer 409'lar da
yeniden denenmez ve kayıt `failed` olur; sınıfları hata kataloğundaki gibidir (`after-fix` ya da `no`; ör.
`NO_DEFAULT_SERIES` ve `BRANCH_INACTIVE` `after-fix`'tir).
PHP'de boş dizi JSON'da `[]` olur; belgede boş nesne gerekiyorsa `new \stdClass()` kullanın.

## Webhook alıcısı

İmzayı ham gövde baytları üzerinde doğrulayın (PHP dizgesi bayt dizisidir; yeniden kodlamayın):
`x-webhook-signature` başlığındaki `t` ve bir ya da iki `v1` değeri, iki yönlü zaman toleransı (varsayılan 300 s),
`hash_hmac('sha256', …)` ve `hash_equals` ile sabit zamanlı karşılaştırma. Bozuk başlık ya da gövde istisna atmaz,
`false` döner. Sır boş ya da `null` ise doğrulama `false` döner; işleyici boş sırla kurulmaz, sırrı içermeyen bir
yapılandırma hatası atar. Sırrı `BELGENIZ_WEBHOOK_SECRET` gibi bir ortam değişkeninde tutun
([guide-webhooks-overview.md](guide-webhooks-overview.md)).

```php
final class Webhook
{
    /**
     * `x-webhook-signature: t=<unix saniye>,v1=<hex>[,v1=<hex>]` başlığını ayrıştırır.
     * @return array{t: ?int, v1: list<string>}
     */
    public static function parseHeader(string $header): array
    {
        $t = null;
        $v1 = [];
        foreach (explode(',', $header) as $part) {
            $i = strpos($part, '=');
            if ($i === false) {
                continue;
            }
            $key = trim(substr($part, 0, $i));
            $value = trim(substr($part, $i + 1));
            // 18 haneden uzun zaman damgası tamsayıya sığmaz; geçersiz sayılır.
            if ($key === 't' && preg_match('/\A\d{1,18}\z/', $value) === 1) {
                $t = (int) $value;
            } elseif ($key === 'v1' && $value !== '') {
                $v1[] = $value;
            }
        }
        return ['t' => $t, 'v1' => $v1];
    }

    /**
     * İmzayı HAM gövde baytları üzerinde doğrular: HMAC-SHA256(`<t>.<ham gövde>`), onaltılık.
     * Sır döndürmede başlıkta iki `v1` gelir; biri tutarsa geçerlidir. Bozuk girdide istisna atmaz, false döner.
     * Sır boş ya da null ise hiçbir imza geçerli sayılmaz (boş sırla üretilmiş imza da): false döner.
     *
     * @param string $rawBody ham gövde (PHP dizgesi bayt dizisidir; yeniden kodlamayın)
     * @param ?\Closure(): int $now unix saniye; testte enjekte edilir
     */
    public static function verify(
        string $rawBody,
        ?string $signatureHeader,
        #[\SensitiveParameter] ?string $secret,
        int $toleranceSec = 300,
        ?\Closure $now = null,
    ): bool {
        if ($secret === null || $secret === '' || $signatureHeader === null || $signatureHeader === '') {
            return false;
        }
        ['t' => $t, 'v1' => $v1] = self::parseHeader($signatureHeader);
        if ($t === null || $v1 === []) {
            return false;
        }

        $nowSec = $now !== null ? $now() : time();
        if (abs($nowSec - $t) > $toleranceSec) {
            return false;
        }

        $expected = hash_hmac('sha256', $t . '.' . $rawBody, $secret); // küçük harfli onaltılık
        foreach ($v1 as $sig) {
            if (preg_match('/\A[0-9a-fA-F]+\z/', $sig) !== 1 || strlen($sig) % 2 !== 0) {
                continue;
            }
            // hash_equals sabit zamanlıdır; farklı uzunlukta yalnız false döner.
            if (hash_equals($expected, strtolower($sig))) {
                return true;
            }
        }
        return false;
    }
}
```

İşleyici çatıdan bağımsızdır: önce ham gövdeyi alır, imzayı doğrular, sonra JSON'u ayrıştırır. Yinelenen olayları
zarftaki `id` ile ayıklar, olayı kuyruğa koyar ve hemen 2xx döner; asıl iş kuyrukta yapılır. `handle` ham gövdeyi
dizge ya da akış olarak alır ve durum kodunu döner; kodu çatınızın yanıtına yazın:

- Düz PHP: `fopen('php://input', 'rb')` ya da `file_get_contents('php://input')`; `$_POST` kullanmayın.
- Laravel: `$request->getContent()` (akış için `$request->getContent(true)`); rotayı CSRF korumasının dışında tutun,
  `$request->all()` ya da `$request->json()` imzadan sonra gelir.
- Symfony: `$request->getContent()`; `$request->toArray()` imzadan sonra gelir.

```php
/**
 * İşlenmiş olay kimlikleri. `claim` atomik benzersiz eklemedir: aynı `id` için yalnız ilk çağıran true alır.
 * Gerçek uygulama DB benzersiz kısıtıyla yapılır: `INSERT … ON CONFLICT DO NOTHING` ve etkilenen satır 1 ise true.
 * `release`, kuyruğa koyma başarısız olunca kaydı siler; gönderenin yeniden denemesi olayı yeniden işler.
 */
interface SeenStore
{
    public function claim(string $eventId): bool;

    public function release(string $eventId): void;
}

/** Bellek içi örnek (tek istek süreci, test için). Üretimde paylaşılan bir veritabanı kullanın. */
final class MemorySeenStore implements SeenStore
{
    /** @var array<string, true> */
    private array $ids = [];

    public function claim(string $eventId): bool
    {
        if (isset($this->ids[$eventId])) {
            return false; // denetim ve ekleme arasında askıya alma yok: tek süreçte atomik
        }
        $this->ids[$eventId] = true;
        return true;
    }

    public function release(string $eventId): void
    {
        unset($this->ids[$eventId]);
    }
}

/**
 * Çatıdan bağımsız işleyici: ham gövde → imza → `id` ile tekrar ayıklama → kuyruk → hızlı 2xx. Dönen durum kodunu
 * yanıta yazın. Ham gövdeyi JSON ayrıştırıcısından ÖNCE alın:
 *   Düz PHP:  http_response_code($handler->handle($_SERVER['REQUEST_METHOD'],
 *                 $_SERVER['HTTP_X_WEBHOOK_SIGNATURE'] ?? null, fopen('php://input', 'rb')));
 *   Laravel / Symfony:  $status = $handler->handle($request->getMethod(),
 *                 $request->headers->get('x-webhook-signature'), $request->getContent(true));
 */
final class WebhookHandler
{
    private readonly string $secret;

    /**
     * @param \Closure(array<string, mixed>): void $enqueue iş kuyrukta yapılır; burada yalnız sıraya koyun
     * @param int $maxBodyBytes gövde üst sınırı alıcının kendi korumasıdır; belge olay yükü için bir üst sınır yoktur.
     *   413 kalıcı bir 4xx'tir ve teslimi düşürür; bu yüzden sınırı geniş tutun (varsayılan 10 MB).
     * @param ?\Closure(): int $now unix saniye; testte enjekte edilir
     * @throws \InvalidArgumentException sır boşsa: yapılandırma hatası kurulumda yakalanır, istek sırasında değil
     */
    public function __construct(
        #[\SensitiveParameter] ?string $secret, // whsec_… sırrı; ortamdan okuyun (ör. BELGENIZ_WEBHOOK_SECRET)
        private readonly SeenStore $seen,
        private readonly \Closure $enqueue,
        private readonly int $maxBodyBytes = 10 * 1024 * 1024,
        private readonly int $toleranceSec = 300,
        private readonly ?\Closure $now = null,
    ) {
        if ($secret === null || $secret === '') {
            throw new \InvalidArgumentException('BELGENIZ_WEBHOOK_SECRET tanımlı değil: webhook sırrı boş olamaz');
        }
        $this->secret = $secret;
    }

    /**
     * @param string|resource $body ham gövde ya da okunacak akış (`php://input`, `getContent(true)`)
     * @return int HTTP durum kodu
     */
    public function handle(string $method, ?string $signatureHeader, mixed $body): int
    {
        if (strtoupper($method) !== 'POST') {
            return 405;
        }
        // Akıştan en çok sınır + 1 bayt okunur; sınırı aşan gövdenin kalanı okunmaz.
        $raw = is_resource($body) ? stream_get_contents($body, $this->maxBodyBytes + 1) : $body;
        if (!is_string($raw)) {
            return 400;
        }
        if (strlen($raw) > $this->maxBodyBytes) {
            return 413;
        }

        if (!Webhook::verify($raw, $signatureHeader, $this->secret, $this->toleranceSec, $this->now)) {
            return 401;
        }

        // JSON yalnız imza doğrulandıktan SONRA ayrıştırılır.
        try {
            $event = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
        } catch (\JsonException) {
            return 400;
        }
        if (!is_array($event) || !is_string($event['id'] ?? null)) {
            return 400; // olay kimliği yeniden denemede ve yeniden göndermede aynı kalır
        }

        $claimed = false;
        try {
            $claimed = $this->seen->claim($event['id']); // false: bu olay zaten alındı, yalnız 2xx dön
            if ($claimed) {
                ($this->enqueue)($event);
            }
        } catch (\Throwable) {
            // Kuyruk hatası: kaydı geri al ki gönderenin yeniden denemesi olayı işlesin. 5xx yeniden denenir.
            if ($claimed) {
                try {
                    $this->seen->release($event['id']);
                } catch (\Throwable) {
                }
            }
            return 500;
        }
        return 200;
    }

    /** Döküm görünümü: sır yok. */
    public function __debugInfo(): array
    {
        return ['secret' => '***', 'maxBodyBytes' => $this->maxBodyBytes, 'toleranceSec' => $this->toleranceSec];
    }
}
```

Tekrar ayıklama atomik olmalı: `SeenStore::claim(id)` benzersiz eklemedir ve aynı `id` için yalnız ilk çağıran `true`
alır. Örnekteki bellek içi uygulama yalnız tek süreç içindir; PHP'de her istek ayrı süreçte koşabildiği için üretimde
olay kimliğine DB benzersiz kısıtı koyun ya da `INSERT … ON CONFLICT DO NOTHING` kullanın; etkilenen satır 1 ise
`true` dönün. Kuyruğa koyma başarısız olursa `release` kaydı siler. Tüketici yine de idempotent olmalıdır.

İmza doğrulanamazsa 401 dönün. 401 dahil 4xx kalıcıdır: teslim yeniden denenmez. Yalnız 5xx, 408, 429, ağ hatası ve
zaman aşımı yeniden denenir ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Kaçan bir teslimi
[api/webhooks/deliveries.md](api/webhooks/deliveries.md) ile bulun ve
[api/webhooks/redeliver.md](api/webhooks/redeliver.md) ile yeniden gönderin. Sunucu saatini NTP ile eşitli tutun:
saat kayması imzayı tolerans dışına iter, teslim 401 alır ve kalıcı olarak düşer.

İmza kodunuzu [assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) dosyasındaki her
durumla sınayın: `expectValid` ile aynı sonucu vermeli.

Örnek alıcı gövde boyutunu `maxBodyBytes` ile sınırlar (varsayılan 10 MB) ve aşılınca 413 döner; akıştan sınırın
bir bayt fazlası okunur, kalanı okunmaz. Belge olay yükü için bir üst sınır yoktur; 413 kalıcı olduğundan sınırı dar
tutmayın.

## Sayfalama

Liste uçları imleç (`cursor`) modelini kullanır. İlk istekte `limit` verin; yanıttaki `page` nesnesinin `next_cursor`
alanı doluysa sonraki isteğe `cursor` olarak aynen koyun; `has_more` alanı `false` olunca durun. İmleci kendiniz
üretmeyin. Alanlar uç dosyasında: [api/documents/list.md](api/documents/list.md). Ayrı örnek kod gerekmez;
istemcinin `request` yöntemi ve `Retry::run` yeter.

## OpenAPI'den kod üretimi (isteğe bağlı)

Tip tanımı isterseniz şemayı https://docs.belgeniz.com/openapi/test.json adresinden alıp `openapi-generator` aracının
`php` üreticisiyle model sınıfları üretebilirsiniz. Bu isteğe bağlıdır; yukarıdaki istemci tip üretimi olmadan
çalışır. Üretilen modeller alan adları için yardımcıdır, davranış (hata, yeniden deneme, mükerrer koruması) için bu
dosyayı izleyin.
