# Python Code Review Skill for OpenCode

This README explains how to install, configure, and use the `python-code-review` skill in OpenCode. The skill is designed to help the agent review Python code in an organized, safe, and reproducible way, covering areas such as logical errors, security, maintainability, typing, performance, and tests.

## What this skill does

The `python-code-review` skill defines a standard procedure for reviewing Python projects, files, or code snippets inside the OpenCode environment.

When available, the agent can load it on demand and follow its instructions to:

- Review Python files.
- Detect implementation errors.
- Identify security risks.
- Evaluate maintainability and style.
- Review typing and exception handling.
- Analyze performance.
- Review existing tests or suggest missing tests.
- Propose improvements without modifying files unless the user explicitly requests it.

The skill does not replace tools such as `pytest`, `ruff`, `mypy`, or `bandit`; instead, it defines when and how to use them safely during a review.

## Prerequisites

Before installing the skill, make sure you have:

1. OpenCode installed and working.
2. Access to the repository or directory where you want to use the skill.
3. A `.opencode` directory in the project, or permission to create it.
4. The skills tool enabled in OpenCode.

The OpenCode documentation indicates that each skill must live in its own directory and that the main file must be named exactly `SKILL.md`.

## Expected structure

The skill must be saved with this structure:

```text
.opencode/
└── skills/
    └── python-code-review/
        └── SKILL.md
```

The directory name must match the `name` field defined inside the `SKILL.md` file.

In this case, the skill name is:

```text
python-code-review
```

Therefore, the directory must also be named:

```text
python-code-review
```

## Installation

To install the skill inside a project, create the required folder structure:

```bash
mkdir -p .opencode/skills/python-code-review
```

Then save the skill content in the following file:

```text
.opencode/skills/python-code-review/SKILL.md
```

The file must be named `SKILL.md`, using uppercase letters exactly as shown.

After the file is saved, OpenCode can detect the skill if the YAML frontmatter is valid and permissions allow it to be loaded.

## Validating the SKILL.md file

The `SKILL.md` file must begin with a YAML block like this:

```yaml
---
name: python-code-review
description: Review Python code for correctness, security, maintainability, typing, style, performance, tests, and production-readiness within the OpenCode runtime environment.
license: MIT
compatibility: opencode
metadata:
  domain: software-engineering
  workflow: code-review
  audience: python-developers
---
```

The `name` field is required. It must be lowercase, use single hyphens as separators, and match the directory name.

The `description` field is also required. It must clearly explain when the skill should be used, because OpenCode shows this description to the agent so it can decide whether to load the skill.

## Permission configuration

OpenCode allows you to control which skills an agent can load. To allow this skill, you can add a configuration like this to `opencode.json`:

```json
{
  "permission": {
    "skill": {
      "python-code-review": "allow"
    }
  }
}
```

With this configuration, the `python-code-review` skill loads without asking for additional confirmation.

You can also allow all skills with:

```json
{
  "permission": {
    "skill": {
      "*": "allow"
    }
  }
}
```

If you prefer OpenCode to ask before loading it, use:

```json
{
  "permission": {
    "skill": {
      "python-code-review": "ask"
    }
  }
}
```

To hide or block it, use:

```json
{
  "permission": {
    "skill": {
      "python-code-review": "deny"
    }
  }
}
```

## Agent-specific configuration

If you use custom agents, you can allow the skill from the agent frontmatter:

```yaml
---
permission:
  skill:
    "python-code-review": "allow"
---
```

This allows that specific agent to use the skill, even when the global configuration is different.

You can also completely disable the skills tool for a specific agent:

```yaml
---
tools:
  skill: false
---
```

When the skills tool is disabled, the agent will not see the available skills.

## How to use the skill in OpenCode

After the skill is installed and allowed, OpenCode will list it as an available option for the agent. The entry will include the name `python-code-review` and its description.

When the user asks for a Python code review, the agent can load the skill using OpenCode's internal mechanism:

```text
skill({ name: "python-code-review" })
```

Usually, the user does not need to run that command manually. It is enough to request a review in natural language.

For example:

```text
Review this Python file and tell me whether it has security issues.
```

```text
Review this Python module before production.
```

```text
Analyze this Python code and suggest maintainability improvements.
```

```text
Review the exception handling, typing, and tests in this package.
```

```text
Evaluate this Python pull request and separate the findings by severity.
```

The agent will decide to load the skill when the request matches the purpose defined in the description.

## Recommended usage workflow

A normal workflow would be:

1. The user requests a Python code review.
2. The agent identifies the relevant file, module, diff, or repository.
3. The agent loads the `python-code-review` skill.
4. The agent inspects the code safely.
5. The agent runs validation commands only when they are safe and appropriate.
6. The agent delivers a report with findings classified by severity.
7. The user decides whether they want the agent to apply fixes.

