# SPEAR applied to X-ray diffraction

SPEAR (Structure–Property Explainability with Attention Regularization) constrains
attention during training so that it can be read as an explanation. A learnable
temperature controls how concentrated attention becomes, and a smoothness penalty
keeps it coherent across neighbouring spectral positions. Attention is shaped
during training rather than interpreted after the fact, which makes the resulting
attribution stable and physically meaningful instead of simply tracking the most
intense features.

## Dataset

A combinatorial rare-earth zirconate thin-film library, deposited across a wafer so
that composition varies continuously with position. Each location provides a
one-dimensional X-ray diffraction pattern and a measured thermal conductivity value,
which is the regression target. Across the library the patterns contain the same
reflections but shift systematically in peak position and relative intensity with
composition.
