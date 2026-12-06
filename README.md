# HexaSync for WordPress

[![WordPress Plugin Version](https://img.shields.io/wordpress/plugin/v/hexasyncintegration.svg)](https://wordpress.org/plugins/hexasyncintegration/)
[![WordPress Plugin Required PHP Version](https://img.shields.io/wordpress/plugin/required-php/hexasyncintegration.svg)](https://wordpress.org/plugins/hexasyncintegration/)

[HexaSync](https://www.beehexa.com/) plugin for WordPress, by Beehexa. It connects a WordPress site to the HexaSync
integration platform and keeps a sync log in wp-admin, so you can monitor synchronization activity and troubleshoot
issues. HexaSync connects eCommerce, POS, accounting, ERP, CRM and BI systems to automate business processes, using
prebuilt connector apps.

- **Website:** https://www.beehexa.com/
- **Docs:** https://www.beehexa.com/resources/open-source/wordpress-integration/
- **wordpress.org:** https://wordpress.org/plugins/hexasyncintegration/

## Requirements

- WordPress 6.2 or later (`readme.txt` on this branch: tested up to 6.9)
- PHP 7.4 or later

## Installation

1. Upload the plugin folder to `wp-content/plugins` on your WordPress site, or install the released version from
   [wordpress.org](https://wordpress.org/plugins/hexasyncintegration/).
2. Activate it. Activation creates the sync log table.
3. Contact Beehexa so HexaSync can send sync logs to your site.

## Usage

- **wp-admin:** a **HexaSync** menu (users with the `manage_options` capability) lists the sync log entries.
- **REST API** (namespace `beehexa/v1/hexasync`; users with the `manage_options` capability; HTTP Basic
  authentication with a WordPress username and password is supported):

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/wp-json/beehexa/v1/hexasync/health` | Health check |
| `GET` | `/wp-json/beehexa/v1/hexasync/log` | List log entries (paged) |
| `POST` | `/wp-json/beehexa/v1/hexasync/log` | Create a log entry (`log` object; `profile_name` and `task_name` required) |
| `GET` | `/wp-json/beehexa/v1/hexasync/log/{id}` | Read one entry |
| `POST` | `/wp-json/beehexa/v1/hexasync/log/{id}` | Update one entry |
| `DELETE` | `/wp-json/beehexa/v1/hexasync/log/{id}` | Delete one entry |

## More from Beehexa

Part of Beehexa's open-source work:
[HexaSync for WordPress on beehexa.com](https://www.beehexa.com/resources/open-source/wordpress-integration/).
Other projects: [Beehexa open source](https://www.beehexa.com/resources/open-source/).

## License

The full plugin description and changelog are in [`readme.txt`](readme.txt); the licence is in
[`LICENSE.txt`](LICENSE.txt) and `readme.txt`.
