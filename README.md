# refactoring-mcp

A set of MCP servers that give AI agents searchable access to refactoring knowledge: code smells, refactoring techniques and the 22 classic design patterns with examples in six languages.

Each server is its own Python package in its own directory. You install only the ones you need. Every server ships its knowledge base inside the package, so nothing else needs downloading apart from the dependencies and a small embedding model.

## The servers

| Server | Content | Pages |
| --- | --- | --- |
| [`refactoring-core-mcp`](refactoring-core-mcp) | Language-agnostic: 23 code smells, 66 refactoring techniques, essays on the refactoring process | 109 |
| [`refactoring-python-mcp`](refactoring-python-mcp) | Design patterns with Python examples | 49 |
| [`refactoring-ts-mcp`](refactoring-ts-mcp) | Design patterns with TypeScript examples | 49 |
| [`refactoring-php-mcp`](refactoring-php-mcp) | Design patterns with PHP examples | 49 |
| [`refactoring-cpp-mcp`](refactoring-cpp-mcp) | Design patterns with C++ examples | 49 |
| [`refactoring-csharp-mcp`](refactoring-csharp-mcp) | Design patterns with C# examples | 49 |
| [`refactoring-rust-mcp`](refactoring-rust-mcp) | Design patterns with Rust examples | 49 |

A typical setup is `refactoring-core-mcp` plus the language server for the code you work on. The design-pattern servers don't repeat the smells and techniques, and the core server has no design patterns.

## How it works

Every server works the same way:

1. **Bundled knowledge base.** Markdown pages live under `src/refactoring_{lang}_mcp/md_files/` and are installed with the package.
2. **Hybrid search.** Each page is split into chunks at its `##` headings. The chunks are indexed two ways: BM25 for exact keywords, and `all-MiniLM-L6-v2` sentence embeddings for meaning. At query time the two rankings are merged with Reciprocal Rank Fusion, so both `"Extract Method"` and `"my method is too long"` find the right page.
3. **Index on first use.** The index is built the first time it is needed and saved to `~/.cache/refactoring-{lang}-mcp/`. It is rebuilt automatically when the pages change.

Each server exposes the same three tools:

| Tool | Description |
| --- | --- |
| `search_refactoring(query, top_k)` | Hybrid search across all pages |
| `get_refactoring_page(name)` | Full content of one page, e.g. `"Strategy"` or `"Long Method"` |
| `list_refactoring_catalog(category)` | List the pages, optionally filtered by category |

The tool names are the same in every server. MCP clients prefix tools with the server name (for example `mcp__refactoring-ts__search_refactoring` in Claude Code), so several servers can be registered side by side.

## Requirements

