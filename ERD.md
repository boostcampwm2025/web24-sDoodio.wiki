```mermaid
erDiagram
  USERS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    timestamptz deletedAt
    varchar nickname
    enum kind
    varchar provider
    varchar providerId
    varchar email
    float behaviorRatio
  }

  GOALS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    timestamptz deletedAt
    uuid userId FK
    varchar title
    enum color
    varchar templateId
  }

  BEHAVIORS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    timestamptz deletedAt
    uuid goalId FK
    varchar title
    enum difficulty
  }

  TODAY_BEHAVIORS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    timestamptz deletedAt
    uuid behaviorId FK
    uuid userId FK
    date date
    enum status
    enum origin
  }

  AI_BEHAVIORS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    timestamptz deletedAt
    uuid goalId FK
    uuid userId FK
    varchar title
    date date
    enum status
  }

  DODO_CHAT_MESSAGES {
    uuid id PK
    timestamptz createdAt
    uuid userId FK
    varchar role
    text content
  }

  STAT_EVENT_LOGS {
    uuid id PK
    timestamptz createdAt
    uuid userId FK
    enum eventType
  }

  DAILY_USER_STATS {
    uuid id PK
    timestamptz createdAt
    uuid userId FK
    date statDate
    bigint totalCompletedCounts
    jsonb behaviorCompletedTopNCounts
    jsonb goalCompletedTopNCounts
    jsonb goalCompletedCounts
    jsonb weeklyDailyDifficultyCompletedCounts
    jsonb dailyDifficultyCompletedCounts
    jsonb weeklyDifficultyCompletedCounts
    jsonb totalDifficultyCompletedCounts
    jsonb originCompletedCounts
    jsonb notDoneCounts
    jsonb completionTimeBuckets
    bigint checkInTotal
    bigint duduCatchTotal
    enum goalCountDegree
    enum behaviorCountDegree
    numeric avgRefreshPerDay
    numeric avgCompletedPerDay
  }

  PUSH_SUBSCRIPTIONS {
    uuid id PK
    timestamptz createdAt
    timestamptz updatedAt
    uuid userId FK
    text endpoint
    jsonb subscription
  }

  USERS ||--o{ GOALS : has
  GOALS ||--o{ BEHAVIORS : has
  USERS ||--o{ TODAY_BEHAVIORS : has
  BEHAVIORS ||--o{ TODAY_BEHAVIORS : has
  USERS ||--o{ AI_BEHAVIORS : has
  GOALS ||--o{ AI_BEHAVIORS : has
  USERS ||--o{ DODO_CHAT_MESSAGES : has
  USERS ||--o{ STAT_EVENT_LOGS : has
  USERS ||--o{ DAILY_USER_STATS : has
  USERS ||--o{ PUSH_SUBSCRIPTIONS : has

```