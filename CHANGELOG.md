# Changelog

Source milestones use SemVer. Entries do not imply a published crate or binary.

## 0.2.5 - 2026-12-07

- Verify leading IEEE CRC-32 checksums in supported finite sequential masters
  and leading checksums of supported opaque masters without decoding their
  descendants. Verify bounded parsed seek indexes and directed finite Cluster
  and BlockGroup checksum scopes before committing a position. Preserve
  explicit unsupported scopes, provisional sequential output, cancellation,
  range retries and read budgets; no full-file integrity guarantee is added.

## 0.2.4 crates.io distribution - 2026-11-04

- Publish the owner-authorized first experimental crates.io package of the
  existing 0.2.4 API under MIT. Restrict Cargo publication to crates-io and add
  registry dependency instructions. No library behavior or dependency changes.
- Retain the documented supported subset, reporting limitation and general
  production no-go. Earlier source milestone dates remain historical records.
- Verify the published archive against source commit db65b55 and its SHA-256;
  build and run a separate registry consumer on Rust 1.89, including a locked
  offline repeat. All required local checks and the candidate hosted CI pass.

## Post-0.2.4 source qualification and documentation

- Add owner-authorized manual GitHub Actions verification of the Rust 1.89 source
  checks and local package construction, with a live workflow badge. No automatic
  triggers, package publication or release artifact uploads are configured.
  Source/API version remains 0.2.4.

- Present the public library through practical examples, consumer contracts,
  source-only setup, scoped comparisons/evidence and explicit readiness limits.
  Add local source/MIT/Rust/disabled-CI badges tied to authoritative metadata;
  align Cargo and GitHub descriptions/topics with reading, seeking and writing.
  Audit absent Git tags/releases without creating one. Source/API version stays
  0.2.4; no crate or release artifact is published.

- Localize the GigaSTT numeric PCM difference to a 53-byte original Opus packet
  before container trim, mixing and resampling. Direct and consumer Rust calls
  agree; native libopus differs under checked settings. Preserve a separate
  direct-decoder VBR framing counterexample and a local repeatable regression.
  No unlace parser defect, codec-conformance verdict or production code change
  follows; source/API version remains 0.2.4.

- Complete an isolated GigaSTT WebM/Opus pilot on unchanged unlace 0.2.4:
  14 shared packet/diagnostic PCM matches, 16 exact same-decoder crop controls,
  252 bounded decode processes and 29 model processes. Preserve two consumer
  fixture refusals, corrected trim, soft-EOF differences and the failed numeric
  PCM gate. Three natural clips retain zero errors across 14 reference words;
  no broad recognition or transparent-replacement production approval follows.
  Keep consumer dependencies, source copies, models and measurements local.

- Make the source repository public under explicit owner authorization after a
  reachable-history audit. Keep Cargo publication and hosted Actions disabled;
  no crate, tag or release artifact is published. Distinguish public source from
  packaged release and production approval. Source version remains 0.2.4.

- Reorganize documentation into current contracts, verification/release guidance
  and indexed historical evidence. Shorten the README, preserve original seek
  and verification records in explicitly historical pages, and correct stale
  license, milestone and indexed-finalization wording. No library/API change or
  source-version bump; the current source remains 0.2.4.
- Remove confirmed local build caches while retaining pinned executables, raw
  qualification evidence and media. No project history or measurement is removed.

- Qualify the unchanged 0.2.4 library in a bounded concurrent local consumer:
  28 processes, 7,168 attempts, 3,964 full-field matching successful windows and
  3,204 explicit Busy refusals, with no admitted deadline misses. Record fixed
  admission limits, fault/race controls, independent cleanup and memory evidence,
  preparation cost and blocking-provider failures. Scope the go decision to the
  prepared local profile; general production and publication remain unapproved.
- Correct and independently review local pilot worker cleanup after partial
  startup/dispatch failures. Preserve source/API version 0.2.4 because no library
  behavior changes; raw operational harnesses and measurements remain local.

## 0.2.4 - 2026-11-02 (unpublished source milestone)

