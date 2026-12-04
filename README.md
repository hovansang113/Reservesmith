# ReserveSmith

ReserveSmith is a short-term rental booking platform. Guests can search by location, dates, guest count, and price, check availability, and book and pay through Braintree. Hosts manage listings, photos, rates, stay rules, and calendars with iCal sync. Administrators manage accounts, review listings, and verify tax information.

## Technology and project structure

| Component | Technology and location |
| --- | --- |
| Frontend | React, Vite, and Tailwind CSS in [frontend/](frontend/) |
| API | Node.js and Express in [backend/src/](backend/src/) |
| Database | MySQL 8 with a [Prisma schema](backend/prisma/schema.prisma) and [migrations](backend/prisma/migrations/) |
| Integrations | Braintree for payments, SMTP for booking emails, and iCal for calendar sync |
| Deployment | [Docker Compose](docker-compose.yml) runs MySQL, the backend, and Nginx. Nginx serves the frontend and proxies `/api/` to the backend on the same origin. |

## Local setup

Use Node.js 20.9 or later with npm, and MySQL 8 installed locally or running through Docker Compose. Use Git to clone the repository.

```bash
git clone https://github.com/hovansang113/Reservesmith.git
cd Reservesmith
```

### 1. Create the environment files

On first setup, copy the example files from the project root.

```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
```

On macOS or Linux, use `cp` with the same paths. The `.env` files contain environment-specific configuration and are ignored by Git.

### 2. Set up MySQL and configure the backend

If you use Docker, set `MYSQL_ROOT_PASSWORD` in the root `.env` file, then run `docker compose up -d mysql`. Compose creates the `booking_platform` database and binds MySQL to `127.0.0.1:3306`. Check the service status with `docker compose ps mysql`.

If MySQL is installed locally, create the database with an account that has permission to do so.

```sql
CREATE DATABASE IF NOT EXISTS booking_platform CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Set the following values in `backend/.env`. Use the username, password, and port from your MySQL setup. URL-encode special characters in the password.

| Variable | Value or setup instructions |
| --- | --- |
| `DATABASE_URL` | `mysql://root:YOUR_PASSWORD@127.0.0.1:3306/booking_platform` |
| `JWT_SECRET` | Generate a secret with `node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`. |
| `PORT`, `NODE_ENV` | `5000`, `development` |
| `CLIENT_URL` | `http://localhost:5173`, matching the Vite origin in your browser |
| `BRAINTREE_ENVIRONMENT` | `sandbox` |
| `BRAINTREE_MERCHANT_ID`, `BRAINTREE_PUBLIC_KEY`, `BRAINTREE_PRIVATE_KEY` | Braintree Sandbox credentials for testing payments. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM_EMAIL` | Configure these to test email delivery. Use `localhost` if the SMTP server runs on your machine. |
| `SEO_ALLOW_INDEXING` | Set to `false` during development so the backend tells crawlers to avoid indexing the site. |

### 3. Start the backend

```bash
cd backend
npm ci
npm run prisma:generate
npx prisma migrate deploy
npm run dev
```

The backend runs at `http://localhost:5000`. Check the HTTP server at `http://localhost:5000/health`. The expected response is `{"status":"ok"}`.

To access the admin dashboard, run `npm run seed:admin` from `backend/` in a separate terminal. You can set `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `ADMIN_NAME` as environment variables. The script uses the defaults in [seedAdmin.js](backend/scripts/seedAdmin.js) for any omitted values and leaves existing accounts with the same email unchanged.

### 4. Start the frontend

Open a separate terminal at the project root and run the following commands. The copied `frontend/.env` file already sets `VITE_API_BASE_URL=http://localhost:5000/api` and `VITE_SITE_URL=http://localhost:5173`.

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. Browse listings at `/`, view bookings at `/bookings`, and access the host and admin dashboards at `/host` and `/admin`. Sign in at `/auth/login`. A new database needs at least one approved listing before the home page can show results.

## Development and checks

