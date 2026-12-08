# Paigham Messaging Project

A PHP university project for user accounts and messaging. It uses `mysqli` to connect to a MySQL-compatible database and includes account pages, profile image uploads, and chat components.

## What it includes

- Registration, sign-in, sign-out, and password-related pages.
- Account settings and profile image upload workflows.
- Chat with messages stored in MySQL. The user list polls for online status and unread counts.

## Project files

- `signin*.php`, `signup*.php`, and `logout.php` handle account entry points.
- `home.php` displays chats and handles message submissions.
- `includefiles/connection.php` and `get_users_data.php` each connect to the database.
- `css/` and `images/` contain styles and image assets.

## Run it locally

1. Enable the PHP `mysqli` extension and create an empty MySQL database named `paigham`. The initial table checks use this database name explicitly.
2. Set your local database connection details in `includefiles/connection.php` and `get_users_data.php`. The connection script attempts to create the `users` and `users_chat` tables. If your PHP configuration throws an error when it checks for a missing table, use the schema statements in `includefiles/connection.php` to create the tables before opening the app.
3. From the repository folder, run `php -S 127.0.0.1:8000` and open `http://127.0.0.1:8000/`. Register a local demo account. If you want to try profile uploads, PHP needs write access to `images/`.

No database backup or sample logins are included. The message notification uses the bundled `includefiles/msg.mp3`. A second audio file referenced by `home.php`, `includefiles/RingMsg.WAV`, is absent.

## Hosting

The project needs a PHP-capable host and a compatible database. GitHub Pages cannot run PHP. Keep this university project local until password storage, database queries, and upload handling are updated for public use.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
