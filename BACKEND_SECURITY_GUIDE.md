# 🔒 PayFlow AI - Production-Ready Secure Backend Guide

Complete implementation of a secure SaaS backend using Next.js, Supabase, Paddle, OpenRouter, and Resend.

## 📁 Architecture Overview

```
├── lib/
│   ├── supabase-client.ts      # Public client (frontend safe)
│   ├── supabase-admin.ts       # Admin client (backend only)
│   ├── auth-utils.ts           # Authentication utilities
│   ├── validation.ts           # Input validation & sanitization
│   ├── database.types.ts       # TypeScript type definitions
│   └── api-response.ts         # Response utilities
│
├── app/api/
│   ├── ai/route.ts             # OpenRouter AI integration
│   ├── email/route.ts          # Resend email integration
│   └── paddle/webhook/route.ts # Paddle webhook handler
│
└── .env.example                # Environment variable template
```

## 🔐 Security Principles

### 1. **Secret Management**
- ✅ Frontend: `NEXT_PUBLIC_*` variables only
- ✅ Backend: All sensitive keys (API keys, service role) in backend routes
- ✅ Never expose: `SUPABASE_SERVICE_ROLE_KEY`, API keys, webhook secrets

### 2. **Authentication**
- ✅ All API routes require JWT token in `Authorization: Bearer <token>` header
- ✅ Token verified server-side using `protectRoute()` middleware
- ✅ User ownership checked for all resource access

### 3. **Input Validation**
- ✅ All inputs validated before processing
- ✅ String length limits enforced (prevent DoS)
- ✅ Email format validation
- ✅ UUID validation for IDs
- ✅ JSON schema validation

### 4. **Rate Limiting**
- ✅ AI requests: 10 per minute per user
- ✅ Email requests: 5 per minute per user
- ✅ Webhook processing: Idempotency checks

### 5. **Response Safety**
- ✅ Never return API keys or secrets
- ✅ Never return full API responses
- ✅ Only return necessary information (e.g., email ID, not full email object)
- ✅ Consistent error response format

## 🚀 Setup Instructions

### 1. Install Dependencies

```bash
npm install @supabase/supabase-js @supabase/ssr
```

### 2. Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in your actual values:

```env
# Supabase (get from https://supabase.com)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# OpenRouter (get from https://openrouter.ai)
OPENROUTER_API_KEY=your_openrouter_key

# Resend (get from https://resend.com)
RESEND_API_KEY=your_resend_key

# Paddle (get from https://paddle.com)
PADDLE_API_KEY=your_paddle_key
PADDLE_WEBHOOK_SECRET=your_webhook_secret

# Google OAuth (optional)
GOOGLE_CLIENT_SECRET=your_google_secret
```

### 3. Database Setup

Create these Supabase tables:

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  paddle_customer_id TEXT,
  plan TEXT DEFAULT 'free',
  subscription_status TEXT DEFAULT 'inactive',
  subscription_amount DECIMAL,
  subscription_updated_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Webhook logs table
CREATE TABLE webhook_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  webhook_id TEXT UNIQUE NOT NULL,
  event_type TEXT NOT NULL,
  status TEXT NOT NULL,
  processed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Audit logs table (optional)
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  action TEXT NOT NULL,
  resource_type TEXT NOT NULL,
  resource_id TEXT,
  ip_address INET,
  user_agent TEXT,
  status TEXT DEFAULT 'success',
  details JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## 📡 API Routes

### 1. AI Route (`POST /api/ai`)

Securely call OpenRouter without exposing the API key.

**Request:**
```bash
curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer <user_jwt_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Generate an invoice template",
    "model": "mistral/mistral-7b"
  }'
```

**Response:**
```json
{
  "text": "Here's an invoice template..."
}
```

**Security Features:**
- ✅ JWT authentication required
- ✅ Rate limited to 10 requests/minute per user
- ✅ Input sanitization (max 2000 chars)
- ✅ API key never exposed
- ✅ Only text returned

### 2. Email Route (`POST /api/email`)

Send emails via Resend securely.

**Request:**
```bash
curl -X POST http://localhost:3000/api/email \
  -H "Authorization: Bearer <user_jwt_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "client@example.com",
    "subject": "Your Invoice",
    "html": "<h1>Invoice #123</h1>",
    "from": "invoices@payflowai.com"
  }'
```

**Response:**
```json
{
  "success": true,
  "id": "email-123456"
}
```

**Security Features:**
- ✅ JWT authentication required
- ✅ Rate limited to 5 requests/minute per user
- ✅ Sender whitelist (only approved senders)
- ✅ Email validation
- ✅ API key never exposed

**Allowed Senders:**
```
noreply@payflowai.com
support@payflowai.com
invoices@payflowai.com
```

### 3. Paddle Webhook (`POST /api/paddle/webhook`)

Process payment confirmations and subscription events.

