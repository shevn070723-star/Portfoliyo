# SK MediaLab — Creative Digital Agency Portfolio & CMS

**Tagline:** *Creative Digital Solutions for Modern Businesses*

A full-stack Next.js, TypeScript, Tailwind CSS, Framer Motion, GSAP, and Supabase portfolio website with a private, RLS-protected Admin Studio at `/admin`.

## Features

- **Public Agency Showcase (`/`, `/portfolio`, `/portfolio/[slug]`, `/services`, `/about`, `/contact`)**
  - Deep navy & electric blue glassmorphic aesthetic with smooth scrolling (Lenis), GSAP ScrollTrigger reveals, Framer Motion transitions, magnetic buttons, mouse-follow spotlight, and reduced-motion accessibility.
  - Filterable portfolio across 6 categories:
    1. Social Media Post Designs
    2. Reels & Promotional Videos
    3. Website Design Projects
    4. Photo Editing & Retouching
    5. AI Creative Projects
    6. Graphic Design Projects
  - Interactive project quick-preview modal & dedicated project case pages supporting multiple images, uploaded/embedded video previews, project dates, tags, and external project links.
  - Editable contact channels, WhatsApp quick-chat button, social links, and validated project inquiry form.
- **Private Admin Studio (`/admin`)**
  - Protected by Supabase Auth + `public.admin_users` verification + PostgreSQL Row Level Security (no public registration).
  - **Dashboard Overview**: Total projects, social posts, reels, website projects, recent uploads, and inquiry counts.
  - **Add / Edit Projects**: Image upload, multiple gallery images, video upload or URL, thumbnail upload, category selector, publish/draft status, and **Preview Before Publishing**.
  - **Content Management**: Edit, delete, publish/unpublish, reassign categories.
  - **Media Library**: Upload images/videos to Supabase Storage, organize by folder, copy URLs, and reuse media across projects and site settings.
  - **Website Settings**: Update logo, profile info, About section, phone, WhatsApp, email, social links, and homepage featured content live.

## Setup Instructions

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure Supabase**
   - Create a new project in [Supabase](https://supabase.com).
   - Open the **SQL Editor** and run the full script in [`supabase/schema.sql`](supabase/schema.sql). This creates all tables (`admin_users`, `categories`, `projects`, `media_assets`, `site_settings`, `contact_inquiries`), RLS policies, and the `portfolio-media` and `site-assets` storage buckets.
   - In **Authentication → Providers / Settings**, disable public signups so only invited/manually added administrators can sign in.
   - In **Authentication → Users**, create your admin user with email & password, copy the user's UUID, and authorize it in SQL Editor:
     ```sql
     insert into public.admin_users (user_id, email, role)
     values ('YOUR-AUTH-USER-UUID', 'admin@skmedialab.com', 'admin');
     ```

3. **Environment Variables**
   - Copy `.env.example` to `.env.local` and fill in your Supabase URL, Anon Key, Service Role Key, and `ADMIN_EMAILS`.

4. **Run Development Server**
   ```bash
   npm run dev
   ```
   Visit `http://localhost:3000` and `http://localhost:3000/admin`.
