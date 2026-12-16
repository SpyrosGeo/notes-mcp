# Notes

A personal notes store that an AI client reads and edits through MCP. This project exists to learn how MCP servers work.

## Language

**Note**:
A titled piece of markdown text with **Tags** and created/updated timestamps, kept in the **Notes Directory**.
_Avoid_: Memo, entry, document

**Title**:
The human-readable name of a **Note**, from which its **Slug** is derived.
_Avoid_: Name, heading

**Slug**:
The unique identifier of a **Note**, derived from its **Title** (e.g. "Groceries List" → `groceries-list`); it changes only when the **Note** is renamed.
_Avoid_: ID, key, filename

**Tag**:
A short label attached to a **Note** to group it with related **Notes**.
_Avoid_: Category, label, folder

**Notes Directory**:
The single place where all **Notes** live; each **Note** is one markdown file in it.
_Avoid_: Vault, store, database
