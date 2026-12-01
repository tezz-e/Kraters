# Kraters

I had to run the Kater's reversible pendulum experiment in my physics lab, and watching how it is normally measured bothered me. Most of the class stands around with a stopwatch trying to count fifty swings while the weights are nudged until both pivots match. Even ignoring human reaction lag and miscounts, walking away with a single averaged period throws out almost everything happening on the bar.

With just a period number, you cannot see how an overhead ceiling fan or room draft perturbs individual swings, how air drag and knife-edge friction damp the motion over time, or how a slight mount misalignment biases half-swings in one direction. Recording the entire angular velocity (`ω(t)`) and acceleration waveform lets you see every one of those effects directly in the data instead of blindly averaging fifty swings on paper.

![Kraters apparatus elevation and signal schematic](docs/assets/swiss-plate.svg)

![Physical bench setup running live alongside the lab oscillation counter](docs/figures/experimental_setup.png)

## What recording the full waveform changes

Looking at raw telemetry from a NodeMCU ESP8266, an `MPU-6050` strapped along the rod, and an IR break-beam sensor at the bottom crossing point exposed several real physical details that stopwatch timing hides:

### Skipping equal-period mass tuning

Adjusting the sliding weights on a steel rod until both pivots give identical periods (`T1 = T2`) takes forever and drifts with small clamping shifts. Using Friedrich Bessel's asymmetric equation lets `T1` and `T2` stay unequal (`1.69042 s` and `1.77322 s`) by plugging in the measured center-of-mass offset (`h1 - h2 = -0.1400 m`). Across `49` and `52` swings, this gave `g = 9.8079 ± 0.0264 m/s²` (`+0.013%` off standard `9.80665 m/s²`). Running a second session on a different day (`39` and `105` swings) shifted `g` to `9.7045 m/s²` (`-1.04%`), showing right in the numbers that millimeter changes in knife-edge seating or balance marking dominate the uncertainty budget far more than sensor timing.

### Mounting tilt bifurcation and flipping the bar upside down

Strapping an IMU onto a `12 mm` rod is never optically square. In early runs, a `~11.7°` mounting offset split the naive peak-angle decay curve into two alternating tracks (`~19.7°` on positive swings and `~3.7°` on negative swings). Inverting the bar onto Pivot 2 also reverses gravity along the sensor axis (`+1g` becomes `-1g`), so standard accelerometer offset calibration ruins the second trial. The firmware fixes this by zeroing only gyroscope bias (`mpu.calcOffsets(true, false)`), letting the host software detect whichever axis holds gravity at rest, and recovering swing amplitude by integrating half-swing gyro velocity (`θ0 = 1/2 ∫|ωz| dt`). That stays completely invariant to mounting tilt and tracks the real exponential decay cleanly (`Q1 = 681.1` vs `Q2 = 601.2` in the nominal session, dropping to `Q = 235.0` when knife-edge seating friction increased).

### Catching missed reversals when amplitude dies down

In the extended decay run, peak angular speed eventually dropped below `3°/s` around cycle `23`. The initial `3°/s` velocity gate missed those slow reversals, producing outlier periods of `3.55 s` (`2T`) and `5.32 s` (`3T`) that dragged the mean `T2` to `2.038 s` and collapsed computed `g` down to `4.81 m/s²`. Inspecting the period stream caught it immediately; lowering the gate to `0.8°/s` with sub-sample zero-crossing linear interpolation and an interrupt-timed IR midpoint (`(t_enter + t_exit) / 2`) recovered all `105` swings cleanly.

![Tilt bifurcation and low-amplitude cycle skip diagnostics](docs/figures/fig2_post_mortem_diagnostics.png)

## Live analyzer

I wrote a 40 FPS PyQt5 desktop interface (`Setup -> Pivot 1 -> Pivot 2 -> Results`) so you can watch the 2D pendulum vector, fused tilt angle `θ(t)`, zero-crossing markers on `ω(t)`, and live amplitude decay during the experiment instead of debugging CSV files afterwards.

![Live telemetry and waveform monitor](docs/assets/ui-telemetry.png)

At the end of both pivot runs, the results screen compares Gyro, IR Gate, and Manual Stopwatch timings side by side, fits the exponential decay curve (`γ`, `Q`, `δ`), and saves full CSV telemetry and session JSONs automatically.

![Results comparison and decay fit](docs/assets/ui-results.png)

![Waveforms and Bessel error attenuation](docs/figures/fig4_phase_space_and_bessel_sensitivity.png)

## Wiring and repository layout

The embedded node runs on a `nodemcuv2` (`ESP8266`) built with PlatformIO (`MPU6050_light`). Telemetry streams over USB serial at `115200` baud as 8-column CSV plus `# IR_MID:<seconds>` event markers from a `2 ms` debounced `IRAM_ATTR` interrupt.

| Sensor | Module Pin | ESP8266 Pin | Function |
| :--- | :--- | :--- | :--- |
| MPU-6050 IMU | `VCC` / `GND` | `3V3` / `GND` | 3.3 V supply |
| MPU-6050 IMU | `SDA` | `D2` (`GPIO 4`) | I2C data (`400 kHz`) |
| MPU-6050 IMU | `SCL` | `D1` (`GPIO 5`) | I2C clock |
| IR Photogate | `OUT` | `D5` (`GPIO 14`) | `INPUT_PULLUP` edge interrupt |

`firmware/` contains `src/main.cpp`, `include/config.h`, and `platformio.ini`. `python/` holds the PyQt5 application (`main.py`), threaded serial acquisition (`serial_reader.py`), complementary filter and zero-crossing DSP (`data_processor.py`), Bessel and Borda math (`pendulum_physics.py`), and logged CSV runs in `python/data/`. `scripts/` generates the 300 DPI diagnostic plots and formatted reports in `docs/`. `SYSTEM_EXPLANATION.md` covers the derivations and signal processing math in detail, and `index.html` (`open_guide.bat`) is an interactive browser breakdown of the apparatus.

## Running it

Double-click `run.bat` on Windows to install dependencies from `python/requirements.txt` and start the GUI, or launch directly:

```bash
pip install -r python/requirements.txt
cd python
python main.py
```

To build and flash the ESP8266 firmware:

```bash
cd firmware
pio run -t upload
```
