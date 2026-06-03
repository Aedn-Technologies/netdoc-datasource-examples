# NetDoc Pro — Data Source Feature Guide

The data source feature lets NetDoc Pro read any CSV, Excel, or YAML inventory file and automatically update device properties on the canvas when the file changes. No fixed column format required — you map your file's columns to device properties in the UI.

---

## 1. The Bind Key Concept

The **bind key** is the link between a row in your file and a node on the canvas. Every row must contain a value that matches either the IP address or the label of an existing canvas node.

- **Bind key = `ip`** — the column in your file that holds the device IP address. Most common.
- **Bind key = `label`** — the column in your file that holds the device name, matching the label shown on the canvas node.

Rows whose bind key value does not match any canvas node are silently skipped. No error is produced — the row is simply ignored.

---

## 2. Mappable Device Properties

These are the canvas node properties a data source can update:

| Property | Description |
|----------|-------------|
| `label` | Device name shown on the canvas |
| `ip` | IP address |
| `mac` | MAC address |
| `model` | Device model string |
| `osVersion` | Operating system version |
| `firmwareVersion` | Firmware version |
| `switchPort` | Switch port identifier |
| `vlan` | VLAN tag |
| `status` | Online / offline state (see normalisation below) |
| `notes` | Free-text annotation |
| `vendor` | Vendor / manufacturer name |

You do not need to map all properties. Map only the columns that exist in your file and are useful to you.

---

## 3. Status Value Normalisation

When mapping a column to `status`, NetDoc Pro normalises the incoming value automatically:

| Source value | Normalised to |
|--------------|--------------|
| `up`, `online`, `active`, `1` | `online` |
| `down`, `offline`, `inactive` | `offline` |
| `warn`, `warning`, `degraded` | `warning` |
| anything else | `unknown` |

Values are matched case-insensitively.

---

## 4. File Format Rules

### CSV

- First row must be column headers
- Column names can be anything
- Quoted fields and embedded commas are supported
- Both CRLF and LF line endings are accepted
- Encoding: UTF-8

### Excel

- Only the **first sheet** is read — sheet name does not matter
- First row must be column headers
- Empty rows are skipped automatically
- Format: `.xlsx` only — `.xls` is not supported

### YAML

Two structures are supported:

**List of maps** — each item in the list is one device:

```yaml
- ip: 192.168.1.1
  label: Core-Switch
  model: Catalyst 9300

- ip: 192.168.1.2
  label: Firewall
  model: FortiGate 100F
```

**Map of maps** — top-level key becomes a `key` field in the row:

```yaml
core-switch:
  ip: 192.168.1.1
  label: Core-Switch
  model: Catalyst 9300

firewall:
  ip: 192.168.1.2
  label: Firewall
  model: FortiGate 100F
```

**Nested maps** are flattened using dot notation. A YAML key of `location.rack` produces the column name `location.rack`:

```yaml
- ip: 192.168.1.1
  location:
    rack: Rack-A
    floor: "1"
```

Produces columns: `ip`, `location.rack`, `location.floor`.

---

## 5. Refresh Modes

NetDoc Pro supports two refresh modes that can be used independently or together:

| Mode | How it works |
|------|-------------|
| **File watch** | Detects file changes instantly using OS file system events. Triggers immediately when the file is saved. No polling interval needed. |
| **Interval polling** | Re-reads the file every N minutes regardless of changes. Useful as a fallback for network shares where file watch events may not fire reliably. Set to `0` to disable. |

Both modes can run simultaneously. File watch provides instant updates; interval polling provides a safety net.

---

## 6. Setting Up a Data Source in NetDoc Pro

1. Open the **Data Sources** panel
2. Click **Add Data Source**
3. Browse to your inventory file (CSV, Excel, or YAML)
4. Select the file format
5. Choose the **bind column** — the column in your file that holds the device IP or label
6. Choose the **bind key** — whether to match against canvas node `ip` or `label`
7. Add field mappings — for each column you want to import, select the source column and the target device property
8. Set a refresh interval if needed (or leave at 0 for file-watch only)
9. Click **Save** — NetDoc Pro reads the file immediately and updates matching canvas nodes

---

## 7. Example Files in This Repository

| File | Format | Bind column | Typical source |
|------|--------|-------------|---------------|
| `csv/devices_simple.csv` | CSV | `ip` | Hand-built inventory spreadsheet |
| `csv/devices_solarwinds.csv` | CSV | `IPAddress` | SolarWinds NPM node export |
| `csv/devices_dhcp.csv` | CSV | `IP Address` | Windows DHCP lease export |
| `csv/devices_manageengine.csv` | CSV | `IP Address` | ManageEngine OpManager export |
| `yaml/devices_list.yaml` | YAML | `ip` | Ansible inventory / custom scripts |
| `yaml/devices_dict.yaml` | YAML | `ip` | Ansible host_vars style |

Each CSV example has a matching mapping config in `mappings/` showing the exact bind key and field mapping settings to use.

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No canvas nodes update | Bind key values don't match any canvas node IP or label | Check that the bind column values exactly match node IPs or labels on the canvas |
| Some rows update, others don't | Those devices are not on the canvas yet | Add the missing devices to the canvas first, then the data source will populate their properties |
| Status shows `unknown` | Status value not in the normalisation list | Check section 3 — use `up`, `down`, `active`, `online`, `offline`, or `warning` |
| Excel file not read | Wrong format | Ensure the file is `.xlsx` — resave from Excel if needed. `.xls` is not supported |
| YAML file not read | Invalid YAML syntax | Validate with a YAML linter. Check for tab characters (YAML requires spaces) |
| File watch not triggering | Network share not sending file events | Set an interval refresh (e.g. 5 minutes) as a fallback |
