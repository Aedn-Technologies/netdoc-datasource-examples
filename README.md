# NetDoc Pro — Data Source Examples

Example files and mapping configurations for the NetDoc Pro data source feature (Business tier).

NetDoc Pro can read any CSV, Excel, or YAML file and map its columns to device properties on your canvas — keeping your diagram in sync with your existing inventory tools automatically.

## How it works

1. Point NetDoc Pro at any inventory file (CSV, Excel, or YAML)
2. Choose which column holds the device IP or label — this is the **bind key** that matches rows to canvas nodes
3. Map your file's columns to device properties (`model`, `osVersion`, `status`, etc.)
4. NetDoc Pro watches the file for changes and updates the canvas automatically

**There is no required column format.** Bring your existing export file as-is and map it in the UI.

## What's in this repository

- **[DATASOURCE_GUIDE.md](DATASOURCE_GUIDE.md)** — Full reference: file format rules, all mappable properties, status normalisation, and setup walkthrough
- **[csv/](csv/)** — Example CSV files in four common export formats
- **[excel/](excel/)** — Excel format reference and guidance
- **[yaml/](yaml/)** — YAML examples in both supported structures
- **[mappings/](mappings/)** — Pre-built mapping configurations for each example file

## Quick start

1. Download any file from `csv/` that resembles your existing inventory export
2. Open the matching mapping config from `mappings/` to see exactly how to configure the bind key and field mappings in NetDoc Pro
3. Point NetDoc Pro at your real file using the same mapping

## Requirements

- **NetDoc Pro Business tier** — the data source feature is Business-only
- Files must be accessible on a local path or UNC share
- CSV and YAML: UTF-8 encoding
- Excel: `.xlsx` format only (not `.xls`)
- 

## Mappable device properties

| Property | Description |
|----------|-------------|
| `label` | Device name shown on canvas |
| `ip` | IP address |
| `mac` | MAC address |
| `model` | Device model |
| `osVersion` | Operating system version |
| `firmwareVersion` | Firmware version |
| `switchPort` | Switch port |
| `vlan` | VLAN |
| `status` | Online / offline state |
| `notes` | Free-text notes |
| `vendor` | Vendor name |
<img width="422" height="185" alt="data_source2" src="https://github.com/user-attachments/assets/8623830e-f135-40ce-af0f-d38b983c68d6" />


## Related

- [netdoc-api-examples](https://github.com/aedntechnologies/netdoc-api-examples) — REST API client examples
- [netdoc-prtg-integration](https://github.com/Aedn-Technologies/netdoc-prtg-integration) — PRTG webhook integration

## Licence

MIT. Free to use, modify, and redistribute. NetDoc Pro itself is a commercial product.
