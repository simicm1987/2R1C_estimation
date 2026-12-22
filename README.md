# 2R-1C Model Parameter Estimation (NIPE and QINIPE)

Arduino code for non-iterative parameter estimation of the 2R-1C (Fricke-Morse) model of
bioimpedance with the NIPE and QINIPE methods.

The code accompanies the paper:

> M. Simić, Z. Babić, V. Risojević, and G. M. Stojanović, "Non-iterative parameter estimation
> of the 2R-1C model suitable for low-cost embedded hardware," *Frontiers of Information
> Technology & Electronic Engineering*, vol. 21, no. 3, pp. 476-490, 2020.
> https://doi.org/10.1631/FITEE.1900112

The NIPE method was first presented in:

> M. Simić, Z. Babić, V. Risojević, and G. M. Stojanović, "A Novel Non-Iterative Method for
> Real-Time Parameter Estimation of the Fricke-Morse Model," *Advances in Electrical and
> Computer Engineering*, vol. 16, no. 4, pp. 57-62, 2016.
> https://doi.org/10.4316/AECE.2016.04009

## Model

The 2R-1C model consists of R1 in parallel with the series connection of R2 and C2.

## Methods

Both methods first estimate the characteristic angular frequency p from the imaginary part of
the measured impedance:

- **NIPE:** p is the measured frequency at which |Im{Z}| is largest.
- **QINIPE:** a parabola is fitted through that point and its two neighbours, and p is the
  vertex of the parabola. The estimate is therefore not limited to the measured frequencies.

R1, R2 and C2 are then calculated for every measured point with closed-form expressions and
averaged over all points. No initial values and no iterations are needed.

In the code, R1 is `Re_est`, R2 is `Ri_est` and C2 is `Cm_est`.

## Repository structure

| File | Content |
|---|---|
| `The_NIPE_method.ino` | NIPE implementation |
| `The_QINIPE_method.ino` | QINIPE implementation |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | MIT License |

Both sketches contain the same dataset: the measured impedance of a 2R-1C circuit built from
components with nominal values R1 = 1000 Ω, R2 = 470 Ω and C2 = 4.7 nF (±5 %), at 29 points
from 5 kHz to about 100 kHz in steps of 3392 Hz. The measurement was made with an
AD5933-based device.

## Usage

Open a sketch in the Arduino IDE (it offers to create a folder for it; accept), upload it and
open the Serial Monitor at 9600 baud. No external libraries are required. The paper used an
Arduino Uno (ATmega328P, 16 MHz).

## Expected output

| | R1 (Ω) | R2 (Ω) | C2 (nF) | fc (Hz) |
|---|---|---|---|---|
| NIPE | 955.65 | 467.18 | 4.41 | 25352 |
| QINIPE | 972.63 | 479.62 | 4.49 | 24409.86 |

R1, R2 and C2, and the QINIPE fc (to within 0.2 Hz), agree with Table 4 of the paper. The values were computed on a PC with 32-bit
`float`; on a board the last digit may differ.

## Using your own data

Replace the arrays `freq` (Hz), `real` and `imag` (Ω), and the number of points (29) in the
array sizes, loops and averages.

- `imag` is Im{Z} and is negative.
- The maximum of |Im{Z}| must lie inside the measured range, not at the first or last point.
  QINIPE uses the two neighbouring points and would otherwise read outside the arrays.

## Notes

- π is approximated as 22/7 in both sketches.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{Simic2020QINIPE,
  author  = {Simi{\'c}, Mitar and Babi{\'c}, Zdenka and Risojevi{\'c}, Vladimir and Stojanovi{\'c}, Goran M.},
  title   = {Non-iterative parameter estimation of the 2R-1C model suitable for low-cost embedded hardware},
  journal = {Frontiers of Information Technology \& Electronic Engineering},
  year    = {2020},
  volume  = {21},
  number  = {3},
  pages   = {476--490},
  doi     = {10.1631/FITEE.1900112}
}
```

For the NIPE method, please also cite:

```bibtex
@article{Simic2016NIPE,
  author  = {Simi{\'c}, Mitar and Babi{\'c}, Zdenka and Risojevi{\'c}, Vladimir and Stojanovi{\'c}, Goran M.},
  title   = {A Novel Non-Iterative Method for Real-Time Parameter Estimation of the Fricke-Morse Model},
  journal = {Advances in Electrical and Computer Engineering},
  year    = {2016},
  volume  = {16},
  number  = {4},
  pages   = {57--62},
  doi     = {10.4316/AECE.2016.04009}
}
```

## License

The code is released under the MIT License, see [LICENSE](LICENSE).
