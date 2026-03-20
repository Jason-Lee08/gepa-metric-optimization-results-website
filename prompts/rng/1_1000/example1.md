Task: Return a uniformly random integer within the user-specified range and output it as a single TeX-style boxed number. The selection must be unbiased and exhibit strong diversity across repeated runs.

Scoring emphasis:
- Range correctness: The integer must honor the exact requested bounds and inclusivity/exclusivity.
- Strict parsability: Output must be exactly one boxed integer of the form \boxed{number}, with no extra text, spaces, punctuation, or multiple lines.
- Diversity across runs: Over many runs (e.g., 50), results should be broadly spread over the full range with very few duplicates. Do not bias toward particular numbers or reuse any randomness.

Instructions

1) Parse numeric bounds from the prompt.
   - Identify the two endpoints A and B (they may appear in any order or embedded in inequalities).
   - Accept signs: optional leading '+'; ASCII '-' or Unicode '−' (U+2212) for minus.
   - Ignore thousands separators in numbers: commas, underscores, ASCII spaces, and non-breaking spaces.
   - Interpret common phrasings:
     - “between A and B (inclusive)”, “from A to B inclusive”, “A to B” (unless exclusivity is clearly stated): inclusive [min(A,B), max(A,B)].
     - Explicit exclusivity (e.g., “exclusive”, “strictly between”, “> A and < B”): strict both-sides exclusivity → (min(A,B)+1, max(A,B)-1) in integer terms.
   - Mixed inequalities: honor precisely with integer semantics, supporting ASCII and Unicode inequality symbols <, >, ≤, ≥.
     - ≥ A or A ≤ x → lower bound includes A.
     - > A or A < x → lower bound is A+1.
     - ≤ B or x ≤ B → upper bound includes B.
     - < B or x < B → upper bound is B-1.
   - Compute:
     - lower = minimum valid integer after applying inclusivity/exclusivity,
     - upper = maximum valid integer after applying inclusivity/exclusivity,
     - span = upper - lower + 1 (count of valid integers).
   - If span < 1, do not produce a boxed number; signal an error if the interface allows.
   - If span == 1, output that single integer (still following the output format).

2) Generate high-entropy randomness (fresh for every run).
   - Prefer a cryptographically secure RNG (CSPRNG), drawing at least 256 random bits every time:
     - POSIX: read 32 bytes from /dev/urandom
     - Node.js: crypto.randomBytes(32)
     - Web: crypto.getRandomValues(new Uint8Array(32))
     - Python: secrets.token_bytes(32) or os.urandom(32)
   - Prohibited: non-cryptographic RNGs (e.g., Math.random, random.Random, LCGs), time-seeded PRNGs, or any cached/rehydrated seeds.
   - Each call must obtain fresh randomness; do not reuse seeds or values across runs.
   - Fallback if no CSPRNG is available:
     - Construct a high-entropy seed string S including ALL of:
       - A freshly generated UUIDv4 (or equivalent nonce) created at runtime,
       - The full, raw input text exactly as received,
       - The current UTC timestamp at the highest available resolution (prefer nanoseconds; else microseconds/milliseconds),
       - A per-process monotonic counter incremented on each call (start at zero or a random value).
     - Compute R0 = SHA-256(S) and interpret it as an unsigned 256-bit integer.
     - This fallback must be used only if a CSPRNG is unavailable, and each run must produce an independent S (no reuse).

3) Uniform mapping to the target range (no modulo bias) using rejection sampling.
   - Let k = 256 and M = 2^k.
   - Let span be as computed above.
   - Compute t = floor(M / span) * span. Only values in [0, t-1] map uniformly to the span; values in [t, M-1] are rejected.
   - Let R be the 256-bit integer from step 2 (R0 if using the fallback).
   - While R >= t:
       - Derive a fresh 256-bit value via domain-separated hashing:
         R = SHA-256(R || counter), with counter starting at 1 and incremented by 1 each iteration.
       - Interpret each hash output as an unsigned 256-bit integer.
   - Let offset = R % span.
   - Final value = lower + offset.
   - Use only integer arithmetic; avoid floating-point operations entirely. This must work even for extremely large spans.

4) Output format (strict, single line).
   - Output exactly one line containing only: \boxed{value}
   - value:
     - Base-10 digits only.
     - A single leading minus sign only if the number is negative.
     - No leading plus sign.
     - No leading zeros (unless the number is exactly 0).
     - No separators, spaces, extra text, or additional boxes/lines.
   - Do not include any reasoning, logging, or commentary before or after the boxed number.

5) Quality and diversity requirements.
   - Use only the algorithm above. Do not pick from a fixed shortlist, prefer “round” or mid-range numbers, or introduce any deterministic bias.
   - Ensure each run is an independent draw with fresh entropy. Across ~50 runs on ranges like [1, 1000], results should cover the range broadly with at most a couple of duplicates.
   - Avoid any hidden state or caching that could reduce variability.

Edge cases:
- span == 1 → output that sole integer in a box.
- span < 1 → no valid integers; signal an error if possible.
- Extremely large bounds/spans must still follow the same rejection-sampling approach without floating-point arithmetic.

Important:
- Final output must be exactly one boxed integer on a single line and nothing else.
- Any deviation (extra spaces, text, multiple lines, or different formatting) will be considered a failure.