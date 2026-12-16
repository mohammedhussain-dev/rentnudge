# RentNudge

**A phone-first web app that helps UK landlords keep track of rent, compliance deadlines and property documents in one place.**

> 🔒 The source code is private while I keep developing the app ahead of launch. This repository shows what it does and how it's built.

![RentNudge sign-in screen](screenshots/signin.png)

---

## The problem

Small landlords often manage everything through bank statements, spreadsheets and memory. That makes it easy to miss a late rent payment or let a gas safety certificate expire, and missing a legal deadline can mean fines or being unable to evict.

RentNudge puts rent, deadlines and documents on one simple dashboard, and tells the landlord when something needs attention.

## Features

**Rent tracking**
- A monthly **rent check-in**: when rent is due, the dashboard asks "did it arrive?" with one-tap *Yes* / *Not yet* buttons. It only asks once per unit each month.
- "Mark all paid" for landlords with several units, with a confirmation showing the total.
- Tracks partial payments and the amount still outstanding for each unit.

**Compliance reminders**
- Reminders for compliance, insurance, inspections, leases or anything custom.
- Repeating schedules (weekly, monthly, quarterly, every 6 months, yearly, or every N years). When one is done, it moves on to the next due date.
- Colour-coded status: on track, due soon (within 3 weeks), urgent (within a week) or expired.

**Documents**
- Upload leases, gas safety certificates, EICRs, EPCs, insurance documents and invoices (PDF or image, up to 20 MB).
- Files are stored privately and opened through short-lived secure links.
- Adding an expiry date to a document can create a matching reminder automatically.

**Email nudges**
- A daily job sends each landlord **one summary email** listing upcoming deadlines and overdue rent.
- Overdue rent is only re-sent once a week, so landlords aren't spammed.
- Nudges can be turned off in Settings.

**Portfolio & data**
- Properties → units → tenants and leases.
- Export all your data as CSV files at any time.

## Security

- Each landlord can only ever see their own data, enforced in the database with **row-level security** rather than just in the app.
- Uploaded documents live in a private storage bucket and are never publicly accessible.

## Built with

| Area | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Framework | TanStack Start, TanStack Router, TanStack Query |
| Backend | Supabase: PostgreSQL, Auth, Storage, row-level security |
| Email | Resend |
| Development | Built with [Lovable](https://lovable.dev), an AI-assisted full-stack builder |

## My role

I came up with the idea, researched what UK landlords legally need to track, designed the features and user flow, and built the app using AI-assisted development with Lovable. I test it, decide what goes in next, and fix issues as they come up.

## Roadmap

- [ ] Features shaped by the **Renters' Rights Act 2025**
- [ ] Support for **Making Tax Digital for Income Tax**
- [ ] Preparing landlords for the upcoming **Private Rented Sector (PRS) Database**
- [ ] Public launch

## Status

🚧 In active development, not yet publicly launched.

---

**Mohammed Hussain**, Computer Science student at Queen Mary University of London
[GitHub](https://github.com/mohammedhussain-dev)
