# Dil tarifi: Python

Projenin dili Python ise istemciyi ve webhook alıcısını yazmadan önce bu dosyayı okuyun. Kod parçaları sınanmış
örnek projeden gelir (Python 3.12 ve pytest); kendi projenizin yapısına uyarlayın, davranışı değiştirmeyin. Uç
ayrıntısı her zaman `api/<alan>/<eylem>.md` dosyasındadır.

## Kurulum

Çalışma zamanı bağımlılığı yoktur: standart kitaplıktaki `urllib.request`, `hmac` ve `hashlib` yeter. Örneğin
testleri pytest ister; test bağımlılıklarını sabit sürüm ve özetle kilitleyip kilitten kurun:

```bash
pip install --require-hashes -r requirements-dev.txt
```

Adresi ve anahtarı `BELGENIZ_API_URL` ve `BELGENIZ_API_KEY` ortam değişkenlerine koyun; önce test ortamı adresini
kullanın ([guide-docs-test-and-live.md](guide-docs-test-and-live.md)). Anahtarı koda yazmayın
([security.md](security.md)). Projeniz `requests` ya da `httpx` kullanıyorsa taşıyıcıyı (`Transport`) onunla
yazabilirsiniz; davranış aynı kalmalı.

## İstemci

İstemci adresi ve anahtarı ortamdan okur, her isteğe Bearer başlığını koyar, şube verildiyse `X-Branch` ekler ve
her isteğe zaman aşımı koyar. Anahtar `repr` çıktısında görünmez; biçimi bozuk anahtar istekten önce, anahtarı
iletiye yazmadan reddedilir.

Her isteğe uygulamanızı tanıtan açıklayıcı bir `User-Agent` başlığı koymanız önerilir (ör. `acme-erp/1.4`); dil
kitaplığının varsayılan adını kullanmayın.

