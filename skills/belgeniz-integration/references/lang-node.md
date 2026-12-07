# Dil tarifi: Node.js / TypeScript

Projenin dili Node.js ya da TypeScript ise istemciyi ve webhook alıcısını yazmadan önce bu dosyayı okuyun. Kod
parçaları sınanmış örnek projeden gelir (Node 22 ve yerleşik test çalıştırıcısı); kendi projenizin yapısına uyarlayın, davranışı
değiştirmeyin. Uç ayrıntısı her zaman `api/<alan>/<eylem>.md` dosyasındadır.

## Kurulum

Çalışma zamanı bağımlılığı yoktur: Node 22'nin yerleşik `fetch` işlevi ve crypto modülü yeter. TypeScript
kullanıyorsanız yalnız geliştirme araçlarını kurun:

```bash
npm install -D typescript tsx @types/node
```

Adresi ve anahtarı `BELGENIZ_API_URL` ve `BELGENIZ_API_KEY` ortam değişkenlerine koyun; önce test ortamı adresini
kullanın ([guide-docs-test-and-live.md](guide-docs-test-and-live.md)). Anahtarı koda yazmayın
([security.md](security.md)).

## İstemci

İstemci adresi ve anahtarı ortamdan okur, her isteğe Bearer başlığını koyar, şube verildiyse `X-Branch` ekler ve
her isteğe zaman aşımı koyar. Anahtar istemcide özel alanda durur; `configFromEnv` sonucunda da `toJSON` ve
`util.inspect.custom` vardır. Bu yüzden istemciyi ya da yapılandırmayı `console.log` ve `JSON.stringify` ile yazsanız
da anahtar görünmez.

Her isteğe uygulamanızı tanıtan açıklayıcı bir `User-Agent` başlığı koymanız önerilir (ör. `acme-erp/1.4`); dil
kitaplığının varsayılan adını kullanmayın.

