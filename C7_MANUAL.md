# C7 — Temperature staircase

Custom program for Chi.Bio that steps the thermostat setpoint upward and advances
each step on **media turnover**, not on a clock. Designed to run alongside Dither
(Zigzag) mode so a growth rate is measured at every temperature.

Implemented in `app.py`, inside `CustomProgram`, as the `elif (program=="C7")` branch.

---

## 1. What it does

At each step it holds one temperature until **both** conditions are met:

1. at least *N* working volumes of media have been exchanged, and
2. at least *M* minutes have passed.

Then it raises the setpoint by one increment and resets its turnover counter. After
the last step it holds that temperature indefinitely.

Turnover is counted from the fall in OD at each dilution:

```
Turnover += ln(OD_before / OD_after)
```

In a well-mixed vessel, exchanging a volume fraction `dV/V` lowers OD by that same
fraction, so this sum counts volumes exchanged. **It needs no pump flow
calibration.** Growth during the same cycle partly offsets the fall, so the count
reads slightly low and the staircase waits a little longer than asked — the safe
direction.

Only falls that follow a cycle in which Pump 1 actually ran are counted, so OD
noise during the free-growth phase cannot inflate the count.

---

## 2. CSV format

### File name and location

```
InputParameters_<M>.csv
```

where `<M>` is the reactor id: `InputParameters_M0.csv`, `InputParameters_M1.csv`, …

The path is relative, so the file must sit **in the same directory as `app.py`** on
the BeagleBone. **One file per reactor.**

### Contents

A single row of five comma-separated numbers. **No header row** — `CustomProgram`
reads `listin[0]`, so a header would be parsed as the parameters.

```
T_start,T_step,n_steps,turnovers_per_step,min_minutes_per_step
```

| Position | Name | Units | Meaning |
|---|---|---|---|
| 1 | `T_start` | °C | Temperature of step 1 |
| 2 | `T_step` | °C | Increment added at each step |
| 3 | `n_steps` | count | Total number of steps, including the first |
| 4 | `turnovers_per_step` | volumes | Media turnover required before advancing |
| 5 | `min_minutes_per_step` | minutes | Minimum time at a step before advancing |

The setpoint at step *k* (1-based) is `T_start + T_step × (k − 1)`.

### Shipped default

```
25,5,4,3,90
```

25 → 30 → 35 → 40 °C, advancing after 3 volume turnovers and at least 90 minutes.

### Worked examples

| CSV row | Result |
|---|---|
| `25,5,4,3,90` | 25/30/35/40 °C, 3 turnovers, 90 min floor (default) |
| `30,5,3,3,90` | 30/35/40 °C — skips the 25 °C rung, which may be below ambient |
| `25,5,4,4,90` | 4 turnovers per step; tighter µ, roughly 4 h longer |
| `25,3,6,3,90` | 25 → 40 °C in 3 °C steps |
| `20,10,3,3,120` | 20/30/40 °C, coarse steps, 2 h floor |
| `37,0,1,3,90` | Single step held at 37 °C — useful as a control run |

### Rules and limits

- Values are read with `float()`; `n_steps` is `int(float(...))`.
- Fewer than 5 values → C7 logs `C7 needs 5 values in <file>` to the terminal and
  does nothing. More than 5 are ignored, so extra columns are harmless.
- Setpoints are clamped to **0–50 °C** by `SetOutputTarget`.
- `T_step` may be negative for a descending staircase, but see the cooling warning
  in section 6.
- **The file is re-read every cycle.** Edit it while the experiment runs and the
  change takes effect within one cycle (60 s) — no restart needed.

---

## 3. How to activate it

Order matters: C7 moves the thermostat target but does not switch the heater on,
and it relies on dither for the growth rate.

| Step | Action | Notes |
|---|---|---|
| 1 | **Scan Devices** | Confirm the reactor is detected |
| 2 | Create `InputParameters_<M>.csv` | See section 2 |
| 3 | Set **OD zero** on sterile medium | OD0 panel: Raw auto-fills, type Actual |
| 4 | Set **OD target** | Becomes the dither centre; 0.4–0.5 suggested |
| 5 | Set **Volume** | 20 mL. Real volume once pumps are calibrated |
| 6 | Switch **Stir** on | |
| 7 | Switch **Thermostat** on | **Required** — C7 sets the target, not the heater |
| 8 | Press **Start** | Experiment begins |
| 9 | **Switch** under OD Regulation | Turbidostat on |
| 10 | **Dither OD** | Enabled only once OD regulation is on |
| 11 | Custom Program: select **C7**, New = **0**, press **Switch** | Starts the staircase |

