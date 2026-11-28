# ZAMZAM DIGITAL: Website and Client Dashboard

A static, multilingual (English, Amharic, Afaan Oromoo) marketing website with Supabase for
authentication, the database, and admin tools. No build step is required.

## Folder structure

```
zamzam-digital/
├── index.html            Page structure and all sections
├── css/styles.css        Theme, layout, animations, responsive rules
├── js/config.js          Supabase URL, anon key, WhatsApp number (edit this)
├── js/app.js             i18n, auth, dashboard, forms, data loading
├── supabase/schema.sql   Tables, grants, Row Level Security, triggers
└── README.md
```

## 1. Create the Supabase project

1. Go to https://supabase.com, create a free account, and click **New project**.
2. Choose a database password (save it) and a region close to your users.
3. Wait for the project to finish provisioning.

## 2. Create the database

1. In the Dashboard, open **SQL Editor > New query**.
2. Paste the full contents of `supabase/schema.sql` and click **Run**.
3. This creates the tables (`profiles`, `contact_messages`, `package_requests`,
   `testimonials`, `portfolio_items`), the admin helper, the sign-up trigger, explicit
   grants, and Row Level Security policies on every table.

## 3. Configure auth

1. Open **Authentication > Providers** and confirm **Email** is enabled.
2. Open **Authentication > URL Configuration** and set **Site URL** to your live domain
   (for example `https://zamzamdigital.com`). Add your local URL to **Redirect URLs** if you test locally.
3. Keep **Confirm email** on for production so only verified emails can log in.

## 4. Connect the website to Supabase

1. Open **Project Settings > API**.
2. Copy the **Project URL** and the **anon / publishable** key.
3. Edit `js/config.js`:

```js
window.ZAMZAM_CONFIG = {
  SUPABASE_URL: "https://xxxxxxxx.supabase.co",
  SUPABASE_ANON_KEY: "eyJ...your-anon-key",
  WHATSAPP_NUMBER: "251710102015",
  PHONE_DISPLAY: "0710 102 015",
  EMAIL: "dijitalpromotion@gmail.com"
};
```

Never place the `service_role` (secret) key in any frontend file. The anon key is safe to
publish because RLS restricts what it can read and write.

## 5. Make yourself the admin

1. Open your website, click **Log in > Sign up**, and register with your email.
2. Confirm the email, then run this in the SQL Editor (replace the email):

```sql
update public.profiles set role = 'admin'
where id = (select id from auth.users where email = 'you@example.com');
```

3. Log in again. The **Admin: incoming messages** panel appears in the dashboard, showing
   contact messages, all package requests, and status controls.

## 6. Add portfolio and reviews

Only published items appear on the site. Add them in **Table Editor**, or with SQL:

```sql
insert into public.portfolio_items (title, category, description, image_url, project_url, is_published)
values ('Restaurant Facebook campaign', 'Social Media', 'Grew page reach 4x in 3 months.',
        'https://your-image-url.jpg', null, true);

insert into public.testimonials (client_name, company, quote, is_published)
values ('Client name', 'Business name', 'Real client feedback goes here.', true);
```

Use only real clients and real work. Invented reviews damage trust and can break advertising rules.

## 7. Run locally

Open `index.html` in a browser, or serve the folder (recommended, so auth redirects work):

```bash
cd zamzam-digital
python3 -m http.server 8080
# then open http://localhost:8080
```

## 8. Deploy (pick one, all free to start)

- **Netlify:** drag the `zamzam-digital` folder onto https://app.netlify.com/drop. Then add your custom domain under **Domain settings**.
- **Vercel:** run `npx vercel` inside the folder, or import the folder from GitHub.
- **GitHub Pages:** push the folder to a repository, then enable **Settings > Pages**.

After deploying, set the same live URL as the **Site URL** in Supabase (step 3).

## Security checklist

- RLS is enabled on every table; users cannot change their own `role` (column-level grant).
- Contact form inserts are validated in the browser and limited by database length checks.
  For spam protection, enable **Authentication > Attack Protection > CAPTCHA** in Supabase,
  or add Cloudflare Turnstile to the forms.
- All user-supplied text is HTML-escaped before it is rendered.
- Keep the `service_role` key off the frontend and out of Git.
- Supabase's Data API exposes tables by default in some projects. The schema revokes all
  default grants and grants only what each role needs, so keep that section intact.

## Maintenance

- Update prices in `index.html` (Pricing section) and in the Package select in the dashboard.
- Update the WhatsApp number in `js/config.js` only. Links are generated from it.
- Translations live in the `I18N` object in `js/app.js`. Native-speaker review is recommended
  for Amharic and Afaan Oromoo copy before launch.

## Known limits of this version

- Payments are not collected on the site. Package requests are recorded and followed up via
  WhatsApp, phone, or email, and payment is taken through Telebirr or CBE Birr.
- Portfolio images are linked by URL. Uploading images through Supabase Storage can be added later.
