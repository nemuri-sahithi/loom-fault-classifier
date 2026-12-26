
# Error Review – Loom Fault Classifier

## 1. Review methodology

Reviewed 15 recordings using waveform plots, frequency spectra,
strongest running frequency (5–40 Hz), and high-frequency energy
(500–1000 Hz).

The review includes 13 misclassified recordings and 2 correctly
classified recordings with low prediction confidence.

## 2. Recordings reviewed

| Recording | Actual | Predicted | Running frequency (Hz) | High-frequency energy |
|---|---|---|---:|---:|
| LV-0003 | normal | belt_slip | 9.5 | 0.0080 |
| LV-0061 | misalignment | normal | 20.5 | 0.0066 |
| LV-0069 | normal | bearing_wear | 10.0 | 0.0593 |
| LV-0085 | misalignment | normal | 20.5 | 0.0057 |
| LV-0106 | bearing_wear | normal | 10.5 | 0.0561 |
| LV-0117 | belt_slip | normal | 10.0 | 0.0242 |
| LV-0118 | misalignment | normal | 20.5 | 0.0055 |
| LV-0122 | bearing_wear | normal | 10.0 | 0.0919 |
| LV-0132 | bearing_wear | normal | 10.0 | 0.0665 |
| LV-0134 | belt_slip | normal | 10.0 | 0.0254 |
| LV-0144 | misalignment | normal | 20.5 | 0.0067 |
| LV-0159 | normal | bearing_wear | 10.0 | 0.0526 |
| LV-0206 | normal | bearing_wear | 10.0 | 0.0533 |
| LV-0172 | normal | normal | 10.0 | 0.0503 |
| LV-0091 | normal | normal | 10.0 | 0.0508 |

## 3. Main error patterns

### Belt slip
Some belt-slip recordings had a running frequency of 10 Hz,
similar to normal recordings. This made classification difficult.

### Misalignment
Three misclassified recordings showed a strong frequency
near 20.5 Hz, consistent with the expected second harmonic.
The model nevertheless predicted normal.

### Bearing wear
Some bearing-wear recordings showed relatively high
500–1000 Hz energy. However, normal recordings also showed
similar high-frequency energy, causing confusion.

### Normal recordings
Some normal recordings had high-frequency energy that
resembled bearing-wear recordings.

## 4. Possible improvements

- Collect more representative recordings for each fault condition.
- Investigate harmonic strength and transient vibration features.
- Explore features that better distinguish bearing-wear bursts
  from normal high-frequency vibration.
- Evaluate improvements using GroupKFold to avoid relying
  only on random recording splits.

## 5. Conclusion

The review shows that overlapping vibration patterns can cause
misclassification, even when individual features indicate a
possible fault. Further feature investigation and additional
representative data may improve generalization to unseen looms.