- Add PreparedSource and exclusive SeekSession APIs retaining the original
  provider and existing verified seek state across consumer openings. Atomically
  seek before returning a session; preserve cancellation, revision/fatal latches
  and full suffix fidelity. No index import, provider replacement, disk storage
  or process-restart persistence is introduced.
- Make full fallback preparation explicit and stronger than ordinary catalogue
  readiness. Yield between phases to preserve one configured read operation per
  call; refuse incomplete warmup rather than publishing partial readiness.
  Add lifecycle, equal-snapshot isolation, budget and compile-fail regressions,
  an executable example and prepared-session fuzz trace comparisons.
- Qualify 112 previously unconsumed prepared windows within the fixed 250 ms
  reference criterion, including advisory-evicted data/provider-cache resets.
  Retain all fourteen advisory-evicted prepared first-from-construction misses
  and the full setup cost. Already-retained 0.2.3 readers perform similarly;
  this is an ownership/lifecycle API, not a new parser-speed claim.
- Record 84 reference processes, 252 windows, a separate 364-trial ordinary-reader
  competitor refresh and allocation/storage tradeoffs. No actual consumer rollout,
  new-file latency guarantee, public release or general production approval follows.

## 0.2.3 - 2026-11-02 (unpublished source milestone)

- Reuse complete verified selected-track fallback summaries after a successful
  seek transaction. Preserve source revision/cancellation checks, exact original
  scan-work charges, catalogue order/ties, verified absence and chosen-cue
  attestation. Failed scans never accumulate a usable cache; read reports remain
  actual I/O. No default or explicit limit increases.
- Record the storage tradeoff: private catalogue entries grow by 64 bytes on
  Linux x86_64, up to 4 MiB extra nominal entry storage at the unchanged default
  entry limit, plus capacity/allocator overhead. Chosen-cue-only readers also
  reserve it; preparation allocations can fail earlier under memory pressure.
- Add regressions for reused reads, unsorted/tied times, track absence, scan-work
  charging, key invalidation, late failure/cancellation and forged cues. Retain
  first-use latency failures and fresh-handle regressions in the paired report.
- Define the supported experimental subset, compatibility and current private
  reporting process. A monitored public contact and publication authorization
  remain owner prerequisites; no public release or production approval follows.

## 0.2.2 - 2026-11-02 (unpublished source milestone)

- Group bounded index-header and Block-prefix reads to reduce provider calls
  during preparation and verified fallback seeks. Preserve parent boundaries,
  short-read validation, source identity, cancellation and completion checks,
  without adding caches, allocation or dependencies or increasing limits.
- Add regressions for bounded admission, repeated exact suffixes, header widths,
  truncated parents and invalid markers across short reads/range retries.
  Document grouped-request availability and error-order implications. Record
  first/repeated seek measurements and the unchanged reference criteria in the
  0.2.2 qualification report; historical failed trials remain visible.
- Close the large fixture's secondary-track refusal within 500,000 calls. Retain
  a 439 ms miss in the 41/42 passing fixed-budget follow-up and the much slower
  advisory-evicted first-packet observations. No general production approval
  follows from lower logical calls.


- Adopt the owner-selected MIT license, include its notice in source packages
  and resolve the licensing readiness gate. Publication remains disabled.

- Record the authorized second-agent review and bounded library-reference pilot.
  Preserve large ranged call-budget refusals and a 521 ms latency miss against
  the fixed 250 ms criterion. Document staged-output controls, corrected local
  supervisor cleanup, provenance limits and remaining consumer/license decisions.

- Record 1,484 paired time/RSS and 324 allocation trials for 0.2.1 against
  preserved 0.2.0 and pinned readers, including natural speech and large mixed
  inputs. Retain source/clock gates, cache effects, slower competitor cases,
  small-input regressions, broad ranges and the 8 KiB memory tradeoff.

## 0.2.1 - 2026-11-02 (unpublished source milestone)

- Reuse the reader's checked frame ranges and initialized I/O scratch instead of
  rebuilding large buffers for each block/poll. Preserve parsing, timing, trim,
  limits and completion contracts. The 8 KiB scratch is now retained per reader;
  no heap allocation or public API requirement is added.