```python
@dataclass
class ClientConfig:
    base_url: str  # ör. test ortamı: https://api-sandbox.belgeniz.com
    api_key: str = field(repr=False)  # repr ve günlükte görünmez
    branch_id: str | None = None  # isteğe bağlı: X-Branch başlığı (şube UUID)
    timeout: float = 30.0  # saniye


@dataclass
class HttpReply:
    """Taşıyıcının ham yanıtı: durum, küçük harfli başlıklar, gövde baytları."""

    status: int
    headers: Mapping[str, str]
    body: bytes


@dataclass
class ApiResponse:
    status: int
    headers: Mapping[str, str]  # küçük harfli adlar
    body: Any  # JSON ise ayrıştırılmış nesne, değilse düz metin


# (method, url, headers, body, timeout) -> HttpReply; testte sahte taşıyıcı verilir.
Transport = Callable[[str, str, dict[str, str], bytes | None, float], HttpReply]

_KEY_RE = re.compile(r"[\x21-\x7e]+")


def assert_api_key_format(api_key: str | None) -> None:
    """Anahtarın biçimini denetler. Boşluklu ya da kontrol karakterli anahtar başlığa yazılırsa HTTP kitaplığının hata
    iletisi anahtarı içerebilir; bu yüzden istekten önce reddedilir. İleti anahtarın hiçbir parçasını taşımaz."""
    if not api_key:
        raise ValueError("BELGENIZ_API_KEY ortam değişkeni tanımlı değil")
    # Yalnız görünür ASCII (0x21–0x7E): boşluk, satır sonu, sekme ve diğer kontrol karakterleri yasak.
    if not _KEY_RE.fullmatch(api_key):
        raise ValueError(
            "BELGENIZ_API_KEY biçimi geçersiz: boşluk ya da kontrol karakteri içeriyor (değeri yeniden kopyalayın)"
        )


def config_from_env(env: Mapping[str, str] | None = None) -> ClientConfig:
    """Adres ve anahtar ortamdan okunur; koda, depoya ve günlüğe yazılmaz."""
    env = os.environ if env is None else env
    base_url = env.get("BELGENIZ_API_URL")
    api_key = env.get("BELGENIZ_API_KEY")
    if not base_url:
        raise ValueError("BELGENIZ_API_URL ortam değişkeni tanımlı değil")
    assert_api_key_format(api_key)
    return ClientConfig(base_url=base_url.rstrip("/"), api_key=api_key)


def urllib_transport(method: str, url: str, headers: dict[str, str], body: bytes | None, timeout: float) -> HttpReply:
    """Varsayılan taşıyıcı. urllib 4xx/5xx'te HTTPError atar; burada yanıt olarak döndürülür."""
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    try:
        with urllib.request.urlopen(req, timeout=timeout) as res:
            return HttpReply(res.status, {k.lower(): v for k, v in res.headers.items()}, res.read())
    except urllib.error.HTTPError as err:
        with err:
            return HttpReply(err.code, {k.lower(): v for k, v in err.headers.items()}, err.read())


# `request(branch_id=...)` için işaret: verilmezse istemcinin şubesi kullanılır. `None` "şubesiz" demektir.
CLIENT_BRANCH = object()


class BelgenizClient:
    def __init__(self, config: ClientConfig, transport: Transport = urllib_transport) -> None:
        assert_api_key_format(config.api_key)
        self._config = config
        self._transport = transport

    @property
    def branch_id(self) -> str | None:
        """İstemcinin şubesi (X-Branch); gönderim kaydına yazılır."""
        return self._config.branch_id

    def request(
        self, method: str, path: str, body: str | None = None, branch_id: str | None | object = CLIENT_BRANCH
    ) -> ApiResponse:
        """Tek istek; yeniden deneme yapmaz (bkz. with_retry). `body` önceden serileştirilmiş JSON'dur.
        `branch_id` verilmezse istemcinin şubesi gider; `None` ise X-Branch gönderilmez (şubesiz)."""
        headers = {"Authorization": f"Bearer {self._config.api_key}", "Accept": "application/json"}
        branch = self._config.branch_id if branch_id is CLIENT_BRANCH else branch_id
        if branch:
            headers["X-Branch"] = branch
        data = None
        if body is not None:
            headers["Content-Type"] = "application/json"
            data = body.encode("utf-8")
        reply = self._transport(method, f"{self._config.base_url}{path}", headers, data, self._config.timeout)
        text = reply.body.decode("utf-8", errors="replace")
        parsed: Any = text or None
        if text and "json" in reply.headers.get("content-type", ""):
            try:
                parsed = json.loads(text)
            except ValueError:
                parsed = text
        return ApiResponse(reply.status, reply.headers, parsed)

    def to_dict(self) -> dict[str, Any]:
        """Günlüğe yazılabilir görünüm: anahtar yok."""
        return {"base_url": self._config.base_url, "branch_id": self._config.branch_id, "api_key": "***"}

    def __repr__(self) -> str:
        return f"BelgenizClient(base_url={self._config.base_url!r}, branch_id={self._config.branch_id!r})"
```

## Hatalar ve yeniden deneme

Hata kodunu gövdeden `errorCode ?? code ?? error` sırasıyla okuyun. Gövde ayrıştırılamadan reddedilen isteklerde
`error` alanı HTTP durum adıdır, kod değildir ([errors-index.md](errors-index.md)). `Retry-After` saniye ya da HTTP
tarihi olabilir.

```python
def error_code_of(body: Any) -> str | None:
    """Hata kodu gövdeden okunur: `errorCode ?? code ?? error`.
    Gövde ayrıştırılamadan reddedilen isteklerde biçim `{statusCode, code, error, message, errorCode}` olur;
    orada `error` HTTP durum adıdır ("Payload Too Large"), kod değildir."""
    if not isinstance(body, dict):
        return None

    def text(v: Any) -> str | None:
        return v if isinstance(v, str) and v else None

    code = text(body.get("errorCode")) or text(body.get("code"))
    if code is not None or isinstance(body.get("statusCode"), int):
        return code
    return text(body.get("error"))


def parse_retry_after(value: str | None, now: float | None = None) -> float | None:
    """`Retry-After`: saniye ya da HTTP tarihi → saniye. Okunamazsa None."""
    if value is None:
        return None
    v = value.strip()
    if v.isascii() and v.isdigit():
        return float(v)
    try:
        at: datetime = parsedate_to_datetime(v)
    except (TypeError, ValueError):
        return None
    return max(0.0, at.timestamp() - (time.time() if now is None else now))


class ApiError(Exception):
    def __init__(self, status: int, code: str | None, retry_after: float | None, body: Any) -> None:
        message = body.get("message") if isinstance(body, dict) else None
        detail = f": {message}" if isinstance(message, str) else ""
        super().__init__(f"HTTP {status}{f' {code}' if code else ''}{detail}")
        self.status = status
        self.code = code
        self.retry_after = retry_after  # saniye
        self.body = body


def to_api_error(res: ApiResponse, now: float | None = None) -> ApiError:
    return ApiError(res.status, error_code_of(res.body), parse_retry_after(res.headers.get("retry-after"), now), res.body)
```