```ts
export interface ClientConfig {
  baseUrl: string; // ör. test ortamı: https://api-sandbox.belgeniz.com
  apiKey: string;
  branchId?: string; // isteğe bağlı: X-Branch başlığı (şube UUID)
  timeoutMs?: number; // varsayılan 30 s
}

export interface ApiResponse {
  status: number;
  headers: Headers;
  body: unknown; // JSON ise ayrıştırılmış nesne, değilse düz metin
}

export type FetchLike = (url: string, init: RequestInit) => Promise<Response>;

/**
 * Anahtarın biçimini denetler. Boş, boşluklu ya da kontrol karakterli anahtar başlığa yazılırsa `fetch`'in hata
 * iletisi anahtarı içerebilir; bu yüzden istekten önce reddedilir. İleti anahtarın hiçbir parçasını taşımaz.
 */
export function assertApiKeyFormat(apiKey: string | undefined): asserts apiKey is string {
  if (!apiKey) throw new Error('BELGENIZ_API_KEY ortam değişkeni tanımlı değil');
  // Yalnız görünür ASCII (0x21–0x7E): boşluk, satır sonu, sekme ve diğer kontrol karakterleri yasak.
  if (!/^[\x21-\x7e]+$/.test(apiKey)) {
    throw new Error('BELGENIZ_API_KEY biçimi geçersiz: boşluk ya da kontrol karakteri içeriyor (değeri yeniden kopyalayın)');
  }
}

/** Yapılandırmanın günlüğe yazılabilir görünümü: anahtar yerine `***`. */
function redactedView(config: ClientConfig): Record<string, unknown> {
  return { baseUrl: config.baseUrl, branchId: config.branchId, timeoutMs: config.timeoutMs, apiKey: '***' };
}

/**
 * Adres ve anahtar ortamdan okunur; koda, depoya ve günlüğe yazılmaz. Dönen nesnede `toJSON` ve
 * `util.inspect.custom` vardır: `console.log` ve `JSON.stringify` anahtarı yazmaz.
 */
export function configFromEnv(env: NodeJS.ProcessEnv = process.env): ClientConfig {
  const baseUrl = env.BELGENIZ_API_URL;
  const apiKey = env.BELGENIZ_API_KEY;
  if (!baseUrl) throw new Error('BELGENIZ_API_URL ortam değişkeni tanımlı değil');
  assertApiKeyFormat(apiKey);
  const config: ClientConfig = { baseUrl: baseUrl.replace(/\/+$/, ''), apiKey };
  // Sayılamaz (non-enumerable) alanlar: nesnenin anahtar listesini değiştirmez.
  Object.defineProperties(config, {
    toJSON: { value: () => redactedView(config) },
    [inspect.custom]: { value: () => redactedView(config) },
  });
  return config;
}

export interface RequestOptions {
  // Bu istek için X-Branch. Verilmezse (undefined) istemcinin şubesi; `null` ise başlık gönderilmez (şubesiz).
  branchId?: string | null;
}

export class BelgenizClient {
  // Özel alan: console.log, util.inspect ve JSON.stringify anahtarı göstermez.
  readonly #config: ClientConfig;
  readonly #fetch: FetchLike;

  constructor(config: ClientConfig, fetchImpl: FetchLike = fetch) {
    assertApiKeyFormat(config.apiKey);
    this.#config = config;
    this.#fetch = fetchImpl;
  }

  /** İstemcinin şubesi (X-Branch); gönderim kaydına yazılır. */
  get branchId(): string | undefined {
    return this.#config.branchId;
  }

  /** Tek istek; yeniden deneme yapmaz (bkz. withRetry). `body` önceden serileştirilmiş JSON'dur. */
  async request(method: string, path: string, body?: string, opts: RequestOptions = {}): Promise<ApiResponse> {
    const headers: Record<string, string> = {
      Authorization: `Bearer ${this.#config.apiKey}`,
      Accept: 'application/json',
    };
    const branchId = opts.branchId === undefined ? this.#config.branchId : opts.branchId;
    if (branchId) headers['X-Branch'] = branchId;
    if (body !== undefined) headers['Content-Type'] = 'application/json';

    const res = await this.#fetch(`${this.#config.baseUrl}${path}`, {
      method,
      headers,
      body,
      signal: AbortSignal.timeout(this.#config.timeoutMs ?? 30_000),
    });
    const text = await res.text();
    let parsed: unknown = text || undefined;
    if (text && (res.headers.get('content-type') ?? '').includes('json')) {
      try {
        parsed = JSON.parse(text);
      } catch {
        parsed = text;
      }
    }
    return { status: res.status, headers: res.headers, body: parsed };
  }

  /** Günlüğe yazılabilir görünüm: anahtar yok. */
  toJSON(): Record<string, unknown> {
    return { baseUrl: this.#config.baseUrl, branchId: this.#config.branchId, apiKey: '***' };
  }
}
```

## Hatalar ve yeniden deneme

Hata kodunu gövdeden `errorCode ?? code ?? error` sırasıyla okuyun. Gövde ayrıştırılamadan reddedilen isteklerde
`error` alanı HTTP durum adıdır, kod değildir ([errors-index.md](errors-index.md)). `Retry-After` saniye ya da HTTP
tarihi olabilir.

```ts
/**
 * Hata kodu gövdeden okunur: `errorCode ?? code ?? error`.
 * Gövde ayrıştırılamadan reddedilen isteklerde biçim `{ statusCode, code, error, message, errorCode }` olur;
 * orada `error` HTTP durum adıdır ("Payload Too Large"), kod değildir.
 */
export function errorCodeOf(body: unknown): string | undefined {
  if (!body || typeof body !== 'object') return undefined;
  const b = body as Record<string, unknown>;
  const str = (v: unknown) => (typeof v === 'string' && v !== '' ? v : undefined);
  const code = str(b.errorCode) ?? str(b.code);
  if (code !== undefined || typeof b.statusCode === 'number') return code;
  return str(b.error);
}

/** `Retry-After`: saniye ya da HTTP tarihi → milisaniye. Okunamazsa undefined. */
export function parseRetryAfter(value: string | null, nowMs = Date.now()): number | undefined {
  if (value === null) return undefined;
  const v = value.trim();
  if (/^\d+$/.test(v)) return Number(v) * 1000;
  const at = Date.parse(v);
  if (Number.isNaN(at)) return undefined;
  return Math.max(0, at - nowMs);
}

export class ApiError extends Error {
  constructor(
    readonly status: number,
    readonly code: string | undefined,
    readonly retryAfterMs: number | undefined,
    readonly body: unknown,
  ) {
    const detail =
      body && typeof body === 'object' && typeof (body as { message?: unknown }).message === 'string'
        ? `: ${(body as { message: string }).message}`
        : '';
    super(`HTTP ${status}${code ? ` ${code}` : ''}${detail}`);
    this.name = 'ApiError';
  }
}

