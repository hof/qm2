# Maxima project documentation

This is the main technical documentation for Maxima. Keep it current as the
engine evolves and keep it short: describe current behavior, not its history.
`AGENTS.md` is the quick entry for contributors and coding agents.

## Contents

1. [Engine and goals](#1-engine-and-goals)
2. [Engineering conventions](#2-engineering-conventions)
3. [Code layout](#3-code-layout)
4. [Search and evaluation](#4-search-and-evaluation)
5. [Build and debugging](#5-build-and-debugging)
6. [Testing and performance](#6-testing-and-performance)
7. [CLI and local tablebases](#7-cli-and-local-tablebases)
8. [Private project records](#8-private-project-records)
9. [Opening books and persistent experience](#9-opening-books-and-persistent-experience)
10. [Python runner and project CLI](#10-python-runner-and-project-cli)
11. [Connectors](#11-connectors)

Keep chapter numbers stable; append new chapters rather than renumbering existing
ones. List chapters with `rg '^## ' MAXIMA.md` and locate topics with
`rg -n '<term>' MAXIMA.md`.

## 1. Engine and goals

Maxima2 is a C++26 UCI chess engine with bitboard move generation, PVS alpha-beta
search, NNUE evaluation, Syzygy tablebases, and experimental royal-losers support.

### Goals

- Improve playing strength, correctness, performance, and reliability.
- Make clean, understandable code a first-class goal: clear control flow,
  explicit state ownership and coherent interfaces.
- Preserve the engine's focus on speed: efficient chess algorithms, high search
  throughput, and compilation tuned for the target CPU.
- Standard chess uses NNUE exclusively. Tablebases cover only their installed
  piece counts.

## 2. Engineering conventions

- Keep code clean, understandable, and maintainable. Judge simplicity by how
  easily behavior and invariants can be understood and changed safely. Prefer
  focused functions, explicit dependencies, and purposeful abstractions. Explain
  the reasoning behind heuristics and subtle invariants where it helps readers.
- Use snake_case for new project-defined identifiers and filenames. Preserve
  externally defined names, such as UCI commands and options.
- Prioritize missing engine fundamentals and substantial measured strength gains
  over complex changes aimed at marginal Elo improvements.
- Keep heuristics understandable and independently testable. Justify added
  complexity with measured benefits.
- Before implementing or substantially changing a chess algorithm, read the
  relevant [Chess Programming Wiki](https://chessprogramming.org/) articles.
  Follow their references to original papers and engine implementations when
  assessing technical details. Treat
  [NNUE](https://chessprogramming.org/NNUE) and
  [Late Move Reductions](https://chessprogramming.org/Late_Move_Reductions)
  as required reading for their respective workstreams; validate designs and
  tuning choices in Maxima.
- Treat performance as a first-class requirement. Preserve useful low-level
  techniques, including intrinsics and assembly; use profiling and benchmarks
  to guide hot-path changes and compiler choices. Compare Release builds with
  identical positions, limits, and compiler flags, checking NPS, time to depth,
  and playing strength rather than assuming any one metric proves improvement.
- Order independent hot-path guards by cost and rejection frequency so cheap,
  selective conditions avoid expensive work. Preserve required terminal and
  score-bound precedence. Defer calculations until their first consumer and
  reuse valid results; measure caches and incremental maintenance against
  recomputation. Choose storage widths from proven ranges and actual layout,
  while keeping arithmetic efficient and safe from overflow.
- Always use curly braces for `if` and `else` bodies, including single returns.
- Prefer incremental changes with clear ownership and explicit dependencies.
- Commit each completed, tested increment with its regressions and relevant
  documentation before moving on. Use a one-line Conventional Commit message
  (`type(scope): description`) with no body or footer.
- Keep board representations, hashes, ply counters, and search stacks consistent
  through operations that own their invariants.
- Validate external input before changing engine state. Assertions supplement
  validation; they do not replace it.
- Use atomics or locks for shared mutable state. `volatile` is not thread
  synchronization.
- Support search and evaluation improvements with correctness checks and
  relevant performance or playing-strength evidence. Distinguish measured
  results from assumptions.

## 3. Code layout

- `src/`: engine, UCI handling, board state, move generation, search, NNUE
  evaluation, hash tables, time management, and Polyglot opening-book support.
- `src/w17/`: royal-losers search and handcrafted evaluation.
- `src/tablebase.*`: Maxima's Syzygy adapter and probing policies.
- `third_party/fathom/`: pinned MIT-licensed table decoder.
- `tests/`: native correctness tests and raw-UCI lifecycle tests.
- `tests/data/`: independently generated certificates (SEE, search trees,
  boundaries) and small offline Syzygy fixtures.
- `runner/`: independently packaged Python CLI, UCI orchestration, suites,
  matches, tablebase downloads, experience tooling, and their tests.
- `tools/install_nnue.py`: verifies and installs the bundled native network offline.
- `networks/`, `tablebases/syzygy/`: downloaded data, ignored by Git.

CMake generates `generated/maxima/version.h` inside each build directory from
`src/version.h.in`. Do not edit generated headers.

## 4. Search and evaluation

Search is fail-soft PVS with quiescence, a shared transposition table, and
worker-owned histories. Every selective rule below is a heuristic: none is a
proven bound. Royal losers (`Wild=losers`) has its own search in `src/w17/` and
shares only the root driver; the rules in this chapter apply to standard chess.

The losers search is one PVS tree for both sides with a material evaluation.
When only one side has non-pawn pieces, the usual large piece bonus is withheld
if every pawn is blocked head-on by an enemy pawn and neither side has a pawn
capture. The remaining material score is a heuristic; search still decides
forced wins and rule draws.
Every move costs a ply. Captures are compulsory past the horizon too, and in check
every evasion is searched. A quiet node past the horizon stands pat, unless its
side is in a streak: its last quiet move was answered by forced moves only. That
side then has to prove the streak, a forced win; any proven win ends the proof.
The proof is a depth-first proof-number search (df-pn): our streak tries are OR
nodes, the defender's forced replies AND nodes, and it always works on the try
that is cheapest to prove or refute, counted in open replies, instead of finishing
one try at a time. A try starts at its number of capture replies; a defender
capture onto a square we defend starts as the likeliest escape. Its own table keeps
proof numbers and proof lengths, keyed by position and whether the last move was
a check without a capture, for every losers search of the process. A streak goes on with quiet moves that leave
the opponent a capture, or with a check, never two checks without a capture
between them. A streak move is skipped when the opponent can end the streak: his
captures come from one piece, one of them lands on a square we defend, and after
our recapture he is left with no capture or check, while we attack nothing else.
In the main tree, quiet moves that give the opponent a new capture are never
reduced; other quiet moves are pruned near the horizon and reduced from depth 2.
Quiet moves are ordered by the captures they leave the opponent, fewest first,
new captures before pending ones.

Search pruning, reductions, extensions, histories, ordering, correction and TT
evaluation caching are fixed parts of the standard search. They have no UCI
enable/disable switches. Operational controls include hash size, time overhead,
pondering, opening book, evaluation file, variant, tablebases, `TimeFactor`
(percent of the clock budget, 100–200, default 100, capped at half the clock), `TimeMoves` and
`DrawContempt` (default -10 cp) and `ShortDrawOffset` (cp, -50 to 50, default 0). Changes affecting
score compatibility stop and wait for active search jobs and clear the TT; unchanged or rejected values keep the cache.

Draws come in two kinds. Long draws (fifty moves, tablebase draws) keep the game going and score
`DrawContempt`. Short draws (repetition, stalemate, dead material) end it at once and score
`DrawContempt + ShortDrawOffset`, but never below -10 cp unless the contempt itself is lower, so steering
away from a quick draw cannot give a position away. A negative offset prefers playing on, for example
to let an opponent's clock run; a positive one takes a quick draw in a dead drawn position. The offset
may change every move without clearing the TT: a nonzero offset salts the TT keys, so entries searched
with another offset never match, and with no offset the keys are the same as before.

### 4.1 Nodes and repetition

One node is counted per move made, including quiescence moves; null moves,
re-searches of a made move and pruned moves are not nodes. `go nodes` uses the
same counter.

Search owns its configuration and pre-root repetition history. At the root,
repetition requires three occurrences; below it, the first earlier match in game
or search history scores as a draw. Repetition identity ignores en passant
squares without a legal capture. Irreversible moves and null moves bound history
scans. Checkmate takes precedence over the fifty-move draw at 100 halfmoves.

`UpcomingRepetition`: below the root, when `alpha < draw`, search checks whether a
legal reversible move reaches an earlier position (a two-choice key-difference
table, confirmed by full legality and the resulting key). A confirmed move
raises alpha to the draw score before the TT probe and cuts off if that reaches
beta; it is not a floor for later fail-soft returns. A singular search's
excluded-move node skips this check.

### 4.2 Root and iterative deepening

Depth one keeps the picker's legal order; each later iteration reorders the root
list by running the picker with the previous best move as hash move. Root LMR
keeps the first three moves at full depth.

`Aspiration` searches from depth two with a window of
`12 + score * score / 30155` around the previous score. A fail low moves beta to
the window midpoint and alpha to `score - delta`; a fail high moves beta to
`score + delta` and repeats one ply shallower per consecutive nondecisive fail
high (reset by a fail low). Delta grows by a third per retry. Reports keep the
iteration depth.

### 4.3 Interior node order

1. Abort, stack ceiling, mate-distance pruning, draw adjudication, tablebase
   probe, upcoming-repetition alpha raise.
2. TT probe. Only non-PV nodes below halfmove clock 90 take score cutoffs, and
   only with a legal or absent TT move: exact scores on either side of the
   window, lower bounds at or above beta (one ply deeper than the node), upper
   bounds at or below alpha. Proven mates need no depth. PV nodes use the entry
   only as a move hint.
3. Static evaluation (section 4.9) and the improving flag: the eval is above
   that of the same side's last evaluated position two plies back, else four
   plies back; with neither, the node counts as improving. Checked nodes are
   never improving.
4. Node pruning, non-PV and outside check only. A TT bound on the far side of
   the eval refines it (exact scores always) for reverse futility.
   - Razoring: `eval < alpha - 300 * depth` runs qsearch on the null window; a
     nondecisive result at or below alpha returns.
   - Reverse futility, depth 1–8:
     `eval - (100 * depth - 100 * improving_without_threat + |correction| / 2) >= beta`
     returns `beta + (eval - beta) / 3`. A threat is an enemy pawn/minor/rook
     attacking a more valuable piece; a legal quiet TT move vetoes the cut.
   - Null move at expected cut nodes with depth above two and
     `eval + 132 * improving >= beta + 8 * depth`, never twice in a row. It is
     skipped when a TT upper bound is below beta or a TT lower bound's move wins
     more than two pawns. The reduced depth is
     `depth - 4 - depth / 3 - min((eval - beta) / 174, 4)`, one more with a
     tactical TT move. From depth 12 a cutoff is confirmed by a normal search at
     the null depth with null moves disabled in its subtree.
5. IIR: at PV or expected cut nodes from depth six without a legal TT move,
   search one ply shallower.
6. ProbCut from depth five: captures and promotions passing
   `see >= (threshold - eval) * 3 / 4` are screened by qsearch against
   `threshold = beta + 250 - 50 * improving`, then verified by a reduced
   null-window search (shallower for larger margins, with a correspondingly
   higher bar). A compatible TT upper bound below the threshold skips it.
7. Singular extensions from depth seven, below twice the root depth, for a legal
   TT move with a compatible lower/exact bound at `depth - 3`. A search at
   `(depth - 1) / 2` excluding that move tests `threshold = value - depth`:
   - below it: extend one ply; non-PV nodes extend two when the margin exceeds
     16 cp and three for quiets beyond 64 cp, within a per-line budget of 12
     multiple extensions;
   - otherwise: a non-PV alternative at or above beta cuts off (multicut); a TT
     value at or above beta reduces the move by `3 - pv` plies; a cut node
     reduces it by two.
   The excluded-move node skips the TT, node pruning, IIR, ProbCut, nested
   singular tests, correction updates and the repetition floor; its children are
   ordinary nodes. Without an alternative it returns alpha.
8. Move loop (section 4.4), then the TT store and correction update.

Node pruning never runs in check, at decisive windows, or at reversible clock 99,
where the next reversible move draws unless it mates. Null moves also need own
non-pawn material. Static cutoffs verify that a legal move exists, so
stalemate stays a draw.

### 4.4 Move loop: pruning and reductions

When a conservative bound proves that the existing late-move-pruning predicate
rejects a quiet even with its maximum history, refutation and check bonuses,
search skips its unused check and history queries. Legality and the considered
move ordinal are still evaluated; pruning decisions and move ordering are unchanged.
If that proof already covers every remaining quiet when the picker reaches them,
quiets are not generated and only bad noisy moves follow, so those moves count
fewer considered moves before them.

All move pruning needs one searched legal alternative and a nondecisive best
score, applies in PV nodes too, and checks legality before recording a skip.
Move counts include every legal move considered at the node, pruned ones too.
The predicted depth is `depth - (estimate + 2 * tt_pv - 0.4)`, where the
estimate is the unclamped LMR value for that move in plies.

- LMP: quiets after `(3 + depth^2) / (2 - improving)` considered moves when the
  predicted depth is below nine.
- History pruning: quiets with learned history below `-2048 * depth` when the
  predicted depth is below seven; killers are exempt.
- Futility: quiets need predicted depth below six and
  `eval + 100 * (1 + d) + history / 64 <= alpha`; nonchecking captures need
  depth below eight and `eval + 200 * (1 + d) + victim + capture_history / 64 <= alpha`.
  Promotions, checks and evasions are exempt.
- SEE: captures below `-100 * depth`, quiets below `-50 * depth^2`.

LMR starts at depth three after the first move (the fourth at the root).
Reductions are computed in 1/1024 plies. With `R(i) = 21.3 * ln(i + ln(i) / 4)`
and `m` the move's count, the base is `(R(depth) * R(m) + 503) / 1024` plies, one
more when not improving and `R(depth) * R(m) > 915`. Adjustments in plies:
+0.96 non-PV, +1.56 expected cut node, +0.98 legal tactical TT move, +1.11 TT-PV
node whose cached score failed low, +0.38 per alpha raise; −1.26 TT-PV, −1 cached
entry at least as deep, −0.76 quiet killer or countermove, −1 capture/promotion,
−1.33 giving check, `−min(|corrected − raw| / 100, 2)` and
`−clamp(history / divisor, −2, 2)` (divisor 4096 for captures, 8192 for quiets).
The applied reduction is clamped to `[0, depth − 2]`, so LMR never extends.

A reduced move that beats alpha is re-searched at full depth on the null window,
one ply deeper when it beat the best score by `32 + 8 * (reduction + 1)` and one
shallower when it did not beat it by `new_depth`; continuation-history learning then rewards or
penalizes the quiet move's continuation history. Moves after the first use a
null window; PV nodes re-search in the full window when the score beats alpha.

Hindsight: in a non-PV child of a move reduced by at least 1.39 plies, depth
grows by one when the two static evals sum below zero; after at least 2.44
plies it shrinks by one when they sum above 128. There are no check extensions.

### 4.5 Quiescence

Qsearch searches captures and promotions, plus all legal evasions in check.
Outside check, stand pat cuts at beta,
captures need `see >= -60` and the picker stops at the first noisy move below
that. Rejected noisy moves outside check are excluded without full-score SEE
or a second history lookup: their deferred stage is unreachable. Main search
and check evasions retain full SEE/history scoring for deferred captures.
Futility skips a nonchecking, non-recapture move that does not win
material when `eval + 350 <= alpha`, raising the best score to that bound. In
check, after one evasion, evasions that lose material are skipped; quiet
evasions stay searchable. After exhausting tactical candidates without searching
a legal move, a separate legal-move probe detects stalemate unless upcoming
repetition already supplied a legal witness for this position. Stand-pat and TT
cutoffs do not prove that a legal move exists. Outside check, a pawn off every
rook/bishop ray from its own king with an empty single-push destination proves
a legal move. Otherwise the probe tests adjacent king destinations directly
against enemy attacks with the old king square vacated, then falls back to fresh
move generation and legality checks. Results are
fail-soft. `QsearchTT` probes and stores qsearch results at depth 0 in the
main table; null-window qsearch nodes below clock 90 take cutoffs from any
bound, and any valid TT move is searched first.
The TT move is decoded only after TT and stand-pat cutoffs. The picker checks
its geometry when selecting the hint. Search checks king safety after move
pruning, immediately before making the move. Check detection runs only when
futility needs its check exemption or after legality, immediately before make;
a result used by futility is reused. A cached-score cutoff does not require a
playable hint.

### 4.6 Move ordering and histories

The picker stages are TT move, good noisy moves, killers, countermove, quiets,
bad noisy moves. Evasion generation in check is restricted to captures of the
checker, blocks and king moves (king moves only in double check). Quiet scores
combine main, continuation (one, two, three and five plies), and pawn-structure history; captures use capture history
plus MVV/LVA. Threat ordering adds 4000/8000/12000 for a minor/rook/queen
escaping a lower-value attack and subtracts the same for entering one;
Check ordering adds 10000 for a quiet check with `see >= 0`. Picker bonuses
never feed history-based decisions. TT history rewards a validated quiet TT
move whose score caused a cutoff and penalizes the early quiet predecessor that
allowed it. Histories persist across moves; `ucinewgame` resets them.

### 4.7 Correction history

The static evaluation is corrected by learned differences between search results
and the raw evaluation, indexed by pawn structure, non-pawn material per side,
minor and major piece keys (`PieceCorrection`) and the previous two moves
(`ContinuationCorrection`). Updates follow completed searches whose best move is
quiet, outside check and excluded-move nodes, below clock 90, and only when the
bound is informative. The corrected value is clamped below the decisive band.
The fourteen tables take at most half the build machine's per-core L2 cache:
16384 entries each from 1 MiB, 8192 from 512 KiB, else 4096. An unknown cache
size keeps 16384.

### 4.8 Transposition table

Search and qsearch share one table of aligned 64-byte clusters holding four
16-byte entries. Each entry has an atomic 64-bit payload containing depth, a
5-bit age with TT-PV flag and bound, compact move, score and raw static evaluation,
and an atomic full-key XOR verifier. Probes check publication before using the
payload; concurrent replacement may discard cache updates. Stores reselect from
atomic snapshots rather than trusting a previous probe slot. Clear and resize
require all search workers to be idle. The key is the position
hash mixed with a halfmove-clock bucket (clocks 0–13 share one bucket, then
buckets of eight), so scores never cross buckets. Mate and tablebase scores
whose distance exceeds the remaining fifty-move budget are cut back to the
nondecisive band on probe. Score cutoffs stop at clock 90.

Replacement takes the same position or an empty slot, else the entry with the
lowest `depth - 4 * age_distance`. An existing entry of the same position is
overwritten by an exact bound over a non-exact one, or when
`depth + bound + age^2 / 4 + pv` reaches two thirds of its own depth plus
bound; otherwise it keeps its score and takes the newer move and evaluation.
The TT stores the raw network score so other workers and later searches skip
inference; it never authorizes a cutoff. Changes to options, the model or draw
contempt clear the table.
Qsearch passes its existing TT probe result, including a miss, to static
evaluation. A newly computed raw evaluation stays local until the first searched
child, when it is published before recursion. A node without children stores
the raw evaluation together with its result, preserving the final entry while
avoiding a separate raw-evaluation store.

### 4.9 NNUE evaluation

Maxima ships its own HalfKAv2_hm model in `networks/maxima-halfka.nnue`.
SHA-256: `61c2d21510166c79b64bba3fb98b9285f08e922b07487055b4dfb841bd08d3c7`.
The weights and architecture metadata are included in the repository;
builds, tests and normal play require no model download. `python3 tools/install_nnue.py` verifies and
installs the bundled bytes.

The native architecture has 22,528 inputs per
perspective, including both king pieces, with 256-wide accumulators and the
512->32->32->1 integer layers. Each perspective flips
Black vertically, then mirrors files when its king is on a..d. The resulting
king on e..h selects one of 32 buckets; each has 11 piece buckets of 64 squares,
with both king colors sharing bucket 10. Feature indices use constant piece-bucket
and king-orientation tables; the king entry combines its bucket offset and square
orientation. A perspective king move refreshes its
accumulator; the opposite accumulator incrementally updates the moved king's
feature. Other move, capture, promotion and castling changes remain incremental.

The native v1 file is 11,552,745 bytes, with a 177-byte description and
dense payload. It uses version `0x4d584e31`, architecture `0x484b4132` and
transformer `0x484d3031` identifiers. The loader validates native size and identifiers before loading.
Other native models can be selected through `EvalFile`. Training and export do
not activate a model automatically.

The static evaluation leaves material-dependent scoring to the network. It applies
`raw * (1024 - 4 * clock) / 1024 + 28`, then `* (100 - clock) / 100`,
with the halfmove clock clamped to 0..100, in network units (208 per pawn),
converted to centipawns. At clock zero the raw score receives only the tempo
bonus. Correction history is added afterwards without clock damping. Scores are
side-to-move relative and clamped below the tablebase range.

The default model is `maxima-halfka.nnue`. Initial `isready` loads it
before the clock starts; `MAXIMA_EVAL_FILE` overrides discovery, otherwise the
working directory, its `networks/` directory, the executable directory and its
parent are checked. CMake places the verified model beside the built executable
and installs it beside the binary. Retired `eval.nnue` files are not discovered. Missing
or invalid models reject standard searches; a failed replacement keeps the
previous model. Existing saved GUI options pointing to retired weights must be
changed to the native model. Select another compatible model with
`setoption name EvalFile value /absolute/path/to/network.nnue` and `isready`.
Model changes stop the worker and clear incompatible TT entries; each search
holds an immutable model snapshot. Royal losers needs no network.

`src/nnue.cpp` owns the isolated loader and inference. Accumulators are per
search and ply, updated lazily from the nearest ready ancestor; a king move
refreshes its perspective, null moves swap perspectives. One AVX2 pass per
128-value tile applies the whole chain in registers and stores every
intermediate state, so later siblings start one step away. When the immediate parent
is ready, a single piece relocation applies its removed and added columns directly
to each vector. Other immediate-parent updates prepare feature-column addresses
once per perspective and reuse them across both tiles; longer chains retain the
general update path. The loader checks
size, version and architecture hashes. AVX2 feature accumulation, activation
packing and byte dot products (`vpmaddubsw`/`vpmaddwd`) have scalar fallbacks.
Feature weights use 64-byte-aligned, 512-byte columns owned by a vector, preserving
the serialized lane order. Full AVX2 refresh builds addresses once per perspective and sums two
128-value tiles in eight vector registers, storing each tile after all features.
Feature order and int16 wrapping arithmetic are preserved. Refresh scratch
addresses skip default initialization; only the explicitly written prefix is read.
Feature biases, dense biases and dense weight arrays start on 64-byte boundaries.
Dense weights are packed at load time into four-input blocks across outputs,
so AVX2 inference broadcasts each input block and accumulates eight outputs per
vector without horizontal reductions. The loader bounds positive and negative
weight sums before allowing four product pairs to share a widening instruction;
other layers widen each pair immediately and skip zero input blocks. Arbitrary
supported weights and int32 biases retain exact scalar arithmetic and clipping.
Affine dot products are bounded by `input_size * 128 * 127`. Clamping each bias to
the bounds where every possible result already saturates permits 32-bit
addition and clipping without changing the output, even for extreme file biases.
A per-search cache keyed by position holds raw network scores; clock-dependent scaling is
applied on every read.
An independent, fresh-only scalar oracle in `tests/test_nnue_reference.cpp`
checks native feature accumulators and dense inference against the SIMD and lazy
incremental paths. It uses ordinary file rows and wide arithmetic, without a
third-party evaluator. There is no network I/O or Python dependency in the engine.

### 4.10 UCI boundary and time management

The UCI boundary validates positions and moves before committing the new FEN and
repetition history. `position fen` requires six fields, bounded nonnegative
counters, one king and at most eight pawns per side, valid rank widths, and
consistent castling/en passant metadata. Invalid move sequences reject the
entire command, including `forward`.
Moves must match a generated legal move; losers mode also enforces compulsory
legal captures. Rejected input reports an `info string` diagnostic and leaves the
previous position/history intact.
Material evaluation also bounds its pawn-count adjustment lookup for internal
boards constructed without UCI validation. Promotions remain supported.

`setoption` requires the `name` header and validates integers against advertised
spin bounds, boolean values, and the supported `Wild` selections before changing
options. Invalid `go` numeric limits are rejected without starting another search;
clock values must fit the engine's integer clock representation, and depth is
bounded by its search stack. Time-budget arithmetic avoids signed overflow for
large valid clock values. These checks validate supported input; they do not prove
that an arbitrary FEN is reachable from the initial position.

The engine supports orthodox castling and does not advertise `UCI_Chess960`.
Requests to set that option report `info string Unsupported option: UCI_Chess960`
and preserve options and the position/history. `go mate` limits are unsupported:
the whole request reports `info string Unsupported go limit: mate`, including
when the limit follows `searchmoves`. Rejected requests preserve the previous
search settings and do not start a replacement search. As with other `go` and
`setoption` commands, an active search is stopped and awaited first.

Search jobs run on a persistent worker pool. Each request owns a fresh session
containing its captured position, repetition history, limits and atomic stop/ponder
controls. Completion releases job captures before the owner can replace search
state. Stop waits for active jobs; shutdown then joins the idle workers. The
pool grows transactionally and retains existing workers across resizes. UCI
`Threads` (1–256, default 1) selects the standard search worker count; the main
worker is included. Royal losers and book calculation currently use one worker.
Very small node limits use fewer workers to avoid spending their budget on setup.
`info string search_workers N` reports the request's effective search capacity.

Standard search uses Lazy SMP: independent iterative deepening, boards, stacks,
NNUE accumulators and histories cooperate through the shared TT. Hash is one
process-wide allocation, not one copy per worker. Only the main worker applies
soft time decisions and emits UCI reports. Helpers obey its shared hard deadline,
external stop/ponder state and an internal team-stop flag. Internal completion
never releases a ponder/infinite result before the protocol permits it.

Node limits cover the whole team. Workers reserve at most 64 node tickets per
batch; exhaustion can leave unused tickets but never exceeds the requested
count. Periodic atomic counters supply aggregate NPS/TB reports; final counts
include every worker after helpers are idle. Null moves and re-searches retain
their existing counting convention.

Final SMP selection votes by root move from completed exact iterations, weighted
by depth and score relative to the weakest eligible result. Proven wins override
ordinary votes; all decisive losses prefer longest survival. Ties use depth,
score and worker index. Unfinished iterations never vote. Without a completed
iteration, the main search retains its partial-result/legal-fallback rules. The
selected move, PV and score publish together, followed by one `bestmove`.

UCI output serializes complete lines from the command and search threads, so
readiness responses and search reports cannot merge into a malformed line.
Protocol logging is buffered and synchronized. Output reaches stdout before
logging; `bestmove` then flushes the log, and a new game resets it after stopping
the prior worker. Per-line file opens/flushes are avoided. Timed UCI searches
start their monotonic budget when `go` enters the command handler, before
logging, parsing, waiting for the prior search job, allocation, and search setup.
The shared FICS/Lichess move chooser gives the first three played searches after a book move
1.5×, 1.25× and 1.125× the normal time target, once per game. Later book returns do not
restart the allowance. The hard cap stays unchanged; a larger `TimeFactor` takes precedence
without compounding. `BookExitMove` (0–3, default 0) passes the stage to the engine; automatic
tracking belongs to the runner's multilayer book, not native `OwnBook`. Fixed search limits
retain their limits.

Standard chess on a sudden-death clock (with or without increment) budgets by the expected number of moves
left, measured from 302 Lichess bot games: 50 − 2/5 of the move number, at least 18 (50 early, 34 at move 40,
26 at move 60, 18 from move 80). The previous search's score adjusts it: over three pawns the game ends sooner
(×3/5), between half a pawn and three it lasts longer (×6/5); the result stays within 16–50 moves, and
`TimeMoves` scales it (16 keeps it). The budget is clock/horizon plus the increment, the maximum four budgets
plus twice the increment, so the clock shrinks by about one horizon-th per move instead of draining early.
The `search_result` line reports the horizon (0 where it does not apply). Otherwise
the time manager assumes the game is decided M moves from now (UCI `TimeMoves`, default 16, range 4–64):
without increment the budget is clock/2M with a maximum of clock/(M/2), so clock/32 and clock/8 by default;
with an increment the clock is shared as if the game were decided in two thirds of M (clock/21 and
clock/5.3 by default), since the increment keeps coming back, and the budget gains the whole increment
and the maximum twice the increment (M more increments shared over M/2 moves), never past half the clock. Below two minutes without increment the
budget shrinks gradually, from clock/2M and clock/(M/2) at two minutes to clock/4M and clock/1.5M at an empty clock
(with a horizon, M is half of it). These M rules remain for the losers variant and for `movestogo`. With `movestogo` the budget is clock/min(2M, moves to go + M/2): as in sudden death until M + M/2 moves to go, then the same for every move, with M/2 budgets left at the control; the maximum is four budgets, at most the clock shared over the moves to go. With more clock than the opponent and at least their increment, the budget gains a sixteenth of the lead and the maximum an eighth; behind on the clock with at most their increment, both lose half as much, never more than half. Every timed search gets at least 50 ms, or 1/16 of the clock when that is
less, with twice that as its maximum.
The UCI `Move Overhead` option reserves 50 ms by default (range 0–5000 ms)
from each allocated clock budget for interface and transport delays. Adjust it
in the GUI engine options; for example, `setoption name Move Overhead value 100`.
The UCI `Server Lag` option (ms, 0–5000, default 0) is the network and server
delay every move pays on top of its think time, as on Lichess; the Lichess client
measures it and sets it before each search. Only increment − lag comes back each
move, so the budget gains increment − lag and the maximum twice that; a lag above
the increment comes off both. FICS needs none: timeseal charges think time only.
The floor holds when the reserve exceeds the allocation. Explicit
`go movetime` limits retain their requested duration. When UCI supplies
`movestogo 1`, clock-based searches also cap both budgets to leave 5% of the
remaining own clock, capped at 1000 ms, or `Move Overhead` if larger. This
reserve replaces rather than adds to the interface reserve at that cap, and
cannot grant time from an increment before the move is delivered. It scales
with the remaining clock rather than assuming a particular period length:
21363 ms leaves 1000 ms, 7338 ms leaves 366 ms and 5000 ms leaves 250 ms
with a 50 ms interface reserve. Other period moves and sudden death retain
their current allocation. The boundary follows UCI's remaining-move count,
not the board's move number; no next-period time is available until the GUI
credits it. Periodic clock startup and deadline handling live in the time manager;
search owns the stop latch, node limit and polling counter. Each node only counts
down; stop requests, the node limit and the clock are checked when the counter
expires. A node limit shortens the interval so `go nodes` still stops exactly at
the budget. Each clock poll uses one ponder-state snapshot. Clock polling tightens
from 5000 visits to 512 within
250 ms of the deadline and to 64 within 50 ms; scheduling or blocking I/O can
still exceed those intervals, so these counts are not a hard real-time guarantee.
Both centipawn and mate scores retain lower/upper-bound qualifiers. NPS uses
reported nodes per second with the reported monotonic elapsed milliseconds; a
zero-millisecond sample uses a one-millisecond denominator. Rates retain unsigned
64-bit range and saturate if that range is exceeded. Reported nodes count moves
made in the search, including quiescence, using the same counter as `go nodes`;
null moves, re-searches of an already made move and pruned moves are not counted. Cancellation suppresses subsequent
full-window re-searches once the first pass has stopped.

Each finished search emits `info string search_result SOURCE completed_depth N
attempted_depth N interrupted 0|1 pruned_moves N`. Sources are `complete`,
`partial`, `fallback`, `book`, `terminal`, or `tablebase`. Completed depth counts
fully finished root iterations; attempted depth can include interrupted work.
The final score and PV depth belong to the selected result, which can remain from
a completed earlier iteration or come from a partially searched root. Partial
root scores use lower bounds; a fail-low score for only a subset of root moves
cannot bound the whole root and is omitted. Only completed root iterations and
terminal/tablebase shortcuts publish exact final scores. Book and legal fallback
moves report depth zero without a score; book selection reports zero nodes.
The engine result snapshot carries the same provenance, bounds and counters.
`interrupted` describes search work, independently of the selected result source;
for example, interruption before evaluating a new root move can leave the previous
completed iteration selected.

Root search keeps the first move as its PV candidate on fail-low. A later move
replaces it only when its score strictly exceeds alpha; a numerically larger
upper bound alone cannot reorder the PV. Failed aspiration windows widen and
re-search without treating those bounds as exact move rankings.

Standard single-worker search retains its last completed exact iteration when
later work is interrupted, matching SMP result selection. An unfinished
aspiration pass cannot replace that move with a fail-low alternative. Before
any iteration completes, the existing partial-result and legal-fallback rules
still apply.

Search deadlines and UCI elapsed times use a monotonic wall clock. Time spent
preparing the search or waiting to run its worker counts toward the budget; a
process pause does not extend the deadline. The `search_result` line names the rule that ended a timed search (`one_move`, `half_max`, `no_time`, `easy`, `normal`, `mate`, `cap`, `draw`, `external`), whether a score swing was active, and the budget. Depth milestones, in order of urgency: 8, 16, 22, for standard chess only (the losers search rarely reaches them). A losers clock search may spend up to half its clock to complete depth 1, which holds the streak proofs; the normal cap returns after it. A losers mate for the side to move stops the search at once (`mate`): the streak proof holds every reply, so no depth past the mate distance is needed. The losers root also ends its iteration at the first proven win: a shorter mate is not worth searching the other root moves. No `easy` stop comes before depth 16. The `normal` stop waits for the next milestone (8, 16 or 22) while it is in reach: at 1.8 times the elapsed time per depth, it must finish by half the maximum time. Once it is out of reach, the `normal` stop applies at the minimum time at any depth: time spent on a milestone the search cannot finish is taken from later moves. No iteration starts if 1.8 times the last one would pass the maximum time. From depth 16, after an iteration that scores the draw value without a score swing, the next one may run only to the minimum time (`draw`). A score swing from depth 6 keeps the search past its normal stops: a rise over 20 cp + 10% of the previous score, or a fall over 20 cp + 5%; a known win needs no extra time; the score size counts on either side of level. A score that moved since our last played move, by the same rise or fall margin, counts as a swing at every depth from 6: the iterations of one search may agree on a score that changed while the opponent moved. The previous score is that of our last played move: a ponder search stopped before its ponderhit searched a move the opponent did not play, and does not count. A new game or a book move leaves no previous score. A search that scored +8 or more at every depth from depth 1 has its win on the board: from depth 16 it stops as `easy`, at half the minimum time, unless the score swings. The other `easy` stop is a root position where no other move got an eighth of the best move's nodes (`is_easy`), from depth 16, three calm iterations after the last swing, at half the minimum time. After a book move the Lichess and FICS clients ponder on the likeliest book reply, or the engine's
quick guess, so leaving the book starts with a filled hash; when our answer to that reply is a book move too, they do not ponder. Pondering suppresses deadline
cancellation until `ponderhit`, without restarting the search. Time pondered
counts: the minimum, maximum and elapsed time all run from `go`, as in a normal
search, except that a ponder search adds a quarter to the minimum. A score equal to
the draw value or a proven win (mate or tablebase) never counts as complex, and a lead on the clock does not raise the budget.
Each iteration completed while pondering takes the normal stop decision
and remembers it, so a hit moves at once when a normal search would have stopped
by then or the maximum has passed, and keeps thinking otherwise.
Explicit zero clocks and `movetime 0` retain a time limit and return a legal
move without requiring `stop`; absent time limits retain untimed search behavior.
`go searchmoves` accepts a nonempty list of legal root moves, including losers'
compulsory-capture rule. It restricts both search and book selection;
illegal or empty lists reject the command. Other supported `go` options can
appear before or after the move list. A search interrupted before evaluating its
first root move returns a legal fallback from that permitted set, rather than
`0000`. This fallback is not a completed evaluation.

In losers chess, king-only wins, checkmate, and stalemate precede draw scoring.
These terminal rules also apply at the UCI root before book lookup: finished
positions report an exact terminal score and `bestmove 0000`. The side to move
wins when both sides have only their kings, matching interior search precedence.
Pondering retains a completed result until `ponderhit` or `stop`; explicit
`infinite` analysis retains it until `stop`, even after `ponderhit`. Depth, node,
and time limits may finish search work but do not authorize these results.
Argument order does not change the limits or infinite intent. This behavior
applies to ordinary searches, terminal roots, and book/tablebase shortcuts.
A bare `go` also waits for `stop`; an explicit depth limit, including 128,
remains bounded. Ordinary bounded searches publish their result when work finishes.
Playable positions reach the fifty-move threshold at 100 halfmoves, including
positions in check; checkmate does not become a draw at higher clock counts.

## 5. Build and debugging

The default build uses C++26 and requires a compiler that supports that mode
(tested with GCC 16), CMake 3.30 or newer, and Ninja. Engine lifecycle tests need
Python 3.7+ with its standard library. Configure with `-DBUILD_TESTING=OFF`
to build the engine without Python or test targets. The separately packaged
runner needs Python 3.8+; see chapters 6.1 and 10. Standard-chess tests require
the bundled native network, or an
explicit `-Dmaxima_nnue_test_network=/absolute/path/to/network.nnue`. CTest
supplies `MAXIMA_EVAL_FILE` to isolate model discovery from its working directory.
Release builds retain `-O3 -DNDEBUG -march=native`; Debug builds retain assertions
and debug symbols. Fathom is compiled separately as C11; a C compiler is also required.
Native CPU tuning means the binary targets the build machine. CMake also reads
its per-core L2 size (`getconf LEVEL2_CACHE_SIZE`) to size cache-bound tables;
`-Dmaxima_l2_cache_size=<bytes>` targets another machine.

BMI2 builds use PEXT to index compact rook and bishop attack tables (about
0.82 MiB instead of 2.25 MiB). Other builds retain multiplication-based magic
lookups. Both backends initialize by enumerating blocker subsets directly,
return the same attacks and preserve move order.

With those tools on your PATH:

```bash
cmake --preset cpp26_release
cmake --build --preset cpp26_release --parallel
ctest --preset cpp26_release
./build/cpp26/release/src/maxima2
```

Use `cpp26_debug` for the corresponding Debug configure, build, and test commands.
Its executable is `build/cpp26/debug/src/maxima2`.

For an isolated Linux toolchain, install [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html), then:

```bash
export MAMBA_ROOT_PREFIX="$PWD/.tools/mamba"
export XDG_CACHE_HOME="$PWD/.tools/cache"
micromamba create -y -p .tools/cpp26 -f cpp26_environment.yml
micromamba run -p .tools/cpp26 cmake --preset cpp26_release
micromamba run -p .tools/cpp26 cmake --build --preset cpp26_release --parallel
micromamba run -p .tools/cpp26 ctest --preset cpp26_release
micromamba run -p .tools/cpp26 ./build/cpp26/release/src/maxima2
```

This workspace's local micromamba executable is `.tools/bootstrap/bin/micromamba`.
The compiler environment lives under `.tools/` and is excluded from Git.
The isolated build links to the C++ runtime in `.tools/cpp26/lib`.
C++26 is required by default; CMake will fail rather than silently select an older
standard. An explicit compatibility build can select `-DCMAKE_CXX_STANDARD=17`.

You can use [Visual Studio Code](https://code.visualstudio.com/) to develop and debug Maxima2 by installing the
[Remote Development Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) and [Docker](https://www.docker.com/).

![Image of VS Code](vscode.png)

### 5.1 Optional Release LTO and GCC PGO

The `cpp26_release` preset enables LTO (`-Dmaxima_lto=ON`); CMake checks
compiler/linker IPO support. LTO applies to Release targets and allows
optimization across source files. `./maxima build --pgo` adds GCC PGO to that
Release build: it builds an instrumented engine, trains it with timed searches
of fixed middlegames (`runner/maxima_runner/pgo.py`) and rebuilds with the
profile. A plain `./maxima build` always switches PGO off again, because a
profile of older sources would reject the build. GCC PGO is selected with `-Dmaxima_pgo_mode=generate` or `use` (default `off`) and
`-Dmaxima_pgo_dir=/absolute/path`. PGO requires Release and GCC for both C and
C++. It instruments the engine and Fathom, uses atomic profile counters, and
supplies the profiling runtime to executables linking the engine library.

Start with an isolated LTO build:

```bash
cmake -S . -B build/cpp26/lto -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_FLAGS= -DCMAKE_CXX_FLAGS= \
  -Dmaxima_lto=ON
cmake --build build/cpp26/lto --parallel
ctest --test-dir build/cpp26/lto --output-on-failure
```

Use the toolchain prefix and cache environment from chapter 5 when needed.
Each configuration owns its generated version header in its build directory,
so configuring Debug, Release, or profiling builds cannot overwrite another
configuration's revision/build-type metadata. Freeze each playing binary with
its hash and build settings. Revision metadata is captured at configure time;
reconfigure from the intended clean revision before freezing a baseline binary.

PGO has three steps: build an instrumented engine, train it with representative
searches, then rebuild with the recorded profile. For example, from the repository
root with the compiler environment active:

```bash
cmake -S . -B build/cpp26/pgo -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS= -DCMAKE_CXX_FLAGS= \
  -Dmaxima_pgo_mode=generate -Dmaxima_pgo_dir="$PWD/build/cpp26/profiles"
cmake --build build/cpp26/pgo --target maxima2 --parallel
./maxima suite:run --engine build/cpp26/pgo/src/maxima2 \
  --suite /path/to/training.epd --nodes 500000 --timeout 60
cmake -S . -B build/cpp26/pgo -Dmaxima_pgo_mode=use
cmake --build build/cpp26/pgo --parallel
ctest --test-dir build/cpp26/pgo --output-on-failure
```

The suite runner requires its Python environment. Its standard-chess EPD input
requires a legal `bm`; these moves are suite targets, not instructions selecting
compiler optimizations. A bounded UCI corpus driver can train other variants
without that EPD scoring requirement. Training must wait for each search result
and quit cleanly so GCC writes the `.gcda` profiles. Do not use correctness tests
as the training workload. Configuration rejects an empty profile directory;
compilation rejects missing and incompatible profiles rather than silently
falling back to untrained optimization.

Include openings, early and late middlegames (quiet and tactical), queen, rook,
minor-piece, pawn, and promotion endgames, with both sides to move. Include
royal-losers searches if that variant will use the optimized binary. Keep books
and tablebases disabled when training search/evaluation code, and use
fixed hash/search options. This search-only workload does not exercise tablebase
decoder probing paths; assess tablebase performance separately before adopting a
production profile. Keep a separate held-out corpus with the same stage coverage
for measurement.

Keep the same source, compiler, build directory, and ordinary optimization
settings between profile generation and use. Save the training corpus and build
metadata with the profiles; start with a fresh profile directory when changing
source/compiler/LTO settings. To test PGO+LTO, repeat both PGO steps in another
build/profile directory with `-Dmaxima_lto=ON` from the start. Do not reuse the
plain PGO profile as evidence for the combined configuration.

Compare ordinary Release, LTO, PGO, and PGO+LTO only after builds and tests stop.
Pin identical C/C++ flags in all four configurations: compiler environment
activation can supply extra flags, while the ordinary presets clear them. The
examples above match the preset's empty additional flag settings.
Use repeated fixed-work searches and alternate execution order, preserving wall
times, search results, and variation by game stage and variant. Instrumented
engines are training tools, not performance candidates. Node/NPS reporting has
the limitations described in chapter 6.1; compiler optimization alone establishes
neither a speedup nor an Elo gain.

See [GCC profiling](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
and [GCC optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
for the underlying flags.

## 6. Testing and performance

Tests must return a nonzero exit code when a check fails, so both direct execution
and CTest detect failures. Detailed test output is available in
`build/cpp26/debug/Testing/Temporary/LastTest.log`. Use `cpp26_release` for
Release checks. When using the local toolchain, prefix these commands with
`.tools/bootstrap/bin/micromamba run -p .tools/cpp26`.

- Run checks appropriate to the change. For engine behavior changes, cover
  relevant move generation, make/unmake behavior, UCI commands, and search
  lifecycle scenarios.
- For concurrency changes, check cancellation, repeated searches, race
  conditions, and scaling across worker counts.
- Use sanitizer builds when investigating memory safety or undefined behavior;
  inspect diagnostics as well as test exit status.
- `python3 runner/tools/uci_stress.py <engine> --seconds 60 --seed 1` drives a real engine with
  random UCI command order and timing, and fails when it stops answering; run it on sanitizer
  builds with `halt_on_error=1`.
- For documentation-only changes, review the content and diff; a build is not
  necessary.

For a small sanity check of pruning/reduction changes, build first and run:

```bash
ctest --preset cpp26_debug -R '^(test_search_features|test_uci_input)$'
```

`test_search_features` holds one minimal trigger per search feature: a position
and window where the feature must fire, plus one case where it must not. Feature
tests never assert node counts or restate tuning formulas. The full preset
additionally covers lifecycle, evaluation, board rules and search contracts.

Use identical Release compiler flags, positions, search limits, and hash size
for performance comparisons. Keep competing builds, tests and editor indexing
out of timed runs; record CPU affinity, cycles and elapsed time. Track nodes, NPS,
and time to depth; only match
testing establishes a playing-strength gain. Test score bounds and cache reuse
as well as best moves. Keep regular tests offline and deterministic.

### 6.1 Position suites through UCI

Position benchmarks live outside the engine. The Python runner uses python-chess
through ordinary UCI commands; the `maxima` shell launcher dispatches tooling.
C++ correctness tests link the engine library, while lifecycle and suite runners
exercise the executable. No suite-specific UCI command or search hook is needed.

```bash
./maxima suite:run --movetime 1000
./maxima suite:run --nodes 200000 --json /tmp/modern.json
./maxima suite:run --suite /path/to/positions.epd --engine /path/to/engine
./maxima suite:run --suite /path/to/positions.epd --syzygy-path tablebases/syzygy
./maxima suite:run --suite bratko-kopec --nodes 200000 \
  --model EvalFile=networks/maxima-halfka.nnue
```

Repeatable `--option NAME=VALUE` and `--model OPTION=PATH` select the evaluator
or search settings. Models are loaded before enabling evaluator options, hashed
in the report, and checked for changes before and after each search. Requested
options must be advertised by the engine. Use identical budgets and settings
for comparisons. Pass `--model EvalFile=...` explicitly so
the runner records the model hash, including when using the default network.

Use `--suite bratko-kopec` explicitly for the historical suite, now 22 positions:
BK.03 and BK.09 were removed following their disputed targets in
[this analysis](https://talkchess.com/forum3/viewtopic.php?f=6&t=57166).
Original IDs are retained; the old 24-position totals are historical.
All expected moves remain diagnostic targets from finite analysis, not proofs
that every alternative is wrong or mandatory engine correctness assertions.
Position scores do not establish Elo; paired matches remain the strength gate.

The runner requires Python 3.8+ and pins the `chess` package from
[python-chess](https://python-chess.readthedocs.io/en/latest/core.html).
Install the package and its dependency in the ignored runner environment:

```bash
python3 -m venv .tools/runner
.tools/runner/bin/python -m pip install -e ./runner
```

On systems missing `ensurepip`, but with system pip available, use
`python3 -m venv --without-pip --system-site-packages .tools/runner` instead of
the first command. The launcher prefers this environment, falls back to the
legacy `.tools/suites` environment, then uses `python3`. The runner is also
installable with `python -m pip install ./runner`, providing a `maxima` command.
Help, build helpers, and the downloader do not import python-chess. Engine
execution through `./maxima` or the binary needs no Python.

The runner accepts standard EPD with one or more `bm` moves in **SAN** (such as
`Nf3`, `Bxe6+`, `O-O`, or `a8=N`), and still accepts legal UCI coordinate moves.
Moves are resolved against the position and normalized to UCI for comparison.
Ambiguous or illegal moves and invalid positions are rejected with a
line-numbered error before the engine starts. Castling uses the letter `O`.
Blank lines and lines beginning with `#` are ignored.

EPD operations can appear in any order. Quoted `id` labels are optional;
`hmvc` and `fmvn` preserve the halfmove clock and fullmove number, defaulting to
zero and one. Other operations are parsed and retained in the original EPD
report field but do not affect scoring: a nonempty `bm` is required, so
`am`-only suites are not supported. JSON includes canonical `expected_san` and
normalized `expected_moves`, along with the original `epd`. For example:

```text
8/8/8/8/8/8/4P3/K6k w - - bm e3 e4; id "pawn advance";
```

The bundled suite is package data under `runner/maxima_runner/data/suites/`.
Each position starts a fresh process in an empty temporary working directory,
so Maxima's automatic book and previous caches cannot affect results. Supported
options are set to hash 64 MiB (or `--hash`), one thread, one PV, no pondering,
no opening book, disabled analysis mode, zero draw contempt, and disabled Syzygy by default for a
search/evaluation baseline. To test the complete engine with local probing, pass
`--syzygy-path /path/to/tables`. The runner resolves the path before changing
working directories, requires WDL files, sets `SyzygyPath`, and sets the probe
limit to five when advertised. Engines without `SyzygyPath` are rejected when
probing is requested. Partial table coverage remains valid; uncovered positions
use normal search. Per-position output and JSON include `tbhits` (zero when no
hit was reported). The JSON report records engine identity and the options
actually applied. Other engines may have additional
book/tablebase options; inspect their configuration when comparing engines.

Only the final `bestmove` determines solved/missed. The report also records the
first observed expected PV move, latest primary-PV score/depth, engine-reported
nodes/time, and wall time until `bestmove`. Wall timing includes the initial
new-game readiness exchange; streaming observations use the runner clock. Reported depth/score can describe the
last completed iteration rather than the final interrupted search. Time/node
limits follow the engine's UCI implementation. Maxima reports visited nodes for
both telemetry and `go nodes`, and reports pruned moves separately in result metadata. Avoid equating node totals across
engines. Time comparisons also depend on hardware and compiler flags.

`--timeout` bounds response waits (default 30 seconds, extended to cover the
requested time budget). Protocol errors/timeouts return nonzero and clean up the
process. Unsolved positions are normal benchmark results and return success.
`--json FILE` saves the complete report after a successful run. Suite results do
not establish Elo; use engine matches for playing strength.

Runner tests exercise parsing, protocol handling, final-move scoring,
isolation, and timeout cleanup offline; they are separate from engine CTest.
The BK strength benchmark is deliberately run manually rather than enforced
as a build check.

### Offline paired-opening matches

Self-play uses the runner and independent UCI engine processes.

```bash
./maxima match:run --engine-a /path/to/baseline --engine-b /path/to/candidate \
    --openings openings.json --pairs 2 --seed 2026 \
    --seconds 10 --increment 0.1 --pgn games.pgn --json results.json
```

Matches keep Syzygy disabled by default. `--syzygy-path /path/to/tables` enables
the same standard-chess table directory for both engines, with probe limit five
and probe depth one where supported. The directory must contain WDL tables,
and both engines must advertise `SyzygyPath` and `SyzygyProbeLimit`. Unsupported
engines or conflicting per-engine Syzygy overrides are rejected before either
engine is configured. The report records the resolved path and applied options.
This enables engine probing; it does not adjudicate games directly from tables.

Use `--variant losers` with royal-losers openings and two engines advertising
`Wild=losers`. Standard is the default. The opening file has this format:

```json
{"variant": "standard", "openings": [
  {"id": "open-game", "moves": ["e2e4", "e7e5"]},
  {"id": "queen-pawn", "moves": ["d2d4", "d7d5"]}
]}
```

Each entry may also specify a six-field `fen`; moves then start from that FEN.
Positions and move histories are validated before launching engines. Select at
most the number of distinct entries with `--pairs`. The fixed seed samples
without replacement; each opening is played twice with engine A assigned each
color. Fixed selection is reproducible, but clock-based searches and results
can vary. Both engines start fresh for every game in an empty temporary directory.
Applied options request one thread/PV, no pondering/book/analysis mode/contempt,
64 MiB hash (adjust with `--hash`), and no Syzygy probing or experience lookup when advertised. The report records
advertised options actually applied, identities, binary hashes, opening-file
hash, selected opening order, clocks, results, and terminations. Other engines
may require additional book/learning/tablebase configuration; inspect the
recorded options before accepting a baseline.

Use repeatable per-engine overrides to compare advertised operational settings:

```bash
./maxima match:run --engine-a build/cpp26/release/src/maxima2 \
    --engine-b build/cpp26/release/src/maxima2 \
    --option-a 'Move Overhead=50' --option-b 'Move Overhead=100' \
    --openings openings.json --pairs 2 --seconds 10 --increment 0.1 \
    --pgn overhead.pgn --json overhead.json
```

Assignments use `NAME=VALUE`; quote assignments containing spaces. Option names
are case-insensitive, duplicate names are rejected, and explicit overrides must
be advertised by that engine. Checks accept only `true`/`false`, spins must meet
advertised integer bounds, and combos must match an advertised choice. Button
options are not supported. Both profiles are validated before either engine is
configured in each game. Hash, threads, PV count, pondering, variant, book,
contempt, analysis mode, Syzygy probe limit and experience controls belong to the
shared match policy; use `--hash` for the common hash size. Optional shared
settings are applied only when advertised, and their values are validated too.

For an external network, use `--model-b EvalFile=/path/to/network.nnue` (or
`--model-a`), rather than a plain `--option` assignment. This repeatable flag
accepts any advertised string option, sets an absolute file path before entering
the temporary engine directory, and records its SHA-256. `EvalFile` and
`EvalFileSmall` overrides require this model flag. File identities are checked
before configuration and after every game; a changed or missing model stops the
match, and a change during a game preserves an unfinished PGN/error record.
Output paths must also differ from model inputs. The JSON records requested
profiles and model identities at match level, plus applied settings, model
identities and advertised defaults per game. The runner cannot prove that an
external engine loaded the requested weights; use the engine's own load/parity
checks before strength testing. Embedded networks are identified by the engine
binary hash. Other default external files are not automatically discovered or
hashed; explicitly select them with model flags for reproducible comparisons.

For a baseline refresh after correctness fixes, finish the relevant native,
lifecycle, sanitizer and runner checks first, then freeze a clean revision with
its binary hash and build settings. Retain the previous frozen binary for
comparison. Freeze distinct variant-specific openings and match clocks before
running both color assignments; longer clocks can reduce short-clock artifacts.
Replay every PGN independently and inspect terminations, applied options and
pair uncertainty before using the corrected binary to judge strength candidates.
A completed small baseline match is not a strength promotion result.

Clocks use seconds plus a per-move increment. The charged time is measured on a
monotonic clock from sending UCI `go` until receiving `bestmove`, including engine
execution and transport delay. Readiness and Python position/history preparation
are outside that clock. Reports retain both total request wall time and charged
search time; engine-reported time is telemetry, never the clock authority.
A late move loses on time,
except when the opponent has insufficient material under the selected variant.
Legal moves are verified before being pushed. Terminal outcomes and available
threefold/fifty-move claims are adjudicated by the independent board. Optional
standard-chess win adjudication is enabled with `--adjudicate-win-cp 1000`.
Starting at full move 20, it requires six consecutive plies of exact main-line
scores at or above that threshold for the same winning color: both engines
must agree, after converting their scores to White's perspective. Missing,
bounded, smaller, or disagreeing scores reset the sequence. Mate scores count
with their winning sign. Configure the sequence and earliest full move with
`--adjudicate-win-plies` (minimum 2, default 6) and `--adjudicate-min-move`
(default 20). Natural terminal/claimable outcomes, clock forfeits and engine
failures take precedence; errors remain unfinished and stop the match. Reports
record the policy and deciding scores, and PGNs mark `Termination "win adjudication"`
with the policy and a final comment. This is an estimated result and can conceal
conversion weaknesses; retain unadjudicated conversion checks separately.
Adjudication is disabled by default, preserving earlier baseline protocols.
`--max-plies` (default 600 searched plies, excluding the opening) leaves a
nonterminal game unfinished, with result `*`.
`--timeout` bounds each protocol response (default 30 seconds); increase it for
long clocks. Protocol/illegal-move failures preserve the current game's partial
PGN and error record, stop the match, and return nonzero. Completed game records
are flushed as they finish; abrupt interruption may lose the active game.
Output paths must be new and distinct from each other and inputs.

Each game also records reported search nodes, search counts, reporting coverage,
and charged wall time separately for White and Black in JSON `search_work`.
Played-move PGN comments include `[%nodes N]` when the engine reports a count.
New match records also retain per-move `search_samples`: reported depth,
selective depth, engine time, tablebase hits, nodes and charged wall time where
reported, plus Maxima's raw `search_result` metadata. PGN comments include
`[%depth D]`. The reported depth may describe an interrupted iteration; use
`completed_depth` from `search_result` when measuring completed search depth,
and count direct tablebase/book/terminal returns separately. Older reports,
including the completed 66-game strength gate, do not contain these samples.
Missing node reports are tracked through `reported_searches`, not treated as
measured zero work. Counts include searched quiescence and exclude pruned moves
for Maxima; external engines may use other counting conventions.

PGNs preserve opening history, setup FEN, clock comments, result, termination,
and `Variant "Royal losers"` for losers. Use
`maxima_runner.matches.read_match_pgn(stream)` to replay these PGNs with the
correct board without changing python-chess's global variant registry. Generic
PGN readers may reject this variant; do not import these into standard experience.

For strength testing, use paired-result SPRT with bounds selected before play:

```bash
./maxima match:run --engine-a /path/to/candidate --engine-b /path/to/baseline \
    --openings openings.json --until-decision --sprt 0 5 \
    --seconds 10 --increment 0.1 --pgn sprt.pgn --json sprt.json
```

`--sprt ELO0 ELO1` uses logistic Elo for A relative to B, with nominal false-positive
and false-negative targets of 0.05 each (`--sprt-alpha` and `--sprt-beta`). Bounds
must be finite with `ELO0 < ELO1`; error targets must be
positive with sum less than one. Declare all parameters before results.
`--until-decision` runs plain SPRT without a time or game-count cutoff, drawing
opening pairs uniformly with replacement from the supplied book. Reports retain
the sampling mode and every selected opening; this measures performance on that
book, and repeated entries are not evidence of broader opening coverage.
This mode rejects deadlines, pair caps and extra futility rules. An explicit
stop file can interrupt it without producing a statistical decision.
For a deliberately bounded experiment, `--pairs` is a cap and requires at least
that many unique opening entries, sampled without replacement.
Each completed color-swapped pair contributes to one
of five buckets: LL, LD/DL, DD/WL/LW, WD/DW, WW, from A's perspective. Incomplete
pairs, engine failures and a lone first game cannot trigger a decision.

The logistic generalized SPRT estimates the paired outcome distribution under
each hypothesis. It stops after a whole pair when the log-likelihood ratio
crosses `log(beta/(1-alpha))` (accept H0) or `log((1-beta)/alpha)` (accept H1).
At the cap, a test without a crossing is explicitly inconclusive. H1 supports
the higher hypothesis against the lower; it does not certify a gain of at least
ELO1. H0 likewise is not proof of equal strength or regression. Error targets
are nominal model-based rates, not distribution-free finite-sample guarantees.
Generalized SPRT has asymptotic error control and assumes independent sampled
opening pairs and stable testing conditions. Larger independent confirmation
at longer clocks remains necessary before promoting a playing change.

`--sprt` is plain SPRT and has no other stopping rule; choose bounds that fit
the expected difference. For a positive decision that must establish a minimum
gain, use the separate `--min-elo 10` mode. It checks simultaneous 95% bounds
after every complete pair and stops with `minimum_gain_established` or
`below_minimum_gain`. All stopping modes are exclusive.
Minimum gains must be finite within [0, 200] logistic Elo, always A relative
to B; put the candidate in A. Reports identify the mode, target score, minimum
Elo, allocated budgets, declared number of checks, bounds and stop reason.
A cap without a crossing is inconclusive; incomplete/failing pairs cannot stop.

For a network comparison at equal search budget, use `--nodes 10000` instead of
`--seconds` and `--increment`. Each move sends only a UCI node limit, without
chess clocks. Scheduling delays remain in wire/wall telemetry and cannot cause
a time-forfeit result. PGNs declare `TimeControl "-"` and `NodeLimit`; JSON records
the budget, null clocks and zero charged clock time. The engine-response watchdog
still reports a stalled engine as an unfinished error, never an opponent win.
This mode can use `--sprt ... --until-decision` without a match duration or game
count cutoff. Start a new test when changing search budgets; do not combine its
evidence with timed games. Node-limited results measure strength at that node
budget; they do not measure time management or strength per second.

For timed offline self-play that excludes interface and scheduling delays, add
`--clock-source reported`. This explicitly trusts the current search's final UCI
`info time` as elapsed seconds when charging the chess clock. Wire and total wall
time remain recorded separately. Missing, negative or nonfinite reported time is
an unfinished engine error; an engine that reports exhausting its chess clock
still loses on time. PGN `ClockSource` and JSON `clock_timing` identify this policy
so it cannot be confused with ordinary wire-timed results. The default remains
`--clock-source wire`; neither option changes online bot clock accounting.

The confidence rule uses pair scores in [0, 1] and radius
`sqrt(log(2 * maximum_pairs / bound_alpha) / (2 * completed_pairs))`.
Hoeffding plus Bonferroni controls all declared pair checkpoints, including
optional stopping. It requires representative random opening-pair sampling
and stable, independent playing outcomes; two games in a pair need not be
independent. Predeclare the cap and rules before fresh games, do not extend
the cap after inspecting results. The bound is conservative for small gains;
SPRT and confidence-bound decisions answer different questions.
See [Hoeffding's original bounded-sum inequality](https://doi.org/10.1080/01621459.1963.10500830).

For optional early stopping, predeclare `--sequential-check-pairs N`. `--pairs`
then sets the maximum number of opening pairs; checks occur after every N whole
pairs and at the maximum. Each check uses a two-sided Hoeffding interval with
error budget `0.05 / ceil(maximum_pairs / N)`. The union bound (Bonferroni)
provides at least 95% coverage across the planned checkpoints under the same
opening-pair sampling assumptions as fixed-sample matches. Stop when the
adjusted interval excludes 50%; otherwise finish the maximum sample. This is a
conservative checkpoint rule, not SPRT, and does not establish equivalence when
inconclusive. For example, `--pairs 50 --sequential-check-pairs 10` allows five
checks over at most100games; each checkpoint interval has99% coverage. Reports
identify the checkpoint confidence, total confidence, stop reason and whether
stopping was early. A successful early stop has `complete=true` although fewer
than the requested maximum games were played. Interim noncheckpoint reports
have no interval. Omit the flag for the existing fixed-sample95% workflow; do not
use those unadjusted intervals to decide when to stop.
The bound follows [Hoeffding's inequality](https://www.stat.cmu.edu/~larry/=stat705/Lecture2.pdf)
with an equal allocation of error across the predeclared checks.

JSON counts A's wins/draws/losses and unfinished games. The score estimate is the
mean of complete opening-pair scores, each game scored 1/0.5/0. The final 95%
confidence interval uses the conservative Hoeffding bound over pairs, retaining
within-pair dependence. It assumes independent pairs representative of the
opening population; narrow or biased opening sets limit conclusions. No interval
is reported until every requested pair finishes, avoiding interpretation of
partial or selectively completed runs as fixed-sample evidence. Small samples
have broad bounds; in fixed-sample mode these are score intervals, not Elo estimates or a sequential
promotion test. Unfinished games or engine failures return nonzero.

### 6.2 Correctness tests and sanitizers

Automated checks protect protocol behavior, chess rules, state restoration,
data integrity, numerical compatibility and safe recovery. Exercise configured
behavior without freezing presentation wording, preferred playing styles,
default mixture weights or heuristic scores. Measure strength and tuning choices
with playing tests rather than treating them as correctness assertions.

`test_uci_input` covers malformed FENs and moves, atomic preservation of position
and repetition history (including unsupported pawn counts), invalid option/search
values, unsupported Chess960/mate requests, special moves, compulsory losers
captures, and large-clock arithmetic. Lifecycle tests verify Chess960 is absent
from advertised options, ordinary castling still works after rejection, and mate
limits in either argument order preserve readiness and do not start searches.
An unsupported mate request stops an active search with exactly one prior result
and allows a subsequent supported bounded search.
Keep confirmed bug fixes accompanied
by focused regressions; passing the suite is evidence for its covered cases,
not a claim that the engine has no remaining bugs.
Correctness checks use engine invariants, independent expected results, or explicit
protocol state transitions. Lifecycle watchdogs bound hangs; they do not establish
performance. Tests must not assume a search depth fits a short clock or require
subsecond response targets on an uncontrolled host. Expired ponder handling is
covered by timer-state and bounded result-authorization checks.
Authorization checks synchronize on search reports instead of fixed worker delays.
`test_uci_output` verifies that concurrent output preserves every message as one
complete line, including scheduling delays between payloads and newlines. It
also checks positive/negative cp and mate score bounds, zero/short elapsed-time
NPS, and unsigned 64-bit node/rate formatting. Deterministic root-reporting
checks cover interruption before/after a child evaluation, previous completed
iterations, partial aspiration bounds for both signs of cp/mate scores, and
visited/pruned counter separation. Raw-UCI checks cover standard/losers node
budgets, result provenance, fallback scores and book result authorization.
Search ownership checks cover preparation/worker delays; lifecycle checks cover
ordinary and zero clocks, bounded ponder/infinite requests in either argument
order, exactly one authorized bestmove, standard/royal-losers terminal roots,
book/tablebase shortcuts, and pause/resume deadlines on platforms with SIGSTOP/SIGCONT.
`test_leaf_search` checks both colors' mate/stalemate at quiescence depths 0,
-1, and -2, terminal score windows, captures reaching stalemate, quiet playable
positions, board/hash restoration, and losers terminal root score signs.

`test_search_ceiling` checks both colors' mate/stalemate and playable checked
and quiet positions at the final stack slot, clocks 0/99/100/101, full/null
windows, standard PVS/quiescence and the losers search, cold/seeded/disabled TT,
legal mate transitions, interrupted restarts, and board/hash/history restoration.
Synthetic placement isolates the boundary without claiming reachable histories
of that length; playable ceiling evaluations remain horizon approximations.

`test_search_boundary` uses independently generated python-chess certificates
for legal move sets, mating moves and clock-100 child results. It checks both
colors, full and null windows, mate distance, fixed production heuristics, cold/warm/disabled TT, parent clock-range propagation, interruption
and restart, and board/hash/history restoration. The certified trees terminate
after one reversible move; they do not establish general selective-search
equivalence or quiescence accuracy before a legal move reaches the draw clock.
Native checks require no python-chess installation. Regenerate or verify the
certificates with `python tests/data/search/generate_boundary.py [--check]` in
the runner environment, and review regenerated data before committing it.

`test_search_tree` checks PVS against independently generated two-ply legal
and minimax certificates, including arbitrary stable nonterminal leaf scores.
Its test subclass supplies independently solved child minimax values before
selective interior search. Root PVS orders moves, narrows windows, re-searches
and stores bounds under the fixed production configuration. This isolates root
window/bound handling from evaluation and interior pruning. It compares every
certified legal move set, crosses cold/warm/disabled TT with full and bounded
windows, and checks state restoration and interrupted re-search restarts.
Verify certificates with `python tests/data/search/generate_tree.py --check` in
the runner environment; native checks need no python-chess installation.

Verify `selectivity.inc` with `python tests/data/search/generate_selectivity.py --check`.

`test_search_horizon` exercises real quiescence at depths 0/-1/-2 and PVS at
depths 0/1 on independently certified capture, recapture, promotion, en passant,
check-evasion and mate trees, including reversible clock 99. Its exhaustive
reference uses certified legal/tactical move sets and terminal scores, Maxima's
static stand-pat labels. It has no alpha-beta pruning, TT or move ordering; it
does not independently validate evaluation or SEE. Full/null windows, fixed production search, cold/warm/disabled TT, incompatible deep entries at quiescence entry,
real repetition histories, node-budget restart and state restoration are
checked. A one-node reverse-futility cutoff is
checked against its documented static margin rather than the unpruned oracle.
This is bounded search-integration coverage, not a general
proof of selective search. Verify certificates with
`python tests/data/search/generate_horizon.py --check` in the runner environment.
Native checks require no python-chess installation.

`test_search_review` checks independently certified both-color castling,
checking castles, attacked transit squares and check evasions at quiescence
0/-1/-2. Every legal child reaches the fifty-move draw boundary; production
stand-pat labels are an explicit shared dependency. It also checks exact-TT
PV truncation/legal text for both variants, missing-move entries, signed root
ordering biases, counters above 32 bits, saturation, sorting and complexity.
Production-default tactical fixture searches check exact warm reuse, disabled
TT, node-budget cancellation, fresh-state restarts and board/hash/history
restoration. Deterministic comparisons use identical selective settings;
they do not assert selective search equals exhaustive minimax. Verify the
castling certificates with `python tests/data/search/generate_review.py --check`.

`test_w17_tt_context` compares royal-losers searches with cold, warm and
disabled tables, both colors, reversible clocks, and repetition history. It
checks exact/lower/upper bounds and legal move hints.

`test_w17_evaluation` checks active material-only scores, classifications and
phase, both colors, cold/warm material caches, symmetry of the covered fixtures,
standard/losers material-cache separation, and board/hash/stack preservation.
King-only search terminals still precede static evaluation and draw clocks.

An address/undefined-behavior sanitizer build can be configured independently:

```bash
cmake -S . -B build/cpp26/sanitize -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build build/cpp26/sanitize --parallel
UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 ASAN_OPTIONS=detect_leaks=1 \
  ctest --test-dir build/cpp26/sanitize --output-on-failure
```

Use the local toolchain prefix and cache environment from chapter 5 when needed.
LeakSanitizer requires an execution environment that permits thread inspection;
the restricted workspace runner may require these checks to run outside its
sandbox. Inspect sanitizer diagnostics and exit codes. Race checking remains a
separate requirement for concurrency changes.

Record the revision, dirty-tree status, binary hashes, positions, limits, build
configuration, and commands. Complete option/model setup with an `isready` /
`readyok` barrier before starting search CPU measurements; sending `setoption`
alone does not wait for configuration to finish. A short benchmark does not
establish a performance or playing-strength gain.

Independent rule/state checks use `maxima_runner.variants.royal_losers_board`,
a python-chess subclass for [FICS royal losers](https://www.freechess.org/Help/HelpFiles/losers.html).
Hand-authored fixtures verify both colors' compulsory legal captures, pinned
captures, capture/quiet check evasions, legal/illegal en passant, all promotions,
orthodox castling, king-only/checkmate/stalemate wins, terminal precedence,
and ordinary claimable fifty-move/threefold draws. Insufficient orthodox mating
material alone does not adjudicate a losers draw.

`test_board_state` checks incremental hashes against freshly initialized boards
and restores bitboards, matrix, active board/history stacks, counters, castling,
en passant, and search-stack pointers after each legal child and an entire
repetition history. The test-only `tests/board_oracle_probe` target also serves
runner integration checks: fixed fixtures and sorted-move random games with
seeds 17, 2026, and 24301 compare complete move sets, every legal child's six-field
FEN, and repetition equivalence against python-chess for standard and losers.
The bridge does not add engine protocol commands. These sampled checks do not
prove exhaustive chess correctness or validate all search/draw/TT behavior.

## 7. CLI and local tablebases

### 7.1 Download command

Download complete Syzygy WDL and DTZ sets through the project command:

```bash
./maxima tablebases:syzygy:download --pieces 4
./maxima tablebases:syzygy:download --pieces 5 --dry-run
```

`--pieces` accepts 3, 4, 5, 6, or 7, including kings; each selection includes
smaller tables needed for captures and promotions. The default is 4. The complete
three- and four-piece set is 70 files, about 4.14 MiB. `--dry-run` lists total
storage without downloading table files. The complete up-to-five WDL/DTZ set
listed by the mirror on 2026-10-17 contains 290 files, 983,957,920 bytes
(938.38 MiB, about 984 MB), including the smaller prerequisites.
`--directory /path/to/tables` selects another destination; the default
`tablebases/syzygy/` is ignored by Git. To download separately while a game is
running, use a staging directory such as `tablebases/syzygy-5-staging/` and leave
the active engine's directory/settings untouched. Activate the verified set
after the game; changing `SyzygyPath` stops the active search.

### 7.2 Engine and UCI configuration

After a Release build, `./maxima` starts the engine (falls back to the Debug build
if Release is absent) when a GUI or pipe launches it; started bare in a terminal it
shows the command help instead, and `./maxima uci` runs the engine there. Enable local tables with UCI commands:

```text
setoption name SyzygyPath value /absolute/path/to/tablebases/syzygy
setoption name SyzygyProbeLimit value 5
setoption name SyzygyProbeDepth value 1
isready
```

The path can contain several directories separated by `:` on Linux. An empty
path (`<empty>`) or a probe limit of 0 disables tablebase use. The initial engine
integration supports up to five pieces; six/seven-piece downloads are available
for later work. Missing tables fall back to normal search, and changing the path
stops the active search and clears cached search scores.

### 7.3 Probing policies

WDL probing resolves proven outcomes at zero halfmove clock, including full
search windows; widening a window cannot replace a solved outcome with static
evaluation. The depth setting limits probes at the highest available piece count;
smaller covered positions may be probed at leaves. Checked nodes retain normal
mate/evasion search. Root DTZ probing respects the current halfmove clock and
selects moves that make progress; ambiguous rounded results at the fifty-move
boundary fall back to search. Unique reversible game history permits direct DTZ play: minimizing DTZ prevents
cycles before the next capture/pawn move, so previously unique positions cannot
become a threefold repetition. If any position has already repeated in that
history (including the current root), a decisive result retains normal
history-aware search; a tablebase draw is still played directly, since repetition
cannot change it.
Missing DTZ files, ambiguous boundary results, and an excluded DTZ move under
`searchmoves` also retain normal search.
Tablebase wins/losses use large centipawn scores, not invented mate distances;
`info` output reports successful probes as `tbhits`. A root tablebase result
still waits for `stop` during infinite analysis or `ponderhit`/`stop` while
pondering before publishing `bestmove`.

### 7.4 Decoder dependency

The probing decoder is the MIT-licensed Fathom library, pinned in
`third_party/fathom/`. Its README records a local population-count signedness
cast; otherwise keep upstream sources unchanged so updates remain reviewable. Maxima's adapter, configuration, score handling, and search policy
live in `src/tablebase.*` and `src/search.*` and follow project conventions.

## 8. Private project records

## 9. Opening books and persistent experience

### 9.1 Native Polyglot book

The engine reads a Polyglot book without modifying it. `BookFile` defaults to
`book.bin` in its working directory; online clients should supply an absolute
path. `OwnBook=false` and `UCI_AnalyseMode=true` disable book selection for future
searches. `<empty>` clears the book path.

```text
setoption name BookFile value /path/to/book.bin
setoption name OwnBook value true
```

Only generated legal book moves are candidates, with their original Polyglot
weights (duplicate entries add their weights). `searchmoves` restrictions apply.
Repeated roots, imminent fifty-move draws, terminal draws and covered Syzygy
material bypass the book for normal search/tablebase handling. Infinite and
ponder searches wait for the appropriate stop/ponderhit before publishing a
book move. Book results report zero nodes and no evaluation.

Native binary experience loading, `ExperienceFile`, `ExperienceDepth`, and all
`experience:book:*` import/analysis/export/inspection commands have been removed,
along with their exclusive storage and migration code. Existing PGNs, JSON,
binary snapshots and legacy databases remain untouched as historical data.
Statistical online learning uses the separate PGN workflow below.

### 9.2 Online opening learning (MaxDrone)

Opening learning is implemented in `learning.py` and both online clients.
Both clients use the same store beneath `MAXIMA_DATA_DIR/experience` (on the shared PVC), publish after every saved game,
and reload before preparing the next game's opening book. A game already in
progress retains its existing view. Saved analysis metadata is passive; only
statistical evaluation/result evidence affects learned book choices.

FICS royal losers uses a separate store at `experience/losers`, with its own
`games`, `index/shared.json`, locks and `players`. PGNs carry
`Variant "Royal losers"`; readers preserve compulsory captures and royal kings
without modifying python-chess's global variant registry. Stores reject games
of the other variant, snapshots identify their variant, and opening selection
filters variant-tagged records. Standard records from older snapshots default
to standard. Losers uses no standard Polyglot/style/mood books, standard online
tablebases, or standard resignation thresholds. Its base book is `book_w17.bin`,
built by `./maxima init` from `books/w17.pgn`: each line starts at a position
(`FEN` header) and holds a move the losers search proved to win (`Proof "mate N"`).
A proven move gets the full Polyglot weight and is always played, before the
learned layers and the search share; the moves leading to that position are not
booked. After each losers game, the learner
adds every move of ours that the engine scored as a mate
for us to `book_w17.bin`, as a proven move. `./maxima books:w17` searches the losers opening book into
`books/w17_search.pgn`: breadth-first over our first moves (`--moves`, default 2)
as both colours, every legal opponent reply expanded and transpositions merged.
Each position gets at least `--seconds` (default 60) of search on `--workers`
engines; the search never stops before depth 1 is complete and books the move
of its last completed depth. A proven mate stops it and is booked as a proof; a
single legal move is booked without a search. `--first a3,b4,f4:130,Na3:70` books
white's first moves side by side instead of one searched move, each with weight
100 or its own (a `[Weight]` header in the PGN), so the learned layers find out
which works best. The file streams one line per
position, so a stopped run resumes. Searched moves get the normal book weight,
so the client plays them without searching while the learned layers can still
reweight them. `./maxima init` builds `book_w17.bin` from `books/w17.pgn` and
`books/w17_search.pgn`, keeps the proofs the games added, and finds the proofs
of the saved losers games (`experience/losers/games`) again, so a fresh checkout
with the experience store gets them back. `./maxima books:w17 --export-proofs`
appends those game proofs that no book PGN holds yet to `books/w17.pgn`, to
commit them. The W17
material evaluator is unchanged; its scores and learning probabilities have not
been calibrated by a new strength test.

Use `./maxima experience:build --variant losers` to rebuild that store, or
`./maxima experience:sync games.pgn --variant losers --player MaxDrone` to import
royal-losers games. Both commands append `losers` to their experience root.
Custom FICS `pgn_dir` places losers PGNs at `<parent>/losers/<directory-name>`
so they never enter the standard PGN directory. Disabling PGN or learning has
the same effect for both variants.

**Storage and concurrency.** Games are first durably saved to
`experience/games/<LearningId>.pgn`. After successful learning, both online
clients invoke `experience:archive` to merge completed games into
`experience/games/<LearningSource>/YYYY-MM.pgn` (UTC game-start month), then
delete the individual pending file. These monthly PGNs are the source of truth;
unfinished games remain individual files. Each includes `LearningSource` (`fics`, `lichess`, or
`local`), `LearningServer`, `LearningColor`, a stable `LearningId`, and the original
metadata, moves, clocks, evaluations and PV annotations. Optional `LearningGroup`
and `LearningResults` tags retain import classification and result-only eligibility.
A pending game is written to a unique temporary file, flushed and fsynced,
then atomically renamed. Monthly appenders share `games/.pgn.lock` across pods.
A per-month byte-offset ID index avoids reparsing old PGNs on routine appends;
an fsynced append journal recovers partial writes before retry or reconstruction.
The pending file is removed only after the monthly PGN and index are durable.
Existing monthly PGNs are indexed on first use. Replays merge stronger annotations
without adding another game; exceptional annotation/result corrections atomically
rewrite the affected monthly file. Repeated publication counts once. A
writer lock covers reading, merging, and publishing `index/shared.json`, which
holds the complete derived game records. Global and human/master/bot evidence is
shared across servers. Personal learning, signature/revenge lines, and player
statistics use `(server, handle)`; readable stats live in
`players/<server>/<handle>.json`. Readers see complete snapshots. The PVC filesystem
must support cross-process advisory locks and atomic rename across the client pods;
this implementation does not provide a network service or configure Kubernetes.

**Imports and rebuilding.** These commands use the shared online store:

```bash
./maxima experience:sync /uploads/games.pgn /data/experience
./maxima experience:sync /laptop/games /data/experience --player Maxima --group bots
./maxima experience:build --experience-dir /data/experience
./maxima experience:archive /data/experience/games/<LearningId>.pgn
```

`experience:archive` accepts multiple individual game paths for migration or retry.
It uses the same command in both online clients, including custom PGN destinations.
Archive failures retain pending files and are reported by the clients. Existing
legacy monthly files are preserved. All pods writing these files must run this
version; shared PVC advisory locks and atomic rename must work across nodes.
This change bounds PGN file growth by month; the existing shared learning JSON
snapshot/player-stat publication and explicit reconstruction still scale with total
history and are not a constant-cost, multi-year learning index.

The sync source can be one PGN or a recursively scanned directory; the destination
is the experience root, defaulting to `MAXIMA_DATA_DIR/experience`. Maxima's side
is inferred from its player/engine tags (including local `match:run` EngineA/B
records); `--player` supplies aliases when inference is ambiguous. `--source`
sets missing source metadata and `--group` supplies missing opponent classification.
Existing provenance and identities survive copies and repeated uploads. New local
matches carry unique game IDs. Legacy PGNs without IDs receive deterministic IDs
from source, server, players, timestamps, starting position and moves; distinct
legacy games identical in all those fields cannot be distinguished automatically.
Malformed games, unsupported variants, and conflicting identities fail ingestion.
Conflicting final results require explicit `--replace`; replaying an unfinished or
less-annotated copy cannot erase a final result or stronger recorded analysis.
Any game length counts: a real result and every searched eval are learned, and
a game teaches nothing only when it has neither. Unannotated uploaded games
contribute result-only evidence; this never invents evaluation or search-quality
evidence. A drawn game with fewer than four searched moves marks our moves as a
draw line. A decisive played result the board does not back (no game end and our
last eval not leaning 1.00 its way: a rage resign, an abandon, a flag) counts
against that opponent only, never in the shared or group layers; uploaded result
archives are trusted.

`experience:build` reconstructs learning exclusively from PGNs: `index/` and
`players/` can be deleted and rebuilt completely. Keep **all PGNs**, including
source/evaluation annotations. Online startup loads the published index directly;
it rebuilds only if that index is missing or invalid, and says so. Run `experience:build`
to recover a durable game whose snapshot publication was interrupted, or after
changing archived PGNs outside the shared store. Experience loading runs before
the online signal controller starts, so Ctrl-C can interrupt a cold rebuild.
The old `games/fics/`,
`lichess/games/`, and `fics/games/` layouts are read and copied into the common
archive without deleting originals. Corrected canonical games take precedence
over their obsolete legacy copies. Stop old client versions during migration;
thereafter both pods must use this version and the same `MAXIMA_DATA_DIR`.
A custom `--pgn-dir` receives the game too; learning still archives a canonical
copy beneath the shared experience root.
PGN comments retain `[%nodes]`, `[%nps]` and `[%searchtime]` (seconds of actual
search, separate from server `[%emt]`). Missing legacy effort is unknown. The
versioned derived index rebuilds from archived PGNs without adding duplicate
result observations.

**Learning signal (Maxima's eval).** Maxima's own `[%eval]` is the source of
truth; an eval can miss something, but not for long. Every move (both
sides, up to and including our first mate score, before the first tablebase position, and past the first
40 plies up to and including our first eval of ±5.00 or beyond, when the game is decided) gets two values from the mover's point of view:

- *eval*: the expected score (`1 / (1 + 10^(-cp/400))`: +1.00 ≈ 64%,
  +3.00 ≈ 85%) of our first searched eval from that move on, or the mean of our
  next four when at least three are below level, so book moves are judged by the
  position they led to, a line we keep scoring badly counts as bad, an opponent's
  later blunder does not make a line look good, and an opponent's move that left
  us at -1.00 counts as a good move for that side;
- *result*: the game result (1, ½, 0), time forfeits included, since an
  opening that sets the opponent thinking is a real gain.

A move's value is `0.8 × eval + 0.2 × result`; either one alone when the other
is missing (book tails, unfinished games). When at least three of the four evals
equal that game's draw contempt (the `DrawContempt` PGN tag, or the ratings in
older games), the line is drawn: it carries no eval, only the result, and our
moves into it join the draw layer (below). Otherwise an eval at the draw score
counts as level (0.00): contempt is not a judgement of the position. A game teaches only when it lasted
10 moves and Maxima searched at least four of its moves: early resignations,
aborts, disconnects, and book-only wins carry a result but no judgement. In the result part a draw is
worth `0.5 + 0.45 × DrawContempt/100` (JDrone's draw factor), so draws are
welcome against stronger opponents and near-losses against weaker ones.

**Learned layers.** Global (all games: what suits Maxima), group (engines `(C)`,
masters with a title, other registered humans), and opponent. A move's rate in
each layer is shrunk toward the layer below (global toward 50%) with a prior of
8 games. Evidence weights: same FICS game type (lightning, blitz, standard) 1,
other types ½; unregistered opponents (`Account "unregistered"`) count in the
global layer only, at ½.

**Multi-layer book.** Each game gets its own multi-layer book: book.bin (the
base: its moves are good in principle), the style books `fire` (sharp, e.g.
gambits), `draw` (playing for the draw), and `experiment`, the current `mood`, and the
learned layers, each with a percentage from the game's profile:

| profile | book | fire | draw | experiment | mood | global | group | opponent | search | revenge | repeat |
|---|---|---|---|---|---|---|---|---|---|---|---|
| equal | 45 | 0 | 0 | 0 | 10 | 15 | 5 | 25 | 5 | 30 | 70 |
| much weaker | 20 | 25 | 0 | 0 | 10 | 5 | 5 | 35 | 5 | 40 | 70 |
| much stronger | 20 | 0 | 35 | 0 | 0 | 10 | 10 | 25 | 5 | 15 | 70 |
| unrated | 30 | 30 | 0 | 10 | 15 | 15 | 0 | 0 | 10 | 50 | 70 |

The layers sum to 100. `search` is the chance per game to leave the book once at a random
ply, so the engine can bring in new moves; `revenge` is the least probability of the
opponent's own winning line (below), and `repeat` the same for our move after a good
result against a stronger opponent.

Rated games slide from *equal* toward *much weaker* or *much stronger* with
the rating gap behind the draw contempt (none within 20 Elo, fully from 120 Elo); unrated games (guests)
play fire, experiment, and the mood. Fire needs an opponent over 100 Elo weaker in rated
games and in every game against a bot: below that gap, or with an unknown rating, its
share goes to the base book. book.bin is the source of truth and is never
rewritten; other layers only add to it.

**Revenge.** When an opponent (guest or registered) beats Maxima, their moves from the
first 24 plies become our line for their colour: next time Maxima has that colour against
them, each of those moves gets at least the profile's `revenge` probability where it is
legal, labelled `revenge` in the log. A win
with that colour serves the revenge; a newer loss replaces the line.

**Deep book learning.** `./maxima books:deep` (and the Lichess bot when idle) searches our first
searched positions from the experience, the most frequent first, at a classical move's time
(180 s: 120 minutes for 40 moves). Without MultiPV it finds up to three moves by exclusion: the
best, then with UCI `searchmoves` the best of the rest, kept while within `--margin` (30 cp) of
the best; a singular move is booked alone. The moves go to `deep.bin` beside `book.bin`, the best
at weight 100 and a move at the margin at 10. `--minutes` and `--positions` bound a run.
Deep analysis uses the shared UCI session configuration, leaving managed options such as
Ponder to python-chess.
`deep.json` beside it says how deep the book is (its weakest search: nodes, depth, seconds, engine).
The book plays `deep.bin` only while that search clearly beats our own for the move (the same
rule as a remembered search: 1.5 × our speed × the move's time × 2/3), so a faster machine or a
slower clock, as in correspondence chess, searches instead of trusting a shallower book.

**Moods.** Like a human who is "in a Dutch mood lately", Maxima plays one theme
repertoire at a time: `books/moods/<name>.pgn` (traxler, dutch, dragon, kings_indian,
scandinavian, parham: 1.e4 e5 2.Qh5!?) built into `<data>/moods/<name>.bin`. With
`"mood": "auto"` (default) each session picks a random mood at its first game and a
different one between games after 24 hours, without reconnecting; `"mood": "dutch"` pins one and `"off"` disables the layer. Games carry
`[Mood "dutch"]`, and registered accounts announce it in a finger note. A mood
only plays where its book knows the position; elsewhere the other layers decide. Percentages are configurable (`layer_profiles` in the
MaxDrone config). In each position:

1. Book layers give each book's move shares; moves under a tenth of a book's
   heaviest weight are dropped within that book. Where book.bin has no move,
   `deep.bin` beside it stands in as the base book.
2. Each learned layer reweights the books' mix by its sampled rate, with the
   engine's experience factor `0.1 + 0.9 × (2·rate)^4` (×1 at 50%, ≈×2.6 at 65%,
   ≈×0.5 at 40%). Rates are Thompson samples, so untried moves keep a chance
   and `variety` (setting or `--variety`) widens (2) or narrows (0.5) them.
   Moves only experience knows (an opponent's good move, an engine novelty) get
   a base share that grows with their games. A game's result counts against our
   expected score from its rating gap (the game's contempt, 4 Elo per cp): a win
   over a much weaker opponent adds little, a draw with a much stronger one a lot.
   Games against a clearly weaker opponent (contempt below −25, over 100 Elo)
   also count less in the overall and group layers: ×0.72 at −50, ×0.3 at −100,
   since their mistakes flatter our evals too. The opponent's own layer keeps
   full weight.
3. A learned layer counts at its percentage × `n / (n + 8)`, n = its games in
   the position; weight a layer cannot use goes proportionally to the others,
   except book.bin's: book.bin is the know-all base, so where it has no move
   its percentage becomes the chance to search instead (unrated: fire 30 against
   search 30), and a style book never decides alone.
   So book.bin and the style books keep their floor, and John's layer counts more as
   games against John accumulate.
4. Proven losers (at least 4 games, rate under 30%) are multiplied by 0.1 in
   every layer, book.bin included. Moves this opponent has only ever beaten us
   with are multiplied by 0.03 at once, so untried moves come first; once those
   have lost as well the shares even out again. Against a stronger opponent, our
   best move here that scored above 50% (a draw counts its draw value) gets at
   least the profile's `repeat` chance, so a good line is walked again. The mood
   is exempt: it keeps its percentage, a damped move gives way to the mood's other
   lines at that position and stays when the mood has none. A move whose final
   share is under a tenth of the likeliest move's is never picked.

   Comfort plays the openings Maxima understands. The first searched eval of a
   game, against anyone, judges the book line before it: our last book move gets
   the whole eval, each earlier one half of the next, so 1.e4 is not blamed for a
   weird line much later. A drawn line (above) gives no comfort score: it is
   neither good nor bad, and the draw layer learns it. A move's comfort score is its mean over the games
   through it. It multiplies the move in every layer but the mood: ×0.1 at -0.70
   or worse, about ×0.3 at -0.35, ×1 at 0.00, up to ×2 from +1.00.
5. Signature lines, for psychology: when our move beat this registered opponent
   three times in a row, each time with our eval after it at 45% or better, it
   gets 70% of the choice there (`signature` in the PGN comment); the rest keeps
   its proportions, so some variety stays. The streak counts games, not time, so
   the line returns when the opponent comes back months later; a loss or a poor
   eval with it resets the streak.
6. The move is drawn from the result. Out of book a learned move is played only
   with real evidence (two games at 50% or more). A deliberate search choice always
   runs an ordinary engine search.
7. Where this would search, the strongest earlier search of the exact position
   (same halfmove clock, first 40 plies, standard chess) is the remembered move. It
   is played directly, shown as `Learn d21 (3.1M nodes)` and `recalled d21` in the
   PGN, when its nodes reach 1.5 × NPS × ⅔ × (clock/30 + increment) and its rate is at
   least 50%; ⅔ is the archive's median real spend. NPS is the engine session's latest search speed,
   kept across games, or before its first search the median of the last 200 archived
   searches; with neither, the move is not played directly. Otherwise the position is searched with `TimeFactor` 175, shown as
   `Learn: thinking longer`, also where the line went badly, so the
   record grows. A ponder hit keeps its search and skips the option, because python-chess
   discards a ponder search when options change; a played remembered move is followed by
   ordinary book pondering.
   Retired `learning_nps` and `learning_margin` settings are rejected as unknown.

The *search* column is the share of games that leave the book once, at a
random ply, so the engine can bring in new moves (a per-move share would
compound over a game).

Style books are Polyglot files beside book.bin (`fire.bin`, `draw.bin`,
`experiment.bin`, not tracked); any Polyglot book works, and `style_books` in
the MaxDrone config points a style at another file, e.g. `{"style_books":
{"fire": "ph-gambitbook.bin"}}` (relative to the project root). A missing file
leaves that style's percentage to the other layers. Our own drawn lines join the
draw layer: where `draw.bin` knows the position they share it by games /
(games + prior), and elsewhere they make up the layer alone.

No published book aims at safe, drawish positions, so `./maxima
books:draw` builds `draw.bin` from the Lichess masters explorer. Our
moves are scored `draw% - 2 × loss%` for the side to move (at least 50 master
games); moves within 0.05 of the safest stay, weighted 100 down to 10.
Opponent replies played in at least 5% of games are followed, most likely
positions first, to 16 plies and up to 2000 positions per colour. The explorer
needs a Lichess token without scopes, from `LICHESS_TOKEN` or `.env` in the
project root (git-ignored); answers are cached in `experience/explorer/`, and
rate limits wait a minute as Lichess asks. A first build takes a few hours.

`experiment.bin` is for fun in unrated games: gambits and surprise first moves
(1.b4, 1.b3, 1.a3, 1.Nc3; 1...b6, 1...a6, 1...Nc6) that unsettle humans, while the
learned layers measure whether they work. `./maxima init` and `./maxima
books:repertoire` build it from `books/experiment.pgn`, one line per game
tagged `[Repertoire "white"|"black"]` so only our side's moves enter the book.
`--styles fire draw` builds those from their PGNs too, replacing the
downloaded books.

Moves are labelled in the terminal and PGN comment with the label, the move's
probability, and each layer's share of it, e.g. `learned 65%: fire 45%, global
13%, humans 13%, John 29%`; `book` when the books gave most, `learned` when the
learned layers did. These shares are logged for tuning the profiles. The book has no
move limit; tablebase positions are left to the tablebases. `--no-learning` (or `--no-pgn`) leaves the
book to the engine.

The decision is built per game at `Creating:` (opponent, group, game type, and
budget are known then) and must be ready before our first move; if it is late,
the global layer alone is used.

## 10. Python runner and project CLI

One repository contains two independently usable components: the C++ engine and
an installable Python runner. The engine owns search, evaluation, time allocation,
UCI handling and native Polyglot book/tablebase probing.
It never imports, embeds, or invokes Python. The runtime boundary is UCI plus
existing book and tablebase files.

The runner uses python-chess for boards, legal moves, SAN/UCI notation, EPD, PGN,
Polyglot keys, and UCI process handling. Its `uci` module uses asyncio for engine
sessions, streaming analysis, response deadlines, cancellation, and bounded
shutdown followed by process reaping. Ordinary CLI entry points run their
event loop with `asyncio.run`.
Sessions accept ordinary `chess.Board` and `royal_losers_board`. Before search,
they select `Wild=standard` or `Wild=losers` when supported; royal losers requires
an advertised combo option containing `losers`. Unsupported board variants and
Chess960 are rejected before analysis. The losers board retains ordinary UCI
position transport and independent rule/terminal semantics. Offline matches
preserve variants in PGN export/replay.
Generic UCI orchestration has no dependency on the Maxima source tree.
Statistical online learning and its PGN archives belong to the Python runner.

The CLI owns repository paths and build helpers. Existing `suite:run`,
`experience:sync`, `experience:build`, `experience:archive`, and
`tablebases:syzygy:download` commands remain available.
Default engine selection prefers Release, falling back to Debug. Installed
commands discover the checkout from the current directory or
`MAXIMA_PROJECT_DIR`; outside a checkout, generic suite commands accept
`--engine /absolute/path/to/engine` and experience/download data defaults to the
current directory. Benchmark positions ship with the installed package.

`./maxima init` prepares a checkout in one command and skips what is already
ready, so it is safe to rerun and suits CI. In order:

- runner (`.tools/runner` with python-chess, unless the current Python has it)
- network: `networks/maxima-halfka.nnue` (the build registers its tests
  against it) and its verified data-directory copy `maxima-halfka.nnue`, through
  the offline `tools/install_nnue.py`
- toolchain: GCC 16+, CMake 3.30+ and Ninja on PATH are used as they are;
  otherwise `.tools/cpp26` is created with micromamba, which is itself
  downloaded (pinned 2.9.0, verified by size and SHA-256) on Linux x86-64
- Release and Debug builds (Ninja's no-op check decides "up to date")
- `book.bin` from the pinned polyglot-books v1.0 archive, verified by size and
  SHA-256; a different existing file is kept unless `--force`
- `fire.bin` (Noomen's Daring carried on by `books:fire`) and `draw.bin` from
  Maxima's `books-v1` release; `--draw` rebuilds it from the
  Lichess masters explorer instead (needs a Lichess token, see 9.2)
- Syzygy tables up to `--syzygy N` pieces (default 5, about 940 MiB; 0 skips),
  skipped offline when the manifest lists the complete set

- `experiment.bin`, the mood books and `book_w17.bin`, built from `books/*.pgn` when
  missing or when their source PGNs changed: a SHA-256 of the sources beside each
  book (`<book>.sources`) decides, not file times, so a checkout, an image or a
  volume rebuilds exactly when the sources differ

`--check` changes nothing, reports each item, and exits 1 when something is
missing. `--no-build` and `--no-debug` skip builds; `--no-books` skips all
books (about 180 MB, not needed by tests).

For CI, a fresh clone needs only git and Python 3.8+ with `venv`:

```bash
./maxima init --no-debug --no-books --syzygy 0
./maxima test
```

Cache `.tools/`, `build/` and `networks/` between runs; init then finds every
step ready and only Ninja's incremental build does work.

`MAXIMA_DATA_DIR` moves the data out of the checkout, for example onto a
persistent volume: books (`book.bin`, `fire.bin`, `draw.bin`), `maxima-halfka.nnue`,
`tablebases/` and `experience/` (PGN games, learning index, player stats).
`init`, the download and experience commands and `maxima fics` all use it; the
engine runs in that directory, so its relative `book.bin` and `maxima-halfka.nnue`
resolve there. MaxDrone sets `SyzygyPath` to `tablebases/syzygy` there unless
configured otherwise. The `.env` token file stays in the checkout.

```bash
./maxima build                 # configure and compile Release (with LTO)
./maxima build --pgo           # Release trained with PGO: fastest, for playing (~4 minutes)
./maxima build --debug
./maxima test                  # Release engine checks, then runner integration checks
./maxima test --debug
./maxima test --engine-only    # CTest, no python-chess required
./maxima test --runner-only    # runner checks against the selected built engine
./maxima uci                   # replace the CLI process with Maxima2
./maxima uci --engine /path/to/engine
./maxima uci --engine /path/to/engine -- --engine-option
```

`maxima uci` uses the Release engine, falling back to Debug. `--engine PATH`
selects another executable; relative paths resolve against the current directory.
Arguments after `--` pass unchanged to that executable, including `--help`.
This command requires only Python's standard library and uses `os.execv`, so
the engine inherits the process ID, working directory, environment, standard
streams, and normal signal handling. There is no persistent Python proxy and no
CLI banner or styling in protocol output. Launch failures report on stderr and
return nonzero. Use `maxima help uci` or `maxima uci --help` for command help.

Build helpers use the existing CMake presets and automatically use the local
micromamba compiler environment when present; otherwise they use tools on PATH.
Tests require an existing configured build and propagate failed commands' exit
codes. CTest contains engine correctness tests, including raw-UCI lifecycle
checks using the Python standard library. Runner tests are separate:

```bash
.tools/runner/bin/python -m unittest discover -s runner/tests -v
MAXIMA_ENGINE="$PWD/build/cpp26/release/src/maxima2" \
    .tools/runner/bin/python -m unittest discover -s runner/tests -v
```

Without `MAXIMA_ENGINE`, real-engine integration tests are explicitly skipped;
`./maxima test` supplies it and runs both layers. Runner test fixtures may use
raw UCI to assert engine-specific behavior; application code uses python-chess.
With the pinned python-chess version, malformed engine `bestmove` responses
may surface as logged protocol errors followed by the response deadline;
the runner still fails and reaps the process. Async lifecycle checks require
local socket access for asyncio's event-loop wake-up mechanism.

JDrone's Java implementation remains operational in its own existing checkout.
FICS play is being migrated onto this async runner (see 10.2); game/clock
orchestration, automation, and PGN capture follow the transport. ICC, legacy
database migration, remote control, and notifications are deferred. Learning
and online book selection stay in Python; native Polyglot probing stays in Maxima.

#### NNUE training tooling

Generation status reads wait through SQLite writer commits and permit SQLite's
normal recovery of an interrupted transaction; they require an existing index
and do not change its journal mode.

`maxima nnue:selfplay --output RUN --positions 10000 --nodes 10000` generates
fresh standard games using the selected engine and network (the existing model
by default). One engine plays both sides with one worker, Hash32, no pondering,
native book or tablebases, and zero draw contempt. Opening diversity defaults to
eight plies: the first four are seeded weighted base-book choices (random legal
moves where the book is absent), and the remainder are random legal moves.
`--book-plies` controls that prefix within `--random-plies`; the selected engine
searches every later move. `--book` selects the opening
book; its hash, teacher hashes, generator hash and settings must match on resume.
Self-play decodes only the root move of each reported principal variation;
continuation moves are unused by the label and tactical filters. Search limits,
score bounds, completed-iteration reports and engine position history are retained.
Other UCI sessions keep full principal variations, and wire logs retain the
original engine output.
For generation analysis, the UCI adapter trusts the selected engine's move
legality and decodes move syntax directly, without replaying reported PV or
best moves on validation boards. It retains scalar search evidence and score
bounds while python-chess still owns readiness, cancellation and process cleanup.
Generation-only services using an older pinned self-play module can opt in with
`MAXIMA_UCI_ROOT_PV_ONLY=1`; explicit session options override this environment
setting. This retains the pinned generator identity while the helper-library
revision is recorded separately in deployment evidence.
Idle-controlled local generation can set `MAXIMA_GENERATION_IDLE_CONTROL` to an
atomic JSON heartbeat containing `allowed` and Unix `updated_at`. Trusted generation
waits between searches when disallowed or when the heartbeat is missing/stale
(30 seconds). Waiting is outside search timeouts and preserves the current game;
generation sessions acknowledge suspension under the shared permission lock. Normal playing sessions are unaffected.

`--diversity` selects the opt-in bounded-v1 recipe: 8–12 opening plies, square-root
book weights, and a 2% alternative-move probe probability through ply160. At most
three probes per game each use the ordinary node budget, searching legal root
moves other than the teacher's first choice. An alternative is played only with
a completed exact score within 80cp of the unrestricted score and matching PV.
Exploration roots are not training samples; later positions retain unrestricted
teacher labels and the actual completed-game result. The full recipe is pinned
in settings. Use new jobs/pools for changed recipes; existing data is preserved.

Samples start at ply16 and exclude checked positions, captures/promotions by
either the played move or the completed iteration's best move, missing exact
centipawn labels, and duplicate positions ignoring clocks. There is no score-based
sampling limit by default: quiet positions in clear wins/losses remain eligible
through conversion. `--score-limit CP` optionally restores an absolute-score filter
for a deliberately restricted experiment. Ordinary finite labels are retained
through the dataset reader too; there is no separate +/-10000cp sampling cutoff.
The current record stores signed16 centipawns (-32768..32767); scores outside that
representation fail explicitly instead of being clipped or silently discarded.
Mate scores stay in PGN/search annotations and are not fabricated CP labels.
Only completed games supply training samples; final
win/draw/loss is attached from the side-to-move perspective. Games reaching
`--max-plies` (default512) remain unfinished PGNs and supply no training rows.
There is no score-based win adjudication. Whole-game splits and global position
deduplication cover the saved run. Each game directory atomically publishes its
PGN, binary shard and hash report. Completed-game hashes are checked on resume;
an interrupted in-progress game is replayed rather than assigned a result.

Each invocation plays at most `--games-per-run` games (default5); repeat the same
command to continue. At the position target it publishes `dataset-N.mxdata`,
containing exactly the first N usable positions from complete games. Game shards
remain available for later targets. This bounded generator currently loads its
saved rows and deduplication keys into memory; it is intended for initial
experiments, with large-corpus indexing still separate work. It never publishes
to online experience or replaces the playing network.

Sampling settings and generator content are fixed for a resumable run. Use a new
output directory when changing a previous score-limited experiment to uncapped
generation; existing datasets, settings and checkpoints are not rewritten.

`nnue:seeds <PGN-or-directory> --output starts.json --player <engine-name>`
selects replayable starting histories near evaluation swings in annotated games.
Selection thresholds, minimum depth and per-game limits are configurable. This
includes cumulative swings across the configured observation window, so a
gradual decline can qualify without a single large move-to-move score jump. The
selector reads search evaluations attached before the annotated move, as in
runner experience archives; those scores select starts and never become new
training labels. `nnue:selfplay --start-positions starts.json` and
`nnue:produce --start-positions starts.json` generate fresh continuations instead
of adding a random opening prefix. Full available history is replayed, and job
seeds vary the starting offset through the pool. Related continuations retain
the same source-family split through shard ingestion and training. Starting
files and generation settings are checksum-pinned for resume.

The same command accepts `.fen` and `.epd` collections with `--selection positions`.
EPD operations supply position metadata, not training labels. For PGNs,
`--selection positions --max-pieces N` samples matching positions with full
available history; `--preceding-plies` can include positions before the selected
transition. `--selection critical --score-position before|after` makes the
annotation convention explicit. `--limit`, `--per-game` and `--seed` bound and
reproduce a pool. `--exclude-dataset` removes reserved roots; also pass those
datasets to self-play so continuations cannot publish reserved positions.
FEN/EPD roots preserve their supplied clocks and rights; earlier history is
unavailable and is never invented.

**Configured generation recipes.** `maxima nnue:generate --config recipe.json`
runs a local worker pool and one canonical store. Source names and allocations
are user choices; the runner has no built-in opening collection, endgame mix,
server or cloud provider. A minimal recipe is:

```json
{
  "version": 1,
  "output": "generation",
  "block": "batch_001",
  "campaign": "my_experiment",
  "engine": "./maxima2",
  "network": "./maxima-halfka.nnue",
  "nodes": 5000,
  "workers": 2,
  "sources": [
    {"id": "base", "positions": 10000},
    {"id": "positions", "positions": 2000, "input": "positions.epd"},
    {"id": "experience", "positions": 1000, "input": "games.pgn",
     "selection": "critical", "options": {"players": ["MyEngine"]}}
  ]
}
```

Paths resolve relative to the configuration file. `--check` validates inputs
without creating a store or starting engines; `--status` reports accepted counts
and quotas. `store` optionally selects an existing canonical store. Nonempty
blocks require an explicit `adopt_existing` source; `existing_sources` can map
previous input hashes to their source names. Existing data is retained, and
unaccounted external writers cause an integrity error rather than silently
changing the mixture.
For an intentional expansion of an unsealed block, `previous_target` specifies
its exact old target. The new source quotas determine the larger target; accepted
rows and deduplication state remain intact. Sealed blocks cannot be expanded.

Each source may configure a book, or an `input` collection with `selection`,
`options`, `limit`, `per_game` and `seed`. `diversity` enables bounded alternative
continuations. Supplied starts sample from their root by default; ordinary
self-play retains its opening warmup. Quotas count accepted, deduplicated rows.
The coordinator fills sources in declared order, retains surplus input, and
seals only when every quota is satisfied. Models, input pools and generation
code are pinned; source changes require a new recipe output or explicit migration.
Worker count can change without changing the data recipe.

For separate machines, run the same command with `--coordinator`. Each worker
runs `maxima nnue:generate --worker-config worker.json`; its configuration contains
`version: 1`, a unique `id`, local `output` and `engine` paths, a `coordinator`
command argument array, and optional `slots`, `network` and `book` paths.
The command invokes the coordinator's `--config recipe.json --rpc` entry point
through an authenticated transport chosen by the operator, such as SSH. No
network listener or infrastructure is provisioned. Workers fetch checksum-pinned
assets, retain partial work, and upload completed labels and compressed PGN
archives. A verified archive receipt precedes removal of duplicate worker files.
Additional workers need their own IDs and an approved engine artifact; `engines`
can list additional binaries for other worker platforms alongside `engine`. Each
assignment and resulting shard pins the worker's selected binary hash. Workers
do not own or write the canonical index. The coordinator heartbeat fails closed
if its supervising process disappears.

On a playing host, worker `idle_control` selects the runner's existing idle gate;
use the same OS user so generation acknowledgements participate in game handoff.
`admission_file` can share funding permission with the playing scheduler.
`admission_command` optionally returns JSON with `allowed` or `funded` to pause
generation; `notify_command` receives queued human-readable notices as JSON on
stdin. These are configured adapters, not dependencies of ordinary play.
`stop_at` and `stop_file` bound generation. Failures retain progress and latch a
review hold; `--clear-hold INCIDENT_ID` clears only the explicitly reviewed
incident. Interrupted submissions reconcile against committed shards, and
repeated submissions cannot count twice. The recipe changes data generation,
not the training objective or optimizer state.

`nnue:selfplay --exclude-dataset reserved.mxdata` removes every position in a
reserved dataset from both generated splits, using position identity without
clocks. Repeat the option to exclude multiple datasets, for example an earlier
training corpus that will be reused. Excluded dataset content hashes become
immutable resume settings; saved shards are also checked against these keys.

The teacher/student workflow has separate CLI stages, usable from a terminal:

| Stage | Command | Responsibility |
|---|---|---|
| Teacher data | `./maxima nnue:selfplay` | Select `--engine`/`--network`, play games and save searched labels/results |
| PGN labeling | `./maxima nnue:data` | Search selected PGN positions with the chosen teacher |
| Student training/export | `.tools/training/bin/maxima nnue:train` | Optional supported HalfKP warm start, validation selection, recovery and verified export |
| Native verification | `./maxima nnue:verify` | Compare exported inference with the built native probe |
| Playing comparison | `./maxima match:run` | Select explicit models for each engine and record paired games |

Use `--help` on each stage for its arguments. Training uses the optional PyTorch
environment described below; generation and native verification do not need it.
These commands do not require an interactive assistant. There is currently no
single named-run command coordinating every stage, dataset merging, experiment
audits and benchmark reporting, or automatically promoting the student to teacher
or to the playing model. Training currently supports CPU execution; the existing
in-memory row loading and run-level indexing are not a billion-position pipeline.

`maxima nnue:data games.pgn --output training.mxdata --positions 256 --nodes 2000`
replays standard PGNs and freshly labels sampled positions with one engine worker,
Hash32, native book disabled, analysis mode and zero draw contempt. PGN eval
annotations are not reused. Sampling starts at ply 16, about every eight plies by
default; even strides alternate one-ply offsets to cover both sides to move.
Checked and terminal/claimable-draw positions are excluded. Input games
are legally replayed before their positions are used. Mate and tablebase scores
are excluded from the ordinary centipawn labels.
Labels use the exact score from the last completed iteration; node-limited
searches can also report an unfinished root or a bound, which is not used as a
training target. Recorded nodes include total search effort, while depth names
the completed iteration used for the label.

The versioned dataset records positions, side-to-move centipawns, actual depth/nodes,
reported game result from that side (unknown for unfinished games), PGN hash and
game/ply provenance, engine/network hashes and labeling settings. Game results
are metadata, not independently verified training labels. Duplicate positions
are removed ignoring clocks. A deterministic source/game hash assigns about 10%
of games to validation, keeping each game's samples together; global position
deduplication also prevents transpositions crossing that boundary within a file.
Older datasets without `split_method` retain their original position-hash split.
Deduplication and split checks apply within each dataset, not across separate files.
Existing output files are never
overwritten; a completed dataset is published atomically. The command needs
only the ordinary runner dependencies and does not change online learning,
books or the active model. Dataset creation is bounded by `--positions` and
per-position `--nodes`; large input PGNs still require replay work.

Binary is the default output; `--format shortfen` selects readable JSONL.
`maxima nnue:convert INPUT --output OUTPUT --format binary|shortfen` converts
existing standard datasets without relabeling. All readers auto-detect the
binary signature and retain compatibility with both text versions.

Binary version 1 has an explicit little-endian 24-byte prefix (`MXNNUEB\0`,
uint32 version, uint32 JSON-metadata length, uint64 record count), followed by
metadata and fixed-size records. Source/game provenance is indexed once in the
metadata. The default record is 64 bytes:

| Field | Bytes |
|---|---:|
| Board: 4 bits per square, a1..h8, low nibble first | 32 |
| Castling rights as a bitboard of eligible rook squares | 8 |
| Halfmove clock and fullmove number, uint16 each | 4 |
| Side-to-move score, int16 | 2 |
| Result (loss/draw/win/unknown), flags (turn/split/Chess960), en passant, depth | 4 |
| Searched nodes, uint64 | 8 |
| Source/game table index, uint32; source ply, uint16 | 6 |

Piece codes are 0 empty, 1..6 white pawn through king, 7..12 black pawn through
king; 13..15 are reserved. Storage permits 64 occupied squares, without imposing
standard-chess legality or king counts. Variant identity belongs in the metadata.
An optional promoted-origin uint64 mask and a fixed-width opaque variant-state
extension increase record size explicitly. Extra state requires a schema name;
callers supply generic boards and separately encoded variant state. Storage does
not implement those variants' rules. Unsupported versions, invalid codes/flags,
truncated files and size/count inconsistencies fail. Values outside field ranges
are rejected rather than truncated. Metadata is limited to 64 MiB per shard.
The writer spools records before atomic no-overwrite publication, and
`nnue_binary.binary_dataset` provides memory-mapped indexed access. Current
`nnue:train` still loads its prototype dataset into memory and rejects other
variants, Chess960, extra variant state and boards beyond its standard limits.

Text dataset version 2 stores `position` using `shortfen`: scan a8 through h1,
write ordinary piece letters, count empty runs across rank boundaries, and omit
the final empty run. The remaining five FEN fields are unchanged. For example,
the initial board is `rnbqkbnrpppppppp32PPPPPPPPRNBQKBNR w KQkq - 0 1`;
`28k27R3K w - - 0 1` leaves the final three squares implicitly empty. Readers
also accept `1K1k5P38r9R w - - 0 1`, with five implicit trailing empties. They
validate runs and board state, reconstruct standard FEN for training/inference,
and still accept version-1 datasets with ordinary `fen` fields. This encoding
is internal to training data; PGNs and engine UCI positions retain standard FEN.

`nnue:shards` ingests bounded binary producer chunks into a shared campaign
store. Manifests record the global store identity and reserved dataset hashes.
SQLite keeps global position keys on disk across blocks and teacher
versions. Install all reserved benchmark exclusions before ingesting any data:

```bash
./maxima nnue:shards --store /data/campaign --block block-001 \
  --exclude benchmark.mxdata worker-001/positions.mxdata
./maxima nnue:shards --store /data/campaign --block block-001 \
  worker-002/positions.mxdata --seal
```

The default block target is100M accepted positions; shards contain at most1M
records. Repeat ingestion with more producer chunks until the target is reached.
Inputs must contain standard positions, valid splits and completed game results.
An optional `--accepted-limit` pauses ingestion below the physical block target
without sealing it. The unconsumed input cursor is preserved; raising the limit
continues the same immutable input without recounting rows. Producers accept the
same option, obey any lower campaign `generation_limit`, and drain completed
games when the limit is reached. This bounds data backlog independently of the
physical block size and leaves the shared campaign STOP signal unchanged.
Each input is transactional and content-hash deduplicated; cross-worker and
cross-block transpositions are removed. Shards retain source teacher/config
metadata and are immutable, checksummed files. A sealed JSON manifest lists only
committed shards. A failed input rolls back its index entries; unreferenced shard
files may remain and can be reused on retry. At a block boundary a persistent input-record cursor preserves the unconsumed
tail. Ingest the same input into the next block to continue; committed prefixes
are never recounted. `--seal --partial` explicitly publishes the accepted
portion after a stop. Sealed blocks cannot accept new inputs. Use local POSIX
storage, one shared store for all campaign ingestion, and retain the SQLite index.
This command does not launch producers or allocate cloud resources.

Freeze an accepted row range while ingestion continues with
`nnue:shards --store /data/campaign --block block-001
--snapshot /data/checkpoints/first --snapshot-positions 25000000`.
`--snapshot-start` selects a zero-based offset, allowing disjoint training batches.
For a batch crossing physical blocks, repeat `--snapshot-range BLOCK:START:COUNT`
instead of the single-block options. For example, `--snapshot-range
block-001:75000000:25000000 --snapshot-range block-002:0:25000000` freezes the
next 50M positions after cumulative 75M. All ranges are read from one consistent
index transaction, must be committed and nonoverlapping, and retain their source
block identities in the manifest, training checkpoints and continuation admission.
Freezing neither seals nor stops the generating blocks.
The output is a new directory containing `manifest.json` and immutable shards;
whole shards use hard links on the same filesystem, and boundary shards are
streamed into new files. This reads committed index entries without sealing or
changing the source block. Store identity, exclusions, teacher metadata and split
assignments are retained. Snapshot creation does not admit training or allocate
budget; campaign readiness and GPU admission remain separate requirements.
For a prepaid GPU trial, `nnue_campaign.initialize_training_snapshot` creates an
independent ledger beside a frozen `manifest.json`, preserving its global store
identity and original teacher. Its explicit funding evidence, GPU-only cost cap
and deadline are required before reserving a training lease. The default maximum
duration is one hour; a longer funded stage requires an explicit positive
`maximum_seconds` at admission, recorded in its funding ledger. Allocation
deadlines and the GPU cost cap still bound the lease.
The trial's expiry stops that training ledger without signalling the generating
campaign or changing its promotional budget. Retain the ledger and training
checkpoints with the snapshot for subsequent review and continuation.
Continuation admission takes both the parent checkpoint and its completed receipt;
their checksum and global store identity must agree before the new ledger pins
the latest experimental checkpoint. Prior source-range history must also prove
that the new trial is disjoint before any allocation; a legacy first-stage receipt
requires its checksum-pinned parent manifest.

`nnue:campaign --store /data/campaign` manages persistent campaign admission
and an allocation ledger. `init --teacher teacher.nnue` pins independent immutable
teacher bytes; no network is activated. Billable allocation requires explicit
`--credit-expiry` (ISO8601 with timezone) and `--credit-evidence` recording verified
eligibility. Omit both for preparation without spend authorization. The ledger
uses integer cents and preserves the $250 envelopes: online20, CPU170, GPU25,
storage18, tests10, margin7. The existing $20 online allocation is committed;
the deposited $5 is excluded. This records budget decisions, not provider billing.

`block NAME` admits one generating/ready block behind active training. Starting
training opens that slot immediately, independently of candidate testing.
For logical snapshot training across physical blocks, `nnue_generation` provides
an explicit controller API. `register_completed` verifies the completed receipt,
latest checkpoint, selected candidate, checksum-pinned manifest and contiguous
canonical source-range history. Register the first stage before its descendants;
each descendant must continue the latest registered experimental checkpoint.
`configure_schedule` chooses the next cumulative checkpoint and subsequent step.
Both must fit the permitted backlog. Recording training progress does not promote
the student or change the generation teacher.

After producers drain and the full physical block is sealed and marked ready,
`advance` admits the next physical block and moves the same CPU allocation to it.
The original allocation deadline, maximum cost and category remain unchanged.
Accepted data defaults to one physical block beyond completed training, using
an intra-block `generation_limit` when necessary. An explicit
`configure_capacity_floor` can allow generation ahead to a chosen cumulative
count without changing completed training, teacher, allocation costs or deadlines.
`configure_capacity_ceiling` sets a persistent cumulative upper bound on accepted
generation, taking precedence over that floor and later training progress. It
cannot discard accepted rows. Ingestion respects it immediately; block handoff
cannot admit another block at the boundary, and snapshots beyond it are disabled.
`ingest_current` serializes
imports with campaign handoff and preserves the global deduplication index and
unconsumed input cursors. Reaching the backlog limit pauses ingestion without
sealing a partial block or setting the shared STOP signal. A later verified
completed stage can open more backlog within the existing allocation.

`prepare_snapshot` freezes the next disjoint logical batch once its accepted rows
exist, including ranges crossing physical blocks. It records readiness and the
latest parent checkpoint; it does not rent compute, admit paid training or remove
any artifacts. These APIs require a caller that enforces worker ownership, disk
guards and independent service lifecycle management. A training ledger or a
conversation-bound watcher does not enforce provider compute shutdown or billing.

`ready NAME` validates the full100M manifest and shared store identity. Allocation
`reserve ID --category cpu --work NAME --maximum-cents 100 --seconds 3600`
requires sufficient category funds and an admitted task. GPU allocations require
ready data and only one may remain reserved. Allocations must end at least48h
before verified credit expiry. `settle ID --actual-cents N` records actual cost,
including overruns; overruns persist a campaign stop. `status` reports remaining
funds and reserved compute requiring release. `stop --reason TEXT` saves a stop
and touches the store's STOP file. Stops remain persistent after restart.

Campaign stores require `nnue:produce --lease ID`; admission is checked before
new jobs and between games, and the allocation deadline limits scheduling. New
jobs must use the registered champion; already pinned jobs retain their original
teacher. Expired allocations or the credit safety deadline persist STOP. Finishing
games and settling actual costs remain possible. No cloud instances are provisioned
or destroyed by this ledger: callers must release the compute it identifies.
Standalone stores without campaign.json retain the independent CLI workflows.

Campaign stages require `nnue:stage --lease ID`. The first stage must warm-start
from the original teacher; later stages must continue the latest experimental
checkpoint. Completion writes `complete.json` with checkpoint/candidate hashes,
validation history and global counters, then marks the block trained. Each
invocation records wall time and presentation throughput under `invocations/`;
these metrics stay outside deterministic recovery checkpoints. STOP/deadline saves
training state at a batch boundary. GPU availability remains separately validated.

`nnue:candidates --store STORE recipe` freezes the engine, opening file, pair cap,
clock and explicit `--sprt ELO0 ELO1` hypotheses before tests. No production gate
is chosen implicitly. `register --block NAME --export DIR --probe EXE` matches the
export to its completed stage and runs native fresh/incremental checks on frozen
network bytes. `prepare --candidate SHA --test ID --lease ID` reserves the sole
active comparison against the current champion and records its exact command.
`run --test ID` executes it; `finish --test ID` imports a separately executed
saved command. Reports must match pinned inputs, clocks, options and opening order.
PGNs are replayed and SPRT is recomputed, including the first stopping boundary.
Changed, flagged or nonterminal completed games cannot authorize promotion.
A campaign `promotion_hold` records an outstanding review requirement, such as
phase-specific regression checks. A statistical pass is still recorded, but the
candidate waits for review and cannot replace the champion while that hold exists.
Campaign recipes enable an early inferiority rejection check by default. It uses
the existing simultaneous opening-pair Hoeffding bound at zero Elo and can only
reject, never promote. `--beta` is the total rejection allowance: default0.05 is
split into0.04 for SPRT and `--futility-alpha`0.01 for the inferiority check.
Hypotheses remain explicit and nonnegative for promotion. Setting futility alpha
to0 disables this check. Thresholds are frozen before results. At a5000-pair cap,
28all-loss pairs trigger early rejection in the synthetic rule check; actual
stopping time depends on results. Near parity, the ordinary SPRT and pair/cost
caps still apply. Standalone `match:run --futility-alpha` adds a separate rejection
allowance; use an appropriately reduced `--sprt-beta` to preserve a total budget.
The report records both components and `futility_rejection` explicitly.

Rejection/inconclusive keeps the champion. A passing result against the original
teacher updates only the campaign registry and persists STOP, preserving the
partial next block. Active bot configuration is never changed. `abandon --test ID`
closes an interrupted/invalid comparison without promoting. Settle/release test
compute separately; command execution does not manage provider resources.

Campaign state contains a sequenced audit of mutations and safety stops; read-only
checks do not create events or rewrite state. `nnue:campaign review --block NAME`
collects the stage, allocations, candidates, test decisions and invocation metrics,
and explicitly lists missing evidence. Producer invocation metrics record completed-game yield, elapsed time, teacher
identity, exit status and cumulative filter counts. Raw yield includes any deferred
block tail; it is not the globally accepted rate. The block review includes these
metrics. Retain producer PGNs, filters and logs,
export reports, native output and match JSON/PGN for the first-block review.
Match `--stop-file` and `--stop-at` checks prevent scheduling another game while
allowing the current one to finish; incomplete pairs cannot promote a candidate.

`nnue:produce` runs bounded independent one-thread self-play jobs and ingests
completed-game chunks into that store. Each pool has an immutable recipe; campaign
name and job index determine unique seeds. Each job pins teacher/engine/book hashes;
resuming it with changed inputs fails. New job IDs may use a promoted teacher.
`nnue:produce --diversity` passes the opt-in recipe to jobs and pins it in pool
and job metadata. The default generation recipe remains unchanged.

```bash
maxima nnue:produce --output /data/producers --store /data/campaign \
  --campaign halfka-01 --block block-001 --engine /data/maxima \
  --network /data/teacher.nnue --book /data/book.bin \
  --exclude benchmark.mxdata --workers 32 --start-job 0 --jobs 32 \
  --max-seconds 7200
```

This explicit invocation schedules only the selected job range, with at most
`--workers` child processes (default2), each generating at most
`--positions-per-job` positions (default100k, maximum1M, plus a final complete
game) and `--games-per-job` games per invocation (default1000). Repeat unfinished
job IDs to resume, then assign fresh IDs. Raw PGNs and label chunks remain in the
pool; completed inputs are skipped by indexed hash lookup. Overshoot beyond an
exact block boundary remains available for the next block, including games that
finish while workers drain. The pool automatically seals a full block.
`--max-seconds` stops scheduling after the deadline; current games finish, so it
is not a hard process wall timeout. Touch `/data/campaign/STOP` (or `--stop-file`)
to stop new jobs and games after target strength or a budget decision. Completed
partial data remains available; seal it explicitly with `nnue:shards --seal --partial`.
On a worker failure, other workers drain and the command returns nonzero. A later
explicit invocation retries the selected IDs. Use one pool directory per
campaign/job namespace; do not reuse IDs for different games.

The book is explicit for producer pools: `--book` uses the four-ply book prefix
within eight opening plies; omission uses eight random plies. Selfplay also
accepts `--no-book` to suppress automatic lookup, repeated `--stop-file` paths,
and an absolute Unix `--stop-at` scheduling deadline. Operational stop flags do
not alter immutable teacher settings. Ingestion verifies PGN/data hashes and
retains existing exact-score/quiet/completed-result filters; it does not rescore
games or claim an independent PGN audit.

Run the next block's producer invocation concurrently with `nnue:stage` and
candidate export/native/playing tests. Keep at most one additional block ready or
in flight. The CLIs deliberately do not schedule another block automatically,
manage cloud billing, interpret SPRT decisions, or change the champion. The
controller must enforce the shared budget, backlog and promotion policy; a stop
file saves current complete games without forcing the next100M to finish.

`nnue:cycle --config <private.json>` coordinates optional permanent training.
Its JSON configuration selects the stage adapters, service targets, provider
commands, paths, batch budget and plateau limit; it contains no built-in cloud
provider or worker addresses. The durable sequence is generation, training,
native verification, paired SPRT, conditional deployment, then preparation of the
next batch. Adapters return pending, blocked or complete receipts. Completed
artifacts are checksum-pinned, and a restart resumes the recorded stage.
The notification adapter receives short progress updates at generation milestones
(every 10 million accepted positions by default; `policy.progress_positions`
changes the interval), stage completion, confirmed training/test starts, and
promotion decisions. Pending generation responses can include
`progress: {"positions": N, "target": N}`; pending training/test responses set
`started: true` once work has launched. Notices are queued durably and deduplicated
across restarts. Training completion is announced only after backup and GPU
shutdown receipts pass validation.

A rejected or inconclusive candidate leaves the playing champion unchanged and
continues the latest completed model, Adam and RNG checkpoint on the next batch.
Promotion independently replays the test PGNs, recomputes the first whole-pair
SPRT boundary, and requires matching deployment receipts from every configured
target. GPU cleanup and verified external backup receipts are required before a
candidate reaches verification. Missing funding blocks generation/training;
online play remains available. Stage failures and the configured no-promotion
position limit latch a review hold and queue incident notifications. Configuration
changes require explicit state migration. Provider cleanup, immutable cost/time
limits and between-game model publication belong to the configured adapters.

Offline node-limited matches can set `MAXIMA_BACKGROUND_IDLE_CONTROL` to the
runner's idle heartbeat. Both test engines acknowledge suspension between
searches, outside UCI timeouts. Do not set it on the playing runner. With
`match:run --until-decision --max-pairs N`, openings are sampled with replacement
and testing stops at the declared whole-pair cap if SPRT remains inconclusive.

`nnue:export --latest-checkpoint` exports the final weights of a completed stage
recovery checkpoint, preserving its optimizer file. The export report records
this choice and checkpoint hash. `nnue:stage --stop-at <Unix time>` checkpoints
at a batch boundary; `--resume` retains the optimizer and random state.

`nnue:stage` is the bounded sharded trainer. It accepts a sealed manifest from
`nnue:shards` and supports CPU or explicitly requested CUDA with optional PyTorch.
The default geometry is full HalfKAv2_hm256/32/32/1. Install a CUDA-capable Torch
build on the GPU host; the CPU wheel above cannot execute CUDA. CUDA requests
fail if unavailable. This path uses float64, deterministic Torch operations and
one CPU Torch thread; unsupported deterministic GPU kernels fail explicitly.
CUDA throughput and parity require validation on the target hardware.

```bash
maxima nnue:stage /data/campaign/block-001.json --output /data/stage-001 \
  --warm-start /data/teacher.nnue --device cuda --epochs 1 --batch-size 1024
maxima nnue:stage /data/campaign/block-002.json --output /data/stage-002 \
  --parent /data/stage-001/training.pt --device cuda --epochs 1 --batch-size 1024
maxima nnue:export /data/stage-001/candidate.pt \
  --manifest /data/campaign/block-001.json --output /data/candidate-001
```

Training maps at most sixteen shards, retaining compact split indices, and shuffles
windows of at most `--shuffle-size` positions (default65536, maximum1M) in seeded
window and row order. This bounded shuffle is a declared block-local sampling
recipe, not a full corpus permutation. Training batches use decoded binary boards
directly, avoiding FEN serialization and reparsing; FEN-based callers and export
checks retain their existing interface. `--epochs` counts passes over the current
block only. Validation selects a candidate using at most `--metrics-positions`
rows (default8192), sampled deterministically across this block's validation
split. It is a monitoring sample, not an untouched strength test. Corpus checksums
are verified on stage entry; no previous blocks are rescanned during continuation.

Recovery `training.pt` keeps the latest student paired with its Adam moments,
FT bounds, RNG, constant learning rate, global optimizer step, presentations,
accepted training-position count, epoch/window/row cursor and lineage hashes.
`--parent` requires a completed stage, matching implementation/optimizer recipe,
fresh shard hashes and disjoint canonical source-row ranges across all preceding
stages. Rewriting a boundary shard cannot hide overlapping training rows.
Legacy first-stage checkpoints require `--parent-manifest`; its bytes must match
the checksum pinned in the checkpoint. Older multi-stage histories without range
proof fail closed. `--allow-parent-reader-update`, together with that verified
manifest, explicitly permits changes to stage/shard reader and control code between
stages; neural model, objective, encoding and warm-start implementations must still
match. Same-stage resume always requires identical implementation and settings.
Parent continuation restores the latest experimental state, independently
of the validation-selected candidate. Parent continuation requires the same global ingest-store identity, preserving
global position deduplication across blocks. No implicit replay or LR restart occurs.
`--resume` requires identical inputs and settings, including original parent or
warm-start arguments. `--max-batches` and `--checkpoint-every` bound optimization
work/checkpoint intervals; validation and initialization are outside that budget.
A process lock serializes writers. CPU/CUDA device is part of the immutable recipe.

A completed stage freezes `candidate.pt`; it never replaces the active playing
network. Export runs separately on CPU, comparing serialized integer inference
against the model on at most `--positions` sampled rows (default4096), plus edge
fixtures. The JSON report explicitly records sampled verification and the remaining
native-check requirement. Unlike the prototype, this does not check every corpus
row. Run `nnue:verify` with the native probe before playing tests. Export failure
publishes no network. Training can continue from `training.pt` while an earlier
candidate is exported and tested, and producers can fill the next block in parallel.
These CLIs do not rent resources, schedule producers, run matches, or promote models.

`nnue:train` trains a small CPU NNUE model using optional PyTorch. Install it
in a separate environment (Python 3.11+ for the pinned training dependencies):

```bash
python3 -m venv .tools/training
.tools/training/bin/python -m pip install --index-url https://download.pytorch.org/whl/cpu \
    -r runner/requirements-training.txt
.tools/training/bin/python -m pip install -e ./runner
.tools/training/bin/maxima nnue:train training.mxdata --output /path/to/training/run-01
```

On hosts without `ensurepip`, create the environment with `--without-pip` and
use `.tools/runner/bin/python -m pip --python .tools/training/bin/python install`
for the same installation commands. Ordinary ops and the native engine do not
require PyTorch. `nnue:train --help` also works without it.

`--architecture halfkav2_hm` (default) trains the mirrored king-inclusive feature set
and exports the Maxima-native format. The explicit `--architecture halfkp` option
remains for archival prototypes; those exports are not accepted by the engine.
Both use two perspectives, clipped activations
and two hidden layers; defaults are eight feature lanes and eight hidden units.
It uses straight-through quantization and integer-domain activations, constrains
weights to exportable ranges, and minimizes squared error against a blend of
sigmoid centipawn scores (`sigmoid(cp * ln(10) / 400)`) and final game results.
`--search-weight` defaults to0.7 (70%search/30%result); unknown results use the
search target alone. Both blended loss and pure search-score loss are recorded.
Training runs on one CPU thread, with seeded initialization
and batch order. Training/validation loss, centipawn error and float/quantized
differences are recorded each epoch. Validation selects the exported epoch;
it is not an independent final test set. Metrics and export inference use bounded
`--metrics-batch-size` batches (default256), with position-weighted aggregates.
The dataset rows are still loaded into memory;
this command is for bounded prototypes, not large-scale training yet.
The report also compares the selected model with zero-centipawn and constant
training-mean target predictions on the same splits. The latter is fitted only
on training targets. `beats_constant_baselines` records whether the selected
validation loss beats both; failure is printed while retaining the experimental
artifacts for diagnosis. This comparison does not establish playing strength.

Each new output directory contains a versioned PyTorch state checkpoint,
`network.nnue`, and a JSON report with dataset/teacher/network hashes, training
settings and metrics. The compact model is padded into the currently supported
256x2 -> 32 -> 32 -> 1 format. A scalar evaluator reads the actual serialized
bytes and must match quantized model scores for every dataset position before
the artifacts are saved. This establishes export consistency, not playing strength.
Models remain in the requested directory and are never activated automatically.

Full-size HalfKAv2_hm students can optionally start from a supported legacy HalfKP
file instead of random weights:

```bash
.tools/training/bin/maxima nnue:train training.mxdata --output /path/to/training/warm-01 \
    --architecture halfkav2_hm --width 256 --hidden 32 --warm-start /archive/teacher.nnue \
    --epochs 3 --batch-size 128
```

`--warm-start` copies the dense layers and transformer bias, averages horizontally
reflected HalfKP piece columns for each canonical king bucket (nearest integer,
ties to even), and initializes the new king columns to zero. This is an approximate
initialization, not an equivalent network conversion. All student weights then
train normally. The default learning rate becomes .0001; an explicit
`--learning-rate` overrides it. Random-start defaults remain unchanged.
Warm starts require the full 256/32/32/1 geometry and use transformer weight/bias
bounds of +/-508 integer units instead of +/-127. Even with 32 active pieces,
these bounds keep transformer sums inside signed16 range. Incompatible formats,
dimensions or source values beyond the supported bounds fail before changing the
student. Checkpoint/report metadata includes the initialization method, source
hash and `ft_bound`. Importing a checkpoint for further training must restore
`ft_bound` as well as its parameters. The CLI restores this bound when resuming.
The initial warm-start model is eligible for validation selection as epoch0, so
fine tuning cannot force export of an epoch worse than that initialization.
Datasets reserved for a separate inference-only evaluation may carry metadata
`purpose: heldout_evaluation`; `nnue:train` rejects these files before loading
PyTorch or creating artifacts. Their rows never enter epoch selection or fitting.

Training writes an atomic `training.pt` recovery checkpoint before optimization,
at epoch boundaries, and every `--checkpoint-every` batches (default100). It saves
parameters, transformer bounds, Adam state, Torch random state, shuffled order,
epoch/batch cursor, validation history and the selected best model. To resume,
repeat the original command with `--resume` and the same output directory. Input
contents, warm-start contents, training settings, Torch version and training source
hashes must match; changed inputs fail without overwriting the checkpoint. Recovery
checkpoints are separate from the selected `model.pt` used for inference/export.

`--max-batches N` pauses cleanly after at most N optimization/export batches in
one invocation, retaining a resumable checkpoint. It prints `Paused` and returns
success; final `report.json` appears only after complete export verification.
Metric evaluation, initialization and serialization are outside that batch budget;
use an external process-group timeout for a wall-clock limit. Abrupt termination
loses only work since the latest saved checkpoint. Export verification saves its
position cursor and selected network hash, so it also resumes in bounded batches.
The final model, network and report are each written through atomic replacement;
these files belong exclusively to the requested experiment directory. Use only
one writer for a run. Existing output directories require explicit `--resume`.

For comparison with Maxima's actual loader and fresh/incremental inference:

```bash
cmake --build --preset cpp26_release --parallel 2 --target nnue_probe
./maxima nnue:verify /path/to/training/run-01/network.nnue \
    --probe build/cpp26/release/tests/nnue_probe --dataset training.mxdata
```

The test-only probe compares raw and centipawn outputs for sampled roots and all
legal children, plus explicit both-color castling, en passant and promotion
fixtures. Every incremental accumulator must equal a fresh accumulator. This
check needs no PyTorch and adds no engine protocol command.

### 10.1 Documentation and CLI interface

Update this document in the same change whenever implemented behavior, public
commands, configuration, architecture, or workflows change. Keep examples runnable
and describe implemented functionality. Keep this document focused on Maxima.

The CLI follows the local Nimbly CLI's concise command summaries and section
separators, with a left-aligned ASCII crown above the Maxima name. It provides
the tagline "Chess engine & ops" and
`maxima --help` / `-h` for common
commands, `maxima help` for the full implemented command listing, and
`maxima help COMMAND` or `maxima COMMAND --help` for detailed usage, options,
and defaults. Build/test help includes examples. Current command groups are
engine operation, development, chess data, and online play (`fics`). Existing
colon-style commands and the
no-argument native-engine launch are preserved.

Help must work without an engine build, credentials, network access, or optional
runtime dependencies. Invalid commands or arguments return nonzero with useful
guidance. Output must remain readable when redirected; any styling is limited to
terminals and respects `NO_COLOR`: the crown is gold, separators cyan, and titles
bold. Native UCI streams remain free of banners and styling.

### 10.2 FICS client (MaxDrone)

`maxima fics` connects to freechess.org:5000, logs in, keeps the session
alive, seeks, plays its games with the Release Maxima build, and saves them as
PGN. `--live-feed` and `--pgn-post` (or `live_feed` and `pgn_post` in the config)
attach the connectors of chapter 11.

```bash
./maxima fics                                   # guest login, plays with Maxima
FICS_PASSWORD=... ./maxima fics --handle Maxima # registered account
./maxima fics --debug fics.log                  # wire transcript, password masked
./maxima fics --engine /path/to/engine --option Hash=256
./maxima fics --no-engine                       # connect only
./maxima fics --config fics.json --games 20     # settings file; flags override it
```

Play policy, as JDrone's `ics.seeks`/`autoaccept`/`autorematch`, from a JSON file
(`--config`) or flags:

With no `--config`, the client loads the first `.fics.json` found in the current
directory, `MAXIMA_DATA_DIR` (the data directory), then the project directory.
Only one file is loaded; an explicit `--config FILE` overrides discovery, and
command-line flags override file settings. Without a file, built-in defaults
apply. A malformed or unreadable selected file is an error, not a fallback.
The selected path is printed at startup. To use the mixed guest setup with
plain `./maxima fics`, copy `docs/fics-mixed.json` to `.fics.json`; the local file
is Git-ignored. It sets `handle` to `guest`; all guest seeks are forced unrated,
including any pool entries marked rated. Guest accounts have no finger notes.

`guest_name` (or `--guest-name`) sets the requested guest login name; without it, FICS assigns a random name. Use
`"guest_name": "GuestMXMA"` for a fixed name, or `guest` for a random one.
Names must contain 3–17 letters. If the requested name is registered or unavailable, login fails; choose another guest name.
Registered `handle` logins ignore `guest_name`.

```json
{"seeks": ["3 0", "3 1", "5 2"], "seeks_at_once": 2, "accept": true, "rematches": 0,
 "games": 20, "handle": "guest", "guest_name": "GuestMXMA", "engine": null, "options": {"Hash": "256"},
 "owner": ["hof", "hajewiet"], "notes": ["Unrated test games welcome"]}
```

After login and after each game the client posts `seeks_at_once` random seeks
from the pool (`--seek`, `--seeks-at-once`, `--no-seek`); guests always use `u`.
The console prints each selected command, such as `-- posting seek 5 0 u`,
before sending it, so server index confirmations can be read alongside the choices.
After `reseek_minutes` (default 10, 0 off) without a game it draws again, so
the other time controls get their turn and new players see the seeks announced.

Standard chess, royal losers and supported wild variants share one `seeks` pool:

```json
{
  "seeks": ["3 0", "3 0 losers", "5 1 losers", "3 0 w2", "3 0 w3", "3 0 w4", "3 0 w5", "3 0 w8"],
  "seeks_at_once": 3,
  "accept": true,
  "reseek_minutes": 2
}
```

`seeks_at_once` controls the total random sample: use 1, 2 or 3 advertisements,
or 0 for none. A new sample is posted after each game and idle reseek interval;
opponents choose which advertisement to answer. `losers` entries automatically
enable royal-losers challenges and engine capability validation. Use `"losers": true`
or `--losers` to accept them without advertising them. Repeat `--seek "3 0 losers"`
or `--seek "3 0 w3"` on the CLI. Guests always advertise unrated games.
The standard/losers example is checked in as `docs/fics-mixed.json`.

Seek entries may end in a local percentage: `"5 0 50%"`. Entries without a
percentage divide the remaining weight equally. For example,
`"seeks": ["5 0 50%", "3 0 w2", "3 0 w3"]` gives weights 50%, 25%, 25%.
`"5 0 100%"` gives every unspecified entry zero weight. Negative percentages,
totals over 100%, duplicate specifications, and fully specified totals other
than 100% are rejected before connecting or replacing an operator pool. Decimals
are supported. Sampling draws distinct positive-weight entries up to
`seeks_at_once`; percentages never reach FICS. Without percentages, selection
remains uniform. The same syntax works in `--seek` and operator `seek-pool`.
The local `.fics.json` uses 50% for standard 5+0, divides the remaining 50%
equally among its five wild and four losers entries, posts up to three seeks,
and reseeks after five minutes without a game (`reseek_minutes: 5`).

Operators can refresh immediately with `tell <bot> reseek` (a configured owner)
or `tell <bot> <key> reseek`. This withdraws the current ads and draws the pool
again. During a game it reports that seeking resumes after the game, without
interrupting play. Typing `reseek` in the local console also refreshes idle ads. Typing `seek-pool 3 0, 5 3, 3 0 w3, 3 1 losers` there
replaces the pool, as the remote `seek-pool` tell does.
Older `losers_seeks` entries join this same weighted pool; their percentages remain
local sampling weights. `losers_seeks_at_once` and its CLI flag remain accepted
for compatibility but do not reserve extra slots. The total, including operator
pools and legacy losers entries, never exceeds three. `--no-seek`
suppresses all advertisements while retaining challenge support.

On login, enabled losers support sends `set f3 losers`, required for computer
accounts by [FICS losers help](https://www.freechess.org/Help/HelpFiles/losers_chess.html).
Existing account formulas remain in effect: inspect `variables` and remove any
`!losers` restriction if needed. Check `limits` to confirm the account/server
allows the desired number of concurrent ads; `sought all` shows posted seeks.
These commands and the server-dependent ad limit are described in
[FICS seek help](https://www.freechess.org/Help/HelpFiles/seek.html).
The runner uses `Creating:` metadata to select the rules because style12 has no
variant field. In mixed mode, an unidentified resumed board is ignored and
logged rather than searched with guessed rules.
The runner claims fifty-move and threefold-repetition draws in standard and
royal-losers games. An existing claim precedes the selected move; a claim reached
by that move uses the atomic FICS `draw <move>` command. An immediate winning
move takes precedence over a draw claim.

W17 supports FICS **royal losers**: kings remain royal, captures are compulsory,
and king-only, checkmate and stalemate win. It uses handcrafted evaluation;
protocol/correctness checks do not establish current competitive strength.
During the opening of a losers game, an opponent who hesitates when a capture
is compulsory can receive a short rules explanation through FICS game chat.
It is sent at most once per opponent handle in the current login session;
reconnecting guests cannot be linked across different handles. The hint timer
is cancelled when the position changes or the session ends.
Lichess offers [antichess](https://lichess.org/variant/antichess), where kings can
be captured, castling is absent, and promotion to a king is allowed. W17 cannot
play that ruleset. The Lichess client continues to accept standard games only;
enabling antichess requires its own engine rules/search support and a third,
separate experience store.
Challenges are accepted for standard lightning, blitz, or standard chess, plus
royal losers when enabled, with a clock and only when idle (`--no-accept`
declines all); games created with unsupported rules are aborted.
A registered player who aborts on move one three times in a row rests 1, 2, 4, then 8 hours: they go
on our `noplay` list (re-added after a reconnect, taken off when the rest ends or the client stops),
and any challenge or game that still slips through is declined or aborted, silently. A played game
clears the count; guests are not counted, as they return under a new name. Rests last until the
client restarts.
Rematches are off by default; `rematches` (or
`--rematches`) offers `rematch` up to that many games in a row per opponent. At `Creating:` it
fingers the opponent; the first search waits up to two seconds for the reply so
`UCI_Opponent` carries the rating, title, and computer flag. `--games N` quits
after N games; `quit` during a game stops seeking and leaves after the game,
and a second `quit` leaves at once. Unknown settings or wrong types are errors.
An opponent who makes no move for 20% of the starting clock, with a minimum of
`first_move_wait` (default 60 s), triggers one abort request on that turn.
This applies before their first move, and through opponent move 4 when our last
move came from book or scored at or below `DrawContempt` from our side. Unknown
scores outside book do not qualify. The timer measures the current turn, survives
clock-only updates, and is canceled on a reply, takeback, or game end. FICS aborts
without agreement before both players have moved; later requests require the
opponent's agreement (or server permission once they run out of time). Games
aborted before both sides move are not saved.
Search console lines use `9. ..Nc6 d19 +0.10 | 543kN/s | 3.2s (4:56) | PV: 10. Qa3 h6`.
The PV excludes the played move and defaults to two plies; `--pv-plies N` or
`"pv_plies": N` in either server config changes this (0 hides PV). Opponent
lines use `10. Qa3 | 2.1s (4:54)`; unavailable timing is omitted.
An actual UCI `ponderhit` adds ` | ponder hit` to the opponent line. Our next
search time includes the separate background thinking interval, for example
`2.3s (+5.5s)`; only the 2.3 seconds is charged to our displayed clock. Both servers use compact console book lines, for example
`1...e5 | Book (70%): Base+Draw+Traxler | 0.1s (4:59)`: the move's pick chance, then each
layer giving at least a tenth of it, largest first.
All Maxima move lines, including book and tablebase moves, use bright green in a
terminal; the opponent's moves use muted gray. Runner status messages prefixed with `--` use
cyan; raw server output keeps the default color.
Redirected output stays plain, and `NO_COLOR` disables color.
Available history for the played move appears on the same line, for example
`learn +13 =1 -1 | bots +0 =1 -1 | Kapablanca_balls +0 =1 -0`.
The `learn` field shows the global record for that move from this position.
The group is the current opponent's category (`humans`, `masters`, or `bots`);
opponent history is specific to the current server. Each field is omitted when
it has no completed results. All records show Maxima's wins, draws, and losses,
regardless of its colour. Book and searched moves both show these fields;
alternative moves and historical score percentages are omitted.
`whisper` (or `--whisper`) explains every move to observers (never to the
opponent, unlike kibitz) in plain words:

    1...e5 fire book | 35% pick chance | learned: masters +23 =1 -1
    2. f4 revenge vs John | 40% pick chance | learned: vs John +0 =0 -1
    d19 +2.07 36.6s 7...Bd6 8. c4 O-O 9. cxd5 Bxd5 10. Bxd5 (out of book)
    learned: 24 plies | vs John +2 =0 -1

Searched moves show depth, score (`#5` for mate), `TB` when tablebases were hit, the
time, the speed (`850Knps`, `1.2Mnps`), and the first six plies of the line in numbered SAN, starting with the move played. Book moves name the layer
with the largest share (ties to the more specific layer); `base book` is book.bin.
Both servers show the move's overall `pick chance`, including all active book
and learned layers. This is a selection probability, not a win rate. Observer
whispers and `!book` also name supporting layers contributing at least 5% of the
move's weight, without a second set of percentages.
`learn` in console output (or `learn` in observer explanations) gives
actual unweighted wins, draws and losses only in games where Maxima played this
move from this position, from Maxima's side. Opponents playing the same move
do not count in these displayed results. Observer group and opponent fields use
the same rule. Each game counts once even if the position repeats; unfinished games add
no result. The group and opponent are overlapping subsets of all games, not
additional games. Opponent history is specific to the current server, and
variants stay separate. Absent results say `learned: no results yet`. These
counts describe evidence; move selection still uses its existing evaluation,
result, game-type weights and sampling rules.

FICS mutes guests, so their whispers fail; MaxDrone notices "You are muted." and stops
whispering. Owners configured in `owner` can steer it by tell without a key.
Alternatively, `MAXDRONE_KEY` authorizes anyone who supplies that key (never in a
file it writes or a log: the key is masked in the terminal and wire logs):
`tell <name> <key> follow` sends the same explanations as tells (`unfollow` stops),
`softquit` stops after the game; `softrestart` starts a fresh connection and engine
session after the game, without an external restart loop.
`help` lists the commands, and `!abort`, `!resign`,
`!draw` act on the current game. After each saved game, followers also get what
Maxima learned: the opening moves it kept, the score against that opponent, and on a
loss the revenge line it filed. FICS queues guest tells sent too fast, so MaxDrone paces
them itself (one tell every two seconds, joining what waits with ` | `) and drops a
follower who is no longer logged in. Only this fixed list is accepted; a wrong key gets no
answer.

FICS operators listed in `owner` (case-insensitive server-authenticated handles),
or anyone supplying `MAXDRONE_KEY`, can replace the current seek pool:
`tell Maxima seek-pool 3 0, 5 1, 3 0 losers, 5 1 losers, 4 0 losers, 1 0 losers`.
With a key use `tell Maxima <key> seek-pool ...`. The complete pool is validated
before replacement. Idle clients withdraw their advertisements and sample the
new pool immediately; during a game it applies after the game. Random sampling
uses the larger configured concurrent seek count (at least one). The replacement
survives games and connection retries in this process, but is not written to the
configuration file. `owner` handles can also use the existing remote commands.

Supported orthodox-rule wild challenges are `wild/2`, `wild/3`, `wild/4`,
`wild/5`, and `wild/8`; operator pool entries use `w2`, `w3`, `w4`,
`w5`, `w8`. These entries also work directly in JSON `seeks` and
repeated `--seek` flags; `seeks_at_once` samples that combined standard/wild pool.
For example, `"seeks": ["3 0 w2", "3 0 w3", "3 0 w4", "3 0 w5", "3 0 w8"]`
with `"seeks_at_once": 2` posts two random supported wild advertisements. The initial style12 position must pass legal-board validation.
`wild/8a` is unsupported: observed FICS starts place kings on d1/d8 with
castling rights, requiring castling the engine does not implement. Challenges
are declined, seek entries are rejected, and created games are aborted.
`wild/8` starts with kings on e1/e8 and pawns on ranks 4/5; castling uses
ordinary king/rook destinations. `wild/8a` uses kings on d1/d8.
Historical wild/8a PGN labels remain readable; this does not imply playing support.
Standard chess and supported numbered wild variants use one orthodox learning
store (`experience`) and the same books, on both FICS and Lichess. Position keys
retain side to move, castling rights and effective en-passant rights; moves are
checked for legality before use. PGNs retain their variant and starting FEN;
FICS also keeps the per-variant live PGN directories. A shared rebuild imports
older `experience/wild/<style>/games` archives without deleting them, preserving
identities and avoiding duplicate learning. Rebuild/sync accept numbered-wild
`--variant` names as aliases for the shared orthodox store. Royal losers keeps
its separate `experience/losers` store. Chess960 remains unsupported and declined
by both online clients because its castling rules and encoding need explicit
support. Wild 0/1 and Fischer Random require different castling support
and remain declined, as do suicide, atomic, crazyhouse, and bughouse.

FICS computer accounts must keep the owner, machine, and engine in their finger
notes (`help computers`), and may only play the engine, time controls, and
variants the computer committee approved. On a registered login the client
writes note 1 (`<engine name and version> on MaxDrone`), note 2 (`owner`, a handle
or a list), note 3 (CPU model with the engine's `Threads` and `Hash`, and the
OS), then up to seven `notes`. Guest accounts may test engines freely and get no
notes.

The multi-layer book (9.2) chooses opening moves; `layer_profiles` in the
config overrides its percentages per profile, e.g. `{"layer_profiles": {"weaker":
{"fire": 35, "book": 10}}}` (layers `book`, `fire`, `draw`, `experiment`,
`global`, `group`, `opponent`, `search`; profiles `equal`, `weaker`, `stronger`,
`unrated`).

Draw contempt follows the rating gap: at `Creating:` MaxDrone sets the engine's
`DrawContempt` (cp, our view) to a quarter of the opponent's
rating minus ours, clamped to `contempt_window` (default ±100 cp = ±1 pawn; 0
disables the rating part). Equal ratings give 0; 200 points stronger gives +50 (a draw is
welcome); 400 or more weaker gives -100 (avoid draws). White then subtracts a
fifth of that value's size, at least 2 cp, and Black adds it, so 0 becomes -2
with White and +2 with Black, never past ±100, +28 becomes +22 with White and
+34 with Black, and -10 becomes -12 and -8: White wants more than a draw at any
sign. The engine, draw offers, opening stalls and the `DrawContempt` PGN tag use
this value; book profiles and the draw's learning value use the rating gap alone.
Without both ratings (guests, unrated), `unknown_contempt` (default -10) takes
the place of the rating value, with the same colour shift. Outside the online
clients the engine uses its own `DrawContempt` default of -10, without a shift.

Every game with at least one move is atomically saved to a pending
`experience/games/<LearningId>.pgn`, then completed games are moved by
`experience:archive` into `<LearningSource>/YYYY-MM.pgn` (`pgn_dir` or `--pgn-dir` overrides the extra
PGN destination; `--no-pgn` disables saving and learning). See 9.2 for shared
publication, imports and rebuilding. Tags: `Event` (`FICS unrated blitz game`),
`Site`, `Date` (local) and `UTCDate`/`UTCTime` at game start, `White`/`Black`, `WhiteElo`/
`BlackElo` when rated, `TimeControl` (`180+0`), `Termination` (`normal`,
`time forfeit`, `abandoned`, `adjudication`), our side's `Type "program"` and
`Engine` (full engine id), and the opponent's `Title` and `Type` (`program` for a
(C) account, `human` otherwise) when finger answered, and `WhiteAccount`/
`BlackAccount "unregistered"` for guests and other `(U)` logins. Every move has `[%clk]`
(mover's clock after the move) and `[%emt]` (time FICS charged); our searched
moves add `[%eval score,depth]`, `[%pv ...]` (SAN, up to 12 plies), and
`[%nodes]`, `[%nps]` and `[%searchtime]` (actual engine search seconds);
moves from the multi-layer book carry its label and layer shares
(9.2); the server's reason ends the game.
Shared statistical learning reads the evaluation annotations. A takeback rewinds the move list;
a board that does not follow (missed update) restarts it with a `FEN` tag. A
game cut off by a lost connection has no result line and is not saved. Unregistered
names (guests, and `(U)` logins such as `zahrani`) are not stable identities, so
per-opponent learning should skip `Account "unregistered"` opponents; their games
are kept as a record.

The engine runs in the project root, so its relative `maxima-halfka.nnue` and `book.bin`
defaults resolve. Login sets `iset ms 1`, so style12 clocks are milliseconds.
Each style12 board of our own game (relation 1 or -1) is checked and applied to a
python-chess board holding the whole game, so the engine receives
`position startpos moves …` and can see repetitions. A board that does not
follow from the previous one (takeback, missed update, resumed game) restarts
the history from the server position; invalid boards are ignored. On our move
the engine searches with both clocks and the increment; a new game number gives
a new python-chess game token, which sends `ucinewgame`. Moves go out in
coordinate form, promotions as `e7e8=Q`. Searches run as tasks, so server
lines, pings, and commands keep flowing; a new board or a game end cancels a
stale search. A search that misses our clock plus five seconds, or an engine
that fails, is restarted and the board requested again with `refresh`; an
`Illegal move` reply also triggers one `refresh`. The terminal shows each move
with its number and the mover's clock: the opponent's moves, and ours with
depth, score, time and PV, or the book layers behind a book move. Style 12
board lines are left out of the terminal; `--debug` transcripts keep them.

Lines typed at the terminal go to the server verbatim, except the console's own
`help`, `quit`, `softquit`, `softrestart`, `reseek` and `seek-pool`; `help <topic>` still reaches the
server. When the bot plays, `quit` stops after the game and a second `quit`
leaves at once; without a player it logs off.
Handles are validated before connecting (3–17 letters, or `guest`); the
password is read only from `FICS_PASSWORD`. Login applies style 12, seek/shout
silence, autoflag, noescape, width 240, and nowrap.

Outgoing lines use timeseal v1 so the server charges thinking time, not network
lag. FICS decodes timeseal input only after the client's `TIMESTAMP|…|` hello;
without it, the encoded login name is rejected. Each line carries milliseconds
since connecting; the server's `[G]` pings (sent during games) are answered with
the encoded `\x02` `9` reply. `--no-timeseal` sends plain lines.

Every wait has a deadline. After five minutes without output from the server,
or without input from us (`--probe-interval`), the client sends `date`; no reply
within a minute counts as a dead connection. Probing on our silence also keeps
FICS from logging us off after an hour without input. Lost connections reconnect after
5, 10, 30, then every 60 seconds. Wrong passwords, unregistered names, and
rejected handles stop with an error instead of retrying. JDrone could hang on
waits without deadlines (engine readiness, a half-open socket); the client
avoids both.

FICS and Lichess engine moves enable UCI pondering automatically. A legal predicted
reply starts `go ponder` during the opponent turn; matching replies use
`ponderhit`, otherwise the old search is stopped and a new timed search begins.
Book/tablebase choices and game ends stop background pondering; a reply that beats
the engine's `readyok` cancels book pondering before its search starts, and a newer
command replaces one still queued. A session that breaks mid-game restarts the engine
and plays the move. Game tokens,
position history and option changes prevent reuse across incompatible searches.
The runner parses configured UCI values to their advertised types before storing
them, so text settings such as `OwnBook=false` or `Hash=256` preserve ponder reuse.
On a matching prediction, `TimeFactor`, `Server Lag` and `BookExitMove` retain
the active search's values so timing updates do not cancel the hit. A fresh
search applies the currently requested values; book-exit stages still count
actual returned searched moves.
The ordinary allocation and casual thinking ceiling apply after the actual reply.
A completed ponder search retains its evaluation and PV for an instant hit;
missed predictions discard those reports. Resignation still requires a score
and depth from the same report.

Both online clients share conservative automatic resignation (`resignation.py`),
in rated and unrated games. After move 20, the last three completed own-turn
searches must score at most −800 cp at depth 16 or greater. Four qualifying
searches must decline by at least 100 cp overall, with no consecutive improvement
greater than 50 cp. The last three actual opponent replies must match the replies
in our preceding PVs. Book choices, missing or stale scores and provisional UCI
bounds break evaluation evidence. Score and depth must come from the same UCI
report. Known tablebase draws or wins prevent resignation.

Eligible opponents are confirmed bots, opponents with unavailable ratings, and
humans rated at least our rating minus 200. Unknown bot status receives human
clock protection. The opponent must retain the speed reserve (15 seconds for
bullet/lightning, 30 for blitz, 60 for other/unknown speeds), plus
`20 × max(0, median_reply_seconds − increment_seconds)`, using the last three
measured opponent reply times. Missing clocks or timings prevent resignation.
Against humans, we also continue when our clock is at least twice theirs and
theirs is below twice the required reserve. Lichess derives reply times from
the clock at the start of their turn; batched moves or changed increments cannot
supply a timing sample. FICS uses the server's elapsed move time.

Only explicitly unrated/casual games gain a thinking ceiling: two qualifying
evaluations at most −300 cp enable a 30-second ceiling on subsequent searches.
Ordinary engine clock allocation still applies; the runner sends UCI `stop` at
the ceiling and collects `bestmove`. Rated games retain ordinary allocation,
and missing/provisional ratings do not classify a game as unrated. Takebacks,
resets, reconnects and new games clear policy evidence. The clients check the
current game and position before one resignation request and await the normal
server game-end event for PGN saving. Resignation logs include scores, prediction
matches, ratings and the complete reserve calculation.

Both JSON configuration files accept the same optional object (shown with defaults):

```json
{"resignation": {"enabled": true, "loss_cp": -800, "confirmations": 3,
                 "min_depth": 16, "rating_margin": 200, "unrated_ceiling": 30}}
```

Unknown settings, wrong types and invalid ranges fail before connection.
`enabled` controls resignation; the casual thinking ceiling remains independent.
Loss thresholds are negative integer cp; confirmation count and depth are positive
integers, the rating margin is nonnegative, and the ceiling is positive finite
seconds. Shared online learning and PGN ingestion are described in 9.2.

Both clients handle `SIGTERM` and `SIGINT` for Kubernetes/container shutdown.
The first signal stops seeking, accepting and creating challenges immediately;
idle or startup/reconnect sessions close without waiting for a game. An active
game can finish during `shutdown_grace` seconds (default 15). A confirmed finish
uses the ordinary PGN and shared-learning path. At the deadline, or on a second
signal, the client cancels its searches, saves the confirmed moves as an unfinished
PGN, and closes the engine/connection. Engine cleanup reaps the subprocess,
killing it if its bounded UCI quit fails. Shutdown exits with status 0; genuine
startup/runtime failures retain their error status. Existing console softquit and
Lichess SIGUSR1 behavior remain available.

`--shutdown-grace SECONDS` overrides JSON `"shutdown_grace": 15`; zero means no
game-drain wait. Nonfinite, negative, boolean and null settings fail validation
before connecting. A longer drain needs a correspondingly longer Kubernetes
`terminationGracePeriodSeconds`: allow at least `shutdown_grace + 15` seconds
for cleanup and pending HTTP calls (default 30). Use an exec-form container
entrypoint, e.g. `exec maxima fics ...` or `exec maxima lichess ...`, so signals
reach the Python client. Kubernetes can still forcibly terminate after its own
deadline; finishing a long game is not guaranteed by the default drain period.
A `preStop` hook is not required for this signal handling.

Interrupted PGNs go to `games/interrupted/` (or beneath a custom `--pgn-dir`),
with `Result "*"`, `Termination "unterminated"`, and `LearningIncomplete "true"`.
Their IDs are separate from a later completed/resumed game's identity;
`LearningParentId` retains the complete game's base identity. These diagnostic
snapshots never count as wins/losses or teach the online book, including during
PGN-only rebuilds. They preserve only server-confirmed moves and existing search
annotations; no move or result is invented. `--no-pgn` still disables saving.
A filesystem failure is logged and does not prevent engine/connection cleanup.

Deploy one active client per server account, including during upgrades. Health
checks and account-lock automation are outside this shutdown increment.

Observer searched-move descriptions on both servers start with `pondered` only when
the protocol actually sent `ponderhit` for that play request. Per-search
`_ponder_hit` metadata survives immediate completion without fresh info and the
next background ponder, and resets for every request and engine restart.
Prediction misses, game changes and ordinary searches keep their usual wording.
Compact console move summaries omit this label; ponder time remains in parentheses.

### 10.3 Lichess client (MaximaEngine)

`maxima lichess` plays on Lichess through the Bot API as MaximaEngine, sending
calls on kept-open connections, replaced after 20 idle seconds because a silently
dropped one hangs the call. A move waits 2 seconds for an answer (other calls 5)
and is sent again until Lichess answers, the stream shows it arrived or the game
moves on; Lichess refuses a repeat of a move it already has. Everything the console shows also goes,
with the time, to `logs/lichess-<date>.log` in the data directory, as FICS does to
`logs/fics-<date>.log`. Console lines are tagged `cons`; `verbose` (`--verbose`) adds to the same log every
line to and from the engine, tagged `uci`, and the FICS wire traffic, tagged `wire`.
Logs go after 7 days. It
accepts challenges, plays them with the Release Maxima build, saves them as
PGN and learns from them. Rated and casual challenges are both welcome; a clock
over `max_clock` minutes per side (default 60, `--max-clock`, counted as limit +
40 x increment) is declined as too slow, and one under `min_clock` seconds (default
90, `--min-clock`) as too fast: Lichess charges about 0.25 seconds per move, which a
1+0 clock never gets back. The client measures that lag every move: what the clock lost minus
the time from the state that started our turn to sending our move, skipping each side's
first move, takebacks, clock changes and reconnects. The mean of the last 10 moves
(300 ms until measured, kept within 100–1500 ms) goes to the engine as `Server Lag`
before each search, except on a ponderhit, and the game-over line reports it. The move choice is the same as on FICS
(`runner/maxima_runner/move_choice.py`): the multi-layer book and experience
(9.2), then the engine while the online tablebase is asked (11.4), with draw
contempt from the rating gap.

```bash
./maxima lichess                                # bullet, blitz and rapid challenges
./maxima lichess --speed blitz --games 20 --live-feed 8765
./maxima lichess --config lichess.json          # settings file; flags override it
```

Setup, once: create an account that has never played a game, create a token for
it with only the scope "Play games with the bot API" (`bot:play`), and upgrade
it (irreversible):

```bash
curl -d '' -H "Authorization: Bearer $LICHESS_BOT_TOKEN" https://lichess.org/api/bot/account/upgrade
```

The client reads `LICHESS_BOT_TOKEN` and `LICHESS_OWNERS` (Lichess users who may
send commands, comma-separated) from the environment or from `.env` in the
checkout (git-ignored; the environment wins). It refuses to start unless the
token belongs to a BOT account. The token needs scope `bot:play`, `team:write` to
join teams and `tournament:write` to play arenas. Lichess cannot add a scope to a
token, so a new scope means a new token; the client warns at startup when `teams`
or `tournament` is set without its scope.

`--team ID` (repeatable) or the `teams` setting joins teams at startup, and the
console command `team <id> [message]` joins one at any time. A team that reviews
requests needs a message of 30 to 2000 characters; password-protected teams are
not supported.

`--tournament ID`, the `tournament` setting or the console command
`tournament <id> [password]` enters one arena. From that moment until the arena
ends, even before it starts, every challenge is declined with `generic` and no
challenge or rematch is sent, so nothing can overlap a pairing. The join itself
waits until no game is running or expected. While idle the client repeats the
join about every 50 seconds, because a request to be paired lasts one minute.
It also reads the arena then, and returns to normal when Lichess reports it
finished, when its scheduled end is a minute past, when it does not allow bots,
or when it is not standard chess; the last two are found before joining.
`leave` withdraws, as does stopping; `--no-accept` and `!challenge` do not change
any of this. A configured arena is entered again after a restart, one entered by
command is not. Swiss and team-battle events are not supported.

Bots cannot seek, so MaximaEngine plays challenges, its own and others'.
Both online clients can optionally coordinate idle CPU work. Set `MAXIMA_IDLE_CONTROL`
to a private control-file path and set `MAXIMA_GENERATION_IDLE_CONTROL` to that
same path in the generation processes. The runner grants permission while idle;
cooperating generation sessions acknowledge suspension at a search boundary.
Live games have priority over due deep book analysis, which has priority over
self-play. The runner waits for generation acknowledgements before accepting or
searching a game, and cancels/reaps deep analysis before handing CPU to play.
A failed handoff blocks play rather than allowing CPU contention. Paused generation
waits outside its search deadline and retains its history and engine state.

The permission file carries a heartbeat: a missing or stale owner pauses generation.
The runner, workers and acknowledgement files must share a local process namespace
and writable filesystem. Startup, faults and process shutdown suspend generation;
a normal soft quit can leave generation running. `MAXIMA_IDLE_DEEP_MINUTES` controls
the shared deep-analysis interval (default 10, 0 disables it). An optional
`MAXIMA_IDLE_ADMISSION` JSON file (`allowed`, `expires_at`) lets the training
controller hold generation for budget, capacity or stage transitions. Missing or
expired admission pauses generation while live games and due deep analysis remain
available. Deep searches use the
playing engine's configured threads, hash and network. Provider selection, worker
hosts, credentials, training budgets and external job commands remain configuration
of the surrounding training workflow; the runner does not provision compute.

Without this optional coordinator, the existing Lichess idle behavior applies:
After `deep_learning_idle` minutes without a game (default 10, 0 turns it off; needs learning) the bot
learns one position deeply (see deep book learning below): it sends no challenges and declines incoming
ones (`later`) meanwhile, a soft quit stops it, and the idle time then restarts, so challenges come first.

Seconds after startup, and `challenge_idle` minutes after a game (default 2, `--challenge-idle`;
0 or `--no-challenge` turns it off) it challenges one online bot to a rated
game: a speed by share (bullet 30, blitz 50, rapid 20, among the configured
speeds), a random clock of that speed (1+1, 2+1; 3+0, 3+2, 5+0, 5+3;
10+0, 10+5, 15+10), and a bot within `challenge_window` rating points (default
300) at that speed, never the last opponent. Lichess is asked only then. An unanswered challenge
is cancelled after a minute, the next challenge follows 10 seconds after any refusal, a
`casual` decline getting a casual challenge at the same clock, and a bot
that refused goes on a blacklist kept across restarts in
`experience/lichess/challenge_blacklist.json`, listing each bot, its expiry and the
reason: `later` 30 minutes, `nobot` or a bot that refuses all challenges 30 days, no
answer an hour, doubling with each further silence up to 8 hours (the count lasts a
day past the rest and clears when the bot answers or plays us; a bot Lichess shows in
a game is not challenged at all that minute), a daily game limit the wait Lichess names, a decline of the clock a day
at that speed only, anything else a day at every speed; a bot that asks for casual games is asked for those
from then on, remembered in `challenge_casual.json` beside it, and bots
with a `challenge_skip` word in their name (default leela and odds, built for humans)
are never challenged. The fewer games we have against a bot, the likelier it is picked. A bot at
a Lichess limit, such as its daily games, is left alone at every speed for the
wait Lichess names. A bot that asks for casual games gets casual challenges from
then on, until the runner restarts. Owners
switch it with `!challenge` and `!nochallenge` in a game's chat. Five seconds
after a game against a bot it offers that bot one rematch with the same clock and rating mode and the other colour,
never a second in a row, and not while challenges are switched off.

It accepts standard
chess with a clock at the configured speeds (`speeds`, `--speed`; default
bullet, blitz and rapid; Lichess offers bots no UltraBullet), rated or casual,
one game at a time, and declines the rest with Lichess's own reasons (`later`
while busy or stopping, `tooFast`, `tooSlow`, `timeControl`, `standard` for
variants). Takeback requests are declined; draw offers are accepted only in dead
draws or when a draw is worth at least our score (below). When the opponent leaves and Lichess allows it, the win is claimed.

The player room opens with "Hi, I'm Maxima running on MaxDrone. Good luck!",
the spectator room with "Hi! I'm Maxima, running on MaxDrone. Mood: Scandinavian.
Type !help for available commands." (the mood only when the game has one). After
our first move, once, when it came from the book, the spectators see the layers behind
it and what we learned about it, for example "1...e5 Book: Draw 41%, Base 33%, Learn 20%
(pick 78%). Learn: +89 =13 -3, bots +0 =13 -1, vs Ferrite +0 =1 -0.". With no `--config`,
the client loads the first `.lichess.json` in the current, data or project directory;
`docs/lichess.json` lists the main settings with their defaults, and any setting left
out keeps its default. Lichess silently
drops repeated messages, so the rooms use different wording. At the end the player room gets a thank-you for the game and the
spectator room "Thanks for watching!". Chat lines carry no links, which Lichess
blanks. MaximaEngine posts nothing else unasked. Anyone may type `!help`, `!name` (engine,
authors; no links, which Lichess blanks in chat), `!eval` (our last move with
depth, score and expected line), `!stats` (our record against the opponent and
on Lichess) or `!book` (our last book move, e.g. "5...Nc6 base book | 55% pick
chance | learned: masters +23 =1 -1", or where we left the book). Book answers
put the move and chance first, with supporting layers and learned results on
separate chat lines. The last three commands are answered in the spectator room only, never to the opponent. Answers to
non-owners come at most every 5 seconds per game, so chat spam cannot push the
bot into Lichess's rate limit, which would also hold up its moves.

Owners steer the bot from the game chat; the spectator room keeps it out of the
opponent's sight. Lichess authenticates chat usernames, so no key is needed:
`!softquit` (stop after this game), `!softrestart` (reconnect and restart the engine
after this game), `!resign`, `!abort`, `!draw` (offer or
accept). These commands from anyone else are logged and ignored. The same
commands work on the console without the `!`, and each one answers there; `help`
lists them. `quit` (or `kill -USR1 <pid>`) stops after the game; a second `quit`
leaves at once. Every `maxima` command shows the Maxima header in a terminal.
The console logs each move with its number and the mover's clock: the
opponent's moves, and the bot's with eval, depth, time and PV, or the book
source and its percentage for a book move.
Opening stalls use the same move 1–4 and book/score rule as FICS, waiting at least
60 seconds or 20% of the initial clock. One abort request is sent per eligible
turn; the Lichess server decides whether the game can still be aborted. A refused
request leaves play running normally.

Lichess shares the PGN archive and global/group learning with FICS (9.2);
individual opponents and rating statistics remain server-specific. The learner maps Lichess speeds to its game types (bullet to lightning,
rapid and classical to standard); the PGN keeps the real speed in `Event`
(`Lichess rated blitz game`) and links the game in `Site`. Settings files take
`engine`, `options`, `speeds`, `accept`, `games`, `pgn_dir`, `learning`,
`variety`, `contempt_window`, `unknown_contempt`, `layer_profiles`, `style_books`, `mood`,
`live_feed`, `pgn_post`, `online_tablebase`, `resignation` and `shutdown_grace`, as on FICS.

Streams are read line by line; Lichess sends a keepalive every 7 seconds, so 30
seconds of silence counts as a dead connection and the stream reconnects (the
event stream with backoff up to a minute; a game stream gives up after eight
failures and records the game as unfinished). After HTTP 429 every request
waits a full minute, as Lichess asks. Only one event stream per token can be
open, so run one client per bot account. A game's end arrives on both streams;
it is saved, reported and posted once.

Draw offers, on both servers, are judged on our next move with the fresh choice
for the current position, so an offer made right after a blunder is not
accepted on an old evaluation. The draw is accepted when no side has mating
material, when the online tablebase says draw for us (including cursed win and
blessed loss, which the fifty-move rule makes draws), when the search reached
the tablebases and scores exactly 0.00 with seven pieces or fewer, or when our
score is no better than the engine's own draw value, the game's `DrawContempt`
(10.2; -10 cp without ratings). So against a stronger opponent, where a draw is
worth a little more, a repetition the engine sees is accepted; while we are
better than a draw, never (`move_choice.accept_draw`). Otherwise the move
declines it. The move is sent
anyway, so an offer withdrawn meanwhile does not leave our clock running. FICS
offers are read from `<name> offers you a draw.`, Lichess offers from the game
state.

We offer a draw ourselves, as a courtesy, when four of our moves in a row score
exactly the draw value or have a tablebase draw (`move_choice.draw_offers`).
Online draw, cursed-win and blessed-loss results count, as do local tablebase
hits scoring 0.00 with seven pieces or fewer, including direct root returns
without search depth. Other scores, decisive tablebase results and book moves
start the count over. Refused offers repeat every eleven
such moves on both servers, because Lichess silently drops a repeat within 20
plies of our last offer. While we can still win on time (`move_choice.winning_on_time`:
our clock above 1.5 times theirs, each with forty increments added, and an increment
below 1 s against a bot or 3 s against a human, which otherwise keeps them from
flagging) a due offer waits, and goes out with the first move at the draw score
after that chance is gone. The same chance declines offers made to us, tablebase
draws included; only a position without mating material, or a lost one (our
score at -1.50 or lower, or a mate against us), is still accepted.

Without an increment their flag can also steer the search (`move_choice.flag_chance`).
When we can win on time as above and the opponent, at their own pace over their
last ten moves (`move_choice.opponent_pace`), has fewer than thirty moves left on
the clock, the move is searched with `ShortDrawOffset` -50: repetitions and other
quick draws score below the long ones, at most down to the engine's -10 cp floor,
so the game goes on while their clock runs. A bot moving in a tenth of a second
still has fifty moves in five seconds and never qualifies. Once on, it stays on while
our clock is above 1.25 times theirs and they have fewer than forty moves left, so a
clock or pace near the line does not switch it every move. The console says when
this starts (`time-strategy: avoiding quick draws because opponent might lose on time`)
and ends (`time-strategy: no longer avoiding quick draws`); losers games never use it.
The offer travels with the move on Lichess and follows it on FICS; losers games
make none.

## 11. Connectors

A game source plays games somewhere: FICS (10.2) and Lichess (10.3). It reports
what happens as neutral game events; connectors consume them without knowing the
source. Both connectors below are off by default and use only the Python
standard library (`runner/maxima_runner/connectors.py`).

### 11.1 Game events

Every event is one JSON object with `"v": 1` (bumped only for incompatible
changes; new fields may appear at any time, so ignore unknown ones), `"type"`
and `"source"` (`"fics"` or `"lichess"`). `game` is the FICS game number or the
Lichess game id (a string such as `"pG3WSP96"`); colors are
`"white"`/`"black"`; clocks are milliseconds; FENs are full six-field FENs.

| type | when | fields |
|---|---|---|
| `game_start` | our game begins | `game`, `white`, `black`, `white_elo`, `black_elo` (null when unknown), `initial_seconds`, `increment_seconds`, `rated`, `variant` (FICS type or Lichess speed, e.g. `blitz`), `our_color`, `fen`, `clock_ms` |
| `opponent` | FICS opponent details arrive after login or game creation | `game`, `game_started_at`, `opponent` |
| `move` | after each move, ours or theirs | `game`, `ply` (after the move), `san`, `uci`, `fen` (after), `by` (`"us"`/`"them"`), `clock_ms`, `search` |
| `position` | takeback or resync | `game`, `ply`, `fen`, `reason` (`"takeback"`/`"reset"`), `clock_ms`; drop moves after `ply` |
| `game_end` | game over | `game`, `result` (`1-0`, `0-1`, `1/2-1/2`, `*`), `reason`, `headers`, `pgn` (null when aborted before both sides moved) |

`game_start` can also carry `opponent` (`name`, `title`, `rating`, `is_engine`),
`url` (Lichess), and `game_started_at` (FICS). The latter distinguishes games
when FICS reuses a game number; an `opponent` event updates late title details.

`search` is null for the opponent's moves. For our book moves it is
`{"book": "<reason>"}`, for online tablebase moves `{"tablebase": {...}}` (11.4); for searched moves it is `{"depth", "seldepth", "nodes",
"nps", "time_ms", "score", "pv_san"}` with `score` either `{"cp": n}` or
`{"mate": n}` from White's point of view, and `pv_san` the expected line in SAN
starting with the move played.

```json
{"v": 1, "type": "move", "source": "fics", "game": 17, "ply": 1, "san": "e4", "uci": "e2e4",
 "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq - 0 1", "by": "us",
 "clock_ms": {"white": 179500, "black": 180000},
 "search": {"depth": 18, "seldepth": 24, "nodes": 2100000, "nps": 850000, "time_ms": 2470,
            "score": {"cp": 25}, "pv_san": ["e4", "e5", "Nf3"]}}
```

### 11.2 WebSocket live feed

```bash
./maxima fics --live-feed 8765              # ws://127.0.0.1:8765/
./maxima fics --live-feed 0.0.0.0:8765      # reachable from other machines
```

Any path is accepted. Each event is one WebSocket text message. On connect a
viewer first gets `{"v": 1, "type": "hello", "source", "server", "handle",
"engine", "game"}`, where `game` is null between games or
`{"start": <game_start>, "moves": [<move>, ...]}` for the game in progress, so a
late viewer can draw the board at once. Viewers do not send anything; pings are
answered. A viewer that falls 256 messages behind is disconnected. There is no
authentication: keep the default `127.0.0.1` and publish it through a reverse
proxy when it must be public.

A minimal browser viewer:

```html
<pre id="log"></pre>
<script>
const feed = new WebSocket("ws://127.0.0.1:8765/");
feed.onmessage = (message) => {
  const event = JSON.parse(message.data);
  const text = event.type === "move"
    ? `${event.ply}. ${event.san} (${event.by}) ${event.search?.score ? JSON.stringify(event.search.score) : ""}`
    : `${event.type} ${event.game ?? ""}`;
  document.getElementById("log").textContent += text + "\n";
};
</script>
```

The FEN in every `move` and `game_start` is enough for a board library such as
chessboard.js; `clock_ms` drives the clocks.

### 11.3 PGN post

```bash
MAXDRONE_POST_TOKEN=... ./maxima fics --pgn-post https://example.org/games
```

After each finished game with moves, MaxDrone sends `POST <url>` with
`Content-Type: application/json` and, when `MAXDRONE_POST_TOKEN` is set,
`Authorization: Bearer <token>` (the token comes only from the environment and
is never logged). The body is the `game_end` event without its type:

```json
{"v": 1, "source": "fics", "game": 17, "result": "1-0", "reason": "guestNinja resigns",
 "headers": {"Event": "FICS unrated blitz game", "White": "MaxDrone", "...": "..."},
 "pgn": "[Event \"FICS unrated blitz game\"]\n...\n1. e4 {[%clk 0:02:59.5]} ... 1-0"}
```

Any 2xx status counts as delivered. The request times out after 10 seconds;
failures are logged and not retried, since the game is already saved locally
(10.2). A receiving server can be this small:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

class games(BaseHTTPRequestHandler):
    def do_POST(self):
        game = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        print(game["game"], game["result"], len(game["pgn"]))  # store it here
        self.send_response(204)
        self.end_headers()

HTTPServer(("0.0.0.0", 9000), games).serve_forever()
```

### 11.4 Online tablebase

With seven or fewer pieces and no castling rights, and more pieces than the
engine's local Syzygy set covers (the largest complete set in `SyzygyPath`, e.g.
5 after `maxima init`; there the engine answers from its own tables), MaxDrone asks
`https://tablebase.lichess.ovh/standard?fen=<FEN>` while the engine already
searches, and plays the first move of the answer (the 7-man Syzygy tables,
DTZ-optimal so the fifty-move rule is respected) when it arrives before the
engine's move; the search is then stopped. A lookup takes about 0.75 s and gives
up after 1 s, so it never costs clock time: in a hurry the engine simply moves
first. Unknown positions leave the move to the engine; an error (offline, rate
limited, timeout) also pauses lookups for a minute.

With eight pieces, MaxDrone asks for the position after each capture instead
(four at a time). If a capture leaves the opponent lost, it plays the one with
the shortest DTZ as soon as the answers arrive. If a capture only draws, MaxDrone
keeps it in reserve and plays it only when the search's score for its own move
is below the draw score (`DrawContempt`, cp from our side). The move is logged, whispered and sent to the live feed as
`"search": {"tablebase": {"category", "dtz", "dtm"}}` (category `win`, `draw`,
`loss`, `cursed-win`, `blessed-loss`, ...), and the PGN comment reads e.g.
`tablebase: win DTM 27`. It is on by default; `--no-online-tablebase` (or
`"online_tablebase": false`) leaves endgames to the engine and its local tables
(7). The module is `runner/maxima_runner/online_tablebase.py`; it needs no
account or token.


### Online engine fault handling and reporting

The online runner blocks accepting, seeking and challenging on an engine fault.
A crash or unresponsive search permits one clock-bounded restart for the current
game. Illegal moves and assertions stop play without retry. Recovery never
reenables new games: the runner drains the current game and preserves a fault
hold under the data directory's `runtime/<platform>/` directory. A reviewed hold
can be inspected and explicitly cleared using
`python -m maxima_runner.online_safety --platform lichess` and
`--clear-fault INCIDENT_ID`; the service must then be started explicitly.
Normal transport reconnects do not constitute engine faults.

Optional private reporting uses `MAXIMA_REPORTING_ENABLED=1`, Telegram bot/chat
settings and Resend sender/recipient settings supplied through local environment
configuration. Login, shutdown, recovery and daily game summaries go to Telegram;
games against an FM, IM or GM also announce the opponent's title and name once
per game (with a game link on Lichess).
Incidents also go to email. Reports use a durable outbox and delivery retries
outside move selection. `python -m maxima_runner.online_reporting --platform
lichess` delivers pending reports without opening a chess connection; `--test`
sends a clearly labelled delivery test. The same commands accept `--platform
fics`. `MAXIMA_REPORT_TIMEZONE` selects the summary timezone (default UTC).

Summaries count games observed by reporting, so the first day can be partial.
`MAXIMA_MIN_FREE_BYTES` optionally drains the client before storage is exhausted;
`MAXIMA_STOP_AT` sets a Unix timestamp after which no new games are started.

The runner can optionally receive Telegram commands. Enable
`MAXIMA_TELEGRAM_LISTENER=1` on exactly one instance per bot token; other runners
can still send notifications. `MAXIMA_RUNNER_ID` is a stable name (default:
`lichess` or `fics`). `/maxima help` lists commands;
`/maxima status` and `/maxima today` query all configured runners.
`/maxima history` displays the ten newest recorded games across those runners,
with local date/time, opponent and recorded Elo, result from Maxima's perspective
and clock. Unknown ratings display as `?`.
`/maxima history lichess` and `/maxima history fics` restrict the query;
the target-first form is also accepted. `eval`, `book`, `stats` and `name`
provide game information; `eval` reports the latest completed move evaluation
without starting another search. `softquit`, `softrestart`, `resign`, `abort`
and `draw` use the online client's normal game controls. Lichess also supports
`challenge` and `nochallenge`; FICS supports `reseek` and `seek-pool <pool>`.
Only an explicit soft restart starts a new session; faults still require review.
When control is enabled, a normal soft quit disconnects the chess client and
stops its engine while keeping history and control available. `resume` or
`softrestart` starts a fresh session. The offline choice persists across process
restarts. Process signals still exit the runner for
service shutdowns and deployments.
Mutations need
an explicit target: `/maxima fics pause`, `/maxima lichess resume`, or
`/maxima all pause`. Pause persists across restarts and blocks new games while
finishing the current game; the client stays connected so it can receive resume.
Resume preserves configured playing policy and cannot clear a fault hold, undo
a shutdown, or bypass storage and stop-time limits.

Supply `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` and the comma-separated numeric
`MAXIMA_TELEGRAM_OPERATORS` privately. Only fresh commands from those users in
that chat can change play; forwarded and anonymous messages are ignored. The
bot must be a group administrator or have Telegram privacy mode disabled to
reliably receive `/maxima` without a bot-name suffix. Replies are plain text.

Each remote runner can expose `MAXIMA_CONTROL_BIND=HOST:PORT`, authenticated by
`MAXIMA_CONTROL_TOKEN` (at least 32 characters). Non-loopback endpoints require
`MAXIMA_CONTROL_CERT` and `MAXIMA_CONTROL_KEY`; clients verify TLS certificates.
The listener's `MAXIMA_CONTROL_TARGETS` names a private JSON file mapping runner
IDs to `url` (ending in `/command`), `token`, and optional `ca_file`. Plain HTTP
is allowed only on loopback. Addresses, keys and operator IDs are deployment
configuration. Keep the data directory persistent to retain pause state and
Telegram offsets. Moving the listener means disabling it on the old instance
before enabling the new one; there is no automatic leader election. Listener
replacements must not overlap (for example, use a Kubernetes Recreate rollout).
Listener or remote-control outages do not change the runner's engine safety rules.

`maxima telegram` runs the same listener as a separate runner role, with no
chess engine. Configure its targets to include both playing clients and disable
their embedded listeners. This keeps Telegram commands available while either
chess client restarts or is offline. The monitor uses its own persistent runtime
directory and reports failures through the normal notification outbox.
