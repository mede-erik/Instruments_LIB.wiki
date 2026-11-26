# Glossary

| Word | Meaning |
|---|---|
| **category** | a kind of instrument: power supplies, oscilloscopes, multimeters, ... (`*_series` list in the JSON, one schema file) |
| **series** | models that share one command set (`series_id`) |
| **model** | one instrument (`id`, for example `OSC_Rigol_DS1054Z`) |
| **logical call** | a named operation with fixed arguments, the same for every instrument of a category |
| **schema** | the contract of a category: its calls, arguments and result types (`schema/*.json`) |
| **mandatory / optional call** | defined by every series of the category / only by the series whose manual documents it |
| **step** | one unit of a call: `write`, `query`, `read` or `delay` |
| **map / response_map** | translation of a logical value into the instrument's text, and back |
| **parser** | a named function of the application that turns several raw answers into one value (waveform, S-parameters, trace) |
| **driver** | code of the application for instruments without text commands (`"access": "driver"`) |
| **transport** | how the connection is opened: VXI-11, raw socket, USB-TMC, serial, GPIB |
| **experimental** | the model was not tested on a real instrument ([Model status](Model-status)) |
| **CALL-001 / 002 / 003 / 004 / 005** | not supported / value not handled / invalid argument / a command failed / answer not recognised |
| **SCPI** | the text command language of most instruments (Standard Commands for Programmable Instruments) |
| **VISA** | the standard layer to talk to instruments; the application uses pyvisa |
