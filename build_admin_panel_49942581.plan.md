---
name: Build Admin Panel
overview: Build a complete Next.js 16 admin panel for the Kerala dating app with Supabase backend, shadcn/ui components, and all 7 admin screens (Dashboard, Users, User Detail, Reports, Subscriptions, Notifications, Settings), deployed to Vercel.
todos:
  - id: scaffold-nextjs
    content: Create Next.js 16 project with create-next-app, install shadcn/ui v4, all dependencies (supabase, tanstack-table, recharts, zod, react-hook-form, lucide-react)
    status: completed
  - id: supabase-schema
    content: "Create full database schema via Supabase MCP apply_migration: all 14 tables with enums, indexes, RLS policies, and seed data for interests/feature_flags"
    status: completed
  - id: supabase-client
    content: Set up Supabase clients (server.ts, client.ts, admin.ts), proxy.ts auth guard, generated TypeScript types, constants/enums
    status: completed
  - id: layout-sidebar
    content: Build root layout, auth layout, dashboard layout with sidebar navigation, topbar with admin avatar/logout, and dark mode toggle
    status: completed
  - id: auth-login
    content: Build admin login page with email/password auth, admin_users role check in dashboard layout, redirect logic in proxy.ts
    status: completed
  - id: dashboard-page
    content: Build dashboard page with 6 KPI cards (DAU, MAU, signups, matches, revenue, premium users) and 4 Recharts charts (signups, matches, revenue, demographics)
    status: completed
  - id: users-table
    content: Build /users page with server-side paginated DataTable, search, filters (verified/premium/banned/gender/religion), column definitions, ban/unban quick actions
    status: completed
  - id: user-detail
    content: Build /users/[id] detail page with profile header, cultural info grid, photos grid with admin actions, activity log, reports against user, ban/verify/warn actions
    status: completed
  - id: reports-page
    content: Build /reports page with DataTable queue, dismiss/warn/ban actions per report, status badges, review workflow
    status: completed
  - id: subscriptions-page
    content: Build /subscriptions page with DataTable, revenue summary cards, plan/status filters, CSV export
    status: completed
  - id: notifications-page
    content: Build /notifications page with broadcast push form (title, body, segment targeting, schedule), preview card, recent broadcasts table
    status: completed
  - id: settings-page
    content: Build /settings page with feature flag toggles, app config number inputs (swipe limits, match expiry, radius), save to feature_flags table
    status: completed
  - id: server-actions
    content: Implement all server actions in lib/actions/ with Zod validation, admin auth checks, Supabase service role queries, revalidatePath
    status: completed
  - id: deploy-vercel
    content: Deploy to Vercel, configure environment variables, verify all pages work in production
    status: completed
isProject: false
---

# Build Admin Panel - Kerala Dating App

## Tech Stack

- **Next.js 16** (App Router, Turbopack, React 19.2, `proxy.ts` for auth)
- **TypeScript** (strict mode)
- **Tailwind CSS v4** + **shadcn/ui v4** (CLI, components, themes)
- **Supabase** (`@supabase/ssr` + `@supabase/supabase-js`) for auth, DB, realtime
- **TanStack Table v8** via shadcn data-table for user/report/subscription tables
- **Recharts v3.8** for dashboard KPI charts
- **Zod** for form validation
- **React Hook Form** for form state
- **Vercel** for deployment

## Project Structure

