# Upgrade to fundive v0.3.0: separate ocean-data projects

> **Done 2026-11-30**, following the steps below. The dry run listed only
> `20261129100000_trash_logs.sql`. The number of rows in `trash_logs` matched
> the number of readings counted in step 3. Their review status was kept, and no
> Almanac records were deleted. The app was deployed straight after the
> migration. The edge functions and the push worker were deployed next, and push
> notifications are still off. The signed-in checks below were not part of the
> upgrade and still need to be done by hand.

FunDive now has four separate ocean-data projects: the Almanac, Bathymetry, the
Coral Tracker and the Trash Tracker. Each has its own setting in
`fundive.config.ts`, and all four are on here. Bathymetry is still for
administrators only. The background is in FunDive's
[ocean-data.md](https://github.com/fundive/fundive/blob/main/docs/ocean-data.md).

## What changes

| Piece | Change |
| --- | --- |
| `fundive.config.ts` | `almanac`, `coralTracker`, `bathymetry` and `trashTracker` are set to `true`. `configVersion` stays 13. |
| Database | One migration, `20261129100000_trash_logs`. It copies trash readings from the Almanac to the new `trash_logs` table and keeps their review status. It deletes Almanac records that held only trash readings, then drops the Almanac's trash columns. |
| App | Trash logging moves from the Almanac form to its own page, `/trash`. |
| Edge functions and push worker | The code does not change. Deploying the functions also updates the `FUNDIVE_CONFIG` secret. |
| Worker names, domain, `.env.local` and workflows | No change. |

## What does not change yet

All records stay in our own Supabase database. The central databases planned for
the four projects and Ocean Data do not exist yet, and neither do their APIs, so
there is no address or key to set here. When a project's central database is
ready, a later FunDive release will add its settings and the steps for moving
our records.

## Before the upgrade

1. **Install:** run `npm install`. `package.json` pins fundive v0.3.0, the first
   release with these changes.
2. **Merge to `main`.** The GitHub workflows run only from `main`.
3. **Check the app.** Run `npx fundive build`. `npx fundive preview` uses the
   production database. Until the migration is applied, the Trash Tracker and
   Almanac submissions will not work in the preview. Do not submit test records.

## The upgrade

Run these steps from `main`, one after another, at a quiet time. From step 4
until a diver's app updates, that diver **cannot submit an Almanac record**.

1. `npx fundive db backup`
2. `npx fundive db push --dry-run`: the only migration listed must be
   `20261129100000_trash_logs.sql`. If it lists anything else, stop.
3. Count the readings that will be copied (read-only), and write down the
   result:

   ```sql
   select count(*) from public.almanac_records
   where trash_band is not null or cardinality(trash_kinds) > 0;
   ```
4. `npx fundive db push`
5. Run this straight away: `npx fundive build && npx fundive deploy`. Open apps
   show the "update available" banner. Divers must accept the update before
   they can submit an Almanac record.
6. `npx fundive functions deploy`
7. `npx fundive deploy push`

To use the workflows instead, run **Push migrations** with `dry_run` on, then
with it off. Then run **Deploy** with the target `all`. Do steps 1 and 3 by hand
first.

## Check

- `select count(*) from public.trash_logs;` matches the number from step 3,
  unless divers have already submitted new trash logs.
- `select max(version) from supabase_migrations.schema_migrations;` returns
  `20261129100000`.
- A diver's home screen shows Almanac, Coral tracker and Trash tracker, but not
  Bathymetry. An administrator can also open Bathymetry.
- The Almanac form has no trash fields, and `/trash` opens.
- As staff, `/trash` shows the review queue when trash logs are waiting.

## Rollback

**Do not go back to v0.2.1 after step 4.** Its Almanac form cannot submit
records to the upgraded database, and migrations cannot be undone. Fix problems
with a newer FunDive release. Use the backup from step 1 only as a last resort:
restoring it loses everything recorded since the backup.

To hide a project, set its feature to `false`, then build and deploy the app.
Its records are kept.
