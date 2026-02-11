# SmartSphere.GenAgent.ChannelGatewayService — HTTP_API.md

> Referenced from [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) § 4. Inter-Service Communication.

---

## Overview

The HTTP API consists of **webhook endpoints** for external channel providers (Twilio, WhatsApp) and a **REST endpoint** for the web chat SPA. These are the only HTTP entry points into the SmartSphere.GenAgent runtime pipeline.

**Base URL:** `/webhooks` (channel webhooks) and `/api/v1/chat` (web chat)

---

## Webhook Endpoints

### Twilio Voice

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/webhooks/twilio/voice` | Incoming phone call webhook | Twilio signature (`X-Twilio-Signature`) |
| POST | `/webhooks/twilio/voice/status` | Call status callback | Twilio signature |

#### POST `/webhooks/twilio/voice` — Incoming Call

**Request (Twilio sends form-encoded):**
```
AccountSid=ACXXXX&CallSid=CAXXXX&From=%2B14155551234&To=%2B14155555678&CallStatus=ringing&Direction=inbound
```

**Response (TwiML XML):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
    <Say voice="Polly.Joanna">Welcome to SmartSphere. How can I help you today?</Say>
    <Gather input="speech" action="/webhooks/twilio/voice/gather" method="POST" speechTimeout="auto">
        <Say>Please speak your request.</Say>
    </Gather>
</Response>
```

---

### Twilio SMS

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/webhooks/twilio/sms` | Incoming SMS webhook | Twilio signature (`X-Twilio-Signature`) |
| POST | `/webhooks/twilio/sms/status` | SMS delivery status callback | Twilio signature |

#### POST `/webhooks/twilio/sms` — Incoming SMS

**Request (Twilio sends form-encoded):**
```
AccountSid=ACXXXX&MessageSid=SMXXXX&From=%2B14155551234&To=%2B14155555678&Body=Hello%20I%20need%20help
```

**Response (TwiML XML):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
    <Message>Thank you for your message. Our agent is processing your request...</Message>
</Response>
```

---

### WhatsApp Business API

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/webhooks/whatsapp` | Webhook verification (hub challenge) | Verify token |
| POST | `/webhooks/whatsapp` | Incoming message webhook | HMAC-SHA256 (`X-Hub-Signature-256`) |

#### GET `/webhooks/whatsapp` — Webhook Verification

**Query Parameters:**
| Param | Description |
|---|---|
| `hub.mode` | Must be `subscribe` |
| `hub.verify_token` | Must match configured verify token |
| `hub.challenge` | Challenge string to echo back |

**Response:** `200 OK` with `hub.challenge` value as plain text.

#### POST `/webhooks/whatsapp` — Incoming Message

**Request (JSON):**
```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "WHATSAPP_BUSINESS_ACCOUNT_ID",
      "changes": [
        {
          "value": {
            "messaging_product": "whatsapp",
            "metadata": { "phone_number_id": "PHONE_NUMBER_ID" },
            "messages": [
              {
                "from": "14155551234",
                "id": "wamid.XXX",
                "timestamp": "1706000000",
                "text": { "body": "Hello, I need to book an appointment" },
                "type": "text"
              }
            ]
          },
          "field": "messages"
        }
      ]
    }
  ]
}
```

**Response:** `200 OK` (WhatsApp expects 200 within 5 seconds; actual agent response is sent asynchronously via WhatsApp Send Message API).

---

### Web Chat

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/v1/chat/messages` | Send message from web chat | JWT Bearer (Azure AD) |
| GET | `/api/v1/chat/messages/stream` | SSE stream for real-time responses | JWT Bearer (Azure AD) |
| GET | `/api/v1/chat/sessions/{sessionId}` | Get session info | JWT Bearer (Azure AD) |

#### POST `/api/v1/chat/messages` — Send Message

**Request Headers:**
```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json
X-Tenant-Id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Request (JSON):**
```json
{
  "sessionId": "sess_abc123",
  "content": "I would like to book an appointment for tomorrow at 2pm",
  "metadata": {
    "userAgent": "Mozilla/5.0...",
    "pageUrl": "https://salon.example.com/booking"
  }
}
```

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "messageId": "msg_xyz789",
  "agentId": "agent_booking_001",
  "content": "I'd be happy to help you book an appointment! Let me check available slots for tomorrow at 2pm.",
  "timestamp": "2026-02-11T10:30:00+00:00",
  "metadata": {
    "suggestedActions": ["Confirm booking", "Change time", "Cancel"]
  }
}
```

#### GET `/api/v1/chat/messages/stream` — SSE Stream

**Request Headers:**
```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Tenant-Id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
X-Session-Id: sess_abc123
```

**Response (Server-Sent Events):**
```
event: message
data: {"delta": "I'd be happy to ", "isFinal": false}

event: message
data: {"delta": "help you book an appointment!", "isFinal": false}

event: message
data: {"delta": "", "isFinal": true, "messageId": "msg_xyz789", "agentId": "agent_booking_001"}
```

---

## Health Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health/live` | Liveness probe — always 200 if process is up |
| GET | `/health/ready` | Readiness probe — checks Redis, gRPC connectivity, Service Bus |

---

## Standard Error Response

All errors follow the `ApiError` format:

```json
{
  "code": "QUOTA_EXCEEDED",
  "message": "Monthly quota exceeded for this tenant.",
  "traceId": "00-abc123-def456-01",
  "retryAfterSeconds": 3600
}
```

| Status Code | Usage |
|---|---|
| 200 | Successful webhook processing / message delivery |
| 400 | Invalid payload / malformed request |
| 401 | Invalid webhook signature / expired JWT |
| 403 | Invalid or inactive tenant |
| 429 | Quota exceeded or rate limit exceeded |
| 502 | Downstream service unavailable |
| 504 | Downstream service timeout |
| 500 | Unexpected server error |

---

## Query Parameters

### GET `/api/v1/chat/sessions/{sessionId}`

| Param | Type | Description | Default |
|---|---|---|---|
| `includeMessages` | bool | Include recent messages in response | false |
| `messageLimit` | int | Number of recent messages to include | 10 |

---

## Minimal API Registration

```csharp
// Program.cs — Endpoint registration
var twilio = app.MapGroup("/webhooks/twilio");
twilio.MapPost("/voice", TwilioVoiceHandler);
twilio.MapPost("/voice/status", TwilioVoiceStatusHandler);
twilio.MapPost("/sms", TwilioSmsHandler);
twilio.MapPost("/sms/status", TwilioSmsStatusHandler);

var whatsapp = app.MapGroup("/webhooks/whatsapp");
whatsapp.MapGet("/", WhatsAppVerifyHandler);
whatsapp.MapPost("/", WhatsAppMessageHandler);

var chat = app.MapGroup("/api/v1/chat").RequireAuthorization();
chat.MapPost("/messages", ChatMessageHandler);
chat.MapGet("/messages/stream", ChatStreamHandler);
chat.MapGet("/sessions/{sessionId}", ChatSessionHandler);
```
