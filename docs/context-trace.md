# Follow one local request

From an app with a Web recording, choose the numeric `request_id` of a
completion. Use the route you would pass to `vamp context --route`.

```sh
vamp context --route 'GET /api/v1/posts/42' --trace 57
vamp context --route 'GET /api/v1/posts/42' --trace 57 --events tmp/run.jsonl --json
```

Vamp compiles the current app and asks its router to match the method and
path. The completion must have the same method and declared route pattern.
For example, the route above might match `/api/v1/posts/{id}`. A recording
cannot distinguish post 42 from post 43. The request ID selects the request.
Use a single run per file since IDs can repeat after restart.

The first line gives the request, status, duration and current handler.
Web's worker and database timings appear first, then service events in file
order. Job IDs and attempt numbers distinguish a failed delivery from a
successful retry. Durations can overlap. Missing records can mean recording
was disabled or a channel dropped events.

For a reported mailer or job failure, Vamp looks for the generated source
and its matching test. Otherwise it suggests the route's request test, then
the resource's test. A stale path or symlink does not hide a valid fallback.
Generated engines can use `app/engines/NAME/engine_tests.blood`. Run that command
to start a reproduction with test data. Vamp does not replay the request,
send mail or rerun a job.

## Make a recording

Generated apps do not record by default. In a local test, use
`vamp_web.Instrumentation.Recording(logs, catalog)` with the app's route
catalog. Drain the completion channel after the request and write one
`std.json.encode(row)` per line to `tmp/requests.jsonl`. In Journal,
`vamp_server.write_logs_until` emits completion lines to standard error.
Copy only the Web records to a fresh file. Avoid general application logs.
The [CLI smoke test](../dev/framework/test/context_trace_smoke_tests.blood)
shows how to capture a completion and inspect it in a generated app.

Web 0.0.19 supplies completions with optional worker and database spans.
On Web builds that also provide `vamp_web.ServiceEvents.Recording`, append
the encoded `ServiceEvent` and `ServiceFailure` rows from the same run.
Use `key.services()` on the request and the linked lease's
`service_trace()` in the worker. Traced enqueues use the app's optional
job trace table. An unlinked worker has request ID zero and is excluded.

Here is a minimal recording for the example route.

```jsonl
{"request_id":57,"trace_id":"local-0-57","method":"GET","route":"/api/v1/posts/{id}","status":200,"elapsed_ns":56000,"spans":[{"operation":"database","parent_id":57,"elapsed_ns":18000}]}
{"trace":{"request_id":57,"job_id":1,"attempt":0},"operation":"Enqueue","result":"Succeeded","elapsed_ns":7200}
{"trace":{"request_id":57,"job_id":1,"attempt":1},"operation":"Mail","result":"Failed","elapsed_ns":22000}
{"trace":{"request_id":57,"job_id":1,"attempt":1},"operation":"Mail","severity":"Warning","handled":true,"source":"app/mailers/weekly.blood"}
```

## Limits and privacy

- The recording must be a regular UTF-8 `.jsonl` file under the app's
  `tmp/` directory. Symlinks are rejected. The file limit is 1 MiB and
  the line limit is 16 KiB.
- The response excludes parameter values, raw trace and parent IDs, error
  text, event source strings, SQL, addresses and payloads. Keep recordings
  private. The route argument can appear in shell history and process lists.
- `data.trace` contains the matched declaration, HTTP status, nanosecond
  duration, steps, failure report count and omitted step count. `next`
  contains the suggested test when one exists. Use `--limit` to show fewer
  steps. Output is capped at ten steps and 2 KiB of JSON.
- A successful inspection exits 0 even when the recorded HTTP request
  failed. Missing, ambiguous or mismatched requests and unreadable or
  malformed recordings exit 1. Invalid options exit 2. Omit `--trace` to
  browse source locations with `--field`, `--explain` or `--cursor`.
