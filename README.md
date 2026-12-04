# OzSuite - Laravel Rust packages

Open-source packages for [Laravel Rust](https://laravel.com/rust), maintained by Özkan Özcan.

Every package has a framework-independent core and a thin `laravel` feature (on by default) that plugs into
Laravel Rust: a service provider, a config section read from `.env`, and notification channels, mail
transports, commands, rules or middleware where they fit.

> Laravel Rust is in beta (0.x). These packages follow its releases and may change before 1.0.

OzSuite packages are community packages, not official Laravel packages, and are not affiliated with or endorsed by Laravel.

## Notifications and messaging

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-telegram](https://github.com/ozkanozcan/laravel-telegram-rust) | Telegram Bot notification channel | [![crates.io](https://img.shields.io/crates/v/laravel-telegram.svg)](https://crates.io/crates/laravel-telegram) | [ozkanozcan/laravel-telegram](https://github.com/ozkanozcan/laravel-telegram) |
| [laravel-whatsapp](https://github.com/ozkanozcan/laravel-whatsapp-rust) | WhatsApp Business Cloud API notification channel | [![crates.io](https://img.shields.io/crates/v/laravel-whatsapp.svg)](https://crates.io/crates/laravel-whatsapp) | [ozkanozcan/laravel-whatsapp](https://github.com/ozkanozcan/laravel-whatsapp) |
| [laravel-twilio](https://github.com/ozkanozcan/laravel-twilio-rust) | Twilio SMS, MMS, WhatsApp and voice notifications | [![crates.io](https://img.shields.io/crates/v/laravel-twilio.svg)](https://crates.io/crates/laravel-twilio) | [laravel-notification-channels/twilio](https://github.com/laravel-notification-channels/twilio) |
| [laravel-netgsm](https://github.com/ozkanozcan/laravel-netgsm-rust) | NetGSM SMS notifications (Turkey) | [![crates.io](https://img.shields.io/crates/v/laravel-netgsm.svg)](https://crates.io/crates/laravel-netgsm) | - |
| [laravel-iletimerkezi](https://github.com/ozkanozcan/laravel-iletimerkezi-rust) | İleti Merkezi SMS notifications (Turkey) | [![crates.io](https://img.shields.io/crates/v/laravel-iletimerkezi.svg)](https://crates.io/crates/laravel-iletimerkezi) | - |
| [laravel-mutlucell](https://github.com/ozkanozcan/laravel-mutlucell-rust) | Mutlucell SMS notifications (Turkey) | [![crates.io](https://img.shields.io/crates/v/laravel-mutlucell.svg)](https://crates.io/crates/laravel-mutlucell) | [ardakilic/mutlucell](https://github.com/ardakilic/mutlucell) |

## Mail drivers

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-mailgun](https://github.com/ozkanozcan/laravel-mailgun-rust) | Mailgun mail transport | [![crates.io](https://img.shields.io/crates/v/laravel-mailgun.svg)](https://crates.io/crates/laravel-mailgun) | [symfony/mailgun-mailer](https://github.com/symfony/mailgun-mailer) |
| [laravel-postmark](https://github.com/ozkanozcan/laravel-postmark-rust) | Postmark mail transport | [![crates.io](https://img.shields.io/crates/v/laravel-postmark.svg)](https://crates.io/crates/laravel-postmark) | [symfony/postmark-mailer](https://github.com/symfony/postmark-mailer) |
| [laravel-sendgrid](https://github.com/ozkanozcan/laravel-sendgrid-rust) | SendGrid mail transport | [![crates.io](https://img.shields.io/crates/v/laravel-sendgrid.svg)](https://crates.io/crates/laravel-sendgrid) | [s-ichikawa/laravel-sendgrid-driver](https://github.com/s-ichikawa/laravel-sendgrid-driver) |

## Routing, SEO and models

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-404to301](https://github.com/ozkanozcan/laravel-404to301-rust) | Redirect 404s with 301s and log missing URLs | [![crates.io](https://img.shields.io/crates/v/laravel-404to301.svg)](https://crates.io/crates/laravel-404to301) | [ozkanozcan/Laravel404To301](https://github.com/ozkanozcan/Laravel404To301) |
| [laravel-breadcrumbs](https://github.com/ozkanozcan/laravel-breadcrumbs-rust) | Breadcrumbs with HTML and JSON-LD output | [![crates.io](https://img.shields.io/crates/v/laravel-breadcrumbs.svg)](https://crates.io/crates/laravel-breadcrumbs) | [diglactic/laravel-breadcrumbs](https://github.com/diglactic/laravel-breadcrumbs) |
| [laravel-slug](https://github.com/ozkanozcan/laravel-slug-rust) | URL slugs for models, Spatie-style options, Turkish-aware | [![crates.io](https://img.shields.io/crates/v/laravel-slug.svg)](https://crates.io/crates/laravel-slug) | [spatie/laravel-sluggable](https://github.com/spatie/laravel-sluggable) |
| [laravel-sqids](https://github.com/ozkanozcan/laravel-sqids-rust) | Short, unique ids with Sqids | [![crates.io](https://img.shields.io/crates/v/laravel-sqids.svg)](https://crates.io/crates/laravel-sqids) | [vinkla/laravel-hashids](https://github.com/vinkla/laravel-hashids) |
| [laravel-hashids](https://github.com/ozkanozcan/laravel-hashids-rust) | Hashids, compatible with ids from PHP vinkla/hashids | [![crates.io](https://img.shields.io/crates/v/laravel-hashids.svg)](https://crates.io/crates/laravel-hashids) | [vinkla/laravel-hashids](https://github.com/vinkla/laravel-hashids) |

## Location data

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-world](https://github.com/ozkanozcan/laravel-world-rust) | Countries, states and cities with localized names (GeoNames, CLDR) | [![crates.io](https://img.shields.io/crates/v/laravel-world.svg)](https://crates.io/crates/laravel-world) | [nnjeim/world](https://github.com/nnjeim/world), [rinvex/countries](https://github.com/rinvex/countries) |
| [laravel-turkiye](https://github.com/ozkanozcan/laravel-turkiye-rust) | Turkish provinces, districts, neighbourhoods and postal codes | [![crates.io](https://img.shields.io/crates/v/laravel-turkiye.svg)](https://crates.io/crates/laravel-turkiye) | - |
| [laravel-turkiye-kargo](https://github.com/ozkanozcan/laravel-turkiye-kargo-rust) | Turkish cargo carriers: tracking links, unified status model, driver framework | [![crates.io](https://img.shields.io/crates/v/laravel-turkiye-kargo.svg)](https://crates.io/crates/laravel-turkiye-kargo) | [teknomavi/kargo](https://github.com/teknomavi/kargo) |

## Validation, tax and finance

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-paypal-rest](https://github.com/ozkanozcan/laravel-paypal-rest-rust) | PayPal REST API: orders, payments, subscriptions, invoices, payouts, webhooks | [![crates.io](https://img.shields.io/crates/v/laravel-paypal-rest.svg)](https://crates.io/crates/laravel-paypal-rest) | [srmklive/paypal](https://github.com/srmklive/paypal) |
| [laravel-mollie](https://github.com/ozkanozcan/laravel-mollie-rust) | Mollie payments, webhooks and Connect | [![crates.io](https://img.shields.io/crates/v/laravel-mollie.svg)](https://crates.io/crates/laravel-mollie) | [mollie/laravel-mollie](https://github.com/mollie/laravel-mollie) |
| [laravel-paytr](https://github.com/ozkanozcan/laravel-paytr-rust) | PayTR payments: iFrame checkout, verified callbacks, refunds, status | [![crates.io](https://img.shields.io/crates/v/laravel-paytr.svg)](https://crates.io/crates/laravel-paytr) | [gizemsever/laravel-paytr](https://github.com/gizemsever/laravel-paytr) |
| [laravel-vat](https://github.com/ozkanozcan/laravel-vat-rust) | EU, UK, CH and NO VAT numbers (offline and VIES/HMRC) and VAT rates | [![crates.io](https://img.shields.io/crates/v/laravel-vat.svg)](https://crates.io/crates/laravel-vat) | [mpociot/vat-calculator](https://github.com/mpociot/vat-calculator), [ibericode/vat](https://github.com/ibericode/vat) |
| [laravel-iban](https://github.com/ozkanozcan/laravel-iban-rust) | IBAN and BIC validation and formatting | [![crates.io](https://img.shields.io/crates/v/laravel-iban.svg)](https://crates.io/crates/laravel-iban) | [globalcitizen/php-iban](https://github.com/globalcitizen/php-iban) |
| [laravel-national-ids](https://github.com/ozkanozcan/laravel-national-ids-rust) | National ID and tax ID validation for 25+ countries | [![crates.io](https://img.shields.io/crates/v/laravel-national-ids.svg)](https://crates.io/crates/laravel-national-ids) | [laravellegends/pt-br-validator](https://github.com/laravellegends/pt-br-validator) |
| [laravel-postcodes](https://github.com/ozkanozcan/laravel-postcodes-rust) | Postal code validation for every country, optional GeoNames lookup | [![crates.io](https://img.shields.io/crates/v/laravel-postcodes.svg)](https://crates.io/crates/laravel-postcodes) | [axlon/laravel-postal-code-validation](https://github.com/axlon/laravel-postal-code-validation) |
| [laravel-holidays](https://github.com/ozkanozcan/laravel-holidays-rust) | Public holidays and business days for 25+ countries | [![crates.io](https://img.shields.io/crates/v/laravel-holidays.svg)](https://crates.io/crates/laravel-holidays) | [azuyalabs/yasumi](https://github.com/azuyalabs/yasumi), [spatie/holidays](https://github.com/spatie/holidays) |

## Database and developer tools

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-model-filter](https://github.com/ozkanozcan/laravel-model-filter-rust) | Filter models from request input with ModelFilter types | [![crates.io](https://img.shields.io/crates/v/laravel-model-filter.svg)](https://crates.io/crates/laravel-model-filter) | [tucker-eric/eloquentfilter](https://github.com/tucker-eric/eloquentfilter) |
| [laravel-column-sortable](https://github.com/ozkanozcan/laravel-column-sortable-rust) | Sortable columns with link helpers | [![crates.io](https://img.shields.io/crates/v/laravel-column-sortable.svg)](https://crates.io/crates/laravel-column-sortable) | [kyslik/column-sortable](https://github.com/kyslik/column-sortable) |
| [laravel-revisionable](https://github.com/ozkanozcan/laravel-revisionable-rust) | Revision history for model changes | [![crates.io](https://img.shields.io/crates/v/laravel-revisionable.svg)](https://crates.io/crates/laravel-revisionable) | [venturecraft/revisionable](https://github.com/venturecraft/revisionable) |
| [laravel-query-cache](https://github.com/ozkanozcan/laravel-query-cache-rust) | Cache query results with tags and automatic flush | [![crates.io](https://img.shields.io/crates/v/laravel-query-cache.svg)](https://crates.io/crates/laravel-query-cache) | [rennokki/laravel-eloquent-query-cache](https://github.com/rennokki/laravel-eloquent-query-cache) |
| [laravel-trend](https://github.com/ozkanozcan/laravel-trend-rust) | Count, sum and average per period with empty periods filled, for charts | [![crates.io](https://img.shields.io/crates/v/laravel-trend.svg)](https://crates.io/crates/laravel-trend) | [flowframe/laravel-trend](https://github.com/flowframe/laravel-trend) |
| [laravel-seed-generator](https://github.com/ozkanozcan/laravel-seed-generator-rust) | Generate seeders from existing table data | [![crates.io](https://img.shields.io/crates/v/laravel-seed-generator.svg)](https://crates.io/crates/laravel-seed-generator) | [orangehill/iseed](https://github.com/orangehill/iseed) |
| [laravel-migration-generator](https://github.com/ozkanozcan/laravel-migration-generator-rust) | Generate migrations from an existing database | [![crates.io](https://img.shields.io/crates/v/laravel-migration-generator.svg)](https://crates.io/crates/laravel-migration-generator) | [kitloong/laravel-migrations-generator](https://github.com/kitloong/laravel-migrations-generator) |
| [laravel-lighthouse](https://github.com/ozkanozcan/laravel-lighthouse-rust) | SDL-first GraphQL server with model directives | [![crates.io](https://img.shields.io/crates/v/laravel-lighthouse.svg)](https://crates.io/crates/laravel-lighthouse) | [nuwave/lighthouse](https://github.com/nuwave/lighthouse) |

## Security and utilities

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-google2fa](https://github.com/ozkanozcan/laravel-google2fa-rust) | TOTP two-factor authentication with OTP middleware | [![crates.io](https://img.shields.io/crates/v/laravel-google2fa.svg)](https://crates.io/crates/laravel-google2fa) | [pragmarx/google2fa-laravel](https://github.com/pragmarx/google2fa-laravel) |
| [laravel-laratrust](https://github.com/ozkanozcan/laravel-laratrust-rust) | Roles, permissions and teams | [![crates.io](https://img.shields.io/crates/v/laravel-laratrust.svg)](https://crates.io/crates/laravel-laratrust) | [santigarcor/laratrust](https://github.com/santigarcor/laratrust) |
| [laravel-bouncer](https://github.com/ozkanozcan/laravel-bouncer-rust) | Abilities and roles with a fluent API | [![crates.io](https://img.shields.io/crates/v/laravel-bouncer.svg)](https://crates.io/crates/laravel-bouncer) | [silber/bouncer](https://github.com/silber/bouncer) |
| [laravel-cloudflare](https://github.com/ozkanozcan/laravel-cloudflare-rust) | Cloudflare IP ranges as trusted proxies, real client IP | [![crates.io](https://img.shields.io/crates/v/laravel-cloudflare.svg)](https://crates.io/crates/laravel-cloudflare) | [monicahq/laravel-cloudflare](https://github.com/monicahq/laravel-cloudflare) |
| [laravel-browser-detect](https://github.com/ozkanozcan/laravel-browser-detect-rust) | Browser, platform and device detection | [![crates.io](https://img.shields.io/crates/v/laravel-browser-detect.svg)](https://crates.io/crates/laravel-browser-detect) | [hisorange/browser-detect](https://github.com/hisorange/browser-detect) |
| [laravel-initials-avatar](https://github.com/ozkanozcan/laravel-initials-avatar-rust) | Initials avatars as PNG and SVG | [![crates.io](https://img.shields.io/crates/v/laravel-initials-avatar.svg)](https://crates.io/crates/laravel-initials-avatar) | [laravolt/avatar](https://github.com/laravolt/avatar) |
| [laravel-geocoder](https://github.com/ozkanozcan/laravel-geocoder-rust) | Geocoding with chained providers and cache | [![crates.io](https://img.shields.io/crates/v/laravel-geocoder.svg)](https://crates.io/crates/laravel-geocoder) | [toin0u/geocoder-laravel](https://github.com/toin0u/geocoder-laravel) |
| [laravel-openai](https://github.com/ozkanozcan/laravel-openai-rust) | OpenAI API client with streaming and a test fake | [![crates.io](https://img.shields.io/crates/v/laravel-openai.svg)](https://crates.io/crates/laravel-openai) | [openai-php/laravel](https://github.com/openai-php/laravel) |
| [laravel-purifier](https://github.com/ozkanozcan/laravel-purifier-rust) | HTML sanitizing with named profiles | [![crates.io](https://img.shields.io/crates/v/laravel-purifier.svg)](https://crates.io/crates/laravel-purifier) | [mews/purifier](https://github.com/mews/purifier) |
| [laravel-captcha](https://github.com/ozkanozcan/laravel-captcha-rust) | Image captcha, reCAPTCHA v2/v3, Cloudflare Turnstile and hCaptcha | [![crates.io](https://img.shields.io/crates/v/laravel-captcha.svg)](https://crates.io/crates/laravel-captcha) | [mews/captcha](https://github.com/mews/captcha), [anhskohbo/no-captcha](https://github.com/anhskohbo/no-captcha) |
| [laravel-geoip](https://github.com/ozkanozcan/laravel-geoip-rust) | IP geolocation with MaxMind, ipinfo and ip-api | [![crates.io](https://img.shields.io/crates/v/laravel-geoip.svg)](https://crates.io/crates/laravel-geoip) | [torann/geoip](https://github.com/torann/geoip), [stevebauman/location](https://github.com/stevebauman/location) |
| [laravel-qrcode](https://github.com/ozkanozcan/laravel-qrcode-rust) | QR codes as SVG or PNG | [![crates.io](https://img.shields.io/crates/v/laravel-qrcode.svg)](https://crates.io/crates/laravel-qrcode) | [simplesoftwareio/simple-qrcode](https://github.com/simplesoftwareio/simple-qrcode) |
| [laravel-barcode](https://github.com/ozkanozcan/laravel-barcode-rust) | 1D and 2D barcodes: Code 128, EAN, UPC, PDF417, DataMatrix and more | [![crates.io](https://img.shields.io/crates/v/laravel-barcode.svg)](https://crates.io/crates/laravel-barcode) | [milon/barcode](https://github.com/milon/barcode) |

## Demo

See every package working together in one app: [ozkanozcan/ozsuite-rust-demo](https://github.com/ozkanozcan/ozsuite-rust-demo).

## Install

```bash
cargo add laravel-telegram
```

Then register the package's service provider in your application. Each README has the details.

## Support and custom work

This package is built and maintained by [Özkan Özcan](https://ozkanozcan.com). See it running in the
[live demo](https://rustdemo.ozkanozcan.com).

Need a fix sooner, a custom feature, a port of another Laravel package, or a project moved to Laravel Rust?
[Hire me](https://ozkanozcan.com/laravel-rust/?utm_source=github&utm_medium=readme&utm_campaign=laravel-rust-packages): I reply within one working day.

## License

All packages are MIT licensed.
