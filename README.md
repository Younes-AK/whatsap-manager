
# WhatsApp Order Management SaaS

A production-ready Order Management System built with Next.js 14, Tailwind CSS, Prisma, and NextAuth.js.

## Features

- **Dashboard**: Overview of sales, orders, and customers.
- **Order Management**: Create, view, and manage orders.
- **WhatsApp Integration**: Send and receive messages via Meta Cloud API.
- **Authentication**: Secure login for business owners.
- **Responsive Design**: Optimized for desktop and mobile.

## Getting Started

### Prerequisites

- Node.js 18+
- Docker & Docker Compose (for PostgreSQL)

### Installation

1.  **Clone and Install Dependencies**
    ```bash
    npm install
    ```

2.  **Environment Setup**
    Copy `.env` example (created automatically) and update credentials:
    - `DATABASE_URL`: Connection string for PostgreSQL.
    - `NEXTAUTH_SECRET`: Generate using `openssl rand -base64 32`.
    - `WHATSAPP_ACCESS_TOKEN`: From Meta Developer Portal.
    - `WHATSAPP_PHONE_NUMBER_ID`: From Meta Developer Portal.

3.  **Start Database**
    ```bash
    docker compose up -d
    ```

4.  **Initialize Database**
    ```bash
    npx prisma db push
    ```

5.  **Run Development Server**
    ```bash
    npm run dev
    ```

    Open [http://localhost:3000](http://localhost:3000) to view the app.

## Project Structure

- `app/`: Next.js App Router pages and layouts.
- `components/`: Reusable UI components.
- `lib/`: Utility functions (Prisma, WhatsApp, utils).
- `prisma/`: Database schema.

## Deployment

Deploy easily to Vercel:
1.  Push to GitHub.
2.  Import project in Vercel.
3.  Add Environment Variables.
4.  Deploy.

Note: For production database, use a managed PostgreSQL service (e.g., Supabase, Neon, Vercel Postgres).
