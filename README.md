# Supplier–Company Marketplace: 1‑Week MVP (README‑Ready)

*Version* 0.2 · *Date* 2025‑08‑11

A lightweight mobile marketplace where **companies** post projects and **suppliers** bid. Companies must upload a verification document and be approved before posting. This spec is intentionally lean, production‑safe, and optimized for a one‑week build with Expo + Supabase.

---

## 1) Goals

* **Ship in 7 days** on **iOS & Android** from one codebase (Expo managed).
* **Auth** with **Sign Up + Sign In (email + password)**, email verification enabled, role capture (company/supplier). *(2FA optional post‑MVP).*
* **Company verification** via **one‑time onboarding** (wizard), with status visible later in Profile/Home—**no dedicated tab**.
* **Projects**: create/list/view; company can **award** a bid.
* **Bids**: suppliers browse open projects, place **one bid per project**.
* **Security**: Row‑Level Security (RLS) on all tables; private Storage; simple, auditable rules.
* **UX**: accessible, fast, clear user flows with empty/error states.

Out of scope for MVP (defer): push notifications, payments/escrow, chat, analytics, deep links, rich admin panel (we’ll approve in Supabase UI this week).

---

## 2) Tech Stack

* **Mobile App**: Expo (managed), **Expo Router**, **TypeScript (Yes)**
* **UI**: **React Native Paper** (chosen) + @shopify/flash‑list for performant lists
* **Data Layer**: Supabase JS client + **React Query**
* **Backend**: Supabase (Postgres, Auth, Storage, RLS). Optional RPC/Edge Functions for atomic actions

Why this stack: fastest path for a web dev, minimal infra, real production primitives (Postgres, RLS, transactions), excellent DX. Paper gives accessible, production‑ready components without heavy theming work.

---

## 3) Navigation & Screens (simple, scalable)

Use **role‑based tab bars** with per‑role stacks. Routes use Expo Router.

### Tabs

* **Company tabs**: `Home` · `Projects` · `Profile`  *(Verification is a one‑time onboarding step and a banner/action on Home afterwards.)*
* **Supplier tabs**: `Browse` · `My Bids` · `Profile`

### Screens (MVP)

* **Auth**

  * `Auth › Welcome` — choose **Sign Up** or **Sign In**
  * `Auth › Sign Up` — email + password + password rules
  * `Auth › Email Verify` — prompt after sign up (open mailbox; continue when confirmed)
  * `Auth › Sign In` — email + password
  * `Auth › Profile Setup` — name + **role** (company/supplier)
  * `Onboarding › Company Verification` — upload doc (PDF/image), submit; shows **pending** banner on Home
* **Company**

  * `Home` — cards: **Continue Verification** (if pending), **New Project**, **My Projects**
  * `Projects › New` — create project (title, description, budget)
  * `Projects › List` — own projects with status chips (open/awarded/closed)
  * `Project › Detail` — see bids, **Award** action
* **Supplier**

  * `Browse` — open projects list (filter: budget range, keyword)
  * `Project › Detail` — description + **Place Bid** (amount, note) and “my bid” status
  * `My Bids` — list with outcome chips (pending/accepted/rejected)
* **Shared**

  * `Profile` — name, role, **Verification status** (read‑only), sign out; (optional) delete account

**Admin (MVP)**: approve in Supabase dashboard (no in‑app UI this week).

---

## 4) Core User Flows (step‑by‑step)

### 4.1 Sign Up (password) flow

1. **Welcome → Sign Up**
2. Enter **email + password** (enforce rules: ≥8 chars, 1 upper, 1 number) → **Create account**
3. **Email Verify** screen: "Check your inbox" → once confirmed, auto‑continue on next app open
4. **Profile Setup** → name + choose **role** (company/supplier)
5. If **company**, go to **Onboarding › Company Verification**; if **supplier**, land on **Browse**

### 4.2 Sign In flow

1. **Welcome → Sign In** → email + password → redirect to last role’s Home

### 4.3 Company Verification (one‑time onboarding)

1. `Onboarding › Company Verification` → pick file (PDF/image) → upload with progress → status becomes **pending**
2. Admin toggles to **approved** in Supabase dashboard → Banner on Company **Home** switches to **Approved**
3. While **pending**, **Projects › New** is disabled with helper text

### 4.4 Create Project (Company)