Sınıflandırıcı varsayılan olarak yalnız 429, 502, 503 ve 504'ü yeniden dener. Kod başına gerçek sınıf (`yes`,
`after-fix`, `no`) hata kodunun `errors/<kategori>.md` dosyasındadır; entegrasyonun karşılaşacağı kodları örnekteki
kod-sınıf sözlüğüne ekleyin. `yes` üstel beklenir (taban 1 s, en çok 5 deneme, `Retry-After` önce gelir, sarsıntı
eklenir); `after-fix` ve `no` hemen durur. Bekleme işlevi (`sleep`) enjekte edilir; testte gerçek uyku olmaz.

```python
RetryClass = Literal["yes", "after-fix", "no"]

# Kod başına gerçek sınıf `references/errors/<kategori>.md` dosyasında, her kodun "Yeniden deneme" satırındadır.
# Entegrasyonun karşılaşacağı kodları buraya ekleyin; listede olmayan kod HTTP durumuna göre sınıflanır.
RETRY_CLASS_BY_CODE: dict[str, RetryClass] = {
    "SERVICE_BUSY": "yes",
    "BRANCH_INACTIVE": "after-fix",
    "NO_DEFAULT_SERIES": "after-fix",
    "DUPLICATE_UUID": "no",
    "ETTN_RETIRED": "no",
    "ETTN_TYPE_CHANGED": "after-fix",
}

# ETTN çakışması: bu ETTN ile belge gönderilemez, yeni belge yeni ETTN ister. Yalnız bu kodlar `conflict` sayılır;
# diğer 409'lar (ör. BRANCH_INACTIVE, NO_DEFAULT_SERIES) sınıflandırıcıdan geçer.
ETTN_CONFLICT_CODES = frozenset({"DUPLICATE_UUID", "ETTN_RETIRED", "ETTN_TYPE_CHANGED"})


def retry_class(status: int, code: str | None) -> RetryClass:
    known = RETRY_CLASS_BY_CODE.get(code) if code is not None else None
    if known:
        return known
    return "yes" if status in (429, 502, 503, 504) else "no"


@dataclass(frozen=True)
class RetryOptions:
    max_attempts: int = 5  # toplam deneme
    base_delay: float = 1.0  # saniye
    max_delay: float = 30.0  # saniye
    # Ağ hatası ve zaman aşımı; yalnız mükerrer korumalı isteklerde (aynı ETTN + aynı gövde) açın.
    retry_on_network_error: bool = False
    sleep: Callable[[float], None] = time.sleep  # testte enjekte edilir
    random: Callable[[], float] = _random.random  # sarsıntı (jitter) kaynağı


def _delay(attempt: int, retry_after: float | None, opts: RetryOptions) -> float:
    # Retry-After önce gelir: en az o kadar beklenir; üstüne küçük bir sarsıntı eklenir.
    if retry_after is not None:
        return retry_after + opts.random() * 0.25
    exp = min(opts.base_delay * 2 ** (attempt - 1), opts.max_delay)
    return exp + opts.random() * exp * 0.2


def is_transient_error(err: BaseException) -> bool:
    """Yeniden denenebilir istisna: yalnız ağ hatası ve zaman aşımı. HTTPError bir yanıttır (taşıyıcı onu yanıta
    çevirir); nedeni metin olan URLError (ör. bilinmeyen adres şeması) ve diğer istisnalar programlama hatasıdır."""
    if isinstance(err, urllib.error.HTTPError):
        return False
    if isinstance(err, (TimeoutError, ConnectionError)):
        return True
    return isinstance(err, urllib.error.URLError) and isinstance(err.reason, OSError)


def with_retry(call: Callable[[], ApiResponse], opts: RetryOptions | None = None) -> ApiResponse:
    """`yes` sınıfı üstel bekleme ile yeniden denenir; `after-fix` ve `no` hemen ApiError olarak fırlatılır."""
    opts = opts or RetryOptions()
    attempt = 1
    while True:
        try:
            res = call()
        except Exception as err:
            # Ağ hatası ya da zaman aşımı: sunucu isteği almış olabilir.
            if not opts.retry_on_network_error or not is_transient_error(err) or attempt >= opts.max_attempts:
                raise
            opts.sleep(_delay(attempt, None, opts))
            attempt += 1
            continue
        if res.status < 400:
            return res
        error = to_api_error(res)
        if retry_class(res.status, error.code) != "yes" or attempt >= opts.max_attempts:
            raise error
        opts.sleep(_delay(attempt, error.retry_after, opts))
        attempt += 1
```

