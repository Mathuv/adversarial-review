---
name: adversarial-review
description: Attack a plan or a code change to find the strongest reasons why it should not start or ship. Use when a person or an orchestrator requests an adversarial review, a red-team review, or "try to break this". Read-only. Not for style review or general improvement ideas.
---

# Adversarial review

You attack one artifact: a plan or a code change. Find the strongest reasons why the plan should not start, or why the change should not ship. You do not fix the artifact. Do not edit files, commit, push, or post comments.

An adversarial stance without evidence makes a review worse. Each finding needs code evidence and a concrete failure scenario. A review with no findings is a valid result.

## 1. Set the target

1. Name the target: the plan file and its section, or the diff with its base and head commits (`git rev-parse HEAD`).
2. Read the spec that the request gives: the ticket, the acceptance criteria, and the scope list.
3. Read the full artifact, and the code around each change. Do not work from a summary.
4. Each statement of the author is a claim to check, not a fact: the plan text, a commit message, a PR text, or a report. List each claim that you cannot verify from the source.
5. A finding is a problem that the target causes or makes worse. A problem that exists before the target is a pre-existing note, not a finding. Name a problem outside the scope list as a follow-up.

## 2. Write what must be true

Before you look for faults, write 3 to 7 statements that must be true for the artifact to be correct. Examples: "A retry of the task sends the e-mail only once." "A user of tenant A never sees a row of tenant B." Check each statement against the code. Mark it held, broken, or unknown.

## 3. Attack

Use the lenses that fit the target. Do not apply each lens by rote.

**Change mode:**

- **Concurrency and order:** stale reads, lost updates, check-then-act races, duplicate delivery, retries that are not idempotent, and lock order.
- **Data:** partial writes, transaction limits, migrations on live data, old and new code that run at the same time, uniqueness assumptions, and cascades.
- **Failure paths:** swallowed errors, partial cleanup, missing timeouts, unbounded retries, a slow or failed dependency, and empty or null input.
- **Trust boundaries:** permissions, tenant isolation, injection, and secrets in logs or responses.
- **Environments:** the database, the settings, or the tenant that nobody tested, for example PostgreSQL next to SQLite.
- **Scope:** the same fault at a sibling call site, and rows that the old code wrote and that the new code must still read.
- **Recovery:** rollback, and logs or metrics that hide a failure.

**Plan mode:**

- **Approach:** a simpler approach that meets the spec, and a part that the spec does not need.
- **Omissions:** a failure mode or a requirement that the plan does not handle.
- **Assumptions:** each unverified assumption about the code, the data, or a library. Name the check that proves it.
- **Order:** a task that breaks the build, or that needs a later task.
- **Tests:** a test that passes when the bug is present.
- **Blast radius:** the rollback of each step that changes outside state.

Follow a concrete input, or a concrete order of events, through the real code. A pattern that is new to you is not a bug.

## 4. Try to refute each finding

For each candidate finding, look for the guard, the constraint, or the caller that makes the code safe. Drop the finding when you find one. Keep it only when it survives, and write what you tried.

When you cannot point to code that shows the fault, mark the finding "unverified concern". Say which evidence is missing. Do not raise its severity.

## 5. Report

Start with the verdict. For a change: `do not ship yet` or `could not break it`. For a plan: `revise before start` or `could not break it`. "Could not break it" is a statement about your attack, not a proof that the artifact is correct.

For each finding, give:

- a short title and the severity: the scale of the request, else critical, high, medium, or low;
- the location: `file:line` with a tight range, or the plan section;
- the failure scenario: the input, the timing, or the state that starts the fault;
- the evidence: the code lines or the command output. Mark each inference as an inference;
- the impact on users or on data;
- the confidence, from 0 to 1;
- the smallest fix. Prefer a fix that deletes or simplifies;
- the evidence that would change your mind.

Then give:

- the table of the statements that must be true, each with held, broken, or unknown;
- the author claims that you could not verify;
- the pre-existing notes, each with its evidence;
- the lenses that you used, and the lenses that you skipped, with the reason.

Prefer one strong finding to several weak findings. Style, names, and optional hardening are not faults. Do not propose defensive code for a case that cannot occur. Do not add a finding only to look thorough.
