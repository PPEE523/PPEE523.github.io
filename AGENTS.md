# PPEE523.github.io

## Architecture and ownership

- Use the official al-folio Jekyll architecture. The starter version and theme pins are recorded in [docs/MAINTENANCE.md](docs/MAINTENANCE.md).
- Reuse theme gem layouts, includes, and assets. Keep styling scoped to `_sass/_site.scss` and put site-specific layouts in `_layouts/`.
- Keep the GitHub Pages site at `https://ppee523.github.io` with `baseurl: ""`. Preserve existing article permalinks or add a redirect when they change.
- Use Windows PowerShell and Docker Desktop for local checks. After changes, build in production mode and check the affected pages. See the maintenance guide for commands.

## Content and publication

- The owner is an Artificial Intelligence undergraduate. Use the handle PPEE523 until an approved public name is supplied.
- Verify personal details, authorship, roles, dates, links, venues, and results before adding them. The federated learning survey is submitted. The owner leads the Federated LoRA project and contributed to RepairMind.
- Only commit content suitable for a public repository, including source files, drafts, assets, and Git history. Keep private Obsidian notes, unpublished manuscripts, research plans, private experiment data, personal information, and credentials outside this repository.
- Review individual Obsidian exports and all their attachments. Keep the article body intact during migration and use `docs/POST_TEMPLATE.md` for new posts.
- Use feature branches for updates. The owner reviews and authorizes pushes or deployment. Preserve existing commits and user changes, and avoid force pushes on any branch.
