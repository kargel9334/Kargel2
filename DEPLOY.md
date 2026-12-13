# Day 3 setup: connect Supabase and deploy on Vercel

## 1. Create the database (about 10 minutes)
1. Create a free project at https://supabase.com (region: Mumbai / `ap-south-1` is closest).
2. Open **SQL Editor** and run these files from the `database/` folder, **in this order**, one at a time:
   1. `schema.sql` (tables)
   2. `relationships.sql` (links and indexes)
   3. `views.sql` (public totals and the `dashboard_data()` function)
   4. `policies.sql` (security rules; run this before putting any real data in)
   5. `auth_setup.sql` (Day 4: automatic user profiles and the last-super-admin safeguard)
   6. `health_agriculture.sql` (Day 6: Health and Agriculture tables and security rules)
   7. `seed_sample.sql` and `seed_sample_health_agriculture.sql` (OPTIONAL: test data so you can see the pages working)
3. Each run should end with "Success". Re-running a file is safe.

## 2. Connect the website
1. In Supabase open **Project Settings > API**.
2. Copy **Project URL** and the **anon public** key into `js/config.js`.
3. Never put the `service_role` key anywhere in this folder. The anon key is public by design; `policies.sql` limits what it can do.
4. Open the site (`python3 -m http.server 8000`, then http://localhost:8000). The homepage and `pages/dashboard.html` now read from the database.

What the label above the numbers means:

| Label | Meaning |
|---|---|
| DEMO DATA (database not connected) | `js/config.js` still has the placeholders |
| DEMO DATA (no village records yet) | connected, but there are no residents in the database |
| DEMO DATA (could not be reached) | wrong URL/key, no internet, or the SQL was not run |
| SAMPLE DATA | the test records from `seed_sample.sql` are loaded |
| Live figures... | real data only |

## 3. Before going public
- Run `database/remove_sample_data.sql` to delete all sample rows. Real rows are never touched.
- The public site only receives totals. `residents` (names, birth dates) and `households` cannot be read without a signed-in editor/admin account; this is enforced by the database, not by the website.

## 4. Deploy on Vercel
1. Push this folder to a GitHub repository.
2. On https://vercel.com choose **Add New > Project**, import the repository.
3. Framework preset: **Other**. Leave the build command empty and the output directory as `.` (this is a static site).
4. Deploy. `vercel.json` adds basic security headers.
5. Changing `js/config.js` requires a new commit and deployment.

## 5. Admin panel (Day 4)
**Create the first super admin (once):**
1. Supabase > **Authentication > Users > Add user > Create new user**. Enter your email and a strong password and tick **Auto Confirm User**.
2. In **SQL Editor** run (with your own email):
   `update public.profiles set role = 'super_admin' where email = 'you@example.com';`
3. Supabase > **Authentication > Sign In / Providers** (or Settings): turn **off** "Allow new users to sign up". Accounts should only be created by you.
4. Open `admin/login.html` and sign in.

**Daily use**
- **Population**: add, edit, search and (admin and above) delete residents and households.
- **Users & roles** (super admin only): create more accounts in Supabase as above; they start as Viewer. Give each person the lowest role that fits: Editor for data entry, Admin for deleting, Super admin only for you.
- Role rules are enforced by the database. Hiding a button on the screen is only a convenience.
- The session ends when the browser tab is closed. Sign out on shared computers.

- **Education** (schools) and **Infrastructure** (water sources, roads, facilities): same add / edit / search rules as Population. Choose the type from the list; numbers must be 0 or more.
- The public pages Population, Education, Water and Roads update as soon as you save a record (reload the page).

- **Health** (facilities, camps) and **Agriculture** (crops, livestock): needs `health_agriculture.sql` to have been run. Farmer numbers on the Agriculture page are counted from residents whose occupation is Farmer.

**Not yet built:** Reports shows a "planned" notice.

**Upgrading from Day 5:** run only `health_agriculture.sql` (and, if you want test data, `seed_sample_health_agriculture.sql`) in the SQL Editor, then replace the website files.

## Adding records without the admin panel
You can still use Supabase **Table Editor** (it uses the project owner's access).
Allowed values:
- `education_level`: below_10, class_10, class_12, graduate, postgraduate, phd, technical
- `occupation`: government, private, self_employed, business, farmer, skilled_worker, unemployed
- water source `source_type`: handpump, well, pond, other
- infrastructure `asset_type`: street_light, drainage, public_toilet, community_building, playground (roads have their own table)
- health `facility_type`: phc, sub_centre, anganwadi, pharmacy, clinic, other; `camp_type`: vaccination, eye, general, maternal, other
- crop `season`: kharif, rabi, zaid; livestock `animal_type`: cow, buffalo, goat, poultry, other

## How the numbers are calculated
Population = residents with `is_alive = true`. Age groups come from `birth_date` (0-12, 13-19, 20-35, 36-59, 60+). The education chart counts each person once, by highest level. Population growth uses `population_history` plus this year's live count; births/deaths use `vital_stats`.
