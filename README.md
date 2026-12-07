# Mercado Pago for MyBill

Cards, Pix, boleto, OXXO and Mercado Pago wallet across Latin America through Checkout Pro, confirmed by the payments API.

This is the official Mercado Pago payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Mercado Pago website: https://www.mercadopago.com
- Mercado Pago API documentation: https://www.mercadopago.com/developers/en/docs/checkout-pro/overview

## What it does

- Signed webhook notifications

## Supported currencies

ARS, BRL, CLP, COP, MXN, PEN and UYU

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Mercado Pago** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Mercado Pago credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Access Token | password | Yes |
| Webhook secret signature | password | No |
| Statement descriptor | text | No |

- **Access Token** — Use the test credentials Access Token in test mode and the production Access Token in live mode. Mercado Pago charges only in the currency of the account country.
- **Webhook secret signature** — From Your integrations > Webhooks. When set, every notification must carry a valid x-signature.
- **Statement descriptor** — Text shown on the card statement. Optional.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-mercadopago/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
