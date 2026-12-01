
- Roles live in public.user_roles checked via has_role(); the owner email gets admin by an auth.users insert trigger. Why: admin must never come from client or profile data.
- The app has no sign-in by owner decision; data tables are publicly readable and page_layouts publicly writable. Why: owner chose open access over login (Dec 2026).