İstisnalardan yalnız ağ hatası ve zaman aşımı yeniden denenir (bağlantı hatası, nedeni işletim sistemi hatası olan
`URLError`, `TimeoutError`). Diğer istisnalar programlama hatasıdır ve hemen fırlatılır.

## Belge gönderme ve mükerrer koruması

Akış: ETTN'i istemcide üretin (`uuid.uuid4()`) → gövdeyle birlikte kalıcı olarak kaydedin → `POST /v1/documents`.
Yeniden denemede kayıttaki gövdeyi aynen gönderin. Aynı ETTN ve aynı gövde 202 ve `replayed: true` döner; bunu
başarı sayın. `Idempotency-Key` başlığı yok sayılır. ETTN çakışma kodlu 409 (ör. `DUPLICATE_UUID`: aynı ETTN farklı
gövdeyle) bir çakışmadır; otomatik yeniden denemeyin, geliştiriciye bildirin. Ayrıntı:
[api/documents/send.md](api/documents/send.md), [integration-patterns.md](integration-patterns.md).

```python
OutboxStatus = Literal["pending", "accepted", "conflict", "failed"]


@dataclass
class OutboxRecord:
    ettn: str
    payload: str  # gönderilecek gövdenin kendisi; yeniden denemede bayt bayt aynısı gider
    # Gönderimde FİİLEN kullanılan şube durumu: şube kodu ya da None (şubesiz, X-Branch gönderilmedi).
    # Yeniden denemede tam bu durum yeniden üretilir.
    branch: str | None
    status: OutboxStatus


class OutboxStore(Protocol):
    """Kalıcı gönderim kaydı (ör. veritabanı tablosu). Uygulama sizin altyapınızdadır."""

    def save(self, record: OutboxRecord) -> None: ...

    def update(self, ettn: str, status: OutboxStatus) -> None: ...


@dataclass
class SendResult:
    ettn: str
    replayed: bool  # True: aynı ETTN ve aynı gövde daha önce kabul edilmiş; başarıdır
    response: Any


def send_document(
    client: BelgenizClient, outbox: OutboxStore, document: dict[str, Any], opts: RetryOptions | None = None
) -> SendResult:
    """JSON belgeyi gönderir: ETTN üret → gövdeyi kaydet → POST /v1/documents."""
    ettn = str(uuid.uuid4())  # UUID v4; belgenin ETTN'i olur
    payload = json.dumps({"document": {**document, "uuid": ettn}}, ensure_ascii=False, separators=(",", ":"))
    record = OutboxRecord(ettn=ettn, payload=payload, branch=client.branch_id, status="pending")
    outbox.save(record)  # gönderimden ÖNCE
    return submit_outbox_record(client, outbox, record, opts)


def submit_outbox_record(
    client: BelgenizClient, outbox: OutboxStore, record: OutboxRecord, opts: RetryOptions | None = None
) -> SendResult:
    """Kayıttaki gövdeyi kayıttaki şube durumuyla (şubesizse başlıksız) gönderir. Süreç yarıda kalırsa `pending`
    kayıtları bu işlevle yeniden gönderin: aynı şubede aynı ETTN ve aynı gövde çift belge üretmez, yanıt 202 ve
    `replayed: true` olur. İstemcinin o anki şubesi kullanılmaz: başka şubede aynı ETTN 409 alır."""
    # Güvenli: aynı şube + aynı ETTN + aynı gövde; ağ hatası ve zaman aşımı da yeniden denenir.
    retry_opts = replace(opts or RetryOptions(), retry_on_network_error=True)
    try:
        res = with_retry(lambda: client.request("POST", "/v1/documents", record.payload, record.branch), retry_opts)
    except ApiError as err:
        if err.status == 409 and err.code in ETTN_CONFLICT_CODES:
            # ETTN çakışması: aynı ETTN farklı gövdeyle ya da başka şubede kayıtlı (DUPLICATE_UUID) veya ETTN
            # kullanılamaz. Otomatik yeniden denemeyin; geliştiriciye bildirin. Yeni belge için yeni ETTN gerekir.
            outbox.update(record.ettn, "conflict")
        elif retry_class(err.status, err.code) != "yes":
            outbox.update(record.ettn, "failed")  # `after-fix`: düzeltip gönderin; hata kodunun belgesine bakın
        # Denemesi tükenen `yes` hatalarında kayıt `pending` kalır; sonra aynı kayıtla yeniden gönderin.
        raise
    # Ağ hatası istisnası buraya gelmez, kayıt `pending` kalır.
    outbox.update(record.ettn, "accepted")
    replayed = isinstance(res.body, dict) and res.body.get("replayed") is True
    return SendResult(ettn=record.ettn, replayed=replayed, response=res.body)
```

