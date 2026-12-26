# Hexi Source Code

This repo hosts the old source code of the Hexi site from August 20th 2026. This Repo contains website files and the game Parts Builder, + a patching guide for this client.

> Quick Note: Flux may not like this and could request a DMCA takedown, so fork this Repo before it's too late!
> 
> Another Quick Note: This repo may be updated to contain new files or updated files that have bug fixes and etc, so archive as many versions as you want.
## What you need to get started with the guide

1. A brain
2. Notepad or VS Code (VS Code is recommended because it has Live Server)
3. A Supabase account

## How to setup and play offline

To play offline follow the steps below:

1. Download the repo or clone it with a tool of your choice
2. Name it whatever or keep the name as is
3. Get VS Code and download the Live Server extension.
4. Open the root of the folder containing the files in VS Code
5. Look at the bottom right corner for a "Go Live" button then click on it.
6. Click "Play as Guest" and enjoy!

> Quick Note: This repo has not archived assets like images, audio, etc so keep that in mind please!

## How to patch and play with your friends

This will now get a bit technical but just follow the steps below:

1. Download the repo or clone it with a tool of your choice
2. Name it whatever or keep the name as is
3. Get VS Code and download the Live Server extension.
4. Open the root of the folder containing the files in VS Code
5. Go to [Supabase](https://supabase.com) and make an account (if you haven't already) and make a new organization
6. Make a new project inside your organization and go to the sidebar and find "SQL Editor"
7. Paste this in your SQL Editor:

```
-- 1. Usernames table (case-insensitive uniqueness via lowercase insert + PK)
create table if not exists public.usernames (
  username text primary key,
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  created_at timestamptz not null default now()
);

alter table public.usernames enable row level security;

-- Anyone can check if a username is taken
create policy "usernames_select_public"
  on public.usernames for select
  using (true);

-- Authenticated users can only reserve a username for themselves
create policy "usernames_insert_own"
  on public.usernames for insert
  to authenticated
  with check (auth.uid() = user_id);

-- Users can only delete their own username row
create policy "usernames_delete_own"
  on public.usernames for delete
  to authenticated
  using (auth.uid() = user_id);

-- 2. RPC for settings.html -> sb.rpc("delete_own_account")
create or replace function public.delete_own_account()
returns void
language plpgsql
security definer
set search_path = public, auth
as $$
declare
  caller_id uuid := auth.uid();
begin
  if caller_id is null then
    raise exception 'Not authenticated';
  end if;

  delete from public.usernames where user_id = caller_id;
  delete from auth.users where id = caller_id;
end;
$$;

revoke all on function public.delete_own_account() from public;
grant execute on function public.delete_own_account() to authenticated;
```

8. Click "Run" or hit Ctrl + Enter on your keyboard
9. Go back to the sidebar and find "Project Settings"
10. In project settings under "Configuration" find "API Keys"
11. Copy your Publishable key and keep it somewhere like a .txt file or some other place idk
12. Open the root of the folder containing the files in VS Code
13. Check every file for a "SUPABASE_URL" and a "SUPABASE_KEY"
14. Replace the value of "SUPABASE_URL" to the URL of your supabase project and replace the value of "SUPABASE_KEY" to the Publishable key you had copied earlier.
15. Repeat step 14 for each .html in the folder
16. Click on "Go Live" on the bottom right corner and make a new account.

## How to put this on the web

To get it on the web i recommend using Cloudflare Workers, Neocities, or Netlify and just deploy the files of the patched client and site onto one of those 3 platforms.

# Archiving and how to patch newer clients

Nowadays, Hexi has much tighter security and splits its JavaScript into separate modules instead of bundling everything into a single HTML file. Even so, archiving and patching clients is still pretty straightforward.

### How Patching Works
You can still patch a client by swapping out the backend credentials with your own:
- **Supabase:** Replace the Supabase URL and key with your own project's credentials.
- **Ably:** Replace the Ably API key with your own.

### Modular File Structure
The client logic is split across multiple scripts under `hexi.decimals.workers.dev/js/` (such as `lighting.js` and `levelofdetail.js`) that work together to power the client. In theory, someone can download all of those files, wire them back together, and point the rebuilt client at a custom Supabase and Ably setup.

> Quick Note: If someone rebuilds a newer client using all of the separated `.js` files, I'll publish an updated guide on how to archive and patch modern Hexi builds. As of now, nobody has done it yet.
