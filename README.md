<a name="readme-top"></a>

# DokuGo - Gamified Language Learning

Learn Japanese, English, Chinese, and Korean through short daily battles.

**Vietnamese Tagline:** Học Nhật, Anh, Trung, Hàn mỗi ngày qua các thử thách ngắn.

<!-- Table of Contents -->
<details>
<summary>

# 📖 Table of Contents

</summary>

- [About](#about)
- [Features](#features)
- [Folder Structure](#folder-structure)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)
- [Contribute](#contribute)
- [License](#license)

</details>

## About

**DokuGo** is a gamified language learning platform designed for Vietnamese learners who want to master:
- 🇯🇵 Japanese
- 🇬🇧 English
- 🇨🇳 Chinese
- 🇰🇷 Korean

The app combines engaging gamification mechanics with structured language lessons, allowing users to learn through short daily challenges and battles. Earn points, unlock achievements, track progress, and compete on leaderboards as you master new languages.

## Features

✨ **Gamified Learning Experience**
- Short, daily language challenges
- Battle-based learning mechanics
- Hearts system for engagement
- Streaks and progress tracking
- Leaderboards and rankings

📚 **Structured Curriculum**
- Multi-unit courses for each language
- Themed lessons (Nouns, Verbs, Adjectives, Phrases, Sentences)
- Progressive difficulty levels
- Multiple challenge types

🎁 **Progression & Rewards**
- XP-based progression system
- In-app currency and shop
- Quests and daily challenges
- Achievement tracking

🛠️ **Admin Dashboard**
- Content management
- Course and lesson creation
- Challenge authoring
- User progress monitoring

## Folder Structure

```bash
dokugo/
  ├── actions/
  │   ├── challenge-progress.ts
  │   ├── user-progress.ts
  │   └── user-subscription.ts
  ├── app/
  │   ├── (auth)/              # Authentication pages
  │   ├── (main)/              # Main app routes
  │   ├── (marketing)/         # Marketing pages
  │   ├── admin/               # Admin dashboard
  │   ├── api/                 # API routes
  │   ├── lesson/              # Lesson pages
  │   ├── globals.css
  │   └── layout.tsx
  ├── components/
  │   ├── modals/              # Modal dialogs
  │   ├── ui/                  # UI components
  │   └── [component files]
  ├── config/
  │   └── index.ts             # App configuration
  ├── db/
  │   ├── drizzle.ts           # Database client
  │   ├── queries.ts           # Database queries
  │   └── schema.ts            # Database schema
  ├── lib/
  │   ├── admin.ts             # Admin utilities
  │   ├── stripe.ts            # Stripe integration
  │   └── utils.ts             # Helper utilities
  ├── public/                  # Static assets
  ├── scripts/
  │   └── prod.ts              # Database seeding script
  ├── store/                   # Zustand stores
  └── [config files]
```

## Getting Started

### Prerequisites
- **Git** and **Node.js** (v18+)
- **bun** package manager
- PostgreSQL database (via Neon)
- Clerk account (authentication)
- Stripe account (payments)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/dokugo.git
   cd dokugo
   ```

2. **Create `.env` file** in the root directory with the following:
   ```env
   # Telemetry
   NEXT_TELEMETRY_DISABLED=1

   # Clerk Auth
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
   CLERK_SECRET_KEY=sk_test_...

   # Neon PostgreSQL Database
   DATABASE_URL="postgresql://<user>:<password>@<host>:<port>/dokugo?sslmode=require"

   # Stripe
   STRIPE_API_SECRET_KEY=sk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...

   # App Configuration
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   CLERK_ADMIN_IDS="user_..."
   ```

3. **Install dependencies:**
   ```bash
   bun install --legacy-peer-deps
   ```

4. **Set up the database:**
   ```bash
   bun run db:push
   ```

5. **Seed the database with courses and lessons:**
   ```bash
   bun run db:prod
   ```

6. **Start the development server:**
   ```bash
   bun run dev
   ```

   The app will be available at `http://localhost:3000`

### Environment Variables Reference

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Public Clerk key (Client-side) |
| `CLERK_SECRET_KEY` | Secret Clerk key (Server-side) |
| `DATABASE_URL` | PostgreSQL connection string |
| `STRIPE_API_SECRET_KEY` | Stripe secret API key |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret |
| `NEXT_PUBLIC_APP_URL` | Public application URL |
| `CLERK_ADMIN_IDS` | Admin user IDs (comma-separated) |

## Tech Stack

**Frontend:**
- [React](https://react.dev/) - UI library
- [Next.js](https://nextjs.org/) - React framework
- [TypeScript](https://www.typescriptlang.org/) - Type safety
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [shadcn/ui](https://ui.shadcn.com/) - UI components
- [Lucide React](https://lucide.dev/) - Icons

**Backend:**
- [Next.js API Routes](https://nextjs.org/docs/api-routes/introduction) - Serverless functions
- [Drizzle ORM](https://orm.drizzle.team/) - Database ORM
- [PostgreSQL](https://www.postgresql.org/) - Database
- [Neon](https://neon.tech/) - PostgreSQL hosting

**Authentication & Payments:**
- [Clerk](https://clerk.com/) - Authentication
- [Stripe](https://stripe.com/) - Payment processing

**Deployment:**
- [Vercel](https://vercel.com/) - App hosting

**Development:**
- [ESLint](https://eslint.org/) - Code linting
- [Prettier](https://prettier.io/) - Code formatting

## Core Commands

```bash
# Development
bun run dev           # Start dev server with Turbopack
bun run build         # Build for production
bun run start         # Start production server

# Database
bun run db:push       # Push schema changes to database
bun run db:prod       # Seed database with courses/lessons
bun run db:studio     # Open Drizzle Studio for DB management

# Code Quality
bun run lint          # Run ESLint
bun run lint:fix      # Fix ESLint issues
bun run format        # Check formatting with Prettier
bun run format:fix    # Fix formatting with Prettier
```

## Project Structure Notes

- **Database:** Uses Drizzle ORM with PostgreSQL (Neon)
- **Authentication:** Clerk handles user auth and session management
- **Payments:** Stripe integration for premium features
- **State Management:** Zustand for client-side stores
- **UI Components:** shadcn/ui built on Radix UI

## Supported Languages

DokuGo currently supports learning:
1. **Japanese** (日本語)
2. **English** (英語)
3. **Chinese** (中文)
4. **Korean** (한국어)

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for more details.

## Code of Conduct

This project and everyone participating in it is governed by the [DokuGo Code of Conduct](./CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## Support

If you have questions or need help:
- Open an issue on [GitHub Issues](https://github.com/yourusername/dokugo/issues)
- Check existing documentation

---

<div align="center">

**Happy Learning with DokuGo! 🚀**

[Back to top](#readme-top)

</div>
