# Supabase Kubernetes Troubleshooting: Kong API Gateway CrashLoopBackOff

## Problem
- Supabase Studio/API returned 500 errors.
- Kong API gateway pod was in CrashLoopBackOff state.
- Liveness probe failed with HTTP 401 Unauthorized.
- Helm upgrades failed with parse errors and probe conflicts.

## Root Causes
1. **Kong liveness/readiness probe was set to HTTP GET /status, which required authentication, causing 401 errors.**
2. **Helm template applied probes to all containers, not just the main Kong container, causing conflicts if sidecars/init containers were present.**
3. **Invalid or misplaced environment variable blocks in values.yaml and deployment template.**
4. **YAML/Helm block endings were missing or extra, causing parse errors.**

## Fixes Applied
1. **Changed Kong liveness/readiness probes to use a TCP socket check on port 8000 instead of HTTP GET.**
2. **Ensured only the main Kong container receives the probe blocks in the deployment template.**
3. **Removed invalid environment variable blocks (e.g., KONG_PASSWORD with valueFrom) from values.yaml.**
4. **Fixed all YAML/Helm block endings in the deployment template to resolve parse errors.**
5. **Re-applied the Helm chart after each fix, confirming Kong pod became healthy and logs showed no errors.**

## Verification
- Kong pod is now running and healthy.
- No more CrashLoopBackOff or probe errors.
- Supabase Studio/API endpoints are accessible.

## Notes
- If you see multiple Kong pods (e.g., `supabase-kong-78885684bd-hbrlt` and `supabase-supabase-kong-7b6bd478b7-xvx7t`), the one named `supabase-supabase-kong-*` is managed by the Helm chart and is the main API gateway. The other (`supabase-kong-*`) may be a legacy or duplicate deployment and can usually be deleted if not needed.

---

**For future troubleshooting:**
- Always check pod logs and probe status for root cause.
- Ensure only the main container receives probes in multi-container pods.
- Validate all YAML/Helm blocks are properly closed.
- Remove or fix any invalid environment variable blocks.
