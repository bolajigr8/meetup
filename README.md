# GabLink (MeetUp)

A web app where an organisation plans its meetings, tasks and training programs, and everyone involved gets reminders by email and push notification. Reminder times are worked out in West Africa Time.

**Live app:** https://meetup-drab.vercel.app

![GabLink home page](docs/home.png)

## What it does

- **Meetings, tasks and programs:** admins create them and assign people. Everyone else sees what is assigned to them.
- **Reminders:** meetings get one a day before, two hours before and 30 minutes before. Tasks and programs get one the day before.
- **Guests:** people without an account can be added to a meeting by email and still get the email reminders.
- **Statuses that update themselves:** meetings, tasks and programs move to ongoing, overdue or completed when their time comes.
- **Calendar, notifications and analytics:** one calendar for everything, a notifications page, and charts for meetings, tasks and programs.
- **Sign-in:** email and password, or Google, with password reset by email.
- **Installable:** it can be added to a phone's home screen.
- **Mobile API:** the same API accepts token sign-in from a mobile app and sends it Firebase push notifications about meetings.

## Roles

| Role | Can do |
| --- | --- |
| User | See their own meetings, tasks and programs |
| Admin | Create, edit and delete them, and assign people |
| Super admin | Everything an admin can do, and choose who is an admin |

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, MongoDB with Mongoose, NextAuth, Zod, Resend for email, Web Push and Firebase for notifications, and Recharts.

## Problems solved

**Sending each reminder once.** The reminder job runs again and again, so the same meeting can match twice. Each reminder that goes out is saved in a log, and the database allows only one entry for each item and reminder type. If every email and push for a meeting fails, nothing is logged, so the next run can try again.

**Email and push don't block each other.** If a push notification fails, the emails still go out. Phones and browsers that no longer accept push notifications are removed automatically.

**Old pages after signing out.** The app's offline cache used to show signed-in pages after sign-out. Now only files that never change are served from the cache first. Pages and data come from the network.

## Run it on your computer

You need Node.js 20.9 or newer, [pnpm](https://pnpm.io) and a MongoDB database.

```bash
git clone https://github.com/bolajigr8/meetup.git
cd meetup
pnpm install
```

Create a file called `.env.local` with the settings below, then start the app:

```bash
pnpm dev
```

Open http://localhost:3000.

### Settings

| Name | Needed for |
| --- | --- |
| `MONGODB_URI`, `MONGODB_DB_NAME` | The database |
| `NEXTAUTH_SECRET`, `NEXTAUTH_URL` | Sign-in |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Emails |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`, `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Browser push notifications |
| `FIREBASE_SERVICE_ACCOUNT_KEY` | Mobile push notifications |
| `CRON_SECRET` | Protecting the reminder job |

New accounts are normal users. To make the first super admin, set `isSuperAdmin` to `true` on that user in the database.

### Reminders

Reminders are sent when this address is called, so a scheduler should call it every 15 minutes:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" http://localhost:3000/api/v1/cron/send-reminders
```

## Folders

| Folder | What is in it |
| --- | --- |
| `src/app` | Pages and the API (`api/v1`) |
| `src/components` | Interface parts, grouped by feature |
| `src/lib` | Database, sign-in, email and push code |
| `src/models` | Database models |
| `src/schemas`, `src/validations` | Checks on incoming data |
| `public/sw.js` | Offline cache and push notifications |

## Author

Bolaji Adebayo · [Portfolio](https://devbolaji-portfolio.micbol.org) · [LinkedIn](https://www.linkedin.com/in/devbolaji/)
