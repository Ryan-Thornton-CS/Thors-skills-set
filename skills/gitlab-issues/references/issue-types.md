# Work item types

Use [GitLab MCP](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server_tools/) `get_work_item_types` on the target namespace. Inspect enabled types, their IDs and supported fields. Read the current type with `get_work_item` or `api "$issue" | jq '.issue_type'` using the [shared setup](../SKILL.md).

| Intent | Preferred representation |
|---|---|
| Bug or feature | Matching configured type, else Issue with existing bug or enhancement label |
| Standalone chore | Task where the project uses tasks, otherwise Issue |
| Child of an issue | [Task attached to parent](sub-issues.md) |
| Operational incident | Incident when explicitly requested |
| Larger initiative | Epic where enabled and appropriate |

For configured types use `save_work_item` with the discovered type identifier when its schema supports it. Otherwise choose the type in the work item editor. For an existing item, check conversion eligibility, parent links and incompatible fields before using **Change type**. Verify the result and retain the description and assignments.

The [Issues API](https://docs.gitlab.com/api/issues/) accepts `issue_type` values `issue`, `incident`, `test_case` and `task` at creation where supported. The update endpoint has a narrower set. For example, to convert an eligible incident back to an ordinary issue when requested, use the following.

```bash
api "$issue" -X PUT -f issue_type=issue
```

Do not send arbitrary type names such as `Bug` through REST or clear a type with null. Use the ordinary Issue type to return to the default when compatible. Avoid redundant category labels and title prefixes.
