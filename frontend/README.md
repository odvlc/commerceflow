# Frontend

## Table of contents

- [Purpose](#purpose)
- [Use](#use)
- [Running E2E tests](#running-e2e-tests)
    - [Native browser stack](#native-browser-stack)
    - [Docker Compose](#docker-compose)
    - [Expected results and optional copilot tests](#expected-results-and-optional-copilot-tests)
    - [Troubleshooting](#troubleshooting)
- [Place in CommerceFlow](#place-in-commerceflow)

## Purpose

The frontend is a React and TypeScript storefront. It handles Keycloak login, product browsing and search, cart and
checkout interactions, and the optional AI copilot interface.

## Use

Install dependencies with `npm ci` in this directory. Start the development server with `npm run dev`; Vite binds to
`127.0.0.1:5173`. The API base and Keycloak settings are configured in the Vite and authentication source files. For the
full local workflow, use the root [`README.md`](../README.md), which starts the required services and infrastructure.

Run `npm run build`, `npm run lint`, and `npm test` from this directory. For browser tests, follow the steps below.

## Running E2E tests

`npm run test:e2e` starts or reuses Vite on port 5173 by default. **Start the backend first.** Playwright
expects a running Keycloak realm, gateway, commerce services and seeded catalog. The tests place orders,
create a product and change stock. Use a local test environment with synthetic data.

Run all commands below from the **repository root** (`cd ..` if you are in `frontend/`). Use Node 26,
npm and Google Chrome. Install the frontend dependencies once per checkout or after lockfile changes.

```bash
npm ci --prefix frontend
```

Choose one workflow. Both use ports 8080 and 8180.

### Native browser stack

Use this workflow for a fresh, temporary database with six products and stock seeded automatically.
Check the [native prerequisites](../README.md#prerequisites), including Java 25 and the native build tools.

In **terminal 1**, prepare the tools and build the test classpath on first use. Repeat the Maven command
after a clean build removes `workflow-tests/target/test-classpath.txt` or when backend code changes.

```bash
bash scripts/bootstrap-test-tools.sh
./mvnw -B verify dependency:build-classpath -Dmdep.outputFile=target/test-classpath.txt -Dmdep.includeScope=test
```

Start the harness in the same terminal and leave it running.

```bash
bash scripts/browser-stack.sh
```

Wait for this line before launching Playwright.

```text
BROWSER_STACK_READY gateway=http://localhost:8080 keycloak=http://localhost:8180
```

In **terminal 2**, run the suite. Playwright handles Vite automatically.

```bash
npm run --prefix frontend test:e2e
```

When finished, run `touch .cache/verification/browser-stop` in terminal 2. Wait for terminal 1 to exit
before restarting or switching to Compose. Shutdown ends the temporary database session.

### Docker Compose

Start Docker with Compose and have Python 3.12+ available. The startup script builds the storefront,
creates `infra/.env` if missing and waits for service health checks.

```bash
bash scripts/compose-up.sh --ai=off
```

On a fresh stack, seed the six demo products. **Skip this step if already seeded.** Rerunning it resets
their available stock to 25. Compose retains orders, products and stock changes across runs.

```bash
python3 scripts/demo.py seed
```

Point Playwright at the built storefront on port 3000. Setting `E2E_BASE_URL` disables Vite startup.

```bash
E2E_BASE_URL=http://localhost:3000 npm run --prefix frontend test:e2e
```

To stop the commerce stack and retain its data, run `docker compose -f infra/compose.yaml --profile full stop`.

### Expected results and optional copilot tests

The default suite should report **4 passed, 4 skipped**. The storefront tests cover checkout and decline
compensation, search and mobile layout, administrator stock management, and support access.
The four copilot tests skip unless Playwright receives `AI_ENABLED=true`.

For all eight tests, follow [steps 1–4 of the local AI guide](../docs/run-and-demo.md#1-check-prerequisites)
to prepare models, start Compose with `--ai=host`, seed a fresh catalog and import knowledge. Then run
the following against that stack.

```bash
AI_ENABLED=true E2E_BASE_URL=http://localhost:3000 npm run --prefix frontend test:e2e
```

### Troubleshooting

If Playwright cannot find **The collection**, **Sign in** or `.product-card`, inspect the first failure's
`frontend/test-results/<test-name>/error-context.md`. The app checks the Keycloak session before React
renders. If port 8180 refuses the connection, Chrome can show its own error page and later locator waits
can time out. Check both endpoints before changing selectors or timeouts.

```bash
curl -fsS http://localhost:8180/realms/commerceflow/.well-known/openid-configuration
curl -fsS http://localhost:8080/actuator/health/readiness
```

Keycloak should return realm metadata and the gateway should report `UP`. If either fails, check the
harness logs or run `docker compose -f infra/compose.yaml --profile full ps`. If the storefront loads
but products are missing, check the Compose seed step and Elasticsearch health. Keep Playwright traces
private because they can include session cookies and authorization headers.

## Place in CommerceFlow

The browser talks to backend APIs through the API Gateway. Keycloak handles sign-in with the browser's PKCE flow;
backend services validate tokens and enforce resource permissions. The frontend is built and served separately from the
Java Maven modules.
