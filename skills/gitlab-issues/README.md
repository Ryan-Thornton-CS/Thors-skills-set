# GitLab Issues

An agent skill for filing, updating and tracking GitLab issues on GitLab.com or a self-managed instance. It works with [GitLab MCP](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server_tools/) or an authenticated [GitLab CLI](https://docs.gitlab.com/cli/).

## Install

```sh
npx skills add Ryan-Thornton-CS/Thors-skills-set --skill gitlab-issues
```

Connect your agent to GitLab or run `glab auth login` for the target host. The CLI examples use Bash. Some examples use `jq` for JSON.

## Try it

- “Draft a bug report for the SSO crash in team/web. Check for duplicates first.”
- “Show unassigned bugs in team/web and group them by milestone.”
- “Mark team/web#42 as blocked by team/api#17 and leave the existing labels intact.”

See the [skill](SKILL.md) for the workflow and [all four templates](references/templates.md) for bug reports, feature requests, tasks and simple issues.

## Source

Adapted from [github/awesome-copilot’s github-issues skill](https://github.com/github/awesome-copilot/tree/230ca89f0670b8a598e2f7509236498704e4830c/skills/github-issues). The templates are unchanged. The operations and examples use GitLab work items, issue boards and APIs. [MIT license](LICENSE).