1. **Projects › New** → title (required), description (optional), budget (number > 0)
2. Submit → project is `open` → appears in Supplier `Browse`

### 4.5 Browse + Bid (Supplier)

1. **Browse** → list of `open` projects (latest first) with search & budget filter
2. Open **Project Detail** → read → **Place Bid** (amount, note)
3. Bid visible to supplier and project owner; supplier can edit/withdraw later (optional)

### 4.6 Award Bid (Company)

1. Company opens own project → list of bids → select one → **Award**
2. Atomic update: project `status='awarded'`, winning bid `accepted`, others `rejected`

---

## 5) Data Model (lean, relational)

```sql
-- roles: 'company' | 'supplier' | 'admin'
create table profiles(
  id uuid primary key references auth.users(id) on delete cascade,
  role text check(role in('company','supplier','admin')) not null,
  name text,
  created_at timestamptz default now()
);

create table company_verifications(
  id bigserial primary key,
  user_id uuid references profiles(id) on delete cascade,
  status text check(status in('pending','approved','rejected')) default 'pending',
  doc_path text not null,
  notes text,
  updated_at timestamptz default now()
);

create table projects(
  id bigserial primary key,
  company_id uuid references profiles(id) on delete cascade,
  title text not null,
  description text,
  budget numeric(12,2),
  status text check(status in('open','awarded','closed')) default 'open',
  awarded_bid_id bigint,
  created_at timestamptz default now()
);

create table bids(
  id bigserial primary key,
  project_id bigint references projects(id) on delete cascade,
  supplier_id uuid references profiles(id) on delete cascade,
  amount numeric(12,2) not null,
  note text,
  status text check(status in('pending','accepted','rejected')) default 'pending',
  created_at timestamptz default now(),
  unique(project_id, supplier_id)
);

create index on projects(status, created_at desc);
create index on projects(company_id, created_at desc);
create index on bids(project_id, created_at desc);
```

### Security (RLS summary)

* Enable RLS on all tables.
* **profiles**: self read/write; admin read all.
* **company\_verifications**: owner read/insert; admin update.
* **projects**: public read when `status='open'`; owner full read/write.
* **bids**: readable by bid owner and owning company; suppliers insert; owner update.

### Atomic Award RPC

```sql
create or replace function award_bid(p_project_id bigint, p_bid_id bigint)
returns void language plpgsql security definer as $$
declare v_company uuid; v_bid_project bigint;
begin
  select company_id into v_company from projects where id=p_project_id;
  if v_company is null or v_company<>auth.uid() then raise exception 'not authorized'; end if;

  select project_id into v_bid_project from bids where id=p_bid_id;
  if v_bid_project<>p_project_id then raise exception 'bid not for this project'; end if;

  update projects set status='awarded', awarded_bid_id=p_bid_id where id=p_project_id;
  update bids set status=case when id=p_bid_id then 'accepted' else 'rejected' end
  where project_id=p_project_id;
end $$;
```

---

## 6) App Structure (easy but scalable)

Use a light **feature‑first** layout, plus **shared** folders. Keep queries separate from hooks, as requested.

```
/src
  /app                     # Expo Router routes
    /(auth)/welcome.tsx
    /(auth)/sign-up.tsx
    /(auth)/email-verify.tsx
    /(auth)/sign-in.tsx
    /(auth)/profile-setup.tsx
    /(onboarding)/company-verification.tsx

    /(company)/index.tsx
    /(company)/projects/index.tsx
    /(company)/projects/new.tsx
    /(company)/projects/[id].tsx

    /(supplier)/index.tsx
    /(supplier)/projects/[id].tsx
    /(supplier)/my-bids.tsx

    /(shared)/profile.tsx

  /features                # Feature-scoped UI pieces
    /projects
      ProjectCard.tsx
      AwardDialog.tsx
    /bids
      BidItem.tsx
    /verification
      VerificationCard.tsx

  /ui                      # Reusable building blocks (buttons, inputs, chips)
    Button.tsx
    TextField.tsx
    EmptyState.tsx
    Loader.tsx
    ErrorView.tsx

  /queries                 # Pure fetchers (no React here)
    projects.queries.ts    # listOpenProjects, getProjectById, createProject, awardBid
    bids.queries.ts        # listBidsByProject, placeBid
    verification.queries.ts# getMyVerification, submitVerification
    auth.queries.ts        # signUp, signIn, signOut, getSession

  /hooks                   # React Query wrappers & UI-facing hooks
    useProjects.ts         # useOpenProjects, useProject, useCreateProject, useAwardBid
    useBids.ts             # useBidsByProject, usePlaceBid
    useVerification.ts     # useMyVerification, useSubmitVerification
    useAuth.ts             # useSession, useSignUp, useSignIn

  /lib
    supabase.ts            # client w/ secure storage
    storage.ts             # signed URL helpers
    form.ts                # zod + helpers

  /providers
    QueryProvider.tsx
    AuthProvider.tsx

  /theme                   # Paper/Tamagui theme tokens, colors, spacing
  /types                   # zod schemas + TS types
```

