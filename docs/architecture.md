# Architecture

TCG Scanner is a Symfony 8.2 web application for identifying trading cards with a phone camera and collecting them.
The browser sends a cropped photo of a card to the server, the server turns it into an embedding with Voyage AI and
looks for the nearest card embeddings in MongoDB. Confirmed matches are stored in the user's collection in PostgreSQL.

Only Weiss Schwarz card data can be imported. The repository contains no card data or artwork.

## Main flow

```mermaid
flowchart LR
    Cam[Browser camera<br/>match page] -->|POST /api/match<br/>JPEG, PNG or WebP| API[ApiMatchController]
    API --> UC[MatchCardUseCase]
    UC --> H[MatchQueryHandler]
    H -->|image to embedding| V[Voyage AI<br/>voyage-multimodal-3.5]
    H -->|vector search, top 10| M[(MongoDB<br/>tcg_cards)]
    UC -->|findId to card| P[(PostgreSQL)]
    UC -->|candidates above 0.85| Cam
    Cam -->|POST /api/match/confirm<br/>findId| API
    API --> C[ConfirmMatchUseCase]
    C -->|user_tcg_card| P
```

Services (`compose.yaml`, `compose.override.yaml`):

| Service | Role |
|---|---|
| `php` | FrankenPHP (Caddy + PHP 8.4, worker mode) serving the app over HTTPS with an internal certificate |
| `database` | PostgreSQL: users, cards, sets, games, collections |
| `mongodb` | MongoDB Atlas Local: card embeddings and the vector search index |
| Voyage AI | External API (`api.voyageai.com`) that creates the embeddings; needs `VOYAGE_API_KEY` |
| `mailer`, `selenium`, `assets` | Dev only: mailpit, a Chromium for the E2E tests (Compose profile `e2e`, started by `make test` and CI), and a bun container that builds the frontend (profile `tools`) |

The match page itself is described in [scanner.md](scanner.md).

## Two stores per card

Every card exists twice. `findId` (`<card number> <rarity>`, built by `FindId::fromCardNumberAndRarity()`) links the two.

| Store | Class | Holds |
|---|---|---|
| PostgreSQL | `Shared/TcgCard/Entity/TcgCard` (with `TcgSet`, `TcgGame`) | name, card number, rarity, image URL, the source JSON row; unique on card number and rarity. The columns set code and language exist but only the demo seeder fills them (the Weiss Schwarz loader keeps both on `TcgSet` and `TcgGame`) |
| MongoDB `tcg_cards` | `Shared/TcgCard/Document/TcgCard` | `findId` (unique), a short `summary` text, `imageUrls`, `embeddingVector` (1024 floats) |

MongoDB is only used for similarity search; PostgreSQL stays the source of truth for everything the UI shows. A search
hit is mapped back with `TcgCardRepository::findBy(['findId' => ...])`. The vector index is declared on the document
(`#[ODM\VectorSearchIndex]`): name `default`, path `embeddingVector`, 1024 dimensions, dot product.

The Postgres entity still has a few columns from the removed LLM scan (`llmData`, `confidenceOverall`,
`confidenceCardNumber`, `potentialErrors`). Nothing writes them any more.

## Import pipeline

Card JSON files go under `files/WeissSchwarz-JP-DB/` or `files/WeissSchwarz-ENG-DB/` (not part of the repository).

1. **Load**: `make sf-import-ws-jp` or `make sf-import-ws-en` run `app:load-tcg-cards --root <dir> --language=<jp|en>`.
   `TcgCardImportService` calls `TcgCardWeissSchwarzLoader` for every `*.json` file. The loader creates the game and set
   if needed, inserts the Postgres card unless card number and rarity exist, and inserts the MongoDB document unless the
   `findId` exists. Rows without a string `rarity` are skipped. The document has no embedding yet.
   See [loaders.md](loaders.md) for the extension contract, the records a loader must create, and the wiring change
   required before a second loader can be selected.
2. **Vectorize**: `make sf c="ai:store:vectorize --regex=<pattern>"` (`VectorizeCommand`). It selects documents with
   `embeddingVector` null whose `findId` matches the case-insensitive regex (default `.*`), embeds them in chunks (`--chunk-size`, default 50)
   through the `ai.vectorizer.voyage` service and writes the vector back. A failing chunk is reported as an error line and the next chunk still runs; the command exits
   non-zero if any chunk failed. Re-running only touches cards that still
   have no vector. The embedded input is the text `summary` plus the image URL (`Document\TcgCard::getContent()`).
3. **Indexes**: the MongoDB indexes, including the vector search index, are created by
   `doctrine:mongodb:schema:create --collection --index --search-index`:
   - at container start by `frankenphp/docker-entrypoint.sh` (up to 30 attempts, 2 s apart; if MongoDB never answers it
     only prints a warning and the app still starts),
   - on demand with `make sf-mongo-indexes` or `app:mongo:ensure-indexes`,
   - on every import file by `TcgCardImportService`.

   Search indexes are built asynchronously by Atlas Local, so a freshly created index can take a moment to become
   queryable.

## Matching

`POST /api/match` (`ApiMatchController::index`), in this order:

1. `ROLE_USER` is required; anonymous requests are redirected to the login page like everywhere else. The CSRF check
   follows (403 JSON, see below under CSRF).
2. Rate limit `api_match`: 20 requests per minute, sliding window, keyed by user (`config/packages/rate_limiter.yaml`).
   Exceeding it returns 429.
