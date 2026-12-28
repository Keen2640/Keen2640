<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Aniketh Sriramoju. CS at UT Dallas, class of 2028. Computer vision, ML systems and full-stack software. Open to Summer 2027 SWE and ML internships." src="assets/header-light.svg" width="100%">
</picture>

**[Website](https://keen2640.github.io)** &nbsp;/&nbsp; [Resume](https://keen2640.github.io/Aniketh_Sriramoju_Resume.pdf) &nbsp;/&nbsp; [LinkedIn](https://www.linkedin.com/in/aniketh-sriramoju-75b46528b) &nbsp;/&nbsp; [Email](mailto:anikethsriramoju@gmail.com)

## About

I'm a computer science student at UT Dallas, graduating in May 2028. Most of what I build is computer vision or machine learning, along with the backend and app it needs before anyone can use it.

Right now I lead the computer vision team for [NextRun](https://github.com/aisutd/nextrun), a student project that turns video of pickup basketball into a box score. I'm also the lead developer at EPICS, where our app replaced a 50-person team's spreadsheets. I'm in Nebula Labs, AIS and Dallas Formula Racing too.

I'm looking for a software or machine learning internship for summer 2027.

## Featured projects

### [NextRun: stats for pickup basketball from a phone camera](https://github.com/aisutd/nextrun)

<a href="https://keen2640.github.io/projects/nextrun/"><img src="assets/nextrun.jpg" width="100%" alt="NextRun running on an outdoor pickup game, with players, teams, the ball and the court lines labelled"></a>

Film a pickup game on your phone and get shots, makes, threes, assists and rebounds for each player. Three YOLO26 models find the players, the ball and rim, and the court. I connected them to our React Native app through a FastAPI backend, then added a live mode that follows the ball and counts baskets.

One problem was the same player showing up as several people after stepping behind someone. I added a check that compares what a player looks like before and after the gap, using a re-identification model called OSNet.

On 543 labelled NBA clips it catches 95% of shots and gets the points exactly right in 79% of clips. Assists are still weak: of the 153 clips that have one, it misses 108. [Video and all the results](https://keen2640.github.io/projects/nextrun/)

**Stack:** Python, PyTorch, YOLO26, OpenCV, BoT-SORT, FastAPI, React Native, TypeScript

### [splatcore: 3D Gaussian Splatting from scratch](https://github.com/Keen2640/splatcore)

<a href="https://keen2640.github.io/splatcore/"><img src="https://raw.githubusercontent.com/Keen2640/splatcore/main/docs/heldout-compare.jpg" width="100%" alt="splatcore on a camera angle it never trained on: the real scene on the left, its prediction on the right"></a>

A 3D Gaussian Splatting renderer and trainer in C++20, written without any autograd or GPU libraries. It starts from 8,000 random blobs, trains on 48 images, and ends with a 3D scene you can view from new angles. I derived the gradients by hand and checked them against finite differences.

On 8 camera angles it never trained on, it scores 30.3 dB PSNR, and 98.2% of pixels are within 5% of the true depth. The scene is synthetic. Getting it to work from real photos comes next. [Try it in your browser](https://keen2640.github.io/splatcore/)

**Stack:** C++20, WebGL2, GitHub Actions

### [ember-gs: EV charging on the Texas grid](https://github.com/Keen2640/ember-gs)

<a href="https://keen2640.github.io/projects/ember-gs/"><img src="assets/ember-fleet-night.svg" width="100%" alt="Charging load of a million simulated cars over one night. Every car on its own peaks at 9 GW, coordinated cars at about 5 GW."></a>

Decides when to charge a Tesla using Texas electricity prices, in Python. Backtested on 364 nights of 2025, following the day-ahead prices cost 8.5% less than charging off-peak. I also trained my own price forecaster, and it only beat that by 0.2 points. It talks to a real Tesla through Tesla's API and can only send charging commands.

Then I tried it with a million simulated cars. When every car goes for the cheapest hours, they all pick the same ones and create a new peak. Having them coordinate cut the peak by 45% on average. [Write-up with charts](https://keen2640.github.io/projects/ember-gs/)

**Stack:** Python, NumPy, scikit-learn, PostgreSQL/PostGIS, AWS, Tesla Fleet API

### [llm-engine: running a language model from scratch](https://github.com/Keen2640/llm-engine)

Runs a small open language model on the CPU in C++17 with no ML frameworks: file loading, tokenizer, matrix math, KV cache and text generation. On five test prompts, all 24 layers match a separate reference implementation and every generated token is the same.

I wrote AVX2 and NEON versions of the matrix code, then added 8-bit and 4-bit weights. The 8-bit version loses almost nothing in quality, while the 4-bit one is smaller but clearly worse. Next is a benchmark against llama.cpp.

Qwen2.5-0.5B on one CPU thread (lower perplexity is better):

- 32-bit: 1,885 MiB, 5.0 tokens/s, perplexity 37.2
- 8-bit: 501 MiB, 12.3 tokens/s, perplexity 37.3
- 4-bit: 265 MiB, 14.7 tokens/s, perplexity 44.4

**Stack:** C++17, CMake, GGUF, GitHub Actions

## Other work

| Project | What it is |
| --- | --- |
| [JobFit](https://github.com/Keen2640/jobfit) | Sorts LinkedIn job postings into 16 skill categories and matches a resume to postings. XGBoost reached 87% accuracy on 40,914 labelled postings, against 86% for logistic regression (Python, PostgreSQL) |
| [AIOS](https://github.com/Keen2640/AIOS) | A command-line assistant for the Mac. Gemini turns your request into an action, and anything risky shows you exactly what will run and waits for you to approve it (Python) |
| [Edge AI keyword spotter](https://github.com/Keen2640/Low-Power-Edge-AI-Acoustic-Classifier) | Recognizes spoken words, built for the ESP32 microcontroller. I did the machine learning on a team of three. 79% test accuracy in 15 KB of flash (Python, TensorFlow Lite) |
| [Surplus](https://github.com/Keen2640/surplus) | Works out how a company pension plan should hedge against interest rates, with real Treasury and Social Security data and a made-up plan, tested on 10,000 rate scenarios (Python) |

## Skills

**Languages:** Python, SQL, TypeScript, JavaScript, C/C++, Java  
**Machine learning:** PyTorch, TensorFlow and TFLite, scikit-learn, XGBoost, OpenCV  
**Everything else:** FastAPI, React Native, Node.js, Firebase, PostgreSQL, Docker, AWS, Git, Linux
