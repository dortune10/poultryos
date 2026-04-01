# Incident Response


PoultryManager OS
Incident Response & Monitoring Plan
Alerting thresholds, on-call runbooks, and SLAs for production operations
Version 2.0  —  March 2026  —  CONFIDENTIAL
Companion document to PRD v2.0 and App Spec v2.0

Overview
This document defines what gets monitored, what triggers an alert, who gets paged, and what they do when they are. A farmer losing data during an offline sync failure is a business-critical event — this plan ensures the engineering team can detect and resolve issues before they impact farm operations.

1. Monitoring Stack
Tool
Purpose
Free Tier
Supabase Dashboard
Database query performance, storage usage, function invocations
Included
Supabase Logs Explorer
Edge Function logs, auth events, realtime events
Included
Sentry (Frontend)
PWA JavaScript errors, performance, offline sync failures
Free up to 5K errors/month
Sentry (Edge Functions)
Deno Edge Function errors with stack traces
Same quota
Uptime Robot
External uptime monitoring for PWA, Edge Functions, Supabase
Free for 50 monitors
Africa's Talking Dashboard
USSD session success rate, SMS delivery rate
Included
Twilio Monitor
WhatsApp message delivery status, bot error logs
Included
Logflare (via Supabase)
Structured logging aggregation
Included with Supabase

2. Alert Severity Levels
Level
Name
Response Time
Examples
Who Gets Paged
P0
Critical
Immediate (< 15 min)
Supabase down, all users locked out, data loss occurring, HPAI notification failure
On-call engineer + CTO
P1
High
< 1 hour
USSD handler down (farmers can't log), WhatsApp bot silent for > 30 min, payment webhook failing
On-call engineer
P2
Medium
< 4 hours
AI scanner 500 errors, weather cache stale > 2 hours, >10% sync failures
On-call engineer (non-urgent)
P3
Low
Next business day
Single user auth issue, slow report generation, minor UI bug
Engineering Slack channel

3. Key Metrics & Thresholds
Metric
Normal
Warning
Critical
Alert
USSD handler response p95
< 2s
2–4s
> 4s
P1 — farmers timing out
WhatsApp bot response p95
< 10s
10–20s
> 30s
P1 — messages going unanswered
Supabase API p95
< 200ms
200–500ms
> 1s
P2 — dashboard feels slow
Daily sync failure rate
< 1%
1–5%
> 5%
P1 — farms losing data
AI scan error rate
< 2%
2–10%
> 10%
P2 — scanner unreliable
Supabase storage used
< 70%
70–85%
> 85%
P2 — approaching limit
Edge Function cold starts per hour
< 5
5–20
> 20
P3 — performance degradation
Paystack webhook delivery
100%
< 100% (investigate)
Missing webhooks > 5 min
P1 — subscription activation failing
OpenAI API error rate
< 1%
1–5%
> 5%
P2 — log extraction unavailable
Offline sync queue depth (per farm)
< 100 records
100–500
500+
P2 — farm way behind on sync

4. On-Call Runbooks
4.1 P0: Supabase Database Down
Confirm: Check https://status.supabase.com for active incidents
Immediate: Post in #incident channel: 'P0 ACTIVE: Supabase down at [time]. All server-side writes failing. PWA offline mode active.'
User communication: Post status page update. Do NOT send mass notifications until confirmed > 30 min outage.
If Supabase restores: Trigger manual sync for all farms with pending_sync records > 30 min old.
Post-mortem: Required for all P0 incidents within 48 hours.

4.2 P1: USSD Handler Returning Errors
Check Africa's Talking dashboard for delivery failures
Check Supabase Edge Function logs: /functions/ussd-handler last 100 invocations
Common causes: (a) Edge Function cold start timeout — redeploy function. (b) DB connection pool exhausted — check pg_stat_activity. (c) Africa's Talking IP blocked — check firewall rules.
Fallback: Africa's Talking has a 3-retry automatic mechanism — farmers will get delayed responses, not silence.
If > 30 min down: Send SMS via AT bulk SMS: 'PoultryManager USSD is temporarily unavailable. Please use WhatsApp or the app to log data.'

4.3 P1: WhatsApp Bot Silent
Check Twilio Console → Monitor → Errors for webhook failures
Check Supabase Edge Function logs: /functions/whatsapp-bot
Common causes: (a) Webhook URL changed after redeployment — update in Twilio. (b) Twilio auth token rotated — update env var. (c) wa_sessions table locked — check pg locks.
If Twilio is the issue: 360dialog is the fallback — switch TWILIO_ACTIVE=false, 360DIALOG_ACTIVE=true in feature flags.

4.4 P2: Sync Failure Rate > 5%
Query sync_logs table: SELECT status, count(*) FROM sync_logs WHERE created_at > now()-interval '1 hour' GROUP BY status
Look for pattern: specific table, specific farm, specific device
Common causes: (a) RLS policy blocking a new user role. (b) Schema migration not applied. (c) Conflict resolution loop.
Resolution: Fix root cause. Manually trigger re-sync for affected farms via admin panel.

5. Data Backup & Recovery
Backup Type
Frequency
Retention
Location
Supabase automated backup
Daily (Pro plan)
7 days (Pro) / 30 days (Team)
Supabase managed
Point-in-time recovery
Continuous (Pro+ plan)
2 days
Supabase managed
Manual export (critical tables)
Weekly via pg_dump
90 days
S3-compatible storage
Storage bucket backup
Daily
30 days
Cross-region copy

Recovery Time Objectives
Scenario
RTO (Recovery Time)
RPO (Data Loss)
Supabase region outage (full failover)
4 hours
< 1 hour (last backup)
Accidental table DROP
30 minutes
Point-in-time (Pro plan: 0)
Corrupted migration
1 hour
Previous migration state
Storage bucket deletion
2 hours
Last daily backup

6. Security Incident Response
6.1 Suspected Data Breach
IMMEDIATELY: Rotate Supabase service role key and all third-party API keys
Check Supabase auth logs for unusual access patterns (time of day, IP, volume)
Check audit_logs table for unauthorized data access
Revoke all active sessions: Supabase Dashboard → Authentication → Users → Revoke all
NDPR (Nigerian Data Protection Regulation) breach notification: Required within 72 hours if personal data affected
Notify affected farmers: Send WhatsApp/SMS to farms where data was accessed

6.2 Compromised API Key
Rotate key immediately via the service's dashboard
Update Supabase Edge Function environment variables
Redeploy all Edge Functions to pick up new key
Review audit_logs for any unusual API usage in the past 30 days

PoultryManager OS — Incident Response & Monitoring Plan
Classification: CONFIDENTIAL  |  Version: 2.0  |  March 2026
