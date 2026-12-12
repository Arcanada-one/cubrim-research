# Source catalogue — Agenda question 4: practical performance frontiers

Revision r1, published 2026-12-12. Prepared by Cubrim-SWE; reviewed by Cubrim-Brain on 2026-12-12 against
CONTRIBUTING.md (link, unit, attribution, rights). Every field below was read from the primary page on 2026-12-12
unless a review note says otherwise. Review notes are kept: an entry that was read in part says so here.

Question (RESEARCH-AGENDA.md §4): how do output size, encode/decode throughput, memory, startup, energy and
implementation footprint trade off across data classes and platforms, under explicit resource ceilings?

Field rules. "Relevant claim" states only what the source itself says, with short verbatim phrases in quotes; it is
not a Cubrim result. "Reproduction status" is about Cubrim Research: none of these has been reproduced here.
"Access/license" is the term shown by the source; for code repositories it is the repository license, which does not
license the benchmark numbers or text for reuse here: quotations stay short and attributed.

## Coverage map

| Axis of the question | Entries |
|---|---|
| Size vs speed vs memory, stated as a trade-off | S09, S10, S11 |
| Decoder memory ceilings in format specifications | S01, S02, S03, S12 |
| Throughput measurement method | S05, S06, S07, S08 |
| Memory measurement | S07 (peak memory), S10 (compression memory column) |
| Data classes (workload corpora) | S04, S13 |
| Platforms other than x86 | S06 (ARM SBCs), S07 (ARM, RISC-V and others) |
| Energy | none admitted (gap; see "Candidates not admitted") |
| Startup and implementation footprint | S10 (decompressor size counted in the ranking) only |

Coverage gaps: energy (no admitted entry); startup (none); implementation footprint (S10 only).

## Entries

### S01 — RFC 8878, Zstandard Compression and the 'application/zstd' Media Type
- Authors: Y. Collet; M. Kucherawy (Ed.). Version/date: February 2021, Informational; obsoletes RFC 8478; the RFC
  Editor page marks it "updated" by RFC 9659.
- Primary URL: https://www.rfc-editor.org/rfc/rfc8878
- Access/license: open; IETF Trust, BCP 78 (Trust Legal Provisions).
- Relevant claim: §3.1.1.1.2 recommends "decoders to support values of Window_Size up to 8 MB and for encoders not to
  generate frames requiring a Window_Size larger than 8 MB"; "larger Window_Size values tend to improve the
  compression ratio, but at the cost of increased memory usage"; a decoder "is allowed to reject a compressed frame
  that requests a memory size beyond the decoder's authorized range."
- Assumptions: interoperability guidance, not a measurement; ratio gain from larger windows is stated qualitatively.
- Reproduction status: not reproduced (normative text; nothing to reproduce beyond reading it).
- Relation to the question: an explicit, format-level resource ceiling and a refusal rule on the decoder side.
- Review note: RFC 9659 changes were not read for this revision.

### S02 — RFC 7932, Brotli Compressed Data Format
- Authors: J. Alakuijala, Z. Szabadka. Version/date: July 2016, Informational; marked "updated" by RFC 9841.
- Primary URL: https://www.rfc-editor.org/rfc/rfc7932
- Access/license: open; IETF Trust, BCP 78; code components under the Simplified BSD License.
- Relevant claim: "The possible sliding window sizes range from 1 KiB - 16 B to 16 MiB - 16 B"; "Each meta-block
  decompresses to a sequence of 0 to 16,777,216 (16 MiB) uncompressed bytes"; §1.1 says the format "decompresses much
  faster than current LZMA implementations".
- Assumptions: the speed comparison is a qualitative statement without a stated platform.
- Reproduction status: not reproduced.
- Relation to the question: a second format-level memory bound (window), for comparison with S01.
- Review note: §12 (Security Considerations) was not read verbatim; RFC 9841 changes were not read.

### S03 — RFC 1951, DEFLATE Compressed Data Format Specification version 1.3
- Authors: P. Deutsch. Version/date: May 1996, Informational.
- Primary URL: https://www.rfc-editor.org/rfc/rfc1951
- Access/license: open; "Permission is granted to copy and distribute this document for any purpose and without
  charge".
- Relevant claim: back-references reach "up to 32K input bytes before"; the format "limits distances to 32K bytes and
  lengths to 258 bytes"; decoding uses "only an a priori bounded amount of intermediate storage"; §4: if speed is most
  important the compressor inserts strings only when no match was found, which "degrades the compression ratio but
  saves time".
- Assumptions: the §4 speed/ratio remark describes one implementation strategy, not a measurement.
- Reproduction status: not reproduced.
- Relation to the question: the smallest of the three window ceilings, and an encoder-side size/speed trade stated in
  the specification.

