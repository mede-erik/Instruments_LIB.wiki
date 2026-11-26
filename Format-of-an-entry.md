# Format of an entry

`instruments_lib.json` has one list per **category** (`power_supplies_series`, `oscilloscopes_series`, `multimeters_series`, `spectrum_analyzers_series`, ...). Each list holds **series**, and each series holds **models**.

```
instrument_library
  oscilloscopes_series
    series: Rigol_DS1000Z_Series
      common_scpi_commands   the calls shared by every model of the series
      models
        OSC_Rigol_DS1054Z    id, name, manufacturer, model, documentation_path,
                             interface, capabilities, scpi_commands, experimental
```

## Series

`series_id` (unique), `series_name`, `common_scpi_commands` (the calls with their SCPI syntax) and `models`. A series groups instruments that share one command set.

## Model

| Field | Meaning |
|---|---|
| `id` | unique, `{TYPE}_{MANUFACTURER}_{MODEL}`, for example `PSU_OWON_ODP3033` |
| `name`, `manufacturer`, `model` | names for the user |
| `documentation_path` | the PDF manual in `docs/` the commands were taken from |
| `interface` | the connection types (LXI, USB-TMC, SERIAL, GPIB), with the VISA address examples and, when the manual states them, the `transports` (raw socket port, serial settings) |
| `capabilities` | the limits and features: channels, ranges, bandwidth, ... (they differ by category) |
| `scpi_commands` | commands that replace (`{...}`), remove (`null`) or modify (`{"patch": {...}}`) those of the series for this model only |
| `experimental` | `true` = not tested on a real instrument; see [Model status](Model-status) |

Dataloggers are different: the mainframes are series, and the plug-in cards are in `datalogger_modules`.

The full description, with examples of each block: [README](https://github.com/mede-erik/Instruments_LIB/blob/main/README.md). Manual instruments (a bench supply without remote control) are **not** in the library: the application defines them in the project.
