# Elevate Storage

![Next.js 15](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6)
![Appwrite](https://img.shields.io/badge/Appwrite-FD366E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC)

A cloud file storage app, similar to Google Drive. Users sign in with an email one-time password, upload files, organise them by type, and rename, share or delete them. The dashboard shows how much storage is used per category.

## Features

- **Passwordless sign-in** with an email OTP (sign up, sign in, sign out)
- **Drag-and-drop uploads** with `react-dropzone`
- **Files by category:** Documents, Images, Media and Others, each on its own page
- **File actions:** rename, view details, share with other users by email, download and delete
- **Search and sort** across files, with debounced search
- **Storage dashboard** with a usage chart (Recharts) and recent uploads
- **Responsive layout** with a sidebar on desktop and a mobile menu

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 15 (App Router, Server Actions), React 19, TypeScript |
| Backend | Appwrite (auth, database, storage) via `node-appwrite` |
| UI | Tailwind CSS, shadcn/ui (Radix UI), Lucide icons |
| Forms | React Hook Form, Zod |
| Charts | Recharts |

## Getting started

### Prerequisites

- Node.js 18 or newer
- An [Appwrite](https://appwrite.io) project with a database (users and files collections) and a storage bucket

### Setup

```bash
git clone https://github.com/aman-singh01/elevate-storage.git
cd elevate-storage
npm install
```

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
NEXT_PUBLIC_APPWRITE_PROJECT=
NEXT_PUBLIC_APPWRITE_DATABASE=
NEXT_PUBLIC_APPWRITE_USERS_COLLECTION=
NEXT_PUBLIC_APPWRITE_FILES_COLLECTION=
NEXT_PUBLIC_APPWRITE_BUCKET=
NEXT_APPWRITE_KEY=
```

Start the dev server:

```bash
npm run dev
```

Open http://localhost:3000.

## Project structure

```
elevate-storage/
├── app/
│   ├── (auth)/          # Sign-in and sign-up pages
│   └── (root)/          # Dashboard and file category pages ([type])
├── components/          # File uploader, cards, modals, search, sidebar, chart
├── lib/
│   ├── actions/         # Server actions for users and files
│   └── appwrite/        # Appwrite client and config
├── constants/           # Navigation and action menu items
├── hooks/
└── types/
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the dev server (Turbopack) |
| `npm run build` | Production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
