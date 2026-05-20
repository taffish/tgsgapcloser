tgsgapcloser 1.2.1-r1

TAFFISH wrapper for upstream TGS-GapCloser v1.2.1.

Usage:
  taf-tgsgapcloser --version
  taf-tgsgapcloser -- --help
  taf-tgsgapcloser tgsgapcloser [TGS-GapCloser options]
  taf-tgsgapcloser -- [TGS-GapCloser options]
  taf-tgsgapcloser minimap2 --version
  taf-tgsgapcloser --compile [args...]

Wrapper options:
  -h, --help       Show this TAFFISH help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Pass following arguments to the default upstream command

Upstream command:
  tgsgapcloser --scaff SCAFF_FILE --reads TGS_READS_FILE --output PREFIX [options]

Required upstream arguments:
  --scaff FILE      draft scaffold FASTA
  --reads FILE      TGS long reads or preassembled contigs in FASTA format
  --output PREFIX   output prefix

Correction choice:
  --ne              skip correction; use corrected long reads or contigs
  --racon PATH      run long-read correction, for example /usr/bin/racon
  --pilon PATH      pilon jar, for example /opt/tgsgapcloser/share/java/pilon.jar
  --java PATH       Java executable for Pilon, for example /usr/bin/java
  --samtools PATH   samtools executable for Pilon, for example /usr/bin/samtools
  --ngs FILE        NGS reads for the Pilon correction path

Common options:
  --tgstype ont|pb        long-read type; ont by default
  --thread INT            worker threads; 16 by default upstream
  --minmap_arg STRING     custom minimap2 arguments, for example '-x asm20'
  --min_idy FLOAT         minimum identity for candidate filtering
  --min_match INT         minimum matched length for candidate filtering
  --chunk INT             split candidate reads into chunks
  --pilon_mem VALUE       memory passed to Java -Xmx for Pilon
  --p_round INT           Pilon correction rounds
  --r_round INT           Racon correction rounds
  --g_check               enable gap-size difference checking
  --min_nread INT         minimum reads that bridge a gap
  --max_nread INT         maximum reads that bridge a gap
  --max_candidate INT     maximum candidate alignments used for filling

Examples:
  taf-tgsgapcloser -- --help
  taf-tgsgapcloser tgsgapcloser --help

  taf-tgsgapcloser tgsgapcloser --scaff input.scaff.fasta --reads corrected.fa --output sample_ne --ne --thread 8

  taf-tgsgapcloser tgsgapcloser --scaff input.scaff.fasta --reads raw.fa --output sample_racon --racon /usr/bin/racon --thread 8

  taf-tgsgapcloser tgsgapcloser --scaff input.scaff.fasta --reads raw.fa --output sample_pilon --ngs ngs.fq.gz --pilon /opt/tgsgapcloser/share/java/pilon.jar --java /usr/bin/java --samtools /usr/bin/samtools --thread 8

Command mode:
  taf-tgsgapcloser minimap2 --version
  taf-tgsgapcloser tgsseqsplit --help
  taf-tgsgapcloser racon --version
  taf-tgsgapcloser samtools --version

Container contents:
  tgsgapcloser pipeline script and tgsgapcloserbin helpers
  bundled minimap2 2.17-r943-dirty from the upstream release asset
  racon, samtools, Java runtime, and /opt/tgsgapcloser/share/java/pilon.jar
  upstream README, examples, licenses, and source metadata under /opt/tgsgapcloser

Important notes:
  TGS reads must be FASTA. Upstream warns that FASTQ TGS reads can crash the program.
  FASTQ is only for the optional --ngs Pilon path.
  The upstream script writes restart markers named done_step*_tag.
  Use a clean output directory or a fresh output prefix for each run.
  v1.2.1 writes PREFIX.scaff_seqs and PREFIX.gap_fill_detail.

Boundary:
  This app wraps the installed upstream pipeline surface. Legacy source directories
  such as discards and orientation_correct are not promoted as stable TAFFISH commands.

Smoke coverage:
  version/help/linkage checks
  helper command availability and tgsseqsplit on a tiny scaffold
  official upstream example in --ne mode
