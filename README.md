<h1 align="center">Adam Rouzaqui</h1>

<p align="center">
  <b>ML engineer and builder in NYC</b><br/>
  Deep learning · robotics and ML-on-hardware · full-stack
</p>

---

## About

- Built deep learning systems at an early-stage startup in San Francisco.
- Research on missing-value imputation for financial time series.
- 6x hackathon winner.
- Robotics work that connects ML to custom PCBs and hardware, plus DSP.

## Featured projects

| Project | What it does | Tech | Links |
| --- | --- | --- | --- |
| [**gradient**](https://github.com/MechStudents2029/gradient) | Reverse-mode autodiff engine written from scratch. Step through backprop one node at a time, compute Taylor series with Taylor-mode autodiff, and watch a small neural net train live in the browser. No runtime dependencies. | TypeScript, Vite, Vitest | [Live demo](https://gradient-two-amber.vercel.app) · [Code](https://github.com/MechStudents2029/gradient) · [Taylor](https://gradient-two-amber.vercel.app/taylor.html) · [Train](https://gradient-two-amber.vercel.app/train.html) |
| [**optimizer-arena**](https://github.com/MechStudents2029/optimizer-arena) | Eight optimizers (GD, momentum, Nesterov, RMSProp, Adam, AdaGrad, AdamW, Lion) racing on eight loss surfaces, in 2D or on a hand-rolled 3D surface view, with learning-rate schedules, live hyperparameter sliders and the update-rule math beside each one. Measured results and a which-optimizer-when guide in the README. | TypeScript, Vite, Vitest | [Live demo](https://optimizer-arena.vercel.app) · [Code](https://github.com/MechStudents2029/optimizer-arena) |
| [**numpy-net**](https://github.com/MechStudents2029/numpy-net) | Neural network from scratch in NumPy: hand-derived backprop verified by gradient checks, L2 weight decay, dropout and early stopping. The browser demo lets you draw a digit and runs the exported 784-128-10 MLP (98.14% MNIST test accuracy) in plain TypeScript, with its outputs checked against NumPy to 1e-14 and every hidden unit visible. | Python, NumPy, TypeScript, Vite | [Live demo](https://numpy-net.vercel.app) · [Code](https://github.com/MechStudents2029/numpy-net) |
| [**bearing-fault**](https://github.com/MechStudents2029/bearing-fault) | Predictive maintenance on real CWRU vibration data: FFT, Hilbert envelope spectrum, kurtosis and bearing defect frequencies feed a random forest, benchmarked against a 1-D CNN on bearings neither model trained on. The browser demo plots any window's spectra with BPFO/BPFI/BSF markers and shows the prediction next to the true label, misses included. | Python, NumPy, SciPy, scikit-learn, PyTorch, TypeScript | [Live demo](https://bearing-fault.vercel.app) · [Code](https://github.com/MechStudents2029/bearing-fault) |
| [**grid-load-forecast**](https://github.com/MechStudents2029/grid-load-forecast) | Forecasts New York City's hourly electricity demand from public NYISO load and Open-Meteo weather. Gradient boosting with lagged load, weather and a holiday calendar reaches 2.11% next-day MAPE, against 6.19% for same-hour-yesterday, over a held-out year. A sequence MLP and an ensemble get it to 1.62%, and conformal 80% bands cover 81.6% of hours. The browser demo plots forecast vs actual for every hour, with the band, 90°F+ days and temperature. | Python, pandas, scikit-learn, TypeScript, Vite | [Live demo](https://grid-load-forecast.vercel.app) · [Code](https://github.com/MechStudents2029/grid-load-forecast) |
| [**tiny-transformer**](https://github.com/MechStudents2029/tiny-transformer) | Decoder-only (GPT-style) character transformer written from scratch in NumPy, with hand-derived backprop for attention, layer norm and every other layer, all gradient-checked. Trained on Tiny Shakespeare to 1.60 nats/char validation loss (bigram baseline: 2.48), with per-head attention statistics: one head puts 0.89 of its weight on the previous character. The browser demo runs the 112,577-parameter checkpoint in plain TypeScript, matching NumPy to 4.4e-14 per logit: generate text with temperature, top-k and top-p, then inspect any attention head as a heatmap. | Python, NumPy, TypeScript, Vite | [Live demo](https://tiny-transformer-beige.vercel.app) · [Code](https://github.com/MechStudents2029/tiny-transformer) |
| [**ts-impute**](https://github.com/MechStudents2029/ts-impute) | Missing-value imputation for time series from scratch: baselines, natural cubic spline, Kalman filter + RTS smoother (with 95% bands), and a 239,784-parameter masked-window MLP in NumPy, benchmarked on Beijing TEMP and PM2.5 sensor data. On held-out 2013–2014 72 h temperature gaps, the learned MLP reaches 2.29 °C MAE and the seasonal Kalman reaches 2.38 °C (linear: 4.48 °C), while linear still wins 1–6 h gaps. The browser demo lets you erase any gap on held-out windows and runs all five imputers live in plain TypeScript, matching Python to 2.8e-14 (MLP) and 7.7e-11 (Kalman). | Python, NumPy, TypeScript, Vite | [Live demo](https://ts-impute.vercel.app) · [Code](https://github.com/MechStudents2029/ts-impute) |
| [**FaceClock**](https://github.com/MechStudents2029/FaceClock) | Always-on room camera that recognizes enrolled faces (YuNet detector + SFace embeddings) and logs enter/leave sessions on its own. It also serves as a data pipeline for robotic perception work. Stores embeddings only, never raw images. | Python, FastAPI, OpenCV, React, Postgres, Docker | [Live demo](https://faceclock.duckdns.org/) · [Code](https://github.com/MechStudents2029/FaceClock) |
| [**Hardware-project**](https://github.com/MechStudents2029/Hardware-project) | Gesture-controlled robotic arm. Webcam hand tracking with MediaPipe drives servos on an Arduino Mega 2560 in real time. | Python, OpenCV, MediaPipe, Arduino | [Code](https://github.com/MechStudents2029/Hardware-project) |
| [**Cal-AI**](https://github.com/MechStudents2029/Cal-AI) | Snap a photo of a meal and get calories and macros back. A vision model names the food and amounts, then a nutrition database supplies the numbers. | Python, FastAPI | [Code](https://github.com/MechStudents2029/Cal-AI) |
| [**relaykit**](https://github.com/MechStudents2029/relaykit) | Job relay with Redis Streams, retries, a dead-letter queue, circuit breakers, an OpenAPI HTTP API, and Prometheus-style metrics. | TypeScript, Redis, Docker | [Code](https://github.com/MechStudents2029/relaykit) |
| [**faultline**](https://github.com/MechStudents2029/faultline) | CLI for USGS significant earthquakes. It filters by magnitude, depth, place, and time, prints JSON or a table, and is tested fully offline in CI. | TypeScript, Node.js | [Code](https://github.com/MechStudents2029/faultline) |
| [**citibike-demand**](https://github.com/MechStudents2029/citibike-demand) | Forecasts which of New York's 150 busiest Citi Bike stations will drain or fill in the next hour, built from 8.8M real trips. Gradient boosting with calibrated risk and conformal intervals, scored on two held-out weeks. The live map replays each forecast against what happened and shows how many stops a top-K dispatch would get right. | Python, scikit-learn, pandas, TypeScript, Canvas, Vite | [Live demo](https://citibike-demand.vercel.app) · [Code](https://github.com/MechStudents2029/citibike-demand) |
| [**motion-lab**](https://github.com/MechStudents2029/motion-lab) | Spring physics studio built on a closed-form solver. Tune a spring, throw it, morph layouts with it, or race it against a cubic-bezier, then export it to CSS, WAAPI, SwiftUI, Jetpack Compose or Motion. CSS keyframes stay within 0.2% of the exact curve for all eight presets. No animation libraries. | TypeScript, React, Vite, Vitest | [Live demo](https://motion-lab-pi-liard.vercel.app) · [Code](https://github.com/MechStudents2029/motion-lab) |
| [**palette-studio**](https://github.com/MechStudents2029/palette-studio) | Perceptual color studio built on OKLCH. Generate tonal ramps, check WCAG and APCA contrast, simulate color vision deficiency, explore and share curated palettes, and export CSS or Tailwind tokens. | TypeScript, React, Vite, Vitest | [Live demo](https://palette-studio-swart.vercel.app) · [Code](https://github.com/MechStudents2029/palette-studio) |

Also: [throttlekit](https://github.com/MechStudents2029/throttlekit) (token bucket and sliding-window rate limiting) · [cacheline](https://github.com/MechStudents2029/cacheline) (cache with singleflight and stampede protection) · [AIML](https://github.com/MechStudents2029/AIML) (ML algorithms from scratch in NumPy)

## Building next

A run of frontend design projects. Each one will ship with tests, CI and a live demo.

| Project | Focus |
| --- | --- |
| [**type-foundry**](https://github.com/MechStudents2029/type-foundry) | Fluid type scales, variable-font controls and animated editorial layouts with a baseline grid. *In progress — Day 2 shipped (v0.2.0)* |
| **shader-canvas** | GLSL fragment shaders you can edit and tune in the browser |
| **spatial-board** | Infinite canvas with smooth pan, zoom and snapping |
| **bento-craft** | Drag-and-drop bento grid builder that exports clean CSS |

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)

## GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=MechStudents2029&show_icons=true&hide_border=true&theme=transparent" alt="Adam's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MechStudents2029&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=MechStudents2029&hide_border=true&theme=transparent" alt="GitHub streak" />
</p>

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-MechStudents2029-181717?style=flat-square&logo=github)](https://github.com/MechStudents2029)
