# Paigham

PHP messaging and account-management university project using a MySQL-compatible database through `mysqli`. It includes user registration, sign-in, account settings, profile-image uploads, and messaging-related components.

## Features

- Registration, sign-in, logout, and password-related pages.
- Account settings and profile-image upload workflows.
- User-data retrieval and a chat component.

## Project structure

- `signin*.php`, `signup*.php`, `logout.php` — account entry points.
- `home.php`, `get_users_data.php`, `includefiles/chatting.php` — messaging-related pages.
- `includefiles/connection.php` — database connection configuration.
- `css/`, `images/` — frontend resources.

## Technology

PHP / MySQL-compatible database.

## Local setup

Use a PHP-capable local server with the `mysqli` extension. Configure the connection used in `includefiles/connection.php` and `get_users_data.php`. No SQL schema or seed dump was supplied; recover the original schema before running account and messaging flows.

## Deployment

Use a PHP-capable host and a compatible database. GitHub Pages cannot execute PHP. Review authentication, uploads, and password handling before exposing this legacy project publicly.

## Repository contents

Source files and supplied assets are retained. Generated build output and Python caches are excluded. Keep private credentials in local environment configuration.

## License

No project license was supplied. Review ownership and third-party asset licenses before redistribution.
