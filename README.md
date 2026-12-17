# Load Tester

A web page for load tests against the shop (`java-microservices-app-fixed`): number of threads, duration
in minutes, ramp-up, think time, a requests-per-second ceiling, a request timeout, and the endpoints to
call. It shows requests per second, errors and latency live, per endpoint.

It is a separate project on purpose. It runs as its own Compose project (`load-tester`) and calls the
shop only through the shop's published ports, so its container, logs and code are never taken for part
of the shop by anything that watches the shop (logs, metrics, its project graph).

## Start

The shop must be running first (`docker compose up -d` in `java-microservices-app-fixed`), publishing
ports 8081-8084.

```bash
docker compose up -d --build
```

Open http://localhost:8089. Nothing is sent until you click **Start load test**; after a restart the page
shows `IDLE`.

Stop the load tester (the shop keeps running):

```bash
docker compose down
```

## Use

1. **Test settings**

   | Field | Meaning |
   |---|---|
   | Threads | Requests in flight at once. Each thread sends, waits for the answer or the timeout, pauses for the think time and sends again |
   | Duration (minutes) | How long the test runs, ramp-up included |
   | Ramp-up (seconds) | The threads start one after another over this time |
   | Think time (ms) | Pause of each thread after every answer; 0 = heaviest load |
   | Max requests / second | Ceiling over all threads; 0 = the server's ceiling (`LOADTEST_MAX_RPS`) |
   | Request timeout (ms) | No answer by then counts as a timeout |

2. **Endpoints.** Tick ready-made requests or add custom ones (service, method, path, JSON body, weight).
   Each request picks one ticked endpoint at random, by weight. In a path or body, `{{rand:1-10}}` becomes
   a random number and `{{customer}}` a customer name. The `GET` ones only read; `POST /api/checkout`
   (marked *writes data*) places real orders and uses up stock, then answers 409 until restocked.
3. **Start load test.** The page shows time, threads sending, requests per second, totals, errors (5xx,
   timeouts, connection errors) and p95 latency; charts of requests, errors and latency per second; a
   table per endpoint; and the latest error messages. **Stop** ends a test early; otherwise it ends when
   its time is up. The page remembers your settings in the browser.

Only one test runs at a time.

## Limits

No test can go past these (the page shows them under each field). Set them in a `.env` file next to
`docker-compose.yml`, then `docker compose up -d`:

| Variable | Default | |
|---|---|---|
| `LOADTEST_MAX_THREADS` | 200 | Most threads a test may use |
| `LOADTEST_MAX_DURATION_MINUTES` | 60 | Longest test |
| `LOADTEST_MAX_RPS` | 2000 | Requests per second over all threads; 0 = no ceiling |
| `LOADTEST_MAX_TIMEOUT_MS` | 30000 | Longest request timeout |
| `LOADTEST_CPUS`, `LOADTEST_MEMORY` | 0.5, 384m | The container's own CPU and memory limits |
| `LOADTEST_PORT` | 8089 | Host port of the page |
| `INVENTORY_BASE_URL`, `ORDER_BASE_URL`, `PAYMENT_BASE_URL`, `SHIPPING_BASE_URL` | `http://host.docker.internal:8081`..`8084` | Where the shop services are |

A test can call only those four services: it names one of them and a path, never a host.

## Keeping it out of the observability platform

The platform's log collector reads every Compose project on the host except those in
`OBS_EXCLUDE_STACKS`. Add this project's name there so its logs are not collected at all:

```bash
OBS_EXCLUDE_STACKS=observability,pnog-collectors,load-tester \
  docker compose -f infra/collector/docker-compose.collectors.yml up -d
```

(run from the platform's folder).

## API

| Method | Path | |
|---|---|---|
| GET | `/api/load-test/config` | Limits, services and ready-made endpoints |
| GET | `/api/load-test` | The running or last test: state, totals, per endpoint, chart, latest errors |
| POST | `/api/load-test/start` | Start a test (body: the settings and endpoints; 400 if outside the limits, 409 if one is running) |
| POST | `/api/load-test/stop` | Stop the running test |

```bash
curl -X POST localhost:8089/api/load-test/start -H 'Content-Type: application/json' -d '{
  "threads": 50, "durationMinutes": 5, "rampUpSeconds": 30, "thinkTimeMs": 0,
  "requestsPerSecond": 0, "timeoutMs": 10000,
  "endpoints": [ { "service": "inventory-service", "method": "GET", "path": "/api/items", "weight": 1 } ] }'
```

## Run without Docker (JDK 17+ and Maven)

```bash
mvn spring-boot:run
```

The defaults then point at `http://localhost:8081`..`8084`.
