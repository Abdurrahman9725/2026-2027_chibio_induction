app.py summary (Chi.Bio operating system) - for planning

Source: full read of project doc app.py (header says "Chi.Bio Operating System V1.0", UI version string "Turbidostat V3.0"). Items marked (inferred) are my reading, not stated in the code or manual. I have not seen the user's actual multiplexer error output.

1. Architecture
Flask web server (threaded) running on a BeagleBone. Libraries: Adafruit_GPIO.I2C, Adafruit_BBIO.GPIO, smbus2, simplejson, numpy.
State: sysData[M] per reactor (M0-M7, deep copies), sysDevices[M] (I2C handles, pump threads), sysItems (register addresses, multiplexer channel bitmasks, watchdog).
One global lock serialises ALL I2C traffic and CSV writes. All reactors share one multiplexed bus.
Start-up: initialiseAll() creates the multiplexer handle (0x74, bus 2), waits 2 s for the watchdog, then initialise(M) for all 8 slots, then scanDevices("all").
Run under python app.py: application.run(debug=True, host='0.0.0.0', port=5000). Otherwise initialiseAll() runs on import. (debug=True plus no authentication is a security risk on a shared network.)
2. Hardware map
I2C bus 2. Multiplexer 0x74. Per reactor: thermometers 0x18 and 0x1b, DAC 0x48 (laser), AS7341 spectrometer 0x39, pump PWM 0x61, LED/stir/heat/UV PWM 0x60, IR thermometer on SMBus 0x5a.
GPIO: P8_11 = hardware watchdog (toggled about every 0.2 s; if it stops, the board powers everything down). P8_15 = multiplexer RESET (works on Control Board V1.2 and later). P8_17 = D-latch input, held high.
PWM chips get SubADDR3 moved to 0x73 at first use to avoid colliding with the multiplexer at 0x74.
3. I2C layer (I2CCom) - most relevant to the multiplexer problem

Sequence per call: acquire lock -> write mux control register (channel bitmask) -> read back and verify -> do device read/write -> write 0 to disconnect mux -> release lock.

Failure handling and what each log line means:

"Failed Multiplexer Comms N times": exception on write/read of 0x74. No acknowledge from the mux on bus 2 (address, bus number, wiring, power, reset line).
"Multiplexer didnt switch N times": mux answered but readback did not match the channel (noise, pull-ups, a device holding the bus).
At 3+ failures it writes 0 to disconnect and retries. At 5, 10 and 15 failures it toggles the watchdog and pulses P8_15 low for 0.1 s ("Did multiplexer hard-reset").
At more than 20 failures: sets watchdog OFF and calls os._exit(4). The program dies and the electronics power down. At startup this shows as the app exiting right after "Initialising devices".
Device-level retries: more than 10 failures -> os._exit(4). The internal thermometer is special: more than 2 failures sets present=0 (this is how absent reactors are detected). I2CCom on an absent device -> os._exit(4) ("bug in software").
setPWM verifies written registers (non-pump chips); more than 10 failed checks -> os._exit(4).
Manual (Operation1.pdf, troubleshooting): "Failed to Disconnect Multiplexer" or "Failed XYZ comms" that stop start-up or crash within minutes usually means a hardware fault; update the BeagleBone OS image and app.py to the latest GitHub version.

Debug checklist (inferred, to verify on the device):

