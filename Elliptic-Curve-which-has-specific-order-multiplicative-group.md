# Motivation
Would like to perform higher degree ecfft so need to find the curve which has bigger multiplicative group whose order is dividable by $2^k$.

## Goal
Implement function which inputs exponential $k$ and finite field order $p$, and outputs elliptic curve params $a$ and $b$.

## Naive
Ecfft is now implemented with the curve which has $2^{12}$ multiplicative group. When the $k$ is small enough, it's possible to find with brute force but it exponentially increases the complexity. To find curve which has $2^{12}$ order subgroup took an hour. When $k = 28$, it would takes $2^{16}$ hours.

## Sophisticated
In following paper, there is efficient algorithm to find the curve which has specific order subgroup.
https://arxiv.org/pdf/1403.7887.pdf

## Next
Implement complex multiplication method.

- ongoing  
1. https://math.columbia.edu/~calebji/CM-Final.pdf
2. http://www.math.titech.ac.jp/~taguchi/nihongo/cft.pdf
3. https://arxiv.org/pdf/math/0401289.pdf

## Calculate Order of Elliptic Curve

- [Baby-step giant-step](https://en.wikipedia.org/wiki/Baby-step_giant-step): $\mathcal{O}(q^{\frac{1}{4}})$
- [Schoof algorithm](https://fse.studenttheses.ub.rug.nl/21605/1/bMATH_2020_VisserJ.pdf)
- [SEA algorithm](https://en.wikipedia.org/wiki/Schoof%E2%80%93Elkies%E2%80%93Atkin_algorithm#:~:text=The%20Schoof%E2%80%93Elkies%E2%80%93Atkin%20algorithm,by%20Noam%20Elkies%20and%20A.%20O.%20L.)

## Construct Elliptic Curve Which Has Specific Order Subgroup
- [CM method](https://math.columbia.edu/~calebji/CM-Final.pdf): $\mathcal{O}(|D|^{1/2}log|D|)$

## Reference
### Calculate Order of Elliptic Curve
- [Baby step – Giant Step Algorithm](https://mvpworkshop.co/blog/baby-step-giant-step-algorithm/)
- [Baby Step Giant Step Algorithm](https://github.com/ashutosh1206/Crypton/blob/master/Discrete-Logarithm-Problem/Elliptic-Curve-DLP/Algo-Baby-Step-Giant-Step/README.md)
- [楕円曲線の位数計算のアルゴリズムの研究](http://memoirs.is.kochi-u.ac.jp/Vol28/MemoirsF28-1.pdf)
- [Point counting on elliptic curve](https://perso.univ-rennes1.fr/christophe.ritzenthaler/cours/point-counting-ec.pdf)
- [楕円曲線の構造](https://sehermitage.web.fc2.com/cmath/ec_calc_4.html)
- [固有値に関するフロベニウスの定理とその証明](https://mathlandscape.com/frobenius-theorem/)

### Complex Multiplication
- [PRIMES OF THE FORM x^2 + ny^2](http://www.math.toronto.edu/~ila/Cox-Primes_of_the_form_x2+ny2.pdf)
- [虚数乗法論 (1)：イントロ](https://tsujimotter.hatenablog.com/entry/complex-multiplication-1)

### Trace of frobenius
- [THE TRACE OF FROBENIUS OF ELLIPTIC CURVES AND THE p-ADIC GAMMA FUNCTION](https://www.math.ttu.edu/~mccarthy/publications/TraceFrob.pdf)

### Class Field Theory
- [Class Field Theory](https://www.jmilne.org/math/CourseNotes/CFT.pdf)
- [素イデアル分解法則を考える(ヒルベルトの理論とフロベニウス自己同型)](https://tsujimotter.hatenablog.com/entry/hilbert-theorem)

### WIP
http://www.isc.meiji.ac.jp/~kurano/soturon/ronbun/13kurano.pdf
https://www.juen.ac.jp/math/nakagawa/quadnf.pdf
https://www.youtube.com/watch?v=MtFluwn36bk
https://mathematics-pdf.com/pdf/number_theory_of_quadratic_fields.pdf
https://tsujimotter.hatenablog.com/entry/ideal-z5
https://tsujimotter.hatenablog.com/entry/hilbert-theorem
https://ja.wikipedia.org/wiki/%E3%82%AC%E3%83%AD%E3%82%A2%E6%8B%A1%E5%A4%A7%E3%81%A7%E3%81%AE%E7%B4%A0%E3%82%A4%E3%83%87%E3%82%A2%E3%83%AB%E3%81%AE%E5%88%86%E8%A7%A3
https://core.ac.uk/download/pdf/39195844.pdf