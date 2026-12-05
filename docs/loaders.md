# Adding a loader for another card game

`App\Import\TcgCard\Loader\CardLoaderInterface` is the extension point for another card-game JSON format. The current
implementation, `App\Import\TcgCard\Loader\TcgCardWeissSchwarzLoader`, is the reference for the persistence and search
document steps below.

This guide describes the code on `master`. It does not add a second game or change import selection.

## The interface

`src/Import/TcgCard/Loader/CardLoaderInterface.php` declares:

```php
public function load(?string $source = null, array $options = []): iterable;
public function supports(string $format): bool;
```

`$source` is the real path of one JSON file. `$options` currently contains `language`, supplied by
`App\Import\TcgCard\Service\TcgCardImportService` from the `--language` option of
`app:load-tcg-cards`. A loader that uses the same JSON reader can inject
`App\Import\TcgCard\Reader\JsonFileReader`; its `read()` method returns the decoded list and rejects malformed or
non-list JSON.

The iterable should contain `App\Shared\TcgCard\Document\TcgCard` instances. Those documents are what the existing
vectorization and matching code understands. Import creates them without an embedding; the separate
`ai:store:vectorize` command fills `embeddingVector` later.

`supports()` is a format predicate, for example the existing loader returns true only for `weiss-schwarz`. It is
important for a future multi-loader resolver, but **the current command and import service do not call it**.

## What `load()` must create

Use the repositories and entities under `src/Shared/TcgCard/` rather than introducing a parallel card model.

1. **Game** — call `TcgGameRepository::createOrGet()` with the game name, the language from `$options`, and a logo
   URL (the Weiss Schwarz loader passes an empty string). The game is scoped by both name and language.
2. **Set** — call `TcgSetRepository::createOrGet()` with that game and the set name and code from the source row. The
   set is scoped to its game. The first imported card can also become `previewImage` when the set has none.
3. **PostgreSQL card entity** — create `App\Shared\TcgCard\Entity\TcgCard` with at least:
   - `name`;
   - `CardNumber` from the source card code;
   - `Rarity`;
   - `image`;
   - the original row in `sourceData`.

   Setting both card number and rarity recomputes `FindId` as `<card number> <rarity>` through
   `FindId::fromCardNumberAndRarity()`. Check whether the card already exists before creating it and adding it to the
   set. The reference loader uses `TcgCardRepositoryInterface::findOneBy()` with `cardNumber` and `rarity`, then
   `TcgSet::hasCardWithFindId()` and `TcgSet::addCard()` for the set relation.
4. **MongoDB search document** — create `App\Shared\TcgCard\Document\TcgCard` with the same `findId`, a concise
   `summary`, and the card image URL list. In the reference implementation `summary` joins name, card code, and rarity
   with `. `. Persist it only when the document repository has no document with that `findId`. Leave
   `embeddingVector` null.
5. **Return and flush** — return the documents produced by the rows. `TcgCardImportService::import()` flushes and
   clears both entity managers after iteration, so the loader does not need to flush every row. The reference loader
   does flush while establishing a new card/set relation; preserve that behavior if you copy its relation handling.

Rows that cannot produce the required identity fields should be skipped explicitly. The Weiss Schwarz loader, for
example, skips rows without a string `rarity`, and skipped rows are not included in the successful import count.

### Identity caveat for a second game

The current PostgreSQL unique constraint on `tcg_card` is `(card_number, rarity)`, and the duplicate lookup above does
not include the game. MongoDB `findId` is also unique. If two games can reuse the same card number and rarity, a second
loader needs a follow-up design and migration to scope those identities by game (or otherwise make `findId` globally
unique). Do not assume the existing Weiss Schwarz identifiers are safe to reuse across games.

## How loader wiring works today

`config/services.yaml` autowires every class in `src/`. There is no explicit alias for
`App\Import\TcgCard\Loader\CardLoaderInterface`:

```yaml
App\:
    resource: '../src/'
```

`TcgCardImportService` has one constructor parameter of type `CardLoaderInterface`. Today
`TcgCardWeissSchwarzLoader` is the only implementation, so Symfony can autowire that parameter directly.

**Adding a second implementation without changing the service will make the single-interface injection ambiguous.**
To support two games, make selection explicit as part of the same feature:

1. Tag each implementation in `config/services.yaml` (for example with a shared `app.tcg_card.loader` tag), or register
   a service locator keyed by format.
2. Change `TcgCardImportService` to receive the tagged loaders or a resolver and select one with `supports($format)`.
3. Add the format to the import input. That can be a new `--format` option on `app:load-tcg-cards`, or a documented
   root-to-format mapping, and pass it through `TcgCardImportService::import()` to the resolver. Keep the existing
   Weiss Schwarz Make targets working by supplying their current format explicitly or by defaulting them.
4. Decide and test the behavior for an unknown format and for a format claimed by zero or multiple loaders.

Merely adding another class, or merely implementing `supports()`, does not make the command choose it.

## Test with invented data

Use `tests/Functional/Console/LoadTcgCardsCommandTest.php` as the model. It boots the real kernel, writes temporary
JSON, and uses the test PostgreSQL and MongoDB databases. Its rows use the synthetic language `xx`, set code `TS1`, and
invented names, and its cleanup removes those rows afterwards.

For a new loader, add focused coverage with similarly invented rows and assert:

- game name and language;
- set name, code, game relation, and preview behavior;
- card name, number, rarity, source data, and set relation;
- the exact `FindId` and matching MongoDB `findId`/`summary`/image URLs;
- repeat imports do not duplicate cards, set relations, or documents;
- malformed or incomplete rows are skipped or fail in the documented way;
- `embeddingVector` remains absent until vectorization.

A minimal synthetic source row is:

```json
[
  {
    "name": "Sample Explorer",
    "code": "TS1/001",
    "rarity": "C",
    "expansion": "Sample Set One",
    "set": "TS1",
    "image": "/demo/images/sample-a.png"
  }
]
```

Run the focused functional test first, then the project suite:

```bash
make test c='tests/Functional/Console/LoadTcgCardsCommandTest.php'
make test c='--testsuite="Project Test Suite"'
```

## Card data and artwork

Do not commit real card names, rules text, images, or artwork. Use invented cards and synthetic image paths in source
examples, tests, pull requests, and screenshots, as required by `CONTRIBUTING.md`. The repository contains no card
data or artwork; importing those files from a separate local directory is an operator step, not something to add to
Git.
