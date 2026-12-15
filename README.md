# LKS 2025: BOOMSMEA and installment API

My work for the LKS 2025 (Lomba Kompetensi Siswa) web technology practice modules. The repo has two parts.

## Client module: BOOMSMEA

A Bomberman style browser game. Blow up walls, avoid or defeat the dogs and survive until the timer runs out.

**Play:** [lks-2025-warid.vercel.app](https://lks-2025-warid.vercel.app)

![BOOMSMEA gameplay](docs/boomsmea.jpg)

- Enter a username and pick a level: Easy, Medium or Hard. Harder levels have more walls, more dogs and fewer bombs.
- Move with WASD or the arrow keys, drop a bomb with Space and pause with Escape.
- You have 3 hearts and a 2 minute timer. Broken walls can drop items.
- Scores are saved in the browser (localStorage) and the top 10 show on the leaderboard.

Built with plain HTML, CSS and JavaScript. To run it locally, open `14_CLIENT_MODULE/index.html` in a browser, or serve the folder with any static server (`npx serve 14_CLIENT_MODULE`). The `Example/` folder holds the reference screens from the task.

## Server module: car installment API

A REST API and a small React client for a car installment application flow. Societies log in, submit a data validation request, browse installment cars and apply for one. Validators review the validation requests.

| Part | Stack | Folder |
| --- | --- | --- |
| API | Laravel 11, Laravel Sanctum (token auth with abilities), PHP 8.2 | `14_SERVER_MODULE/backend` |
| Client | React 18 (Create React App), React Router, Axios | `14_SERVER_MODULE/frontend` |

The database design is in [`14_SERVER_MODULE/ERD.png`](14_SERVER_MODULE/ERD.png).

### Endpoints (`/api/v1`)

| Method | Path | Who |
| --- | --- | --- |
| POST | `/auth/login/{user\|society}` | anyone |
| POST | `/auth/logout` | logged in |
| POST | `/validation` | society |
| GET | `/installment_cars`, `/installment_cars/{id}` | society |
| POST | `/applications` | society |
| GET | `/validation` | validator |
| PUT | `/validation/{id}` | validator |

### Run locally

API:

```bash
cd 14_SERVER_MODULE/backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Client:

```bash
cd 14_SERVER_MODULE/frontend
npm install
npm start
```

The client opens on http://localhost:3000 and calls the API at `localhost:8000/api/v1` (set in `src/libs/api.js`), which is where `php artisan serve` runs by default.
