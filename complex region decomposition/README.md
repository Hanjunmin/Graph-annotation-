# Complex Region Decomposition

`pggb-decom` decomposes a single-region PGGB GFA into haplotype blocks. The GFA must have numeric node IDs and explicit sequences in its S records, and oriented paths in its P records. Path names may use `sample#haplotype#contig` or any unique ID without `@`, which is reserved for fragment names. Path overlap fields must be `0M` or `*`.

## Usage

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
source .venv/bin/activate
./pggb-decom /path/to/input.gfa
```

Only the GFA is required. Run `./pggb-decom --help` for all options.

```bash
./pggb-decom /path/to/input.gfa --filter 23 --gap-bp 1000 --refine-ratio 0.25
./pggb-decom input.gfa --outdir results_chr5_R03 --region-name chr5_R03 --plot-mode both
```

The default output directory is `results/` in the working directory. It must be new or empty. Set `THREADS` to control the worker count. The output prefix defaults to the GFA filename without its extension. `--outdir` and `--region-name` take precedence over the `OUTDIR` and `REGION_NAME` environment variables.

| Option | Default | Meaning |
|---|---|---|
| `--filter` | 23 | Low-support threshold for block construction |
| `--gap-bp` | 1000 | Maximum linking distance for duplicate matches and block-chain intervals, in bp |
| `--refine-ratio` | 0.25 | Fraction of `--gap-bp` used for endpoint refinement. Default refinement distance and maximum endpoint-group span are 250 bp |
| `--min-length-ratio` | 0.5 | Projected interval length ratio must be strictly greater than this value |
| `--plot-mode` | No plots | `group` for one representative per group, `all` for every path, or `both` |
| `--plot-format` | `both` | `png`, `pdf`, or both when plotting is enabled |
| `--keep-intermediates` | Off | Keep filtered graph, clustering, diagnostic, and audit files |

## How it works

1. **Select representative paths.** Filter graph edges by traversal support. Cluster complete paths using length-weighted node similarity and the length of unmatched runs.
2. **Split duplicated regions.** Pair occurrences of the same node using their positions and traversal orientations. Link same-orientation matches in the same order and opposite-orientation matches in reverse order. The linking distance is the Euclidean gap between successive matches on the two path axes. The selected chains contribute cut points at the endpoints of their later copies. The split preserves all original path nodes.
3. **Construct blocks.** Recluster split fragments and chain shared-node matches across the representatives. Refine nearby endpoints, filter low-support alignment and adjacency evidence, then recompute matched intervals. Their endpoints define the final blocks.
4. **Project and group.** Project each template block onto original paths. Ordered matches with the same block and orientation can span bounded uncolored gaps. Keep a candidate if `min(span, template_length) / max(span, template_length)` exceeds `--min-length-ratio`. Nodes assigned to multiple blocks interrupt projection. Group paths by the resulting sequence of block IDs and orientations, including repeat occurrences. Grouping can join consecutive same-block, same-orientation intervals across gaps up to 1,000 bp.

## Outputs

The three core tables below are retained by default. Plots are generated only with `--plot-mode`.

### `sample_blocks.tsv`

One row per block occurrence on an original GFA path. Coordinates are in bp and are zero-based and half-open, `[start, end)`.

| Column | Meaning |
|---|---|
| `sample`, `haplotype`, `path` | Sample ID, haplotype ID, and full GFA path name |
| `block_id` | Block identifier |
| `start_bp`, `end_bp` | Interval in bp along the original haplotype path |
| `strand` | Orientation relative to the block template: `+`, `-`, or `?` (unresolved) |
| `color` | Hexadecimal block color |

### `block_plot_groups.tsv`

One row per distinct block-order and orientation pattern.

| Column | Meaning |
|---|---|
| `group` | Group ID |
| `haplotypes` | Number of paths in the group |
| `representative` | Selected representative haplotype |
| `ordered_blocks` | Space-separated block IDs with orientation signs, in path order |

### `summ_chain/*.color_n.csv`

One row per node-color mapping. This CSV has no header.

| Column | Meaning |
|---|---|
| 1 | GFA node ID |
| 2 | Hexadecimal color, e.g. `#f67088` |

Multiple distinct colors for one node indicate conflicting block assignments.

### Optional outputs

`--plot-mode` adds `haplotypes_group.png/.pdf` and/or `haplotypes_all.png/.pdf`, as selected by `--plot-format`. In the Group plot, `n` is the group size. Triangle tips point right for forward and left for reverse orientation relative to the block template. The horizontal axis shows position along each original haplotype path.

`--keep-intermediates` retains extra tables and audits. `sample_block_coverage.tsv` reports assigned, ambiguous and uncolored bp per path. `block_plot_group_members.tsv` lists each path and its group. The `summ_chain/` directory also retains the representative interval table (`*.seg_len.csv`, with fragment ID, start, end, and length), ordered block nodes (`*.block_nodes.tsv`), and the region summary. Representative coordinates may use leaf-node masking. The DUP audits are `occurrence_chain_audit.json` and `split_audit.json` when splitting is performed. With this flag, `done.OK` marks completion.

## Example

Run the bundled [chr5 R03 GFA](examples/chr5_R03.gfa) with 907 paths:

```bash
./pggb-decom examples/chr5_R03.gfa --outdir results_chr5_example --region-name chr5_R03 --plot-mode both
```

See the [example outputs](examples/chr5_R03_output/) for the three core tables and both plots.

![chr5 R03 Group plot](docs/chr5_R03_group_example.png)

To replot a run made with `--keep-intermediates`:

```bash
python scripts/plot_block_patterns.py /path/to/results --mode both
```

