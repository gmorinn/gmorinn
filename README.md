# Hi, I'm Guillaume 👋

**Senior Backend Engineer** · Go · TypeScript (Node.js) · PostgreSQL

I build APIs, data models and search for products in production. What I enjoy most is finding out why a system hits its limits, fixing it, and measuring the result.

- 🏃 Currently: backend at **Racemappr**, a ticketing and social platform for sports events
- 📍 Remote from France · French, English, Spanish
- 💼 Open to Senior Backend roles (Go, Node.js)

## Recent work

- **SQL performance**: a production query went from **1.9 s to 10 ms** (190×, 50k orders) after replacing per-row RLS with a single access check and index-based lookups. No more timeouts.
- **Search**: migrated a PostgreSQL → Typesense sync (**146k+ events**, 7 collections) from pg_cron triggers to **Change Data Capture** over logical replication, with a zero-downtime cutover and instant rollback.
- **LLM pipeline**: multi-agent pipeline that finds, qualifies and extracts events from the web. Model migration validated by replay: recall **67% → 89%**, cost per event **cut 7×**.
- **GraphQL APIs in Go**: schema-driven (gqlgen + sqlc), up to ~120 operations per API, with JWT auth, role directives, query complexity limits and DataLoader against N+1.

## How I work

I write technical decisions down (ADRs, specs) before coding, and I check every change against a measured baseline.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=go,ts,nodejs,postgres,graphql,supabase,nextjs,react,docker,githubactions,linux" alt="Go, TypeScript, Node.js, PostgreSQL, GraphQL, Supabase, Next.js, React, Docker, GitHub Actions, Linux" />
</p>

Also: Typesense · Change Data Capture · PostGIS · Stripe Connect · Vercel AI SDK · pgTAP · React Native

## Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/guillaume-morin-web)
[![Email](https://img.shields.io/badge/Email-guillaume.morin974%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:guillaume.morin974@gmail.com)