```
admin/
├── app/
│   ├── layout.tsx                  # Root layout: font, theme, sidebar
│   ├── proxy.ts                    # Next.js 16 proxy (replaces middleware)
│   ├── globals.css                 # Tailwind + shadcn CSS variables
│   ├── (auth)/
│   │   ├── login/page.tsx          # Admin email/password login
│   │   └── layout.tsx              # Centered auth layout (no sidebar)
│   └── (dashboard)/
│       ├── layout.tsx              # Sidebar + topbar layout
│       ├── page.tsx                # /dashboard - KPI cards + charts
│       ├── users/
│       │   ├── page.tsx            # /users - DataTable of all users
│       │   ├── columns.tsx         # Column defs: name, photo, verified, premium, status
│       │   └── [id]/
│       │       └── page.tsx        # /users/[id] - User detail (photos, reports, activity)
│       ├── reports/
│       │   ├── page.tsx            # /reports - Flagged profiles queue
│       │   └── columns.tsx         # Column defs: reporter, reported, reason, actions
│       ├── subscriptions/
│       │   ├── page.tsx            # /subscriptions - Revenue table
│       │   └── columns.tsx         # Column defs: user, plan, status, amount, dates
│       ├── notifications/
│       │   └── page.tsx            # /notifications - Broadcast push form
│       └── settings/
│           └── page.tsx            # /settings - Feature flags, app config
├── components/
│   ├── ui/                         # shadcn components (auto-generated)
│   ├── sidebar.tsx                 # App sidebar with nav links + logo
│   ├── topbar.tsx                  # Header with search, admin avatar, logout
│   ├── kpi-card.tsx                # Stat card: title, value, trend, icon
│   ├── charts/
│   │   ├── signups-chart.tsx       # Daily signups area chart
│   │   ├── matches-chart.tsx       # Matches per day bar chart
│   │   ├── revenue-chart.tsx       # Monthly revenue line chart
│   │   └── demographics-chart.tsx  # Religion/age/gender pie charts
│   ├── users/
│   │   ├── user-data-table.tsx     # Users DataTable (client component)
│   │   ├── user-detail-card.tsx    # Profile info card
│   │   ├── user-photos-grid.tsx    # Photos grid with verify/remove actions
│   │   └── user-activity-log.tsx   # Recent swipes, matches, reports timeline
│   ├── reports/
│   │   ├── reports-data-table.tsx  # Reports DataTable
│   │   └── report-actions.tsx      # Approve/dismiss/ban action buttons
│   ├── subscriptions/
│   │   └── subs-data-table.tsx     # Subscriptions DataTable
│   └── notifications/
│       └── broadcast-form.tsx      # Push notification form: title, body, segment
├── lib/
│   ├── supabase/
│   │   ├── server.ts               # createServerClient (for server components)
│   │   ├── client.ts               # createBrowserClient (for client components)
│   │   └── admin.ts                # Service role client (for admin actions)
│   ├── types/
│   │   └── database.ts             # Generated Supabase types
│   ├── utils.ts                    # cn() utility from shadcn
│   ├── constants.ts                # Enums: religions, castes, plans, report reasons
│   └── actions/
│       ├── users.ts                # Server actions: ban, verify, update user
│       ├── reports.ts              # Server actions: approve, dismiss report
│       ├── notifications.ts        # Server action: send broadcast push
│       └── settings.ts             # Server action: update feature flags
├── .env.local                      # Supabase + Razorpay env vars
├── components.json                 # shadcn config
├── next.config.ts                  # Next.js 16 config
├── tailwind.config.ts              # Tailwind config
├── tsconfig.json
└── package.json
```

## Database Schema (via Supabase MCP)

All tables will be created via `apply_migration` MCP tool. The full schema includes:

### Core Tables

**profiles** - Full Indian matrimonial fields

- `id` uuid PK (references auth.users)
- `full_name`, `date_of_birth`, `gender` (enum: male/female/non_binary)
- `phone`, `email`, `bio`
- Cultural: `religion`, `caste`, `sub_caste`, `star_nakshatra`, `mother_tongue`
- Physical: `height_cm` int
- Lifestyle: `drinking` (enum), `smoking` (enum), `diet` (enum), `has_kids` bool, `wants_kids` (enum), `has_pets` bool
- Professional: `education` (enum), `profession` text, `company` text, `income_range` (enum)
- Dating: `dating_goal` (enum), `location` geography(Point, 4326)
- AI: `interests_vector` vector(1536)
- Status: `is_premium` bool, `is_verified` bool, `is_banned` bool, `ban_reason` text, `last_active_at` timestamptz
- `created_at`, `updated_at`
- Indexes: `idx_profiles_location` (GiST), `idx_profiles_gender`, `idx_profiles_last_active`, `idx_profiles_religion`

