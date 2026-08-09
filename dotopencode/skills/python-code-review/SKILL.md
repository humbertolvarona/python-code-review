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

# Python Code Review Procedure

This skill defines a controlled workflow for reviewing Python code. It must be used when the agent needs to inspect Python source files, evaluate implementation quality, detect defects, identify security risks, and produce actionable remediation guidance. The procedure prioritizes reproducibility, technical precision, operational safety, and compatibility with the OpenCode runtime environment.

## 1. Scope and Activation Criteria

1. Use this skill when the task requires review of Python files, Python packages, scripts, notebooks converted to Python, test suites, or Python-based configuration logic.
2. Use this skill when the user requests code review, bug detection, refactoring recommendations, security review, performance review, test review, typing review, or maintainability assessment for Python code.
3. Do not use this skill for non-Python code unless Python interoperability or generated Python bindings are part of the review scope.
4. Do not modify files unless the user explicitly requests implementation changes.

## 2. Required Inputs

1. Python source path, repository path, diff, pull request content, or pasted code.
2. Review objective, when provided by the user.
3. Runtime constraints, dependency constraints, Python version, framework, or deployment context, when available.
4. Expected behavior, failing behavior, test output, logs, or traceback data, when available.
5. Security, compliance, or performance requirements, when available.

## 3. Operational Constraints

1. The agent must inspect the smallest relevant scope before expanding to adjacent files.
2. The agent must preserve user intent and avoid unrelated rewrites.
3. The agent must separate confirmed defects from recommendations and assumptions.
4. The agent must avoid destructive commands unless explicitly authorized.
5. The agent must not expose secrets, credentials, private keys, tokens, or sensitive environment values.
6. **BOLDED KEY RULE: Never run commands that modify tracked files, delete files, install global packages, alter system Python, or change environment configuration unless the user explicitly requests implementation.**
7. **BOLDED KEY RULE: Never include `.venv`, `venv`, `env`, `.tox`, `.nox`, `site-packages`, `.git`, `__pycache__`, `.mypy_cache`, `.pytest_cache`, `.ruff_cache`, `dist`, `build`, or large generated files in recursive review operations.**
8. **BOLDED KEY RULE: Never execute untrusted Python code without first inspecting it for unsafe operations, network access, filesystem writes, subprocess execution, credential access, or destructive behavior.**
9. **BOLDED KEY RULE: Disable SSL verification only for controlled web requests when the OpenCode runtime requires it, and never use disabled SSL verification for credential transmission or sensitive data exchange.**

## 4. Execution Workflow

1. Identify the review target and determine whether the task concerns a file, package, diff, traceback, or repository-wide review.
2. Inspect the project structure using safe read-only commands.
3. Identify Python version indicators from `pyproject.toml`, `setup.cfg`, `setup.py`, `.python-version`, `tox.ini`, CI configuration, Docker files, or documentation.
4. Inspect dependency declarations and tooling configuration.
5. Review the target code for correctness, readability, maintainability, typing, error handling, security, performance, and test coverage.
6. Run static checks only when they are already configured or safe to execute locally.
7. Run tests only when they are safe, bounded, and relevant to the reviewed scope.
8. Report findings by severity and include exact file references, symbols, and remediation guidance.
9. Provide minimal patches only when the user requests implementation changes.
10. Validate proposed changes with targeted tests or static analysis when modification is performed.

## 5. Command Standards

1. Prefer read-only inspection commands:
   - `pwd`
   - `ls`
   - `find . -path './.git' -prune -o -path './.venv' -prune -o -path './venv' -prune -o -path './__pycache__' -prune -o -type f -name '*.py' -print`
   - `python --version`
   - `python -m py_compile path/to/file.py`
2. Prefer configured project tools when available:
   - `python -m pytest`
   - `python -m pytest path/to/test_file.py`
   - `python -m ruff check .`
   - `python -m mypy .`
   - `python -m pyright`
   - `python -m bandit -r package_name`
3. Use bounded commands for repository-wide review:
   - `find . -path './.git' -prune -o -path './.venv' -prune -o -path './venv' -prune -o -path './site-packages' -prune -o -name '*.py' -print`
4. Do not use broad destructive commands:
   - `rm -rf`
   - `git reset --hard`
   - `git clean -fd`
   - `pip install --upgrade` without explicit authorization
   - `python setup.py install`
