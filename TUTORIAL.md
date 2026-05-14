# AutoTask: Reproducible Tutorial

## Prerequisites
- Python 3.10+
- Git
- Todoist/Notion API keys (optional for integrations)

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Femirins/autotask.git
   cd autotask
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
1. Prepare a meeting transcript (e.g., `meeting.txt`).
2. Run AutoTask:
   ```bash
   python3 autotask.py --transcript meeting.txt --output tasks.json --service todoist
   ```

3. Check the output:
   ```bash
   cat tasks.json
   ```

## Example
```bash
# Mock transcript
echo "John: I need to finalize the budget report by Friday." > mock.txt

# Run AutoTask
python3 autotask.py --transcript mock.txt --output tasks.json --service todoist

# Output
echo '{
  "summary": "- Summary bullet 1\n- Summary bullet 2\n- Summary bullet 3",
  "tasks": [
    {
      "action": "finalize the budget report",
      "deadline": "Friday",
      "assignee": "Unassigned"
    }
  ]
}' | jq .
```

## Integrations
- **Todoist:** Replace the mock function in `autotask.py` with your API key.
- **Notion:** Replace the mock function in `autotask.py` with your API key.