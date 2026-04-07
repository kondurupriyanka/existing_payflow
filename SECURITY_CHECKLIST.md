# 🔒 Security Checklist for PayFlow AI Backend

Complete checklist to ensure your backend is production-ready and secure.

## ✅ Environment & Setup

- [ ] Created `.env.local` file
- [ ] Added to `.gitignore`:
  ```
  .env
  .env.local
  .env.*.local
  ```
- [ ] All required environment variables set:
  - [ ] `NEXT_PUBLIC_SUPABASE_URL`
  - [ ] `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  - [ ] `SUPABASE_SERVICE_ROLE_KEY`
  - [ ] `OPENROUTER_API_KEY`
  - [ ] `RESEND_API_KEY`
  - [ ] `PADDLE_API_KEY`
  - [ ] `PADDLE_WEBHOOK_SECRET`
  - [ ] `GOOGLE_CLIENT_SECRET` (if using OAuth)

## 🔑 Secret Management

- [ ] No API keys in frontend code
- [ ] No service role key in frontend
- [ ] All sensitive operations in backend routes
- [ ] API keys properly masked in logs
- [ ] Using `lib/supabase-admin.ts` for backend only
- [ ] Using `lib/supabase-client.ts` for frontend only
- [ ] Never commit `.env.local` to git

## 🔐 Authentication & Authorization

- [ ] All sensitive routes use `protectRoute()` middleware
- [ ] JWT token verification implemented in `lib/auth-utils.ts`
- [ ] User ownership verified before returning resources
- [ ] Session tokens validated server-side
- [ ] Logout clears session properly
- [ ] Password reset tokens are time-limited
- [ ] Multi-factor authentication considered (optional)

## ✔️ Input Validation

- [ ] All email inputs validated with `sanitizeEmail()`
- [ ] All text inputs validated with `sanitizeString()`
- [ ] String length limits enforced
- [ ] UUID validation implemented
- [ ] JSON schema validation for complex objects
- [ ] No trust on client-sent data
- [ ] CSRF protection implemented (if needed)
- [ ] Query parameters validated

## 🚫 Rate Limiting

- [ ] AI route: 10 requests/minute per user
- [ ] Email route: 5 requests/minute per user
- [ ] Webhook endpoints: Idempotency checks
- [ ] Rate limit headers included in responses
- [ ] Graceful handling of rate limit violations

## 🔄 API Routes Implementation

### AI Route (`/api/ai`)
- [ ] POST method only (GET returns 405)
- [ ] Requires authentication
- [ ] Input sanitization
- [ ] OpenRouter API key not exposed
- [ ] Only text returned to client
- [ ] Error messages don't leak internal details
- [ ] Rate limiting implemented
- [ ] Response logging (no sensitive data)

### Email Route (`/api/email`)
- [ ] POST method only (GET returns 405)
- [ ] Requires authentication
- [ ] Sender email validation against whitelist
- [ ] Recipient email validation
- [ ] Subject and body sanitization
- [ ] Resend API key not exposed
- [ ] Only email ID returned to client
- [ ] Rate limiting implemented
- [ ] Failed emails logged securely

### Paddle Webhook (`/api/paddle/webhook`)
- [ ] POST method only
- [ ] Webhook signature verified
- [ ] No authentication header required (signature verified instead)
- [ ] Idempotency checks (prevents duplicate processing)
- [ ] Database transaction safety
- [ ] Webhook events logged
- [ ] Error handling doesn't leak sensitive data
- [ ] Subscription status updated atomically

## 📊 Database Security

- [ ] RLS (Row Level Security) enabled on tables
- [ ] Service role key only used in backend
- [ ] User ID validated before queries
- [ ] Prepared statements used (automatic with Supabase)
- [ ] Webhook logs table created for audit trail
- [ ] Audit logs table created (optional)
- [ ] Foreign key constraints properly set up
- [ ] Indexes created for common queries

### Required Tables Created:
- [ ] `users` table
- [ ] `webhook_logs` table
- [ ] `audit_logs` table (optional)

## 📝 Error Handling

- [ ] All async operations wrapped in try/catch
- [ ] Error responses don't expose internal details
- [ ] Consistent error response format
- [ ] Proper HTTP status codes used:
  - [ ] 200 for success
  - [ ] 400 for bad request
  - [ ] 401 for unauthorized
  - [ ] 403 for forbidden
  - [ ] 404 for not found
  - [ ] 429 for rate limit
  - [ ] 500 for server error
- [ ] Errors logged with context
- [ ] No stack traces returned to client

## 📡 API Response Safety

- [ ] No API keys in responses
- [ ] No internal IDs exposed
- [ ] No database errors returned
- [ ] No file paths disclosed
- [ ] No user emails in public responses
- [ ] Consistent response schema
- [ ] Pagination implemented for large datasets

## 🧪 Testing

### Manual Testing
- [ ] Test each API endpoint with valid input
- [ ] Test without auth header (should return 401)
- [ ] Test with invalid auth token (should return 401)
- [ ] Test rate limiting (exceed limits)
- [ ] Test with invalid input (validation fails)
- [ ] Test webhook signature verification:
  - [ ] Valid signature (should process)
  - [ ] Invalid signature (should reject)
  - [ ] Missing signature (should reject)
- [ ] Test idempotent webhook processing (same event twice)

### Unit Tests
- [ ] Validation functions tests
- [ ] Auth utilities tests
- [ ] Response format tests
- [ ] Rate limiting tests

### Integration Tests
- [ ] Full API flow with Supabase
- [ ] Webhook processing with database
- [ ] External API calls (OpenRouter, Resend, Paddle)

## 🚀 Deployment

- [ ] Environment variables set in production
- [ ] CORS properly configured
- [ ] HTTPS enforced
- [ ] Security headers added:
  - [ ] Content-Security-Policy
  - [ ] X-Content-Type-Options: nosniff
  - [ ] X-Frame-Options: DENY
  - [ ] Strict-Transport-Security
- [ ] Rate limiting configured for production
- [ ] Logging configured (Sentry, etc.)
- [ ] Monitoring set up
- [ ] Backup strategy implemented
- [ ] Disaster recovery plan

## 📋 Code Review

- [ ] No hardcoded secrets
- [ ] No console.log of sensitive data
- [ ] Consistent code style
- [ ] Error handling comprehensive
- [ ] Comments explain security-critical code
- [ ] No dead code
- [ ] Dependencies up to date

## 🔍 Security Scanning

- [ ] Run `npm audit` and fix vulnerabilities
- [ ] Check for dependency vulnerabilities
- [ ] Static analysis for common issues
- [ ] OWASP Top 10 review:
  - [ ] Broken access control
  - [ ] Cryptographic failures
  - [ ] Injection
  - [ ] Insecure design
  - [ ] Security misconfiguration
  - [ ] Vulnerable components
  - [ ] Authentication failures
  - [ ] Integrity failures
  - [ ] Logging failures
  - [ ] Server-side request forgery (SSRF)

## 📚 Documentation

- [ ] API documentation complete
- [ ] Security guide written (BACKEND_SECURITY_GUIDE.md)
- [ ] Deployment guide written
- [ ] Environment variables documented
- [ ] Error codes documented
- [ ] Database schema documented

## 🔗 Third-Party Services

### OpenRouter
- [ ] API key configured
- [ ] Rate limits understood
- [ ] Fallback model set
- [ ] Error handling for API outages

### Resend
- [ ] API key configured
- [ ] Sender email verified
- [ ] Rate limits understood
- [ ] Bounce/complaint handling (optional)

### Paddle
- [ ] API key configured
- [ ] Webhook URL configured
- [ ] Webhook secret saved
- [ ] Signature verification implemented
- [ ] All event types handled
- [ ] Test mode / Live mode separation

### Supabase
- [ ] RLS policies configured
- [ ] Backups enabled
- [ ] Monitoring enabled
- [ ] Metrics reviewed

## 📞 Monitoring & Logging

- [ ] Server logs accessible
- [ ] Error logs monitored
- [ ] Webhook logs stored
- [ ] Rate limit violations logged
- [ ] Failed auth attempts logged
- [ ] Audit trail maintained
- [ ] Performance metrics tracked
- [ ] Alerts configured for critical errors

## 🎯 Pre-Launch Checklist

- [ ] All tests passing
- [ ] No security warnings
- [ ] Load test completed
- [ ] Penetration test scheduled (recommended)
- [ ] Security headers verified
- [ ] HTTPS working
- [ ] Rate limiting working
- [ ] Database backups working
- [ ] Error handling tested
- [ ] Team trained on security procedures

## 📅 Post-Launch

- [ ] Monitor error logs daily
- [ ] Review webhook logs weekly
- [ ] Check for suspicious activity
- [ ] Update dependencies monthly
- [ ] Security audit quarterly
- [ ] Disaster recovery test quarterly
- [ ] Review rate limits based on usage

---

**Completion Status:** [ ] Not Started [ ] In Progress [ ] Complete

**Last Updated:** April 3, 2026  
**Next Review:** April 3, 2027
