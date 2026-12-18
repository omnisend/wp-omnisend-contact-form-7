# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating Contact Form 7 with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-contact-form-7/`: Distributable WordPress plugin directory
  - `class-wpcf7-omnisend-bootstrap.php`: Plugin header and bootstrap
  - `module/`: Core integration (`class-wpcf7-omnisend.php`, `class-wpcf7-omnisend-service.php`, `class-wpcf7-omnisend-form-meta-data.php`, `form-settings.php`)
  - `styles/`, `fonts/`, `img/`: Admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `.phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-contact-form-7`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-contact-form-7`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and Contact Form 7 (`WPCF7_*`) so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
