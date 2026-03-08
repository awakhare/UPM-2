# UPM Assessment Platform

Unified Portfolio Management maturity assessment tool. Built for TechM Consulting engagements with enterprise clients.

React SPA with Supabase backend. Magic link authentication. Per-engagement data isolation via Row Level Security.

## Architecture

- Frontend: React 18 + Vite + Tailwind CSS
- Backend: Supabase (PostgreSQL + Auth + RLS)
- Export: Client-side XLSX via SheetJS
- Hosting: Vercel (recommended)

## Prerequisites

- Node.js 18+
- Supabase account (free tier works)
- Vercel account (free tier works)

## Setup

### 1. Supabase Project

1. Create a new project at https://supabase.com
2. Go to SQL Editor
3. Run migrations in order:
   - supabase/migrations/001_initial_schema.sql
   - supabase/migrations/002_rls_policies.sql
   - supabase/migrations/003_seed_data.sql
4. Go to Authentication > Providers > Email
5. Enable Magic Link sign-in
6. Copy Project URL and anon key from Settings > API

### 2. Environment Variables

Copy .env.example to .env and fill in:

    VITE_SUPABASE_URL=https://your-project.supabase.co
    VITE_SUPABASE_ANON_KEY=your-anon-key-here

### 3. Local Development

    npm install
    npm run dev

App runs at http://localhost:5173

### 4. Deploy to Vercel

1. Push code to GitHub
2. Connect repo in Vercel dashboard
3. Set environment variables (VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY)
4. Deploy. Build command: npm run build. Output: dist

## Framework Structure

10 Pillars, 20 Modules, 60 Items:

- SP: Strategy and Planning
- PA: Portfolio Analysis
- RC: Resource and Capacity
- FM: Financial Management
- ED: Execution and Delivery
- GR: Governance and Risk
- PV: Performance and Value
- CW: Collaboration and Workflow
- IP: Integration and Data Platform
- AI: AI and Intelligence

## User Roles

- Admin: Full access. Manage frameworks, users, all engagements.
- Lead: Create and manage engagements. Add stakeholders. Resolve scores.
- Stakeholder: Score items within assigned engagements.

## Data Isolation

Each engagement is isolated via the engagement_members table. Users only see engagements where they have a membership row. GSK users cannot see Pharma-Beta data (and vice versa) by design.

## Workflow

1. Admin/Lead creates engagement, selects client
2. Lead adds stakeholders to the engagement
3. Stakeholders score 60 items (1-5 maturity) with pain/priority/automation tags
4. Lead resolves divergent scores (spread >= 2 flagged)
5. Lead assigns items to roadmap phases (Foundation/Build/Optimise)
6. Export XLSX workbook with all data

## Cost

Free tier sufficient for 6+ months of normal use:
- Supabase: 500MB DB, 50K monthly active users
- Vercel: 100GB bandwidth
- Scale path: approx $60/month (Supabase $25, Vercel $20, email $15)

## File Structure

    src/
      lib/           Supabase client, auth, CRUD modules
      contexts/      AuthContext, FrameworkContext
      views/         9 views (Login, Engagements, Setup, Capture, Resolution, Dashboard, Roadmap, Export, Admin)
      components/    Sidebar, EngagementCard, ScoreSlider, UserInviteModal
      constants/     Colors (TechM brand), Defaults (labels, options)
    supabase/
      migrations/    3 SQL files (schema, RLS policies, seed data)
      
      
 
 
