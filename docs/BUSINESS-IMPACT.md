# UPS XML Maker — Workflow and Operational Impact

[Back to project overview](../README.md)

## Problem Statement

Shipment information commonly already exists in a table, order export or CSV file, while UPS WorldShip processing is often organized around individual shipment entry. Re-entering the same structured data creates duplicated work and makes batch-wide review difficult.

UPS XML Maker provides a local preparation layer between tabular business data and a compatible WorldShip OpenShipments XML import.

## Operational Workflow

1. Configure reusable shipper information and the default XML output folder.
2. Enter shipment rows, paste a block from a spreadsheet or import a semicolon-delimited CSV.
3. Select the optional columns needed for the shipment type.
4. Review required, conditional and numeric validation results.
5. Correct highlighted records or explicitly continue with valid rows only.
6. Generate a timestamped XML file in the configured folder, or use **Save XML as**.
7. Let WorldShip import the XML and complete carrier-side processing and label creation.

```mermaid
flowchart LR
    A[Order export, CSV or manual rows] --> B[WPF batch editor]
    B --> C[Local validation]
    C -->|Correct| B
    C -->|Valid rows| D[OpenShipments XML]
    D --> E[WorldShip import]
    E --> F[Carrier processing and labels]
```

## Operational Capabilities

- Batch review in a single horizontally and vertically scrollable grid.
- Reusable shipper details and locally persisted working state.
- Required columns kept visible and optional columns grouped for selection.
- Human-readable descriptions for country, service, package, billing and notification codes.
- Eight localized interfaces: English, French, Spanish, German, Dutch, Portuguese, Italian and Polish.
- Validation feedback at row and cell level, with navigation to the first issue.
- Automatic delivery to a configured import folder and a separate manual-save workflow.
- Local export logging, including written and skipped records.
- Optional returns, notifications, signature, declared-value, Saturday-delivery and customs/invoice data where supported by the downstream setup.

## Process Comparison

### Individual preparation

```mermaid
flowchart LR
    A[Shipment information] --> B[Enter one shipment]
    B --> C[Resolve errors]
    C --> D[Process label]
    D --> E[Repeat]
```

### Table-based preparation

```mermaid
flowchart LR
    A[Shipment table or CSV] --> B[Review batch]
    B --> C[Correct highlighted records]
    C --> D[Generate XML]
    D --> E[WorldShip import and processing]
```

## Problems Resolved

- Duplicated entry when shipment data is already structured.
- Inconsistent use of carrier codes by presenting localized descriptions while exporting technical values.
- Hidden errors in wide datasets by highlighting invalid rows and fields.
- Confusion between always-required, international and option-dependent data.
- Repeated file-selection steps by supporting a persistent output directory.
- Accidental loss of preparation context by restoring local working state.

## Boundaries and Responsibilities

UPS XML Maker prepares files; it does not create labels, purchase transportation, rate shipments or communicate directly with UPS APIs. WorldShip remains the system that applies account configuration and carrier-side acceptance rules.

The application is offline-first and stores its operational state locally. Organizations remain responsible for access control, backups, retention and handling of shipment data on the workstation.

## Operational vs Experimental

### Operational

The WPF batch editor, CSV interchange, configurable columns, local persistence, multilingual nomenclature, validation, valid-row export behavior, export logging and WorldShip XML generation are operational.

### Experimental or planned

Direct API connectivity, OAuth, integrated address validation, live rating/tracking, account-specific capability discovery, advanced regulated-goods processing, cloud synchronization and exhaustive certification across all WorldShip environments are outside the current operational scope.

## Limitations and Evaluation

- A compatible Windows and WorldShip environment is required.
- Import success depends on WorldShip version, import configuration, account permissions, destination and selected services.
- Validation reduces known input errors but does not replace WorldShip or carrier validation.
- The current export model uses one package record per shipment row.
- Optional carrier features must be tested with the organization's own WorldShip profile before operational rollout.
- Dangerous goods and other regulated commodity workflows are not supported as general-purpose options.

Evaluate the application with representative shipment batches and the intended WorldShip configuration. Useful criteria include correction rate, successful imports, operator clarity and reproducibility of the file-based workflow. No fixed time-saving or throughput claim is made.

## Publication Scope

This case study is documentation-only. It contains no source code, executable, installer, secret, signing material, private mapping or customer data.
