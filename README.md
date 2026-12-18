# 🍽️ Canteen Live Queue

**Pre-order from class, collect with a token — not a queue.**

A single-file campus canteen pre-ordering app: students browse the menu, place an
order, get a token number, and watch their **live queue position and estimated
wait** update in real time while the kitchen moves their order
`Placed → Preparing → Ready → Collected`.

No backend, no build step, no dependencies — just open `index.html`.
Built by [Vansh Kesar](https://github.com/vanshkesar23) (B.Tech AI, SRMIST).

---

## ✨ Features

### 🎓 Student view
- **Menu with prices** — 10 canteen items with veg/non-veg tags and per-item prep time
- **Sold-out handling** — items the admin switches off show as *Sold out* instantly,
  and are auto-removed from your cart if they sell out mid-order
- **Cart + token number** — place an order, get a token like `C-101`
- **Live position & status** — queue position (`#3`), orders ahead, and a
  Placed → Preparing → Ready → Collected progress tracker that updates **without refresh**
- **Estimated wait** — computed from the prep time of every open order ahead of you
  (orders already *Preparing* count at 50%, *Ready* orders count as 0) plus your own prep time
- **Rate limit** — max **3 open orders** per student; collecting an order frees a slot

### 👨‍🍳 Admin view
- **Kitchen queue** — all open orders, oldest first, with token, items, total and ETA
- **One-tap status flow** — `Start Preparing → Mark Ready → Collected` (plus Cancel)
- **Menu availability toggles** — flip an item off when it runs out; every student
  menu updates live
- **Live stats** — orders in queue, token(s) now preparing, ready-to-collect count,
  estimated wait if a student orders right now

### 🔄 "Real-time" without a server
State (`menu`, `orders`, `nextToken`) lives in `localStorage`, shared by every tab
of the same origin. Two mechanisms keep tabs in sync:

1. **`storage` event** — fires automatically in *other* tabs whenever one tab writes.
   Open the app in two tabs (Student in one, Admin in the other): mark an order
   *Ready* as admin and the student tab updates instantly. This is the push channel.
2. **1-second polling fallback** — each tab also re-reads `localStorage` every second
   and re-renders only if the JSON actually changed. This covers same-tab updates and
   any missed event, at negligible cost for a payload this small.

---

## 🧠 Design notes (the interesting parts)

### WebSockets vs polling — why this demo uses neither… and both
| | Polling (HTTP) | WebSockets | This demo (`storage` + poll) |
|---|---|---|---|
| How | Client asks "anything new?" every N sec | Server pushes the moment state changes | Browser pushes across tabs; 1s local poll as safety net |
| Latency | Up to N seconds | ~instant | ~instant across tabs, ≤1s worst case |
| Server load | N requests × clients, mostly "no change" | One persistent connection per client | Zero — no server |
| Complexity | Trivial, works everywhere | Needs WS server, reconnect/heartbeat logic, sticky sessions at scale | Trivial |
| Scales to | Small/medium, cacheable | Large, truly live (chat, trading, live scores) | One browser only |

**Production call:** a real canteen system should use **WebSockets** (or SSE —
Server-Sent Events — since updates flow server → student and SSE is simpler,
auto-reconnecting, and plain HTTP). Queue status is exactly the "small, frequent,
server-initiated" update pattern push was made for; polling every second from
500 students at lunch rush is 500 req/s of mostly-empty responses. Polling is
still the right fallback when a socket drops.

Here, the `storage` event plays the WebSocket role (push) and the 1s interval
plays the polling-fallback role — same architecture, simulated inside one browser.

### Token-number race condition
In this demo the next token is `state.nextToken++` read from `localStorage`.
Two tabs placing orders in the **same millisecond** could both read
`nextToken = 101`, both issue token `C-101`, and the second write would
overwrite the first order. In practice the window is tiny (JS in each tab runs
the read-modify-write synchronously, and `syncFromStorage()` re-reads right
before placing), but it is **not** a guarantee.

In production this must be atomic on the server, e.g.:

```sql
-- Postgres: one atomic statement, no two orders ever share a token
UPDATE counters SET next_token = next_token + 1
WHERE canteen_id = $1
RETURNING next_token;
```

…or a database `SEQUENCE` / Redis `INCR`. The same argument applies to the
**3-open-orders rate limit**: client-side checks are UX, not enforcement —
a real system counts open orders per authenticated student on the server
(and returns `429 Too Many Requests`) so clearing storage can't bypass it.

### Estimated-wait model
```
ETA(order) = Σ remaining prep of open orders ahead  +  own prep
             Ready → 0 · Preparing → prep/2 · Placed → prep
```
Deliberately simple and explainable. A production version would weight by
kitchen parallelism (2 cooks ≠ serial queue), item-level stations
(tandoor vs. juice counter), and learn actual prep times from history.

---

## 🚀 Run locally

```bash
git clone https://github.com/vanshkesar23/canteen-live-queue.git
cd canteen-live-queue
# Option A: just open it
open index.html            # macOS   (xdg-open on Linux, start on Windows)

# Option B: tiny static server (recommended — clean origin for localStorage)
python3 -m http.server 8000
# → http://localhost:8000
```

**Try the live sync:** open the page in two tabs. Keep one on 🎓 Student,
switch the other to 👨‍🍳 Admin. Place an order, then move it
Preparing → Ready in the admin tab and watch the student tab react instantly.
Use **↺ Reset demo data** (Admin view) to restore the seeded queue
(tokens restart at `C-101`, three demo orders already in line).

> Note: state is per-browser. Two different devices won't see each other's
> orders — that's the part a backend + WebSockets would add (see design notes).

## 🗂️ Project structure

```
canteen-live-queue/
├── index.html   # entire app: UI + state + sync + ETA logic (vanilla JS)
└── README.md
```

## 🛣️ Roadmap to production

- [ ] Backend API (Node/Fastify or similar) + Postgres; atomic token counter
- [ ] WebSocket/SSE push for order-status and menu-availability changes
- [ ] Student login (college SSO) + server-enforced rate limit (3 open orders)
- [ ] UPI payment at order time, refund on cancel
- [ ] Admin roles per counter, daily sales/peak-hour analytics
- [ ] Push notification when token is *Ready*

---

*Part of a series of single-file, zero-dependency web projects — every feature
above runs from one HTML file you can read top to bottom.*
