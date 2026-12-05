# @unpunnyfuns/swatchbook-addon

## 2.3.2

### Patch Changes

- 25cdb1a134e71a08adbb1bfa4b5cd4eda40a1b1d: Narrow the Storybook 11 peer range to stable releases: `^10.1.0 || ^11.0.0`.
- @unpunnyfuns/swatchbook-blocks@2.3.2
  - @unpunnyfuns/swatchbook-core@2.3.2
  - @unpunnyfuns/swatchbook-switcher@2.3.2

## 2.3.1

### Patch Changes

- 2629fc9b8c35bd7e677dac882fdaa2f9a2915e0e: Narrow the Storybook 11 peer range to stable releases: `^10.1.0 || ^11.0.0`.
- @unpunnyfuns/swatchbook-blocks@2.3.1
  - @unpunnyfuns/swatchbook-core@2.3.1
  - @unpunnyfuns/swatchbook-switcher@2.3.1

## 2.3.0

### Minor Changes

- dfb4e2dfad905392b3031b1eca3829b3469f195c: Support Storybook 11 alongside 10: widen the peer range to `^10.1.0 || ^11.0.0-rc.0` and move the toolbar popover to `PopoverProvider`.

### Patch Changes

- @unpunnyfuns/swatchbook-blocks@2.3.0
  - @unpunnyfuns/swatchbook-core@2.3.0
  - @unpunnyfuns/swatchbook-switcher@2.3.0

## 2.2.0

### Patch Changes

- Updated dependencies [a4a8979]
- Updated dependencies [fd49669]
- Updated dependencies [ddfa84f]
- Updated dependencies [e010d92]
- Updated dependencies [70b482a]
  - @unpunnyfuns/swatchbook-core@2.2.0
  - @unpunnyfuns/swatchbook-blocks@2.2.0
  - @unpunnyfuns/swatchbook-switcher@2.2.0

## 2.1.1

### Patch Changes

- Updated dependencies [bba7ff3]
  - @unpunnyfuns/swatchbook-core@2.1.1
  - @unpunnyfuns/swatchbook-blocks@2.1.1
  - @unpunnyfuns/swatchbook-switcher@2.1.1

## 2.1.0

### Minor Changes

- 459bfbfbccfa36b5f7338e5188f330172021e1b5: SwatchbookProvider's element generates no layout box, and the preview decorator no longer adds one of its own

### Patch Changes

- Updated dependencies [459bfbf]
  - @unpunnyfuns/swatchbook-blocks@2.1.0
  - @unpunnyfuns/swatchbook-core@2.1.0
  - @unpunnyfuns/swatchbook-switcher@2.1.0

## 2.0.1

### Patch Changes

- 8a6a6f4656a38fb179339561a79330e8697a539b: The preview decorator no longer pads stories; Storybook's `layout` parameter is the only source of story spacing
- Updated dependencies [7e5f8b9]
  - @unpunnyfuns/swatchbook-core@2.0.1
  - @unpunnyfuns/swatchbook-blocks@2.0.1
  - @unpunnyfuns/swatchbook-switcher@2.0.1

## 2.0.0

### Major Changes

- 6842ddd151c96d8ded55ab987a20f72b9d471056: Blocks render standalone via SwatchbookProvider snapshot prop; host-adapter exports removed
- f6dd3b0b76048f39e78da226a2d8c263203ca861: Add an overridable DTCG presenter registry; Sample blocks now take a realised token instead of a path

### Minor Changes

- 1b472f9d2d8c0e37a45d7375419b3b1308088097: swatchbookAddon({ presenters }) registers presenter overrides for stories and MDX blocks alike

### Patch Changes

- 1f5712768454752d7cde2f5af7437ed33bd55cc2: SwatchbookProvider mounts the snapshot's CSS by default; opt out with mountCss={false}
- 88db385d2f22eb715beef5ad19a6eb5cfe08730a: Generated `.swatchbook/tokens.d.ts` is now a module augmentation, so it no longer shadows the addon's `/hooks` exports (`useToken` and friends) in a consumer's typecheck
- Updated dependencies [1b472f9]
- Updated dependencies [6842ddd]
- Updated dependencies [e95c74b]
- Updated dependencies [f6dd3b0]
- Updated dependencies [1f57127]
- Updated dependencies [876ee1d]
  - @unpunnyfuns/swatchbook-blocks@2.0.0
  - @unpunnyfuns/swatchbook-core@2.0.0
  - @unpunnyfuns/swatchbook-switcher@2.0.0

## 1.2.0

### Minor Changes

