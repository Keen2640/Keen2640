<picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Aniketh Sriramoju. Computer vision, edge AI and ML systems. Animated 3D spectrogram." src="assets/header-light.svg" width="100%">
  </picture>

[Email](mailto:anikethsriramoju@gmail.com) &nbsp;/&nbsp; [LinkedIn](https://www.linkedin.com/in/aniketh-sriramoju-75b46528b) &nbsp;/&nbsp; [GitHub](https://github.com/Keen2640?tab=repositories)

<sub>The banner above is a spectrogram (sound over time and frequency) drawn as a 3D terrain. It is the kind of signal my classifier works on.</sub>

## About

I like software that has to be right about something real: a basketball that has to be found in every frame of a phone video, a sound that has to be classified on a chip with almost no memory, or a risk number that has to hold up when interest rates move. I'm a Computer Science student at UT Dallas (graduating May 2028), looking for software and ML internships for Summer 2027.

I'm part of **Nebula Labs**, **AIS**, and **Dallas Formula Racing**.

## Featured projects

### [NextRun: AI Stat Tracking for Pickup Basketball](https://github.com/aisutd/nextrun)

A phone app that films a pickup game and keeps the box score: it finds every player, follows the ball and counts every basket, live. I lead the computer-vision side as project mentor at AIS.

- Trained and evaluated 3 detection models in PyTorch and OpenCV: players (94.2%), ball (89.6%) and court (96.8%) mAP@0.5, running at 42–60 FPS
- Served all 3 through a FastAPI inference backend to a React Native app with player profiles, leaderboards and challenges
- Fixed players splitting into duplicate tracks by checking short-gap joins with a person re-identification model (OSNet), so each player shows up once in the stats
- Added live on-phone detection with ball tracking and live basket counting

<a href="https://github.com/aisutd/nextrun"><img alt="NextRun live detection: players tracked with stable IDs, the ball ringed in yellow, the hoop in orange, baskets counted" src="https://raw.githubusercontent.com/aisutd/nextrun/main/docs/images/live-detection.jpg" width="100%"></a>

**Stack:** Python, PyTorch, YOLO, OpenCV, FastAPI, React Native, TypeScript

### [ember-gs: Grid-Aware EV Charging & Fleet Coordination](https://github.com/Keen2640/ember-gs)

Software that decides when electric cars should charge on the Texas power grid, built on real public data (ERCOT prices, EIA demand, NOAA satellites). It optimizes one car against real market prices, then shows what happens when a million cars follow the same signal and how to coordinate them.

- Simulated 1 million EVs on all 364 nights of 2025 with real grid demand and prices: decentralized coordination (Gan-Topcu-Low proximal best response with an estimated price impact) cut peak EV load 45% (8.9 to 4.9 GW) and the worst 15-minute ramp 58% versus every car chasing the cheapest hours, was 6% cheaper, beat it on every night, and fully charged every car
- Replayed the summer 2023 Texas grid emergencies using net load (demand minus solar and wind): the model found the Sept 6, 2023 emergency on its own, in the 7-8 pm hour when ERCOT declared it; 1M EVs charging on plug-in would add 4.7 GW there, about twice the reserves ERCOT reported, versus 0.07 GW coordinated
- Backtested a charging optimizer on a full year of 15-minute prices, trained on 2024 and tested once on 2025: day-ahead-informed scheduling was 8.5% cheaper than fixed off-peak charging, and gradient-boosted ML added little over the market's own forecast (negative results documented)
- Tesla Fleet API integration (app approved by Tesla): OAuth, cryptographically signed charging-only commands, dry-run mode and a monthly request budget
- A from-scratch CCSDS satellite decoder (Reed-Solomon over GF(2^8)) and AWS Ground Station pass planner; 77 tests and CI on every commit

<a href="https://github.com/Keen2640/ember-gs"><img alt="EV fleet load over one night for four charging strategies: shared timer and independent price-chasing spike to about 9 GW, coordinated stays near 5 GW" src="assets/ember-fleet-night.svg" width="100%"></a>

**Stack:** Python, NumPy, scikit-learn, PostgreSQL/PostGIS, AWS CloudFormation, Tesla Fleet API

### [Surplus: Pension LDI & Funded-Status Risk Engine](https://github.com/Keen2640/surplus)

A liability-driven investing engine for a corporate pension plan, built on real data (the U.S. Treasury yield curve and SSA mortality tables). It values the plan's liabilities, measures their interest-rate risk, builds a hedge out of Treasury bonds and swaps, and stress-tests investment strategies across 10,000 simulated interest-rate paths.

- Values a 20,000-participant plan ($1.79B) with a Nelson-Siegel-Svensson curve fit to within 1.5bp of observed Treasury yields
- Optimizes a STRIPS, bond and swap hedge to a 90% hedge ratio within 3.4% key-rate mismatch
- Hull-White simulation, sampled exactly and checked against the curve: the 90% hedge cuts rate-driven surplus VaR by 93% vs. a traditional 60/40 portfolio
- A Claude tool-calling analyst whose every number is audited against engine output, a FastAPI dashboard, and 20 tests against closed-form results

<a href="https://github.com/Keen2640/surplus"><img alt="Surplus dashboard: Treasury curve, benefit cash flows, key-rate hedge, funded-ratio projection" src="https://raw.githubusercontent.com/Keen2640/surplus/main/docs/dashboard.png" width="100%"></a>

**Stack:** Python, NumPy, SciPy, FastAPI, Claude API, Chart.js

### [Low-Power Edge AI Acoustic Classifier](https://github.com/Keen2640/Low-Power-Edge-AI-Acoustic-Classifier)

A sound classifier that runs entirely on the device, with no network connection. I built the analog front-end that captures audio, the FFT pipeline that turns it into spectrograms, and the TinyML model that classifies them.

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
    <img alt="Signal chain: microphone, analog front-end, ADC, FFT and DSP, TinyML model, prediction" src="assets/pipeline-light.svg" width="100%">
  </picture>

- 79.4% test accuracy from a 15.15 KB CNN that fits an ESP32's 32 KB flash and 16 KB RAM budget
- INT8 quantization cut model size 4x, and the input was shrunk 75% (64x64 to 32x32) before export as a C header

**Stack:** Python, TensorFlow Lite, C, ESP32, DSP

## Other work

| Project | What it is |
| --- | --- |
| [AIOS](https://github.com/Keen2640/AIOS) | Agent runtime that turns plain-English requests into validated, executable actions on a local machine (Python, Gemini) |
| [jobfit](https://github.com/Keen2640/jobfit) | Job-posting classifier and resume ranker: 87% accuracy on 41K postings, served from a Dockerized FastAPI API (Python, PostgreSQL, XGBoost) |
| [algorithm-lab](https://github.com/Keen2640/algorithm-lab) | Algorithm implementations and experiments (JavaScript) |
| [Fall 2025 Game Jam](https://github.com/Keen2640/fall-2025-game-jam-upload) | Game built for the Fall 2025 game jam |
| [Dallas Formula Racing: Onboarding](https://github.com/DallasFormulaRacing/Onboarding) | Software onboarding project for the university race team (Python) |

## Skills

**Languages:** Python, SQL, C/C++, Java, JavaScript/TypeScript  
**Focus:** computer vision and object tracking, edge AI and TinyML, DSP, quantitative risk modeling, energy-market optimization, ML serving, LLM agents  
**Tools:** PyTorch, YOLO, OpenCV, NumPy, SciPy, scikit-learn, XGBoost, FastAPI, Docker, PostgreSQL/PostGIS, AWS, Git, GitHub Actions
