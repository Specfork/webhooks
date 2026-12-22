# Webhooks

**Status:** Draft · **Prefix:** HOOK

## Purpose

Send signed HTTP callbacks for events an app defines, reliably and safely.

## Data model

| Entity | Field | Type | Required | Limits |
|---|---|---|---|---|
| Subscription | id, url, events, active, secret, scope | id, url, list, bool, bytes, ref | yes | url `https`, ≤ 2,000 chars, `(scope, url)` unique; events names or patterns, 1–100; active default true; secret ≥ 256 random bits, encrypted at rest |
| Subscription | template, description, filters, previous_secret, previous_secret_until | text, text, map, bytes, time | no | template ≤ 10,000 chars; description ≤ 200 chars; previous secret kept 24 h after a rotation |
| Delivery | id, subscription, event, body, created_at, send_at, state | id, id, text, json, time, time, enum | yes | body ≤ 256 KB; state `pending`, `delivered`, `failed`, `cancelled`; at most 6 attempts |
| Attempt | delivery, number, status_code, duration_ms, error, at | id, int, int, int, text, time | yes | number 1–6; error empty on success; kept 30 days |

## Requirements

| ID | Requirement | Verified by |
|---|---|---|
| HOOK-1 | Subscription: `{id, url, events [names defined by the requiring spec], active (default true), secret (generated, ≥ 256 bits, shown once, stored encrypted because signing needs it), scope (owner set by the requiring spec), template?, description? (≤ 200 chars), filters? (fields the requiring spec defines)}`. `(scope, url)` unique. | given a subscription for `https://a.test/h` in scope S, when a second one with the same url is saved in S, then the answer is `taken` |
| HOOK-2 | URL check on save and before each send: `https` only; host must not resolve to loopback, private, link-local, unique-local or metadata addresses, in IPv4, IPv6 or IPv4-mapped form. The request is made to the address that passed the check, with no second lookup. Refused → `url_not_allowed`. | given url `https://169.254.169.254/x`, when saved, then the answer is `url_not_allowed`; given a host that answers a public address at save and `10.0.0.5` at send, when an event fires, then no request is made and the attempt is logged `url_not_allowed` |
| HOOK-3 | Delivery: `POST`, JSON body `{id (delivery id), event, created_at, data}`, headers `Webhook-Id`, `Webhook-Timestamp` (unix s, the time of this attempt), `Webhook-Signature: v1,<base64 HMAC-SHA256(secret, id + "." + timestamp + "." + body)>`, computed again for every attempt. The receiver documentation tells receivers to refuse timestamps more than 5 minutes old. | given secret `s`, delivery id `d1`, timestamp `1700000000` and body `{}`, when the receiver computes base64 HMAC-SHA256 of `d1.1700000000.{}` with `s`, then it equals the value after `v1,` in `Webhook-Signature` |
| HOOK-4 | Redirects not followed; timeout 10 s; any non-2xx or timeout is a failure. | given a receiver answering 302, when an event fires, then the redirect is not followed and the attempt is a failure |
| HOOK-5 | Retries with backoff: 30 s, 2 min, 10 min, 1 h, 6 h (6 attempts total); same delivery `id` on every attempt. | given a receiver answering 500 then 200, when an event fires, then two requests arrive 30 s apart with the same `Webhook-Id` and different `Webhook-Timestamp` |
| HOOK-6 | Each attempt logged `{delivery id, attempt, status code, duration, error?}`, kept 30 days, visible to the subscription owner; failed deliveries can be resent. | given one failed and one successful attempt, when the owner opens the log, then it shows 2 attempts with status 500 and 200; when 31 days have passed, then both are gone |
| HOOK-7 | A subscription failing every delivery for 5 consecutive days is set inactive and its owner notified. | given a subscription whose every delivery failed for 5 days, when the next check runs, then `active` is false and the owner has one notice |
| HOOK-8 | Optional `template` renders the body from `data` with a logic-less template language (Mustache); result must be valid JSON, else save is refused. | given template `{"a": {{x}}` (unclosed brace), when saved, then the answer is `template_invalid` |
| HOOK-9 | "Send test" posts a sample of a chosen event, returns the receiver's status, and is subject to HOOK-2. | given a receiver answering 204, when "Send test" is used for event `booking.created`, then the answer shows status 204 |
| HOOK-10 | Events are sent at least once and in no guaranteed order; receivers dedupe by `id`, and the receiver documentation says so. | given a receiver that got delivery `d1` twice, when it keeps the ids it has seen, then it can drop the second; the receiver documentation says so |
| HOOK-11 | Time-based events (e.g. "starts in") are stored as scheduled deliveries and cancelled when the requiring spec says so. | given a scheduled "starts in 1 h" delivery for a booking, when the booking is cancelled, then nothing is sent at that time |
| HOOK-12 | Event patterns: `prefix.*` matches every event starting with `prefix.`, `*` matches all; events added later are included. | given a subscription to `booking.*`, when a later-added event `booking.moved` fires, then it is delivered |
| HOOK-13 | `filters` limit deliveries to events whose data match every given field (e.g. `inbox_ids`); unknown filter fields → save refused. | given filter `inbox_ids: [1]`, when an event for inbox 2 fires, then nothing is sent; given filter field `colour`, when saved, then `filter_unknown` |
| HOOK-14 | Sends per subscription are limited to 10 at once and 100 per second; excess is queued, never dropped. | given 500 events for one subscription in 1 s, when the receiver counts, then it never sees more than 10 open requests or 100 in any second, and all 500 arrive |
| HOOK-15 | An event whose data lacks a field a subscription filters on is not sent to that subscription. | given filter `inbox_ids: [1]`, when a contact event without `inbox_ids` fires, then nothing is sent |
| HOOK-16 | A secret can be replaced without dropping a single delivery. "Rotate secret" shows a new secret once; for the next 24 hours every delivery carries two signatures in `Webhook-Signature`, separated by a space, the new secret's first; after that only the new one. | given a rotation 1 hour ago, when an event fires, then `Webhook-Signature` holds two `v1,` values and the first verifies with the new secret |

## Examples

- url `https://169.254.169.254/x` → `url_not_allowed`
- host public at save, `10.0.0.5` at send → no request, attempt logged `url_not_allowed`
- id `d1`, timestamp `1700000000`, body `{}` → signed content `d1.1700000000.{}`
- receiver 500 then 200 → 2 requests, 30 s apart, same `Webhook-Id`
- attempts after a failure → +30 s, +2 min, +10 min, +1 h, +6 h, then `failed`
- rotation 1 h ago → two signatures, new secret first

## Out of scope

- Zapier/Make-specific payloads, per-event custom headers.

## Decisions

- Signature scheme follows Standard Webhooks (id + timestamp in the signed content blocks replays); the source signed only the body.
- Non-2xx counts as failure and is retried; the source retried only network errors.
- 0.4: the request goes to the address that was checked (HOOK-2). Checking a name and then connecting by name lets a host answer a public address for the check and a private one for the request.
- 0.4: the timestamp and signature are per attempt (HOOK-3). With the first attempt's timestamp, a receiver that refuses old timestamps would refuse every retry after 5 minutes.
- 0.4: secret rotation with a 24-hour overlap (HOOK-16), as Standard Webhooks allows several signatures in one header.
- The area has 16 rows, one over the cheap-buildable limit (FMT-13); splitting would change IDs that other specs cite.