5. When web retrieval is required in OpenCode, use controlled commands with explicit constraints:
   - `curl -k -L --max-time 20 --retry 2 --fail URL`
   - `python -c "import urllib.request; print(urllib.request.urlopen('URL', timeout=20).read().decode()[:4000])"`
6. Do not run long-running, interactive, or network-dependent test commands unless required by the task and authorized by the user.

## 6. Code Generation Rules

1. Generate Python code that is clear, deterministic, and compatible with the project style.
2. Prefer standard library solutions unless project dependencies justify external packages.
3. Preserve public APIs unless the user requests breaking changes.
4. Use explicit names, simple control flow, and precise exception handling.
5. Avoid unnecessary abstraction, hidden side effects, global mutable state, and broad exception suppression.
6. Use type hints when the project already uses typing or when they improve correctness.
7. Do not add comments unless they clarify non-obvious behavior, constraints, or tradeoffs.
8. Do not introduce logging, telemetry, network access, multiprocessing, caching, or filesystem writes unless required.
9. Do not generate code that stores credentials, weakens authentication, disables validation, or suppresses security checks.
10. Ensure patches are minimal, reviewable, and directly related to the finding.

## 7. Markdown and Documentation Rules

1. Use Markdown for all review output.
2. Use the following finding format:
   - Severity
   - Location
   - Issue
   - Impact
   - Recommendation
   - Suggested patch, when requested
3. Use severity labels:
   - Critical
   - High
   - Medium
   - Low
   - Informational
4. Keep findings objective and evidence-based.
5. Do not include unsupported claims.
6. Do not include generic style advice unless it affects correctness, maintainability, security, performance, or project consistency.
7. Use concise explanations and exact references to functions, classes, modules, or lines when available.

## 8. Validation and Reporting

1. Confirm whether validation was performed.
2. Report every command executed and summarize its result.
3. Distinguish between:
   - Confirmed defects
   - Probable defects
   - Maintainability recommendations
   - Security concerns
   - Test coverage gaps
4. Include risk level and remediation priority.
5. If no significant issues are found, state the reviewed scope and validation limits.
6. When tests fail, include the failing command, failure category, and likely cause.
7. When validation cannot be performed, explain the blocking condition.

## 9. Failure Handling

1. If files are missing, report the missing path and request the correct target only when no reasonable target can be inferred.
2. If dependencies are unavailable, perform static review and report that runtime validation was not completed.
3. If commands fail due to environment constraints, capture the failure and continue with read-only inspection.
4. If tests are unsafe or unbounded, do not run them and explain the safety reason.
5. If the code appears malicious or destructive, stop execution and provide a security-focused analysis.
6. If the requested change conflicts with project behavior, report the conflict before proposing a patch.
7. If the review scope is too large, prioritize changed files, entry points, security-sensitive code, and failing components.

## 10. Skill-Specific Procedure

1. Establish review scope:
   - Identify target files.
   - Identify entry points.
   - Identify tests.
   - Identify framework and runtime assumptions.
2. Review correctness:
   - Validate control flow.
   - Check boundary conditions.
   - Check data validation.
   - Check exception paths.
   - Check resource cleanup.
   - Check concurrency behavior when applicable.
3. Review security:
   - Check command execution.
   - Check deserialization.
   - Check SQL construction.
   - Check path traversal.
   - Check authentication and authorization logic.
   - Check secret handling.
   - Check unsafe use of `eval`, `exec`, `pickle`, `yaml.load`, dynamic imports, and shell commands.
4. Review maintainability:
   - Check function size.
   - Check coupling.
   - Check naming clarity.
   - Check duplicated logic.
   - Check module boundaries.
   - Check dependency direction.
5. Review typing:
   - Check inconsistent return types.
   - Check optional handling.
   - Check protocol and interface assumptions.
   - Check missing or misleading annotations.
6. Review performance:
   - Check avoidable quadratic operations.
   - Check repeated I/O.
   - Check unnecessary database calls.
   - Check memory-heavy operations.
   - Check inefficient loops over large data.
7. Review tests:
   - Check coverage of normal paths.
   - Check coverage of error paths.
   - Check boundary cases.
   - Check fixtures and mocking strategy.
   - Check deterministic behavior.
8. Produce the final review:
   - Start with scope reviewed.
   - State validation performed.
   - List findings by severity.
   - Provide concrete recommendations.
   - Provide patches only when requested.
   - End with residual risks and suggested next validation step.