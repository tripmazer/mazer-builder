# Mazer jobs

These are the jobs this plugin covers. Shapes can grow. `GET /v1/openapi.json` is the authority, and each job has its own page in the Mazer API docs.

| Kind | Send | Get |
| --- | --- | --- |
| `watch_trip` (`POST /v1/trips`) | `flights: [{ number, date }]`, or `text`, `email` or `pdf` of an itinerary; optional `traveller`, `reference` | A trip, then events: `flight.delayed`, `flight.gate_changed`, `flight.cancelled`, `flight.diverted`, `flight.departed`, `flight.landed`, `trip.options`, `trip.completed` |
| `reel_to_trip` (`POST /v1/reels`) | `url` of an Instagram reel, TikTok or YouTube video | `destination`, `places[]` with coordinates and where in the video each appears |
| `trip_story` | `destination`, `days[]`; optional `photos`, `notes`, `length`, `language` | `title`, `days[]`, `markdown` |
| `booking_documents` | `kind: "flight" or "hotel"`, `booking`; optional `wallet` | `pdf` with its `url`, `wallet` with its `save_url` |
| `weather_plan_b` | `city` or `lat` and `lng`, `date`, `stops[]` | `risk`, `changes[]`, `forecast[]` |
| `airport_brief` | `airport`, optional `cards[]`, `terminal`, `direction` (departures or arrivals), `flight_type` (domestic or international) | `lounges[]` with a verdict each, terminals, notes |
| `route_india` | `from`, `to`, `date`; optional `adults` | `picks` (fastest, cheapest, overnight), `flights`, `trains`, `buses` |
| `check_on_me` (`POST /v1/checkins`) | `traveller`, `contacts[]`, `minutes` or `due_at` | Opt-in links, then `checkin.due`, `checkin.alert`, `checkin.fine`, `checkin.all_clear` |

Rules people miss:

- `check_on_me` messages only people who open their own link. Show each person theirs.
