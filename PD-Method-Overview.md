# Method: Overview

This is the detailed methodology description of experimental cross-validation of pressure drop correlations for dry randomly packed beds. The method split into the following sections:

- **[Design Space and Baseline Solution](PD-Method-Design-Space)** — defines the six-dimensional design space, its Sobol sampling with refinement stopping rules, and the baseline numerical solution for each design point.
- **[Experimental and Simulation Data](PD-Method-Data)** — assigns dataset-level trust scores and per-point vote weights to admitted experimental and CFD data via completeness, digitization, instrumentation, and consistency factors.
- **[Cross-Validation Framework](PD-Method-Cross-Validation)** — scores each correlation by a chained validity combining hard constraints, physical-monotonicity A-rules, coverage reliability, and independent experimental support.
- **[Gap Detection Framework](PD-Method-Gap-Detection)** — maps points where no champion model is valid into human-readable blind-spot rules via a descriptive decision tree with nested Sobol refinement.
- **[Neural Networks](PD-Method-Composite-Surrogate)** — trains baseline, residual, and validity networks on champion predictions and experimental data, combined into a single production artifact with embedded preprocessing.
- **[Nomenclature](PD-Nomenclature)** — shared symbol table referenced by all Method pages.
