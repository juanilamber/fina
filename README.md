# FINA

FINA is a personal finance app for young people in Argentina who never had a financial education. It makes their money visible without judging them: log expenses in the app or over WhatsApp, set savings goals and learn to invest step by step.

**Live app:** https://somosfina.com.ar

FINA started as our thesis project for the degree in Digital Technology at Universidad Torcuato Di Tella (2026).

## What it does

- **Expenses:** log income and expenses, set limits by category and see what is left for the month.
- **Goals:** plan savings goals and track contributions.
- **Investments:** a guided flow that explains each option in plain language, with a simulator.
- **Daily step and advice:** one small action a day, plus AI-generated recommendations based on aggregated spending data.
- **WhatsApp assistant:** logs expenses by message. It lives in a separate, private codebase.

## Stack

React 18, TypeScript, Vite and Tailwind CSS. Supabase (Postgres with Row Level Security, Auth, Storage). Serverless functions on Vercel. Anthropic API for recommendations.

## My contribution (Juana Lambertucci)

This was a team project. I did a large part of the product design and developed features across several branches. Most of my code is in the [`juaniBranch`](https://github.com/pazyunes/fina/commits/juaniBranch) branch, and part of it was later brought into `main`:

- **Product design:** worked on a large part of the app's screens and flows.
- **Expenses:** redesigned the screen, including the chart of money in, spent and available, full lists with search and filters, and recurring expenses.
- **Goals and Home:** built the savings goals and planned expenses flow, the "next step" card and the progress screen.
- **Data and reliability:** fixed saving errors, moved balance updates into single database transactions and tightened access rules for groups and exchange rates.
- **AI advice:** made weekly and monthly advice refresh when new data comes in.
- **Product language:** wrote the UX writing and voice guidelines and applied them across the app.

We used Claude Code throughout development; commits made with it are marked as co-authored.

## Run it locally

```bash
npx -y pnpm@10 install
cp .env.example .env.local   # add your Supabase URL and anon key
npx -y pnpm@10 dev
```

## Team

Built by a team of students at Universidad Torcuato Di Tella. Original repository: [pazyunes/fina](https://github.com/pazyunes/fina).
