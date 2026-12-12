# UPS XML Maker

> Offline batch preparation of UPS WorldShip OpenShipments XML from a spreadsheet-style Windows desktop application.

**Repository status:** Public project showcase · Documentation only  
**Product status:** Stable WPF desktop application in operational use

## Overview

UPS XML Maker converts manually entered or CSV-supplied shipment records into XML files for a compatible UPS WorldShip import workflow. It centralizes sender data, recipient and package preparation, validation, correction and batch export without sending shipment data to a cloud service.

This is an independent utility. UPS and WorldShip are trademarks of their respective owner; the application is not an official UPS product.

## Operational Features

### Table-based shipment preparation

- Editable batch grid with add, delete, paste and fill-down operations.
- Native horizontal and vertical scrolling for wide shipment datasets.
- Required columns remain visible; optional columns can be enabled by category.
- Persisted column visibility, widths, layout, sender information and working rows.
- Human-readable country and coded-value selectors, with technical codes retained for export.
- Field nomenclature and tooltips explaining abbreviations and expected values.

### Import, validation and export

- Semicolon-delimited CSV import with header recognition and common UTF-8/Windows-1252 input handling.
- CSV export for review or reuse.
- Required and shipment-dependent validation, including international-shipment requirements.
- Positive-number checks for weights and declared values plus dependent-field checks.
- Invalid rows and cells highlighted before export.
- Choice to return to the first error or generate a batch containing valid rows only.
- Export log recording output location and skipped-row summaries.

### WorldShip XML workflow

- UPS WorldShip OpenShipments XML output using the `x-schema:OpenShipments.xdr` namespace.
- UTF-8 XML output and XML-safe text normalization.
- Configurable default output directory with timestamped automatic file names.
- Separate **Save XML as** workflow for an explicitly selected destination.
- Quick access to the configured output folder.
- Shipment data covering shipper, recipient, service, billing, package, dimensions, references and signature options.
- Optional Saturday delivery, declared value, return-service and Quantum View Notify data.
- Optional international invoice and goods/customs data.

WorldShip remains responsible for importing the file, applying account configuration, validating carrier rules and producing labels.

### Localization and offline operation

The interface is available in English, French, Spanish, German, Dutch, Portuguese, Italian and Polish. Country names, menus, validation messages, coded selectors and help text follow the selected language.

The application operates locally. It does not require a UPS API connection for its core XML workflow and does not upload shipment data to an application service.

## Representative Workflow

```mermaid
flowchart LR
    A[Manual entry or CSV] --> B[WPF shipment grid]
    S[Saved shipper settings] --> B
    B --> V[Validation and correction]
    V --> X[OpenShipments XML]
    X --> F[Configured import folder]
    F --> W[UPS WorldShip]
```

1. Configure reusable shipper information and the WorldShip import folder.
2. Enter, paste or import shipment rows.
3. Review the highlighted validation results.
4. Correct invalid records or export valid records only.
5. Generate a timestamped XML file for the configured WorldShip workflow.

## Technology Stack

- **Platform:** Windows desktop
- **Runtime:** .NET 8
- **Language and UI:** C# and WPF/XAML
- **Presentation architecture:** MVVM with command-driven views and bindable validation state
- **Data formats:** semicolon-delimited CSV, JSON for local application state, UTF-8 XML for WorldShip
- **Integration protocol:** file-based UPS WorldShip OpenShipments XML
- **Runtime model:** offline-first; no application backend is required for core operation

## Architecture

The stabilized WPF application separates user interaction from shipment rules and file integration:

| Layer | Responsibility |
| --- | --- |
| Views | WPF/XAML windows, shipment grid, settings, nomenclature and dialogs |
| ViewModels | Commands, selection, editing state, localization and validation feedback |
| Domain | Shipper, recipient, shipment, package, billing and customs concepts |
| Validation | Required, conditional, numeric and dependent-field rules |
| Application services | CSV mapping, XML generation, local settings, export logging and localization |
| Infrastructure | Local files and the configured WorldShip import directory |

This boundary keeps carrier-file generation independent from the presentation layer and allows validation rules and format adapters to evolve without embedding them in UI controls.

## Problems Addressed

- Repeatedly entering shipments one at a time in WorldShip.
- Reconciling user-friendly labels with carrier-specific codes.
- Finding missing or inconsistent values in wide shipment tables.
- Separating always-required fields from international or option-dependent fields.
- Delivering XML consistently to a watched import directory while retaining a manual save option.
- Supporting multilingual operators without changing the exported carrier codes.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md).

## Operational Scope vs Experiments

### Operational

The table editor, CSV import/export, local state persistence, eight-language interface, conditional validation, invalid-row handling, configurable output directory and OpenShipments XML generation are operational product features.

### Experimental or planned

The following are not presented as production capabilities:

- Direct UPS APIs, OAuth, rating, tracking or integrated address validation.
- Advanced return products beyond the documented file-based options.
- Multiple notification recipients and account-specific option discovery.
- Dangerous goods, alcohol, biological materials or lithium-battery workflows.
- Automatic certification against every WorldShip release, country or UPS contract.
- Shared cloud profiles, multi-user synchronization or centralized audit storage.

## Limitations

- Windows and a separately installed, compatible UPS WorldShip configuration are required.
- XML acceptance depends on the WorldShip version, import setup, UPS account, destination and enabled services.
- Validation catches known preparation errors but cannot guarantee carrier acceptance.
- The current batch model represents one package record per shipment row.
- State/province is optional in the editor and should be supplied where the destination or business process requires it.
- Regulated-goods workflows are outside the supported scope.
- Local operational files remain under the user's control and should be protected according to the organization's data policy.

## Publication Scope

This repository is documentation-only. It intentionally contains no application source code, executable, installer, signing material, private integration mapping, secret or customer data.

## Availability

The application is distributed separately from this public showcase. No software license or permission to use unpublished implementation assets is granted by this repository.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
