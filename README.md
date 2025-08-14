# AccessWise

AccessWise es un sistema de control de acceso universitario diseñado para gestionar usuarios, roles, credenciales, puertas, sensores y registros de acceso de manera segura y eficiente. Construido con un enfoque full-stack, utiliza **Next.js** (TypeScript) para un frontend reactivo, **Node.js + Express** (TypeScript) para un backend robusto, **PostgreSQL** con Prisma para la base de datos, y **Cypress** para pruebas E2E, siguiendo principios de código limpio y arquitectura limpia.

## Características
- **Autenticación**: Login y registro con JWT y roles/permisos (RBAC).
- **Gestión**: CRUD para usuarios, roles, permisos, credenciales, puertas y sensores.
- **Accesos**: Registro y visualización de logs de acceso con filtros (fecha, usuario, puerta).
- **UI/UX**: Interfaz responsiva con Tailwind CSS y componentes reutilizables (Shadcn/UI).
- **Testing**: Pruebas E2E con Cypress, cubriendo >80% de flujos críticos.
- **Despliegue**: Monorepo con Turborepo, deploy en Vercel (frontend) y Render (backend).

## Requisitos
- Node.js >= 18
- PostgreSQL >= 15
- Docker (opcional, para desarrollo local)

## Instalación
1. Clona el repositorio:
   ```bash
   git clone https://github.com/calypsobronte/AccessWise.git
   cd AccessWise
   ```
2. Instala dependencias:
   ```bash
   npm install
   ```
3. Configura variables de entorno en `.env` (ver `.env.example`).
4. Inicia la base de datos (con Docker):
   ```bash
   docker-compose up -d
   ```
5. Aplica migraciones de Prisma:
   ```bash
   cd apps/backend && npx prisma migrate dev
   ```
6. Inicia el proyecto:
   ```bash
   npm run dev
   ```

## Ejecución de Tests
- Tests E2E con Cypress:
  ```bash
  npm run test:e2e
  ```
- Abrir Cypress interactivo:
  ```bash
  npm run test:open
  ```

## Estructura
- `apps/frontend/`: Next.js con TypeScript, Tailwind, Cypress.
- `apps/backend/`: Node.js + Express, Prisma, clean architecture.
- `packages/`: Tipos compartidos, ESLint y Prettier configs.
- `.github/workflows/`: CI/CD con GitHub Actions.
