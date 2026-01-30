# Solflip - Provably Fair Solana Gaming Platform

## Overview

Solflip is a provably fair cryptocurrency gambling platform built around Solana-themed games. The application features a coinflip game as the primary experience, with additional games like Blackjack and Mines. Users can register, manage balances, place bets, and chat with other players in real-time.

The stack is a full-stack TypeScript application with React frontend, Express backend, and PostgreSQL database using Drizzle ORM.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state, local React state for UI
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style)
- **Animations**: Framer Motion for game animations (coin flip, card deals)
- **Forms**: React Hook Form with Zod validation
- **Build Tool**: Vite with custom plugins for Replit integration

### Backend Architecture
- **Framework**: Express 5 on Node.js
- **Authentication**: Passport.js with local strategy, session-based auth using express-session
- **Password Security**: scrypt hashing with timing-safe comparison
- **Session Storage**: PostgreSQL-backed sessions via connect-pg-simple
- **API Design**: RESTful endpoints defined in shared/routes.ts with Zod schema validation

### Data Storage
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with drizzle-zod for schema-to-validation integration
- **Schema Location**: shared/schema.ts (shared between frontend and backend)
- **Migrations**: Drizzle Kit with push command (`npm run db:push`)

### Key Data Models
- **users**: id, username, password (hashed), balance, isAdmin, chatBanned, bettingBanned, chatTimeoutUntil, createdAt
- **games**: id, userId, type (coinflip/blackjack/mines), betAmount, result, payout, status, gameData (JSONB), createdAt
- **transactions**: id, userId, amount, type (deposit/withdraw), status (completed/pending/rejected), txSignature (Solana tx), walletAddress, createdAt
- **chatMessages**: id, userId, content, createdAt

### Authentication Flow
1. User registers/logs in via `/api/register` or `/api/login`
2. Session created and stored in PostgreSQL
3. Authenticated requests include session cookie
4. `/api/user` endpoint returns current user or 401

### Game Logic
- Coinflip: Server-side random generation, immediate balance deduction, result calculation, payout on win
- Games are recorded with full state in JSONB `gameData` column for auditability

### Real-time Features
- Chat uses polling (2-second interval) for MVP simplicity
- No WebSocket implementation currently

### Build Process
- Development: `npm run dev` runs tsx with Vite middleware for HMR
- Production: `npm run build` uses esbuild for server bundle, Vite for client
- Server bundles common dependencies to reduce cold start time

## External Dependencies

### Database
- **PostgreSQL**: Required, connection via `DATABASE_URL` environment variable
- Session table auto-created by connect-pg-simple

### Third-Party Services
- **Solana Blockchain**: Real SOL deposits via Phantom wallet integration
  - Deposits sent to house wallet (VITE_HOUSE_WALLET_ADDRESS)
  - Uses Helius RPC endpoint (VITE_SOLANA_RPC_URL) for reliable mainnet access
  - Transaction signatures stored in database for verification

### Admin Features
- Admin panel at /admin route (accessible by users with isAdmin=true)
- **User management**: view all users, edit balance, toggle admin status, delete users
- **User moderation**: Ban from chat, ban from betting, set chat timeout (5min to 24hrs), remove timeout
- **Withdrawal processing**: All withdrawals are 100% manual - users request withdrawal with wallet address, admin sees pending withdrawals, can approve or reject
- **Transaction audit**: view all transactions with Solana tx signatures and wallet addresses
- Links to Solscan for transaction verification

### Chat Features
- Collapsible chat panel on left side with arrow toggle button
- Chat is closed by default when users first open the site
- Users can open/close chat on any page
- Server-side enforcement of chat bans and timeouts
- Server-side enforcement of betting bans on all games

### Mobile Responsiveness
- Navigation header responsive with mobile game icons and compact balance display
- Chat panel sized appropriately for mobile screens
- Admin panel tables with horizontal scroll and hidden columns on mobile
- All dialogs and forms optimized for mobile viewport

### Key NPM Packages
- **@tanstack/react-query**: Server state management
- **drizzle-orm / drizzle-kit**: Database ORM and migrations
- **passport / passport-local**: Authentication
- **express-session / connect-pg-simple**: Session management
- **framer-motion**: Animations
- **zod**: Schema validation (shared between client/server)
- **shadcn/ui components**: Full suite via @radix-ui primitives

### Environment Variables Required
- `DATABASE_URL`: PostgreSQL connection string
- `SESSION_SECRET`: Optional, defaults to "r3pl1t" (should be set in production)