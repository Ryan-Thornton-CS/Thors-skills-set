# Issue boards and progress

A GitLab project owns issues. A [project board](https://docs.gitlab.com/api/boards/) shows matching issues as cards. A [group board](https://docs.gitlab.com/api/group_boards/) can span projects. Use the [shared setup](../SKILL.md).

## Find a board and its lists

```bash
boards="projects/$project/boards"      # or groups/99/boards
api --paginate "$boards" | jq '.[] | {id,name}'
board="$boards/7"
api "$board"
api --paginate "$board/lists"
```

Match the name and owner, then inspect scope, milestone, iteration, labels, assignee and list definitions. Also check active UI filters. Open and Closed can be implicit. Use the issue’s project and IID to update a card.

## Move an issue to In Progress

For a label list, verify the destination label and the previous workflow label. For example, to move out of Ready while preserving unrelated labels, use the following.

```bash
api "$issue"
api "$issue" -X PUT -f add_labels='In Progress' -f remove_labels=Ready
api "$issue"
```

For a status list change the native Status in the work item editor. For an assignee or milestone list update that field instead. Check the board afterward. To remove a card, identify which field controls its presence and confirm the intended field change. Never delete the issue to hide a card.

## Manage project board lists

Only change board configuration when requested. Use the actual label ID to create a list and the returned list ID to move or remove it.

```bash
api "$board/lists" -X POST -F label_id=54
api "$board/lists/12" -X PUT -F position=1
api "$board/lists/12" -X DELETE
```

## Report progress

Reproduce the board scope using [issue search](search.md) across all pages, including closed work. For a board scoped only to the v2.0 milestone, use this example.

```bash
api --paginate "$issues?scope=all&state=all&milestone=v2.0" |
  jq -s 'add | unique_by(.id) | {total:length, closed:map(select(.state=="closed"))|length}'
```

Report closed/total, open blockers, owners and next steps with links. Count each issue once even if shown on multiple lists. For a requested written update, use the designated tracking issue or epic. Check access to all relevant projects before reporting totals.
