# DEPLOY_CHECKLIST.md — Pre-Release Verification

- [ ] **UI Check (Mobile):** Tested on 360px–430px viewport with no horizontal scroll and proper safe areas.
- [ ] **Language:** All user-facing text is in `pt-BR`; code/variables are in English.
- [ ] **Local Storage:** Works cleanly on a fresh browser session (empty state handled).
- [ ] **Supabase (if applicable):** RLS enabled, `anon key` only, no `service_role` exposed.
- [ ] **PWA Cache:** Incremented cache version in `sw.js` (`CACHE_NAME`).
- [ ] **GitHub & Vercel:** Committed to `main`, Vercel build succeeded without warnings.
- [ ] **Real Device Test:** Opened installed PWA on smartphone, forced refresh, and verified main flow.