ls /dev/i2c-* and i2cdetect -y -r 2: is 0x74 visible with no reactor attached, and is bus 2 the right bus on this OS image?
Is P8_15 high? Does Adafruit_BBIO work on this kernel/image? Run as root?
Which message appears first: "Failed Multiplexer Comms" (no ACK) or "didnt switch" (bad readback)?
Diff this app.py against upstream Chi.Bio on GitHub (manual says to use the latest).
4. Experiment loop (runExperiment), one thread per reactor, 60 s cycle
Stir off, wait 5 s to settle.
OD measured 4 times and averaged (laser on/off each time; AS7341 integration about 0.7 s plus overhead).
Temperatures, fluorescent proteins.
RegulateOD if OD regulation is on.
Light actuation on; custom program in its own thread if enabled.
Sleep for Pump 2 on-time plus 0.5 s so pumping and stirring do not overlap; stir back on (spin-up takes up to about 3 s).
Append to records (downsampled by half when more than 200 points); write CSV row every cycle; write full config .txt every 10 cycles.
Sleep to fill 60 s ("Experiment Cycle Time is too short!!!" if overrun), then start next cycle thread. Per-reactor cycles are independent; they only interact through the shared bus lock.
5. OD measurement
Laser 650 nm via DAC; clear channel read with gain x1.
OD = bx + ax^2 with x = log10(blank/raw). Defaults a = 0.226, b = 1.833 (OD0). Blank (OD0.target) is set by the UI "OD zero" step; CalibrateOD inverts the quadratic. Default blank 65000.
Alternative OD sources (LEDF/LEDA) exist in code with simple ratio calibration and hard-coded per-device constants.
6. Turbidostat (RegulateOD)
Proportional term from ln(target/OD)/dt, converted to pump duty with PercentPerMin = 4*60/Volume. The Volume box only scales this gain; it does not set physical volume (waste straw does). The 4 appears to assume a fixed pump flow (inferred); the two integrators compensate for mismatch.
Integrator 1 (fast, resets when error < 0.01) and integrator 2 (slow). P is scaled by 0.7 near set-point. If OD jumps up by more than 0.04 in one cycle, Pump 1 = 0 (noise guard).
Pump 1 duty clamped to 0..0.02. Pump 2 = 4*Pump1 + 0.07, with a large 0.25 flush every 5th cycle. After cycle 15, if Pump 1 has not run for 10 cycles, both pumps stop.
Pump 1 max duty 0.02 = 1.26 s on per 63 s. Maximum dilution rate therefore depends on real pump flow. Check it exceeds your fastest mu (about 1.5/h) after gravimetric calibration.
Chemostat variables exist (Chemostat ON/p1/p2) but there is no route in app.py that switches them on; use manual pump rates with OD regulation off.
7. Dither (Zigzag)
Band +/- 0.04 OD (Zig) around the set-point. Below the band: target set to 5.0 so pumps stop (free growth). Above the band: dilute to set-point - 0.06.
Growth rate per cycle = d ln(OD) x 60 /h, skipped for the first 5 cycles after a switch, filtered with weight 0.05 (about 20 cycles to respond). Stored in GrowthRate and CSV growth_rate (only while dither is on).
Enabled through the generic route SetOutputOn/Zigzag/....
8. Pumps (PumpModulation)
Pumps run at full PWM for a fraction of each 63 s (60 x 1.05 s): on-time = 63 x |target| seconds. Then it re-spawns itself while ON. Target of +/-1 means continuous.
Pumps 3 and 4 are free, with no automatic control. Drive them from a custom program with SetOutputTarget plus SetOutputOn. For a single pulse you must switch them off after the on-time, otherwise it repeats every cycle.
Each on/off is several I2C transactions (several I2CCom calls per setPWM), so very short on-times (tens of ms) are inaccurate (inferred). Prefer on-times of 0.2 s or more and calibrate by weighing.
Pump duties are logged each cycle in the CSV (pump_1_rate to pump_4_rate).
9. Custom programs (CustomProgram)
Called every cycle in a thread when Custom.ON. Reads InputParameters_<M>.csv (file must exist). It opens it with mode 'rb', which suggests Python 2; under Python 3 csv.reader needs text mode (likely error, inferred).
C1 optogenetic integral control. C2-C4 UV control. C5/C6 UV dosing on a schedule: Status is a minute counter, a dose fires when timept % 300 == 2, doses double each time (C6 caps at 3 doublings). These are the best templates for a timed inhibitor dosing program (C7).
Custom.param1-3 and Status are written to the CSV, so the inhibitor level and schedule can be logged.
CharacteriseDevice has a bug: args=(M) is not a tuple.
10. Thermostat
Every 30 s: PI on IR liquid temperature plus feed-forward 2.5 x (T_liquid - T_external) x Pump 1 duty, to offset cold media. Heating PWM on the plate.
11. HTTP routes (all POST except / and /getSysdata/)

/changeDevice, /scanDevices, /ClearTerminal, /SetFPMeasurement, /SetOutputTarget/<item>/<M>/<value>, /SetOutputOn/<item>/<force>/<M>, /Direction, /GetSpectrum, /SetCustom/<Program>/<Status>, /SetLightActuation, /CharacteriseDevice, /CalibrateOD, /MeasureOD, /MeasureFP, /MeasureTemp, /ExperimentReset, /Experiment/<value>/<M>.

12. Planning implications for the inhibitor dose-response study
Fix the multiplexer first (Section 3). More reactors means more bus traffic and more chance of timing slips.
Read mu from Dither (growth_rate column), not from pump duty.
Gravimetrically calibrate Pump 1 and the dosing pump; confirm Pump 1 cap (0.02) allows dilution above the fastest mu.
Add a custom program (C7) from the C5 template: scheduled steps of inhibitor level, bolus plus feed-forward pulses via Pump 3, with pulse on-time of 0.2 s or more; log level in custom_prog_status.
Cap redesign needs a dedicated inhibitor line port (medium in, waste out, inhibitor in, vent/sampling).
Resolve Python 2 vs 3 before adding custom programs; check InputParameters_<M>.csv exists.
Set debug=False or restrict network access if the device is on a shared network.