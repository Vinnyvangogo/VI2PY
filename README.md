# VI2PY
LabVIEW to Python

# vi2py — convert LabVIEW VIs to Python GUI apps

`vi2py` reads LabVIEW `.vi` files directly. You don't need LabVIEW installed. For each VI it
generates a runnable Python app (PySide6 + pyqtgraph) with:

- **The same front panel:** the same controls and indicators, labels or captions, default
  values, ring items, tab pages, decoration frames, text and graph axes.
- **The same behaviour:** the block diagram is translated node by node, in dataflow order,
  into a `diagram()` method. **Run**, **Run Continuously** and **Abort** work like the
  LabVIEW toolbar. The diagram runs in a worker thread, so the panel stays responsive while
  loops run.

```bash
pip install numpy PySide6 pyqtgraph          # plus: nidaqmx (DAQmx VIs), pyvisa pyvisa-py (VISA VIs)
python -m vi2py                               # opens the converter window
python -m vi2py MyVI.vi Other.vi -o converted/  # or convert from the command line
python converted/myvi.py                      # add --run to start immediately
```

### Converter window

![Converter window](docs/converter_window.png)
<img width="900" height="520" alt="converter_window" src="https://github.com/user-attachments/assets/08d6d16d-42e3-4a2c-958e-7352d2e664da" />


Run `python -m vi2py` with no arguments, or double-click `vi2py_gui.pyw`, to open the converter window:

1. **Add VIs…**: select one or more `.vi` files, or drag them onto the window.
2. **Save location**: choose a folder. A folder named **`CONVERTED`** is created inside it. If you
   leave this empty, the folder of the first VI is used. If you choose a `CONVERTED` folder
   itself, the output goes straight into it instead of a nested one.
3. **Convert**: each VI goes to `CONVERTED/<VI name>/`, which is a self-contained folder you can
   copy anywhere. The table shows Done, Done with TODOs (and lists them), or Failed (with the reason).

**Open CONVERTED folder** opens the output in your file manager. **Run selected app** (or a
double-click on a row) starts the converted Python app.

### Command line

Each output folder contains `<vi_name>.py` (your app), `lvrt.py` (the runtime it imports), and
`vilib_*.py` when the VI uses a hardware library (`vilib_daqmx.py`, `vilib_visa.py`). The docstring at the
top of each generated file lists every front-panel object, its data type, the subVIs it calls,
and any **conversion gaps**. The same list is printed when you convert.

## Tested VIs

| VI | Result |
|---|---|
| *Waveform Graph Data Types.vi* (LabVIEW 2025 example) | No gaps. The output matches the original. |
| *Voltage - Continuous Input.vi* (NI-DAQmx example, LabVIEW 2022) | No gaps: 26 controls, 22 nodes, 84 wires, 9 DAQmx subVIs, a 6-way trigger Case Structure, a While Loop with Stop/error exit. Runs in simulation (screenshots in `examples/`). **Not yet run against real DAQ hardware.** |
| *GPIB with VISA functions.vi* (LabVIEW 2025 example) | No gaps: 4 controls, 10 nodes, 27 wires. VISA Open/Write/Read/Close, an Instr property node, Format Into String with an enum, String Subset, Spreadsheet String To Array, Simple Error Handler. Tested through real `pyvisa` (pyvisa-py) against a local TCP instrument, and in simulation; errors flow through the chain to the error dialog as in LabVIEW. **Not yet run against a real GPIB instrument.** |

## What is translated

| LabVIEW | Python |
|---|---|
| Numeric, Boolean (button or LED, Stop buttons latch), String, I/O name, Path, Ring/Enum (with sparse values such as DAQmx constants), Time Stamp, Tab control | `lvrt` widgets, with the VI's default values |
| Waveform Graph / Chart | `GraphWidget`, which accepts 1D, 2D, `(x0, dx, Y)` clusters, arrays of clusters, and waveforms with timestamps |
| Control / indicator terminals (including inside loops and cases) | `self.read('name')` / `self.write('name', value)` |
| Constants (numeric, Boolean, string, enum, π) | literals |
| For Loop and While Loop (N, i, auto-indexing tunnels, Stop if True) | `for` / `while` with `break` |
| Case Structure (Boolean, numeric, ring, tab, error-cluster selectors; ranges; default case) | `if` / `elif` / `else` |
| Bundle, Unbundle, Unbundle By Name, Build Array | `lvrt.bundle`, indexing, `lvrt.get_field`, `lvrt.build_array` |
| Error clusters | `lvrt.Cluster(status, code, source)`; subVIs skip work when an error comes in, like vi.lib does |
| **SubVI calls** | `self.call_vi("Name.vi", {terminal: value}, terminals=...)`, with terminal names read from the VI's connector pane |
| **Property nodes** | `self.property_node("Class", ref, [(property, read/write, value)], error_in)` |
| NI-DAQmx (Create Channel AI Voltage, Timing, Configure Logging, Trigger, Start, Read, Stop, Clear, and the Timing/Trigger properties) | `vilib_daqmx.py`, which uses NI's `nidaqmx` package |
| VISA Open, Write, Read, Close, and the Instr `Timeout Value` property | `vilib_visa.py`, which uses `pyvisa` |
| Format Into String (with or without a format string; enums format as their label), String Subset, Spreadsheet String To Array | `lvrt.format_into_string`, `lvrt.string_subset`, `lvrt.spreadsheet_string_to_array` |
| Array constants (numeric) | `np.array(...)` |
| Simple Error Handler | message box |

