# Architecture

## Conceptual Flow

```mermaid
flowchart LR
  A["Patient mobile app"] --> B["Audio recording / upload"]
  B --> C["Secure audio storage"]
  C --> D["Transcription"]
  D --> E["AI extraction"]
  E --> F["Patient insight dashboard"]

  H["Previous visit history"] --> E
  F --> I["Reminder service"]
  F --> J["Summary export"]
```

## Core Modules

### 1. Patient App

Responsibilities:

- Capture or upload visit audio.
- Show consent reminder.
- Display transcript and extracted insights.
- Let patient confirm reminders.

### 2. Visit Intake

Responsibilities:

- Create a visit record.
- Store audio metadata.
- Track processing status.
- Persist transcript.

### 3. AI Processing

Responsibilities:

- Transcribe audio.
- Extract structured facts.
- Attach source snippets.
- Attach confidence scores.
- Compare against previous visit history when available.

### 4. Insight Dashboard

Insight categories:

- Timeline / previous history
- Follow-up appointment
- Medications
- Lifestyle recommendations
- Pending tests and patient tasks

### 5. Reminder Layer

Responsibilities:

- Convert confirmed follow-ups/tasks into reminders.
- Keep reminder creation patient-approved.
- Mock notifications for MVP.

## Data Model

```mermaid
erDiagram
  Patient ||--o{ Visit : has
  Visit ||--|| Transcript : produces
  Visit ||--o{ Insight : contains
  Insight ||--o{ SourceSnippet : cites
  Insight ||--o{ Reminder : may_create

  Patient {
    string id
    string name
    string age
  }

  Visit {
    string id
    string patient_id
    string doctor_name
    datetime visit_date
    string status
  }

  Transcript {
    string id
    string visit_id
    text content
  }

  Insight {
    string id
    string visit_id
    string category
    string title
    text summary
    float confidence
  }

  Reminder {
    string id
    string insight_id
    datetime due_at
    string status
  }
```

## Medical Safety Requirements

- Do not present extracted content as diagnosis.
- Show original source snippet for extracted medical advice.
- Mark low-confidence items for review.
- Require patient confirmation before creating reminders.
- Keep consent and privacy visible in the product story.

## Failure Mode Strategy

- If audio transcription fails, use pasted transcript.
- If model extraction fails, load seeded JSON demo.
- If notifications fail, show in-app reminder state.
- If external APIs fail, keep integrations mocked.
