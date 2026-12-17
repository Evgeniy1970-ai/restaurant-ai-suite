# Restaurant AI Suite

Seven AI agents and an owner dashboard for one restaurant. They take booking requests, remind guests, read your reviews, watch your stock and send you one clear report a day. You decide, they prepare.

Built with n8n, Supabase, OpenAI and Telegram. Runs in the restaurant's own accounts, with its own keys and its own data.

![The Today screen: tonight's bookings, the busiest day, reviews, stock and what needs attention](images/today.png)

> **This repository is a presentation.** It shows what the product does and what it can access. It contains no code. Want to see it work, or have it set up in your restaurant? [Book a free 30-minute call](https://neolithai.agency/contact#book).

## What the agents do

| Agent | What it does for the restaurant |
|---|---|
| 1 · Reputation & Sentiment | Reads new reviews from Google, TripAdvisor and Yelp every day, rates the mood and drafts a reply in the guest's language |
| 2 · Reservations Bot | Takes table requests in Telegram, checks opening hours and free seats, and asks the owner to confirm with one button |
| 2 · Reminders | Reminds Telegram guests one day before and sends the owner the list for tomorrow |
| 3 · Weather Menu | Picks dishes from the menu that fit tonight's weather and gives the team a sentence to say at the table |
| 4 · Inventory Manager | Estimates the stock from the last count and daily usage, and tells the owner what to order |
| 5 · Photo Studio | Improves a phone photo of a dish and drafts the menu text, the alt text and an Instagram caption |
| 6 · Analytics Reporter | Sends a daily report: bookings, reviews, what needs attention, and which agent did not run |
| 7 · Voice Agent (optional) | Turns a phone call answered by Vapi into a booking request for the owner to confirm |

An Error Handler tells the owner in Telegram when something goes wrong.

## The dashboard

Works on a computer and on a phone, behind the owner's login.

**Bookings**, with the peak number of seated guests for each evening

![Bookings grouped by day with status, source and notes](images/reservations.png)

**Reviews**, with a reply draft for each one

![Reviews with rating, sentiment and reply draft](images/reviews.png)

**Stock**, with a shopping list calculated from daily usage

![Shopping list and projected stock](images/inventory.png)

**Weather menu**, with something to say at the table

![Three dishes for a rainy evening](images/weather.png)

<img src="images/mobile.png" alt="The Today screen on a phone" width="300">

The restaurant, the guests and the reviews in these pictures are invented.

## How it works

```mermaid
flowchart LR
  G[Guest] -->|Telegram or phone| N[n8n agents]
  R[Public reviews and weather] --> N
  N <--> D[(Supabase database)]
  N -->|request with buttons, reports, alerts| O[Owner in Telegram]
  O -->|Confirm or Reject| N
  D <--> W[Owner dashboard]
  N <--> A[OpenAI]
```

## Built with care

- **The owner stays in control.** No booking is confirmed without the button, no photo reaches the menu without approval, and review replies are only drafts.
- **Rules in code, words from AI.** Dates, opening hours, free seats and prices are checked by code and the database. AI writes texts and reads transcripts.
- **It keeps working when a service fails.** If OpenAI is down, the daily report and the weather menu still go out, only without the AI texts.
- **Failures are visible.** Every run is logged, and the daily report names every daily agent that did not run.
- **Protected access.** Row level security in the database, a secret for every entry point, no keys in the files and none in the browser that could open the data without the owner's login.
- **Clear about data.** [PERMISSIONS.md](PERMISSIONS.md) lists every service, what it receives and what each agent can change.

Tested with n8n 3.6.5 and 2.50.9.

## Good to know

- One installation serves one restaurant.
- The Telegram bot and the reminders speak English.
- The seat check counts only bookings made through the suite, not walk-ins or other booking systems.
- The restaurant needs its own n8n server, Supabase project and OpenAI key. Some agents need further accounts.

## Contact

Made by **Yevhenii Nohin**, AI Automation Engineer, [NeolithAI Agency](https://neolithai.agency)

- E-mail: yevhenii.nohin@neolithai.agency
- [LinkedIn](https://www.linkedin.com/in/yevhenii-n-06b403347/)
- [Upwork](https://www.upwork.com/freelancers/~013cd102dcb30a209f)

© 2026 Yevhenii Nohin. All rights reserved. Restaurant AI Suite is a commercial product.