**Why this works**

* Clear separation: **queries** (I/O) vs **hooks** (React/React Query) vs **ui** (pure presentational).
* **Feature** folder holds small feature‑specific components without over‑modularizing.
* Easy to scale: just add a new `*.queries.ts` and matching `use*.ts` hook.

---

## 7) UI/UX Guidelines (accessible, fast, optimized)

**Component Library Recommendation**

* **Fastest to finish (1 week):** **React Native Paper** (Material‑ish, batteries‑included, accessible)
* **Design‑system vibe (closest to shadcn):** **Tamagui** or **gluestack‑ui** (token‑driven, cross‑platform primitives)

  * *Note:* **shadcn/ui** is web‑only; on mobile, Tamagui or gluestack are the closest equivalents.
* If you prefer Tailwind syntax, pair **NativeWind** with Headless components (but Paper will save you more time now).

**Design System**

* Use one primary color + neutral grays; respect dark/light.
* **Spacing scale** (4, 8, 12, 16, 24) and consistent paddings.
* **Typography**: Title / Body / Caption.

**Accessibility**

* **Contrast** ≥ 4.5:1 for body text.
* **Touch targets** ≥ 44×44pt.
* Visible focus/press states.
* VoiceOver/TalkBack labels for all action buttons.
* Right keyboard for inputs (numeric for amounts).

**Lists & Performance**

* **FlashList** for long lists; stable keys; windowing enabled.
* Paginate (`limit 20`) with `created_at` cursor.

**Forms**

* Validate with `zod` (required, min > 0).
* Inline errors; disable submit until valid.
* Show upload progress for doc.

**States**

* Skeletons for list loads; short spinners for actions.
* Clear Empty/Error states with CTAs.

---

## 8) Data Fetching Patterns

* **React Query** for all reads/writes; colocate hooks in `/hooks`, fetchers in `/queries`.
* Query keys: `['projects','open']`, `['project',id]`, `['bids',projectId]`, `['verification',userId]`, `['session']`.
* **Optimistic updates** for create project / place bid.
* **Invalidate**: after mutations, invalidate relevant keys.
* **Select columns** (avoid `*`) to limit payload; index by common filters.

---

## 9) Environment & Config

* Supabase: **dev** & **prod** projects; enable **email confirmation** and **password policy**.
* Expo `app.config.ts` reads: `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`.
* Do **not** ship service‑role key in the app.
* EAS profiles: `development` (optional Dev Client), `preview`, `production`.

**Secure Auth Storage (Expo)**
Use `expo-secure-store` to persist Supabase sessions instead of AsyncStorage.

```ts
// lib/supabase.ts
import 'react-native-url-polyfill/auto';
import { createClient } from '@supabase/supabase-js';
import * as SecureStore from 'expo-secure-store';

const secureStore = {
  getItem: (key: string) => SecureStore.getItemAsync(key),
  setItem: (key: string, value: string) => SecureStore.setItemAsync(key, value),
  removeItem: (key: string) => SecureStore.deleteItemAsync(key),
};

export const supabase = createClient(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: secureStore as any,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: false,
    },
  }
);
```

---

## 10) Definition of Done (Feature‑level)

* **Auth**: Sign Up/Sign In with password; email confirmed; session persisted in SecureStore; guarded routes.
* **Verification**: private file upload; owner sees status; RLS enforced; unapproved companies blocked from posting.
* **Projects**: create/list/detail; only owner edits; open projects publicly browseable.
* **Bids**: one per supplier per project; visibility per RLS; outcome updates after award.
* **Award**: single RPC updates project + all bids atomically.
* **UX Quality**: contrast, touch sizes, empty/error states, skeletons present.
* **Performance**: paginated lists, limited select columns, indexed queries.
* **Device Test**: verified on one iPhone + one Android device.

