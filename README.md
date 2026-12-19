# Invision Community App Template

This is the starter template Deschutes Design Group LLC uses to build Invision Community applications. It provides an empty application skeleton in `src/` and a Docker development environment (Nginx, PHP-FPM, MySQL, Redis, and MailHog) that runs an Invision Community installation with the application mounted into it.

## Features

- Application skeleton in `src/` with the standard Invision Community folders (`api`, `data`, `dev`, `extensions`, `hooks`, `interface`, `modules`, `setup`, `sources`, `tasks`, `widgets`) and placeholder `data/*.json` files.
- Docker Compose environment:
  - `nginx` (Alpine) serving the site on port 80.
  - `php` built from the included `Dockerfile`: PHP 8.0 FPM with the `gd`, `xdebug`, `exif`, `mysqli`, `zip`, and `redis` extensions.
  - `mysql` 8.0 on port 3306.
  - `redis` on port 6379.
  - `mailhog` for catching outgoing email (SMTP on port 1025, web UI on port 8025).
- PHP configuration overrides in `php/` and an Xdebug section ready to enable.
- `invision/composer.json` that installs IDE helper aliases for Invision Community classes (`danielfatkic/ipsaliases`).
- `pint.json` with a PSR-12 preset for [Laravel Pint](https://laravel.com/docs/pint).

## Requirements

- Docker and Docker Compose.
- A licensed copy of the Invision Community source code.
- Composer, if you want the IDE helper aliases.

## Using the template

1. Copy the template into a new repository for your application.
2. Put the Invision Community source code in the `invision/` directory. Do not commit it to a public repository.
3. Choose an application key (directory name) and edit `src/data/application.json`: set `application_title`, `app_author`, `app_directory`, and `app_website`.
4. In `docker-compose.yml`, uncomment the `./src:/var/www/html/applications/yourappkey` volume on both the `nginx` and `php` services and replace `yourappkey` with your application key.
5. Start the environment:

   ```bash
   docker compose up -d --build
   ```

6. Open `http://localhost` and run the Invision Community installer. Use `mysql` as the database host, and the database name, user, and password from `docker-compose.yml` (by default `invision`, `invision`, and `password`). You can override them with the `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` environment variables.
7. Enable developer mode in Invision Community (`IN_DEV` in `constants.php`), then build your application from the AdminCP developer center.
8. Optionally, install the IDE helper aliases:

   ```bash
   cd invision && composer install
   ```

To send mail through MailHog, set the Invision Community mail method to SMTP with host `mailhog` and port `1025`, and view messages at `http://localhost:8025`.

When the application is ready, build it from the AdminCP developer center and install the resulting `.tar` on a site from **System > Site Features > Applications**.

## Support

For support, visit [https://deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

This is source-available software, free to use. You may install and run it on your own sites and contribute improvements back through issues and pull requests. You may not copy, redistribute, resell, or use any part of it in other works without written permission from Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md) for the full terms.
