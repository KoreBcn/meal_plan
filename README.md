# Mealwise

A shared meal planner backed by Supabase. Household members see the same ingredients, dishes, weekly plan, and shopping checklist. Shopping-list checks and planner changes sync live between open screens.

## Features

- Manage ingredients and reusable dishes, including dish type, serving count, star ratings, and automatically calculated ingredient costs
- Browse dishes in historical order
- Plan up to seven meals in one compact weekly view, with searchable dish selection and per-meal ingredient exclusions
- Search for individual ingredients in the weekly planner and manage them in their category buckets
- Generate a categorized shopping list with estimated costs; it opens by default when nonempty, otherwise Analytics opens
- Sort Item Insights by total spent or times bought
- Select an item in Item Insights to edit its category without resetting active filters or selections
- View spreadsheet history and live weekly meal rankings
- Share one meal plan with authorized household accounts

## Supabase setup and data import

1. Enable Email sign-in in **Authentication → Providers**, disable user signups in **Authentication → Providers → Email**, and add `http://localhost:8001` to **Authentication → URL Configuration**.
2. Create and confirm each household account manually in **Authentication → Users** in the Supabase dashboard. The import authorizes all currently confirmed Supabase accounts; later accounts must be added manually and can be authorized by rerunning or updating the membership import.
3. In the Supabase SQL Editor, run [`supabase/supabase-import.sql`](./supabase/supabase-import.sql). It includes the schema/security updates, replaces existing app data for all accounts, and imports the spreadsheet into one shared plan. It runs in a transaction; if validation fails, the changes roll back. Review the script before running it.

The source's unit column was blank, so imported ingredients use the generic `unit` label. Where a name had conflicting prices, the import uses the highest listed price.

The standalone [`supabase/supabase-schema.sql`](./supabase/supabase-schema.sql) defines the shared household schema for a fresh project. The import script includes these definitions, so you do not need to run both scripts for this project.

If your database is already set up, run the updated [`supabase/supabase-schema.sql`](./supabase/supabase-schema.sql) once to add or update the shared individual shopping-items table, per-meal ingredient exclusions, and access policies. This schema update preserves existing meal-plan data.

Create `supabase/supabase-config.js` using [`supabase/supabase-config.example.js`](./supabase/supabase-config.example.js) as a template, then add your Supabase project URL and publishable key. The app loads this configuration in the browser, so it must contain only the publishable key; never put a service-role key in this file.

After the shared schema exists, run [`supabase/supabase-receipt-schema.sql`](./supabase/supabase-receipt-schema.sql) in the Supabase SQL Editor. It creates the receipt item dimension and receipt line-item fact table, with household-member RLS policies. The dimension stores a nullable category on each canonical item; facts reference it by UUID. Re-run this script on an existing receipt database to add `supermarket` and `price_per_unit` and backfill unit prices from existing amounts and prices. Existing supermarkets remain unknown until their receipts are re-imported. Supabase initialization and seed SQL are kept in the [`supabase/`](./supabase/) folder.

Before deploying the refund-aware importer or analytics, re-run the receipt schema script to add the `refund` column to an existing database.

## Run locally

Run the local app server:

```bash
python scripts/receipt_server.py
```

Then open http://localhost:8001 and sign in. The app reads and writes meal-plan and receipt analytics data to Supabase. The local server only serves the app and listens on loopback.

When the app is hosted over HTTPS, add it to your mobile home screen from the browser menu to use the A&C icon. An existing home-screen shortcut may need to be removed and added again to refresh its name or icon.

## Gmail receipt import setup

The [`scripts/gmail_api.py`](./scripts/gmail_api.py) utility connects to the Gmail account `c2015465@gmail.com` using Google's OAuth 2.0 flow and the read-only Gmail scope. It searches Gmail with `subject:receipt` and writes parsed line items to Supabase. It does not modify or delete emails. Receipt import and local server scripts are kept in the [`scripts/`](./scripts/) folder.

