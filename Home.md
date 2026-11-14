**По-русски:** [Russian](Russian)

# ISPF

**One self-hosted system for a plant.** Devices on the network, operator screens, alarms, history, production accounting, and the workflows between them. Same object tree, same API, same console — on your server or in your cloud.

This wiki is a short map for readers. The text that ships with the code lives in the repository and is the source of truth:

- English (canonical): [docs/en](https://github.com/iot-solutions-ru/ispf/tree/main/docs/en) · [catalog](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/readme.md)
- Russian mirror: [docs/ru](https://github.com/iot-solutions-ru/ispf/tree/main/docs/ru) · [каталог](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/readme.md)
- Website: [ispf.ai](https://ispf.ai) · Demo: [demo.iot-solutions.ru](https://demo.iot-solutions.ru/) · Code: [iot-solutions-ru/ispf](https://github.com/iot-solutions-ru/ispf)

Links below point at `main`. A release matches the docs in that release tag.

![ISPF operator HMI](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-operator-hmi.png)

## The idea

A device, a dashboard, an alert rule, a correlator, and a BPMN workflow are nodes of one tree. You talk to all of them the same way.

| Piece | Where it lives |
| --- | --- |
| Tags, screens, alarms, workflows | One object tree (`root.platform…`) |
| Orchestration and twin logic | A **SINGLETON** hub (one per solution) or an **INSTANCE** twin |
| Sensors, PLCs, simulators | **DEVICE** children: driver and telemetry |
| Operator UI for a site | A React app at `/apps/<appId>/`, installed as a ui-pack |
| How a solution leaves the laptop | `ispf pack` / bundle deploy, or Application Git |

Business logic stays on the platform: models, variables, events, functions, and workflows. Solutions are declarative configuration, shipped as a bundle.

Deeper: [Architecture](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/architecture.md) · [Object model](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/object-model.md) · [Application principles](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/application-principles.md)

## 60 seconds

| Question | Answer |
| --- | --- |
| Where does my solution live? | The object tree, one runtime |
| Where does logic go? | SINGLETON hub or INSTANCE twin |
| How do I ship? | Bundle (`ispf pack` / deploy) and an optional ui-pack |
| What should I watch for? | Heavy widget logic, an MQTT event journal on a flood topic, binding write/activate cycles — [anti-patterns](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/anti-patterns.md) |

Learning map (first hour, first solution, by role): [Learn ISPF](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/learn.md).

## Try it (about 15 minutes)

1. Download `ispf-*-portable.zip` from [Releases](https://github.com/iot-solutions-ru/ispf/releases) (JDK 25).
2. Unzip, then `start.bat` (Windows) or `./start.sh` (Linux / macOS). The portable build uses an embedded H2 database. PostgreSQL is not required.
3. Open http://localhost:8080 and sign in as `admin` / `admin`.
4. Operator screens (same UI, no admin tree): http://localhost:8080?mode=operator
5. Walk the seeded demo: `devices.demo-sensor-01` → the temperature alert rule → `dashboards.demo-sensor`.

From source, a container image, and the next clicks: [Getting started](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/getting-started.md#try-ispf-15-minutes).

## Where to go next

| I am… | Read |
| --- | --- |
| Learning or teaching | [Learn ISPF](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/learn.md) |
| Trying the product | [Getting started](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/getting-started.md) → [Operator guide](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/operator-guide.md) |
| Building a solution | [Solution developer guide](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/solution-developer-guide.md) · [Applications](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/applications.md) · [External AI IDE](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/external-ide.md) |
| Wiring OT / drivers | [Drivers](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/drivers.md) |
| Building HMI / SCADA | [Dashboards](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/dashboards.md) · [SCADA](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/scada.md) · [Widgets](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/widgets.md) |
| Writing expressions | [Expression language](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/expression-language.md) · [Bindings](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/bindings.md) |
| Alarms and workflows | [Automation](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/automation.md) · [Workflows](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/workflows.md) |
| Deploying or operating | [Deployment](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/deployment.md) · [Security](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/security.md) |
| Contributing to the core | [Getting started — Contribute](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/getting-started.md#contribute-local-dev--qa) · [Testing](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/testing.md) · [ADRs](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/decisions/readme.md) |

Full catalog, with status tags: [docs/en/readme.md](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/readme.md).

## What actually runs

**Field and IoT.** Driver packs for Modbus, OPC UA, S7, MQTT, SNMP, BACnet, IEC-104, DNP3, JDBC, and a long tail of lab codecs. Maturity, protocol by protocol: [drivers](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/drivers.md).

**SCADA and HMI.** Mimic editor in the browser, symbols bound to variables, and a command back to the device from the same screen. Dashboards for trends, tables, maps, and spreadsheets. Operator mode is those screens without the admin tree. [SCADA](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/scada.md) · [Dashboards](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/dashboards.md)

**Alarms and shift work.** A CEL condition on a variable fires an event. A correlator can start a BPMN workflow. The workflow waits on an operator, calls a function, or branches. [Automation](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/automation.md) · [Workflows](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/workflows.md)

**History.** The screen reads the last value. Trends and shift reports read the historian. Local profile is a file H2 database. In production the hot tier is PostgreSQL/Timescale, the warm tier is ClickHouse, and cold export is Parquet. [Historian tiers](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/historian-tiers.md)

**MES and twins.** Lines, shifts, OEE, batches, and dispatch are configuration on the tree. An INSTANCE hub is a twin with its own logic (a farm, a warehouse, a store, a plant). Its operator UI is a ui-pack. [MES](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/mes.md) · [Marketplace](https://marketplace.ispf.ai)

**Assistant.** You write the task in the console. The agent lays out devices, screens, and rules, shows each step, and waits for an OK before it writes. [AI development](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/ai-development.md)

## Repository

```text
packages/          Core, CEL, drivers, server (Spring Boot)
apps/web-console/  React admin and operator UI
examples/          Demos, MES and HVAC references, labs
docs/en, docs/ru   Canonical English and Russian docs
deploy/            Compose, VPS, edge
```

Stack: Java 25, Spring Boot 4, React 19, PostgreSQL. License: [GNU AGPL v3](https://github.com/iot-solutions-ru/ispf/blob/main/LICENSE), with an optional [commercial dual-license](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/license.md).
