# Changelog

All notable changes to this project are documented in this file.

## [0.2.1] - 2026-12-04

### Changed

- Tested up to WordPress 7.2.

## [0.2.0] - 2026-11-21

### Fixed

- Sorting hybrid results by a field (newest, oldest, title) no longer drops the posts found by meaning:
  the same results are shown, ordered by that field. Before, a query with no keyword matches showed
  "No results" as soon as a sort was chosen. Distance sorts still return keyword results only.

## [0.1.3] - 2026-11-15

### Fixed

- Semantic hits and RAG passages respect Loupe Search index partitions: a post is dropped when its
  partition isn't searched, so with Loupe Search Multilingual results stay in the current language.
  When many top matches are out of scope, more candidates are fetched so in-scope matches aren't missed.
- Post types a search skips through `loupe_search_query_partitions` are skipped by semantic search too.

## [0.1.2] - 2026-11-14

### Added

- Architecture documentation (`docs/architecture.md`) with PR Lens diagrams: system context, retrieval
  components, and the hybrid search, fallback and RAG retrieval flows.
- Unit tests for two rules: old vectors are deleted only when no other consumer uses the model, and
  abilities/CLI passages contain only publicly viewable posts.

### Changed

- `docs/DESIGN.md` corrected to match the code: the `ai` plugin availability check, the API surface it
  uses, the autoloader, the model-list cache, and the WP-CLI rate-limit exemption.

## [0.1.1] - 2026-11-13

### Fixed

- The *Semantic search* tab opened slowly because the embedding model list was fetched from the provider
  on every page load (the AI client only caches it in the object cache). The list is now saved in a
  transient for 12 hours, keyed by the active connectors and whether each has credentials. When a provider
  fails, the list is saved for 5 minutes so the provider is asked again soon. An empty list clears the saved one.

### Added

- *Refresh model list* link below the model picker.

## [0.1.0] - 2026-11-13

### Added

- Hybrid (keyword + semantic) search for the front-end search, the REST search endpoint and the
  `loupe-search/search` ability, using reciprocal rank fusion.
- Abilities `loupe-semantic/retrieve` (RAG passages with sources) and `loupe-semantic/search`.
- Embeddings through the AI plugin and a provider connected under Settings → Connectors.
- A *Semantic search* tab in Settings → Loupe Search with model picker, hybrid options, rate limit, daily cap and index status.
- WP-CLI command `wp loupe-semantic` (`status`, `query`, `backfill`).
