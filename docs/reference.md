# Mercado Pago integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `mercadopago`
- Class: `Modules\PaymentGateways\Mercadopago\MercadopagoGateway`
- Installed path: `modules/payment-gateways/mercadopago/MercadopagoGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `access_token` (password), required — Access Token. Use the test credentials Access Token in test mode and the production Access Token in live mode. Mercado Pago charges only in the currency of the account country.
- `webhook_secret` (password) — Webhook secret signature. From Your integrations > Webhooks. When set, every notification must carry a valid x-signature.
- `statement_descriptor` (text) — Statement descriptor. Text shown on the card statement. Optional.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
