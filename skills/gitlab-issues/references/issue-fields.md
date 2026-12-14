# Issue fields

Prefer native work item metadata so that values follow the item across views. Read the item and identify the exact field, type, allowed options and current value before writing. Use the [shared setup](../SKILL.md).

## Native fields

```bash
api "$issue" | jq '{due_date,weight,labels,milestone,assignees,time_stats}'
api "$issue" -X PUT -f due_date=2027-01-31 -F weight=3
api "$issue/time_estimate" -X POST -f duration=2h
```

Use ISO calendar dates, integer weight where supported, and durations for time estimates. Combine only requested compatible changes. For a start date use the work item’s Dates editor where available. Check whether the value is inherited or fixed. Never change a shared milestone date to simulate one issue’s start date.

## Custom fields and priority

1. Inspect the work item sidebar or the connected MCP work item schema. Group-defined [custom fields](https://docs.gitlab.com/user/work_items/custom_fields/) vary by tier, version and item type. Check the top-level group’s field configuration if needed.
2. For “set Priority to P1”, find the Priority field on this item and resolve P1 against its current options. Use `save_work_item` only if the tool exposes that field and its required identifiers. Otherwise select **Edit** beside Priority, choose P1 and save. Read the value back.
3. For multiple selections preserve existing choices unless replacing them. Supply numbers as numbers, text as text and dates only where supported. Clear a field using its editor’s clear action and verify. Do not create or redefine a group field for a single issue.
4. If the project uses scoped priority labels instead, apply the verified label with `api "$issue" -X PUT -f add_labels='priority::P1'`. Check for a displaced priority. Avoid duplicating the field as a label.

## Filter by field

Use the work item list’s custom field filters where available. Otherwise retrieve all candidates with [search](search.md), inspect each item’s exposed custom fields and match by field ID and option, range or missing value. Distinguish an unavailable field from an empty field. For label-based priority use `labels=priority%3A%3AP1`. Report coverage if the interface omits field values.
