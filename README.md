# Kraters

Kraters is an inertial telemetry rig and desktop analyzer for measuring local gravitational acceleration (`g`) with a reversible Kater's pendulum. An `MPU-6050` IMU and an optical break-beam gate wired to a NodeMCU ESP8266 stream oscillation data to a PyQt5 application, replacing manual stopwatches and multi-hour mass balancing.

![Kraters apparatus elevation and signal schematic](docs/assets/swiss-plate.svg)

![Physical bench setup](docs/figures/experimental_setup.png)

## Why it is shaped this way

Classic Kater's pendulum labs require sliding weights along the bar until both knife-edges (`K1` and `K2`) swing at the same period, timed by hand over dozens of oscillations. Kraters drops equal-period tuning by combining two sensor channels with Bessel's asymmetric solver:

1. An `MPU-6050` mounted along the pendulum rod streams triaxial acceleration and angular velocity to an ESP8266 over I2C, while a bottom IR photogate catches center-crossing timestamps (`(t_enter + t_exit) / 2`) inside an edge interrupt.
2. Turning the bar upside down onto Pivot 2 flips gravity along the sensor axes, so standard accelerometer auto-zeroing corrupts tilt readings. The firmware zeros only gyroscope bias (`mpu.calcOffsets(true, false)`) and leaves the host to detect whichever axis carries gravity on each trial.
3. The desktop app pulls periods from linearly interpolated gyro zero-crossings (`ωz = 0`), integrates half-swing velocity (`θ0 = 1/2 ∫|ωz| dt`) for finite-amplitude Borda correction without mounting-tilt error, and solves unequal periods directly for `g`.

## Desktop analyzer and bench data

The Python app guides a two-pivot run (`Setup -> Pivot 1 -> Pivot 2 -> Results`), plotting the live pendulum angle, angular velocity reversals, and exponential amplitude decay at 40 FPS via `pyqtgraph`.

![Live telemetry and waveform view](docs/assets/ui-telemetry.png)

On a balanced bench run (`49` swings on Pivot 1, `52` on Pivot 2, `L = 1.0000 m`, center-of-mass asymmetry `h1 - h2 = -0.1400 m`), the solver measured `g = 9.80791 m/s²` (`0.0129%` against `9.80665 m/s²`) with quality factors `Q1 = 681.1` and `Q2 = 601.2`. All raw samples and session outputs save automatically to CSV and JSON for offline plotting.

![Results comparison and decay fit](docs/assets/ui-results.png)

![Waveforms and Bessel error attenuation](docs/figures/fig4_phase_space_and_bessel_sensitivity.png)

## Repository layout

`firmware/` contains the PlatformIO ESP8266 project (`src/main.cpp` and `include/config.h`). It configures `Wire` at `400 kHz`, attaches a `2 ms` debounced `CHANGE` interrupt (`irISR`) on `GPIO 14` (`D5`), and streams `100 Hz` comma-separated telemetry plus `# IR_MID:<sec>` event markers over USB serial (`115200` baud).

`python/` holds the PyQt5 interface (`main.py`, `widgets/`), threaded serial reader (`serial_reader.py`), zero-crossing and complementary filter processor (`data_processor.py`), Borda/Bessel/damping math (`pendulum_physics.py`), and logged CSV runs under `python/data/`.

`scripts/` builds standalone plots and documents from recorded CSV runs (`generate_figures.py`, `generate_pdf.py`, `generate_docx.py`).

`docs/` stores the figures and formal lab writeups (`docs/RESEARCH_REPORT.md`, `docs/Katers_Pendulum_Research_Report.pdf`), and `SYSTEM_EXPLANATION.md` covers the signal processing equations in full. `index.html` (`open_guide.bat`) is an interactive browser walkthrough of the apparatus.

## Hardware wiring

Flashed for `nodemcuv2` (NodeMCU ESP8266) with `MPU6050_light`.

| Sensor / Signal | Module Pin | ESP8266 Pin | Notes |
| :--- | :--- | :--- | :--- |
| MPU-6050 IMU | `VCC` / `GND` | `3V3` / `GND` | 3.3 V supply |
| MPU-6050 IMU | `SDA` | `D2` (`GPIO 4`) | I2C data (`400 kHz`) |
| MPU-6050 IMU | `SCL` | `D1` (`GPIO 5`) | I2C clock |
| IR Photogate | `OUT` | `D5` (`GPIO 14`) | `INPUT_PULLUP`, `IRAM_ATTR` edge ISR |

## Running it

To run the desktop UI on Windows, double-click `run.bat` (installs `python/requirements.txt` if missing) or run it directly:

```bash
pip install -r python/requirements.txt
cd python
python main.py
```

To build and upload the microcontroller firmware:

```bash
cd firmware
pio run -t upload
```
