<div align="center">

<img src="docs/readme/hero.svg" alt="juwri: your shop, online and at the counter" width="100%">

Online store, point of sale, kitchen screen, delivery, stock, loyalty and reports for 11 kinds of business, in 11 languages, open to AI agents over MCP.

[![CI](https://github.com/kaderBK/Juwri/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kaderBK/Juwri/actions/workflows/ci.yml)
[![Licence: AGPL-3.0-only](https://img.shields.io/badge/licence-AGPL--3.0--only-0A6F52?labelColor=111111)](LICENSE)
[![PHP 8.4](https://img.shields.io/badge/PHP-8.4+-0A6F52?labelColor=111111&logo=php&logoColor=white)](INSTALL.md)
[![Laravel 13](https://img.shields.io/badge/Laravel-13-0A6F52?labelColor=111111&logo=laravel&logoColor=white)](INSTALL.md)

[Quick start](#quick-start) · [What you get](#what-you-get) · [Store types](#store-types) · [AI agents](#ai-agents) · [Editions](#editions) · [Install guide](INSTALL.md)

</div>

> [!NOTE]
> The app screens on this page are the **new design** of the juwri apps, with example shops and figures. The apps with this look are **not in this repository yet**. What the code here does today is written in the text.

This repository is the **juwri Community Edition**: a Laravel 13 and Livewire 4 application, licensed AGPL-3.0-only, made by **JUWRI LTD** (England and Wales, company number 14363043).

<img src="docs/readme/one-order.svg" alt="One order seen by the customer, the shop, the till and the driver" width="100%">

<a name="what-you-get"></a>

## <img src="docs/readme/icons/box.svg" alt="" width="28" align="top"> What you get

| | Area | Included |
|:---:|---|---|
| <img src="docs/readme/icons/store.svg" alt="" width="26"> | **Sell** | Online store, cart and checkout, point of sale, self-order kiosk, QR codes for tables |
| <img src="docs/readme/icons/menu.svg" alt="" width="26"> | **Catalogue** | Items, options, variants, bundles, expiry dates, translations |
| <img src="docs/readme/icons/pos.svg" alt="" width="26"> | **Run the day** | Order board, kitchen screen, floor map, waiter mode, reservations and bookings |
| <img src="docs/readme/icons/truck.svg" alt="" width="26"> | **Deliver** | Delivery zones, drivers, tracking |
| <img src="docs/readme/icons/bag.svg" alt="" width="26"> | **Stock and team** | Inventory, branches, staff and scheduling |
| <img src="docs/readme/icons/users.svg" alt="" width="26"> | **Customers** | Customer records, loyalty, gift cards, coupons, campaigns |
| <img src="docs/readme/icons/card.svg" alt="" width="26"> | **Money** | Payments, refunds, receipts, e-invoicing, accounting |
| <img src="docs/readme/icons/globe.svg" alt="" width="26"> | **Connect** | REST API, signed webhooks, MCP servers, Make, n8n and Zapier apps |
| <img src="docs/readme/icons/spark.svg" alt="" width="26"> | **AI helpers** | Menu and text help, chat ordering (bring your own AI key) |

Some parts, such as the self-order kiosk, the driver app and accounting, stay off until the admin switches them on.

<img src="docs/readme/windows.svg" alt="New design: desktop screens for today, kitchen, bookings and delivery" width="100%">

<a name="store-types"></a>

## <img src="docs/readme/icons/bag.svg" alt="" width="28" align="top"> Store types

<img src="docs/readme/shop-kinds.svg" alt="New design: a sweet shop, a salon, a hotel, a laundry, a restaurant and a skin care shop" width="100%">

The store type sets the item form, the words used, the theme choice and how orders reach the customer.

| Store type | How customers get their order |
|---|---|
| Restaurant | Dine-in, takeaway, delivery, room service |
| Café | Dine-in, takeaway, delivery |
| Retail, clothing, cosmetics, car parts, pharmacy (over the counter only) | Shipping, pickup, in store |
| Grocery | Delivery, pickup |
| Laundry and services | Pickup, delivery, appointment |
| Appointments and services | Appointment, at home |
| Hotel | Room bookings, room service, dine-in, delivery, pickup |

The exact rules are in [`core/config/verticals.php`](core/config/verticals.php).

**Storefronts** are Liquid theme packages with no JavaScript, checked before they are installed. Cart and checkout stay in the app.

**Languages:** English, Arabic, German, Spanish, French, Hindi, Portuguese, Russian, Turkish, Urdu and Chinese. Arabic and Urdu are right to left. Files are in [`core/lang`](core/lang).

<a name="ai-agents"></a>

## <img src="docs/readme/icons/chat.svg" alt="" width="28" align="top"> AI agents (MCP)

<img src="docs/readme/ai.svg" alt="An AI tool asking the shop how it sold today, through the MCP endpoint" width="100%">

AI tools can read the catalogue, build a cart, place orders and read the developer docs through five **Model Context Protocol** servers. Each one has its own sign-in rule.

| Endpoint | Sign-in | For |
|---|---|---|
| `POST /mcp` | Owner API token, or OAuth with `mcp:use` | Running the store |
| `POST /mcp/catalog` | None, read only | Finding products and prices |
| `POST /mcp/storefront` | Agent storefront token | Shopping and guided checkout |
| `POST /mcp/customer` | Customer token | Own orders, points and bookings |
| `POST /mcp/dev` | None, read only | Coding agents reading the docs |

<details>
<summary>Example client entry (<code>.mcp.json</code> in Claude Code; other clients use other key names)</summary>

```json
{
  "mcpServers": {
    "juwri-storefront": {
      "type": "http",
      "url": "https://your-store.example.com/mcp/storefront",
      "headers": { "Authorization": "Bearer YOUR_AGENT_SCOPED_TOKEN" }
    },
    "juwri-dev": {
      "type": "http",
      "url": "https://your-store.example.com/mcp/dev"
    }
  }
}
```

</details>

API, webhooks, themes and MCP in full: [`docs/extensions.md`](docs/extensions.md). Automation apps: [`integrations/`](integrations/).

<a name="quick-start"></a>

## <img src="docs/readme/icons/download.svg" alt="" width="28" align="top"> Quick start

<img src="docs/readme/start.svg" alt="Three steps to a local trial: get the code, set it up, run it" width="100%">

A local trial with SQLite. You need PHP 8.4 or newer and Composer 2; [INSTALL.md](INSTALL.md) lists the PHP extensions.

```bash
git clone https://github.com/kaderBK/Juwri.git juwri
cd juwri/core
composer install
cp .env.example .env
php artisan key:generate
touch database/juwri.sqlite
```

Then set these lines in `.env`, using the full path on your machine:

```ini
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=sqlite
DB_DATABASE=/full/path/to/juwri/core/database/juwri.sqlite
```

```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Open `http://127.0.0.1:8000/signup` to make your account. With `APP_ENV=local`, the default in the example file, demo stores are loaded too: never use that on a live site.

**For a real site** use MySQL 8.4 or PostgreSQL 18, and follow one of these:

| Where | Guide |
|---|---|
| Your own server | [`INSTALL.md`](INSTALL.md) |
| Docker | [`docker/README.md`](docker/README.md) |
| Shared hosting, cPanel, OpenLiteSpeed | [`deploy/HOSTING.md`](deploy/HOSTING.md) |
| Upgrades and backups | [`docs/ops/upgrade-notes.md`](docs/ops/upgrade-notes.md) · [`docs/ops/backup-restore.md`](docs/ops/backup-restore.md) |

<a name="editions"></a>

## <img src="docs/readme/icons/key.svg" alt="" width="28" align="top"> Editions

| | Community (this repository) | Enterprise |
|---|:---:|:---:|
| Licence | AGPL-3.0-only with Extension Exception | juwri Enterprise Licence |
| Your own business: 1 store of each type, up to 3 branches each, unlimited staff | Free | Yes |
| More stores or branches | Chain licence or juwri Cloud | Licensed count |
| Hotel, pharmacy, laundry, accounting, sales channels | Yes | Yes |
| MCP servers and Make, n8n, Zapier apps | Yes | Yes |
| Running a platform for other businesses: sign-up, plans, reseller, white label | No | Yes |
| Large organisations: single sign-on, audit log, chain tools | No | Yes |

Enterprise features are not in this repository. The Community code never depends on them. Details: [`LICENSING.md`](LICENSING.md) and [`LICENSE-FAQ.md`](LICENSE-FAQ.md).

## <img src="docs/readme/icons/menu.svg" alt="" width="28" align="top"> Repository layout

| Folder | Holds |
|---|---|
| `core/` | The Laravel application: modules in `core/app/Modules`, translations in `core/lang` |
| `assets/` | Front-end files, storefront themes, screenshots |
| `integrations/` | Make, n8n and Zapier apps |
| `storefront-starter/` | Example of a headless storefront |
| `docker/`, `deploy/` | Self-hosting files and guides |
| `docs/` | Developer and operations docs |

## <img src="docs/readme/icons/users.svg" alt="" width="28" align="top"> Contributing and security

- **Contributing:** read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). Contributors sign the juwri CLA ([individual](CLA-INDIVIDUAL.md), [corporate](CLA-CORPORATE.md)) and keep their copyright. Setup: [`docs/development.md`](docs/development.md).
- **Security:** please do not open a public issue. Report privately through the **Security** tab, **Report a vulnerability**. See [`SECURITY.md`](SECURITY.md). There is no security email address.

## <img src="docs/readme/icons/lock.svg" alt="" width="28" align="top"> Licence

Everything in this repository is **AGPL-3.0-only** ([`LICENSE`](LICENSE)). If you change juwri and let others use it over a network, you must offer them your changed source. Themes, plugins and integrations that use only the documented extension points may use any licence ([`EXTENSION-EXCEPTION.md`](EXTENSION-EXCEPTION.md)).

Commercial licences: `sales@juwri.com`. Third-party notices: [`THIRD-PARTY.md`](THIRD-PARTY.md) and [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md). Trademarks: [`TRADEMARKS.md`](TRADEMARKS.md).

---

<div align="center">

If juwri is useful to you, a [star](https://github.com/kaderBK/Juwri/stargazers) helps others find it.

</div>
