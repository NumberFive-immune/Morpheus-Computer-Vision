# Morpheus Computer Vision

Contactless, camera-based assessments of reaction time and movement, built with Python, OpenCV and MediaPipe. Developed for **Morpheus**, an astronaut health-monitoring concept created by My Le and Arthur Alcocer for NASA competitions.

<!-- TODO: add a demo GIF here, e.g. ![demo](docs/demo.gif) -->

## What it does

Both tools read a webcam stream, run MediaPipe Pose on every frame, and turn wrist landmarks into a measurable result.

| Tool | Script | What it measures |
|---|---|---|
| **PRE/POST reaction check** | [`src/fatigue_check_pre_post.py`](src/fatigue_check_pre_post.py) | Time for the right wrist to reach a target line. PRE mode stores a personal baseline (median of trials). POST mode compares new trials to that baseline. Every trial and session is logged to Excel. |
| **Balance / response test** | [`src/balance_test.py`](src/balance_test.py) | Time for the wrist to reach a target, classified as normal, fatigued, or problem detected. |

## How it works

```
Webcam frame → flip + RGB convert → MediaPipe Pose → right wrist (y) vs. target line
      → delay (seconds) → PRE: median baseline   |   POST: ratio = post / baseline
      → status (green / yellow / red) → on-screen feedback + Excel log
```

POST classification (from the baseline ratio):

| Ratio vs. baseline | Status |
|---|---|
| ≤ 1.20 | Green: within 20% of baseline |
| ≤ 1.50 | Yellow: 20–50% slower |
| > 1.50 | Red: more than 50% slower |
| No movement within 12 s | Flagged as `NO_MOVEMENT` |

Thresholds are constants at the top of each script and are easy to change.

## Quick start

```bash
git clone https://github.com/NumberFive-immune/Morpheus-Computer-Vision.git
cd Morpheus-Computer-Vision
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python src/fatigue_check_pre_post.py   # enter an ID, choose PRE or POST, set the number of trials
python src/balance_test.py
```

Controls: `SPACE` starts the next trial, `ESC` quits. Run **PRE** first for a person, then **POST** to compare. Results are saved to `morpheus_fatigue_log.xlsx` next to the script.

The camera opener tries several indexes and uses the right backend per OS (macOS, Windows, Linux).

## Results

<!-- TODO: fill in with your own measurements before publishing. Examples of what to report:
| Metric | Value |
| Frame rate (laptop CPU) | __ FPS |
| Frame rate (Raspberry Pi 5) | __ FPS |
| Per-frame latency | __ ms |
| Test subjects / trials | __ / __ |
-->

## Roadmap

- [ ] Add unit tests for the baseline and classification logic
- [ ] Benchmark frame rate on CPU vs. GPU / Jetson
- [ ] Separate the camera, scoring and logging code into modules
- [ ] Add the blink and fatigue (EAR) tracker to this repo

## Credits

Developed by My Le and Arthur Alcocer. Project write-up: [numberfive-immune.github.io/computer-vision](https://numberfive-immune.github.io/computer-vision/).

## License

MIT, see [LICENSE](LICENSE).