**photos** - User photos (max 6)

- `id` uuid PK, `user_id` FK -> profiles, `url` text, `order_index` int (0-5), `is_primary` bool, `is_verified` bool, `created_at`
- Unique constraint: (user_id, order_index)

**swipes** - Like/nope/superlike actions

- `id` uuid PK, `swiper_id` FK, `swiped_id` FK, `direction` (enum: like/nope/super_like), `created_at`
- Unique constraint: (swiper_id, swiped_id)
- Index: `idx_swipes_swiped_direction` (swiped_id, direction)

**matches** - Mutual likes

- `id` uuid PK, `user1_id` FK, `user2_id` FK, `matched_at`, `expires_at`, `first_move_by` uuid nullable, `is_expired` bool, `is_active` bool
- Index: `idx_matches_users` (user1_id, user2_id)

**messages** - Chat messages

- `id` uuid PK, `match_id` FK -> matches, `sender_id` FK, `content` text, `type` (enum: text/gif/voice/image), `sent_at`, `read_at` nullable
- Index: `idx_messages_match_sent` (match_id, sent_at)

**blocks** - Block relationships

- `id` uuid PK, `blocker_id` FK, `blocked_id` FK, `created_at`
- Unique: (blocker_id, blocked_id)

**reports** - User reports

- `id` uuid PK, `reporter_id` FK, `reported_id` FK, `reason` (enum), `description` text, `status` (enum: pending/reviewed/dismissed/actioned), `reviewed_by` uuid nullable, `reviewed_at` nullable, `created_at`

**subscriptions** - Premium plans

- `id` uuid PK, `user_id` FK, `plan` (enum: gold/premium), `razorpay_subscription_id` text, `razorpay_payment_id` text, `amount_inr` int, `starts_at`, `ends_at`, `is_active` bool, `created_at`

**boosts** - Profile boosts

- `id` uuid PK, `user_id` FK, `started_at`, `ends_at`, `boost_type` (enum: standard/super), `is_active` bool

**prompts** - Bumble-style profile prompts

- `id` uuid PK, `user_id` FK, `prompt_question` text, `prompt_answer` text, `order_index` int
- Max 3 per user

**interests** - Interest catalog

- `id` uuid PK, `name` text, `emoji` text, `category` text

**profile_interests** - M2M join

- `profile_id` FK, `interest_id` FK, PK (profile_id, interest_id)

**feature_flags** - Admin-configurable flags

- `id` uuid PK, `key` text unique, `value` jsonb, `description` text, `updated_at`

**admin_users** - Admin access control

- `id` uuid PK (references auth.users), `role` (enum: super_admin/moderator/viewer), `created_at`

## Admin Auth Flow

1. `proxy.ts` checks if session cookie exists; redirects unauthenticated users to `/login`
2. Login page uses Supabase email/password auth (admin-only accounts)
3. After login, server component in `(dashboard)/layout.tsx` verifies user exists in `admin_users` table
4. Non-admin users get redirected to an unauthorized page

```
Browser -> proxy.ts (cookie check) -> (dashboard)/layout.tsx (admin role check) -> Page
```

## Screen Details

### 1. Dashboard (`/` -> redirects to `/dashboard`)

**KPI Cards (top row):**

- Daily Active Users (DAU) - query: count distinct `last_active_at` today
- Monthly Active Users (MAU) - count distinct `last_active_at` this month
- New Signups Today - count `profiles` created today
- Matches Today - count `matches` created today
- Revenue This Month - sum `subscriptions.amount_inr` this month
- Active Premium Users - count `subscriptions` where `is_active = true`

**Charts (2x2 grid):**

