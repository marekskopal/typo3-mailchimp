# Changelog

All notable changes to `ms_mailchimp` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-13

### Added

- `settings.serverPrefix` TypoScript constant and setting for the Mailchimp data center (e.g. `us14`), documented in the README.
- Extension icon (`Resources/Public/Icons/Extension.svg`).
- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Mailchimp - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages` in place of the deprecated `ext_emconf.php`.
- GitHub Actions CI workflow aligned with `typo3-mcp-server`: PHPStan on PHP 8.3/8.4 against both TYPO3 13 and 14, a `composer audit` job that fails on any published advisory against a resolved dependency, and PHPCS.
- `.gitattributes` that normalises line endings and excludes development files from distribution archives.

### Changed

- Development dependencies updated (PHPStan ^2.4, PHPUnit ^12.5, slevomat/coding-standard ^8.32, shipmonk/phpstan-rules ^4.4 and related PHPStan extensions).

### Fixed

- The Mailchimp server prefix is taken from the `serverPrefix` setting; when it is empty, it falls back to the part of the API key after the last dash. Previously the last three characters of the API key were used, which broke data centers such as `us14`.

### Security

- Minimum TYPO3 version raised from 13.4.24 / 14.1.0 to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories.

## [1.0.0] - 2026-01-26

Initial release.

### Added

- **Mailchimp Subscription** content element (`SubscriptionController`) with an email subscription form that is submitted via AJAX to a JSON page type (`typeNum = 4812396`) and shows a success or error message inline.
- `MailchimpClient` that adds the address to a Mailchimp audience through the Mailchimp Marketing API v3 (`lists/{listId}/members`), recognises addresses that are already subscribed, and logs API errors.
- Server-side validation of empty and invalid email addresses.
- Site Set / static TypoScript template **Mailchimp** (`Configuration/Sets/MsMailchimp`) with the `settings.apiKey` and `settings.listId` constants and the template, partial and layout root paths; the set includes the extension's CSS and JavaScript.
- Basic stylesheet with `.msmailchimp-*` CSS classes for overriding the look of the form and messages.
- Language labels for the form and all response messages in English, German and Czech.

### Requirements

- PHP 8.3 or newer.
- TYPO3 13.4.24+ or 14.1+.

[1.0.1]: https://github.com/marekskopal/typo3-mailchimp/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-mailchimp/releases/tag/v1.0.0
