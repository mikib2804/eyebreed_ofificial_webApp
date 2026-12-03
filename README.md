<div align="center">

# EYEBREED Official

### A modern, bilingual fashion commerce platform

A full-stack e-commerce experience built for EYEBREED using Next.js, React, TypeScript, PostgreSQL, Prisma, Stripe, and Tailwind CSS.

[Visit EYEBREED](https://shop.eyebreedofficial.com)

</div>

---

## About the project

EYEBREED Official is a production-focused fashion storefront and management platform.

It combines a responsive customer experience with a complete administration system for managing products, inventory, orders, pre-orders, customers, discounts, email campaigns, contact requests, and website maintenance.

The application supports both Hebrew and English, including RTL layouts and localized customer experiences.

## Main features

### Storefront

- Responsive luxury-fashion interface
- Hebrew and English language support
- Full RTL layout support
- Product collections, variants, sizes, and colors
- Multi-currency product pricing
- Persistent shopping cart
- Customer wishlist
- Product inventory validation
- Pre-order and waitlist flows
- Size guide and product recommendations
- Instagram media integration
- Accessibility controls
- SEO-friendly metadata and server rendering

### Customer accounts

- Email and password registration
- Google OAuth authentication
- Email verification and password recovery
- Personal profile management
- Marketing-email preferences
- Saved delivery addresses
- Order history and order details
- Wishlist management
- Active pre-order tracking
- Secure session invalidation after sensitive changes

### Checkout and payments

- Server-authoritative price calculation
- Discount and promotion validation
- Shipping and free-shipping rules
- Stripe Checkout integration
- Signed Stripe webhook processing
- Payment amount verification
- Inventory reduction after verified payment
- Order history and payment status tracking
- Optional Bit/WhatsApp order flow

### Administration dashboard

The protected administration dashboard includes:

- Product and product-variant management
- Inventory adjustments and history
- Order and shipping management
- Pre-order lifecycle management
- Customer and waitlist management
- Discount codes and automatic promotions
- Contact-message inbox and replies
- Store settings
- Shipping configuration
- Scheduled maintenance notices
- Printable product and order reports
- Administrative audit logging

### Email announcements

Administrators can create and send branded announcements to:

- Registered customers who accepted marketing emails
- Active pre-order customers
- Pre-order waitlist members
- Individually selected recipients

The announcement system includes:

- Hebrew and English messages
- Recipient search and individual selection
- Automatic email-address deduplication
- Marketing-consent validation
- Unsubscribe links
- Styled confirmation modal
- Batched email delivery
- Automatic continuation when an individual email fails
- Retry-safe delivery that skips emails already sent successfully
- Delivery summaries and failure reporting

### Transactional email

The platform can deliver branded emails for:

- Account registration
- Password recovery
- Email-address verification
- Order confirmation
- Payment failure
- Order processing
- Shipment and delivery updates
- Contact-request confirmation and replies
- Pre-order availability
- Discount campaigns
- Administrative announcements

## Technology stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 App Router |
| UI | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | PostgreSQL |
| ORM | Prisma 6 |
| Authentication | Auth.js / NextAuth |
| Payments | Stripe |
| Email | Nodemailer with SMTP/Gmail |
| Validation | Zod |
| Animation | Framer Motion |
| Icons | Lucide React and React Icons |
| Testing | Node Test Runner and TSX |
| Deployment | Docker, Nginx, systemd, Oracle Cloud |

## Security and reliability

The project includes several security-focused protections:

- Role-based customer and administrator access
- Server-side authorization on protected API routes
- Same-origin mutation protection
- Request-body size limits
- Rate limiting
- Zod request validation
- Password hashing with bcrypt
- Signed Stripe webhook verification
- Server-calculated prices and discounts
- Idempotent email and webhook processing
- Secure unsubscribe tokens
- Database transactions for critical operations
- Administrative audit logs
- Maintenance protection for checkout operations

## Getting started

### Requirements

Install the following before starting:

- Node.js 20 or newer
- npm
- PostgreSQL
- A Google OAuth application, if Google login is required
- A Stripe test account, if Stripe Checkout is enabled
- An SMTP account for email delivery

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the provided example file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure at least the following values:

```env
DATABASE_URL=
DIRECT_URL=

AUTH_SECRET=
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
AUTH_TRUST_HOST=true

NEXT_PUBLIC_APP_URL=http://localhost:3000
```

The complete list, including Stripe, SMTP, Instagram, and cron settings, is documented in `.env.example`.

Never commit real credentials or production secrets.

### 4. Generate the Prisma client

```bash
npx prisma generate
```

### 5. Create the database

For development:

```bash
npm run db:migrate -- --name init
```

Alternatively, synchronize the schema without creating a migration:

```bash
npm run db:push
```

### 6. Seed the database

```bash
npm run db:seed
```

### 7. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Creating an administrator

First, register a normal customer account. Then run:

```bash
npm run admin:role -- --email admin@example.com --role ADMIN --confirm
```

Sign out and sign in again, then open:

```text
http://localhost:3000/admin
```

To revoke administrator access:

```bash
npm run admin:role -- --email admin@example.com --role CUSTOMER --confirm
```

Every role change is recorded in the audit log.

## Email configuration

Generic SMTP settings take priority:

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=
SMTP_PASSWORD=

EMAIL_FROM=EYEBREED <hello@example.com>
EMAIL_REPLY_TO=
ADMIN_NOTIFICATION_EMAIL=
EMAIL_UNSUBSCRIBE_SECRET=
```

Gmail App Passwords are also supported:

```env
GMAIL_USER=
GMAIL_APP_PASSWORD=
```

Verify the configuration with:

```bash
npm run smtp:verify
```

Send a test email with:

```bash
npm run smtp:smoke
```

## Stripe configuration

Stripe Checkout is disabled by default.

To enable test-mode checkout:

```env
STRIPE_MODE=test
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_CHECKOUT_ENABLED=true
```

Use test credentials until the complete production checkout flow has been reviewed.

## Available commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma Client and build for production |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript validation |
| `npm test` | Run the automated test suite |
| `npm run check` | Run type checking and tests |
| `npm run check:deploy` | Validate production configuration |
| `npm run db:push` | Synchronize the Prisma schema |
| `npm run db:migrate` | Create a development migration |
| `npm run db:seed` | Seed the database |
| `npm run db:inventory` | Inspect database inventory |
| `npm run smtp:verify` | Verify SMTP connectivity |
| `npm run smtp:smoke` | Send a test email |
| `npm run admin:role` | Grant or revoke administrator access |
| `npm run account:link-records` | Link verified customers to existing records |

## Project structure

```text
app/
├── account/             Customer account pages
├── admin/               Administration dashboard
├── api/                 API route handlers
├── checkout/            Checkout result pages
└── products/            Product pages

components/
├── admin-*              Administration components
├── checkout-*           Checkout interface
├── product-*            Product presentation
└── store-provider.tsx   Store, locale, currency, and cart state

lib/
├── email.ts             Transactional and campaign email delivery
├── cart-quote.ts        Trusted pricing and promotion calculations
├── maintenance.ts       Maintenance scheduling and protection
├── request-security.ts  Mutation security checks
└── validation.ts        Shared validation rules

prisma/
├── schema.prisma        Database schema
├── migrations/          Database migrations
└── seed.ts              Development seed data

tests/                   Automated tests
docs/                    Deployment and integration documentation
deploy/                  Docker, Nginx, systemd, and firewall files
scripts/                 Maintenance and operational scripts
```

## Quality checks

Before opening a pull request or deploying:

```bash
npm run typecheck
npm test
npm run lint
npm run build
npm run check:deploy
```

## Deployment

Production deployment documentation is available in:

- [`docs/VPS_NGINX_DEPLOYMENT.md`](docs/VPS_NGINX_DEPLOYMENT.md)
- [`docs/ORACLE_CLOUD_DOCKER_DEPLOYMENT.md`](docs/ORACLE_CLOUD_DOCKER_DEPLOYMENT.md)
- [`docs/DEPLOYING_UPDATES.md`](docs/DEPLOYING_UPDATES.md)
- [`docs/deployment-checklist.md`](docs/deployment-checklist.md)
- [`docs/TECH_STACK.md`](docs/TECH_STACK.md)

The application supports:

- Docker and Docker Compose
- Direct Node.js deployment with systemd
- Nginx reverse proxy
- Let’s Encrypt HTTPS
- PostgreSQL production migrations
- Health checks and rollback procedures

## Production checklist

Before enabling the production store:

- Configure production database credentials
- Generate strong authentication and unsubscribe secrets
- Configure the correct Google OAuth callback URL
- Verify SMTP delivery
- Verify Stripe webhook signatures
- Test checkout using Stripe test mode
- Run database migrations
- Run the full automated test suite
- Confirm HTTPS and proxy headers
- Verify administrator permissions
- Review shipping, discounts, and inventory
- Test transactional and announcement emails
- Create a database backup

## Brand

EYEBREED is built around individuality, creative expression, and elevated everyday clothing.

> More than clothing — a way to express who you are without compromise.

---

<div align="center">

Built for **EYEBREED**

[Website](https://eyebreedofficial.com)

</div>