| Command | Directory | Purpose |
| --- | --- | --- |
| `npm run lint` | `backend/` | Check the API source with ESLint. |
| `npm run prisma:migrate` | `backend/` | Create and apply a migration to the development database. |
| `npm run prisma:studio` | `backend/` | Browse database records in Prisma Studio. |
| `npm run build` | `frontend/` | Create a production build in `frontend/dist/`. |
| `npm run preview` | `frontend/` | Preview the build locally. |

If the API cannot connect to MySQL, check the database service and `DATABASE_URL`. If the browser reports a CORS error, make sure `CLIENT_URL` matches the origin you opened. Before moving data to another machine, back up MySQL and the listing images, stored in `backend/uploads/` locally or the `listing_images` volume in production.

## Production deployment

1. On a server with Docker Compose, create the root `.env` and `backend/.env` from the example files. Set a dedicated MySQL password, a unique `JWT_SECRET`, `NODE_ENV=production`, and `PORT=5000`. Use `mysql` as the host in `DATABASE_URL` and match the password to `MYSQL_ROOT_PASSWORD`. Use the same full HTTPS URL for the root `SITE_URL` and the backend `CLIENT_URL`, without a trailing slash.
2. Point DNS to the server and open ports 80 and 443. The [Nginx configuration](frontend/nginx.conf) uses `reservesmith.com` and `www.reservesmith.com`. If you use a different domain, update `server_name` and the certificate paths. Provision certificates before starting the frontend because Nginx loads them on startup. Port 80 must be available for Certbot's initial issuance in standalone mode.
3. Run `docker compose up -d --build` and check the services with `docker compose ps`. The backend applies pending migrations on startup. Open the home page over HTTPS, then run the command below to check the API from inside the backend container. Browsers require HTTPS to send the production login cookie.
4. Export `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `ADMIN_NAME` in your shell, then create the admin account with `docker compose exec -e ADMIN_EMAIL -e ADMIN_PASSWORD -e ADMIN_NAME backend npm run seed:admin`.
5. Before accepting live payments, set `BRAINTREE_ENVIRONMENT=production`, provide your production credentials, and register `https://YOUR_DOMAIN/api/payments/braintree-webhook` in Braintree.

```bash
docker compose exec backend node -e "fetch('http://localhost:5000/health').then(async r => { if (!r.ok) process.exitCode = 1; console.log(await r.text()) }).catch(e => { console.error(e.message); process.exitCode = 1 })"
```

### TLS certificates

For the configured domains, run the following commands from the project root to obtain the initial certificate. Replace the example email address with your administrator email.

```bash
mkdir -p certbot/conf certbot/www
docker run --rm -p 80:80 \
  -v "$PWD/certbot/conf:/etc/letsencrypt" \
  certbot/certbot certonly --standalone \
  -d reservesmith.com -d www.reservesmith.com \
  --email ops@example.com --agree-tos --non-interactive
```

Once Nginx is running, use webroot for renewals and reload Nginx afterward.

```bash
docker run --rm \
  -v "$PWD/certbot/conf:/etc/letsencrypt" \
  -v "$PWD/certbot/www:/var/www/certbot" \
  certbot/certbot renew --webroot -w /var/www/certbot
docker compose exec frontend nginx -s reload
```

### Email and application updates

- **Booking emails.** For Postfix running on the host, set `SMTP_HOST=host.docker.internal`, `SMTP_PORT=25`, and the sender address in `SMTP_FROM_EMAIL`. Restrict relaying to the authorized Docker network. If you run your own mail server, configure SPF, DKIM, DMARC, and PTR records. For authenticated SMTP, provide `SMTP_USER` and `SMTP_PASSWORD`, and set `SMTP_SECURE` according to your mail server configuration.
- **Application updates.** Run `bash deploy.sh` on the server to pull the latest code, rebuild the images, and restart the services. MySQL data is stored in the `mysql_data` volume. Listing images are stored in `listing_images`. If older records still reference Cloudinary, run `docker compose exec backend npm run migrate:images` to migrate those images to the current storage.
