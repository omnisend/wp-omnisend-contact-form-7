# Omnisend for Contact Form 7 Add-On

WordPress add-on plugin that connects Contact Form 7 submissions to [Omnisend](https://www.omnisend.com/) so form contacts can be synced for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-contact-form-7/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [Contact Form 7](https://wordpress.org/plugins/contact-form-7/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Integration Overview

- Implements `WPCF7_Service` and registers it with `WPCF7_Integration` (`add_service`)
- Actions used:
  - `wpcf7_init`: Register the Omnisend service on plugin init
  - `wpcf7_submit`: Process form submission and send contact data to Omnisend
  - `wpcf7_save_contact_form`: Persist Omnisend form settings
- Filters used:
  - `wpcf7_editor_panels`: Add the Omnisend configuration panel to the form editor
  - `wpcf7_pre_construct_contact_form_properties`: Register Omnisend form properties

## Repository Structure

- `omnisend-for-contact-form-7/`: Distributable plugin source
  - `class-wpcf7-omnisend-bootstrap.php`: Plugin bootstrap entrypoint
  - `module/`: Service registration, form metadata, settings UI, and submission handling
  - `styles/`, `fonts/`, `img/`: Admin assets
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `.phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-contact-form-7
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-contact-form-7
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-contact-form-7/readme.txt` for details.
