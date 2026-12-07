# Paigham Messaging Project

A PHP university project for user accounts and messaging. It uses `mysqli` to connect to a MySQL-compatible database and includes account pages, profile image uploads, and chat components.

## What it includes

- Registration, sign-in, sign-out, and password-related pages.
- Account settings and profile image upload workflows.
- User data retrieval and a chat component.

## Project files

- `signin*.php`, `signup*.php`, and `logout.php` handle account entry points.
- `home.php` and `includefiles/chatting.php` provide messaging pages.
- `includefiles/connection.php` contains the database connection settings.
- `css/` and `images/` contain styles and image assets.

## Run it locally

Use a local server with PHP and the `mysqli` extension enabled. Configure the database connection in `includefiles/connection.php` and `get_users_data.php`. The supplied files do not include a SQL schema or database backup, so the original database structure must be recovered before account and messaging features can be tested.

## Hosting

The project needs a PHP-capable host and a compatible database. GitHub Pages cannot run PHP. Review the legacy authentication and upload code before exposing the application to the public.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
