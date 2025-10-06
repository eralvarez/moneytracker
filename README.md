# Money tracker

## Getting Started

- [UI components](https://mui.com/material-ui/all-components/)
- [Clerk/Prisma Ref](https://www.prisma.io/docs/guides/clerk-nextjs)
- [Prisma SQLite ref](https://www.prisma.io/docs/orm/overview/databases/sqlite)

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev`<br>`npm run start:dev` | Runs the app in development mode using Turbopack.<br>Available at [http://localhost:3000](http://localhost:3000).<br>Features hot-reload on changes. |
| `npm run build` | Builds the app for production using Turbopack.<br>Optimizes and bundles for best performance. |
| `npm start` | Runs the built app in production mode.<br>Available at [http://localhost:3000](http://localhost:3000). |
| `npm run prisma:generate` | Generates Prisma Client based on your schema.<br>Run after any changes to `schema.prisma`. |
| `npm run prisma:migrate [migration-name]` | Creates and applies a new database migration.<br>Use after schema changes.<br>Replace `[migration-name]` with your migration's name. |
| `npm run prisma:studio` | Opens Prisma Studio visual database browser.<br>View and edit database data. |
| `npm run prisma:reset` | ⚠️ Resets database: drops all data/tables and reapplies migrations.<br>**Warning:** This will delete all data. Use with caution. |