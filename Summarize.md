# Fft

## Bench

| degree | naive | classic fft | ecfft |
| ---- | ---- | ---- | ---- |
| 3  | 3.2914 µs 3.3427 µs 3.4029 µs | 7.9929 µs 8.2437 µs 8.5189 µs | 293.36 µs 295.71 µs 298.12 µs |
| 4  | 11.978 µs 12.641 µs 13.465 µs | 12.700 µs 12.795 µs 12.883 µs | 700.21 µs 706.52 µs 712.86 µs |
| 5  | 33.765 µs 33.939 µs 34.119 µs | 18.622 µs 18.704 µs 18.784 µs | 1.4398 ms 1.4466 ms 1.4544 ms |
| 6  | 130.54 µs 130.92 µs 131.32 µs | 29.944 µs 30.812 µs 31.572 µs | 3.0411 ms 3.0576 ms 3.0752 ms |
| 7  | 511.87 µs 516.89 µs 522.33 µs | 37.869 µs 38.005 µs 38.156 µs | 6.5146 ms 6.5497 ms 6.5862 ms |
| 8  | 2.1104 ms 2.1772 ms 2.2586 ms | 49.991 µs 51.164 µs 52.491 µs | 13.856 ms 13.935 ms 14.015 ms |
| 9  | 8.3418 ms 8.3514 ms 8.3614 ms | 74.544 µs 75.610 µs 76.686 µs | 29.752 ms 29.949 ms 30.149 ms |
| 10  | 33.508 ms 33.553 ms 33.601 ms | 123.88 µs 124.56 µs 125.40 µs | 64.990 ms 66.008 ms 67.455 ms |
| 11  | 138.10 ms 139.61 ms 141.37 ms | 251.39 µs 260.67 µs 271.11 µs | 138.47 ms 139.82 ms 141.46 ms |
| 12  | 543.58 ms 547.98 ms 552.62 ms | 464.88 µs 470.48 µs 476.79 µs | 296.90 ms 298.69 ms 300.51 ms |

`634.86` times slower than classic fft when degree = n.

## Structure
Polynomial has two representation [coefficients](https://github.com/ashWhiteHat/ecfft/blob/master/src/polynomial.rs#L11) and [point-value](https://github.com/ashWhiteHat/ecfft/blob/master/src/polynomial.rs#L16) form.

*Firstly*, the fft converts polynomial coefficient form to point-value form.

Classic fft converts coefficient form to point-value form by evaluating with nth unity of root with `dft`.

Ecfft converts coefficient form to point-value form by evaluating with coset in `enter` operation.

*Secondly*, the fft converts point-value form to coefficient form.

Classic fft converts point-value form to coefficient form by evaluating with inverse of nth unity of root with `dft` and multiply by inverse of `n`.

Ecfft converts point-value form to coefficient form by `exit` operation.

Coefficient form -> Evaluation(point and value) form -> Coefficient form

When performing multiplication, multiplying point-wise in point-value form.

## Ecfft Optimization

- [ ] for loop extend operation
- [ ] precompute powered coset
- [ ] parallelize butterfly arithmetic
- [ ] bottom up higher degree

## Reference

- Ecfft operation

https://arxiv.org/pdf/2107.08473.pdf

- Fft polynomial form

http://web.cecs.pdx.edu/~maier/cs584/Lectures/lect07b-11-MG.pdf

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

This module uses $2^{14}$ multiplicative subgroup and can be found by brute force with following script.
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