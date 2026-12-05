# Contributing

Thanks for your interest in TCG Scanner. Bug reports, fixes and small improvements are welcome. For larger changes,
please open an issue first so we can agree on the direction before you invest time.

## Getting started

Docker and `make` are the only host dependencies.

```bash
make start     # build the images and frontend assets, start the stack
make help      # list every target
```

See the [README](README.md) for configuration and for importing card data. To add support for another card game's JSON
format, read [docs/loaders.md](docs/loaders.md) for the loader contract, persistence steps, and current single-loader
wiring limitation.

## Before you open a pull request

Run the same checks as CI:

```bash
make quality                                    # ECS, PHPStan (level max), Rector dry-run, translation lint
make test c='--testsuite="Project Test Suite"'  # unit, functional and integration tests
APP_ENV=test make up && make test c='--testsuite=E2E'; make up   # browser tests, then back to the dev environment
```

`make test` starts the Selenium browser (Compose profile `e2e`, not part of a plain `make up`) and creates and
migrates the test database itself. The browser tests need the `php` container in the test
environment, because the browser and the tests share one database. A plain `make test` runs both suites and only
passes in that state.

- Add or update tests for behaviour you change. Security fixes need a test that fails without the fix.
- Mutation testing (`make infection`, slow) runs nightly in CI; run it locally when you change code that is covered by
  unit tests. Tests that touch the card collection in MongoDB must leave its search index queryable (see
  `.claude/testing.md`).
- Keep pull requests focused: one topic per pull request.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages
  (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, `build:`).
- Do not commit secrets. Local settings belong in `.env.local`, which is ignored by Git.

## Code conventions

The details live in [`.claude/coding-php.md`](.claude/coding-php.md) and [`.claude/testing.md`](.claude/testing.md);
both say which rules the tools enforce and which are guidelines. The short version:

- `declare(strict_types=1)` in every PHP file; `final readonly class` by default.
- `DateTimeImmutable` only, all timestamps in UTC.
- No `empty()`, no `dump()`/`dd()`, no `ignoreErrors` in `phpstan.neon`.
- Code is organised by domain (`src/TcgCardMatching/`, `src/Import/`, `src/User/`, `src/Shared/`), not by framework
  layer.
- Prefer an existing Symfony or Doctrine component, and its interface, over a custom implementation.

## Texts and languages

Everything a person reads in the browser goes through Symfony Translation; the catalogues are in `translations/`, one
file per domain and language (`messages+intl-icu.en.yaml`, `messages+intl-icu.de.yaml`, `validators.*.yaml`,
`security.*.yaml`). English is the default and the fallback.

- Add a text: choose a key in lower case with dots, by page (`collection.filter.rarity`, never an English sentence),
  put it in **both** `messages+intl-icu.*.yaml` files, and use it with `{{ 'collection.filter.rarity'|trans }}` in a
  template or `$translator->trans('...')` in PHP. A text with a number or a plural uses the ICU format
  (`{count, plural, one {# card} other {# cards}}`). Texts of the scan page's script are in `scan.js.*`: the template
  hands them to the Stimulus controller (`messages` value) and the script asks for them by their short key.
- Do not write text into a template: `NoHardCodedTextTest` fails on it. Constraint messages of our own go to the
  `validators` domain and are keys (`password.blank`), not sentences.
- Not translated: console commands, logs, CSV column names and file format, machine-readable API fields and error
  codes, route names, `data-*` hooks, documentation.
- Add a language: add the code to `enabled_locales` in `config/packages/framework.yaml`, copy the catalogues to the
  new code (all domains), add `language.name.<code>` and the button in `templates/shared/_language_switch.html.twig`,
  and add the language to the German/English assertions of `tests/Functional/Locale`.
- `make lint-translations` (part of `make quality`) checks the files; `TranslationCatalogueTest` checks that every
  language has the same keys and the same parameters and that no key is unused or missing.

## Card data and artwork

This repository contains no card data and no card artwork, and it should stay that way. Card names, texts and images
belong to their publishers. Please do not add them to pull requests, issues, tests or screenshots. Tests and the demo
use invented cards only.

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By taking part you agree to it.

## Security issues

Please report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Licence

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
