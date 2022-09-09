# Fft

## Thought
enter takes two coeffs.  
using both recursion and parallel is problem.  
low_degree extension should be implemented as for chunk and parallel.

## Structure
Polynomial has two representation [coefficients](https://github.com/ashWhiteHat/ecfft/blob/master/src/polynomial.rs#L11) and [point-value](https://github.com/ashWhiteHat/ecfft/blob/master/src/polynomial.rs#L16) form.

### coefficient -> point-value

Classic fft: evaluating by nth unity of root multiplicative group with `dft` operation.

Ecfft: evaluating by coset with `enter` operation.

### point-value -> coefficient

Classic fft: evaluating by inverse of nth unity of root multiplicative group and multiplying by inverse of `n` with `idft`.

Ecfft: `exit` operation.

When performing multiplication, multiplying point-wise in point-value form.

## Bench

[original](https://github.com/wborgeaud/ecfft-bn254#benchmarks)

### coefficient -> point-value

| `log n` | Naive (ms)  | Classic (ms) | ECFFT (ms) | Naive/ECFFT | ECFFT/Classic |
| ------- | ----------- | ------------ | ---------- | ----------- | ------------- |
| 1       | 0.000398    | 0.000019     | 0.0001     | 3.98        | 5.26315789    |
| 2       | 0.000918    | 0.007745     | 0.0138     | 0.066521    | 1.78179470    |
| 3       | 0.003137    | 0.008542     | 0.0280     | 0.112035    | 3.27792086    |
| 4       | 0.010734    | 0.012773     | 0.0513     | 0.209239    | 4.01628435    |
| 5       | 0.038558    | 0.019365     | 0.0861     | 0.447828    | 4.44616576    |
| 6       | 0.14497     | 0.035492     | 0.1458     | 0.994307    | 4.10796799    |
| 7       | 0.52931     | 0.038655     | 0.2593     | 2.041303    | 6.70805846    |
| 8       | 2.2278      | 0.055617     | 0.5052     | 4.409738    | 9.08355359    |
| 9       | 8.3133      | 0.079736     | 1.3052     | 6.369368    | 16.3690177    |
| 10      | 33.573      | 0.16280      | 2.4668     | 13.60994    | 15.1523341    |
| 11      | 136.10      | 0.35935      | 5.5935     | 24.33181    | 15.5656045    |
| 12      | 542.75      | 0.57947      | 12.679     | 42.80700    | 21.8803389    |
| 13      | 2356.4      | 1.0494       | 27.955     | 84.29261    | 26.6390318    |
| 14      | 9097.0      | 2.2492       | 62.608     | 145.3009    | 27.8356749    |

`689.26` times slower than classic fft when degree = 14 (2022/9/2)  
`36.19` times slower than classic fft when degree = 14 (2022/9/5)  
`29.92` times slower than classic fft when degree = 14 (2022/9/6)  
`27.83` times slower than classic fft when degree = 14 (2022/9/9)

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
- [ ] implement EXIT and bench polynomials multiplication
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
