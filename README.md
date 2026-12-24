<div align="center">
  <img src="https://nocost-dev.vercel.app/logo.png" alt="NoCost.dev" width="80">
  <h1>NoCost Tools Database</h1>
  <p>The open-source directory of free developer tools, APIs, and services.</p>
  <p><a href="https://nocost-dev.vercel.app"><strong>Browse the directory »</strong></a></p>
  <p>
    <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License"></a>
    <img src="https://img.shields.io/badge/tools-1960-blue" alt="1960 tools">
    <img src="https://img.shields.io/badge/categories-34-purple" alt="34 categories">
  </p>
</div>

A community-maintained database of **1,960 free developer tools** across **34 categories**. Every tool listed has a genuine free tier - no trials, no credit card required.

**Why contribute?** Your PR helps developers discover tools that save them time and money.

## Quick start

```bash
git clone https://github.com/YOUR_USERNAME/NoCost.git
cd NoCost
node scripts/search.js "tool-name"
node scripts/validate.js
```

Then edit `tools.json`, commit, and open a pull request.

## Data format

```json
{
  "name": "Supabase",
  "description": "Open source Firebase alternative with PostgreSQL, auth, storage, and realtime subscriptions",
  "url": "https://supabase.com",
  "category": "Database"
}
```

Required fields: `name`, `description`, `url`, `category`.

## Ways to contribute

- **Add a tool** - know a great free tool that's missing? Open a PR (tool additions are PR-only).
- **Fix a description** - make it clearer or fix a typo.
- **Remove a tool** - if a tool dropped its free tier or shut down.
- **Report an issue** - found something inaccurate? Open an issue.

[Full contribution guide →](CONTRIBUTING.md)

## Commands

```bash
node scripts/search.js "keyword"         # Search for tools
node scripts/validate.js                  # Validate tools.json
node scripts/remove.js --dry-run "name"   # Preview removal
node scripts/remove.js "name"             # Remove a tool
```

## License

MIT - see [LICENSE](LICENSE).
