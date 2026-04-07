# 🧪 Backend API Testing Guide

Complete guide to testing all backend APIs locally and in production.

## 📋 Prerequisites

- Node.js 18+
- npm or yarn
- A Supabase account with a project
- OpenRouter, Resend, and Paddle accounts
- Postman or curl

## 🚀 Setup for Testing

### 1. Start Development Server

```bash
npm run dev
```

Server runs on `http://localhost:3000`

### 2. Create Test User

Go to Supabase dashboard and create a test user, or use Supabase auth:

```bash
curl -X POST http://localhost:3000/auth/sign-up \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!@#"
  }'
```

Get the JWT token from the response.

## 🔑 Getting JWT Token for Testing

### Option 1: Via Supabase Client

```typescript
// In your browser console or a test file
const { data } = await fetch('http://localhost:3000/auth/sign-in', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'test@example.com',
    password: 'Test123!@#'
  })
}).then(r => r.json());

const token = data.session.access_token;
console.log(token);
```

### Option 2: Via Environment Variable

Set in your shell:

```bash
export JWT_TOKEN="your_jwt_token_here"
```

Then use in curl commands:

```bash
curl -H "Authorization: Bearer $JWT_TOKEN" ...
```

## ✅ API Testing

### 1. Test AI Route (`POST /api/ai`)

#### Valid Request

```bash
curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Write a professional invoice template",
    "model": "mistral/mistral-7b"
  }'
```

**Expected Response (200):**
```json
{
  "text": "Here's a professional invoice template..."
}
```

#### Missing Authentication

```bash
curl -X POST http://localhost:3000/api/ai \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello"}'
```

**Expected Response (401):**
```json
{
  "error": "Unauthorized"
}
```

#### Invalid Token

```bash
curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer invalid_token" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello"}'
```

**Expected Response (401):**
```json
{
  "error": "Unauthorized"
}
```

#### Missing Required Fields

```bash
curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Expected Response (400):**
```json
{
  "error": "Missing required field: prompt"
}
```

#### Prompt Too Long (>2000 chars)

```bash
# Create a very long prompt
LONG_PROMPT=$(printf 'a%.0s' {1..2001})

curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"prompt\": \"$LONG_PROMPT\"}"
```

**Expected Response (400):**
```json
{
  "error": "Invalid prompt: must be 1-2000 characters"
}
```

#### Rate Limiting (10 requests per minute)

```bash
# Execute 11 requests quickly
for i in {1..11}; do
  curl -X POST http://localhost:3000/api/ai \
    -H "Authorization: Bearer $JWT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"prompt": "Test"}' \
    -w "\nStatus: %{http_code}\n"
done
```

**11th request should return (429):**
```json
{
  "error": "Too many requests. Please try again later."
}
```

### 2. Test Email Route (`POST /api/email`)

#### Valid Request

```bash
curl -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "recipient@example.com",
    "subject": "Invoice #001",
    "html": "<h1>Invoice #001</h1><p>Amount: $100</p>",
    "from": "invoices@payflowai.com"
  }'
```

**Expected Response (200):**
```json
{
  "success": true,
  "id": "email-123456"
}
```

#### Missing Required Fields

```bash
curl -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"to": "user@example.com"}'
```

**Expected Response (400):**
```json
{
  "error": "Missing required fields: to, subject, html"
}
```

#### Invalid Email

```bash
curl -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "not-an-email",
    "subject": "Test",
    "html": "<p>Test</p>"
  }'
```

**Expected Response (400):**
```json
{
  "error": "Invalid recipient email"
}
```

#### Invalid Sender (not whitelisted)

```bash
curl -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "user@example.com",
    "subject": "Test",
    "html": "<p>Test</p>",
    "from": "malicious@attacker.com"
  }'
```

**Expected Response (200):**
```json
{
  "success": true,
  "id": "email-123456"
}
```

Note: The sender is automatically changed to the default allowed sender.

#### Rate Limiting (5 requests per minute)

```bash
# Execute 6 requests quickly
for i in {1..6}; do
  curl -X POST http://localhost:3000/api/email \
    -H "Authorization: Bearer $JWT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
      "to": "test@example.com",
      "subject": "Test",
      "html": "<p>Test</p>"
    }' \
    -w "\nStatus: %{http_code}\n"
done
```

**6th request should return (429).**

### 3. Test Paddle Webhook (`POST /api/paddle/webhook`)

#### Create Webhook Signature

```bash
# Function to create signature
create_signature() {
  local body="$1"
  local secret="$2"
  echo -n "$body" | openssl dgst -sha256 -hmac "$secret" -hex | cut -d' ' -f2
}

# Variables
WEBHOOK_SECRET="your_webhook_secret"
PAYLOAD='{"event_id":"test_001","event_type":"transaction.paid","data":{"customer_id":"ctm_123","amount":9900}}'
SIGNATURE=$(create_signature "$PAYLOAD" "$WEBHOOK_SECRET")

# Send webhook
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "paddle-signature: $SIGNATURE" \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD" \
  -d "$PAYLOAD"
