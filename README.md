# ApplyDB with Docker

Run ApplyDB (one place to organize your job applications) on your own computer. No Java or Node needed.

## Requirements
- Docker with the Compose plugin
- Free ports: 5173 and 8080

## Quick start
```bash
git clone https://github.com/applydb/applydb-docker.git
cd applydb-docker
cp .env.example .env
docker compose up -d
```

Open http://localhost:5173 and create an account.

## Settings (`.env`)
| Variable | What it is for |
|---|---|
| `JWT_SECRET` | Signs login tokens. Generate one with `openssl rand -hex 32` |
| `JWT_ACCESS_EXPIRATION`, `JWT_REFRESH_EXPIRATION` | Token lifetimes in milliseconds |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `CLOUDINARY_*` | File and profile picture uploads |

For Google sign-in, create your own OAuth client in Google Cloud Console and add this authorized redirect URI:

```
http://localhost:8080/login/oauth2/code/google
```

Google sign-in and uploads need your own real keys.

## Useful commands
```bash
docker compose logs backend   # check errors
docker compose down           # stop, keeping your data
docker compose down -v        # stop and DELETE all data
```

## Updating
```bash
git pull
docker compose up -d
```

## Note
The database password in `docker-compose.yml` is for local use only. Do not use this setup as-is on a public server.

## License
Copyright 2026 Md Sakib Hosen (chatok-jnr)

Licensed under the [Apache License 2.0](LICENSE).
