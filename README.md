# punjakul phongparnich

Agricultural engineer and M.Eng. student at Chiang Mai University. I build a portable electronic nose that estimates methane concentration in rice-paddy air.

## Education

**Master of Engineering, Agricultural Engineering** (in progress)  
Chiang Mai University, Department of Mechanical Engineering  
Thesis: *Application of an Electronic Nose for Evaluating Methane Gas Concentration in a Rice Paddy*

**Bachelor of Engineering, Agricultural Engineering** (2024)  
King Mongkut's Institute of Technology Ladkrabang (KMITL)

## Research

Closed-chamber sampling with gas chromatography is the reference method for methane in a rice field. It is precise, and it is awkward to run often. My thesis treats a portable electronic nose as a lower-cost supplement for that monitoring problem, not as a certified measurement.

The instrument estimates methane in parts per million from a metal-oxide sensor array, together with temperature, humidity, and pressure. Laboratory gas mixtures are used to calibrate the model. Field checks compare those estimates with paired chromatography samples. A reported concentration is a calibration estimate. It is not a legal reference value.

## The instrument

The public system, [eNose_methane](https://github.com/ShiningStar619/eNose_methane), runs on a Raspberry Pi.

- Gas signals are read through an ADS1263 converter from metal-oxide sensors, including a TGS2611, at about 100 Hz.
- A BME280 records temperature, humidity, and pressure at about 10 Hz.
- Relays operate four valves, a pump, a fan, and a heater.
- An automatic sequence heats the sensors, records a baseline, mixes the sample, and measures. The same hardware can be driven by hand.
- A Python interface (control, display, and settings) logs the run, filters it with a low-pass filter and a moving average, and estimates ppm with a linear regression model trained off the Pi.

A Rust reader for the same sensors is in progress on the bench. It is not in the public repository yet.

## Skills

**Instruments.** Python, Raspberry Pi, SPI, I2C, and GPIO, the ADS1263 and BME280, relay sequencing, and experiment logs.

**Signals and models.** Jupyter, low-pass filtering, moving averages, feature extraction from baseline and measure windows, and scikit-learn linear regression.

**Field context.** Closed-chamber sampling, prepared gas mixtures, and comparison with gas chromatography.

## Selected work

**[eNose_methane](https://github.com/ShiningStar619/eNose_methane)**  
Raspberry Pi electronic nose for methane in ppm: sensor acquisition, an automatic sampling sequence, filtering, a hardware interface, and a deployed regression model.

**[coding-project](https://github.com/ShiningStar619/coding-project)**  
Earlier laboratory code: electronic-nose experiments, a small computer-vision exercise, and a scale reader.
