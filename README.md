# Neighborhood API – v0.3

A minimal, open, stewarded feed format for sharing **local events, assets, dreams, plans, and notices** across neighborhood websites, tools, and communities. 

Designed for care, interoperability, and remixability — this is quiet infrastructure for the relational web.

---

## 📘 Contents

- [Overview](#overview)
- [Use Cases](#use-cases)
- [Core Resource Types](#core-resource-types)
- [Endpoints](#endpoints)
- [Schemas](#schemas)
- [Stewardship Model](#stewardship-model)
- [Publishing Your Own Feed](#publishing-your-own-feed)
- [Roadmap](#roadmap)
- [License](#license)
- [Get Involved](#get-involved)

---

## 🧭 Overview

Most local knowledge lives in silos — flyers, Google Calendars, WordPress sites, inboxes. Neighborhood API is a simple spec for making that information **legible and reusable** across tools.

It defines common resource types like `events`, `assets`, `dreams`, and `plans`, with lightweight schemas and endpoints that can be hosted anywhere. 

This is not a platform. It’s connective tissue — a way for neighbors, tools, and stewards to stay in sync.

The Neighborhood API is designed both for humans and for AI builders that help humans create tools for their communities. We also acknowledge non-human animals, plants, fungi, mountains, rivers, spirit, and other beings, as the true builders of the layer 0 protocols of all neighborhoods.

---

## 💡 Use Cases

- A neighborhood website pulls events from local schools, orgs, and businesses
- Community tools like neighbor hubs and school PTA sites subscribe to local dreams + plans
- A community-run AI assistant answers "what's happening nearby this weekend?"
- A print newsletter automatically includes event listings + new community projects
- Local project planning teams tap into community assets and knowledge 

---

## 📦 Core Resource Types

### 🗓 Events
What’s happening when. Time-bound gatherings or activities.

### 🪑 Assets
What’s available to share or use. Physical or digital resources.

### 💭 Dreams
What we’re wishing for. Community desires or personal hopes.

### 🧭 Plans
What’s in motion. Projects with energy and stewards.

### 📢 Notices
What people should know. Civic alerts, announcements, calls for help.

### Groups
A persistent social container: a club, cohort, team, circle, congregation, committee, crew, etc. 
Groups can host events, steward plans, maintain assets, publish notices, and hold dreams.

🧠 *Knowledge* can be a subtype of assets — like how-tos, zines, or guides.

---

## 🔌 Endpoints (v0.1)

```
GET /meta
GET /events
GET /assets
GET /dreams
GET /plans
GET /notices
GET /groups

GET /events/{id}
GET /assets/{id}
GET /groups/{id}
...
```

All endpoints return JSON. Optional formats:

```
GET /events.ics
GET /events.rss
GET /groups.rss
```

Query filters: `start_after`, `start_before`, `q`, `category`, `place_id`, `near`, `radius_km`

---

## 🧱 Schemas (v0.1 – Events, v0.3 – Dreams)

### Event (simplified example)
```json
{
  "id": "evt_blackbird_2025-09-12T1800",
  "name": "Sunset Book Club: Sci-Fi Night",
  "start": "2025-09-12T18:00:00-07:00",
  "end": "2025-09-12T19:30:00-07:00",
  "description": "Bring your favorite weird short story.",
  "category": ["literary", "community"],
  "place_id": "plc_blackbird_bookstore",
  "location": {
    "name": "Black Bird Bookstore",
    "address": "1234 Irving St, San Francisco",
    "lat": 37.75,
    "lng": -122.5
  },
  "url": "https://blackbirdbooks.com/events/sci-fi-night",
  "images": ["https://blackbirdbooks.com/images/sci-fi.jpg"],
  "organizer": {
    "name": "Black Bird Bookstore",
    "email": "events@blackbirdbooks.com"
  },
  "cost": "free",
  "source": {
    "publisher": "blackbirdbooks",
    "collected_at": "2025-08-13T09:00:03Z",
    "method": "ics",
    "license": "CC BY 4.0"
  }
}
```

### Dream

A dream is a wish for a place, said out loud so the next person who wants the same thing can find it. It can be as light as a sentence at an open mic, or as specific as "this happens if 100 neighbors say yes by January 31."

Only `id` and `name` are required. The JSON Schema is in [`schema/dream.json`](schema/dream.json).

```json
{
  "id": "drm_sendit_bread",
  "name": "Sunset bread, delivered to your door",
  "description": "One baker, one oven, one route. A fresh loaf every week, delivered by bike before dinner.",
  "category": ["food", "neighbor-project"],
  "status": "gathering",
  "dreamer": { "name": "Josh" },
  "seeking": {
    "summary": "100 neighbors who would subscribe",
    "goal": 100,
    "unit": "future subscribers",
    "by": "2027-01-31",
    "backed": 64
  },
  "ways_in": ["Count me in", "Lend a hand", "Spread the word"],
  "shared": { "date": "2026-11-30", "at": "SEND IT!" },
  "location": { "name": "Outer Sunset, San Francisco", "neighborhood": "Outer Sunset, San Francisco" },
  "url": "https://example.org/#/p/bread",
  "source": {
    "publisher": "send-it",
    "collected_at": "2026-11-30T23:34:36Z",
    "method": "api",
    "license": "CC BY 4.0"
  }
}
```

| Field | What it holds |
| --- | --- |
| `id` | Stable and unique within the feed. It never changes, even if the name does. |
| `name` | The dream in a few words. |
| `description` | The dream in the dreamer's own words where possible. |
| `category` | Free tags. |
| `status` | `shared` (said out loud, nothing more yet), `gathering` (collecting neighbors), `in_motion` (it has the people it needs and is becoming a plan), `happening` (it is running), `resting` (set down for now). |
| `dreamer` | Who holds it: `name` is a first name or a handle the person chose, a group, or "a neighbor". Optional `group_id` and `url`. |
| `seeking` | What it is waiting on. `summary` in plain words, and for a threshold dream `goal`, `unit`, `by` (the day the count is taken) and `backed` (how many are in so far). |
| `ways_in` | How a neighbor can get in on it. |
| `shared` | When and where it was first said out loud: `date`, `at`, optional `event_id`. |
| `location` | The area the dream is for. |
| `url`, `images` | Where to read more, and pictures. |
| `plan_id` | The plan this dream became. |
| `source` | Same as on an event: `publisher`, `collected_at`, `method`, `license`. |

`GET /dreams` returns the same envelope as the other lists: `{ "meta": { ... }, "dreams": [ ... ], "count": 5 }`.

**Care with dreams.** A dream belongs to the person who shared it.

- Publish it only if they said yes, and name them the way they chose.
- `backed` is a count. Who backed a dream stays with the tool that collected it.
- No contact details unless the dreamer chose to publish them. `url` is how neighbors reach in.
- `location` is an area. Never a home address.
- Readers should ignore fields they don't know, so a feed can carry more.

Until plans have their own schema, a plan can use the dream shape with `status` set to `in_motion` or `happening`.

---

## 🧶 Stewardship Model

Neighborhood APIs are maintained by **local stewards**. Each feed should have:

- A public `/meta` endpoint listing stewards and data sources
- A publisher allowlist (for ICS, RSS, JSON sources)
- Attribution and licensing for all entries
- An optional `POST /report` endpoint for content review

---

## 🚀 Publishing Your Own Feed

1. Start with public sources you already trust (Google Calendars, RSS, forms)
2. Normalize them into JSON per this spec
3. Publish as flat files or an API (e.g. with Express, FastAPI, or Cloudflare Workers)
4. Register the feed with community sites, tools, or apps

Soon: GitHub starter repo + sync scripts

---

## 🛣 Roadmap (v0.3+)

We're starting with a simple service for stewards:

- **📥 Paste-a-URL Resource Generator** – Turn links (ICS, RSS, Notion, etc.) into clean JSON resources
- **📤 One-click publishing** – Approve and publish resources to your feed from a web interface
- **🛠 Feed hosting and preview** – Serve and preview `/events`, `/plans`, and more without running your own infra

Next phases may include:
- Full schemas for the remaining resource types (assets, plans, notices, groups)
- Widget library (calendar, map, digest)
- Print/email digest generator
- ActivityPub support for public feeds

---

## ✍️ Get Involved

- Fork this repo and adapt for your neighborhood
- Suggest schema improvements or additions
- Add your feed to the registry (coming soon)
- Open an issue or email the stewards 

> Let’s build the infrastructure we need for our visions of community life.


## Builder

Josh Nesbit – co-founder of Relational Tech Project, building with neighbors in the Outer Sunset in SF.
Reach me by email: josh@relationaltechproject.org
