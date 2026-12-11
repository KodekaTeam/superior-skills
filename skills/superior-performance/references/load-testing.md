# Load Testing

Use this guide when the request concerns behavior under traffic, capacity, contention, or a performance target. Load tests complement functional and integration tests: each proves different properties. Do not add a load-testing tool or run a traffic experiment for every change.

## Set the question and safe boundary

- Define the user journey or operation, expected traffic, relevant deployment and data shape, and the capacity or performance question. Reuse the project's existing harness and targets when appropriate; otherwise select a suitable tool such as [k6](https://grafana.com/docs/k6/latest/testing-guides/api-load-testing/), without making it mandatory.
- Prefer an isolated, representative environment and synthetic or authorized sanitized data. Identify dependencies, paid services, queues, emails, and other side effects; stub them when the test does not need them and disclose the resulting coverage limit. Keep credentials out of scripts and results.
- Before generating load on production, shared, or third-party systems, obtain explicit authorization for the target, workload, duration, and impact. Define monitoring, owner, stop conditions, cleanup, and a rollback or recovery path. If authorization or a safe environment is unavailable, prepare a plan and report the test as not run.
- Agree on relevant metrics and acceptance thresholds from an existing objective or accepted requirement; label estimates as provisional. Do not invent universal traffic levels or promise production capacity from a smaller environment.

## Design a representative workload

Start with a low-load smoke run to verify the harness, credentials, assertions, and test data. Choose only the scenarios that answer the question: typical sustained traffic for a baseline; a peak or spike for surge response; a bounded stress test for a requested capacity limit; or a longer soak when degradation over time is a concern. Define ramp-up, steady duration, ramp-down, concurrency or arrival rate, request mix, data distribution, cache state, and user think time where relevant.

Choose between a fixed-concurrency model and an arrival-rate model based on the real workload: fixed concurrency may reduce generated request rate as responses slow, whereas an arrival-rate model needs sufficient generator capacity to sustain scheduled work. Record intended and achieved traffic, and monitor generator saturation, skipped or dropped iterations, retries, and timeouts. Investigate whether missing work reflects test-generator limits or system slowdown; do not silently exclude failures or stalled work from latency results.

## Measure and interpret

Measure successful completed throughput alongside error and timeout rates, response-time distributions and tail percentiles, and relevant resource saturation or queue depth. Track correctness and security behavior under load, including rate limiting, data integrity, and idempotency when applicable. Correlate observations with server and dependency metrics rather than attributing a bottleneck to one component by guesswork.

Compare runs using compatible workload, configuration, environment, and duration. Account for warmup, noise, cache behavior, resource limits, and test-generator capacity. Report whether the agreed threshold passed, failed, or remains inconclusive; a short smoke run or a single local result does not establish production readiness. Keep negative functional tests as well, since a successful load test does not establish authorization or correctness on its own.

## Handoff

Record the revision, environment, tool and scenario, data and traffic shape, duration, metrics and thresholds, achieved load, errors, observed bottlenecks, and limitations. State what was actually run versus planned, any dependency or production differences, and the safe next step. Do not claim a tested maximum outside the workload or environment measured.
