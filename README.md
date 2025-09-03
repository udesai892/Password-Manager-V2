# Password Manager V2

## Run locally

1. Copy `.env.example` to `.env` and fill values.
2. Build and start:

```
docker-compose up --build
```

Apps:

- Backend API: http://localhost:8000
- Frontend: http://localhost:5173

## Environment variables

- DATABASE_URL: e.g. `postgresql://postgres:postgres@db:5432/appdb`
- FERNET_KEY: Fernet key used to encrypt stored credentials.
- SECRET_KEY: JWT signing secret.
- ACCESS_TOKEN_EXPIRE_MINUTES: Token lifetime.

## Deploy

- Frontend: Deploy the built `dist` to Vercel/Netlify. Set `VITE_API_BASE` to your backend URL.
- Backend: Deploy to Render/Railway/Fly.io. Provide `DATABASE_URL`, `SECRET_KEY`, `FERNET_KEY` envs and run `alembic upgrade head` before starting.
- Database: Use Neon/Supabase and set `DATABASE_URL` accordingly.
