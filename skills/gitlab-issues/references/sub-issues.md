# Child items and parent issues

Use [GitLab tasks](https://docs.gitlab.com/user/tasks/) to break an issue into independently assigned work. Use the Task [template](templates.md). Keep small checklist steps in the parent when they need no separate tracking.

## Inspect and create

Open the parent’s **Child items** section or inspect its hierarchy with `get_work_item`. Check existing children, confidentiality and allowed child types. In GitLab, choose **Add** in Child items to create a task or attach an existing item. For an epic, check that the group supports the intended child type.

With the [shared setup](../SKILL.md), create a task and capture its IID. Check that the response actually shows a task before linking.

```bash
child=$(api "$issues" -X POST -f issue_type=task \
  -f title='Test SSO redirect' -f description='## Objective
Verify the dashboard redirect after SSO.

## Checklist
- [ ] Cover a successful sign-in
- [ ] Cover a rejected session') || exit 1
child_iid=$(jq -er 'select(.issue_type=="task") | .iid' <<<"$child") || exit 1
api "$issue/notes" -X POST -f body="/add_child #$child_iid"
```

The [quick action](https://docs.gitlab.com/user/project/quick_actions/) runs on the parent. Use the full item URL for cross-project links where allowed. Check the hierarchy after the command, even if the note endpoint succeeded. If linking failed, return the existing task URL and retry only the link.

## Move, detach and reorder

- Read the child’s current Parent before reparenting. Edit Parent on the child or submit `/set_parent #42` on the child when supported.
- To detach, clear Parent or post `/remove_parent` on the child. Keep the child item.
- To reprioritize, use manual ordering in Child items and drag the task beside the requested sibling. Verify the order.
- For progress, count closed and total visible children and report outstanding work. Check all pages and note any visibility limits.
