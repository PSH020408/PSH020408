# PARK, SEHO

Electronic Engineering, Gachon University. I build embedded systems, wireless-communication simulations and working applications, and I check each result against a baseline, a test or real use.

**Portfolio (Notion):** [Coursework & Projects Portfolio](https://www.notion.so/ace7012529d243e78cd2e783480de041)

## How I work

**Idea → design → build → feedback → revise.** Every repository README opens with a table of the problems I met, the idea I tried, what the result showed and what I changed next.

| Step | What I do | Example |
| --- | --- | --- |
| Idea | Start from a problem or inconvenience I can see | The Wi-Fi signal was excellent but the game still lagged → [local-edge-agent](https://github.com/PSH020408/local-edge-agent) |
| Design | Split the problem so each part can be checked | Public F1 data has no team setups, so setup goes to physics and conditions go to ML → [change-your-car](https://github.com/PSH020408/change-your-car) |
| Build | Make it work end to end | Rule engine, in-hand coach and saved games on an iPhone → [PokerTrainer](https://github.com/PSH020408/PokerTrainer) |
| Feedback | Measure against a baseline, a test or real use | A weighted ensemble scored lower than the equal one → [Bird-Classification-MPS](https://github.com/PSH020408/Bird-Classification-MPS) |
| Revise | Change the design and keep the failed result on record | A second DMRS symbol and phase interpolation after the first end-to-end run failed → [Mobile-Communication-Systems-Matlab](https://github.com/PSH020408/Mobile-Communication-Systems-Matlab) |

## Projects

| Repository | What it is | One result |
| --- | --- | --- |
| [Mobile-Communication-Systems-Matlab](https://github.com/PSH020408/Mobile-Communication-Systems-Matlab) | A mobile communication link rebuilt block by block in MATLAB, up to a simplified 5G NR downlink | Realistic receiver within about 2 dB of a genie receiver |
| [local-edge-agent](https://github.com/PSH020408/local-edge-agent) | An on-device AI agent that treats a MacBook as an embedded device: sensors, Wi-Fi diagnosis, documents | Six real matches showed one setting (AirDrop "Everyone") caused the game lag |
| [change-your-car](https://github.com/PSH020408/change-your-car) | F1 setup and race-strategy simulator on real telemetry ([live demo](https://change-your-car.onrender.com)) | Lap-change MAE 0.474 s vs 0.659 s for a no-change baseline |
| [Bird-Classification-MPS](https://github.com/PSH020408/Bird-Classification-MPS) | 200-species bird classification with a confidence-gated ensemble and TTA | Macro F1 0.9079, fifth of 18 displayed entries |
| [PokerTrainer](https://github.com/PSH020408/PokerTrainer) | Offline iPhone poker game with an in-hand coach | 78 passing core tests; 500-hand save / restore checks |
| [Embedded-IoT-Labs](https://github.com/PSH020408/Embedded-IoT-Labs) | Raspberry Pi labs: GPIO, PWM, SPI ADC, motors, displays, BLE and cloud control | 22 lab programs; 19 desktop tests run without the board |
| [DeepLearning-Coursework](https://github.com/PSH020408/DeepLearning-Coursework) | CNN, RNN and LSTM labs in PyTorch on Apple Silicon | MNIST 94.68% → 99.37% by changing which layers train |
| [Data-Structures-C](https://github.com/PSH020408/Data-Structures-C) | Seven C programs from dynamic arrays to red-black trees and graph algorithms | All seven pass sanitizer-checked tests |

## Tools

MATLAB · Python (PyTorch, FastAPI, LightGBM, SciPy) · C · Swift / SwiftUI · Raspberry Pi (GPIO, SPI, BLE) · Git · Docker
