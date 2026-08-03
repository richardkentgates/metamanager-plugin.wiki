# Contributing

Metamanager is open source under GPL v3. Contributions of all kinds are welcome.

---

## Branch Structure

| Branch | Purpose |
|--------|---------|
| `dev` | All development. CI runs lint + version bump. Direct pushes allowed. |
| `test` | Pre-release. Builds zip, deploys to apt server. Protected — PRs required from `dev`. |
| `main` | Stable, tagged releases. Protected — PRs required from `test`. Each merge gets a semver tag. |

---

## Promotion Flow

1. **dev → test:** Open a PR from `dev` to `test`. CI runs lint. Review + merge.
2. **test → main:** Open a PR from `test` to `main`. CI builds zip + deploys. Review + merge.
3. On merge to `main`: a semver tag is created and the zip is deployed to the apt repository.

---

## Local Development

### Prerequisites

- PHP 8.0+
- WordPress installation
- Composer (for dev dependencies)
- PHPStan (for static analysis)

### Setup

```bash
# Clone the plugin
git clone https://github.com/richardkentgates/metamanager-plugin.git

# Install dev dependencies
composer install

# Run PHPStan
vendor/bin/phpstan analyse

# Run tests
vendor/bin/phpunit
```

---

## Pull Requests

- All PRs must pass PHPStan level 5.
- Follow the existing code style: WordPress coding standards, tabs for indentation, spaces around operators.
- Add a CHANGELOG entry in the appropriate version section.

---

## CI Pipeline

| Trigger | What runs |
|---------|-----------|
| Push to `dev` | PHP lint + PHPStan + version bump |
| Push to `test` | Build zip + deploy to apt server |
| Push to `main` | Build zip + create tag + GitHub release + deploy to apt server |

---

## Links

- [GitHub repository](https://github.com/richardkentgates/metamanager-plugin)
- [Server repository](https://github.com/richardkentgates/metamanager)
- [Issue tracker](https://github.com/richardkentgates/metamanager-plugin/issues)
- [Sponsor](https://github.com/sponsors/richardkentgates)
