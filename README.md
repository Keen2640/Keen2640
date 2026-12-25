<picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Aniketh Sriramoju. CS at UT Dallas, class of 2028. Computer vision, ML systems and full-stack software. Open to Summer 2027 SWE and ML internships." src="assets/header-light.svg" width="100%">
  </picture>

**[Website: playable demos of my projects](https://keen2640.github.io)** &nbsp;/&nbsp; [Email](mailto:anikethsriramoju@gmail.com) &nbsp;/&nbsp; [LinkedIn](https://www.linkedin.com/in/aniketh-sriramoju-75b46528b) &nbsp;/&nbsp; [GitHub](https://github.com/Keen2640?tab=repositories)

## About

I like software that has to be right about something real: a basketball that has to be found in every frame of a phone video, a sound that has to be classified on a chip with almost no memory, or a risk number that has to hold up when interest rates move. I'm a Computer Science student at UT Dallas (graduating May 2028), looking for software and ML internships for Summer 2027.

I'm part of **Nebula Labs**, **AIS**, and **Dallas Formula Racing**.

## Featured projects

### [NextRun: AI Stat Tracking for Pickup Basketball](https://github.com/aisutd/nextrun)

A phone app that films a pickup game and keeps the box score: it finds every player, follows the ball and counts every basket, live. I'm the computer vision lead for it at AIS. Every number below comes from a recorded evaluation on held-out test data in the repo (`backend/eval`).

- End to end on 543 labelled NBA clips: catches 95% of shots with zero false shots, and gets the points exactly right on 79% of clips
- The team's retrained ball + rim detector (YOLO26) cut the missed-ball rate from 51% to 7% across 8 test sets (1,035 images) compared with the original model
- The team's 24-keypoint court model maps every position onto the real floor with a 0.3 ft median error on 159 real game frames
- Connected all 3 models to a React Native app through a FastAPI inference backend, with player profiles, leaderboards and challenges
- Tracker tuning, court fusion and track stitching took 150 real players from 2,045 track IDs to 434 on SportsMOT basketball; I then added a person re-identification check (OSNet) on short-gap joins
- Added live on-phone detection with ball tracking and live basket counting

<a href="https://github.com/aisutd/nextrun"><img alt="NextRun running on an outdoor pickup game: court lines mapped onto the floor, every player tracked with an ID and a team-colored ring, the ball and its flight highlighted, a live scoreboard and a court minimap" src="assets/nextrun-game.webp" width="100%"></a>

<sub>Real NextRun output on a pickup game: player, ball and court models, tracking with team assignment, the ball's flight, a court minimap and the live box score.</sub>

**Stack:** Python, PyTorch, YOLO26, OpenCV, BoT-SORT, FastAPI, React Native, TypeScript &nbsp;·&nbsp; [Case study](https://keen2640.github.io/projects/nextrun/)

### [ember-gs: Grid-Aware EV Charging & Fleet Coordination](https://github.com/Keen2640/ember-gs)

Software that decides when electric cars should charge on the Texas power grid, built on real public data (ERCOT prices, EIA demand, NOAA satellites). It optimizes one car against real market prices, then shows what happens when a million cars follow the same signal and how to coordinate them.

- Simulated 1 million EVs on all 364 nights of 2025 with real grid demand and prices: decentralized coordination (Gan-Topcu-Low proximal best response with an estimated price impact) cut peak EV load 45% (8.9 to 4.9 GW) and the worst 15-minute ramp 58% versus every car chasing the cheapest hours, was 6% cheaper, beat it on every night, and fully charged every car
- Replayed the summer 2023 Texas grid emergencies using net load (demand minus solar and wind): the model found the Sept 6, 2023 emergency on its own, in the 7-8 pm hour when ERCOT declared it; 1M EVs charging on plug-in would add 4.7 GW there, about twice the reserves ERCOT reported, versus 0.07 GW coordinated
- Backtested a charging optimizer on a full year of 15-minute prices, trained on 2024 and tested once on 2025: day-ahead-informed scheduling was 8.5% cheaper than fixed off-peak charging, and gradient-boosted ML added little over the market's own forecast (negative results documented)
- Tesla Fleet API integration (app approved by Tesla): OAuth, cryptographically signed charging-only commands, dry-run mode and a monthly request budget
- A from-scratch CCSDS satellite decoder (Reed-Solomon over GF(2^8)) and AWS Ground Station pass planner; 77 tests and CI on every commit

<a href="https://github.com/Keen2640/ember-gs"><img alt="EV fleet load over one night for four charging strategies: shared timer and independent price-chasing spike to about 9 GW, coordinated stays near 5 GW" src="assets/ember-fleet-night.svg" width="100%"></a>

**Stack:** Python, NumPy, scikit-learn, PostgreSQL/PostGIS, AWS CloudFormation, Tesla Fleet API &nbsp;·&nbsp; [Case study](https://keen2640.github.io/projects/ember-gs/) &nbsp;·&nbsp; [Play the grid night](https://keen2640.github.io/#work)

### [splatcore: Differentiable 3D Gaussian Splatting from Scratch](https://github.com/Keen2640/splatcore)

A 3D reconstruction engine written from scratch in C++20, with no autograd framework and no GPU libraries. It starts from 8,000 random Gaussians, fits them to 48 images of a scene, and then predicts both the image and the depth from camera angles it never trained on. **[Try the live demo](https://keen2640.github.io/splatcore/)**: replay training from noise to the scene, orbit it, and compare the prediction with the ground truth.

- Hand-derived backward pass through alpha compositing, the 2D conic, the perspective Jacobian, the 3D covariance and the quaternion; every gradient matches central finite differences to about 3e-8 relative error
- Tile-based rasterizer (16x16 tiles, depth-sorted, early termination) on a dynamic-scheduling thread pool: 14 ms per training step on 8 CPU threads, and 3.9x faster on 8 threads than on 1 for 100k Gaussians at 640x480
- On 8 held-out cameras: 30.3 dB PSNR and 0.99% depth error (98.2% of pixels within 5%), with depth learned from color images alone. The ground truth is a procedural scene for now; a structure-from-motion front end for real photos and a Metal GPU port are next
- WebGL2 viewer that uses the same projection math as the C++ rasterizer, deployed to GitHub Pages by CI

<a href="https://keen2640.github.io/splatcore/"><img alt="splatcore viewer on a held-out camera: ground truth on the left, the model's prediction on the right, with the live PSNR and depth accuracy" src="https://raw.githubusercontent.com/Keen2640/splatcore/main/docs/heldout-compare.jpg" width="100%"></a>

**Stack:** C++20, WebGL2, GitHub Actions &nbsp;·&nbsp; [Live demo](https://keen2640.github.io/splatcore/)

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
| [llm-engine](https://github.com/Keen2640/llm-engine) | An LLM inference engine written from scratch in C++17, no ML frameworks: memory-mapped GGUF model loading with checks against corrupt files, a byte-level BPE tokenizer, and the Qwen2 transformer with a KV cache. Runs the real Qwen2.5-0.5B and matches an independent float64 reference layer by layer (worst relative error 2.9e-5 across all 24 layers on five prompts, every greedy token identical; tokenizer identical to Hugging Face's on 2,671 texts). An AVX2 matmul chosen at run time made decoding 3.4x faster and a 75-token prefill 16x faster; a NEON kernel does the same on ARM (6-10x faster than the plain loop on GitHub's ARM runner). 8- and 4-bit weights in llama.cpp's Q8_0 / Q4_0 formats (bit-exact with its quantizer) cut the weights from 1,885 to 501 / 265 MiB and made decoding 2.5x / 2.9x faster, at +0.3% / +19% perplexity on real text. CI builds and tests on x86 and ARM with GCC and Clang under AddressSanitizer and UBSan. Next: threads and benchmarks against llama.cpp |
| [Surplus](https://github.com/Keen2640/surplus) | Liability-driven investing engine for a corporate pension plan on real Treasury and SSA data: a Nelson-Siegel-Svensson curve fit within 1.5bp, a STRIPS/bond/swap hedge at a 90% hedge ratio, and Hull-White stress tests over 10,000 rate paths (Python, SciPy, FastAPI) |
| [AIOS](https://github.com/Keen2640/AIOS) | Agent runtime that turns plain-English requests into schema-validated actions; risky tools wait for a y/N confirmation and nothing runs through eval (Python, Gemini). [Try the replay](https://keen2640.github.io/#work) |
| [jobfit](https://github.com/Keen2640/jobfit) | Job-posting classifier and resume ranker: 87% accuracy on 41K postings, served from a Dockerized FastAPI API (Python, PostgreSQL, XGBoost) |
| [keen2640.github.io](https://github.com/Keen2640/Keen2640.github.io) | My website: an interactive basketball court you can play with your hand through the webcam (MediaPipe, in the browser), plus playable demos of splatcore, ember-gs and AIOS. CI runs accessibility and smoke tests on every PR (React, TypeScript, Canvas) |

## Skills

**Languages:** Python, SQL, C/C++, Java, JavaScript/TypeScript  
**Focus:** computer vision and object tracking, edge AI and TinyML, DSP, quantitative risk modeling, energy-market optimization, ML serving, LLM agents  
**Tools:** PyTorch, YOLO, OpenCV, NumPy, SciPy, scikit-learn, XGBoost, FastAPI, Docker, PostgreSQL/PostGIS, AWS, Git, GitHub Actions