export function toApiError(res: ApiResponse, nowMs = Date.now()): ApiError {
  return new ApiError(res.status, errorCodeOf(res.body), parseRetryAfter(res.headers.get('retry-after'), nowMs), res.body);
}
```

Sınıflandırıcı varsayılan olarak yalnız 429, 502, 503 ve 504'ü yeniden dener. Kod başına gerçek sınıf (`yes`,
`after-fix`, `no`) hata kodunun `errors/<kategori>.md` dosyasındadır; entegrasyonun karşılaşacağı kodları
örnekteki kod-sınıf tablosuna (`Map`) ekleyin. `yes` üstel beklenir (taban 1 s, en çok 5 deneme, `Retry-After` önce gelir,
sarsıntı eklenir); `after-fix` ve `no` hemen durur.

```ts
export type RetryClass = 'yes' | 'after-fix' | 'no';

/**
 * Kod başına gerçek sınıf `references/errors/<kategori>.md` dosyasında, her kodun "Yeniden deneme" satırındadır.
 * Entegrasyonun karşılaşacağı kodları buraya ekleyin; listede olmayan kod HTTP durumuna göre sınıflanır.
 */
export const RETRY_CLASS_BY_CODE = new Map<string, RetryClass>([
  ['SERVICE_BUSY', 'yes'],
  ['BRANCH_INACTIVE', 'after-fix'],
  ['NO_DEFAULT_SERIES', 'after-fix'],
  ['DUPLICATE_UUID', 'no'],
  ['ETTN_RETIRED', 'no'],
  ['ETTN_TYPE_CHANGED', 'after-fix'],
]);

/**
 * ETTN çakışması: bu ETTN ile belge gönderilemez, yeni belge yeni ETTN ister. Yalnız bu kodlar `conflict` sayılır;
 * diğer 409'lar (ör. BRANCH_INACTIVE, NO_DEFAULT_SERIES) sınıflandırıcıdan geçer.
 */
export const ETTN_CONFLICT_CODES = new Set(['DUPLICATE_UUID', 'ETTN_RETIRED', 'ETTN_TYPE_CHANGED']);

export function retryClass(status: number, code: string | undefined): RetryClass {
  const known = code === undefined ? undefined : RETRY_CLASS_BY_CODE.get(code);
  if (known) return known;
  return status === 429 || status === 502 || status === 503 || status === 504 ? 'yes' : 'no';
}

export interface RetryOptions {
  maxAttempts?: number; // toplam deneme, varsayılan 5
  baseDelayMs?: number; // varsayılan 1000
  maxDelayMs?: number; // varsayılan 30000
  retryOnNetworkError?: boolean; // ağ hatası ve zaman aşımı; yalnız mükerrer korumalı isteklerde (aynı ETTN + aynı gövde) açın
  sleep?: (ms: number) => Promise<void>; // testte enjekte edilir
  random?: () => number; // sarsıntı (jitter) kaynağı
}

function delayMs(attempt: number, retryAfterMs: number | undefined, opts: RetryOptions): number {
  const random = opts.random ?? Math.random;
  // Retry-After önce gelir: en az o kadar beklenir; üstüne küçük bir sarsıntı eklenir.
  if (retryAfterMs !== undefined) return retryAfterMs + Math.floor(random() * 250);
  const exp = Math.min((opts.baseDelayMs ?? 1000) * 2 ** (attempt - 1), opts.maxDelayMs ?? 30_000);
  return exp + Math.floor(random() * exp * 0.2);
}

/**
 * Yeniden denenebilir istisna: yalnız ağ hatası (`fetch failed`, nedeni `cause` alanında) ve zaman aşımı
 * (`TimeoutError`, `AbortError`). Diğer istisnalar (ör. geçersiz başlık) programlama hatasıdır; hemen fırlatılır.
 */
export function isTransientError(err: unknown): boolean {
  if (err instanceof TypeError && err.message === 'fetch failed') return true;
  const name = (err as { name?: unknown } | null)?.name;
  return name === 'TimeoutError' || name === 'AbortError';
}

