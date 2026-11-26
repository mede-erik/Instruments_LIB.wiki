# Testing on hardware

Three levels, from the safest: **offline checks** (the library against the schemas), **dry run** (the commands a call would send, read against the manual, no instrument) and **live test** (the interactive tool of the application, with the instrument connected, read-only first).

You do not need to know SCPI: the test tool uses the same logical calls as the application and shows the exact commands it sends.

1. Clone the application with the library submodule and `pip install -r requirements.txt`.
2. Run the offline checks and the dry run for your model.
3. Run the live test following the checklist of your category (oscilloscope, power supply, load, datalogger, multimeter).
4. Report: the model id and firmware (the `*IDN?` answer), the interface and its settings, the session text, and for every failing call its name, the commands line and the error (`CALL-001` not supported, `CALL-002` value not handled, `CALL-003` invalid argument, `CALL-004` a command failed, `CALL-005` answer not recognised).

Safety: start with queries; only then write settings, with the load or output disconnected.

Full guide: [TESTING.md](https://github.com/mede-erik/Instruments_LIB/blob/main/TESTING.md). When the test lets a model leave the experimental state: section 9 of the same file.
