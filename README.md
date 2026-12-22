# ECHOX HTML starter bundle
Contains 34 standalone `.html` pages. CSS and JavaScript are inline; all files are in the root folder.

## Before testing
- Replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_PUBLISHABLE_KEY` in the pages that use Supabase.
- Use only the Supabase publishable key in browser code. Never put the Supabase secret/service-role key or Resend API key in HTML.
- The registration, login and password recovery forms use Supabase JS v2.
- Update Supabase redirect URLs to include your final domain and callback/reset pages.
- Most account/admin pages are starter layouts only and still need database queries and role checks.
- Admin page URLs are not security. Enforce access with RLS and trusted server-side authorization.
- Review privacy and terms pages before launch.
- Contact form, chat, projects, notifications and admin management are placeholders until connected.

Deploy to Netlify only after configuring and testing the full auth flow.
