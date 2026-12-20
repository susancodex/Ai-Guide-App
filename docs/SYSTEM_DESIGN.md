# AI Travel Guide App: System Design

## 1. Project flow

Users sign in with an email code, upload a photo of an attraction, view a place guide and map, and ask follow-up questions.

**Technology choices:** I use React Native for the app, Django REST Framework for the main API, FastAPI for model requests, PostgreSQL for app records, and private object storage for photos. The model is an existing pretrained 3B/7B vision-language model; training a new model is not part of this design.

## 2. Backend architecture

Django is the main backend because it handles users, app APIs, and stored records. Django also searches Google Places because place matching is part of the app workflow. FastAPI handles AI requests. The app talks only to Django, so the two frameworks do not handle the same public endpoints.

Photos are files, so they go in private object storage. PostgreSQL stores their keys along with user, place, chat, and subscription records.

The mobile app uses Google Maps SDK to show the selected place using coordinates returned by Django. Google Places requests stay on the backend.

```mermaid
flowchart LR
    App[React Native] --> Django[Django REST API]
    Django --> DB[(PostgreSQL)]
    Django --> Store[(Private image storage)]
    Django --> AI[FastAPI internal API]
    AI --> VLM[Pretrained VLM]
    Django -->|Search place| Places[Google Places]
    Django -->|Return coordinates| App
    App -->|Display place| Maps[Google Maps SDK]
    Django --> Email[Email provider]
    Django <-->|Checkout and updates| Pay[Payment provider]
```

## 3. Image identification and chat

```mermaid
flowchart TD
    A[Upload photo] --> B[Django validates and stores it]
    B --> C[Django calls FastAPI]
    C --> D[FastAPI sends image to VLM]
    D --> E[VLM predicts place]
    E --> F[Django searches Google Places]
    F --> G{Clear match?}
    G -->|No| H[Ask user to select a candidate]
    G -->|Yes| I[Confirmed place]
    H --> I
    I --> J[FastAPI generates guide]
    J --> K[Django saves result]
    K --> L[Show guide and map]
```

1. Django checks the uploaded image and saves it privately. It gives FastAPI a temporary URL to read it.
2. FastAPI prepares the image for the VLM. The model suggests a place name and location.
3. Django searches Google Places. If the result is unclear, the user chooses from the candidates.
4. FastAPI uses the matched place details to prepare a guide: history, architecture, cultural significance, visitor information, and 4–5 facts. Django saves and returns it.

Google Places helps find and locate a place; it does not provide historical information. Generated details may be wrong, so label them as AI-generated. If a service fails, return an error instead of an incomplete guide.

FastAPI handles image prediction and guide and chat text generation. Django matches and confirms places using Google Places.

For chat, Django sends FastAPI the selected place and recent messages, then saves the reply. This gives the chatbot context, so users can ask follow-up questions without repeating the attraction's name.

## 4. API endpoints

The app calls Django over HTTPS. It sends photos as multipart form data and other requests as JSON. OTP endpoints are public; user data endpoints require sign-in. The payment webhook is verified separately.

### Public API — Django REST Framework

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/auth/otp/` | Send email code |
| POST | `/api/v1/auth/otp/verify/` | Verify code; create account if needed |
| GET, PATCH | `/api/v1/profile/` | Get or update profile |
| POST | `/api/v1/identifications/` | Upload and identify photo |
| GET | `/api/v1/identifications/` | List identification history |
| GET | `/api/v1/identifications/{id}/` | Get identification result |
| POST | `/api/v1/identifications/{id}/confirm-place/` | Confirm a candidate |
| GET | `/api/v1/places/{id}/` | Get place guide and map details |
| POST | `/api/v1/places/{id}/chat-sessions/` | Start place chat |
| GET, POST | `/api/v1/chat-sessions/{id}/messages/` | Read or send chat messages |
| GET | `/api/v1/subscription/` | Get subscription |
| POST | `/api/v1/subscription/checkout/` | Start payment |
| POST | `/api/v1/webhooks/payment/` | Receive payment updates |

### Internal API — FastAPI

These endpoints are internal. Only Django calls them. Internal FastAPI endpoints are protected using service-to-service authentication so that only the Django backend can access them.

| Method and endpoint | Purpose |
|---|---|
| `POST /internal/v1/identify/` | Predict place from image |
| `POST /internal/v1/place-guide/` | Generate place guide |
| `POST /internal/v1/chat/` | Answer using place and chat context |

### Request flow

```mermaid
sequenceDiagram
    participant App as React Native
    participant Django as Django
    participant Store as Image storage
    participant AI as FastAPI
    participant VLM
    participant Places as Google Places
    participant DB as PostgreSQL

    App->>Django: Upload photo
    Django->>Store: Save photo
    Django->>AI: Identify photo
    AI->>VLM: Analyze image
    VLM-->>AI: Predicted place
    AI-->>Django: Prediction
    Django->>Places: Search place
    Places-->>Django: Place details
    opt No clear match
        Django-->>App: Return candidates
        App->>Django: Confirm candidate
    end
    Django->>AI: Generate guide
    AI-->>Django: Guide
    Django->>DB: Save result
    Django-->>App: Return guide
```

## 5. Database

`PK` means primary key; `FK` means foreign key. Photos themselves remain in object storage.

```mermaid
erDiagram
    USERS ||--o{ IDENTIFICATIONS : creates
    IDENTIFICATIONS ||--o{ IDENTIFICATION_PLACES : matches
    PLACES ||--o{ IDENTIFICATION_PLACES : candidate
    USERS ||--o{ CHAT_SESSIONS : owns
    PLACES ||--o{ CHAT_SESSIONS : discusses
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : contains
    USERS ||--o{ SUBSCRIPTIONS : has
    SUBSCRIPTIONS ||--o{ PAYMENTS : has

    USERS {
        uuid id PK
        string email UK
        string display_name
    }
    OTP_CHALLENGES {
        uuid id PK
        string email
        string code_hash
        datetime expires_at
    }
    IDENTIFICATIONS {
        uuid id PK
        uuid user_id FK
        string image_key
        string status
        string error_message
        datetime created_at
        datetime completed_at
    }
    PLACES {
        uuid id PK
        string google_place_id UK
        string name
        string address
        float latitude
        float longitude
        jsonb guide
    }
    IDENTIFICATION_PLACES {
        uuid identification_id PK, FK
        uuid place_id PK, FK
        boolean is_selected
    }
    CHAT_SESSIONS {
        uuid id PK
        uuid user_id FK
        uuid place_id FK
        datetime created_at
    }
    CHAT_MESSAGES {
        uuid id PK
        uuid session_id FK
        string role
        text content
        datetime created_at
    }
    SUBSCRIPTIONS {
        uuid id PK
        uuid user_id FK
        string status
    }
    PAYMENTS {
        uuid id PK
        uuid subscription_id FK
        string provider_payment_id UK
        decimal amount
        string currency
        string status
    }
```

Users can have many identifications, chat sessions, and subscriptions. `identification_places` links an identification to its candidate places. Each chat session belongs to one user and one place. OTP challenges are stored independently and associated with the email address until verification succeeds. Identification status moves through `pending`, `processing`, `awaiting_confirmation`, `completed`, or `failed`; failed records can include an error message.

## 6. Security

- Hash and expire OTP codes.
- Keep photos private; give FastAPI temporary access only.
- Check record ownership on every request; before confirming a candidate, verify the identification belongs to the authenticated user.
- Keep API keys on the backend and verify payment webhooks.