### DAQmx and simulation

`vilib_daqmx.py` calls the real `nidaqmx` API. If `nidaqmx` or the NI-DAQmx driver is missing,
or the configured device doesn't exist, it falls back to a **simulated device** (a noisy sine
wave at the configured rate). The window title and status bar then say **SIMULATED**.
Triggers are ignored in simulation. Set `LVRT_SIMULATE=0` to turn the fallback off and get
errors instead, or `LVRT_SIMULATE=1` to always simulate.

### VISA and simulation

`vilib_visa.py` calls `pyvisa`, so it works with NI-VISA, Keysight VISA or the pure-Python
`pyvisa-py` backend (GPIB with pyvisa-py also needs `linux-gpib` or `gpib-ctypes`). VISA Read
uses `viRead` directly, so it returns at END / termination character / byte count, as LabVIEW
does. If the resource can't be opened, it falls back to a **simulated instrument** that answers
`*IDN?`, `SOUR:FUNC SIN|SQU|RAND` and `SENS:DATA?` (an IEEE 488.2 `#4nnnn` block of 100
comma-separated samples), and the window says **SIMULATED**. `LVRT_SIMULATE` works as for DAQmx.

## Extending it

- **Your own subVIs:** the generated call raises `NotImplementedError` and lists the
  terminal names. Register an implementation anywhere before running the app:
  ```python
  @lvrt.register_vi("My Filter.vi")
  def my_filter(panel, inputs, terminals):
      return {"filtered": do_something(inputs["signal in"]), "error out": inputs.get("error in")}
  ```
- **Primitives:** LabVIEW stores built-in functions by internal ID, and there's no public
  table of what the IDs mean. Built in so far:
  - Confirmed: Multiply, Divide, Sine, Cosine.
  - Identified from their terminal names and types: String Subset, Spreadsheet String To
    Array, VISA Open, VISA Write, VISA Read, VISA Close.
  - Inferred from context and marked `(inferred)` in the output: Add, Or, and
    Get Date/Time In Seconds.

  Add more with a JSON file:
  ```json
  {"1054": {"name": "Subtract", "expr": "({0} - {1})"}}
  ```
  Primitives with several outputs can be described by connector slot (`parmIndex`, shown
  by `--dump`); see the VISA entries in `vi2py/prims.py`. Primitives that need a library call
  `self.call_prim("Name", ...)`, implemented with `@lvrt.register_prim("Name")`.
  ```bash
  python -m vi2py MyVI.vi --prims my_prims.json
  ```

## Known limits

- **Not translated yet** (they appear as `TODO`s): Event Structures, Sequences, shift registers,
  Bundle By Name, local/global variables, invoke nodes, VISA properties other than the timeout,
  non-numeric array constants, and most primitives.
- Converting a whole project (recursively converting your own subVIs) isn't automatic yet.
  Convert each subVI and register it as shown above.
- **Inferred from these three VIs, not from documentation:**
  - Case-structure default detection.
  - Which bit hides a label.
  - Which Stop buttons latch (guessed from the button name).
- **Layout adjustment:** some VIs store top-level control positions offset from their frames
  and labels. vi2py corrects this with an empirical fit, which moved the DAQmx example by −46 px.
- Password-protected block diagrams give you the front panel only.

`--dump` prints the decoded front-panel and block-diagram trees, which helps when adding
support for a new node type.

## Credits

The VI container and heap-format knowledge, and the tag-ID tables in `vi2py/tags.py`, come
from the MIT-licensed [pylabview](https://github.com/mefistotelis/pylabview) project
(© 2013 Jessica Creighton, 2019–2020 Mefistotelis).
