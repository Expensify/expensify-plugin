---
name: approval-queue
description: List the expense reports waiting for the user's approval in Expensify, with submitter, amount, and total, for questions like "what do I need to approve?"
---

# Approval Queue

Lists the expense reports that teammates have submitted and that are waiting for a decision.

## When to use

Use this skill when the user asks what is waiting for their approval, what is in their approval queue, or how many reports they still need to approve.

## Steps

1. **Get the user.** Call `GetCurrentUser` to get the user's email and accountID.

2. **Search the queue.** Call `Search` with `type: "expense-report"`, `shouldCalculateTotals: true`, and a filter `{"operator":"eq","left":"status","right":"outstanding"}`. The `outstanding` status means submitted reports awaiting approval. Do not tell the user you cannot see the queue: this search is the queue.

3. **Remove the user's own reports.** Reports the user submitted themselves also have the `outstanding` status. Drop a report when its submitter is the user's own email or accountID. Use `personalDetailsList` to map accountIDs to emails.

4. **Page through all results.** If the response says "Results are incomplete", call `Search` again with the `offset` it gives until no rows remain. Do not report a count from the first page alone.

5. **Answer.** Give the number of reports waiting and the combined total. Then list each report with its name, submitter, and amount. Amounts in the response are in cents, so divide by 100. Link to `search.searchURL`.

If no reports remain after step 3, say the queue is empty.
