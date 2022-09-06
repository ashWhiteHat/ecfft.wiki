# Fft

## Thought
`copy_from_slice` is not necessary.  
`coeffs.iter_mut` to `coeffs.par_iter_mut`.  
serial when `n` is enough small.  
matrix_arithmetic parallelize works fine.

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
| 1       | 0.000398    | 0.000019     | 0.0108     | 0.036851851 | 568.4210526   |
| 2       | 0.000918    | 0.007745     | 0.0239     | 0.038410041 | 3.085861846   |
| 3       | 0.003137    | 0.008542     | 0.0289     | 0.108546712 | 3.383282604   |
| 4       | 0.010734    | 0.012773     | 0.0546     | 0.196593406 | 4.274641823   |
| 5       | 0.038558    | 0.019365     | 0.0921     | 0.418653637 | 4.756003098   |
| 6       | 0.14497     | 0.035492     | 0.1568     | 0.924553571 | 4.417896991   |
| 7       | 0.52931     | 0.038655     | 0.2692     | 1.966233284 | 6.964170224   |
| 8       | 2.2278      | 0.055617     | 0.6240     | 3.570192308 | 11.21959113   |
| 9       | 8.3133      | 0.079736     | 1.1544     | 7.201403326 | 14.47777666   |
| 10      | 33.573      | 0.16280      | 2.5148     | 13.35016701 | 15.44717445   |
| 11      | 136.10      | 0.35935      | 5.7930     | 23.49387191 | 16.12077362   |
| 12      | 542.75      | 0.57947      | 13.202     | 41.11119527 | 22.78288781   |
| 13      | 2356.4      | 1.0494       | 30.774     | 76.57113147 | 29.32532876   |
| 14      | 9097.0      | 2.2492       | 67.316     | 135.1387486 | 29.9288636    |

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