- Signups (last 30 days) - area chart via Recharts
- Matches per day (last 30 days) - bar chart
- Revenue trend (last 12 months) - line chart
- Demographics breakdown - pie charts (gender, religion, age brackets)

All data fetched server-side via Supabase service role client.

### 2. Users Table (`/users`)

**DataTable columns:** Avatar, Name, Age, Gender, Religion, Location, Verified badge, Premium badge, Status (active/banned), Last Active, Actions (view/ban)

**Features:**

- Server-side pagination (20 per page)
- Search by name/phone
- Filter by: verified, premium, banned, gender, religion
- Sort by: created_at, last_active_at, name
- Quick actions: Ban/unban toggle

### 3. User Detail (`/users/[id]`)

**Sections:**

- Profile header: primary photo, name, age, verification status, premium badge
- Info grid: all cultural fields, lifestyle, professional
- Photos grid: all photos with verify/remove buttons
- Prompts: display profile prompts
- Activity log: recent swipes count, matches count, reports received
- Reports against this user: mini table
- Admin actions: Ban user (with reason), Verify profile, Remove photos, Send warning

### 4. Reports Queue (`/reports`)

**DataTable columns:** Reporter (avatar + name), Reported User (avatar + name), Reason, Description preview, Status badge, Created date, Actions

**Actions per report:**

- View full detail (modal or expand row)
- Dismiss (mark as reviewed, no action)
- Warn user (send notification)
- Ban reported user (updates profiles.is_banned)
- Review cascades: update report status + optionally ban

### 5. Subscriptions (`/subscriptions`)

**DataTable columns:** User (avatar + name), Plan (Gold/Premium badge), Razorpay ID, Amount, Start Date, End Date, Status (active/expired/cancelled)

**Features:**

- Filter by plan type, status
- Revenue summary cards at top (total, this month, MRR)
- Export to CSV

### 6. Notifications (`/notifications`)

**Broadcast Push Form:**

- Title (text input, max 50 chars)
- Body (textarea, max 200 chars)
- Target segment: All users / Premium only / Inactive 7+ days / Custom filter
- Schedule: Send now / Schedule for later (date+time picker)
- Preview card showing how notification looks on device
- Send button with confirmation dialog

**Recent broadcasts table below form**

### 7. Settings (`/settings`)

**Feature Flags Section:**

- Toggle switches for: maintenance_mode, registration_open, boost_enabled, photo_verification_enabled
- JSON editor for complex flags

**App Config Section:**

- Free daily swipe limit (number input)
- Super like daily limit (number input)
- Match expiry hours (number input)
- Minimum age (number input)
- Maximum discovery radius km (number input)

All saved to `feature_flags` table via server actions.

## Server Actions (in `lib/actions/`)

Each action uses the Supabase service role client and includes:

- Zod input validation
- Admin role authorization check
- Audit logging (console for now)
- `revalidatePath()` for cache invalidation

Key actions:

- `banUser(userId, reason)` - Sets `is_banned`, creates admin note
- `unbanUser(userId)` - Clears ban
- `verifyProfile(userId)` - Sets `is_verified`
- `removePhoto(photoId)` - Deletes from storage + DB
- `reviewReport(reportId, action)` - Updates report status, optionally bans
- `sendBroadcast(title, body, segment)` - Calls Supabase edge function
- `updateFeatureFlag(key, value)` - Updates feature_flags table

## Setup Commands (sequential)

```bash
npx create-next-app@latest admin --yes
cd admin
npx shadcn@latest init
npx shadcn@latest add button card input label table badge dialog dropdown-menu select separator sheet tabs textarea toast avatar checkbox command popover calendar
npm install @supabase/supabase-js @supabase/ssr @tanstack/react-table recharts zod react-hook-form @hookform/resolvers date-fns lucide-react
```

## Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=<from Supabase MCP>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<from Supabase MCP>
SUPABASE_SERVICE_ROLE_KEY=<from Supabase project settings>
```

