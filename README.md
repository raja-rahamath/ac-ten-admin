# ac-ten-admin

Tenant Admin Portal for subscription and billing management.

## Overview

Tenant owner dashboard for:
- Subscription management (upgrade/downgrade)
- Invoice and billing history
- Payment method management
- Account settings

## Port

- **3003** (Development)

## Tech Stack

- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS

## Setup

```bash
pnpm install
cp .env.example .env
pnpm dev
```

## Related Repos

| Repo | Description |
|------|-------------|
| ac-ten-api | Tenant API |
| ac-prd-admin-api | Product Admin API |
