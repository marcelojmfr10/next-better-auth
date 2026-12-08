# 04-better-auth

Autenticación con Better Auth: email, GitHub, Google y 2FA.

## Stack

- Next.js 16.2.7
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- PostgreSQL (pg) 8.22.0
- Better Auth 1.6.23

## Arquitectura

- Servidor y cliente Better Auth separados; sesiones en PostgreSQL (`pg`).

### Estructura

| Ruta | Contenido |
|---|---|
| `app/auth/` | login, register, two-factor y componentes |
| `app/dashboard/` | Área protegida y ajustes de seguridad (2FA con QR) |
| `app/api/auth/[...all]/` | Handler de Better Auth |
| `lib/` | `auth.ts` (servidor), `auth-client.ts` (cliente) |
| `proxy.ts` | Protección de rutas |
| `better-auth_migrations/` | SQL de tablas |

## Puesta en marcha

```bash
pnpm install
cp .env.template .env   # completar valores
pnpm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `DATABASE_URL`
- `BETTER_AUTH_SECRET`
- `BETTER_AUTH_URL`
- `GITHUB_CLIENT_ID`
- `GITHUB_CLIENT_SECRET`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |

## Notas

- En Next 16 el middleware se llama `proxy.ts`.
- Sin docker-compose: se necesita un PostgreSQL accesible.
- Aplicar el esquema de `better-auth_migrations/` antes de usar.
