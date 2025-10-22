# ExecutiveAI Pro - Replit Project Documentation

## Project Overview

**ExecutiveAI Pro** is a full-stack SaaS platform for business management with AI-powered features. It provides an executive dashboard, Google Calendar integration, Notion-style workspace, billing integration with Pluggy.ai, and biometric authentication.

**Platform:** Optimized for Replit deployment  
**Status:** Production Ready  
**Last Updated:** October 22, 2025

## Quick Start

The application is ready to run! Simply use the "Dev Server" workflow that's already configured.

**Default Login Credentials:**
- Email: `daviemericko@gmail.com`
- Password: `123456`

## Architecture

### Tech Stack

**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI components
- React Query (TanStack Query) for data fetching
- Wouter for routing
- PWA support with offline capabilities

**Backend:**
- Express.js + TypeScript
- PostgreSQL database with Drizzle ORM
- JWT-based authentication
- Multi-tenant support
- Background job queues
- Rate limiting and security middleware

**Integrations (Optional):**
- Pluggy.ai - Open Banking (200+ Brazilian banks)
- Supabase - Workspace storage
- Google Calendar API
- Evolution API (WhatsApp Business)
- N8N - Automation workflows
- Sentry - Error monitoring
- Resend - Email service

## Project Structure

```
├── src/                      # Frontend React application
│   ├── platforms/            # Platform-specific apps (desktop/mobile)
│   ├── components/           # Reusable UI components
│   └── hooks/                # React Query hooks
├── server/                   # Backend Express API
│   ├── routes/               # API endpoints
│   ├── lib/                  # Backend utilities
│   ├── middleware/           # Express middleware
│   └── index.ts              # Server entry point
├── shared/                   # Shared code between frontend/backend
│   └── db-schema.ts          # Drizzle database schema
├── start.sh                  # Development server startup script
└── package.json              # Dependencies and scripts
```

## Development

### Workflow Configuration

The "Dev Server" workflow runs the integrated Express + Vite development server on port 5000.

**Command:** `bash start.sh`
- Starts Express backend on port 5000
- Integrates Vite dev server with HMR
- Loads environment variables from start.sh
- Serves both API and frontend on same port

### Database

The PostgreSQL database is already configured and schema is deployed.

**Connection:** Configured via `DATABASE_URL` environment variable

**Schema Management:**
- Schema is defined in `shared/db-schema.ts`
- Push schema changes: `npm run db:push`
- Force reset schema: `npm run db:push --force`

### Environment Variables

**Required (Development defaults in start.sh):**
- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - JWT signing secret
- `SESSION_SECRET` - Session encryption secret
- `CLIENT_LOGIN_EMAIL` - Default user email
- `CLIENT_LOGIN_PASSWORD_HASH` - Bcrypt hashed password
- `CLIENT_USER_NAME` - User display name
- `CLIENT_COMPANY_NAME` - Company name
- `CLIENT_PLAN_TYPE` - Subscription plan (pro/free)

**Optional Integrations:**
- `REACT_APP_SUPABASE_URL` - Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key
- `PLUGGY_CLIENT_ID` - Pluggy API client ID
- `PLUGGY_CLIENT_SECRET` - Pluggy API secret
- `N8N_WEBHOOK_URL` - N8N automation webhook
- `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` - Push notifications

## Features

### Core Features
- **Executive Dashboard** - Real-time business metrics and analytics
- **Client Management** - CRM with client tracking
- **Calendar Integration** - Google Calendar sync
- **Workspace** - Notion-style editor with pages and databases
- **Billing** - Pluggy.ai integration for Brazilian Open Banking
- **Authentication** - JWT + optional biometric (mobile)
- **PWA** - Installable app with offline support
- **Push Notifications** - Web Push API integration

### Technical Features
- Background job queues for async processing
- Redis caching (optional, falls back to in-memory)
- Rate limiting on API endpoints
- Multi-tenant architecture support
- Automatic monitoring and limit tracking
- Error tracking with Sentry (optional)

