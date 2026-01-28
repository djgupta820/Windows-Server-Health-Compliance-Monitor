A Windows Server Health & Compliance Monitor is a modular PowerShell-based automation tool designed for system administrators to audit and maintain server fleets.

## High-Level Architecture
```
WindowsHealthMonitor/
│
├── Modules/
│   ├── InfraLogging/
│   │   ├── InfraLogging.psm1
│   │   └── InfraLogging.psd1
│   │
│   └── HealthChecks/
│       ├── HealthChecks.psm1
│       └── HealthChecks.psd1
│
├── Config/
│   └── health-config.json
│
├── Scripts/
│   └── Invoke-HealthCheck.ps1
│
├── Reports/
│   ├── HealthReport.json
│   └── HealthReport.csv
│
└── Logs/
    ├── app.log
    └── transcript.txt
```