### The "New" box

`New` sets `Status`, which C7 uses as its **cycle counter**. It is not a temperature
or a dwell time. **Always enter `0`** unless you deliberately want C7 to believe the
run is already partway through.

### Restarting

Pressing **Switch** again turns C7 off. Switching it back on resets `Status`,
`Step`, `Turnover` and `StepStart`, so **the staircase restarts at step 1**. Do not
use Switch to pick up new parameters — the CSV is re-read automatically.

---

## 4. Terminal messages

| Message | Meaning |
|---|---|
| `C7 warning: thermostat is OFF, ...` | Printed once at start. Setpoints will move but nothing will heat |
| `C7 warning: dither is OFF, ...` | Printed once at start. No growth rate will be recorded |
| `C7 step N of T: thermostat set to X C` | Setpoint changed |
| `C7 step N done at X C: growth rate G /h after V volumes in T min` | A step completed; `G` is the µ measured at that temperature |
| `C7 needs 5 values in ...` | CSV malformed or too short |

No message at all, with C7 showing ON, usually means the CSV is **missing**.
`CustomProgram` runs in a thread with no exception handling around the file open, so
a `FileNotFoundError` prints a traceback to the console and the program silently
does nothing.

---

## 5. What gets logged

Written to the run CSV every cycle:

| Column | Contents |
|---|---|
| `custom_prog_param1` | Commanded thermostat setpoint, °C |
| `custom_prog_param2` | Step number, 1-based |
| `custom_prog_param3` | Turnover accumulated in the current step, volumes |
| `custom_prog_status` | Cycle counter since the program started |
| `media_temp` | Measured culture temperature — compare against `param1` |
| `growth_rate` | Online µ estimate (zero unless dither is on) |

The full `sysData[M]` is also dumped to the run `.txt` every 10 cycles, so the
parameters in force are recorded with the run.

### Analysing several reactors

Each reactor advances on **its own** turnover, so reactors desynchronise: one may be
at 35 °C while another is still at 30 °C. This is correct — each waits for its own
steady state — but it means you must **align runs on `custom_prog_param2` (step
number), not on `exp_time`.**

---

## 6. Cautions

**Heating only.** The Chi.Bio has no cooling. A step *up* is reached in minutes; a
step *down* relies on passive cooling through the vial wall and may take tens of
minutes, or never arrive if the target is below ambient.

**25 °C may be unreachable.** With a room at 22–25 °C and the board's own
electronics warming the enclosure, the vial may sit above 25 °C with the heater off.
Check `media_temp` during step 1. If it reads materially above the command, the
bottom rung is not real — start at 30 °C instead.

**A slow step stretches the run.** Turnover is growth-driven, so anything that
inhibits growth lengthens its own step. In simulation, a step at µ = 0.4 /h took
32.6 h against 2.6 h at µ = 1.5 /h. There is **no maximum-time cap**: if growth
arrests mid-staircase, C7 will wait indefinitely.

**The minutes floor rarely binds.** At µ = 1.5 /h, 3 turnovers already takes about
2.6 h, well past 90 minutes. The floor only matters above roughly µ = 2.3 /h. To
tighten a fast step, raise `turnovers_per_step`, not `min_minutes_per_step`.

**Discard the first hour of `growth_rate`.** The estimator is seeded at 2.0 /h from
`GrowthRate.default` and takes 40–60 min to converge.

**One program at a time per reactor.** `Custom.Program` holds a single value, so C7
cannot run alongside C1–C6 on the same reactor.

---

## 7. Parameters not in the CSV

These are code-level and have no UI control:

| Parameter | Location | Default |
|---|---|---|
| `Zig` — dither band half-width | `app.py` `sysData` template | 0.04 |
| `DoseMin` / `DoseSplit` / `DoseMax` | `sysData[M]['Pump1']` | 0.1 / 2.0 / 5.0 mL |
| `Ratio` — outflow as a multiple of feed | `sysData[M]['Pump2']` | 3.0 |
| `FlowRate` — pump calibration, mL/s | `sysData[M]['PumpN']` | 0.0, set from the Dose Cal panel |

Volumetric dosing engages only when **both** Pump 1 and Pump 2 have a non-zero
`FlowRate`. Until then the original duty-cycle pump law runs instead.