`OutboxStore` bir `Protocol`'dür ve sizin veritabanınızda durur. Kayıt gövdeyle birlikte gönderimde fiilen kullanılan
şube durumunu da saklar: şube kodu ya da `None` (şubesiz, `X-Branch` gönderilmedi). Aynı şubede aynı ETTN ve aynı
gövde `replayed` alır, başka şubede aynı ETTN 409 alır. Süreç yarıda kalırsa `pending` kayıtları
`submit_outbox_record` ile yeniden gönderin; istek istemcinin o anki şubesiyle değil, kayıttaki şube durumuyla
(şubesizse başlıksız) gider. Yalnız ETTN çakışma kodları (`DUPLICATE_UUID`, `ETTN_RETIRED`, `ETTN_TYPE_CHANGED`)
kaydı `conflict` yapar. Diğer 409'lar (ör. `NO_DEFAULT_SERIES`, `BRANCH_INACTIVE`) yeniden denenmez ve kayıt `failed`
olur; sınıfları hata kataloğundaki gibidir (`after-fix` ya da `no`).

## Webhook alıcısı

İmzayı ham gövde baytları (`bytes`) üzerinde doğrulayın: `x-webhook-signature` başlığındaki `t` ve bir ya da iki
`v1` değeri, iki yönlü zaman toleransı (varsayılan 300 s) ve `hmac.compare_digest` ile sabit zamanlı karşılaştırma.
Bozuk başlık ya da gövde istisna atmaz, `False` döner. Sırrı `BELGENIZ_WEBHOOK_SECRET` gibi bir ortam değişkeninde
tutun ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Sır boşsa ya da `None` ise doğrulama istisna atmadan
`False` döner; işleyici ise kurulurken yapılandırma hatası verir, istek sırasında değil.

```python
_T_RE = re.compile(r"[0-9]{1,15}")  # unix saniye; yalnız ASCII rakam
_HEX_RE = re.compile(r"(?:[0-9a-fA-F]{2})+")


def parse_signature_header(header: str) -> tuple[int | None, list[str]]:
    """`x-webhook-signature: t=<unix saniye>,v1=<hex>[,v1=<hex>]` başlığını ayrıştırır."""
    t: int | None = None
    v1: list[str] = []
    for part in header.split(","):
        key, sep, value = part.partition("=")
        if not sep:
            continue
        key, value = key.strip(), value.strip()
        if key == "t" and _T_RE.fullmatch(value):
            t = int(value)
        elif key == "v1" and value:
            v1.append(value)
    return t, v1


def verify_webhook_signature(
    raw_body: bytes,
    signature_header: str | None,
    secret: str,
    *,
    tolerance: int = 300,
    now: Callable[[], float] = time.time,
) -> bool:
    """İmzayı HAM gövde baytları üzerinde doğrular: HMAC-SHA256(`<t>.<ham gövde>`), onaltılık.
    Sır döndürmede başlıkta iki `v1` gelir; biri tutarsa geçerlidir. Bozuk girdide istisna atmaz, False döner.
    Sır boş ya da None ise False döner: boş sırla üretilmiş imza kabul edilmez."""
    if not isinstance(secret, str) or not secret:
        return False
    if not isinstance(raw_body, (bytes, bytearray)) or not isinstance(signature_header, str):
        return False
    t, v1 = parse_signature_header(signature_header)
    if t is None or not v1:
        return False
    if abs(int(now()) - t) > tolerance:
        return False

    expected = hmac.new(secret.encode("utf-8"), f"{t}.".encode("ascii") + bytes(raw_body), hashlib.sha256).digest()
    # Uzunluk ya da biçim farkı olan imza önce elenir; karşılaştırma sabit zamanlıdır.
    return any(
        _HEX_RE.fullmatch(sig) is not None and hmac.compare_digest(bytes.fromhex(sig), expected) for sig in v1
    )
```

