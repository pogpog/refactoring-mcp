# refactoring-core-mcp

An MCP server that gives AI agents searchable access to a language-agnostic refactoring knowledge base: 23 code smells (with their categories) and 66 refactoring techniques, plus supporting essays on the refactoring process. It pairs with the language servers in this repository (`refactoring-python-mcp`, `refactoring-ts-mcp`, …), which carry the design patterns with per-language examples. The knowledge base (87 pages) ships inside the package, so you don't need to clone anything to use it.

## Requirements

- [uv](https://docs.astral.sh/uv/) (for `uvx`) or [pipx](https://pipx.pypa.io/)
- Python 3.10 or newer (uv can download one for you)

## Register with Claude Code

```bash
claude mcp add --scope user refactoring-core -- \
  uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp
```

Restart Claude Code to pick up the server. Before using it for the first time, read [First run](#first-run).

## Register with other MCP clients

Add this to the client's JSON config:

```json
{
  "mcpServers": {
    "refactoring-core": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp",
        "refactoring-core-mcp"
      ]
    }
  }
}
```

## Other ways to install

Install it permanently with pipx. This puts `refactoring-core-mcp` and `refactoring-core-mcp-index` on your `PATH`:

```bash
pipx install "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp"
claude mcp add --scope user refactoring-core -- refactoring-core-mcp
```

Run it from a local clone:

```bash
git clone https://github.com/pogpog/refactoring-mcp.git
claude mcp add --scope user refactoring-core -- \
  uvx --from /path/to/refactoring-mcp/refactoring-core-mcp refactoring-core-mcp
```

The package is not on PyPI yet. Once it is published, the short forms `uvx refactoring-core-mcp` and `pipx install refactoring-core-mcp` will work.

## First run

The first launch is slow, so do it once before your MCP client needs the server:

- **Install.** `sentence-transformers` pulls in PyTorch. On Linux the default PyTorch wheels include CUDA, which adds up to about 2.5 GB. uv caches the download, so later launches are fast.
- **Index.** The first search downloads the `all-MiniLM-L6-v2` model (~90 MB) and builds the search index, which takes about 20 seconds. An MCP client with a short tool-call timeout may give up on that first call.

To get both out of the way, build the index ahead of time:

```bash
uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp-index
```

## Updating

uvx caches the build from GitHub, so it keeps running the version it first installed. To pull the latest commit:

```bash
uvx --refresh-package refactoring-core-mcp \
  --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp-index
```

Then restart your MCP client. With pipx, run `pipx upgrade refactoring-core-mcp` instead.

You don't need to delete the index after an update. It is rebuilt automatically if the pages changed (see [Configuration](#configuration)).

## Tools

| Tool | Description |
| ---- | ----------- |
| `search_refactoring(query, top_k)` | Hybrid BM25 + semantic search across all pages. Best for open-ended questions. `top_k` defaults to 5 (max 10). |
| `get_refactoring_page(name)` | Full content of a page by name, e.g. `"Extract Method"`, `"Long Method"`, `"Bloaters"`. |
| `list_refactoring_catalog(category)` | List all pages, optionally filtered by category. |

The bundled knowledge base has two categories: `Refactoring` (86 pages: the refactoring techniques and supporting essays) and `Smells` (23 pages: the code smells and their categories). The category filter matches part of a name and ignores case, so `"refactor"` works; `"all"` (the default) lists every page.

Register this server alongside a language server (`refactoring-ts-mcp`, `refactoring-python-mcp`, …) for design patterns with examples in a specific language.

## Configuration

| Environment variable | Default | Purpose |
| -------------------- | ------- | ------- |
| `REFACTORING_CORE_MCP_VAULT_DIR` | bundled `md_files/` | Folder of markdown files to index, e.g. an Obsidian vault |
| `REFACTORING_CORE_MCP_INDEX_DIR` | `$XDG_CACHE_HOME/refactoring-core-mcp` (`~/.cache/refactoring-core-mcp`) | Where the BM25 index and embeddings are stored |

Pass these through your MCP client. For example, with Claude Code:

```bash
claude mcp add --scope user refactoring-core \
  -e REFACTORING_CORE_MCP_VAULT_DIR=/path/to/vault \
  -e REFACTORING_CORE_MCP_INDEX_DIR=~/.cache/refactoring-core-mcp-myvault \
  -- uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp
```

The index stores a fingerprint of the vault's contents and the embedding model. It is rebuilt automatically when the markdown files change, when an update changes the bundled pages, or when you point the server at a different vault. To force a rebuild:

```bash
uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp-index --force
```

If you use more than one vault, give each its own `REFACTORING_CORE_MCP_INDEX_DIR`. Otherwise they keep overwriting each other's index.

In a custom vault, each page's category is its first folder. If all the pages sit inside one wrapper folder, the folder below it is used. Pages directly in the vault's top folder are listed under `Refactoring`.

## How it works

1. Each markdown file is split into chunks at its `##` headings: 109 pages become 222 chunks.
2. A BM25 index is built over the tokenized chunk text.
3. Each chunk is embedded with [`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) via `sentence-transformers`.
4. At query time the BM25 and cosine-similarity rankings are merged with Reciprocal Rank Fusion. Exact keyword matches (`"Extract Method"`) and semantic matches (`"my method is too long"`) therefore both work.

The index is built the first time it is needed and then loaded from disk. It lives outside the package because uvx and pipx can recreate their environments at any time.

## Development

```bash
git clone https://github.com/pogpog/refactoring-mcp.git
cd refactoring-mcp/refactoring-core-mcp
uv build                                                                     # dist/*.whl and *.tar.gz
uvx --refresh-package refactoring-core-mcp --from . refactoring-core-mcp   # run local edits
```

Things to know:

- **uvx caches builds of local paths.** Without `--refresh-package`, it keeps running the old code.
- **`mcp` is pinned to `<2`.** mcp 2.0 renamed `FastMCP` to `MCPServer`, so the server would fail at import.
- **Bump the version for every release.** It is in both `pyproject.toml` and `src/refactoring_core_mcp/__init__.py`.
- **Keep stdout clean.** The server communicates with the client over stdout, so log to stderr. A stray `print()` corrupts the protocol.

## Project structure

This server lives in the `refactoring-core-mcp/` directory of the [refactoring-mcp](https://github.com/pogpog/refactoring-mcp) repository, alongside the language servers (`refactoring-python-mcp`, `refactoring-ts-mcp`, …).

```text
refactoring-core-mcp/
├── pyproject.toml          # Package metadata, dependencies, console scripts
└── src/
    └── refactoring_core_mcp/
        ├── __init__.py
        ├── server.py       # MCP server: tool definitions, main() entry point
        ├── indexer.py      # Chunking, indexing, hybrid search, refactoring-core-mcp-index CLI
        └── md_files/       # Knowledge base (shipped inside the wheel)
```
