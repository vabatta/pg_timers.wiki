Practical patterns for using pg_timers.

## Session Expiry

Delete a session if it's still inactive after 30 minutes:

```sql
SELECT timers.schedule_in('30 minutes',
  $$DELETE FROM sessions WHERE id = 'abc' AND last_active < now() - interval '30 minutes'$$);
```

## Deferred Cleanup

Remove an unverified user 24 hours after signup. Cancel if they verify in time:

```sql
-- On signup
INSERT INTO users (id, email, verified) VALUES (42, 'a@b.com', false);
SELECT timers.schedule_in('24 hours',
  $$DELETE FROM users WHERE id = 42 AND verified = false$$)
  AS timer_id \gset

-- Later, on verification
UPDATE users SET verified = true WHERE id = 42;
SELECT timers.cancel(:timer_id);
```

## Scheduled Notifications

Send a NOTIFY at a specific time — useful with LISTEN/NOTIFY consumers:

```sql
SELECT timers.schedule_at('2026-03-05 09:00:00',
  $$NOTIFY reminders, 'standup in 5 minutes'$$);
```

## Delayed Retry

Retry a failed job after a backoff period:

```sql
SELECT timers.schedule_in('5 minutes',
  $$SELECT retry_failed_job(123)$$);
```

## Temporary Access

Grant a role, then revoke it automatically after 1 hour:

```sql
GRANT analyst TO intern;
SELECT timers.schedule_in('1 hour',
  $$REVOKE analyst FROM intern$$);
```

## Batch Processing

Trigger a batch job at a specific time every day (schedule the next one from within the action):

```sql
SELECT timers.schedule_at('2026-03-05 02:00:00', $$
  CALL run_nightly_aggregation();
  SELECT timers.schedule_in('24 hours', current_query());
$$);
```

## Shard-Aware Timers (Citus)

Use `shard_key` to colocate timers with the rows they act on:

```sql
SELECT timers.schedule_in('10 minutes',
  $$UPDATE orders SET status = 'expired' WHERE id = 9001 AND tenant_id = 7$$,
  7);  -- shard_key = tenant_id

SELECT timers.cancel(timer_id, 7);  -- must match shard_key
```

## Monitoring

```sql
-- Pending timers due in the next minute
SELECT id, fire_at, scheduled_by, action
FROM timers.timers
WHERE status = 0 AND fire_at < now() + interval '1 minute'
ORDER BY fire_at;

-- Recent failures
SELECT id, scheduled_by, error, fired_at
FROM timers.timers
WHERE status = 2
ORDER BY fired_at DESC
LIMIT 10;

-- Status summary
SELECT
  CASE status WHEN 0 THEN 'pending' WHEN 1 THEN 'fired'
              WHEN 2 THEN 'failed'  WHEN 3 THEN 'cancelled' END,
  count(*)
FROM timers.timers
GROUP BY status ORDER BY status;
```
