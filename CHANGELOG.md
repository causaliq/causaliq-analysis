# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Summarise tables from multiple caches**: `summarise` can build one table
  from metrics recorded in several input caches, and writes CSV, LaTeX or
  Markdown depending on the output extension
  - A trailing one-based source index names the cache that supplies a column
    (`f1.mean[2]`); a column without one still unions every input cache
  - A `where <predicate>` clause selects the entries one base column draws
    on (`f1.mean[1] where model == 'gemini' as gemini`), so one variant-keyed
    cache can supply several columns
  - A bare `<field>[<source>]` reports the single distinct value of a field
    (new `unique` statistic) and rejects conflicting values
  - Derived columns compute a value from the columns before them: a metric
    declares a short alias with `as`, and a formula is a Python expression
    over those aliases (`fusion - max(bnsl, llm)`, `round(gain * 100, 1)`)
    with a closed set of functions (`abs`, `max`, `min`, `round`)
  - A numeric literal is always a number and a formula never refers to a
    column position, so reordering the metrics cannot change its meaning
  - `headers` stay free text and independent of aliases, so a narrative
    column label can change without touching a formula
  - New `headers`, `format` and `footer` parameters label and format the
    presentation outputs, and new CLI options `--header`, `--format` and
    `--footer` mirror them
  - A null `format` entry hides that column from `.tex` and `.md` output;
    hidden columns remain in CSV output and remain available to derived
    formulas, while `headers` and `footer` name only the visible columns
  - `.tex` output is a LaTeX `tabular` fragment with escaped markup and rules
    after the header and before the footer; `.md` output is a Markdown table
    with an alignment row
  - CSV output keeps raw values so a `plot` step can still read it
  - Caches joined by a source-qualified column must carry every grouping
    dimension; an entry that would match every row is rejected
  - An `argmax` column can report one element of a list-valued matrix
    dimension with a trailing one-based `{n}` index
    (`f1.argmax.fusion_weights{1}`), and the whole value without one
- **Plot Capability**: new `plot` CLI command and workflow action (NOCACHES
  pattern) which draws charts using matplotlib and Seaborn from a `summarise`
  CSV output
  - Migrated from the legacy `experiments/plot.py` module so figures such as
    the `ord_hc_f1` chart can be replicated exactly
  - Supports `line`, `regression`, `histogram`, `box`, `violin`, `bar` and
    `scatter` plot types
  - Chart properties specified as `name=value` strings with Python
    literal values (e.g. `legend.labels={'a': 1, 'b': 2}`)
  - Operates on plain files without workflow caches or the matrix, running
    once per workflow
  - Tests verify the output image exactly replicates a reference image
- **Plot styling for figure replication**: new `plot` properties replicate
  figures drawn by matplotlib scripts
  - `theme` applies a Seaborn axes style (e.g. `whitegrid`), while
    `figure.size`, `figure.layout` (`tight` or `constrained`) and
    `figure.bbox_inches` control the figure geometry and cropping
  - `figure.title_fontweight` and `subplot.title_fontweight` set bold
    titles, and `subplot.tag` / `subplot.tag_fontsize` draw panel labels
    such as `A` and `B` in the axes corners
  - `legend.subplots` (a list of subplot names, or `all`) draws the legend
    inside the named panels, with `legend.framealpha` for its opacity and
    an empty `legend.title` to suppress the title
  - `scatter.markers`, `scatter.size` and `scatter.alpha` style the points,
    while `scatter.connect_colour` and `scatter.connect_linewidth` style
    the connectors; `scatter.connect_key` pairs the connectors by a row
    column so rows sharing an x value stay separate
  - `bar.alpha` sets the opacity of the bar patches
  - New `causaliq_analysis.plot.style` and `causaliq_analysis.plot.legend`
    modules keep the chart builders within the module size target
- **NOCACHES Action Pattern**: new `ActionPattern.NOCACHES` value (in
  `causaliq-core`) for actions that read/write plain files without workflow
  caches or the matrix; `causaliq-workflow` runs such steps once and skips
  the cache/matrix pattern validation
