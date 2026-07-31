# API Contract

This is the MVP API contract. Keep it stable enough for frontend/backend parallel work.

## Create Visit

`POST /api/visits`

Request:

```json
{
  "patientId": "patient-demo-1",
  "doctorName": "Dr. Smith",
  "visitDate": "2026-08-01T10:00:00Z"
}
```

Response:

```json
{
  "visitId": "visit-001",
  "status": "created"
}
```

## Upload Transcript

`POST /api/visits/{visitId}/transcript`

Request:

```json
{
  "content": "Doctor: How have you been feeling? Patient: ..."
}
```

Response:

```json
{
  "visitId": "visit-001",
  "status": "transcript_ready"
}
```

## Extract Insights

`POST /api/visits/{visitId}/extract`

Response:

```json
{
  "visitId": "visit-001",
  "status": "complete",
  "insights": [
    {
      "id": "insight-001",
      "category": "medication",
      "title": "Start metformin",
      "summary": "Doctor discussed starting metformin once daily with food.",
      "confidence": 0.86,
      "sourceSnippet": "Let's start metformin once daily with dinner.",
      "requiresConfirmation": true
    }
  ]
}
```

## List Visit Insights

`GET /api/visits/{visitId}/insights`

Response:

```json
{
  "visitId": "visit-001",
  "insights": []
}
```

## Confirm Reminder

`POST /api/reminders`

Request:

```json
{
  "insightId": "insight-002",
  "title": "Schedule blood test",
  "dueAt": "2026-08-07T09:00:00Z"
}
```

Response:

```json
{
  "reminderId": "reminder-001",
  "status": "scheduled"
}
```

## Insight Categories

- `timeline`
- `follow_up`
- `medication`
- `lifestyle`
- `test_or_task`
