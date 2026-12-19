# MedLearn Africa — technical starter v2

**Brand:** MedLearn Africa  
**Tagline:** Learn. Practise. Excel.  
**Audience:** Medical and nursing students across Africa  
**Languages:** English (`en`, default), French (`fr`), Swahili (`sw`)  
**Authentication plan:** Email/password + phone OTP  
**Administration:** Founder/admin + approved medical educators

## What's in this package
- `index.html` — responsive front-end prototype (sample content only)
- `manifest.webmanifest`, `sw.js`, `icon.svg` — installable PWA shell
- `supabase_schema.sql` — expanded database foundation with profiles, educator approval fields, content, learning progress, subscriptions and translations
- `AUTH_SETUP.md` — exact Supabase authentication and role setup checklist
- `locales/en.json`, `locales/fr.json`, `locales/sw.json` — starter interface translations
- `BUILD_ROADMAP.md` — implementation sequence

## Important: current status
This is a development starter, not a live production platform. It does not yet connect to a Supabase project, send OTPs, authenticate real users, persist learning progress, manage educator approvals in a live admin screen, collect payments, or provide a Play Store APK. The demo registration form must not be used to collect real passwords or sensitive student information.

## Recommended architecture
Use **Supabase** as the shared backend for the responsive website and the future Android app. Use FlutterFlow/Flutter or a web front end for the client applications. The website and Android app should use the same Supabase project and user identities.

## First technical setup
1. Create a Supabase project.
2. In Supabase SQL Editor, run `supabase_schema.sql` in a development project.
3. Follow `AUTH_SETUP.md` to enable email/password and phone OTP.
4. Configure phone OTP with an SMS provider supported by Supabase. SMS delivery may incur charges; provider availability and country coverage must be checked before enabling Uganda and other target countries.
5. Bootstrap the founder account using the SQL instructions in `AUTH_SETUP.md`.
6. Test student, pending educator, approved educator and admin permissions with separate test accounts.
7. Connect the client app using only the Supabase project URL and publishable/anon key. Never put the service-role key in a browser, APK or FlutterFlow client configuration.

## Founder bootstrap
Do not make the first registered user an admin automatically. Create your own account, copy its UUID from Supabase Authentication > Users, then run the one-time SQL in `AUTH_SETUP.md` while signed in as a project owner in the SQL editor. Keep the founder account protected with a strong password and MFA where available.

## Clinical content quality
Each clinical lesson, MCQ explanation and OSCE checklist should have a source, last-reviewed date and qualified reviewer before publication. Do not present sample notes as approved clinical guidance. Follow applicable national guidance and current WHO recommendations.

## Test locally
From this folder run:

    python -m http.server 8000

Open `http://localhost:8000`. Service workers require HTTPS or localhost. For Android PWA testing, deploy to an HTTPS host, open the URL in Chrome and choose Install app/Add to Home screen.

## Deployment and cost
A free static hosting tier can be suitable for an early prototype, subject to provider limits. Supabase free-tier quotas and SMS charges can change. Confirm current pricing before inviting real users. The PWA is not a native APK and has not been submitted to Google Play.
