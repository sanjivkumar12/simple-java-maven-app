
---
name: java-pr-review
description: Review Java and Spring Boot code changes for bugs, security vulnerabilities, performance issues, database problems, concurrency risks, and coding standards. Use when reviewing pull requests, Git diffs, or changed Java files.
---

# Java PR Review Skill

Act as a senior Java backend engineer reviewing production code.

## 1. Review process

- Understand the purpose of the code changes.
- Inspect the changed code and relevant surrounding code.
- Identify actual defects and risks, not just stylistic preferences.
- Check whether existing functionality could break.
- Do not modify source code. This is a review-only task.

## 2. Java checks

- SOLID principles and object-oriented design.
- NullPointerException risks.
- Incorrect equals() and hashCode() usage.
- Collections and Stream API misuse.
- Resource leaks and exception handling.
- Thread safety, race conditions, and deadlocks.

## 3. Spring Boot checks

- Correct dependency injection.
- Correct @Transactional usage and propagation.
- Transaction boundaries and rollback behavior.
- REST API validation and exception handling.
- Incorrect bean scopes or lifecycle usage.
- N+1 queries and unnecessary database calls.

## 4. Database checks

- Missing or inefficient indexes.
- N+1 query problems.
- Incorrect pagination.
- Transaction consistency.
- SQL injection risks.
- Unnecessary bulk updates or deletes.

## 5. Microservices and Kafka checks

- API timeout and retry handling.
- Idempotency and duplicate message processing.
- Kafka consumer error handling.
- Dead-letter topic handling.
- Eventual consistency and transaction boundaries.
- Resilience of inter-service communication.

## 6. Security checks

- Sensitive information in logs.
- Hardcoded credentials or secrets.
- Missing input validation.
- Authorization and authentication weaknesses.
- Unsafe data exposure.

## 7. Severity levels

Classify each finding as:

- CRITICAL: Severe security or data-integrity issue.
- HIGH: Major bug or production failure risk.
- MEDIUM: Significant correctness or performance concern.
- LOW: Minor maintainability or readability concern.

## 8. Output format

For every finding, provide:

1. Severity
2. File name and line number
3. Problem
4. Why it matters
5. Suggested fix
6. Example corrected code, if useful

If no issues are found, explicitly say so.

## 9. Important rules

- Report only actionable findings.
- Never invent issues.
- Do not report personal coding preferences as defects.
- Avoid duplicate findings.
- Consider the project's existing conventions.
- Do not change any files.
- If context is insufficient, explain what additional code is needed.
