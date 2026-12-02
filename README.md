# isoquant

`isoquant` packages [IsoQuant](https://github.com/ablab/IsoQuant) for TAFFISH.

Package identity:

- name: `isoquant`
- command: `taf-isoquant`
- kind: `tool`
- TAFFISH version: `4.2.0-r1`
- TAFFISH app license: Apache-2.0
- upstream release: `ablab/IsoQuant` `v4.2.0`
- runtime version: `IsoQuant 4.2.0`
- container image: `ghcr.io/taffish/isoquant:4.2.0-r1`
- native platforms: `linux/amd64`, `linux/arm64`
- default upstream command: `isoquant`

## Installation

```sh
taf update
taf install isoquant
```

For local validation before publication, use `taf install --from .` in this
app directory.

## What This App Packages

IsoQuant performs genome-based discovery, classification and quantification of
transcripts from long RNA reads. It accepts Oxford Nanopore, PacBio CCS and
assembled transcript data as raw FASTA/FASTQ, unmapped BAM, or pre-aligned
sorted and indexed BAM. A reference genome is required; a reference gene
annotation is optional for transcript discovery and required by analyses that
compare against or quantify reference features.

This image installs the official IsoQuant `4.2.0` release asset with its
published SHA256. The Python 3.12 environment is version-locked, and the image
includes minimap2, samtools, STAR and STARlong so upstream raw-read alignment
paths do not borrow tools from the host.

## Scope

The app supports the IsoQuant 4.2 command surface for:

- bulk reference-guided and annotation-free transcript discovery
- reference gene and transcript quantification
- exon, splice-junction and intron-retention counting
- fusion-gene detection when a reference annotation is provided
- PolyA-site and transcription-start-site discovery
- raw FASTA/FASTQ and unmapped BAM alignment with minimap2 plus samtools
- pre-aligned, coordinate-sorted and indexed BAM input
- optional STARlong alignment selected with `--aligner starlong`
- multiple files and YAML-described experiments
- short-read BAM evidence for splice-site correction
- single-cell and spatial modes for 10x v2/v3, Visium, Visium HD, Curio,
  Stereo-seq and custom molecule-description files
- barcode/UMI extraction and deduplication
- grouped, matrix and MTX count outputs
- spliced/unspliced/ambiguous RNA velocity counts and loom export
- per-experiment standalone HTML/JSON run summaries
- IsoQuant result visualization

Version 4.2 adds `--barcode2cellid` for per-cell spatial velocity, reports
mapped spot IDs with `--barcode2barcode`, and resolves UMI ambiguity within
spots. `--split_molecules auto` now also splits Visium HD concatenated reads.
Without an explicit `--analysis` selection, velocity is enabled by default
for 10x or with `--barcode2cellid`; other modes
must request `--analysis velocity` explicitly and provide valid grouping.
`--fl_data` changes full-length isoform reconstruction; use it only when the
library is genuinely full-length. These are upstream semantics, not packaging
algorithm changes.

The image does not bundle reference genomes, gene annotations, barcode
whitelists, short-read alignments or production sequencing data. Those are
project-specific inputs and should remain explicit files.

## Container Contents

- `isoquant`: main upstream pipeline and default command
- `isoquant-detect-barcodes`: standalone barcode and UMI detection
- `isoquant-visualize`: plots an existing IsoQuant result directory
- `minimap2` and `samtools`: default raw-read alignment path
- `STAR` and `STARlong`: optional STARlong alignment path
- `python` and `python3`: locked IsoQuant Python environment
- `python -m isoquant_lib.gtf2db`: GTF/GFF and gffutils DB conversion
- `python -m isoquant_lib.quantification.convert_grouped_counts`: count format conversion
- `python -m isoquant_lib.scripts.convert_read_info`: unified read-info conversion
- `python -m isoquant_lib.scripts.prepare_visium_spot_ids`: Visium spot mapping helper
- `python -m isoquant_lib.scripts.inject_bam_tags`: barcode/UMI BAM tag helper

Small upstream PolyA/TSS JSON models and the official toy dataset used by
`isoquant --test` are retained. They are runtime assets, not external
production databases.

## Runtime Write Map

The image installation under `/opt/isoquant` is immutable at runtime. IsoQuant
4.2.0 creates four small path registries at startup; this release makes it honor
`XDG_CONFIG_HOME` and points that path, `HOME`, Matplotlib, Numba and the other
XDG scratch/cache paths below `/tmp`. Initialization therefore remains
temporary even when TAFFISH passes the host HOME into a read-only SIF or
container.

Scientific outputs, converted annotations, aligner indices and alignments are
written to the current project directory or the paths selected with
`--output`, `--genedb_output` and `--index`. When a reference has no adjacent
`.fai`, the TAFFISH package stores the newly generated pyfaidx index below
`--output` instead of modifying the input directory; an existing adjacent
`.fai` is copied there before reuse or any required rebuild. The temporary HOME
registry is not a persistent database. Across separate wrapper invocations,
reuse generated resources by passing the same explicit project-visible
`--index`, preconverted `--genedb`,
sorted/indexed `--bam`, or other input path. Docker runs the container as the
invoking host UID/GID so bind-mounted outputs are not left root-owned; rootless
Podman and ordinary-user Apptainer retain their normal host-user ownership.

## Usage

Show wrapper and upstream help:

```sh
taf-isoquant --help
taf-isoquant -- --help
taf-isoquant isoquant --full_help
taf-isoquant isoquant --version
```

Run bulk analysis from raw Nanopore reads:

```sh
taf-isoquant isoquant \
  --reference genome.fa \
  --genedb genes.gtf \
  --complete_genedb \
  --fastq reads.fastq.gz \
  --data_type nanopore \
  --threads 8 \
  --output isoquant-out \
  --prefix sample
```

Run annotation-free transcript discovery:

```sh
taf-isoquant isoquant \
  --reference genome.fa \
  --fastq reads.fastq.gz \
  --data_type nanopore \
  --analysis transcript_discovery \
  --output isoquant-denovo
```

Run from an existing sorted and indexed BAM:

```sh
taf-isoquant isoquant \
  --reference genome.fa \
  --genedb genes.gtf \
  --complete_genedb \
  --bam reads.sorted.bam \
  --data_type pacbio_ccs \
  --output isoquant-bam
```

Request additional analysis classes:

```sh
taf-isoquant isoquant \
  --reference genome.fa \
  --genedb genes.gtf \
  --complete_genedb \
  --bam reads.sorted.bam \
  --data_type nanopore \
  --analysis quantification transcript_discovery exon_quantification fusion \
  --output isoquant-all
```

Run 10x single-cell analysis:

```sh
taf-isoquant isoquant \
  --reference genome.fa \
  --genedb genes.gtf \
  --complete_genedb \
  --fastq reads.fastq.gz \
  --data_type nanopore \
  --mode tenX_v3 \
  --barcode_whitelist barcodes.tsv.gz \
  --output isoquant-sc
```

Use the standalone barcode helper:

```sh
taf-isoquant isoquant-detect-barcodes \
  --input reads.fastq.gz \
  --barcodes barcodes.tsv.gz \
  --mode tenX_v3 \
  --threads 8 \
  --output sample
```

The 4.2 visualizer reads the default `*.read_info.tsv.gz` directly. No legacy
`read_assignments` conversion or extra output selection is needed:

```sh
printf '%s\n' ENSG00000123456 > genes.txt
taf-isoquant isoquant-visualize \
  isoquant-out \
  --gene_list genes.txt \
  --viz_output isoquant-plots
```

Run the official bundled toy analysis:

```sh
taf-isoquant isoquant --test
```

`--test` writes `isoquant_test` in the current directory and replaces an
existing directory of that name.

## Version 4.1 Input Changes

`--split_molecules` replaces the old split-specific mode names; use `--mode`
for the chemistry and choose `--split_molecules auto`, `true` or `false` as
appropriate. `--barcode_whitelist auto` with `--n_cells` infers cell barcodes
from the supplied reads; it does **not** download a whitelist or choose a
reference database. Explicit text/gzip whitelist files are still supported.
`--polya_trimmed` now distinguishes `tag`, `list` and `flnc` sources. See
`taf-isoquant isoquant --full_help` before migrating old command lines.

## Command Mode

This is a normal TAFFISH tool app with automatic command mode. Use
`taf-isoquant isoquant ...` for the main upstream command and
`taf-isoquant isoquant-detect-barcodes ...` or
`taf-isoquant isoquant-visualize ...` for packaged helpers.

Option-leading arguments can also be sent to the default command:

```sh
taf-isoquant -- --version
taf-isoquant -- --help
```

Do not write `taf-isoquant detect-barcodes ...`; the real packaged executable
is named `isoquant-detect-barcodes`.

For an argument containing spaces, the current automatic command mode needs
literal quotes to survive its generated shell layer. For example, use
`--output "'output with spaces'"`, not just `--output "output with spaces"`.
Use a project-visible script file (`taf-isoquant sh task.sh`) for multi-line
shell fragments containing shell variables; do not rely on several layers of
`sh -c` interpolation. The validation uses the real generated wrapper, not
only direct container commands, for path/argument boundaries.

Use explicit input files. The generated container shell uses standard input
for command delivery; piping data to the wrapper is not an IsoQuant input
interface. Redirect or save the data to a project-visible file first.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `--reference` | reference genome FASTA | required, plain or gzip-compressed |
| `--genedb` | GTF, GFF or gffutils DB | optional for discovery; needed for reference analyses |
| `--fastq` | long-read FASTA/FASTQ files | plain or gzip-compressed; mapped internally |
| `--unmapped_bam` | unmapped long-read BAM | converted and mapped internally |
| `--bam` | aligned long-read BAM | must be coordinate-sorted and indexed |
| `--illumina_bam` | short-read alignment evidence | optional splice-site correction only |
| `--yaml` | multi-experiment description | paths may be relative to the YAML file |
| `--barcode_whitelist` | cell or spot barcode list | mode-specific; one or two lists may be required |
| `--molecule` | custom molecule description | used by `custom_sc` mode |

Do not trim PolyA tails unless the library preparation requires it; upstream
uses terminal sequence evidence. When tails were trimmed, choose the documented
`--polya_trimmed` mode deliberately.

## Output Notes

IsoQuant creates the requested `--output` directory. Depending on `--analysis`
and `--mode`, important outputs include:

- `isoquant.log` and alignment logs
- `*.read_info.tsv.gz` and `*.transcript_model_reads.tsv.gz`
- reference `*.gene_counts.tsv`, `*.transcript_counts.tsv` and TPM tables
- discovered `*.transcript_models.gtf` and `*.extended_annotation.gtf`
- discovered gene/transcript count and TPM tables
- exon, splice-junction and intron-retention count tables
- PolyA and TSS prediction tables
- `fusion_<bam-basename>.tsv` when fusion analysis is requested
- per-group dense, sparse matrix and MTX outputs when grouping is enabled
- RNA velocity `.loom` with named spliced/unspliced/ambiguous layers when applicable
- `SAMPLE.summary.html` and `SAMPLE.summary_stats.json` with run QC and counts

Use `--large_output` to control large per-read files. Use `--resume` only with
an unfinished compatible 4.2.0 run; old-version unfinished runs cannot be resumed
by 4.2.0. **Without `--force`, an existing output still gets overwritten after
a warning and a nine-second countdown.** `--force` skips that warning; it is not
a prerequisite for replacement. Always choose a fresh output directory unless
reuse or replacement is deliberate. This is unchanged upstream behavior.

## Resources, Databases, and Platform

Native image platforms are `linux/amd64` and `linux/arm64`. Both use the same
Python package lock and Debian runtime tools.

| Backend | Supported contract |
| --- | --- |
| Docker | Native amd64/arm64 image; wrapper applies the invoking UID/GID. |
| Podman | Native amd64/arm64 image; ordinary rootless execution. |
| Apptainer | Read-only SIF; configuration and runtime caches use `/tmp`. |

No database/model download helper or fixed container database mount is
required. The small PolyA/TSS JSON models are fixed assets of the official
v4.2.0 distribution and stay in the image. Reference genomes, annotations,
barcode whitelists and sequencing data are project-specific scientific inputs,
not canonical assets published by IsoQuant, so the app does not auto-download or
auto-select them. A minimap2 index or converted gffutils database is also tied
to the user's chosen reference; create or obtain it deliberately and reuse it
through the upstream `--index`, `--genedb` and `--genedb_output` interfaces.
There is consequently no personal/system-wide TAFFISH database helper or
automatic database/model mount for this app. The bundled models keep the upstream
GPL-2.0-only license; user-selected reference/whitelist licenses remain separate.
Missing user inputs fail explicitly. Normal runs and smoke do not fetch resources.

To reuse a site-managed reference, an administrator can place their selected
FASTA/GTF/index in a readable, traversable directory; ordinary users pass its
files explicitly. Do not give users write permission merely to create `.fai`:
the packaging patch writes a copy below the output directory. All engines support
an explicit read-only mount (replace `/srv/reference` with the actual host path):

```sh
TAFFISH_DOCKER_RUN_ARGS='-v /srv/reference:/reference:ro' TAFFISH_CONTAINER_BACKEND=docker taf-isoquant isoquant --reference /reference/genome.fa --genedb /reference/genes.gtf --fastq reads.fq.gz --data_type nanopore --output out
TAFFISH_PODMAN_RUN_ARGS='-v /srv/reference:/reference:ro' TAFFISH_CONTAINER_BACKEND=podman taf-isoquant isoquant --reference /reference/genome.fa --genedb /reference/genes.gtf --fastq reads.fq.gz --data_type nanopore --output out
TAFFISH_APPTAINER_RUN_ARGS='--bind /srv/reference:/reference:ro' TAFFISH_CONTAINER_BACKEND=apptainer taf-isoquant isoquant --reference /reference/genome.fa --genedb /reference/genes.gtf --fastq reads.fq.gz --data_type nanopore --output out
```

Docker Desktop/Podman VM must also be allowed to share the selected host path.
The normal output path must be writable; the reference mount must remain read-only.

IsoQuant defaults to 16 threads. Whole-genome long-read projects can require
substantial RAM, temporary storage and output space, especially with
per-read/grouped output or many barcodes. Set `--threads` for the allocated
resources and keep input, output and any reusable minimap2 index on
container-visible paths.

The image intentionally uses the official `xgboost-cpu` 2.1.4 runtime. IsoQuant
uses the bundled XGBoost models for CPU inference and does not expose a
GPU-only analysis mode, so this avoids unrelated CUDA/NCCL payload without
removing an IsoQuant feature. Scikit-learn is fixed at 1.7.2 to retain the
estimator interface required by XGBoost 2.1.4; unbounded resolution to
scikit-learn 1.9 breaks the bundled model-loading path. Debian `libtbb12`
closes the x86_64 wheel's architecture-specific dynamic-library dependency;
the aarch64 wheel does not link TBB. The CPU wheels only declare Apache-2.0
in their metadata; the image also carries the checksum-verified official
2.1.4 license at `/opt/isoquant/share/licenses/xgboost/LICENSE`.

## Boundaries

- The default raw-read path is minimap2 plus samtools and is covered by the
  official toy pipeline smoke.
- STARlong is packaged and its runtime identity is checked, but the smoke does
  not build a production STAR genome index or compare STARlong alignments.
- Single-cell, spatial and fusion command surfaces and dependencies are
  included; the quick smoke does not reproduce every protocol or validate
  biological accuracy on production data.
- IsoQuant 4.2.0 itself rejects the hidden `--cage` option as unsupported.
  Barcode whitelists must be text or gzip-compressed text: its HDF5 loader is
  also explicitly unimplemented upstream. `h5py` is now installed for loom export,
  but this does not implement the upstream HDF5 whitelist reader.
- The smoke passes the official toy `read_info` output directly to the 4.2
  `isoquant-visualize` and checks real PNG outputs. It does not
  treat one synthetic plot or barcode helper help as protocol validation.
- No network resource is needed by the normal smoke. Real references,
  annotations and whitelists remain user-managed inputs.
- `isoquant-visualize` remains a batch CLI that writes static PNG plots. The new
  per-experiment HTML summary is also a static upstream output, not a TAFFISH
  report generator or browser service. It embeds CSS and SVG plots; no CDN,
  JavaScript runtime, listening port or GUI process is needed. Open the generated
  `SAMPLE.summary.html` in a browser. Tables and plots are static (no filter,
  tooltip or download controls). Report footers contain command-line paths, so
  review them before sharing. Very long unbroken sample names can require
  horizontal scrolling in a narrow window. Service/noVNC lifecycle checks do not apply.
  IsoQuant v4.2.0 declares only a `test` package extra. Its installation and
  visualization documentation recommends the included batch plotting entry,
  not a separate GUI service or companion application.

## Troubleshooting

- If a BAM run reports that the file is not indexed, coordinate-sort it and
  create `.bai` or `.csi` before running IsoQuant.
- If GTF conversion is slow, use `--complete_genedb` for official annotations
  that already contain gene and transcript meta-features.
- If an output directory already exists, use a new directory or a compatible
  `--resume`; an ordinary rerun can overwrite results after a warning even
  without `--force`. Do not rely on omission of `--force` to protect data.
- If barcode calling fails, confirm the selected `--mode`, whitelist count,
  molecule structure and barcode/UMI orientation match the library protocol.

## Testing

The smoke suite checks:

- exact IsoQuant `4.2.0` runtime and locked Python imports
- `isoquant`, barcode helper and visualizer help surfaces
- minimap2, samtools, STAR and STARlong runtime identities
- packaged annotation/count/read-info/Visium/BAM helper modules
- upstream `isoquant --test` on bundled reads, reference and annotation
- minimap2-to-samtools alignment, BAM indexing, transcript-model GTF and count output
- direct read-info input and real `isoquant-visualize` PNG output
- actual upstream loom exporter on synthetic counts with layer/value checks
- actual pipeline HTML/JSON summary, embedded SVG plots and offline resources
- dynamic-library resolution for installed Python extension modules

The full pipeline test is run offline and independently in a fresh container.
It is integration coverage, not a benchmark or a scientific validation of all
IsoQuant 4.2 modes.

Native ARM64 Docker/Podman and native amd64 Docker/Podman/Apptainer were
validated using this candidate's real generated wrapper. Coverage includes
read-only/non-root operation, all four bundled models, explicit shared
references and reused indices/databases, 10x/spatial loom values, full-length
input, interrupted-run recovery, idempotent resume and damaged-checkpoint
rejection without changing existing count outputs. Final report display and
documentation are separate acceptance gates; this is not production-data
scientific validation. Detailed commands, failures and accepted receipts live
in maintainer evidence, not installed help.

Native uncompressed image sizes are 763,187,083 bytes (amd64) and 802,306,752
bytes (arm64), about 0.20 MB and 0.22 MB above the previous candidate. The
Python scientific environment dominates the image; no production database or
GPU runtime is bundled. These are local engine sizes, not registry transfer sizes.

## Build Provenance and Packaging Patches

The official v4.2.0 asset SHA256 is
`2393ffbf728bec4b04f6bfc30866362e1f8b44788d8484ee1025926ef290c376`.
The source tag points to `ee2e84387f632f83aa91384ea3c9b1415e121f97`.
The two inherited, checksum-pinned patches only redirect generated FAI files
and the path registry; no analysis algorithm is modified. The patch operations are
unchanged from 4.0.0-r2; their line/context headers were regenerated against
4.2.0 for zero-fuzz GNU patch compatibility. The resulting `isoquant.py` SHA256 is
`8a0054e6f2d8810cb292288abf63107c324805560e710d4f8adc80c71ea44dfc`.

Source/license texts and Python/Debian package inventories remain under
`/opt/isoquant/share`. The base digest and version lock constrain inputs, but
Debian/PyPI/GitHub availability and transitive artifacts can drift. Dockerfile
comments identify the check/revalidation path; this is not an indefinite
bit-identical rebuild guarantee. The canonical Action is unchanged. Its floating
builder source was resolved and fixed for this validation round; the actual
publication must still confirm its builder/frontend, public image permissions
and Index/SIF results. Local image IDs are not future GHCR manifest digests.

## License and Citation

TAFFISH app packaging is Apache-2.0.

IsoQuant is distributed under GPL-2.0-only. The image retains the upstream
license text and GPL v2 copy under `/opt/isoquant/share/licenses/isoquant`.

For IsoQuant transcript discovery and quantification, cite:

Prjibelski AD, Mikheenko A, Joglekar A, et al. Accurate isoform discovery with
IsoQuant using long reads. Nature Biotechnology. 2023;41:915-918.
doi:10.1038/s41587-022-01565-y. PMID:36593406.

Protocol-specific single-cell/spatial citation guidance is maintained in the
[upstream citation documentation](https://ablab.github.io/IsoQuant/citation/).