/** `yes` sınıfı üstel bekleme ile yeniden denenir; `after-fix` ve `no` hemen ApiError olarak fırlatılır. */
export async function withRetry(call: () => Promise<ApiResponse>, opts: RetryOptions = {}): Promise<ApiResponse> {
  const maxAttempts = opts.maxAttempts ?? 5;
  const sleep = opts.sleep ?? ((ms: number) => new Promise<void>((resolve) => setTimeout(resolve, ms)));
  for (let attempt = 1; ; attempt++) {
    let res: ApiResponse;
    try {
      res = await call();
    } catch (err) {
      // Ağ hatası ya da zaman aşımı: sunucu isteği almış olabilir.
      if (!opts.retryOnNetworkError || !isTransientError(err) || attempt >= maxAttempts) throw err;
      await sleep(delayMs(attempt, undefined, opts));
      continue;
    }
    if (res.status < 400) return res;
    const error = toApiError(res);
    if (retryClass(res.status, error.code) !== 'yes' || attempt >= maxAttempts) throw error;
    await sleep(delayMs(attempt, error.retryAfterMs, opts));
  }
}
```

## Belge gönderme ve mükerrer koruması

Akış: ETTN'i istemcide üretin (UUID v4) → gövdeyle birlikte kalıcı olarak kaydedin → `POST /v1/documents`.
Yeniden denemede kayıttaki gövdeyi aynen gönderin. Aynı ETTN ve aynı gövde 202 ve `replayed: true` döner; bunu
başarı sayın. `Idempotency-Key` başlığı yok sayılır. ETTN çakışma kodlu 409 (ör. `DUPLICATE_UUID`: aynı ETTN farklı
gövdeyle) bir çakışmadır; otomatik yeniden denemeyin, geliştiriciye bildirin. Ayrıntı:
[api/documents/send.md](api/documents/send.md), [integration-patterns.md](integration-patterns.md).

```ts
export interface OutboxRecord {
  ettn: string;
  payload: string; // gönderilecek gövdenin kendisi; yeniden denemede bayt bayt aynısı gider
  // Gönderimde FİİLEN kullanılan şube durumu: şube kodu ya da `null` (şubesiz, X-Branch gönderilmedi).
  // Yeniden denemede tam bu durum yeniden üretilir.
  branch: string | null;
  status: 'pending' | 'accepted' | 'conflict' | 'failed';
}

/** Kalıcı gönderim kaydı (ör. veritabanı tablosu). Uygulama sizin altyapınızdadır. */
export interface OutboxStore {
  save(record: OutboxRecord): Promise<void>;
  update(ettn: string, status: OutboxRecord['status']): Promise<void>;
}

export interface SendResult {
  ettn: string;
  replayed: boolean; // true: aynı ETTN ve aynı gövde daha önce kabul edilmiş; başarıdır
  response: unknown;
}

/** JSON belgeyi gönderir: ETTN üret → gövdeyi kaydet → POST /v1/documents. */
export async function sendDocument(
  client: BelgenizClient,
  outbox: OutboxStore,
  document: Record<string, unknown>,
  opts: RetryOptions = {},
): Promise<SendResult> {
  const ettn = randomUUID(); // UUID v4; belgenin ETTN'i olur
  const payload = JSON.stringify({ document: { ...document, uuid: ettn } });
  const record: OutboxRecord = { ettn, payload, branch: client.branchId ?? null, status: 'pending' };
  await outbox.save(record); // gönderimden ÖNCE
  return submitOutboxRecord(client, outbox, record, opts);
}

/**
 * Kayıttaki gövdeyi kayıttaki şube durumuyla (şubesizse başlıksız) gönderir. Süreç yarıda kalırsa `pending`
 * kayıtları bu fonksiyonla yeniden gönderin: aynı şubede aynı ETTN ve aynı gövde çift belge üretmez, yanıt 202 ve
 * `replayed: true` olur. İstemcinin o anki şubesi kullanılmaz: başka şubede aynı ETTN 409 alır.
 */
