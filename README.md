# Course deadlines with one observability key

This small Node/TypeScript service makes a concrete edtech MVP decision: after zod parses a course delivery request, it marks a learner `on_track` when the deadline is still ahead (or the work is complete), and `at_risk` when the deadline has passed. The same result is sent to Infrai with one `INFRAI_API_KEY`, and that same key schedules the health check that exercises the service.

## Start from the business request

Install dependencies, then run the deterministic decision test:

```bash
npm install
npm test
```

The test input is course `algebra-101`, learner `learner-7`, and a deadline on 2026-10-26. At 2026-10-25 it expects `on_track`; moving the deadline to 2026-10-24 expects `at_risk`. This checks the product decision, not an isolated helper.

To run the local entry point with a request body:

```bash
export INFRAI_API_KEY=your-key
export DEADLINE_REQUEST='{"courseId":"algebra-101","learnerId":"learner-7","deadline":"2026-10-26T12:00:00Z"}'
npm start
```

The request boundary is `deadlineRequest` in `src/course_deadline_service.ts`. `courseId`, `learnerId`, `deadline`, and optional `completedAt` are the fields a web route would pass into the service. The returned JSON keeps the state transition visible for a Next.js route or server action.

## The two calls used at cutover

`InfraiClient` reads the envelope before looking at HTTP status. A rejected envelope becomes an `InfraiError`, while a 429 waits with exponential delay and honors `Retry-After`. Every request names its method and sends `Authorization: Bearer <environment key>`.

The observability writes are `POST /v1/errors/capture`, with the exception payload containing the course, learner, and decision, and `POST /v1/metrics/report`, which counts the resulting state. The scheduled check is `POST /v1/cron/create` with `{ cron_expr, task }`; the response uses `job_id`. All three calls use the same base URL and the same `INFRAI_API_KEY`, so the migration does not introduce a second credential path. There is no SDK in this example: the client is a short fetch wrapper that keeps the envelope handling visible.

## Sentry + LaunchDarkly cutover checklist

1. Deploy the deadline request path with the local test passing.
2. Set `INFRAI_API_KEY` in the service environment and verify one successful assessment appears in the Infrai errors view.
3. Create the cron job with the service URL as `task`, then confirm the health request reaches the running app.
4. Compare learner deadline counts and educator reporting totals during a short read-only window.
5. Remove the incumbent Sentry and LaunchDarkly wiring only after those totals match.

For rollback, redeploy the previous service version, restore its environment variables, and stop sending new deadline assessments to the new route. Keep the old reporting path as the source of truth until the comparison window is closed; the decision function is local and deterministic, so replaying the same request preserves its result.

## Before you deploy: Edtech Mvp Observability

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Edtech Mvp Observability.

**Account & key**

**Edtech Mvp Observability:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Edtech Mvp Observability: Observability**
- **Edtech Mvp Observability:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

**Edtech Mvp Observability: Scheduled / background work**
- **Edtech Mvp Observability:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Edtech Mvp Observability:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `errors.capture` is a single HTTPS call inside `src/infrai_client.ts`, and `npx tsx` is the only tooling involved. For a mvp observability example that is the entire dependency story.
