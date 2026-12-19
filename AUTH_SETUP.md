# Authentication and founder setup

## 1. Enable both login methods in Supabase

In your Supabase project dashboard:

### Email and password
- Open **Authentication → Sign In / Providers → Email**.
- Enable email sign-ups and email/password sign-in.
- Configure the project email/SMTP settings before inviting real users. Default email delivery limits may be unsuitable for a public launch.
- Decide whether to require email confirmation. For a public education platform, keep confirmation enabled and test the full flow.

### Phone number and OTP
- Open **Authentication → Sign In / Providers → Phone**.
- Enable phone sign-in.
- Configure an SMS provider supported by Supabase and add its credentials in the dashboard.
- Set OTP expiry/rate limits appropriately and test delivery using Uganda numbers and at least one other intended launch country.
- SMS is not automatically free. Check provider pricing, sender-ID rules and country coverage before launch.

Supabase Auth supports email and phone identities, but your app must build the relevant UI flows. Do not store passwords or OTPs in your own tables.

## 2. Profile metadata
When creating a user, pass only ordinary profile fields as auth metadata:
- `full_name`
- `country`
- `programme`
- `preferred_language` (`en`, `fr`, or `sw`)

The database trigger creates a `profiles` row. The database default is English if no language is supplied.

## 3. Founder admin bootstrap
First create your own user through the Supabase Auth dashboard or the app. Then:

1. Open **Authentication → Users** and copy the founder account UUID.
2. Open **SQL Editor** as the project owner.
3. Replace `PUT-FOUNDER-USER-UUID-HERE` below with the exact UUID and run:

```sql
update public.profiles
set role = 'admin',
    educator_status = 'not_applicable',
    approved_by = null,
    approved_at = null
where id = 'PUT-FOUNDER-USER-UUID-HERE';
```

4. Confirm exactly one intended founder account has the `admin` role.
5. Never expose database service-role credentials to the client app.

## 4. Educator onboarding workflow
- A user requests educator access through a future application form.
- The request is reviewed by the founder/admin (verify professional/academic credentials through an appropriate process).
- An admin changes the user's `role` to `educator` and `educator_status` to `approved` only after verification.
- Approved educators can work on unpublished drafts and translations.
- Only admins can publish content or delete core content records under the starter policies.
- Rejected or pending users remain ordinary users for content permissions.

Example admin approval SQL (run only after verifying the person; replace both UUIDs):

```sql
update public.profiles
set role = 'educator',
    educator_status = 'approved',
    approved_by = 'FOUNDER-ADMIN-UUID',
    approved_at = now()
where id = 'EDUCATOR-USER-UUID';
```

To reject an educator request, set `role = 'student'`, `educator_status = 'rejected'`, and record the decision in your administrative process.

## 5. Client-side security rules
- Use the Supabase project URL and publishable/anon key in the website/mobile app.
- Never use the service-role key in client code.
- Enforce access using Row Level Security (RLS), not by hiding buttons in the interface.
- Test with separate student, pending educator, approved educator and admin accounts.
- The SQL is a starter baseline and should receive a security review before production.
