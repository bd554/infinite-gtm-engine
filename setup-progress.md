# GTM Setup Progress for Infinite IT Solutions

## ✅ Completed

### Part 1: Business Configuration
- [x] Business config updated in `src/config/business.ts`
- [x] Email updated to: bd@infiniteitindia.com
- [x] Focus: Real Estate, Solar (UK, US, UAE, Australia)
- [x] Services: AI Calling Agents, Automation, SEO, Video, Web/App Dev
- [x] ICP: Founders of businesses (50+ employees) that scale with AI/automation
- [x] Min deal: $800/month
- [x] Search terms in `docs/guide/my-searches.md`

### Part 2: Security Keys Generated
- **INGEST_API_KEY**: `5A35785B8557E6D5486DDC5E15CA6F9F144843BC921D54E91BA00A8DFA72875E`
- **CRON_SECRET**: `40896A2C96D0BD0721C5333D08EF5B60231DD5E61043FCCBFD421FC8230733DE`

### Part 3: Vercel Deployment
- [x] Environment variables added
- [x] Database URL configured (Neon)
- [!] Need to run migrations and seed data

---

## 🔧 Required: Neon Database Setup

**Neon connection string must use unpooled format for first-time setup:**

In Neon dashboard → Connection → "Connect" → Choose "Direct" connection

Your URL should look like:
```
postgresql://user:password@host.neon.tech/database?sslmode=require
```

**NOT the pooled URL** (which has `neon.tech` but uses a different format).

---

## 📝 Action Required

### Step 1: Verify DATABASE_URL in Neon
1. Go to [Neon Console](https://console.neon.tech)
2. Your project → Connection Details
3. Copy the **Direct connection string**
4. In Vercel → Settings → Environment Variables
5. Update `DATABASE_URL` with the direct connection string

### Step 2: Full Environment Variables Checklist
**All must be present in Vercel (Production):**

| Variable | Required | Your Value |
|----------|----------|------------|
| `DATABASE_URL` | ✅ | (Neon direct connection) |
| `ADMIN_EMAILS` | ✅ | `bd@infiniteitindia.com` |
| `INGEST_API_KEY` | ✅ | `5A35785B8557E6D5486DDC5E15CA6F9F144843BC921D54E91BA00A8DFA72875E` |
| `CRON_SECRET` | ✅ | `40896A2C96D0BD0721C5333D08EF5B60231DD5E61043FCCBFD421FC8230733DE` |
| `RESEND_API_KEY` | ✅ | Get from resend.com |
| `ANTHROPIC_API_KEY` | ✅ | Get from Claude/Gemini |
| `APP_URL` | ⚠️ Optional | Set after first deploy |
| `SNITCHFEED_API_KEY` | ❌ Optional | For LinkedIn/X leads |

### Step 3: Redeploy
After updating DATABASE_URL:
1. Vercel → Deployments → Redeploy latest
2. Watch build logs for `Migrations applied to DATABASE_URL`

### Step 4: Verify Health
```
GET /api/health
```
Should return: `{"ok":true,"db":true,...}`

---

## ❌ Why You're Getting 404

The app throws an error when `DATABASE_URL` is missing or invalid in production. This error might return 404 instead of showing an error message.

**Common causes:**
1. DATABASE_URL not set or wrong format
2. Resend API key missing (causes auth to fail)
3. Build failed silently

---

## 📊 Cost Summary for Infinite IT Solutions

| Tier | Monthly Cost (₹) | Monthly Cost ($) |
|------|------------------|------------------|
| Start Free | ₹2,000 | ~$22 |
| Lean (Recommended) | ₹17,000 | ~$185 |
| Full | ₹22,000 | ~$240 |

**Recommended: Lean** - gives you hourly lead automation with one paid lead tool.

---

## 🔑 Login Credentials

After successful deploy:
- **URL**: https://your-project-name.vercel.app
- **Email**: `bd@infiniteitindia.com`
- **Method**: Email link (check inbox)

Then create `.env.agent`:
```
GTM_URL=https://your-project-name.vercel.app
GTM_INGEST_KEY=5A35785B8557E6D5486DDC5E15CA6F9F144843BC921D54E91BA00A8DFA72875E
```

---

## 🔄 Next Steps After Fix

1. Test `/api/health` endpoint
2. Login with `bd@infiniteitindia.com`
3. Run `/gtm-lead-run` from Claude Desktop
4. Run `/gtm-hourly` from Claude Desktop