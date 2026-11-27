# Database schema, RLS & security triggers

Add **one new** timestamped migration under `supabase/migrations/<timestamp>_sumit_subscriptions.sql`. Never edit an already-applied migration (Lovable treats them as immutable history).

## Migration

```sql
-- 1. Roles (Lovable security invariant: roles live in their own table, never on profiles)
do $$ begin
  create type public.app_role as enum ('admin', 'moderator', 'user');
exception when duplicate_object then null; end $$;

create table if not exists public.user_roles (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) on delete cascade not null,
  role public.app_role not null,
  created_at timestamptz not null default now(),
  unique (user_id, role)
);
alter table public.user_roles enable row level security;

create or replace function public.has_role(_user_id uuid, _role public.app_role)
returns boolean language sql stable security definer set search_path = public
as $$ select exists (
  select 1 from public.user_roles where user_id = _user_id and role = _role
) $$;

-- 2. Subscription plans
create table if not exists public.subscription_plans (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  description text,
  duration_months integer not null default 1,
  price decimal(10,2) not null,          -- for recurring plans: the monthly charge; for one-time: total price
  is_recurring boolean not null default false,
  is_active boolean not null default true,
  display_order integer not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
alter table public.subscription_plans enable row level security;

-- 3. Payment records
create table if not exists public.payment_records (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) on delete set null,
  plan_id uuid references public.subscription_plans(id) on delete set null,
  amount decimal(10,2) not null,         -- exact amount charged in THIS transaction (never a computed annual total on a monthly charge)
  status text not null default 'pending', -- pending | processing | completed | failed | verification_failed
  provider_reference text,               -- Sumit PaymentID
  sumit_payment_id text,                 -- alias column kept for backwards compatibility if present
  recurring_item_id text,                -- Sumit RecurringCustomerItemID created by /billing/recurring/charge/
  provider_payload jsonb,                -- raw Sumit payloads for auditing/debugging
  completed_at timestamptz,
  failure_reason text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
alter table public.payment_records enable row level security;
create index if not exists idx_payment_records_user on public.payment_records(user_id);
create index if not exists idx_payment_records_provider_ref on public.payment_records(provider_reference);

-- CRITICAL REPLAY PROTECTION: a single Sumit PaymentID can complete at most ONE payment record.
-- Without this partial unique index, a paid PaymentID could be replayed against a more expensive plan.
-- Note: if adding to an existing production DB, verify there are no duplicate completed provider_reference rows first.
create unique index if not exists payment_records_completed_provider_ref_uniq
  on public.payment_records (provider_reference)
  where status = 'completed' and provider_reference is not null;

-- 4. Profiles columns (add only if missing — profiles is usually created by the template)
alter table public.profiles add column if not exists subscription_status text default 'inactive'; -- active | inactive | cancelled
alter table public.profiles add column if not exists subscription_end_date timestamptz;            -- always explicit end date of paid/committed period
alter table public.profiles add column if not exists sumit_customer_id bigint;                     -- Sumit CustomerID reused for follow-up charges & cancellation
alter table public.profiles add column if not exists recurring_item_id text;                       -- active Sumit standing order ID; null once cancelled
alter table public.profiles add column if not exists subscription_cancelled_at timestamptz;
alter table public.profiles add column if not exists privacy_accepted boolean default false;
alter table public.profiles add column if not exists privacy_accepted_at timestamptz;
alter table public.profiles add column if not exists marketing_consent boolean default false;
alter table public.profiles add column if not exists marketing_consent_at timestamptz;

comment on column public.payment_records.recurring_item_id is
  'Sumit RecurringCustomerItemID created by this charge (standing order)';
comment on column public.profiles.sumit_customer_id is
  'Sumit CustomerID, reused for follow-up charges and cancellation';
comment on column public.profiles.recurring_item_id is
  'Active Sumit standing order id; null once cancelled or never opened';

-- 5. Guard subscription fields on profiles from self-escalation
-- Standard "users can update own profile" RLS otherwise allows any logged-in user
-- to grant themselves subscription_status = 'active' from browser DevTools.
create or replace function public.guard_profile_subscription_fields()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
begin
  -- service role (server functions / edge functions / auth.admin) has no auth.uid(); admins are trusted
  if auth.uid() is null or public.has_role(auth.uid(), 'admin'::public.app_role) then
    return new;
  end if;

  if new.subscription_status is distinct from old.subscription_status
     or new.subscription_end_date is distinct from old.subscription_end_date
     or new.subscription_cancelled_at is distinct from old.subscription_cancelled_at
     or new.sumit_customer_id is distinct from old.sumit_customer_id
     or new.recurring_item_id is distinct from old.recurring_item_id then
    raise exception 'שינוי פרטי מנוי מותר רק דרך מערכת התשלומים';
  end if;

  return new;
end;
$$;

drop trigger if exists trg_guard_profile_subscription on public.profiles;
create trigger trg_guard_profile_subscription
  before update on public.profiles
  for each row
  execute function public.guard_profile_subscription_fields();

-- 6. updated_at trigger helper
create or replace function public.set_updated_at()
returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end $$;

drop trigger if exists trg_plans_updated on public.subscription_plans;
create trigger trg_plans_updated before update on public.subscription_plans
  for each row execute function public.set_updated_at();

drop trigger if exists trg_payments_updated on public.payment_records;
create trigger trg_payments_updated before update on public.payment_records
  for each row execute function public.set_updated_at();
```

## RLS policies (same migration)

```sql
-- user_roles: a user can read their own roles; only admins manage
create policy "read own roles" on public.user_roles
  for select using (auth.uid() = user_id);
create policy "admins manage roles" on public.user_roles
  for all using (public.has_role(auth.uid(), 'admin'))
  with check (public.has_role(auth.uid(), 'admin'));

-- subscription_plans: anyone can read; only admins write
create policy "plans readable by all" on public.subscription_plans
  for select using (true);
create policy "admins insert plans" on public.subscription_plans
  for insert with check (public.has_role(auth.uid(), 'admin'));
create policy "admins update plans" on public.subscription_plans
  for update using (public.has_role(auth.uid(), 'admin'));
create policy "admins delete plans" on public.subscription_plans
  for delete using (public.has_role(auth.uid(), 'admin'));

-- payment_records: users read own payments; all writes go through server / service role (or admin)
create policy "users read own payments" on public.payment_records
  for select using (auth.uid() = user_id or public.has_role(auth.uid(), 'admin'));
create policy "admins manage payments" on public.payment_records
  for all using (public.has_role(auth.uid(), 'admin'))
  with check (public.has_role(auth.uid(), 'admin'));
```

## Notes & trigger caveats

- **All payment state transitions (`pending` → `completed` / `failed` / `verification_failed`) and `profiles` subscription updates happen on the server using `supabaseAdmin` (service role)**, which has `auth.uid() IS NULL` and passes `trg_guard_profile_subscription`. Never let the browser client insert or update `payment_records.status` directly.
- **Manual user access / `auth.admin.createUser` caveat:** If your project also has a `manual_user_access` table (where an admin pre-approves an email address and a trigger activates `profiles.subscription_status = 'active'` during `auth.admin.createUser`), any trigger on `profiles` that enforces "must have a completed payment record" **must also allow** `auth.uid() IS NULL` (service role) AND active rows in `manual_user_access`. Otherwise `auth.admin.createUser` will roll back with `Database error creating new user`.
- Don't hand-edit `src/integrations/supabase/types.ts`; Lovable Cloud regenerates it when the migration is applied.
