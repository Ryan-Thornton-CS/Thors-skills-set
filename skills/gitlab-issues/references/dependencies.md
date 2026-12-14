# Issue dependencies

Use the [issue links API](https://docs.gitlab.com/api/issue_links/) with the [shared setup](../SKILL.md). Read both endpoints and existing links before adding one. The current issue is the source. For “web#42 is blocked by api#17”, set `issue` to web#42 and use the numeric project ID of api as the target.

```bash
api --paginate "$issue/links"
api "$issue/links" -X POST -F target_project_id=456 -F target_issue_iid=17 \
  -f link_type=is_blocked_by
api --paginate "$issue/links" | jq '.[] | {issue_link_id,link_type,web_url,state}'
```

| Source relative to target | link_type |
|---|---|
| Must wait for target | `is_blocked_by` |
| Must finish before target | `blocks` |
| Related without ordering | `relates_to` |

One link creates both views. Do not add the reverse separately. To remove a verified link use its `issue_link_id` from the list.

```bash
link_id=73
api "$issue/links/$link_id"
api "$issue/links/$link_id" -X DELETE
```

Check access to both projects. Where blocking links are unavailable, explain the limitation and offer a textual dependency. A mention, a checklist like `- [ ] #17` and a [child task](sub-issues.md) each convey different information. None enforces a blocker.
