# CLAUDE.md
# File: CLAUDE.md
# Purpose: Project conventions, stack reference, and coding standards for Claude Code
# Author: Ravi / Giggso
# Created: 2026-03-27
# Last Modified: 2026-03-27

---

## Audit Log

| Date       | Who  | What & Why                                              |
|------------|------|---------------------------------------------------------|
| 2026-03-27 | Ravi | Initial creation — documented project stack, conventions, and coding standards |

---

## Project

- **Project:** AWS Command Center — Strands Agent
- **Language:** Python 3.13
- **Developer:** Ravi
- **Company:** Giggso

---

## Stack

| Package  | Purpose                                      |
|----------|----------------------------------------------|
| Strands  | Agent framework                              |
| boto3    | AWS SDK for Python                           |

---

## AWS Profiles

| Profile    | Environment |
|------------|-------------|
| rvgiggso   | Production  |
| rvdts      | Test        |

Always select the appropriate profile before making AWS API calls. Default to `rvdts` for testing.

---

## Code Standards

### File Header (required on every file)
Every source file must begin with this header block:
```python
# File: <filename>
# Purpose: <what this file does and why it exists>
# Author: Ravi / Giggso
# Created: <YYYY-MM-DD>
# Last Modified: <YYYY-MM-DD>
#
# Audit Log:
# | Date       | Who  | What & Why                          |
# |------------|------|-------------------------------------|
# | YYYY-MM-DD | Ravi | <description of change and reason>  |
```

### Comments
- Always explain **what** the code does, **how** it works, and **why** this approach was chosen.
- Non-obvious logic must have inline comments.

### Type Hints
- All function signatures must use type hints on parameters and return values.
```python
def list_instances(profile: str, region: str) -> list[dict]:
```

### Error Handling
- All AWS API calls must be wrapped in `try/except`.
- Catch `botocore.exceptions.ClientError` and `botocore.exceptions.NoCredentialsError` explicitly.
- Log or surface meaningful error messages — never silently pass.
```python
try:
    response = client.describe_instances()
except botocore.exceptions.ClientError as e:
    raise RuntimeError(f"AWS API error: {e.response['Error']['Message']}") from e
```

### File Size & Modularity
- At ~150 lines, evaluate whether remaining logic will fit.
- If not, extract into a focused module and import it — do not let files grow past their natural boundary.
- Each module should have a single clear responsibility.

### CLAUDE.md Maintenance
- After any new convention, stack change, or architectural decision, **update this file** and **append an audit log entry**.
