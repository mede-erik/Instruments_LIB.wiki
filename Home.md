# Instruments_LIB wiki

The instrument library of [Open Lab Automation](https://github.com/mede-erik/Open-Lab-Automation): a JSON file that says, for each instrument, which commands to send for each *logical call* (`set_voltage`, `read_waveform`, ...). The software never builds SCPI strings itself.

The README and the files in the repository are the reference; these pages are short guides that link to them.

| Page | What it is for |
|---|---|
| [Format of an entry](Format-of-an-entry) | how `instruments_lib.json` is organised: categories, series, models |
| [Logical calls](Logical-calls) | the call schemas in `schema/`, mandatory and optional calls, the translation layer |
| [Adding a model](Adding-a-model) | the steps to put a new instrument in the library |
| [Testing on hardware](Testing-on-hardware) | how to test a model on a real instrument and report it |
| [Model status](Model-status) | which models are tested (the `experimental` flag) |
| [Glossary](Glossary) | the words used in the library |

Quick links: [README](https://github.com/mede-erik/Instruments_LIB/blob/main/README.md) · [COMMAND_NAMES.md](https://github.com/mede-erik/Instruments_LIB/blob/main/COMMAND_NAMES.md) (the canonical call names) · [docs/COMMANDS.md](https://github.com/mede-erik/Instruments_LIB/blob/main/docs/COMMANDS.md) (syntax per series) · [TESTING.md](https://github.com/mede-erik/Instruments_LIB/blob/main/TESTING.md) · [schema/](https://github.com/mede-erik/Instruments_LIB/blob/main/schema/README.md)
