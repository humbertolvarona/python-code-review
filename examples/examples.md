# Complex Usage Examples for Python Code Review in OpenCode

This file provides advanced natural-language examples for using the `python-code-review` skill in OpenCode. Each example is written as a realistic instruction that a user can give to an OpenCode agent when requesting a Python code review.

## 1. Security Review for Authentication and Session Handling

Review the authentication module in `src/auth/` and focus on session creation, password verification, token expiration, refresh-token rotation, cookie configuration, and privilege escalation risks. Check whether the implementation correctly handles failed login attempts, account lockout behavior, session invalidation after password changes, and secure storage of secrets. Do not modify files. Return findings by severity with concrete remediation recommendations.

## 2. Production Readiness Review for a FastAPI Service

Review the FastAPI application under `app/` for production readiness. Inspect request validation, dependency injection, startup and shutdown handlers, exception handling, response models, logging, error disclosure, async database usage, and OpenAPI exposure. Pay special attention to endpoints that write to the database or call external services. Provide a risk-ranked report and identify any missing tests required before deployment.

## 3. Database Transaction and Concurrency Review

Review the repository layer in `src/repositories/` and service layer in `src/services/` for transaction safety and concurrency issues. Check whether database sessions are committed, rolled back, and closed correctly. Look for race conditions, lost updates, non-idempotent retry behavior, unsafe bulk operations, and inconsistent isolation assumptions. Include exact files, functions, and suggested test cases for each issue found.

## 4. Review of a Payment Processing Workflow

Review the payment workflow implemented in `src/payments/` with emphasis on correctness, idempotency, error handling, retry behavior, webhook verification, reconciliation, and failure recovery. Check whether duplicate webhook delivery, partial provider outages, currency precision, refund edge cases, and chargeback states are handled safely. Do not execute external API calls. Produce a severity-based review suitable for a release gate.

## 5. Static Review Before Running Untrusted Code

Before running any tests, inspect the Python files in this repository for unsafe operations. Look for subprocess execution, shell invocation, filesystem writes, credential reads, environment variable exfiltration, network calls, dynamic imports, `eval`, `exec`, pickle deserialization, unsafe YAML parsing, and destructive cleanup routines. Report whether it is safe to run the test suite, and explain any execution restrictions that should be applied.

## 6. Review of an Async Task Processing System

Review the Celery or background-task code in `workers/` and `tasks/`. Check task idempotency, retry configuration, timeout behavior, dead-letter handling, exception classification, serialization safety, distributed locking, database session lifecycle, and observability. Identify tasks that could duplicate side effects or silently drop failures. Recommend targeted tests and operational safeguards.

## 7. Type Safety and Public API Stability Review

Review the public Python interfaces in `src/public_api/` and check type safety, backward compatibility, return-type consistency, optional handling, overload correctness, protocol usage, and exception contracts. Identify changes that could break downstream users. Include recommendations that preserve public API compatibility and avoid unnecessary refactoring.

## 8. Performance Review for Data Processing Pipelines

Review the data pipeline code in `pipelines/` for performance and memory behavior. Look for unnecessary materialization of large datasets, repeated file reads, inefficient joins, unbounded list growth, nested loops over large collections, avoidable pandas copies, and non-streaming transformations. Provide complexity estimates where useful and suggest minimal changes that preserve current behavior.

## 9. Review of Machine Learning Training Code

Review the training code in `ml/` for reproducibility, data leakage, checkpoint safety, metric validity, configuration management, random seed handling, device placement, exception handling, and experiment artifact persistence. Check whether validation data can leak into training, whether metrics are computed on the correct split, and whether failed runs can corrupt checkpoints. Do not run long training jobs.

## 10. Review of Test Quality and Coverage Gaps

Review the test suite in `tests/` against the implementation in `src/`. Identify important behavior that is untested, tests that assert implementation details instead of behavior, brittle mocks, hidden ordering dependencies, flaky timing assumptions, and missing error-path coverage. Provide a prioritized list of tests to add, including what each test should verify.

## 11. Review of Error Handling and Observability

Review the application for error handling and observability issues. Inspect exception boundaries, logging calls, structured log fields, correlation IDs, retry logs, user-facing error messages, metrics emission, and alert-worthy failure paths. Identify places where errors are swallowed, sensitive information could be logged, or operational incidents would be difficult to diagnose.

## 12. Review of File Upload and Path Handling Logic

Review the file upload and path handling code in `src/files/` or related modules. Check for path traversal, unsafe filename handling, missing content-type validation, extension spoofing, oversized file handling, temporary-file cleanup, race conditions, symlink issues, and unsafe archive extraction. Include concrete exploit scenarios only at a defensive level and recommend safe validation patterns.

## 13. Review of Configuration and Secret Management

Review configuration loading across the project. Inspect `.env` handling, environment variable access, default values, debug flags, secret loading, configuration precedence, validation errors, and behavior across development, test, staging, and production. Identify any insecure defaults, accidental secret exposure, or configuration values that could cause production outages.

## 14. Review of Dependency and Supply-Chain Risk

Review the Python dependency configuration in `pyproject.toml`, `requirements*.txt`, lockfiles, Docker files, and CI files. Identify risky dependency ranges, unused dependencies, missing hashes where relevant, inconsistent package versions, unpinned runtime dependencies, test-only packages included in production, and packages that introduce unnecessary attack surface. Do not install or upgrade packages unless explicitly asked.

## 15. Review of Migration Scripts and Data Integrity

Review the migration scripts and schema-change code for data integrity risks. Check downgrade safety, irreversible operations, nullable-to-non-null transitions, default handling, backfill strategy, index creation, foreign key behavior, lock duration, and compatibility with rolling deployments. Identify migrations that could fail or block production traffic.

## 16. Review of CLI Tool Behavior and User Safety

Review the command-line interface under `cli/`. Check argument parsing, default behavior, destructive flags, confirmation prompts, exit codes, error messages, configuration discovery, file overwrite behavior, signal handling, and cross-platform path support. Identify commands that could surprise users or cause data loss.

## 17. Review of External API Client Robustness

Review the external API client code in `clients/`. Check timeout configuration, retry strategy, exponential backoff, rate-limit handling, authentication header handling, response validation, pagination, partial failures, schema drift, and safe logging. Identify calls that can hang indefinitely or produce inconsistent local state after remote failures.

## 18. Review of Authorization and Multi-Tenant Isolation

Review authorization checks across routes, services, repositories, and background jobs. Focus on tenant isolation, object-level permissions, admin-only actions, indirect access through IDs, cached authorization decisions, and background tasks that operate without user context. Identify any path where a user could access or modify another tenant's data.

## 19. Review of a Pull Request Diff for Regression Risk

Review only the changed Python files in the current Git diff and assess regression risk. Compare the modified behavior against nearby tests and existing call sites. Identify backward-incompatible changes, missing migrations, changed exception behavior, altered return types, incomplete test updates, and hidden dependency on execution order. Return a release-blocking summary first, followed by lower-priority recommendations.

## 20. Comprehensive Release-Gate Review

Perform a release-gate code review for the Python application. Prioritize correctness, security, data integrity, backward compatibility, test coverage, operational safety, and deployment risk. Inspect the main entry points, critical workflows, recent changes, and configured tests. Provide a final go/no-go recommendation, list all blocking issues, identify non-blocking follow-up work, and state exactly what validation was performed.