- [uv](https://docs.astral.sh/uv/) (for `uvx`) or [pipx](https://pipx.pypa.io/)
- Python 3.10 or newer (uv can download one for you)
- [git](https://git-scm.com/), to install from GitHub or a clone

## Install directly from git

You don't need to clone the repository. `uvx` and `pipx` can install a single server straight from GitHub. Point them at the repository and name the server's directory with `#subdirectory=`:

```text
git+https://github.com/pogpog/refactoring-mcp#subdirectory=<server-dir>
```

### With uvx (no permanent install)

uvx builds the server from GitHub, caches it, and runs it whenever your MCP client starts it. To register the core server and the TypeScript server with Claude Code:

```bash
claude mcp add --scope user refactoring-core -- \
  uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-core-mcp" refactoring-core-mcp

claude mcp add --scope user refactoring-ts -- \
  uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-ts-mcp" refactoring-ts-mcp
```

For another language, swap `ts` for `python`, `php`, `cpp`, `csharp` or `rust` in all three places.

For other MCP clients, add an entry like this to the client's JSON config:

```json
{
  "mcpServers": {
    "refactoring-ts": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-ts-mcp",
        "refactoring-ts-mcp"
      ]
    }
  }
}
```

### With pipx (permanent install)

pipx installs the server into its own environment and puts two commands on your `PATH`: the server (`refactoring-{lang}-mcp`) and an index builder (`refactoring-{lang}-mcp-index`).

```bash
pipx install "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-ts-mcp"
claude mcp add --scope user refactoring-ts -- refactoring-ts-mcp
```

### Pin a branch, tag or commit

Add `@<ref>` after the repository URL:

```bash
uvx --from "git+https://github.com/pogpog/refactoring-mcp@main#subdirectory=refactoring-ts-mcp" refactoring-ts-mcp
```

## Install from a clone

Clone the repository once. Then install each server you want separately from its own directory:

```bash
git clone https://github.com/pogpog/refactoring-mcp.git
cd refactoring-mcp
```

### Option 1: run with uvx from the local path

```bash
claude mcp add --scope user refactoring-core -- \
  uvx --from "$PWD/refactoring-core-mcp" refactoring-core-mcp

claude mcp add --scope user refactoring-ts -- \
  uvx --from "$PWD/refactoring-ts-mcp" refactoring-ts-mcp
```

uvx caches builds of local paths. After a `git pull`, add `--refresh-package refactoring-{lang}-mcp` to one run so it picks up the changes.

### Option 2: one virtual environment per server

Each server gets its own `.venv`, and the client runs the server's script directly:

```bash
cd refactoring-ts-mcp
uv venv && uv pip install -e .
.venv/bin/refactoring-ts-mcp-index          # optional: build the index now
claude mcp add --scope user refactoring-ts -- "$PWD/.venv/bin/refactoring-ts-mcp"
cd ..
```

Repeat for each server you want. To set up several at once:

```bash
for lang in core ts python; do
  (cd "refactoring-$lang-mcp" \
    && uv venv && uv pip install -e . \
    && claude mcp add --scope user "refactoring-$lang" -- "$PWD/.venv/bin/refactoring-$lang-mcp")
done
```

With an editable install (`-e`), edits to the code and pages take effect the next time the server starts. The search index rebuilds itself if the pages changed.

## First run

The first launch of each server is slow, so do it once before your MCP client needs the server:

- **Install.** `sentence-transformers` pulls in PyTorch. On Linux the default PyTorch wheels include CUDA, which adds up to about 2.5 GB. uv caches the download, so the second and later servers install much faster.
- **Index.** The first search downloads the `all-MiniLM-L6-v2` model (about 90 MB, shared by all servers) and builds that server's index, which takes about 20 seconds. An MCP client with a short tool-call timeout may give up on that first call.

To get both out of the way, build each server's index ahead of time:

```bash
uvx --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-ts-mcp" refactoring-ts-mcp-index
```

## Updating

uvx keeps running the version it first built from GitHub. To pull the latest commit for a server:

```bash
uvx --refresh-package refactoring-ts-mcp \
  --from "git+https://github.com/pogpog/refactoring-mcp#subdirectory=refactoring-ts-mcp" refactoring-ts-mcp-index
```

With pipx, run `pipx upgrade refactoring-ts-mcp`. With a clone, run `git pull`. Editable installs need nothing more; Option 1 needs `--refresh-package` as above.

## Repository layout

```text
refactoring-mcp/
├── refactoring-core-mcp/       # smells and techniques (language-agnostic)
├── refactoring-python-mcp/     # design patterns + Python examples
├── refactoring-ts-mcp/         # design patterns + TypeScript examples
├── refactoring-php-mcp/        # design patterns + PHP examples
├── refactoring-cpp-mcp/        # design patterns + C++ examples
├── refactoring-csharp-mcp/     # design patterns + C# examples
└── refactoring-rust-mcp/       # design patterns + Rust examples
```

Each server directory has the same layout:

```text
refactoring-{lang}-mcp/
├── pyproject.toml
├── README.md                   # install, configuration and development notes for this server
└── src/refactoring_{lang}_mcp/
    ├── server.py               # MCP tools (FastMCP)
    ├── indexer.py              # chunking, BM25 + embeddings, search
    └── md_files/               # the bundled knowledge base
```

See each server's own README for configuration (custom vault and index locations) and development notes.
