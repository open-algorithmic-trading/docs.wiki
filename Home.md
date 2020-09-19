# Open Trading
Open Trading platform runs as a standalone Java process with a set of executors and listeners. It performs trading during weekdays and performs backtesting during weekends.

# Action!
Basically, Open Trading process performs the following.
1. Starts at market open
2. Receives market data from a data provider
3. Consumes or calculates market technicals
4. Executes trades (on Stocks/Options) for intraday/short/long term, based on various market strategies on a virtual/real account
5. Closes positions, when SL (Stop Loss) or target is met
6. Calculates P/L and stores trade performance
7. Performs backtesting
8. Persists data and transactions
9. Generates reports
10. Sends notifications

# Modules

> Note: Modules and it's names are not that final and we will be refining and redefining them in the days to come

## 1. Boot (Application/Process/Service)
_**Purpose**_: Bootstraps Open Trading platform. <br>
_**Repo Style**_: Poly

> **Parent:** Defines broker spec for Open Trading platform
* open-trading-core

> **Children:** Implement the parent
* open-trading-alpaca
* open-trading-tdameritrade
* open-trading-tastyworks
* open-trading-zerodha
* open-trading-ibkr

## 2. Persistence (Dependency)
_**Purpose**_: Persists data across the platform. <br>
_**Repo Style**_: Mono (Multi modules)

> **Repo:**
* open-trading-persistence

> **Dependency:** Defines persistence spec
* open-trading-persistence-core

> **Dependents:** Implement the dependency
* open-trading-persistence-postgresql
* open-trading-persistence-s3

## 3. Data (Dependency)
_**Purpose**_: Pulls market data from data providers. <br>
_**Repo Style**_: Mono (Multi modules)

> **Repo:**
* open-trading-data

> **Dependency:** Defines spec for connecting, streaming, requesting market data from data providers
* open-trading-data-core

> **Dependents:** Implement the dependency
* open-trading-data-finnhub
* open-trading-data-yahoo

## 4. Compute (Dependency)
_**Purpose**_: Computes market technicals required for technical analysis. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-compute

## 5. Strategy (Dependency)
_**Purpose**_: Defines strategies. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-strategy

## 6. Oracle (Dependency)
_**Purpose**_: Analyzes market technicals. Executes strategies. Generates signals for opening trades. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-oracle

## 7. Executor (Dependency)
_**Purpose**_: Receives trade signals and opens/closes trades. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-executor

## 8. Watchdog (Dependency)
_**Purpose**_: Tracks executed trades and generates signals for closing trades. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-watchdog

## 9. Simulator (Service)
_**Purpose**_: Simulates market data. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-simulator

## 10. Backtest (Process/Service)
_**Purpose**_: Processes historical data and backtests strategies. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-backtest

## 11. Report (Process/Service)
_**Purpose**_: Processes persisted data and generates reports for visualizing trade performance. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-report

## 12. Mailer (Service)
_**Purpose**_: Receives/Generates and sends notifications. <br>
_**Repo Style**_: Mono (Multi modules)

> **Repo:**
* open-trading-mailer

> **Dependency:** Defines mailer spec
* open-trading-mailer-core

> **Dependents:** Implement the dependency
* open-trading-mailer-email
* open-trading-mailer-sms

## 13. Aspect (Dependency)
_**Purpose**_: Focuses on aspects like logging and auditing. <br>
_**Repo Style**_: Mono

> **Repo:**
* open-trading-aspect

## 14. Facade (Service)
_**Purpose**_: Acts as a gateway between UI client and services. <br>
_**Repo Style**_: Poly

> **Parent:** Defines facade spec
* open-trading-facade-core

> **Children:** Implement the parent
* open-trading-facade-boot
* open-trading-facade-simulator
* open-trading-facade-report
* open-trading-facade-mailer

## 15. UI (Client)
_**Purpose**_: Interacts with services and helps controlling, managing and visualizing data and reports. <br>
_**Repo Style**_: Poly

> **Parent:** Defines view spec
* open-trading-view-core

> **Children:** Implement the parent
* open-trading-view-platform
* open-trading-view-simulator
* open-trading-view-report
* open-trading-view-mailer
