# Aplikasi Kasir Toko — Web-Based POS

Frontend prototype for a simple Point of Sale (POS) system. Built with Next.js 16, React 19, Tailwind CSS 4, and localStorage.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Login

| Username | Password   | Role  |
| -------- | ---------- | ----- |
| `kasir`  | `kasir123` | Kasir |

## Pages

| Route               | Description                        |
| ------------------- | ---------------------------------- |
| `/login`            | Login page (no sidebar)            |
| `/transaksi`        | POS terminal — add items, pay      |
| `/stok`             | Stock management — add products    |
| `/laporan/harian`   | Daily revenue & stock report       |
| `/laporan/bulanan`  | Monthly report with chart & filter |

## Keyboard Shortcuts

| Key | Action               |
| --- | -------------------- |
| F2  | Focus product search |
| F9  | Open payment dialog  |

## Features (In Scope)

- Pencatatan transaksi penjualan (add/remove items, +/- qty, real-time total)
- Manajemen stok & katalog (add new products, stock validation)
- Laporan pendapatan & stok harian (KPI cards, transaction list, stock alerts)
- Laporan pendapatan & stok bulanan (filters, chart, daily breakdown, stock summary)
- Cetak struk via browser print dialog
- Authentication (login/logout with session persistence)

## Data Persistence

All data is stored in `localStorage`. To reset:

1. Open browser DevTools (F12)
2. Application → Local Storage → `http://localhost:3000`
3. Delete keys: `pos_data`, `pos_user`, `pos_token`
4. Reload the page

Or run this in the console:
```js
localStorage.removeItem("pos_data"); localStorage.removeItem("pos_user"); localStorage.removeItem("pos_token"); location.reload();
```

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS 4
- **Icons:** Lucide React
- **Font:** Noto Sans (via next/font)
- **Storage:** localStorage (mock backend)

## Project Structure

```
src/
├── app/
│   ├── (auth)/login/    # Login page
│   ├── (dashboard)/     # Authenticated layout + pages
│   │   ├── layout.tsx   # Dashboard shell (sidebar + topbar)
│   │   ├── transaksi/   # POS terminal
│   │   ├── stok/        # Stock management
│   │   └── laporan/     # Daily & monthly reports
│   ├── layout.tsx       # Root layout (font, auth provider)
│   ├── page.tsx         # Auth-aware redirector
│   └── not-found.tsx    # 404 page
├── components/
│   ├── sidebar.tsx      # Navigation sidebar
│   └── topbar.tsx       # User menu & logout
└── lib/
    ├── api.ts           # Mock API (localStorage-backed)
    ├── auth-context.tsx  # Auth context provider
    └── types.ts         # TypeScript interfaces
```
