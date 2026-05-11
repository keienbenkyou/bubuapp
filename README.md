# 🌸 Tiny Bloom — Baby Tracker v2
### Shared · Synced · Installable on iPhone

---

## What's new in v2

- ✅ **Partner sharing** via Supabase (real-time sync across two phones)
- ✅ **Edit any log** — tap ✏️ on any feed, sleep, diaper, or growth entry
- ✅ **Smart wind-down alert** — fires 10 min before the overtiredness threshold
- ✅ **Overtiredness danger alert** — fires when baby exceeds the wake window
- ✅ **Soft sleep tip** — shows when baby enters the ideal sleep window

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app (all-in-one) |
| `manifest.json` | PWA install metadata |
| `sw.js` | Service worker — offline support |
| `icon-192.png` | App icon — add your own 192×192 PNG |
| `icon-512.png` | App icon large — add your own 512×512 PNG |

---

## Step 1 — Set up Supabase (free, for partner sync)

### 1a. Create a project
1. Go to [supabase.com](https://supabase.com) → Sign up free
2. **New Project** → name it `tinybloom` → pick a region near you
3. Wait ~2 min for provisioning

### 1b. Create tables — paste this into SQL Editor → Run

```sql
create table if not exists households (
  id text primary key,
  baby_name text,
  dob text,
  created_by text,
  created_at timestamptz default now()
);

create table if not exists logs (
  id bigserial primary key,
  household_id text references households(id),
  client_id text,
  type text,
  logged_by text,
  data jsonb,
  created_at timestamptz default now()
);

create index if not exists logs_household_idx on logs(household_id);
create index if not exists logs_client_id_idx on logs(client_id);

alter table households enable row level security;
alter table logs enable row level security;
create policy "Allow all" on households for all using (true) with check (true);
create policy "Allow all" on logs for all using (true) with check (true);
```

### 1c. Get your keys
Settings → API → copy **Project URL** and **anon public key**

---

## Step 2 — Configure the app

On the setup screen, tap **⚙️ Configure Supabase** and paste both values.
Both partners need to enter the same URL + key on their phones.

---

## Step 3 — Share with your partner

1. **You** create a household → get a code like `LILY-2847`
2. **Partner** opens the app → taps **Join Partner's Household** → enters your code
3. Logs sync every 15 seconds. The coloured dot in the header shows sync status:
   - 🟢 Green = synced
   - 🟡 Yellow = syncing
   - 🔴 Red = offline / error
   - ⚫ Grey = local only

---

## Step 4 — Host on GitHub Pages

1. **github.com** → New repo → name `baby-tracker` → Public
2. Upload all files from this folder
3. **Settings → Pages** → Source: main / root → Save
4. URL: `https://YOUR-USERNAME.github.io/baby-tracker/`

---

## Step 5 — Install on iPhone

1. Open the URL in **Safari** (not Chrome)
2. **Share → Add to Home Screen → Add**
3. App opens fullscreen like a native app ✅
4. Works offline after the first load

---

## Wake Window Alert Thresholds

| Age | Ideal window | ⏰ Wind-down alert | 😩 Overtired alert |
|-----|-------------|-------------------|-------------------|
| 0–4 weeks | 45–60 min | 50 min awake | 60 min awake |
| 1–2 months | 60–90 min | 80 min awake | 90 min awake |
| 2–4 months | 90–120 min | 110 min awake | 120 min awake |
| 4–6 months | 90–150 min | 140 min awake | 150 min awake |
| 6–9 months | 2–3 hrs | 170 min awake | 180 min awake |
| 9–12 months | 3–4 hrs | 230 min awake | 240 min awake |

Update **Settings → Baby Profile → Age Group** as baby grows to keep alerts accurate.

---

## CSV Export columns

`ID · Type · Logged By · Timestamp · Detail1 · Detail2 · Detail3 · Notes`

Open directly in Excel, Numbers, or Google Sheets.

---

Made with 💜 for tired but wonderful new parents.
