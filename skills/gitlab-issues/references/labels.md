# Labels

Use the [shared setup](../SKILL.md) and [project labels API](https://docs.gitlab.com/api/labels/). Check inherited labels too. The issue endpoint can create missing labels automatically. Verify names before assigning them.

```bash
labels="projects/$project/labels"
api --paginate "$labels" | jq -s 'add | sort_by(.name)[] | {id,name,color,description,is_project_label}'
api --paginate "$labels?search=triage"
api "$issue" | jq '.labels'
```

## Manage definitions

Check for a matching name first. Create only if absent. For an existing definition update only the requested properties. For project-only editing use `include_ancestor_groups=false` when listing and check ownership. An inherited group label affects other projects.

```bash
api "$labels" -X POST -f name=needs-triage -f color='#FBCA04' \
  -f description='Awaiting maintainer review'
label_id=54
api "$labels/$label_id" -X PUT -f new_name=triage
api "$labels/$label_id" -X PUT -f color='#D93F0B'
```

For copying labels, list source and destination, compare exact names, then POST missing definitions with their source name, color and description. Skip conflicts unless asked to overwrite. Re-query destination IDs.

Deleting a project label removes it across issues and merge requests. Only on explicit request after checking scope, run `api "$labels/$label_id" -X DELETE`.

## Change one issue

Choose one operation. Scoped labels like `priority::high` can displace another label with the same scope. Verify the final set.

```bash
api "$issue" -X PUT -f add_labels='bug,triage'
api "$issue" -X PUT -f remove_labels=triage
api "$issue" -X PUT -f labels='bug,high-priority'    # replace all
api "$issue" -X PUT -f labels=''                     # clear all
```
