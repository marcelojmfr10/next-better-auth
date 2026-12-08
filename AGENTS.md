<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

<!-- docs:arquitectura -->

# AGENTS.md — 04-better-auth

Autenticación con Better Auth: email, GitHub, Google y 2FA.

## Stack

- Next.js 16.2.7
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- PostgreSQL (pg) 8.22.0
- Better Auth 1.6.23

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/auth/` | login, register, two-factor y componentes |
| `app/dashboard/` | Área protegida y ajustes de seguridad (2FA con QR) |
| `app/api/auth/[...all]/` | Handler de Better Auth |
| `lib/` | `auth.ts` (servidor), `auth-client.ts` (cliente) |
| `proxy.ts` | Protección de rutas |
| `better-auth_migrations/` | SQL de tablas |

## Arquitectura

- Servidor y cliente Better Auth separados; sesiones en PostgreSQL (`pg`).

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.

## Precauciones

- En Next 16 el middleware se llama `proxy.ts`.
- Sin docker-compose: se necesita un PostgreSQL accesible.
- Aplicar el esquema de `better-auth_migrations/` antes de usar.
- Variables de entorno: `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`. No versionar valores reales.

Más detalle en [README.md](./README.md).
