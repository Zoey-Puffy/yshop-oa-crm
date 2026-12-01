# Session Logging Rules

## 1. Purpose

Maintain a persistent record of meaningful development tasks to support project traceability, knowledge accumulation, and future AI-assisted development.

## 2. When to Create Logs

After completing a meaningful development task, create a Markdown log in:

`ai-context/session-logs/`

Examples of tasks that should be logged:
- Project structure or architecture analysis
- Backend or frontend feature development
- Database configuration or schema changes
- API implementation and testing
- Bug investigation and resolution
- Environment setup and troubleshooting

Do not create a log for trivial questions, simple explanations, or tasks without meaningful project work.

## 3. File Naming

Use the following format:

`YYYY-MM-DD-short-task-description.md`

Use concise, descriptive Chinese filenames.

## 4. Required Content

Each log should contain:

### 1. Task Objective
- What problem was being addressed?
- What was the expected outcome?

### 2. Execution Process
- Main steps actually performed.
- Important technical decisions and their reasons.

### 3. File Changes
- Files created, modified, or deleted.
- Purpose of each significant change.

### 4. Technical Knowledge
- Important implementation details.
- Relevant configuration, architecture, and technical concepts.

### 5. Verification Results
- Commands and tests actually executed.
- Actual results and any failures.
- Clearly distinguish verified results from unverified assumptions.

### 6. Outstanding Issues
- Incomplete work.
- Known risks and limitations.
- Recommended next steps.

### 7. Completion Status
Clearly classify items as:
- Completed
- Partially completed
- Not completed

## 5. Logging Requirements

- Only record actions and results supported by the actual conversation and tool execution.
- Never invent implementation details, test results, or successful verification.
- Do not claim that a task is complete if it has only been partially completed.
- Do not repeat or execute completed work merely for logging.
- Do not include passwords, API keys, access tokens, or other sensitive information.
- Keep logs concise but sufficiently detailed for another AI session or a developer to continue the work.
- Use relative project paths where possible.
- Use Chinese in the file content.

## 6. Relationship with Project Documentation

Session logs are historical records, not replacements for maintained project documentation.

When a task changes important project knowledge, architecture, development procedures, or technical decisions:

- Update the relevant documentation under `ai-context/` when appropriate.
- Keep session logs focused on what happened during the current task.
- Do not duplicate entire existing documentation files into session logs.

## 7. Final Response

After creating a session log:
- Tell the user the exact log file path.
- Briefly summarize the task completion status.
- Mention any unverified results or outstanding issues.

If a log cannot be created, explicitly explain why.