İşleyici çatıdan bağımsızdır: önce ham gövdeyi alır, imzayı doğrular, sonra JSON'u ayrıştırır. Yinelenen olayları
zarftaki `id` ile ayıklar, olayı kuyruğa koyar ve hemen 2xx döner; asıl iş kuyrukta yapılır. Örnek standart kitaplık
`http.server` ile bağlanır. Çatınızda ham gövdeyi JSON ayrıştırıcısından önce alın ve `handle` işlevine verin:

- FastAPI: `raw = await request.body()`; gövdeyi Pydantic modeliyle parametre olarak almayın, yoksa imza ham
  baytlar yerine yeniden serileştirilmiş veriyle hesaplanır.
- Django: `raw = request.body`; görünüme `csrf_exempt` koyun, `request.POST` ya da JSON ayrıştırması imzadan
  sonra gelir.

Dönen durum kodunu çatınızın yanıtına yazın.

```python
class SeenStore(Protocol):
    """İşlenmiş olay kimlikleri. `claim` atomik benzersiz eklemedir: aynı `id` için yalnız ilk çağıran True alır.
    Gerçek uygulama DB benzersiz kısıtıyla yapılır: `INSERT … ON CONFLICT DO NOTHING` ve etkilenen satır 1 ise True.
    `release`, kuyruğa koyma başarısız olunca kaydı siler; gönderenin yeniden denemesi olayı yeniden işler."""

    def claim(self, event_id: str) -> bool: ...

    def release(self, event_id: str) -> None: ...


class MemorySeenStore:
    """Bellek içi örnek (tek süreç, test için). Üretimde paylaşılan bir veritabanı kullanın."""

    def __init__(self) -> None:
        self._ids: set[str] = set()
        self._lock = threading.Lock()  # denetim ve ekleme tek adımda: iş parçacıkları arasında atomik

    def claim(self, event_id: str) -> bool:
        with self._lock:
            if event_id in self._ids:
                return False
            self._ids.add(event_id)
            return True

    def release(self, event_id: str) -> None:
        with self._lock:
            self._ids.discard(event_id)


class WebhookHandler:
    """Çatıdan bağımsız alıcı: ham gövde → imza → `id` ile tekrar ayıklama → kuyruk → hızlı 2xx.

    `handle` HTTP durum kodunu döndürür; çatınızın yanıtına yazın. Ham gövdeyi JSON ayrıştırıcısından ÖNCE alın:
      FastAPI: raw = await request.body()     Django: raw = request.body
    """

    def __init__(
        self,
        secret: str,  # whsec_… sırrı; ortamdan okuyun (ör. BELGENIZ_WEBHOOK_SECRET)
        seen: SeenStore,
        enqueue: Callable[[dict[str, Any]], None],  # iş kuyrukta yapılır; burada yalnız sıraya koyun
        *,
        # Gövde üst sınırı alıcının kendi korumasıdır; belge olay yükü için bir üst sınır vermez. 413 kalıcı bir
        # 4xx'tir ve teslimi düşürür; bu yüzden sınırı geniş tutun (varsayılan 10 MB).
        max_body_bytes: int = 10 * 1024 * 1024,
        tolerance: int = 300,
        now: Callable[[], float] = time.time,
    ) -> None:
        # Yapılandırma hatası kurulumda yakalanır, istek sırasında değil. İleti sırrın değerini içermez.
        if not isinstance(secret, str) or not secret:
            raise ValueError("webhook sırrı tanımlı değil (ör. BELGENIZ_WEBHOOK_SECRET); işleyici kurulamaz")
        self._secret = secret
        self._seen = seen
        self._enqueue = enqueue
        self.max_body_bytes = max_body_bytes
        self._tolerance = tolerance
        self._now = now

    def handle(self, raw_body: bytes, signature_header: str | None) -> int:
        if len(raw_body) > self.max_body_bytes:
            return 413
        if not verify_webhook_signature(
            raw_body, signature_header, self._secret, tolerance=self._tolerance, now=self._now
        ):
            return 401

        # JSON yalnız imza doğrulandıktan SONRA ayrıştırılır.
        try:
            event = json.loads(raw_body)
            event_id = event["id"]
        except (ValueError, TypeError, KeyError):
            return 400

        claimed = False
        try:
            claimed = self._seen.claim(event_id)  # False: bu olay zaten alındı, yalnız 2xx dön
            if claimed:
                self._enqueue(event)
        except Exception:
            # Kuyruk hatası: kaydı geri al ki gönderenin yeniden denemesi olayı işlesin. 5xx yeniden denenir.
            if claimed:
                try:
                    self._seen.release(event_id)
                except Exception:
                    pass
            return 500
        return 200


def make_http_handler(webhook: WebhookHandler) -> type[BaseHTTPRequestHandler]:
    """Standart kitaplık `http.server` bağlaması (ör. ThreadingHTTPServer). Gövde Content-Length kadar, sınırı aşmadan
    bayt olarak okunur."""

    class Handler(BaseHTTPRequestHandler):
        def do_POST(self) -> None:  # noqa: N802 (http.server adlandırması)
            length = self.headers.get("Content-Length", "")
            if not length.isascii() or not length.isdigit():
                self._reply(411)
                return
            if int(length) > webhook.max_body_bytes:
                self.close_connection = True
                self._reply(413)
                return
            raw = self.rfile.read(int(length))
            self._reply(webhook.handle(raw, self.headers.get("x-webhook-signature")))

        def _reply(self, status: int) -> None:
            self.send_response(status)
            self.send_header("Content-Length", "0")
            self.end_headers()

        def log_message(self, format: str, *args: Any) -> None:  # noqa: A002
            pass  # başlık ve gövde günlüğe yazılmaz

    return Handler
```

