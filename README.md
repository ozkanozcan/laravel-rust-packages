# OzSuite - Laravel Rust packages

Open-source packages for [Laravel Rust](https://laravel.com/rust), maintained by Özkan Özcan.

Every package has a framework-independent core and a thin `laravel` feature (on by default) that plugs into
Laravel Rust: a service provider, a config section read from `.env`, and notification channels, mail
transports, commands, rules or middleware where they fit.

> Laravel Rust is in beta (0.x). These packages follow its releases and may change before 1.0.

## Notifications and messaging

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-telegram](https://github.com/ozkanozcan/laravel-telegram-rust) | Telegram Bot notification channel | [![crates.io](https://img.shields.io/crates/v/laravel-telegram.svg)](https://crates.io/crates/laravel-telegram) | [ozkanozcan/laravel-telegram](https://github.com/ozkanozcan/laravel-telegram) |
| [laravel-whatsapp](https://github.com/ozkanozcan/laravel-whatsapp-rust) | WhatsApp Business Cloud API notification channel | [![crates.io](https://img.shields.io/crates/v/laravel-whatsapp.svg)](https://crates.io/crates/laravel-whatsapp) | [ozkanozcan/laravel-whatsapp](https://github.com/ozkanozcan/laravel-whatsapp) |
| [laravel-twilio](https://github.com/ozkanozcan/laravel-twilio-rust) | Twilio SMS, MMS, WhatsApp and voice notifications | [![crates.io](https://img.shields.io/crates/v/laravel-twilio.svg)](https://crates.io/crates/laravel-twilio) | [laravel-notification-channels/twilio](https://github.com/laravel-notification-channels/twilio) |
| [laravel-netgsm](https://github.com/ozkanozcan/laravel-netgsm-rust) | NetGSM SMS notifications (Turkey) | [![crates.io](https://img.shields.io/crates/v/laravel-netgsm.svg)](https://crates.io/crates/laravel-netgsm) | - |
| [laravel-iletimerkezi](https://github.com/ozkanozcan/laravel-iletimerkezi-rust) | İleti Merkezi SMS notifications (Turkey) | [![crates.io](https://img.shields.io/crates/v/laravel-iletimerkezi.svg)](https://crates.io/crates/laravel-iletimerkezi) | - |

## Routing, SEO and models

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-sqids](https://github.com/ozkanozcan/laravel-sqids-rust) | Short, unique ids with Sqids | [![crates.io](https://img.shields.io/crates/v/laravel-sqids.svg)](https://crates.io/crates/laravel-sqids) | [vinkla/laravel-hashids](https://github.com/vinkla/laravel-hashids) |
| [laravel-hashids](https://github.com/ozkanozcan/laravel-hashids-rust) | Hashids, compatible with ids from PHP vinkla/hashids | [![crates.io](https://img.shields.io/crates/v/laravel-hashids.svg)](https://crates.io/crates/laravel-hashids) | [vinkla/laravel-hashids](https://github.com/vinkla/laravel-hashids) |

## Security and utilities

| Package | What it does | Version | PHP counterpart |
|---|---|---|---|
| [laravel-geoip](https://github.com/ozkanozcan/laravel-geoip-rust) | IP geolocation with MaxMind, ipinfo and ip-api | [![crates.io](https://img.shields.io/crates/v/laravel-geoip.svg)](https://crates.io/crates/laravel-geoip) | [torann/geoip](https://github.com/torann/geoip), [stevebauman/location](https://github.com/stevebauman/location) |
| [laravel-qrcode](https://github.com/ozkanozcan/laravel-qrcode-rust) | QR codes as SVG or PNG | [![crates.io](https://img.shields.io/crates/v/laravel-qrcode.svg)](https://crates.io/crates/laravel-qrcode) | [simplesoftwareio/simple-qrcode](https://github.com/simplesoftwareio/simple-qrcode) |
| [laravel-barcode](https://github.com/ozkanozcan/laravel-barcode-rust) | 1D barcodes: Code 128, EAN, UPC and more | [![crates.io](https://img.shields.io/crates/v/laravel-barcode.svg)](https://crates.io/crates/laravel-barcode) | [milon/barcode](https://github.com/milon/barcode) |

## Install

```bash
cargo add laravel-telegram
```

Then register the package's service provider in your application. Each README has the details.

## License

All packages are MIT licensed.
