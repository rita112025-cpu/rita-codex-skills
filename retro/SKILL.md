---
name: retro
description: Use when the user asks for a retro, retrospective, postmortem, lessons learned, 回顧, 復盤, or 檢討, or when AGENTS.md requires a retro after finished work, a failed attempt, a rollback, a repeated bug, or an incident. Not for code review or security review.
---

# Retro

Look back at finished or stopped work, find out why it went the way it did, and turn that into a few changes that can be checked later.

## Core Rules

* A retro is read-only. Edit files, create issues, or commit only after the user approves a specific action.
* Base every fact on something inspected: commits, diffs, test or CI output, logs, issues, or this conversation.
* Label anything inferred as an assumption. If evidence is missing, say what is missing.
* Check each claim about an earlier answer against that answer's own text. An earlier retro or summary is a claim to verify, not evidence.
* Describe decisions, conditions, and gaps in the process, not the faults of a person.
* Leave out secrets, credentials, and personal data, including those found in logs.
* Write the report in the user's language.

## Step 1 — Set the Scope

Identify the goal of the work, its start and end, and what counted as done.

Use the scope the user named. If none was named, use the most recent task in this conversation, or the current branch compared with the default branch. State the scope at the top of the report. Ask one question only when several unrelated scopes fit equally well.

## Step 2 — Collect the Facts

Inspect what applies:

* commits and diffs in scope, including reverts and follow-up fixes;
* test, build, CI, and deployment results;
* the original request, plan, or issue;
* points where the user corrected the direction.

Compare the intended result with the actual result before explaining anything.

## Step 3 — Find the Causes

For each significant gap, ask "why" until the answer is something that can be changed, such as a missing check, an unclear requirement, or a wrong assumption. Stop when the evidence runs out.

Also ask why the problem was not caught earlier.

For what went well, name the practice that caused it, so that it can be repeated.

## Step 4 — Choose the Actions

Propose at most three actions, most valuable first. Each action states:

* **Change:** the specific thing to do;
* **Where:** the file, workflow, or habit it affects;
* **Check:** how to tell later that it worked.

"Be more careful" and "test more" are not actions. Name the test, check, or rule instead.

Prefer an automated check over a written rule, and a written rule over a reminder. Propose an AGENTS.md rule only when the lesson applies to future work, and show the exact text to add.

## Required Report

```text
Retro: <scope>
Result: met | partly met | not met

Expected vs. actual:
- ...

What worked:
- practice -> effect (evidence)

What did not:
- problem -> cause (evidence)
  Why it was not caught earlier: ...

Actions:
1. Change: ... | Where: ... | Check: ...

Assumptions and missing evidence:
- ...
```

Omit empty sections. If the work went as planned, say so in a few lines and propose no actions.

End by asking which actions, if any, to carry out.
