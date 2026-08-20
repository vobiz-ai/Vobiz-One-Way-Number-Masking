# Vobiz — One-Way Number Masking

**Give every person you want to protect their own dedicated [Vobiz](https://vobiz.ai) masking number that forwards to them, hiding both the caller and the destination — the simplest masking setup, where *anyone* can dial in from *any* phone.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776ab.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)](https://fastapi.tiangolo.com/)
[![Docs](https://img.shields.io/badge/Docs-docs.vobiz.ai-1f8b4c.svg)](https://docs.vobiz.ai)

> This is the **one-way (destination-based)** flavour of Vobiz number masking, one
> of four reference implementations built and maintained by the Vobiz team. See
> [Choosing a masking strategy](#choosing-a-masking-strategy) to compare all four
> and pick the right one.

---

## Overview

Number masking lets two people speak on a real phone call without either of them
learning the other's phone number. A platform-owned number — a DID — sits in the
middle. Callers dial the masking number, and the platform places a second call to
the real destination and bridges the two legs together, presenting the masking
number as the caller ID so the real numbers never travel to the handsets.

This repository implements the simplest of the four masking flavours. Each
destination is given its own dedicated masking number, one-to-one, and the
destination is resolved from **the dialled number alone**. The caller's number is
read from the webhook and then deliberately ignored, which means anyone can dial
in from any phone — no prior registration, no session, no PIN. Behaviourally it
is call forwarding with caller-ID masking bolted on.

The moving parts are small on purpose. Vobiz owns the DIDs, terminates the
inbound call and performs the bridging. A FastAPI backend of roughly a hundred
lines holds a `masking number -> destination` dictionary and answers one webhook
with a short XML document. There is no database and no per-call state, so every
request is independent and idempotent, and the service scales horizontally
without any shared store.

It is written for a developer evaluating Vobiz who wants a masking flow running
end to end in an afternoon. By the end you will have a Vobiz Application created
over the REST API, your masking DIDs attached to it, a local server exposed over
an HTTPS tunnel, and a real call bridged through it. The offline test suite lets
you verify the routing logic without spending a call.

---

## Choosing a masking strategy

Four sibling repositories implement the same idea with different trade-offs. They
share the same `vobiz_xml.py` helpers and the same `setup_live.py` shape, so
moving between them is cheap. **This repository is the highlighted row.**

| Strategy | DIDs required | Who may call | State needed | Best for |
|----------|---------------|--------------|--------------|----------|
| **One-way (this repo)** | **One per destination** | **Anyone, from any phone** | **None — stateless lookup** | **A small, fixed set of protected people you want reachable by the general public** |
| [Two-way (client-hosted)](https://github.com/vobiz-ai/Vobiz-Two-Way-Number-Masking) | Two per pairing (one per direction) | Only the two registered real numbers | None — static table | Long-lived agent ↔ customer relationships where both sides must initiate |
| [Session-based two-way](https://github.com/vobiz-ai/Vobiz-Session-Based-Number-Masking) | A pool sized to peak concurrent conversations | Only the two numbers bound to the live session | Session store with a TTL | High volume, short-lived jobs — deliveries, rides, viewings |
| [PIN-based (single DID)](https://github.com/vobiz-ai/Vobiz-PIN-Based-Number-Masking) | Exactly one, for everybody | Anyone who knows a valid PIN, optionally allow-listed | None — PIN table | Many destinations reachable through one advertised number |

A quick way to choose: if the number **is** the address, use one-way. If the
*pair* is the address, use two-way. If the *job* is the address, use sessions. If
the *PIN* is the address, use PIN-based.

### Pros and cons of one-way masking

**Pros**
- Most flexible for callers — any source number works, registered or not.
- Simplest to build and debug — no sessions, no PIN step, no caller checks.
- Easy mental model — one number per person, like a forwarding number.
- Stateless and idempotent, so retries and horizontal scaling are free.

**Cons**
- Uses the most numbers — one DID per destination, with no reuse.
- No caller restriction by default; anyone holding the masking number gets through.

---

## What you can build with it

- **Field agent and delivery contact numbers.** Print a per-agent masking number
  on the delivery slip. Customers call it from whatever phone is to hand, and the
  agent's personal mobile is never printed anywhere.
- **Marketplace seller contact.** Each listing shows the seller's masking number.
  Buyers ring it directly with no account or app install, and the seller's real
  number stays private even after the listing closes.
- **Clinic and practitioner call-back lines.** Give each doctor a masking number
  for patient call-backs so the practice, not the practitioner's handset, is the
  published point of contact.
- **Property viewing lines.** One masking number per agent on the listing board;
  anyone walking past can call without the agent's mobile going on a public
  website.
- **Support escalation numbers.** Publish a masking number per on-call engineer
  that you can re-point to a different destination by editing one mapping row.
- **Vanity or campaign forwarding with privacy.** Point a campaign number at a
  real desk phone; the desk phone sees the campaign number as caller ID, so its
  own number is never disclosed downstream.

---

## How it works

A call has two legs. The **A-leg** is the inbound call from whoever dialled the
masking number. The **B-leg** is the outbound call Vobiz places to the real
destination. Vobiz joins them and audio flows end to end, but neither handset
ever sees the other's number, because the only number presented on the B-leg is
the masking DID.

The routing decision happens once, at answer time. Vobiz POSTs the call details
to your `answer_url`; your backend does a single dictionary lookup on `To` and
returns a `<Dial>` element naming the destination and setting `callerId` to the
masking number that was dialled.

```
any caller ──dial M1──► Vobiz ──POST /answer {To=M1}──► your backend
                                                        └─ look up M1 -> destination
any caller ◄══ bridged ══ Vobiz ◄── <Dial callerId=M1><Number>destination</> ──┘
                           └─ call destination AS M1 ─► destination rings (sees M1)
```

The caller's number (`From`) is **ignored**, so registered *and* non-registered
callers work. The destination only ever sees the masking number.

> **Numbers needed: one per destination** — the masking number *is* the address.
> This is the most flexible setup for callers but the most number-hungry.

Number matching is deliberately forgiving. `mappings._norm()` strips everything
that is not a digit and keeps the **last ten digits**, so `919000000001`,
`09000000001`, `9000000001` and a spaced or punctuated variant of any of them all
resolve to the same mapping row. Mapping
keys are pre-normalised at import time, so lookups cost nothing at call time.

If the dialled number has no mapping row, the backend answers with a spoken
message and a `<Hangup reason="unknown_number"/>` rather than failing silently,
so a misconfigured DID is audible rather than mysterious.

---

## Architecture

| File | Responsibility |
|------|----------------|
| `app.py` | FastAPI application. `POST /answer` is the webhook Vobiz calls on every inbound call; `GET /health` is a liveness probe returning `{"status": "ok", "strategy": "one-way"}`. |
| `mappings.py` | The routing brain. Parses `ONE_WAY_MAPPINGS` from the environment into a `masking -> destination` dict, pre-normalises the keys, and exposes `resolve(masking_number)`. |
| `vobiz_xml.py` | Builders that emit Vobiz XML strings — `response()`, `dial()`, `speak()`, `hangup()`, `gather()` — with attribute quoting and text escaping handled via `xml.sax.saxutils`. |
| `setup_live.py` | One-time live provisioning. Creates a Vobiz Application pointing at `PUBLIC_BASE_URL/answer` and attaches it to every masking number in `ONE_WAY_MAPPINGS`. |
| `test_flows.py` | Offline tests driving the app through `fastapi.testclient.TestClient` — no calls, no credentials, no network. |
| `.env.example` | Template for the four environment variables the code reads. Copy to `.env`, which is gitignored. |
| `GUIDE.md` | A long, beginner-friendly walkthrough of the same flow, including wire-level message examples and a glossary. |

### Where state lives

| Concern | Owner |
|---------|-------|
| Phone numbers (DIDs) | Vobiz |
| `answer_url` routing (the Application object) | Vobiz |
| `masking -> destination` mapping | **Your backend** (`mappings.py`, loaded from `.env`) |
| Call bridging and media | Vobiz |
| Per-call state or sessions | **None** — one-way needs no session at all |

Because the backend keeps no state, `POST /answer` is safe to retry and safe to
run behind a load balancer with any number of replicas. The whole system's
durable state is the mapping table, which today is an environment variable.

---

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| A Vobiz account | Sign up at [vobiz.ai](https://vobiz.ai). You need your Auth ID and Auth Token from the [console](https://console.vobiz.ai). |
| One Vobiz DID per destination | Voice-enabled numbers on your account. Two DIDs are enough to try the flow with two destinations. |
| A real phone to receive the call | The destination number must be reachable; it rings for real when you test live. |
| Python 3.9 or newer | Every module uses `from __future__ import annotations`, so PEP 604 (`str \| None`) syntax is fine on 3.9. Developed against 3.11. |
| An HTTPS tunnel | [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) or [ngrok](https://ngrok.com/), so Vobiz can reach a locally running server. Vobiz needs a publicly resolvable HTTPS URL. |
| `curl` (optional) | For poking the webhook by hand. |

You do **not** need a database, a message queue, or any cloud account beyond
Vobiz to run this example.

---

## Setup

1. **Clone the repository and enter it.**

   ```bash
   git clone https://github.com/vobiz-ai/Vobiz-One-Way-Number-Masking.git
   cd Vobiz-One-Way-Number-Masking
   ```

2. **Create a virtual environment and install the dependencies.**

   ```bash
   python -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Install `httpx` if you intend to run the test suite.** `TestClient` needs
   it and it is not listed in `requirements.txt`.

   ```bash
   pip install httpx
   ```

4. **Create your `.env`.**

   ```bash
   cp .env.example .env
   ```

   Fill in `VOBIZ_AUTH_ID` and `VOBIZ_AUTH_TOKEN`, then replace the
   `ONE_WAY_MAPPINGS` pairs with your own DIDs and destinations. Every variable
   is documented under [Configuration](#configuration).

5. **Confirm the routing logic before touching your live account.**

   ```bash
   pytest -q
   ```

6. **Start the server.**

   ```bash
   uvicorn app:app --reload --port 8003
   ```

7. **Expose it over HTTPS.** In a second terminal:

   ```bash
   cloudflared tunnel --url http://127.0.0.1:8003
   ```

   Copy the printed `https://….trycloudflare.com` URL into `.env` as
   `PUBLIC_BASE_URL`.

8. **Provision your live Vobiz account.** This creates an Application and
   attaches it to your DIDs, so run it deliberately:

   ```bash
   ./.venv/bin/python setup_live.py
   ```

9. **Place a real call.** Dial one of your masking numbers from any phone. The
   mapped destination rings and sees the masking number as the caller ID.

> A `trycloudflare.com` hostname is ephemeral. If the tunnel restarts and the URL
> changes, update `PUBLIC_BASE_URL` and re-run `setup_live.py`, or point the
> Application at a stable domain you control.

---

## Configuration

Everything is read from the environment. `python-dotenv` loads a local `.env`
automatically at import time, and `.env` is gitignored. No phone number or
credential is hardcoded in source.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VOBIZ_AUTH_ID` | Yes, for `setup_live.py` | none | Your Vobiz Auth ID, sent as the `X-Auth-ID` header and used in the account path of every REST call. `setup_live.py` reads it with `os.environ[...]` and raises `KeyError` if it is absent. Not read by `app.py`. |
| `VOBIZ_AUTH_TOKEN` | Yes, for `setup_live.py` | none | Your Vobiz Auth Token, sent as the `X-Auth-Token` header. Also mandatory in `setup_live.py`. Not read by `app.py`. |
| `VOBIZ_API_BASE` | No | `https://api.vobiz.ai/api/v1` | Base URL for the Vobiz REST API. Override only to target a different environment. |
| `PUBLIC_BASE_URL` | Yes, for `setup_live.py` | none | The public HTTPS origin of *this* backend. `setup_live.py` strips any trailing slash and registers `<PUBLIC_BASE_URL>/answer` as the Application's `answer_url` and `hangup_url`. Not read by `app.py`. |
| `ONE_WAY_MAPPINGS` | Yes in practice | `919000000001:919876511111,919000000002:919876522222` | The routing table: comma-separated `masking:destination` pairs in E.164 without a leading `+`. `mappings.py` splits on `,` then on the first `:`, trims whitespace, and skips any fragment without a colon. `setup_live.py` takes the **keys** of this list as the DIDs to attach. |
| `APP_NAME` | No | `vobiz_one_way_number_masking` | Name given to the Vobiz Application created by `setup_live.py`. Useful when you provision more than one environment against the same account. |

Notes on the defaults: the placeholder values let `uvicorn` start and `pytest`
pass with no `.env` at all, which is what makes the offline test loop possible.
They are not routable numbers — replace them before going live.

---

## Running it

Start the webhook server:

```bash
uvicorn app:app --reload --port 8003
```

You should see uvicorn bind to `127.0.0.1:8003`. Confirm it is alive:

```bash
curl -s localhost:8003/health
# {"status":"ok","strategy":"one-way"}
```

Simulate exactly what Vobiz POSTs when someone dials a masking number:

```bash
curl -s -X POST localhost:8003/answer -d "From=910000000000" -d "To=919000000001"
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response><Dial callerId="919000000001" timeout="30"><Number>919876511111</Number></Dial></Response>
```

Note that `From` is a number nothing knows about, and the call is still accepted
— that is the defining behaviour of one-way masking. Now try a number with no
mapping row:

```bash
curl -s -X POST localhost:8003/answer -d "From=910000000000" -d "To=910000000099"
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response><Speak>This masking number is not in service.</Speak><Hangup reason="unknown_number"/></Response>
```

Run the offline suite, which asserts that two different unregistered callers both
reach the mapped destination and that unknown numbers are rejected:

```bash
pytest -q
# 2 passed
```

When you run `setup_live.py`, expect output of this shape — a `201` from the
create call, an `app_id`, then one attach line per masking number:

```
[*] Creating application 'vobiz_one_way_number_masking' -> answer_url=https://….trycloudflare.com/answer
    CREATE -> 201 {"app_id": …}
[*] app_id = …
    ATTACH 919000000001 -> 200 …
    ATTACH 919000000002 -> 200 …
```

On a live call you will hear ringing while Vobiz places the B-leg, then the two
legs are bridged. The destination handset displays the masking number.

---

## Reference

### HTTP surface of this backend

| Method | Path | Called by | Input | Response |
|--------|------|-----------|-------|----------|
| `POST` | `/answer` | Vobiz, on every inbound call to an attached DID | Form fields `From`, `To` (both required), plus optional `CallUUID`, `Direction`, `CallStatus` | `application/xml` — a `<Response>` containing either `<Dial>` or `<Speak>` + `<Hangup>` |
| `GET` | `/health` | You, or your monitoring | none | `{"status": "ok", "strategy": "one-way"}` |

`From` and `To` are declared with `Form(...)`, so a request missing either one
gets a `422` from FastAPI rather than reaching the handler.

### Vobiz XML elements used

| Element | Attributes used here | Purpose |
|---------|----------------------|---------|
| [`<Response>`](https://docs.vobiz.ai/xml/overview/how-it-works) | — | Root element of every reply. |
| [`<Dial>`](https://docs.vobiz.ai/xml/dial) | `callerId`, `timeout` | Places the B-leg and bridges it to the A-leg. `callerId` is set to the dialled masking number, which is what makes the destination see the mask instead of the caller. `timeout` is 30 seconds. |
| `<Number>` | — | Nested inside `<Dial>`; the real destination to ring. |
| [`<Speak>`](https://docs.vobiz.ai/xml/speak) | — | Reads the rejection message to the caller. |
| [`<Hangup>`](https://docs.vobiz.ai/xml/hangup) | `reason` | Ends the call. This example uses `reason="unknown_number"`. |

`vobiz_xml.py` also ships a [`<Gather>`](https://docs.vobiz.ai/xml/gather)
builder supporting `action`, `method`, `inputType`, `numDigits`, `finishOnKey`,
`executionTimeout` and `language`. One-way masking does not use it — it is there
because the four masking examples share the same helper module.

### Vobiz REST calls made by `setup_live.py`

Both requests carry the headers `X-Auth-ID`, `X-Auth-Token` and
`Content-Type: application/json`, with a 20-second timeout.

| Call | Request | Body |
|------|---------|------|
| [Create Application](https://docs.vobiz.ai/applications) | `POST {VOBIZ_API_BASE}/Account/{auth_id}/Application/` | `app_name`, `answer_url`, `answer_method: POST`, `hangup_url`, `hangup_method: POST` |
| [Attach number](https://docs.vobiz.ai/applications) | `POST {VOBIZ_API_BASE}/Account/{auth_id}/numbers/{%2BDID}/application` | `{"application_id": …}` |

The DID in the attach path is URL-encoded with its `+` prefix — `919000000001`
becomes `%2B919000000001`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Caller hears "This masking number is not in service." | `resolve()` returned `None`: the dialled number has no row in `ONE_WAY_MAPPINGS`, or the pair was malformed and silently skipped because it contained no `:`. | Add the `masking:destination` pair, check for a stray space or a missing colon, and restart the server — `ONE_WAY_MAPPINGS` is parsed once at import time. |
| `pytest` aborts with `RuntimeError: The starlette.testclient module requires the httpx package to be installed.` | `requirements.txt` does not list `httpx`, which `fastapi.testclient.TestClient` needs. | `pip install httpx`, then re-run `pytest -q`. |
| `POST /answer` returns `422 Unprocessable Entity`. | `From` or `To` was absent from the form body, or `python-multipart` is not installed so FastAPI cannot parse `application/x-www-form-urlencoded`. | Send both fields, and confirm `pip install -r requirements.txt` completed — `python-multipart` is pinned there. |
| `setup_live.py` exits immediately with `KeyError: 'VOBIZ_AUTH_ID'`. | `load_dotenv()` reads `.env` relative to the working directory and found nothing, or the variable is missing from the file. | Run the script from the repository root and confirm `.env` exists with all three mandatory variables. |
| `CREATE -> 401` (or any non-`200`/`201`) and the script returns exit code 1. | Wrong Auth ID or Auth Token, or `VOBIZ_API_BASE` points somewhere unexpected. | Re-copy both credentials from the console; leave `VOBIZ_API_BASE` at its default unless you were told otherwise. |
| `ATTACH … -> 404`. | The number is not on your account, or it was written with a `+`, spaces, or no country code — `setup_live.py` prepends the `+` itself. | Use bare E.164 digits with country code and no `+` in `ONE_WAY_MAPPINGS`, and confirm the DID is listed on your account. |
| Vobiz reports the answer URL is unreachable, or calls simply hang up. | The tunnel restarted and issued a new hostname, so the Application's `answer_url` points at a dead origin. | Update `PUBLIC_BASE_URL` and re-run `setup_live.py`, or move to a stable HTTPS domain. |
| The destination sees the caller's real number instead of the mask. | `callerId` was not the masking DID, or the DID used as `callerId` is not owned by your account. | `app.py` passes `caller_id=To`; keep it that way and verify the number is on your Vobiz account. |
| A call from a phone with an unusual dial format is still routed correctly, and you expected a rejection. | `_norm()` compares only the **last ten digits**, so country code and formatting differences are absorbed by design. | Nothing to fix. If you need exact matching, tighten `_norm()` in `mappings.py`. |

---

## Security notes

- **The mapping is the sensitive asset.** `ONE_WAY_MAPPINGS` contains every real
  destination number you are protecting. Keep it in a secret manager rather than
  a checked-in file or a container image layer, and keep `.env` gitignored — it
  already is.
- **If the mapping leaks, masking stops protecting anyone in it.** An attacker
  who reads it learns the real number behind each mask, which is exactly the PII
  the system exists to hide. Treat it as a personal-data breach: retire the
  affected masking DIDs, issue new ones, re-point the table, and notify the
  people whose numbers were exposed under whatever regime applies to you.
- **`/answer` is unauthenticated in this example.** Anyone who discovers the
  tunnel URL can POST to it. The rejection message also acts as an oracle: it
  reveals which masking numbers are in service. Before running this anywhere real,
  restrict the endpoint — an IP allow-list for Vobiz's egress, a shared secret in
  the path, mutual TLS, or a signature check — and serve it over HTTPS only.
- **The masking number is a bearer credential.** One-way masking accepts every
  caller by design, so handing someone the number *is* granting them access to
  the destination. Rotate a masking number when it ends up somewhere public, and
  consider a per-number caller allow-list if that model does not fit.
- **Minimise what you retain.** This example logs nothing about calls. If you add
  logging, avoid writing `From` and the resolved destination in clear text —
  store a hash or a masked form, keep `CallUUID` for correlation, and set a
  retention window rather than keeping call metadata indefinitely.
- **Real numbers travel in the XML response.** The `<Dial>` body carries the
  destination in the clear, so the tunnel or load balancer terminating TLS is
  inside your trust boundary. Do not proxy the webhook through a third party you
  would not trust with the mapping table itself.
- **Credentials in `setup_live.py` are account-wide.** The Auth Token can create
  Applications and re-point numbers. Scope, store and rotate it accordingly, and
  never paste live values into an issue or a pull request.

---

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] Move the mapping out of `ONE_WAY_MAPPINGS` into a datastore, so rows can be
      added or re-pointed without an environment change and a process restart.
- [ ] Add an authenticated admin API and CLI for creating, editing and removing
      `masking -> destination` rows at runtime.
- [ ] Track DID inventory: record which numbers are allocated, release a number
      when a destination is retired, and stop the same DID being mapped twice.
- [ ] Authenticate the inbound webhook so `/answer` accepts requests only from
      Vobiz, and add per-masking-number rate limiting to blunt nuisance dialling.
- [ ] Emit structured call records and metrics — masked-call volume per DID,
      bridge success rate, unknown-number hits — behind a `/metrics` endpoint.
- [ ] Broaden `test_flows.py` beyond the two existing cases to cover
      normalisation edge cases, malformed `ONE_WAY_MAPPINGS` entries and empty
      configuration, and run it in CI on every push.
- [ ] Pin the test dependencies (`httpx`) in `requirements.txt` so a fresh clone
      can run `pytest` without an extra install step.

---

## Contributing

Issues and pull requests are welcome — bug reports, corrections to the docs, and
additional test coverage all help.

Before opening a pull request:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt httpx
pytest -q
```

Please keep changes grounded in the Vobiz XML and REST behaviour documented at
[docs.vobiz.ai](https://docs.vobiz.ai), keep real phone numbers and credentials
out of commits, and describe how you verified a change — offline tests, a live
call, or both.

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
