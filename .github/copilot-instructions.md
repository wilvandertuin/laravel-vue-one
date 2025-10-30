# Laravel Vue Starter Kit - AI Coding Agent Instructions

## Architecture Overview

This is a **Laravel + Vue.js + Inertia.js** full-stack application with SSR support, featuring:
- **Backend**: Laravel 12 with Fortify authentication, SQLite database
- **Frontend**: Vue 3 with TypeScript, Tailwind CSS 4, and Reka UI components
- **Routing**: Laravel Wayfinder for type-safe route generation
- **Auth**: Full authentication flow with 2FA support via Laravel Fortify
- **Build**: Vite with SSR capabilities

## Key Project Patterns

### Component Architecture
- **UI Components**: Located in `resources/js/components/ui/` using Reka UI (shadcn-vue-style)
- **App Components**: Business logic components in `resources/js/components/`
- **Pages**: Inertia pages in `resources/js/pages/` with nested folders for auth/settings
- **Composables**: Reusable logic in `resources/js/composables/` (appearance, 2FA, etc.)

### Route Management with Wayfinder
- Auto-generated TypeScript routes in `resources/js/routes/index.ts`
- Use typed route helpers: `import { dashboard } from '@/routes'`
- Form actions: `dashboard.form()` for HTML forms, `dashboard()` for navigation
- Routes defined in `routes/web.php` and `routes/settings.php`

### Authentication Flow
- **Fortify Integration**: All auth views rendered via Inertia in `app/Providers/FortifyServiceProvider.php`
- **Auth Pages**: `resources/js/pages/auth/` (Login, Register, ResetPassword, etc.)
- **2FA Support**: Full implementation with QR codes and recovery codes
- **Middleware**: Standard Laravel auth middleware on protected routes

## Development Workflows

### Local Development
```bash
composer run dev    # Starts all services: Laravel server, queue, logs, Vite
composer run setup  # Initial project setup with dependencies
```

### Testing
```bash
composer test       # Runs Pest PHP tests
npm run lint        # ESLint for Vue/TypeScript files
npm run format      # Prettier formatting
```

### SSR Development
```bash
composer run dev:ssr  # Development with SSR enabled
npm run build:ssr     # Build for SSR production
```

## Critical Configuration

### Inertia SSR Setup
- **Client**: `resources/js/app.ts` with theme initialization
- **Server**: `resources/js/ssr.ts` for SSR rendering
- **Config**: `config/inertia.php` enables SSR on port 13714

### Theme System
- **Composable**: `useAppearance()` handles light/dark/system themes
- **Persistence**: Uses both localStorage (client) and cookies (SSR)
- **Initialization**: `initializeTheme()` called in app.ts

### Form Handling Patterns
- **Inertia Forms**: Use `useForm()` from `@inertiajs/vue3`
- **Validation**: Server-side Laravel validation, errors passed to Vue
- **Example**: See auth forms and settings forms for patterns

## File Conventions

### Vue Components
- **Naming**: PascalCase for components (`AppHeader.vue`, `UserInfo.vue`)
- **Structure**: Composition API with `<script setup lang="ts">`
- **Styling**: Tailwind classes with Reka UI component system

### Laravel Controllers
- **Settings**: Grouped in `app/Http/Controllers/Settings/`
- **Actions**: Fortify actions in `app/Actions/Fortify/`
- **Returns**: Always return Inertia responses for SPA behavior

### Database
- **Primary DB**: SQLite (`database/database.sqlite`)
- **Migrations**: Include 2FA columns in users table
- **Factories**: Standard Laravel factories for testing

## Integration Points

### Frontend ↔ Backend
- **Data Flow**: Laravel controllers → Inertia props → Vue components
- **Route Generation**: Wayfinder syncs Laravel routes to TypeScript
- **Form Submissions**: Inertia handles CSRF and method spoofing automatically

### External Dependencies
- **Reka UI**: Component library similar to shadcn/ui
- **Lucide Icons**: Via `lucide-vue-next`
- **Tailwind CSS 4**: Latest version with new features
- **Laravel Fortify**: Handles all authentication logic

## Key Files to Reference
- `vite.config.ts`: Build configuration with SSR and Wayfinder
- `app/Providers/FortifyServiceProvider.php`: Auth view configuration
- `resources/js/app.ts` & `resources/js/ssr.ts`: App initialization
- `composer.json` scripts: Development workflow commands
- `components.json`: UI component system configuration

## Common Tasks
- **New Pages**: Create in `resources/js/pages/`, add route in `routes/web.php`
- **New Components**: Use Reka UI patterns from `resources/js/components/ui/`
- **Auth Features**: Extend Fortify actions and update corresponding Vue pages
- **API Routes**: Not typically used - prefer Inertia for most interactions