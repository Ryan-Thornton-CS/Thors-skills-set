# Thor's-skills-set

A collection of reusable agent skills. Each skill lives in its own folder under [skills/](skills/) and can be installed independently.

## Available skills

| Skill | What it does |
| --- | --- |
| [gitlab-issues](skills/gitlab-issues/) | Draft, file and triage GitLab issues. Manage labels, milestones, dependencies and child tasks with GitLab MCP or `glab`. |

## Install GitLab Issues

```sh
npx skills add Ryan-Thornton-CS/Thors-skills-set --skill gitlab-issues
```

Connect your agent to GitLab MCP or run `glab auth login` for your GitLab host. Then try asking your agent to do the following.

> Check team/web for an existing issue about SSO login crashes. If there's no match, draft a bug report for review.

[Read the workflow](skills/gitlab-issues/SKILL.md) · [Browse the four issue templates](skills/gitlab-issues/references/templates.md) · [View the skill license](skills/gitlab-issues/LICENSE)

## Browse the collection

```sh
npx skills add Ryan-Thornton-CS/Thors-skills-set --list
```

## Add a skill

Create `skills/<skill-name>/SKILL.md` with a matching `name` and a description of when to use it. Keep references, templates and applicable licenses in the skill folder. Add a row to the catalog above and check discovery with `npx skills add . --list`.
