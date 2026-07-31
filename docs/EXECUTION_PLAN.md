# Execution Plan

## Goal

Build a polished hackathon prototype of a medical visit companion that turns a recorded doctor-patient conversation into useful patient-facing insights.

## North Star Demo

A judge should be able to understand the app in under two minutes:

1. Patient records or uploads a visit.
2. App shows transcription progress.
3. App generates five insight cards.
4. Patient confirms follow-ups/reminders.
5. App shows a clean visit summary.

## Day 0 Setup

- Finalize project name and pitch.
- Pick implementation stack.
- Add sample doctor-patient transcript.
- Create mock patient profile with previous visit history.
- Decide which integrations are mocked.

Recommended MVP stack:

- Frontend: Next.js PWA for fastest demo delivery
- Backend: FastAPI
- AI: extraction from transcript using a structured JSON prompt
- Database: SQLite
- Auth: skip or mock patient identity for demo

## Day 1 Build

### Track 1: Frontend

- Build app shell with patient visit dashboard.
- Add upload/record screen.
- Add transcript review screen.
- Add five insight cards.
- Add reminder confirmation UI.
- Add final visit summary screen.

### Track 2: Backend

- Create visit API routes.
- Store visit, transcript, and extracted insights.
- Add mock notification endpoint.
- Add PDF/share summary placeholder.

### Track 3: AI Pipeline

- Define transcript input format.
- Build extraction prompt/schema.
- Return structured JSON for:
  - timeline
  - follow-ups
  - medications
  - lifestyle recommendations
  - tests/tasks
- Add source snippets and confidence.

### Track 4: Pitch and Design

- Clean Whimsical architecture map.
- Prepare demo script.
- Create 3-slide pitch:
  - problem
  - solution
  - demo/impact

## Day 2 Polish

- Connect frontend to backend.
- Add loading/progress states.
- Add empty/error states.
- Add safety disclaimer.
- Add seeded demo data.
- Rehearse demo with one complete patient story.

## MVP Acceptance Criteria

- A transcript can be processed into all five insight categories.
- Insights are visible as separate cards.
- Each insight includes a source snippet from the conversation.
- Follow-ups can become reminders after patient confirmation.
- Demo works even if live transcription or LLM calls fail.

## Stretch Goals

- Real audio transcription.
- Calendar integration.
- Local pharmacy lookup.
- PDF export.
- RAG over previous visits.
- Doctor-facing summary.
- FHIR/EHR-compatible data model.

## Team Ownership

- Frontend/mobile: app UX, dashboard, cards, reminders
- Backend/API: persistence, visit lifecycle, API contracts
- AI: transcription, extraction, confidence/source snippets
- Product/pitch: user story, design map, demo, safety framing
