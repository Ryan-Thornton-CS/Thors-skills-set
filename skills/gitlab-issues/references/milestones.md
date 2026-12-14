# Milestones

Use the [shared setup](../SKILL.md) and [project milestones API](https://docs.gitlab.com/api/milestones/). Resolve title and owner, then use the global milestone `id`. A milestone groups work. Use [dependencies](dependencies.md) for execution order.

```bash
ms="projects/$project/milestones"
api --paginate "$ms?include_ancestors=true"
api "$ms" -X POST -f title='v2.0' -f description='Second release' \
  -f start_date=2027-01-01 -f due_date=2027-01-31
mid=8
api "$ms/$mid"
api "$ms/$mid" -X PUT -f due_date=2027-02-05
api "$ms/$mid" -X PUT -f state_event=close
api "$ms/$mid" -X PUT -f state_event=activate
```

Use the owning group’s `groups/<group_id>/milestones` route for shared [group milestones](https://docs.gitlab.com/api/group_milestones/). Confirm wider scope before modifying one. Choose the requested action only.

## Membership

Include open and closed issues by default. For an inherited milestone, use the owning group route and filter by project ID if necessary.

```bash
api --paginate "$ms/$mid/issues"
api "$issue" -X PUT -F milestone_id="$mid"
api "$issue" -X PUT -F milestone_id=0    # remove assignment
```

Check `.milestone` on the issue afterward. To delete the milestone itself, first check affected work and explicit deletion intent, then use `api "$ms/$mid" -X DELETE`.
