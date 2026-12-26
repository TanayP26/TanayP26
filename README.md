# Tanay Prasad

**C++ systems · Python · Applied machine learning**

I study computer science at Bennett University, where I specialise in AI. I’m interested in quantitative trading systems and spacecraft telemetry. In both, I like working out which information a program needs to keep, which work it can skip, and how to test that the result stays correct.

[LinkedIn](https://www.linkedin.com/in/tanay-prasad26/) · [Public repositories](https://github.com/TanayP26?tab=repositories)

## Featured work

### [Strata](https://github.com/TanayP26/strata) · C++20 limit order book

What happens when a trader increases the size of an order without changing its price? In Strata, the order loses its place in line. The engine can move it to the back of the queue while keeping its existing memory slot and order ID.

I benchmarked that operation against cancelling and resubmitting the order. Across 12 paired synthetic traces on Windows, the in-place approach achieved a **2.95× median speedup**. Both methods produced identical final quantities and queue positions for all 4,096 orders in each trace.

I also tested a continuous-time Markov model against 800,000 Monte Carlo paths to estimate whether a resting bid would fill before the best ask disappeared or time ran out.

### [VYOM](https://github.com/TanayP26/VYOM) · Spacecraft telemetry

I built a Python pipeline that processed **744.9 million observations across 76 channels** from ESA’s Mission 1 dataset. A practical challenge was keeping a single anomaly together when it spanned two batches. The pipeline carries that context forward and saves checkpoints so interrupted runs can resume.

I compared median absolute deviation scoring with Isolation Forest using chronological training, validation and test splits.

## Other projects

| Project | What I worked on |
| --- | --- |
| [ASTRA](https://github.com/TanayP26/ASTRA) | Led ML and backend work to help operators trace spacecraft alerts back to telemetry, orbital data and radio observations. |
| [GAP](https://github.com/TanayP26/gap-technology-opportunity-intelligence) | Combined research, patents and market data to identify technologies where research activity and commercial adoption diverge. |
| [MOBiLON](https://github.com/TanayP26/mobiweb) | Built the club website with React and TypeScript. As Tech Head, I also interview applicants and coordinate technical workshops. |

## Tools I use

- **Systems** · C++20, STL, GCC, CMake, Ninja, CTest
- **Data and ML** · Python, NumPy, pandas, scikit-learn, Parquet
- **Applications** · SQL, PostgreSQL, FastAPI, Flask, TypeScript, React, Flutter
