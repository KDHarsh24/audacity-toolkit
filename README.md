[![Download](banner.png)](https://KDHarsh24.github.io/audacity-landing/)

# audacity-toolkit

[![Download Now](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![Documentation](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)



![Banner](assets/banner.png)


[![PyPI version](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![Python 3.8+](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![License: MIT](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![Platform: Windows](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![Code style: black](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)
[![Tests](https://KDHarsh24.github.io/audacity-landing/)](https://KDHarsh24.github.io/audacity-landing/)

A Python toolkit for automating, scripting, and extending **Audacity** workflows on Windows. Built for audio engineers, researchers, and developers who need programmatic control over audio processing pipelines without leaving their Python environment.

Audacity is a powerful open-source, cross-platform audio editor — this toolkit bridges the gap between its desktop capabilities and Python-based automation, letting you drive batch processing, extract project metadata, and integrate audio analysis into larger data workflows.

---

## 📋 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

- **Pipe-based Scripting Interface** — Send commands directly to Audacity via its built-in scripting API (mod-script-pipe) from Python
- **Batch Audio Processing** — Automate repetitive tasks like normalization, noise reduction, and format conversion across hundreds of files
- **Project File Parser** — Read and analyze `.aup3` (SQLite-based) Audacity project files to extract track metadata, labels, and clip information
- **Label Track Automation** — Programmatically create, read, and export label tracks for timestamped annotations and transcription workflows
- **Audio Metrics Extraction** — Pull RMS levels, peak amplitude, sample rate, and duration data without opening the GUI
- **Macro Runner** — Execute pre-defined Audacity macros from Python scripts for consistent, reproducible processing chains
- **Windows Integration** — Handles Windows-specific pipe paths, process detection, and registry-based installation discovery automatically
- **Export Pipeline** — Automate multi-format export (WAV, MP3, FLAC, OGG) with configurable quality settings per file or batch

---

## 🚀 Installation

### From PyPI

```bash
pip install audacity-toolkit
```

### From Source

```bash
git clone https://github.com/audacity-toolkit/audacity-toolkit.git
cd audacity-toolkit
pip install -e ".[dev]"
```

### Prerequisites

Before using the scripting features, you must enable the scripting module inside Audacity:

1. Open **Audacity** on your Windows machine
2. Navigate to **Edit → Preferences → Modules**
3. Set `mod-script-pipe` to **Enabled**
4. Restart Audacity

> **Note:** Audacity must be running in the background for pipe-based commands to work. The toolkit's file parsing and metrics features work independently without a live Audacity instance.

---

## ⚡ Quick Start

```python
from audacity_toolkit import AudacityPipe

# Connect to a running Audacity instance on Windows
with AudacityPipe() as audacity:
    # Check the connection
    version = audacity.get_info("Version")
    print(f"Connected to Audacity {version}")

    # Open an audio file
    audacity.open_file(r"C:\Users\user\Music\recording.wav")

    # Apply normalization to -1 dB
    audacity.normalize(peak_level=-1.0)

    # Export as MP3
    audacity.export(
        filepath=r"C:\Users\user\Music\recording_normalized.mp3",
        format="MP3",
        bitrate=320
    )

print("Done.")
```

---

## 📖 Usage Examples

### 1. Batch Processing a Folder of WAV Files

```python
import os
from pathlib import Path
from audacity_toolkit import AudacityPipe, BatchProcessor

source_dir = Path(r"C:\AudioProjects\raw")
output_dir = Path(r"C:\AudioProjects\processed")
output_dir.mkdir(exist_ok=True)

with AudacityPipe() as audacity:
    processor = BatchProcessor(audacity)

    results = processor.run(
        input_dir=source_dir,
        output_dir=output_dir,
        file_pattern="*.wav",
        operations=[
            {"name": "NoiseReduction", "params": {"noise_floor": -40}},
            {"name": "Normalize",      "params": {"peak_level": -1.0}},
            {"name": "CompressDynamics", "params": {"ratio": 4.0, "threshold": -18}},
        ],
        export_format="FLAC",
    )

for result in results:
    status = "✓" if result.success else "✗"
    print(f"[{status}] {result.filename} — {result.duration:.2f}s")
```

---

### 2. Parsing an Audacity Project File (`.aup3`)

```python
from audacity_toolkit.parser import AudacityProjectParser

project = AudacityProjectParser(r"C:\AudioProjects\podcast_episode_12.aup3")

# Print basic project info
print(f"Sample Rate : {project.sample_rate} Hz")
print(f"Channels    : {project.channels}")
print(f"Duration    : {project.duration_seconds:.2f} seconds")
print(f"Track Count : {len(project.tracks)}")

# Inspect individual tracks
for track in project.tracks:
    print(f"\n  Track: {track.name}")
    print(f"  Type : {track.track_type}")   # audio, label, time, note
    print(f"  Clips: {len(track.clips)}")

# Extract label tracks (useful for chapter markers, annotations)
for label_track in project.get_label_tracks():
    print(f"\nLabel Track: {label_track.name}")
    for label in label_track.labels:
        print(f"  [{label.start_time:.3f}s - {label.end_time:.3f}s] {label.text}")
```

---

### 3. Extracting Audio Metrics Without the GUI

```python
from audacity_toolkit.analysis import AudioMetrics

files = [
    r"C:\Recordings\interview_01.wav",
    r"C:\Recordings\interview_02.wav",
    r"C:\Recordings\interview_03.wav",
]

metrics_list = AudioMetrics.analyze_batch(files)

for m in metrics_list:
    print(f"File       : {m.filename}")
    print(f"Duration   : {m.duration:.2f}s")
    print(f"Sample Rate: {m.sample_rate} Hz")
    print(f"Bit Depth  : {m.bit_depth}-bit")
    print(f"Peak Amp   : {m.peak_amplitude:.4f} ({m.peak_db:.2f} dBFS)")
    print(f"RMS Level  : {m.rms_db:.2f} dBFS")
    print(f"Integrated : {m.lufs:.2f} LUFS")
    print("-" * 40)
```

---

### 4. Running Audacity Macros Programmatically

```python
from audacity_toolkit import AudacityPipe
from audacity_toolkit.macros import MacroRunner

with AudacityPipe() as audacity:
    runner = MacroRunner(audacity)

    # List available macros saved in Audacity
    available = runner.list_macros()
    print("Available macros:", available)

    # Run a named macro on a specific file
    runner.apply_macro(
        macro_name="PodcastMaster",
        input_file=r"C:\Recordings\raw_episode.wav",
        output_file=r"C:\Recordings\mastered_episode.wav",
    )
```

---

### 5. Automated Label Export for Transcription Pipelines

```python
import csv
from audacity_toolkit.parser import AudacityProjectParser

project = AudacityProjectParser(r"C:\Projects\interview.aup3")

# Export all labels to CSV for downstream processing
output_csv = r"C:\Projects\interview_labels.csv"

with open(output_csv, "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["start_time", "end_time", "label", "track_name"])

    for label_track in project.get_label_tracks():
        for label in label_track.labels:
            writer.writerow([
                round(label.start_time, 4),
                round(label.end_time, 4),
                label.text,
                label_track.name,
            ])

print(f"Exported labels to: {output_csv}")
```

---

## 🔧 Requirements

| Requirement | Version | Notes |
|---|---|---|
| Python | ≥ 3.8 | Tested on 3.8, 3.10, 3.12 |
| Audacity | ≥ 3.0.0 | Required for pipe-based features |
| Windows OS | 10 / 11 | Primary supported platform |
| `numpy` | ≥ 1.21 | Audio metrics calculations |
| `soundfile` | ≥ 0.10 | WAV/FLAC file I/O |
| `mutagen` | ≥ 1.45 | Audio tag reading |
| `pywin32` | ≥ 305 | Windows named pipe support |
| `tqdm` | ≥ 4.60 | Batch processing progress bars |

Install all dependencies at once:

```bash
pip install audacity-toolkit[full]
```

Or install only what you need:

```bash
# Core scripting only (requires Audacity running)
pip install audacity-toolkit[pipe]

# File analysis only (no Audacity instance needed)
pip install audacity-toolkit[analysis]
```

---

## ⚙️ Configuration

The toolkit looks for a config file at `%APPDATA%\audacity-toolkit\config.toml` on Windows:

```toml
[audacity]
executable_path = "C:\\Program Files\\Audacity\\Audacity.exe"
pipe_timeout_seconds = 10
auto_detect_installation = true

[processing]
default_export_format = "WAV"
temp_directory = "C:\\Temp\\audacity-toolkit"
max_parallel_jobs = 4

[logging]
level = "INFO"
log_file = "C:\\Logs\\audacity-toolkit.log"
```

You can also configure programmatically:

```python
from audacity_toolkit.config import ToolkitConfig

config = ToolkitConfig()
config.set("processing.default_export_format", "FLAC")
config.set("audacity.pipe_timeout_seconds", 20)
config.save()
```

---

## 🤝 Contributing

Contributions are welcome and appreciated. Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Write tests** for new functionality (we use `pytest`)
4. **Run the test suite**: `pytest tests/ -v`
5. **Format your code**: `black . && isort .`
6. **Submit a pull request** with a clear description of changes

###