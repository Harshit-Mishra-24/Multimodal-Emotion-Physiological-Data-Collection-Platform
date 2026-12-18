# Multimodal Session Console

A browser-based session console for running a **multimodal emotion and physiological data collection** study at the **CVPR Lab, IIT Ropar**. The data collected is meant for training machine learning models that recognise human emotions.

> **Status:** ongoing research project, developed with a professor. Only the software is shared here. No participant data is included.

## What it does

The operator enters a participant ID and the console guides the whole session step by step, from the readiness checklist to the end of the protocol:

- **Pre-session checklist**: consent signed, no contraindication to exertion or breath-hold, sensors streaming and recorders armed.
- **Emotion elicitation**: video clips for different emotions (such as happy, sad, fear, disgust, anger, surprise) with neutral baselines.
- **Cognitive tasks**: Stroop and N-back.
- **Physiological challenge**: a breath-hold task.
- **Guided relaxation**.
- **Self-report**: SAM (Self-Assessment Manikin) valence and arousal ratings.

## Key features

- **Counterbalanced design**: the emotion-clip order is assigned automatically from the participant ID using a **Williams Latin square** (six orderings), which reduces order effects. It supports participant IDs 1 to 100 and can export a 100-participant assignment sheet.
- **Time-stamped marker log**: every step and note is logged with session time, high-resolution browser time and wall-clock time. Video event markers use frame callbacks so they line up with the video frames.
- **Photodiode support**: the readiness checklist includes the photodiode in frame, so events can be synchronised with the recordings.
- **Data export**: marker logs export as **CSV** and **JSON** for analysis.
- **Media library**: media paths are set once and reused for every session. Configuration can be exported and imported as JSON.
- **Safe stop**: abort and export the log at any time.

## How to run

The console is a single HTML file. Serve it locally so the media files load:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/protocol_console_optimized.html`, use relative paths such as `media/happy.mp4` for your clips, and click **Verify all files load**.

## Tech stack

HTML, CSS and JavaScript (no framework or backend). The Media library paths are saved in the browser's local storage.

## Outputs

- Marker log (CSV / JSON): step, label, detail and timestamps
- Participant assignment sheet
- Configuration file (JSON)

## Acknowledgements

Developed at the CVPR Lab, IIT Ropar, in collaboration with the project professor.
