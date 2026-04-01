# Technology Stack: PoultryManager OS

## 💻 Tech Stack Specification (2026 Gold Standard)

| Layer | Technology | Selection Rationale |
|-------|------------|---------------------|
| **Monorepo** | **Turborepo** | Standard for high-speed local development and shared packages. |
| **Frontend (Web)** | **Next.js 15 (App Router)** | Server Components for low-latency dashboard loads over poor connections. |
| **Frontend (Mobile)** | **Expo 51 (React Native)** | Cross-platform (iOS/Android) with robust offline SQLite support. |
| **Backend / DB** | **Supabase (PostgreSQL)** | All-in-one Auth, Real-time DB, and Global Edge Functions. |
| **State & Data** | **TanStack Query v5** | Automatic caching and "Offline-then-Sync" synchronization logic. |
| **AI Vision** | **GPT-4o-mini (Vision)** | Sub-1s character error rate < 2% for handwritten records. |
| **USSD Gateway** | **Africa's Talking API** | Local leader in Nigeria for USSD and bulk SMS connectivity. |
| **WhatsApp API** | **Twilio Messaging** | Proven reliability and SDK for structured chat logic. |
| **Payments** | **Paystack** | Primary regional payments support for Nigerian NGN bank transfers. |

## 📦 Core Package Map

- **`apps/web`**: Next.js 15 dashboard.
- **`apps/mobile`**: Expo 51 farmer app.
- **`packages/db`**: Drizzle/Prisma schema and shared database utils.
- **`packages/api`**: Shared types, Zod schemas, and TRPC/Server Action logic.
- **`packages/ui`**: Shared UI component library using TailwindCSS/NativeWind.
- **`packages/ai`**: Modular "Vision-Intake" service.
