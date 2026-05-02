# Stage 1: REST API Design

## Core Actions
- Create Notification
- Get Notifications
- Mark as Read
- Delete Notification

## API Endpoints

### 1. Get Notifications
GET /notifications

Response:
{
  "notifications": [
    {
      "id": "uuid",
      "type": "Event",
      "message": "Exam scheduled",
      "isRead": false,
      "createdAt": "timestamp"
    }
  ]
}

### 2. Mark as Read
PUT /notifications/{id}/read

---

## Real-Time Mechanism
- Use WebSockets / Server-Sent Events (SSE)

---

# Stage 2: Database Design

## DB Choice:
PostgreSQL (Relational DB)

## Table Schema:

notifications
- id (UUID, PK)
- student_id (INT)
- type (ENUM: Event, Result, Placement)
- message (TEXT)
- is_read (BOOLEAN)
- created_at (TIMESTAMP)

## Problems & Solutions:
- High data volume → Use indexing
- Slow queries → Partitioning

---

# Stage 3: Query Optimization

## Problem:
Query is slow due to missing indexes

## Solution:
CREATE INDEX idx_student_read_created
ON notifications(student_id, is_read, created_at DESC);

## Placement Query:
SELECT student_id
FROM notifications
WHERE type = 'Placement'
AND created_at >= NOW() - INTERVAL '7 days';

## Why not index every column?
- Increases storage
- Slows INSERT/UPDATE

---

# Stage 4: Performance Improvement

## Problem:
DB overloaded due to frequent fetch

## Solutions:
- Caching (Redis)
- Pagination
- Lazy loading
- Push-based updates (WebSockets)

---

# Stage 5: System Design Fix

## Issues:
- Sequential processing → slow
- No retry mechanism
- No fault tolerance

## Solution:
Use Queue (Kafka / RabbitMQ)

### Improved Flow:
1. Push jobs to queue
2. Workers process:
   - Send Email
   - Save DB
   - Push notification

### Retry Mechanism:
- Failed jobs → Retry queue

---

# Stage 6: Priority Inbox

## Logic:
Priority = Weight + Recency

Placement > Result > Event

## SQL Query:
SELECT *
FROM notifications
ORDER BY 
  CASE 
    WHEN type = 'Placement' THEN 3
    WHEN type = 'Result' THEN 2
    ELSE 1
  END DESC,
  created_at DESC
LIMIT 10;

## Efficient Approach:
- Use Min Heap (Top N)
- Maintain sorted cache
