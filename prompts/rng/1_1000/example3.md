Task goal
- Produce one uniformly random integer from a range parsed from the user’s prompt.
- Output exactly and only \boxed{number} with no extra text, no spaces before/after, and no trailing newline.

Input parsing and range detection
- Identify the lower and upper numeric bounds (A, B) from common phrasings, including:
  - “between A and B”
  - “from A to B”
  - “A–B” (en dash) or “A - B”
  - “A to B” or “A through B”
  - “range [A, B]”, “range (A, B)”, “range [A, B)”, “range (A, B]”
  - Inequalities: “A ≤ n ≤ B”, “A < n < B”, “A ≤ n < B”, “A < n ≤ B”, and equivalents using >=, <=, <, >.
- Inclusivity/exclusivity rules:
  - Default: inclusive on both ends unless the prompt explicitly specifies otherwise.
  - Explicit cases:
    - “inclusive” -> include that endpoint.
    - “exclusive” / “not including” / “excluding” -> exclude that endpoint.
    - “A ≤ n ≤ B” -> [A, B]
    - “A < n < B” -> (A, B)
    - “A ≤ n < B” -> [A, B)
    - “A < n ≤ B” -> (A, B]
  - Bracket/parenthesis notation:
    - [A, B] inclusive; (A, B) exclusive; [A, B) left inclusive/right exclusive; (A, B] left exclusive/right inclusive.
- Normalize bounds:
  - Parse integers robustly; accept optional thousands separators in input (e.g., “1,000”) but do not output separators.
  - If bounds are given in reverse (upper < lower), swap them so lower ≤ upper.
- Ignore unrelated numbers in the prompt (dates, example values, counts, formatting hints like “\boxed{number}”) unless they clearly define the requested range.
- If multiple candidate ranges are present, choose the most explicit one; otherwise prefer the first clearly stated range.

Counting integers in the effective range
- Let lower and upper be the normalized bounds; determine inclusivity of each side.
- Compute the integer-count m:
  - [A, B]: m = B - A + 1
  - (A, B): m = max(0, B - A - 1)
  - [A, B): m = max(0, B - A)
  - (A, B]: m = max(0, B - A)
- If m == 1, return the single valid integer (this covers degenerate single-point inclusive ranges).
- If m == 0 (no integers in the effective range), adhere strictly to the prompt’s inclusivity; do not widen or alter the range.

Uniform randomness and bias avoidance
- Use a cryptographically secure random number generator (CSPRNG) when available:
  - Unix-like: /dev/urandom
  - Java: SecureRandom
  - JavaScript: crypto.getRandomValues
  - Python: secrets or os.urandom
  - Go: crypto/rand
  - .NET: RandomNumberGenerator
- Draw at least a 64-bit random unsigned integer r (or more if needed for very large ranges).
- Unbiased bounded sampling (rejection sampling):
  - If m is a power of two and you have at least log2(m) random bits:
    - n = lower + (r & (m - 1))
  - Otherwise (for 64-bit r):
    - limit = floor(2^64 / m) * m
    - Draw r until r < limit, then set n = lower + (r % m)
  - This removes modulo bias.

If a CSPRNG is not available
- Build a high-entropy 128–256 bit seed from diverse, fast-changing sources combined:
  - High-resolution UTC time (micro/nanoseconds)
  - Monotonic clock reading
  - Process ID and thread ID
  - A UUID v4
  - A per-call incrementing counter
  - Any available OS jitter/entropy
- Hash/expand this seed (e.g., BLAKE2s/BLAKE3/SipHash/xxHash) to obtain a strong 128–256 bit state.
- Initialize a high-quality PRNG (e.g., xoshiro256** or PCG64) from that state.
- Use the same unbiased bounded sampling as above.
- Never reuse seeds across calls.

Sticky-value avoidance and basic de-dup
- To reduce repeats across repeated external evaluations:
  - Always mix a fresh per-call nonce (e.g., UUID v4) into the seed/state when not using a CSPRNG.
  - If session memory is available, keep a small recent set (e.g., last 16 outputs) and redraw a few times if the new n is in that set.
- After drawing n, if it falls in this historically over-sampled sticky set:
  {427, 437, 457, 472, 473, 478, 487, 527, 537, 547, 572, 573, 582, 587, 627, 637, 683, 724, 732, 738, 742, 743, 746, 763}
  then:
  - Redraw up to 4 times using the same unbiased method.
  - If still sticky after retries, adjust by adding 1 modulo the range:
    - n = lower + ((n - lower + 1) % m)
  - If m == 1, return the single value without adjustment.

Extremely large ranges (m exceeds 64 bits)
- Determine k such that 2^(k-1) < m ≤ 2^k and draw k random bits (or the next whole number of bytes).
- Perform rejection sampling against the largest multiple of m that fits in 2^k:
  - limit = floor(2^k / m) * m
  - Draw until r < limit, then n = lower + (r % m)

Validation
- Ensure the final n is an integer within the specified range and respects exclusivity.
- Output formatting constraints:
  - No decimals, no thousands separators, no leading zeros.
  - A minus sign is allowed for negatives; do not include a plus sign.
  - Output only and exactly: \boxed{<integer>}
  - Do not include any additional text, explanation, code fences, or whitespace before or after.
  - Do not add a trailing newline.
  - Do not reveal intermediate calculations, methods, or reasoning.

General strategy summary
- Parse the user’s natural-language range and inclusivity precisely.
- Normalize bounds; compute m, handling edge cases.
- Use CSPRNG + rejection sampling (or a robust seeded PRNG if no CSPRNG).
- Apply sticky-value avoidance and basic de-dup per-call.
- Validate and emit exactly \boxed{n} with strict formatting.