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

Use a local server with PHP and the `mysqli` extension enabled. Create the MySQL database expected by the connection settings, then configure `includefiles/connection.php` and `get_users_data.php`. The connection script creates the `users` and `users_chat` tables when they are missing, so a separate SQL schema is not required. No database backup or sample user data is included.

## Hosting

The project needs a PHP-capable host and a compatible database. GitHub Pages cannot run PHP. Review the legacy authentication and upload code before exposing the application to the public.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
