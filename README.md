# Reception Automation — AI WhatsApp Receptionist for Hotels

An AI-powered virtual receptionist that handles guest conversations over WhatsApp end-to-end:
answering questions, checking room availability, creating/modifying/cancelling reservations,
and escalating to a human when needed — built entirely in **n8n** with an **AI Agent**
(OpenAI GPT-4o), **Evolution API** (WhatsApp gateway), **Google Sheets** (source of truth for
guests, reservations and room inventory) and **Google Calendar** (visual reservation record).

This repository documents the workflow as a **case study**: the architecture, the design
decisions, and a full guide to replicate the setup on your own n8n instance.

> This workflow started life as a dental-clinic WhatsApp receptionist and was adapted into a
> hotel front-desk automation, keeping the same battle-tested conversational pipeline
> (webhook → filtering → guardrails → AI agent with tools → guardrails → reply) and swapping
> only the domain logic (rooms/reservations instead of appointments).

---

## Table of Contents

- [Problem](#problem)
- [Solution](#solution)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Data Model](#data-model)
- [Agent Design](#agent-design)
- [Results](#results)
- [How to Replicate](#how-to-replicate)
  - [1. Deploy Evolution API](#1-deploy-evolution-api)
  - [2. Prepare the Google Sheet](#2-prepare-the-google-sheet)
  - [3. Import the workflow into n8n](#3-import-the-workflow-into-n8n)
  - [4. Configure credentials](#4-configure-credentials)
  - [5. Fill in the hotel's real information](#5-fill-in-the-hotels-real-information)
  - [6. Connect WhatsApp and go live](#6-connect-whatsapp-and-go-live)
- [Known Limitations / Next Steps](#known-limitations--next-steps)

---

## Problem

Small and mid-size hotels handle a large share of guest communication over WhatsApp — booking
questions, availability checks, check-in/check-out details, special requests — but answering
these manually 24/7 doesn't scale, and a missed message often means a lost booking. Most
existing chatbot tools are either too rigid (decision-tree bots that break outside the happy
path) or too disconnected from the hotel's actual operational data (they can't check real room
availability or actually create a reservation).

## Solution

An AI Agent ("Sofía") that behaves like a real front-desk receptionist:

- Understands free-form messages (and voice notes, via Whisper transcription) instead of
  rigid button menus.
- Always checks **real room availability** before promising a reservation — it never
  hallucinates open dates.
- Handles the full reservation lifecycle: create, modify, cancel, and status lookup.
- Escalates to a human by email for complaints, special requests, and anything outside its
  authority.
- Keeps a running memory of the conversation per guest phone number, so it doesn't
  re-ask questions mid-conversation.
- Runs safety guardrails on both the incoming message (NSFW filtering) and its own reply
  (PII/secret/URL sanitization) before anything reaches the guest.

## Architecture

```mermaid
flowchart TD
    WA["Guest's WhatsApp message"] --> WH["Webhook (Evolution API)"]
    WH --> FILTER{"Private chat?\n(not a group)"}
    FILTER -- "group, ignored" --> END1(["no action"])
    FILTER -- "private" --> TYPE{"Message type?"}
    TYPE -- "audio" --> MEDIA["Get Media (base64)"] --> WHISPER["Transcribe with Whisper"] --> PREP
    TYPE -- "text" --> PREP["Prepare Data\n(extract phone, name, message)"]
    PREP --> GUARD1{"Input Guardrails\n(NSFW filter)"}
    GUARD1 -- "blocked" --> REJECT["Send Rejection Message"] --> SEND
    GUARD1 -- "passes" --> AGENT["AI Agent · Sofía\n(GPT-4o + memory + tools)"]

    subgraph TOOLS ["Agent Tools"]
        direction LR
        T1["Search / Register Guest\n(Sheets: Guests)"]
        T2["Search / Save / Update Reservation\n(Sheets: Reservations)"]
        T3["Check Availability / Update Inventory\n(Sheets: Room Inventory)"]
        T4["Create / Update / Delete Event\n(Google Calendar)"]
        T5["Escalate to Human\n(Gmail)"]
    end

    AGENT -.-> TOOLS
    AGENT --> GUARD2{"Output Guardrails\n(PII / secrets / URLs)"}
    GUARD2 --> SEND["Send Reply (Evolution API)"]
    SEND --> WA2["Guest receives the reply on WhatsApp"]
```

**Design decision — Sheets as the source of truth for availability.** The original
appointment-based workflow this was adapted from used Google Calendar to compute free slots
(subtracting existing events from business hours) — that works for 30–90 minute appointments,
but not for multi-night hotel stays. Instead, this workflow uses a dedicated **Room Inventory**
sheet (one row per physical room, with its current status) as the availability source of
truth, and treats Google Calendar purely as a **visual log** of confirmed reservations — not
as the availability engine.

## Tech Stack

| Layer | Tool |
|---|---|
| Workflow orchestration | [n8n](https://n8n.io) (self-hosted, Docker) |
| WhatsApp gateway | [Evolution API](https://github.com/EvolutionAPI/evolution-api) (self-hosted, Docker) |
| LLM / reasoning | OpenAI GPT-4o (agent) + GPT-4.1 (guardrail classifier) |
| Voice input | OpenAI Whisper (audio transcription) |
| Guest / reservation database | Google Sheets |
| Reservation calendar (visual) | Google Calendar |
| Human escalation | Gmail |
| Safety | n8n Guardrails node (NSFW input filter, PII/secret/URL output sanitizer) |

## Data Model

A single Google Sheet with three tabs:

**Guests**

| ID_or_Passport | Name | Phone | Email | Notes | Registration_Date |
|---|---|---|---|---|---|

**Reservations**

| ID | Google_Event_ID | Guest_Name | Guest_Phone | Booking_Date | Check_In | Check_Out | Room_Type | Status | Notes | Created_At |
|---|---|---|---|---|---|---|---|---|---|---|

**Room Inventory** (one row per physical room)

| Google_Event_ID | Room_Number | Room_Type | Status | Notes | Created_At |
|---|---|---|---|---|---|

> Note: the inventory sheet in the source instance also carries `Inspector_Name` /
> `Date_Time` / `Appointment_Time` columns left over from a housekeeping-inspection use case —
> the agent's tools deliberately never read or write those columns, only `Room_Number`,
> `Status` and `Google_Event_ID`.

## Agent Design

- **Model**: GPT-4o, temperature 0.7, 1024 max tokens.
- **Memory**: windowed buffer memory (last 50 exchanges), keyed by the guest's **phone
  number** — not a hardcoded session, so every guest gets an isolated conversation thread.
- **System prompt**: persona + hotel information (as placeholders, filled in per deployment)
  + tool usage rules + explicit business rules (never invent availability, always fetch the
  real `Google_Event_ID` before modifying/cancelling a Calendar event, confirm details before
  acting).
- **Tools** (all Google Sheets/Calendar/Gmail nodes wired as `ai_tool`, each with a
  verb-first name and a description written for the model, not the human): guest lookup/
  registration, reservation lookup/creation/status update, room-inventory availability check/
  update, calendar event create/update/delete, human escalation email.
- **Guardrails**: an NSFW check gates the incoming message before it reaches the agent; a
  PII/secret-key/URL sanitizer scrubs the agent's reply before it's sent back over WhatsApp.

## Results

This is a portfolio/case-study build exercising a real, previously-shipped conversational
architecture (originally used for a dental clinic's appointment booking) repurposed for hotel
reservations. It demonstrates:

- Reusing a proven multi-node conversational pipeline across two different verticals by
  changing only the domain logic (prompt, tool wiring, data schema) — not the architecture.
- Designing an availability model appropriate to the domain (per-room inventory rows instead
  of calendar-slot subtraction) rather than force-fitting the original pattern.
- Full instrumentation: webhook → n8n execution → tool calls → guardrailed reply, verified
  end-to-end against a real WhatsApp number connected through a self-hosted Evolution API
  instance.

## How to Replicate

### 1. Deploy Evolution API

Evolution API is self-hosted (it is **not** a hosted SaaS product) and connects to a real
WhatsApp number via QR pairing, like WhatsApp Web.

```bash
cp .env.example .env
# edit .env: set POSTGRES_PASSWORD and EVOLUTION_API_KEY to your own values
docker network create automation-net        # skip if it already exists
docker compose -f docker-compose.example.yml up -d
```

Then:
1. Open `http://localhost:8080/manager`, sign in with your `EVOLUTION_API_KEY`.
2. Create a new instance, **Channel = Baileys**, leave "Number" blank.
3. Scan the QR code with WhatsApp → *Linked Devices* → *Link a Device*.

### 2. Prepare the Google Sheet

Create a Google Sheet with the three tabs and columns described in
[Data Model](#data-model) above. Copy its ID from the URL
(`docs.google.com/spreadsheets/d/<THIS_PART>/edit`).

### 3. Import the workflow into n8n

In n8n: **Workflows → Import from File** → select [`workflow.json`](workflow.json).

### 4. Configure credentials

The imported workflow has no credentials attached (they're never exported for security). You
need to create and attach:

| Node(s) | Credential type |
|---|---|
| OpenAI GPT-4o, OpenAI Chat Model, Transcribe with Whisper | OpenAI API |
| All Google Sheets tool nodes | Google Sheets OAuth2 |
| Create/Update/Delete Reservation Event | Google Calendar OAuth2 |
| Escalate to Human | Gmail OAuth2 |
| Send Reply, Send Rejection Message, Get Media (base64) | Evolution API (server URL + the `EVOLUTION_API_KEY` from step 1) |

In every Google Sheets tool node, replace the placeholder `YOUR_GOOGLE_SHEET_ID` in the
**Document ID** field with your real spreadsheet ID from step 2. In every Google Calendar
tool node, replace `your-calendar-email@gmail.com` with the calendar you want reservations
logged to. In "Escalate to Human", replace `team-inbox@example.com` with the address that
should receive escalations.

### 5. Fill in the hotel's real information

Open the **Virtual Receptionist** (AI Agent) node and replace the bracketed placeholders in
the system prompt (`[HOTEL_NAME]`, room types and rates, check-in/check-out times,
cancellation policy, emergency phone, etc.) with the real hotel's details.

### 6. Connect WhatsApp and go live

In the Evolution API instance settings, set the **Webhook URL** to your n8n webhook's
production URL for this workflow (path: `hotel-reception-whatsapp`), enable the
`MESSAGES_UPSERT` event, then **activate** the workflow in n8n.

Send a WhatsApp message to the connected number to test it end-to-end.

## Known Limitations / Next Steps

- No automated reminder workflow yet (the original dental-clinic build had a companion
  "24h/1h before appointment" reminder flow; a check-in reminder equivalent for hotel stays
  is a natural next addition).
- Room inventory is tracked per physical room rather than per date range — sufficient for a
  small property, but a larger hotel would benefit from a proper date-indexed
  availability table.
- Evolution API webhooks are single-target: you can't point one WhatsApp number's webhook at
  two different n8n workflows simultaneously without switching the URL manually.
