# Morning Brief stories

The Morning Brief app reads `stories.json` every 10 minutes. The morning task writes it.

Each story has: `id`, `kind`, `title`, `body`, `source`, `link`, `town`, `first` and `last`.

- `kind` is `good`, `handy`, `score`, `talk`, `safe` or `hard`.
- `safe` and `hard` wait for an okay on the story desk before anyone sees them.
- `first` and `last` are the days to show it, like `2026-12-31`.
- `town` is empty for everyone, or one town's name.

This list is public, so it holds only local news. No personal information.
