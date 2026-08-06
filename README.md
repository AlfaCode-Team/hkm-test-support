# hkm-test-support

Shared PHPUnit test doubles for HKM Kernel plugins.

## Why this exists

When the plugins were split out of the kernel monorepo, several test suites
turned out to share fakes across plugin boundaries — Auth and OAuth2 use the
User suite's `FakeHasher`, Session uses Auth's `FakeSession`, and so on.

Composer's `autoload-dev` is **not transitive**: dev-requiring a sibling plugin
does not make its `tests/` visible. Those fakes therefore need a home of their
own, dev-required by anyone that needs them.

## Namespaces

Deliberately unchanged from the monorepo layout (`Tests\Unit\Plugins\…`), so no
consuming test needed editing when the fakes moved here. They are exported via
`autoload` rather than `autoload-dev` — otherwise they would be invisible to the
very packages that dev-require this one.

## Install

```bash
composer require --dev alfacode-team/hkm-test-support
```

## License

MIT
