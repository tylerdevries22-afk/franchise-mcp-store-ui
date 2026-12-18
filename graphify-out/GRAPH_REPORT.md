# Graph Report - franchise-mcp-store-ui  (2026-09-19)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 297 nodes · 433 edges · 15 communities (14 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `afb6276b`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13

## God Nodes (most connected - your core abstractions)
1. `scripts` - 16 edges
2. `main()` - 9 edges
3. `safeHref()` - 9 edges
4. `compilerOptions` - 9 edges
5. `vitest` - 9 edges
6. `createMcpOAuthMaterial()` - 8 edges
7. `McpStoreError` - 7 edges
8. `run()` - 7 edges
9. `verifyMcpOAuthState()` - 7 edges
10. `main()` - 6 edges

## Surprising Connections (you probably didn't know these)
- `DirectoryRow()` --calls--> `safeHref()`  [EXTRACTED]
  src/index.tsx → src/links.ts
- `PopularCard()` --calls--> `safeHref()`  [EXTRACTED]
  src/index.tsx → src/links.ts
- `SetupLink()` --calls--> `safeHref()`  [EXTRACTED]
  src/setup.tsx → src/links.ts
- `StepText()` --calls--> `safeHref()`  [EXTRACTED]
  src/setup.tsx → src/links.ts
- `createMcpOAuthMaterial()` --calls--> `McpStoreError`  [EXTRACTED]
  src/oauth.ts → src/errors.ts

## Import Cycles
- None detected.

## Communities (15 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.09
Nodes (37): esbuild, ref_node_assert, ref_node_child_process, ref_node_fs, ref_node_os, ref_node_path, ref_node_url, ref_node_util (+29 more)

### Community 1 - "Community 1"
Cohesion: 0.09
Nodes (24): ref_filters_js, react, Filter, FILTERS, DirectoryRow(), Filter, ManageAction(), McpStoreProps (+16 more)

### Community 2 - "Community 2"
Cohesion: 0.08
Nodes (25): description, engines, node, files, name, peerDependencies, react, repository (+17 more)

### Community 3 - "Community 3"
Cohesion: 0.18
Nodes (19): ref_node_crypto, McpStoreError, McpStoreErrorCode, createMcpOAuthMaterial(), mcpCookieBindingMatches(), mcpOAuthCookieName(), McpOAuthMaterial, McpOAuthState (+11 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (21): additionalProperties, pattern, type, minItems, type, $id, const, type (+13 more)

### Community 5 - "Community 5"
Cohesion: 0.12
Nodes (18): ref_index_js, react-dom, @testing-library/jest-dom, @testing-library/react, vitest, McpStore(), McpStoreEntry, src_index_mcpstoresetup (+10 more)

### Community 6 - "Community 6"
Cohesion: 0.11
Nodes (17): ref_node_module, args, __dirname, findByHash(), hostDir, installed, listExisting(), nextName() (+9 more)

### Community 7 - "Community 7"
Cohesion: 0.12
Nodes (20): minLength, type, items, minItems, type, items, minLength, type (+12 more)

### Community 8 - "Community 8"
Cohesion: 0.11
Nodes (18): devDependencies, esbuild, eslint, @eslint/js, eslint-plugin-react-hooks, globals, jsdom, react (+10 more)

### Community 9 - "Community 9"
Cohesion: 0.20
Nodes (14): ref_setup_js, asConnectableSet(), FRANCHISE_PROVIDER_CATALOG, FranchiseAvailabilityDefault, FranchiseProviderDescriptor, FranchiseInstallationSnapshot, getFranchiseProvider(), HostCatalogOverlay (+6 more)

### Community 10 - "Community 10"
Cohesion: 0.12
Nodes (16): scripts, build, db:verify, host:install-migrations, lint, prepack, prepare, release (+8 more)

### Community 11 - "Community 11"
Cohesion: 0.18
Nodes (10): compilerOptions, jsx, lib, module, moduleResolution, noEmit, strict, target (+2 more)

### Community 12 - "Community 12"
Cohesion: 0.22
Nodes (8): ./tsconfig.json, compilerOptions, declaration, noEmit, outDir, rootDir, exclude, extends

### Community 13 - "Community 13"
Cohesion: 0.25
Nodes (8): import, types, exports, ./catalog, ./oauth, ./supabase/*, node, types

## Knowledge Gaps
- **141 isolated node(s):** `Filter`, `Filter`, `McpStoreProps`, `McpStoreStatus`, `McpStoreSetup` (+136 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 159 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `vitest` connect `Community 5` to `Community 9`, `Community 2`, `Community 3`, `Community 1`?**
  _High betweenness centrality (0.198) - this node is a cross-community bridge._
- **Why does `esbuild` connect `Community 0` to `Community 2`?**
  _High betweenness centrality (0.162) - this node is a cross-community bridge._
- **Why does `react` connect `Community 1` to `Community 2`?**
  _High betweenness centrality (0.096) - this node is a cross-community bridge._
- **What connects `Filter`, `Filter`, `McpStoreProps` to the rest of the system?**
  _141 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.09065679925994449 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.0907258064516129 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.08262108262108261 - nodes in this community are weakly interconnected._