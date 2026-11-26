# Adding a model

Rule: a command goes into the library **only if the manual of the instrument documents it or it was verified on the instrument**. Nothing from memory or by analogy.

1. **Ask or prepare.** To ask for a new instrument, open an issue with the *New instrument* template (it asks for the manual, the interfaces and whether you can test it). To do it yourself, continue below.
2. **Put the manual** in `docs/{Manufacturer}/{Series}/` and set `documentation_path`.
3. **Find the series.** If the instrument has the same command set as an existing series, add a model to that series (with a `scpi_commands` patch for the differences). Otherwise add a new series to the right category.
4. **Write the calls.** Use the call names of the schema ([COMMAND_NAMES.md](https://github.com/mede-erik/Instruments_LIB/blob/main/COMMAND_NAMES.md)); define every mandatory call the manual documents, and the optional ones it documents. Translate values with `map`/`response_map`.
5. **Fill `interface` and `capabilities`** from the manual. Write `transports` only if the manual states them.
6. **Set `"experimental": true`.** It changes only after a test on a real instrument ([Model status](Model-status)).
7. **Update the docs**: the README (categories, the tested-models table), `docs/COMMANDS.md`, and run `python3 schema/generate_command_names.py`.
8. **Run the checks**: `python3 Tests/check_conformance.py --strict` and `python3 -m pytest Tests -q`.
9. **Open a pull request** to `main`, with the manual pages the commands come from.

A new **category** also needs a schema file in `schema/`, the category in the application's type lists and a name in its five language files.

More: [TESTING.md section 8](https://github.com/mede-erik/Instruments_LIB/blob/main/TESTING.md), [schema/README.md](https://github.com/mede-erik/Instruments_LIB/blob/main/schema/README.md).