- **Graph Evaluation vs Workflow Cache**: `evaluate_graph` now accepts a
  workflow cache (`.db`) as its `reference` so graphs can be compared across
  caches with identical key structures (e.g. network and sample size)
  - Validates the reference cache key structure matches the input cache
  - Reports errors when reference entries do not contain graphs
- **Edge Comparison Metrics**: new `edge` and `equiv.edge` values for the
  `metric` parameter of `evaluate_graph`, returning the ten low-level counts
  computed by `pdag_compare` (`arc_matched`, `arc_reversed`, `edge_not_arc`,
  `arc_not_edge`, `edge_matched`, `arc_extra`, `edge_extra`, `arc_missing`,
  `edge_missing` and `missing_matched`)
  - `edge` reports the direct graph comparison, while `equiv.edge` converts
    both graphs to CPDAGs first, mirroring `equiv.f1` and `equiv.shd`
  - Counts are written as flat metadata keys so they can be aggregated with
    `summarise` (e.g. `arc_matched.mean`, `equiv.missing_matched.sd`)
  - New `EDGE_METRICS` constant in `causaliq_analysis.metrics` names the ten
    counts
- **PDG Graph Comparison**: new `pdg_compare` function in
  `causaliq_analysis.metrics` which compares Probabilistic Dependency Graphs
  (PDGs) by edge probability
  - Each node pair combines the four reference and four graph edge states
    (`forward`, `backward`, `undirected`, `none`) into sixteen fractional
    low-level edge counts which sum to one per pair
  - Deterministic graphs (DAG/PDAG/CPDAG) are converted to PDGs first, so all
    supported graph types share one comparison path
  - `pdag_compare` is retained as a wrapper around `pdg_compare`; deterministic
    comparisons still return integer counts, so existing results are unchanged
  - `evaluate_graph` (CLI and workflow action) now accepts PDG inputs and
    references, reading PDG GraphML automatically; `equiv.*` metrics are
    unavailable for PDG inputs and are skipped with a warning
  - New `causaliq_analysis.graph_io` helpers read a graph or PDG from file,
    shared by the CLI and workflow action

### Changed
- **Dependency minimums**: require `causaliq-core>=0.8.0.dev8` and
  `causaliq-workflow>=0.6.0.dev9` for the standardised version 2 metadata
  envelope (`parameters`, `started` and `elapsed`).
- **Metrics live only in the metrics object**: `evaluate_graph` no longer
  duplicates metric values into entry metadata. The entry holds the `metrics`
  object (JSON) plus provenance (`status`, `reference`, `evaluated_graph`), and
  `summarise` reads fields from that object, so summaries and filters see the
  same values without a copy in metadata.
- **Failures are recorded, not scored**: a failed input run holds provenance
  only (no object), so `evaluate_graph` writes a provenance-only entry to the
  metrics cache with `status: "input_failed"` and the upstream error. Every
  attempted job therefore has an entry, so failure cases can be analysed by
  sample size or algorithm, but no `f1`, `precision` or `shd` value is ever
  produced for a failed run. Reference cache entries must still hold an
  evaluable graph.
- **Python-typed plot properties**: `plot` property strings now use the
  `<name>=<value>` format where `<value>` is Python literal syntax, so
  integers, floats, quoted strings, tuples, lists, dicts and sets can
  be specified directly (e.g. `dict.property={'key1': 1, 'key2': 'me'}`).
  The legacy `<name>:<value>` format is no longer accepted and raises a
  clear error directing users to `=`.
- **Python versions**: Python 3.14 is now supported and tested in CI, and the
  default development interpreter is Python 3.12.
- **Plotting stack**: require `matplotlib>=3.10.7,<3.11`. The `pyparsing<3.3`
  cap was only needed by matplotlib 3.9, and the `ord_hc_f1.svg` replication
  reference has been re-blessed for the new renderer output.

### Deprecated
- Nothing yet

