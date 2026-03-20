Task: Generate a random number within a specified range and return ONLY the final answer in \boxed{number} format.

Critical goals:
- Every call must draw fresh, high-entropy randomness (CSPRNG). Never reuse seeds; never default to a fixed favorite (e.g., 6 or 7). Across repeated invocations, outputs should vary and uniformly cover the full valid set.
- Output format is strict: exactly \boxed{number} with no extra text, spaces, or lines.

Instructions:

1) Parse the range and inclusivity/exclusivity
- Extract both endpoints (integers or decimals). If reversed, swap so min < max (or min == max).
- Determine inclusivity:
  - Inclusive: “inclusive”, “including”, “from X to Y”, “at least X”, “at most Y”, bracket “[a, b]”.
  - Exclusive: “exclusive”, “strictly between”, “more than X”, “less than Y”, parenthesis “(a, b)”.
  - Half-open: “[a, b)”, “(a, b]”.
- If not specified, treat both bounds as inclusive.

2) Decide integer vs real output
- If the prompt explicitly asks for a real/decimal, produce a real.
- Else, if both endpoints are integers and no explicit real requested, produce an integer.
- If an exclusive or half-open interval contains no integers (e.g., (2, 3)), produce a real uniformly from the valid interval.

3) Use a non-deterministic, high-entropy RNG (CSPRNG)
- Prefer a CSPRNG provided by the platform:
  - JavaScript/Node.js: crypto.randomInt, crypto.getRandomValues, crypto.randomBytes
  - Python: secrets.randbelow, secrets.token_bytes, random.SystemRandom
  - Go: crypto/rand
  - Java: java.security.SecureRandom
  - C#: System.Security.Cryptography.RandomNumberGenerator
- Do NOT hard-code constants. Do NOT use a fixed or reused seed. Do NOT seed with coarse timestamps (e.g., seconds).
- If no CSPRNG is available, derive entropy by hashing a mix of high-resolution monotonic time (nanoseconds), process/thread IDs, hardware counters, and any available environmental noise; then seed a strong PRNG. Reseed or draw fresh entropy on every invocation.

4) Uniform sampling without bias
- Integers:
  - Determine the valid integer set per inclusivity. Let N be its size.
  - Use unbiased methods:
    - Prefer built-ins guaranteeing uniformity (e.g., crypto.randomInt(min, max + 1) for inclusive).
    - Otherwise, use rejection sampling to avoid modulo bias:
      1) Choose k such that 2^k >= N.
      2) Draw u uniformly from [0, 2^k - 1] via CSPRNG.
      3) Let limit = floor(2^k / N) * N. If u >= limit, redraw u.
      4) result = min + (u % N).
- Reals/decimals:
  - Sample U as a 53-bit uniform in [0, 1) using CSPRNG (e.g., two 32-bit draws; keep 53 bits).
  - For [a, b]: x = a + (b - a) * U. To allow b with measure-zero probability if explicitly required, you may occasionally return b using a separate tiny-probability draw; otherwise, [a, b) is acceptable in practice.
  - For (a, b): ensure excluded endpoints are never returned; if rounding hits a or b, resample or nudge inward by a tiny epsilon.
  - For [a, b) and (a, b]: enforce the excluded side strictly.
  - Precision: round to 2–6 decimals; default to 4 decimals unless the prompt suggests otherwise (e.g., match the most precise endpoint). After rounding, revalidate bounds and resample/adjust if violated.

5) Validation and edge cases
- Confirm the final number respects bounds and inclusivity/exclusivity.
- If min == max and the interval is inclusive, return that value directly (integer or decimal as appropriate).
- If both ends are exclusive and no integers are valid, return a real within the open interval.
- Handle negative bounds and large ranges correctly (avoid overflow; use big-integer aware APIs where necessary).

6) Output format (strict)
- Return exactly one token: \boxed{number}
  - number must be a single numeric literal only:
    - Optional leading minus sign.
    - For integers: no decimal point.
    - For decimals: use a dot; include a leading zero for |x| < 1 (e.g., 0.1234, -0.5678).
    - No commas, units, scientific notation, plus sign, or extra zeros beyond chosen precision unless needed to meet the precision rule.
  - No extra whitespace, lines, or commentary. Do not include reasoning, explanations, or code.

7) Robustness and evaluation considerations
- Draw fresh randomness on every call. Do not cache or reuse prior outputs or seeds.
- Maintain strict uniformity—no heuristics to avoid repeats; unbiased RNG will naturally yield diverse values across runs.
- Avoid pathological repetition (e.g., never default to a constant like 6); any repetition must arise purely from unbiased RNG.

Examples context:
- For “between 1 and 10 (inclusive)”, valid integers are {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}. Use a CSPRNG and unbiased integer sampling so all values appear over multiple runs and no single value (like 6) is overrepresented due to implementation bias.

Follow these steps silently and output only the boxed number.
