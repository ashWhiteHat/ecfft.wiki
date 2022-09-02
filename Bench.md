# Bench
```
fft_naive_evaluation/k/3                                                                             
                        time:   [3.2914 µs 3.3427 µs 3.4029 µs]
                        change: [+1.3379% +3.0933% +5.0629%] (p = 0.00 < 0.05)
                        Performance has regressed.
Found 8 outliers among 100 measurements (8.00%)
  2 (2.00%) high mild
  6 (6.00%) high severe
fft_naive_evaluation/k/4                                                                             
                        time:   [11.978 µs 12.641 µs 13.465 µs]
                        change: [+33.194% +41.176% +48.773%] (p = 0.00 < 0.05)
                        Performance has regressed.
Found 7 outliers among 100 measurements (7.00%)
  5 (5.00%) high mild
  2 (2.00%) high severe
fft_naive_evaluation/k/5                                                                             
                        time:   [33.765 µs 33.939 µs 34.119 µs]
                        change: [-16.742% -14.421% -12.394%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 1 outliers among 100 measurements (1.00%)
  1 (1.00%) high mild
fft_naive_evaluation/k/6                                                                            
                        time:   [130.54 µs 130.92 µs 131.32 µs]
                        change: [-16.108% -14.627% -13.219%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 6 outliers among 100 measurements (6.00%)
  4 (4.00%) high mild
  2 (2.00%) high severe
fft_naive_evaluation/k/7                                                                            
                        time:   [511.87 µs 516.89 µs 522.33 µs]
                        change: [-12.783% -11.750% -10.765%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 11 outliers among 100 measurements (11.00%)
  4 (4.00%) high mild
  7 (7.00%) high severe
fft_naive_evaluation/k/8                                                                             
                        time:   [2.1104 ms 2.1772 ms 2.2586 ms]
                        change: [-14.515% -11.785% -8.3900%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 7 outliers among 100 measurements (7.00%)
  3 (3.00%) high mild
  4 (4.00%) high severe
fft_naive_evaluation/k/9                                                                            
                        time:   [8.3418 ms 8.3514 ms 8.3614 ms]
                        change: [-3.0798% -2.1740% -1.3170%] (p = 0.00 < 0.05)
                        Performance has improved.
fft_naive_evaluation/k/10                                                                            
                        time:   [33.508 ms 33.553 ms 33.601 ms]
                        change: [-0.7072% -0.0643% +0.5591%] (p = 0.84 > 0.05)
                        No change in performance detected.
Found 2 outliers among 100 measurements (2.00%)
  2 (2.00%) high mild
Benchmarking fft_naive_evaluation/k/11: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 14.1s, or reduce sample count to 30.
fft_naive_evaluation/k/11                                                                            
                        time:   [138.10 ms 139.61 ms 141.37 ms]
                        change: [+5.2927% +6.5972% +8.0254%] (p = 0.00 < 0.05)
                        Performance has regressed.
Found 20 outliers among 100 measurements (20.00%)
  3 (3.00%) high mild
  17 (17.00%) high severe
Benchmarking fft_naive_evaluation/k/12: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 54.3s, or reduce sample count to 10.
fft_naive_evaluation/k/12                                                                            
                        time:   [543.58 ms 547.98 ms 552.62 ms]
                        change: [-15.139% -11.243% -7.4222%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 5 outliers among 100 measurements (5.00%)
  4 (4.00%) high mild
  1 (1.00%) high severe

fft_ecfft_evaluation/k/3                                                                            
                        time:   [297.81 µs 300.02 µs 302.73 µs]
                        change: [-5.0217% -2.1808% +1.7887%] (p = 0.23 > 0.05)
                        No change in performance detected.
Found 5 outliers among 100 measurements (5.00%)
  3 (3.00%) high mild
  2 (2.00%) high severe
fft_ecfft_evaluation/k/4                                                                            
                        time:   [802.40 µs 856.59 µs 914.69 µs]
                        change: [-9.2790% -5.7538% -1.9077%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 5 outliers among 100 measurements (5.00%)
  4 (4.00%) high mild
  1 (1.00%) high severe
fft_ecfft_evaluation/k/5                                                                             
                        time:   [1.5077 ms 1.5417 ms 1.5799 ms]
                        change: [-26.511% -22.843% -19.045%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 8 outliers among 100 measurements (8.00%)
  5 (5.00%) high mild
  3 (3.00%) high severe
fft_ecfft_evaluation/k/6                                                                             
                        time:   [3.8330 ms 3.9973 ms 4.1744 ms]
                        change: [-13.364% -8.2844% -2.9987%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 2 outliers among 100 measurements (2.00%)
  2 (2.00%) high mild
fft_ecfft_evaluation/k/7                                                                            
                        time:   [7.1563 ms 7.3235 ms 7.5050 ms]
                        change: [-35.963% -31.289% -26.521%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 6 outliers among 100 measurements (6.00%)
  4 (4.00%) high mild
  2 (2.00%) high severe
fft_ecfft_evaluation/k/8                                                                            
                        time:   [14.649 ms 14.926 ms 15.239 ms]
                        change: [-15.444% -13.548% -11.355%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 8 outliers among 100 measurements (8.00%)
  6 (6.00%) high mild
  2 (2.00%) high severe
fft_ecfft_evaluation/k/9                                                                            
                        time:   [41.006 ms 42.445 ms 43.923 ms]
                        change: [+15.939% +20.073% +24.407%] (p = 0.00 < 0.05)
                        Performance has regressed.
Benchmarking fft_ecfft_evaluation/k/10: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 7.0s, or reduce sample count to 70.
fft_ecfft_evaluation/k/10                                                                            
                        time:   [70.499 ms 73.846 ms 78.132 ms]
                        change: [-8.2775% -3.4503% +2.6864%] (p = 0.20 > 0.05)
                        No change in performance detected.
Found 13 outliers among 100 measurements (13.00%)
  6 (6.00%) high mild
  7 (7.00%) high severe
Benchmarking fft_ecfft_evaluation/k/11: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 20.5s, or reduce sample count to 20.
fft_ecfft_evaluation/k/11                                                                            
                        time:   [153.01 ms 159.36 ms 166.39 ms]
                        change: [-16.455% -11.751% -7.0203%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 10 outliers among 100 measurements (10.00%)
  6 (6.00%) high mild
  4 (4.00%) high severe
Benchmarking fft_ecfft_evaluation/k/12: Warming up for 3.0000 s
Warning: Unable to complete 100 samples in 5.0s. You may wish to increase target time to 31.6s, or reduce sample count to 10.
fft_ecfft_evaluation/k/12                                                                            
                        time:   [372.95 ms 387.52 ms 403.00 ms]
                        change: [-11.093% -5.0749% +1.1231%] (p = 0.12 > 0.05)
                        No change in performance detected.
Found 1 outliers among 100 measurements (1.00%)
  1 (1.00%) high mild
```