export async function submitOutboxRecord(
  client: BelgenizClient,
  outbox: OutboxStore,
  record: OutboxRecord,
  opts: RetryOptions = {},
): Promise<SendResult> {
  try {
    const res = await withRetry(
      // `?? null`: eski kayıtta alan yoksa şubesiz sayılır; istemcinin şubesine düşülmez.
      () => client.request('POST', '/v1/documents', record.payload, { branchId: record.branch ?? null }),
      { ...opts, retryOnNetworkError: true }, // güvenli: aynı şube + aynı ETTN + aynı gövde
    );
    await outbox.update(record.ettn, 'accepted');
    const body = res.body as { replayed?: boolean } | undefined;
    return { ettn: record.ettn, replayed: body?.replayed === true, response: res.body };
  } catch (err) {
    if (err instanceof ApiError && err.status === 409 && err.code !== undefined && ETTN_CONFLICT_CODES.has(err.code)) {
      // ETTN çakışması: aynı ETTN farklı gövdeyle ya da başka şubede kayıtlı (DUPLICATE_UUID) veya ETTN kullanılamaz.
      // Otomatik yeniden denemeyin; geliştiriciye bildirin. Yeni belge için yeni ETTN gerekir.
      await outbox.update(record.ettn, 'conflict');
    } else if (err instanceof ApiError && retryClass(err.status, err.code) !== 'yes') {
      await outbox.update(record.ettn, 'failed'); // `after-fix`: düzeltip gönderin; hata kodunun belgesine bakın
    }
    // Ağ hatası ve denemesi tükenen `yes` hatalarında kayıt `pending` kalır; sonra aynı kayıtla yeniden gönderin.
    throw err;
  }
}
```

`OutboxStore` sizin veritabanınızda durur. Kayıt gövdeyle birlikte gönderimde fiilen kullanılan şube durumunu da
saklar: şube kodu ya da `null` (şubesiz, `X-Branch` gönderilmedi). Aynı şubede aynı ETTN ve aynı gövde `replayed`
alır, başka şubede aynı ETTN 409 alır. Süreç yarıda kalırsa `pending` kayıtları `submitOutboxRecord` ile yeniden
gönderin; istek istemcinin o anki şubesiyle değil, kayıttaki şube durumuyla (şubesizse başlıksız) gider.
Yalnız ETTN çakışma kodları (`DUPLICATE_UUID`, `ETTN_RETIRED`, `ETTN_TYPE_CHANGED`) kaydı `conflict` yapar. Diğer
409'lar (ör. `NO_DEFAULT_SERIES`, `BRANCH_INACTIVE`) yeniden denenmez ve kayıt `failed` olur; sınıfları hata
kataloğundaki gibidir (`after-fix` ya da `no`).
Yeniden deneme yalnız ağ hatası ve zaman aşımında yapılır; anahtar biçimi bozuksa istemci istekten önce, anahtarı
iletiye yazmadan hata verir.

## Webhook alıcısı

İmzayı ham gövde baytları üzerinde doğrulayın: `x-webhook-signature` başlığındaki `t` ve bir ya da iki `v1` değeri,
zaman toleransı (varsayılan 300 s) ve sabit zamanlı karşılaştırma. Sırrı `BELGENIZ_WEBHOOK_SECRET` gibi bir ortam
değişkeninde tutun ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Sır boşsa ya da tanımsızsa doğrulama
istisna atmadan `false` döner; işleyici ise kurulurken yapılandırma hatası verir, istek sırasında değil.

```ts
export interface VerifyOptions {
  toleranceSec?: number; // varsayılan 300 s
  now?: () => number; // milisaniye; testte enjekte edilir
}

/** `x-webhook-signature: t=<unix saniye>,v1=<hex>[,v1=<hex>]` başlığını ayrıştırır. */
export function parseSignatureHeader(header: string): { t: number | undefined; v1: string[] } {
  let t: number | undefined;
  const v1: string[] = [];
  for (const part of header.split(',')) {
    const i = part.indexOf('=');
    if (i < 0) continue;
    const key = part.slice(0, i).trim();
    const value = part.slice(i + 1).trim();
    if (key === 't' && /^\d+$/.test(value)) t = Number(value);
    else if (key === 'v1' && value) v1.push(value);
  }
  return { t, v1 };
}

/**
 * İmzayı HAM gövde baytları üzerinde doğrular: HMAC-SHA256(`<t>.<ham gövde>`), onaltılık.
 * Sır döndürmede başlıkta iki `v1` gelir; biri tutarsa geçerlidir. Sır boşsa, `null` ya da `undefined` ise istisna
 * atmadan `false` döner: boş sırla üretilmiş imza kabul edilmez.
 */
