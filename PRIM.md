The Patient Rule Induction Method (PRIM) is a data mining technique (sometimes referred to as "bump hunting") for finding regions in high-dimensional space where a response variable has a predominantly high (or low) value.  PRIM works by iteratively "peeling", or removing, a small portion of the samples with the lowest (or highest) response value.  This peeling results in a single, contiguous region (a PRIM box) where the mean response value is maximized or minimized.  Peeling ends when any additional peels do not improve the mean response value.

Since the peeling process is greedy, PRIM may make suboptimal choices of which samples to remove.  To correct for this, PRIM also applies a "pasting" operating, where the PRIM box size is increased as long as the mean response value does not decline.

**Next: [Classification and Regression Trees (CART)](CART)**