**Configure Webhook in Paddle:**
1. Go to Paddle Dashboard → Notifications
2. Add Notification: `https://your-domain.com/api/paddle/webhook`
3. Copy webhook secret to `PADDLE_WEBHOOK_SECRET`

**Webhook Payload (example):**
```json
{
  "event_id": "evt_123456",
  "event_type": "transaction.paid",
  "data": {
    "customer_id": "ctm_123456",
    "amount": 9900
  }
}
```

**Security Features:**
- ✅ Signature verification (prevents spoofing)
- ✅ Idempotency (prevents duplicate processing)
- ✅ Admin database access only
- ✅ Event logging for audit trail

**Handled Events:**
- `transaction.completed` / `transaction.paid` → Upgrade subscription
- `subscription.canceled` → Downgrade subscription

## 🔨 Usage Examples in Frontend

### Calling AI API

```typescript
// hooks/useAI.ts
export function useAI() {
  async function generateText(prompt: string) {
    const { data: { session } } = await supabaseClient.auth.getSession();
    
    const response = await fetch('/api/ai', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${session?.access_token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ prompt }),
    });

    if (!response.ok) {
      throw new Error('Failed to generate text');
    }

    const { text } = await response.json();
    return text;
  }

  return { generateText };
}
```

### Sending Email

```typescript
// hooks/useEmail.ts
export function useEmail() {
  async function sendInvoiceEmail(to: string, invoiceId: string) {
    const { data: { session } } = await supabaseClient.auth.getSession();
    
    const response = await fetch('/api/email', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${session?.access_token}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        to,
        subject: `Your Invoice #${invoiceId}`,
        html: `<h1>Invoice #${invoiceId}</h1>...`,
        from: 'invoices@payflowai.com',
      }),
    });

    if (!response.ok) {
      throw new Error('Failed to send email');
    }

    return response.json();
  }

  return { sendInvoiceEmail };
}
```

## 📊 Database Schema

### Users Table

```typescript
interface User {
  id: string;                    // UUID
  email: string;                 // Unique email
  paddle_customer_id?: string;   // Paddle customer ID
  plan: 'free' | 'pro' | 'enterprise';
  subscription_status: 'active' | 'canceled' | 'expired';
  subscription_amount?: number;
  subscription_updated_at?: string;
  created_at: string;            // ISO 8601
  updated_at: string;
}
```

### Webhook Logs Table

```typescript
interface WebhookLog {
  id: string;                    // UUID
  webhook_id: string;            // Unique webhook ID from Paddle
  event_type: string;            // 'transaction.paid', 'subscription.canceled', etc.
  status: 'success' | 'failed';
  processed_at: string;
  created_at: string;
}
```

## 🧪 Testing

### Test AI API

```bash
# Get JWT token first
JWT_TOKEN=$(curl -X POST https://your-project.supabase.co/auth/v1/token \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password"}' | jq -r '.access_token')

# Call AI API
curl -X POST http://localhost:3000/api/ai \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Hello"}'
```

### Test Webhook (Paddle)

```bash
# Create signature
BODY='{"event_id":"test","event_type":"transaction.paid","data":{"customer_id":"ctm_123","amount":1000}}'
SIGNATURE=$(echo -n "$BODY" | openssl dgst -sha256 -hmac "$PADDLE_WEBHOOK_SECRET" -hex | cut -d' ' -f2)

# Send webhook
curl -X POST http://localhost:3000/api/paddle/webhook \
  -H "paddle-signature: $SIGNATURE" \
  -H "Content-Type: application/json" \
  -d "$BODY"
```

## 🚨 Common Mistakes to Avoid

❌ **DON'T:**
- Expose `SUPABASE_SERVICE_ROLE_KEY` in frontend
- Return full API responses to client
- Trust request body without validation
- Store API keys in version control
- Use `service_role` client in browser code
- Forget to verify webhook signatures

✅ **DO:**
- Use `NEXT_PUBLIC_*` only for frontend
- Validate all inputs with `sanitizeString()`, etc.
- Verify webhook signatures with `verifyPaddleSignature()`
- Store secrets in `.env.local` (add to `.gitignore`)
- Use `supabaseAdmin` only in API routes
- Check user ownership before returning resources
- Log all important events

## 📝 Error Handling

All API routes return consistent error responses:

```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": { "extra": "information" }
}
```

**Common Status Codes:**
- `200` - Success
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `429` - Rate Limited
- `500` - Server Error

## 📚 Resources

- [Supabase Docs](https://supabase.com/docs)
- [OpenRouter Docs](https://openrouter.ai/docs)
- [Resend Docs](https://resend.com/docs)
- [Paddle Docs](https://developer.paddle.com/docs)
- [Next.js API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)

## 🤝 Support

For issues or questions:
1. Check the error code in the response
2. Review the console logs
3. Verify environment variables are set
4. Check webhook logs in the database
5. Enable debug logging in development

---

**Last Updated:** April 3, 2026  
**Version:** 1.0.0  
**Status:** Production Ready ✅
