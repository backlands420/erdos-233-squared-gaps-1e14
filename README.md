# Erdős Problem #233: sum of squared prime gaps, checked for every N up to 3.2·10^12

C_N = Σ_{n≤N} d_n². Finite data only; it says nothing about the asymptotic question.

- Our table to 10^13 gave C_N ≤ 2.15533·N(log N)² for 100 ≤ N ≤ 346,065,536,838.
- New: for 346,065,536,838 ≤ N ≤ 3,204,941,750,801, C_N ≤ 2.1505053·N(log N)² (rigorous 10^7 sub-block bounds).
  Hence C_N ≤ 2.15533·N(log N)² for every 100 ≤ N ≤ 3,204,941,750,801 (first part relies on the earlier work).
- C over primes below 10^14 (a gap counts when its right end is < x): 5,707,217,487,296,077. The ratio at the end is 2.14758.
- Largest gap below 10^14: 804. Full gap histogram in `logs/`.

## Method and checks

- `code/pg3f.cpp` (primesieve 12.0 and AVX-512) makes one pass over the primes in 10,000 chunks of 10^10 (plus
  the next chunk, needed for triples at 10^14). `code/cmp.py` was used to check that on [0, 3·10^9] its output is
  identical to that of the programs behind our 10^13 tables. The 10^10 to 10^13 rows are reproduced exactly, and
  π(10^14) = 3,204,941,750,802.
- **Blind reviewer** (separate Claude instance, verdict CORRECT, programs in `check_reviewer/`): audited the chunk
  boundaries; recomputed 79 chunks with its own segmented sieve, no primesieve (all c and t files byte-identical);
  checked chunks 0 to 10000 for internal consistency; rebuilt the totals with its own combiner.
- **Second session** (before publishing): checked that the 10^13 threshold N = 346,065,536,838 and the constant 2.15533 match our earlier repository, and that π(10^14) − 1 = 3,204,941,750,801 is the last N.
- Not checked: the other chunks (about 99 %) were not re-sieved.

Raw chunk files: `chunks_gap14.tar.xz` (76 MB, not in the repository), SHA-256 7d442a0f0a06d8bd5f0bf31d7c7f0af85f0b68e7035f5d190a23429925a57117.

Tools: Claude Sonnet (Anthropic, via Claude Code) wrote and ran the programs. No human check is claimed.
