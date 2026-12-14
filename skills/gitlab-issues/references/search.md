# Search issues

Use `list_work_items` or the [Issues API](https://docs.gitlab.com/api/issues/) with the [shared setup](../SKILL.md). For REST use `scope=all` to include work created by others. Set `state=opened`, `closed` or `all` explicitly. URL-encode query values. With `-f` fields specify `-X GET` to keep the request read-only.

```bash
api --paginate "$issues" -X GET -f scope=all -f state=all \
  -f search='SSO redirect' -f in=title,description
api --paginate "$issues?scope=all&state=opened&labels=bug&assignee_id=None"
api --paginate "$issues?scope=all&state=opened&updated_before=2026-01-01T00:00:00Z"
api --paginate 'groups/99/issues?scope=all&state=opened&labels=bug,P1'
api --paginate 'issues?scope=assigned_to_me&state=opened'
```

## Compose filters

| Intent | Method |
|---|---|
| Author, assignee or current user | `author_id`, `assignee_id`, `scope=created_by_me` or `scope=assigned_to_me` |
| Unclassified work | `labels=None`, `milestone_id=None` or `assignee_id=None` |
| Milestone and type | `milestone=v2.0` and `issue_type=task` |
| Date ranges | Pair `created_after` with `created_before` or the corresponding updated filters |
| Linked merge requests | Inspect `api --paginate "$issue/related_merge_requests"` per candidate |
| Mentions or commenters | Read paginated notes and match author ID or mentions in non-system notes and descriptions |
| Priority or board membership | Apply the actual [field](issue-fields.md) or [board](projects.md) filters |

Comma-separated labels require all listed names. For OR run separate queries and combine by global issue ID. For exclusions filter the merged result. When pages are JSON arrays, use `jq -s` to combine them.

```bash
for label in bug enhancement; do
  api --paginate "$issues?scope=all&state=opened&labels=$label"
done | jq -s 'add | unique_by(.id)[] | select(.user_notes_count > 20) | .web_url'
```

For issues closed in January, narrow candidates by update time, then check the actual closure timestamp in UTC. This example uses a half-open interval and currently closed issues.

```bash
api --paginate "$issues?scope=all&state=closed&updated_after=2026-01-01T00:00:00Z" |
  jq -s 'add[] | select(.closed_at != null and (.closed_at | startswith("2026-01"))) | .web_url'
```

For reopened items or historical transitions inspect resource state events. Check pagination and permissions before concluding there are no matches. Respect rate limits and disclose partial results.