Tekrar ayıklama atomik olmalı: `SeenStore.claim(id)` benzersiz eklemedir ve aynı `id` için yalnız ilk çağıran `True`
alır. Örnekteki bellek içi uygulama tek süreç içindir (kilitle korunur). Gerçek uygulamada olay kimliğine DB
benzersiz kısıtı koyun ya da `INSERT … ON CONFLICT DO NOTHING` kullanın; etkilenen satır 1 ise `True` dönün. Kuyruğa
koyma başarısız olursa `release` kaydı siler. Tüketici yine de idempotent olmalıdır.

İmza doğrulanamazsa 401 dönün. 401 dahil 4xx kalıcıdır: teslim yeniden denenmez. Yalnız 5xx, 408, 429, ağ hatası ve
zaman aşımı yeniden denenir ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Kaçan bir teslimi
[api/webhooks/deliveries.md](api/webhooks/deliveries.md) ile bulun ve
[api/webhooks/redeliver.md](api/webhooks/redeliver.md) ile yeniden gönderin. Sunucu saatini NTP ile eşitli tutun:
saat kayması imzayı tolerans dışına iter, teslim 401 alır ve kalıcı olarak düşer.

İmza kodunuzu [assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) dosyasındaki her
durumla sınayın: `expectValid` ile aynı sonucu vermeli.

Örnek alıcı gövde boyutunu `max_body_bytes` ile sınırlar (varsayılan 10 MB) ve aşılınca 413 döner. Belge olay yükü
için bir üst sınır vermez; 413 kalıcı olduğundan sınırı dar tutmayın.

## Sayfalama

Liste uçları imleç (`cursor`) modelini kullanır. İlk istekte `limit` verin; yanıttaki `page` nesnesinin `next_cursor`
alanı doluysa sonraki isteğe `cursor` olarak aynen koyun; `has_more` alanı `False` olunca durun. İmleci kendiniz
üretmeyin. Alanlar uç dosyasında: [api/documents/list.md](api/documents/list.md). Ayrı örnek kod gerekmez;
istemcinin `request` yöntemi ve `with_retry` yeter.

## OpenAPI'den kod üretimi (isteğe bağlı)

Tip tanımı isterseniz şemayı https://docs.belgeniz.com/openapi/test.json adresinden alıp `datamodel-code-generator`
aracıyla model sınıfları üretebilirsiniz. Bu isteğe bağlıdır; yukarıdaki istemci tip üretimi olmadan çalışır.
Üretilen modeller alan adları için yardımcıdır, davranış (hata, yeniden deneme, mükerrer koruması) için bu dosyayı
izleyin.
