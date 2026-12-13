# PostgreSQL tools for Openstead Studio

Copy the database URI from **Connect → Direct** and replace its password placeholder. The CLI can generate types by opening that PostgreSQL connection directly.

```sh
supabase gen types typescript --db-url "$OPENSTEAD_DATABASE_URL" > database.types.ts
```

For a TLS pooler, use `sslmode=verify-full` and the project CA downloaded from Studio. If a tool needs session state or prepared statements, use the direct connection when available.

Prisma and Drizzle also accept standard PostgreSQL URLs. Keep database URLs in your local secret store or environment. Hosted Supabase commands such as `login`, `link`, and `projects list` target Supabase's management API. This fork leaves that behavior intact.
