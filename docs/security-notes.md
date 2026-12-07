[← Back to README](../README.md)

# Security Notes


- Agents take outward-facing actions (email, publishing, deploy) only with explicit human approval.
- API keys, tokens or passwords are never written to any Markdown file; if needed,
  copy `.env.example` to `.env` and fill it in locally.
- Agents do not modify `knowledge/` files directly; they write their suggestions to the journal.