1. In the [Google Cloud Console](https://console.cloud.google.com/), create or select a project, enable the Gmail API, and configure the OAuth consent screen for your account.
2. Create an OAuth client ID with application type **Desktop app**. Download its JSON file into the project root and name it `credentials.json`. Do not commit this file.
3. Install the script dependencies from the project root with `python -m pip install -r requirements.txt`.
4. Run an importer command below. Complete the Gmail browser sign-in as `c2015465@gmail.com` and enter your Supabase household account email and password when prompted. The Supabase password is not saved; the script uses the publishable key and existing RLS policies, never a service-role key. The Gmail OAuth token is saved locally in `token.json`, which is excluded from Git.

For initial setup, run [`supabase/supabase-receipt-item-seed.sql`](./supabase/supabase-receipt-item-seed.sql) in the Supabase SQL Editor after installing the receipt schema. It inserts the existing item list with best-guess categories using the meal planner's existing vocabulary (`Fruit`, `Vegetable`, `Protein`, `Dairy`, `Bakery`, `Pantry`, `Frozen`, and `Other`). The seed uses `ON CONFLICT DO NOTHING`, so it is safe to rerun and does not overwrite existing items or user category edits. The importer no longer reads or depends on `receipt_items.csv`; future items are created without a category and flagged for user review in Item Insights.

Run `python scripts/gmail_api.py` to import regular receipt emails with either `Receipt` or `Kvittering` in the subject, or `python scripts/gmail_api.py --netto-history` to parse `.eml` attachments from emails whose subjects contain **Netto receipts history** or **Anna receipt history**. The parser stores purchase date, item, amount, total price including bottle/can deposits, calculated `price_per_unit`, owner (`A` when the receipt subject contains `Kvittering`, otherwise `C`), supermarket, transaction ID, `Rabat` discount, and `Netto Plus rabat` discount. Discounts are stored as positive amounts and excluded from product names. For a subject such as `Receipt from Føtex Rødovre - 29. oktober 2026`, the supermarket is the name after `Receipt from` without the trailing date; Føtex branches are recorded as `Føtex`. Other subjects containing `Netto` identify Netto. History attachments are identified as Netto. Otherwise the supermarket is unknown. The parser supports the existing HTML table layouts regardless of supermarket; emails with unrecognized layouts are reported for later parser updates. Re-imports are idempotent using a stable key per receipt line and refresh the owner, known supermarket, and parsed discounts and corresponding product for previously imported lines.

Negative-price lines are omitted as items and their combined value is stored as a positive refund on the first non-negative line of the same receipt. Re-imports refresh that refund without changing the other lines' keys. A receipt with refunds but no non-negative line fails the import rather than losing the refund. Refunds reduce spending totals, including item and category totals for the line they are attached to; they are shown separately in receipt details and do not count as savings.

The regular import skips both history emails; their attachments are imported only with `--netto-history`. Skipping them does not remove previously imported duplicate facts.

The Analytics view reads receipt facts joined to the item dimension. It defaults to the current calendar month and year; select another year or use the monthly chart to select a month. Category, supermarket (including Unknown), and item filters refine the analytics. The calendar highlights matching shopping dates; hover a date to see its spend, supermarkets and savings, or select it to open its receipt lines in a dialog. The same details are included in each date's accessible label. Close the dialog to return to the month. The date's total discount includes regular and Netto Plus discounts. KPI totals follow the selected month or day and the other filters; monthly averages use the selected year's months with matching recorded purchases. Insights uses the year, category, supermarket and item filters, but not the month or day selected in Spending. It lists matching items, categories and supermarkets ranked by spend, with 10 per page in each view. Items without any receipt history remain available for editing unless a supermarket is selected. Select a category or supermarket bar to filter Top Items; select it again to clear the selection. Changing the filters or switching breakdown charts clears the bar selection. The ingredients and dishes lists show 10 items per page.

Analytics opens by default. On mobile, filters are hidden by default. Use the eye icon beside the analytics tabs to show or hide them without clearing them.
In Item Insights, use the eye button to show only uncategorized items and select an item to edit its category. The active Insights filters still apply.
Its purchase counts and spending cover all years and months. Category, supermarket and item filters still apply.

Receipt details are grouped by supermarket and date, with price and savings totals followed by item, amount and price rows. Select a column heading to sort each supermarket's items; select it again to reverse the order. Amounts sort by their displayed numeric quantity without converting units. Items with savings show a discount beneath the price; discounts include regular and Netto Plus discounts.

The calendar shades shopping days by their total relative to the highest daily spend in the selected month. KPIs and charts display rounded currency amounts; receipt details retain their original precision.

To test a clean history import after installing the receipt schema and seeding the dimension, run `python scripts/gmail_api.py --reset-and-netto-history`. The script parses every attachment from both history emails first, refuses to clear facts if any attachment fails parsing, then asks you to type `DELETE ALL RECEIPT FACTS` before deleting only `receipt_item_facts` and reimporting. Item dimensions and their categories, and Gmail messages, are preserved.

### Scheduled receipt import with GitHub Actions

The [receipt import workflow](./.github/workflows/receipt-import.yml) runs the regular receipt parser daily at 00:00 UTC and can also be started manually from the repository's **Actions** tab. GitHub scheduled workflows use UTC; the run time does not automatically adjust for daylight saving time. The import is idempotent, so repeated runs do not create duplicate receipt facts.

After importing, the workflow sends uncategorized product names to Cloudflare Workers AI (Llama 3.3 70B) for automatic categorization. Full emails, receipt dates and prices are not sent to the model. The model is instructed to categorize only when it estimates at least 90% confidence; uncertain items remain available for manual review in Item Insights. This self-assessed confidence is not a guarantee of accuracy. Existing categories and concurrent manual edits are preserved, and predictions can be edited in Item Insights. Cloudflare's free plan has a daily usage allowance; exceeding it fails the categorization step without undoing the receipt import. Existing duplicate receipt facts are not removed.

The response schema requests exactly one prediction per item. If the model still returns the wrong number of predictions, categorization retries that batch as smaller batches, which may use additional Cloudflare requests. A mismatch for a single item still fails the step rather than applying incomplete predictions.

Add these repository **Actions secrets** under **Settings → Secrets and variables → Actions**:

- `GMAIL_CLIENT_ID` and `GMAIL_CLIENT_SECRET`: the OAuth client ID and secret from the Google Cloud Desktop app credentials.
- `GMAIL_REFRESH_TOKEN`: the `refresh_token` from the local `token.json` created after signing into the Gmail account with `python scripts/gmail_api.py`. The token must have the Gmail read-only scope. Keep the token file private.
- `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`: the project URL and publishable key used in the local Supabase config.
- `SUPABASE_EMAIL` and `SUPABASE_PASSWORD`: the confirmed Supabase household account used to sign in. Its existing RLS membership must allow receipt imports.
- `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`: from **Workers AI → Use REST API** in the [Cloudflare dashboard](https://dash.cloudflare.com/). Create the Workers AI API token using the provided template, then add both values as GitHub Actions secrets. Do not commit or share the token.

The workflow refreshes Gmail access with the OAuth client credentials at runtime and uses the Supabase account's authenticated session, so no service-role key is needed. The workflow never writes OAuth credentials to the repository.
