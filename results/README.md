# Results

The thesis reports the following synthetic test performance for the CNN intensity regression model:

```text
Test loss: 0.0003
Test MAE: 0.0136
```

The model predicts three continuous outputs:

```text
I_background
I_left
I_right
```

The authentic DaTSCAN evaluation was exploratory. It used palette to intensity conversion, image resizing to 128 × 128, grayscale normalization, prediction of the three intensity outputs, and an asymmetry threshold rule.

Do not treat the reported authentic image evaluation as clinical validation.
