> **По-русски:** **[Русское руководство (Главная) →](Home)**

# ISPF — Engineer's Overview & Guide

**ISPF (IoT Solutions Platform Framework)** is a self-hosted server platform for industrial automation, SCADA, IoT monitoring, and shop-floor (MES) applications. It connects field controllers and databases, calculates derived tags, monitors alarms, records time-series history, serves operator screens, and executes BPMN workflows in a single system.

- **Full English reference in the repository:** [docs/en/readme.md](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/readme.md) · [How ISPF works](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/learn.md)
- **Website:** [ispf.ai](https://ispf.ai) · **Live demo:** [demo.iot-solutions.ru](https://demo.iot-solutions.ru/) · **Releases:** [GitHub Releases](https://github.com/iot-solutions-ru/ispf/releases)

![ISPF operator HMI](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-operator-hmi.png)

---

## 1. How ISPF works (on one concrete example)

Suppose you are automating a **pumping station** with two Modbus sensors, a high-temperature alarm (> 80 °C), a shift operator screen, and a historical archive.

Instead of stitching together five separate tools, ISPF represents every part of the station as a **node in one hierarchical object tree** (`root.platform.*`) addressed with dot-separated paths:

```text
root.platform
├── devices
│   ├── pump-01                     (DEVICE — polls Modbus registers: pressure, temperature)
│   └── pump-02                     (DEVICE — polls Modbus registers: pressure, temperature)
├── singleton-blueprints
│   └── station-controller          (SINGLETON — calculates total flow, station KPIs, SQL logs)
├── alert-rules
│   └── pump-01-overheat            (ALERT — fires an alarm event when temperature > 80 °C)
├── workflows
│   └── overheat-response           (WORKFLOW — creates a task in the operator's Work Queue)
└── dashboards
    └── station-overview            (DASHBOARD — trends, P&ID mimic, and acknowledge button)
```

1. **Equipment polling:** `pump-01` (`DEVICE`) runs the Modbus driver and updates typed **variables** (`DataRecord`).
2. **Time-series history:** variables with `historyEnabled = true` are recorded automatically (embedded H2 locally; PostgreSQL/TimescaleDB and optionally ClickHouse + Parquet in production).
3. **Calculations:** `station-controller` (`SINGLETON`) runs **binding rules** (formulas in Google **CEL** or built-in signal functions like `scale`, `movingAvg`, `counterRate`).
4. **Alarms & workflows:** `pump-01-overheat` checks `self.temperature.value > 80.0` (with optional delay and hysteresis), logs an event, and triggers a BPMN workflow that assigns a task to the shift operator.
5. **Operator screens:** WebSocket pushes live updates to the browser. Operators sign in at `http://<server>:8080?mode=operator` and see only the dashboards, mnemonics, and task queue — without admin configuration menus.

---

## 2. Six core terms in plain words

| Term | Plain-language meaning |
|------|------------------------|
| **Object tree** (`root.platform.*`) | Single hierarchy of devices, logic hubs, dashboards, alarms, and workflows. |
| **`DEVICE` vs `SINGLETON` / `INSTANCE`** | `DEVICE` nodes are strictly for protocol drivers and raw equipment tags. Put calculations and SQL functions on a **`SINGLETON`** hub (one central controller per app) or **`INSTANCE`** nodes (stamped out from a template for many identical units). |
| **Blueprint** | Reusable object template (`SINGLETON`, `INSTANCE`, or add-on `MIXIN`) so you do not recreate variables by hand. |
| **Binding rule & CEL** | Automatic recalculation rule triggered when inputs change, an event fires, or a timer ticks. |
| **Application bundle (`bundle.json`)** | Version-controlled JSON manifest containing SQL migrations, functions, templates, screens, and workflows for repeatable deployment (`ispf pack` / `validate` / `deploy`). |
| **Built-in Dashboard vs `ui-pack`** | Standard HMI screens and P&ID mnemonics are built right in the browser. When you need a custom React web app (maps, 3D, complex MES boards), package a Vite/React build as a **`ui-pack`** served at `/apps/<appId>/` calling `POST /api/v1/bff/invoke`. |

---

## 3. Try ISPF locally in 15 minutes

1. Install **JDK 25** and download **`ispf-*-portable.zip`** from [Releases](https://github.com/iot-solutions-ru/ispf/releases) (or run `docker run --rm -p 8080:8080 -v ispf-data:/opt/ispf/data ghcr.io/iot-solutions-ru/ispf-server:latest`).
2. Unzip and run `start.bat` (Windows) or `./start.sh` (Linux/macOS). No PostgreSQL install is required — local mode uses embedded H2.
3. Open **http://localhost:8080** and sign in with **`admin` / `admin`**.
4. Inspect `root.platform.devices.demo-sensor-01`, start its driver, and open `http://localhost:8080?mode=operator` to compare the operator view.

Full walkthrough: [Getting started](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/getting-started.md#try-ispf-15-minutes).

---

## 4. Reference guides by topic

| Topic | Canonical documentation |
|-------|-------------------------|
| Learning path & 12-module curriculum | [Learn ISPF](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/learn.md) |
| Object tree, `DataRecord`, events, functions | [Object model](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/object-model.md) · [Blueprints](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/blueprints.md) |
| Common design mistakes to avoid | [Common design mistakes](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/anti-patterns.md) |
| Equipment drivers (Modbus, OPC UA, MQTT, SNMP, …) | [Device drivers](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/drivers.md) · [Driver DDK](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/driver-ddk.md) |
| Formulas, CEL, and calculation rules | [Calculation rules (bindings)](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/bindings.md) · [Expression language](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/expression-language.md) |
| Dashboards, widgets, and SCADA P&ID mnemonics | [Dashboards](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/dashboards.md) · [SCADA](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/scada.md) · [Widgets](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/widgets.md) |
| Alarms, correlators, and BPMN workflows | [Automation](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/automation.md) · [BPMN workflows](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/workflows.md) |
| Building & packaging applications (`bundle.json`) | [Solution developer guide](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/solution-developer-guide.md) · [Application architecture rules](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/application-principles.md) |
| Building a custom React UI (`ui-pack`) | [Custom React UI](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/external-ide.md) |
| Production deployment, security, and offline installs | [Deployment](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/deployment.md) · [Air-gap install](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/air-gap-deployment.md) · [Security](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/security.md) |
| Plain-language dictionary of terms | [Glossary](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/glossary.md) |
