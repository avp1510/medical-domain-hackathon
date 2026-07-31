# Medical Domain Hackathon

Patient-facing visit companion that records a doctor-patient conversation, transcribes it, extracts actionable medical insights, and presents them back as a clean mobile dashboard.

## Product Concept

The patient opens a mobile app during or after a doctor visit, records the conversation with consent, and receives structured insights:

- Medical history timeline
- Follow-up appointments and reminders
- Medications discussed
- Lifestyle recommendations such as diet and exercise
- Pending tests and patient tasks

The app is not a diagnostic system. It is a visit summarizer and reminder assistant that helps patients remember what the doctor said.

## Hackathon MVP

For the first working demo, build this flow:

1. Upload or record a sample doctor-patient conversation.
2. Transcribe the audio or use a prepared transcript fallback.
3. Extract structured insights into five cards.
4. Let the patient review and confirm reminders.
5. Show a visit summary and export/share view.

## Repo Map

- [Execution plan](docs/EXECUTION_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Backlog](docs/HACKATHON_BACKLOG.md)
- [API contract](docs/API_CONTRACT.md)
- [Demo script](docs/DEMO_SCRIPT.md)

## Suggested Stack

- Mobile/web frontend: React Native with Expo, or Next.js PWA if speed matters more than native feel
- Backend API: FastAPI or Node/Express
- AI pipeline: transcription service plus LLM extraction
- Storage: SQLite/Postgres for visit data; local/S3-like object storage for audio
- Notifications: mocked in MVP, real push/calendar integration later

## Safety Notes

- Get recording consent before capture.
- Treat all audio/transcripts as sensitive health data.
- Show source snippets and confidence for extracted insights.
- Require patient confirmation before reminders or medication instructions become active.
- Include a visible disclaimer: this app summarizes a visit and does not provide medical advice.
