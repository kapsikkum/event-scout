> **Superseded:** This repository has been succeeded by [PhotoScout](https://github.com/24th-Frame-Media/photoscout). Active development, issues, and updates now live there, and this repo is kept for archival reference only.



# Event Scout

[![Deploy with Zenith](https://cdn.zenith.hosting/buttons/deploy-with-zenith.svg)](https://zenith.hosting/host/event-scout)

Aggregates upcoming local events from several sources into one list, scored and
filtered for photography scouting. Everything runs on your machine; API keys and
the event cache live in a local SQLite file.

![The events list, filtered to motorsport near Bathurst](docs/screenshots/events.png)

## A look around

<table>
<tr>
<td width="50%"><img src="docs/screenshots/home.png" alt="Home"><br>
<b>Home</b> — your shortlist, which venues are busiest right now, and the
light: golden and blue hours, cloud, moon.</td>
<td width="50%"><img src="docs/screenshots/map.png" alt="Map"><br>
<b>Map</b> — events and venue busyness over dark, street or satellite tiles.</td>
</tr>
<tr>
<td><img src="docs/screenshots/places.png" alt="Places"><br>
<b>Places</b> — measured busyness per venue against its typical week, and the
hour worth shooting.</td>
<td><img src="docs/screenshots/calendar.png" alt="Calendar"><br>
<b>Calendar</b> — agenda, month or week, with a live <code>.ics</code> feed to
subscribe to.</td>
</tr>
<tr>
<td><img src="docs/screenshots/settings.png" alt="Settings"><br>
<b>Settings</b> — where to look, what to look for, and which of the optional
passes to run.</td>
<td></td>
</tr>
</table>

## Requirements

- **Docker**, or **Node 24+** — the database layer uses `node:sqlite` and older
  Node will not run it.
- Nothing else. Every source is optional; the app works with any subset.

## Run it

### Docker

```bash
docker compose pull
docker compose up -d
```

Open <http://localhost:3001>.

Put settings in a `.env` beside `docker-compose.yml`:

```
TZ=Australia/Sydney
AUTH_PASSWORD=
OLLAMA_URL=http://host.docker.internal:11434
```

Update with `docker compose pull && docker compose up -d`. The database and
browser profile are named volumes and survive it. To run local changes:
`docker compose up --build`.

### From source

```bash
npm install
npm run dev
```

API on :3001, UI on <http://localhost:5173>. Or one production process:

```bash
npm run build
npm start
```

UI and API together on <http://localhost:3001>.

## First run

With no location set you land on a walk-through at `/setup`: location, sources,
access, local model, flyer reading — one step at a time. Only the first is
required; the rest carry a Skip. **Finish & search now** saves and starts the
first refresh. There is a link out to the full settings page if you would rather
not be walked through it.

## Event sources

| Source | Needs | Notes |
|---|---|---|
| Ticketmaster | Free API key from [developer.ticketmaster.com](https://developer.ticketmaster.com/) | Concerts, sport, theatre. 5,000 calls/day. |
| SeatGeek | Free client ID from [seatgeek.com/account/develop](https://seatgeek.com/account/develop) | Complements Ticketmaster. |
| Eventbrite | Private token + organizer IDs | Public search was removed from their API, so you follow specific organizers — the number in `eventbrite.com/o/name-1234567890`. |
| Facebook | Nothing, or a logged-in cookie | Scraper. Much better with a cookie: log in → F12 → Application → Cookies → paste `c_user=…; xs=…` into Settings. |
| Web search | Nothing | Queries DuckDuckGo/Mojeek/Bing, follows results, extracts `schema.org/Event` JSON-LD. Structured data only. |
| iCal feeds | Feed URLs | Council, tourism, venue and university `.ics` calendars. |
| MIDNIGHT_SPEC | Nothing | Australian car meets, track days, Cars & Coffee. Reads JSON-LD from six state pages. |
| Web crawler | The crawler container | A separate program. Follows venue and council sites outwards from a search instead of stopping at the search results. See below. |

**Facebook:** scraping facebook.com violates Meta's terms, breaks when their
markup changes, and could get the account restricted — use a throwaway. A failed
Facebook fetch never affects the other sources.

**MIDNIGHT_SPEC** is a national feed whose listings carry no coordinates, so
events are kept only where the town matches one of your areas. Ticking states in
Settings saves a request each; it does not change what is kept.

## The crawler

A second program, in its own container, with its own database. Web search stops
at the page a search engine hands over; the crawler treats that page as a
starting point and follows the site's own links, which is where the individual
listings live — a venue's "what's on" links to thirty events, and those thirty
pages are the ones with the detail on them.

```bash
docker compose up -d          # brings up the app, chromium and the crawler
```

### What it looks for

Your **topics** and **extra search terms** from the Sources tab, searched in each
of your areas — the same list web search works from, so switching a topic on
changes what both go looking for. There are more phrases than it is worth firing
at a search engine at once, so it takes a different handful each hour and works
round the whole list. From every result it follows that site's own links,
reading the pages that publish `schema.org` event data and noting any iCal feed.

**Instagram and Facebook**, because most small events are only ever posted
there. Each cycle also asks the search engines for a couple of your terms with
`site:instagram.com` and `site:facebook.com/events` on the end, and any link to
either site on a page it reads is picked up too. You can write your own — an
extra search term of `site:instagram.com cars and coffee` goes to the engines as
written.

- An **Instagram post** becomes an event when its caption names a date on or
  after the day it was posted ("Date: 13th Sept, Sunday / Time: 5am meetup").
  The first line of the caption is the title; the venue and town are left for the model
  pass to fill in. A profile is looked at once a day for its recent posts, and
  no post is read twice.
- A **Facebook event** link is handed to the app, which reads it with the same
  parser the Facebook source uses — no cookie needed for an event page.

Both sites' `robots.txt` tell crawlers to stay out, and this reads them anyway —
with a real browser's headers, since Instagram serves an empty page to anything
else. What keeps it tolerable is pace: one Instagram request every eight seconds
and twenty a cycle at most. `CRAWLER_SOCIAL=false` turns all of it off.

**Sites to crawl**, also on the Sources tab, are pages it reads every six hours
whatever the searches turn up — a venue's what's-on, a council calendar — along
with the pages they link to. **Read a page now**, on the Crawler tab, reads one
address straight away and shows what was on it; its links are queued, so the
rest of that site is followed on the next cycle.

It is told all of this whenever settings are saved, and remembers it across
restarts. Switching the source off tells it to go idle.

The **Crawler** tab in Settings — which appears once the source is enabled —
shows what it has been doing: how big the frontier is, a graph of the last day
of cycles, this hour's searches, the pages it reads most and how many times, and
any calendar feeds it found along the way — each of which can be previewed and
added to Calendar feeds from there.

It is **asked, never trusted**. event-scout fetches from it on the normal
refresh, and everything after that — validation, geocoding, dedupe, the model
passes — happens exactly as for any other source. The crawler holds no
credential for the app, writes nothing to its database, and is deliberately not
published outside the compose network. Switch the source off and the app stops
asking; stop the container and the source reports it cannot be reached. Nothing
else changes either way.

**It behaves itself**, Instagram and Facebook aside (above). `robots.txt` is
fetched, parsed and obeyed, including `Crawl-delay`; requests to one site are never concurrent and never closer
together than `CRAWLER_HOST_DELAY_MS`; it identifies itself honestly with a
contactable URL. The defaults are deliberately modest — raise
`CRAWLER_MAX_PAGES` before you touch either of the delays.

| Variable | Default | What it does |
|---|---|---|
| `CRAWLER_ENABLED` | `true` | `false` leaves the container up and idle. |
| `CRAWLER_MAX_PAGES` | `300` | Pages per cycle. The budget. |
| `CRAWLER_MAX_DEPTH` | `2` | How far from a seed it follows a site's own links. |
| `CRAWLER_MAX_PER_SITE` | `40` | So one big calendar cannot eat the budget. |
| `CRAWLER_HOST_DELAY_MS` | `1500` | Floor on the gap between two requests to one site. |
| `CRAWLER_CONCURRENCY` | `4` | Simultaneous fetches, always on different sites. |
| `CRAWLER_INTERVAL_MIN` | `30` | Minutes between cycles. |
| `CRAWLER_SOCIAL` | `true` | `false` stops it reading Instagram and noting Facebook events. |
| `CRAWLER_SOCIAL_PER_CYCLE` | `20` | Instagram pages per cycle. |
| `CRAWLER_SOCIAL_DELAY_MS` | `8000` | Gap between two Instagram requests. |

Its database is churn — a frontier of URLs, rewritten constantly — and is kept
in its own volume rather than beside the events. Delete it and the crawl rebuilds
from the seeds.

**Dates with no time.** A page that gives a date and no time used to arrive as
UTC midnight — `new Date('2026-10-08')` is defined that way — which is
mid-morning in Australia: 135 of 386 listings were showing an invented 11:00 am.
The crawler, web search, MIDNIGHT_SPEC and iCal now keep such a date as the day
it is, marked as having no time, and the app shows it as `Thu 8 Oct` with no
hour at all; the calendar feed writes it as an all-day event. When several
listings merge, one that states the time wins over one that does not. Listings
already stored are corrected as their pages are next read.

## Keeping the list to your areas

Two switches in Settings → General. **Hide events outside these areas** keeps
out of sight anything more than half as far again as an area's radius from every
area — including what an area you have since removed brought in. **Categories to
hide** does the same for whole categories. Both are worked out each time the list
is read and never stored, so adding the area back or switching the category on
returns everything; nothing is deleted. **Show culled** on the Events page lists
what was hidden and why.

Never hidden this way: shortlisted events, events you added from a link, events
whose category you set by hand (for the category rule), and events with
**Unknown location** — no coordinates, venue, address or town at all. That last is
usually the small local thing posted only on Instagram, not something far away.

**A listing is placed by the town it names, never by the town you searched.**
Its town is looked up first, on its own — in the country your areas are in,
and in the state the listing names, since there is a Penrith in England and an
Orange in California and the geocoder ranks both first — and everything else is
measured against that: a venue is believed where it sits within 50 km of it, and a
listing that names no town at all is the only one tried with your area names
added. This is the difference between an event being where it says it is and
being dragged to your doorstep — looking up "Darwin, Bathurst" finds Darwin
Drive in Llanarth, 3 km from Bathurst, and a Northern Territory motocross round
sat in the Bathurst list because of it. Positions the old lookup invented are
cleared and looked up again, and a stored position that contradicts the town is
ignored in the meantime.

**A listing that names a state none of your areas are in is dropped on
arrival**, and hidden if it is already stored: "Hi-Tec Oils Speedway,
Toowoomba, QLD" is not a Bathurst listing, whatever its coordinates say. Your
areas' states come from their names ("Penrith NSW") or from their own lookup;
with none known, the rule stays off.

Listings with a town but no coordinates — a web search's "Adelaide" — are judged
by where that town is. A town whose name also exists inside one of your areas
counts as inside.

**Nearby means inside one of your areas.** A far town that turns up often
enough earns a heading of its own, and those headings are listed under
Elsewhere rather than offered as places near you.

**The crawler does not place or sort anything.** It reads what a page says,
tidies it (entities, tags, whitespace, placeholder venues like "TBA") and drops
what cannot be believed: no words in the title, a start outside the window, an
end before the start, an empty map pin. A town mentioned in a caption is not an
event's location — "before the Bathurst 1000" put a Sydney track day in
Bathurst — so a post's place is left to the model, and one it cannot place shows
as Unknown location. Nor is an address that names its state or postcode looked
up with one of your areas added to it.

**A state named in an address is believed.** The geocoder only accepts results
inside your areas, so "9/256 Bolton St, Eltham VIC 3095" once came back as a
Bolton Street in Bathurst, and every other Eltham listing followed it there.
Now a geocoder result in another state is refused, and an event whose address
names a state is never filed under a town whose events are nearly all in a
different one — which also keeps Portland, Victoria out of the Portland near
Bathurst. Coordinates already stored from the wrong state are ignored rather
than drawn. A town whose events straddle a border, like Albury and Wodonga, is
held to neither state.

## Which listing speaks for a merged event

Every field of a merged event comes from the first of its listings with
something to say, so the order decides the title, dates, picture and details.
A listing picked as the **main** one comes first; then the event's own pages;
posts about it — Instagram, or Facebook other than its events — last. Merging
asks which is the main listing, defaulting to the first that is not a post, and
the event's detail can change it afterwards with **Make main**. In edit mode,
the detail also shows every picture behind the event to pick the **flyer** from.

## Adding an event from a link

**＋ Add from a link** on the Events page (signed in) reads one page for an event,
like a recipe manager's import, and shows it in a form to check before saving:

1. A Facebook event goes through the Facebook reader.
2. An Instagram post goes through the crawler, which reads its caption.
3. Any other page is read for its `schema.org/Event` data; a calendar page offers
   each of its events to pick from.
4. A page with none is read from its title, summary, `<time>` element and a date
   in its text.
5. If a title or date is still missing and the local model is on, it fills the
   blanks.

Each field says where it came from; ones read from loose text or suggested by the
model are marked to be checked. Saved events are source `manual`, and are placed,
de-duplicated and archived like any other. Every hop of the fetch is refused if it
points inside the network.

## Notifications

Settings → Notifications. Each target is a Discord webhook or a Matrix room, with
its own triggers and filters:

| Trigger | Sends |
|---|---|
| New events | Events shown since the last run — found, and let through by **Check new events** when that is on — once they have settled (30 min by default): placed, and culled or not. A target's first run sends nothing, so switching one on does not post the backlog. |
| Digest | Daily or on one weekday, at an hour: what is on in the next N days. |
| Reminders | Some hours before each shortlisted event (24 and 2 by default), once each. |
| Changes | A shortlisted event's time, venue or name changing. |
| Busy places | A place's live busyness, from venue density sampling, reaching your threshold (80% of its busiest by default). All sampled places, or the ones you pick; once per place per cooldown (6 h), and only from a reading taken in the last 90 minutes. |

Filters: towns (and Unknown location), categories in and out, keywords in and out,
a minimum photo score, shortlisted only. **Quiet hours** hold messages rather than
drop them. A repeating event arrives once, with a count of its other dates.

**Discord:** paste a webhook address (Server settings → Integrations → Webhooks).
Messages are embeds — times as Discord timestamps in each reader's own zone, a
colour per category, the picture, the listing's link. Choose the name and avatar,
an optional `@here`, `@everyone` or role ping, and full or compact. Only
`discord.com` webhook addresses are posted to.

**Matrix:** give the bot its own account, then set the homeserver, its access
token and the accounts allowed to invite it. Invite it to an **unencrypted** room from
an allowed account — an invite from anyone else is declined, and Settings says so
with a button to allow them. The rooms it is in are listed with **Set up
notifications here**. Each room target has the same triggers and filters as a
webhook, plus a **look** — minimal (a bold title and a line of facts an event),
cards (a message an event with its blurb), a table, or plain text; **Compare
looks** posts one of each to the room so you can pick in your own client. Matrix
has no embeds: messages are a small subset of HTML that each client draws its own
way. Flyers go as image messages, uploaded to your homeserver since Matrix shows
only images it holds. Also: an optional `@room` ping; ordinary messages, or quiet
notices (drawn greyed out, no alert); and the bot's display name in that room.

**Chat.** With an Ollama set up under Local model and **Chat on** ticked under
Matrix bot → Chat (off by default; unticking it silences every room), say `!chat start` in a room
(allowed accounts only — each answer is a turn of your GPU) and every message
there that is not a command is answered by the model, until `!chat end` or an
hour of quiet. It is shown the date, your areas, today's and tomorrow's weather
and light, which places are busy, the next 30 days of events (narrowed by the
room's filters if it has a target, plus anything further out the question names)
and the last few messages. It shows as typing while it thinks and can only read.
With several people talking, each message carries its sender's name, anything
said while it was busy is answered together on the next turn rather than
dropped, and each answer is a reply to the last message it covers, mentioning
everyone it answers.
The model, a system prompt, how much it remembers, and whether it is handed the
events at all (off: the bare model with only the system prompt) are set under
Matrix bot → Chat. In a room, allowed accounts can change them for that chat
only — `!chat system <prompt>` (`reset` for Settings'), `!chat context on|off`,
`!chat model <name>` (checked against what is installed) — and `!chat forget`
clears the conversation; `!chat` on its own shows how it stands. Changes last
until the chat ends. The system prompt only says who the model is and how it
talks — left blank it is Event Scout, friendly and brief; write your own for any
other persona. How the room works (the names, the commands, that it cannot change
anything) is always added whatever it says.

It also answers commands. In a room with a target, commands can be switched off,
and they list only what that target's filters let through — a cars room answers
`!events` with cars. Rooms with no target answer with everything, unless that is
switched off too. The bot only reads — nothing is shortlisted, removed or changed
from Matrix — and anyone in the room may use it:

| Command | Does |
|---|---|
| `!events [today\|tomorrow\|weekend\|week\|month\|14d] [words]` | What is on, numbered. |
| `!new` | Found in the last week. |
| `!busy [place]` | How busy the places venue density samples are right now. |
| `!chat start`, `!chat end` | Talk to the local model in this room. Starting is for allowed accounts. |
| `!search <words>` | Anything upcoming that mentions them. |
| `!event <n>` | More about item *n* of the last list. |
| `!digest`, `!status`, `!help` | |

Webhook addresses and the Matrix token are credentials: never sent back to the
page, blank keeps them, **Remove** clears them. **Send a test** posts the next few
matching events to a saved target. Set **This app's address** for an "Open in
Event Scout" link in each message.

## Tasks

Background jobs, on the **Tasks** page with schedule, last run, next due, last
result and a Run button.

| Task | Runs | Does |
|---|---|---|
| `events` | every 6 h, ticked hourly | Fetch every enabled source across every area, then tidy, place and de-duplicate. |
| `archive` | every 10 min | Move finished events to the archive; purge archived rows over 730 days old. |
| `density` | your interval (default 60 min), ticked every 5 min | One page load per venue, recording how busy each is. |
| `enrich` | your interval (default 60 min) | Read listings with a local model. Off by default. |
| `vision` | your interval (default 60 min) | Read event flyers with a vision model. Off by default. |
| `notify` | every 5 min | Send what the notification targets ask for. Does nothing until one is set up. |
| `densityDiscover` | when asked | Rebuild the venue list. Slow, rarely needed. |

At the foot of the tab is a **console**: every task's output in one place, in
order, as it happens. Each task keeps its own log too, but reading them one at a
time cannot show what the machine was doing at a given moment, which is the
question you have when something looks wrong. It is held in memory, so a restart
clears it, and the page polls only for lines it has not already seen.

- A task refuses to start a second copy of itself rather than queueing.
- `density` and `densityDiscover` share one lock — they drive the same browser
  and profile directory. The other shows "waiting on …" rather than failing.
- Ticks are more frequent than the intervals they gate, so changing an interval
  takes effect without a restart.

## Access

No password by default: everything is open, and compose publishes port 3001 on
every interface.

Set one (Settings → Access, or `AUTH_PASSWORD`) and reading stays open while
everything else needs it.

| Open | Needs the password |
|---|---|
| Events, map, places, calendar, tasks, status, version | Saving settings, refreshing, running tasks |
| The `.ics` feed, with its token | Starring, hiding, merging, unmerging |
| | `GET /api/settings` — the credentials themselves are redacted, but it still describes everything this instance watches |

Sessions are a signed cookie (`node:crypto`; the secret is kept in the database
so sign-in survives a restart). Passwords are scrypt-hashed. `AUTH_PASSWORD`
wins when set and cannot then be changed from the UI. Six wrong guesses locks
that address out for 30 seconds.

Calendar clients cannot sign in, so once a password is set the `.ics` feed needs
a token in its URL — copy the subscribe URL from Settings. URLs subscribed
before you set a password keep working until you do.

## Reading listings with a local model

Optional, off by default. Point Settings → Local model at an
[Ollama](https://ollama.com) and it runs as the `enrich` task.

| Job | Does |
|---|---|
| Tidy descriptions | Boil a scraped blurb down to what the listing actually states, in at most three sentences. |
| Check new events | Ask whether a listing is an event at all — a post about a race, a news story or a shop's hours is not. While it is on, a new event stays out of sight ("Waiting to be checked" under **Show culled**) until the model has read it, for six hours at most, so a model that is down delays events rather than losing them. The model reads newest finds first, straight after each refresh. One it turns down is culled as "Not an event" with its reason; star it to keep it. Starred events and ones added from a link are never held back. Switched on once for anyone with a job on. |
| Name events | Give an event its own name where the listing's title is a caption, a sentence or cluttered — "Cars & Coffee Penrith", not "We are so excited to announce…". A clean title is repeated as it is, a typed title wins, and the listing's own title is shown under the name. Switched on once for anyone already tidying descriptions; adding it has the model read every event again. |
| Categorise | Pick a category for listings the keyword classifier cannot place. |
| Fill in blanks | Read venue, address or price out of the description, **only where the stored field is empty**. |
| Judge photo appeal | Rate how worth shooting an event is, averaged with the keyword score. |

Each toggles separately; the JSON schema is built from the ones you enable, so a
job that is off cannot produce a field.

Summaries carry no date, weekday or start time: those are shown beside the text
already, and left free to repeat them the model spent a third of every summary
doing it. Nor does the instruction name any subject to look for — an earlier one
that listed stalls, cars, food and parking had thin listings reporting which of
them were *absent*, and a listing with no description at all had a zoo invented
for it out of an emoji in the title.

Verdicts go in separate `llm_*` columns, never over the scraped values — turn
the task off and everything reverts. The category is pinned to an enum of known
categories, scores are clamped, and extraction is ignored for fields the source
already filled.

Anything a model wrote is marked as such: an ✨ AI badge on the card, and a ✨
against the description in the detail view whose tooltip names every field a
model supplied. That mark is also a switch — press it to read the blurb as the
source published it, since a tidy-up is usually an improvement and occasionally
drops something worth keeping. The API says the same in `enriched`, and carries
the original text as `rawDescription`.

An event is read once. A content hash of the text, model and prompt version is
stored, so a run only picks up what is new or changed. Each pass takes
`llmMaxPerRun` events (default 40); expect roughly 15–20 s per event on an 8B
model on CPU. **Forget what it decided** clears every verdict.

Blank `llmUrl` falls back to `OLLAMA_URL`, then `http://localhost:11434`. From a
container the host's Ollama is `http://host.docker.internal:11434`, not
localhost.

## Reading flyers with a vision model

Optional, off by default, and separate from the text pass above — a different
model, its own schedule, its own switch.

The image address comes from the listing, so it is chosen by whoever published
it. Flyers are only fetched over http(s) from addresses outside your network:
anything resolving to a private, loopback or link-local address is refused, and
each redirect is checked again rather than followed blindly.

Most listings arrive with a promotional image, and for those scraped from
organiser posts the practical detail is printed on it rather than written
anywhere a parser can reach. The text pass cannot help: asked to fill blank
venue and price fields from prose it filled none in eighty events, because the
prose genuinely does not say. The flyer does.

It reads `venueName`, `address`, `priceText` and one short `note` — when gates
open, which entrance to use — and **fills only fields the listing left blank**.
The note is shown on the event and nothing is derived from it.

**It is not asked for the date or the start time.** Handed a flyer printing both,
qwen2.5vl answered "SEPTEMBER 9TH 2026" as the time. Dates are what this app
defends hardest, with a validator, a past-grace window and a consensus rule
between sources; a model that confuses the two has no business near them.

| Setting | Meaning |
|---|---|
| `visionEnabled` | Off by default. |
| `visionModel` | Must be a model that can see. `qwen2.5vl:7b` works; `qwen3-vl:8b` answers nothing when given a schema. |
| `visionIntervalMinutes` | Default 60. |
| `visionMaxPerRun` | Flyers per pass, default 20. |

Uses the same Ollama as the text pass. It asks for a 16k context — a flyer is a
few thousand tokens and the 4096 default simply errors. Where a source publishes
a thumbnail it reads that instead of the full image: same reading, a fraction of
the bytes and the time. Roughly 6–25 seconds a flyer.

Only events missing a venue, address or price are considered, so the queue is a
fraction of the library rather than all of it. **Forget what it read** in
Settings clears every reading.

Routes: `GET /api/llm/status` (the `vision` block), `POST /api/vision/reset`.

## Keeping the flyers

On by default, as the `flyers` task. Downloads the picture from each upcoming or
shortlisted event and keeps it under `data/flyers/`, in a folder per event date:

```
data/flyers/2026-10-08/9f193315aa56fe5a.jpg
```

Mostly a cache rather than an archive. The app already fetches every flyer for
the reading pass, and re-fetches the lot whenever the prompt version changes; a
local copy makes that free and stops it pulling the same megabyte off somebody
else's CDN each time. Pictures do rot — Facebook signs its URLs and they start
answering `403` — but measured across 1,085 of them only 3% had gone, and all of
those were Facebook.

The page still loads the original first and only falls back to the copy when the
original will not load, so nothing changes while a source is healthy.

| | |
|---|---|
| Kept | Upcoming events, and shortlisted ones for as long as they are shortlisted — those are never purged, so their flyers stay indefinitely. |
| Dropped | Once an event is past and was never shortlisted. |
| Re-filed | When an event's date changes, by the `archive` task. |
| Served at | `GET /api/flyer/:day/:name`, open like the rest of the reads. |
| Types | JPEG, PNG, WebP, AVIF and GIF. Not SVG: it is markup, and markup served from this app's own origin is a script it would run on itself. |

Roughly 180 KB an image — about 26 MB for a few hundred. They live beside the
database rather than inside it, so the nightly backup stays a small file and you
can decide separately whether the pictures are worth copying too.

## Venue density

Off by default. Samples how busy venues are on its own schedule, feeding the
density overlay on Map and the per-venue history on Places. Each pass opens one
page per venue, so it takes minutes.

| Setting | Meaning |
|---|---|
| `densityEnabled` | Off by default. |
| `densityIntervalMinutes` | 15–240, default 60. |
| `densityCities` | Blank means every configured area. |
| `densityMaxVenues` | Cap per area, default 30. 0 means no cap. |
| `densityPlaces` | Venues pinned by name. |
| `densitySearches` | Map search terms. Blank uses the defaults. |
| `densityCellMeters` / `densityKernelMeters` | Grid resolution, default 150 / 300. |

Samples are the largest thing this app stores — roughly two thousand rows a day
while sampling is on. They are kept for a year and then pruned by the `archive`
task, which runs whether or not sampling is enabled. Nothing on screen reaches
back further than a fortnight: the map defaults to 24 hours and the per-venue
history to 14 days.

## Configuration

### Environment

| Variable | Default | Meaning |
|---|---|---|
| `API_PORT` | `3001` | Backend port. |
| `TZ` | `Australia/Sydney` | Decides when an event counts as past. |
| `AUTH_PASSWORD` | unset | Sets a password. Unset means open. |
| `TRUST_PROXY` | unset | Behind a reverse proxy, the number of proxies in front (usually `1`), so the login lockout sees each visitor's own address. Also accepts `true` or a list of addresses. |
| `OLLAMA_URL` | `http://localhost:11434` | Default Ollama; the setting overrides it. |
| `BROWSER_CDP_URL` | unset | Attach to an existing Chromium. Set in compose; unset starts one locally. |

`GIT_SHA` and `BUILD_TIME` are build arguments, reported by `/api/version`.

### Settings

Everything else is stored in the database and edited in the UI or through
`PUT /api/settings`: `city`, `lat`, `lng`, `radiusKm`, `eventAreas`,
`eventTopics`, `enabledSources`, `ticketmasterKey`, `seatgeekClientId`,
`eventbriteToken`, `eventbriteOrganizerIds`, `fbCookie`, `fbSearchTerms`,
`fbPages`, `webSearchTerms`, `icalFeeds`, `midnightspecStates`, `tasksDisabled`,
`corsOrigins`,
`llmEnabled`, `llmUrl`, `llmModel`, `llmJobs`, `llmIntervalMinutes`,
`llmMaxPerRun`, `visionEnabled`, `visionModel`, `visionIntervalMinutes`,
`visionMaxPerRun`, and the `density*` keys above.

## API

JSON unless stated. With a password set, every non-`GET` needs either the
session cookie or an API token, as do `GET /api/settings`,
`GET /api/auth/feed-token` and `GET /api/auth/token`.

For scripts, make a token in Settings → Access → API token and send it as a
bearer. It is the password in another form — anything the password permits, it
permits — so treat it like one, and revoke it there when it is done with.

```bash
curl -X POST -H 'Authorization: Bearer <token>' http://localhost:3001/api/refresh
```

Errors are always `{ "error": "..." }` with a 4xx or 5xx status — including a
malformed request body, which Express would otherwise answer with an HTML page.
A bad query parameter is a `400` rather than a silently unfiltered list: a
filter that is ignored gives you a complete answer and no reason to doubt it.
A `5xx` says only that something went wrong; what it was goes to the log.

### Events

| Route | Meaning |
|---|---|
| `GET /api/events` | Upcoming events, merged and de-duplicated. An array. |
| `GET /api/events/:group` | One event by its `group`, upcoming or past. `404` if there is no such group. |
| `PATCH /api/events/:group` | Change an event by hand. Body carries only the fields you are changing; `""` or `null` drops the override. |
| `POST /api/refresh` | Refresh now. `409` if one is already running. |
| `POST /api/archive` | Archive finished events now. |
| `POST /api/merge` | Body `{ groups: string[], parent?: string }`, at least two groups; `parent` is the group whose listing becomes the main one. |
| `POST /api/unmerge/:group` | Split a merged group. |
| `POST /api/events/:group/parent` | Body `{ id: number }`, one of the event's listings (`members[].id`), which becomes its main listing. |
| `POST /api/groups/:group` | Body `{ starred?: boolean, hidden?: boolean }`. |

#### Filtering the list

`GET /api/events` takes any combination of these. With none of them it returns
every upcoming event, which is what the web app wants and is about a megabyte.

| Parameter | Meaning |
|---|---|
| `archived` | `true` for past events, newest first. Default `false`. `1`/`0` and `yes`/`no` also work. |
| `q` | Free text across the title, description, venue and address. |
| `category` | One or more, comma-separated. Case-insensitive. |
| `locality` | Suburb or town, comma-separated. |
| `place` | The town an event rounds to, comma-separated. |
| `source` | Source name, comma-separated — `MIDNIGHT_SPEC`, `eventbrite`, `ical`… |
| `from`, `to` | Inclusive bounds on the start time. A plain `2026-09-25` covers that whole day; a full timestamp is taken exactly. |
| `starred`, `hidden`, `online` | `true` or `false`. |
| `minScore` | Lowest photo score to include, 0–100. |
| `limit`, `offset` | One page of the matches. `limit` is 1 or more. |

Repeat a value with a comma, not a repeated parameter: `?category=A,B`, not
`?category=A&category=B`. An unknown parameter is a `400` naming the ones it
knows.

`X-Total-Count` carries how many matched before `limit` and `offset` were
applied, so a caller paging through knows when to stop.

```bash
curl 'http://localhost:3001/api/events?place=Bathurst&from=2026-09-25&to=2026-09-27&minScore=60'
```

#### Editing an event by hand

Press **✎ Edit** in the top bar, open an event and change what is wrong. What
you type beats the listing, the flyer and the model alike, and survives every
refresh — the overrides live in their own columns, so nothing overwrites them
and clearing a field puts back whatever would otherwise have shown.

Editable: `title`, `startTime`, `venueName`, `address`, `category`, `priceText`,
`photoScore`, `imageUrl` and `description`. The picture is worth naming: a
listing's image is whatever the organiser posted, which for the Bathurst 1000 is
a series graphic advertising two rounds at two different circuits.

```bash
curl -X PATCH -H 'Content-Type: application/json' -H 'Authorization: Bearer <token>'   -d '{"venueName": "Mount Panorama", "imageUrl": null}'   http://localhost:3001/api/events/<group>
```

Each event reports which fields were changed this way in `edited`, and a hand
edit clears that field's entry in `enriched` — what you typed is not what a
model wrote.

#### Calling it from another site

A browser will not let a page served from one address read an API on another
unless the API says so. List the origins you want to allow in Settings → Access
→ Other sites, one per line — scheme and host, no path. `*` allows any. Empty,
the default, allows none.

```
https://dash.example.com
http://localhost:5173
```

What a listed origin gets is narrower than the list suggests, and deliberately:

- **Reads only.** Never a `POST`, `PUT` or `DELETE`, whatever is on the list.
  Without a password every write is open to anyone who can reach the port, and
  granting those across origins would let any page you happen to visit rewrite
  your settings.
- **Not `/api/settings` or `/api/auth/feed-token`**, which carry your API keys
  and the calendar secret.
- **No credentials.** The session cookie is `sameSite=lax` and is not sent
  across sites, so a listed origin sees exactly what a signed-out visitor sees.

`X-Total-Count` and `ETag` are exposed, so paging and conditional gets work
cross-origin too.

#### Polling it

Responses carry an `ETag`. Send it back as `If-None-Match` and an unchanged
list answers `304 Not Modified` with no body.

```bash
curl -H 'If-None-Match: W/"101864-XCTHabqighdqzKVFO42Fvry1gEU"' http://localhost:3001/api/events
```

#### What a model wrote

Every event carries an `enriched` object naming the fields you are reading a
model's answer for, so a generated sentence is never mistaken for the
organiser's own. `model` is the text pass, `flyer` the vision one; fields not
listed are as the source published them, and with the enrichment tasks off it
is always `{}`.

```json
{ "description": "model", "category": "model", "note": "flyer" }
```

Scraped values are never overwritten — see [Reading listings with a local
model](#reading-listings-with-a-local-model) for which fields a model may
replace and which it may only fill in when blank.

### Status

| Route | Meaning |
|---|---|
| `GET /api/status` | `{ sources, lastRefresh, refreshing, progress, density }`. |
| `GET /api/version` | `{ version, commit, builtAt, display }`. |
| `GET /api/topics` | The preset event topics. |
| `GET /api/geocode?q=` | Geocode a place name via OpenStreetMap. |
| `GET /api/photo` | Sun, moon and weather for the configured location. `?force=1` skips the cache. |
| `GET /api/flyer/:day/:name` | A stored flyer. Immutable, so it caches hard. |

### Tasks

| Route | Meaning |
|---|---|
| `GET /api/tasks` | `{ tasks, log, seq }` — schedules and state, plus console lines. `?since=<seq>` returns only newer lines. |
| `POST /api/tasks/:name/run` | Run now, ignoring schedule and enabled state. `409` if blocked. |
| `POST /api/tasks/:name/enable` | Body `{ enabled: boolean }`. |

Names: `events`, `archive`, `density`, `enrich`, `vision`, `flyers`, `densityDiscover`.

### Settings and auth

| Route | Meaning |
|---|---|
| `GET /api/settings` | All settings. **Gated.** API keys and the Facebook cookie come back as `""`; `secretsSet` says which are stored. |
| `PUT /api/settings` | Partial update, merged over the current settings. For a credential, `""` or omitted leaves the stored value alone — send `null` to clear it. |
| `GET /api/auth/status` | `{ required, authed, fromEnv }`. |
| `POST /api/auth/login` | Body `{ password }`. Sets the session cookie. |
| `POST /api/auth/logout` | Clears it. |
| `POST /api/auth/password` | Body `{ current, next }`. An empty `next` removes the password. |
| `GET /api/auth/feed-token` | The calendar feed token. **Gated.** |
| `POST /api/auth/feed-token` | Regenerate it, breaking existing subscriptions. |
| `GET /api/auth/token` | The API token, or `""` if there is none. **Gated.** |
| `POST /api/auth/token` | Create one, or replace the existing one. |
| `DELETE /api/auth/token` | Revoke it without making a new one. |

### Density

| Route | Meaning |
|---|---|
| `GET /api/density/status` | Enabled, running, interval, last run, areas, log. |
| `GET /api/density/areas` | Configured areas with venue counts. |
| `GET /api/density/:area` | Density grid as GeoJSON. `?hours=` (default 24), `?all=1`, `?hour=`, `?days=0,6`. |
| `GET /api/density/:area/venues` | Per-venue readings and shoot verdicts. |
| `GET /api/density/:area/history?venue=` | One venue's history. `?days=` default 14. |
| `POST /api/density/refresh` | Sample now. |
| `POST /api/density/discover` | Rebuild the venue list. |

### Local model

| Route | Meaning |
|---|---|
| `GET /api/llm/status` | Reachability, installed models, chosen model, backlog, available jobs. |
| `POST /api/llm/reset` | Forget every verdict. Scraped values untouched. |
| `POST /api/vision/reset` | Forget every flyer reading. Scraped values untouched. |

### Calendar

| Route | Meaning |
|---|---|
| `GET /api/calendar.ics` | Subscribable feed. `?starred=1`, `?category=`, `?days=`, `?token=`. |
| `GET /api/export.ics` | Same as a download; defaults to starred only. |

## Releasing

Versions come from the commits.
[release-please](https://github.com/googleapis/release-please) keeps a release
pull request open with the next version and changelog entry; merging it bumps
the manifests, writes [CHANGELOG.md](CHANGELOG.md) and tags.

Commit subjects follow
[Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Effect |
|---|---|
| `fix:` | patch — 0.2.0 → 0.2.1 |
| `feat:` | minor — 0.2.0 → 0.3.0 |
| `feat!:` or a `BREAKING CHANGE:` footer | minor while the major is 0, major after 1.0 (`bump-minor-pre-major`) |
| `docs:` `refactor:` `perf:` `build:` `ci:` | in the changelog, no bump |
| `chore:` `test:` `style:` | neither |

A commit fitting none of these releases nothing and appears nowhere. There is no
commit linter — if the release PR is missing something you expected, a subject is
why.

Each release publishes `:0.3.0` and `:0.3` alongside `:latest`. No floating `:0`
tag while the major is 0. Pin one in compose:

```yaml
image: ghcr.io/kapsikkum/event-scout:0.3
```

## Architecture

npm workspaces. `server/` is Express + TypeScript on SQLite via `node:sqlite`,
one adapter per source in `server/src/sources/`. `web/` is React + Vite. The dev
server proxies `/api` to the backend; the production server serves the built UI.

Past events are archived rather than deleted, which is what makes "where was
busy during last year's race" answerable. Starred events are never purged.

### Docker

Two containers: the app, and a Chromium it drives over the DevTools protocol for
the sources needing a real browser.

- Chromium runs in new-headless mode from `Dockerfile.chromium`, with
  `shm_size: 512mb` — the default 64 MB kills the renderer on any page worth
  scraping.
- Its CDP port is **not** published to the host. An open CDP port is remote code
  execution for anything that can reach it; the app reaches it over the compose
  network.
- `BROWSER_CDP_URL` set means "attach to that browser", unset means "start one
  locally", which is what happens outside Docker.
- The user agent and anti-detection settings are applied per page over the
  protocol and kept consistent with the client hints sent alongside — see
  `server/src/useragent.ts`.

### Tests

```bash
npm test --workspace server
```

The tests are run by `tsx`, which strips types without checking them, and the
build config covers `src` only — so typecheck them separately:

```bash
npx tsc --noEmit -p server/tsconfig.test.json
```
