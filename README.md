This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Start the database

Docker Desktop must be running.

```bash
docker compose up -d    # starts PostgreSQL on localhost:5432
docker compose ps       # the service db must be "running"
```

The data stays in a Docker volume when you stop the database (`docker compose stop`) or restart your computer. `docker compose down -v` deletes it.

If port 5432 is already used on your computer, change the first `5432` of `compose.yaml` (for example `"127.0.0.1:5433:5432"`) and the port of `DATABASE_URL` in `.env`.

## Without Docker

Create a free PostgreSQL database on [Neon](https://neon.tech), copy its connection string, and put it in `.env` instead of the local one:

```bash
DATABASE_URL="postgresql://<user>:<password>@<host>/<database>?sslmode=require"
```

Skip `compose.yaml`. Everything else in the lab is the same.

## The data

A movie, in `data/seed/movies.json`. The ids are kept by the seed, because they are in the URLs (`/movies/2`):

```json
{ "id": 2, "title": "Inception", "year": 2010, "genre": "Sci-Fi", "minutes": 148 }
```

The votes, in `data/seed/votes.json`: one item per movie.

```json
{ "movieId": 2, "count": 14 }
```

A review, in `data/seed/reviews.json`. The database gives it its `id` and its `createdAt`:

```json
{ "movieId": 2, "author": "Sam", "rating": 5, "text": "Still the best heist inside a dream." }
```

At the end of the lab, `data/movies.json`, `data/votes.json`, `data/reviews.json` and `scripts/reset-data.mjs` are deleted: the database replaces them, and `npm run reset-data` runs `prisma db seed`.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
