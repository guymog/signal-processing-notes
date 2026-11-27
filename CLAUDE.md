# CLAUDE.md

## LaTeX style rules

- **No punctuation at the end of equations.** Never put a period (`.`) or comma (`,`) at the end of a displayed equation (`\[...\]`, `$$...$$`, `equation`, `align`, `align*`, etc.), including at the end of each line in a multi-line `align`. The surrounding prose provides the flow; the equation itself ends without punctuation.
  - Correct: `\[ R_X(\tau)=\E[x(t)\,x(t+\tau)] \]`
  - Wrong: `\[ R_X(\tau)=\E[x(t)\,x(t+\tau)]. \]`
  - Commas *inside* an equation (e.g. separating a condition such as `,\quad n\geq n_0`) are fine; only trailing punctuation is forbidden.
  - This does not apply to inline math (`$...$`) within a sentence, where normal sentence punctuation follows the closing `$`.