## Deployment

The project is configured for Replit deployment.

**Deployment Type:** VM (persistent server)
**Build Command:** `npm run build`
**Run Command:** `npm start`

**Production Checklist:**
1. Set strong `JWT_SECRET` and `SESSION_SECRET` values
2. Configure production database URL
3. Set up bcrypt-hashed user passwords
4. Configure optional integrations via environment variables
5. Enable Sentry for error monitoring (optional)
6. Set up Redis for distributed caching (optional)

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/session` - Check session status
- `POST /api/biometric/*` - Biometric authentication (mobile)

### Dashboard
- `GET /api/dashboard/metrics` - Executive metrics
- `GET /api/clients` - Client list and management

### Billing
- `GET /api/pluggy/transactions` - Bank transactions
- `GET /api/pluggy/bills` - Credit card bills
- `POST /api/attachments/upload` - Upload receipt with OCR

### Workspace
- `GET /api/workspace/pages` - List workspace pages
- `POST /api/workspace/save` - Save workspace content

### Configuration
- `GET /api/config/*` - Integration configuration endpoints

## Troubleshooting

### Server won't start
Check the workflow logs for errors. Common issues:
- Missing node_modules: Run workflow, dependencies auto-install
- Database connection: Verify DATABASE_URL is set
- Port conflicts: Ensure port 5000 is available

### Database errors
Reset schema if needed:
```bash
npm run db:push --force
```

### Missing integrations
All integrations are optional. The app runs with mock data when integrations aren't configured. Configure via web UI at `/configuracoes` after logging in.

### Build failures
Clean install dependencies:
```bash
rm -rf node_modules
npm install
```

## User Preferences

None specified yet. User preferences will be documented here as they're expressed.

## 💰 Otimização de Créditos

**⚠️ IMPORTANTE:** Este projeto tem 847MB sem otimização. Com limpeza: **64MB** (~90% economia!)

### Scripts de Otimização

**Antes de Exportar:**
```bash
bash cleanup-before-export.sh
```
Remove: node_modules (744MB), .git.backup* (39MB), temporários

**Depois de Importar:**
```bash
bash restore-after-import.sh
```
Instala dependências, configura banco, verifica ambiente

### Documentação de Créditos

- **[QUICK_EXPORT_GUIDE.md](QUICK_EXPORT_GUIDE.md)** - Guia rápido (3 passos)
- **[CREDITS_OPTIMIZATION.md](CREDITS_OPTIMIZATION.md)** - Guia completo
- **[REPLIT_BACKUPS_INFO.md](REPLIT_BACKUPS_INFO.md)** - Info sobre backups (39MB)
- **[DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md)** - Índice completo

### Backups Duplicados do Git

Você tem 3 backups duplicados ocupando 39MB:
- `.git.backup.20251022_175612` (13MB)
- `.git.backup.20251022_163258` (13MB)
- `.git.backup.20251022_202759` (13MB)

**Para remover:** `rm -rf .git.backup*` (libera 39MB)

## Recent Changes

**October 22, 2025 (Header Spacing Standardization - COMPLETED):**
- ✅ **100% Padronização de Espaçamento de Headers em Todas as Páginas:**
  - **Padrão de Referência (AnalysisPage):**
    - Container: `pt-0 pb-4 sm:pb-6 lg:pb-8 space-y-6 lg:space-y-8`
    - Padding top ZERO para alinhamento visual consistente
    - Espaçamento responsivo bottom e entre seções
  - **Páginas Corrigidas (8 páginas):**
    1. DashboardPage - Removido `pt-8` e `pt-4` interno
    2. ClientPage - Removido `pt-8` e `pt-4` interno
    3. WhatsAppPage - Removido `pt-8` e `pt-4` interno
    4. NotificationsPage - Adicionado `pt-0` e `lg:space-y-8`, removido `pt-4`
    5. CalendarPage - Ordem padronizada, removido `space-y` redundante
    6. SettingsPage - Mudado `pt-6` para `pt-0`, padronizado `pb`
    7. WorkspacePage - Mudado `py-6` para `pt-0 pb-4 sm:pb-6 lg:pb-8`
    8. BillingLayout - Mudado `py-6` para `pt-0 pb-4 sm:pb-6 lg:pb-8`
  - **Resultado:** Todas as 9 páginas desktop agora têm espaçamento IDÊNTICO do header até o título
  - **Visual:** Distância consistente entre navegação e conteúdo em todas as páginas
  - **Responsivo:** Mantém consistência em todos os breakpoints (mobile, tablet, desktop)

**October 22, 2025 (Fresh Import Setup - COMPLETED):**
- ✅ Successfully imported project from GitHub to Replit
- ✅ Installed all npm dependencies (843 packages)
- ✅ PostgreSQL database already configured (DATABASE_URL pre-set)
- ✅ Deployed database schema using Drizzle (`npm run db:push`)
- ✅ Created .gitignore to exclude node_modules and environment files
- ✅ Fixed start.sh to use `npx tsx` instead of deprecated node loader syntax
- ✅ Added error handling to server/index.ts for credentials manager initialization
- ✅ Configured "Dev Server" workflow on port 5000
- ✅ Server running successfully with Express + Vite integration
- ✅ Verified application loads with login page (NEXUS INTELLIGENCE)
- ✅ Health endpoint responding correctly (/health)
- ✅ Configured deployment settings (VM deployment with `npm start` and `npm run build`)
- ✅ Vite already configured to allow all hosts for Replit proxy (`allowedHosts: true`)
- ✅ Frontend served on 0.0.0.0:5000, backend integrated on same port
- ✅ Background job queues initialized successfully
- ✅ Limit monitoring active for resource tracking
- ✅ All services running with graceful fallbacks when optional integrations not configured
- ✅ **100% Standardized Desktop Page Headers Across All 9 Pages:**
  - **Standardized Pattern Applied:**
    - Icon badge: `p-3 lg:p-2.5 rounded-2xl bg-gradient-to-br from-primary/20 to-primary/10 border border-primary/20`
    - Icon size: `h-8 w-8 lg:h-6 lg:w-6 text-primary`
    - Title: `text-4xl lg:text-2xl font-black` with gradient `from-primary via-foreground to-primary`
    - Subtitle: `text-xl lg:text-sm text-muted-foreground/80 mt-2 lg:mt-1`
    - Container: `flex items-start gap-4 lg:gap-3`
  - **Updated Pages:**
    1. DashboardPage - LayoutDashboard icon
    2. AnalysisPage - BarChart3 icon
    3. CalendarPage - Calendar icon
    4. ClientPage - Users icon
    5. WorkspacePage - FileText icon
    6. WhatsAppPage - MessageCircle icon
    7. NotificationsPage - Bell icon
    8. SettingsPage - Settings icon
    9. Billing/Home - Wallet icon (complete header added)
  - All pages now have 100% identical header styling with visual consistency
  - Desktop-only responsive changes (lg: breakpoint) - mobile experience unchanged
- ✅ Background job queues initialized (4 queues: emails, analytics, notifications, data-processing)
- ✅ Limit monitor active for resource tracking
- ✅ All optional integrations configured to use fallback/mock mode when not set
- ✅ Import setup complete and verified working

## Notes

- The application supports both desktop and mobile platforms with separate optimized UIs
- Authentication is optional in development (set via SUPABASE_CONFIGURED)
- Background jobs handle email, analytics, notifications, and file processing
- The app includes a limit monitor for tracking service usage
- Cache strategy falls back to in-memory when Redis isn't configured
- Premium UI theme with glassmorphism and golden accents