### Removed
- **`object_type` parameter**: `merge_graphs` no longer takes an object-type
  filter, as a workflow parameter or as `merge-graphs --object-type`. A cache
  holds one object type with at most one object per entry, so the filter
  could only ever select the entry's single object. The CPDAG behaviour it
  carried is now requested directly with `cpdag: true` (workflow) or
  `--cpdag` (CLI), which is what the user guide already documented, and the
  CLI `_meta.json` records `cpdag` in place of `object_type`.
- **`UPDATE` and `NOCACHES` action patterns**: both are gone, along with the
  `plot` action's NOCACHES declaration. `evaluate_graph`, `plot`, `best_graph`,
  `merge_graphs` and `summarise` are AGGREGATE actions that read and write
  typed workflow caches, and steps writing plain files run once under the
  output-driven run-once rule. A cache now holds one object type with at most
  one object per entry — exactly one for a successful run and none for a
  failure — so evaluation metrics live in their own cache rather than as
  metadata on the graph entry.
- **Bayesys v1.3 compatibility**: `pdg_compare`/`pdag_compare` (and therefore
  `bayesys_metrics`) no longer accept `bayesys="v1.3"`; `BAYESYS_VERSIONS` now
  lists only `"v1.5+"`. Comparisons therefore always require identical node
  sets. This removes the legacy toleration of Bayesys DAG specification files
  that omit unconnected nodes, which produced misleading "extra edge" counts
  when the learning graph contained nodes absent from the reference. This also
  removes the legacy emulation of the pre-Bayesys-v1.5 precision "bug".
- Python 3.9 support: `requires-python` is now `>=3.10`, and the development
  environments, CI matrix and generated scripts cover Python 3.10 to 3.14.

### Fixed

- **Documentation build** - the `docs` extra pins `mkdocstrings==1.0.8` and
  `mkdocstrings-python==2.0.11` for Python 3.11 and later. `mkdocstrings`
  0.30.1 failed to render any page because `pymdown-extensions`, which
  `mkdocs-material` pulls in, now requires the Markdown instance in the
  highlighter.
- **Cross-platform plot replication test**: `test_plot_exact_replication`
  now compares the plot CLI's SVG output with the `ord_hc_f1.svg`
  reference, which is byte-identical across platforms for a given
  matplotlib version, unlike rasterised PNG output.
- **Warning-free plotting**: cap `pyparsing<3.3` so matplotlib 3.9 no longer
  emits `PyparsingDeprecationWarning` during SVG export and mathtext
  (log-scale) rendering; chart output is unchanged.
- **Bar chart facet keywords**: `sharex`, `sharey` and `legend_out` are now
  passed to `seaborn.catplot` as explicit parameters instead of through
  `facet_kws`, which raised `TypeError: got multiple values for keyword
  argument` whenever a bar chart set `xaxis.shared`, `yaxis.shared` or
  `legend.outside`.
- **Empty legend titles**: an empty `legend.title` now clears the title
  Seaborn derives from the hue column instead of leaving it in place.

### Security
- Nothing yet


## Evaluation & Summarisation [0.4.0] - 2026-04-10

### Added
- **Graph Evaluation**: `evaluate_graph` CLI command and workflow action
  (UPDATE pattern) to compute structural metrics vs ground truth
  - Standard metrics: F1, precision, recall, SHD
  - Equivalence class metrics: equiv.f1, equiv.shd (CPDAG comparison)
  - Support for multiple graph formats (GraphML, CSV, TETRAD, .xdsl, .dsc)
- **Optimal DAG Extraction**: `best_graph` CLI command and workflow action
  (UPDATE pattern) to extract optimal DAG from PDGs
  - Greedy algorithm with cycle avoidance
  - Configurable edge probability threshold
  - Alphabetical tie-breaking for direction ambiguities
- **Metric Summarisation**: `summarise` CLI command and workflow action
  (AGGREGATE pattern) to aggregate metrics across experiments
  - Summary statistics: mean, standard deviation, count
  - Metric specification format: `<field>.<stat>` (e.g., f1.mean, shd.sd)
  - Filter expressions for selective aggregation
  - CSV output format