export function verifyWebhookSignature(
  rawBody: Buffer,
  signatureHeader: string | undefined,
  secret: string | null | undefined,
  opts: VerifyOptions = {},
): boolean {
  if (typeof secret !== 'string' || secret === '') return false;
  if (!signatureHeader) return false;
  const { t, v1 } = parseSignatureHeader(signatureHeader);
  if (t === undefined || v1.length === 0) return false;

  const nowSec = Math.floor((opts.now?.() ?? Date.now()) / 1000);
  if (Math.abs(nowSec - t) > (opts.toleranceSec ?? 300)) return false;

  const expected = createHmac('sha256', secret).update(`${t}.`).update(rawBody).digest();
  return v1.some((sig) => {
    if (!/^[0-9a-f]+$/i.test(sig) || sig.length % 2 !== 0) return false;
    const given = Buffer.from(sig, 'hex');
    // timingSafeEqual farklı uzunlukta atar: önce uzunluk denetlenir.
    return given.length === expected.length && timingSafeEqual(given, expected);
  });
}
```

İşleyici önce ham gövdeyi okur, imzayı doğrular, sonra JSON'u ayrıştırır. Yinelenen olayları zarftaki `id` ile
ayıklar, olayı kuyruğa koyar ve hemen 2xx döner; asıl iş kuyrukta yapılır. Express kullanıyorsanız bu yolda
`express.raw({ type: 'application/json' })` kullanın; genel JSON ayrıştırıcısı imzadan önce çalışmamalı.

```ts
export interface WebhookEnvelope {
  id: string; // olay kimliği: yeniden denemede ve yeniden göndermede aynı kalır
  type: string;
  version: number;
  createdAt: string;
  data: unknown;
}

/**
 * İşlenmiş olay kimlikleri. `claim` atomik benzersiz eklemedir: aynı `id` için yalnız ilk çağıran `true` alır.
 * Gerçek uygulama DB benzersiz kısıtıyla yapılır: `INSERT … ON CONFLICT DO NOTHING` ve etkilenen satır 1 ise `true`.
 * `release`, kuyruğa koyma başarısız olunca kaydı siler; gönderenin yeniden denemesi olayı yeniden işler.
 */
export interface SeenStore {
  claim(eventId: string): Promise<boolean>;
  release(eventId: string): Promise<void>;
}

/** Bellek içi örnek (tek süreç, test için). Üretimde paylaşılan bir veritabanı kullanın. */
export function memorySeenStore(): SeenStore {
  const ids = new Set<string>();
  return {
    claim: async (id) => {
      if (ids.has(id)) return false; // denetim ve ekleme arasında await yok: tek süreçte atomik
      ids.add(id);
      return true;
    },
    release: async (id) => void ids.delete(id),
  };
}

export interface WebhookHandlerOptions {
  secret: string; // whsec_… sırrı; ortamdan okuyun (ör. BELGENIZ_WEBHOOK_SECRET)
  seen: SeenStore;
  enqueue: (event: WebhookEnvelope) => Promise<void>; // iş kuyrukta yapılır; burada yalnız sıraya koyun
  // Gövde üst sınırı alıcının kendi korumasıdır; belge olay yükü için bir üst sınır vermez. 413 kalıcı bir 4xx'tir ve
  // teslimi düşürür; bu yüzden sınırı geniş tutun (varsayılan 10 MB).
  maxBodyBytes?: number;
  verify?: VerifyOptions;
}

/**
 * Node `http` işleyicisi: ham gövde → imza → `id` ile tekrar ayıklama → kuyruk → hızlı 2xx.
 * Express'te JSON ayrıştırıcısı imzadan ÖNCE çalışmamalı; bu yolda ham gövdeyi alın:
 *   app.post('/belgeniz/webhook', express.raw({ type: 'application/json' }), ...) // req.body bir Buffer'dır
 */