- Qualify 5.39 hours of licensed natural speech and a physical 2.92 GB mixed
  container with complete bounded native packet, decoded-span, continuation and
  seek checks. Preserve fixture mux changes and the default mixed-seek budget
  refusal explicitly; no application SLA or broad production claim follows.

- Strengthen writer fuzzing with a guaranteed-valid acceptance lane and portable
  oracle controls after a second-agent review reproduced missed false-refusal
  and terminal-state mutants. Enforce successful/failed/preflight state classes
  and record 18,000 follow-up mutations separately from production defects.

- Add an optional bounded writer state fuzz target with caller-record/output,
  preflight and terminal-I/O oracles, deterministic sink faults and separate
  versioned replay. Record native packet/seek checks and explicit campaign gaps;
  normal builds still need no extra tools or dependencies.

- Record separate public-release and production readiness gates. Local packaging
  succeeds; license/publication decisions and broader production qualification
  remain open. No public release, license grant or visibility change is implied.

- Refresh performance comparisons for audited 0.2.0: 952 time/RSS and 210
  separate allocation trials, strict metadata and payload-only Rust admission,
  a common seek-aware input cache, and synthetic writer layout cost. Preserve
  adapter-induced overreads, slower long-file iteration and all trial ranges.

## 0.2.0 - 2026-11-02 (unpublished source milestone)

- Reject Opus CodecDelay values whose difference from exact pre-skip is a whole
  nanosecond or greater in either direction. Fix the previously accepted negative
  one-nanosecond boundary in both reader and writer through one shared check.
- Require printable ASCII before the first null terminator in EBML String fields,
  including CodecID. Preserve valid termination semantics and UTF-8 field rules.
- Deduplicate writer Cluster header serialization. Record a module-by-module
  audit, exhaustive delay-boundary regression and repeated corpus/fuzz evidence.
- Cut the private 0.2.0 source milestone for the accumulated reader/writer API.
  This is not a public release, license grant, tag or package publication.

- Add a tiny-chunk continuation example, pinned supplemental implementation
  studies, own multilingual speech packet/PCM checks and a requirement audit.
  Preserve explicit unsupported/failure observations and existing benchmark scope.

- Add initial encoded WebM writing with separate live and indexed output, all
  lacing modes, exact clock/delay/trim preservation, bounded fallible state and
  explicit finish receipts. Poison partial I/O and retain failure stage/cause;
  generic flush success is not atomic publication or storage durability.
- Add a staged selected-audio remux example and writer regressions covering
  every-byte output failure, finalization faults and verified cue destinations.
  Independent packet, mixed VP8/VP9, multiple-audio and scoped decoded checks
  pass; record an ordinary FFmpeg laced-padding playback disagreement explicitly.
- Pack finite Clusters within explicit byte/time/tick bounds, with a direct path
  for oversized blocks, explicit flush and separate block/Cluster counts. The
  six-hour output now completes classic libwebm under the original memory cap.
  Breaking relative to the initial writer: configuration/receipt fields expand
  and default block writes buffer one Cluster until rollover, flush or finish.
  See the writing migration notes; zero packing bounds restore direct emission.
  These incompatible additions are included in this 0.2.0 source milestone.

- Record pinned selected-audio comparisons against five competitor libraries,
  including separate classic/incremental libwebm adapters. Gate exact fields
  before timing; report repeated startup/throughput, process RSS/allocations,
  read volume, seek windows and unfavorable cases without an overall ranking.

- Add optional dependency-free coverage-guided fuzz tools with original synthetic
  seeds, bounded input processes, retained findings and a bounded reducer. Record
  exact scope/coverage and 39,000 mutations without treating success as safety.
- Extend every-byte positional I/O and work-refusal regressions. Qualify all
  1,080,001 packets and exact timeline/final trim of an original six-hour Opus
  container; retain the default before-first-cue seek budget refusal explicitly.

