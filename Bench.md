# Fft

## Bench

| degree | naive | fft | fft(opt) |
| ---- | ---- | ---- | ---- |
| 3  | 3.2914 µs 3.3427 µs 3.4029 µs | 297.81 µs 300.02 µs 302.73 µs | 293.36 µs 295.71 µs 298.12 µs |
| 4  | 11.978 µs 12.641 µs 13.465 µs | 802.40 µs 856.59 µs 914.69 µs | 700.21 µs 706.52 µs 712.86 µs |
| 5  | 33.765 µs 33.939 µs 34.119 µs | 1.5077 ms 1.5417 ms 1.5799 ms | 1.4398 ms 1.4466 ms 1.4544 ms |
| 6  | 130.54 µs 130.92 µs 131.32 µs | 3.8330 ms 3.9973 ms 4.1744 ms | 3.0411 ms 3.0576 ms 3.0752 ms |
| 7  | 511.87 µs 516.89 µs 522.33 µs | 7.1563 ms 7.3235 ms 7.5050 ms | 6.5146 ms 6.5497 ms 6.5862 ms |
| 8  | 2.1104 ms 2.1772 ms 2.2586 ms | 14.649 ms 14.926 ms 15.239 ms | 13.856 ms 13.935 ms 14.015 ms |
| 9  | 8.3418 ms 8.3514 ms 8.3614 ms | 41.006 ms 42.445 ms 43.923 ms | 29.752 ms 29.949 ms 30.149 ms |
| 10  | 33.508 ms 33.553 ms 33.601 ms | 70.499 ms 73.846 ms 78.132 ms | 64.990 ms 66.008 ms 67.455 ms |
| 11  | 138.10 ms 139.61 ms 141.37 ms | 153.01 ms 159.36 ms 166.39 ms | 138.47 ms 139.82 ms 141.46 ms |
| 12  | 543.58 ms 547.98 ms 552.62 ms | 372.95 ms 387.52 ms 403.00 ms | 296.90 ms 298.69 ms 300.51 ms |

## Structure

In fft, firstly, it converts polynomial to fft representation often be evaluation form.
Classic fft converts polynomial to evaluation form by evaluating with nth unity of root with `dft`.
Ecfft converts polynomial to evaluation form by evaluating with coset with `enter` operation.

Secondly, converting evaluation form to normal coefficient form.
Classic fft converts evaluation form to coefficient form by evaluating with inverse of nth unity of root with `dft` and multiply by inverse of n.
Ecfft converts evaluation form to coefficient form by `exit` operation.

Coefficient form -> Evaluation(point and value) form -> Coefficient form

## Problem

### bench
Ecfft can evaluate polynomial P(X) for given set `S` but there is no operation with classic fft.

Both has polynomial multiplication so it can be used for bench and need to implement `EXIT` and `MOD`.

### optimization
Every algorithm is implemented as divide and conquer.

In these algorithms, `EXTEND` algorithm is used and it's also implemented as divide and conquer.

`recursive in recursive` causes a lot of over head when the `n` is not large enough.

`EXTEND` operation should be `for loop` when the `n` is not large enough.

### precomputation
It's necessary to find the curve which has multiplicative subgroup whose order is dividable by $2^k$.

This module uses $2^14$ multiplicative subgroup and can be found by brute force with following script.
https://github.com/ashWhiteHat/ecfft_utils/blob/master/scripts/params/1_get_curve.sage#L5

When we want to use fft for higher degree, need to find higher order multiplicative subgroup but it takes forever with above script so is necessary to implement more efficiency library.
https://arxiv.org/pdf/1403.7887.pdf

### priority
- [ ] polynomial multiplication bench
- [ ] implement for loop EXTEND operation and select algorithm with proper `n`
- [ ] find higher multiplicative subgroup library

## Memo

### hardcode data size
It's necessary to hardcode precomputed params but it's going to be huge.
Assuming `Fp -> 32 bytes and n = 28`, the precomputed params are going to be maximum.

```
coset -> 32 * 2^28 * 2 bytes
matrix factor -> 8 * 32 * 2^27 bytes
powered coset -> 32 * 2^28 * 2 bytes
```