# AutoTask: Design Document

## 1. Problem Statement
Users struggle to manually summarize meeting notes and extract actionable tasks. AutoTask automates this process using AI, reducing cognitive load and improving productivity.

## 2. Architecture
```
[Transcript] → [Summarization] → [Task Extraction] → [Task Manager Sync]
```

### 2.1 Components
- **Transcript Processor:** Reads and preprocesses meeting transcripts.
- **Summarizer:** Uses Mistral to generate concise summaries.
- **Task Extractor:** Regex + NLP to identify action items, deadlines, and assignees.
- **Integrations:** Syncs with Todoist/Notion via their APIs.

### 2.2 Data Flow
1. User provides a transcript file.
2. Script summarizes the transcript using Mistral.
3. Script extracts tasks using regex/NLP.
4. Tasks are saved to JSON and synced with the selected task manager.

## 3. Implementation Details
- **Summarization:** Mistral API (replace mock function with actual calls).
- **Task Extraction:** Regex patterns for common task phrasing (e.g., "need to X by Y").
- **Integrations:** Todoist/Notion APIs (replace mock functions with actual calls).

## 4. Future Work
- Add support for Whisper (speech-to-text).
- Improve NLP for better task extraction.
- Expand integrations (Google Tasks, Jira).

## 5. License
MIT