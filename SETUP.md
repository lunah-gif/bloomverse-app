# Turn on sign-in

Do these in order. Website address used below: https://lunah-gif.github.io/bloomverse-app/

## 1. Database
1. Sign up at https://supabase.com and create a **New project** (free plan).
2. Open **SQL Editor**, paste everything from `setup.sql`, and press **Run**.

## 2. Connect the app
1. In Supabase, copy your **Project URL** and **Publishable key** (under the **Connect** button or **Settings > API Keys**).
2. On GitHub, open `config.js`, tap the pencil, paste both between the quotes and **Commit changes**.

**Never use the secret or service_role key.**

## 3. Website address
In Supabase go to **Authentication > URL Configuration**. Put the website address in **Site URL** and also add it under **Redirect URLs**.

## 4. Google sign-in
1. In Supabase, open **Authentication > Sign In / Providers > Google** and copy the **Callback URL**.
2. At https://console.cloud.google.com create a project, open **Google Auth Platform** and set it up as **External**.
3. Under **Clients**, create a **Web application** client. Authorised JavaScript origin: `https://lunah-gif.github.io`. Authorised redirect URI: the Callback URL.
4. Paste the Client ID and Client secret into Supabase's Google provider, switch it on and save.
5. In Google, open **Audience** and press **Publish app**, so anyone can sign in.

## 5. Email codes
Supabase's built-in email only reaches your own team, so you need an email sender.
1. Create a free account at https://www.brevo.com and verify your email address as a sender.
2. In Brevo, open **SMTP & API > SMTP** and create an SMTP key.
3. In Supabase, **Authentication > Emails > SMTP Settings**: turn on custom SMTP. Host `smtp-relay.brevo.com`, port `587`, then your Brevo SMTP login and key, and your verified sender address.
4. Under **Templates**, change **both** "Confirm signup" and "Magic Link" to:

```
<h2>Your Bloomverse code</h2>
<p>{{ .Token }}</p>
```

Without your own domain name, codes may land in spam.

## Good to know
- As the project owner you can see what people save, including journals. Tell them before they sign up.
- Free Supabase projects pause after about a week without use. You can restart them in the dashboard.
- Entries made before sign-in was turned on stay on that device. Download a backup first, then restore it after signing in.
