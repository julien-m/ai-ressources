# Approval database reference model

This generic PostgreSQL example illustrates how to structure and validate an operational database. It covers an approval case with a business timeline and optional external notifications. Use the [schema validation guide](database-validation-guide.md) to apply the method to your own model.

## Structure the model around ownership and business facts

| Table | Responsibility and ownership | Representative decision |
|---|---|---|
| `workspace` | Owns cases and notification subscriptions | Resolve authorized workspaces from the authenticated principal. |
| `approval_case` | Holds the current status and its parent workspace | Read the status directly. Keep distinct facts for the timeline. |
| `case_event` | Records a dated business fact for one case | Store the event in the same transaction as the state change it represents. A first-access event requires an observed access. |
| `notification_subscription` | Holds the workspace’s authorized event filters and delivery configuration | Check the workspace on creation and changes using server-derived scope. Store secrets separately. |
| `notification_delivery` | Holds one outbound delivery for an event and subscription | Distinguish the result of the delivery from the business outcome. Keep the body stable across attempts if replay of the same bytes is part of the contract. |
| `delivery_attempt` | Records the outcome of an individual attempt against a delivery | Retain attempt records for retry and diagnosis. Use the delivery identifier as the leading component of the attempt key when lookup and cleanup follow the parent. |

The primary ownership path of a fact is `workspace → approval_case → case_event`. A subscription has its own path to the workspace. A delivery joins both branches. The delivery command must prove the event and subscription belong to the same workspace. Two independent foreign keys establish the existence of the two parents. An application guard or a database constraint must establish agreement.

## Use lifecycle facts to derive read values

A delivery has a closed state set and one `terminal_at` timestamp. Set the timestamp for `delivered`, `failed` or `blocked`, and clear it if the same delivery is reopened for a permitted retry. A result date and a retention cutoff have different lifetimes. Compute the cutoff from the configured policy. The public success timestamp can be derived:

```sql
CASE WHEN state = 'delivered' THEN terminal_at END AS delivered_at
```

For cleanup, a query can bind the eligible cutoff and select `terminal_at <= $1` in bounded batches. An index with `terminal_at` as its leading column is a candidate when that query is selective. Verify planner behavior, deterministic batching and concurrent reopening on the intended engine. Keep business history available as long as the case is consultable. Purge terminal delivery history under its own policy without recreating a delivery for an event already published.

## Review a concrete path

1. **Approve a case.** Verify that an authorized actor changes the case and records the event atomically. Check that an actor from another workspace cannot write or read the case.
2. **Prepare the notification.** Verify there is at most one delivery for the approved event and subscription. Try a mismatched workspace with independently valid parents to exercise the ownership check.
3. **Record and retry a failed attempt.** Verify that the delivery remains eligible for retry as long as required. Check that reopening clears the terminal date and that an unrelated attempt cannot complete it.
4. **Read the timeline and purge expired delivery history.** Check the case lookup and cursor. Exercise timestamp rules using valid and invalid state combinations. Verify the cutoff query and confirm that deleting terminal delivery data leaves the case and its timeline intact.

Record the revision, engine, expected invariant, observed constraint or command result, and untested behavior for each step. This example is a reviewable design. Implementing its commands and running tests against a deployment are separate evidence.