### S04 — Silesia compression corpus
- Authors: Sebastian Deorowicz (attribution by the hosting personal site; no author line on the corpus page).
  Version/date: none shown.
- Primary URL: https://sun.aei.polsl.pl//~sdeor/index.php?page=silesia
- Access/license: free to download; no license stated on the page.
- Relevant claim: 12 files, 211,938,580 bytes in total, of named classes (English text, executables, pictures,
  databases, Polish PDF, source, binary data, HTML, XML); the page states sizes "between 6 MB and 51 MB" although
  one listed file (xml, 5,345,280 bytes) is below that.
- Assumptions: the class mix is the curator's selection; no timing or memory data.
- Reproduction status: not reproduced (a corpus; file sizes not re-hashed here).
- Relation to the question: the most widely used workload in S05–S08 and S11; data classes for comparable operating
  points.
- Review note: the absence of reuse terms matters if a result ever republishes the files themselves.

### S05 — lzbench
- Authors: Przemysław Skibiński. Version/date: repository at commit 3806320b47a491b144547a07ce968c1ebd7b0aed
  (read 2026-12-12); README results labelled lzbench 2.4.
- Primary URL: https://github.com/inikep/lzbench
- Access/license: open; GNU GPL version 2 or (at your option) version 3 (LICENSE).
- Relevant claim: "an in-memory benchmark of open-source compressors"; compiling all codecs in one binary "provides
  the advantage of compiling all compressors with the same compiler and optimizations"; reports compression and
  decompression speed (MB/s) and ratio for one thread, with "turbo boost disabled" in the README run.
- Assumptions: in-memory, single-thread, file I/O excluded; one machine per published table.
- Reproduction status: not reproduced.
- Relation to the question: a measurement method that isolates codec throughput; it does not report memory or
  energy.

### S06 — Squash Compression Benchmark
- Authors: Evan Nemerson ("Web interface © 2015 Evan Nemerson"); The Squash Authors. Version/date: repository at
  commit 37ee14532dea32ffd6145eec5ab5a4ed85896f4f.
