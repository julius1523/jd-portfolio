# Julius Dolana | Portfolio (CMS Version)

The earlier version of my portfolio: a full-stack site with a public side and an admin panel for managing its own content. The newer, static version built with Nuxt is in [my-portfolio](https://github.com/julius1523/my-portfolio).

**Live site:** <https://jd-portfolio-ja7r.onrender.com/>

![Portfolio home page](docs/home.png)
![Portfolio admin page](docs/admin.png)

## Features

**Public site**
- Home, About, Projects, and Contact pages
- Projects page with search and category filters
- Contact form that saves messages and sends an email notification
- Scroll-reveal animations and a responsive layout
- Lightweight visitor tracking

**Admin panel**
- Secure login with Laravel Sanctum
- Edit the Home, About, Projects, and Contact content without touching code
- System settings for site name, logo, and primary color, applied to the theme
- Account settings for profile photo, name, email, and password
- File uploads with automatic WebP conversion for images

## Tech Stack

| Area | Tools |
| --- | --- |
| Frontend | Vue 3, Vuetify, Pinia, UnoCSS |
| Backend | Laravel 13 (REST API), Laravel Sanctum |
| Database | PostgreSQL (Neon in production) |
| File storage | Cloudflare R2 with a Cloudflare Worker CDN |
| Hosting | Render |

## Run Locally

**Requirements:** PHP 8.3+, Composer, Node.js, PostgreSQL, and Ghostscript

```bash
git clone <repository-url>
cd <project-folder>

composer install
npm install
cp .env.example .env
php artisan key:generate
```

Set your database connection and `GHOSTSCRIPT_BINARY` in `.env`, then run the migrations:

```bash
php artisan migrate
```

Start the backend and frontend in two separate terminals:

```bash
php artisan serve
```

```bash
npm run dev
```

`vite.config.js` is set to the author's local IP (`192.168.1.31`). Before starting, replace it in `server.hmr.host` and `server.cors.origin` with your own IPv4 address (run `ipconfig` on Windows), and add `<your-ip>:8000` to `SANCTUM_STATEFUL_DOMAINS` in `.env`.

To allow access over your network, start the backend with `php artisan serve --host=0.0.0.0` instead, then open `http://<your-ip>:8000`.

## Status

This repository is archived and is no longer updated.
