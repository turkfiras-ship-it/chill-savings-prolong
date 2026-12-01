
- App data tables are readable only by signed-in users; all platform routes sit behind RequireAuth (/auth is the only public page). Why: security scan flagged public read/write policies.
- Roles live in public.user_roles checked via has_role(); the owner email gets admin by an auth.users insert trigger. Why: admin must never come from client or profile data.
- Only admins may write page_layouts. Why: layout edits change what every viewer sees.