```

**Expected Response (200):**
```json
{
  "received": true
}
```

#### Invalid Signature

```bash
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "paddle-signature: invalid_signature" \
  -H "Content-Type: application/json" \
  -d '{"event_id":"test_001","event_type":"transaction.paid","data":{"customer_id":"ctm_123","amount":9900}}'
```

**Expected Response (401):**
```json
{
  "error": "Invalid signature"
}
```

#### Missing Signature

```bash
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "Content-Type: application/json" \
  -d '{"event_id":"test_001","event_type":"transaction.paid","data":{"customer_id":"ctm_123","amount":9900}}'
```

**Expected Response (401):**
```json
{
  "error": "Invalid signature"
}
```

#### Idempotency Test

Send the same webhook twice:

```bash
PAYLOAD='{"event_id":"test_002","event_type":"transaction.paid","data":{"customer_id":"ctm_123","amount":9900}}'
SIGNATURE=$(create_signature "$PAYLOAD" "$WEBHOOK_SECRET")

# First request - should process
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "paddle-signature: $SIGNATURE" \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD"

# Second request - should be idempotent (no duplicate processing)
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "paddle-signature: $SIGNATURE" \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD"
```

Both should return:
```json
{
  "received": true
}
```

Check database: `webhook_logs` table should have only ONE entry for `event_id="test_002"`.

## 📊 Testing with Postman

1. Create a new Postman collection
2. Add environment variables:
   - `{{token}}` - JWT token
   - `{{baseUrl}}` - `http://localhost:3000`
   - `{{webhookSecret}}` - Paddle webhook secret

3. Create requests for each endpoint
4. Use Postman tests to validate responses

Example test script:

```javascript
pm.test("Status code is 200", function () {
  pm.response.to.have.status(200);
});

pm.test("Response has text field", function () {
  var jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property('text');
});

pm.test("No API keys in response", function () {
  var responseBody = pm.response.text();
  pm.expect(responseBody).to.not.include('sk_');
  pm.expect(responseBody).to.not.include('Bearer');
});
```

## 🔄 Testing Workflow

### Complete Flow Test

```bash
#!/bin/bash

set -e

# 1. Create user and get token
echo "1️⃣  Creating test user..."
LOGIN_RESPONSE=$(curl -s -X POST http://localhost:3000/auth/sign-in \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!@#"
  }')

TOKEN=$(echo $LOGIN_RESPONSE | jq -r '.data.session.access_token')
echo "✓ Got token: ${TOKEN:0:20}..."

# 2. Test AI API
echo "2️⃣  Testing AI API..."
AI_RESPONSE=$(curl -s -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Say hello"}')

if echo $AI_RESPONSE | jq -e '.text' > /dev/null; then
  echo "✓ AI API working"
else
  echo "✗ AI API failed"
  exit 1
fi

# 3. Test Email API
echo "3️⃣  Testing Email API..."
EMAIL_RESPONSE=$(curl -s -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "test@example.com",
    "subject": "Test",
    "html": "<p>Test</p>"
  }')

if echo $EMAIL_RESPONSE | jq -e '.id' > /dev/null; then
  echo "✓ Email API working"
else
  echo "✗ Email API failed"
  exit 1
fi

echo "✅ All tests passed!"
```

## 📈 Load Testing

```bash
# Install Apache Bench
# macOS: brew install httpd
# Linux: sudo apt-get install apache2-utils

# Test AI endpoint with 100 requests, 10 concurrent
ab -n 100 -c 10 -H "Authorization: Bearer $JWT_TOKEN" \
  -T "application/json" \
  -p ai_payload.json \
  http://localhost:3000/api/ai
```

Create `ai_payload.json`:
```json
{"prompt": "Hello, how can I help?"}
```

## 🐛 Debugging

### Enable Debug Logging

Set environment variable:

```bash
NODE_ENV=development
```

Then check server console for detailed logs.

### Check Database Logs

```sql
-- Check webhook logs
SELECT * FROM webhook_logs ORDER BY created_at DESC LIMIT 10;

-- Check rate limiting (would need audit logs table)
SELECT * FROM audit_logs WHERE action = 'api_call' ORDER BY created_at DESC;
```

### Monitor API Responses

```bash
# Use verbose curl
curl -v -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Test"}'

# Use httpie for better formatting
pip install httpie

http -v POST http://localhost:3000/api/ai \
  Authorization:"Bearer $JWT_TOKEN" \
  prompt="Test"
```

## ✔️ Testing Checklist

- [ ] AI API with valid token
- [ ] AI API without token (401)
- [ ] AI API with invalid token (401)
- [ ] AI API with missing prompt (400)
- [ ] AI API rate limiting (429)
- [ ] Email API with valid input
- [ ] Email API without token (401)
- [ ] Email API with invalid email (400)
- [ ] Email API rate limiting (429)
- [ ] Webhook with valid signature
- [ ] Webhook with invalid signature (401)
- [ ] Webhook without signature (401)
- [ ] Webhook idempotency (same event twice)
- [ ] Error responses don't leak internal data
- [ ] API keys not in responses
- [ ] Proper HTTP status codes

---

**Last Updated:** April 3, 2026
