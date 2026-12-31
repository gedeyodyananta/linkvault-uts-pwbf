**Language:** English | [Bahasa Indonesia](README.id.md)

# LinkVault

LinkVault is a Laravel-based web application for managing bookmarks. Each user has a private vault of saved links with categories, descriptions, favorite status, and public/private visibility. Public bookmarks are discoverable by all users through the Explore page and can be saved into their own collection.

## Academic Context

Midterm Exam (UTS) for the course Framework-Based Web Programming (PWBF) — Politeknik Negeri Bali, 2026.

## Features

- User authentication (registration, login, logout with sessions)
- Personal bookmark dashboard with search and category filtering
- Bookmark CRUD: create, update, and delete (title, URL, description, category)
- Favorite status with pinned display at the top of the dashboard
- Public/private visibility toggle per bookmark
- Explore page: browse public bookmarks from all users with search and filter
- Save to Collection: copy another user's public bookmark into your own vault
- User Profile: public-facing page showing a user's public bookmarks
- Dashboard statistics: total, favorites, private, and public counts
- Fixed categories: Development, Education, Design, Productivity, Entertainment, Other

## Tech Stack

- PHP 8.3+ (tested on 8.5)
- Laravel 13.x
- Database: SQLite (default), supports MySQL/PostgreSQL
- Frontend: Blade Templates, Tailwind CSS 4, Vite
- ORM: Eloquent

## Getting started

Requirements: PHP 8.3+, Composer, SQLite, Node.js compatible with Vite 8, and npm.

```bash
git clone https://github.com/gedeyodyananta/linkvault-uts-pwbf.git
cd linkvault-uts-pwbf

composer install
cp .env.example .env
php artisan key:generate

# Create the SQLite database (default)
touch database/database.sqlite
php artisan migrate

npm install
npm run build

php artisan serve
```

Available at `http://127.0.0.1:8000`. Alternatively, run `composer run setup` to install dependencies, run migrations, and build the frontend in one step.

## Testing

```sh
php artisan test
npm run build
```

PHPUnit is configured to use an isolated SQLite in-memory database.

## Screenshots

### Community Explore

Browse public bookmarks from all users. Supports search by title or domain and filtering by category. Logged-in users can save any public bookmark to their own collection.

![Community Explore page](docs/screenshots/01-explore.jpg)

---

### Registration

Create a new account with full name, email, and password. Password must be at least 8 characters and can be shown or hidden.

![Registration page](docs/screenshots/02-register.jpg)

---

### Login

Sign in with email and password. Includes a Remember me option and a link to the registration page.

![Login page](docs/screenshots/03-login.jpg)

---

### My Bookmarks Dashboard

Shows a summary of total, favorite, private, and public bookmark counts, a search field, category filter, grid/list view toggle, and bookmark cards with open, edit, and delete actions.

![My Bookmarks dashboard](docs/screenshots/04-dashboard.jpg)

---

### Add Bookmark

Form for saving a new bookmark: URL, title, category, description, public/private visibility toggle, and favorite flag. A sidebar panel shows vault statistics and recently added links.

![Add Bookmark form](docs/screenshots/05-add-bookmark.jpg)

---

### Edit Bookmark

Pre-filled form for updating a saved bookmark. Sidebar shows current bookmark status (visibility, favorite, category). A Danger Zone section provides a permanent delete action.

![Edit Bookmark form](docs/screenshots/06-edit-bookmark.jpg)

---

### User Profile

Public profile page showing a user's public bookmarks. The Save button appears only on bookmarks belonging to other users; own bookmarks show an Open button only.

![User Profile page](docs/screenshots/07-profile.jpg)

---

## Student Identity

- Name: Gede Yodyananta
- Class: 3A

## License

Created for academic purposes (UTS PWBF).
