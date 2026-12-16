# Notes are markdown files named by their Slug

Each Note is stored as `<slug>.md` with YAML frontmatter (title, tags, created, updated) in the Notes Directory, and its Slug is derived from its Title. We chose this so notes stay readable and editable in any editor and map one-to-one onto `note://{slug}` resources. The cost: Slugs must be unique, a rename moves the file and breaks old `note://` references, and listing or searching means reading files rather than querying a database.

## Considered Options

- **One `notes.json` file**: less code, but not pleasant to read or edit by hand.
- **SQLite**: fast queries, but opaque to the user and to their editor.
- **Opaque IDs (e.g. `n_8f3a`)**: allow duplicate titles and stable references, but make URIs and filenames unreadable.
