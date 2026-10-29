# Household Sync

Share one kitchen, shopping list and calendar across everyone's phones.

1. On one phone: **Settings › Household sync**, name it and tap **Start**. You get a code like `ABCD-1234-EF56-7890`.
2. On the other phones: enter the code and tap **Join**. This replaces that phone's kitchen with the shared one.
3. Changes sync automatically a couple of seconds after you make them, and when you reopen the app. It keeps working offline and catches up later.

If two phones edit at the same time, the newest cloud copy wins and anything newly added on your phone is kept.

Personal settings (wood finish, haptics, cabinet style) stay per phone. Treat the code like a key: anyone with it can see and edit your kitchen. **Leave** stops syncing on that phone.

*Technical:* data lives in Supabase in an isolated `shelfstock` schema that isn't exposed through the API. The app only calls three functions (`shelfstock_create`, `shelfstock_pull`, `shelfstock_push`) with optimistic versioning. SQL: `supabase/shelfstock_household_sync.sql`.
