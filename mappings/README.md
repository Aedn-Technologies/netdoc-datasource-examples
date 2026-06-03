# Mapping configurations

Pre-built mapping configurations for each CSV example file. Use these as a reference when configuring the bind key and field mappings in the NetDoc Pro data source UI.

## Files

| Config | Use with |
|--------|----------|
| `generic_mapping.json` | `csv/devices_simple.csv` and YAML examples |
| `solarwinds_mapping.json` | `csv/devices_solarwinds.csv` |
| `dhcp_mapping.json` | `csv/devices_dhcp.csv` |
| `manageengine_mapping.json` | `csv/devices_manageengine.csv` |

## How to use these configs

These files are **reference documents** — they show the exact settings to enter in the NetDoc Pro data source UI. They are not importable files.

For each mapping config, configure the following in the NetDoc Pro data source panel:

- **Bind column** — the `bindColumn` value: the column in your file that holds device IPs or labels
- **Bind key** — the `bindKey` value: whether to match against canvas node `ip` or `label`
- **Field mappings** — one entry per item in the `mappings` array: source column → target device property

## Config format reference

```json
{
  "name": "Human-readable name for this data source",
  "format": "csv",
  "bindKey": "ip",
  "bindColumn": "The column in your file containing IPs",
  "mappings": [
    { "sourceColumn": "Column name in your file", "nodeProperty": "label" },
    { "sourceColumn": "Another column", "nodeProperty": "model" }
  ],
  "refreshIntervalMin": 0
}
```

`refreshIntervalMin: 0` means file-watch only. Set to a positive integer for interval polling in addition to file watching.

See [DATASOURCE_GUIDE.md](../DATASOURCE_GUIDE.md) for the full list of mappable `nodeProperty` values.
