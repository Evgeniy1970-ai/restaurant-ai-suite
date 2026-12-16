# Restaurant AI Suite: permissions

What the suite can reach, what it can change, and what it cannot do. Everything runs in your own accounts with your own keys.

## In short

- **Reaches** your own Supabase project, Telegram, OpenAI, SerpAPI and OpenWeather. Nothing else, with one exception: Photo Studio downloads the photo you give it.
- **Never contacts the seller.** The workflows, the database and the dashboard contain no tracking and no connection to the seller.
- **Never acts towards a guest without you**, apart from the booking dialog and the reminder for a booking you confirmed. You confirm bookings, approve photos and post review replies yourself.
- **Never handles payments.**

## Services it connects to

| Service | Address | Used by | What is sent |
|---|---|---|---|
| Supabase (yours) | `https://YOUR_PROJECT_REF.supabase.co` | all agents, dashboard | All data of the suite: settings, bookings, guests, reviews, menu, stock, photos, logs |
| Telegram | `api.telegram.org` | all agents | Messages to the owner, including guest names and phone numbers. Booking dialog, confirmations and reminders to guests. |
| OpenAI | `api.openai.com` | 1, 3, 5, 6, 7 | See the next table |
| SerpAPI | `serpapi.com` | 1 | The ID of your restaurant on Google, TripAdvisor or Yelp |
| OpenWeather | `api.openweathermap.org` | 3 | Your city or coordinates |
| Vapi (optional) | – | 7 | Nothing. Vapi sends the finished call to the suite. The suite does not call Vapi. |

### What OpenAI receives

| Agent | Data |
|---|---|
| 1 · Reputation & Sentiment | Restaurant name, platform, rating and text of each new public review. Not the reviewer's name. |
| 3 · Weather Menu | Restaurant name, forecast, names, categories and weather tags of suitable dishes |
| 5 · Photo Studio | Restaurant name, the dish photo, dish name, category and your notes |
| 6 · Analytics Reporter | Restaurant name, report figures and short excerpts of negative public reviews. No guest names. |
| 7 · Voice Agent | The transcript of the phone call. It can contain the caller's name, a phone number and special requests such as an allergy. |

The Reservations Bot, the Reminders, the Inventory Manager and the Error Handler do not use AI.

## Who can call the suite

| Entry point | Protected by |
|---|---|
| Webhooks `reputation`, `weather`, `inventory`, `analytics`, `photo` | Header `X-Webhook-Token` with your own token |
| Webhook `voice-agent` | Header `X-Vapi-Secret` with your own secret |
| Telegram bot | Secret that n8n agrees with Telegram. Anyone can write to the bot; only the owner's chat can confirm or reject bookings. |
| Dashboard | Login with e-mail and password. Sign-up is switched off during setup. |

A call without the right token or secret is refused with error 403.

## What it can change in your database

| Agent | Reads | Creates or updates |
|---|---|---|
| 1 · Reputation & Sentiment | restaurant, reviews | reviews |
| 2 · Reservations Bot | restaurant, reservations, dialog state, free seats | reservations, dialog state |
| 2 · Reminders | restaurant, reservations | "reminder sent" mark of a reservation |
| 3 · Weather Menu | restaurant, menu | weather recommendations |
| 4 · Inventory Manager | restaurant, stock | – |
| 5 · Photo Studio | restaurant, menu, photos | photos (table and storage) |
| 6 · Analytics Reporter | restaurant, figures from reservations, reviews and logs | daily reports |
| 7 · Voice Agent | restaurant, free seats | reservations, processed calls |
| Error Handler | restaurant | error log |

Every agent also writes one line to the run log. The database itself keeps the guest list and a change history (table `audit_log`).

**No agent deletes anything.** In the dashboard, the owner can delete dishes and stock products.

## Credentials

You enter all keys in your own n8n. The files contain no keys.

| Key | Where it is stored | What it allows |
|---|---|---|
| Supabase secret key | n8n | Full access to the database of this Supabase project. That is why the project must be new and used only for this suite. |
| Supabase publishable key | dashboard | Opens nothing without the owner's login |
| Telegram bot token | n8n | Control of this one bot |
| OpenAI, SerpAPI and OpenWeather keys | n8n | Use of these services on your account. Set a spending limit at OpenAI. |
| Webhook token | n8n and Supabase Vault | Starting the agents |
| Vapi secret | n8n and Vapi | Delivering finished calls |

## Dashboard

- A static web page. The browser connects only to its own address and to Supabase; a Content Security Policy blocks everything else.
- It never sees the n8n token. Buttons ask the database, and the database calls your n8n.
- Row level security shows the owner only their own restaurant. Changes go through checked database functions; photos can be uploaded only into the restaurant's own folder.
- Buttons that start an agent have hourly and daily limits.

## What it does not do

- The code steps in the workflows do not read files, environment variables or other workflows, and do not run system commands.
- It installs no additional n8n nodes.
- It does not post to Google, TripAdvisor, Yelp or Instagram.

## Please note

- **Dish photos are public.** They are stored in a public storage folder so that Telegram, OpenAI and the dashboard can show them. Do not upload photos with people or private details.
- **Photo Studio** accepts a link to a photo on any public internet address from a caller who has the webhook token. Local and private network addresses are refused. The dashboard only passes on photos from your own storage.
- n8n stores the data of its runs according to your n8n settings.
- n8n, Supabase, your web host and the services above have their own terms and data practices.
