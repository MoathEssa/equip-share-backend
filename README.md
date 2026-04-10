# EquipShare Backend

> **Portfolio Project** — A production-grade REST API for an equipment rental marketplace built with Node.js, Express, TypeScript, and MongoDB. Demonstrates end-to-end backend engineering: authentication flows, payment processing, file storage, email automation, admin moderation, and cloud infrastructure on Azure.

---

## Live Deployment

|                            |                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Base URL**               | `https://equipshare-api.ambitiousdune-c1462722.eastus.azurecontainerapps.io`                                         |
| **API Docs (Interactive)** | [/api/docs](https://equipshare-api.ambitiousdune-c1462722.eastus.azurecontainerapps.io/api/docs)                     |
| **OpenAPI Spec**           | [/api/docs/spec.json](https://equipshare-api.ambitiousdune-c1462722.eastus.azurecontainerapps.io/api/docs/spec.json) |
| **Health Check**           | [/health](https://equipshare-api.ambitiousdune-c1462722.eastus.azurecontainerapps.io/health)                         |
| **Cloud Provider**         | Microsoft Azure (East US)                                                                                            |
| **Hosting**                | Azure Container Apps (consumption plan, scale-to-zero)                                                               |
| **Database**               | Azure Cosmos DB for MongoDB API (free tier)                                                                          |
| **Storage**                | Azure Blob Storage                                                                                                   |

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Features Overview](#features-overview)
- [API Endpoints](#api-endpoints)
- [Data Models](#data-models)
- [Business Logic](#business-logic)
- [Admin Features](#admin-features)
- [Security](#security)
- [External Integrations](#external-integrations)
- [Infrastructure](#infrastructure)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [CI/CD](#cicd)

---

## Tech Stack

| Layer                | Technology                                                   |
| -------------------- | ------------------------------------------------------------ |
| **Runtime**          | Node.js 22                                                   |
| **Framework**        | Express 5                                                    |
| **Language**         | TypeScript 6                                                 |
| **Database**         | MongoDB via Mongoose 9 (Azure Cosmos DB in prod)             |
| **Validation**       | Zod 4                                                        |
| **Authentication**   | JWT (jsonwebtoken) + HttpOnly cookie refresh tokens          |
| **Password Hashing** | bcryptjs                                                     |
| **Payments**         | Stripe v22                                                   |
| **Email**            | Nodemailer (SMTP)                                            |
| **File Storage**     | Azure Blob Storage SDK v12                                   |
| **File Uploads**     | Multer (in-memory, 10 MB, images only)                       |
| **API Docs**         | OpenAPI 3.1 via `@asteasolutions/zod-to-openapi` + Scalar UI |
| **Security Headers** | Helmet                                                       |
| **Rate Limiting**    | express-rate-limit                                           |
| **Logging**          | Winston (structured JSON)                                    |
| **Containerization** | Docker (multi-stage build)                                   |
| **IaC**              | Azure Bicep                                                  |

---

## Features Overview

### Authentication & Identity

- Email/password registration with **email verification** (SHA-256 hashed token, 24 h TTL)
- JWT access tokens (15 min expiry) + **rotating refresh tokens** stored as hashed values in DB
- Auto-revocation of old refresh tokens on rotation (refresh token rotation pattern)
- TTL index on refresh tokens — expired tokens pruned automatically by MongoDB
- Role-based access control with three roles: `Renter`, `Lender`, `Admin`
- Users start as `Renter`; automatically promoted to `Lender` on first listing creation
- Anti-enumeration protection on resend-verification endpoint

### Equipment Listings

- Full CRUD for equipment listings with **soft delete** (status flagging, not physical removal)
- 9 equipment categories with condition grading (New / Like New / Good / Fair)
- **Full-text search** via MongoDB text index on title + description
- Filtering by category, condition, price range, and **date availability** (blocked dates)
- **Trusted Circle** filter — restricts marketplace to owners in the requester's circles
- Photo uploads to Azure Blob Storage with UUID-based naming, stored under `listings/`
- Prevents deletion of listings with active or pending bookings

### Booking & Rental Lifecycle

Complete rental lifecycle with Stripe payment flow:

```
Pending → Approved → Active → Completed
             ↓
          Rejected
```

1. **Request** — Renter submits booking; Stripe payment hold (authorize-only) placed on card
2. **Approve** — Lender approves; Stripe captures the hold and funds move; dates blocked on listing
3. **Reject** — Lender rejects; Stripe hold cancelled; no charge to renter; rejection reason emailed
4. **Handover (Lender)** — Lender uploads minimum 3 pre-rental equipment condition photos
5. **Handover (Renter)** — Renter confirms receipt with photos; booking goes `Active`
6. **Completion** — Booking reaches end date in `Active` state → `Completed`; review prompt sent

### Reviews & Ratings

- Only renters on **completed bookings** can leave a review (enforced at service level)
- Multi-dimensional ratings: overall star rating, equipment condition score, lender reliability score
- One review per booking (unique index on `bookingId`)
- **Running average** recalculated on lender profile on each new review

### Dispute Resolution

- Renter or lender on an `Active` or `Completed` booking can file a dispute
- Admin workflow: Open → UnderReview → Resolved
- Three ruling outcomes: `RenterResponsible`, `LenderResponsible`, `NoFaultFound`
- `LenderResponsible` ruling automatically triggers a **Stripe partial or full refund**
- Email notifications to both parties on dispute filed and on resolution

### Content Moderation (Reports)

- Users can report listings (Scam, Fake Photos, Inappropriate Content, Overpriced, Misleading Description, Other)
- One open report per user per listing enforced; users cannot report their own listings
- Admin actions: `Dismiss`, `WarnLender` (sends warning email), `RemoveListing` (soft-deletes listing + emails lender)
- **Immutable audit log** embedded per report — every admin action timestamped

### Earnings & Payouts

- Earnings dashboard with total earnings, pending payout balance, and **monthly breakdown** via MongoDB aggregation
- Paginated transaction history filterable by date range and listing
- Payout requests with minimum threshold of 50 SAR
- Single active payout constraint — cannot request while a previous one is Pending/Processing
- Payout confirmation email on request

### Trusted Circles

- Community groups with optional **email domain validation** (e.g. `university.edu.sa`)
- Users can join/leave circles; marketplace can be filtered to circle-member owners
- Admin: create circles, manage membership, deactivate circles

---

## API Endpoints

### Auth — `/api/auth`

| Method | Path                   | Auth   | Description                                          |
| ------ | ---------------------- | ------ | ---------------------------------------------------- |
| `POST` | `/register`            | Public | Register + send verification email                   |
| `POST` | `/login`               | Public | Login, set refresh token cookie, return access token |
| `POST` | `/refresh`             | Cookie | Rotate refresh token, return new token pair          |
| `POST` | `/logout`              | Cookie | Revoke refresh token                                 |
| `GET`  | `/me`                  | JWT    | Current user profile                                 |
| `GET`  | `/verify-email?token=` | Public | Verify email via token link                          |
| `POST` | `/resend-verification` | Public | Resend verification email                            |

### Listings — `/api/listings`

| Method   | Path            | Auth         | Description                                |
| -------- | --------------- | ------------ | ------------------------------------------ |
| `POST`   | `/upload-photo` | JWT          | Upload listing photo to Azure Blob Storage |
| `GET`    | `/`             | Optional JWT | Browse marketplace with filters            |
| `GET`    | `/my`           | JWT          | Get own listings                           |
| `POST`   | `/`             | JWT          | Create listing                             |
| `GET`    | `/:id`          | Public       | Get listing detail                         |
| `PUT`    | `/:id`          | JWT (owner)  | Update listing                             |
| `DELETE` | `/:id`          | JWT (owner)  | Soft-delete listing                        |

### Bookings — `/api/bookings`

| Method | Path                       | Auth         | Description                                     |
| ------ | -------------------------- | ------------ | ----------------------------------------------- |
| `GET`  | `/my/renting`              | JWT          | Bookings as renter                              |
| `GET`  | `/my/lending`              | JWT          | Bookings as lender                              |
| `POST` | `/`                        | JWT          | Create booking + place Stripe hold              |
| `GET`  | `/:id`                     | JWT          | Get booking detail                              |
| `POST` | `/:id/approve`             | JWT (owner)  | Approve booking + capture Stripe charge         |
| `POST` | `/:id/reject`              | JWT (owner)  | Reject booking + release Stripe hold            |
| `POST` | `/:id/handover/pre-rental` | JWT (owner)  | Upload pre-rental condition photos (min 3)      |
| `POST` | `/:id/handover/received`   | JWT (renter) | Upload received-state photos + activate booking |

### Reviews — `/api/reviews`

| Method | Path                  | Auth   | Description                             |
| ------ | --------------------- | ------ | --------------------------------------- |
| `POST` | `/`                   | JWT    | Submit review (completed bookings only) |
| `GET`  | `/user/:userId`       | Public | Reviews for a user                      |
| `GET`  | `/listing/:listingId` | Public | Reviews for a listing                   |

### Disputes — `/api/disputes`

| Method | Path           | Auth  | Description                                  |
| ------ | -------------- | ----- | -------------------------------------------- |
| `POST` | `/`            | JWT   | File a dispute                               |
| `GET`  | `/my`          | JWT   | My disputes                                  |
| `GET`  | `/`            | Admin | All disputes (filter by `?status=`)          |
| `GET`  | `/:id`         | JWT   | Dispute detail                               |
| `PUT`  | `/:id/status`  | Admin | Mark as UnderReview                          |
| `PUT`  | `/:id/resolve` | Admin | Resolve with ruling + optional Stripe refund |

### Reports — `/api/reports`

| Method | Path           | Auth  | Description                                    |
| ------ | -------------- | ----- | ---------------------------------------------- |
| `POST` | `/`            | JWT   | File a listing report                          |
| `GET`  | `/my`          | JWT   | My reports                                     |
| `GET`  | `/`            | Admin | All reports (filter by `?status=&listingId=`)  |
| `GET`  | `/:id`         | Admin | Report detail with full audit log              |
| `PUT`  | `/:id/status`  | Admin | Mark as UnderReview                            |
| `PUT`  | `/:id/resolve` | Admin | Resolve with action + optional listing removal |

### Earnings — `/api/earnings`

| Method | Path            | Auth   | Description                          |
| ------ | --------------- | ------ | ------------------------------------ |
| `GET`  | `/summary`      | Lender | Earnings summary + monthly breakdown |
| `GET`  | `/transactions` | Lender | Paginated transaction history        |
| `POST` | `/payout`       | Lender | Request payout                       |
| `GET`  | `/payouts`      | Lender | Payout request history               |

### Circles — `/api/circles`

| Method   | Path                   | Auth   | Description         |
| -------- | ---------------------- | ------ | ------------------- |
| `GET`    | `/`                    | Public | List active circles |
| `GET`    | `/:id`                 | Public | Circle detail       |
| `POST`   | `/:id/join`            | JWT    | Join circle         |
| `POST`   | `/:id/leave`           | JWT    | Leave circle        |
| `POST`   | `/`                    | Admin  | Create circle       |
| `GET`    | `/:id/members`         | Admin  | List circle members |
| `DELETE` | `/:id/members/:userId` | Admin  | Remove member       |
| `PATCH`  | `/:id/deactivate`      | Admin  | Deactivate circle   |

---

## Data Models

<details>
<summary><strong>User</strong></summary>

| Field               | Type       | Notes                           |
| ------------------- | ---------- | ------------------------------- |
| `name`              | String     |                                 |
| `email`             | String     | Unique                          |
| `passwordHash`      | String     | `select: false`                 |
| `phone`             | String     | Optional                        |
| `avatar`            | String     | URL                             |
| `roles`             | String[]   | `Renter` \| `Lender` \| `Admin` |
| `bio`               | String     |                                 |
| `verified`          | Boolean    | Must be `true` before login     |
| `verificationToken` | String     | SHA-256 hashed, `select: false` |
| `isActive`          | Boolean    |                                 |
| `rating`            | Number     | Running average                 |
| `reviewCount`       | Number     |                                 |
| `trustedCircle`     | ObjectId[] | Circle memberships              |

</details>

<details>
<summary><strong>Listing</strong></summary>

| Field            | Type     | Notes                               |
| ---------------- | -------- | ----------------------------------- |
| `ownerId`        | ObjectId |                                     |
| `title`          | String   | Text-indexed                        |
| `category`       | Enum     | 9 types                             |
| `description`    | String   | Text-indexed                        |
| `specifications` | String   |                                     |
| `condition`      | Enum     | New / Like New / Good / Fair        |
| `dailyPrice`     | Number   | SAR                                 |
| `photos`         | String[] | Min 1                               |
| `status`         | Enum     | Active / Inactive / Deleted         |
| `blockedDates`   | Date[]   | Dates reserved by approved bookings |
| `rating`         | Number   |                                     |
| `reviewCount`    | Number   |                                     |

</details>

<details>
<summary><strong>Booking</strong></summary>

| Field                                                                  | Type     | Notes                                                          |
| ---------------------------------------------------------------------- | -------- | -------------------------------------------------------------- |
| `renterId` / `ownerId` / `listingId`                                   | ObjectId |                                                                |
| `startDate` / `endDate`                                                | Date     |                                                                |
| `totalDays` / `dailyPrice` / `subtotal` / `serviceFee` / `totalAmount` | Number   |                                                                |
| `serviceFeeRate`                                                       | Number   |                                                                |
| `status`                                                               | Enum     | Pending / Approved / Rejected / Active / Completed / Cancelled |
| `rejectionReason`                                                      | String   |                                                                |
| `stripe.paymentIntentId`                                               | String   |                                                                |
| `stripe.clientSecret`                                                  | String   | `select: false`                                                |
| `stripe.chargeStatus`                                                  | Enum     | hold / captured / released                                     |
| `handover.preRentalPhotos`                                             | String[] | Azure Blob URLs                                                |
| `handover.receivedPhotos`                                              | String[] | Azure Blob URLs                                                |
| `handover.status`                                                      | Enum     | pending / lender_done / completed                              |

</details>

<details>
<summary><strong>Review</strong></summary>

One review per booking (unique index on `bookingId`). Ratings: `starRating`, `equipmentCondition`, `lenderReliability` (all 1–5).

</details>

<details>
<summary><strong>Dispute</strong></summary>

Tracks `filedByRole`, `evidenceUrls[]`, `status` (Open / UnderReview / Resolved), `ruling` (RenterResponsible / LenderResponsible / NoFaultFound), `refundAmount`, and full resolution details.

</details>

<details>
<summary><strong>Report</strong></summary>

Tracks `reason`, `status`, `adminAction` (Dismiss / WarnLender / RemoveListing), and an embedded **immutable `auditLog[]`** with every action, performer, note, and timestamp.

</details>

---

## Business Logic

### Payment Flow (Stripe)

```
POST /bookings          →  PaymentIntent (capture_method: "manual")  →  card on hold
POST /:id/approve       →  captureHold()                             →  funds move
POST /:id/reject        →  cancelHold()                              →  hold released, no charge
PUT  /:id/resolve       →  issueRefund() if LenderResponsible        →  partial / full refund
```

### Email Automation (12 Templates)

| Trigger                    | Recipient                  |
| -------------------------- | -------------------------- |
| Registration               | Renter (verification link) |
| Booking created            | Lender (new request)       |
| Booking approved           | Renter (receipt)           |
| Booking rejected           | Renter (reason)            |
| Pre-rental photos uploaded | Renter (handover prompt)   |
| Booking completed          | Renter (review prompt)     |
| Dispute filed              | Both parties               |
| Dispute resolved           | Both parties               |
| Report filed               | Reporter (confirmation)    |
| WarnLender admin action    | Lender                     |
| RemoveListing admin action | Lender                     |
| Payout requested           | Lender (confirmation)      |

### Availability Checking

Date-range conflict detection queries `blockedDates` on the listing before allowing a new booking. Approved bookings push all dates in the range into `blockedDates`. Rejected/cancelled bookings pull them out.

---

## Admin Features

All admin endpoints require the `Admin` role.

| Area                   | Capabilities                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| **Dispute Mediation**  | View all disputes, set UnderReview, resolve with ruling, trigger Stripe refund, notify parties |
| **Content Moderation** | View all reports + audit logs, set UnderReview, dismiss / warn lender / remove listing         |
| **Circle Management**  | Create circles with email-domain rules, view members, remove members, deactivate circles       |

---

## Security

| Control                | Implementation                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Password hashing       | bcrypt; min 8 chars, requires uppercase + digit                                       |
| JWT access tokens      | HS256, 15 min expiry, carries `sub`/`email`/`roles[]`                                 |
| Refresh token rotation | 64-byte random hex, SHA-256 hashed in DB, rotated on every use                        |
| Token revocation       | Refresh tokens stored in DB; revoked on logout and rotation; TTL index auto-cleans    |
| Email verification     | SHA-256 hashed token, 24 h TTL, required before login                                 |
| Anti-enumeration       | Resend-verification returns `200` for unknown/verified emails                         |
| RBAC                   | Role array per user; `authorize()` middleware guards all sensitive routes             |
| Input validation       | Zod schemas on every route — `400` with structured field errors                       |
| Rate limiting          | 100 requests / 15 min per IP globally                                                 |
| Security headers       | Helmet (11+ headers including CSP, HSTS, X-Frame-Options)                             |
| CORS                   | Restricted to `FRONTEND_URL` only, credentials mode                                   |
| Body size              | `express.json` limited to 10 KB                                                       |
| File upload guard      | MIME type must be `image/*`; 10 MB max per file                                       |
| Sensitive fields       | `passwordHash`, `verificationToken`, `clientSecret` — `select: false` in Mongoose     |
| Ownership enforcement  | Every mutating operation verifies `ownerId === req.user.sub`                          |
| Payment integrity      | Stripe authorize-then-capture prevents unauthorized charges                           |
| Secrets management     | All secrets injected via Azure Container App secrets (not plain env vars)             |
| Env validation         | Zod schema validates all env vars at startup; process exits on missing/invalid config |

---

## External Integrations

### Stripe

- PaymentIntent with `capture_method: "manual"` for authorize-only holds
- Explicit capture on booking approval
- Cancellation on rejection
- Partial/full refunds on dispute resolution
- Currency: SAR (halalas as smallest unit)
- API version: `2026-03-25.dahlia`

### Azure Blob Storage

- UUID-based blob naming prevents path traversal and collisions
- Folder structure: `listings/`, `handovers/{bookingId}/pre/`, `handovers/{bookingId}/received/`
- Lazy client initialization (fails at runtime rather than startup if misconfigured)

### Nodemailer (SMTP)

- Transactional email for the full user journey (12 templates)
- Registration rollback: if verification email fails to send, the user record is deleted atomically

---

## Infrastructure

### Docker — Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM node:22-alpine AS build
# npm ci + tsc + tsc-alias → dist/

# Stage 2: Production
FROM node:22-alpine
# npm ci --omit=dev + dist/ only
# Exposes port 8080
```

### Azure — Bicep IaC (`infra/main.bicep`)

| Resource                 | Configuration                                                                                                                                       |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Azure Container Apps** | Consumption plan · 0.25 vCPU / 0.5 GiB RAM · scale-to-zero (`minReplicas: 0`)                                                                       |
| **Azure Cosmos DB**      | MongoDB API · free tier (400 RU/s, 5 GB) · one free tier per subscription                                                                           |
| **Azure Blob Storage**   | Listing photos + booking handover photos                                                                                                            |
| **Secrets**              | MongoDB URI, JWT secret, SMTP credentials, Azure Storage connection string, Stripe key — all injected as Container App secrets via Bicep parameters |

All infrastructure is codified in `infra/main.bicep` and deployable with a single `az deployment` command.

---

## Local Development

### Prerequisites

- Node.js 22+
- MongoDB (local or Atlas)
- Stripe account (test mode)
- SMTP credentials (e.g. Gmail app password or Mailtrap)
- Azure Storage account (or Azurite emulator)

### Setup

```bash
git clone https://github.com/MoathEssa/equip-share-backend.git
cd equip-share-backend
npm install
cp .env.example .env   # fill in values
npm run dev
```

The dev server watches `src/` and `.env` for changes and hot-reloads via `tsx`.

### Available Scripts

```bash
npm run dev      # Development server with hot-reload (nodemon + tsx)
npm run build    # Compile TypeScript → dist/ (tsc + tsc-alias)
npm start        # Run compiled dist/server.js
npm run lint     # Type-check without emitting (tsc --noEmit)
```

---

## Environment Variables

| Variable                          | Description                           |
| --------------------------------- | ------------------------------------- |
| `PORT`                            | Server port (default `8080`)          |
| `NODE_ENV`                        | `development` \| `production`         |
| `MONGODB_URI`                     | MongoDB / Cosmos DB connection string |
| `JWT_SECRET`                      | Secret for signing JWT access tokens  |
| `JWT_EXPIRES_IN`                  | Access token expiry (e.g. `15m`)      |
| `JWT_REFRESH_EXPIRES_IN`          | Refresh token expiry (e.g. `7d`)      |
| `FRONTEND_URL`                    | Allowed CORS origin                   |
| `SMTP_HOST`                       | SMTP server host                      |
| `SMTP_PORT`                       | SMTP server port                      |
| `SMTP_USER`                       | SMTP username                         |
| `SMTP_PASS`                       | SMTP password                         |
| `SMTP_FROM`                       | From address for outgoing emails      |
| `AZURE_STORAGE_CONNECTION_STRING` | Azure Blob Storage connection string  |
| `AZURE_STORAGE_CONTAINER_NAME`    | Blob container name                   |
| `STRIPE_SECRET_KEY`               | Stripe secret key                     |

All variables are validated at startup with a Zod schema — the process exits immediately on missing or invalid config.

---

## CI/CD

The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that:

1. **Triggers** on every push to `main`
2. **Builds** the Docker image
3. **Pushes** to a container registry
4. **Deploys** to Azure Container Apps

### Workflow Setup

After cloning, update the remote:

```bash
git remote add origin https://github.com/MoathEssa/equip-share-backend.git
git branch -M main
git push -u origin main
```

Configure the following **GitHub Actions secrets** in your repository settings (`Settings → Secrets and variables → Actions`):

| Secret                  | Description                                            |
| ----------------------- | ------------------------------------------------------ |
| `AZURE_CREDENTIALS`     | Service principal JSON from `az ad sp create-for-rbac` |
| `REGISTRY_LOGIN_SERVER` | ACR login server (e.g. `myregistry.azurecr.io`)        |
| `REGISTRY_USERNAME`     | ACR username                                           |
| `REGISTRY_PASSWORD`     | ACR password                                           |
| `RESOURCE_GROUP`        | Azure resource group name                              |
| `CONTAINER_APP_NAME`    | Azure Container App name                               |

---

## Project Structure

```
├── src/
│   ├── app.ts                   # Express app setup (middleware, routes, docs)
│   ├── server.ts                # Entry point — binds port, connects DB
│   ├── config/
│   │   ├── database.ts          # Mongoose connection
│   │   ├── env.ts               # Zod-validated environment config
│   │   └── openapi/             # OpenAPI spec builders per module
│   ├── modules/
│   │   ├── auth/                # Authentication & identity
│   │   ├── booking/             # Rental lifecycle + Stripe
│   │   ├── circle/              # Trusted community circles
│   │   ├── dispute/             # Dispute mediation
│   │   ├── earnings/            # Lender earnings & payouts
│   │   ├── listing/             # Equipment listings
│   │   ├── report/              # Content reporting & moderation
│   │   └── review/              # Reviews & ratings
│   └── shared/
│       ├── errors/              # AppError, error codes
│       ├── middleware/          # Auth, RBAC, validation, error handler
│       ├── services/
│       │   ├── email/           # Nodemailer SMTP service (12 templates)
│       │   ├── payment/         # Stripe service
│       │   └── storage/         # Azure Blob Storage service
│       ├── types/               # Express augmentation, pagination types
│       └── utils/               # Response helpers, async handler, logger
├── infra/
│   ├── Dockerfile               # Multi-stage production Docker build
│   └── main.bicep               # Azure infrastructure as code
├── docs/                        # Architecture and feature planning docs
├── package.json
└── tsconfig.json
```

---

## License

ISC
