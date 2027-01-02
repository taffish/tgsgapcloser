# TGS-GapCloser

TGS-GapCloser uses long reads or preassembled long-read sequences to fill gaps in draft genome assemblies.

TGS-GapCloser is developed by the [TGS-GapCloser project](https://github.com/BGI-Qingdao/TGS-GapCloser). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `tgsgapcloser` · `1.2.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/tgsgapcloser/1.2.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/tgsgapcloser) and [GHCR](https://github.com/taffish/tgsgapcloser/pkgs/container/tgsgapcloser).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

TGS-GapCloser 1.2.1 defaults to `tgsgapcloser` for filling gaps in draft assemblies. Select a helper by name after the launcher.

- **Assembly helpers** — `tgsgapcandidate`, `tgsseqsplit` and `tgsseqgen` are compiled programs.
- **Alignment and correction** — `minimap2`, `racon`, `samtools` and `java` are available by name. Pilon 1.23 is a JAR at `/opt/tgsgapcloser/share/java/pilon.jar`.

Long-read input must be FASTA. FASTQ long reads can crash the program. Use a fresh output prefix to avoid reusing restart markers.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install tgsgapcloser 1.2.1-r1
```

## Quick Start

Use `input.scaff.fasta` and `corrected.longreads.fasta` in a fresh work directory.

```sh
taf-tgsgapcloser-v1.2.1-r1 tgsgapcloser  --scaff input.scaff.fasta  --reads corrected.longreads.fasta  --output sample_ne  --ne  --thread 8
```

Look for results and logs with the `sample_ne` prefix.

## Usage

Wrapper help and version:

```sh
taf-tgsgapcloser --help
taf-tgsgapcloser --version
```

Upstream help and version banner:

```sh
taf-tgsgapcloser -- --help
taf-tgsgapcloser tgsgapcloser --help
```

Recommended command-mode use:

```sh
taf-tgsgapcloser tgsgapcloser \
  --scaff input.scaff.fasta \
  --reads corrected.longreads.fasta \
  --output sample_ne \
  --ne \
  --thread 8
```

The upstream command also works through the default thin wrapper for option-leading calls:

```sh
taf-tgsgapcloser -- --scaff input.scaff.fasta --reads reads.fasta --output sample_ne --ne
```

### Error-Correction Modes

TGS-GapCloser requires one of the correction choices below:

- `--ne`: skip correction. Use this for pre-corrected long reads or preassembled contigs. This still runs minimap2 and the TGS-GapCloser gap-filling helpers.
- `--racon /usr/bin/racon`: run the upstream long-read correction path with the bundled Debian `racon`.
- `--pilon /opt/tgsgapcloser/share/java/pilon.jar --java /usr/bin/java --samtools /usr/bin/samtools --ngs ngs.fastq.gz`: run the upstream NGS-assisted correction path with bundled Java, Pilon, and samtools.

Example with Racon:

```sh
taf-tgsgapcloser tgsgapcloser \
  --scaff input.scaff.fasta \
  --reads raw.longreads.fasta \
  --output sample_racon \
  --racon /usr/bin/racon \
  --thread 8
```

Example with Pilon:

```sh
taf-tgsgapcloser tgsgapcloser \
  --scaff input.scaff.fasta \
  --reads raw.longreads.fasta \
  --output sample_pilon \
  --ngs ngs.reads.fastq.gz \
  --pilon /opt/tgsgapcloser/share/java/pilon.jar \
  --java /usr/bin/java \
  --samtools /usr/bin/samtools \
  --thread 8
```

### Command Mode

`command_mode = true` is enabled. You can run helper commands inside the same container:

```sh
taf-tgsgapcloser minimap2 --version
taf-tgsgapcloser tgsseqsplit --help
taf-tgsgapcloser racon --version
taf-tgsgapcloser samtools --version
```

For the main pipeline, prefer the explicit command form:

```sh
taf-tgsgapcloser tgsgapcloser [upstream options]
```

Use `--` mainly when forwarding option-leading arguments to the default upstream command:

```sh
taf-tgsgapcloser -- --help
taf-tgsgapcloser -- --scaff input.fa --reads reads.fa --output out --ne
```

### TAFFISH help

```sh
taf-tgsgapcloser-v1.2.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/tgsgapcloser/1.2.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Important Inputs

TGS reads must be FASTA. Upstream warns that FASTQ TGS reads can crash the program. Use FASTQ only for the optional `--ngs` Pilon path.

Default TGS type is ONT. For PacBio reads, pass:

```sh
taf-tgsgapcloser tgsgapcloser --scaff input.fa --reads pb.fa --output sample_pb --ne --tgstype pb
```

Custom minimap2 parameters can be passed with upstream's `--minmap_arg` option:

```sh
taf-tgsgapcloser tgsgapcloser \
  --scaff input.fa \
  --reads hifi.fa \
  --output sample_hifi \
  --ne \
  --tgstype pb \
  --minmap_arg '-x asm20'
```

### Outputs

The upstream README documents `your-prefix.scaff_seq` and `your-prefix.gap_fill_details`, but v1.2.1 actually writes:

- `PREFIX.scaff_seqs`: final assembly after gap filling
- `PREFIX.gap_fill_detail`: segment-level gap filling details
- intermediate files such as `PREFIX.contig`, `PREFIX.orignial_scaff_infos`, `PREFIX.name_map`, logs, and `done_step*_tag` restart markers

Run each analysis in a clean output directory or with a fresh output prefix. The upstream script uses `done_step*_tag` files to skip completed steps on rerun.

## Technical Details

Release: [v1.2.1-r1](https://github.com/taffish/tgsgapcloser/tree/v1.2.1-r1) · [Package manifest](https://github.com/taffish/tgsgapcloser/blob/261513af1b475bf00ec1d54dbff5a35b9266f521/taffish.toml) · Image: `ghcr.io/taffish/tgsgapcloser:1.2.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for upstream [TGS-GapCloser](https://github.com/BGI-Qingdao/TGS-GapCloser) v1.2.1.

</details>

<details>
<summary>Package Identity</summary>

- name: `tgsgapcloser`
- command: `taf-tgsgapcloser`
- TAFFISH version: `1.2.1-r1`
- kind: `tool`
- container image: `ghcr.io/taffish/tgsgapcloser:1.2.1-r1`
- upstream release: `BGI-Qingdao/TGS-GapCloser` `v1.2.1`
- upstream runtime banner: `Version : 1.2.1 ; Release time : 2022-12-30`
- bundled minimap2: `2.17-r943-dirty` from the upstream release asset

</details>

<details>
<summary>What It Provides</summary>

TGS-GapCloser fills N gaps in draft genome assemblies using PacBio, Oxford Nanopore, or other long-read/preassembled sequences. This app packages the upstream shell pipeline and its compiled helper binaries:

- `tgsgapcloser`, the upstream pipeline script and default TAFFISH command
- `tgsgapcandidate`, `tgsseqsplit`, `tgsseqgen`, and the internal compiled `tgsgapcloser` helper under `tgsgapcloserbin`
- the upstream-bundled `minimap2` used by the pipeline
- optional correction executables used by upstream parameters: `racon`, `samtools`, `java`, and the upstream-documented Pilon jar

The image is built from the official v1.2.1 release asset `TGS-GapCloser-1.2.1_ml.zip`, not the GitHub auto-generated source tarball, because the official asset includes the `minimap2` submodule contents needed for a reproducible build.

The Docker build applies two tiny source compatibility patches before compilation: `common/time/timetools.h` gets the missing C++ `<ctime>` include required by current Debian 12 compilers for `clock()`, and the upstream shell script's `getopt --long` list is corrected so its documented `--help` option reaches the existing help branch.

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install tgsgapcloser
```

</details>

<details>
<summary>Platform Notes</summary>

The package builds native images for `linux/amd64` and `linux/arm64`. On arm64, the bundled minimap2 source is compiled with its NEON/aarch64 build flags rather than x86 SSE flags.

Pilon is packaged as the upstream README's `pilon-1.23.jar` plus headless Java, instead of Debian's `pilon` package, because the Debian package pulls a large desktop-oriented dependency stack that is not needed by the TGS-GapCloser script.

No GPU, service port, database download, or long-running GUI session is used.

</details>

<details>
<summary>Boundaries</summary>

The image packages the public upstream pipeline and the correction executables needed by the documented `--ne`, `--racon`, and `--pilon` paths. It does not provide an additional TAFFISH workflow around chunk scheduling, cluster execution, or automatic parameter selection.

The upstream repository also contains legacy or experimental helper directories such as `discards/` and `orientation_correct/` with hard-coded local paths or Python 2-era scripts. They are kept as upstream source context in the release, but this TAFFISH app focuses on the installed upstream pipeline surface.

</details>

<details>
<summary>Smoke Coverage</summary>

The smoke tests verify:

- runtime version/help banners for TGS-GapCloser and bundled minimap2
- availability of `racon`, `samtools`, Java/Pilon, shell tools, and compiled helpers
- dynamic linkage for the core compiled helper
- `tgsseqsplit` on a tiny synthetic scaffold
- the upstream official example in `--ne` mode, checking final assembly and gap detail outputs

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-only with bundled/packaged third-party components.

The TAFFISH wrapper files are Apache-2.0. Upstream TGS-GapCloser is GPL-3.0-only; bundled minimap2 is MIT; bundled Pilon is GPL-2.0; Debian-packaged optional dependencies retain their own licenses under `/usr/share/doc`.

If you use TGS-GapCloser, cite:

Xu et al. 2020. TGS-GapCloser: A fast and accurate gap closer for large genomes with low coverage of error-prone long reads. GigaScience 9(9), giaa094. DOI: [10.1093/gigascience/giaa094](https://doi.org/10.1093/gigascience/giaa094), PMID: [32893860](https://pubmed.ncbi.nlm.nih.gov/32893860/).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
