# Fft

## Thought
recursion and parallel can be used both.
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

### coefficient -> point-value

| `log n` | Naive (ms)  | Classic (ms) | ECFFT (ms) | Naive/ECFFT | ECFFT/Classic |
| ------- | ----------- | ------------ | ---------- | ----------- | ------------- |
| 1       | 0.000398    | 0.000019     | 0.0111     | 0.03585585  | 584.210526    |
| 2       | 0.000918    | 0.007745     | 0.0137     | 0.06700729  | 1.76888315    |
| 3       | 0.003137    | 0.008542     | 0.0352     | 0.08911931  | 4.12081479    |
| 4       | 0.010734    | 0.012773     | 0.0645     | 0.16641860  | 5.04971424    |
| 5       | 0.038558    | 0.019365     | 0.1087     | 0.35471941  | 5.61321972    |
| 6       | 0.14497     | 0.035492     | 0.1659     | 0.87383966  | 4.67429279    |
| 7       | 0.52931     | 0.038655     | 0.2846     | 1.85983837  | 7.36256629    |
| 8       | 2.2278      | 0.055617     | 0.5571     | 3.99892299  | 10.0167215    |
| 9       | 8.3133      | 0.079736     | 1.2034     | 6.90817683  | 15.0923046    |
| 10      | 33.573      | 0.16280      | 2.6027     | 12.8992968  | 15.9871007    |
| 11      | 136.10      | 0.35935      | 5.9827     | 22.7489260  | 16.6486712    |
| 12      | 542.75      | 0.57947      | 13.144     | 41.2926049  | 22.6827963    |
| 13      | 2356.4      | 1.0494       | 30.248     | 77.9026712  | 28.8240899    |
| 14      | 9097.0      | 2.2492       | 65.679     | 138.506980  | 29.2010492    |

`689.26` times slower than classic fft when degree = 14 (2022/9/2)  
`36.19` times slower than classic fft when degree = 14 (2022/9/5)  
`29.92` times slower than classic fft when degree = 14 (2022/9/6)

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
