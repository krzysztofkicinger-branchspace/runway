---
name: analyze-ticket
description: Analyses an existing Jira story, bug or epic for gaps before refinement or build - restates the goal, checks each acceptance criterion for testability, lists open questions, assumptions, edge cases, dependencies and risks, and gives a readiness verdict. Use when asked to analyse, review, sanity-check or find the gaps in a Jira ticket, or whether a ticket is ready to be built or refined. Read-only; does not edit the ticket and does not write code.
---

# Analyse a ticket

Produce one short analysis a team can read in two minutes. It goes in the chat; nothing is written to Jira
unless the user asks.

## 1. Read everything the ticket says

Use the connected Atlassian Jira tools (`getJiraIssue`, `listJiraIssueComments`, `searchJiraIssuesUsingJql`;
the prefix depends on how the connector is named).

- The issue: summary, description, acceptance criteria, type, status, labels, links, parent epic, attachments.
- Its comments with `listJiraIssueComments`: `getJiraIssue` embeds only a part of them. Later comments often
  change the scope; say so when they do.
- Linked issues and, for a story, the parent epic (summary and description only). Two or three siblings
  only if the ticket is unclear without them.

If the ticket cannot be read, say so and stop.

## 2. Write the analysis

Use these headings, in this order, and drop none (write "none found" instead):

1. **Goal**: who needs what and why, in two or three lines, in your own words.
2. **Acceptance criteria check**: a table, one row per criterion: the criterion quoted, `testable` yes/no, and
   what is missing to make it testable (a value, a state, an error case, an owner).
3. **Open questions**: the questions worth a person's time, most important first, each with why it matters
   and who probably knows (product, design, backend, support). No more than seven.
4. **Assumptions**: what you had to assume to read the ticket; each one that is risky is also a question.
5. **Edge cases and risks**: empty and maximum input, permissions, concurrency, failure of a dependency,
   data already in the system, anything that changes behaviour for existing users.
6. **Dependencies and out of scope**: other tickets, teams, releases it needs; what the ticket does not
   cover that a reader might expect.
7. **Verdict**: `ready`, `ready with questions` or `not ready`, with the one-line reason and the single
   next step.

## Style

- Short sentences. A list is better than a paragraph, a table only for the criteria.
- Every finding points at a quote or a field of the ticket. No finding without evidence.
- Do not invent product facts. If the ticket does not say, it is a question.
- Do not propose an implementation.
