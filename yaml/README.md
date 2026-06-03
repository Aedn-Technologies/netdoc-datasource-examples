# YAML examples

Two YAML files demonstrating both structures supported by NetDoc Pro's YAML reader.

## Files

| File | Structure | Typical source |
|------|-----------|---------------|
| `devices_list.yaml` | List of maps | Ansible inventory exports, custom scripts |
| `devices_dict.yaml` | Map of maps (dict style) | Ansible host_vars, Netbox exports |

## Supported structures

### List of maps

Each item in the list is one device. This is the most common format for programmatically generated inventory files:

```yaml
- ip: 192.168.1.1
  label: Core-Switch
  model: Catalyst 9300
```

### Map of maps

Top-level keys act as device identifiers. The key value is added as an extra `key` column in the row — useful if you want to bind by a slug rather than IP:

```yaml
core-switch:
  ip: 192.168.1.1
  label: Core-Switch
  model: Catalyst 9300
```

## Nested maps and dot notation

Nested YAML maps are flattened automatically using dot notation. For example:

```yaml
- ip: 192.168.1.1
  location:
    rack: Rack-A
    floor: "1"
```

Produces columns: `ip`, `location.rack`, `location.floor`. You can map `location.rack` to the `notes` property or any other device field.

## Format rules

- Encoding: UTF-8
- Indentation: spaces only — tabs are not valid YAML
- Both `.yaml` and `.yml` extensions are accepted

See [DATASOURCE_GUIDE.md](../DATASOURCE_GUIDE.md) for full setup instructions.
