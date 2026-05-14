# AutoTask: AI-Powered Meeting Note Summarizer & Task Extractor

## Overview
AutoTask is a Python tool that automatically summarizes meeting transcripts, extracts action items, deadlines, and assignees, and integrates with task managers like Todoist and Notion.

## Features
- **Transcript Processing:** Accepts meeting transcripts (Teams/Zoom/Google Meet).
- **AI Summarization:** Uses Mistral to generate concise summaries.
- **Task Extraction:** Identifies action items, deadlines, and assignees.
- **Integrations:** Syncs with Todoist and Notion.

## Tech Stack
- Python 3.10+
- Whisper (speech-to-text, optional)
- Mistral (summarization)
- Todoist API
- Notion API

## Installation
```bash
pip install -r requirements.txt
```

## Usage
```bash
python autotask.py --transcript meeting.txt --output tasks.json --service todoist
```

## License
MIT