- **Merge Strategies**: `noisy_or` and `max` merge strategies for graph
  merging in addition to the existing `average` strategy
- **Validation Module**: Shared validation utilities including
  `parse_sample_size()`, `parse_seed_cli()`, `validate_filter_expression()`,
  and `validate_metric_specs()`
- **Variable Name Corrections**: Automatic correction of known typos during
  trace migration (e.g., `HTshotOnTarget` → `HTshotsOnTarget`)

### Changed
- `merge-graphs` CLI enhanced with filter expressions (`--filter`),
  `random()` support, object type and strategy selection
- Template method pattern adopted for all workflow actions via
  `CausalIQActionProvider` base class
- Seed range support in CLI and workflow (e.g., `0-24`)

### Fixed
- Correct handling of PDAG extendability to CPDAG
- Division by zero handling in Bayesys metric computation
- Proper p_none computation in noisy-OR strategy


## Graph Merging [0.3.0] - 2026-03-02

### Added
- **Graph Merging**: `merge_graphs` function to combine multiple DAGs/PDAGs/PDGs
  into a single Probabilistic Dependency Graph (PDG) with weighted edge
  probabilities
  - Support for uniform weights (default) and custom weighting
  - Optional CPDAG conversion before merging (`cpdag=True`)
  - CLI command `merge-graph` for command-line access
  - Workflow action integration for batch processing
- **Trace Migration**: `migrate-trace` CLI command to convert legacy Trace
  pickle files to portable GraphML format
  - Filtering by sample size and seeds
  - Metadata extraction and JSON output
  - Workflow action for batch migration across networks
- **Summarisation Paradigm**: Architecture documentation for aggregation
  operations including filter expressions and metadata-driven weighting
- **API Documentation**: Complete documentation for merge module

### Changed
- Documentation restructured: detailed design moved from roadmap to
  architecture docs
- API overview reorganised with merge module as primary entry


## Legacy Trace [0.2.0] - 2025-12-30

### Added
- **Graph Module**: Enumerations for describing changes made to causal graphs during structure learning
  - `GraphActionDetail` enum for recording trace entry details (arcs, score deltas, statistics)
  - `GraphAction` enum for structure learning activities (INIT, ADD, DEL, REV, STOP, PAUSE, NONE)
- **Trace Module**: Comprehensive tracing of structure learning processes
  - `Trace` class for recording and analyzing causal graph evolution during algorithm execution
  - `DiffType` enum for comparing traces and identifying differences
  - `CompatibilityUnpickler` for backward compatibility with older module structures
  - Support for trace comparison, score updates, variable renaming, and statistical summaries
- **Enhanced Documentation**: Complete API documentation for all modules
  - Detailed documentation for graph and trace modules with usage examples
  - Updated API overview with descriptions of all available modules
  - Comprehensive coverage of key methods and integration patterns

### Changed
- **Documentation Structure**: Expanded API documentation to include graph and trace modules
- **Module Organization**: Better separation of concerns between graph actions and trace functionality


## Foundation Metrics [0.1.0] - 2025-12-27

### Added
- **PDAG Comparison**: Complete structural graph comparison with precision, recall, F1, SHD metrics
- **Bayesys Compatibility**: Half-match metrics, BSF, and DDM scores for Bayesys v1.3-v1.6 compatibility
- **KL Divergence**: Kullback-Leibler divergence calculation for probability distributions
- **100% Test Coverage**: Comprehensive test suite with full code coverage (76 tests)
- **CLI Interface**: Basic CLI with version reporting and greeting functionality
- **API Documentation**: Complete documentation for metrics module following mkdocs pattern
- **Sanity Check Validation**: Built-in consistency checks for metric calculations

### Changed
- Initial project structure and scaffolding with environment setup, CLI foundation, pytest testing and CI testing on github

### Fixed
- sentence describing first fix
