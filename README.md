# Generate Yearly Report - Performer (Windows)

## Overview
This repository contains the **Performer** component of the automated Yearly Report processing architecture. Operating within the standard UiPath **Robotic Enterprise Framework (REFramework)** on the Windows target framework (.NET 6), this robot consumes individual queue items in real-time, executing atomic operational transactions over high-volume data pools.

The Performer extracts transaction metadata pushed by the Dispatcher, down-samples monthly file sets from the enterprise database (.csv format), merges localized reports into a unified Excel database (.xlsx) per vendor, uploads the resulting asset, obtains unique system confirmation tokens, and finishes the execution thread by modifying item states.

---

## Project Structure
The folder blueprint segregates development layers, local caching matrices, and error reporting dumps:

```text
Generate_Yearly_Report_Performer_Windows/
├── .entities/
├── .local/
│   └── AllDependencies.json        # Manages execution dependencies
├── Data/
│   ├── Config.xlsx                 # Environment Assets, Parameters, and Retry limits
│   ├── Input/
│   ├── Output/
│   ├── Reports/                    # Local workspace for consolidating data sheets
│   └── Temp/
├── Documentation/
│   └── REFramework Documentation-EN.pdf
├── Exceptions_Screenshots/         # Automatic screen captures on process failures
├── Main.xaml                       # Master Architecture Engine
├── Process.xaml                    # Core transaction execution module
└── project.json                    # Dependency and framework compilation manifests
```

---

## REFramework State Management
The architecture uses a transaction-level looping pattern to isolate system failures and preserve independent task execution:
1. **Initialization:** Pulls globally scoped parameters from `Config.xlsx`, connects to secure Orchestrator Assets, and provisions clear local runtime states.
2. **Get Transaction Data:** Monitored by the Orchestrator Queue Engine. Pulls the next atomic Vendor ID task sequentially.
3. **Process Transaction:** Performs monthly data extractions, unifies reports under an annual Excel structure, uploads the artifact, and assigns confirmation tokens.
4. **End Process:** Triggers orderly termination of active browser instances, logs processing metrics, and safely shuts down.

---

## Operational Control Matrix (`Data/Config.xlsx`)
Key environment constants externalized for zero-code changes during maintenance:
* **logF_BusinessProcessName:** `Generate_Yearly_Report_Performer`
* **OrchestratorQueueName:** `YearlyReport_Performer_Queue`
* **ACME_Url:** `https://acme-test.uipath.com/`
* **ACME_Credential:** `ACME_User_Credentials`
* **MaxRetryNumber:** `0` *(Retries are safely delegated to and handled by Orchestrator rules)*

---

## Quick Start & Deployment
1. Ensure the matching Dispatcher job has run or that your Orchestrator Queue contains unpopulated elements.
2. Clone the repository:
   ```bash
   git clone https://github.com/NicoriciIoan/Generate_Yearly_Report_Performer_Windows.git
   ```
3. Open `Main.xaml` inside UiPath Studio.
4. Trigger a NuGet package restore to configure dependencies before initiating your execution test.

---

## Project Credits
* **Developer:** Nicorici Ioan
* **Engineering Profile:** Applied Electronics, Faculty of Electronics, Telecommunications and Information Technology, National University of Science and Technology Politehnica Bucharest.
