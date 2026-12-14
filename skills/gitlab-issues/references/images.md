# Images in issues and comments

Review screenshots and logs for secrets or personal information before uploading. A confidential issue can contain a media URL with different access controls. Check project media authorization before sharing sensitive images.

## Upload to the target project

Use the [Markdown uploads API](https://docs.gitlab.com/api/project_markdown_uploads/) with the [shared setup](../SKILL.md) and a version of `glab api` supporting `--form`. Upload once and reuse the response.

```bash
upload=$(api "projects/$project/uploads" -X POST --form 'file=@sso-error.png') || exit 1
image=$(jq -er '.markdown' <<<"$upload") || exit 1
api "$issue/notes" -X POST -f body="$image"
```

For an issue description, insert the returned Markdown in Screenshots/Logs before submitting. On an existing issue preserve the rest of its description. Replace the alt text with a useful description of the failure. For another project use the source instance origin plus `full_path` and check viewer access.

## Other methods

- **Browser** — Drag a file into the issue or comment editor, review the preview and submit once. This also works on older CLI versions.
- **Versioned images** — For an existing repository asset, use the file’s raw URL pinned to a commit. Check access and rendering for intended viewers. Avoid creating a branch just for an attachment.
- **External hosting** — Use only approved public assets. Authenticated images may fail in email clients. Include the relevant observation in text.

## Capture a screenshot

With a configured Playwright page, capture the smallest relevant region after the error appears.

```javascript
await page.getByRole('alert').screenshot({ path: 'sso-error.png' })
```

Check the rendered note or issue and its link. If posting fails after upload, reuse the existing Markdown instead of uploading again.
