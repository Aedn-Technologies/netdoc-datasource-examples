# Excel format reference

NetDoc Pro reads the **first sheet** of any `.xlsx` workbook. The first row must contain column headers. Sheet name does not matter.

## Format rules

- Format: `.xlsx` only — `.xls` is not supported
- Only the first sheet is read
- First row = column headers (any names)
- Empty rows are skipped automatically
- Column names can be anything — mapped to device properties in the UI

## Creating an Excel data source

The simplest approach is to use an existing inventory spreadsheet you already maintain:

1. Open the file in NetDoc Pro's data source panel
2. NetDoc Pro reads the first sheet and shows all column headers
3. Select the bind column (the column containing device IPs or labels)
4. Map each column to a device property

## Equivalent CSV

The Excel format accepts the same column layouts as the CSV examples. To create a working Excel data source from this repository:

1. Open `csv/devices_simple.csv` in Excel
2. Save as `.xlsx`
3. Point NetDoc Pro at the `.xlsx` file
4. Use the mapping from `mappings/generic_mapping.json` as your configuration reference

## Common issues

| Issue | Fix |
|-------|-----|
| File not read | Ensure format is `.xlsx` — resave from Excel if needed |
| Only some rows imported | Check for merged cells or blank rows in the sheet — both can interrupt reading |
| Wrong data imported | Check that your data is on the **first** sheet, not a later tab |
