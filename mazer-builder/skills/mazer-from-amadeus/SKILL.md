---
name: mazer-from-amadeus
description: Find Amadeus Self-Service API calls in a codebase and plan or make the move to the Mazer API for the ones it covers. Use when someone mentions Amadeus Self-Service, the amadeus client library for Node or Python, amadeus4dev, or replacing Amadeus after its portal closed in July 2026.
---

# Moving off Amadeus Self-Service

Amadeus closed its Self-Service portal on 17 July 2026. The Mazer API takes over a few of its calls and none of its search, pricing or booking. Say that plainly; never move a call it doesn't cover.

## 1. Find the calls

Search for `amadeus` (it also finds the Amadeus API hosts) and these client methods, and list each file and line:

`flightOffersSearch`, `flightOffers` pricing, `flightOrders`, `seatmaps`, `hotelOffersSearch`, `hotelOrders`, the flight schedule (On Demand Flight Status), `flightDelay` predictions, `locations` reference data, `activities`, `hotelSentiments`, `transferOffers`.

## 2. Sort them, and show the list before changing anything

| Call | Moves to |
| --- | --- |
| On Demand Flight Status (flight schedule) | `POST /v1/trips`: watch the flight once, receive events. Remove the polling |
| `flightDelay` predictions | `POST /v1/trips` in part: reported delays, no prediction. Ask whether that is enough |
| Showing a booked flight or hotel | `booking_documents`: e-ticket or voucher PDF, Wallet pass |
| Points of interest or activities shown as content | `audio_guide` or `reel_to_trip`, only if the feature is content and not a searchable list |
| Anything that searches, prices, books, rates or predicts | Not covered. Leave it, and say a booking or data API is needed |

## 3. Move one, in test mode

Use the mazer-api skill for the call and mazer-webhooks for events. Keep the old interface your app calls; replace what is behind it. Turn "ask for the status now" into "read the latest event we stored", and store each event as it arrives. Open a simulated trip with a test key and watch a gate change, a delay, take-off and landing arrive before touching live.

Remove the Amadeus client id, secret and client library once nothing uses them.

More: the Moving from Amadeus page in the Mazer API docs.
