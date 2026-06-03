# CSV examples

Four CSV files showing common real-world inventory export formats. All contain the same five example devices with different column naming conventions — demonstrating that NetDoc Pro accepts any column layout through its mapping system.

## Files

| File | Resembles |
|------|-----------|
| `devices_simple.csv` | Hand-built inventory spreadsheet |
| `devices_solarwinds.csv` | SolarWinds NPM node export |
| `devices_dhcp.csv` | Windows DHCP lease export |
| `devices_manageengine.csv` | ManageEngine OpManager export |

## Format rules

- First row = column headers (any names you choose)
- UTF-8 encoding
- Quoted fields and embedded commas are supported
- CRLF and LF line endings both accepted

## Matching mapping configurations

Each file has a pre-built mapping config in the `mappings/` folder showing the exact bind key and field mappings to configure in NetDoc Pro:

| CSV file | Mapping config |
|----------|---------------|
| `devices_simple.csv` | `mappings/generic_mapping.json` |
| `devices_solarwinds.csv` | `mappings/solarwinds_mapping.json` |
| `devices_dhcp.csv` | `mappings/dhcp_mapping.json` |
| `devices_manageengine.csv` | `mappings/manageengine_mapping.json` |

See [DATASOURCE_GUIDE.md](../DATASOURCE_GUIDE.md) for full setup instructions.
