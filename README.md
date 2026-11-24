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
| [**gradient**](https://github.com/MechStudents2029/gradient) | Reverse-mode autodiff engine written from scratch. Step through backprop one node at a time, compute Taylor series with Taylor-mode autodiff, and watch a small neural net train live in the browser. No runtime dependencies. | TypeScript, Vite, Vitest | [Live demo](https://gradient-two-amber.vercel.app) · [Taylor](https://gradient-two-amber.vercel.app/taylor.html) · [Train](https://gradient-two-amber.vercel.app/train.html) |
| [**FaceClock**](https://github.com/MechStudents2029/FaceClock) | Always-on room camera that recognizes enrolled faces (YuNet detector + SFace embeddings) and logs enter/leave sessions on its own. It also serves as a data pipeline for robotic perception work. Stores embeddings only, never raw images. | Python, FastAPI, OpenCV, React, Postgres, Docker | [Live demo](https://faceclock.duckdns.org/) |
| [**Hardware-project**](https://github.com/MechStudents2029/Hardware-project) | Gesture-controlled robotic arm. Webcam hand tracking with MediaPipe drives servos on an Arduino Mega 2560 in real time. | Python, OpenCV, MediaPipe, Arduino | Repo |
| [**Cal-AI**](https://github.com/MechStudents2029/Cal-AI) | Snap a photo of a meal and get calories and macros back. A vision model names the food and amounts, then a nutrition database supplies the numbers. | Python, FastAPI | Repo |
| [**relaykit**](https://github.com/MechStudents2029/relaykit) | Job relay with Redis Streams, retries, a dead-letter queue, circuit breakers, an OpenAPI HTTP API, and Prometheus-style metrics. | TypeScript, Redis, Docker | Repo |
| [**faultline**](https://github.com/MechStudents2029/faultline) | CLI for USGS significant earthquakes. It filters by magnitude, depth, place, and time, prints JSON or a table, and is tested fully offline in CI. | TypeScript, Node.js | Repo |

Also: [throttlekit](https://github.com/MechStudents2029/throttlekit) (token bucket and sliding-window rate limiting) · [cacheline](https://github.com/MechStudents2029/cacheline) (cache with singleflight and stampede protection) · [AIML](https://github.com/MechStudents2029/AIML) (ML algorithms from scratch in NumPy)
