# Marjoz field agent app

A phone app for sales agents who visit shops, restaurants and hotels. It replaces notebooks and scattered WhatsApp messages with one record of every customer, visit, order and payment.

**Status:** in development. A first version is online for our own team.
**My role:** co-founder. I design the workflows and direct the AI builder.

## The problem

When an agent visits a customer, the details often stay in a notebook or a chat. The business then can't see who was visited, what was ordered, who owes money, or which areas nobody covers.

## What it does

| Area | What an agent can do |
|---|---|
| **Visits** | Log a visit with its location and photo |
| **Map** | See customers and prospects as coloured pins, and find new businesses nearby |
| **Prospects** | Record a lead, follow it up and turn it into a customer |
| **Orders** | Create an order and follow it to delivery |
| **Payments** | Record what is paid, part-paid or due |
| **Sourcing** | Compare suppliers and log purchases |
| **Dashboard** | See the day's numbers at a glance |

Admins invite agents and control access. Each company's data is kept separate, so the app could later serve other distributors.

## What it doesn't do yet

- Work offline
- Send payment reminders
- Plan the best delivery route

## How it's built

| Part | Tool |
|---|---|
| App | Base44, an AI app builder |
| Map | Leaflet and OpenStreetMap |
| Planning, data checks and testing | Claude |

The first version was made in FlutterFlow and Firebase. I rebuilt it in Base44 so agents can open it in a browser and add it to their home screen, without an app store.

## What I learned

- **Check the database, not only the screen.** A location that looked missing had been saved correctly. The page just didn't show it.
- **AI builders can undo your work.** Some data fields disappeared after later changes, so I now check the structure at the start of every session.
- **Build in the right order.** Screens that collect data come before screens that display it.

## Note

This is a case study. The code, app address and customer data are private.

Built by Shafiq Manafa, Kampala. [Connect with me on LinkedIn](https://linkedin.com/in/sharfikmanafa)
