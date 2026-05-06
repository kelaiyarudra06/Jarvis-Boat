# Jarvis

A simple Python voice assistant that can greet you, search Wikipedia, open websites, report the current time, and launch VS Code.

## Requirements

- Python 3.9+
- Windows (uses `sapi5` for speech synthesis)

## Setup

1. Create a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

## Usage

Run the assistant with:

```powershell
python Jarvis.py
```

Speak commands such as:

- "Wikipedia [search term]"
- "Open YouTube"
- "Open Google"
- "What is the time?"
- "Open code"
- "Exit"

## Notes

- The VS Code path is currently set to:
  `C:\\Users\\Admin\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe`
- Update this path if your VS Code installation is in a different location.
