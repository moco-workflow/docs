---
sidebar_label: Excel
---

# Excel Activities

Six activities read and change spreadsheet workbooks: `excel.inspect`, `excel.read`, `excel.find`,
`excel.create`, `excel.edit` and `excel.convert`. Use them to pick data out of a report
someone sent, build a formatted workbook from query results, or update a shared template in
place.

| Format | Read | Write / edit |
| --- | --- | --- |
| `.xlsx`, `.xlsm` (macros kept) | yes | yes |
| `.xls`, `.xlsb`, `.ods` | yes | no. `excel.convert` to xlsx first |
| `.csv` | yes, as one sheet named `Sheet1` | through `excel.convert` |

No credentials are needed. The activities run on the worker.

## Where workbooks come from

Every activity that reads takes a `source`, and every activity that writes takes an `output`:

```yaml
source: { file_path: reports/q3.xlsx }             # a file under MOCO_EXCEL_FILE_DIR (format: file is the default)
source: { format: base64, data: "{{ b64 }}" }      # inline bytes
output: { file_path: reports/q3-summary.xlsx }     # write a file, returns its path
output: { format: base64 }                         # return the bytes inline
```

`file` paths are relative to `MOCO_EXCEL_FILE_DIR`, and paths that escape it are rejected.
`MOCO_EXCEL_FILE_DIR` defaults to `MOCO_GDRIVE_FILE_DIR`, so a workbook downloaded with
[`gdrive.download`](./gdrive.md#gdrivedownload) in `file` mode can be read, edited and uploaded
again without copying any bytes through the workflow:

```yaml
- task_name: fetch
  activity:
    type: gdrive.download
    input: { auth: "{{ gdrive_auth }}", file_id: "{{ file_id }}", output_format: file, file_path: in/budget.xlsx }
- task_name: update
  activity:
    type: excel.edit
    input:
      source: { file_path: in/budget.xlsx }
      ops: "{{ budget_ops }}"
- task_name: publish
  activity:
    type: gdrive.upload
    input: { auth: "{{ gdrive_auth }}", file_id: "{{ file_id }}", source_format: file, file_path: in/budget.xlsx, name: budget.xlsx }
```

`base64` copies the whole file into workflow history, so use it only for small files. The file
must stay on one worker between steps. That holds on the in-memory runtime and on a single
worker. With several Temporal workers, use `base64`, or keep the chain inside one
`builtin.execute_workflow`.

A source's format is detected from its extension, or from its content when there is none. Set
`file_type` to override it. CSV sources also take `csv_delimiter` and `csv_encoding` (default
`utf-8-sig`).

### Environment

| Variable | Effect |
| --- | --- |
| `MOCO_EXCEL_FILE_DIR` | Root for `file` paths (default: `MOCO_GDRIVE_FILE_DIR`, itself `/tmp/moco/gdrive`) |
| `MOCO_EXCEL_MAX_FILE_SIZE_MB` | Largest workbook read or written (default 50) |
| `MOCO_EXCEL_MAX_READ_CELLS` | Most cells one `excel.read` returns, before paging (default 100000) |

## Formulas

A string that starts with `=` is written as a formula. moco saves workbooks without computed
results, and marks them so that Excel recalculates every formula when the file is opened. When
reading, `values` picks what a formula cell returns:

| `values` | Returns | Notes |
| --- | --- | --- |
| `cached` (default) | The result Excel last saved | `null` for a workbook that no one has opened in Excel since moco wrote it |
| `formulas` | The formula text, e.g. `=SUM(B2:B9)` | xlsx/xlsm only |
| `evaluated` | The result, computed on the worker | xlsx/xlsm only. Covers the common functions, named ranges and cross-sheet references. Slower on large workbooks |

To read back numbers that moco itself just wrote as formulas, use `evaluated`.

## Defaults

| Activity | Timeout | Max attempts |
| --- | --- | --- |
| `excel.inspect`, `excel.read`, `excel.find` | 300 s | 3 |
| `excel.create`, `excel.edit`, `excel.convert` | 300 s | **1** |

:::note Writes are not retried
An `excel.edit` that overwrites its source is not idempotent. If the save succeeded but the
reply was lost, a retry would apply `append_rows` a second time. To retry safely, write to a new
`output.file_path`.
:::

---

## `excel.inspect`

Describes a workbook without reading its cells.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `source` | source | yes | — | The workbook |
| `include_merged_ranges` | bool | no | `false` | List merged ranges per sheet |

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `file_type` | str | `xlsx`, `xlsm`, `xls`, `xlsb`, `ods` or `csv` |
| `size_bytes` | int | File size |
| `active_sheet` | str | The sheet that opens first, and the one `excel.read` uses by default |
| `sheets` | list | Per sheet: `name`, `index`, `state` (visible/hidden/veryHidden), `dimensions` (e.g. `A1:F120`, `null` if empty), `max_row`, `max_column`, `tables` (`name`, `ref`), `charts`, `images`, `merged_ranges` |
| `defined_names` | dict | Named range → reference |
| `has_unsupported_drawings` | bool | The file has shapes, text boxes, form controls or ActiveX. `excel.edit` drops these |

---

## `excel.read`

Reads cells from one sheet: its used range, an A1 `range`, an Excel `table` or a `named_range`.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `source` | source | yes | — | The workbook |
| `sheet` | str \| int | no | active sheet | Sheet name (case-insensitive) or 0-based position |
| `range` | str | no | used range | `B2:F50`, `A:C` (whole columns), `3:10` (whole rows) |
| `table` | str | no | — | Read an Excel table by name (xlsx/xlsm) |
| `named_range` | str | no | — | Read a workbook-scope named range (xlsx/xlsm) |
| `header_row` | int | no | `1` | Row within the range holding column names. `0` = no header, columns are named `A`, `B`, ... |
| `shape` | enum | no | `records` | `records` (objects), `rows` (lists), `columns` (name → list) |
| `values` | enum | no | `cached` | See [Formulas](#formulas) |
| `offset` | int | no | `0` | Data rows to skip, for paging |
| `limit` | int | no | — | Most data rows to return |
| `skip_empty_rows` | bool | no | `true` | Drop rows with no values |

Blank header cells take their column letter, and repeated ones get a suffix (`amount_2`). Dates
come back as ISO 8601 strings, and error cells as text such as `#DIV/0!`.

**Output**

| Field | Type | Description |
| --- | --- | --- |
| `sheet` | str | Sheet read |
| `range` | str | Range read, e.g. `A1:D20` |
| `headers` | list[str] | Column names (`null` for `shape: rows` with `header_row: 0`) |
| `data` | list \| dict | The rows, in the requested shape |
| `row_count` | int | Rows in this page |
| `total_rows` | int | Data rows in the range |
| `offset` | int | Offset applied |
| `next_offset` | int \| null | Pass back as `offset` for the next page |
| `truncated` | bool | Whether more rows remain |

**Example**: read a report page by page

```yaml
- task_name: read-orders
  activity:
    type: excel.read
    input:
      source: { file_path: inbox/orders.xlsx }
      sheet: Orders
      limit: 500
      offset: "{{ next_offset or 0 }}"
  output:
    set:
      - orders: "{{ (orders or []) + _['data'] }}"
      - next_offset: "{{ _['next_offset'] }}"
```

---

## `excel.find`

Finds cells by value.

**Input**

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `source` | source | yes | — | The workbook |
| `query` | str \| number \| bool | yes | — | What to look for |
| `match` | enum | no | `contains` | `contains`, `equals` (numbers compare as numbers) or `regex` (Python `re.search`) |
| `case_sensitive` | bool | no | `false` | Match case |
| `sheets` | list | no | all | Sheets to search |
| `range` | str | no | — | Limit the search to this range on each sheet |
| `values` | enum | no | `cached` | `cached`, or `formulas` to search formula text |
| `max_results` | int | no | `100` | Stop after this many |

**Output**: `matches` (each has `sheet`, `cell`, `row`, `column` and `value`), `match_count`,
`truncated`.

---

## `excel.create`

Creates an xlsx from records or rows. Each entry in `sheets`:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | str | — | Sheet name (≤ 31 chars, none of `[]:*?/\`) |
| `records` | list[dict] | — | One object per row. Header from `columns` or the keys, in first-seen order |
| `rows` | list[list] | — | One list per row. A header is written first when `columns` is set |
| `columns` | list[str] | — | Header names and column order |
| `header_style` | bool | `true` | Bold header with a grey fill |
| `column_widths` | dict \| `"auto"` | `"auto"` | Width per column letter, or fit to content |
| `freeze_header` | bool | `false` | Keep the header row visible while scrolling |
| `auto_filter` | bool | `false` | Filter buttons on the header |
| `table_name` | str | — | Format the data as an Excel table |
| `table_style` | str | `TableStyleMedium9` | Table style |
| `number_formats` | dict | — | Format per column (by header or letter), e.g. `{amount: "#,##0.00"}` |

Plus `output`. Returns `output` (`format`, `data`, `file_type`, `size_bytes`) and `sheets`.

Values can be plain JSON. To store a date, or a string that starts with `=` as text, give a typed
cell instead: `{value: "2026-12-01", type: date}`. The types are `text`, `number`, `date`,
`datetime`, `time`, `formula` and `bool`, and `number_format` can be added to any of them.

```yaml
- task_name: build-report
  activity:
    type: excel.create
    input:
      sheets: "{{ [{'name': 'Orders', 'records': orders, 'freeze_header': True, 'table_name': 'Orders'}] }}"
      output: { file_path: "out/orders-{{ today }}.xlsx" }
```

---

## `excel.edit`

Applies an ordered list of `ops` to one in-memory copy of an xlsx/xlsm, then saves it once.
**If any op fails, nothing is written**, and the error names the op, e.g.
`ops[3] (insert_rows): sheet 'Sumary' not found`.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `source` | source | yes | — | The workbook |
| `ops` | list | yes | — | The edits, in order. See below |
| `output` | output | no | overwrite the source | Where to write. A base64 source defaults to base64 output |

**Output**: `output`, `ops_applied`, `results` (a one-line summary per op) and `warnings`.

Every op has an `op` field, and most take a `sheet` (default: the active sheet). Cells and ranges
use A1 notation. Row numbers are 1-based, sheet positions 0-based.

| Group | Op | Fields |
| --- | --- | --- |
| Cells | `set_cells` | `cells: {A1: value, ...}`, `as_text` |
| | `write_range` | `start`, `rows` or `records` (+ `columns`, `include_header`) |
| | `append_rows` | `rows`, or `records` matched to the row-1 headers (unknown keys add header columns) |
| | `clear_range` | `range`, `clear_styles` |
| | `copy_range` | `range`, `dest`, `dest_sheet`, `values_only`. Relative formula references shift |
| | `move_range` | `range`, `rows`, `cols`, `translate` |
| | `sort_range` | `range`, `by: [{column, descending}]` (header name or letter), `has_header` |
| Structure | `insert_rows` / `delete_rows` | `index`, `amount` |
| | `insert_cols` / `delete_cols` | `column` (letter or number), `amount` |
| | `add_sheet` | `name`, `index`, `if_exists` (`error`/`skip`/`replace`) |
| | `delete_sheet` | `name`, `missing_ok` |
| | `rename_sheet`, `copy_sheet` | `sheet`, `new_name` |
| | `move_sheet` | `sheet`, `index` |
| | `set_sheet_state` | `state` (`visible`/`hidden`/`veryHidden`), `active`, `tab_color` |
| | `merge` / `unmerge` | `range` |
| Formatting | `style_range` | `range`, `font` (`name`, `size`, `bold`, `italic`, `underline`, `strike`, `color`), `fill.color`, `number_format`, `alignment` (`horizontal`, `vertical`, `wrap_text`, `indent`, `text_rotation`), `border` (`style`, `color`, `sides`, `outline`) |
| | `set_column_width` | `columns: {A: 20, B: auto}` |
| | `set_row_height` | `rows: {1: 30}` |
| | `freeze_panes` | `cell` (`A2` freezes row 1; `null` unfreezes) |
| | `auto_filter` | `range` (default: used range), `clear` |
| Data | `add_table` | `name`, `range`, `style`, `show_row_stripes` |
| | `add_data_validation` | `range`, `type` (`list`, `whole`, `decimal`, `date`, `time`, `textLength`, `custom`), `values` (dropdown), `operator`, `formula1`, `formula2`, `error`, `prompt` |
| | `add_conditional_format` | `range`, `rule` (`cell_is`, `formula`, `color_scale`, `data_bar`), `operator`, `formula`, `fill_color`, `font_color`, `bold`, scale/bar colours |
| | `define_name` | `name`, `range` |
| | `add_hyperlink` | `cell`, `target` (URL, or `#'Sheet'!A1`), `text`, `tooltip` |
| | `add_comment` | `cell`, `text`, `author` |
| | `protect_sheet` / `unprotect_sheet` | `password` |
| Visuals | `add_chart` | `type` (`bar`, `column`, `line`, `pie`, `scatter`, `area`), `data_range`, `categories_range`, `data_sheet`, `titles_from_data`, `title`, axis titles, `anchor`, `width`/`height` (cm), `stacked`, `style` |
| | `add_image` | `image` (`{file_path}` or `{format: base64, data}`), `anchor`, `width`/`height` (px; one keeps the aspect ratio) |

Colours are hex RGB (`C00000` or `#c00000`).

**Example**

```yaml
- task_name: format-report
  activity:
    type: excel.edit
    input:
      source: { file_path: out/report.xlsx }
      ops:
        - { op: set_cells, sheet: Data, cells: { E1: total, E2: "=C2*D2" } }
        - { op: copy_range, sheet: Data, range: E2, dest: E3 }      # =C3*D3
        - { op: style_range, sheet: Data, range: "C2:E{{ last_row }}", number_format: "#,##0.00" }
        - { op: add_conditional_format, sheet: Data, range: "E2:E{{ last_row }}", rule: data_bar }
        - { op: add_sheet, name: Chart }
        - op: add_chart
          sheet: Chart
          data_sheet: Data
          type: column
          data_range: "E1:E{{ last_row }}"
          categories_range: "A2:A{{ last_row }}"
          title: Totals
```

:::caution Things excel.edit does not adjust
- Inserting or deleting rows or columns does not rewrite formulas, merged ranges, tables or
  charts that point at the cells that moved. A warning is returned when the sheet has any.
- `rename_sheet` does not update formulas that use the old name.
- `sort_range` moves values, not formatting, and moves formulas without adjusting them.
- Shapes, text boxes, form controls and ActiveX objects are dropped when the file is saved.
  Charts, images, tables, validation and conditional formatting are kept. `excel.inspect`
  reports `has_unsupported_drawings` beforehand.
:::

:::tip Building ops from data
A `{{ }}` expression can stand for a whole input field (`ops: "{{ my_ops }}"`), or for any
string nested inside one (`range: "A2:A{{ n }}"`). A schema-checked non-string field nested
inside an op, such as `cells`, `rows` or `records`, cannot be an expression on its own. Build
those ops in a `set` task and pass the whole list in, as `moco-examples/activities/excel.yaml`
does.
:::

---

## `excel.convert`

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `source` | source | yes | — | Any supported format |
| `to` | enum | yes | — | `xlsx`, `csv` or `json` |
| `sheet` | str \| int | no | active sheet | Sheet to export, for `csv` and `json` |
| `header_row` | int | no | `1` | For `json`: header row (`0` = name columns by letter) |
| `values` | enum | no | `cached` | `cached` or `evaluated`, for `csv` and `json` |
| `csv_delimiter` | str | no | `,` | CSV output delimiter |
| `csv_encoding` | str | no | `utf-8` | CSV and JSON output encoding |
| `output` | output | yes | — | Where to write |

`to: xlsx` copies every sheet. From xlsx/xlsm it keeps formulas and formatting, and drops
macros. From xls/xlsb/ods/csv it keeps values only. `to: json` writes a list of records, one per
non-empty row. CSV values that look like plain numbers become numbers. Codes with leading zeros,
such as `02139`, stay text.

**Output**: `output`, `sheets`, `rows_written`.