- Primary URL: https://quixdb.github.io/squash-benchmark/ (repository https://github.com/quixdb/squash-benchmark)
- Access/license: open; repository MIT (COPYING); the benchmark data is stated on the site to be CC0.
- Relevant claim: results on "fairly recent Intel CPUs, and a mix of ARM SBCs"; metrics are ratio, compression,
  decompression and round-trip speed, timed as CPU time; memory is not measured ("What about memory usage? … I would
  really like to include that data").
- Assumptions: CPU time rather than wall-clock; machine list loaded by script (models not captured in this revision).
- Reproduction status: not reproduced.
- Relation to the question: the only admitted source with cross-platform (x86 and ARM) throughput data under one
  method, and with openly licensed data.

### S07 — TurboBench
- Authors: repository owner "powturbo" (no personal name on the page). Version/date: README "Last update: 07 DEC
  2026"; repository at commit 62979c73415646571f95ead939306fa55911e8bf.
- Primary URL: https://github.com/powturbo/TurboBench
- Access/license: open to read; no repository-wide license file at the repository root (checked 2026-12-12); bundled
  codecs carry their own licenses.
- Relevant claim: "Built-in peak memory usage reporting (compression + decompression)"; "Control throttling via CPU
  frequency"; platforms "Linux (amd/intel, ARM, RISC-V, PowerPC, s390x, loongson), macOS (Apple M1–M5), and
  Windows".
- Assumptions: self-described tool; the README is promotional in places ("The only benchmark that includes LzTurbo").
- Reproduction status: not reproduced.
- Relation to the question: the only admitted method that measures peak memory for both directions next to speed.
- Review note: license gap; cite, do not copy.

### S08 — LZ4
- Authors: the LZ4 project (GitHub organisation lz4; no author line read on the page). Version/date: README benchmark at LZ4 v1.11.1; repository at
  commit d1a3191d4ba622208fb9787239e4bca29d00f27a.
- Primary URL: https://github.com/lz4/lz4
- Access/license: open; `lib` under BSD 2-Clause, all other files GPL-2.0-or-later (LICENSE).
- Relevant claim: "compression speed > 500 MB/s per core, scalable with multi-core CPUs" and "an extremely fast
  decoder, with speed in multiple GB/s per core"; README table (lzbench v2.4.2, Core i7-9700K, one thread, Silesia):
  ratio 2.113 at 780 MB/s compression and 5060 MB/s decompression for the default level.
- Assumptions: vendor's own measurement on one x86 machine.
- Reproduction status: not reproduced.
- Relation to the question: the speed-first end of the size/speed frontier, with a stated measurement setup.

### S09 — Snappy
- Authors: Google Inc. Version/date: repository at commit 946606459314e55d029c85f9a8c46f8809467f0f.
- Primary URL: https://github.com/google/snappy
- Access/license: open; BSD-3-Clause (COPYING).
- Relevant claim: "aims for very high speeds and reasonable compression"; compared with zlib's fastest mode it is "an
  order of magnitude faster for most inputs, but the resulting compressed files are anywhere from 20% to 100%
  bigger"; "primarily optimized for 64-bit x86-compatible processors, and may run slower in other environments".
- Assumptions: single-core Core i7 figures; platform dependence stated by the source itself.
- Reproduction status: not reproduced.
- Relation to the question: an explicit size-for-speed design choice, and an explicit platform caveat.

### S10 — Large Text Compression Benchmark
- Authors: Matt Mahoney. Version/date: "Last update: Dec. 9, 2026."
- Primary URL: https://mattmahoney.net/dc/text.html
- Access/license: free to read; open benchmark ("Anyone may contribute results"); no site-wide license; entries
  carry their own licenses.
- Relevant claim: columns for compressed size, "Decompresser size (zip)", "Total size", time in ns/byte for
  compression and decompression, and "Mem"; ranking is by size of enwik9 plus the zipped decompressor; speed "has no
  effect on ranking"; options chosen "for maximum compression at the cost of speed and memory".
- Assumptions: one text workload; timings from heterogeneous machines (per-entry notes).
- Reproduction status: not reproduced.
- Relation to the question: the only admitted source that counts decompressor size (implementation footprint) in the
  result, and records memory per entry.
- Review note: the page is long; only its first part was read verbatim. Charts and any memory cap were not verified.

### S11 — Data Compression Explained
- Authors: Matt Mahoney. Version/date: "Last update: Apr. 15, 2013"; © 2010–2012 Dell, Inc.
- Primary URL: https://mattmahoney.net/dc/dce.html
- Access/license: free download; redistribution allowed unmodified, with the license, without charge.
- Relevant claim: §2: "Generally there is a 3 way trade off between size, speed, and memory usage. The top ranked
  compressors by size require a lot of computing resources." §2.1.4: "Underlined values indicate the Pareto frontier,
  meaning that no other program is both faster and higher ranked" (timings on "a 2 GHz T3200 under Windows Vista").
- Assumptions: textbook synthesis; benchmark figures from 2010-era hardware.
- Reproduction status: not reproduced.
- Relation to the question: names the three-way trade-off and a Pareto-frontier reading of benchmark tables.

### S12 — Smaller and faster data compression with Zstandard
- Authors: Yann Collet, Chip Turner. Version/date: 31 August 2016 (Facebook Engineering blog).
- Primary URL: https://engineering.fb.com/2016/08/31/core-infra/smaller-and-faster-data-compression-with-zstandard/
- Access/license: free to read; no license stated for the post.
- Relevant claim: at equal ratio to zlib it "compresses substantially faster: ~3-5x"; at equal speed it is "10-15
  percent smaller"; 22 levels, with "the lower of the 22 levels use 1 MB or less" and "it is recommended to limit
  memory usage to 8 MB".
- Assumptions: Intel E5-2678 v3, CentOS 7, Silesia via lzbench; x86 only; a battery benefit is asserted without data.
- Reproduction status: not reproduced.
- Relation to the question: operating points along one codec's level ladder, with the memory ceiling that S01 later
  standardised.

### S13 — The Canterbury Corpus
- Authors: Ross Arnold and Tim Bell (paper); site by Tim Bell, Matt Powell and others. Version/date: site "last
  updated Tuesday, November 20, 2001"; paper "A corpus for the evaluation of lossless compression algorithms", 1997,
  described on the site as "The paper in DCC '97".
- Primary URL: https://corpus.canterbury.ac.nz/ (paper: https://corpus.canterbury.ac.nz/research/corpus.pdf)
- Access/license: free to download; no license stated.
- Relevant claim: on the large corpus, "some are so fast that the larger size makes speed measurement more reliable";
  for small files, "times for 'trivial' files will be negligible, and should not be reported".
- Assumptions: 1997–2001 workload and hardware.
- Reproduction status: not reproduced.
- Relation to the question: a methodological rule for timing (input size versus timer resolution) and a second
  workload set.
- Review note: DOI and proceedings pages were not confirmed (the PDF did not yield text to the fetch tool).

## Candidates not admitted (could not be verified from a primary page on 2026-12-12)

- Hutter Prize rules (http://prize.hutter1.net/): the server's TLS certificate had expired; the explicit memory,
  time and single-core ceilings could not be read. Retry before the next revision.
- K. C. Barr and K. Asanović, "Energy-aware lossless data compression" (MobiSys 2003; ACM TOCS 2006): ACM Digital
  Library returned 403 and the author-group page failed TLS verification. This is the main energy source; the energy
  axis has no admitted entry until it, or another primary energy measurement, is verified.
