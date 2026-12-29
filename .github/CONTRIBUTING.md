# Contributing

Contributions are welcome and will be fully credited.

## Proposals and bug reports

Issues are disabled on this repository, so proposals and fixes go through pull requests.

For a change that touches the public API, the schema or default behaviour, open a **draft pull request** before writing the full implementation. Describe:

- The problem it solves.
- The proposed API, schema or default change.
- Any upgrade impact.

For a bug, open a pull request with a failing test that reproduces it, and the fix if you have one.

Never report a security vulnerability in a pull request. Follow the [security policy](SECURITY.md) instead.

## Pull Requests

- **[PSR-12 Coding Standard](https://www.php-fig.org/psr/psr-12/)** - The easiest way to apply the conventions is to run `vendor/bin/pint`.
- **Add tests** - Your patch won't be accepted if it doesn't have tests.
- **Document any change in behaviour** - Make sure the `README.md` is kept up-to-date.
- **One pull request per feature** - If you want to do more than one thing, send multiple pull requests.

## Branch Strategy

| Branch | Filament | Package Version |
|--------|----------|-----------------|
| `1.x`  | ^3.0     | ^1.0            |
| `2.x`  | ^4.0     | ^2.0            |
| `3.x`  | ^5.0     | ^3.0            |

Please send your pull request to the correct branch based on the Filament version you are targeting.

## Running Tests

```bash
composer install
vendor/bin/pest
```
