# log.vaibhavgshete.com

My working notes: one card per project on the home page, with that project's logs inside.
Built with [Hugo](https://gohugo.io/) and published to GitHub Pages.

## Preview locally
```bash
docker compose up        # then open http://localhost:1313 (drafts are shown here)
docker compose down      # stop
```

## Add a project (a new card)
Create `content/<project>/_index.md` with `title`, `description` and `weight` (its place on the home page).

## Write a post
1. Create a folder inside the project: `content/<project>/log-N-<name>/` (for example `content/tts-from-scratch/log-3-...`)
2. Put the text in `index.md` and its pictures next to it.
3. Start with `draft: true` in the header. Drafts show in the local preview only.
4. Logs are ignored by git (see `.gitignore`), because this repo is public and anyone could read a draft here.
5. When it's approved: change to `draft: false`, run `git add -f content/<project>/log-N-<name>`, commit, and push to `main`. The GitHub Actions workflow (`.github/workflows/deploy.yml`) builds and publishes it.
