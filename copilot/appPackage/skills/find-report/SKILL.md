---
name: find-report
description: Find an Expensify expense report by topic, event, or trip (for example "the Denver conference report") by searching the expenses inside it, then report its name, expense count, and total.
---

# Find a Report

Finds an expense report when the user describes it by topic instead of by exact name. Report names are not searchable on their own, but the expenses inside a report usually mention the topic in their merchant, description, or comments.

## When to use

Use this skill when the user asks about a report by event, place, project, or trip — for example "what's in the Denver conference report?" or "how much was the Q3 offsite report?"

## Steps

1. **Search the expenses for the topic.** Call `Search` with `type: "expense"`, `status: "all"`, and a filter `{"operator":"eq","left":"keyword","right":"<topic>"}`. Use the user's own word, such as `Denver`. Do not guess a report name.

2. **Collect the report IDs.** Each matching expense has a `reportID`. Group the expenses by `reportID` and ignore `reportID` 0, which means the expense is not on a report. If the response says "Results are incomplete", call `Search` again with the `offset` it gives until no rows remain.

3. **Read the report name.** Use the `report_<reportID>` entry in the response for the `reportName`. If it is missing, call `Search` with `type: "expense-report"` and a filter `{"operator":"eq","left":"reportID","right":"<reportID>"}`.

4. **Pick the report.** If one report holds most of the matching expenses, use it. If several reports match, list each one with its name, expense count, and total, and ask the user which one they mean. Do not choose by name alone.

5. **Answer.** Give the report name, the number of expenses, and the total. Amounts in the response are in cents, so divide by 100. Link to `search.searchURL`.

If the keyword search returns nothing, say so and ask for another term. Do not name a report that did not appear in a search result.