export function createWebhookHandler(
  opts: WebhookHandlerOptions,
): (req: IncomingMessage, res: ServerResponse) => Promise<void> {
  // Yapılandırma hatası kurulumda yakalanır, istek sırasında değil. İleti sırrın değerini içermez.
  if (typeof opts.secret !== 'string' || opts.secret === '') {
    throw new Error('webhook sırrı tanımlı değil (ör. BELGENIZ_WEBHOOK_SECRET); işleyici kurulamaz');
  }
  const maxBodyBytes = opts.maxBodyBytes ?? 10 * 1024 * 1024;
  return async (req, res) => {
    if (req.method !== 'POST') {
      res.writeHead(405).end();
      return;
    }
    const chunks: Buffer[] = [];
    let size = 0;
    for await (const chunk of req) {
      size += (chunk as Buffer).length;
      if (size > maxBodyBytes) {
        res.writeHead(413).end();
        return;
      }
      chunks.push(chunk as Buffer);
    }
    const raw = Buffer.concat(chunks);

    const signature = req.headers['x-webhook-signature'];
    if (typeof signature !== 'string' || !verifyWebhookSignature(raw, signature, opts.secret, opts.verify)) {
      res.writeHead(401).end();
      return;
    }

    // JSON yalnız imza doğrulandıktan SONRA ayrıştırılır.
    let event: WebhookEnvelope;
    try {
      event = JSON.parse(raw.toString('utf8')) as WebhookEnvelope;
    } catch {
      res.writeHead(400).end();
      return;
    }

    let claimed = false;
    try {
      claimed = await opts.seen.claim(event.id); // false: bu olay zaten alındı, yalnız 2xx dön
      if (claimed) await opts.enqueue(event);
    } catch {
      // Kuyruk hatası: kaydı geri al ki gönderenin yeniden denemesi olayı işlesin. 5xx yeniden denenir.
      if (claimed) await opts.seen.release(event.id).catch(() => undefined);
      res.writeHead(500).end();
      return;
    }
    res.writeHead(200).end();
  };
}
```

Tekrar ayıklama atomik olmalı: `SeenStore.claim(id)` benzersiz eklemedir ve aynı `id` için yalnız ilk çağıran `true`
alır. Örnekteki bellek içi uygulama tek süreç içindir. Gerçek uygulamada olay kimliğine DB benzersiz kısıtı koyun ya
da `INSERT … ON CONFLICT DO NOTHING` kullanın; etkilenen satır 1 ise `true` dönün. Kuyruğa koyma başarısız olursa
`release` kaydı siler. Tüketici yine de idempotent olmalıdır.

İmza doğrulanamazsa 401 dönün. 401 dahil 4xx kalıcıdır: teslim yeniden denenmez. Yalnız 5xx, 408, 429, ağ hatası ve
zaman aşımı yeniden denenir ([guide-webhooks-overview.md](guide-webhooks-overview.md)). Kaçan bir teslimi
[api/webhooks/deliveries.md](api/webhooks/deliveries.md) ile bulun ve
[api/webhooks/redeliver.md](api/webhooks/redeliver.md) ile yeniden gönderin. Sunucu saatini NTP ile eşitli tutun:
saat kayması imzayı tolerans dışına iter, teslim 401 alır ve kalıcı olarak düşer.

İmza kodunuzu [assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) dosyasındaki her
durumla sınayın: `expectValid` ile aynı sonucu vermeli.

Örnek alıcı gövde boyutunu `maxBodyBytes` ile sınırlar (varsayılan 10 MB) ve aşılınca 413 döner. Belge olay yükü
için bir üst sınır vermez; 413 kalıcı olduğundan sınırı dar tutmayın.

## Sayfalama

Liste uçları imleç (`cursor`) modelini kullanır. İlk istekte `limit` verin; yanıttaki `page` nesnesinin `next_cursor`
alanı doluysa sonraki isteğe `cursor` olarak aynen koyun; `has_more` alanı `false` olunca durun. İmleci kendiniz üretmeyin. Alanlar
uç dosyasında: [api/documents/list.md](api/documents/list.md). Ayrı örnek kod gerekmez; istemcinin `request`
yöntemi ve `withRetry` yeter.

## OpenAPI'den kod üretimi (isteğe bağlı)

Tip tanımı isterseniz şemayı https://docs.belgeniz.com/openapi/test.json adresinden alıp `openapi-typescript`
aracıyla üretebilirsiniz. Bu isteğe bağlıdır; yukarıdaki istemci tip üretimi olmadan çalışır. Üretilen tipler alan
adları için yardımcıdır, davranış (hata, yeniden deneme, mükerrer koruması) için bu dosyayı izleyin.
