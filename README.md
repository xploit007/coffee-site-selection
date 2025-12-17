# Coffee Shop Site Selection & Cannibalization Analysis

A prototype demonstrating ML-driven retail site selection and cannibalization modeling for Lower Manhattan.

## Overview

This analysis addresses a common retail expansion question: *If we open a new store near an existing location, how much will it hurt our current store?*

**Approach:**
- XGBoost classifier trained on OpenStreetMap POI data to identify chain-worthy locations
- Huff Gravity Model to estimate cannibalization effects
- H3 hexagonal spatial indexing for consistent geographic units

## Files

| File | Description |
|------|-------------|
| `gc_coffee_site_selection.ipynb` | Full analysis notebook |
| `gc_site_selection_map.html` | Interactive map (download and open locally) |

## View the Notebook

GitHub doesn't render interactive maps. Use nbviewer for full experience:

**[View on nbviewer](https://nbviewer.org/github/xploit007/coffee-site-selection/blob/main/coffee_site_selection.ipynb)**

## Key Findings

- Subway proximity is the strongest predictor of chain cafe locations (60% feature importance)
- In highly fragmented markets, cannibalization risk is minimal (<1%)
- Model achieves AUC of 0.877 with spatial cross-validation

## Limitations

This is a prototype using public data only. Production implementation would require:
- Actual sales/revenue data for model calibration
- Foot traffic data (SafeGraph, Placer.ai)
- Commercial real estate availability (CoStar)

See notebook for detailed discussion of limitations and enhancement paths.
