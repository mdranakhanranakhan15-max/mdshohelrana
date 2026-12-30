# Md Shohelrana — Full-Stack Next.js Portfolio & Admin Panel

A full-stack, responsive, minimalist portfolio website with a strict monochrome aesthetic (`#000000` / `#FFFFFF`), built with Next.js App Router, Tailwind CSS, TypeScript, Prisma ORM, and PostgreSQL.

---

## ⚡ Architecture & Tech Stack

- **Framework**: Next.js 14 (App Router) + React 18
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS Design System (`app/globals.css`)
- **Database & ORM**: PostgreSQL + Prisma ORM
- **State & Revalidation**: Dynamic server rendering with instant on-demand cache revalidation (`revalidatePath('/')`)
- **Background Visuals**: Custom HTML5 `<canvas>` particle network and harmonic wave horizon reacting to cursor physics

---

## 📁 Project Structure

```
├── app/
│   ├── admin/
│   │   └── page.tsx           # Admin Dashboard (Add / Edit / Delete projects)
│   ├── api/
│   │   └── projects/
│   │       ├── route.ts       # GET & POST (with revalidatePath)
│   │       └── [id]/
│   │           └── route.ts   # GET, PUT, DELETE (with revalidatePath)
│   ├── globals.css            # Custom monochrome styling & Tailwind
│   ├── layout.tsx             # Root layout with CanvasBg, CursorAura & Metadata
│   └── page.tsx               # Dynamic homepage fetching projects from PostgreSQL
├── components/
│   ├── CanvasBg.tsx           # Interactive particle constellation canvas
│   ├── CursorAura.tsx         # Smooth mouse cursor spotlight
│   ├── EmailCopyButton.tsx    # 1-click email copy with toast notification
│   ├── Footer.tsx             # Live local time clock & navigation links
│   ├── Navigation.tsx         # Floating glassmorphic capsule nav
│   └── ScrollReveal.tsx       # IntersectionObserver scroll reveal
├── lib/
│   └── prisma.ts              # Global Prisma Client singleton
├── prisma/
│   ├── schema.prisma          # PostgreSQL Project model schema
│   └── seed.ts                # Database seed script
└── .env                       # PostgreSQL DATABASE_URL configuration
```

---

## 🚀 Getting Started

### 1. Configure PostgreSQL Database
Update your `DATABASE_URL` inside `.env`:
```env
DATABASE_URL="postgresql://username:password@localhost:5432/portfolio?schema=public"
```

### 2. Push Schema to Database
Create tables in PostgreSQL using Prisma:
```bash
npx prisma db push
```

### 3. (Optional) Seed Initial Projects
```bash
npx tsx prisma/seed.ts
# or
npx prisma db seed
```

### 4. Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) to view the live portfolio.

### 5. Access the Admin Panel
Navigate to [http://localhost:3000/admin](http://localhost:3000/admin) to manage your projects:
- **Add Project**: Fill in the title, description, category, tech stack, and links.
- **Edit Project**: Click "Edit" on any project to modify its details.
- **Delete Project**: Remove projects with instant confirmation.
- **Auto-Revalidation**: Any update immediately revalidates the homepage cache.
# mypersonalsite
