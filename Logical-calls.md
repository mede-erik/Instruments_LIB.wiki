# Logical calls

A **logical call** is an operation with a fixed name and fixed arguments, the same for every instrument of a category: `handle.call("set_channel_scale", channel_number=1, value=0.5)`. The library says which SCPI each model needs for it.

## The schemas

One file per category in [`schema/`](https://github.com/mede-erik/Instruments_LIB/blob/main/schema/README.md) is the contract: the calls, their arguments (name, type, unit, limits), and the type of the result. Each call is:

- **mandatory** if every manual of the category documents it: a series must define it;
- **optional** if at least one manual documents it: a series defines it only when its own manual does.

A call that a model does not define is *not supported* (`CALL-001`); a value it does not handle is *not handled by this model* (`CALL-002`). The software never replaces a missing call with a guessed command.

## Where the names are

[COMMAND_NAMES.md](https://github.com/mede-erik/Instruments_LIB/blob/main/COMMAND_NAMES.md) is the canonical list, generated from the schemas (`python3 schema/generate_command_names.py`). [docs/COMMANDS.md](https://github.com/mede-erik/Instruments_LIB/blob/main/docs/COMMANDS.md) shows the SCPI syntax of each call per series.

## How an entry implements a call

In `instruments_lib.json` a call is a single `syntax` or a list of `steps` (`write`, `query`, `read`, `delay`), with placeholders for the arguments. The translation layer:

- `map`: logical value → instrument text (a value not in the map gives `CALL-002`);
- `response_map`: the instrument's text → logical value;
- derived parameters (`from`, `expr`), `parse` (a named parser of the application for waveforms and S-parameters), `when` and `foreach` for steps that depend on an argument.

Models without text commands (the Analog Discovery, the LiteVNA) use `"access": "driver"`. Details and examples: [schema/README.md](https://github.com/mede-erik/Instruments_LIB/blob/main/schema/README.md).

## Checks

`python3 Tests/check_conformance.py --strict` checks the library against the schemas; `python3 -m pytest Tests -q` runs the structural tests.
