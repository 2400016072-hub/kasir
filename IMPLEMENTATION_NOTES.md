# Implementation Notes

## Stack Decision

The user preference suggested "React, Vite, Tailwind CSS, React Router, localStorage." The project template provided (`pos_simple_bigpickle`) was already set up as a Next.js 16 project. Since:

- Next.js uses React under the hood
- Next.js App Router provides file-based routing (equivalent to React Router)
- Tailwind CSS 4 is configured and working
- localStorage is used for mock persistence
- The project builds and runs with `npm install && npm run dev`

**Decision:** Continue with Next.js rather than migrating to Vite. The core tech (React + Tailwind + localStorage) is the same; only the router differs.

## Document Conflict Resolution

### Conflict 1: Payment Keyboard Shortcut
- **User Flow UC-002 §4 step 8:** "Kasir mengklik tombol 'Bayar' atau menekan Ctrl+B"
- **Design System §13:** F9 to open payment dialog
- **Resolution:** Followed Design System (F9). DS is SoT-3, derived later than the user flow drafts.

### Conflict 2: Search Keyboard Shortcut
- **User Flow UC-002 AF-002 step 1:** "Kasir menekan ctrl+C atau mengklik kolom pencarian"
- **Design System §13:** F2 to focus search
- **Resolution:** Followed Design System (F2). DS is SoT-3.

### Conflict 3: Product Form — "Kategori" Field
- **User Flow UC-004 §4 step 4:** Lists a "Kategori" input field
- **SRS F002:** Only specifies Nama Barang, Harga Jual, Kuantitas Stok Awal
- **Resolution:** Omitted "Kategori" field. SRS (SoT-1) is the authoritative source for feature requirements.

## Scope Boundaries (from SRS §1.2)

### In Scope (Implemented)
- Pencatatan transaksi penjualan (F001)
- Manajemen stok & katalog — add products (F002)
- Laporan pendapatan & stok harian (F003)
- Laporan pendapatan & stok bulanan (F004)
- Cetak struk via browser print dialog
- Authentication (login/logout)

### Out of Scope (Not Implemented)
- No backend / database (localStorage mock only)
- No payment gateway integration
- No multi-cabang management
- No membership / loyalty system
- No return management
- No complex discount / promo management
- No multi-role authorization (single Kasir role only)

## Architecture

### Mock API Layer (`src/lib/api.ts`)
All CRUD operations go through a mock API module that reads/writes `localStorage`. This allows the frontend to function without a backend while maintaining the same call pattern (`async` functions returning `ApiResponse<T>`).

### State Management
- **Auth state:** React Context (`AuthProvider`) — reads from `localStorage` on init
- **Cart state:** Stored in `localStorage` via mock API (persists across page refreshes)
- **Products & Transactions:** Stored in `localStorage` via mock API

### Routing
- Next.js App Router with route groups:
  - `(auth)/` — unauthenticated pages (no sidebar)
  - `(dashboard)/` — authenticated pages (sidebar + topbar layout)
- Auth guard in dashboard layout: redirects to `/login` if not authenticated
- Root `/` acts as redirector (authenticated → `/transaksi`, else → `/login`)

### Linting
The `react-hooks/set-state-in-effect` rule is disabled with eslint-disable comments on intentional data-loading effects (auth state init, page data loading after auth check). These are standard patterns for data fetching in effects and do not cause cascading renders in practice because the `load()` callbacks are `useCallback`-wrapped with stable dependencies.

## Data Model

See `docs/data_model.md` for the full schema. The localStorage mock uses:
- `pos_data` — JSON with `{ products, transactions, cart }`
- `pos_user` — current logged-in user object
- `pos_token` — session token string

## Default Accounts

| Username | Password   |
| -------- | ---------- |
| `kasir`  | `kasir123` |

## Sample Data

10 pre-seeded products with varying stock levels (0, 3, 10, 15, 20, 25, 30, 40, 50) and 6 completed transactions across 2 days.
