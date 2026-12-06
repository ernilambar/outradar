# Contributing

## Requirements

- Node.js 24 and pnpm 12 (enable via `corepack enable`)
- PHP 7.4 or newer and Composer
- Git

## Setup

```bash
pnpm install
composer install
```

## Development

PHP source lives in `app/` (PSR-4: `Nilambar\OutRadar\`). JavaScript and CSS live in `src/` and are built by Vite into `build/`.

```bash
pnpm run build          # Build JS/CSS assets
pnpm run format         # Format all files with Prettier
composer run format     # Fix PHP with PHPCBF
composer run lint       # PHP syntax check + PHPCS
composer run pot        # Regenerate languages/outradar.pot
composer run po         # Update .po files from the template
composer run mo         # Compile .mo files
pnpm run deploy         # Build production package (deploy/outradar + zip)
```

Run `composer run lint` and `pnpm run build` before opening a pull request.

## Pull requests

- Branch from `main` and open the pull request against `main`.
- Keep changes scoped; avoid unrelated refactors.
- Use plain imperative commit subjects starting with a capitalized verb, for example `Add settings panel`. Do not use conventional prefixes such as `feat:` or `fix:`.

## Coding standards

- PHP follows WordPress Coding Standards with the project's `phpcs.xml` ruleset.
- JavaScript, CSS, and Markdown use Prettier with `@wordpress/prettier-config`; do not add a custom Prettier config.
- Escape all output, sanitize all input, use nonces for admin/AJAX actions, and use `$wpdb->prepare()` for custom queries.
- All user-facing strings use the `outradar` text domain.
- Every PHP file must start with the `ABSPATH` guard.

## Release

For maintainers only. Releases are published by GitHub Actions; do not deploy from a local machine.

1. Add the release notes at the top of the `== Changelog ==` section in `readme.txt`:

    ```
    = 1.0.3 - 12 Dec 2026 =
    * Change one
    * Change two
    ```

2. Bump the version in `package.json` from `main`, then run `pnpm run version` to sync the versioned files:

    ```bash
    pnpm pkg set version=1.0.3
    pnpm run version
    ```

    `pnpm run version` copies the `package.json` version into the `Version` header and `OUTRADAR_VERSION` in `outradar.php`, and the `Stable tag` in `readme.txt`. It does not change `package.json` itself.

3. Commit, tag, and push the branch and the tag:

    ```bash
    git add package.json outradar.php readme.txt
    git commit -m "v1.0.3"
    git tag -a v1.0.3 -m "Tagging v1.0.3"
    git push
    git push origin v1.0.3
    ```

    A plain `git push` does not push tags. Pushing the tag explicitly works for annotated and lightweight tags; annotated tags (`-a`) are preferred because they store the tagger, date, and message.

4. Wait for the tag workflows:

    - `deploy.yml` builds the package with packtor (`deploy/outradar`) and deploys it to the WordPress.org SVN repository. It fails before deploying if the tag does not match the `package.json` version and the readme `Stable tag`.
    - `release.yml` builds the same package and creates the GitHub release from the changelog entry, attaching `deploy/outradar.zip`. The body is the changelog entry for the version plus a `**Full Changelog**` compare link.

5. Verify the WordPress.org plugin page and the GitHub release.

Required repository secrets for publishing:

- `SVN_USERNAME` — WordPress.org SVN username
- `SVN_PASSWORD` — WordPress.org SVN password

`GITHUB_TOKEN` is provided automatically.

### Updating the readme or assets between releases

Push changes to `readme.txt` or `.wordpress-org/` directly to `main`. The `assets.yml` workflow syncs only those files to SVN `trunk` and `assets`; it skips tagged release commits because `deploy.yml` publishes the release. Tags must use the `v` prefix (`v*`) and point at the release commit pushed to `main`.