3. The multipart field `image` must exist (400) and pass the `Image` constraint: at most 5 MB (413), JPEG, PNG or WebP
   (415), anything else 422. PHP and Caddy enforce the same size cap (`upload_max_filesize=5M`, `post_max_size=6M`,
   Caddy `request_body max_size 6MB`).
4. `MatchCardUseCase` converts the file to a data URL and calls `MatchQueryHandler` (the `CardMatcherInterface`
   implementation). Right before the paid request the handler takes one unit of the daily budget (see below). It embeds
   the image through Voyage and runs an Atlas `$vectorSearch` on index `default` with `MATCH_MAX_CANDIDATES` as limit
   and 20 times as many `numCandidates` (MongoDB advises 10 to 20 times the limit; at most 10 000).
5. The use case keeps the candidates with a score strictly above `MATCH_MIN_SCORE`, sorts them best first, cuts them at
   `MATCH_MAX_CANDIDATES` and loads their Postgres cards. It then asks `MatchPolicy` whether the best one may be saved
   without asking.
6. When `MATCH_RERANKER` names a second opinion and the best candidate is not clear (`autoSave` false, at least one
   candidate), `SecondOpinion` asks it with the photo (the JPEG exactly as the scan page sent it) and the shown
   candidates (see "Second opinion" below). A pick moves that candidate to the front and, with
   `MATCH_RERANK_AUTO_SAVE=1`, sets `autoSave` to true. The response is
   `{"candidates": [{"score", "tcgCard": {"name", "findId"}}], "autoSave": bool}`, `candidates` possibly empty (then
   `autoSave` is false); when a second opinion was asked it also carries `"secondOpinion": {"source": "ocr", "picked":
   true|false}` (the scan page reads only `candidates` and `autoSave` and ignores other fields); in demo mode an empty
   answer also carries a `notice`.

The settings (`MatchPolicy`, environment variables documented in `.env`):

| Variable | Default | Meaning |
|---|---|---|
| `MATCH_MIN_SCORE` | `0.85` | Candidates are shown only when their score is strictly above this (0 to 1) |
| `MATCH_MAX_CANDIDATES` | `5` | Candidates returned, best first (1 to 20); the vector search considers 20 times as many |
| `MATCH_AUTO_SAVE_SCORE` | `0.90` | `autoSave` needs a best score of at least this (0 to 1) ... |
| `MATCH_AUTO_SAVE_MARGIN` | `0.025` | ... and a lead over the second best of at least this (0 to 1); a single candidate has no runner-up and always leads |