- c44f70754e26ae7251a191eb5bea9b6449745ce1: Add `Config.defaultColorFormat`; blocks own color format, and the global color-format picker is removed from the toolbar (its global key is now internal, not part of the addon's public export surface).

### Patch Changes

- Updated dependencies [c44f707]
- Updated dependencies [c44f707]
- Updated dependencies [c44f707]
  - @unpunnyfuns/swatchbook-switcher@1.2.0
  - @unpunnyfuns/swatchbook-blocks@1.2.0
  - @unpunnyfuns/swatchbook-core@1.2.0

## 1.1.1

### Patch Changes

- 350b975bb1f4c78fe9dd178dbc8c29fe5f4b9ffd: Repair the Storybook addon registry icon: restore the logo PNG (dropped in the Docusaurus→Starlight migration) and point `storybook.icon` at its new stable path.
- d1f01aacd664b804e7aab387060001e3fdd65fa6: Tighten and align package READMEs so registries show the refreshed copy; no code changes.
- Updated dependencies [d1f01aa]
  - @unpunnyfuns/swatchbook-core@1.1.1
  - @unpunnyfuns/swatchbook-blocks@1.1.1
  - @unpunnyfuns/swatchbook-switcher@1.1.1

## 1.1.0

### Minor Changes

- 6b3de672345bfd0bcc30f91426e0102e2920a331: Add `withAxes` (from the `testing` subpath) to run a story's tests under additional axis tuples.

### Patch Changes

- @unpunnyfuns/swatchbook-core@1.1.0
- @unpunnyfuns/swatchbook-blocks@1.1.0
- @unpunnyfuns/swatchbook-switcher@1.1.0

## 1.0.0

### Patch Changes

- Updated dependencies [c6ed29e]
- Updated dependencies [2d81615]
- Updated dependencies [5a73311]
  - @unpunnyfuns/swatchbook-core@1.0.0
  - @unpunnyfuns/swatchbook-blocks@1.0.0
  - @unpunnyfuns/swatchbook-switcher@1.0.0

## 1.0.0-alpha.2

### Patch Changes

- Updated dependencies [2d81615]
  - @unpunnyfuns/swatchbook-core@1.0.0-alpha.2
  - @unpunnyfuns/swatchbook-blocks@1.0.0-alpha.2
  - @unpunnyfuns/swatchbook-switcher@1.0.0-alpha.2

## 1.0.0-alpha.1

### Patch Changes

- Updated dependencies [5a73311]
  - @unpunnyfuns/swatchbook-blocks@1.0.0-alpha.1
  - @unpunnyfuns/swatchbook-core@1.0.0-alpha.1
  - @unpunnyfuns/swatchbook-switcher@1.0.0-alpha.1

## 1.0.0-alpha.0

### Patch Changes

- Updated dependencies [c6ed29e]
  - @unpunnyfuns/swatchbook-core@1.0.0-alpha.0
  - @unpunnyfuns/swatchbook-blocks@1.0.0-alpha.0
  - @unpunnyfuns/swatchbook-switcher@1.0.0-alpha.0

## 0.69.1

### Patch Changes

- Updated dependencies [e5d400c]
- Updated dependencies [0a6ac46]
- Updated dependencies [2c3d040]
  - @unpunnyfuns/swatchbook-core@0.69.1
  - @unpunnyfuns/swatchbook-blocks@0.69.1
  - @unpunnyfuns/swatchbook-switcher@0.69.1

## 0.69.0

### Minor Changes

- c538d16b4888b7a0092638d36b5bab71353e819f: blocks no longer depend on Storybook; the addon injects the preview channel

### Patch Changes

- Updated dependencies [bcc9c45]
- Updated dependencies [4112b84]
- Updated dependencies [c538d16]
- Updated dependencies [d36560a]
- Updated dependencies [c3c9a18]
  - @unpunnyfuns/swatchbook-blocks@0.69.0
  - @unpunnyfuns/swatchbook-core@0.69.0
  - @unpunnyfuns/swatchbook-switcher@0.69.0

## 0.68.0

### Patch Changes

- Updated dependencies [7a96b97]
- Updated dependencies [b250540]
  - @unpunnyfuns/swatchbook-blocks@0.68.0
  - @unpunnyfuns/swatchbook-core@0.68.0
  - @unpunnyfuns/swatchbook-switcher@0.68.0

## 0.67.0

### Patch Changes

- Updated dependencies [013c82a]
- Updated dependencies [e0cb966]
- Updated dependencies [e28036b]
- Updated dependencies [8c05741]
- Updated dependencies [e28036b]
- Updated dependencies [070913e]
  - @unpunnyfuns/swatchbook-blocks@0.67.0
  - @unpunnyfuns/swatchbook-core@0.67.0
  - @unpunnyfuns/swatchbook-switcher@0.67.0

## 0.66.4

### Patch Changes

- Updated dependencies [38f1cd6]
  - @unpunnyfuns/swatchbook-blocks@0.66.4
  - @unpunnyfuns/swatchbook-core@0.66.4
  - @unpunnyfuns/swatchbook-switcher@0.66.4

## 0.66.3

### Patch Changes

- Updated dependencies [7f8fafb]
  - @unpunnyfuns/swatchbook-blocks@0.66.3
  - @unpunnyfuns/swatchbook-core@0.66.3
  - @unpunnyfuns/swatchbook-switcher@0.66.3

## 0.66.2

### Patch Changes

- Updated dependencies [0dd1996]
  - @unpunnyfuns/swatchbook-blocks@0.66.2
  - @unpunnyfuns/swatchbook-core@0.66.2
  - @unpunnyfuns/swatchbook-switcher@0.66.2

## 0.66.1

### Patch Changes

- Updated dependencies [d769fa8]
  - @unpunnyfuns/swatchbook-blocks@0.66.1
  - @unpunnyfuns/swatchbook-core@0.66.1
  - @unpunnyfuns/swatchbook-switcher@0.66.1

## 0.66.0

### Patch Changes

- Updated dependencies [7d59091]
- Updated dependencies [9a0bc02]
- Updated dependencies [d97f565]
  - @unpunnyfuns/swatchbook-blocks@0.66.0
  - @unpunnyfuns/swatchbook-core@0.66.0
  - @unpunnyfuns/swatchbook-switcher@0.66.0

## 0.65.0

### Patch Changes

- d2d24f92a1d05e5f3a2dfcffede64fdd7fcde455: The addon's preview decorator and useToken resolver now preserve alias provenance, so an axis-varying alias keeps its own chain, reverse references, description, and deprecation in the real Storybook; previously the addon's raw resolver shadowed use-project's provenance resolver, silently undoing that fix outside of tests
- Updated dependencies [45bfa73]
- Updated dependencies [d2d24f9]
- Updated dependencies [77dd299]
  - @unpunnyfuns/swatchbook-blocks@0.65.0
  - @unpunnyfuns/swatchbook-core@0.65.0
  - @unpunnyfuns/swatchbook-switcher@0.65.0

## 0.64.0

### Patch Changes

- Updated dependencies [5f41705]
  - @unpunnyfuns/swatchbook-blocks@0.64.0
  - @unpunnyfuns/swatchbook-core@0.64.0
  - @unpunnyfuns/swatchbook-switcher@0.64.0

## 0.63.0

### Patch Changes

- Updated dependencies [0d23825]
  - @unpunnyfuns/swatchbook-core@0.63.0
  - @unpunnyfuns/swatchbook-blocks@0.63.0
  - @unpunnyfuns/swatchbook-switcher@0.63.0

## 0.62.4

### Patch Changes

- Updated dependencies [aa504a1]
  - @unpunnyfuns/swatchbook-blocks@0.62.4
  - @unpunnyfuns/swatchbook-core@0.62.4
  - @unpunnyfuns/swatchbook-switcher@0.62.4

## 0.62.3

### Patch Changes

- ad9b1efc315f854d783606c77b653e1d372c364f: Restructure the docs site: a product-showcase frontpage, a Concepts section, Quickstart in Guides, and an integrations reference entry.
- Updated dependencies [ad9b1ef]
  - @unpunnyfuns/swatchbook-core@0.62.3
  - @unpunnyfuns/swatchbook-blocks@0.62.3
  - @unpunnyfuns/swatchbook-switcher@0.62.3

## 0.62.2

### Patch Changes

- 4fbeb8638206991ddfc87ece7f76079195ff2c0b: Documentation accuracy sweep across the docs site and READMEs.
- Updated dependencies [4fbeb86]
  - @unpunnyfuns/swatchbook-core@0.62.2
  - @unpunnyfuns/swatchbook-blocks@0.62.2
  - @unpunnyfuns/swatchbook-switcher@0.62.2

## 0.62.1

### Patch Changes

- 5b89075ba2a5f008e34d56534f23e844525804ac: Announce a return to the mount-time theme in the live region (it previously went silent on the way back)
- d34f06cf17c47381ff17be04d7e30489d0bcf4d6: Widen the Storybook peer range to ^10.1.0 (support all of Storybook 10.x), validated by a CI floor guard
- Updated dependencies [1e2edb4]
- Updated dependencies [e864728]
- Updated dependencies [d34f06c]
  - @unpunnyfuns/swatchbook-blocks@0.62.1
  - @unpunnyfuns/swatchbook-core@0.62.1
  - @unpunnyfuns/swatchbook-switcher@0.62.1

## 0.62.0

### Minor Changes

- 8c90cbdad4b162fee9eaacd68b26cc8a86ff7317: upgrade Terrazzo to 2.3.0 and raise the @terrazzo/parser and @terrazzo/plugin-css peer floors to ^2.3.0

### Patch Changes

- 9b5e9af5eda4ccc4d13b7df10b6197116ba99b76: Condense the changelogs and switch to a one-line-per-change changelog format.
- 53ddc4be3beef24901f537cb49df7b7e09c3f639: Documentation review follow-ups.
- 68921f889d051cb0de99c237eb6bc906b008680e: fix addon live-update staleness: useToken now tracks the live toolbar axis tuple over the channel in provider-less (MDX/autodocs) renders, and a per-story axis override no longer sticks to the <html> attributes after navigating to an MDX docs page (blocks now expose useChannelGlobals)
- b512a49d31945ccbcf079e803e40fbbc94d6818a: fix the dev-server token watcher ignoring newly-added token files: it no longer filters to a basename allow-list frozen at server start, and re-arms after each reload so new directories get watched too
- 004ba35e96d32621cec0611afc1d3215b7e4e5a1: fix blocks failing to import standalone (outside Storybook) due to a hard dependency on the addon's virtual:swatchbook/tokens module; blocks now read an injected snapshot via the new registerTokenSource, which the addon preview calls at init
- c74f6e3e454ea25716fc7858d1f97104139dcfd1: fix blocks rendered inside stories staying stale after a dev-time token save: the addon decorator now builds its ProjectSnapshot and resolveAt from the live token store (updated on HMR) instead of the static virtual-module exports (blocks now expose useTokenSnapshot)
- 8cc25dc7dac1bf436b0ce7ea08669ac5f675ea2f: fix a transient bad token save crashing the Storybook dev server via an unhandled rejection in the HMR reload; failures now log and the previous tokens keep serving
- Updated dependencies [404d6d5]
- Updated dependencies [ed9d942]
- Updated dependencies [9b5e9af]
- Updated dependencies [53ddc4b]
- Updated dependencies [68921f8]
- Updated dependencies [7b8a851]
- Updated dependencies [004ba35]
- Updated dependencies [2fac127]
- Updated dependencies [8e918b1]
- Updated dependencies [c5ace24]
- Updated dependencies [4ddd679]
- Updated dependencies [c74f6e3]
- Updated dependencies [86a42fe]
- Updated dependencies [f2ec590]
- Updated dependencies [61416a9]
- Updated dependencies [f8b3e15]
- Updated dependencies [8c90cbd]
  - @unpunnyfuns/swatchbook-blocks@0.62.0
  - @unpunnyfuns/swatchbook-core@0.62.0
  - @unpunnyfuns/swatchbook-switcher@0.62.0

## 0.61.0

### Minor Changes

- 84b450c: Public API renames (clean break, no deprecated aliases). blocks: `FontFamilySample` → `FontFamilyPreview`, `StrokeStyleSample` → `StrokeStylePreview`, `DimensionKind` → `DimensionVisual` (`kind` prop → `visual`); removed unused `presets` / `disabledAxes` from `ProjectSnapshot`. addon: `parameters.swatchbook.permutation` → `themeName`, `SwatchbookPluginOptions` → `SwatchbookTokensPluginOptions`; removed dead `parameters.swatchbook.theme`, `swatchbookTheme` global, and `PARAM_KEY`. mcp: `get_color_contrast` output `ratio` → `value`. core: removed unused `Diagnostic.column`.

### Patch Changes

- Updated dependencies [84b450c]
  - @unpunnyfuns/swatchbook-core@0.61.0
  - @unpunnyfuns/swatchbook-blocks@0.61.0
  - @unpunnyfuns/swatchbook-switcher@0.61.0

## 0.60.10

### Patch Changes

- deecf14: Tighten the "Built with AI" docs prose.
- Updated dependencies [deecf14]
  - @unpunnyfuns/swatchbook-core@0.60.10
  - @unpunnyfuns/swatchbook-blocks@0.60.10
  - @unpunnyfuns/swatchbook-switcher@0.60.10

## 0.60.9

### Patch Changes

- a639114: Add a "Built with AI" disclosure to the docs (Introduction block + `developers/built-with-ai.mdx`).
- Updated dependencies [a639114]
  - @unpunnyfuns/swatchbook-core@0.60.9
  - @unpunnyfuns/swatchbook-blocks@0.60.9
  - @unpunnyfuns/swatchbook-switcher@0.60.9

## 0.60.8

### Patch Changes

- Updated dependencies [2e8035d]
- Updated dependencies [6a57fbb]
- Updated dependencies [141280a]
  - @unpunnyfuns/swatchbook-blocks@0.60.8
  - @unpunnyfuns/swatchbook-core@0.60.8
  - @unpunnyfuns/swatchbook-switcher@0.60.8

## 0.60.7

### Patch Changes

- fb5e8ae: The release `environment` gate now fires only on publish runs (commit message starting `chore(release):`), not every push to main.
- dd8608d: Internal release shipping the security-infrastructure docs into the current minor's snapshot.
- Updated dependencies [fb5e8ae]
- Updated dependencies [dd8608d]
  - @unpunnyfuns/swatchbook-core@0.60.7
  - @unpunnyfuns/swatchbook-blocks@0.60.7
  - @unpunnyfuns/swatchbook-switcher@0.60.7

## 0.60.6

### Patch Changes

- 619b7b8: Expose `Config.maxJointArity` (default `4`) to override the per-token joint-divergence arity probing cap.
- 95ddfa3: Exclude the addon's virtual module IDs from Vite's `optimizeDeps` pre-bundling so esbuild doesn't fail to resolve them.
- Updated dependencies [619b7b8]
- Updated dependencies [95ddfa3]
  - @unpunnyfuns/swatchbook-core@0.60.6
  - @unpunnyfuns/swatchbook-blocks@0.60.6
  - @unpunnyfuns/swatchbook-switcher@0.60.6

## 0.60.5

### Patch Changes

- 48725a8: `emitAxisProjectedCss` joint-block emission now scales per-token (probed within each token's `affectedBy` set, capped at 4) instead of a cartesian over project axes, fixing multi-hour hangs on large multi-axis projects.
- Updated dependencies [48725a8]
  - @unpunnyfuns/swatchbook-core@0.60.5
  - @unpunnyfuns/swatchbook-blocks@0.60.5
  - @unpunnyfuns/swatchbook-switcher@0.60.5

## 0.60.4

### Patch Changes

- 79d6c68: Add `reference/concepts.mdx` consolidating Swatchbook's mental model.
- 401b4de: Add `reference/diagnostics.mdx` cataloging every `swatchbook/<group>` diagnostic and the runtime emit-error format.
- aacc744: `loadProject` emits phase-bounded timing to stdout when `SWATCHBOOK_LOG_VERBOSE=1` is set.
- Updated dependencies [79d6c68]
- Updated dependencies [401b4de]
- Updated dependencies [aacc744]
  - @unpunnyfuns/swatchbook-core@0.60.4
  - @unpunnyfuns/swatchbook-blocks@0.60.4
  - @unpunnyfuns/swatchbook-switcher@0.60.4

## 0.60.3

### Patch Changes

- 65a7865: Substitute DTCG `$ref` objects in modifier values against the resolver's baseline at write-extraction time so unresolved refs no longer reach emit and crash colorjs.io.
- Updated dependencies [65a7865]
  - @unpunnyfuns/swatchbook-core@0.60.3
  - @unpunnyfuns/swatchbook-blocks@0.60.3
  - @unpunnyfuns/swatchbook-switcher@0.60.3

## 0.60.2

### Patch Changes

- d2c7cfb: Color-shape validator now names the JSON Pointer and flags upstream `$ref` non-substitution when `components` carries an unresolved `$ref` object.
- Updated dependencies [d2c7cfb]
  - @unpunnyfuns/swatchbook-core@0.60.2
  - @unpunnyfuns/swatchbook-blocks@0.60.2
  - @unpunnyfuns/swatchbook-switcher@0.60.2

## 0.60.1

### Patch Changes

- c3ded5b: Ship the PR #1002 docs-audit fixes into the stable `version-0.60/` snapshot.
- 0868ed5: Smart emitter's `transformCSSValue` errors now name the token path, axis permutation, and offending `$value`, with the original error as `cause`.
- 2e6352a: Validate color token `$value` shape at load time, reporting color objects whose `components` is missing or non-array before colorjs.io crashes.
- Updated dependencies [c3ded5b]
- Updated dependencies [0868ed5]
- Updated dependencies [2e6352a]
  - @unpunnyfuns/swatchbook-core@0.60.1
  - @unpunnyfuns/swatchbook-blocks@0.60.1
  - @unpunnyfuns/swatchbook-switcher@0.60.1

## 0.60.0

### Minor Changes

- 65adff6: Replace `Project.cells` / `Project.jointOverrides` / `Project.varianceByPath` with a single walkable `Project.tokenGraph`; per-tuple resolution is now a graph walk. Use the new `@unpunnyfuns/swatchbook-core/graph` subpath helpers (`resolveAt`, `resolveAllAt`, `resolveAliasAt`, `getVariance`, `getAffectedBy`, `listPaths`, …); the `core/resolve-at` subpath is removed. MCP `get_axis_variance` wire shape unchanged.

### Patch Changes

- 97aa796: Stop registering the manager bundle twice; the subpath export handles discovery, the root `manager.js` shim stays for legacy resolvers.
- Updated dependencies [65adff6]
  - @unpunnyfuns/swatchbook-core@0.60.0
  - @unpunnyfuns/swatchbook-blocks@0.60.0
  - @unpunnyfuns/swatchbook-switcher@0.60.0

## 0.59.1

### Patch Changes

- Updated dependencies [1792d02]
- Updated dependencies [4f6073f]
- Updated dependencies [c9a401b]
- Updated dependencies [e27a20b]
  - @unpunnyfuns/swatchbook-core@0.59.1
  - @unpunnyfuns/swatchbook-blocks@0.59.1
  - @unpunnyfuns/swatchbook-switcher@0.59.1

## 0.59.0

### Patch Changes

- eadf2fd: Add a debounced `role="status" aria-live="polite"` region to the preview decorator so screen readers announce theme/axis-flip changes.
- c270b8c: Brand `TupleKey` for canonical-tuple-key strings; `canonicalKey` / `jointOverrideKey` now return it (compile-time only). Exported from core.
- Updated dependencies [c270b8c]
- Updated dependencies [3e9e310]
  - @unpunnyfuns/swatchbook-core@0.59.0
  - @unpunnyfuns/swatchbook-blocks@0.59.0
  - @unpunnyfuns/swatchbook-switcher@0.59.0

## 0.58.1

### Patch Changes

- 63541d6: Narrow `useMemo` dep arrays in `TokenTable`, `ColorPalette`, `ColorTable`, and the preview decorator to the specific fields each memo consumes.
- Updated dependencies [acfb0a5]
- Updated dependencies [12a9059]
- Updated dependencies [63541d6]
- Updated dependencies [ea60c22]
  - @unpunnyfuns/swatchbook-blocks@0.58.1
  - @unpunnyfuns/swatchbook-core@0.58.1
  - @unpunnyfuns/swatchbook-switcher@0.58.1

## 0.58.0

### Minor Changes

- 33550f4: Drop the composed `data-<prefix>-theme` attribute; per-axis attrs are the scoping surface. `themeAttrs(prefix, tuple)` now takes the active tuple; new `perAxisAttrs(prefix, tuple)` helper fixes the AxisVariance grid showing the active tuple's color in every cell. Removed `ProjectData.themeNameForTuple` / `TokenDetailData.themeNameForTuple` (use `tupleToName`).

### Patch Changes

- f82fe37: Add toggle/group semantics to `OptionPill` and `ColorFormatSelector` (`aria-pressed`, `role="group"` + `aria-labelledby`, disambiguating `aria-label`); drop focus-stealing `onMouseDown` preventDefault.
- ecf7823: Three a11y touches: addon toolbar `aria-haspopup` → generic `true`, ThemeSwitcher `OptionPill` drops focus-stealing `onMouseDown`, Diagnostics get explicit `role="list"` + per-row severity `aria-label`.
- f73637a: Tighten the `Project` type surface: readonly `axes` / `sourceFiles`, `chrome` → `Partial<Record<ChromeRole, string>>`, direct `varianceByPath` record type, `never` exhaustiveness branches, and aligned `VirtualToken` alias fields. Closes #940
- Updated dependencies [c1da921]
- Updated dependencies [1f2af27]
- Updated dependencies [39b3b2a]
- Updated dependencies [f82fe37]
- Updated dependencies [1d4453e]
- Updated dependencies [ecf7823]
- Updated dependencies [3de4efb]
- Updated dependencies [33550f4]
- Updated dependencies [f73637a]
- Updated dependencies [1f65ada]
  - @unpunnyfuns/swatchbook-blocks@0.58.0
  - @unpunnyfuns/swatchbook-switcher@0.58.0
  - @unpunnyfuns/swatchbook-core@0.58.0

## 0.57.1

### Patch Changes

- Updated dependencies [0e0cc7a]
  - @unpunnyfuns/swatchbook-core@0.57.1
  - @unpunnyfuns/swatchbook-blocks@0.57.1
  - @unpunnyfuns/swatchbook-switcher@0.57.1

## 0.57.0

### Patch Changes

- f82eb5c: Doc-audit drift fixes across `core.mdx` / `architecture.mdx` / `addon.mdx`; export the addon-namespace constants (`ADDON_ID`, `AXES_GLOBAL_KEY`, `COLOR_FORMAT_GLOBAL_KEY`, `PARAM_KEY`, `TOOL_ID`, `VIRTUAL_MODULE_ID`) that the docs claimed importable.
- cb161ec: Enable `import/consistent-type-specifier-style: prefer-top-level` in oxlint and sweep the codebase to the pure top-level type-import form.
- c5d9089: Five helper consolidations: new `core/style-element` subpath (`ensureStyleElement`), `presetTuple` from switcher, `cells.ts` reuse of `value-key.ts`, `ColorFormat` validation via `COLOR_FORMATS.includes()`, and a shared `pickInitFields` for the `INIT_EVENT` subset.
- 87e4c44: blocks vocabulary rename permutation → theme: `PermutationContext` → `ThemeContext`, `useActivePermutation` → `useActiveTheme`, `ProjectSnapshot.activePermutation` → `activeTheme`, `ProjectData.permutationNameForTuple` → `themeNameForTuple`. Closes #896
- 6e1d2d7: Migrate the manager toolbar off Storybook-10-deprecated `IconButton` / `ToggleButton` / `WithTooltipPure` to `Button` / `WithTooltip`, supplying `ariaLabel` + `tooltip` prop.
- 55ee410: Test hygiene: rename switcher test to `.browser.`, split `diagnostics.test.ts`, drop cosmetic addon-test describes, clean ghost-field fixtures, add a clean-config zero-diagnostics smoke test.
- 062276b: Add `core/themes` subpath consolidating theme enumeration + `tupleToName` (`tupleToName`, `enumerateThemes`, `ThemeEntry`/`ThemeEnumAxis`/`ThemeEnumPreset`); migrate the duplicated impls across addon/blocks/mcp.
- 0332e75: `addon/channel-types.ts` type-only-imports `Axis` / `Preset` / `Diagnostic` / `DiagnosticSeverity` / `AxisVarianceResult` / `AxisVariancePerAxis` from core instead of re-declaring them. Closes #891
- Updated dependencies [4bc19e8]
- Updated dependencies [f82eb5c]
- Updated dependencies [c69dec1]
- Updated dependencies [76ba600]
- Updated dependencies [6188fa8]
- Updated dependencies [3302705]
- Updated dependencies [cb161ec]
- Updated dependencies [c5d9089]
- Updated dependencies [975944d]
- Updated dependencies [87e4c44]
- Updated dependencies [4146d9f]
- Updated dependencies [1c56c88]
- Updated dependencies [55ee410]
- Updated dependencies [062276b]
  - @unpunnyfuns/swatchbook-core@0.57.0
  - @unpunnyfuns/swatchbook-switcher@0.57.0
  - @unpunnyfuns/swatchbook-blocks@0.57.0

## 0.56.0

### Minor Changes

- afaebb8: `AxisVarianceResult` is now a discriminated union on `kind` (`constant` / `single` / `multi`), with `single` exposing `axis: string` directly. JSON wire shape unchanged; new `AxisVariancePerAxis` helper type exported. Closes #825
- de4cc3d: Remove the cartesian-era `Project.permutations` / `permutationsResolved` / `Permutation` / `permutationID()` from the core public surface; rename `Project.graph` → `Project.defaultTokens`. `disabledAxes` / `presets` now readonly. Migrate to `project.resolveAt(tuple)` + `project.defaultTokens`. Closes #815
- b1befb6: Document why `core/resolve-at` + `core/fuzzy` subpaths exist (browser-safe); drop four internal-only constants (`ADDON_ID`, `AXES_GLOBAL_KEY`, `PARAM_KEY`, `VIRTUAL_MODULE_ID`) from the addon barrel. Closes #834

### Patch Changes

- d54dd78: Strip stale cartesian-drop JSDoc / inline comments. Closes #827
- b962d1f: Sweep `fireEvent` out of blocks/addon browser-mode tests for `userEvent` from `@vitest/browser/context`; ColorTable expansion tests switch to keyboard activation.
- b8372c1: Route core's own `permutations` / `permutationsResolved` consumers through abstractions: `buildCells` takes a `resolveTuple` callback, `validateChrome` takes a token-ID set. Part 2 of 3 for #815.
- 0def2d3: Consolidate the three `dataAttr` impls onto a single `core/data-attr` subpath. Closes #824
- fe5fa59: Consolidate the two `makeCssVar` impls onto a new `core/css-var` subpath (Terrazzo-correct casing). Second of three `#824` halves.
- 144e07d: Content-dedupe the addon preview's global-axis applier and the blocks channel-globals subscriber on a stringified fingerprint so a single toolbar change no longer fans out 3×. Closes #837
- 158f2e1: Delete legacy cartesian code paths: `analyzeAxisVariance()` + `core/variance` subpath (use `project.varianceByPath.get(path)`), `buildJointOverrides()`, internal `emitCss()`, `composeProjectCss()`.
- 5953b56: Eliminate 11 of 13 `as string` / `as number` casts working around `noUncheckedIndexedAccess` via proper narrowing. Partial close of #835.
- a7025fe: Collapse `JointOverrides` from `ReadonlyMap` to `ReadonlyArray<[string, JointOverride]>`, removing Map↔array marshaling on the wire boundary. Closes #866
- 09d957f: Route non-core `Project.permutations` / `permutationsResolved` read sites (MCP tools, integrations, addon preset, blocks `use-project`) through `cells` / `resolveAt` / `varianceByPath` / `defaultTuple`. Part 1 of 3 for #815.
- 63eb55a: Drop the last `as unknown as` cast in `preview.tsx` by structurally aligning `VirtualTokenShape` with `buildResolveAt`'s return. Closes #863
- 96cb51d: Addon preset calls `loadProject` once at startup and shares it with codegen + the Vite plugin's first render via an optional `initialProject` field. Closes #838
- fedef53: Extract the duplicated wire-snapshot helper into a `core/snapshot-for-wire` subpath (`SnapshotForWire`, `SlimListedToken`, `snapshotForWire`). First half of #819.
- Updated dependencies [d54dd78]
- Updated dependencies [afaebb8]
- Updated dependencies [a310586]
- Updated dependencies [182e82d]
- Updated dependencies [b962d1f]
- Updated dependencies [b8372c1]
- Updated dependencies [808d146]
- Updated dependencies [a01887f]
- Updated dependencies [40616f8]
- Updated dependencies [0def2d3]
- Updated dependencies [fe5fa59]
- Updated dependencies [a455b2b]
- Updated dependencies [a2e3971]
- Updated dependencies [144e07d]
- Updated dependencies [158f2e1]
- Updated dependencies [444433e]
- Updated dependencies [fa3878b]
- Updated dependencies [de4cc3d]
- Updated dependencies [0f10c72]
- Updated dependencies [5cf90c2]
- Updated dependencies [5953b56]
- Updated dependencies [8fbe3e9]
- Updated dependencies [a7025fe]
- Updated dependencies [bd6a031]
- Updated dependencies [09d957f]
- Updated dependencies [570211b]
- Updated dependencies [63eb55a]
- Updated dependencies [1c84b01]
- Updated dependencies [fedef53]
- Updated dependencies [a2a0c61]
- Updated dependencies [575ccb6]
- Updated dependencies [b1befb6]
- Updated dependencies [d8a8bdf]
- Updated dependencies [686c5b0]
  - @unpunnyfuns/swatchbook-core@0.56.0
  - @unpunnyfuns/swatchbook-blocks@0.56.0
  - @unpunnyfuns/swatchbook-switcher@0.56.0

## 0.55.0

### Minor Changes

- 674944b: Expose `buildResolveAt` via the new `core/resolve-at` subpath; blocks consume `resolveAt(activeTuple)` instead of indexing `permutationsResolved`, with `ProjectData.resolveAt` exposed for per-tuple consumers.
- 905161d: Drop `projectCss` / `emit.ts` / `emitTypes` from core, the `AddonOptions.emitMode` option, and `composeProjectCss`; `emitAxisProjectedCss` is the single emitter. Breaking for consumers importing `projectCss` or setting `emitMode: 'cartesian'`.
- af73dc4: Lift `resolveAt` to the preview decorator (built once per iframe) and ship it through `SwatchbookContext`; drop wire-shipped `permutations` / `permutationsResolved` / `defaultPermutation`. Closes #793

### Patch Changes

- e161fdb: Index permutations by canonical tuple key once per snapshot, exposed as `permutationNameForTuple(tuple)`; AxisVariance grid drops per-cell `permutations.find` scans.
- 905161d: Rewrite the joint-overrides build to probe via `resolver.apply` directly, returning `overrides` + `jointTouching`; fixes a false-positive touched-axis class. (Internal.)
- 9de9db9: Layered loader enumerates `Σ(axes × contexts)` singleton tuples instead of `Π(contexts)` cartesian; remove the `Config.maxPermutations` guard, `cartesianSize()`, `permutationGuardDiagnostic()`, `DEFAULT_MAX_PERMUTATIONS`, and the `swatchbook/permutations` diagnostic. Migration: drop `maxPermutations` from config.
- af73dc4: Resolver loader enumerates only singletons (no `resolver.listPermutations()`); `Project.cells` stores delta cells for non-default contexts. Remove `resolvePermutation()` + `ResolvedPermutation`. `Config.maxPermutations` documented as layered-only.
- f09066f: MCP + integrations switch from indexing `permutationsResolved[name]` to `project.resolveAt(tuple)`, MCP mapping theme names via an O(1) `tupleByName` map.
- f1cf2db: Add `Project.cells` / `jointOverrides` / `defaultTuple` / `resolveAt(tuple)` alongside the cartesian shape (additive); `resolveAt` is exactly equivalent to the cartesian map for every fixture tuple at any joint arity.
- d29813e: Add `Project.varianceByPath` caching per-token `AxisVarianceResult` at load time for O(1) lookup; smart-emitter Phase 2 and MCP `get_axis_variance` read from it.
- 5178532: Ship `cells` / `jointOverrides` / `varianceByPath` / `defaultTuple` over the virtual module and HMR snapshot (additive); AxisVariance block uses O(1) `varianceByPath[path]`.
- Updated dependencies [674944b]
- Updated dependencies [e161fdb]
- Updated dependencies [905161d]
- Updated dependencies [0932217]
- Updated dependencies [9de9db9]
- Updated dependencies [af73dc4]
- Updated dependencies [a2f776e]
- Updated dependencies [f09066f]
- Updated dependencies [f1cf2db]
- Updated dependencies [d29813e]
- Updated dependencies [e170124]
- Updated dependencies [83224fb]
- Updated dependencies [5178532]
  - @unpunnyfuns/swatchbook-core@0.55.0
  - @unpunnyfuns/swatchbook-blocks@0.55.0
  - @unpunnyfuns/swatchbook-switcher@0.55.0

## 0.54.0

### Minor Changes

- 8fb128c: Add `emitMode: 'cartesian' | 'projected'` (default `'projected'`); the smart axis-projected emitter backs the addon's virtual-module `css` export.
- 31999ef: Remove the unused `permutations` prop from `<ThemeSwitcher>` and the `SwitcherPermutation` type from public exports.
- 7b4225a: Add `emitAxisProjectedCss` as an opt-in alternative to `emitCss` / `projectCss`, emitting a `:root` baseline plus per-axis-cell delta blocks that compose via cascade.
- 5ed6b04: Rewrite `emitAxisProjectedCss` to route per-token between projection and compound selectors via `analyzeProjectVariance`, spec-faithful for any resolver including joint-variant projects. Signature → `(project, options)`.
- 812676f: Add internal `analyzeProjectVariance(project)` classifying every token (baseline-only / single-axis / orthogonal-after-probe / joint-variant). Analysis only.

### Patch Changes

- ded154d: Correct the orthogonality framing on `emitAxisProjectedCss`: non-orthogonal modifiers are spec-permitted, projection is a lossy size optimization, cartesian is the spec-faithful default. Docs only.
- Updated dependencies [8fb128c]
- Updated dependencies [31999ef]
- Updated dependencies [7b4225a]
- Updated dependencies [ded154d]
- Updated dependencies [5ed6b04]
- Updated dependencies [812676f]
  - @unpunnyfuns/swatchbook-core@0.54.0
  - @unpunnyfuns/swatchbook-blocks@0.54.0
  - @unpunnyfuns/swatchbook-switcher@0.54.0

## 0.53.0

### Patch Changes

- Updated dependencies [6d0919f]
- Updated dependencies [33de453]
- Updated dependencies [3be6285]
  - @unpunnyfuns/swatchbook-blocks@0.53.0
  - @unpunnyfuns/swatchbook-core@0.53.0
  - @unpunnyfuns/swatchbook-switcher@0.53.0

## 0.52.0

### Patch Changes

- 27b3f69: A11y polish: addon toolbar trigger gets `aria-haspopup="dialog"` + `aria-expanded`; switcher root switches `role="menu"` → `role="group"` with a label. First slice of #707.
- ac436d1: Add unit coverage for `useToken`, `dataAttr`, `ColorFormatSelector` (16 → 30 tests) plus the jsdom + Testing Library scaffold.
- 9e9f635: Align the public export surface with the reference docs: retract `emitTypes` / `emitCss` / `EmitCssOptions` / `emitViaTerrazzo` (+ types) / `dataAttr` from core; document the surface that was always public.
- 00a1bf7: Make blocks' `Virtual*Shape` types aliases of core's authoritative `Axis` / `Permutation` / `Diagnostic` / `Preset`; tighten two array fields to readonly; add `cssVarAsNumber` + `SwatchbookGlobals` / `StoryParameters` helpers dropping scattered casts.
- Updated dependencies [27b3f69]
- Updated dependencies [9e9f635]
- Updated dependencies [00a1bf7]
  - @unpunnyfuns/swatchbook-switcher@0.52.0
  - @unpunnyfuns/swatchbook-core@0.52.0
  - @unpunnyfuns/swatchbook-blocks@0.52.0

## 0.51.1

### Patch Changes

- 9da2687: Ship root-level `manager.js` / `preset.js` / `preview.js` shims for tools that resolve entrypoints by filename join, bypassing `exports`.
  - @unpunnyfuns/swatchbook-core@0.51.1
  - @unpunnyfuns/swatchbook-blocks@0.51.1
  - @unpunnyfuns/swatchbook-switcher@0.51.1

## 0.51.0

### Patch Changes

- Updated dependencies [b087e60]
  - @unpunnyfuns/swatchbook-core@0.51.0
  - @unpunnyfuns/swatchbook-blocks@0.51.0
  - @unpunnyfuns/swatchbook-switcher@0.51.0

## 0.50.0

### Minor Changes

- 0b14715: Rename the cartesian-product surface `themes` → `permutations` across the public API (`Project.themes` → `permutations`, `resolveTheme()` → `resolvePermutation()`, `Theme` → `Permutation`, `ThemeContext` → `PermutationContext`, etc.); drop the legacy `parameters.swatchbook.theme` reader and `globals.swatchbookTheme`; add `Config.maxPermutations` guard (default 1024) against pathological resolver enumeration. `data-<prefix>-theme`, `ThemeSwitcher`, and the package name are unchanged.

### Patch Changes

- Updated dependencies [c9b31ed]
- Updated dependencies [c53cef9]
- Updated dependencies [0b14715]
  - @unpunnyfuns/swatchbook-core@0.50.0
  - @unpunnyfuns/swatchbook-blocks@0.50.0
  - @unpunnyfuns/swatchbook-switcher@0.50.0

## 0.20.6

### Patch Changes

- 5e93db0: `sideEffects` lists `./dist/preview.mjs` (it side-effect-imports a virtual module); promote `@storybook/react-vite` + `vite` to peerDependencies.
- Updated dependencies [a333b06]
- Updated dependencies [74536c8]
  - @unpunnyfuns/swatchbook-blocks@0.20.6
  - @unpunnyfuns/swatchbook-switcher@0.20.6
  - @unpunnyfuns/swatchbook-core@0.20.6

## 0.20.5

### Patch Changes

- Updated dependencies [9bdd8da]
- Updated dependencies [198d331]
  - @unpunnyfuns/swatchbook-blocks@0.20.5
  - @unpunnyfuns/swatchbook-switcher@0.20.5
  - @unpunnyfuns/swatchbook-core@0.20.5

## 0.20.4

### Patch Changes

- 372c3ec: Rewrite the addon README intro to read standalone on npm and spell out the re-export relationship with blocks + switcher.
  - @unpunnyfuns/swatchbook-core@0.20.4
  - @unpunnyfuns/swatchbook-blocks@0.20.4
  - @unpunnyfuns/swatchbook-switcher@0.20.4

## 0.20.3

### Patch Changes

- Updated dependencies [dcdb9ee]
  - @unpunnyfuns/swatchbook-core@0.20.3
  - @unpunnyfuns/swatchbook-blocks@0.20.3
  - @unpunnyfuns/swatchbook-switcher@0.20.3

## 0.20.2

### Patch Changes

- Updated dependencies [d0e2fc8]
  - @unpunnyfuns/swatchbook-blocks@0.20.2
  - @unpunnyfuns/swatchbook-core@0.20.2
  - @unpunnyfuns/swatchbook-switcher@0.20.2

## 0.20.1

### Patch Changes

- Updated dependencies [d1ddb2e]
  - @unpunnyfuns/swatchbook-blocks@0.20.1
  - @unpunnyfuns/swatchbook-core@0.20.1
  - @unpunnyfuns/swatchbook-switcher@0.20.1

## 0.20.0

### Patch Changes

- Updated dependencies [33f17a1]
  - @unpunnyfuns/swatchbook-blocks@0.20.0
  - @unpunnyfuns/swatchbook-core@0.20.0
  - @unpunnyfuns/swatchbook-switcher@0.20.0

## 0.19.9

### Patch Changes

- 2444c4e: Rework every package README to the docs-intro register (human-register opener, detail pushed to the docs site); total README lines ~700 → ~370.
- Updated dependencies [2444c4e]
  - @unpunnyfuns/swatchbook-blocks@0.19.9
  - @unpunnyfuns/swatchbook-core@0.19.9
  - @unpunnyfuns/swatchbook-switcher@0.19.9

## 0.19.8

### Patch Changes

- a753766: Rework every package README to the docs-intro register; total README lines ~700 → ~370.
- Updated dependencies [a753766]
  - @unpunnyfuns/swatchbook-blocks@0.19.8
  - @unpunnyfuns/swatchbook-core@0.19.8
  - @unpunnyfuns/swatchbook-switcher@0.19.8

## 0.19.7

### Patch Changes

- Updated dependencies [74f57dc]
  - @unpunnyfuns/swatchbook-core@0.19.7
  - @unpunnyfuns/swatchbook-blocks@0.19.7
  - @unpunnyfuns/swatchbook-switcher@0.19.7

## 0.19.6

### Patch Changes

- Updated dependencies [d8937d3]
- Updated dependencies [d8937d3]
  - @unpunnyfuns/swatchbook-core@0.19.6
  - @unpunnyfuns/swatchbook-blocks@0.19.6
  - @unpunnyfuns/swatchbook-switcher@0.19.6

## 0.19.5

### Patch Changes

- Updated dependencies [380435c]
- Updated dependencies [380435c]
  - @unpunnyfuns/swatchbook-core@0.19.5
  - @unpunnyfuns/swatchbook-blocks@0.19.5
  - @unpunnyfuns/swatchbook-switcher@0.19.5

## 0.19.4

### Patch Changes

- Updated dependencies [6d76e77]
  - @unpunnyfuns/swatchbook-core@0.19.4
  - @unpunnyfuns/swatchbook-blocks@0.19.4
  - @unpunnyfuns/swatchbook-switcher@0.19.4

## 0.19.3

### Patch Changes

- Updated dependencies [0e1ec9e]
  - @unpunnyfuns/swatchbook-core@0.19.3
  - @unpunnyfuns/swatchbook-blocks@0.19.3
  - @unpunnyfuns/swatchbook-switcher@0.19.3

## 0.19.2

### Patch Changes

- Updated dependencies [b876729]
  - @unpunnyfuns/swatchbook-core@0.19.2
  - @unpunnyfuns/swatchbook-blocks@0.19.2
  - @unpunnyfuns/swatchbook-switcher@0.19.2

## 0.19.1

### Patch Changes

- Updated dependencies [3b1ff9e]
  - @unpunnyfuns/swatchbook-core@0.19.1
  - @unpunnyfuns/swatchbook-blocks@0.19.1
  - @unpunnyfuns/swatchbook-switcher@0.19.1

## 0.19.0

### Patch Changes

- Updated dependencies [ba41ead]
- Updated dependencies [785486c]
- Updated dependencies [9fde68e]
- Updated dependencies [91c9901]
- Updated dependencies [40f3a68]
- Updated dependencies [ca1e52a]
- Updated dependencies [52a5660]
- Updated dependencies [785486c]
  - @unpunnyfuns/swatchbook-core@0.19.0
  - @unpunnyfuns/swatchbook-blocks@0.19.0
  - @unpunnyfuns/swatchbook-switcher@0.19.0

## 0.18.0

### Minor Changes

- 44483af: Adopt `@terrazzo/plugin-token-listing` as the authoritative per-token metadata source; `loadProject` attaches a path-indexed `listing` map (`names.css`, `previewValue`, original value, `source.loc`). `ColorTable` reads CSS var strings from the listing; the listing slice ships through the virtual module + HMR channel.

### Patch Changes

- Updated dependencies [bc67608]
- Updated dependencies [9496c82]
- Updated dependencies [44483af]
- Updated dependencies [20909fa]
- Updated dependencies [dfe4d0b]
  - @unpunnyfuns/swatchbook-blocks@0.18.0
  - @unpunnyfuns/swatchbook-core@0.18.0
  - @unpunnyfuns/swatchbook-switcher@0.18.0

## 0.17.0

### Patch Changes

- Updated dependencies [ef944c5]
  - @unpunnyfuns/swatchbook-blocks@0.17.0
  - @unpunnyfuns/swatchbook-core@0.17.0
  - @unpunnyfuns/swatchbook-switcher@0.17.0

## 0.16.0

### Patch Changes

- Updated dependencies [fba6841]
- Updated dependencies [c73585a]
  - @unpunnyfuns/swatchbook-blocks@0.16.0
  - @unpunnyfuns/swatchbook-core@0.16.0
  - @unpunnyfuns/swatchbook-switcher@0.16.0

## 0.15.0

### Patch Changes

- Updated dependencies [e702b29]
  - @unpunnyfuns/swatchbook-core@0.15.0
  - @unpunnyfuns/swatchbook-blocks@0.15.0
  - @unpunnyfuns/swatchbook-switcher@0.15.0

## 0.14.1

### Patch Changes

- 3ff8741: Add unit tests for the integration-side-effects aggregate virtual module (resolveId mapping, empty bodies, auto-inject filtering, fall-through).
- Updated dependencies [b5976cd]
  - @unpunnyfuns/swatchbook-core@0.14.1
  - @unpunnyfuns/swatchbook-blocks@0.14.1
  - @unpunnyfuns/swatchbook-switcher@0.14.1

## 0.14.0

### Minor Changes

- 171c9aa: Auto-inject CSS-side-effect integrations into the preview via `SwatchbookIntegration.virtualModule.autoInject: true` and an aggregate `virtual:swatchbook/integration-side-effects` module; tailwind opts in, dropping consumers' explicit import.

### Patch Changes

- Updated dependencies [249e448]
- Updated dependencies [171c9aa]
  - @unpunnyfuns/swatchbook-blocks@0.14.0
  - @unpunnyfuns/swatchbook-core@0.14.0
  - @unpunnyfuns/swatchbook-switcher@0.14.0

## 0.13.1

### Patch Changes

- Updated dependencies [3ce116a]
  - @unpunnyfuns/swatchbook-blocks@0.13.1
  - @unpunnyfuns/swatchbook-core@0.13.1
  - @unpunnyfuns/swatchbook-switcher@0.13.1

## 0.13.0

### Minor Changes

- 19d9948: Display-side integration plugin system: the Vite plugin iterates an `integrations: SwatchbookIntegration[]` option serving each integration's virtual module; first integration `@unpunnyfuns/swatchbook-integrations/tailwind` aliases Tailwind v4 scales to project tokens via `virtual:swatchbook/tailwind.css`.

### Patch Changes

- e9ce3ed: Add README for `@unpunnyfuns/swatchbook-integrations` (the two subpaths, wiring, the `SwatchbookIntegration` contract, scope boundaries).
- 8fe014a: Add `@unpunnyfuns/swatchbook-integrations/css-in-js` subpath contributing `virtual:swatchbook/theme`, a typed JS accessor of `var(--…)` references for styled-components / emotion / ThemeProviders.
- Updated dependencies [018f518]
- Updated dependencies [ecc4e74]
- Updated dependencies [fea3791]
- Updated dependencies [34a71e7]
- Updated dependencies [4349d23]
- Updated dependencies [f2914ae]
- Updated dependencies [f03161f]
- Updated dependencies [a6d6f97]
- Updated dependencies [851d791]
- Updated dependencies [74e755c]
  - @unpunnyfuns/swatchbook-core@0.13.0
  - @unpunnyfuns/swatchbook-blocks@0.13.0
  - @unpunnyfuns/swatchbook-switcher@0.13.0

## 0.12.0

### Patch Changes

- Updated dependencies [1cc3eee]
  - @unpunnyfuns/swatchbook-blocks@0.12.0
  - @unpunnyfuns/swatchbook-core@0.12.0
  - @unpunnyfuns/swatchbook-switcher@0.12.0

## 0.11.6

### Patch Changes

- Updated dependencies [4fd054c]
- Updated dependencies [3cff041]
- Updated dependencies [77c5f23]
  - @unpunnyfuns/swatchbook-blocks@0.11.6
  - @unpunnyfuns/swatchbook-core@0.11.6
  - @unpunnyfuns/swatchbook-switcher@0.11.6

## 0.11.5

### Patch Changes

- Updated dependencies [fbcbf6c]
  - @unpunnyfuns/swatchbook-blocks@0.11.5
  - @unpunnyfuns/swatchbook-core@0.11.5
  - @unpunnyfuns/swatchbook-switcher@0.11.5

## 0.11.4

### Patch Changes

- Updated dependencies [58853c3]
  - @unpunnyfuns/swatchbook-blocks@0.11.4
  - @unpunnyfuns/swatchbook-core@0.11.4
  - @unpunnyfuns/swatchbook-switcher@0.11.4

## 0.11.3

### Patch Changes

- Updated dependencies [c50f0ab]
- Updated dependencies [c50f0ab]
  - @unpunnyfuns/swatchbook-blocks@0.11.3
  - @unpunnyfuns/swatchbook-core@0.11.3
  - @unpunnyfuns/swatchbook-switcher@0.11.3

## 0.11.2

### Patch Changes

- Updated dependencies [ad92a1a]
- Updated dependencies [b1102c8]
  - @unpunnyfuns/swatchbook-blocks@0.11.2
  - @unpunnyfuns/swatchbook-core@0.11.2
  - @unpunnyfuns/swatchbook-switcher@0.11.2

## 0.11.1

### Patch Changes

- 8de4d5d: Drop the removed Design Tokens panel from the addon README; rewrite the intro to describe the current toolbar + re-export surface.
- a294673: Restore the `swatchbook-*` prefix in each package README's title header so npm shows context.
- Updated dependencies [b0ce33e]
- Updated dependencies [a294673]
  - @unpunnyfuns/swatchbook-blocks@0.11.1
  - @unpunnyfuns/swatchbook-core@0.11.1
  - @unpunnyfuns/swatchbook-switcher@0.11.1

## 0.11.0

### Patch Changes

- Updated dependencies [4d6a946]
- Updated dependencies [50e5d3a]
- Updated dependencies [60a9c76]
- Updated dependencies [da22d9e]
  - @unpunnyfuns/swatchbook-blocks@0.11.0
  - @unpunnyfuns/swatchbook-switcher@0.11.0
  - @unpunnyfuns/swatchbook-core@0.11.0

## 0.10.2

### Patch Changes

- Updated dependencies [9aaad81]
  - @unpunnyfuns/swatchbook-blocks@0.10.2
  - @unpunnyfuns/swatchbook-core@0.10.2
  - @unpunnyfuns/swatchbook-switcher@0.10.2

## 0.10.1

### Patch Changes

- Updated dependencies [548b041]
- Updated dependencies [9722153]
- Updated dependencies [c1e6b98]
  - @unpunnyfuns/swatchbook-blocks@0.10.1
  - @unpunnyfuns/swatchbook-core@0.10.1
  - @unpunnyfuns/swatchbook-switcher@0.10.1

## 0.10.0

### Patch Changes

- @unpunnyfuns/swatchbook-core@0.10.0
- @unpunnyfuns/swatchbook-blocks@0.10.0
- @unpunnyfuns/swatchbook-switcher@0.10.0

## 0.9.0

### Minor Changes

- d528fe2: Addon is now a one-stop meta package, re-exporting every public API from blocks + switcher on the main `.` entry (subpath entries unchanged). Re-exports stay external so dist size and tree-shaking are unaffected.

### Patch Changes

- @unpunnyfuns/swatchbook-core@0.9.0
- @unpunnyfuns/swatchbook-blocks@0.9.0
- @unpunnyfuns/swatchbook-switcher@0.9.0

## 0.8.0

### Minor Changes

- cd64451: Partial HMR for token edits: saving a token file re-renders the preview in place (toolbar state, args, scroll, overlays survive) via a custom `swatchbook/tokens-updated` HMR event + a `useTokenSnapshot()` hook, instead of a full reload.

### Patch Changes

- cd64451: Pick up token edits when tokens live in a sibling workspace package: force an initial `refresh()` in `configureServer` so `sourceFiles` is populated, and watch each source file via `node:fs.watch` instead of the root-constrained Vite watcher.
- Updated dependencies [cd64451]
  - @unpunnyfuns/swatchbook-blocks@0.8.0
  - @unpunnyfuns/swatchbook-core@0.8.0
  - @unpunnyfuns/swatchbook-switcher@0.8.0

## 0.7.0

### Patch Changes

- cecfdff: Extract the theme-switcher popover into a standalone `@unpunnyfuns/swatchbook-switcher` package (compiled classic JSX for the manager bundle); the addon's `AxesToolbar` composes `<ThemeSwitcher>`. Ships in the fixed-version group.
- 0240cb4: Pick up token edits when tokens live in a sibling workspace package: force an initial `refresh()` in `configureServer` and watch each source file via `node:fs.watch` instead of the root-constrained Vite watcher.
- Updated dependencies [a9d1a1c]
- Updated dependencies [94b1b3e]
- Updated dependencies [cecfdff]
- Updated dependencies [b947c99]
- Updated dependencies [e571197]
- Updated dependencies [887cb0a]
  - @unpunnyfuns/swatchbook-core@0.7.0
  - @unpunnyfuns/swatchbook-switcher@0.7.0
  - @unpunnyfuns/swatchbook-blocks@0.7.0

## 0.6.2

### Patch Changes

- Updated dependencies [97a32bb]
- Updated dependencies [1971275]
- Updated dependencies [97a32bb]
- Updated dependencies [97a32bb]
- Updated dependencies [1b5989c]
  - @unpunnyfuns/swatchbook-core@0.6.2
  - @unpunnyfuns/swatchbook-blocks@0.6.2

## 0.6.1

### Patch Changes

- Updated dependencies [6a142ee]
- Updated dependencies [e708940]
  - @unpunnyfuns/swatchbook-core@0.6.1
  - @unpunnyfuns/swatchbook-blocks@0.6.1

## 0.6.0

### Patch Changes

- Updated dependencies [4aeb6ab]
- Updated dependencies [5ac3528]
  - @unpunnyfuns/swatchbook-blocks@0.6.0
  - @unpunnyfuns/swatchbook-core@0.6.0

## 0.5.0

### Minor Changes

- d565fcd: Flat token paths organized by DTCG `$type` at the root (no `ref` / `sys` / `cmp` tier prefix); CSS emission and `DEFAULT_CHROME_MAP` follow the flat paths. Reference + starter fixtures demonstrate the shape.

### Patch Changes

- Updated dependencies [d565fcd]
  - @unpunnyfuns/swatchbook-core@0.5.0
  - @unpunnyfuns/swatchbook-blocks@0.5.0

## 0.4.0

### Minor Changes

- 01fdcb0: Chrome config with hard-coded literal defaults: blocks read ten chrome vars in a fixed `--swatchbook-*` namespace (independent of `cssVarPrefix`), always declared to light-mode literals; supply a `chrome` map to wire roles to your tokens. Exports `CHROME_ROLES` / `ChromeRole` / `DEFAULT_CHROME_MAP`. Breaking (blocks internals): `chromeAliases()` and `CHROME_VARS` removed.

### Patch Changes

- Updated dependencies [01fdcb0]
  - @unpunnyfuns/swatchbook-core@0.4.0
  - @unpunnyfuns/swatchbook-blocks@0.4.0

## 0.3.0

### Minor Changes

- 8e89d8d: Add `<Diagnostics />` block rendering load diagnostics as a collapsible severity-colored list, auto-opening on errors/warnings.
- 3d2d4bd: Breaking: remove the addon's Design Tokens panel (compose `<Diagnostics />` + `<TokenNavigator />` + `<TokenTable />` instead); `PANEL_ID` removed.
- 3fb0acf: List-style blocks: remove the `$type`-name `filter` default (fixed empty renders for differently-pathed tokens) and add `sortBy` / `sortDir` props.
- e6dd438: Breaking: `<TokenTable />` redesign to a compact `Path | Value` two-column layout with a click-to-open `<TokenDetail>` slide-over; `showVar` removed, `onSelect(path)` suppresses the built-in drawer.

### Patch Changes

- a82552f: Each block wrapper carries a `data-swatchbook-block` marker and a scoped `revert-layer` stylesheet neutralizing `.sbdocs` element styles; no `<Unstyled>` wrapper needed on MDX.
- a2b5fcc: Unify block chrome onto named constants in `internal/styles` and a shared `EmptyState` component instead of repeated inline `var(--sb-*)` strings.
- c6aab6d: Route one-line value strings across every block through a single `formatTokenValue` helper honoring the color-format dropdown, with dedicated stringifications for typography / transition / cubicBezier / dimension / fontFamily.
- Updated dependencies [a82552f]
- Updated dependencies [a2b5fcc]
- Updated dependencies [8e89d8d]
- Updated dependencies [c6aab6d]
- Updated dependencies [3d2d4bd]
- Updated dependencies [3fb0acf]
- Updated dependencies [e6dd438]
  - @unpunnyfuns/swatchbook-blocks@0.3.0
  - @unpunnyfuns/swatchbook-core@0.3.0

## 0.2.2

### Patch Changes

- 9a775be: Tighten HMR watch-path matching: require a path-separator boundary and use `picomatch.scan` for the watch root (handles brace expansion + nested globstars).
- cdf37dc: Add the missing `chromeAliases` spread to `ColorPalette`'s success-state wrapper so non-`sb` prefixes don't show fallback chrome colors.
- 416d5b7: Surface two silent misconfigurations as `warn` diagnostics: `swatchbook/resolver` (modifier with no default and no contexts) and `swatchbook/project` (`disabledAxes` filtered out every theme).
- Updated dependencies [9a775be]
- Updated dependencies [cdf37dc]
- Updated dependencies [416d5b7]
  - @unpunnyfuns/swatchbook-core@0.2.2
  - @unpunnyfuns/swatchbook-blocks@0.2.2

## 0.2.1

### Patch Changes

- e86d414: Fix block chrome for any `cssVarPrefix` other than `sb`: each block wrapper spreads a CSS custom-property alias layer redirecting `--sb-*` names to the project's prefix.
- Updated dependencies [e86d414]
  - @unpunnyfuns/swatchbook-blocks@0.2.1
  - @unpunnyfuns/swatchbook-core@0.2.1

## 0.2.0

### Minor Changes

- 2f733b5: Breaking: prefix `data-*` attributes with `cssVarPrefix` (`[data-<prefix>-mode="Dark"]`); default prefix becomes `swatch`, set `cssVarPrefix: ''` for the bare form. Adds `dataAttr(prefix, key)` export. Docs reframed: swatchbook is a documentation tool, not a runtime theme-switcher.

### Patch Changes

- da9ac3e: Fix two toolbar-popover papercuts: preview-iframe clicks now close the popover (via a channel mousedown event), and the toolbar no longer sticks in "loading…" when the manager mounts late (manager sends `INIT_REQUEST`).
- Updated dependencies [2f733b5]
  - @unpunnyfuns/swatchbook-core@0.2.0
  - @unpunnyfuns/swatchbook-blocks@0.2.0

## 0.1.5

### Patch Changes

- 51c9b7e: Add `aria-label="Search tokens"` to the Design Tokens panel search input (WCAG 4.1.2).
- 89d48a1: Declare `"sideEffects": false` on all three published packages for more aggressive consumer tree-shaking.
- Updated dependencies [d5f2a03]
- Updated dependencies [89d48a1]
  - @unpunnyfuns/swatchbook-blocks@0.1.5
  - @unpunnyfuns/swatchbook-core@0.1.5

## 0.1.4

### Patch Changes

- be1ee1f: Tidy npm keywords: drop `storybook-addon` from blocks, add `design` / `style` to the addon.
- df29138: Fix the toolbar popover not closing on outside click by adding a document-level `mousedown` listener while open.
- Updated dependencies [be1ee1f]
  - @unpunnyfuns/swatchbook-blocks@0.1.4
  - @unpunnyfuns/swatchbook-core@0.1.4

## 0.1.3

### Patch Changes

- e809013: Fix the toolbar stuck in `loading…` on MDX docs pages by hoisting `broadcastInit()` + `ensureStylesheet()` to the module-level installer so they run on preview load regardless of decorator state.
- Updated dependencies [34e6255]
- Updated dependencies [04c9c2f]
- Updated dependencies [5dd94fe]
  - @unpunnyfuns/swatchbook-blocks@0.1.3
  - @unpunnyfuns/swatchbook-core@0.1.3

## 0.1.2

### Patch Changes

- e298dc3: Fix axis switching on MDX docs pages by writing `data-<axis>` attributes to `<html>` from a module-level channel subscription instead of inside the story wrapper.
- Updated dependencies [e298dc3]
  - @unpunnyfuns/swatchbook-blocks@0.1.2
  - @unpunnyfuns/swatchbook-core@0.1.2

## 0.1.1

### Patch Changes

- 76456b6: Fix the addon `package.json` `storybook.icon` URL to point at the committed PNG so the addon-catalog tile renders.
  - @unpunnyfuns/swatchbook-core@0.1.1
  - @unpunnyfuns/swatchbook-blocks@0.1.1

## 0.1.0

### Minor Changes

- 735150a: Resolve theme selection from an axis tuple rather than a composed name: new `swatchbookAxes` global + `parameters.swatchbook.axes` override, one `data-<axisName>` attribute per axis, and an `AxesContext` + `useActiveAxes()` hook.
- 943fda9: Add a color-format switcher (`swatchbookColorFormat` global + toolbar dropdown) across `TokenTable` / `TokenDetail` / `ColorPalette`, routing colors through `formatColor()` (hex/rgb/hsl/oklch/raw); display only.
- 3cffe67: Consolidate the toolbar into a single icon button opening one popover (presets + per-axis pickers + color-format), staying open across picks.
- 1d77100: Consolidate the tokens + diagnostics panels into one `Design Tokens` panel (hierarchical token tree + collapsible diagnostics section); `PANEL_TOKENS_TAB` / `PANEL_DIAGNOSTICS_TAB` removed for `PANEL_ID = 'swatchbook/design-tokens'`.
- 5072345: Add `Config.disabledAxes?: string[]` pinning declared axes to their default context across toolbar, CSS emission, and enumeration; unknown names surface as `warn` diagnostics. Filtered names land on `Project.disabledAxes`.
- 0cb84fd: Drop the explicit-layers theming input: the DTCG 2025.10 resolver is the sole theming input. `Config.themes`, `ThemeConfig`, `resolveThemingMode`, and the virtual module's `themingMode` are gone.
- 6c7bfe5: Drop Tokens Studio `$themes` manifest support: `Config.manifest` removed, `resolveThemingMode` returns `'layered' | 'resolver'`, `manifestPath` no longer exported.
- 26fa690: Inline `options.config` in `.storybook/main.ts` is the documented default (no separate config file); `options.configPath` still supported. No API change.
- 48bf3e5: Breaking: `SwatchbookProvider` / `SwatchbookContext` / `ThemeContext` / `AxesContext` / the hooks / the `Virtual*Shape` / `ProjectSnapshot` types now live exclusively in `@unpunnyfuns/swatchbook-blocks`. Closes #202
- 05b38dd: Toolbar renders one dropdown per modifier axis (combining into any valid permutation) instead of a flat list of composed names; updates `swatchbookAxes` + `swatchbookTheme` atomically. `alt+T` cycles the primary axis.
- 37933a3: `Config.tokens` is now optional when `config.resolver` is set (resolver `$ref` targets determine load; `Project.sourceFiles` exposes touched files for HMR). Plain-parse / layered still require `tokens`; omitting all three throws.
- c1a8c71: Expose modifier axes as first-class `Project.axes: Axis[]` (contexts, default, description, source); add a `permutationID(input)` utility; virtual module now exports `axes`.
- 92d5ae6: Introduce `SwatchbookProvider` + `useSwatchbookData` + `ProjectSnapshot` for framework-free block rendering (plain React, tests, non-Storybook docs); the preview decorator mounts the provider automatically.
- 2d94d76: The `tokens-reference` fixture gains a `contrast` axis (`Normal` / `High`) composing with `mode` + `brand` for 8 themes, plus an `A11y High Contrast` preset.
- b29dd7c: Tokens panel + `TokenDetail` are now axis-tuple aware: panel reads the active tuple with a per-axis indicator; `TokenDetail` collapses constant tokens, renders 1-axis tables or 2-axis matrices; `useProject()` returns `activeAxes` + `axes`.
- 04b3f44: Named tuple presets: `defineSwatchbookConfig({ presets })` takes ordered `{ name, axes, description? }` entries (omitted axes fall back to default), validated at load with `warn` diagnostics; toolbar renders presets as quick-select pills with a modified-marker dot.

### Patch Changes

- f14083a: Addon UI polish: restore the yinyang toolbar icon, drop the "Swatchbook" label, clear lingering `:focus` outlines, move Diagnostics to the top of the panel. Closes #219 and #220
- 4ca9bb3: Align the addon's `storybook` peerDependency range with blocks (`^10.3.5`).
- 226b34e: Kill the pill's stray border color after deselection by switching `OPTION_PILL_BASE` from the `border` shorthand to `borderWidth` / `borderStyle` / `borderColor` longhands.
- 37774f7: Kill the stray focus ring stuck on previously-clicked toolbar pills by adding `boxShadow: 'none'` to the pill base.
- d3e2b18: Stop toolbar pills taking focus on mouse click via `onMouseDown: preventDefault`; keyboard tabbing still focuses normally.
- 1986a0f: Add standard npm publish metadata (`license`, `repository`, `homepage`, `bugs`, `author`, `keywords`) to all three published packages.
- Updated dependencies [4ca9bb3]
- Updated dependencies [943fda9]
- Updated dependencies [3741dc7]
- Updated dependencies [c593297]
- Updated dependencies [7a631dc]
- Updated dependencies [9d862a3]
- Updated dependencies [dfb5ec6]
- Updated dependencies [5072345]
- Updated dependencies [0cb84fd]
- Updated dependencies [6c7bfe5]
- Updated dependencies [bdcc784]
- Updated dependencies [954c26b]
- Updated dependencies [9b5ecdc]
- Updated dependencies [e091420]
- Updated dependencies [48bf3e5]
- Updated dependencies [8db913b]
- Updated dependencies [78ef794]
- Updated dependencies [d45d5da]
- Updated dependencies [f5ccc4d]
- Updated dependencies [37933a3]
- Updated dependencies [abf657d]
- Updated dependencies [c1a8c71]
- Updated dependencies [1986a0f]
- Updated dependencies [4737535]
- Updated dependencies [1434e4e]
- Updated dependencies [28b2473]
- Updated dependencies [92d5ae6]
- Updated dependencies [4a986d8]
- Updated dependencies [2f5bb68]
- Updated dependencies [0ec7ff3]
- Updated dependencies [881038e]
- Updated dependencies [b29dd7c]
- Updated dependencies [04b3f44]
  - @unpunnyfuns/swatchbook-blocks@0.1.0
  - @unpunnyfuns/swatchbook-core@0.1.0
