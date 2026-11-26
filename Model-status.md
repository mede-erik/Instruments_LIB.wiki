# Model status

Every model has an `experimental` flag. `true` means the model was **not** tested on a real instrument: its commands come from the manual and may differ. `false` means it is supported.

The library has 130 models; 119 are experimental and 11 are not (as of the library `main` when this page was written).

| Model | Category | Evidence |
|---|---|---|
| `DL_Agilent_34970A` | dataloggers | real instrument over RS-232: 38 of 39 calls accepted; the 34972A is not tested |
| `OSC_Siglent_SDS804X_HD` | oscilloscopes | not tried individually: the command set of the SDS824X HD |
| `OSC_Siglent_SDS814X_HD` | oscilloscopes | not tried individually: the command set of the SDS824X HD |
| `OSC_Siglent_SDS824X_HD` | oscilloscopes | real instrument over LAN: readings, settings, 8/16-bit waveforms, whole-memory transfers |
| `OSC_Digilent_AnalogDiscovery2` | oscilloscopes | real device through the WaveForms runtime: oscilloscope only (no logic analyzer) |
| `VNA_Zenko_LiteVNA67` | network analyzers | real instrument through the whole library path: sweep, S11/S21, one-port calibration; not tried: two-port calibration, thru, a real kit |
| `FGEN_Digilent_AnalogDiscovery2` | function generators | real device: sine, square, triangle, amplitude, offset, W1 and W2 |
| `RFGEN_Keysight_N5171B` | rf signal generators | real instrument from the remote control panel: carrier, power, RF output, modulation |
| `RFGEN_Keysight_N5172B` | rf signal generators | not tried individually: the command set of the N5171B |
| `RFGEN_Keysight_N5181B` | rf signal generators | not tried individually: the command set of the N5171B |
| `RFGEN_Keysight_N5182B` | rf signal generators | not tried individually: the command set of the N5171B |

The LiteVNA 62 and 64, the HP 6034A and every other model are experimental. This page must match the JSON: the list in the README section "The `experimental` flag" is checked by a test, and this page is updated by hand when a flag changes.

How a model leaves the experimental state: [TESTING.md, section 9](https://github.com/mede-erik/Instruments_LIB/blob/main/TESTING.md). The tested-models table with the limits of each test is in the [README](https://github.com/mede-erik/Instruments_LIB/blob/main/README.md).

To list the flags yourself: `python3 -c "import json; d=json.load(open('instruments_lib.json'))['instrument_library']; print([m['id'] for v in d.values() if isinstance(v,list) for s in v if isinstance(s,dict) for m in s.get('models',[]) if m.get('experimental') is not True])"`
