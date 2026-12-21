create extension if not exists "pgcrypto";

-- 1. Profil user / role (terhubung ke auth.users)
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  role text not null check (role in ('admin', 'investor', 'staff')),
  full_name text,
  created_at timestamptz not null default now()
);

-- 2. Pengaturan usaha (disimpan terpisah; kolom sensitif dipisah jika perlu)
create table if not exists public.settings (
  id text primary key default 'DIFERD_ART',
  company_name text not null default 'DIFERD ART',
  address text,
  phone text,
  email text,
  bank_info text,
  logo_url text,
  profit_split jsonb not null default '{"company":50,"emergency":30,"investor":20}'::jsonb,
  updated_at timestamptz not null default now()
);

-- 3. Penjualan / Invoice / Tracking PO
create table if not exists public.sales (
  id text primary key, -- contoh: INV-20261222-001
  order_date date not null default current_date,
  customer_name text not null,
  customer_phone text not null, -- simpan normalisasi digit saja (misal: 6281234567890)
  customer_address text,
  items jsonb not null default '[]'::jsonb,
  subtotal bigint not null default 0,
  dp bigint not null default 0,
  remaining bigint not null default 0,
  payment_method text not null default 'Transfer',
  payment_status text not null default 'DP',
  production_status text not null default 'Order Masuk',
  deadline date,
  pic text,
  production_cost bigint not null default 0, -- disembunyikan dari investor di view/RPC
  notes text,
  mockup_id text,
  mockup_preview_url text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- 4. Pembelian bahan baku (hanya untuk admin/staff, BUKAN investor/konsumen)
create table if not exists public.purchases (
  id text primary key, -- contoh: PO-20261222-001
  purchase_date date not null default current_date,
  supplier_name text not null,
  supplier_phone text,
  items jsonb not null default '[]'::jsonb,
  shipping bigint not null default 0,
  tax bigint not null default 0,
  total bigint not null default 0,
  payment_method text not null default 'Transfer',
  payment_status text not null default 'Lunas',
  due_date date,
  notes text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- 5. Inventory / Stok
create table if not exists public.inventory (
  id text primary key, -- contoh: STK-001
  name text not null,
  category text not null,
  unit text not null default 'pcs',
  initial_qty numeric(12,2) not null default 0,
  in_qty numeric(12,2) not null default 0,
  out_qty numeric(12,2) not null default 0,
  min_stock numeric(12,2) not null default 0,
  last_price bigint not null default 0,
  supplier_name text,
  updated_at timestamptz not null default now()
);

-- View aman untuk Investor (tanpa HPP/margin detail & tanpa nomor HP konsumen)
create or replace view public.investor_sales_summary as
select
  id,
  order_date,
  customer_name,
  subtotal,
  dp,
  remaining,
  payment_status,
  production_status,
  deadline,
  updated_at
from public.sales;

-- Aktifkan Realtime untuk tabel yang dipantau live
alter publication supabase_realtime add table public.sales;
alter publication supabase_realtime add table public.inventory;
alter publication supabase_realtime add table public.settings;
