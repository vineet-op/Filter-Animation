# Filter Animation

An animated inbox UI demo inspired by mobile email apps. Category tabs morph and expand when selected, and the email list transitions smoothly as you switch filters.

## Features

- **Category filter bar** — Four tabs (Primary, Transactions, Updates, Promotions) with per-category accent colors and icons
- **Shared layout morphing** — The active tab pill animates between categories using Motion's `layoutId`
- **List transitions** — Email list enters and exits with spring motion and blur via `AnimatePresence`
- **Static seed data** — Sample emails stored locally, no backend required

## Tech Stack

- [Next.js 16](https://nextjs.org/) (App Router)
- [React 19](https://react.dev/)
- [Motion](https://motion.dev/) (`motion/react`) for animations
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Lucide React](https://lucide.dev/) for icons
- TypeScript

## Getting Started

### Prerequisites

- Node.js 20+
- npm, yarn, pnpm, or bun

### Install and run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

### Other scripts

```bash
npm run build   # Production build
npm run start   # Start production server
npm run lint    # Run ESLint
```

## Project Structure

```
app/
├── page.tsx          # Inbox UI, category badges, and list animations
├── layout.tsx        # Root layout and Geist font setup
├── globals.css       # Tailwind imports and theme tokens
└── db/
    └── emails.ts     # Email type, seed data, and getAllEmails()
```

## How the Animations Work

### Category badges

Each badge is a `motion.div` with a unique `layoutId` matching its category name. When the active tab changes, Motion treats the colored pill as a single shared element that morphs from one tab to another.

The parent row uses `layout` so sibling badges reflow smoothly when the active tab grows (`flex-1`) and reveals its label. Labels stay as plain `<span>` elements so they ride along with the pill instead of fighting it with their own layout animation.

### Email list

The list is wrapped in `AnimatePresence` with `mode="popLayout"`. Changing `activeCategory` updates the `key` on the list container, triggering exit animations on the old list and enter animations on the new one.

Emails are filtered client-side in a `useEffect` that runs whenever the active category changes.

## Data

Emails are defined in `app/db/emails.ts`. Each record has:

| Field         | Type     | Description                          |
|---------------|----------|--------------------------------------|
| `id`          | `number` | Unique identifier                    |
| `category`    | `string` | One of the four category names       |
| `sender`      | `string` | Display name of the sender           |
| `subject`     | `string` | Optional email subject line          |
| `description` | `string` | Preview text shown in the list       |

To add or change emails, edit the array in that file.

## License

Private project.
