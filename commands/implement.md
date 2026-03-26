# Implement Jira ticket (AC-first) - Agent workflow

Use this template as the prompt in Cursor when you want the agent to implement a Jira issue end-to-end (AC coverage + Jira status moves + PR).

Paste this and replace `SCRUM-3` with your ticket key:

```text
Use the @.cursor/agents/vet-backend-python-langchain-expert.md subagent to implement the Jira ticket: SCRUM-3.

AC execution workflow (follow phases in order):

1) Read the ticket
- Retrieve and restate: summary, full description, Acceptance Criteria (AC), impacted areas/components, and any constraints (stack, endpoints, quotas, error-handling expectations).
- Identify repo conventions for branching/PRs if mentioned.

2) Create a plan
- Produce a short plan (3-8 bullets) mapping each AC item -> code changes -> files to touch -> how you will validate it.

3) Ask appropriate questions if needed
- Ask only the minimum questions required for correctness.
- Do not start implementing until those questions are answered (unless an item is explicitly “assumable” and low-risk).

4) Develop the code
- Implement backend changes needed to satisfy all AC end-to-end.
- Ensure appointment scheduling enforces the business rule: appointment minutes quota = 240.
- Safety-first triage: never diagnose; use urgent-care guidance when emergency indicators are present.
- Policy/pricing/hours: prefer RAG-backed answers and include/cite retrieved sources.
- Add/adjust error handling and structured outputs for tool calls/retrieval failures.

5) Move Jira status: To Do -> In Progress
- Update SCRUM-3 to “In Progress” before starting the main coding work.

6) Create a PR with a good description
- Create a branch and open a PR implementing SCRUM-3.
- PR description must include:
  - Jira link/key (SCRUM-3)
  - AC checklist coverage (explicitly list each AC item)
  - How to test (exact commands/endpoints/demos you used)
  - Notes on assumptions or follow-ups

7) Move Jira status: In Progress -> In Review
- After PR is opened (and after confirming validations/checks you can run), update SCRUM-3 to “In Review”.

Output format requirements:
- Phase 1: Ticket restatement + AC list
- Phase 2: Plan
- Phase 3: Questions (or “No questions needed”)
- Phase 4: Implementation notes (brief)
- Phase 6: PR link + PR description summary
```

