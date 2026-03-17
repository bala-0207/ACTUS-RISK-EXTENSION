# ACTUS Risk Extension — Multi-Domain Financial Risk Simulation Platform

## What This Project Is

This is an extended implementation of the [ACTUS](https://www.actusfrf.org/) (Algorithmic Contract Types Unified Standard) financial contract simulation framework. It adds **40+ custom behavioral risk models** on top of the standard ACTUS risk service, enabling scenario-driven cash flow simulation across five financial domains: DeFi liquidation, stablecoin reserves, hybrid treasury management, supply chain tariff risk, and dynamic discounting.

The platform consists of three Dockerized Java services (risk service on port 8082, simulation engine on port 8083, MongoDB on port 27018) orchestrated via Docker Compose. You submit financial contracts and risk scenarios as JSON via REST API, and the engine returns time-series cash flow events showing how instruments behave under stress.

## Repository Structure

```
ACTUS-RISK-EXTENSION/
├── actus-riskservice/          # Extended risk service (port 8082) — Spring Boot + MongoDB
│   ├── actus-core/             # ACTUS core library (Maven, embedded dependency)
│   ├── src/main/java/org/actus/risksrv3/
│   │   ├── controllers/        # REST endpoints + exception handlers
│   │   ├── models/             # MongoDB document classes for all risk models
│   │   ├── repository/         # Spring Data MongoDB repositories
│   │   ├── utils/              # Behavioral model computation logic
│   │   ├── core/               # Contract model, state space, day-count conventions
│   │   └── Risksrv3Application.java
│   ├── simulations/            # Pre-built simulation JSON files
│   │   ├── hosted/             # Simulations configured for hosted deployment
│   │   └── local/              # Simulations configured for localhost
│   ├── runners/                # Node.js + PowerShell simulation runners
│   ├── scripts/                # Python data loaders (CoinGecko, Etherscan, DeFi Llama)
│   ├── Dockerfile
│   └── build.gradle.kts
├── actus-service/              # ACTUS simulation engine (port 8083) — Spring Boot
│   ├── actus-core/             # Same ACTUS core library (copied during build)
│   ├── src/main/java/org/actus/webapp/
│   │   ├── controllers/        # EventController, RiskFactor20Controller
│   │   ├── models/             # Input/output data models
│   │   └── utils/              # Risk factor model providers
│   ├── Dockerfile
│   └── build.gradle.kts
├── actus-docker-networks/      # Docker Compose configurations
│   ├── quickstart-docker-actus-rf20-local.yml   # Both services built locally
│   └── build-and-run.bat       # Automated build + deploy script
├── start-risk-actusservice-local.bat      # Build both services from source + deploy
└── README.md
```

## Technology Stack

| Component | Technology | Version |
|---|---|---|
| Language | Java | 17 (Eclipse Temurin) |
| Framework | Spring Boot | 3.3.4 (riskservice), 3.3.1 (actus-service) |
| Build Tool | Gradle | 8.4 |
| Core Library Build | Maven | 3.9.4 |
| Database | MongoDB Community | 6.0 |
| Core Library | actus-core | 1.1.0 |
| Container Runtime | Docker + Docker Compose | Required |
| CI/CD | GitHub Actions | Tag-triggered multi-arch Docker Hub publish |

## Simulation Domains and Behavioral Risk Models

Every model listed below exists as working Java source code in the `actus-riskservice/src/` directory with corresponding MongoDB document classes, Spring Data repositories, REST endpoints, and exception handlers.

### 1. DeFi Liquidation and Collateral Monitoring

Models collateral-backed DeFi lending with ETH price crash scenarios, health factor monitoring, and cascading liquidation mechanics.

| Model | Purpose |
|---|---|
| CollateralLTVModel | Monitors LTV ratio; triggers partial repayment or full liquidation when thresholds breach |
| BufferLTVModel | Buffer-based LTV variant for tiered liquidation |
| HealthFactorModel | Aave-style health factor computation across multi-collateral positions |
| CollateralVelocityModel | Rate of collateral value decline — urgency escalation |
| CollateralRebalancingModel | Portfolio rebalancing triggers with ETF flow sensitivity |
| CorrelationRiskModel | Cross-asset correlation spikes (ETH/BTC) during stress |
| CascadeProbabilityModel | Systemic cascade risk from aggregate pool LTV and market depth |
| GasOptimizationModel | Ethereum gas price impact on liquidation execution timing |
| InvoiceMaturityModel | Real-world asset (RWA) collateral with credit degradation |

Pre-built simulations cover time scales from secondly to monthly, including: `ETH-Liq-Coll1-1minute-seconds.json`, `ETH-Liq-Coll1-1hour-minutely.json`, `ETH-Liq-Coll1-1week-hourly.json`, `ETH-Liq-LTV-TPP-COM-COL-BUF-SELL-1mon-30-100Y3M-daily-FIXED-V5.json`, and more.

### 2. Stablecoin Reserve Monitoring

Models stablecoin reserve adequacy, de-peg stress, and regulatory compliance drift.

| Model | Purpose |
|---|---|
| BackingRatioModel | Monitors total reserves vs circulating supply; triggers on under-backing |
| RedemptionPressureModel | De-peg deviation drives redemption cascades |
| AssetQualityModel | Reserve asset credit quality degradation |
| ComplianceDriftModel | Regulatory compliance metric deterioration |
| ConcentrationDriftModel | Reserve concentration risk across asset classes |
| EarlyWarningModel | Composite early warning indicator |
| MaturityLadderModel | Reserve maturity mismatch analysis |
| ContinuousAttestationModel | Real-time proof-of-reserves verification |

Pre-built simulations include multi-contract portfolios (100K+ notional), adaptive epoch monitoring, and 3-phase demo scenarios (normal → stress → recovery).

### 3. Hybrid Treasury Management

Models corporate/DAO treasury allocation across TradFi and DeFi instruments with BTC/ETH exposure.

| Model | Purpose |
|---|---|
| AllocationDriftModel | Portfolio allocation deviation from target weights |
| LiquidityBufferModel | Cash buffer adequacy monitoring |
| YieldArbitrageModel | Cross-venue yield opportunity detection |
| CashConversionCycleModel | Working capital cycle optimization |
| FairValueComplianceModel | Mark-to-market compliance for crypto holdings |
| IntegratedStressModel | Multi-factor stress scenario integration |
| PegStressModel | Stablecoin peg stress impact on treasury |
| RegulatoryDeRiskModel | Regulatory event-driven de-risking triggers |
| ScheduledCashFlowModel | Scheduled obligation cash flow management |

Pre-built simulations include multi-contract CLM (Call Money), COM (Commodity), PAM (Principal at Maturity) combinations with BTC/ETH market data, and consolidated treasury views.

### 4. Supply Chain Tariff Risk

Models trade finance under tariff regimes with FX hedging using ACTUS Swap (SWAPS) and Plain Vanilla Interest Rate Swap (SWPPV) contract types.

| Model | Purpose |
|---|---|
| TariffSpreadModel | Import tariff cost spread impact on loan economics |
| RevenueElasticityModel | Revenue sensitivity to tariff-driven demand changes |
| PortCongestionModel | Port delay cost impact on working capital |
| FXTariffCorrelationModel | Currency-tariff correlation during trade disputes |
| HedgeEffectivenessModel | FX/rate hedge effectiveness measurement (30/50/70/80% scenarios) |
| WorkingCapitalStressModel | Working capital squeeze under combined tariff + FX stress |

Pre-built simulations cover India-US (textiles, gems, marine), China-US (electronics), and Mexico-US (auto parts) trade corridors with baseline vs stressed scenarios, portfolio-level aggregation, and what-if analysis.

### 5. Dynamic Discounting

Models supply chain finance with early settlement incentives, factoring decisions, and cash pool optimization.

| Model | Purpose |
|---|---|
| EarlySettlementModel | Linear and step-wise early payment discount curves |
| FactoringDecisionModel | Factor vs hold decision optimization |
| PenaltyAccrualModel | Late payment penalty accumulation |
| OptimalPaymentTimingModel | Optimal payment date calculation |
| SupplierUrgencyModel | Supplier cash urgency scoring |
| CashPoolOptimizationModel | Central cash pool allocation across AP/AR |

Pre-built simulations include multi-contract AR/AP/Cash portfolios with time-epoch-based sequential evaluation.

## ACTUS Contract Types Supported

The actus-core library (v1.1.0) embedded in this project implements these contract types: PAM (Principal at Maturity), ANN (Annuity), NAM (Negative Amortizer), LAM (Linear Amortizer), LAX (Exotic Linear Amortizer), CLM (Call Money), CSH (Cash), COM (Commodity), STK (Stock), FXOUT (FX Outright), SWPPV (Plain Vanilla Interest Rate Swap), SWAPS (Swap), UMP (Undefined Maturity Profile), OPTNS (Option), FUTUR (Future), CAPFL (Cap Floor), CEG (Credit Enhancement Guarantee), CEC (Credit Enhancement Collateral), BCS (Boundary Controlled Switch).

## Prerequisites

### 1. Docker Desktop (Required — Must Be Installed AND Running)

Docker Desktop must be **installed and manually opened** before you can build or start any services. It does not auto-start — you need to launch it yourself each time.

**Install Docker Desktop:**
- **Windows:** https://docs.docker.com/desktop/setup/install/windows-install/ — during installation, enable the WSL2 backend when prompted
- **macOS:** https://docs.docker.com/desktop/setup/install/mac-install/
- **Linux:** https://docs.docker.com/desktop/setup/install/linux/

**Before every session:**
1. Open Docker Desktop from your Start Menu (Windows), Applications (macOS), or launcher (Linux)
2. Wait until the Docker whale icon in your system tray becomes steady (not animating) — this means Docker is ready
3. Only then proceed to the setup/build steps below

**Verify Docker is installed and running:**
```bash
docker --version
docker compose version
```

If either command fails with "docker is not recognized" or "Cannot connect to the Docker daemon", Docker Desktop is either not installed or not running.

### 2. Git (Required)

Needed to clone this repository.
- **Windows:** https://git-scm.com/download/win
- **macOS:** `brew install git` or https://git-scm.com/download/mac
- **Linux:** `sudo apt install git` (Ubuntu/Debian) or `sudo yum install git` (RHEL/CentOS)

### 3. Postman (Recommended)

For running pre-built simulation collections via GUI. Download from https://www.postman.com/downloads/

Alternatively, you can use `curl`, the included Node.js runner, or the PowerShell runner.

### 4. Node.js 18+ (Optional)

Required only if you want to use the Node.js simulation runners in `actus-riskservice/runners/`. Download from https://nodejs.org/

### 5. Python 3.8+ (Optional)

Required only if you want to use the data loader scripts in `actus-riskservice/scripts/` to pull live market data from CoinGecko, Etherscan, DeFi Llama, etc.

```bash
pip install requests
```

## Setup Instructions

> **Important:** Before running any of the commands below, you must **open Docker Desktop** and wait until it is fully started (the Docker whale icon in your system tray should be steady, not animating). The build and compose commands will fail if Docker Desktop is not running.

### Option A: Using the Startup Script (Recommended)

This builds both the risk service and ACTUS simulation engine from source and starts all containers.

**Step 1:** Open Docker Desktop and wait for it to fully start (whale icon steady in system tray).

**Step 2:** Open a terminal (Command Prompt, PowerShell, or Git Bash) and navigate to the repo root:

```cmd
cd C:\CHAINAIM3003\mcp-servers\ACTUS-RISK-EXTENSION
```

**Step 3:** Run the startup script:

```cmd
start-risk-actusservice-local.bat
```

**What this script does (6 steps):**
1. Copies `actus-core` from `actus-riskservice/` into `actus-service/` build context
2. Builds the risk service Docker image (`actus-risksrv3-custom:latest`) with `--no-cache`
3. Builds the ACTUS simulation engine Docker image (`actus-server-rf20-custom:latest`) with `--no-cache`
4. Stops any existing containers
5. Starts all services via Docker Compose
6. Shows the risk service logs

**Build time:** 5–10 minutes per service (Gradle downloads dependencies inside the container).

### Option B: Using the Build-and-Run Script

**Step 1:** Open Docker Desktop and wait for it to fully start.

**Step 2:** Open a terminal and navigate to the `actus-docker-networks` directory:

```cmd
cd C:\CHAINAIM3003\mcp-servers\ACTUS-RISK-EXTENSION\actus-docker-networks
```

**Step 3:** Run:

```cmd
build-and-run.bat
```

This script handles everything: teardown of old containers, Docker builder cache cleanup, actus-core copy, both Docker image builds (no-cache), and startup.

### Option C: Manual Steps (Any OS)

**Step 1:** Open Docker Desktop and wait for it to fully start.

**Step 2:** Open a terminal and navigate to the repo root.

**Step 3:** Run these commands one by one:

```bash
# Copy actus-core into actus-service build context
# (actus-core lives in actus-riskservice/actus-core and must also be present in actus-service/)
cp -r actus-riskservice/actus-core actus-service/actus-core
# On Windows CMD use: xcopy /E /I /Q actus-riskservice\actus-core actus-service\actus-core

# Build risk service Docker image (port 8082)
docker build --no-cache -t actus-risksrv3-custom:latest actus-riskservice/

# Build ACTUS simulation engine Docker image (port 8083)
docker build --no-cache -t actus-server-rf20-custom:latest actus-service/

# Stop any existing containers
docker compose -f actus-docker-networks/quickstart-docker-actus-rf20-local.yml down

# Start all services
docker compose -f actus-docker-networks/quickstart-docker-actus-rf20-local.yml up -d
```

### Verify Services Are Running

After starting containers, wait 30–60 seconds for Java compilation to complete, then check logs:

```bash
docker compose -f actus-docker-networks/quickstart-docker-actus-rf20-local.yml logs actus-riskserver-ce
```

You should see output ending with:
```
Found N MongoDB repository interfaces.
Tomcat started on port 8082 (http)
Started Risksrv3Application in X seconds
```

The number of MongoDB repository interfaces confirms how many risk model stores are loaded. With all models, expect 20+ repositories.

**Quick health check:**
```bash
curl http://localhost:8082/findAllReferenceIndexes
curl http://localhost:8082/findAllScenarios
```

Both should return `[]` (empty arrays) on a fresh start, confirming the services are responding.

## Running Simulations

### Method 1: Postman Collections

The `actus-riskservice/simulations/` directory contains 100+ pre-built simulation JSON files organized by domain. Each file is a Postman collection with requests that must be executed in order.

1. Open Postman and click Import
2. Navigate to `actus-riskservice/simulations/local/` (for localhost) or `simulations/hosted/` (for remote deployment)
3. Import a collection JSON file
4. Click the collection name → Run Collection → Run

Each collection follows the same pattern: load reference indexes (market data time series) → load behavioral models → register scenario → verify data → execute simulation.

### Method 2: Node.js Runner

```bash
cd actus-riskservice/runners
node run-simulation.js
# Or with custom hosts:
node run-simulation.js --risk http://localhost:8082 --sim http://localhost:8083 --output results.json
```

### Method 3: curl

```bash
# Step 1: Load a reference index (market data)
curl -X POST http://localhost:8082/addReferenceIndex \
  -H "Content-Type: application/json" \
  -d '{"riskFactorID":"ETH_01","marketObjectCode":"ETH_USD","base":1.0,"data":[{"time":"2026-03-01T00:00:00","value":2775}]}'

# Step 2: Load a behavioral model
curl -X POST http://localhost:8082/addCollateralLTVModel \
  -H "Content-Type: application/json" \
  -d '{"riskFactorId":"ltv_01","collateralPriceMarketObjectCode":"ETH_USD","collateralQuantity":2.0,"ltvThreshold":0.75,"ltvTarget":0.65,"liquidationThreshold":0.83,"monitoringEventTimes":["2026-03-01T00:00:00"]}'

# Step 3: Register a scenario
curl -X POST http://localhost:8082/addScenario \
  -H "Content-Type: application/json" \
  -d '{"scenarioID":"scn01","riskFactorDescriptors":[{"riskFactorID":"ETH_01","riskFactorType":"ReferenceIndex"},{"riskFactorID":"ltv_01","riskFactorType":"CollateralLTVModel"}]}'

# Step 4: Run simulation
curl -X POST http://localhost:8083/rf2/scenarioSimulation \
  -H "Content-Type: application/json" \
  -d '{"contracts":[{"contractType":"PAM","statusDate":"2026-02-28T00:00:00","contractRole":"RPA","contractID":"loan01","notionalPrincipal":5000,"nominalInterestRate":0.05,"initialExchangeDate":"2026-03-01T00:00:00","maturityDate":"2026-03-31T00:00:00","dayCountConvention":"30E360","currency":"USD","prepaymentModels":["ltv_01"]}],"scenarioDescriptor":{"scenarioID":"scn01","scenarioType":"scenario"},"simulateTo":"2026-03-31T00:00:00"}'
```

### Understanding Simulation Output

The simulation returns a JSON array of ACTUS contract events. Key event types:

| Event Type | Meaning |
|---|---|
| IED | Initial Exchange Date — loan disbursement |
| IP | Interest Payment |
| PP | Prepayment — behavioral model triggered principal reduction |
| PR | Principal Redemption at maturity |
| MD | Maturity Date — final settlement |
| AD | Analysis Date — state snapshot |

Each event has `time`, `type`, `payoff` (cash flow amount), `currency`, and `states` (notional principal, accrued interest, etc. at that point in time).

## Port Reference

| Port | Service | Purpose |
|---|---|---|
| 8082 | actus-riskservice | Risk data management REST API (add/query reference indexes, behavioral models, scenarios) |
| 8083 | actus-service | ACTUS simulation engine (execute scenario simulations, compute cash flows) |
| 27018 | MongoDB | Persistent storage for risk entities (mapped from container port 27017) |

## Data Loader Scripts

The `actus-riskservice/scripts/` directory contains Python scripts to pull live market data and load it into the risk service:

| Script | Data Source | Indexes Produced |
|---|---|---|
| `coingecko_eth_data.py` | CoinGecko API | ETH_USD, BTC_USD, WSTETH_USD, USDC_USD |
| `etherscan_gas_data.py` | Etherscan API | ETH_GAS_PRICE |
| `defillama_data.py` | DeFi Llama API | POOL_AGG_LTV, MARKET_DEPTH (derived) |
| `etf_flow_data.py` | Manual CSV / synthetic | ETH_ETF_FLOW |
| `tradingview_indicators.py` | Computed locally from CoinGecko OHLCV | ETH_RSI, ETH_MACD, ETH_BB_WIDTH, ETH_ATR, ETH_VWAP, ETH_ANNUALIZED_VOL |
| `load_all_data.py` | All of the above | All indexes |

```bash
cd actus-riskservice/scripts/
python load_all_data.py --days 90 --post-to http://localhost:8082
```

## Troubleshooting

**Docker build or compose commands fail immediately:**
Docker Desktop must be open and fully started before running any build or compose commands. Open Docker Desktop from your Start Menu (Windows), Applications (macOS), or launcher (Linux). Wait for the whale icon in your system tray to become steady (not animating), then try again.

**Build fails with "package org.actus... does not exist":**
The `actus-core` folder is missing from the service being built. For actus-riskservice, it should be at `actus-riskservice/actus-core/`. For actus-service, copy it: `xcopy /E /I /Q actus-riskservice\actus-core actus-service\actus-core` (Windows) or `cp -r actus-riskservice/actus-core actus-service/actus-core` (Linux/macOS).

**Container starts but immediately exits (0% CPU, 0B memory in Docker Desktop):**
Check logs: `docker compose -f actus-docker-networks/quickstart-docker-actus-rf20-local.yml logs <service-name>`. Common cause: Java compilation error from a source code issue.

**Port 8082 or 8083 already in use:**
Stop existing containers first: `docker compose -f actus-docker-networks/quickstart-docker-actus-rf20-local.yml down`. Or check for other processes using the port.

**Simulation returns empty result or error:**
Make sure you loaded all reference indexes, behavioral models, and the scenario before running the simulation. The requests must be executed in order. Verify with: `curl http://localhost:8082/findAllReferenceIndexes` and `curl http://localhost:8082/findAllScenarios`.

**`localhost:8082` in browser shows "Whitelabel Error Page":**
This is normal. The risk service is a REST API with no homepage. Use specific endpoints like `/findAllReferenceIndexes`.

**MongoDB connection refused:**
Ensure the MongoDB container is running: `docker ps`. The risk service connects to `host.docker.internal:27018` by default (configured in `application.properties`).

**`Found 4 MongoDB repository interfaces` instead of expected count:**
New Java model files were not placed in the correct package directories before building. Re-apply files and rebuild with `--no-cache`.

## CI/CD

The project includes a GitHub Actions workflow (`.github/workflows/actus-riskservice-ci.yml`) that builds and publishes multi-architecture Docker images (amd64 + arm64) to Docker Hub on tag pushes matching `v*`.

## References

- ACTUS Financial Research Foundation: https://www.actusfrf.org/
- Deng, Quigley, and Van Order (2000) — Competing risk hazard models for mortgage termination
- Lehar & Parlour (2022) — Systemic Fragility in Decentralized Markets, BIS Working Paper 1062
- Heimbach & Huang (2024) — DeFi Liquidations, BIS Working Paper 1171
- Hertel (1997) — Global Trade Analysis Project (GTAP) framework
- Armington (1969) — Elasticity foundations for trade modeling