---

## 11) Build & Release

* Dev via **Expo Go**.
* Internal testing: `eas build -p android --profile preview` (APK). iOS TestFlight if Apple Dev is available.
* Store release optional after MVP sign‑off.

---

## 12) Timeline (7 days)

* **D1**: Schema/RLS/Storage; Auth (Sign Up/Sign In), email verify, Profile Setup.
* **D2**: Onboarding › Company Verification; disable posting until approved; Home banner.
* **D3**: Company Projects (New/List/Detail).
* **D4**: Supplier Browse/Detail/Place Bid.
* **D5**: Award RPC + outcomes; polish chips & empty states.
* **D6**: Accessibility pass, performance tuning (pagination, select columns), device QA.
* **D7**: EAS preview builds; bugfix.

---

## 13) Future (post‑MVP)

* Push notifications (expo‑notifications + Edge Functions triggers).
* Admin panel (mobile or web) for approvals & moderation.
* Payments/escrow, messaging, multi‑file verification, attachments on bids.
* Analytics, deep links, advanced filters, saved searches.

---

## 14) Setup (commands)

```bash
# Create a new Expo app (choose "Blank (TypeScript)" when prompted)
npx create-expo-app@latest supplier-mvp
cd supplier-mvp

# App deps
npm i @tanstack/react-query react-native-paper supabase-js zod @shopify/flash-list

# Expo-managed native deps
npx expo install react-native-safe-area-context react-native-screens \
  expo-document-picker expo-image-picker expo-secure-store
```

**TypeScript config** (already set by template). Ensure `strict: true` in `tsconfig.json` for safer code.

---

## 15) Providers Bootstrap (App root)

Wrap Paper + React Query once at the root (Expo Router layout):

```tsx
// src/app/_layout.tsx
import { Slot } from 'expo-router';
import { Provider as PaperProvider, MD3LightTheme as DefaultTheme } from 'react-native-paper';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, gcTime: 300_000, retry: 1, refetchOnWindowFocus: false },
    mutations: { retry: 0 },
  },
});

const theme = {
  ...DefaultTheme,
  colors: { ...DefaultTheme.colors, primary: '#3B82F6' },
};

export default function RootLayout() {
  return (
    <PaperProvider theme={theme}>
      <QueryClientProvider client={queryClient}>
        <Slot />
      </QueryClientProvider>
    </PaperProvider>
  );
}
```

---

## 16) React Query Defaults (caching)

* `staleTime: 30s` — recent data won’t refetch immediately.
* `gcTime: 5m` — caches stick around to avoid reloading on quick navigations.
* `retry: 1` — one retry on transient errors; mutations don’t auto‑retry.
* Invalidate queries after create/award/bid mutations.

Example:

```ts
// hooks/useProjects.ts (excerpt)
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { listOpenProjects, createProject } from '@/queries/projects.queries';

export function useOpenProjects() {
  return useQuery({ queryKey: ['projects','open'], queryFn: listOpenProjects });
}

export function useCreateProject() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: createProject,
    onSuccess: () => qc.invalidateQueries({ queryKey: ['projects'] }),
  });
}
```

---

## 17) Auth (password) — quick notes

* **Password rules**: ≥ 8 chars, at least 1 uppercase, 1 number (enforce client‑side & enable Supabase password policy).
* **Email verification**: required; gate posting projects until approved & verified.
* **Secure session storage**: `expo-secure-store` (already configured in `lib/supabase.ts`).
* **Sign Up** → email verify → profile setup (name + role) → onboarding verification (if company).
* **Sign In** → redirect to role’s Home.

---

## 18) Performance Baseline

* Hermes engine (Expo default).
* Use **FlashList** for all lists; keep items lightweight.
* Avoid `select *` — fetch only needed columns.
* Paginate (`limit 20`) using `created_at`.
* Memoize heavy components; prefer FlatList/FlashList `renderItem` inline only if cheap.

---

**Final Note**: This README intentionally balances simplicity with production‑ready choices: TypeScript, secure auth, minimal yet solid caching, and a clean structure using React Native Paper. You can paste this into your repo and start building immediately.