The skill is designed so that the agent does not modify files by default. It should first review, explain, and recommend. It should only apply changes when the user explicitly asks for them.

## Usage examples

You can use requests like these:

```text
Review the file app/services/payment.py and look for critical errors.
```

```text
Perform a complete review of the src/api package.
```

```text
Review this traceback and tell me which part of the Python code should be fixed.
```

```text
Analyze whether this code has security issues.
```

```text
Review the performance of this Python function.
```

```text
Evaluate whether the tests cover the important cases.
```

```text
Review this code and propose a minimal patch.
```

```text
Review the authentication flow in src/auth and evaluate whether there are risks related to privilege escalation, token exposure, insufficient session validation, or incorrect expiration handling.
```

```text
Analyze this pull request as a pre-production review: separate functional defects, security risks, maintainability problems, technical debt, and missing tests.
```

```text
Review the src/billing package and verify whether monetary operations correctly handle rounding, idempotency, retries, external provider errors, and transactional consistency.
```

```text
Evaluate this asynchronous processing module and tell me whether there are concurrency issues, race conditions, event loop blocking, task cancellation problems, or silent exception loss.
```

```text
Review this Python data migration and confirm whether it is safe to run in production, considering reversibility, destructive operations, batching, affected records, and pre-run validations.
```

```text
Audit this external API integration code and verify timeout handling, retries, rate limits, response validation, partial failures, and protection against unexpected data.
```

```text
Review the design of these Python services and identify excessive coupling, mixed responsibilities, circular dependencies, duplicated logic, and opportunities for minimal refactoring.
```

```text
Analyze this test suite and tell me whether it actually protects the critical behaviors, including edge cases, expected errors, fragile mocks, shared fixtures, and regression scenarios.
```

When requesting a review, it is useful to state the main objective. For example, you can say whether you care most about security, functional correctness, performance, typing, or overall quality.

## Expected output format

The skill instructs the agent to deliver findings in a structured format. A typical result may include:

```text
Scope reviewed:
- src/payments/processor.py
- tests/test_processor.py

Validation performed:
- python -m pytest tests/test_processor.py

Findings:
1. High - Incorrect exception handling in process_payment
2. Medium - Missing validation for negative amounts
3. Low - Duplicated formatting logic

Residual risks:
- Integration with the external payment provider was not executed locally.
```

Each finding should explain:

- Severity.
- Location.
- Issue.
- Impact.
- Recommendation.
- Suggested patch, when the user has requested one.

## Recommended safe commands

During a review, the agent can use read-only or local validation commands such as:

```bash
python --version
```

```bash
python -m py_compile path/to/file.py
```

```bash
python -m pytest path/to/test_file.py
```

```bash
python -m ruff check .
```

```bash
python -m mypy .
```

```bash
python -m bandit -r package_name
```

These commands must be used in a controlled way and only when appropriate for the project.

## Security rules

The skill includes safeguards to prevent destructive or unsafe actions.

The agent must not run commands that delete files, modify the global environment, install packages globally, or change system configuration without explicit authorization.

It must also avoid recursively reviewing generated or heavy directories such as:

```text
.venv
venv
env
.tox
.nox
site-packages
.git
__pycache__
.mypy_cache
.pytest_cache
.ruff_cache
dist
build
```

Additionally, it must not execute untrusted Python code without reviewing it first. If it detects risky operations such as command execution, credential access, destructive writes, or unjustified network calls, it must stop execution and report the risk.

## Troubleshooting

If the skill does not appear in OpenCode, check the following:

1. The file must be named exactly `SKILL.md`.
2. The file must be inside `.opencode/skills/python-code-review/`.
3. The `name` field must be `python-code-review`.
4. The directory name must match the `name` field.
5. The YAML frontmatter must include `name` and `description`.
6. The permission configuration must not set the skill to `deny`.
7. There must not be another skill with the same name.
8. The skills tool must not be disabled for the agent.

## Maintenance

To keep the skill up to date:

1. Periodically check whether the project tools have changed.
2. Adjust the recommended commands if the repository adopts new tools.
3. Keep the description specific and brief so OpenCode can select it correctly.
4. Keep the security rules clear and visible.
5. Avoid adding generic instructions that do not help the agent make concrete decisions.

## Summary

The `python-code-review` skill standardizes Python code reviews in OpenCode. Its purpose is to help the agent review code using consistent criteria, operate safely, avoid unsolicited changes, and deliver useful results for fixing real issues.

After installing it in `.opencode/skills/python-code-review/SKILL.md` and enabling it in `opencode.json`, you can request Python code reviews in natural language. OpenCode will make the skill available to the agent when appropriate.

## License

This skill is distributed under the MIT License.
