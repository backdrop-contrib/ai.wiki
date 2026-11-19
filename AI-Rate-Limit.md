# AI Rate Limit

Limit how many AI requests can run in a time window across the site, per
provider, or per user. Limits apply to calls through the shared AI API.

Enable AI Rate Limit. With `administer site configuration`, open
`admin/config/ai/ai-rate-limit` and enable rate limiting. Set the global
request count and window. Add provider limits and a per-user limit if
needed. A per-user limit of zero disables that check.

When a request is blocked, inspect current usage on that form and check
watchdog for the affected scope. The **Bypass AI rate limits** permission
exempts the assigned roles.

[Return to AI](Home)
