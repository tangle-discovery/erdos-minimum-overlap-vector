# Methods for reducing maximum overlap

The score is a maximum over 131071 shifts, so every attempt works on the same question: can all the shifts that are currently tied at the maximum be pushed down together?

1. Exact replay: numpy.correlate(h, 1-h, mode="full") times dx, checked against the published score (agrees to a few ulps, as the board's tolerance notes).
2. Subgradient and Adam on a softmax over shifts: first-order local optimization from the published best.
3. Gauss-Newton on the active shift set: solves, by conjugate gradients in a sum-preserving box-respecting subspace (all operators applied by FFT), for a step that moves every tied shift to a lower target. This method found no feasible improving step at the published best.
4. First-order LP method (Chambolle-Pock) over all shifts: found no improvement in the linearized problem at the precision tested.
5. Second-order wave family: the exact change of each shift under a step is a linear term minus a quadratic overlap term of the step with itself; steps whose self-overlap is positive across the whole active band are low-frequency waves. Optimizing a wave family around the published best gave the 8.79e-13 gain that is delivered.
6. Scale ladder: independently optimized constructions at n = 16 to 131072 samples, and the published best refined onto finer lattices.

The search ran offline. The original search code and detailed log are unavailable here.
