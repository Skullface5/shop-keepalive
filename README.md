# shop-keepalive

Daily external keep-alive for two client Supabase projects so they are never
auto-paused by Supabase's Free-plan inactivity rule (a project with no DB
activity for ~7 days is paused).

- rosa  -> dtwciuhwwanwlwpydeko.supabase.co
- mondial -> xuwumbdyfywmxuzlvvul.supabase.co

The workflow (`.github/workflows/keepalive.yml`) runs once a day on GitHub's
runners and does a tiny authenticated REST read against each project. A daily
heartbeat commit keeps the repo active so GitHub never auto-disables the cron
after 60 days of inactivity.

Keys are stored as repo secrets (`ROSA_KEY`, `MONDIAL_KEY`) — they are the
public anon/publishable keys that already ship in each shop's front-end JS.