- Add separate selected-audio seeking over immutable positional sources: attest
  real Segment/Cluster boundaries, parse bounded Cues/SeekHead and verify used
  cue destinations against actual selected-track blocks before restarting.
  Report actual time/position, declared/effective preroll, explicit scan fallback
  and suffix-only completion; skipped media and decoder state stay unverified.
- Preserve packet state across cancelled/unavailable seek requests. Add a file
  seek example, hostile/ranged-input regressions and 32 exact suffix comparisons
  across eight pinned sources, including native MediaRecorder and YouTube.
  No matched competitor seek or performance claim is made.

- Add bounded positional input over provider-versioned immutable snapshots and
  a separate Read + Seek adapter. Report capped missing-range requests, actual
  read work and explicit extent-log truncation; latch observed source changes
  and inconsistent EOF/read counts. This is input infrastructure, not yet a
  container seek API or index validator.

- Validate A_OPUS initialization, channel/rate/delay relations and exact pre-skip
  samples; expose compatible OpusHead fields without decoding or changing bytes.
  Report integer-nanosecond quantization explicitly instead of silently rounding.
- Add located typed Timing errors for malformed/conflicting initialization and
  timing metadata. Preserve whole-block signed padding across all laced frames;
  refuse padding beyond a known block duration before emitting packets.
- Qualify exact mono/stereo decoded start/end spans with independent libavformat
  trim metadata and the same external libopus decoder, with no Cargo dependency.
- API migration from the initial integer-only milestone: Track literals require
  `opus_timing`, Packet literals need `block_discard_padding_ns`, and DemuxError
  matches need Timing. Generic timing Invalid errors become located Timing
  causes. These incompatible changes are included in 0.2.0; the original 0.1.0
  stays unpublished.

- Preserve MaxBlockAdditionID track declarations and safely skip bounded opaque
  BlockAdditions on unselected tracks. Selected-track additions remain explicit
  unsupported errors, including when additions precede the group's Block.
  Track struct literals must initialize the new `max_block_addition_id` field
  (default metadata value 0); this incompatible addition is included in 0.2.0.
- Qualify selected audio packet bytes/order and CodecPrivate on pinned native
  Chromium MediaRecorder and completed YouTube audio against FFmpeg and Nestegg.
  Record sanitized corpus identities and scope; raw media/results remain local.

- Add bounded sequential selected-audio packet events over `Read`, with stable
  track identity, codec metadata, checked signed nanosecond timing and explicit
  uncertainty for later laced frames lacking DefaultDuration.
- Retain BlockGroup data until late reference/duration/padding metadata is known;
  preserve encoded packet bytes and apply CodecDelay to timestamps exactly once.
- Enforce aggregate metadata/track/work limits and supported document constraints;
  reject unsupported content encodings, codec state/additions and CRC explicitly.
- Add a sequential audio manifest example and container-level regressions for
  every-byte truncation, interrupted input, selection, lacing and terminal errors.
  Decoded trim and broader corpus/performance qualification remain unfinished.
- Add zero-allocation, schema-driven EBML framing over `Read`, with retained
  partial headers, `WouldBlock` continuation and explicit final source EOF.
- Enforce finite parent boundaries and schema-driven unknown-size termination;
  refuse unsupported IDs and invalid forms without scanning payloads.
- Bound depth, declared metadata/payload/skip sizes and per-poll read work.
- Add allocation-free Block/SimpleBlock frame views for no, fixed, Xiph and
  EBML lacing, preserving track number, signed relative timestamp and flags.
  Enforce block/frame/count/lace-work limits with malformed-input regressions.
- Add sequential framing example and deterministic streaming regressions.
  The framing/block cores remain available separately from the demuxing subset.

## 0.1.0 - 2026-11-01

- Establish the private, unpublished, zero-third-party-dependency Rust project.
- Add allocation-free EBML ID and size parsing with explicit incomplete input,
  size sentinels and canonical IDs, including RFC 9559's legal 0x80 ID.
- Add boundary/exhaustive tests, an executable example and local Rust 1.89 checks.
- Record container design, competitor evidence and matched qualification rules.
  Full WebM/Matroska demuxing is not implemented in this milestone.
