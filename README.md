# Barakendua Smart Village - Day 6 (Health and Agriculture)

Digital Village, Developed Village.

## Run locally
- Quick: open `index.html` in a browser (scripts are classic, so no server is needed).
- Recommended: `python3 -m http.server 8000` in this folder, then open http://localhost:8000

## Where things live
- `index.html` - homepage (hero, DEMO DATA stats, information cards, culture preview)
- `css/style.css` (base, header, hero, sections, footer), `css/dashboard.css` (stat cards), `css/responsive.css` (breakpoints), `css/admin.css` (reserved)
- `js/utils.js` helpers and icons, `js/i18n.js` translations (English, Hindi), `js/demo-data.js` DEMO values, `js/app.js` startup
- `components/header.js`, `footer.js`, `cards.js` - reusable UI; `sidebar.js`, `tables.js` reserved
- `pages/*.html` - one placeholder per module, `admin/*.html` - placeholders, no login yet
- `database/*.sql`, `js/config.js|supabase.js|data.js|charts.js` - Day 3 database integration; `js/auth.js|admin.js|admin-population.js`, `database/auth_setup.sql` - Day 4 admin panel (see below); `js/admin-crud.js|modules.js` - Day 5 (see below); `js/map.js`, `service-worker.js` - reserved for later days
- `assets/images/hero-landscape.svg` is an illustration; replace it with a real village photo.

## Notes
- Homepage and dashboard numbers come from Supabase when `js/config.js` is filled in; otherwise they stay DEMO DATA. `js/demo-data.js` is kept only as the fallback and for card icons/order.
- Verify the Hindi spelling of the village name and the culture text with villagers.

## Day 2 additions
- Homepage: Village development, Latest news and Gallery preview sections (all DEMO DATA / placeholders).
- `pages/dashboard.html`: 15 statistic cards and 8 Chart.js charts. Chart.js is bundled in `assets/vendor/chart.umd.js`, so it works offline.
- Dashboard data lives in `js/demo-data.js` (`BSV.DEMO_DASH`). Age groups are 0-12, 13-19, 20-35, 36-59, 60+ and add up to the total population.
- `js/charts.js` draws the charts and redraws them when the language changes.

## Day 3 additions
- Full database in `database/`: `schema.sql`, `relationships.sql`, `views.sql`, `policies.sql`, optional `seed_sample.sql`, and `remove_sample_data.sql`. Follow `DEPLOY.md` for setup and Vercel deployment.
- `js/config.js` (Supabase URL + anon key), `js/supabase.js` (small REST client), `js/data.js` (loads figures, falls back to DEMO DATA, reports which source is shown).
- Homepage statistics and the whole dashboard (15 cards, 8 charts) now come from one database call, `dashboard_data()`.
- Every number on those pages is labelled: DEMO DATA, SAMPLE DATA, or live figures. The label also follows the language switch.
- Privacy: visitors can only read totals. Personal tables are locked by Row Level Security (viewer / editor / admin / super_admin roles are already defined).
- Not built yet: the remaining public module pages (schemes, culture, ...), maps, PWA.

## Day 4 additions
- `admin/login.html`: email + password sign-in (Supabase Auth). The session is kept in sessionStorage and refreshed automatically; an unsafe `?next=` address is ignored.
- Admin shell with a role-aware menu (`js/admin.js`): Dashboard (live figures), Population, Users & roles; Education, Health, Agriculture, Infrastructure and Reports are planned placeholders.
- `admin/population.html` (`js/admin-population.js`): residents (search, paging, add, edit, delete) and households (add, edit, delete, member counts). Editors can add and edit; admins can also delete.
- `admin/users.html`: super admin changes roles. You cannot edit your own role, and the database refuses to remove the last super admin.
- `database/auth_setup.sql`: profile created automatically for every new user, plus the last-super-admin safeguard. Setup steps are in `DEPLOY.md` section 5.
- Everything typed by users is escaped before it is shown, so a name can never run code.

## Day 5 additions
- Public pages now read from the database: `pages/population.html` (8 figures, 4 charts), `pages/education.html` (schools, students, teachers, education chart and school list), `pages/water.html` (working / not working sources and list), `pages/roads.html` (roads, total length, public facilities). All text, table headings and values follow the English/Hindi switch.
- Every page keeps the DEMO DATA / SAMPLE DATA / live label. When the database is not connected, is empty or cannot be reached, the figures fall back to DEMO DATA and the lists show a short explanation instead of a table.
- Admin data entry (`js/admin-crud.js`): **Education** (schools) and **Infrastructure** (water sources, roads, facilities) with search, paging, add, edit and delete. Editors add and edit; admins and above delete; viewers cannot open these pages. Numbers are checked before saving (whole numbers 0 or more; road length 0 to 9999.99).
- No database changes were needed: the public site reads these four tables with the public key because `policies.sql` already allows read-only access to them. Names are shown as text only, never as HTML.
- Not built yet: Health, Agriculture and Reports forms; the other public module pages.

## Day 6 additions
- New database file `database/health_agriculture.sql` (run after `auth_setup.sql`): tables `health_facilities`, `health_camps`, `crops`, `livestock`, with the same security rules as the other reference tables (public read, editors add and edit, admins delete). It also teaches the SAMPLE DATA detector about the new tables. Optional `seed_sample_health_agriculture.sql` loads clearly marked sample rows; `remove_sample_data.sql` removes them (it also works if the Day 6 tables do not exist yet).
- Public **Health** page: facilities, staff, beds, camps held, people served, a facility-type chart, and two lists. Public **Agriculture** page: farmers (counted from residents), crops, cultivated area, livestock, a chart of area by season, a livestock chart and two lists. Both follow the English/Hindi switch and fall back to DEMO DATA when the database is not available.
- Admin **Health** (Facilities, Camps) and **Agriculture** (Crops, Livestock): add, edit, delete with the same role rules as before. Camp dates are checked (2000 to 2100); crop area up to 99999.99 acres; counts must be whole numbers.
- Every public page now shows SAMPLE DATA if any record shown on that page is sample data, not only when the dashboard says so.
- The admin message is cleared when a new save starts, so an old "Added." can no longer be mistaken for the current result.
- Not built yet: Reports; the public pages for schemes, culture, employment, news, gallery and the rest.
