# webscraper-monitor

Health monitoring for web scrapers without asking developers to instrument their code.

Scrapers break silently: a site changes its layout, a selector stops matching, and the job keeps "succeeding" with empty data. This project wraps Selenium's `WebDriver` so that every navigation and element lookup becomes an OpenTelemetry span. A scraper written against the wrapper is traced automatically, and a dashboard shows each scraper's runs, failures and timings.

This was the basis of my undergraduate thesis in Computer Science at UFCG, *Monitoring the health of web scrapers with OpenTelemetry*, and grew out of observability research I did at VTEX Lab.

## How it works

```
scraper-service (Node.js + Selenium)
   └─ InstrumentedWebDriver  →  OpenTelemetry SDK  →  OTel Collector
                                                       ├─ Grafana Tempo (traces)
                                                       └─ Prometheus (metrics)
monitor (Next.js dashboard)  ←  scraper-service API  ←  Tempo queries
```

- **`scraper-service/src/wrappers`**: `BaseWrapper` opens a root span per scraper run; `InstrumentedWebDriver` mirrors the `WebDriver` API (`get`, `findElement`, `findElements`, `quit`) and records a child span for each call, marking it as an error when it fails.
- **`scraper-service`**: Express API that registers scrapers, runs them on a schedule (`node-cron`) and reads trace details back from Tempo.
- **`monitor`**: Next.js + Tailwind dashboard with run counts, recent traces and a form to add scraper instances.
- **`infra`**: Docker Compose stack with the OpenTelemetry Collector, Grafana Tempo, Prometheus and Grafana.

## Run locally

Requirements: Docker, Node.js and Chrome.

```bash
make infra-up             # Collector, Tempo, Prometheus and Grafana
make scraper-service-up   # API and scheduled scrapers
make monitor-up           # dashboard on http://localhost:3001
```

Stop the stack with `make infra-down`.

## Stack

TypeScript · Node.js · Express · Selenium WebDriver · OpenTelemetry · Grafana Tempo · Prometheus · Docker · Next.js · Tailwind CSS

## License

MIT