The defaults keep a clear single match behaving as before (it is saved on its own), but a weak single match (best score
0.85 to 0.90) and a best candidate that leads the runner-up by less than 0.025 are now put to the user instead of being
saved or listed; the margin was calibrated with a synthetic photo set (see
[recognition-evaluation.md](recognition-evaluation.md#results-so-far)), the rest are placeholders until they are
calibrated with real scans. Values outside their range fail the
construction of `MatchPolicy` with an error that names the variable. `bin/console app:match:settings` shows the
effective values; the container entrypoint runs it, so a wrong value stops the start instead of failing the first scan.

### Second opinion

Measured on synthetic photos, the right card is the best candidate in 78 to 86 % of the photos but among the best five
in 94 to 96 % ([recognition-evaluation.md](recognition-evaluation.md#results-so-far)): the wrong winners are other
cards whose picture is close in the embedding. A second opinion looks at the photo again and may name the right card
among the candidates. The contract is `CandidateRerankerInterface` (`src/TcgCardMatching/Rerank/`): `rerank(jpeg,
candidates)` returns a `RerankVerdict` with the picked find id (never one outside the candidates) or none, the source
(`ocr`, `llm:<platform>:<model>`) and a short detail for logs and the evaluation report. It never throws for a bad photo.

| Variable | Default | Meaning |
|---|---|---|
| `MATCH_RERANKER` | `ocr` | `none`, `ocr`, `llm`, or a comma list such as `ocr,llm`: asked in this order until one is sure |
| `MATCH_RERANK_AUTO_SAVE` | `1` | `1`: a picked candidate is saved on its own (`autoSave` true); `0`: it only moves to the front and the page asks |
| `MATCH_OCR_TIMEOUT` | `3` | Seconds that all Tesseract runs of one scan may take together (above 0, at most 30) |
| `MATCH_LLM_MODELS` | two free OpenRouter models | `<platform>:<model>` entries (`openrouter`, `gemini`) of the `llm` second opinion, asked in order |
| `LLM_DAILY_LIMIT` / `LLM_TIMEOUT` / `LLM_COOLDOWN` | `200` / `8` / `600` | Photos per day sent to a model (`0` = no cap) / seconds per request / seconds a model that answered 429 is skipped |

- **When it is asked.** `SecondOpinion` is the one place of the rule, used by `MatchCardUseCase` and by the evaluation:
  only when a second opinion is configured, there are candidates and the vector search alone is not clear. A clear scan
  costs nothing extra.
- **Wiring.** `ChainRerankerFactory` builds `ChainReranker` from `RerankSettings` (the parsed `MATCH_RERANKER`) and a
  service locator in `config/services.yaml` (`ocr`, and `llm` = service `app.reranker.llm`). A name without a service
  stops `bin/console app:match:settings`, and with it the container start, with a message that names the variable. The
  chain asks in order until one picks, treats a second opinion that throws or names a non-candidate as undecided, and
  joins the sources of those it asked (`ocr,llm`) when nobody is sure.
- **`ocr`: the card number.** Every card prints its number (`ABC/W12-345 R`: the find id with or without the rarity)
  at the bottom left. `OcrCardNumberReranker` runs the `tesseract` program (Symfony Process, text through stdin and
  stdout, one thread, English data only, installed in the base stage of the `Dockerfile`: about 28 MB to download, 89 MB
  on disk) on up to four views of the photo, cheapest first (`PhotoViews`): the whole photo, the lower half enlarged
  twice, the lower left enlarged three times, the bottom strip enlarged three times. The first view in which a candidate
  number is found decides. `CardNumberFinder` compares upper case text without spaces, line by line, with O/0, I/L/1,
  S/5, B/8 and Z/2 treated as the same character on both sides, separators matching any one or two characters and the
  number not followed by another digit (checked on the unfolded text, so a rarity like `SR` does not hide the number);
  a number that is the start of another candidate's number only counts when the text after it is long enough and
  differs from the rest of the longer number (a cut-off text is undecided); a number that only occurs inside the longer number of another candidate does
  not count, numbers under five characters are not looked for. Exactly one candidate found is a pick; none or several
  (two rarities of one number, for example) is undecided. `MATCH_OCR_TIMEOUT` is the budget of all views together; a
  timeout, a missing program or a photo that is not an image is undecided with the reason in `detail` and in the log.
  With generated photos the smallest capital height that is still read is 6 pixels in an 800 x 1000 photo, at tilts of
  up to 5 degrees (see [recognition-evaluation.md](recognition-evaluation.md#second-opinion-and-the-answer-cache)).

- **`llm`: a vision model** (`App\TcgCardMatching\Rerank\Llm`, service id `app.reranker.llm`). `LlmReranker` sends one
  request per photo through the Symfony AI `PlatformInterface` of OpenRouter (`symfony/ai-open-router-platform`, OpenAI-compatible) or Gemini
  (`symfony/ai-gemini-platform`). `LlmPromptBuilder` puts the photo (JPEG as given) and, per candidate, its findId and
  name into the message; the candidate's picture goes in as an image URL for OpenRouter only (the Gemini API does not
  fetch foreign URLs and this package never downloads pictures), and the vector scores are left out so that they do not
  sway the model. The model answers `{"findId": ..., "reason": ...}`; `LlmAnswerParser` reads it (also inside a code
  fence) and accepts only a findId of the candidates. `null` is a valid "not sure". A findId that is none of the
  candidates, garbage, a timeout, a 5xx or a 429 counts as a failure of that model.

  The models come from `MATCH_LLM_MODELS` (`<platform>:<model>`, asked in order; entries without the key of their platform
  are dropped, and with nothing left the reranker is off and logs one warning). A failure moves on to the next model; a
  429 (`RateLimitExceededException`) additionally puts the model into a cool-down of `LLM_COOLDOWN` seconds in the
  Symfony cache (`LlmCooldown`, pool `cache.app`) so that it is skipped for later photos. A 429 whose message names
  `free-models-per-day` means that the daily free quota is used up: OpenRouter counts it per account, shared with every
  other app on the same key (as documented at openrouter.ai/docs/api-reference/limits: 20 requests a minute, 1000 a day
  with at least 10 credits bought, 50 without), so all `openrouter:*:free` models are skipped until the next 00:00 UTC
  (`ClockInterface`). Some free endpoints answer 404 "No endpoints found that support image URLs": `LlmAsker` then asks
  the same model once more with names only and `LlmImageUrlSupport` remembers for 24 hours (cache) that the model gets
  no picture URLs; the two requests count as one photo for `LLM_DAILY_LIMIT`. Each request has the overall
  limit `LLM_TIMEOUT` (scoped HTTP clients `ai.http_client.openrouter` and `ai.http_client.gemini`, no retries), and no
  further model is asked once that time has passed. Models are passed to the platform as fully defined `Model` objects,
  not looked up in the bridge's catalog, because the list of free models changes every few days. `LlmReranker` never
  throws: every failure is an undecided `RerankVerdict` with a `detail` and one warning in the log (model name, exception
  class and message with the keys removed; never the photo).

  `LlmDailyBudget` caps the photos sent to a model at `LLM_DAILY_LIMIT` per day (default 200, `0` disables it) with the
  rate limiter `llm_daily` (fixed window, same PostgreSQL-backed pool as `voyage_daily`, but its own counter); one unit
  is taken per photo, not per model asked. When it is used up the verdict is undecided.

Because the decision is made on the server, the scan page needs no thresholds and every client behaves the same.

Daily budget: `RecognitionBudgetInterface` is the cost brake for paid calls made through the web app.
`DailyRecognitionBudget` consumes the rate limiter `voyage_daily` (fixed window, one day, one key for the whole
instance, `VOYAGE_DAILY_LIMIT`, default 2000, `0` disables it). The window starts with the first call. Requests that
fail validation or the per-user limit never reach this point and cost nothing. When the budget is used up the handler
throws `DailyRecognitionLimitReachedException`; the budget logs a warning, and `ApiExceptionSubscriber` answers 503
with `Retry-After` and `{"error":"The daily recognition budget is used up"}`. The limiter state is kept in the
PostgreSQL table `cache_items` (cache pool `cache.voyage_budget`, Doctrine DBAL adapter, created by a migration), so it
survives container restarts, `cache:clear` and image rebuilds; `cache:pool:clear cache.voyage_budget` (or deleting the
table's rows) resets it on purpose. The demo environment uses `UnlimitedRecognitionBudget` (no outbound calls). The CLI
import `ai:store:vectorize` calls the vectorizer directly and is exempt: it is a deliberate operator action.

Failures of Voyage or MongoDB are logged in `MatchQueryHandler` (with the cause) and rethrown as
`VectorizationFailedException` or `VectorSearchFailedException`. `ApiExceptionSubscriber` answers them with HTTP 502 and
the JSON error `The recognition service is unavailable`, without details. The match page shows `SERVICE ERROR` for
that, `TOO MANY REQUESTS` for 429, `DAILY LIMIT REACHED` for the used-up daily budget and `NO MATCH` for an empty
candidate list.

What is stored: nothing. The uploaded image is read from PHP's temp file and is never saved, and a scan writes no
document (the match candidates live in memory for the length of the request). The image does leave the server, as
input to the Voyage API.

What the client does with the result is in [scanner.md](scanner.md): with `autoSave` true the best candidate is saved on
its own; otherwise the candidates (also a single one, as the question "Is this your card?") are shown and the user
taps one or tries again; none returns to idle.

`POST /api/match/confirm` takes JSON `{"findId": "..."}`, looks the card up in Postgres (404 if unknown) and adds it to
the user's collection (`user_tcg_card`): a card that is not in it yet gets quantity 1, otherwise the quantity grows by
one. The response is `{"tcgCard": {"name", "findId", "quantity"}}`. The endpoint does not check that the `findId` came
out of an earlier match. There is no server-side score check or auto-add (`autoSave` of the match answer is advice for the client);
confirmation is always an explicit client call.

`POST /api/collection/decrease` (`ApiCollectionController`) is the undo of that call: JSON `{"findId": "..."}`, 404 if
the card is unknown, and one copy less for the user (`quantityOf()` first, then `decrease()`; the last copy removes the
entry). A card the user does not own is not changed: the answer is `quantity: 0` and `removed: false`. The response is
`{"tcgCard": {"name", "findId", "quantity"}, "removed": bool}`. It uses the same token id and header as the confirm
call (`api_match`, `X-CSRF-Token`) and the same error format.

## Measuring the recognition

`app:recognition:evaluate` and `app:recognition:make-sample-set` (`src/TcgCardMatching/Console`, logic in
`src/TcgCardMatching/Evaluation`) turn a folder of photos into hit rates; usage and how to read the numbers are in
[recognition-evaluation.md](recognition-evaluation.md). How they fit in:

- **Same pipeline as the web.** `PhotoPreparer` draws a photo at 800 px width and encodes a JPEG with quality 92, the
  numbers of `assets/scan/frames.js` (a unit test compares them), after applying the EXIF orientation. The question goes
  to `MatchQueryHandler` through `CardMatcherInterface`, one embedding request per photo; `RecognitionEvaluator` keeps
  the raw candidates (best first) and does not apply the `MATCH_MIN_SCORE` cut of `MatchCardUseCase`. The matcher service uses its own `MatchPolicy`
  (`app.evaluation_match_policy`) with `RecognitionEvaluator::CANDIDATES` = 10 candidates, so `--top` is not capped by
  the web's `MATCH_MAX_CANDIDATES`; `EvaluationStatistics` replays the web's decision (`MatchPolicy::isShown`,
  `shouldAutoSave`, the web's min score, margin and candidate count) for every auto-save score. `EvaluationStatistics` computes
  the rates, the score distributions and the threshold table from the candidate lists (pure, unit-tested with fixed
  lists); `SummaryPrinter` and `ReportWriter` (CSV or JSON) output them. `--reranker` applies the rule of the web
  (`SecondOpinion`) to every photo and `EvaluationStatistics` adds the numbers before and after it; `CandidateCache`
  keeps the matcher's answers per prepared photo (SHA-256 of the JPEG) so that a repeated run makes no paid call.
- **Own budget.** The evaluation asks the service `app.evaluation_matcher` (`config/services.yaml`): a
  `MatchQueryHandler` whose budget is `CountingRecognitionBudget`, which never refuses and only counts the calls that
  were started. The daily cap of the web app (`DailyRecognitionBudget`, `VOYAGE_DAILY_LIMIT`) protects the web from a
  runaway scanner and is neither used nor reduced; the command prints the counted calls instead, asks before it starts
  and refuses more than `--max-calls` (default 300).
- **Checks before any paid call.** `ManifestReader` validates `manifest.csv` against the folder and the card store
  (`EmbeddedCardCatalogInterface`, implemented on MongoDB by `MongoEmbeddedCardCatalog`), and the command checks that
  cards have embeddings and that the `default` search index is queryable. Three failed photos in a row stop the run.
- **Sample set.** `SampleSetBuilder` draws random embedded cards (seeded `Random\Randomizer`), `CardImageDownloader`
  fetches the first picture (https only, `NoPrivateNetworkHttpClient`, size and time limits, content checked as image)
  and `CardPhotoSimulator` draws the photo with GD: background, keystone tilt, rotation, brightness, contrast, colour,
  blur, glare and JPEG compression, strength from `Difficulty`. The php image has GD, not Imagick. The set and the
  report stay on the disk of the operator; card pictures are never kept or committed.

## Collection

`User/Entity/CollectionEntry` is one row of `user_tcg_card`: user, card, `quantity` (at least 1, also a database
check) and `addedAt` (UTC, set when the card was first added). The primary key is still `(user_id, tcg_card_id)` and
both foreign keys delete the row with the user or the card. Rows are written only through
`CollectionEntryRepositoryInterface`, with single statements: `add()` is an upsert (`ON CONFLICT DO UPDATE SET
quantity = quantity + 1`), `increase()` and `decrease()` are `UPDATE ... RETURNING`, and every statement is keyed by
the user id, so nobody can touch another user's rows or add a card through the "increase" button.

`/collection` (GET) takes `q` (substring of name or card number, case-insensitive, `%` and `_` match literally), `game`,
`set`, `rarity` (all combined with AND) and `page` (24 per page). The filter is a `CollectionFilter` value object that
ignores anything unusable. The query runs in the database (`findPage()`: one count, one page of entries joined to their
cards); the set and game filters use an `EXISTS` subquery on `TcgSet::$cards`, so a card that is listed in two sets is
still shown once. `totals()` (header) and `filterOptions()` (choices: only games, sets and rarities in this user's
collection) are one query each: six queries per page view, independent of the size of the collection
(`CollectionControllerTest::testQueryCountDoesNotGrowWithTheCollection`).

`GET /collection/export.csv` streams the user's collection as CSV and `POST /collection/import` sets quantities from
such a file (`CollectionTransferController`, format and limits in [collection-csv.md](collection-csv.md)). The export
reads chunks of 500 rows with keyset pagination (`exportChunks()`, one query per chunk). The import finds cards by
`find_id`, so a file moves between installations with the same card data. It writes one upsert per card in a
transaction, keyed by the user id, so repeating a file changes nothing; the form is protected with the stateless CSRF
token id `collection_transfer` and the limiter `collection_import` (10 per minute and user).

The buttons are `POST /collection/card/{id}/increase|decrease|remove` with the stateless CSRF token id `collection`
(a request from another origin gets 403). They answer with a redirect to `/collection` with the validated search,
filter and page parameters of the form; a card the user does not own is left alone and answered the same way. A
change that happened is announced by a flash message (shown as a toast by the base layout). The forms of the card page
add `return=card` and are answered with a redirect to `/card/{id}`; the target comes from this one fixed value, no
other value (and no URL) is used. "Remove" carries the Stimulus controller `confirm` (`assets/controllers/`), which
asks before the form is sent.

`GET /card/{id}` (`CardController`, `ROLE_USER`, `id` digits only, 404 otherwise) shows one card: image, name, number,
rarity, its games and sets (`TcgSetRepository::findByCard()`, one query) and the number of copies the user owns
(`quantityOf()`), four queries per view independent of the size of the collection
(`CardControllerTest::testQueryCountDoesNotGrowWithTheCollection`). The card page has no prices.

## Accounts and security

- **Access control** (`config/packages/security.yaml`): default deny. Only `/login`, `/logout`, `/register`,
  `/verify/email`, `/verify/resend`, `/build/`, `/assets/` and `/favicon.svg` are public; everything else needs
  `ROLE_USER`.
- **Registration** is off by default: `/register` returns 404 unless `REGISTRATION_ENABLED=1`. POSTs are limited to
  5 per hour per client IP. Passwords need 12 characters (`StrongPassword`, also checked against the Have I Been
  Pwned list outside the test environment). The account stays unverified until the link in the confirmation mail is
  opened, and `UserChecker` rejects unverified logins after the password check. Enabling registration needs a real
  `MAILER_DSN`.
- **No account enumeration on registration**: the database unique index on `user.email` is the only uniqueness check
  (there is no `UniqueEntity` validator message). Registering an address that already has an account gives the same
  redirect and flash as a new registration, creates nothing and mails the existing account a notice that points to the
  login page and the resend form. The password is hashed before the lookup so both paths cost about the same; a race
  between two registrations is caught as `UniqueConstraintViolationException` and treated the same way.
- **Resending the confirmation mail**: `/verify/resend` (404 while registration is off) takes an address, sends the mail
  through `EmailVerifier` only for an existing, unverified account, and always answers with the same flash and a
  redirect to the login page. POSTs are limited to 5 per hour per client IP (`verification_resend`). The mail is sent
  inside the request, so an answer for an existing unverified account takes as long as the SMTP exchange; that
  difference is not hidden.
- **E-mail addresses** are trimmed and lower-cased by the `Email` value object (the Doctrine `email` type applies the
  same normalisation to plain string lookups), and `UserRepository::loadUserByIdentifier()` backs the user provider, so
  login ignores the case. Existing rows were lower-cased by a migration, except those that would collide.
- **CSRF**: the login form, the logout form and the registration and resend forms use Symfony's stateless CSRF
  protection (`config/packages/csrf.yaml`, `SameOriginCsrfTokenManager`): a token is valid when the request is
  same-origin (`Sec-Fetch-Site`, else `Origin`/`Referer`) or carries the double-submit cookie. `POST /api/match` and
  `POST /api/match/confirm` additionally require the token id `api_match` in the `X-CSRF-Token` header (the scan page
  embeds it and its `fetch` helper sends it); otherwise they answer 403 with a JSON error, before the rate limiter and
  before any work. The buttons of the collection page use the token id `collection` and the CSV import form
  `collection_transfer` the same way (the field is a placeholder, the check is the origin check).
  `POST /api/collection/decrease` uses the `api_match` token like the confirm call. Logout is `POST /logout` only
  (`logout.enable_csrf`); `GET /logout` is a 405. Form token fields carry no
  `data-controller="csrf-protection"` (`framework.form.csrf_protection.field_attr: {}`), so browsers never add the
  double-submit cookie: the manager remembers per session which strategy it has seen and would later refuse the logout
  form and the API calls, which send no cookie. Scripts must stay on one strategy too: `bin/demo-smoke.sh` logs in
  with a constant token and an `Origin`, like a browser.
- **Users from the console**: `app:user:create <email>` (verified user, asks for the password) and
  `app:user:verify <email>`.
- **Login**: CSRF-protected form, `login_throttling` of 5 attempts per 15 minutes; session cookies are `httponly`,
  `samesite=lax`, and `secure` in prod.
- **API errors**: `ApiExceptionSubscriber` turns any unhandled exception under `/api/` into a generic JSON error;
  details only go to the log.
- **Headers** (`frankenphp/Caddyfile`): `X-Content-Type-Options`, `Referrer-Policy`, a `Permissions-Policy` that
  disables Topics, and the fallback `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` for the
  files Caddy serves itself (assets, images).
- **Content-Security-Policy** (`ContentSecurityPolicy`, set by `ContentSecurityPolicySubscriber` on every response of
  the application, redirects and error pages included; a response that has its own policy keeps it):
  `default-src 'self'; script-src 'self'; style-src 'self' 'nonce-...'; img-src 'self' https: data:;
  connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`. No inline
  script, no inline style, no eval: scripts and styles come from `/build`, behaviour is in Stimulus controllers and
  `assets/scan/`, templates must not contain `<script>`, `<style>`, `style=` or `on*=` (`NoInlineCodeTest`; the e-mail
  templates are exempt). Style properties set from JavaScript (`element.style.x = ...`) are fine, `setAttribute('style')`
  and injected `<style>` are not. Reasons for the individual choices: `img-src https:` because card images come from
  the hosts in the card data, which are not known statically (`referrerpolicy="no-referrer"` is set on them), and `data:`
  for the SVG backgrounds that daisyUI puts into the stylesheet; no `blob:` and no `media-src` because the camera is a
  `MediaStream` and the captured JPEG goes to `fetch`, not to an element; workers, fonts and frames fall back to
  `default-src`. The single nonce is for the one `<style>` that Turbo creates for its progress bar (Turbo reads it from
  `<meta name="csp-nonce">` in `base.html.twig`, random per request). Production error pages come from
  `templates/bundles/TwigBundle/Exception/error.html.twig` because Symfony's default page has an inline style. In the dev
  environment the web profiler adds its own nonces to `script-src`/`style-src` of this header, so the toolbar works, and
  Symfony itself removes the header from its debug exception page (`kernel.debug`; it needs inline code). The demo
  runs with `kernel.debug` on, so its exception pages are the debug pages without the header.
- **Installable app (PWA)**: `public/manifest.json` (name, `standalone`, start page `/match`, icons incl. a maskable one,
  theme colour of the scan page) and `public/sw.js`, registered by `assets/pwa.js` from both entries (`app`, `scan`;
  the scan page loads the `scan` entry only). Both are plain files in `public/`, served by Caddy, because a worker must
  sit at the root of its scope. The worker keeps the app shell and static files only: the offline page, its stylesheet,
  the icons and `/build/*` (cache first for hashed file names, network first otherwise). Pages, `/api/*`, every
  non-GET request, the login/logout and other origins are never stored (pages carry the person's data and a CSRF
  token; camera photos only travel in `POST /api/match` bodies); a navigation without a connection gets
  `/offline.html`. A new deploy is picked up because Caddy sends `sw.js` with `Cache-Control: no-cache`, the new
  worker takes over at once and deletes every cache that is not of its `VERSION`. Two narrow header exceptions in the
  Caddyfile: `sw.js` gets `default-src 'none'; connect-src 'self'` (a worker is governed by the policy of its own
  script, the fallback `default-src 'none'` would block its `fetch()`), `offline.html` gets `style-src 'self';
  img-src 'self'`. The page policy is unchanged (`manifest-src` and `worker-src` fall back to `default-src 'self'`).
  `tests/Functional/Controller/InstallableAppTest` checks manifest, icons and links, `tests/E2E/InstallableAppTest`
  the worker in Chromium (what it keeps, old caches, `no-cache`, and Chrome's own installability check).
- **Proxy trust**: Caddy only honours `X-Forwarded-*` from `CADDY_TRUSTED_PROXIES` (default `127.0.0.1/32`). Symfony
  must trust the proxy as well, because `getClientIp()` feeds the login throttling and the registration limiter:
  `framework.trusted_proxies` reads `SYMFONY_TRUSTED_PROXIES`, which `docker-entrypoint.sh` derives from
  `CADDY_TRUSTED_PROXIES` (spaces to commas) unless it is set explicitly. Only `X-Forwarded-For/-Proto/-Port` are
  trusted, not the host header. Behind a reverse proxy set `CADDY_TRUSTED_PROXIES` to the proxy's CIDR, otherwise all
  clients share one IP for the login and registration limits.
- **HSTS**: `compose.prod.yaml` sets `Strict-Transport-Security: max-age=31536000` (one year, no `includeSubDomains`, no
  `preload`) through `CADDY_SERVER_EXTRA_DIRECTIVES`; dev, demo and test do not, because their certificates come from
  Caddy's internal CA and HSTS would make the browser warning impossible to bypass. `bin/release-check.sh prod` asserts
  the header and `bin/demo-smoke.sh` asserts its absence.
- **TLS**: `frankenphp/Caddyfile` has no `tls` directive. The dev, demo and test stacks add `tls internal` through
  `CADDY_SERVER_EXTRA_DIRECTIVES` in `compose.override.yaml` (and serve `php:443` for the E2E browser). Production gets
  automatic HTTPS for `SERVER_NAME`, or `SERVER_NAME=:80` behind a TLS-terminating proxy.
- **Dev vs prod**: the dev stack runs with the profiler and debug mode and publishes the app on `127.0.0.1` only
  (`APP_BIND_ADDRESS`); Postgres, MongoDB, Selenium and mailpit follow `DEV_BIND_ADDRESS` (also `127.0.0.1`). The
  production overlay (`compose.prod.yaml`) publishes the app on `PROD_BIND_ADDRESS` (default all interfaces; the
  release gate uses `127.0.0.1`), runs the container as the unprivileged user `app` (the dev image stays root for the
  bind mount), publishes no database ports, and refuses to start unless the secrets are set.
- **Image stages**: `Dockerfile` has a runtime base (`frankenphp_base`: PHP extensions, curl), a tooling stage on top of
  it (`frankenphp_tools`: Composer, git), the dev image (tools plus `pg_dump`/`psql`, `mongodump`/`mongorestore` for the
  backup targets, Xdebug) and a production build stage (`frankenphp_prod_build`: vendors, autoloader, compiled
  environment). The production image starts again from the runtime base and copies only `/app` from the build stage, so
  it carries no Composer, git or database client tools; `bin/release-check.sh prod` asserts that.

## Source layout

```
src/
  Controller/          HTTP layer: match page and API, browse, collection, login, registration
  TcgCardMatching/     MatchPolicy (thresholds), Query/ (MatchQueryHandler), UseCase/ (match, confirm), Document/ (MongoDB
                       results), ValueObject/, Rerank/ (second opinion: chain, OCR of the card number), Console/ +
                       Evaluation/ (match settings, recognition evaluation, sample sets)
  Import/              TcgCard/ (loader, reader, service, commands), Console/ (index command), MarketPrice/ (entity only)
  Shared/TcgCard/      Entity/, Document/, Repository/, ValueObject/ (FindId, CardNumber, Rarity), Doctrine/ (DBAL types)
  Shared/Http/         ApiExceptionSubscriber
  Shared/Locale/       StickyLocaleSubscriber, LocaleController (language choice)
  User/                Entity (User, CollectionEntry), Collection/ (filter, page, totals, CSV), Repository/, Console/, Form/,
                       Security/ (UserChecker, EmailVerifier), Validator/, ValueObject/Email
  Demo/                demo mode only (`#[When('demo')]`): catalog and seeder of the sample cards, DemoVectorizer,
                       OutboundRequestBlocker, image controller
config/packages/       one file per bundle; ai.yaml and ai_voyage_platform.yaml wire Voyage, http_client.yaml
                       gives it timeouts (30 s) and 3 retries with backoff
frankenphp/            Caddyfile, PHP ini files, docker-entrypoint.sh
templates/, assets/    Twig and the Webpack Encore frontend (Tailwind, Stimulus, XState)
migrations/            Doctrine migrations; the entrypoint applies them at container start
```

Code is organised by domain, not by framework layer. `tests/Architecture/LayerDependencyTest.php` encodes a few
dependency rules (for example controllers must not use concrete repositories).

## Languages

The interface is German and English (`framework.enabled_locales`, default and fallback `en`). The locale of a request is
chosen in this order: the `locale` cookie, then the `Accept-Language` header (`set_locale_from_accept_language`),
then English. No locale is part of a URL, so every route is the same in both languages.

- `App\Shared\Locale\StickyLocaleSubscriber` turns a valid `locale` cookie into the request's `_locale` attribute,
  which the framework's `LocaleListener` honours before `Accept-Language`. It runs before the router, because the
  framework's listener only runs after a route matched, and the 404 page must speak the right language too; without a
  cookie it does the `Accept-Language` negotiation itself. The response gets `Vary: Cookie`; the framework adds
  `Vary: Accept-Language` and, with `set_content_language_from_locale`, `Content-Language`. `<html lang>` follows the
  request locale.
- `App\Shared\Locale\LocaleController` (`POST /language`, public) sets the cookie (one year, `HttpOnly`,
  `SameSite=Lax`, `Secure` on HTTPS) and redirects to the `return` value, but only a path of this site (`/path`, not
  `//host`, `/\host` or a URL). It is a plain form, so it works without JavaScript, and a POST, because it changes
  state; the stateless CSRF check (`locale` token id, origin check) applies as for the other forms. A cookie rather than
  the session, so that the choice survives logging out and needs no session for visitors who are not logged in.
- Catalogues: `translations/messages+intl-icu.{en,de}.yaml` (ICU message format, plurals), `validators.*.yaml` (messages
  of `StrongPassword`), `security.*.yaml` (the message of `UserChecker`, keyed by its English sentence like Symfony's
  own security messages). The scan page's script gets its texts as the JSON `messages` value of the Stimulus
  controller; the machine and the API helper work with message keys (`no_match`), the controller translates them.
- The CSV import reports reasons in the language of the request: `InvalidCollectionCsvException` carries a message key
  and `SkippedRow` derives one from its fixed English reason, which stays the text for logs and tests.
- E-mails are rendered with the locale of the request that caused them (`TemplatedEmail::locale()`).

## Demo mode

`make demo` starts the stack with `APP_ENV=demo`, so that the app can be tried without an API key and without card
data. The environment differs from the normal one in four ways:

- **Own databases.** Postgres uses `<db>_demo` and MongoDB `<db>_demo`; demo data never mixes with real data.
- **Simulated recognition.** `DemoVectorizer` replaces `ai.vectorizer.voyage`. It recognises the bundled sample
  images in `demo/images` by the SHA-256 of their bytes and answers with the vector of that card's image. Every other
  image yields no candidate. The vector search itself runs unchanged against MongoDB. Most sample cards have a unit
  vector of their own, so the card is the only candidate with the score 1.0. `demo/cards.json` shapes three special
  cases with optional keys: `similarTo` with `similarity` (the stored vector leans towards another card, dot product
  `similarity`, so the two are each other's runner-up with the score `(1 + similarity) / 2`: Tidal Warden and Velvet
  Tide 1.0 and 0.90, a clear winner with a runner-up; Glass Comet and Quartz Sprite 1.0 and 0.985, too close to save
  unasked) and `scanScore` (the sample image is "scanned" with that best score: Salt Pilgrim 0.87, a single candidate
  that is not sure). The scores are worked out from the vectors, not by a paid call; with the default `MatchPolicy`
  they show every outcome of the scan page. `DemoSeeder` waits until each card is found with the score of its image.
- **No outbound calls.** `http_client` and `ai.http_client.voyage` are `MockHttpClient`s whose factory
  (`OutboundRequestBlocker`) logs and throws. The compromised-password lookup is off.
- **Sample data.** `app:demo:seed` loads twelve invented cards from `demo/cards.json` and creates the demo user
  (`App\Demo\DemoAccount`, shown on the login page). The match page offers the sample cards to tap.

The demo classes exist only in the `demo` environment; in every other environment the services and the image route are
not registered. `demo/` and `.env.demo` are not part of the production image.

## Tests and CI

| Location | Kind | Needs |
|---|---|---|
| `tests/Shared`, `tests/User`, `tests/Import` | unit tests (value objects, Doctrine types, forms, JSON reader) | nothing |
| `tests/TcgCardMatching` | unit tests: budget, query handler, the evaluation (statistics, manifest, photo preparation, sample set, both commands with stub matcher and catalog) | nothing |
| `tests/Demo` | unit tests for the demo catalogue and vectorizer, and a kernel test of the `demo` environment's wiring | nothing |
| `tests/Functional` | controller and console tests (`WebTestCase`), including the import commands and the sign-up path | PostgreSQL, MongoDB |
| `tests/Integration` | vector search against a real index, with a fixed vectorizer (`tests/Stub`); repositories | PostgreSQL, MongoDB Atlas Local |
| `tests/Architecture` | phpat rules, executed by PHPStan, not by PHPUnit | |
| `tests/E2E` | Panther test driving the match page in Chromium with a fake camera | the `selenium` service (`--profile e2e`), `APP_ENV=test` on `php` |

PHPUnit suites are `Project Test Suite` (everything except `E2E` and `Architecture`) and `E2E`.

`.github/workflows/ci.yaml` has four jobs. `ci` builds the dev stack (with `--profile e2e`, which adds Selenium), then runs `composer validate` and `audit`,
PHPStan, ECS, Rector (dry run), Twig/YAML/translation/container lint, schema validation, the PHPUnit suite and the E2E suite, and
fails at the end if any step failed. `release-gate-static` and `prod-image` run `bin/release-check.sh static` and
`prod` (`make release-check mode=static|prod|all` locally): dependency audits, deny lists for tracked files and for the
production image, forbidden strings, gitleaks over the full history, and a probe of the production stack started with
dummy secrets (`/login` and its assets, security headers incl. the Content-Security-Policy, access control, upload limits, session cookie flags).
`demo` runs `make demo` in the bare checkout without any key and then `bin/demo-smoke.sh` (login, sample match,
no match for a foreign image, pages); `make release-check mode=demo` does the same locally in a fresh clone.
`mutation.yaml` runs Infection every night (and on demand) on the default branch with the thresholds from
`infection.json5`; locally use `make infection`. Neither is part of the pull request checks because a run takes long.

## Decisions and known limits

- FrankenPHP is a ZTS build of PHP, so PCOV does not work; code coverage and Infection use Xdebug
  (`XDEBUG_MODE=coverage`).
- The MongoDB Atlas Local image is pinned by tag and digest in `compose.yaml` and updated by Renovate; the vector
  search tests in CI decide whether a new build is accepted. The index becomes queryable in about a second on a local
  stack (`createSearchIndexes()` followed by `waitForSearchIndexes()`, 30 s timeout in the tests).
- `voyage-multimodal-3.5` is registered by hand in `config/packages/ai.yaml` because the Symfony AI bridge's model
  catalog does not list it yet.
- Only Weiss Schwarz can be imported (`TcgCardWeissSchwarzLoader`); `CardLoaderInterface` is the extension point.
- Matching is vector search plus a second opinion on unclear scans (`MATCH_RERANKER`, `ocr` by default). An LLM-only scan existed once and was removed.
- The `/match` page needs a camera with `getUserMedia` (HTTPS, hence Caddy's internal certificate in dev).
- Match quality depends entirely on the imported embeddings; the second opinion only re-orders unclear candidates, and there is no fallback when none score
  above `MATCH_MIN_SCORE` (default 0.85). `app:recognition:evaluate` measures it; a synthetic sample set is optimistic
  because the "photographed" pictures are the embedded ones.
