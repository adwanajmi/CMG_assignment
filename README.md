# McDonald's Order Controller

A prototype order management system for McDonald's automated cooking bots, built as part of a Full Stack Engineer assignment.

## Demo

Single-file UI application — open `index.html` in any modern browser. No build steps, no dependencies to install.

## Tech Stack

- **Vue.js 3** (CDN) — reactive state management
- **Vanilla CSS** — no CSS framework
- **HTML5** — single file prototype

## Features

- New Normal Order — adds order to the end of the pending queue
- New VIP Order — inserts order behind existing VIP orders, but before all normal orders
- \+ Bot — creates a cooking bot that immediately starts processing pending orders
- \- Bot — destroys the newest bot; if it was mid-process, its order is returned to the correct position in the pending queue
- 10-second processing timer per order with a live progress bar
- Bots go **IDLE** when no pending orders exist, and auto-wake when a new order arrives
- Unique, incrementing order numbers

## How to Run

1. Download or clone this repository
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge)
3. No server required

```bash
git clone https://github.com/adwanajmi/CMG_assignment.git
cd CMG_assignment
# Open index.html in your browser
```

## Design Decisions

**Single HTML file**
Since no data persistence is required and all processing is in-memory, a single HTML file keeps the prototype clean and easy to run without any setup.

**Vue.js over Vanilla JS**
Vue's built-in reactivity means the UI stays in sync with state automatically. This reduces boilerplate and keeps the logic clean — especially important for the queue and bot states that change frequently.

**Priority Queue Logic**
VIP orders are inserted using `lastIndexOf('vip') + 1` — this ensures they always land behind existing VIP orders but ahead of all normal orders, satisfying the requirement exactly.

**Bot Removal Edge Case**
When `- Bot` is clicked on a busy bot, its `setTimeout` is cleared immediately and the in-progress order is returned to the pending queue at the **correct position** — front of normal orders if it was a normal order, or after existing VIPs if it was a VIP order.

**Progress Bar**
A global `setInterval` ticks every 500ms to update `elapsedSeconds` on all processing orders, driving the visual progress bar in real time.

## Assumptions

- No backend or database is needed — all state lives in memory as specified
- "Newest bot" (for `- Bot`) means the last bot added, identified by insertion order
- When a bot's order is returned to pending after bot removal, it goes to the front of its type group (not back to its original position, which is unknown)
- Order numbers start at 1 and increment globally, never resetting within a session

## Potential Improvements (Out of Scope)

- Persist orders to a database (Laravel + MySQL) for a production system
- WebSocket support for real-time multi-user updates
- Order history with filtering and search
- Authentication for Manager vs Customer roles
- Unit tests for queue logic
