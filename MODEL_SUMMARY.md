# Strava Pace Prediction - Quick Reference

## Model Summary
- **Task**: Regression (predict pace in min/mile)
- **Dataset**: 258 running activities
- **Features**: Distance (mi), Elevation Gain (m), Elapsed Time (s)
- **Architecture**: 3 → 16 → 1 (feedforward NN)
- **Performance**: R² = 0.1456, MAE = ±8.22 min/mile

## Key Metrics
```
Training MSE:   77.62
Test MSE:       128.71
Training R²:    0.4271
Test R²:        0.1456
Training MAE:   6.68
Test MAE:       8.22
```

## Feature Correlations with Pace
- Distance ↔ Pace: **-0.11** (weak negative)
- Elevation ↔ Pace: **-0.03** (negligible)
- Time ↔ Pace: **+0.03** (negligible)

## Conclusions
✓ Model trains successfully with smooth convergence
✗ Low explanatory power (14.6% variance explained)
✗ High prediction error relative to mean pace
✗ Features are insufficient predictors of pace

## What's Needed to Improve
1. Weather data (temperature, wind, conditions)
2. Run type classification (easy, tempo, interval, race)
3. Perceived effort/heart rate data
4. More diverse dataset (>500 runs)
5. Terrain type information
6. Time-of-day features

## Residual Statistics
- Mean: 0.14 (unbiased)
- Std Dev: 11.34
- Max Underprediction: -18.8 min/mile
- Max Overprediction: 48.8 min/mile

## Interpretation
The model predicts pace somewhat reasonably for typical runs (8-12 min/mile) but has poor performance for outliers. The weak feature correlations suggest running pace is primarily determined by factors not captured in distance, elevation, and time alone.