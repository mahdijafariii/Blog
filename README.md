<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Blog Backend API" />
</p>

<div align="center">

[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=node.js&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/Database-MySQL_(mysql2)-4479A1?style=flat&logo=mysql&logoColor=white)](https://sidorares.github.io/node-mysql2/)
[![JWT](https://img.shields.io/badge/Auth-JWT_%2B_bcrypt-000000?style=flat&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

</div>

A modular **Express.js + MySQL (`mysql2`)** REST API for a multi-tag blog platform, featuring repository-based database access, custom SQL migrations, JWT cookie authentication, SVG captcha verification, and cover image uploads.

---

## Key Features

- **Clean Layered Backend:** Separates `routes/`, `controllers/`, `repositories/`, `validators/` (`yup`), and `middlewares/` (`isAuthMiddleware`).
- **Authentication & Bot Protection:** `bcrypt` password hashing, `jsonwebtoken` auth cookies, and `svg-captcha` verification.
- **Article Publishing & Media:** Slugified articles (`slugify`) with `multer` cover image uploads (`jpeg`/`jpg`/`png`, max 3 MB).
- **Database Migrations:** Standalone migration runner (`npm run migrate`) using `mysql2`.

---

## API Routes

| Resource | Base Path |
| :--- | :--- |
| Authentication | `/api/auth` |
| Articles | `/api/article` |
| Tags | `/api/tags` |

---

## Getting Started

```bash
git clone https://github.com/mahdijafariii/Blog.git
cd Blog
npm install
```

Configure your MySQL credentials and JWT secret in `.env`, run migrations, and start the dev server:

```bash
npm run migrate
npm run dev
```
